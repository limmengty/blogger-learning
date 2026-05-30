# Read Replica Routing

## What It Does

Routes read queries to replica databases while writes go to the primary. Enables horizontal read scale-out and reduces load on the primary database.

## Why It Matters

Without read replicas, primary handles all traffic:

```mermaid
flowchart TB
    subgraph WithoutReplica["X Without Read Replica"]
        W1[Write traffic]
        R1[Read traffic]
        P[(Primary DB<br/>bottleneck)]
        W1 --> P
        R1 --> P
        Note1["50K writes + 100K reads/sec<br/>→ overwhelmed"]
    end

    subgraph WithReplica["Check With Read Replica"]
        W2[Write traffic] --> P2[(Primary DB<br/>10K writes/sec)]
        R2[Read traffic] --> R3[(Replica 1<br/>30K reads)]
        R2 --> R4[(Replica 2<br/>30K reads)]
        R2 --> R5[(Replica 3<br/>30K reads)]
        R2 --> R6[(Replica 4<br/>30K reads)]
        P2 --> R3
        P2 --> R4
        P2 --> R5
        P2 --> R6
    end

    WithoutReplica --> WithReplica

    style WithoutReplica fill:#ffcdd2
    style WithReplica fill:#c8e6c9
```

## Spring Routing DataSource

```java
public class RoutingDataSource extends AbstractRoutingDataSource {
    private static final ThreadLocal<String> currentDataSource = new ThreadLocal<>();

    public static void setReadOnly(boolean readOnly) {
        currentDataSource.set(readOnly ? "readReplica" : "primary");
    }

    public static void usePrimary() {
        currentDataSource.set("primary");
    }

    public static void useReadReplica() {
        currentDataSource.set("readReplica");
    }

    public static void clear() {
        currentDataSource.remove();
    }

    @Override
    protected Object determineCurrentLookupKey() {
        return currentDataSource.get();
    }
}
```

## DataSource Configuration

```java
@Configuration
public class RoutingDataSourceConfig {
    @Bean
    @ConfigurationProperties(prefix = "datasource.primary")
    public DataSource primaryDataSource() {
        return DataSourceBuilder.create()
            .url("jdbc:postgresql://primary.db:5432/mydb")
            .username("app")
            .password(System.getenv("DB_PASSWORD"))
            .build();
    }

    @Bean
    @ConfigurationProperties(prefix = "datasource.replica")
    public DataSource readReplicaDataSource() {
        return DataSourceBuilder.create()
            .url("jdbc:postgresql://replica.db:5432/mydb")
            .username("app")
            .password(System.getenv("DB_PASSWORD"))
            .build();
    }

    @Bean
    public DataSource routingDataSource(
            @Qualifier("primaryDataSource") DataSource primary,
            @Qualifier("readReplicaDataSource") DataSource replica) {

        Map<Object, Object> targets = Map.of(
            "primary", primary,
            "readReplica", replica
        );

        RoutingDataSource routing = new RoutingDataSource();
        routing.setTargetDataSources(targets);
        routing.setDefaultTargetDataSource(primary);

        return routing;
    }
}
```

## AOP-Based Routing

```java
@Aspect
@Component
public class ReadOnlyConnectionAspect {
    @Around("@annotation(ReadOnly)")
    public Object proceed(ProceedingJoinPoint point) throws Throwable {
        try {
            RoutingDataSource.useReadReplica();
            return point.proceed();
        } finally {
            RoutingDataSource.clear();
        }
    }
}

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface ReadOnly {}

@Service
public class ProductReadService {
    @ReadOnly
    public List<Product> getProducts() {
        return productRepository.findAll();  // Goes to replica
    }

    public Product createProduct(Product product) {
        return productRepository.save(product);  // Goes to primary
    }
}
```

## Transactional Routing

```java
@Service
public class RoutingTransactionTemplate {
    private final TransactionTemplate transactionTemplate;

    public <T> T readOnly(Supplier<T> action) {
        return transactionTemplate.execute(status -> {
            RoutingDataSource.useReadReplica();
            try {
                return action.get();
            } finally {
                RoutingDataSource.clear();
            }
        });
    }

    public <T> T readWrite(Supplier<T> action) {
        return transactionTemplate.execute(status -> {
            RoutingDataSource.usePrimary();
            try {
                return action.get();
            } finally {
                RoutingDataSource.clear();
            }
        });
    }
}

// Controller usage
@RestController
public class ProductController {
    private final RoutingTransactionTemplate txTemplate;
    private final ProductService productService;

    @GetMapping("/products")
    public List<ProductDTO> getProducts() {
        return txTemplate.readOnly(() ->
            productService.getProducts().stream()
                .map(this::toDTO)
                .toList()
        );
    }

    @PostMapping("/products")
    public ProductDTO createProduct(@RequestBody CreateProductRequest req) {
        return txTemplate.readWrite(() ->
            toDTO(productService.createProduct(req))
        );
    }
}
```

## ReplicationLag Handling

```java
@Service
public class ReplicaLagMonitor {
    private final JdbcTemplate jdbcTemplate;
    private final MeterRegistry registry;
    private final Map<String, AtomicLong> lagByReplica = new ConcurrentHashMap<>();

    @Scheduled(fixedRate = 10000)
    public void checkReplicationLag() {
        String sql = """
            SELECT pg_is_in_recovery() as in_recovery,
                   NOW() - pg_last_xact_replay_timestamp() as lag
            """;

        jdbcTemplate.query(sql, (rs) -> {
            if (rs.getBoolean("in_recovery")) {
                // This is a replica
                Duration lag = Duration.ofMillis(
                    Optional.ofNullable(rs.getTimestamp("lag"))
                        .map(Timestamp::getTime)
                        .orElse(0L)
                );
                registry.gauge("db.replication.lag.ms", lag.toMillis());
            }
        });
    }
}

@Service
public class RoutingWithLagAwareness {
    private final RoutingDataSource routingDataSource;
    private final Map<String, Long> replicaLags;

    public boolean shouldUseReplica(String operation) {
        if (operation.equals("LATEST_READ")) {
            // For "latest data" reads, use primary
            return false;
        }
        return true;  // Use replica for eventual consistency reads
    }
}
```

## Key Insight

> **Route reads to replicas for scalability, but understand replay lag.** Reads from replicas may be slightly stale. For operations needing the latest data (like immediately after a write), use primary. This trade-off enables horizontal read scale-out.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Writes to replica | Data doesn't stick | All writes to primary |
| Reads needing fresh data on replica | Stale data returned | route to primary |
| Not monitoring replication lag | Don't know staleness | Monitor and alert |
| Single replica for all reads | Bottleneck moves to replica | Multiple replicas with load balance |
| Connection pool not partitioned | Misidentified primary | Separate pools per DB role |
