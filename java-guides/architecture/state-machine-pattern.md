# State Machine Pattern

## State Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> ADDING_ITEMS : addItem()
    CREATED --> DRAFT : saveDraft()
    ADDING_ITEMS --> ARRANGING_PAYMENT : checkout()
    ADDING_ITEMS --> CANCELLED : cancel()
    ARRANGING_PAYMENT --> PAYMENT_AUTHORIZED : authorize()
    ARRANGING_PAYMENT --> PAYMENT_SETTLED : settle()
    ARRANGING_PAYMENT --> CANCELLED : cancel()
    PAYMENT_SETTLED --> SHIPPED : ship()
    PAYMENT_SETTLED --> MODIFYING : modify()
    PAYMENT_SETTLED --> CANCELLED : cancel()
    MODIFYING --> ARRANGING_PAYMENT : checkout()
    SHIPPED --> [*]
    CANCELLED --> [*]

    note right of CREATED
        Initial state when
        order is created
    end note
    note right of ARRANGING_PAYMENT
        Payment can be
        authorized or settled
    end note
```

## What It Does

Defines explicit, validated transitions between discrete states (e.g., `OrderState`), protecting invariants by rejecting invalid transitions before they occur.

## When to Use

- Order lifecycle: `CREATED → ADDING_ITEMS → ARRANGING_PAYMENT → PAYMENT_SETTLED → SHIPPED`
- Entity status that follows strict rules (payments, fulfillment, documents)
- Workflows where invalid transitions cause data corruption or business loss

## Why It Matters

Without explicit transitions, business logic spreads across `if/else` chains scattered throughout services. State machines centralize validation — one place to audit "what can transition to what."

## Implementation

```java
// Define valid transitions in the enum itself
public enum OrderState {
    CREATED(Set.of(ADDING_ITEMS, DRAFT)),
    ADDING_ITEMS(Set.of(ARRANGING_PAYMENT, CANCELLED)),
    ARRANGING_PAYMENT(Set.of(PAYMENT_AUTHORIZED, PAYMENT_SETTLED, CANCELLED)),
    PAYMENT_SETTLED(Set.of(SHIPPED, CANCELLED, MODIFYING)),
    // ...
    ;

    private final Set<OrderState> allowedTransitions;

    OrderState(Set<OrderState> allowed) {
        this.allowedTransitions = allowed;
    }

    public boolean canTransitionTo(OrderState target) {
        return allowedTransitions.contains(target);
    }
}

// FSM with validation and side effects
public class FiniteStateMachine<S extends Enum<S>, D> {
    private S currentState;
    private final StateMachineConfig<S, D> config;

    public TransitionResult<S, D> transitionTo(S targetState, D data) {
        if (!canTransitionTo(targetState)) {
            throw new IllegalStateException("Cannot transition from " + currentState + " to " + targetState);
        }

        // Validate before transition
        if (config.getOnTransitionStart() != null) {
            Boolean canTransition = config.getOnTransitionStart().apply(currentState, targetState, data);
            if (Boolean.FALSE.equals(canTransition)) {
                return TransitionResult.noOp();
            }
        }

        S from = currentState;
        currentState = targetState;

        // Side effects after transition
        return new TransitionResult<>(from, targetState, () -> {
            if (config.getOnTransitionEnd() != null) {
                config.getOnTransitionEnd().accept(from, targetState, data);
            }
        });
    }
}

// Usage in service
@Service
public class OrderService {
    @Transactional
    public void transition(Order order, OrderState targetState) {
        var result = orderStateMachine.transitionTo(order, targetState, context);
        order.setState(result.to());
        result.finalize().run(); // Executes onTransitionEnd side effects
    }
}
```

## Key Insight

> Validation happens at boundary (before transition). Side effects run after commit. Plugins extend via `mergeTransitions()`.

## Pitfalls

| Pitfall | Problem | Solution |
|---------|---------|---------|
| Scattered `if/else` checks | Unknown what transitions are allowed | Centralize in FSM |
| Side effects in wrong phase | DB transaction may rollback, side effect already fired | Run `onTransitionEnd` via `TransactionTemplate.executeAfterCommit()` |
| Self-invocation bypasses proxy | `@Transactional` on private method not enforced | Call through injected proxy or `ApplicationContext.getBean()` |
