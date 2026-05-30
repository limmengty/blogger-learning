# JPA Internals Deep Dive

## What It Does

Understanding how JPA actually works under the hood — entity states, persistence context, flush strategies, and how Hibernate implements the JPA contract. Critical for debugging N+1 queries, transaction issues, and performance problems.

## Why It Matters

Working with JPA without understanding internals leads to problems:

```mermaid
flowchart LR
    subgraph Problems["X Common JPA Problems"]
        P1["Session/EntityManager scope<br/>Updates lost after EM closes"]
        P2["N+1 queries<br/>findAll() = 1 + N queries"]
        P3["Stale data<br/>Tx1 overwrites Tx2 changes"]
    end

    style Problems fill:#ffcdd2
```

## Entity State Machine

```mermaid
stateDiagram-v2
    [*] --> new: new Entity()
    new --> managed: persist()
    managed --> detached: close(), clear(), detach()
    managed --> removed: remove()
    detached --> managed: merge()
    removed --> managed: persist()

    note right of new
        transient state
    end note
    note right of managed
        persistence context
    end note
    note right of detached
        outside persistence context
    end note
    note right of removed
        marked for deletion
    end note
```

## Persistence Context

```java
@Service
public class JpaPersistenceContextDemo {
    private final EntityManager em;

    @Transactional
    public void demo() {
        // Within transaction, EntityManager = Persistence Context
        // All entities loaded/modified in same scope stay managed

        Order order = orderRepository.findById(orderId);  // MANAGED
        order.setStatus(OrderStatus.SHIPPED);              // Auto-dirty check, no explicit save

        Order anotherOrder = new Order(...);               // MANAGED after persist
        em.persist(anotherOrder);

        // Flush at transaction commit:
        // - All managed entities written to DB
        // - INSERT/UPDATE/DELETE queued and executed
        // - Persistence context cleared
    }
}
```

## Flush Strategies

```java
@Entity
@Table(name = "orders")
@org.hibernate.annotations.Flush(FlushModeType.AUTO)
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    // FlushMode.AUTO (default):flush before query if query would see stale data
    // FlushMode.COMMIT: flush only at commit
    // FlushMode.ALWAYS: flush before every query
}

@Service
public class FlushStrategyDemo {
    private final EntityManager em;

    @Transactional
    public void autoFlushDemo() {
        Order order = new Order(...);
        em.persist(order);

        // This query sees the above uncommitted order due to AUTO flush
        List<Order> orders = em.createQuery(
            "SELECT o FROM Order o WHERE o.customerId = :cid",
            Order.class)
            .setParameter("cid", customerId)
            .getResultList();  // AUTO: flushes before executing
    }

    @Transactional
    public void manualFlushDemo() {
        em.setFlushMode(FlushModeType.COMMIT);

        Order order = new Order(...);
        em.persist(order);

        List<Order> orders = em.createQuery(
            "SELECT o FROM Order o WHERE o.customerId = :cid",
            Order.class)
            .setParameter("cid", customerId)
            .getResultList();  // COMMIT: won't see uncommitted order
    }
}
```

## N+1 Query Problem

```java
@Service
public class NPlusOneDemo {
    private final EntityManager em;

    // N+1 problem: 1 query + N queries for customers
    @Transactional
    public List<OrderDTO> getOrdersNPlusOne() {
        List<Order> orders = em.createQuery(
            "SELECT o FROM Order o", Order.class)
            .getResultList();

        return orders.stream()
            .map(order -> {
                // IGNORE THIS: accessing customer triggers N additional queries
                return order.getCustomer().getName();  // N+1 problem!
            })
            .collect(Collectors.toList());
    }

    // Solution 1: JOIN FETCH
    @Transactional
    public List<OrderDTO> getOrdersFixed() {
        List<Order> orders = em.createQuery("""
            SELECT DISTINCT o FROM Order o
            LEFT JOIN FETCH o.customer
            LEFT JOIN FETCH o.lines
            """, Order.class)
            .getResultList();

        return orders.stream()
            .map(order -> order.getCustomer().getName())  // Already loaded
            .collect(Collectors.toList());
    }

    // Solution 2: Entity Graph
    @Transactional
    public List<OrderDTO> getOrdersWithGraph() {
        EntityGraph<?> graph = em.createEntityGraph(Order.class);
        graph.addAttributeNodes("customer");
        graph.addAttributeNodes("lines");

        List<Order> orders = em.createQuery(
            "SELECT o FROM Order o", Order.class)
            .setHint("javax.persistence.fetchgraph", graph)
            .getResultList();

        return orders.stream().map(this::toDTO).collect(Collectors.toList());
    }
}

@NamedEntityGraph(
    name = "order-with-customer",
    attributeNodes = {
        @NamedAttributeNode("customer"),
        @NamedAttributeNode("lines")
    }
)
@Entity
@Table(name = "orders")
public class Order {
    @Id
    private UUID id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "customer_id")
    private Customer customer;
}
```

