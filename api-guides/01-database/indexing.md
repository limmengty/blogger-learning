# Database Indexing for API Performance

## What It Does

Indexes are data structures that allow the database to find rows without scanning every page. They trade write overhead and storage space for dramatically faster read queries on specific columns.

## Why It Matters

```mermaid
graph LR
    A["Query: WHERE email = 'john@email.com'"] --> B["Without Index"]
    B --> C["Full Table Scan<br/>10,000 pages examined"]
    A --> D["With Index"]
    D --> E["Index Lookup<br/>3 pages examined"]
    E --> F["Row retrieved"]
    C --> G["Performance: O(n)"]
    F --> H["Performance: O(log n)"]
```

Without an index on `email`, every user lookup scans the entire table. With an index, the database navigates a B-tree structure to find the matching row in logarithmic time.

## Index Types

### B-tree Index (default)

Best for: equality, range queries, sorting

```sql
-- Single column B-tree index
CREATE INDEX idx_orders_customer_id ON orders(customer_id);

-- B-tree on status for filtering
CREATE INDEX idx_orders_status ON orders(status);

-- Partial B-tree index (only index pending orders)
CREATE INDEX idx_orders_pending ON orders(created_at) WHERE status = 'PENDING';
```

### B-tree in Spring Data JPA

```java
@Entity
@Table(name = "orders", indexes = {
    @Index(name = "idx_orders_customer", columnList = "customer_id"),
    @Index(name = "idx_orders_status", columnList = "status"),
    @Index(name = "idx_orders_created", columnList = "created_at")
})
public class Order {
    // ...
}
```

### Composite Index

```sql
-- Composite index: (status, created_at)
-- Covers both: WHERE status = 'PENDING'
-- And: WHERE status = 'PENDING' AND created_at > '2024-01-01'
CREATE INDEX idx_orders_status_created ON orders(status, created_at);
```

```java
@Entity
@Table(name = "orders", indexes = {
    @Index(name = "idx_orders_status_created", columnList = "status, created_at")
})
public class Order { ... }
```

Column order matters. Put the most selective column first, unless your queries always filter on both columns together.

### Covering Index

```sql
-- Index includes all columns needed by the query (no table lookup needed)
CREATE INDEX idx_orders_covering ON orders(customer_id)
INCLUDE (status, created_at, total_amount);
-- Query: SELECT status, created_at, total_amount FROM orders WHERE customer_id = 5
-- → Index-only scan, no table access
```

### GIN Index (Generalized Inverted Index)

Best for: JSON columns, full-text search, array containment

```sql
-- GIN index on JSONB column
CREATE INDEX idx_order_metadata ON orders USING GIN(metadata);

-- Query the JSON field efficiently
SELECT * FROM orders WHERE metadata @> '{"shipping": "express"}';
```

```java
@Entity
@Table(name = "orders")
public class Order {
    // Store arbitrary metadata as JSONB
    @Type(JsonType.class)
    @Column(columnDefinition = "jsonb")
    private Map<String, Object> metadata;
}
```

### Hash Index

Best for: equality comparisons only (not range, not sort)

```sql
-- Hash index (PostgreSQL)
CREATE INDEX idx_orders_external_ref ON orders USING HASH(external_reference);
```

## N+1 Query Problem

The most common API performance killer:

```java
// Anti-pattern: N+1 queries — one query for orders, then N queries for each customer
@Service
public class BadOrderService {
    private final OrderRepository orderRepository;
    private final CustomerRepository customerRepository;

    public List<OrderDto> getOrders() {
        List<Order> orders = orderRepository.findAll();  // 1 query
        return orders.stream()
            .map(order -> {
                Customer customer = customerRepository.findById(order.getCustomerId())  // N queries
                    .orElseThrow();
                return new OrderDto(order, customer.getName());  // 1 per order
            })
            .toList();
    }
}
```

```java
// Solution 1: JOIN FETCH in JPQL
@Service
public class GoodOrderService {
    private final OrderRepository orderRepository;

    public List<OrderDto> getOrders() {
        // Single query with JOIN FETCH
        return orderRepository.findAllWithCustomer().stream()
            .map(order -> new OrderDto(order, order.getCustomer().getName()))
            .toList();
    }
}

@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    @Query("SELECT o FROM Order o JOIN FETCH o.customer")
    List<Order> findAllWithCustomer();
}
```

```java
// Solution 2: @EntityGraph — cleaner alternative
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    @EntityGraph(attributePaths = {"customer"})
    List<Order> findAll();
}
```

```java
// Solution 3: Batch fetch with @BatchSize
@Entity
public class Order {
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "customer_id")
    @BatchSize(size = 100)  // Hibernate fetches up to 100 customers in one query
    private Customer customer;
}
```

## Query Planning

Always check your query plan before adding an index:

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT o.*, c.name
FROM orders o
JOIN customers c ON o.customer_id = c.id
WHERE o.status = 'PENDING'
ORDER BY o.created_at DESC
LIMIT 20;
```

```sql
-- Check which indexes exist on a table
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'orders';
```

## Key Insight

> **Add indexes for your query patterns, not for all columns.** Every index slows down writes. Use `EXPLAIN ANALYZE` to identify which queries are slow, then index the columns used in WHERE, JOIN ON, and ORDER BY clauses. Measure before and after.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Indexing every column | Storage bloat, slower writes, index maintenance overhead | Index only columns in WHERE/JOIN/ORDER BY |
| Index on low-selectivity column | Index bigger than table, slower than table scan | Use partial index or skip |
| Foreign key without index | Lock contention on parent table during delete | Always index foreign keys |
| Composite index in wrong order | Index not used for queries on second column only | Match column order to query patterns |
| Ignoring index-only scans | Extra I/O when covering index available | Include INCLUDE columns or query all columns |

## Docs

- [PostgreSQL Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [PostgreSQL Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [Spring Data JPA Entity Mapping - Indexes](https://docs.spring.io/spring-data/jpa/reference/jpa/entity.html#jpa.entity-persistence-properties)
