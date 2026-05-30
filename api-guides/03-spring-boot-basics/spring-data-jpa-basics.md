# Spring Data JPA Basics for API Development

## What It Does

Spring Data JPA provides repository interfaces that eliminate boilerplate data access code. You define a repository interface; Spring generates the implementation at runtime.

## Repository Architecture

```mermaid
graph TD
    A["OrderRepository extends JpaRepository<Order, Long>"] --> B["JpaRepository<br/>(PagingAndSortingRepository)<br/>(CrudRepository)<br/>(Repository)"]
    B --> C["findById(), save(), deleteById()..."]
    B --> D["Page findAll(Pageable)"]
    B --> E["Iterable saveAll(Iterable)"]
```

## Standard Repository Methods

`JpaRepository<Order, Long>` provides:

```java
// From CrudRepository
Order save(Order entity);           // Insert or update
Optional<Order> findById(Long id);  // Find by PK
boolean existsById(Long id);        // Check existence
Iterable<Order> findAll();          // Find all
Iterable<Order> findAllById(Iterable<Long> ids);
long count();
void deleteById(Long id);            // Delete by PK
void delete(Order entity);          // Delete entity
void deleteAll();                    // Delete all

// From PagingAndSortingRepository
Page<Order> findAll(Pageable pageable);
Iterable<Order> findAll(Sort sort);

// From JpaRepository
void flush();                       // Flush to DB
List<Order> findAll(Sort sort);
List<Order> saveAll(Iterable<Order> entities);
void deleteAllInBatch();
void deleteInBatch(Iterable<Order> entities);
```

## Method Name Queries

Spring derives queries from method names — no implementation needed:

```java
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {

    // SELECT * FROM orders WHERE customer_email = ?
    List<Order> findByCustomerEmail(String email);

    // SELECT * FROM orders WHERE status = ?
    List<Order> findByStatus(String status);

    // SELECT * FROM orders WHERE status = ? AND customer_email = ?
    List<Order> findByStatusAndCustomerEmail(String status, String email);

    // SELECT * FROM orders WHERE status = ? ORDER BY created_at DESC
    List<Order> findByStatusOrderByCreatedAtDesc(String status);

    // SELECT * FROM orders WHERE total_amount > ?
    List<Order> findByTotalAmountGreaterThan(BigDecimal amount);

    // SELECT * FROM orders WHERE customer_email LIKE ?
    List<Order> findByCustomerEmailStartingWith(String prefix);

    // SELECT * FROM orders WHERE status IN (?, ?, ?)
    List<Order> findByStatusIn(List<String> statuses);

    // EXISTS query
    boolean existsByCustomerEmail(String email);
}
```

## @Query (JPQL and Native)

```java
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {

    // JPQL query
    @Query("SELECT o FROM Order o WHERE o.customerEmail = :email ORDER BY o.createdAt DESC")
    List<Order> findLatestByCustomerEmail(@Param("email") String email);

    // JPQL with join fetch (avoids N+1)
    @Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.id = :id")
    Optional<Order> findByIdWithItems(@Param("id") Long id);

    // JPQL with aggregation
    @Query("SELECT o.status, COUNT(o) FROM Order o GROUP BY o.status")
    List<Object[]> countByStatus();

    // Native SQL
    @Query(value = "SELECT * FROM orders WHERE created_at > :date ORDER BY created_at DESC LIMIT :limit",
           nativeQuery = true)
    List<Order> findRecentOrders(@Param("date") LocalDateTime date, @Param("limit") int limit);

    // Native with pagination
    @Query(value = "SELECT * FROM orders WHERE customer_email = :email ORDER BY created_at DESC",
           countQuery = "SELECT COUNT(*) FROM orders WHERE customer_email = :email",
           nativeQuery = true)
    Page<Order> findByCustomerEmailPaged(@Param("email") String email, Pageable pageable);
}
```

## Entity Relationships

### One-to-Many (Customer → Orders)

```java
@Entity
@Table(name = "customers")
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(unique = true)
    private String email;

    // One customer → many orders
    @OneToMany(mappedBy = "customer", cascade = CascadeType.ALL, orphanRemoval = true)
    @OrderBy("createdAt DESC")
    private List<Order> orders = new ArrayList<>();
}
```

```java
@Entity
@Table(name = "orders")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "customer_id", nullable = false)
    private Customer customer;
}
```

### Many-to-Many (Order ↔ Product via OrderItem)

```java
@Entity
@Table(name = "order_items")
public class OrderItem {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id", nullable = false)
    private Order order;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "product_id", nullable = false)
    private Product product;

    @Column(nullable = false)
    private Integer quantity;
}
```

## Lazy vs Eager Fetching

```java
// Lazy (default for @ManyToOne, @OneToMany)
// Order.customer is NOT loaded until explicitly accessed
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "customer_id")
private Customer customer;

// Eager (loads customer immediately with order — causes N+1 if not careful)
// @ManyToOne(fetch = FetchType.EAGER)  ← Avoid in lists

// Safe access pattern — must be inside transaction
@Service
public class OrderService {

    @Transactional(readOnly = true)
    public OrderDto getOrderWithCustomer(Long orderId) {
        Order order = orderRepository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));

        // Safe: accessing lazy field inside transaction
        String customerName = order.getCustomer().getName();

        return new OrderDto(order.getId(), customerName, order.getTotalAmount());
    }
}
```

## Projection

Return only the columns you need:

```java
// Interface projection
public interface OrderSummary {
    Long getId();
    String getStatus();
    BigDecimal getTotalAmount();
}

@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<OrderSummary> findByStatus(String status);
}

// Class projection
public class OrderStatusDto {
    private final Long id;
    private final String status;

    public OrderStatusDto(Long id, String status) {
        this.id = id;
        this.status = status;
    }
}

@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    @Query("SELECT new com.example.OrderStatusDto(o.id, o.status) FROM Order o WHERE o.customerEmail = :email")
    List<OrderStatusDto> findStatusByCustomerEmail(@Param("email") String email);
}
```

## Key Insight

> **Use method name queries for simple filters, @Query for complex JPQL, and projections instead of returning full entities.** Never expose JPA entities directly in API responses — return DTOs or projections.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Returning entity from controller | Leaks DB schema, over-fetching | Use DTO or projection |
| Eager fetching on lists | N+1 problem | Use lazy + JOIN FETCH |
| save() without transaction | EntityManager not flushed | @Transactional on service |
| Using entity as request DTO | Validates DB annotations, not API | Separate DTO class |
| findAll() without pagination | Loads entire table into memory | Use Pageable |

## Docs

- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)
- [Spring Data JPA - Query Methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Spring Data JPA - Entity](https://docs.spring.io/spring-data/jpa/reference/jpa/entity.html)
- [Java Guides: JPA Query Optimization](https://github.com/mengty/mengt.github.io/blob/main/java-guides/database-engineering/jpa-query-optimization.md)
