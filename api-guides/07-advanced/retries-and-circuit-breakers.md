# Retries and Circuit Breakers for Resilient APIs

## What It Does

Retries handle transient failures by re-attempting failed operations. Circuit breakers prevent cascading failures by stopping calls to a failing service, giving it time to recover.

## Resilience Patterns

```mermaid
graph TD
    A["Client Call"] --> B{"Circuit Closed?"}
    B -->|Yes| C["Call Service"]
    C -->|Success| D["Record success<br/>Reset failure count"]
    C -->|Failure| E["Increment failure count"]
    E --> F{"Threshold reached?"}
    F -->|No| D
    F -->|Yes| G["Circuit Opens<br/>Fail fast"]

    G --> H["After timeout"]
    H --> I["Circuit Half-Open<br/>Allow 1 test call"]
    I -->|Success| D
    I -->|Failure| G
    D --> J["Response to client"]
    G --> J2["Response: Service Unavailable"]
```

## Resilience4j Configuration

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
    <version>2.1.0</version>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

```yaml
# application.yml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        register-health-indicator: true
        sliding-window-size: 10
        permitted-number-of-calls-in-half-open-state: 3
        sliding-window-type: COUNT_BASED
        minimum-number-of-calls: 5
        failure-rate-threshold: 50
        wait-duration-in-open-state: 30s
        automatic-transition-from-open-to-half-open-enabled: true

  retry:
    instances:
      paymentService:
        max-attempts: 3
        wait-duration: 500ms
        exponential-backoff-multiplier: 2
        retry-exceptions:
          - java.io.IOException
          - java.net.SocketTimeoutException
          - feign.FeignException.ServiceUnavailable
```

## @Retry Annotation

```java
@Service
public class PaymentService {

    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Retry(name = "paymentService", fallbackMethod = "chargeFallback")
    public Payment charge(UUID orderId, BigDecimal amount, PaymentMethod method) {
        return paymentGateway.charge(amount, method);
    }

    // Fallback: called when all retries exhausted
    public Payment chargeFallback(UUID orderId, BigDecimal amount,
            PaymentMethod method, Exception ex) {
        log.error("Payment failed for order {} after retries: {}", orderId, ex.getMessage());

        // Mark order for manual review
        orderRepository.findById(orderId).ifPresent(order -> {
            order.setStatus(OrderStatus.PAYMENT_FAILED);
            order.setPaymentFailureReason(ex.getMessage());
            orderRepository.save(order);
        });

        throw new PaymentException("Payment service unavailable, please try again");
    }
}
```

## @CircuitBreaker Annotation

```java
@Service
public class InventoryService {

    private final InventoryGateway inventoryGateway;

    @CircuitBreaker(name = "inventoryService", fallbackMethod = "checkStockFallback")
    public boolean hasStock(Long productId, int quantity) {
        return inventoryGateway.checkStock(productId, quantity);
    }

    // Called when circuit is OPEN
    public boolean checkStockFallback(Long productId, int quantity, Exception ex) {
        // Return conservative default: assume stock available
        // Or: throw exception to reject order immediately
        log.warn("Inventory service unavailable, assuming stock available for product {}", productId);
        return true;  // Conservative: allow order, might oversell
    }
}
```

## Bulkhead Pattern

```java
@Configuration
public class BulkheadConfig {

    @Bean
    public Registry< Bulkhead> bulkheadRegistry() {
        return BulkheadRegistry.of(
            BulkheadConfig.of("orderService", 10, 5),  // max 10 concurrent calls, 5 queue
            BulkheadConfig.of("paymentService", 5, 2)   // max 5 concurrent calls, 2 queue
        );
    }
}
```

```java
@Service
public class OrderService {

    @Bulkhead(name = "orderService")
    @Retry(name = "default")
    public Order createOrder(CreateOrderRequest request) {
        // Protected from overwhelming downstream services
    }
}
```

## Timeout Strategy

```java
@Configuration
public class TimeoutConfig {

    @Bean
    public Registry<Timeout> timeoutRegistry() {
        return TimeoutRegistry.of(
            TimeoutConfig.of("paymentService", Duration.ofSeconds(3)),
            TimeoutConfig.of("inventoryService", Duration.ofSeconds(1))
        );
    }
}
```

```java
@CircuitBreaker(name = "paymentService", fallbackMethod = "payFallback")
@Timeout(name = "paymentService")
public Payment charge(BigDecimal amount) {
    return paymentGateway.charge(amount);
}
```

## Key Insight

> **Retries for transient failures, circuit breakers for sustained failures, bulkhead for isolation.** Retrying a dead service wastes time. A circuit breaker gives the downstream service time to recover. A bulkhead prevents one failing service from taking down the entire system.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Retrying without backoff | Hammer the failing service | Use exponential backoff |
| Retrying non-transient failures | Wastes resources | Only retry IOException, timeout |
| No circuit breaker on slow downstream | Thread pool exhaustion | Add circuit breaker |
| Retry storm | Many clients retry simultaneously | Add jitter to backoff |
| Ignoring retry budget | Authentication tokens expire mid-retry | Use non-idempotent operation ID |
| Retry without idempotency | Duplicate charges on POST | Idempotency key on all retries |

## Docs

- [Resilience4j](https://resilience4j.io/)
- [Spring Retry](https://docs.spring.io/spring-retry/reference/)
- [Java Guides: Circuit Breaker](https://github.com/mengty/mengt.github.io/blob/main/java-guides/resilience/circuit-breaker-pattern.md)
- [Java Guides: Retry Pattern](https://github.com/mengty/mengt.github.io/blob/main/java-guides/resilience/retry-pattern.md)
