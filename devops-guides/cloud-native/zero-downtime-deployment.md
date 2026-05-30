# Zero-Downtime Deployment

## What It Does

Deployment strategy that ensures no requests fail during version updates. Combines graceful shutdown, health probes, and deployment tooling to achieve continuous availability.

## Why It Matters

A deployment that causes 1% of requests to fail means:
- 10,000 RPS × 1% failure × 60 seconds = 6,000 failed requests
- Affected users get errors, potentially lost transactions
- Postmortem, customer complaints, trust damage

```
Without zero-downtime:
Deploy v1.2.0 → 30s downtime during pod restart → 500 errors for all users

With zero-downtime:
Deploy v1.2.0 → Traffic drains from terminating pods → 0 errors
```

## The Three Pillars

### 1. Graceful Shutdown (Application)

```yaml
# application.yml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

```java
@Configuration
public class GracefulShutdownConfig {
    @Bean
    public DisposableBean executorShutdown(TaskExecutor executor) {
        return () -> {
            executor.shutdown();
            try {
                if (!executor.awaitTermination(30, TimeUnit.SECONDS)) {
                    executor.shutdownNow();
                }
            } catch (InterruptedException e) {
                executor.shutdownNow();
                Thread.currentThread().interrupt();
            }
        };
    }
}
```

### 2. Kubernetes Drain Process

```
kubectl rollout restart deployment/order-service

1. New pod created with v1.2.0 image
2. Pod starts, health probes begin checking
3. Pod becomes READY (readiness probe passes)
4. kube-proxy updates endpoints → traffic flows to new pod
5. Old pod receives SIGTERM
6. Old pod stops accepting new connections (readiness fails)
7. In-flight requests complete within grace period
8. Old pod exits (SIGKILL after grace period)
```

### 3. Connection Draining

```yaml
# Kubernetes Service with connection draining
apiVersion: v1
kind: Service
spec:
  sessionAffinity: ClientIP
  # Pods won't immediately stop receiving traffic
  # old_pod → waits for in-flight requests to drain
```

## Deployment Checklist

```yaml
# deployment.yaml — complete zero-downtime configuration
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 3                    # Min 3 for zero-downtime during update
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0         # Never reduce available pods
      maxSurge: 1               # One extra pod during rollout
  minReadySeconds: 15            # Wait 15s after startup before marking ready
  selector:
    matchLabels:
      app: order-service
  template:
    spec:
      terminationGracePeriodSeconds: 45  # >= shutdown timeout + buffer
      containers:
        - name: order-service
          image: myregistry/order-service:${VERSION}
          ports:
            - containerPort: 8080
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 5"]  # Let kube-proxy propagate
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
            failureThreshold: 1
            successThreshold: 1
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
            failureThreshold: 3
          resources:
            requests:
              memory: "256Mi"
              cpu: "100m"
            limits:
              memory: "512Mi"
              cpu: "500m"
```

## Readiness Probe Should Fail During Shutdown

```java
@Component
public class ShutdownReadinessDetector implements HealthIndicator {
    private final AtomicBoolean shuttingDown = new AtomicBoolean(false);

    public void startShutdown() {
        shuttingDown.set(true);
    }

    @Override
    public Health health() {
        if (shuttingDown.get()) {
            return Health.down()
                .withDetail("reason", "Application is shutting down")
                .build();
        }
        return Health.up().build();
    }
}

// In your shutdown hook
@PreDestroy
public void onShutdown() {
    readinessDetector.startShutdown();
}
```

## Database Migration Strategy

The hardest part of zero-downtime deployment.

```
Legacy approach: Deploy schema migration + application change together
→ v1.1.0 expects column X, deploy adds column X
→ But what if new code tries to read column X before migration runs?

Safe approach: Expand-Contract pattern

Step 1: Deploy v1.1.0 (app change only)
         - Code writes to old_schema + new_schema
         - Both columns exist

Step 2: Run migration (adds new column)
         - Data backfilled from old column

Step 3: Deploy v1.2.0 (removes old code)
         - Code reads only new_schema
         - Delete old column via migration
```

### Expand-Contract Migration Example

```sql
-- Step 1: Add new column, keep old column
ALTER TABLE orders ADD COLUMN new_customer_email VARCHAR(255);

-- Step 2: Backfill new column
UPDATE orders SET new_customer_email = customer_email;

-- Step 3: Deploy new application code that writes to new_customer_email

-- Step 4: After all instances updated, drop old column
ALTER TABLE orders DROP COLUMN customer_email;
```

### Flyway / Liquibase Safe Patterns

```yaml
# Always add column, never rename or drop in same release
# Mark migration as breaking only when old column is fully gone

# V1__add_new_email_column.sql
ALTER TABLE orders ADD COLUMN new_email VARCHAR(255);

# V2__backfill_new_email.sql
UPDATE orders SET new_email = old_email;

# V3__drop_old_email_column.sql (only after all app instances use new column)
ALTER TABLE orders DROP COLUMN old_email;
```

## Testing Zero-Downtime

```java
@Test
void shouldCompleteInFlightRequestsDuringShutdown() throws Exception {
    // Start endpoint that takes 20 seconds
    CompletableFuture<String> response = restTemplate.getForEntity(
        "/api/slow-request", String.class);

    // Give request time to start processing
    Thread.sleep(500);

    // Initiate graceful shutdown
    applicationContext.close();

    // Verify: request completed successfully (not 500 error)
    String result = response.get(30, TimeUnit.SECONDS).getBody();
    assertThat(result).isEqualTo("OK");
}
```

## Common Problems

| Symptom | Cause | Solution |
|---------|-------|----------|
| Requests still routed to terminating pod | `preStop` hook missing | Add `sleep 5` to preStop |
| Pod killed before requests complete | `terminationGracePeriodSeconds` too short | Increase to >= shutdown timeout + 15s |
| Readiness probe same as liveness | Kubernetes restarts pod during shutdown | Separate probes; readiness should fail on shutdown |
| Requests timeout during rollout | `readinessProbe.initialDelaySeconds` too high | Keep initialDelay reasonable (< 20s) |
| Long startup causes slow rollout | Application large, JVM warmup takes time | JVM warmup optimizations, `minReadySeconds` tuning |

## Key Insight

> **Zero-downtime requires three things working together:** application graceful shutdown (stops accepting but finishes in-flight), Kubernetes readiness probe (traffic removed BEFORE SIGTERM), and `terminationGracePeriodSeconds` providing enough time for both. If any one breaks, users see errors.

## Blue-Green Alternative

```
For truly critical services, blue-green offers stronger guarantees:
- Two identical environments (blue=old, green=new)
- Switch traffic atomically by updating Service selector
- Rollback is instant (just switch back)

Tradeoff:
- Requires 2x infrastructure
- Database migrations must still be safe
- Not "zero-downtime" for DB schema changes
```
