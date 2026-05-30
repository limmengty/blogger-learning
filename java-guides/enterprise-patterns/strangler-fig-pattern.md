# Strangler Fig Pattern

## What It Does

Gradually replaces a legacy system by incrementally routing new functionality to a modern system while keeping the legacy running. New features are written in the new system; old features remain in legacy until strangling them out.

## Why It Matters

Big-bang rewrites fail because they lose accumulated business knowledge embedded in legacy code, introduce massive risk, and take too long to show value:

```mermaid
flowchart TB
    subgraph BigBang["X Big-Bang Rewrite Problem"]
        BB["Rewrite for 2 years<br/>Legacy patches accumulate<br/>Business knowledge lost<br/>New bugs introduced<br/>Nobody understands"]
    end

    subgraph Strangler["Check Strangler Fig Solution"]
        M1["Month 1: New features → new system"]
        M3["Month 3: Cut over some features"]
        M6["Month 6: More features strangulated"]
        M12["Month 12: Legacy fully strangled<br/>Business knowledge preserved"]
    end

    BigBang --> Strangler

    style BigBang fill:#ffcdd2
    style Strangler fill:#c8e6c9
```

## Implementation Strategy

### 1. Identify Facade Boundary

```java
@Service
public class StranglerFacade {
    private final LegacyOrderService legacyService;
    private final NewOrderService newService;
    private final FeatureFlags featureFlags;

    public OrderDTO getOrder(UUID orderId) {
        if (featureFlags.isEnabled("new-order-service")) {
            log.debug("Routing to new order service");
            return newService.getOrder(orderId);
        }
        return legacyService.getOrder(orderId);
    }
}
```

### 2. Proxy-Based Strangling

```java
@Configuration
public class StranglerProxyConfig {
    @Bean
    public RouterFunction<ServerResponse> orderRouter(
            LegacyOrderService legacy,
            NewOrderService neo,
            FeatureFlags flags) {

        return RouterFunctions.route()
            .GET("/api/orders/{id}", request -> {
                UUID id = UUID.fromString(request.pathVariable("id"));

                if (flags.isEnabled("新系统", "order-get")) {
                    ServerRequest newRequest = mutateToNewFormat(request);
                    return neo.getOrder(newRequest);
                }
                return legacy.getOrder(id);
            })
            .build();
    }
}
```

### 3. Database Strangling

```java
@Entity
@Table(name = "orders")
public class OrderEntity {
    @Column(name = "order_id")
    private UUID id;

    // Legacy columns still exist during transition
    @Column(name = "cust_id")
    private UUID customerId;

    @Column(name = "legacy_status_cd")
    private String statusCode;  // Legacy column, kept during migration

    // New column added via migration
    @Column(name = "new_status")
    @Enumerated(EnumType.STRING)
    private OrderStatus newStatus;

    // Data lives in BOTH columns during transition
    // Strangler switches reads to new column once all exits are cut over
}
```

## Migration Phases

### Phase 1: Parallel Run

```java
@Service
public class OrderMigrationPhase1 {
    private final LegacyOrderRepository legacyRepo;
    private final NewOrderRepository newRepo;
    private final DualWriter dualWriter;

    public OrderDTO getOrder(UUID id) {
        // Compare results for debugging mismatches
        Order legacy = legacyRepo.findById(id);
        Order neo = newRepo.findById(id);

        if (!legacy.equals(neo)) {
            log.warn("Data mismatch for order {}: legacy={}, new={}",
                id, legacy, neo);
            metricsCounter.increment("order.migration.mismatch");
        }

        // Return new, but log differences
        return neo;
    }

    public Order save(Order order) {
        // Write to BOTH during parallel run
        Order savedLegacy = legacyRepo.save(toLegacy(order));
        Order savedNew = newRepo.save(order);

        verifyDataMatch(savedLegacy, savedNew);
        return savedNew;
    }
}
```

### Phase 2: Read from New, Write to Both

```java
@Service
public class OrderMigrationPhase2 {
    private final NewOrderRepository newRepo;
    private final LegacyWriteService legacyWriter;

    public Optional<OrderDTO> getOrder(UUID id) {
        // Read ONLY from new system
        return newRepo.findById(id)
            .map(this::toDTO);
    }

    @Transactional
    public OrderDTO save(OrderDTO order) {
        // Write to new first
        Order saved = newRepo.save(toEntity(order));

        // Propagate to legacy for double-write during transition
        CompletableFuture.runAsync(() ->
            legacyWriter.writeOrder(toLegacyDTO(saved))
        ).exceptionally(ex -> {
            log.error("Legacy write failed for order {}, will retry", order.getId(), ex);
            deadLetterQueue.send(order);
            return null;
        });

        return toDTO(saved);
    }
}
```

