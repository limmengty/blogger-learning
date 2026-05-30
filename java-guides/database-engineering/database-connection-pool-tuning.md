# Database Connection Pool Tuning

## What It Does

HikariCP is the default connection pool in Spring Boot 2. Proper tuning prevents connection exhaustion, timeout errors, and maximizes throughput.

## Why It Matters

Database connections are expensive to create and limited in count. Misconfigured pools cause:

- **Connection timeout**: Pool exhausted, requests wait for available connection
- **Connection leak**: Connections not returned, pool dries up
- **Underutilization**: Too few connections, wasted throughput

```
10 App Instances × 10 Connections = 100 DB connections
Single DB limit may be 200 connections
Tuning determines if you use 100 or 1000 for same workload
```

## HikariCP Core Settings

```yaml
spring:
  datasource:
    url: jdbc:postgresql://db:5432/mydb
    username: app
    password: ${DB_PASSWORD}
    hikari:
      # Pool size — tune based on DB server capacity
      maximum-pool-size: 20         # Default 10
      minimum-idle: 5               # Connections kept warm

      # Timeouts (ms)
      connection-timeout: 30000     # Wait for available connection (default 30s)
      idle-timeout: 600000          # Close idle connections after 10 min
      max-lifetime: 1800000          # Max connection lifetime (30 min)
      leak-detection-threshold: 60000  # Log if connection held > 60s

      # Performance
      connection-test-query: SELECT 1  # Validation query (not needed for PgSQL)
      auto-commit: true
```

## Sizing Formula

```
Optimal Pool Size = (core_count × 2) + effective_spindle_count

For SSD/Cloud DB:
Optimal = (CPU cores × 2) + number of network links

For spinning disk DB:
Optimal = CPU cores × attachment factor

With 4 cores + SSD = 10-20 connections per instance
```

## Real-World Tuning Examples

### High-Concurrency Service

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 50        # For 8-core machine, high throughput
      minimum-idle: 10             # Keep 10 connections warm
      connection-timeout: 20000     # Faster fail on pool exhaustion
      idle-timeout: 300000         # 5 min idle timeout
```

### Low-Traffic Service

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 5         # Low traffic, small footprint
      minimum-idle: 2              # Keep 2 warm
      connection-timeout: 30000
      idle-timeout: 600000
```

### Connection Pool for Read Replica Setup

```java
@Configuration
public class DataSourceConfig {
    @Bean
    @Primary
    @ConfigurationProperties("spring.datasource.hikari")
    public DataSource writeDataSource() {
        return DataSourceBuilder.create().build();
    }

    @Bean("readDataSource")
    @ConfigurationProperties("spring.datasource.hikari-read")
    @Primary
    public DataSource readDataSource() {
        return DataSourceBuilder.create().url(
            "jdbc:postgresql://read-replica:5432/mydb"
        ).build();
    }
}
```

## Monitoring Connection Pool Health

```java
@Service
public class HikariHealthIndicator implements HealthIndicator {
    private final DataSource dataSource;

    @Override
    public Health health() {
        if (dataSource instanceof HikariDataSource hikari) {
            HikariPoolMXBean pool = hikari.getHikariPoolMXBean();
            return Health.up()
                .withDetail("active", pool.getActiveConnections())
                .withDetail("idle", pool.getIdleConnections())
                .withDetail("waiting", pool.getThreadsAwaitingConnection())
                .withDetail("total", pool.getTotalConnections())
                .withDetail("max", pool.getMaxConnections())
                .build();
        }
        return Health.unknown();
    }
}
```

## Connection Leak Detection

```java
// Enable leak detection in test/development
@SpringBootTest
class ConnectionLeakTest {
    @Test
    void shouldNotLeakConnections() {
        for (int i = 0; i < 100; i++) {
            jdbcTemplate.execute("SELECT 1");
        }
        // Hikari will log WARN if connections are checked out > leak-detection-threshold
    }
}
```

### Reading Leak Detection Logs

```
 WARN [HikariPool] (main) Leaning detected: Connection leak detection started for
 connection PostgreSQLConnection@7f3a8b2d after timeout of 5000ms.
 Pool statement: PreparedStatement{Z-S-q}... ...
```

Indicates code path that opens connection but never closes it.

## Common Problems

| Symptom | Cause | Solution |
|---------|-------|----------|
| `Connection pool exhausted` | Requests > `maximum-pool-size` | Increase pool size, check for connection leaks |
| `Connection timeout after 30s` | DB overloaded, queries slow | Optimize queries, add read replicas |
| `Connections never returned` | Missing .close() in finally block | Fix code, enable leak-detection |
| `High connection count, low throughput` | Pool too large for DB | Reduce pool, optimize queries |
| `Query timeouts under load` | Long-running transactions holding connections | Reduce `maxLifetime`, optimize queries |

## PostgreSQL-Specific Settings

```yaml
# PostgreSQL /etc/postgresql.conf
max_connections = 200          # Global limit
shared_buffers = 256MB          # Memory for caching
effective_cache_size = 1GB     # Estimated available cache
work_mem = 10MB                # Per-connection sorting hash memory

# Application connection string
jdbc:postgresql://db:5432/mydb?ApplicationName=order-service
```

## Key Insight

> **Start with `maximum-pool-size: 20` and tune based on monitoring.** The optimal pool size depends on your query patterns, DB server capacity, and JVM count. The only way to find the right size is to measure: monitor `active`, `idle`, `waiting` counts under load and adjust until `waiting` ≈ 0 and `idle` ≥ `minimum-idle`.

## Connection Pool vs Application Instances

```
DB Max Connections: 100

If each instance has pool size 50:
2 instances → 100 connections (OK)
3 instances → 150 connections (EXCEEDS limit → some fail)

Scaling formula:
max_pool_per_instance = floor(DB_MAX / instance_count)

For 10 instances with DB limit 200:
per_instance_pool = floor(200 / 10) = 20
```
