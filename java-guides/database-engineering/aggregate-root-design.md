# Aggregate Root Design

## What It Does

Defines how to cluster domain entities into aggregates with a single root — enforcing consistency boundaries and managing transactions.

## Why It Matters

Without aggregates, consistency collapses:

```mermaid
flowchart TB
    subgraph Problem["X Without Aggregate Roots"]
        O[Order] --> C[Customer]
        O --> L[OrderLine]
        O --> P[Product]
        Note1["Which to save? Who is responsible?<br/>Lock entire system?"]
    end

    subgraph Solution["Check With Aggregates"]
        AR[Order<br/>Aggregate Root]
        OL[OrderLine<br/>belongs to Order]
        OLI[OrderLineItem<br/>belongs to OrderLine]
        C2[Customer<br/>separate aggregate]
        AR --> OL --> OLI
        AR -.->|by ID| C2
        Note2["Only Order is loaded/saved as unit<br/>Product is separate aggregate"]
    end

    Problem --> Solution

    style Problem fill:#ffcdd2
    style Solution fill:#c8e6c9
```

## Implementation

```java
@Entity
@Table(name = "orders")
public class Order implements AggregateRoot {
    @Id
    private UUID id;

    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "order_id")
    private List<OrderLine> lines = new ArrayList<>();

    @ManyToOne
    @JoinColumn(name = "customer_id")
    private Customer customer;  // Reference by ID, not object

    @Embedded
    private OrderStatus status;

    // Aggregate root methods
    public void addLine(Product product, int quantity) {
        if (status != OrderStatus.DRAFT) {
            throw new IllegalStateException("Can only add lines to draft orders");
        }

        OrderLine line = new OrderLine(product.getId(), quantity);
        lines.add(line);
    }

    public void confirm() {
        if (lines.isEmpty()) {
            throw new DomainException("Cannot confirm empty order");
        }
        if (customer.getCreditLimit().isLessThan(calculateTotal())) {
            throw new CreditExceededException();
        }
        this.status = OrderStatus.CONFIRMED;
    }

    // Factory method for creating orders
    public static Order create(Customer customer) {
        Order order = new Order();
        order.customer = customer;
        order.status = OrderStatus.DRAFT;
        return order;
    }
}

// Product is a SEPARATE aggregate
@Entity
@Table(name = "products")
public class Product implements AggregateRoot {
    @Id
    private UUID id;
    private String name;
    private Money price;
}

// Order references Product by ID, not object
@Embeddable
public class OrderLine {
    @Column(name = "product_id")
    private UUID productId;  // Reference by ID

    @Column(name = "quantity")
    private int quantity;
}
```

## Repository Per Aggregate

```java
public interface OrderRepository {
    Optional<Order> findById(UUID id);
    Optional<Order> findByIdWithLines(UUID id);
    Order save(Order order);
    void delete(Order order);
}

public interface ProductRepository {
    Optional<Product> findById(UUID id);
    List<Product> findByCategory(UUID categoryId);
}

// Note: No Repository for OrderLine
// OrderLines are loaded through Order aggregate
```

## Transaction Boundaries

```java
@Service
public class OrderApplicationService {
    private final OrderRepository orderRepository;

    @Transactional
    public OrderDTO confirmOrder(UUID orderId) {
        // Load entire aggregate
        Order order = orderRepository.findByIdWithLines(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));

        // Modify within transaction - only Order locked
        order.confirm();

        // Save entire aggregate
        Order saved = orderRepository.save(order);

        return toDTO(saved);
    }

    @Transactional
    public void addToOrder(UUID orderId, UUID productId, int qty) {
        Order order = orderRepository.findByIdWithLines(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));

        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new ProductNotFoundException(productId));

        // Can add product to order's lines since it's same aggregate
        order.addLine(product, qty);

        orderRepository.save(order);
    }
}
```

## Locking Within Aggregates

```java
// Optimistic locking on aggregate root
@Entity
@Table(name = "orders")
public class Order implements AggregateRoot {
    @Id
    private UUID id;

    @Version
    private Long version;  // Optimistic lock on aggregate root

    @OneToMany
    private List<OrderLine> lines;
}

// Pessimistic locking when needed
@Service
public class OrderService {
    @Transactional
    public void cancelWithPessimisticLock(UUID orderId) {
        // Lock the aggregate root
        Order order = orderRepository.findByIdAndLock(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));

        order.cancel();
        orderRepository.save(order);
    }
}

public interface OrderRepository {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT o FROM Order o WHERE o.id = :id")
    Optional<Order> findByIdAndLock(@Param("id") UUID id);
}
```

## Key Insight

> **Aggregates define transactional boundaries, not object graphs.** Only the aggregate root is loaded/saved as a unit. References to other aggregates are by ID, not object. This allows optimistic locking, reduces lock contention, and keeps transactions short.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Aggregate with too many entities | Large transactions, high contention | Split aggregates |
| References to entities in other aggregates | Memory usage, transaction scope | Reference by ID |
| Deep object graphs in aggregates | Expensive loads, complex locking | Flat aggregates with references |
| Saving parts of aggregate individually | Inconsistent aggregates | Always save through root |
| Optimistic lock on every entity | Performance overhead | Only root needs version |
