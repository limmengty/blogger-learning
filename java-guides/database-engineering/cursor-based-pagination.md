# Cursor-Based Pagination

## What It Does

Pagination that uses a cursor (usually an ID or timestamp) rather than offset/page number. Handles large datasets efficiently by jumping directly to a position rather than counting through rows.

## Why It Matters

Offset pagination breaks at scale:

```mermaid
flowchart TB
    subgraph Offset["X Offset Pagination (O(n))"]
        O1[("1M rows")]
        O2["COUNT 0 to 99,990"]
        O3["SKIP 99,980 rows"]
        O4["RETURN 10 rows"]
        O1 --> O2 --> O3 --> O4
        O2 -.-|"Slow at scale"| O4
    end

    subgraph Cursor["Check Cursor Pagination (O(1))"]
        C1[("1M rows")]
        C2["JUMP to cursor position"]
        C3["RETURN 10 rows"]
        C1 --> C2 --> C3
        C2 -.-|"Instant"| C3
    end

    style Offset fill:#ffcdd2
    style Cursor fill:#c8e6c9
```

## Spring Data Implementation

### Repository Method

```java
@Repository
public interface OrderRepository extends JpaRepository<Order, UUID> {
    // Simple cursor by ID
    Page<Order> findByIdGreaterThan(UUID cursor, Pageable pageable);

    // Cursor with ordering
    @Query("""
        SELECT o FROM Order o
        WHERE o.id > :cursor
        AND o.createdAt > :after
        ORDER BY o.createdAt ASC, o.id ASC
        """)
    Page<Order> findOrdersAfter(
        @Param("cursor") UUID cursor,
        @Param("after") Instant after,
        Pageable pageable
    );

    // Complex ordering requires composite cursor
    @Query("""
        SELECT o FROM Order o
        WHERE (o.createdAt > :after)
           OR (o.createdAt = :after AND o.id > :cursor)
        ORDER BY o.createdAt ASC, o.id ASC
        """)
    Page<Order> findOrdersAfterCompositeCursor(
        @Param("cursor") UUID cursor,
        @Param("after") Instant after,
        Pageable pageable
    );
}
```

### Service Implementation

```java
@Service
public class OrderPaginationService {
    private final OrderRepository orderRepository;

    public CursorPage<Order> getOrders(Instant after, UUID cursor, int limit) {
        Pageable pageRequest = PageRequest.of(0, limit + 1);  // +1 for hasNext

        Page<Order> page;
        if (after != null && cursor != null) {
            page = orderRepository.findOrdersAfterCompositeCursor(cursor, after, pageRequest);
        } else if (after != null) {
            page = orderRepository.findByCreatedAtAfter(after, pageRequest);
        } else {
            page = orderRepository.findAll(pageRequest);
        }

        List<Order> orders = page.getContent();
        boolean hasNext = orders.size() > limit;

        if (hasNext) {
            orders = orders.subList(0, limit);
        }

        CursorPage<Order> result = new CursorPage<>();
        result.setOrders(orders);
        result.setHasNext(hasNext);

        if (hasNext && !orders.isEmpty()) {
            Order last = orders.get(orders.size() - 1);
            result.setCursor(CursorPage.Cursor.builder()
                .after(last.getCreatedAt())
                .cursor(last.getId())
                .build());
        }

        return result;
    }
}
```

### Response DTO

```java
public class CursorPage<T> {
    private List<T> orders;           // Page content
    private boolean hasNext;          // More pages exist
    private Cursor cursor;            // Next page cursor

    @Data
    public static class Cursor {
        private UUID cursor;          // Last ID in page
        private Instant after;        // Timestamp of last item
    }
}
```

## Keyset Pagination (Alternative)

```java
@Service
public class KeysetPaginationService {
    private final JdbcTemplate jdbcTemplate;

    // Keyset pagination for sorted results
    public List<OrderDTO> getOrdersKeyset(
            @Param("afterId") UUID afterId,
            @Param("afterCreatedAt") Instant afterCreatedAt,
            @Param("sortField") String sortField,
            @Param("sortDirection") String sortDirection,
            @Param("limit") int limit) {

        String ordering = switch (sortField) {
            case "createdAt" -> "ORDER BY created_at " + sortDirection + ", id " + sortDirection;
            case "totalAmount" -> "ORDER BY total_amount " + sortDirection + ", id " + sortDirection;
            default -> "ORDER BY id " + sortDirection;
        };

        String sql = """
            SELECT * FROM orders
            WHERE (created_at < :afterCreatedAt)
               OR (created_at = :afterCreatedAt AND id > :afterId)
            """ + ordering + """
            LIMIT :limit
            """;

        return jdbcTemplate.query(
            sql,
            Map.of(
                "afterId", afterId,
                "afterCreatedAt", afterCreatedAt,
                "sortField", sortField,
                "sortDirection", sortDirection,
                "limit", limit
            ),
            orderRowMapper
        );
    }
}
```

## Cursor Serialization

```java
public class CursorEncoders {
    // Encode cursor to URL-safe string
    public static String encode(Instant after, UUID cursor) {
        String raw = after.toString() + "|" + cursor.toString();
        return Base64.getUrlEncoder()
            .encodeToString(raw.getBytes(UTF_8))
            .replace("=", "");  // Remove padding
    }

    // Decode cursor from URL
    public static Cursor decode(String encoded) {
        String raw = new String(
            Base64.getUrlDecoder().decode(encoded),
            UTF_8
        );
        String[] parts = raw.split("\\|");
        return Cursor.builder()
            .after(Instant.parse(parts[0]))
            .cursor(UUID.fromString(parts[1]))
            .build();
    }
}
```

## API Contract

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    @GetMapping
    public CursorPage<OrderDTO> getOrders(
            @RequestParam(required = false) String cursor,
            @RequestParam(defaultValue = "20") int limit,
            @RequestParam(defaultValue = "createdAt") String sort,
            @RequestParam(defaultValue = "desc") String direction) {

        CursorPage.Cursor decodedCursor = cursor != null
            ? CursorEncoders.decode(cursor)
            : null;

        CursorPage<Order> page = orderService.getOrders(
            decodedCursor != null ? decodedCursor.getAfter() : null,
            decodedCursor != null ? decodedCursor.getCursor() : null,
            sort,
            direction,
            Math.min(limit, 100)
        );

        // Construct next cursor
        String nextCursor = null;
        if (page.isHasNext()) {
            nextCursor = CursorEncoders.encode(
                page.getCursor().getAfter(),
                page.getCursor().getCursor()
            );
        }

        return CursorPage.<OrderDTO>builder()
            .orders(page.getOrders().stream().map(this::toDTO).toList())
            .hasNext(page.isHasNext())
            .nextCursor(nextCursor)
            .build();
    }
}
```

## Key Insight

> **Use cursor pagination when datasets are large or users paginate deep.** Offset pagination counts all rows before the page; cursor pagination jumps directly to position. The trade-off: cursor pagination doesn't support jumping to arbitrary pages, only sequential navigation.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Using offset for large datasets | O(n) performance | Always use cursor |
| Cursor with non-stable ordering | Wrong items returned | Use createdAt + ID, not createdAt alone |
| Cursor exposing internal ID | IDs are predictable | Encode cursor |
| No total count endpoint | Clients don't know total | Include hasNext, not page count |
| Sorting without composite cursor | Duplicates/missing items | Include ID in cursor |
