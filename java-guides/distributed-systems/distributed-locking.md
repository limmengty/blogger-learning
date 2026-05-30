# Distributed Locking

## What It Does

Coordinated mutual exclusion across multiple JVM processes using shared storage (Redis, PostgreSQL, ZooKeeper) to prevent race conditions on shared resources.

## When to Use

- Inventory deductions where two concurrent requests must not both succeed
- Idempotency keys that need distributed deduplication
- Leader election in active-standby setups
- Prevent double-processing in distributed job schedulers

## Why It Matters

Single-JVM locks (`synchronized`, `ReentrantLock`) only protect within one process. In a microservices environment with 10+ replicas, requests execute concurrently across JVMs — a local lock is useless.

```mermaid
flowchart TB
    subgraph JVM1["JVM Instance 1"]
        T1[T1: Thread A]
    end
    subgraph JVM2["JVM Instance 2"]
        T2[T2: Thread A]
    end
    subgraph JVM3["JVM Instance 3"]
        T3[T3: Thread A]
    end

    subgraph Shared["Shared Resource"]
        DB[(Database<br/>Inventory Table)]
        Redis[(Redis<br/>Distributed Lock)]
    end

    T1 -.->|X Local lock only| Redis
    T2 -.->|X Local lock only| Redis
    T3 -.->|Check Distributed lock works| Redis
    Redis -->|coordinates| DB

    T1 -.->|X Can't see| T2
    T2 -.->|X Can't see| T3

    style JVM1 fill:#ffcdd2
    style JVM2 fill:#ffcdd2
    style JVM3 fill:#c8e6c9
    style Shared fill:#e3f2fd
```

## Redis-Based Distributed Lock (Redisson)

```java
@Service
public class InventoryService {
    private final RedissonClient redisson;
    private final ProductRepository productRepository;

    public void decrementStock(UUID productId, int quantity) {
        String lockKey = "lock:inventory:" + productId;
        RLock lock = redisson.getLock(lockKey);

        boolean acquired = false;
        try {
            // Wait up to 5 seconds, hold lock for 30 seconds
            acquired = lock.tryLock(5, 30, TimeUnit.SECONDS);

            if (!acquired) {
                throw new ResourceBusyException("Could not acquire lock for product: " + productId);
            }

            Product product = productRepository.findById(productId)
                .orElseThrow(() -> new ProductNotFoundException(productId));

            if (product.getStock() < quantity) {
                throw new InsufficientStockException(productId);
            }

            product.decrementStock(quantity);
            productRepository.save(product);

        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Lock acquisition interrupted", e);
        } finally {
            if (acquired && lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }
    }
}
```

## PostgreSQL-Based Lock ( Advisory Lock)

```java
@Service
public class OrderProcessingService {
    private final JdbcTemplate jdbcTemplate;
    private final OrderRepository orderRepository;

    @Transactional
    public void cancelOrder(UUID orderId) {
        // Acquire PostgreSQL advisory lock keyed to orderId
        Long lockId = orderId.getMostSignificantBits() ^ orderId.getLeastSignificantBits();

        Boolean acquired = jdbcTemplate.execute(conn -> {
            // try_advisory_xact_lock: non-blocking within transaction
            return conn.prepareStatement("SELECT try_advisory_xact_lock(?)")
                .executeQuery().next();
        });

        if (!Boolean.TRUE.equals(acquired)) {
            throw new ResourceBusyException("Order " + orderId + " is being processed by another transaction");
        }

        Optional<Order> orderOpt = orderRepository.findById(orderId);
        if (orderOpt.isEmpty()) {
            throw new OrderNotFoundException(orderId);
        }

        Order order = orderOpt.get();
        order.transitionTo(OrderState.CANCELLED);
        orderRepository.save(order);
    }
}
```

## Lock Design Patterns

### 1. Lock Lease /自动续期

Locks held too long block progress; locks held too short may expire mid-operation. Use lease-based expiration with automatic renewal for long operations.

```java
// Redisson: lock is automatically released after leaseTime
// If operation exceeds leaseTime, lock expires — another process can acquire
RLock lock = redisson.getLock(lockKey);
// Wait time: how long to wait to acquire
// Lease time: how long until auto-release (even if still running)
lock.tryLock(10, 30, TimeUnit.SECONDS); // wait 10s, hold for 30s max

// For long operations: use lock.renewLock() in background thread
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
scheduler.scheduleAtFixedRate(() -> {
    if (lock.isHeldByCurrentThread()) {
        lock.renewLock(); // Extend lease while operation in progress
    }
}, 0, 10, TimeUnit.SECONDS);
```

### 2. Multi-Key Locking (Totally Ordered Lock Acquisition)

When you need to lock multiple resources, acquire them in deterministic order to prevent deadlocks.

