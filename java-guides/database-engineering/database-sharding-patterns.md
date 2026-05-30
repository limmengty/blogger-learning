# Database Sharding Patterns

## What It Does

Horizontal partitioning splits data across multiple database instances by sharding key, enabling write scalability and reduced data per node.

## When to Use

- Write throughput exceeds single primary DB capacity
- Storage grows beyond single node
- Need to reduce index sizes for query performance

## Sharding Strategies

### Hash Sharding

```java
public class HashShardingStrategy<T> {
    private final int shardCount;

    public HashShardingStrategy(int shardCount) {
        this.shardCount = shardCount;
    }

    public int getShardIndex(T entity, ShardKeyResolver<T> resolver) {
        String key = resolver.getShardKey(entity);
        return Math.abs(key.hashCode() % shardCount);
    }

    public String getShardConnectionPool(int shardIndex) {
        return "jdbc:postgresql://shard-" + shardIndex + "-replica:5432/mydb";
    }
}

@Component
public class OrderShardingStrategy extends HashShardingStrategy<Order> {
    public OrderShardingStrategy() {
        super(4);  // 4 shards
    }

    @Override
    public String getShardKey(Order order) {
        return order.getCustomerId().toString();  // Shard by customer
    }
}
```

### Range Sharding

```java
@Component
public class TimeRangeShardingStrategy implements ShardingStrategy<Order> {
    @Override
    public int getShardIndex(Order entity) {
        int year = entity.getCreatedAt().getYear();
        int month = entity.getCreatedAt().getMonthValue();
        return (year - 2020) * 12 + (month - 1);  // Monthly shards
    }
}
```

### Lookup Table Sharding

```java
@Component
public class TenantShardingStrategy implements ShardingStrategy<Order> {
    private final Map<String, Integer> tenantToShard = new ConcurrentHashMap<>();
    private final int shardCount;

    public TenantShardingStrategy(int shardCount) {
        this.shardCount = shardCount;
    }

    @Override
    public String getShardKey(Order order) {
        return order.getTenantId().toString();
    }

    public int getShardForTenant(UUID tenantId) {
        return tenantToShard.computeIfAbsent(tenantId.toString(),
            k -> Math.abs(tenantId.hashCode() % shardCount));
    }
}
```

## Shard-Aware Repository

```java
@Service
public class ShardedOrderRepository {
    private final Map<Integer, JdbcTemplate> shardTemplates;
    private final TenantShardingStrategy shardingStrategy;

    public Order save(Order order) {
        int shardIndex = shardingStrategy.getShardForTenant(order.getTenantId());
        JdbcTemplate template = shardTemplates.get(shardIndex);

        template.update("""
            INSERT INTO orders (id, tenant_id, customer_id, status, created_at)
            VALUES (?, ?, ?, ?, ?)
            """, order.getId(), order.getTenantId(), order.getCustomerId(),
            order.getStatus(), order.getCreatedAt());

        return order;
    }

    public List<Order> findByTenant(UUID tenantId) {
        int shardIndex = shardingStrategy.getShardForTenant(tenantId);
        return shardTemplates.get(shardIndex).query(
            "SELECT * FROM orders WHERE tenant_id = ?",
            tenantId, rowMapper);
    }
}
```

## Key Insight

> Choose shard key based on access patterns. Tenant ID or customer ID usually works well because most queries are by tenant. Avoid sequential IDs as shard keys (hot spots). Range sharding works for time-series data.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Sharding by order ID | Uneven distribution, cross-shard queries | Use tenant/customer ID |
| Cross-shard joins | Slow, complex | Denormalize, duplicate data |
| Shard key not indexed | Slow shard lookup | Index the shard key |
| Over-sharding | Too many connections, complexity | Start with fewer, larger shards |