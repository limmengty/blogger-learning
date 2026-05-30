# Health Check Design

## What It Does

Provides standardized endpoints for load balancers, orchestrators, and monitoring systems to determine service health. Enables self-healing infrastructure by detecting failures and routing traffic away from unhealthy instances.

## Why It Matters

Without proper health checks, infrastructure can't distinguish between "slow" and "dead." Load balancers keep sending traffic to failing instances; Kubernetes can't make rescheduling decisions; orchestrators don't know when to restart pods.

```
Wrong:  Downstream failure → Service slow → LB routes to slow instance → cascade
Right:  Downstream failure → Health check fails → LB routes away → no cascade
```

## Health Check Types

### 1. Liveness Probe (Is it alive?)

Tells Kubernetes: "Should this pod be restarted?" If the process is running but wedged, liveness should fail.

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30      # Wait before first check
  periodSeconds: 10             # Check every 10s
  timeoutSeconds: 5            # 5s timeout
  failureThreshold: 3           # 3 failures = restart
  successThreshold: 1           # 1 success = healthy
```

```java
@Component
public class LivenessHealthIndicator implements HealthIndicator {
    private final AtomicBoolean alive = new AtomicBoolean(true);

    @Override
    public Health health() {
        if (alive.get()) {
            return Health.up()
                .withDetail("threadCount", Thread.activeCount())
                .withDetail("uptime", ManagementFactory.getRuntimeMXBean().getUptime())
                .build();
        }
        return Health.down()
            .withDetail("reason", "Process marked dead");
    }

    public void markDead() {
        alive.set(false);
    }
}
```

### 2. Readiness Probe (Can it accept traffic?)

Tells Kubernetes: "Should this pod receive traffic?" If startup isn't complete OR dependencies are down, readiness should fail.

```yaml
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 3
  successThreshold: 1
```

```java
@Component
public class ReadinessHealthIndicator implements HealthIndicator {
    private final AtomicBoolean ready = new AtomicBoolean(false);
    private final DependencyChecker dependencyChecker;
    private final AtomicReference<Instant> readySince = new AtomicReference<>();

    @PostConstruct
    public void init() {
        // Give time for startup initialization
        CompletableFuture.runAsync(() -> {
            try {
                performStartupValidation();
                ready.set(true);
                readySince.set(Instant.now());
            } catch (Exception e) {
                log.error("Startup validation failed", e);
            }
        });
    }

    @Override
    public Health health() {
        if (!ready.get()) {
            return Health.down()
                .withDetail("reason", "Startup not complete")
                .build();
        }

        // Check critical dependencies
        Health.Builder builder = Health.up();
        checkDatabase(builder);
        checkRedis(builder);
        checkDownstreamServices(builder);

        return builder.build();
    }

    private void checkDatabase(Health.Builder builder) {
        try {
            jdbcTemplate.execute("SELECT 1");
            builder.withDetail("database", "UP");
        } catch (Exception e) {
            builder.withDetail("database", "DOWN: " + e.getMessage());
        }
    }
}
```

### 3. Startup Probe (Is it starting?)

Prevents liveness from firing during slow startup. Only runs during container initialization.

```yaml
startupProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  initialDelaySeconds: 0
  periodSeconds: 5
  failureThreshold: 30          # 30 * 5s = 150s max startup time
  successThreshold: 1
```

## Spring Boot Actuator Configuration

```yaml
# application.yml
management:
  endpoint:
    health:
      show-details: when_authorized    # Hide details from unauthorized
      probes:
        enabled: true                   # Enable k8s probes
  health:
    livenessstate:
      enabled: true
    readinessstate:
      enabled: true
    db:
      enabled: true                      # Auto Checks database
    redis:
      enabled: true                      # Auto checks Redis
    rabbit:
      enabled: true                      # Auto checks RabbitMQ
    kafka:
      enabled: true                      # Auto checks Kafka
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
      base-path: /actuator
```

### Custom Health Contributor

```java
@Component
public class DatabasePoolHealthIndicator implements HealthIndicator {
    private final DataSource dataSource;

    @Override
    public Health health() {
        try (Connection conn = dataSource.getConnection()) {
            HikariPool pool = dataSource.getHikariPoolMXBean();
            int active = pool.getActiveConnections();
            int idle = pool.getIdleConnections();
            int total = pool.getTotalConnections();
            int waiting = pool.getThreadsAwaitingConnection();

            if (waiting > 10) {
                return Health.down()
                    .withDetail("status", "DEGRADED")
                    .withDetail("active", active)
                    .withDetail("waiting", waiting)
                    .withDetail("message", "Connection pool saturated")
                    .build();
            }

            return Health.up()
                .withDetail("active", active)
                .withDetail("idle", idle)
                .withDetail("total", total)
                .withDetail("waiting", waiting)
                .build();
        } catch (SQLException e) {
            return Health.down()
                .withDetail("error", e.getMessage())
                .build();
        }
    }
}
```

## Health Check for External Dependencies

```java
@Component
public class DependencyCircuitBreakerHealthIndicator implements HealthIndicator {
    private final Map<String, CircuitBreaker> circuitBreakers;
    private final Map<String, ServiceEndpoint> endpoints;

