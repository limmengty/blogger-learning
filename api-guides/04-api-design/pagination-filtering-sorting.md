# Pagination, Filtering, and Sorting in Spring Boot APIs

## What It Does

APIs that return collections must paginate to avoid loading unlimited data. Spring Data's `Pageable` handles pagination and sorting at the repository level.

## Why It Matters

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Server
    participant DB as Database

    Note over C,DB: No Pagination: return ALL matching rows
    C->>API: GET /api/orders?status=SHIPPED
    API->>DB: SELECT * FROM orders WHERE status='SHIPPED'
    DB-->>API: 1,000,000 rows
    API-->>C: 1M orders → memory exhausted, timeout

    Note over C,DB: With Pagination: return page of results
    C->>API: GET /api/orders?status=SHIPPED&page=0&size=20&sort=createdAt,desc
    API->>DB: SELECT * FROM orders WHERE status='SHIPPED' ORDER BY created_at DESC LIMIT 20 OFFSET 0
    DB-->>API: 20 rows
    API-->>C: Page 0 of ~50,000 (20 items per page)
```

## Page/Offset Pagination

```java
// Controller
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    @GetMapping
    public ResponseEntity<PagedResponse<OrderResponse>> getOrders(
            @RequestParam(required = false) String status,
            @RequestParam(required = false) String customerEmail,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size,
            @RequestParam(defaultValue = "createdAt,desc") String sort) {

        // Validate size
        int validatedSize = Math.min(size, 100);

        Pageable pageable = PageRequest.of(page, validatedSize, parseSort(sort));
        Page<Order> orders = orderService.findOrders(status, customerEmail, pageable);

        return ResponseEntity.ok(PagedResponse.of(orders.map(this::toResponse)));
    }

    private Sort parseSort(String sort) {
        // Parse safely — validate against whitelist to prevent injection
        String[] parts = sort.split(",");
        String property = parts[0];
        Sort.Direction direction = parts.length > 1 && parts[1].equalsIgnoreCase("asc")
            ? Sort.Direction.ASC : Sort.Direction.DESC;

        // Validate against allowed sort fields — never trust raw user input
        if (!ALLOWED_SORT_FIELDS.contains(property)) {
            property = "createdAt";  // Default to safe field
        }

        return Sort.by(direction, property);
    }

    private static final Set<String> ALLOWED_SORT_FIELDS = Set.of(
        "createdAt", "updatedAt", "status", "totalAmount", "id"
    );
}
```

```java
// Service
@Service
public class OrderService {

    public Page<Order> findOrders(String status, String customerEmail, Pageable pageable) {
        if (status != null && customerEmail != null) {
            return orderRepository.findByStatusAndCustomerEmail(status, customerEmail, pageable);
        } else if (status != null) {
            return orderRepository.findByStatus(status, pageable);
        } else if (customerEmail != null) {
            return orderRepository.findByCustomerEmail(customerEmail, pageable);
        }
        return orderRepository.findAll(pageable);
    }
}
```

```java
// Repository
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    Page<Order> findByStatus(String status, Pageable pageable);
    Page<Order> findByCustomerEmail(String email, Pageable pageable);
    Page<Order> findByStatusAndCustomerEmail(String status, String email, Pageable pageable);
}
```

```java
// Paged response wrapper
public record PagedResponse<T>(
    List<T> content,
    int page,
    int size,
    long totalElements,
    int totalPages,
    boolean first,
    boolean last,
    boolean hasNext,
    boolean hasPrevious
) {
    public static <T> PagedResponse<T> of(Page<T> page) {
        return new PagedResponse<>(
            page.getContent(),
            page.getNumber(),
            page.getSize(),
            page.getTotalElements(),
            page.getTotalPages(),
            page.isFirst(),
            page.isLast(),
            page.hasNext(),
            page.hasPrevious()
        );
    }
}
```

## Cursor-Based Pagination

Better for deep pagination on large datasets (no COUNT query, stable ordering):

```java
// Cursor DTO (opaque — client doesn't construct it)
public record OrderCursor(
    LocalDateTime createdAt,
    Long orderId  // Tie-breaker for same timestamp
) {}

