# Concurrency Patterns in Java

## What It Does

Time-tested patterns for managing concurrent access to shared state. These patterns help avoid race conditions, deadlocks, and thread contention while keeping code maintainable.

## Why It Matters

Concurrency bugs are among the hardest to debug because they're non-deterministic:

```mermaid
flowchart TB
    subgraph Problems["X Without Concurrency Patterns"]
        RA[Thread A reads x] --> RB[Thread B modifies x]
        RB --> SA[Thread A uses stale x]
        RA -.->|Race condition| RC

        L1A[Thread A locks R1] --> L2B[Thread B locks R2]
        L2B --> L1B[Thread A tries R2<br/>blocked]
        L1B --> L2A[Thread B tries R1<br/>blocked]
        L1A -.->|Deadlock| DL
    end

    subgraph Solutions["Check With Concurrency Patterns"]
        PC[Predictable concurrent access]
        RC2[Race conditions prevented]
        ND[No deadlocks<br/>(or detected early)]
    end

    style Problems fill:#ffcdd2
    style Solutions fill:#c8e6c9
```

## Immutable Objects (Best Pattern)

```java
// ImmutableOrder - thread-safe by design
public final class Order {
    private final UUID orderId;
    private final UUID customerId;
    private final List<OrderLine> lines;
    private final Money totalAmount;
    private final OrderStatus status;

    // No setters - state never changes after construction
    public Order(UUID orderId, UUID customerId, List<OrderLine> lines,
                 Money totalAmount, OrderStatus status) {
        this.orderId = orderId;
        this.customerId = customerId;
        this.lines = List.copyOf(lines);  // Defensive copy
        this.totalAmount = totalAmount;
        this.status = status;
    }

    // To "modify", create new instance
    public Order withStatus(OrderStatus newStatus) {
        return new Order(orderId, customerId, lines, totalAmount, newStatus);
    }
}

// Usage: Safe to share across threads
public class OrderService {
    private final Order originalOrder = new Order(...);

    // This is safe - originalOrder never changes
    public Order getOrder() {
        return originalOrder;
    }
}
```

## Thread-Local Storage

```java
@Service
public class RequestContextService {
    private static final ThreadLocal<RequestContext> contextHolder = new ThreadLocal<>();

    public static void setContext(RequestContext context) {
        contextHolder.set(context);
    }

    public static RequestContext getContext() {
        return contextHolder.get();
    }

    public static void clear() {
        contextHolder.remove();
    }

    // For use with CompletableFuture (threads are reused)
    @Async
    public CompletableFuture<Void> processAsync(UUID orderId) {
        RequestContext context = getContext();  // Capture
        return CompletableFuture.runAsync(() -> {
            setContext(context);  // Restore in new thread
            processOrder(orderId);
        });
    }
}

// Request filter
@WebFilter
public class RequestContextFilter {
    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) {
        try {
            HttpServletRequest request = (HttpServletRequest) req;
            RequestContext context = new RequestContext(
                request.getHeader("X-Request-Id"),
                request.getHeader("X-User-Id")
            );
            RequestContextService.setContext(context);
            chain.doFilter(req, res);
        } finally {
            RequestContextService.clear();
        }
    }
}
```

## Producer-Consumer with BlockingQueue

```java
@Service
public class OrderProcessor {
    private final BlockingQueue<Order> queue = new LinkedBlockingQueue<>(1000);
    private final ExecutorService executor = Executors.newFixedThreadPool(4);

    public void submitOrder(Order order) {
        boolean added = queue.offer(order, 5, TimeUnit.SECONDS);
        if (!added) {
            throw new QueueFullException("Consumer can't keep up");
        }
    }

    @PostConstruct
    public void startProcessing() {
        for (int i = 0; i < 4; i++) {
            executor.submit(this::processOrders);
        }
    }

    private void processOrders() {
        while (!Thread.currentThread().isInterrupted()) {
            try {
                Order order = queue.poll(1, TimeUnit.SECONDS);
                if (order != null) {
                    processOrder(order);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                break;
            }
        }
    }
}
```

## Read-Write Lock for Read-Heavy Workloads

