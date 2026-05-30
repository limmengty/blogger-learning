# Observer Event Bus Pattern

## What It Does

Decouples event producers from consumers through an in-process event bus. Events publish after DB transaction commits, ensuring consistency between data changes and notifications.

## When to Use

- Entity changed → notify external systems (email, inventory, analytics)
- Plugins reacting to core events
- Audit logging that must only succeed if triggering transaction succeeds

## Why It Matters

Direct calls create tight coupling:

```mermaid
flowchart TB
    subgraph TightCoupling["X Tight Coupling (Problem)"]
        OS[OrderService] -->|direct call| ES[EmailService]
        OS -->|direct call| IS[InventoryService]
        OS -->|direct call| AS[AnalyticsService]
        ES -.->|fails| OS
    end

    subgraph EventBusDecoupled["Check With Event Bus (Decoupled)"]
        OS2[OrderService] -->|publishes| EB[EventBus]
        EB -->|AFTER_COMMIT| EL[EmailListener]
        EB -->|AFTER_COMMIT| IL[InventoryListener]
        EB -->|AFTER_COMMIT| AL[AnalyticsListener]
    end

    TightCoupling --> EventBusDecoupled

    style TightCoupling fill:#ffcdd2
    style EventBusDecoupled fill:#c8e6c9
```

## Implementation

```java
public abstract class DomainEvent {
    private final Instant occurredAt = Instant.now();
    private final String eventId = UUID.randomUUID().toString();
}

public record OrderCreatedEvent(UUID orderId, Money totalAmount) implements DomainEvent {}

@Service
public class DomainEventPublisher {
    private final ApplicationEventPublisher publisher;

    public void publish(DomainEvent event) {
        publisher.publishEvent(event);
    }
}

@Service
public class OrderEventListener {
    @Async("eventExecutor")
    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onOrderCreated(OrderCreatedEvent event) {
        emailService.sendConfirmation(event.orderId());
    }
}
```

## Key Insight

> Spring's ApplicationEventPublisher handles in-process events. Use @TransactionalEventListener(phase = AFTER_COMMIT) to ensure events are only published after the transaction succeeds. This guarantees your audit trail and notifications don't get out of sync with your data.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Publishing before commit | Event dispatched before DB commit | @TransactionalEventListener(AFTER_COMMIT) |
| Too many listeners | Hard to trace behavior | Limit to cross-cutting concerns |
| Events without persistence | Lost on crash | Use transactional outbox for durability |
| Synchronous heavy listeners | Slow response time | Make listeners @Async |
