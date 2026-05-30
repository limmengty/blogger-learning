# Saga Orchestration Pattern

## What It Does

Coordinates distributed transactions across multiple services using a central orchestrator that imperatively sequences steps and issues compensating transactions if any step fails. Replaces 2-phase commit in microservice architectures.

## Why It Matters

2-phase commit (2PC) requires all participants to be available and locks resources for the duration of the distributed transaction — impractical across independent microservices. Saga breaks the distributed transaction into a series of local transactions with compensating reversals.

## The Problem 2PC Solves (And Why It Fails in Microservices)

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Participant A
    participant B as Participant B

    C->>A: PREPARE
    C->>B: PREPARE
    A-->>C: COMMIT
    B-->>C: COMMIT

    Note over C,A,B: Problem: Coordinator failure → participants hang (blocked locks)
```

## Saga Model

```mermaid
flowchart LR
    subgraph OS["OrderService"]
        SO[Saga Orchestrator]
    end

    subgraph Steps["Saga Steps"]
        S1[Step 1: Reserve Inventory]
        S2[Step 2: Authorize Payment]
        S3[Step 3: Create Shipment]
    end

    SO --> S1
    SO --> S2
    SO --> S3

    S1 -.->|compensation| C1[release inventory]
    S2 -.->|compensation| C2[reverse auth]
    S3 -.->|compensation| C3[cancel shipment]

    style OS fill:#e3f2fd
    style Steps fill:#e8f5e9
    style C1 fill:#ffcdd2
    style C2 fill:#ffcdd2
    style C3 fill:#ffcdd2
```

Each step:
1. Executes its local transaction
2. Publishes result (saga continues on success)
3. On failure: triggers compensation for already-executed steps (in reverse order)

## Java Implementation

### Saga Definition

```java
public interface SagaStep<T context> {
    String getName();
    void execute(T context) throws Exception;      // Forward operation
    void compensate(T context) throws Exception; // Reversal operation
}
```

### OrderCreationSaga

```java
@Service
public class OrderCreationSaga {
    private final List<SagaStep<OrderContext>> steps;

    public OrderCreationSaga(
            InventoryService inventoryService,
            PaymentService paymentService,
            ShippingService shippingService,
            OrderRepository orderRepository) {

        this.steps = List.of(
            new ReserveInventoryStep(inventoryService),
            new AuthorizePaymentStep(paymentService),
            new CreateShipmentStep(shippingService),
            new PersistOrderStep(orderRepository)
        );
    }

    public void execute(OrderContext ctx) throws Exception {
        for (SagaStep<OrderContext> step : steps) {
            log.info("Executing saga step: {}", step.getName());
            try {
                step.execute(ctx);
            } catch (Exception e) {
                log.error("Saga step {} failed, compensating", step.getName(), e);
                compensateCompletedSteps(ctx, step);
                throw new OrderCreationFailedException(e);
            }
        }
    }

    private void compensateCompletedSteps(OrderContext ctx, SagaStep failedStep) {
        // Reverser iterate to find failed step index
        int failedIndex = -1;
        for (int i = 0; i < steps.size(); i++) {
            if (steps.get(i).getName().equals(failedStep.getName())) {
                failedIndex = i;
                break;
            }
        }

        // Compensate in reverse order up to (but not including) failed step
        for (int i = failedIndex - 1; i >= 0; i--) {
            try {
                log.info("Compensating step: {}", steps.get(i).getName());
                steps.get(i).compensate(ctx);
            } catch (Exception e) {
                // Log and continue — best effort compensation
                log.error("Compensation failed for step: {}", steps.get(i).getName(), e);
            }
        }
    }
}
```

### Saga Steps

```java
public class ReserveInventoryStep implements SagaStep<OrderContext> {
    private final InventoryService inventoryService;

    @Override
    public String getName() { return "reserve-inventory"; }

    @Override
    public void execute(OrderContext ctx) throws Exception {
        List<InventoryReservation> reservations =
            inventoryService.reserve(ctx.getOrder().getId(), ctx.getLines());
        ctx.setReservations(reservations);
    }

    @Override
    public void compensate(OrderContext ctx) throws Exception {
        if (ctx.getReservations() != null) {
            inventoryService.releaseAll(ctx.getReservations());
        }
    }
}

public class AuthorizePaymentStep implements SagaStep<OrderContext> {
    private final PaymentService paymentService;

    @Override
    public String getName() { return "authorize-payment"; }

    @Override
    public void execute(OrderContext ctx) throws Exception {
        PaymentAuthorization auth = paymentService.authorize(
            ctx.getOrder().getCustomerId(),
            ctx.getOrder().getTotalPrice()
        );
        ctx.setPaymentAuthorization(auth);
    }

    @Override
    public void compensate(OrderContext ctx) throws Exception {
        if (ctx.getPaymentAuthorization() != null) {
            paymentService.reverseAuthorization(ctx.getPaymentAuthorization().getId());
        }
    }
}

public class CreateShipmentStep implements SagaStep<OrderContext> {
    private final ShippingService shippingService;

    @Override
    public String getName() { return "create-shipment"; }