// Repository using cursor
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {

    @Query("""
        SELECT o FROM Order o
        WHERE o.status = :status
        AND (o.createdAt < :cursorCreatedAt
             OR (o.createdAt = :cursorCreatedAt AND o.id < :cursorId))
        ORDER BY o.createdAt DESC, o.id DESC
        LIMIT :limit
        """)
    List<Order> findNextPageCursor(
        @Param("status") String status,
        @Param("cursorCreatedAt") LocalDateTime cursorCreatedAt,
        @Param("cursorId") Long cursorId,
        @Param("limit") int limit
    );
}
```

```java
// Controller
@GetMapping("/api/orders")
public ResponseEntity<CursorPage<OrderResponse>> getOrders(
        @RequestParam(defaultValue = "SHIPPED") String status,
        @RequestParam(defaultValue = "20") int limit,
        @RequestParam(required = false) String cursor) {

    PageableRequest pageable = PageRequest.of(0, Math.min(limit, 100));

    List<Order> orders;
    if (cursor != null) {
        OrderCursor orderCursor = decodeCursor(cursor);
        orders = orderRepository.findNextPageCursor(
            status,
            orderCursor.createdAt(),
            orderCursor.orderId(),
            pageable.getPageSize() + 1  // Fetch one extra to detect hasNext
        );
    } else {
        orders = orderRepository.findFirstPage(status, pageable.getPageSize() + 1);
    }

    boolean hasNext = orders.size() > pageable.getPageSize();
    if (hasNext) orders = orders.subList(0, pageable.getPageSize());

    String nextCursor = hasNext && !orders.isEmpty()
        ? encodeCursor(new OrderCursor(
            orders.get(orders.size() - 1).getCreatedAt(),
            orders.get(orders.size() - 1).getId()
        )) : null;

    return ResponseEntity.ok(new CursorPage<>(
        orders.stream().map(this::toResponse).toList(),
        nextCursor
    ));
}
```

## Filtering Patterns

```java
// Multi-filter repository
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    Page<Order> findByStatus(String status, Pageable pageable);
    Page<Order> findByCustomerEmail(String email, Pageable pageable);
    Page<Order> findByStatusAndCustomerEmail(String status, String email, Pageable pageable);
    Page<Order> findByCreatedAtBetween(LocalDateTime start, LocalDateAt end, Pageable pageable);
}

// Dynamic filter with Specification (for many optional filters)
@Repository
public interface OrderRepository extends JpaRepository<Order, UUID>,
    JpaSpecificationExecutor<Order> {}

@Service
public class OrderService {

    public Page<Order> findOrders(OrderSearchCriteria criteria, Pageable pageable) {
        return orderRepository.findAll(criteria.toSpecification(), pageable);
    }
}

public record OrderSearchCriteria(
    String status,
    String customerEmail,
    LocalDateTime fromDate,
    LocalDateTime toDate,
    BigDecimal minAmount,
    BigDecimal maxAmount
) {
    public Specification<Order> toSpecification() {
        return Specification.where(statusEquals(status))
            .and(customerEmailEquals(customerEmail))
            .and(dateRange(fromDate, toDate))
            .and(amountRange(minAmount, maxAmount));
    }

    private static Specification<Order> statusEquals(String status) {
        return (root, q, cb) -> status == null ? null :
            cb.equal(root.get("status"), status);
    }

    private static Specification<Order> customerEmailEquals(String email) {
        return (root, q, cb) -> email == null ? null :
            cb.equal(root.get("customerEmail"), email);
    }

    private static Specification<Order> dateRange(LocalDateTime from, LocalDateTime to) {
        return (root, q, cb) -> {
            if (from == null && to == null) return null;
            if (from == null) return cb.lessThan(root.get("createdAt"), to);
            if (to == null) return cb.greaterThan(root.get("createdAt"), from);
            return cb.between(root.get("createdAt"), from, to);
        };
    }

    private static Specification<Order> amountRange(BigDecimal min, BigDecimal max) {
        return (root, q, cb) -> {
            if (min == null && max == null) return null;
            if (min == null) return cb.lessThan(root.get("totalAmount"), max);
            if (max == null) return cb.greaterThan(root.get("totalAmount"), min);
            return cb.between(root.get("totalAmount"), min, max);
        };
    }
}
```

## Key Insight

> **Use offset pagination for small datasets and cursor-based pagination for large or frequently-updated tables.** Offset pagination with `Pageable` runs COUNT on every request — expensive at scale. Cursor pagination is O(1) but cannot jump to arbitrary pages.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| findAll() without pagination | Loads entire table | Use Pageable |
| Default page size too large | Memory issues | Set sensible default (20), max (100) |
| No max on page size | Client can request millions | Cap at 100 |
| COUNT on every request at scale | Slow on large tables | Cursor pagination |
| Inconsistent sort with offset | Rows shift between pages | Use stable sort key (id as tiebreaker) |
| Cursor encoding in URL (security) | Opaque data leakage | Encode as signed token or base64 |

## Docs

- [Spring Data Pageable](https://docs.spring.io/spring-data/jpa/reference/repositories/paging.html)
- [Java Guides: Cursor-Based Pagination](https://github.com/mengty/mengt.github.io/blob/main/java-guides/database-engineering/cursor-based-pagination.md)
- [PostgreSQL Pagination](https://www.postgresql.org/docs/current/queries-limit.html)
