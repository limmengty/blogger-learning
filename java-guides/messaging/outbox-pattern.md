# Outbox Pattern — Transactional Messaging

## What It Does

Stores domain events in the same database transaction as the entity that generated them, then publishes asynchronously via a background process. This guarantees atomicity: either both the entity change and the event record succeed, or neither does.

## When to Use

- Entity persisted → message must be published (e.g., order created → inventory service notified)
- Immediate messaging (RabbitMQ/Kafka) would create inconsistency if it fails after entity commit
- Systems where "at least once" delivery is acceptable but "entity saved without event" is not
- High-throughput scenarios where transaction-bound publishes create contention

## Why It Matters

The naive approach — persist entity, then publish event as separate operation — creates a consistency gap:

```
1. Entity saved to DB                ✓
2. Publish event fails               ✗
3. System inconsistent: entity exists but downstream systems don't know
```

The outbox pattern closes this gap by tying the event record to the transaction.

## Problem It Solves

```mermaid
flowchart LR
    subgraph Naive["Naive Approach (X Inconsistent)"]
        N1[Entity save] --> N2[Message publish]
        N2 -->|FAILS| N3[Inconsistent state!]
    end

    subgraph Outbox["Outbox Pattern (Check Consistent)"]
        O1[Entity save<br/>+ OutboxEvent save]
        O1 --> O2[Single Transaction]
        O2 --> O3[Background publish]
    end

    style Naive fill:#ffcdd2
    style Outbox fill:#c8e6c9
```

## Implementation

```java
@Entity
@Table(name = "outbox_events")
public class OutboxEvent {
    @Id @GeneratedValue UUID id;
    String eventType;
    String payload; // JSON
    Instant createdAt;
    @Enumerated(EnumType.STRING) OutboxStatus status = OutboxStatus.PENDING;
    Instant processedAt;

    public static OutboxEvent create(String eventType, Object payload) {
        OutboxEvent event = new OutboxEvent();
        event.eventType = eventType;
        event.payload = new ObjectMapper().writeValueAsString(payload);
        event.createdAt = Instant.now();
        event.status = OutboxStatus.PENDING;
        return event;
    }
}

public enum OutboxStatus { PENDING, PROCESSING, COMPLETED, FAILED }
```

```java
// Aggregate with outbox — event saved atomically with entity
@Entity
public class Order {
    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    List<OutboxEvent> outboxEvents = new ArrayList<>();

    public void cancel() {
        this.status = OrderState.CANCELLED;
        // Add event atomically with entity change (same transaction)
        outboxEvents.add(OutboxEvent.create("OrderCancelledEvent", this));
    }
}
```

```java
// Background processor polls and publishes
@Component
@Slf4j
public class OutboxProcessor {
    @Scheduled(fixedDelay = 100)
    @Transactional
    public void processOutbox() {
        List<OutboxEvent> events = em.createQuery(
            "SELECT e FROM OutboxEvent e WHERE e.status = 'PENDING' ORDER BY e.createdAt",
            OutboxEvent.class).setMaxResults(100).getResultList();

        for (OutboxEvent event : events) {
            try {
                event.setStatus(OutboxStatus.PROCESSING);
                em.save(event);

                // Publish to message broker
                rabbitTemplate.convertAndSend(
                    getExchange(event),
                    getRoutingKey(event),
                    parsePayload(event)
                );

                event.setStatus(OutboxStatus.COMPLETED);
                event.setProcessedAt(Instant.now());
            } catch (Exception e) {
                log.error("Failed to process outbox event: {}", event.getId(), e);
                event.setStatus(OutboxStatus.FAILED);
            }
        }
    }

    private String getExchange(OutboxEvent event) { /* routing logic */ }
    private String getRoutingKey(OutboxEvent event) { /* routing logic */ }
    private Object parsePayload(String payload) { /* JSON deserialize */ }
}
```

## Key Insight

> Event and entity saved in same transaction. If app crashes after persist but before publish, the scheduler publishes it on restart.

## Guarantees

| Scenario | Without Outbox | With Outbox |
|----------|---------------|-------------|
| Entity saved, message fails | Inconsistent | Consistent — retry will publish |
| App crashes before publish | Lost event | Scheduler publishes on restart |
| DB committed, broker down | Lost event | Recorded as PENDING, retried |
| Duplicate consumption | Must handle in consumers | Idempotent consumers handle it |

## Comparison: Outbox vs Transactional Messaging

| Aspect | Outbox Pattern | Spring's `@TransactionalEventListener` |
|--------|---------------|----------------------------------------|
| Transaction scope | Same DB transaction | Post-commit callback (same process) |
| Cross-service | Yes (via broker) | No (in-process only) |
| Implementation | Requires background scheduler | Simpler, no polling |
| Failure handling | Retry via PENDING status | No retry guarantee |
| Complexity | Higher | Lower |

## Pitfalls

| Pitfall | Problem | Solution |
|---------|---------|---------|
| Large payload in JSON | Storage bloat | Store reference ID, reconstruct in processor |
| Unbounded PENDING events | Old events never processed | Add `createdAt` index, TTL + retry limit |
| Processor bottleneck | Events pile up under load | Scale partition processing, batch publish |
| No idempotency in consumers | Duplicate events → duplicate actions | Consumer-side idempotency check |

## Enhancements

```java
// Polling with SCN (System Change Number) for ordering
// Use SELECT FOR UPDATE SKIP LOCKED for distributed processing
@Query(value = "SELECT e FROM OutboxEvent e WHERE e.status = 'PENDING' " +
               "ORDER BY e.createdAt", lock = LockModeType.PESSIMISTIC_WRITE)
List<OutboxEvent> findPendingForProcessing();
```

## Related Patterns

- **Observer/Event Bus**: Outbox often feeds into the event bus. The outbox is the persistence safety net; the event bus is the delivery mechanism.
- **Job Buffer**: Outbox events can feed a JobBuffer to reduce downstream load.
