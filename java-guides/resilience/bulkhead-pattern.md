# Bulkhead Pattern

## What It Does

Isolates failing dependencies using separate thread pools or connection pools. One slow/failing dependency can't exhaust resources for all other dependencies.

## Why It Matters

Without bulkheads, one misbehaving dependency exhausts shared resources:

```
Without bulkhead:
Request → Product Service (healthy) → Thread pool 10/10
Request → Payment Service (100ms timeout) → ALL threads waiting
Request → Order Service → Thread pool exhausted → service C fails too

With bulkhead:
Product Service   → pool-A (10 threads) → isolated
Payment Service   → pool-B (5 threads)   → only payment fails
Order Service     → pool-C (10 threads)  → isolated, still OK
```

## Resilience4j Bulkhead Implementation

### Thread Pool Bulkhead (for async calls)

```java
@Configuration
public class BulkheadConfig {
    @Bean
    public BulkheadRegistry bulkheadRegistry() {
        return BulkheadRegistry.of(
            BulkheadConfig.custom()
                .maxConcurrentCalls(10)       // Max parallel calls
                .maxDuration(Duration.ofSeconds(30))  // Max wait for permit
                .build()
        );
    }

    @Bean("paymentBulkhead")
    public Bulkhead paymentBulkhead(BulkheadRegistry registry) {
        return registry.bulkhead("payment");
    }

    @Bean("productBulkhead")
    public Bulkhead productBulkhead(BulkheadRegistry registry) {
        return registry.bulkhead("product");
    }
}
```

### Service Usage

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final RestTemplate paymentRestTemplate;
    private final RestTemplate productRestTemplate;
    private final Bulkhead paymentBulkhead;
    private final Bulkhead productBulkhead;

    public OrderDTO createOrder(CreateOrderRequest request) {
        // Product calls — isolated pool
        Supplier<ProductDTO> productCall = () ->
            productBulkhead.executeSupplier(() ->
                productRestTemplate.getForObject(
                    "http://product-service/api/products/{id}",
                    ProductDTO.class, request.getProductId()));

        // Payment calls — different isolated pool
        Supplier<PaymentResult> paymentCall = () ->
            paymentBulkhead.executeSupplier(() ->
                paymentRestTemplate.postForObject(
                    "http://payment-service/api/charge",
                    request, PaymentResult.class));

        CompletableFuture<ProductDTO> productFuture =
            CompletableFuture.supplyAsync(productCall);
        CompletableFuture<PaymentResult> paymentFuture =
            CompletableFuture.supplyAsync(paymentCall);

        return combineResults(productFuture, paymentFuture);
    }
}
```

## Semaphore Bulkhead (Sync Calls)

```java
@Service
public class CreditCheckService {
    // Semaphore approach for sync blocking calls
    private final Semaphore semaphore = new Semaphore(5);  // Max 5 concurrent

    public CreditScore check(UUID customerId) {
        boolean acquired = semaphore.tryAcquire(5, TimeUnit.SECONDS);
        if (!acquired) {
            throw new ServiceUnavailableException("Credit check service busy");
        }

        try {
            return externalCreditService.check(customerId);
        } finally {
            semaphore.release();
        }
    }
}
```

## Why Semaphore vs Thread Pool

| Mechanism | When to Use |
|-----------|-------------|
| Thread Pool Bulkhead | Async operations (CompletableFuture, reactive) |
| Semaphore Bulkhead | Sync blocking calls (blocking I/O libraries) |

## Isolation by Dependency Type

```java
@Service
public class MultiDependencyService {
    // Each dependency gets its own bounded pool
    private final ExecutorService productPool =
        Executors.newFixedThreadPool(10, namedThread("product-pool"));
    private final ExecutorService paymentPool =
        Executors.newFixedThreadPool(5, namedThread("payment-pool"));
    private final ExecutorService inventoryPool =
        Executors.newFixedThreadPool(10, namedThread("inventory-pool"));

    private final BulkheadRegistry registry;

    @PostConstruct
    public void initBulkheads() {
        registry = BulkheadRegistry.of(
            BulkheadConfig.custom()
                .maxConcurrentCalls(5)
                .build(),
            io.github.resilience4j.bulkhead.BulkheadConfig.custom()
                .maxConcurrentCalls(10)
                .build()
        );
    }

    // Use specific bulkhead per dependency
    public CompletableFuture<Product> getProduct(UUID id) {
        return bulkhead("product").execute(() -> productClient.get(id));
    }
}
```

## Key Insight

> **Bulkhead keeps one dependency's failure from becoming all-dependencies failure.** If you have 5 external dependencies and one goes down, with bulkheads: that one shows errors, the other 4 continue normally. Without bulkheads: all 5 queues，塞满 shared thread pool → total outage.

## Comparison with Circuit Breaker

| Aspect | Bulkhead | Circuit Breaker |
|--------|---------|----------------|
| Purpose | Resource isolation | Failure detection + fast fail |
| Mechanism | Bounded pool prevents exhaustion | Trips after failure threshold |
| Behavior when failing | Requests wait for permit | Requests fail immediately |
| Recovery | Permits available when load drops | Half-open probes recovery |
| Use together? | Yes — bulkhead handles overflow, circuit breaker prevents repeated calls |

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Single pool for all deps | One slow dep exhausts all threads | Separate pools per dep |
| Pool too large |资源浪费, delays on overload visible | Match to actual capacity |
| Pool too small | False failures (permits unavailable) | Load test to find right size |
| No monitoring | Disconnected pool problems visible only under load | Metrics per bulkhead |