```java
@Service
public class CachedProductService {
    private final Map<UUID, Product> cache = new ConcurrentHashMap<>();
    private final ReadWriteLock rwLock = new ReentrantReadWriteLock();
    private final Lock readLock = rwLock.readLock();
    private final Lock writeLock = rwLock.writeLock();

    public Product getProduct(UUID id) {
        readLock.lock();
        try {
            return cache.get(id);
        } finally {
            readLock.unlock();
        }
    }

    public void updateProduct(Product product) {
        writeLock.lock();
        try {
            cache.put(product.getId(), product);
        } finally {
            writeLock.unlock();
        }
    }

    // Concurrent reads, exclusive write
    // Multiple readers can proceed simultaneously if no writer
}
```

## Stamped Lock (Optimistic Read)

```java
@Service
public class OptimisticProductService {
    private final Map<UUID, Product> cache = new ConcurrentHashMap<>();
    private final StampedLock lock = new StampedLock();

    public Product getProduct(UUID id) {
        long stamp = lock.tryOptimisticRead();
        Product product = cache.get(id);

        if (lock.validate(stamp)) {
            return product;  // No write occurred during read
        }

        // Failed optimistic read - upgrade to read lock
        stamp = lock.readLock();
        try {
            return cache.get(id);
        } finally {
            lock.unlockRead(stamp);
        }
    }

    public void updateProduct(Product product) {
        long stamp = lock.writeLock();
        try {
            cache.put(product.getId(), product);
        } finally {
            lock.unlockWrite(stamp);
        }
    }
}
```

## Semaphore for Rate Limiting

```java
@Service
public class RateLimitedService {
    private final Semaphore semaphore = new Semaphore(100);  // 100 concurrent

    public void doAction() {
        boolean acquired = semaphore.tryAcquire(5, TimeUnit.SECONDS);
        if (!acquired) {
            throw new ServiceOverloadedException("Too many concurrent requests");
        }

        try {
            doActualWork();
        } finally {
            semaphore.release();
        }
    }
}
```

## CountDownLatch for Coordination

```java
@Service
public class BatchOrderProcessor {
    private final ExecutorService executor = Executors.newFixedThreadPool(10);

    public BatchResult processBatch(List<Order> orders) {
        CountDownLatch latch = new CountDownLatch(orders.size());
        List<ProcessResult> results = Collections.synchronizedList(new ArrayList<>());

        for (Order order : orders) {
            executor.submit(() -> {
                try {
                    results.add(processOrder(order));
                } finally {
                    latch.countDown();
                }
            });
        }

        try {
            // Wait for all orders to complete (max 60 seconds)
            boolean completed = latch.await(60, TimeUnit.SECONDS);
            if (!completed) {
                throw new BatchTimeoutException("Batch processing timed out");
            }
            return new BatchResult(results);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new BatchInterruptedException(e);
        }
    }
}
```

## Phaser for Barrier Synchronization

```java
@Service
public class MultiPhaseOrderProcessor {
    private final Phaser phaser = new Phaser(3);  // 3 participants

    public Order processOrderPhased(Order order) {
        // Phase 1: Validate inventory
       phaser.register();
        CompletableFuture.runAsync(this::validateInventory, executor)
            .whenComplete((r, e) -> phaser.arriveAndAwaitAdvance());

        // Phase 2: Calculate pricing
        phaser.register();
        CompletableFuture.runAsync(this::calculatePricing, executor)
            .whenComplete((r, e) -> phaser.arriveAndAwaitAdvance());

        // Phase 3: Reserve credit
        phaser.register();
        CompletableFuture.runAsync(this::reserveCredit, executor)
            .whenComplete((r, e) -> phaser.arriveAndAwaitAdvance());

        // All phases complete
        phaser.arriveAndDeregister();
        return finalizedOrder;
    }
}
```

## Key Insight

> **Prefer immutable objects, then thread-local, then synchronized collections, then explicit locks.** Immutable objects eliminate entire classes of concurrency bugs. When you need shared mutable state, use the simplest mechanism that works — synchronize only what you must.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Shared mutable state | Race conditions everywhere | Make objects immutable |
| synchronized everywhere | Performance bottleneck | Use concurrent collections |
| Lock ordering violations | Deadlock | Always lock in consistent order |
| Not handling InterruptedException | Resources leaked | Restore interrupt status |
| Thread.yield() for synchronization | Non-deterministic | Use proper coordination |
