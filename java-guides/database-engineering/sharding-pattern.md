# Shading Pattern (Shading in Distributed Systems)

## What It Does

Shading splits data across nodes by partitioning the key space, enabling horizontal scaling while maintaining performance as data grows.

## Why It Matters

Without shading:

```mermaid
flowchart LR
    SN[("Single Node<br/>All Data<br/>Orders 1-10M")]
    SN --> RS[Replica Set<br/>(vertical scale)<br/>Single point of failure]

    style SN fill:#ffcdd2
```

With shading:

```mermaid
flowchart LR
    S1[("Shard 1<br/>Orders A-G")] 
    S2[("Shard 2<br/>Orders H-P")]
    S3[("Shard 3<br/>Orders R-Z")]

    S1 --> R[(Shard Router<br/>mongos, Vitess)]
    S2 --> R
    S3 --> R

    style S1 fill:#e3f2fd
    style S2 fill:#e3f2fd
    style S3 fill:#e3f2fd
    style R fill:#fff9c4
```

## Consistent Hashing

```java
public class ConsistentHashRing<T> {
    private final HashFunction hashFunction;
    private final SortedMap<Long, T> ring = new TreeMap<>();
    private final int virtualNodes;

    public ConsistentHashRing(int virtualNodes) {
        this.hashFunction = Hashing.murmur3_128();
        this.virtualNodes = virtualNodes;
    }

    public void addNode(T node) {
        for (int i = 0; i < virtualNodes; i++) {
            long hash = hash(node.toString() + ":" + i);
            ring.put(hash, node);
        }
    }

    public void removeNode(T node) {
        for (int i = 0; i < virtualNodes; i++) {
            long hash = hash(node.toString() + ":" + i);
            ring.remove(hash);
        }
    }

    public T getNode(String key) {
        if (ring.isEmpty()) throw new NoNodesAvailableException();

        long hash = hash(key);
        Map.Entry<Long, T> entry = ring.tailMap(hash).firstEntry();
        return entry != null ? entry.getValue() : ring.firstEntry().getValue();
    }

    private long hash(String key) {
        return hashFunction.hashString(key, StandardCharsets.UTF_8).asLong();
    }
}
```

## Virtual Nodes for Even Distribution

```java
@Test
void shouldDistributeEvenlyAcrossNodes() {
    ConsistentHashRing<String> ring = new ConsistentHashRing<>(150);
    ring.addNode("shard-1");
    ring.addNode("shard-2");
    ring.addNode("shard-3");

    Map<String, Long> distribution = IntStream.range(0, 100_000)
        .mapToObj(i -> "order-" + i)
        .collect(Collectors.groupingBy(ring::getNode, Collectors.counting()));

    // With 150 virtual nodes per shard, distribution should be within 5%
    long expectedPerShard = 100_000 / 3;
    distribution.values().forEach(count ->
        assertThat(count).isBetween(expectedPerShard * 95 / 100, expectedPerShard * 105 / 100)
    );
}
```

## Shard Key Selection

```java
@Configuration
public class ShardConfig {

    public ShardKeyConfig orderShardKey() {
        return ShardKeyConfig.builder()
            .collection("orders")
            .key(Fields.field("customerId").type(ShardKeyType.HASHED))
            .staleReadNodes(2)
            .build();
    }

    public ShardKeyConfig timeSeriesShardKey() {
        // For time-series: range on timestamp + hash on entity ID
        return ShardKeyConfig.builder()
            .collection("events")
            .key(Fields.field("timestamp").type(ShardKeyType.RANGED))
            .staleReadNodes(0)
            .build();
    }
}
```

## Java Client Integration (Using Vitess/MongoDB style)

```java
@Service
public class ShardedOrderRepository {

    private final ShardRouter shardRouter;
    private final Map<String, JdbcTemplate> shardTemplates;

    public Order save(Order order) {
        ShardKey shardKey = ShardKey.of(order.getCustomerId());
        JdbcTemplate template = shardRouter.getShard(shardKey);

        String sql = "INSERT INTO orders (id, customer_id, status, created_at) " +
                     "VALUES (?, ?, ?, ?)";

        template.update(sql, order.getId(), order.getCustomerId(),
                        order.getStatus(), order.getCreatedAt());

        return order;
    }

    public Optional<Order> findById(UUID orderId, UUID customerId) {
        ShardKey shardKey = ShardKey.of(customerId);
        JdbcTemplate template = shardRouter.getShard(shardKey);

        return template.query("SELECT * FROM orders WHERE id = ?",
                orderId, (rs, row) -> mapToOrder(rs));
    }

    public List<Order> findByCustomerSharded(UUID customerId) {
        ShardKey shardKey = ShardKey.of(customerId);
        return shardRouter.getShard(shardKey)
            .query("SELECT * FROM orders WHERE customer_id = ? ORDER BY created_at DESC",
                   customerId, this::mapToOrder);
    }
}
```

## Cross-Shard Queries

```java
@Service
public class CrossShardQueryService {

    private final ShardRouter shardRouter;

    public List<Order> findRecentOrdersAcrossAllShards(UUID customerId, int limit) {
        // Fan-out query to all shards (expensive, use sparingly)
        List<CompletableFuture<List<Order>>> futures = shardRouter.getAllShards()
            .map(template -> CompletableFuture.supplyAsync(() ->
                template.query("SELECT * FROM orders WHERE customer_id = ? " +
                               "ORDER BY created_at DESC LIMIT ?",
                              customerId, limit, this::mapToOrder)))
            .toList();

        return futures.stream()
            .map(CompletableFuture::join)
            .flatMap(List::stream)
            .sorted(Comparator.comparing(Order::getCreatedAt).reversed())
            .limit(limit)
            .toList();
    }
}
```

## Rebalancing Without Downtime

```java
@Service
public class ShardRebalancer {

    public void moveData(String fromShard, String toShard, String collection, int batchSize) {
        log.info("Starting migration: {} -> {} for collection {}",
                 fromShard, toShard, collection);

        long total = countRecords(fromShard, collection);
        long migrated = 0;

        while (migrated < total) {
            List<UUID> ids = fetchIds(fromShard, collection, batchSize);
            List<Order> records = fetchRecords(fromShard, collection, ids);

            executeWithinTransaction(toShard, connection -> {
                for (Order record : records) {
                    insertRecord(connection, collection, record);
                }
            });

            markAsMigrated(fromShard, collection, ids);
            migrated += ids.size();

            logProgress(migrated, total);
        }

        removeSourceShard(fromShard, collection);
    }
}
```

## Key Insight

> Shading works best when access patterns are locality-driven. Choose shard keys that co-locate frequently-accessed data. A poor shard key (like sequential IDs with no tenant affinity) turns every cross-shard query into a fan-out disaster.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Sequential shard key | All writes hit one shard | Use hash or tenant-based key |
| Cross-shard transactions | Distributed locks everywhere | Redesign to single-shard aggregates |
| Fan-out queries | O(n) where n = shard count | Denormalize, use search index |
| Uneven shard sizes | Hot shards | Split hot shards, add replicas |