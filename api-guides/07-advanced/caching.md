# Caching Strategies for APIs

## What It Does

Caching stores responses to avoid recomputing data on every request. Used correctly, it dramatically reduces database load and latency. Spring supports response caching via annotations and Redis for distributed caching.

## Cache Architecture

```mermaid
graph TD
    A["Client Request"] --> B{"Cache Hit?"}
    B -->|Yes| C["Return cached response<br/>~1ms"]
    B -->|No| D["Query Database"]
    D --> E["Store in Cache"]
    E --> F["Return response<br/>~50ms"]
    C --> G["Response"]
    F --> G

    subgraph "Cache Stores"
        H["HTTP Cache<br/>(Browser/CDN)"]
        I["Application Cache<br/>(Redis/Memcached)"]
        J["Database Query Cache<br/>(Hibernate 2nd Level)"]
    end
```

## HTTP Caching (ETag / Last-Modified)

```java
@GetMapping("/api/products/{id}")
public ResponseEntity<ProductDto> getProduct(@PathVariable Long id) {
    Product product = productRepository.findById(id)
        .orElseThrow(() -> new ProductNotFoundException(id));

    String eTag = "\"" + product.getVersion() + "\"";
    ProductDto dto = toDto(product);

    return ResponseEntity.ok()
        .eTag(eTag)
        .body(dto);
}
```

```java
@GetMapping("/api/products/{id}")
public ResponseEntity<ProductDto> getProduct(
        @PathVariable Long id,
        @RequestHeader(value = "If-None-Match", required = false) String ifNoneMatch) {

    return productRepository.findById(id)
        .map(product -> {
            String eTag = "\"" + product.getVersion() + "\"";
            if (eTag.equals(ifNoneMatch)) {
                return ResponseEntity.status(HttpStatus.NOT_MODIFIED).build();
            }
            return ResponseEntity.ok()
                .eTag(eTag)
                .lastModified(product.getUpdatedAt().toEpochMilli())
                .body(toDto(product));
        })
        .orElseThrow(() -> new ProductNotFoundException(id));
}
```

## Spring Cache Abstraction (@Cacheable)

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new GenericJackson2JsonRedisSerializer()));

        return RedisCacheManager.builder(factory)
            .cacheDefaults(config)
            .withCacheConfiguration("products",
                config.entryTtl(Duration.ofMinutes(5)))
            .withCacheConfiguration("customers",
                config.entryTtl(Duration.ofMinutes(15)))
            .build();
    }
}
```

```java
@Service
public class ProductService {

    @Cacheable(value = "products", key = "#id", unless = "#result == null")
    public Optional<ProductDto> findById(Long id) {
        return productRepository.findById(id).map(this::toDto);
    }

    @Cacheable(value = "products", key = "'category:' + #category", unless = "#result.isEmpty()")
    public List<ProductDto> findByCategory(String category) {
        return productRepository.findByCategory(category).stream()
            .map(this::toDto)
            .toList();
    }

    @CacheEvict(value = "products", key = "#id")
    public void updateProduct(Long id, UpdateProductRequest request) {
        // Cache for this product is invalidated
    }

    @CacheEvict(value = "products", allEntries = true)
    public void deleteProduct(Long id) {
        // Clears all product caches (use sparingly)
    }
}
```

## Cache-Aside Pattern

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final Cache cache;  // Redis

    public Optional<OrderDto> findById(UUID id) {
        String cacheKey = "order:" + id;

        // Try cache first
        OrderDto cached = cache.get(cacheKey, OrderDto.class);
        if (cached != null) {
            return Optional.of(cached);
        }

        // Miss → query database
        return orderRepository.findById(id)
            .map(order -> {
                OrderDto dto = toDto(order);
                cache.put(cacheKey, dto, Duration.ofMinutes(10));
                return dto;
            });
    }

    @Transactional
    public OrderDto createOrder(CreateOrderRequest request) {
        Order order = new Order(request.customerEmail(), "PENDING");
        order.setTotalAmount(request.totalAmount());
        order = orderRepository.save(order);  // Direct repository call — no self-invocation

        OrderDto dto = toDto(order);

        // Defer cache write until AFTER transaction commits.
        // If transaction rolls back, we don't cache uncommitted data.
        TransactionSynchronizationManager.registerSynchronization(
            new TransactionSynchronization() {
                @Override
                public void afterCommit() {
                    cache.put("order:" + order.getId(), dto, Duration.ofMinutes(10));
                }
            }
        );

        return dto;
    }

    @Transactional
    public void cancelOrder(UUID id) {
        Order order = orderRepository.findById(id)
            .orElseThrow(() -> new OrderNotFoundException(id));
        order.setStatus("CANCELLED");
        orderRepository.save(order);

        // Evict immediately — stale data in cache is worse than a miss
        cache.evict("order:" + id);
    }
}
```

## Cache Invalidation Strategies

| Strategy | When to Use | Implementation |
|---|---|---|
| TTL expiration | Data changes frequently | `entryTtl(Duration.ofMinutes(5))` |
| Write-through | Update cache on every write | Write to cache inside transaction |
| Write-behind | Async cache update after write | Publish event, update cache async |
| Explicit invalidation | Cache-aside reads | Invalidate on update/delete |

## Key Insight

> **Cache-aside is the most common pattern: read from cache first, fall back to DB, populate cache.** Never cache data that changes more frequently than the cache TTL. For critical financial data, invalidate explicitly on update rather than relying on TTL.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Caching without TTL | Stale data forever | Always set TTL |
| Caching user-specific data in shared cache | Data leakage | Partition by user ID |
| Caching mutable financial data | Stale balances, wrong charges | Don't cache, or invalidate on every update |
| Cache miss on hot data | Thundering herd | Use cache warming or probabilistic early expiration |
| Serializing entities to cache | Lazy loading breaks | Cache DTOs, not entities |

## Docs

- [Spring Caching](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#io.caching)
- [Redis Cache](https://docs.spring.io/spring-data/redis/reference/caching.html)
- [HTTP Caching - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
- [Java Guides: Cache-Aside Pattern](https://github.com/mengty/mengt.github.io/blob/main/java-guides/scalability/cache-aside-pattern.md)
