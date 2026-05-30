# JPA Query Optimization

## What It Does

Prevents N+1 query problems, reduces unnecessary data loading, and enables efficient dynamic filtering through proper fetch strategies, batch sizing, and query design.

## When to Use

- Loading entities with lazy associations (`@ManyToOne`, `@OneToMany`)
- High-traffic list endpoints returning paged results
- Complex dynamic filtering that can't be expressed in method names
- Batch operations that would generate hundreds of individual queries

## Why It Matters

Naive JPA queries cause performance collapse at scale:

```
N+1 Problem: 100 orders
  → 1 query to fetch orders
  → 100 queries to fetch customer for each order
  → 100 queries to fetch lines for each order
  = 201 queries total

Fixed: 1 query with JOIN FETCH = 201 queries → 1 query
```

## N+1 Prevention

### JOIN FETCH — Eager Load Specific Paths

```java
@Query("""
    SELECT o FROM Order o
    JOIN FETCH o.customer
    LEFT JOIN FETCH o.lines
    WHERE o.id = :id
    """)
Optional<Order> findByIdWithRelations(@Param("id") UUID id);
```

### Entity Graph — Declarative Fetch Control

```java
@EntityGraph(attributePaths = {"lines", "customer"})
Optional<Order> findByIdWithDetails(UUID id);
```

### Batch Fetching — Collections

```java
@Entity
public class Order {
    @OneToMany(mappedBy = "order")
    @BatchSize(size = 20)  // Loads 20 collections at once when accessed
    List<OrderLine> lines;
}
```

## Dynamic Queries with Specifications

```java
@Service
public class OrderQueryService {
    public Page<Order> search(OrderSearchRequest req, Pageable pageable) {
        Specification<Order> spec = Specification
            .where(hasCustomerId(req.customerId()))
            .and(hasStatus(req.status()))
            .and(createdAfter(req.createdAfter()))
            .and(nameContains(req.name()));

        return orderRepository.findAll(spec, pageable);
    }
}

public class OrderSpecifications {
    public static Specification<Order> hasStatus(OrderStatus status) {
        return (root, query, cb) ->
            status != null ? cb.equal(root.get("status"), status) : null;
    }

    public static Specification<Order> nameContains(String name) {
        return (root, query, cb) ->
            StringUtils.hasText(name)
                ? cb.like(cb.lower(root.get("customer").get("name")),
                    "%" + name.toLowerCase() + "%")
                : null;
    }

    public static Specification<Order> createdAfter(Instant after) {
        return (root, query, cb) ->
            after != null ? cb.greaterThan(root.get("createdAt"), after) : null;
    }
}
```

## Batch Operations — Bulk Updates

```java
// application.yml
spring:
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 50
        order_inserts: true
        order_updates: true
        batch_versioned_data: true

// Bulk update in repository
@Modifying
@Query("UPDATE Order o SET o.status = :status WHERE o.status = :oldStatus")
int bulkUpdateStatus(@Param("status") OrderStatus status, @Param("oldStatus") OrderStatus oldStatus);
```

## Pagination Best Practices

```java
// Controller
@GetMapping
public PagedResponse<OrderDTO> listOrders(
        @RequestParam(defaultValue = "20") @Min(1) @Max(100) int limit,
        @RequestParam(defaultValue = "0") int page) {

    Pageable pageable = PageRequest.of(page, limit, Sort.by(DESC, "createdAt"));
    Page<OrderDTO> orders = orderService.search(spec, pageable);
    return PagedResponse.from(orders);
}

// Service — always use pageable for large result sets
public Page<Order> search(Specification<Order> spec, Pageable pageable) {
    return orderRepository.findAll(spec, pageable);  // LIMIT/OFFSET applied by DB
}
```

## Key Insight

> Always use `JOIN FETCH` or `EntityGraph` for paths accessed in templates. Use `Specification` for dynamic filters. Use `Pageable` to bound result sets.

## Pitfalls

| Pitfall | Problem | Solution |
|---------|---------|---------|
| `@OneToMany` without batch/fetch | N+1 on each collection access | `@BatchSize` or explicit `JOIN FETCH` |
| `DISTINCT` in JPQL | Required when joining collections | `SELECT DISTINCT o FROM Order o JOIN FETCH...` |
| `EntityGraph` on method name | Overrides method-level graph | Set `@EntityGraph` on specific methods |
| Pagination + `JOIN FETCH` | Count query fails | Use `QueryDsl` or two queries (paged + count) |
| Lazy load in loop | N+1 disguised as single query | Use `fetch = FetchType.EAGER` sparingly + `@BatchSize` |

## Performance Comparison

| Query Strategy | Queries for 100 Orders (with relations) | Memory |
|---------------|------------------------------------------|--------|
| Naive (no fetch) | 201 | Low |
| `JOIN FETCH` | 1 | Medium |
| `@BatchSize(20)` | ~6 | Low |
| Entity Graph | 1 | Medium |
