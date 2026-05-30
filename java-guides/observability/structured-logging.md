# Structured Logging

## What It Does

Machine-parseable log output in JSON format that can be indexed, searched, and analyzed by log aggregation platforms (ELK, Datadog, Coralogix, Loki).

## Why It Matters

```
Unstructured (dev format):
2024-01-15 10:23:45 INFO  [order-service] Order created for customer 123
2024-01-15 10:23:45 DEBUG [order-service] Loading product from cache
2024-01-15 10:23:46 ERROR [order-service] Failed to process payment

Analyst queries:
- "Find all error logs"          ? grep ERROR
- "Find orders for customer 123" ? grep "customer 123"
- "Match error + order creation"? grep ERROR + grep "customer 123" + correlate manually
```

```
Structured (JSON for prod):
{"timestamp":"2024-01-15T10:23:45.123Z","level":"INFO","service":"order-service",
 "traceId":"abc123","customerId":"123","orderId":"order-456","action":"order.created"},
{"timestamp":"2024-01-15T10:23:45.456Z","level":"DEBUG","service":"order-service",
 "traceId":"abc123","cacheHit":true,"productId":"prod-789"},
{"timestamp":"2024-01-15T10:23:46.789Z","level":"ERROR","service":"order-service",
 "traceId":"abc123","errorCode":"PAYMENT_DECLINED","customerId":"123","durationMs":234}

Analyst queries:
- "Find all errors with traceId abc123": traceId=abc123 AND level=ERROR
- "Count orders per customer": SELECT COUNT(*) GROUP BY customerId
- "P50/P95 latency by action": SELECT percentile_cont(0.5) GROUP BY action
```

## JSON Logging with Logback

```xml
<!-- logback-spring.xml -->
<configuration>
    <appender name="JSON_CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="ch.qos.logback.contrib.encoder.JsonEncoder">
            <jsonFormatter class="ch.qos.logback.contrib.jackson.ObjectFormatter">
                <timestampFormat>yyyy-MM-dd'T'HH:mm:ss.SSSXXX</timestampFormat>
            </jsonFormatter>
            <appendLineSeparator>true</appendLineSeparator>
        </encoder>
    </appender>

    <!-- Async for minimal performance impact -->
    <appender name="ASYNC_JSON" class="ch.qos.logback.classic.AsyncAppender">
        <appender-ref ref="JSON_CONSOLE"/>
        <queueSize>512</queueSize>
        <discardingThreshold>0</discardingThreshold>
        <includeCallerData>false</includeCallerData>
    </appender>

    <springProfile name="prod">
        <root level="INFO">
            <appender-ref ref="ASYNC_JSON"/>
        </root>
    </springProfile>
</configuration>
```

## Custom JSON Fields with MDC

```java
@Service
@Slf4j
public class OrderService {
    private static final Logger LOG = LoggerFactory.getLogger(OrderService.class);

    public void createOrder(OrderCreateRequest request) {
        // Add structured context with MDC
        MDC.put("orderId", order.getId().toString());
        MDC.put("customerId", customerId.toString());
        MDC.put("action", "order.created");

        try {
            Order order = orderRepository.save(order);
            LOG.info("Order created successfully");
            return order;
        } catch (Exception e) {
            MDC.put("errorCode", "ORDER_CREATE_FAILED");
            MDC.put("errorMessage", e.getMessage());
            LOG.error("Failed to create order");
            throw e;
        } finally {
            MDC.clear();
        }
    }
}
```

### MDC Spring Filter

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class StructuredLoggingFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req,
                                    HttpServletResponse res,
                                    FilterChain chain) {
        String correlationId = req.getHeader("X-Correlation-ID");
        if (correlationId == null) {
            correlationId = UUID.randomUUID().toString();
        }

        MDC.put("traceId", correlationId);
        MDC.put("tenantId", extractTenantId(req));
        MDC.put("httpMethod", req.getMethod());
        MDC.put("httpUri", req.getRequestURI());

        long startTime = System.currentTimeMillis();
        try {
            chain.doFilter(req, res);
        } finally {
            MDC.put("responseTime", String.valueOf(System.currentTimeMillis() - startTime));
            MDC.put("httpStatus", String.valueOf(res.getStatus()));
            MDC.clear();
        }
    }
}
```

## Logback JSON Format Example

```json
{
  "timestamp": "2024-01-15T10:23:45.123Z",
  "level": "ERROR",
  "logger": "com.example.order.OrderService",
  "message": "Failed to create order",
  "traceId": "abc123-def456",
  "customerId": "cust-789",
  "orderId": "order-456",
  "errorCode": "VALIDATION_FAILED",
  "durationMs": 45,
  "thread": "http-nio-8080-exec-10",
  "host": "order-service-7d8b4-xkq9p"
}
```

## Query Patterns by Platform

### Elasticsearch / Kibana Queries

```
# All errors for a specific trace
traceId:"abc123" AND level:ERROR

# Find slow requests
service:"order-service" AND durationMs:>1000

# Count orders by customer
termsaggy:customerId
```

### Grafana Loki / Promtail

```yaml
# promtail.yaml
scrape_configs:
  - job_name: spring_logs
    static_configs:
      - targets:
          - localhost
        labels:
          app: order-service
          __path__: /var/log/order-service/*.log
    pipeline_stages:
      - json:
          expressions:
            timestamp: timestamp
            level: level
            traceId: traceId
            action: action
      - labels:
          level:
          action:
          service:
```

## Log Levels Guidelines

| Level | When | Example |
|-------|------|---------|
| **ERROR** | Operation failed, needs attention | Payment declined, DB connection failed |
| **WARN** | Unexpected but handled | Retry succeeded, rate limit approached |
| **INFO** | Major business operation | Order created, payment processed, user logged in |
| **DEBUG** | Development troubleshooting | Cache hit/miss, method entry/exit |
| **TRACE** | Very detailed, frame-by-frame | Parsing details, loop iterations |

## Sampling for High-Volume Logs

```java
@Service
public class SampledLogger {
    private final Logger LOG = LoggerFactory.getLogger(getClass());
    private final OpenTelemetry openTelemetry;

    public void logexpensiveOperation(Request request) {
        // Only log 10% of these expensive operations
        Sampler sampler = Sampler.traceIdBasedSampler(0.1);
        if (sampler.shouldSample(null, UUID.randomUUID().toString(), "expensiveOp",
            SpanKind.INTERNAL, null, null).decision == SamplerResult.RECORD_AND_SAMPLE) {
            LOG.info("Expensive operation executed", request.getTraceInfo());
        }
    }
}
```

## Key Insight

> **Log for machines, not humans.** Structured JSON logs let you query by any field, build dashboards on any metric, and correlate across services by traceId. Unstructured "human-readable" logs can't be queried efficiently and require fragile regex parsing.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Logging sensitive data | PCI-DSS/GDPR violations | MDC filter to redact fields |
| `System.out.println` | Not captured by log aggregation | Use structured logger |
| Logs without correlation ID | Can't trace cross-service | Always include traceId |
| Excessive DEBUG logging | Performance hit, log flood | Use conditional logging |
| String concatenation in logs | `log.debug("order: " + order)` evaluated even when DEBUG disabled | `log.debug("order: {}", order)` |
