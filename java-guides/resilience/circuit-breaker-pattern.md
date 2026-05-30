# Circuit Breaker Pattern

## What It Does

Wraps calls to external services with a state machine that trips open when failure rate exceeds a threshold, failing fast instead of timing out. This prevents cascading failures when a downstream service is down.

## When to Use

- Calls to external payment gateways
- Third-party API integrations (weather, maps, legacy systems)
- Database connections in degraded state
- Any remote call where prolonged failure would exhaust threads

## Why It Matters

Without circuit breakers, one failing service propagates failure across the call chain:

```mermaid
flowchart LR
    R[Request] --> SA[Service A]
    SA --> SB[Service B]
    SB --> SC[Service C<br/>DOWN]

    SB -.->|threads wait| TW[timeout × 1000 concurrent]
    TW -.->|exhausts| SA

    SC -.->|cascades| FAIL[Entire system failure]

    style SC fill:#ffcdd2
    style FAIL fill:#ffcdd2
```

Circuit breaker trips → requests fail fast → Service A healthy → other requests don't hang.

### Circuit Breaker State Machine

```mermaid
stateDiagram-v2
 [*] --> CLOSED
    CLOSED --> OPEN : failure rate > 50%
    OPEN --> HALF_OPEN : waitDuration exceeded
    HALF_OPEN --> CLOSED : 3 test calls succeed
    HALF_OPEN --> OPEN : test call fails
    OPEN --> [*] : manual reset

    note on CLOSED
        Normal operation
        All calls pass through
    end note
    note on OPEN
        Fail fast
        Calls return fallback
 end note
    note on HALF_OPEN
        Probe recovery
        Limited calls allowed
    end note
```

## Implementation with Resilience4j

### Basic Circuit Breaker

```java
@Configuration
public class ResilienceConfig {
    @Bean
    public CircuitBreakerRegistry circuitBreakerRegistry() {
        return CircuitBreakerRegistry.of(
            CircuitBreakerConfig.custom()
                .slidingWindowSize(10)                 // Evaluate over last 10 calls
                .failureRateThreshold(50)             // Trip at 50% failure rate
                .waitDurationInOpenState(Duration.ofSeconds(15)) // Stay open for 15s
                .permittedNumberOfCallsInHalfOpenState(3) // Allow 3 test calls
                .minimumNumberOfCalls(5)              // Need 5 calls before calculation
                .build()
        );
    }
}
```

```java
@Service
@Slf4j
public class PaymentGatewayClient {
    private final CircuitBreaker circuitBreaker;
    private final WebClient webClient;

    public PaymentGatewayClient(CircuitBreakerRegistry registry, WebClient.Builder builder) {
        this.circuitBreaker = registry.circuitBreaker("payment-gateway");
        this.webClient = builder.baseUrl("https://payment.example.com").build();
    }

    public PaymentResult charge(Order order) {
        Supplier<PaymentResult> supplier = () -> webClient.post()
            .uri("/charges")
            .bodyValue(toChargeRequest(order))
            .retrieve()
            .bodyToMono(PaymentResult.class)
            .block();

        return Decorators.ofSupplier(supplier)
            .withCircuitBreaker(circuitBreaker)
            .withFallback(List.of(Exception.class),
                e -> {
                    log.warn("Circuit breaker fallback: {}", e.getMessage());
                    return PaymentResult.declined("Payment service temporarily unavailable");
                })
            .execute();
    }
}
```

### Circuit Breaker Events (Monitoring)

```java
@EventListener
public void onCircuitBreakerEvent(Event[] events) {
    for (Event event : events) {
        if (event instanceof CircuitBreakerOnStateTransitionEvent) {
            CircuitBreakerOnStateTransitionEvent e = (CircuitBreakerOnStateTransitionEvent) event;
            log.warn("Circuit breaker state change: {} → {}",
                e.getStateTransition().getFromState(),
                e.getStateTransition().getToState());
        }
        if (event instanceof CircuitBreakerOnFailureRateExceededEvent) {
            log.error("Circuit breaker failure rate exceeded threshold");
        }
    }
}
```

## State Machine Diagram

```
                    ┌─────────────────────────────────────────┐
                    │                                         │
                    ▼                                         │
              ┌──────────┐      failure rate     ┌──────────┐
   CLOSED ───►│  OPEN    │ ────────────────────►│ HALF-OPEN│
              └──────────┘      timeout         └──────────┘
                    ▲             passes              │
                    │                                    │
                    │        success rate < threshold   │
                    └────────────────────────────────────┘

    CLOSED:    Normal operation, all calls pass through
    OPEN:      Calls fail fast with fallback
    HALF-OPEN: Test calls allowed to check if service recovered
```

## States Explained

