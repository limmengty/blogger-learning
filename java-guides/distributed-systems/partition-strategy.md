# Partition Strategy

## What It Does

Strategies for partitioning data across distributed systems — including partitioning keys, partition metadata, and cross-partition query handling.

## Why It Matters

Partitioning enables scale but adds complexity:

```
Without Partitioning:
Single database node → 100M records → Overwhelmed

With Partitioning:
100M records ÷ 10 partitions → 10M records per node
                           → Linear scale
                           → But partitions must be managed

Problems:
1. Which partition holds which data?
2. How to route queries to correct partition?
3. How to handle cross-partition operations?
4. What happens when partitions become uneven?
```

## Partition Key Selection

```java
public class PartitionResolver {
    private static final int PARTITION_COUNT = 10;

    // Range-based partition by date
    public int resolveByDate(Instant timestamp) {
        int monthIndex = (int) (timestamp.toEpochMilli() / (30L * 24 * 3600 * 1000));
        return monthIndex % PARTITION_COUNT;
    }

    // Hash-based partition
    public int resolveByHash(UUID id) {
        return Math.abs(id.hashCode()) % PARTITION_COUNT;
    }

    // Composite partition by tenant + entity
    public int resolveByTenantAndEntity(UUID tenantId, UUID entityId) {
        String composite = tenantId.toString() + entityId.toString();
        return Math.abs(composite.hashCode()) % PARTITION_COUNT;
    }
}
```

## Partition Metadata Service

```java
@Service
public class PartitionMetadataService {
    private final Map<String, List<String>> partitionsByEntity = new ConcurrentHashMap<>();

    public void registerPartition(String entityType, String partitionId, List<String> nodeIds) {
        partitionsByEntity.computeIfAbsent(entityType, k -> new ArrayList<>())
            .add(partitionId);

        partitionNodes.put(partitionId, nodeIds);
    }

    public List<String> getNodesForPartition(String entityType, String partitionId) {
        return partitionNodes.get(partitionId);
    }

    public String findPartitionForKey(String entityType, UUID entityId) {
        int index = Math.abs(entityId.hashCode()) % PARTITION_COUNT;
        return entityType + "-partition-" + index;
    }
}
```

## Cross-Partition Queries

```java
@Service
public class CrossPartitionQueryService {
    private final PartitionMetadataService metadata;
    private final ExecutorService executor;

    // Scatter-gather: Query all partitions, merge results
    public List<Order> getOrdersForCustomerAcrossPartitions(UUID customerId) {
        List<CompletableFuture<List<Order>>> futures = new ArrayList<>();

        for (int i = 0; i < PARTITION_COUNT; i++) {
            CompletableFuture<List<Order>> future = CompletableFuture.supplyAsync(() ->
                queryPartitionForCustomer(partitions[i], customerId)
            );
            futures.add(future);
        }

        return futures.stream()
            .flatMap(f -> f.join().stream())
            .collect(Collectors.toList());
    }

    // Aggregation across partitions
    public Map<String, Long> countOrdersByStatusAcrossPartitions() {
        Map<String, Long> results = new ConcurrentHashMap<>();

        executor.submit(() ->
            IntStream.range(0, PARTITION_COUNT)
                .parallel()
                .forEach(i -> {
                    Map<String, Long> partitionCounts =
                        countOrdersByStatusInPartition(partitions[i]);
                    partitionCounts.forEach((status, count) ->
                        results.merge(status, count, Long::sum)
                    );
                })
        );

        return results;
    }
}
```

## Key Insight

> **Partitioning trades query simplicity for scale.** Choose partition keys that match your access patterns — most queries should target a single partition. Cross-partition queries are expensive; aggregate data locally when possible.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Hot partitions | Uneven load | Choose high-cardinality keys |
| Cross-partition joins | Extremely expensive | Denormalize, duplicate data |
| No partition metadata | Can't route queries | Use metadata service |
| Partition count too low | Poor scale | Start with more partitions |
| Changing partition keys | Data migration nightmare | Choose immutable keys |
