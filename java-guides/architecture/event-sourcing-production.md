# Event Sourcing Production

## What It Does

Stores state as a sequence of immutable events rather than current state. The event log is the source of truth; current state is reconstructed by replaying events.

## When to Use

- Financial systems where audit trail is regulatory requirement
- Systems requiring temporal queries ("what was the balance on Jan 1?")
- Complex aggregate reconstruction from event history
- Event-driven architectures where downstream services consume events

## Why It Matters

Traditional persistence only stores current state:

```mermaid
flowchart LR
    subgraph "Current State Only"
        O1["Order #1234<br/>state=SHIPPED<br/>customerId=USER-9"]
 note1["❓ When did it ship?<br/>❓ Who triggered it?<br/>❓ Price before discount?"]
    end
```

```mermaid
flowchart LR
    subgraph "Event Sourced: Order #1234"
        E1["OrderCreatedEvent<br/>price=$100<br/>[10:00]"]
        E2["DiscountAppliedEvent<br/>$20<br/>[10:05]"]
        E3["PaymentSettledEvent<br/>[10:10]"]
        E4["ShipmentCreatedEvent<br/>tracking=ABC<br/>[10:15]"]
    end

    E1 --> E2 --> E3 --> E4
```

## Implementation

```java
@Entity
@Table(name = "order_events")
public class OrderEventRecord {
    @Id
    private UUID eventId;
    private UUID aggregateId;  // Order ID
    private String eventType;
    private String payload;    // JSON serialized event
    private Instant timestamp;
    private long sequenceNumber;
}

@Service
public class OrderEventStore {
    @Transactional
    public void append(OrderDomainEvent event) {
        OrderEventRecord record = new OrderEventRecord();
        record.setEventId(UUID.randomUUID());
        record.setAggregateId(event.getOrderId());
        record.setPayload(toJson(event));
        record.setSequenceNumber(getNextSequence(event.getOrderId()));
        em.persist(record);
    }

    public List<OrderDomainEvent> getEventsForOrder(UUID orderId) {
        return em.createQuery("""
            SELECT e FROM OrderEventRecord e
            WHERE e.aggregateId = :orderId
            ORDER BY e.timestamp
            """, OrderEventRecord.class)
            .setParameter("orderId", orderId)
            .getResultList()
            .stream().map(this::toDomainEvent).collect(Collectors.toList());
    }

    public Order reconstructOrderState(UUID orderId) {
        List<OrderDomainEvent> events = getEventsForOrder(orderId);
        Order order = new Order();
        for (OrderDomainEvent event : events) {
            order.apply(event);  // Replay events
        }
        return order;
    }
}
```

## Snapshots for Performance

```java
@Service
public class SnapshotService {
    public Optional<OrderSnapshot> getLatestSnapshot(UUID orderId) {
        return snapshotRepository.findLatestByOrderId(orderId);
    }

    public Order reconstructWithSnapshot(UUID orderId) {
        OrderSnapshot snap = getLatestSnapshot(orderId).orElse(null);
        if (snap == null) {
            return eventStore.reconstructOrderState(orderId);
        }
        Order order = snap.toOrder();
        List<OrderDomainEvent> events = 
            eventStore.getEventsAfter(orderId, snap.getSequenceNumber());
        events.forEach(order::apply);  // Partial replay from snapshot
        return order;
    }
}
```

## Key Insight

> Event sourcing provides complete audit trail and temporal queries, but at the cost of query complexity. Use snapshots to mitigate replay cost. Works best for aggregates with complex state transitions where history matters.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| No snapshots | Slow reconstruction for old aggregates | Periodic snapshots |
| Events containing domain state | Schema versioning issues | Include only primitive data |
| Projections without catch-up | Can't rebuild from scratch | Replayable projections |
| No event versioning | Schema changes break replay | Version events, use upcasting |
