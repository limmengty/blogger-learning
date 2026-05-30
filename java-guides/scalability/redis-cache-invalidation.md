# Redis Cache Invalidation

## What It Does

Ensures cached data stays consistent with source-of-truth when the underlying data changes. Invalidates stale cache entries at the right time — not too early (wasted invalidation), not too late (stale data).

## Why It Matters

Cache invalidation is the hard part of caching:

```mermaid
flowchart LR
    subgraph Problem["X Without Proper Invalidation"]
        U1[User updates profile]
        DB1[(DB<br/>updated)]
        C1[(Cache<br/>still old)]
        U1 --> DB1
        DB1 -.->|no invalidation| C1
        U2[Other user reads] --> C1
        U2 -->|X sees stale| STALE[Stale data]
    end

    subgraph Solution["Check With Proper Invalidation"]
        U3[User updates profile]
        DB2[(DB<br/>updated)]
        C2[(Cache<br/>invalidated)]
        U3 --> DB2 --> C2
        U4[Next read] --> DB2 -->|fresh data| FRESH[Consistent]
    end

    style Problem fill:#ffcdd2
    style Solution fill:#c8e6c9
```

## Invalidation Strategies

### 1. Write-Through Invalidation (Immediate)

```java
@Service
public class ProductCacheService {
    private final RedisTemplate<String, ProductDTO> redis;
    private final ProductRepository productRepository;

    public ProductDTO updateProduct(UUID productId, UpdateProductRequest request) {
        // Write to DB
        Product updated = productRepository.update(productId, request);

        // Invalidate cache immediately
        String cacheKey = "product:" + productId;
        redis.delete(cacheKey);

        // Optionally write fresh data to cache
        redis.opsForValue().set(cacheKey, toDTO(updated), Duration.ofHours(1));

        return toDTO(updated);
    }

    public void deleteProduct(UUID productId) {
        productRepository.delete(productId);
        redis.delete("product:" + productId);
    }
}
```

### 2. Delete-On-Write (Lazy)

```java
@Service
public class CustomerCacheService {
    private final RedisTemplate<String, CustomerDTO> redis;
    private final CustomerRepository customerRepository;

    public CustomerDTO updateCustomer(UUID customerId, UpdateCustomerRequest request) {
        Customer updated = customerRepository.update(customerId, request);

        // Delete cache, don't populate yet
        // Next read will populate cache (cache Asi
        redis.delete("customer:" + customerId);

        return toDTO(updated);
    }
}
```

### 3. TTL-Based Expiration (Eventual)

```java
@Configuration
public class CacheConfig {
    @Bean
    public RedisTemplate<String, ProductDTO> productRedisTemplate() {
        RedisTemplate<String, ProductDTO> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);

        // All cache entries expire after 1 hour
        // Tradeoff: slightly stale data but simple invalidation
        template.expire(Duration.ofHours(1));

        return template;
    }
}

// Use for data that can tolerate some staleness
@Service
public class CachedProductService {
    // Product prices can be 1 hour stale, acceptable
    private static final Duration CACHE_TTL = Duration.ofHours(1);
}
```

## Event-Driven Invalidation

```java
@Service
public class ProductEventHandler {
    private final RedisTemplate<String, ProductDTO> redis;

    @EventListener
    @Async("cacheInvalidationExecutor")
    public void onProductChanged(ProductChangedEvent event) {
        String cacheKey = "product:" + event.getProductId();

        switch (event.getType()) {
            case UPDATED, DELETED -> redis.delete(cacheKey);
            case SOLD_OUT -> {
                // Invalidate related caches
                redis.delete(cacheKey);
                redis.delete("product:" + event.getProductId() + ":stock");
                redis.delete("category:" + event.getCategoryId() + ":products");
            }
        }

        log.debug("Invalidated cache for product {} due to {}",
            event.getProductId(), event.getType());
    }
}
```

## Cache Tags (Pattern-Based Invalidation)

```java
@Service
public class TaggedCacheService {
    private final RedisTemplate<String, Object> redis;
    private final RedisTemplate<String, String> tagRedis;

    public void cacheWithTags(String cacheKey, Object value,
                              String... tags) {
        redis.opsForValue().set(cacheKey, value, Duration.ofHours(1));

        // Store cacheKey under each tag
        for (String tag : tags) {
            String tagKey = "tag:" + tag;
            tagRedis.opsForSet().add(tagKey, cacheKey);
            tagRedis.expire(tagKey, Duration.ofHours(2));
        }
    }

    public void invalidateByTag(String tag) {
        String tagKey = "tag:" + tag;
        Set<String> cacheKeys = tagRedis.opsForSet().members(tagKey);

        if (cacheKeys != null) {
            redis.delete(cacheKeys);
            tagRedis.delete(tagKey);
            log.info("Invalidated {} cache entries for tag {}",
                cacheKeys.size(), tag);
        }
    }
}

// Usage
@Service
public class CategoryService {
    public List<ProductDTO> getProductsByCategory(UUID categoryId) {
        String cacheKey = "category:" + categoryId + ":products";

        // Cache products with tag for category
        List<ProductDTO> products = fetchFromDb(categoryId);
        cacheService.cacheWithTags(cacheKey, products, "category:" + categoryId);

        return products;
    }

    public void invalidateCategory(UUID categoryId) {
        cacheService.invalidateByTag("category:" + categoryId);
    }
}
```

