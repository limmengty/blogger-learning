# Cache-Aside Pattern

## What It Does

Application code checks cache first; on miss, reads from database and populates cache. On write, invalidates or updates cache. The most common caching pattern.

## When to Use

- Read-heavy data that changes infrequently (product catalogs, user preferences)
- Expensive to compute results that can be reused
- Data that benefits from latency reduction rather than throughput increase

## Why It Matters

Without caching, every read hits the database:

```mermaid
flowchart LR
    subgraph "Without Cache"
        R1[Request] --> S1[Service]
        S1 --> DB1[(DB<br/>100ms)]
        DB1 --> Resp1[Response]
    end

    subgraph "With Cache-Aside"
        R2[Request] --> S2[Service]
        S2 --> C2[(Cache<br/>1ms)]
        C2 -->|HIT| Resp2[Response]
        C2 -->|MISS| DB2[(DB)]
        DB2 -->|populate| C2
        DB2 --> Resp2b[Response]
    end

    style DB1 fill:#ffcdd2
    style C2 fill:#c8e6c9
```

## Implementation

### Read Pattern

```java
@Service
@RequiredArgsConstructor
public class ProductService {
    private final ProductRepository productRepository;
    private final RedisTemplate<String, ProductDTO> redisTemplate;
    private final Duration CACHE_TTL = Duration.ofMinutes(10);

    public Optional<ProductDTO> findById(UUID productId) {
        String cacheKey = "product:" + productId;

        // 1. Check cache
        ProductDTO cached = redisTemplate.opsForValue().get(cacheKey);
        if (cached != null) {
            return Optional.of(cached);
        }

        // 2. Cache miss — load from DB
        Optional<ProductDTO> product = productRepository.findById(productId)
            .map(this::toDTO);

        // 3. Populate cache (only if found)
        product.ifPresent(p -> redisTemplate.opsForValue()
            .set(cacheKey, p, CACHE_TTL));

        return product;
    }
}
```

### Write Pattern — Cache Invalidation

```java
@Service
@RequiredArgsConstructor
public class ProductServiceWrite {
    private final ProductRepository productRepository;
    private final RedisTemplate<String, ProductDTO> redisTemplate;

    @Transactional
    public ProductDTO updateProduct(UUID productId, UpdateProductRequest request) {
        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new ProductNotFoundException(productId));

        mapper.updateFromRequest(request, product);
        Product saved = productRepository.save(product);

        // Invalidate cache (don't update — prevents race conditions)
        redisTemplate.delete("product:" + productId);

        return toDTO(saved);
    }

    @Transactional
    public void deleteProduct(UUID productId) {
        productRepository.deleteById(productId);

        // Invalidate cache
        redisTemplate.delete("product:" + productId);
    }
}
```

### Write Pattern — Cache Update (if race conditions are acceptable)

```java
@Transactional
public ProductDTO updateProduct(UUID productId, UpdateProductRequest request) {
    Product product = productRepository.findById(productId).orElseThrow();
    mapper.updateFromRequest(request, product);
    Product saved = productRepository.save(product);

    // Update cache with fresh data
    redisTemplate.opsForValue().set("product:" + productId, toDTO(saved));

    return toDTO(saved);
}
```

## Cache Stampede Prevention

When cache expires, numerous concurrent requests all hit the DB simultaneously.

### Mutex / Single-Flight Pattern

```java
@Service
@RequiredArgsConstructor
public class ProductService {
    private final RedissonClient redisson;
    private final ProductRepository productRepository;
    private final RedisTemplate<String, ProductDTO> redisTemplate;
    private final Duration CACHE_TTL = Duration.ofMinutes(10);

    public Optional<ProductDTO> findById(UUID productId) {
        String cacheKey = "product:" + productId;

        ProductDTO cached = redisTemplate.opsForValue().get(cacheKey);
        if (cached != null) {
            return Optional.of(cached);
        }

        // Acquire distributed lock for this key
        String lockKey = "lock:product:" + productId;
        RLock lock = redisson.getLock(lockKey);

        try {
            // Double-check after acquiring lock
            cached = redisTemplate.opsForValue().get(cacheKey);
            if (cached != null) {
                return Optional.of(cached);
            }

            // Load from DB with lock held
            Optional<ProductDTO> product = productRepository.findById(productId)
                .map(this::toDTO);

            product.ifPresent(p -> redisTemplate.opsForValue()
                .set(cacheKey, p, CACHE_TTL));

            return product;
        } finally {
            if (lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }
    }
}
```

### Probabilistic Early Expiration (Stochastic Cache Refresh)

```java
public Optional<ProductDTO> findById(UUID productId) {
    String cacheKey = "product:" + productId;

    ProductDTO cached = redisTemplate.opsForValue().get(cacheKey);
    if (cached != null) {
        // Probabilistic refresh: if data is "stale enough", refresh with some probability
        if (shouldRefreshEarly(cached)) {
            // Refresh in background, don't block
            CompletableFuture.runAsync(() -> refreshCache(productId));
        }
        return Optional.of(cached);
    }
    // ... load from DB
}
```

## Common Mistakes

| Mistake | Problem | Solution |
|---------|---------|----------|
| Caching entities instead of DTOs | JPA proxy, lazy loading issues when serialized | Always cache DTOs, not entities |
| Long TTL on fast-changing data | Stale data returned | Short TTL or event-based invalidation |
| Updating cache on write | Race condition: DB updated, stale cache returned | **Invalidate** cache, don't update |
| Caching null results | Next read returns stale "not found" | Use `CACHE_NULL_VALUE` flag or 30-second TTL for nulls |
| No expiry on keys | Cache grows unbounded | Always set TTL |

## Event-Driven Cache Invalidation

```java
// When scale makes cache-aside-on-write inefficient
// Use event to invalidate instead of immediate delete

@Service
public class ProductEventListener {
    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onProductUpdated(ProductUpdatedEvent event) {
        // Don't delete immediately — batch invalidations
        invalidationTracker.track(event.getProductId());
    }
}

@Scheduled(fixedDelay = 1000)
public void flushInvalidations() {
    Set<UUID> toInvalidate = invalidationTracker.fetchAndClear();
    for (UUID productId : toInvalidate) {
        redisTemplate.delete("product:" + productId);
    }
}
```

## Key Insight

> **Invalidate, don't update.** Cache-aside works because the database is the source of truth. On write: delete the cache key, don't overwrite it. The next read repopulates with fresh data. Updating cache on write opens you to race conditions where cache contains stale data.

## Comparison: Cache-Aside vs Write-Through vs Read-Through

| Aspect | Cache-Aside | Write-Through | Read-Through |
|--------|-------------|--------------|-------------|
| Cache on read miss | Check Populate manually | Check Automatic | Check Automatic |
| Cache on write | X (invalidate) | Check Write to cache + DB | X |
| Complexity | Medium | Low | Low |
| Data freshness | Good (invalidated) | Excellent | Fair |
| Write perf impact | Low | Higher (2 writes) | N/A |
| Use when | Read-heavy, stale tolerable | Write-heavy, fresh required | Simple workloads |
