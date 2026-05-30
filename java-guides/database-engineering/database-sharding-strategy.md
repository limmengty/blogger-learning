# Database Sharding Strategy

## What It Does

Horizontal partitioning splits a large table across multiple database instances/tablespaces by a shard key. Writes scale linearly with shard count; queries must include shard key to be efficient.

## When to Use

- Table with > 100M rows and growing
- Write throughput exceeds single DB capacity
- Regulatory requirements to isolate tenant data physically
- Large indexes that no longer fit in memory

## Why It Matters

Without sharding, a single table reaches I/O limits even with SSDs:

```mermaid
flowchart TB
    subgraph Without["X Without Sharding"]
        DB[(Single PostgreSQL<br/>~50k writes/sec)]
    end

    subgraph With["Check With Sharding x8"]
        S1[(Shard 1)]
        S2[(Shard 2)]
        S3[(Shard 3)]
        S4[(Shard 4)]
        S5[(Shard 5)]
        S6[(Shard 6)]
        S7[(Shard 7)]
        S8[(Shard 8)]
        Total["~400k writes/sec total"]
        S1 --> Total
        S2 --> Total
        S3 --> Total
        S4 --> Total
        S5 --> Total
        S6 --> Total
        S7 --> Total
        S8 --> Total
    end

    Without --> With

    style Without fill:#ffcdd2
    style With fill:#c8e6c9
```

## Sharding Key Selection

### Good Shard Keys

| Entity | Shard Key | Why |
|--------|-----------|-----|
| Orders | `customer_id` | Orders accessed by customer, queries include customer_id |
| Messages | `tenant_id` | Multi-tenant isolation, queries scoped by tenant |
| Events | `entity_id` | Events retrieved by entity, colocation of related events |
| User activity logs | `tenant_id` or `date` | Often queried by date range OR tenant-scoped |

### Bad Shard Keys

| Key | Problem |
|-----|---------|
| UUID without salt | Random distribution, can't query across shards efficiently |
| Timestamp only | Writes concentrate on "current" shard |
| Composite key on unrelated fields | Query patterns don't include key → cross-shard queries |

## Architecture Approaches

### 1. Application-Level Sharding (Shard-Aware Client)

```java
public interface ShardingStrategy<T> {
    int getShardId(T entity);
    String getDataSourceName(int shardId);
}

@Service
public class CustomerIdShardingStrategy implements ShardingStrategy<Order> {
    @Override
    public int getShardId(Order order) {
        // Consistent shard for same customer (co-located orders)
        return order.getCustomerId().hashCode() % shardCount();
    }

    @Override
    public String getDataSourceName(int shardId) {
        return "shard-" + shardId;
    }
}

@Repository
public class ShardedOrderRepository {
    private final EntityManager em;
    private final ShardingStrategy<Order> shardingStrategy;
    private final DataSource[] dataSources;

    @Transactional
    public Order save(Order order) {
        int shardId = shardingStrategy.getShardId(order);
        DataSource ds = dataSources[shardId];

        // Direct to specific shard's EntityManager
        EntityManager em = entityManagerFactory.createEntityManager(ds);
        // persist, commit, close
    }

    public Optional<Order> findByCustomer(UUID customerId) {
        int shardId = customerId.hashCode() % shardCount();
        // Only query that shard — no scatter-gather
    }
}
```

### 2. PgBouncer / Proxy-Level Sharding

```
Application → Shard Proxy (ShardMan / Citus) → PostgreSQL Shards
```

Citus extension turns PostgreSQL into distributed database:
```sql
-- Create distributed table
SELECT create_distributed_table('orders', 'customer_id');

-- Queries with customer_id route to correct shard automatically
SELECT * FROM orders WHERE customer_id = '...'  -- Router query (fast)
SELECT * FROM orders WHERE status = 'pending'    -- Scatter query (slow, avoid)
```

### 3. Hybrid: Tenant Isolation + Sharding

```java
@Configuration
public class TenantShardingConfig {
    @Bean
    public Map<String, DataSource> tenantDataSources() {
        // Each tenant → dedicated schema or database
        // Small tenants share DB, large tenants get own DB
        Map<String, DataSource> dataSources = new HashMap<>();

        for (String tenantId : tenantRepository.findAllTenantIds()) {
            String targetDb = determineTargetDatabase(tenantId);
            dataSources.put(tenantId, createDataSourceForTenant(targetDb));
        }
        return dataSources;
    }
}
```

## Cross-Shard Query Patterns

### Scatter-Gather (Avoid When Possible)

```java
// WORKS but slow — queries across all shards
public List<Order> findAllByStatus(OrderStatus status) {
    List<Order> results = new ArrayList<>();
    for (DataSource shard : allShards) {
        results.addAll(queryShards(shard, status));
    }
    return results;
}
```

### Scatter-Gather optimized with async

```java
public CompletableFuture<List<Order>> findAllByStatusAsync(OrderStatus status) {
    List<CompletableFuture<List<Order>>> futures = allShards.stream()
        .map(shard -> CompletableFuture.supplyAsync(() -> queryShard(shard, status)))
        .toList();

    return CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]))
        .thenApply(v -> futures.stream()
            .flatMap(f -> f.join().stream())
            .toList());
}
```

## Rebalancing / Resharding

**Hardest problem in distributed systems.** Moving data between shards without downtime.

### Consistent Hashing Ring (Virtual Nodes)

```
          [Node A] ── [Node B] 
         /     \   /     \
    [vnode1] [vnode3] [vnode2]

Adding Node D:
- Only vnodes adjacent to D are moved
- ~1/k of data moves (k = vnodes per physical node)
```

```java
public class ConsistentHashRing<T> {
    private final TreeMap<Long, T> ring = new TreeMap<>();
    private final int vnodesPerNode;

    public ConsistentHashRing(int vnodesPerNode) {
        this.vnodesPerNode = vnodesPerNode;
    }

    public void addNode(T node) {
        for (int i = 0; i < vnodesPerNode; i++) {
            long hash = hash(node.toString() + "vn" + i);
            ring.put(hash, node);
        }
    }

    public Optional<T> getNode(String key) {
        if (ring.isEmpty()) return Optional.empty();
        Long hash = hash(key);
        Map.Entry<Long, T> entry = ring.ceilingEntry(hash);
        return Optional.ofNullable(entry != null ? entry.getValue() : ring.firstEntry().getValue());
    }
}
```

## Reference: Sharding Solutions

| Solution | Type | Good For |
|---------|------|----------|
| **Citus** (PostgreSQL extension) | Extension | Multi-tenant SaaS, real-time analytics |
| **Vitess** (YouTube/MySQL) | Proxy + middleware | MySQL sharding, large MySQL fleet |
| **TiDB** (PingCAP) | NewSQL | Hybrid transactional/analytical |
| **Spanner** (Google) | Distributed SQL | Global deployment, strong consistency |
| **Application-level** | Custom sharding | Maximum control, simple requirements |

## Key Insight

> **Shard_key != query_filter_key.** If 99% of queries include `customer_id`, shard by `customer_id`. If queries are random (no filter pattern), sharding provides limited benefit and complicates operations significantly.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Sharding without clear pattern | Cross-shard queries everywhere | Design query patterns first |
| UUID as shard key | Write distribution random → all shards busy | Salt + range-based partitioning |
| Rebalance without virtual nodes | Resharding moves all data | Use consistent hashing |
| Global sequences/IDs | ID collides across shards | Use UUID, snowflake, or dedicated ID gen per shard |