## Batch Inserts

```java
@Configuration
public class HibernateBatchConfig {
    @Bean
    public EntityManagerFactory entityManagerFactory(
            EntityManagerFactoryBuilder builder,
            DataSource dataSource) {

        Map<String, Object> props = new HashMap<>();
        props.put("hibernate.jdbc.batch_size", 25);
        props.put("hibernate.order_inserts", true);
        props.put("hibernate.order_updates", true);
        props.put("hibernate.batch_versioned_data", true);

        return builder
            .dataSource(dataSource)
            .packages("com.example.entity")
            .properties(props)
            .build();
    }
}

@Service
public class BatchInsertDemo {
    private final EntityManager em;

    @Transactional
    public void batchInsertOrders(List<Order> orders) {
        int count = 0;
        for (Order order : orders) {
            em.persist(order);
            count++;

            // Flush every 25 orders
            if (count % 25 == 0) {
                em.flush();
                em.clear();  // Clear persistence context
            }
        }
        em.flush();  // Final flush
    }
}
```

## First-Level Cache Behavior

```java
@Service
public class FirstLevelCacheDemo {
    private final EntityManager em;

    @Transactional
    public void cacheBehavior() {
        // First query hits DB
        Order order1 = em.find(Order.class, orderId);  // SELECT from DB
        log.info("Loaded order: {}", order1.getId());

        // Second query - SAME entity in same transaction
        Order order2 = em.find(Order.class, orderId);  // Returns cached
        log.info("Loaded order (cached): {}", order2.getId());

        // order1 == order2 (same object reference)
        assert order1 == order2;
    }

    @Transactional
    public void differentPersistenceContexts() {
        // In different transactions, cached in each context
        Order order1 = orderRepository.findById(orderId);
        Order order2 = orderRepository.findById(orderId);
        //order1 != order2  (different contexts = different instances)
    }
}
```

## Dirty Checking

```java
@Service
public class DirtyCheckingDemo {
    private final EntityManager em;

    @Transactional
    public void dirtyCheck() {
        Order order = orderRepository.findById(orderId);  // MANAGED
        log.info("Current status: {}", order.getStatus());

        order.setStatus(OrderStatus.SHIPPED);  // Property changed

        // No explicit save() needed!
        // At flush: Hibernate generates UPDATE

        // How Hibernate tracks changes:
        // - Entity interceptor on load
        // - Stores "shadow copy"
        // - On flush: compares current vs shadow
    }
}

@Entity
@Table(name = "orders")
public class Order {
    @Id
    private UUID id;

    @Column(name = "status")
    private OrderStatus status;

    @Column(name = "updated_at")
    @UpdateTimestamp  // Hibernate updates automatically
    private Instant updatedAt;
}
```

## Key Insight

> **JPA caches managed entities in the persistence context and tracks changes for automatic flush.** Understanding entity states, the N+1 problem, and flush timing is essential for writing performant JPA code. Always measure generated SQL with show_sql before optimizing.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| N+1 queries | Database overwhelmed | Use JOIN FETCH or EntityGraph |
| Large persistence context | Memory bloat | clear() periodically |
| Missing indices | Slow queries | Monitor slow queries |
| Entity in detached state | Changes lost | merge() before save |
| Missing @Transactional | Stateless behavior | Always wrap in transaction |
| Session-per-request anti-pattern | Wrong in batch | Session-per-operation for batch |