```java
public void transferFunds(UUID fromAccountId, UUID toAccountId, BigDecimal amount) {
    // Sort by ID to ensure consistent lock ordering (prevents deadlock)
    List<UUID> orderedIds = List.of(fromAccountId, toAccountId).stream()
        .sorted(Comparator.comparing(UUID::toString))
        .toList();

    List<RLock> acquiredLocks = new ArrayList<>();
    try {
        for (UUID accountId : orderedIds) {
            RLock lock = redisson.getLock("lock:account:" + accountId);
            if (!lock.tryLock(10, 30, TimeUnit.SECONDS)) {
                throw new ResourceBusyException("Could not acquire lock for account: " + accountId);
            }
            acquiredLocks.add(lock);
        }

        // Both accounts locked — perform transfer
        performAtomicTransfer(fromAccountId, toAccountId, amount);

    } finally {
        // Release in reverse order
        for (int i = acquiredLocks.size() - 1; i >= 0; i--) {
            RLock lock = acquiredLocks.get(i);
            if (lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }
    }
}
```

### 3. Redisson ReadWriteLock

```java
public class ConfigService {
    private final RedissonClient redisson;
    private final Map<String, String> localCache = new ConcurrentHashMap<>();

    public String getConfig(String key) {
        // Multiple readers can hold read lock simultaneously
        RReadWriteLock rwLock = redisson.getReadWriteLock("config:rw");
        RLock readLock = rwLock.readLock();

        readLock.lock();
        try {
            if (localCache.containsKey(key)) {
                return localCache.get(key);
            }
        } finally {
            readLock.unlock();
        }
        return null;
    }

    public void updateConfig(String key, String value) {
        RReadWriteLock rwLock = redisson.getReadWriteLock("config:rw");
        RLock writeLock = rwLock.writeLock();

        writeLock.lock();
        try {
            localCache.put(key, value);
            // Persist to DB or config server
        } finally {
            writeLock.unlock();
        }
    }
}
```

## Comparison: Lock Implementations

| Aspect | Redis (Redisson) | PostgreSQL Advisory | Zookeeper |
|--------|-----------------|---------------------|-----------|
| **Speed** | Very fast (ms) | Fast (ms) | Slower (100ms+) |
| **Durability** | None (in-memory) | ACID compliant | CP (consensus required) |
| **TTL + Renewal** | Yes (lease) | No auto-expiry | Ephemeral nodes |
| **Transparency** | Single entry point | Works within DB connection | HeavyJar dependency |
| **Best for** | Cache locks, leader election | Within-DB coordination | Distributed coordination (CP) |

## Pitfalls

| Pitfall | Problem | Solution |
|---------|---------|---------|
| Lock not released on exception | Dead lock key: stale locks block forever | Always `finally { unlock() }` |
| Lock expires mid-operation | Another process acquires lock, double-executes | Use long lease + renewal thread |
| Lock held too long | Throughput collapses | Keep critical sections small (< 100ms) |
| No timeout on acquisition | Indefinite wait spikes latency under contention | Always use `tryLock()` with timeout |
| Lock granularity too coarse | Lock contention kills parallelism | Fine-grained locks (per-entity, per-shard) |

## Real-World: Distributed Idempotency Lock

```java
@Service
public class IdempotentPaymentService {
    private final RedissonClient redisson;
    private final PaymentRepository paymentRepository;

    public PaymentResult processPayment(UUID paymentId, PaymentRequest request) {
        String lockKey = "lock:payment:" + paymentId;
        RLock lock = redisson.getLock(lockKey);

        boolean acquired = false;
        try {
            acquired = lock.tryLock(5, 30, TimeUnit.SECONDS);
            if (!acquired) {
                throw new ResourceBusyException("Payment " + paymentId + " is being processed");
            }

            // Idempotency check under lock
            return paymentRepository.findByIdempotencyKey(request.idempotencyKey())
                .map(existing -> existing.getResult())  // Return cached result
                .orElseGet(() -> executeAndPersist(paymentId, request));

        } finally {
            if (acquired) {
                lock.unlock();
            }
        }
    }
}
```

## Key Insight

> **Always lock before checking**. Without an atomic check-then-act, TOCTOU (time-of-check-to-time-of-use) race conditions still occur:
> ```java
> // WRONG: check and act not atomic
> if (inventory.getStock() >= quantity) { // Thread A checks
>     // Thread B also checks, both see sufficient stock
>     inventory.decrementStock(quantity);  // Both decrement → oversold
> }
>
> // RIGHT: check-then-act inside critical section
> lock.lock();
> try {
>     if (inventory.getStock() >= quantity) {
>         inventory.decrementStock(quantity);
>     }
> } finally { lock.unlock(); }
> ```

## Related Patterns

- **Idempotency** (`api-idempotency.md`): Application-level deduplication
- **ReadWriteLock** for cached configs
- **Leader Election** via Redisson `RedissonLock`
