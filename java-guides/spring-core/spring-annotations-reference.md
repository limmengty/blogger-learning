# Spring Core Annotations Reference

## What Each Annotation Does

Core Spring annotations every enterprise Java developer should know — organized by purpose.

## Transaction Management

| Annotation | What It Does | Key Config |
|-----------|--------------|------------|
| `@Transactional(readOnly = true)` | Class-level default for reads; override for writes | Place on service class |
| `@Transactional` | Default propagation (`REQUIRED`) — joins caller tx or creates new | Use on write methods |
| `@Transactional(propagation = REQUIRES_NEW)` | Always creates new transaction, independent of caller | Use when method must commit separately |
| `@Transactional(noRollbackFor = ValidationException.class)` | Don't rollback on specific exception | Use for validation that shouldn't trigger rollback |

```java
@Service
@Transactional(readOnly = true)
public class OrderService {
    // All reads — no tx overhead, slight DB optimization
    public Order findById(UUID id) { ... }

    @Transactional  // Override for writes
    public Order createOrder(CreateOrderRequest req) {
        ...
    }
}
```

### Transaction Pitfalls

| Pitfall | Problem | Solution |
|---------|---------|---------|
| Private method | Proxy can't intercept — tx ignored | Call through injected proxy |
| Self-invocation | `this.method()` bypasses proxy | Use `ApplicationContext.getBean()` or inject self |
| Checked exception rollback | Default rolls back on unchecked only | Declare `rollbackFor = Exception.class` |
| `readOnly = true` on writes | Hibernate ignores flush mode, causes stale data | Split service or use `readOnly = false` on write method |

## Event Listeners

| Annotation | What It Does | Key Config |
|-----------|--------------|------------|
| `@TransactionalEventListener(phase = AFTER_COMMIT)` | Fire handler only after tx commits | Use for DB-dependent side effects |
| `@TransactionalEventListener(phase = BEFORE_COMMIT)` | Fire before tx commits | Rarely used — most side effects need AFTER_COMMIT |
| `@Async("namedExecutor")` | Run in separate thread pool | Must configure thread pool executor bean |

```java
// Correct: listener fires only after tx commits
@Async("eventExecutor")
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onOrderCreated(OrderCreatedEvent event) {
    // DB transaction committed before this runs
}
```

## Caching

| Annotation | What It Does | Key Config |
|-----------|--------------|------------|
| `@Cacheable(key = "#id")` | Cache method result in Redis/local | `unless = "#result == null"` to skip nulls |
| `@CachePut(key = "#result.id()")` | Always execute, update cache | Use after `@Transactional` write methods |
| `@CacheEvict(key = "#id")` | Remove entry after mutation | `allEntries = true` to clear entire cache |
| `@CacheConfig(cacheNames = "products")` | Class-level defaults | Reduces repetition on methods |

```java
@Service
@CacheConfig(cacheNames = "products")
public class ProductService {
    @Cacheable(key = "#productId", unless = "#result == null")
    public ProductDTO findById(UUID productId) { ... }

    @CachePut(key = "#result.id()")
    @Transactional
    public ProductDTO createProduct(CreateProductRequest req) { ... }

    @CacheEvict(key = "#productId")
    @Transactional
    public void deleteProduct(UUID productId) { ... }
}
```

## Security

| Annotation | What It Does | Key Config |
|-----------|--------------|------------|
| `@PreAuthorize("hasRole('ADMIN')")` | Check role before method executes | `prePostEnabled = true` in config |
| `@PreAuthorize("#orderId.toString() == authentication.name")` | SpEL with method param access | Row-level security |
| `@PostAuthorize("returnObject.createdBy == authentication.name")` | Check after method returns | Use for ownership verification |
| `@Secured({"ROLE_ADMIN"})` | Pre-Java-8 style role check | Legacy, prefer `@PreAuthorize` |

```java
@PreAuthorize("#orderId.toString() == authentication.name or hasRole('ADMIN')")
public OrderDTO getOrderForOwner(UUID orderId) { ... }
```

## Validation

| Annotation | What It Does | Key Config |
|-----------|--------------|------------|
| `@Validated` | Enable method-level validation | Place on `@RestController` class |
| `@Valid` | Trigger `Validator` on method param | Use on `@RequestBody` params |
| `@Min`, `@Max` | Numeric range validation | `message` for custom error |
| `@NotNull` / `@NotBlank` | Null/empty checks | Use on DTO fields |

## Configuration

| Annotation | What It Does | Key Config |
|-----------|--------------|------------|
| `@ConfigurationProperties(prefix = "app")` | Type-safe config binding | Combine with `@EnableConfigurationProperties` |
| `@AutoConfigureBefore(X.class)` | Ensure this config runs before X | Use in auto-configuration modules |
| `@ConditionalOnBean(DataSource.class)` | Only create bean if DataSource present | Compose with others for fine-grained conditions |

## Key Insight

> `@Transactional(readOnly = true)` at class level is a best practice — it signals intent and slightly optimizes Hibernate's flush mode. Always override explicitly on write methods.

## Async Execution

```java
@Configuration
public class AsyncConfig {
    @Bean("eventExecutor")
    public ExecutorService eventExecutor() {
        return Executors.newFixedThreadPool(4, new ThreadFactory() {
            private final AtomicInteger i = new AtomicInteger(1);
            public Thread newThread(Runnable r) {
                return new Thread(r, "event-" + i.getAndIncrement());
            }
        });
    }
}

// Usage
@Async("eventExecutor")
public void sendEmailAsync(Order ConfirmationEmail email) { ... }
```

## Quick Decision Guide

| Scenario | Annotation |
|---------|------------|
| Side effect must follow DB commit | `@TransactionalEventListener(AFTER_COMMIT)` |
| Cache result, skip nulls | `@Cacheable(key = "#id", unless = "#result == null")` |
| Method needs its own tx | `@Transactional(propagation = REQUIRES_NEW)` |
| Run in background thread | `@Async("namedExecutor")` |
| Method-level security | `@PreAuthorize("hasRole('ADMIN')")` |
| Batch flush after write | `@Transactional` + explicit `flush()` in repository |
