# Metrics Architecture

## What It Does

System for collecting, storing, and querying application metrics. Provides quantitative visibility into system health, performance, and business KPIs — essential for alerting and capacity planning.

## Why It Matters

Without metrics, you don't know what's happening:

```
Without Metrics:
Service seems slow → Why? → No idea → Guess → Migrations fail
                     → "Works on my machine" → Fire fighting daily

With Metrics:
Service slow → Dashboards show latency spike on /api/orders
            → Alert fires → On-call investigates
            → Sees DB query taking 5s → Index missing → Fixed in 10 min

Result: Fast feedback loop, data-driven decisions
```

## Metrics Types

```
1. COUNTER: Incremental value (requests, errors, completed tasks)
   - Only goes up, resets to 0 on restart
   - Usage: HTTP requests, orders completed, errors

2. GAUGE: Point-in-time value (queue size, memory used, active connections)
   - Can go up and down
   - Usage: Current values at measurement time

3. HISTOGRAM: Distribution of values (request duration, response sizes)
   - Buckets for percentile calculation
   - Usage: Latency, payload sizes, file sizes
```

## Micrometer Integration

```java
@Configuration
public class MetricsConfig {
    @Bean
    public MeterRegistry meterRegistry(MeterRegistryMixer mixer) {
        return new MeterRegistryMixer(
            new PrometheusMeterRegistry(PrometheusConfig.DEFAULT),
            new AtlasMeterRegistry(AtlasConfig.DEFAULT)
        );
    }
}

@Service
public class OrderMetricsService {
    private final MeterRegistry registry;

    public OrderMetricsService(MeterRegistry registry) {
        this.registry = registry;
    }

    // Counter for counting events
    public void recordOrderCreated(Order order) {
        Counter.builder("orders.created")
            .tag("customer_tier", order.getCustomerTier().name())
            .tag("order_source", order.getSource().name())
            .register(registry)
            .increment();
    }

    // Timer for measuring duration
    public <T> T recordOrderProcessing(Supplier<T> action) {
        return Timer.builder("order.processing.duration")
            .description("Time to process an order")
            .publishPercentiles(0.5, 0.95, 0.99)
            .publishPercentileHistogram()
            .register(registry)
            .record(action);
    }

    // Gauge for current values
    public void recordQueueSize(int size) {
        Gauge.builder("order.queue.size", () -> size)
            .description("Current order processing queue size")
            .register(registry);
    }
}
```

## Business Metrics

```java
@Service
public class BusinessMetrics {
    private final MeterRegistry registry;
    private final Clock clock;

    public void recordOrderValue(Order order) {
        registry.summary("order.value.usd",
            Tags.of("currency", "USD"),
            order.getTotalAmount().doubleValue());
    }

    public void recordCustomerAcquisition(Customer customer) {
        Counter.builder("customers.acquired")
            .tag("tier", customer.getTier().name())
            .tag("channel", customer.getAcquisitionChannel().name())
            .register(registry)
            .increment();
    }

    public void recordSlowQuery(long durationMs) {
        Timer.builder("db.query.slow")
            .publishPercentileHistogram()
            .publishPercentiles(0.95, 0.99)
            .register(registry)
            .record(Duration.ofMillis(durationMs));
    }
}
```

## Multi-Dimensional Metrics

```java
@Service
public class HttpMetrics {
    private final MeterRegistry registry;

    public <T> T recordRequest(HttpRequest request, HttpResponse response,
                               Supplier<T> action) throws Exception {
        Timer timer = Timer.builder("http.request.duration")
            .tag("method", request.getMethod())
            .tag("uri", categorizeUri(request.getPath()))
            .tag("status", String.valueOf(response.getStatus()))
            .tag("status_family", categorizeStatus(response.getStatus()))
            .description("HTTP request duration")
            .publishPercentileHistogram()
            .register(registry);

        return timer.record(action);
    }

    private String categorizeStatus(int status) {
        return switch (status / 100) {
            case 2 -> "success";
            case 3 -> "redirect";
            case 4 -> "client_error";
            case 5 -> "server_error";
            default -> "unknown";
        };
    }

    private String categorizeUri(String path) {
        // Normalize URIs to prevent cardinality explosion
        if (path.startsWith("/api/orders/")) {
            return "/api/orders/{id}";
        }
        if (path.startsWith("/api/products/")) {
            return "/api/products/{id}";
        }
        return path;
    }
}
```

## Alert Definitions

```yaml
# Prometheus alerting rules
groups:
  - name: order-service-alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          / sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate on {{ $labels.instance }}"
          description: "Error rate is {{ $value |printf \"%.2f\" }}%"

      - alert: SlowResponseTime
        expr: |
          histogram_quantile(0.95,
            sum(rate(http_request_duration_seconds_bucket[5m])) by (le)) > 2
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "95th percentile response time above 2s"
          description: "Current p95 is {{ $value |printf \"%.2f\" }}s"

      - alert: QueueBacklog
        expr: order_queue_size > 1000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Order queue backlog growing"
          description: "{{ $value }} orders waiting"
```

## Health-Based Metrics

```java
@Component
public class HealthMetricsCollector {
    private final MeterRegistry registry;
    private final HealthIndicators healthIndicators;

    @Scheduled(fixedRate = 30000)
    public void collectHealthMetrics() {
        Map<String, Health> results = healthIndicators.health();

        for (Map.Entry<String, Health> entry : results.entrySet()) {
            String component = entry.getKey();
            Health health = entry.getValue();

            Gauge.builder("health.status")
                .tag("component", component)
                .register(registry)
                .set(health.getStatus() == Status.UP ? 1 : 0);

            if (health.getDetails() != null) {
                health.getDetails().forEach((key, value) -> {
                    if (value instanceof Number) {
                        Gauge.builder("health.detail")
                            .tag("component", component)
                            .tag("metric", key)
                            .register(registry)
                            .set(((Number) value).doubleValue());
                    }
                });
            }
        }
    }
}
```

## Key Insight

> **Metrics are leading indicators — they tell you something is about to go wrong before it does.** Use RED (Rate, Errors, Duration) for services and USE (Utilization, Saturation, Errors) for resources. Alert on symptoms, not causes.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Too many metrics | Noisy, expensive | Focus on actionable metrics |
| No cardinality control | Metrics explosion | Normalize dynamic labels |
| Alerting on % of maximum | Not actionable | Alert on actual user impact |
| No dashboard organization | Can't find anything | Group by service, tier |
| Metrics that don't drive action | Wasted effort | Only collect what you act on |
