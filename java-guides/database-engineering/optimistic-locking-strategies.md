# Optimistic Locking Strategies

## What It Does

Mechanism for detecting concurrent modifications to the same entity. Instead of locking rows during read, the system checks for changes before commit — allowing higher concurrency at the cost of retry logic.

## Why It Matters

Pessimistic locking blocks concurrent access:

```
Pessimistic: SELECT FOR UPDATE
Thread A locks row → Thread B blocked → Wait time
              → Thread A commits → Thread B proceeds

Problem: High contention = low throughput
         Long-held locks = cascade failures
```

Optimistic locking allows concurrent access:

```
Optimistic: SELECT + version check
Thread A reads row (version 1)
Thread B reads row (version 1)
Thread A commits (version still 1) → SUCCESS
Thread B commits (version now 2) → FAIL, retry

Result: No blocking, higher throughput, retry on conflict
```

## JPA Optimistic Locking

### @Version Annotation

```java
@Entity
@Table(name = "orders")
public class Order {
    @Id
    private UUID id;

    @Version
    private Long version;  // Automatically managed

    @Column(name = "status")
    @Enumerated(EnumType.STRING)
    private OrderStatus status;

    @Column(name = "total_amount", precision = 19, scale = 4)
    private BigDecimal totalAmount;
}

// On concurrent update, JPA throws OptimisticLockException
@Service
public class OrderService {
    @Transactional
    public Order updateStatus(UUID orderId, OrderStatus newStatus) {
        Order order = orderRepository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));

        order.setStatus(newStatus);
        return orderRepository.save(order);
        // If another transaction modified this order:
        // OptimisticLockException → transaction rollback
    }
}
```

### Custom Version Field

```java
@Entity
@Table(name = "products")
public class Product {
    @Id
    private UUID id;

    @Version
    @Column(name = "version")
    private Long version;

    @Column(name = "stock_quantity")
    private Integer stockQuantity;

    @Column(name = "price", precision = 19, scale = 4)
    private BigDecimal price;
}

// Spring Data Repository
public interface ProductRepository extends JpaRepository<Product, UUID> {
    @Lock(LockModeType.OPTIMISTIC)
    @Query("SELECT p FROM Product p WHERE p.id = :id")
    Optional<Product> findByIdWithLock(@Param("id") UUID id);
}
```

## Redis Optimistic Locking

```java
@Service
public class RedisInventoryService {
    private final RedisTemplate<String, InventoryDTO> redis;

    // Atomic check-and-set with Lua script
    public boolean tryDeductStock(UUID productId, int quantity) {
        String key = "inventory:" + productId;

        String script = """
            local current = redis.call('GET', KEYS[1])
            if not current then return -1 end

            local data = cjson.decode(current)
            if data.quantity < tonumber(ARGV[1]) then
                return -2  -- Insufficient stock
            end

            data.quantity = data.quantity - tonumber(ARGV[1])
            data.version = data.version + 1

            redis.call('SET', KEYS[1], cjson.encode(data))
            return 1
            """;

        Long result = redis.execute(
            new DefaultRedisScript<>(script, Long.class),
            List.of(key),
            String.valueOf(quantity)
        );

        return result == 1L;
    }

    // Check version before update
    public boolean tryUpdateWithVersion(UUID productId, InventoryDTO expected,
                                         InventoryDTO newValue) {
        String key = "inventory:" + productId;
        String script = """
            local current = redis.call('GET', KEYS[1])
            if not current then return -1 end

            local data = cjson.decode(current)
            if tonumber(data.version) ~= tonumber(ARGV[1]) then
                return 0  -- Version mismatch
            end

            data.quantity = tonumber(ARGV[2])
            data.version = data.version + 1

            redis.call('SET', KEYS[1], cjson.encode(data))
            return 1
            """;

        Long result = redis.execute(
            new DefaultRedisScript<>(script, Long.class),
            List.of(key),
            String.valueOf(expected.getVersion()),
            String.valueOf(newValue.getQuantity())
        );

        return result == 1L;
    }
}
```

## PostgreSQL Optimistic Locking

```java
@Service
public class PostgresOptimisticLockService {
    private final JdbcTemplate jdbcTemplate;

    @Transactional
    public boolean tryUpdate(UUID orderId, OrderUpdate update, Long expectedVersion) {
        int updated = jdbcTemplate.update("""
            UPDATE orders
            SET status = ?, total_amount = ?, version = version + 1
            WHERE id = ? AND version = ?
            """,
            update.status().name(),
            update.totalAmount(),
            orderId,
            expectedVersion
        );

        return updated == 1;
    }
}

// Usage with retry
@Service
public class OrderUpdateService {
    private final PostgresOptimisticLockService lockService;

    public Order updateWithRetry(UUID orderId, OrderUpdate update,
                                  int maxRetries) {
        for (int attempt = 1; attempt <= maxRetries; attempt++) {
            Order current = orderRepository.findById(orderId)
                .orElseThrow(() -> new OrderNotFoundException(orderId));

            boolean success = lockService.tryUpdate(
                orderId, update, current.getVersion());

            if (success) {
                return orderRepository.findById(orderId)
                    .orElseThrow(() -> new OrderNotFoundException(orderId));
            }

            log.info("Optimistic lock conflict on attempt {} for order {}",
                attempt, orderId);

            // Exponential backoff before retry
            try {
                Thread.sleep((long) Math.pow(2, attempt) * 100);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }

        throw new OptimisticLockException(
            "Failed to update order after " + maxRetries + " attempts");
    }
}
```

## Handling OptimisticLockException

```java
@Service
public class OrderServiceWithRetry {
    private final OrderRepository repository;
    private final EntityManager entityManager;

    @Transactional
    public Order saveOrder(Order order) {
        try {
            return repository.save(order);
        } catch (OptimisticLockException e) {
            log.warn("Optimistic lock conflict for order {}", order.getId());
            entityManager.merge(order);  // Retry with latest
            return repository.save(order);
        }
    }
}

@RestControllerAdvice
public class OptimisticLockExceptionHandler {
    @ExceptionHandler(OptimisticLockException.class)
    public ResponseEntity<ErrorResponse> handleOptimisticLock(
            OptimisticLockException e) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
            .body(new ErrorResponse(
                "CONFLICT",
                "The order was modified by another process. Please retry.",
                Instant.now()
            ));
    }

    @ExceptionHandler(OptimisticLockException.class)
    @Retryable(maxAttempts = 3, backoff = @Backoff(delay = 100, multiplier = 2))
    public void handleWithRetry() {
        // Spring Retry integration
    }
}
```

## Key Insight

> **Optimistic locking trades retry overhead for concurrency.** Use when contention is low-to-moderate (most cases) and you want maximum throughput. Use pessimistic locking when contention is high or conflicts are expensive — you pay the blocking cost so you don't pay the retry cost.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| No retry logic | Optimistic failures become errors | Implement retry with backoff |
| Too many retries | User waits too long | Limit retries, fail fast |
| Ignoring OptimisticLockException | Silent data loss | Always handle explicitly |
| Version field exposed in API | Users can game the system | Hide version, use ETag header |
| Optimistic locking across large transactions | High conflict rate | Keep transactions short |