    @Override
    public Health health() {
        Health.Builder builder = Health.up();
        int failed = 0;

        for (Map.Entry<String, CircuitBreaker> entry : circuitBreakers.entrySet()) {
            String name = entry.getKey();
            CircuitBreaker.State state = entry.getValue().getState();

            switch (state) {
                case CLOSED -> builder.withDetail(name, "UP");
                case OPEN -> {
                    builder.withDetail(name, "DOWN");
                    failed++;
                }
                case HALF_OPEN -> builder.withDetail(name, "RECOVERING");
            }
        }

        if (failed > 0) {
            builder.status("DEGRADED")
                .withDetail("failedDependencies", failed)
                .withDetail("message", failed + " dependencies unavailable");
        }

        return builder.build();
    }
}
```

## Custom Probe Endpoint Responses

```java
@RestController
@RequestMapping("/actuator")
public class CustomProbeController {

    @GetMapping("/health/liveness")
    public ResponseEntity<Map<String, Object>> liveness() {
        return ResponseEntity.ok(Map.of(
            "status", "UP",
            "timestamp", Instant.now().toString()
        ));
    }

    @GetMapping("/health/readiness")
    public ResponseEntity<Map<String, Object>> readiness() {
        Map<String, Object> response = new HashMap<>();
        response.put("status", "UP");
        response.put("timestamp", Instant.now().toString());

        // Add dependency status
        Map<String, String> dependencies = checkDependencies();
        response.put("dependencies", dependencies);

        boolean allHealthy = dependencies.values().stream()
            .allMatch(s -> s.equals("UP"));

        if (!allHealthy) {
            return ResponseEntity.status(503).body(Map.of(
                "status", "DOWN",
                "dependencies", dependencies
            ));
        }

        return ResponseEntity.ok(response);
    }

    private Map<String, String> checkDependencies() {
        return Map.of(
            "database", checkDatabase(),
            "redis", checkRedis()
        );
    }
}
```

## Kubernetes Probes Best Practices

```yaml
spec:
  containers:
    - name: order-service
      image: order-service:latest
      ports:
        - containerPort: 8080

      # Liveness: is process alive and not wedged?
      livenessProbe:
        httpGet:
          path: /actuator/health/liveness
          port: 8080
        initialDelaySeconds: 60   # Let app fully start
        periodSeconds: 10
        failureThreshold: 3       # 30s of failures = restart

      # Readiness: can it handle traffic?
      readinessProbe:
        httpGet:
          path: /actuator/health/readiness
          port: 8080
        initialDelaySeconds: 10
        periodSeconds: 5
        failureThreshold: 3
        successThreshold: 1

      # Startup: handle slow initialization
      startupProbe:
        httpGet:
          path: /actuator/health
          port: 8080
        periodSeconds: 5
        failureThreshold: 60     # 5min max for startup
```

## Load Balancer Health Checks

### Dynamic Routing with Health Information

```java
@Service
public class HealthAwareLoadBalancer {
    private final Map<String, ServiceInstance> instances = new ConcurrentHashMap<>();
    private final HealthCheckScheduler scheduler;

    @PostConstruct
    public void init() {
        scheduler.scheduleHealthCheck("order-service", 10, TimeUnit.SECONDS);
    }

    public Optional<ServiceInstance> chooseHealthyInstance(String serviceId) {
        return instances.entrySet().stream()
            .filter(e -> e.getValue().isHealthy())
            .filter(e -> e.getValue().getWeight() > 0)
            .min(Comparator.comparingDouble(e -> e.getValue().getLoad()))
            .map(Map.Entry::getValue);
    }

    public void updateHealth(String instanceId, Health health) {
        ServiceInstance instance = instances.get(instanceId);
        if (instance != null) {
            instance.updateHealth(health);
        }
    }
}

public class ServiceInstance {
    private final String instanceId;
    private final String host;
    private final int port;
    private volatile boolean healthy = true;
    private volatile double weight = 1.0;
    private volatile double currentLoad = 0.0;

    public void updateHealth(Health health) {
        this.healthy = health.getStatus() == Status.UP;
    }
}
```

## Key Insight

> **Liveness checks your process; readiness checks your dependencies.** A service can be alive (process running) but not ready (database down). Kubernetes uses liveness to decide restart, readiness to decide traffic routing. Wrong probe types cause unnecessary restarts or traffic to failing pods.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Liveness = Readiness | Unhealthy dependency triggers restart | Separate probe types |
| No dependencies in health check | "Alive" but can't serve requests | Check all required dependencies |
| Health check does too much | Hangs, times out | Lightweight health, async deep checks |
| No probe timeout | Slow health check blocks routing | Always set timeouts |
| Initial delay too short | Container not ready | Set appropriate initialDelaySeconds |
| 100% threshold for success | Transient failures cause restarts | Allow some failure tolerance |
