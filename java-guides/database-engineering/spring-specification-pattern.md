# Spring Specification Pattern

## What It Does

`Specification<T>` (from `jpa-specification-executor` / Spring Data JPA) encapsulates query criteria as composable predicate objects, enabling dynamic and type-safe filtering without hardcoded JPQL strings.

## When to Use

- Dynamic search with variable filter combinations (e.g., "filter by status AND customer AND date range")
- Reusable query predicates across multiple service methods
- Complex queries where condition logic must be refactored and tested independently
- Search endpoints where any combination of optional parameters should be supported

## Why It Matters

JPQL method name queries (e.g., `findByStatusAndCustomerId`) become unmanageable when you have 5+ optional parameters — you need `2^5` method permutations. `Specification` composes predicates at runtime, building exactly the query needed.

## Implementation

### Basic Specification

```java
public class OrderSpecifications {

    public static Specification<Order> hasStatus(OrderStatus status) {
        return (root, query, cb) -> {
            if (status == null) {
                return null;  // No-op predicate
            }
            return cb.equal(root.get("status"), status);
        };
    }

    public static Specification<Order> hasCustomer(UUID customerId) {
        return (root, query, cb) -> {
            if (customerId == null) {
                return null;
            }
            return cb.equal(root.get("customer").get("id"), customerId);
        };
    }

    public static Specification<Order> createdAfter(Instant after) {
        return (root, query, cb) -> {
            if (after == null) {
                return null;
            }
            return cb.greaterThan(root.get("createdAt"), after);
        };
    }

    public static Specification<Order> nameContains(String name) {
        return (root, query, cb) -> {
            if (name == null || name.isBlank()) {
                return null;
            }
            return cb.like(
                cb.lower(root.get("customer").get("name")),
                "%" + name.toLowerCase() + "%"
            );
        };
    }

    public static Specification<Order> hasChannel(UUID channelId) {
        return (root, query, cb) -> {
            if (channelId == null) {
                return null;
            }
            return cb.equal(root.get("channel").get("id"), channelId);
        };
    }
}
```

### Composing Specifications

```java
@Service
@RequiredArgsConstructor
public class OrderQueryService {
    private final OrderRepository orderRepository;

    public Page<Order> search(OrderSearchRequest request, Pageable pageable) {
        Specification<Order> spec = Specification
            .where(hasCustomerId(request.customerId()))
            .and(hasStatus(request.status()))
            .and(createdAfter(request.createdAfter()))
            .and(nameContains(request.name()));

        return orderRepository.findAll(spec, pageable);
    }
}

// Negation
Specification<Order> notCancelled = Specification.not(hasStatus(OrderStatus.CANCELLED));

// OR composition
Specification<Order> highValueOrPending = hasStatus(OrderStatus.PENDING)
    .or(hasTotalGreaterThan(BigDecimal.valueOf(10000)));
```

### Dynamic Query Builder

```java
public class OrderQueryBuilder {
    private UUID customerId;
    private OrderStatus status;
    private Instant createdAfter;
    private String nameSearch;
    private BigDecimal minTotal;

    public OrderQueryBuilder customerId(UUID customerId) {
        this.customerId = customerId;
        return this;
    }

    public OrderQueryBuilder status(OrderStatus status) {
        this.status = status;
        return this;
    }

    public OrderQueryBuilder createdAfter(Instant after) {
        this.createdAfter = after;
        return this;
    }

    public Specification<Order> toSpecification() {
        return Specification
            .where(hasCustomerId(customerId))
            .and(hasStatus(status))
            .and(createdAfter(createdAfter))
            .and(nameContains(nameSearch))
            .and(hasMinTotal(minTotal));
    }
}

// Usage
@Service
public class OrderService {
    public Page<Order> search(OrderSearchRequest req, Pageable pageable) {
        Specification<Order> spec = new OrderQueryBuilder()
            .customerId(req.customerId())
            .status(req.status())
            .createdAfter(req.createdAfter())
            .toSpecification();

        return orderRepository.findAll(spec, pageable);
    }
}
```

### Pagination + Sorting

```java
@GetMapping
public PagedResponse<OrderDTO> listOrders(
        @RequestParam(defaultValue = "20") @Min(1) @Max(100) int limit,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(required = false) OrderStatus status,
        @RequestParam(defaultValue = "createdAt") String sortBy,
        @RequestParam(defaultValue = "DESC") Sort.Direction direction) {

    Pageable pageable = PageRequest.of(page, limit, Sort.by(direction, sortBy));
    Page<OrderDTO> orders = orderService.search(status, pageable);
    return PagedResponse.from(orders);
}
```

## Advanced Patterns

### Join Across Relations

```java
public static Specification<Order> hasProductInCategory(UUID categoryId) {
    return (root, query, cb) -> {
        if (categoryId == null) {
            return null;
        }
        Join<Order, OrderLine> lines = root.join("lines");
        Join<OrderLine, Product> product = lines.join("product");
        return cb.equal(product.get("category").get("id"), categoryId);
    };
}
```

### Aggregate Queries with Group By

```java
public Specification<Order> totalValueExceeding(BigDecimal threshold) {
    return (root, query, cb) -> {
        if (threshold == null) {
            return null;
        }
        query.groupBy(root.get("id"));
        return cb.greaterThan(
            cb.sum(root.get("totalPrice")),
            threshold
        );
    };
}
```

### Distinct (Avoid Duplicates on Join)

```java
public static Specification<Order> withCustomerName(String name) {
    return (root, query, cb) -> {
        if (name == null) {
            return null;
        }
        query.distinct(true);
        return cb.like(cb.lower(root.get("customer").get("name")), "%" + name + "%");
    };
}
```

### Correlated Subquery

```java
public static Specification<Order> hasRecentLineForProduct(UUID productId, int withinDays) {
    return (root, query, cb) -> {
        if (productId == null) {
            return null;
        }
        Subquery<OrderLine> subquery = query.subquery(OrderLine.class);
        Root<OrderLine> subRoot = subquery.from(OrderLine.class);
        subquery.select(subRoot).where(
            cb.equal(subRoot.get("product").get("id"), productId),
            cb.greaterThan(
                subRoot.get("order").get("createdAt"),
                Instant.now().minus(Duration.ofDays(withinDays))
            )
        );
        return cb.exists(subquery);
    };
}
```

## Key Insight

> Return `null` from the predicate function for no-op conditions. `Specification.where(null)` handles this cleanly, so the composed query only includes predicates for non-null filter values.

## Comparison: Specifications vs Method Name Queries

| Aspect | Specification | Method Name Query |
|-------|--------------|-------------------|
| Dynamic parameters | Full runtime control | Compile-time fixed signature |
| Parameter count | Any number | Grows exponentially |
| Reusable predicates | Yes | No |
| Testability | Predicates unit-testable | Harder to isolate |
| Use when | 3+ optional filters | 1-2 fixed filters |

## Comparison: Specifications vs QueryDSL

| Aspect | Specification | QueryDSL |
|-------|--------------|----------|
| Type safety | Runtime only | Compile-time type-safe |
| Dependencies | JPA-only (JPA-spec library) | Requires Q-class generation |
| Syntax | Lambda with JPA metamodel | Fluent DSL |
| Use when | Simple to moderate complexity | Complex, multi-table queries |
| Migration | Easy from JPQL/Spring Data | Requires setup effort |
