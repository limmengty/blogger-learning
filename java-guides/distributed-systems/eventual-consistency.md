# Eventual Consistency

## What It Does

A consistency model where updates propagate to all replicas eventually — not immediately. Readers may see stale data temporarily, but the system guarantees convergence once writes stop.

## Why It Matters

Strong consistency (reads block until all replicas agree) is expensive and not always required. Most systems can tolerate temporary staleness:

| Business Operation | Can Tolerate Staleness? |
|-------------------|----------------------|
| Bank account balance | No — financial accuracy required |
| Product prices | Yes — a few seconds lag acceptable |
| Order status | No — but read model staleness is fine |
| Social media likes | Yes — approximate is fine |

Strong consistency scales poorly — pick the right model per operation.

## Consistency Spectrum

```mermaid
flowchart LR
    subgraph Strong["Strong Consistency"]
        ACID["ACID Transactions"]
        Sync["Synchronous Replication"]
        LW["Reads always see latest write"]
        HL["Higher latency"]
        LA["Lower availability"]
    end

    subgraph Eventual["Eventual Consistency"]
        BASE["BASE Systems"]
        Async["Asynchronous Replication"]
        SD["Reads may see stale data"]
        LL["Lower latency"]
        HA["Higher availability"]
    end

    Strong <-->|Trade-off| Eventual

    style Strong fill:#ffcdd2
    style Eventual fill:#c8e6c9
```

## Implementing Eventual Consistency

### Asynchronous Read Model Updates

```java
// Event handler updates read model after entity committed
@Service
public class OrderProjectionHandler {
    private final OrderReadModelRepository readModelRepository;

    @TransactionalEventListener(phase = AFTER_COMMIT)
    @Async("projectionExecutor")
    public void onOrderCreated(OrderCreatedEvent event) {
        Order order = orderRepository.findById(event.orderId()).orElseThrow();
        OrderReadModel readModel = OrderReadModel.from(order);
        readModelRepository.save(readModel);
        // This runs AFTER commit — main transaction not affected
    }
}
```

### Conflict Detection on Write

```java
@Service
public class InventoryService {
    private final RedisTemplate<String, InventoryDTO> redis;

    // Optimistic with version check for conflict
    public boolean tryDecrementStock(UUID productId, int quantity, long expectedVersion) {
        String key = "inventory:" + productId;

        // Lua script for atomic check-and-update
        String script = """
            local current = redis.call('GET', KEYS[1])
            local data = cjson.decode(current)
            if data.version ~= tonumber(ARGV[2]) then
                return 0  -- Version mismatch, conflict
            end
            if data.quantity < tonumber(ARGV[1]) then
                return -1  -- Insufficient stock
            end
            data.quantity = data.quantity - tonumber(ARGV[1])
            data.version = data.version + 1
            redis.call('SET', KEYS[1], cjson.encode(data))
            return 1
            """;

        Long result = redis.execute(
            new DefaultRedisScript<>(script, Long.class),
            List.of(key),
            quantity, expectedVersion
        );

        return Objects.equals(result, 1L);
    }

    // Conflict resolution
    public void resolveConflict(UUID productId, InventoryConflictException ex) {
        // Reload fresh state, retry
        InventoryDTO current = fetchFromPrimary(productId);
        redis.opsForValue().set("inventory:" + productId, current);
        // Re-apply update
    }
}
```

## Vector Clocks (Causal Ordering)

```java
// Track causal ordering of updates across nodes
public class VectorClock<T> {
    private final Map<T, Long> clock;  // node ID → version

    public VectorClock() {
        this.clock = new HashMap<>();
    }

    public void increment(T node) {
        clock.merge(node, 1L, Long::sum);
    }

    public boolean dominates(VectorClock<T> other) {
        for (T node : SetUtils.union(clock.keySet(), other.clock.keySet())) {
            long thisVersion = clock.getOrDefault(node, 0L);
            long otherVersion = other.clock.getOrDefault(node, 0L);
            if (thisVersion < otherVersion) return false;
        }
        return true;
    }

    public VectorClock<T> merge(VectorClock<T> other) {
        Map<T, Long> merged = new HashMap<>(clock);
        other.clock.forEach((node, version) ->
            merged.merge(node, version, Long::max));
        return new VectorClock<>(merged);
    }
}
```

## Reads with Staleness Tolerance

```java
@Service
public class ProductReadService {
    private final ProductReadModelRepository readModelRepository;
    private final RedisTemplate<String, ProductDTO> redis;

    public ProductDTO findById(UUID productId) {
        // Try cache first (fast, possibly stale)
        ProductDTO cached = redis.opsForValue().get("product:" + productId);
        if (cached != null) {
            return cached;
        }

        // Fall to read model (consistent, might be slightly stale)
        return readModelRepository.findById(productId)
            .map(this::toDTO)
            .orElseThrow(() -> new ProductNotFoundException(productId));
    }

    // For operations needing fresh data (e.g., payment)
    public ProductDTO findFresh(UUID productId) {
        // Read from primary, wait for propagation
        return readModelRepository.findById(productId)
            .map(this::toDTO)
            .orElseThrow(() -> new ProductNotFoundException(productId));
    }
}
```

## Handling Concurrent Updates

### Last-Write-Wins (Simple)

```java
// Property resolution: updated_at wins
public ProductDTO merge(ProductDTO local, ProductDTO remote) {
    return local.getUpdatedAt().isAfter(remote.getUpdatedAt()) ? local : remote;
}
```

### Application-Level Merge

```java
@Service
public class CartMergeService {
    public ShoppingCart merge(ShoppingCart local, ShoppingCart remote) {
        // Both carts have additions that happened offline
        Map<UUID, CartItem> mergedItems = new HashMap<>(remote.getItems());
        local.getItems().forEach((sku, item) -> {
            mergedItems.merge(sku, item, (existing, incoming) -> {
                // Conflict: keep most recent quantity
                return incoming.getAddedAt().isAfter(existing.getAddedAt())
                    ? incoming : existing;
            });
        });
        return new ShoppingCart(mergedItems);
    }
}
```

## Key Insight

> **Eventual consistency is a tradeoff: you get availability and latency in exchange for temporary staleness.** Design reads assuming data may be up to `[propagation delay]` seconds old. For critical operations (pricing, inventory), use synchronous patterns or explicitly read from primary.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Reading from write model for queries | Strong consistency for reads, slow queries | Use CQRS — separate read/write models |
| Ignoring conflict resolution | Silent data loss | Always implement merge/conflict logic |
| Long propagation delays without monitoring | Users see stale data for minutes | Monitor replication lag, alert on delays |
| Mixing consistency models mid-request | Unpredictable behavior | Consistent model per operation type |