## Distributed Invalidation

### Using Redis Pub/Sub

```java
@Service
public class DistributedCacheInvalidator {
    private final RedisMessagePublisher publisher;

    public void invalidate(String cacheKey) {
        // Publish invalidation event to all application instances
        publisher.publish(new CacheInvalidationEvent(cacheKey));
    }
}

@Component
public class CacheInvalidationSubscriber {
    private final RedisTemplate<String, Object> redis;

    @RedisMessageListener(channel = "cache:invalidation")
    public void handleInvalidation(CacheInvalidationEvent event) {
        redis.delete(event.getCacheKey());
        log.debug("Received cache invalidation: {}", event.getCacheKey());
    }
}
```

### PostgreSQL NOTIFY for Invalidation

```java
@Service
public class PostgresCacheInvalidator {
    private final JdbcTemplate jdbcTemplate;
    private final RedisTemplate<String, Object> redis;

    @Async("cacheInvalidationExecutor")
    @EventListener
    public void handleProductUpdate(ProductUpdatedEvent event) {
        // PostgreSQL NOTIFY to wake up listeners
        jdbcTemplate.execute("NOTIFY cache_invalidation, '" + event.getProductId() + "'");

        // Direct local invalidation
        redis.delete("product:" + event.getProductId());
    }
}

@Component
public class PostgresNotificationListener {
    private final JdbcTemplate jdbcTemplate;
    private final RedisTemplate<String, Object> redis;

    @PostConstruct
    public void listen() {
        ScheduledExecutorService executor = Executors.newSingleThreadScheduledExecutor();
        executor.execute(() -> {
            // listens for PostgreSQL NOTIFY
            while (!Thread.currentThread().isInterrupted()) {
                try {
                    jdbcTemplate.execute("LISTEN cache_invalidation");
                    jdbcTemplate.getDataSource().getConnection().createStatement()
                        .execute("LISTEN cache_invalidation");

                    PGConnection pgConn = jdbcTemplate.getDataSource()
                        .getConnection().unwrap(PGConnection.class);

                    PGNotification[] notifications = pgConn.getNotifications(1000);
                    if (notifications != null) {
                        for (PGNotification notif : notifications) {
                            redis.delete("product:" + notif.getParameter());
                        }
                    }
                } catch (SQLException e) {
                    log.error("Error in PostgreSQL notification listener", e);
                }
            }
        });
    }
}
```

## Consistency vs Performance Tradeoffs

| Strategy | Consistency | Performance | Use Case |
|---------|-------------|-------------|----------|
| Write-through | Best | Good | Data must be accurate |
| Delete-on-write | Best | Best (on next read) | Simpler, acceptable |
| TTL expiration | Poor | Best | Tolerate staleness |
| Event-driven | Good | Good | Multi-instance cache |
| Pub/Sub invalidation | Good | Good | Multi-instance cache |

## Monitoring Invalidation

```java
@Service
public class CacheMetrics {
    private final MeterRegistry registry;

    @EventListener
    public void onCacheHit(String key) {
        registry.counter("cache.hit", "key_prefix", extractPrefix(key)).increment();
    }

    @EventListener
    public void onCacheMiss(String key) {
        registry.counter("cache.miss", "key_prefix", extractPrefix(key)).increment();
    }

    @EventListener
    public void onInvalidation(String key) {
        registry.counter("cache.invalidation",
            "key_prefix", extractPrefix(key)).increment();
    }
}
```

## Key Insight

> **Cache invalidation is harder than cache population.** Write-through invalidation is simplest — update DB then delete cache. Accept that cache misses after invalidation are expected; cache population happens on next read. Monitor cache hit rate to catch invalidation bugs.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| No invalidation | Eventually massive staleness | Write-through or event-driven invalidation |
| Updating cache directly | Complex, error-prone | Delete-on-write simpler |
| Forgetting multi-instance | Invalidated on one node, stale on others | Use Pub/Sub or DB NOTIFY |
| Invalidating too aggressively | Cache thrashing | Batch invalidations, debounce |
| Not monitoring hit rate | Can't detect invalidation failures | Track cache hit/miss ratios |
