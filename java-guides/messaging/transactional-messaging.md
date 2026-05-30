# Transactional Messaging

## What It Does

Ensuring messages are sent atomically with database transactions — using the outbox pattern, dual writes, or transactional email to guarantee consistency between state changes and events.

## Why It Matters

Without transactional messaging, you get inconsistency:

```mermaid
sequenceDiagram
    participant SVC as OrderService
    participant DB as Database
    participant K as Kafka

    rect rgb(255, 220, 220)
        Note over SVC,DB: X Dual Write Problem
        SVC->>DB: BEGIN TRANSACTION
        SVC->>DB: SAVE Order
        SVC->>DB: COMMIT
        SVC->>K: Send OrderCreatedEvent
        K-->>SVC: X Network failure!
        Note over SVC,DB: Order saved but event NOT sent
        Note over K: Data inconsistency!
    end

    rect rgb(220, 255, 220)
        Note over SVC,K: Check With Outbox Pattern
        SVC->>DB: BEGIN TRANSACTION
        SVC->>DB: SAVE Order
        SVC->>DB: SAVE OutboxEvent (same transaction)
        SVC->>DB: COMMIT
        SVC->>DB: Polling reads PENDING event
        SVC->>K: Send OrderCreatedEvent
        K-->>SVC: Check Success
        SVC->>DB: Mark event PROCESSED
    end
```

## Outbox Pattern

```java
@Entity
@Table(name = "outbox_events")
public class OutboxEvent {
    @Id
    private UUID id;
    private String aggregateType;
    private UUID aggregateId;
    private String eventType;
    private String payload;
    private Instant createdAt;
    @Enumerated(EnumType.STRING)
    private OutboxStatus status;
    private Instant processedAt;
}

@Service
public class OrderOutboxService {
    private final EntityManager entityManager;

    @Transactional
    public Order saveOrder(Order order) {
        entityManager.persist(order);

        // Save event atomically with order
        OutboxEvent event = new OutboxEvent();
        event.setId(UUID.randomUUID());
        event.setAggregateType("Order");
        event.setAggregateId(order.getId());
        event.setEventType("OrderCreated");
        event.setPayload(toJson(order));
        event.setCreatedAt(Instant.now());
        event.setStatus(OutboxEvent.OutboxStatus.PENDING);
        entityManager.persist(event);

        return order;
    }
}

@Component
public class OutboxPoller {
    private final EntityManager entityManager;
    private final KafkaTemplate kafkaTemplate;

    @Scheduled(fixedDelay = 100)
    @Transactional
    public void processOutbox() {
        List<OutboxEvent> events = entityManager.createQuery("""
            SELECT e FROM OutboxEvent e
            WHERE e.status = 'PENDING'
            ORDER BY e.createdAt
            LIMIT 100
            """, OutboxEvent.class).getResultList();

        for (OutboxEvent event : events) {
            try {
                kafkaTemplate.send(event.getAggregateType().toLowerCase() + "-events",
                    event.getAggregateId().toString(),
                    toMessage(event));
                event.setStatus(OutboxEvent.OutboxStatus.PROCESSED);
                event.setProcessedAt(Instant.now());
            } catch (Exception e) {
                log.error("Failed to publish outbox event {}", event.getId(), e);
            }
        }
    }
}
```

## Transactional Email Pattern

```java
@Service
public class TransactionalEmailService {
    private final EmailOutboxRepository emailOutbox;
    private final EntityManager entityManager;

    @Transactional
    public void createOrderWithEmail(Order order) {
        entityManager.persist(order);

        // Save email to outbox - atomic with order
        EmailMessage email = new EmailMessage();
        email.setId(UUID.randomUUID());
        email.setTo(order.getCustomerEmail());
        email.setSubject("Order Confirmation");
        email.setBody(renderConfirmationEmail(order));
        email.setStatus(EmailMessage.Status.PENDING);
        entityManager.persist(email);

        // No actual email sent yet - will be sent by outbox poller
    }
}

@Component
public class EmailOutboxPoller {
    private final EmailService emailService;

    @Scheduled(fixedDelay = 5000)
    @Transactional
    public void sendPendingEmails() {
        // Implement email sending for pending emails
    }
}
```

## CDC with Debezium

```java
// Debezium captures database changes as events
// No application code changes needed

// Configuration for PostgreSQL
{
  "name": "order-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "postgres",
    "database.port": "5432",
    "database.user": "outbox",
    "database.password": "secret",
    "database.dbname": "orders",
    "table.include.list": "public.outbox_events",
    "topic.prefix": "order-cdc",
    "plugin.name": "pgoutput"
  }
}

// Applications publish to outbox table
// Debezium reads outbox and publishes to Kafka
// Consumers receive events and process
```

## Key Insight

> **The outbox pattern makes event publishing atomic with state changes.** The key insight: don't send messages directly from your transaction during commit. Instead, write to an outbox table in the same transaction, then poll and publish. This guarantees at-least-once delivery.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Dual writing | Network failure loses consistency | Outbox pattern |
| No retry for outbox | Lost events | Retry with exponential backoff |
| Poller without deduplication | Duplicate events | Deduplicate at consumer |
| Large outbox table | Slow processing | Archive processed events |
| Outbox in separate transaction | No atomicity | Outbox in same transaction |