### Phase 3: Read from New, Write to New Only

```java
@Service
public class OrderMigrationPhase3 {
    private final NewOrderRepository newRepo;

    public Optional<OrderDTO> getOrder(UUID id) {
        return newRepo.findById(id)
            .map(this::toDTO);
    }

    @Transactional
    public OrderDTO save(OrderDTO order) {
        // Write only to new system
        return toDTO(newRepo.save(toEntity(order)));
    }
}
```

### Phase 4: Legacy Sunset

```java
@Service
public class LegacySunsetProcessor {
    private final LegacyOrderRepository legacyRepo;
    private final FeatureFlags flags;

    @Scheduled(cron = "0 0 3 * * *")  // 3 AM daily
    public void checkForStrangledEndpoints() {
        // Check if any legacy endpoints still have traffic
        Map<String, Double> endpointTraffic = metrics.getLegacyTraffic();

        endpointTraffic.forEach((endpoint, requests) -> {
            if (requests == 0) {
                log.info("Endpoint {} has zero traffic, safe to disable",
                    endpoint);
            }
        });
    }

    public void disableLegacyEndpoint(String legacyMethod) {
        flags.disable("legacy-" + legacyMethod);
        log.info("Legacy endpoint {} disabled via strangler", legacyMethod);
    }
}
```

## Data Migration Strategy

```java
@Service
public class DataStrangler {
    private final LegacyDatabaseTemplate legacyJdbc;
    private final JdbcTemplate newJdbc;

    @Transactional
    public void migrateOrdersInBatches(int batchSize) {
        String selectSql = """
            SELECT * FROM legacy_orders
            WHERE migrated = false
            ORDER BY order_id
            LIMIT ?
            """;

        List<LegacyOrder> batch = legacyJdbc.query(selectSql,
            new BeanPropertyRowMapper<>(LegacyOrder.class),
            batchSize);

        for (LegacyOrder legacy : batch) {
            try {
                migrateOrder(legacy);
                markMigrated(legacy.getOrderId());
            } catch (Exception e) {
                log.error("Migration failed for order {}",
                    legacy.getOrderId(), e);
                sendToDeadLetterQueue(legacy);
            }
        }
    }

    private void migrateOrder(LegacyOrder legacy) {
        OrderEntity entity = OrderEntity.builder()
            .id(legacy.getOrderId())
            .customerId(legacy.getCustomerId())
            .status(OrderStatus.valueOf(legacy.getLegacyStatus()))
            .totalAmount(legacy.getTotal())
            .lines(JSON serialize(legacy.getLineItems()))
            .build();

        newJdbc.update("""
            INSERT INTO orders (id, customer_id, status, ...)
            VALUES (?, ?, ?, ...)
            ON CONFLICT (id) DO UPDATE SET ...
            """, entity.toParams());
    }
}
```

## Monitoring Strangler Progress

```java
@Component
public class StranglerMetrics {
    private final MeterRegistry registry;
    private final Counter legacyCalls;
    private final Counter newCalls;
    private final Counter mismatches;

    public StranglerMetrics(MeterRegistry registry) {
        this.registry = registry;
        this.legacyCalls = Counter.builder("strangler.calls.legacy").register(registry);
        this.newCalls = Counter.builder("strangler.calls.new").register(registry);
        this.mismatches = Counter.builder("strangler.data.mismatch").register(registry);
    }

    public void recordMismatched(String entityType) {
        mismatches.increment();
        Gauge.builder("strangler.mismatch.ratio", this, c ->
            c.mismatches.getCount() / Math.max(1, c.legacyCalls.getCount()))
            .tag("entity", entityType)
            .register(registry);
    }
}
```

## Key Insight

> **Strangler fig is about risk management, not about the migration speed.** The goal is to have working software throughout the migration. If you're going faster than you can verify correctness, you're doing big-bang rewrite disguised as strangler fig. The verification phase (parallel run) is not optional.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| No feature flag mechanism | Can't gradually shift traffic | Implement before starting |
| Skipping parallel verification | Data corruption from bugs | Always run parallel until verified |
| Migrating without rollback | Catastrophic failures | Keep legacy readable until 100% verified |
| Exposing partial feature | Wrong user experience | Feature complete before strangling |
| No metrics on migration | Can't see progress | Track migrated %, mismatches, traffic |
