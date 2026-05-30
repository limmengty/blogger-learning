# Soft Delete Pattern

## What It Does

Marks records as deleted rather than physically removing them from the database. Preserves audit trail, enables recovery, and maintains referential integrity for related data.

## Why It Matters

Hard deletes cause problems:

```
Hard Delete Problems:
DELETE FROM orders WHERE id = ? → Order gone forever
                          → Can't audit who deleted
                          → Child records (order_items) orphaned
                          → Related entities break (foreign keys)

Solution: Soft delete
UPDATE orders SET deleted_at = NOW() WHERE id = ?
→ Order preserved, marked as deleted
→ Audit trail intact
→ FK relationships preserved
→ Can recover deleted data
```

## JPA Soft Delete Implementation

### Entity with Deleted Flag

```java
@Entity
@Table(name = "products")
@Where(clause = "deleted_at IS NULL")  // Hibernate: auto-filter deleted
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(name = "name")
    private String name;

    @Column(name = "deleted_at")
    private Instant deletedAt;

    public boolean isDeleted() {
        return deletedAt != null;
    }

    public void softDelete() {
        this.deletedAt = Instant.now();
    }
}

public interface ProductRepository extends JpaRepository<Product, UUID> {
    // @Where automatically filters deleted records
    Optional<Product> findById(UUID id);

    // Override to include deleted
    @Query("SELECT p FROM Product p WHERE p.id = :id AND p.deletedAt IS NOT NULL")
    Optional<Product> findDeletedById(UUID id);

    @Query("SELECT p FROM Product p")  // Doesn't include deleted due to @Where
    List<Product> findAllActive();
}
```

### Generic Soft Delete Handler

```java
@MappedSuperclass
public abstract class SoftDeletable {
    @Column(name = "deleted_at")
    private Instant deletedAt;

    @Column(name = "deleted_by")
    private String deletedBy;

    public boolean isDeleted() {
        return deletedAt != null;
    }

    public void markDeleted(String deletedByUser) {
        this.deletedAt = Instant.now();
        this.deletedBy = deletedByUser;
    }
}

@Entity
@Table(name = "orders")
public class Order extends SoftDeletable {
    // ... rest of order fields
}
```

## Spring Data Soft Delete

### Custom Repository Base

```java
public interface SoftDeleteRepository<T, ID> {
    Optional<T> findById(ID id);
    List<T> findAll();
    void delete(T entity);
}

public class SoftDeleteRepositoryImpl<T extends SoftDeletable, ID>
    implements SoftDeleteRepository<T, ID> {

    private final EntityManager em;
    private final Class<T> entityClass;

    @Override
    public Optional<T> findById(ID id) {
        T entity = em.find(entityClass, id);
        if (entity != null && !entity.isDeleted()) {
            return Optional.of(entity);
        }
        return Optional.empty();
    }

    @Override
    public void delete(T entity) {
        entity.markDeleted(getCurrentUser());
        em.merge(entity);
    }
}
```

### Override Spring Data Methods

```java
@Repository
public interface OrderRepository extends JpaRepository<Order, UUID>,
    OrderRepositoryCustom {

    @Override
    @EntityGraph(attributePaths = {"customer", "lines"})
    List<Order> findAll();

    // This ignores soft delete due to @Where
    List<Order> findByCustomerId(UUID customerId);
}

public interface OrderRepositoryCustom {
    Optional<Order> findByIdIncludingDeleted(UUID id);
    void permanentlyDelete(Order order);
}

@Repository
public class OrderRepositoryImpl implements OrderRepositoryCustom {
    @Override
    public Optional<Order> findByIdIncludingDeleted(UUID id) {
        TypedQuery<Order> query = em.createQuery(
            "SELECT o FROM Order o WHERE o.id = :id", Order.class);
        query.setParameter("id", id);
        return query.getResultList().stream().findFirst();
    }

    @Override
    @Transactional
    public void permanentlyDelete(Order order) {
        em.remove(em.contains(order) ? order : em.merge(order));
    }
}
```

## Querying Deleted Records

```java
@Service
public class DeletedRecordRecovery {
    private final OrderRepository orderRepository;

    @Transactional(readOnly = true)
    public List<OrderDTO> getRecentlyDeleted(int days) {
        Instant cutoff = Instant.now().minus(Duration.ofDays(days));

        return orderRepository.findAllIncludingDeleted().stream()
            .filter(Order::isDeleted)
            .filter(order -> order.getDeletedAt().isAfter(cutoff))
            .map(this::toDTO)
            .toList();
    }

    public void recoverOrder(UUID orderId) {
        Order order = orderRepository.findByIdIncludingDeleted(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));

        if (!order.isDeleted()) {
            throw new IllegalStateException("Order is not deleted");
        }

        order.clearDeleted();
        orderRepository.save(order);
    }
}

// Using Criteria API for deleted records
public List<Order> findDeletedOrders(UUID customerId) {
    CriteriaBuilder cb = em.getCriteriaBuilder();
    CriteriaQuery<Order> query = cb.createQuery(Order.class);
    Root<Order> root = query.from(Order.class);

    query.select(root)
        .where(cb.isNotNull(root.get("deletedAt")))
        .where(cb.equal(root.get("customerId"), customerId));

    return em.createQuery(query).getResultList();
}
```

## Cascading Soft Delete

```java
@Entity
@Table(name = "orders")
public class Order implements SoftDeletable {
    @Id
    private UUID id;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderLine> lines = new ArrayList<>();

    @ManyToOne
    @JoinColumn(name = "customer_id")
    private Customer customer;

    @Column(name = "deleted_at")
    private Instant deletedAt;

    private String deletedBy;

    @Override
    public void markDeleted(String deletedByUser) {
        this.deletedAt = Instant.now();
        this.deletedBy = deletedByUser;

        // Cascade soft delete to lines
        lines.forEach(line -> line.markDeleted(deletedByUser));
    }
}

// Event-driven cascade (for async)
@Service
public class SoftDeleteCascadeHandler {
    @Async
    @EventListener
    public void onEntityDeleted(SoftDeleteEvent event) {
        switch (event.getEntityType()) {
            case ORDER -> cascadeDeleteOrderItems(event);
            case CUSTOMER -> cascadeDeleteCustomerOrders(event);
        }
    }
}
```

## Performance Considerations

```java
// Index for soft delete queries
@Entity
@Table(name = "products", indexes = {
    @Index(name = "idx_deleted_at", columnList = "deleted_at"),
    @Index(name = "idx_deleted_at_product_id", columnList = "deleted_at, id")
})
public class Product extends SoftDeletable {
    // ...
}

// Partition pruning consideration for large tables
// deleted_at can be used as partition key

// Alternative: Separate archive table
@Entity
@Table(name = "orders_archive")
public class OrderArchive {
    private UUID id;
    private UUID customerId;
    private Instant deletedAt;
    private String deletedBy;
    private String orderDataJson;  // Serialized snapshot
}
```

## Key Insight

> **Soft delete adds "deleted_at" column and uses @Where to filter by default.** This preserves data and audit trail but adds complexity: cascading, restoring, and querying patterns all need consideration. For compliance-heavy domains (finance, healthcare), archive tables are often better than soft delete.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| No index on deleted_at | Slow queries on large tables | Add composite index |
| Cascade ignoring soft delete | Parent restored but children not | Handle cascade explicitly |
| Soft delete in @Where but not code | Confusion about what "deleted" means | Consistent approach |
| Too many soft deletes | Table bloat, slow queries | Archive old deleted records |
| No recovery testing | Don't know if it works | Regular recovery drills |
