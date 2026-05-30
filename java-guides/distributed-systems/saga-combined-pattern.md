# Saga Pattern: Combined Approach

## What It Does

Combines orchestration (central coordinator) and choreography (event-driven) to leverage the strengths of both patterns — centralized visibility with distributed resilience.

## Why It Matters

```mermaid
flowchart TB
    subgraph PROBLEMS["Problems with Pure Approaches"]
        subgraph ORCH_PROBS["Orchestration Problems"]
            OP1["X Single point of failure"]
            OP2["X God object anti-pattern"]
            OP3["X Hard to extend"]
        end

        subgraph CHOREO_PROBS["Choreography Problems"]
            CP1["X Hidden saga state"]
            CP2["X Circular dependencies"]
            CP3["X Hard to debug"]
        end
    end

    subgraph SOLUTION["Combined Approach"]
        direction LR
        SO1["Blue Orchestrator<br/>manages state machine<br/>(visible, controllable)"]
        SO2["Green Services publish events<br/>(loose coupling)"]
        SO3["Yellow Choreography handles<br/>compensation reactions"]
    end

    style ORCH_PROBS fill:#ffcdd2
    style CHOREO_PROBS fill:#ffcdd2
    style SOLUTION fill:#c8e6c9
```

## Implementation

### Saga State Machine

```java
public enum OrderSagaState {
    PENDING,
    INVENTORY_RESERVED,
    PAYMENT_AUTHORIZED,
    SHIPMENT_CREATED,
    COMPLETED,
    CANCELLING,
    CANCELLED,
    FAILED
}

public enum OrderSagaEvent {
    START_ORDER,
    INVENTORY_RESERVED,
    INVENTORY_FAILED,
    PAYMENT_AUTHORIZED,
    PAYMENT_FAILED,
    SHIPMENT_CREATED,
    SHIPMENT_FAILED,
    CANCEL_ORDER,
    ORDER_CANCELLED
}

@Service
public class OrderSagaStateMachine {
    private final Map<SagaState, Map<SagaEvent, SagaTransition>> transitions = new ConcurrentHashMap<>();

    public OrderSagaStateMachine() {
        addTransition(PENDING, START_ORDER, INVENTORY_RESERVED, "reserve-inventory");
        addTransition(INVENTORY_RESERVED, PAYMENT_AUTHORIZED, PAYMENT_AUTHORIZED, "authorize-payment");
        addTransition(PAYMENT_AUTHORIZED, SHIPMENT_CREATED, SHIPMENT_CREATED, "create-shipment");
        addTransition(SHIPMENT_CREATED, COMPLETED, COMPLETED, "finalize-order");
        addTransition(PENDING, INVENTORY_FAILED, CANCELLING, "compensate-start");
        addTransition(INVENTORY_RESERVED, PAYMENT_FAILED, CANCELLING, "compensate-inventory");
        addTransition(PAYMENT_AUTHORIZED, SHIPMENT_FAILED, CANCELLING, "compensate-payment");
    }

    public Optional<SagaTransition> transition(SagaState from, SagaEvent event) {
        return Optional.ofNullable(transitions.get(from)?.get(event));
    }
}
```

### Hybrid Orchestrator

```java
@Service
@RequiredArgsConstructor
public class OrderSagaOrchestrator {
    private final OrderSagaStateMachine stateMachine;
    private final EventPublisher eventPublisher;
    private final OrderRepository orderRepository;
    private final Map<UUID, SagaState> orderSagaState = new ConcurrentHashMap<>();

    public void handleOrderCreated(UUID orderId) {
        orderSagaState.put(orderId, PENDING);
        eventPublisher.publish(new ReserveInventoryCommand(orderId));
    }

    public void handleInventoryReserved(InventoryReservedEvent event) {
        updateState(event.getOrderId(), INVENTORY_RESERVED);
        eventPublisher.publish(new AuthorizePaymentCommand(event.getOrderId()));
    }

    public void handleInventoryFailed(InventoryReservationFailedEvent event) {
        updateState(event.getOrderId(), CANCELLING);
        eventPublisher.publish(new OrderFailedEvent(event.getOrderId(), event.getReason()));
    }

    private void updateState(UUID orderId, SagaState newState) {
        orderSagaState.put(orderId, newState);
        orderRepository.updateSagaState(orderId, newState);
    }
}
```

## Compensation Events (Choreography)

```java
@Service
public class OrderCompensationHandler {

    @Async
    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onPaymentFailed(PaymentFailedEvent event) {
        // Choreography: react to payment failure
        eventPublisher.publish(new ReleaseInventoryCommand(event.getOrderId()));
    }

    @Async
    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onInventoryReleased(InventoryReleasedEvent event) {
        // React to inventory release completion
        eventPublisher.publish(new OrderCancelledEvent(event.getOrderId()));
    }
}
```

## State Persistence

```java
@Entity
@Table(name = "order_saga_state")
public class OrderSagaStateEntity {
    @Id
    private UUID orderId;
    private String currentState;
    private String failedStep;
    private String failureReason;
    private List<String> completedSteps = new ArrayList<>();
    private Instant lastUpdated;
}

@Repository
public interface OrderSagaStateRepository extends JpaRepository<OrderSagaStateEntity, UUID> {
    List<OrderSagaStateEntity> findByCurrentStateIn(List<String> states);
}
```

## Key Insight

> The combined approach uses orchestration for saga flow control (what happens next) and choreography for step execution and compensation reactions. This gives you visibility into saga state while maintaining loose coupling between services.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Orchestrator does too much | God service again | Orchestrator only sequences, services do work |
| Events trigger orchestrator directly | Tight coupling | Events go to services, services report to orchestrator |
| No saga state persistence | Can't resume after crash | Persist state to DB |
| Compensation loops | Infinite compensation cycles | Track compensation state, alert on repeated failures |