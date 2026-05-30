# Graceful Shutdown

## What It Does

Ensures in-flight requests complete and resources are released properly when a JVM process terminates. Critical for zero-downtime deployments in Kubernetes.

## Why It Matters

Without graceful shutdown:
- **Requests drop** — client gets connection reset mid-flight
- **Data loss** — messages processed but not acknowledged
- **Lock holders** — distributed locks held by terminating instance
- **Zombie work** — background jobs complete with no one to receive result

```
Kubernetes Pod terminate signal flow:
1. SIGTERM received (kubernetes sends this)
2. Stop accepting new traffic (Endpoint remove, kube-proxy update)
3. Wait for in-flight requests to complete (preStop hook: sleep)
4. SIGKILL after terminationGracePeriodSeconds (default 30s)
```

## Spring Boot Graceful Shutdown

```yaml
# application.yml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s  # Default 30s
```

### shutdown: graceful vs immediate

| Mode | Behavior | Use When |
|------|----------|----------|
| `graceful` | Wait for requests to complete | Production services |
| `immediate` | Stop immediately | Dev/test, non-HTTP workers |

## Understanding the Lifecycle

```
SIGTERMreceived
    ↓
1. Endpoint removed from Service (kube-proxy updates, new requests stop)
    ↓
2. preStop hook executes (if defined in pod spec)
    ↓
3. in-flight requests complete (or timeout)
    ↓
4. @PreDestroy beans run (cleanup logic)
    ↓
5. Non-daemon threads terminate (if main is not blocking)
    ↓
6. JVM exits
```

## PreStop Hook (Kubernetes)

```yaml
# deployment.yaml
spec:
  terminationGracePeriodSeconds: 60
  containers:
    - name: app
      lifecycle:
        preStop:
          exec:
            command: ["sh", "-c", "sleep 5"]  # Let kube-proxy propagate
```

Why `sleep 5`? Because Kubernetes removes endpoints _before_ sending SIGTERM. Without the sleep:
1. Endpoint removed
2. SIGTERM arrives
3. App starts shutting down
4. But kube-proxy hasn't propagated yet → some requests still route here briefly

## Spring Life Cycle Hooks

```java
@Component
@Slf4j
public class GracefulShutdownListener implements ApplicationListener<ContextClosedEvent> {

    @Override
    public void onApplicationEvent(ContextClosedEvent event) {
        log.info("Graceful shutdown initiated");
        // Stop new requests from being accepted
        // Wait for in-flight requests
    }
}

@Configuration
public class ShutdownConfig implements DisposableBean {
    private final ThreadPoolTaskExecutor executor;

    @Bean
    public ExecutorService taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(16);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("graceful-");
        executor.initialize();
        return executor;
    }

    @Override
    public void destroy() throws Exception {
        log.info("Shutting down task executor");
        executor.shutdown();
        if (!executor.awaitTermination(30, TimeUnit.SECONDS)) {
            executor.shutdownNow();
        }
        log.info("Task executor shutdown complete");
    }
}
```

## Jetty / Undertow Specifics

### Jetty Graceful Shutdown

```java
@Configuration
public class JettyGracefulShutdown {
    @Bean
    public GracefulShutdownGracefulShutdownEndpoint gracefulShutdownEndpoint(
            Server server) {
        GracefulShutdownGracefulShutdownEndpoint endpoint =
            new GracefulShutdownGracefulShutdownEndpoint(server);
        return endpoint;
    }
}
```

Jetty's `GracefulShutdownGracefulShutdownEndpoint` adds `/actuator/shutdown` which waits for all requests to complete before stopping.

### Undertow Graceful Shutdown

Undertow handles this natively with `server.shutdown > gradual`.

## Database Connection Drain

