# Saga Choreography

## What It Does

Distributed saga implemented via event chains — services emit events and react to events from other services, without a central orchestrator.

## Why It Matters

Orchestration centralizes failure logic:

```mermaid
flowchart LR
    subgraph Orchestration["Saga Orchestration"]
        SO[Saga Orchestrator] --> SA[Service A]
        SO --> SB[Service B]
        SO --> SC[Service C]
    end

    style Orchestration fill:#e3f2fd
```

```mermaid
flowchart LR
    subgraph Choreography["Saga Choreography (Event-Driven)"]
        SA[Service A] -->|ORDER_CREATED| ES[Event Bus]
        SB[Service B] -->|PAYMENT_COMPLETED| ES
        SC[Service C] -->|ORDER_SHIPPED| ES
        ES --> SA
        ES --> SB
        ES --> SC
    end

    style Choreography fill:#e8f5e9
```

## Event-Driven Implementation

```java
@Service
public class OrderService {
    private final ApplicationEventPublisher publisher;

    public void createOrderSaga(Order order) {
        // Save order and publish event
        orderRepository.save(order);
        publisher.publishEvent(new OrderCreatedEvent(order.getId()));
    }

    @Async
    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onPaymentCompleted(PaymentCompletedEvent event) {
        orderRepository.updateStatus(event.getOrderId(), ORDER_STATUS.SHIPPED);
        publisher.publishEvent(new OrderShippedEvent(event.getOrderId()));
    }
}

@Service
public class PaymentService {
    @Async
    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onInventoryReserved(InventoryReservedEvent event) {
        PaymentResult result = processPayment(event.getOrderId());
        if (result.success()) {
            publisher.publishEvent(new PaymentCompletedEvent(event.getOrderId()));
        } else {
            publisher.publishEvent(new PaymentFailedEvent(event.getOrderId(), result.reason()));
        }
    }
}
```

## Compensation Logic

```java
@Service
public class CompensationService {
    @Async
    @TransactionalEventListener
    public void onPaymentFailed(PaymentFailedEvent event) {
        // Compensate: release reserved inventory
        publisher.publishEvent(new ReleaseInventoryEvent(event.getOrderId()));
    }

    @Async
    @TransactionalEventListener
    public void onInventoryReservationFailed(InventoryReservationFailedEvent event) {
        // No inventory to release, just mark order failed
        orderRepository.updateStatus(event.getOrderId(), ORDER_STATUS.FAILED);
    }
}
```

## Key Insight

> Saga choreography works best when steps are loosely coupled and can execute independently. Each service listens to relevant events, acts, and publishes results. Tracking progress is harder without central state, and debugging distributed transactions requires good observability.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Circular event dependencies | Infinite event loops | Track saga state, reject out-of-order |
| No saga state tracking | Can't resume after failure | Persist saga state |
| Missing compensation tracking | Can't undo incomplete steps | Implement compensating events |
| Event schema changes | Breaks consumers | Version events, use upcasting |
