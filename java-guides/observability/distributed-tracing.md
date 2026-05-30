# Distributed Tracing

## What It Does

Instruments requests across service boundaries with a unique trace ID propagated via HTTP headers or message metadata. All spans (units of work) sharing the same trace ID form a complete request waterfall.

## When to Use

- Requests that span multiple microservices
- Latency investigation in distributed systems
- Understanding cross-service dependencies
- SLA violation root cause analysis

## Why It Matters

Traditional logging is per-service. Debugging a 5-service request means grepping 5 different logs and correlating by request ID manually. Distributed tracing links all spans automatically:

```mermaid
flowchart TB
    subgraph trace["trace-id: abc123"]
        OS["order-service POST /orders<br/>245ms"]
        V[validate-request<br/>5ms]
        DB["DB insert<br/>30ms"]
        IS["inventory-service.call<br/>180ms"]
        HTTP[HTTP GET /inventory/123<br/>50ms]
        CACHE[cache lookup<br/>2ms]
        EVENT[publish-event<br/>25ms]

        OS --> V --> DB --> IS --> HTTP
        IS --> CACHE
        OS --> EVENT
    end

    style trace fill:#e3f2fd
```

## Implementation: OpenTelemetry

### Trace Configuration

```java
@Configuration
public class OpenTelemetryConfig {
    @Bean
    public OpenTelemetry openTelemetry() {
        return OpenTelemetry.builder()
            .setTracerProvider(TracerProvider.builder()
                .addSpanProcessor(BatchSpanProcessor.builder(
                    OtlpGrpcSpanExporter.builder()
                        .setEndpoint("http://collector:4317")
                        .build())
                    .setMaxQueueSize(2048)
                    .setScheduleDelay(5, TimeUnit.SECONDS)
                    .build())
                .build())
            .build();
    }

    @Bean
    public Tracer tracer(OpenTelemetry openTelemetry) {
        return openTelemetry.getTracer("order-service", "1.0.0");
    }
}
```

### Automatic Instrumentation (Java Agent)

For Spring Boot, use the OpenTelemetry Java agent (-javaagent flag):

```bash
java -javaagent:opentelemetry-javaagent.jar \
     -Dotel.service.name=order-service \
     -Dotel.exporter.otlp.endpoint=http://collector:4317 \
     -Dotel.instrumentation.spring-web.enabled=true \
     -Dotel.instrumentation.jdbc.enabled=true \
     -jar order-service.jar
```

This automatically creates spans for:
- HTTP client/server calls
- JDBC queries
- RabbitMQ/Kafka send/receive
- Redis calls
- Custom spans you add

### Custom Spans in Code

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final Tracer tracer;
    private final InventoryServiceClient inventoryClient;

    public OrderResult createOrder(CreateOrderRequest request) {
        Span span = tracer.spanBuilder("OrderService.createOrder")
            .setAttribute("order.customerId", request.customerId().toString())
            .setAttribute("order.lines", request.lines().size())
            .startSpan();

        try (Scope scope = span.makeCurrent()) {
            // Your code
            Order order = Order.create(request.customerId(), request.lines());

            Span inventorySpan = tracer.spanBuilder("inventory.check")
                .setAttribute("inventory.productCount", request.lines().size())
                .startSpan();
            try (Scope invScope = inventorySpan.makeCurrent()) {
                inventoryClient.checkAvailability(request.lines());
            } finally {
                inventorySpan.end();
            }

            orderRepository.save(order);

            span.setAttribute("order.totalPrice", order.getTotalPrice().doubleValue());
            span.setStatus(StatusCode.OK);
            return toResult(order);

        } catch (Exception e) {
            span.recordException(e);
            span.setStatus(StatusCode.ERROR, e.getMessage());
            throw e;
        } finally {
            span.end();
        }
    }
}
```

## Trace Context Propagation

### HTTP (W3C Trace Context)

When calling downstream services:

```java
@Service
public class RestClient {
    private final RestTemplate restTemplate;
    private final ContextPropagation propagation;

    public InventoryDTO getInventory(UUID productId) {
        HttpHeaders headers = new HttpHeaders();
        propagateToHeaders(headers);  // Adds trace context headers

        return restTemplate.exchange(
            "http://inventory-service/api/inventory/{id}",
            HttpMethod.GET,
            new HttpEntity<>(headers),
            InventoryDTO.class,
            productId
        ).getBody();
    }