```java
@Component
@Slf4j
public class DatabaseConnectionDrain {
    private final DataSource dataSource;

    @PreDestroy
    public void drainConnections() {
        log.info("Draining HikariCP connections");
        if (dataSource instanceof HikariDataSource hikari) {
            // Wait for connections to return to pool before close
            hikari.softTimeout(Duration.ofSeconds(25).toMillis());
            hikari.close();
        }
    }
}
```

## Message Consumer Graceful Shutdown

```java
@Component
@Slf4j
public class KafkaConsumerShutdown {
    private final KafkaListenerEndpointRegistry registry;

    @Bean
    public DisposableBean kafkaListenerShutdown() {
        return () -> {
            log.info("Stopping Kafka listeners");
            registry.getListenerContainers().forEach(container -> {
                container.stop();
            });
            log.info("Kafka listeners stopped");
        };
    }
}
```

## HTTP Client Connection Drain

```java
@Configuration
public class HttpClientShutdown {
    @Bean
    public CloseableHttpClient httpClient() {
        RequestConfig config = RequestConfig.custom()
            .setConnectTimeout(5, TimeUnit.SECONDS)
            .setSocketTimeout(30, TimeUnit.SECONDS)
            .build();

        return HttpClientBuilder.create()
            .setDefaultRequestConfig(config)
            .build();
    }

    @PreDestroy
    public void cleanup() throws IOException {
        log.info("Shutting down HTTP client");
        // Apache HttpClient doesn't have graceful shutdown
    }
}
```

## Kubernetes Liveness vs Readiness

```
Liveness Probe: "Is this pod alive?" (if fail → restart pod)
Readiness Probe: "Can this pod receive traffic?" (if fail → remove from endpoints)

If both same endpoint: GRACEFUL SHUTDOWN WON'T WORK
Because:
1. Pod receives TERM
2. Shutdown starts
3. Liveness probe fails (app is shutting down)
4. Kubernetes RESTARTS pod (not graceful drain)
```

### Best Practice: Separate Probes

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 1
```

The shutdown handler should **fail readiness but not liveness** so Kubernetes drains the pod but doesn't restart it mid-shutdown.

## Health Endpoint Design

```java
@Component
public class ShutdownHealthIndicator implements HealthIndicator {
    private volatile boolean shuttingDown = false;

    public void initiateShutdown() {
        shuttingDown = true;
    }

    @Override
    public Health health() {
        if (shuttingDown) {
            return Health.down()
                .withDetail("reason", "Application is shutting down")
                .build();
        }
        return Health.up().build();
    }
}
```

## Test Graceful Shutdown

```java
@SpringBootTest
@DisabledIfIn_ci  // Requires actual process termination
void shouldCompleteInFlightRequestsOnShutdown() throws Exception {
    // Start a long-running request
    CompletableFuture<ResponseEntity<String>> response = restTemplate.getForEntity(
        "/api/slow-endpoint", String.class);

    // Initiate shutdown
    applicationContext.close();

    // Verify response received (not connection reset)
    assertThat(response.get(30, TimeUnit.SECONDS).getStatusCode())
        .isEqualTo(HttpStatus.OK);
}
```

## Key Insight

> **Readiness probe must fail before liveness probe during shutdown.** If they report the same health, Kubernetes will restart (kill) the pod instead of draining it. Separate these probes so Kubernetes routes traffic away but does not restart the pod.

## Checklist

- [ ] `server.shutdown: graceful`
- [ ] `spring.lifecycle.timeout-per-shutdown-phase` configured
- [ ] Readiness probe fails (`/actuator/health/readiness` → DOWN) during `ContextClosedEvent`
- [ ] Liveness probe NOT affected by shutdown (returns UP)
- [ ] `preStop` hook with sleep in pod spec (for kube-proxy propagation)
- [ ] `@PreDestroy` cleanup for resources (threads, connections, Kafka consumers)
- [ ] Non-daemon threads using proper Executors (shutdown on destroy)
- [ ] Test with `curl --max-time 60 http://pod/slow-endpoint` during `kubectl rollout restart`