    @Override
    public void execute(OrderContext ctx) throws Exception {
        Shipment shipment = shippingService.createShipment(
            ctx.getOrder(),
            ctx.getLines()
        );
        ctx.setShipment(shipment);
    }

    @Override
    public void compensate(OrderContext ctx) throws Exception {
        if (ctx.getShipment() != null) {
            shippingService.cancelShipment(ctx.getShipment().getId());
        }
    }
}

public class PersistOrderStep implements SagaStep<OrderContext> {
    private final OrderRepository orderRepository;

    @Override
    public String getName() { return "persist-order"; }

    @Override
    public void execute(OrderContext ctx) throws Exception {
        Order order = ctx.getOrder();
        order.transitionTo(OrderState.PENDING);
        orderRepository.save(order);
    }

    @Override
    public void compensate(OrderContext ctx) throws Exception {
        ctx.getOrder().transitionTo(OrderState.CANCELLED);
        orderRepository.save(ctx.getOrder());
    }
}
```

### Saga Context

```java
public class OrderContext {
    private Order order;
    private List<OrderLine> lines;
    private List<InventoryReservation> reservations;
    private PaymentAuthorization paymentAuthorization;
    private Shipment shipment;
    private List<SagaStep<OrderContext>> completedSteps = new ArrayList<>();

    public Order getOrder() { return order; }
    public void setOrder(Order order) { this.order = order; }
    public List<InventoryReservation> getReservations() { return reservations; }
    public void setReservations(List<InventoryReservation> reservations) { this.reservations = reservations; }
    public PaymentAuthorization getPaymentAuthorization() { return paymentAuthorization; }
    public void setPaymentAuthorization(PaymentAuthorization auth) { this.paymentAuthorization = auth; }
    public Shipment getShipment() { return shipment; }
    public void setShipment(Shipment shipment) { this.shipment = shipment; }
}
```

### Orchestrator (Alternative: State Machine-Based)

```java
public class SagaStateMachine {
    private final Map<SagaState, Map<SagaEvent, SagaTransition>> transitions = new HashMap<>();

    public record SagaTransition(SagaState nextState, SagaStep step) {}

    public void addTransition(SagaState from, SagaEvent event, SagaState to, SagaStep step) {
        transitions.computeIfAbsent(from, k -> new HashMap<>()).put(event, new SagaTransition(to, step));
    }
}
```

## Saga vs Choreography

| Aspect | Orchestra (this) | Choreography |
|--------|-----------------|--------------|
| Coupling | Central coordinator knows all steps | Each service only knows its own step |
| Complexity | O(n) coordinator vs O(n²) choreography | Simpler services, more event routing |
| Visibility | Single place to see entire saga | Must trace events across services |
| Failure handling | Centralized compensation | Each service handles its own compensation |
| Scalability | Coordinator may become bottleneck | More distributed |
| Best for | Complex multi-step with clear boundaries | Simple 2-3 step flows |

## Compensation Design Guidelines

| Guideline | Rationale |
|-----------|----------|
| Compensations must be idempotent | Consumer may retry compensation |
| Compensations must be commutative | Order of compensation doesn't matter |
| Compensations should be eventually consistent | External systems may not respond immediately |
| Log all compensation attempts | For auditing when compensation fails |
| Alert on compensation failure | Manual intervention needed |

## Outbox + Saga (Production Pattern)

```java
// Each saga step publishes event to outbox
@Entity
public class Order {
    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    List<OutboxEvent> outboxEvents = new ArrayList<>();

    public void addSagaStepEvent(String stepType, Object payload) {
        outboxEvents.add(OutboxEvent.create(stepType, payload));
    }
}

// Outbox processor notifies next step via event
@Component
public class SagaEventConsumer {
    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onInventoryReserved(InventoryReservedEvent event) {
        sagaStateMachine.transition(SagaEvent.INVENTORY_RESERVED, event.getOrderId());
    }
}
```

## Key Metrics for Saga Monitoring

```java
// Track saga outcomes
public enum SagaOutcome {
    SUCCESS,
    COMPENSATED,
    FAILED_WITH_MANUAL_INTERVENTION
}

@Component
public class SagaMetrics {
    private final MeterRegistry registry;

    public void recordSagaCompletion(String sagaType, SagaOutcome outcome, Duration duration) {
        registry.counter("saga", "type", sagaType, "outcome", outcome.name()).increment();
        registry.timer("saga", "type", sagaType).record(duration);
    }
}
```

## Key Insight

> **Saga compensations are not rollbacks — they're forward-complementing actions.** Unlike DB transactions which undo changes, compensation reverses the business outcome (refund, cancel shipment, release inventory). The language matters: "compensate" not "rollback."

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Synchronous compensation | Timeout in compensation = uncertain state | Async compensation with status tracking |
| No timeout tracking | Orphaned sagas if compensation fails | Saga state persistence + scheduled retry |
| Compensation always succeeds | External service may also be down | Circuit breaker in compensation + alerting |
| No idempotency in step handler | Duplicate step execution on retry | Store step completion ID, check before executing |
