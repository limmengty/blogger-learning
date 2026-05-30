# Retry Pattern

## What It Does

Wraps failing operations with automatic retry using backoff strategies. Handles transient failures (network blips, lock contention, temporary unavailability) without manual intervention.

## When to Use

- Network calls that may timeout intermittently
- Database operations that hit lock conflicts
- External API calls against unreliable services
- Any operation where failure is often temporary

## Why It Matters

Without retry, a single transient failure brings down a request. With retry, most temporary issues are absorbed:

```mermaid
sequenceDiagram
    participant C as Client
    participant SVC as Service
    participant DB as Database

    rect rgb(255, 220, 220)
        Note over C,DB: Without Retry (X Fails immediately)
        C->>DB: Request
        DB-->>SVC: Timeout X
        SVC-->>C: 500 Error
    end

    rect rgb(220, 255, 220)
        Note over C,DB: With Retry (Check Eventually succeeds)
        C->>DB: Attempt 1
        DB-->>SVC: Timeout (wait 500ms)
        SVC->>DB: Attempt 2
        DB-->>SVC: Timeout (wait 1000ms)
        SVC->>DB: Attempt 3
        DB-->>SVC: Success Check
        SVC-->>C: 200 OK
    end
```

## Resilience4j Retry Implementation

### Basic Configuration

```java
@Configuration
public class RetryConfig {
    @Bean
    public RetryRegistry retryRegistry() {
        return RetryRegistry.of(
            RetryConfig.custom()
                .maxAttempts(3)
                .waitDuration(Duration.ofMillis(500))
                .intervalFunction(IntervalFunction.exponentialBackoff(500, 2))
                .retryExceptions(IOException.class, TimeoutException.class)
                .build()
        );
    }
}
```

### Service Usage

```java
@Service
@RequiredArgsConstructor
public class ExternalProductClient {
    private final RestTemplate restTemplate;
    private final Retry retry;

    public ProductDTO getProduct(UUID productId) {
        Supplier<ProductDTO> supplier = () -> restTemplate.getForObject(
            "http://product-service/api/products/{id}",
            ProductDTO.class,
            productId
        );

        return Decorators.ofSupplier(supplier)
            .withRetry(retry)
            .withFallback(List.of(Exception.class),
                e -> {
                    log.warn("Failed to fetch product {} after retries", productId);
                    return ProductDTO.EMPTY;
                })
            .execute();
    }
}
```

### Programmatic Retry (Spring Retry)

```java
@Service
@RequiredArgsConstructor
public class DatabaseRetryService {
    private final TransactionTemplate transactionTemplate;

    public void retryOnDeadlock(Runnable operation) {
        transactionTemplate.executeWithoutResult(status -> {
            int attempts = 0;
            while (true) {
                try {
                    operation.run();
                    return;
                } catch (DataAccessException e) {
                    if (isDeadlock(e) && attempts < 3) {
                        attempts++;
                        log.warn("Deadlock detected, retrying (attempt {})", attempts);
                        Thread.sleep(100 * attempts);
                    } else {
                        throw e;
                    }
                }
            }
        });
    }
}
```

## Backoff Strategies

### Fixed

```java
.retryExceptions(IOException.class)
// All failures wait same duration before retry
```

### Exponential

```java
.intervalFunction(IntervalFunction.exponentialBackoff(500, 2))
// Wait: 500ms, 1000ms, 2000ms, 4000ms...
```

### Exponential with Jitter

```java
// Jitter prevents "thundering herd" — all retries firing at same time
.intervalFunction(IntervalFunction.exponentialBackoff(500, 2).withJitter(0.3))
// Wait: 500ms (±150ms jitter), 1000ms, etc.
```

## What to Retry vs Not Retry

| Retry | Don't Retry |
|-------|-------------|
| Network timeout | Business logic exceptions (invalid input) |
| Connection refused (service restarting) | Authentication failures (bad credentials) |
| Database deadlock (lock conflict) | Resource not found (404) |
| 503 Service Temporarily Unavailable | Circuit breaker OPEN |
| Rate limited (429) with backoff | Non-idempotent operations (CREATE, not idempotent) |

## Key Insight

> **Only retry idempotent operations.** If your operation is not idempotent (e.g., sending an email, creating an order), retry may cause duplicate execution. Use idempotency keys or check-before-act patterns alongside retry for non-idempotent operations.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Retrying without backoff | Failed requests pile up | Always use exponential backoff |
| Retrying non-idempotent operations | Duplicate execution | Use idempotency key + conditional retry |
| Retrying with infinite attempts | Resource exhaustion | Set maxAttempts |
| Retrying all exceptions | Business exceptions retry incorrectly | Whitelist specific exceptions |
| No circuit breaker in retry | Sustained failure wastes resources | Combine with circuit breaker pattern |