    private void propagateToHeaders(HttpHeaders headers) {
        Span currentSpan = Span.current();
        headers.add("traceparent", currentSpan.getSpanContext().toTraceParent());
        // For B3 (Zipkin) compatibility:
        // headers.add("X-B3-TraceId", traceId);
        // headers.add("X-B3-SpanId", spanId);
    }
}
```

### Messaging (Kafka/RabbitMQ)

```java
// Producer adds trace context to message headers
@Bean
public KafkaTemplate<String, Object> tracingKafkaTemplate(
        KafkaTemplate<String, Object> delegate,
        OpenTelemetry openTelemetry) {

    return new KafkaTemplate<>(delegate.getProducerFactory()) {
        @Override
        public void send(String topic, String key, Object value,
                       @Nullable Headers headers) {
            Headers tracingHeaders = headers != null ? headers : new RecordHeaders();
            Span.current().getSpanContext().injectInto(tracingHeaders);
            delegate.send(topic, key, value, tracingHeaders);
        }
    };
}

// Consumer extracts and continues trace
@Bean
public KafkaListener record KafkaListenerTracing(KafkaListenerContainerFactory factory) {
    factory.getContainerProperties().setObservationTracing(true);
    return new RecordKafkaListenerContainerFactory(factory);
}
```

## Correlation ID Pattern (Lightweight Alternative)

When full distributed tracing overhead is too high, use correlation ID:

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class CorrelationIdFilter extends OncePerRequestFilter {
    public static final String CORRELATION_ID_HEADER = "X-Correlation-ID";
    public static final String CORRELATION_ID_MDC = "correlationId";

    @Override
    protected void doFilterInternal(HttpServletRequest req,
                                    HttpServletResponse res,
                                    FilterChain chain) {
        String correlationId = req.getHeader(CORRELATION_ID_HEADER);
        if (correlationId == null) {
            correlationId = UUID.randomUUID().toString();
        }

        MDC.put(CORRELATION_ID_MDC, correlationId);
        res.addHeader(CORRELATION_ID_HEADER, correlationId);

        try {
            chain.doFilter(req, res);
        } finally {
            MDC.remove(CORRELATION_ID_MDC);
        }
    }
}
```

## Trace Analysis Queries

### Jaeger / Tempo (Grafana)

```
// Find all requests with span errors
service: order-service operation: /api/orders tag: error=true

// Find slow requests
service: order-service duration: > 500ms

// Trace waterfall view
trace_id: abc123def456
```

### Custom Metrics from Traces

```java
@Service
public class TraceMetrics {
    private final MeterRegistry registry;
    private final OpenTelemetry openTelemetry;

    @PostConstruct
    public void registerCallbacks() {
        SpanProcessor spanProcessor = new SpanProcessor() {
            @Override
            public void onEnd(SpanData span) {
                if ("HTTP".equals(span.getKind().name())) {
                    registry.counter("http.server.spans",
                        "status", String.valueOf(span.getStatus().getCode().name()),
                        "operation", span.getName())
                        .increment();
                }
            }
        };
    }
}
```

## Real-World: SLA Violation Investigation

```
Problem: P99 latency spiked from 200ms to 2s

Investigation steps:
1. Look at traces for the 2s requests
2. Found: inventory-service span took 1.5s
3. Detail: Redis cache lookup took 1.5s (instead of 5ms)
4. Root cause: Redis cluster rebalancing caused connection timeout
5. Fix: Add circuit breaker + improved timeout
```

## Key Metrics

| Metric | Meaning |
|--------|---------|
| Spans per trace | Request complexity (more spans = more services) |
| Span duration | Individual operation latency |
| Error rate per span | Which operations are failing |
| Trace ID frequency | Request volume pattern |

## Comparison: OpenTelemetry vs MDC vs Custom

| Aspect | OpenTelemetry | MDC | Custom |
|--------|--------------|-----|--------|
| Setup effort | Medium (agent + config) | Low (just filter) | Low |
| Per-span attributes | Check Automatic + custom | Partial (via logger) | Manual |
| Visual waterfall | Check Jaeger/Grafana | X (logs only) | Custom build |
| Overhead | ~1-3% CPU | Minimal | Minimal |
| Automatic instrumentation | Check HTTP, DB, MQ | X | X |
| Vendor neutrality | Check (exporter configurable) | N/A | N/A |

## Data Privacy Considerations

```java
// Sensitive data must be scrubbed from trace attributes
Span span = tracer.spanBuilder("payment.process")
    .setAttribute("payment.card_last_four", "****1234")  // OK
    // .setAttribute("payment.card_number", cardNumber) // DO NOT — PCI-DSS violation
    .startSpan();

// Use OpenTelemetry's span sampling for sensitive endpoints
@Configuration
public class SensitiveEndpointSampling {
    @Bean
    public Sampler sensitiveEndpointSampler(Sampler parentSampler) {
        return Sampler.parentBased(
            new RuleBasedSampler(
                Sampler.traceIdBasedSampler(0.01), // 1% sample for sensitive
                attributes(
                    attributeKey("http.url").matches(".*/payments.*"),
                    attributeKey("db.statement").matches(".*SELECT.*")
                )
            ),
            parentSampler
        );
    }
}
```