| State | Behavior | Enter When |
|-------|----------|------------|
| **CLOSED** | Normal operation; calls pass through | Initial state |
| **OPEN** | Calls fail immediately with fallback | Failure rate > threshold |
| **HALF_OPEN** | Limited test calls;failure → OPEN, success → CLOSED | Wait duration elapsed |

## Retry + Circuit Breaker Combined

Resilience4j allows stacking multiple decorators:

```java
public PaymentService(PaymentGatewayClient client, CircuitBreakerRegistry cbRegistry,
                      RetryRegistry retryRegistry) {
    CircuitBreaker circuitBreaker = cbRegistry.circuitBreaker("payment");
    Retry retry = retryRegistry.retry("payment");

    this.delegatingPaymentService = Decorators.ofSupplier(client::charge)
        .withRetry(retry)
        .withCircuitBreaker(circuitBreaker)
        .withFallback(List.of(Exception.class),
            e -> PaymentResult.declined("Payment unavailable"))
        .execute();
}
```

## Custom Circuit Breaker with Spring

```java
@Service
@Slf4j
public class ResilientProductService {
    private final AtomicReference<CircuitState> state = new AtomicReference<>(CircuitState.CLOSED);
    private final AtomicInteger failureCount = new AtomicInteger(0);
    private final AtomicInteger successCount = new AtomicInteger(0);
    private volatile Instant lastFailureTime;
    private final Duration openDuration = Duration.ofSeconds(30);
    private final int failureThreshold = 5;

    private static final int HALF_OPEN_SUCCESS_THRESHOLD = 2;

    public Product fetchProduct(UUID productId) {
        CircuitState currentState = state.get();

        if (currentState == CircuitState.OPEN) {
            if (Duration.between(lastFailureTime, Instant.now()).compareTo(openDuration) > 0) {
                // Transition to HALF_OPEN
                state.set(CircuitState.HALF_OPEN);
                successCount.set(0);
            } else {
                throw new ServiceUnavailableException("Product service is currently unavailable");
            }
        }

        try {
            Product product = productClient.fetch(productId);
            recordSuccess();
            return product;
        } catch (Exception e) {
            recordFailure();
            throw e;
        }
    }

    private void recordSuccess() {
        if (state.get() == CircuitState.HALF_OPEN) {
            if (successCount.incrementAndGet() >= HALF_OPEN_SUCCESS_THRESHOLD) {
                state.set(CircuitState.CLOSED);
                failureCount.set(0);
                log.info("Circuit breaker CLOSED (half-open success)");
            }
        } else {
            failureCount.set(0);
        }
    }

    private void recordFailure() {
        lastFailureTime = Instant.now();
        int failures = failureCount.incrementAndGet();
        if (state.get() == CircuitState.HALF_OPEN) {
            state.set(CircuitState.OPEN);
            log.warn("Circuit breaker OPEN (half-open failure)");
        } else if (failures >= failureThreshold) {
            state.set(CircuitState.OPEN);
            log.error("Circuit breaker OPEN due to {} consecutive failures", failures);
        }
    }

    private enum CircuitState { CLOSED, OPEN, HALF_OPEN }
}
```

## Metrics for Monitoring

```java
// Expose circuit breaker metrics to Prometheus
// CircuitBreakerRegistry creates metrics automatically via Micrometer

// Key metrics to monitor:
circuitBreaker.calls (count)           // total calls
circuitBreaker.calls.succeeded        // successful calls
circuitBreaker.calls.failed           // failed calls
circuitBreaker.calls.not.permitted    // rejected calls (OPEN state)
circuitBreaker.state                   // current state (0=CLOSED, 1=HALF_OPEN, 2=OPEN)
circuitBreaker.failureRate             // percentage
```

## Key Insight

> **Circuit breaker != retry**. Retry tries the same call again immediately. Circuit breaker trips when failures exceed a threshold and stays open long enough for the downstream service to recover. Combining both: _retry_ handles transient failures, _circuit breaker_ prevents cascading failures from sustained outages.

## Comparison: Resilience4j vs Spring Retry vs Hystrix

| Aspect | Resilience4j | Spring Retry | Hystrix (deprecated) |
|--------|-------------|--------------|--------------------|
| Circuit Breaker | Check Yes | X No | Check Yes |
| Retry | Check Yes | Check Yes | Check Yes (embedded) |
| Bulkhead | Check Yes | X No | Check Yes |
| Rate Limiter | Check Yes | X No | X No |
| Maintenance | Active | Active | Warning Deprecated |
| Spring Boot 3.x support | Check Yes | Check Yes | X No (removed from 3.x) |

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Catch-all fallback returning `null` | Caller gets null, NPE later | Throw specific exception or return Optional |
| Circuit breaker on internal service calls | Too many "failures" from normal errors | Use only for truly external/unreliable deps |
| Not monitoring OPEN state | Outages go undetected | Alert on circuit breaker state transitions |
| Half-open probe not working | Service recovers but breaker stays open | Ensure half-open calls actually test the dependency |
