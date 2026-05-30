# Domain Event Design

## What It Does

Defines the structure and propagation of events that represent significant domain changes. Domain events are the backbone of event-driven architecture, enabling audit trails, eventual consistency, and decoupled system communication.

## Why It Matters

Without standardized domain events:

```mermaid
flowchart LR
    subgraph TightlyCoupled["X Tightly Coupled (Problem)"]
        OS[OrderService] -->|knows about| ES[EmailService]
        OS -->|knows about| NS[NotificationService]
        OS -->|knows about| AS[Analytics]
    end

    style OS fill:#ffcdd2
    style TightlyCoupled fill:#ffcdd2
```

With Domain Events:

```mermaid
flowchart TB
    subgraph Domain["Domain"]
        OS[OrderService]
    end

    subgraph EventBus["Event Bus"]
        EB[EventPublisher]
    end

    subgraph Consumers["Downstream Consumers (decoupled)"]
        ES[EmailService]
        NS[NotificationService]
        AS[Analytics]
        NCS[NewConsumerService]
    end

    OS -->|publishes| OE[OrderConfirmedEvent]
    OE --> EB
    EB -->|subscribes| ES
    EB -->|subscribes| NS
    EB -->|subscribes| AS
    EB -.->|easy to add| NCS

    style Domain fill:#e3f2fd
    style EventBus fill:#fff9c4
    style Consumers fill:#c8e6c9
```

**Result:**
- Check OrderService knows nothing about downstream consumers
- Check Adding new consumer = new subscription, no code change in OrderService
- Check Resilience: EventBus handles failures, retries, dead letter

## Event Structure

```java
// Base domain event
public abstract class DomainEvent {
    private final String eventId;
    private final Instant occurredAt;
    private final String eventType;

    protected DomainEvent(String eventType) {
        this.eventId = UUID.randomUUID().toString();
        this.occurredAt = Instant.now();
        this.eventType = eventType;
    }
}

// Marker interface for events that can be replayed
public interface Replayable {}

public record OrderConfirmedEvent(
    UUID orderId,
    UUID customerId,
    Money totalAmount,
    Instant occurredAt,
    String eventId
) extends DomainEvent("ORDER_CONFIRMED") {
    // Domain event with all relevant data
    // Immutable, contains everything needed to recreate state
}
```

## Spring Application Events

```java
@Service
public class OrderDomainEventPublisher {
    private final ApplicationEventPublisher applicationPublisher;

    public void publishOrderConfirmed(Order order) {
        OrderConfirmedEvent event = new OrderConfirmedEvent(
            order.getId(),
            order.getCustomerId(),
            order.getTotalAmount(),
            Instant.now(),
            UUID.randomUUID().toString()
        );
        applicationPublisher.publishEvent(event);
    }
}

@Component
public class OrderEventListener {
    private final EmailService emailService;
    private final MetricsService metrics;

    @Async("eventExecutor")
    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onOrderConfirmed(OrderConfirmedEvent event) {
        log.info("Order confirmed: {}", event.orderId());
        emailService.sendOrderConfirmation(event);
        metrics.increment("orders.confirmed");
    }
}
```

## Kafka Event Design

```java
public class OrderKafkaEvent {
    private final String eventId;
    private final String eventType;
    private final Instant timestamp;
    private final OrderEventPayload payload;

    @JsonTypeName("ORDER_CONFIRMED")
    @JsonTypeInfo(use = JsonTypeInfo.Id.NAME, property = "eventType")
    public static class OrderConfirmedPayload {
        private UUID orderId;
        private UUID customerId;
        private MoneyAmount totalAmount;
        private List<OrderLineItem> lines;
    }
}

@Configuration
public class KafkaEventPublisherConfig {
    @Bean
    public NewTopic orderEventsTopic() {
        return TopicBuilder.name("commerce.orders.events")
            .partitions(12)
            .replicas(3)
            .config(TopicConfig.RETENTION_MS_CONFIG, "604800000")  // 7 days
            .config(TopicConfig.CLEANUP_POLICY_CONFIG, "compact")
            .build();
    }
}

@Service
public class OrderKafkaPublisher {
    private final KafkaTemplate<String, OrderKafkaEvent> kafkaTemplate;

    public void publishOrderConfirmed(Order order) {
        OrderKafkaEvent event = new OrderKafkaEvent(
            UUID.randomUUID().toString(),
            "ORDER_CONFIRMED",
            Instant.now(),
            toPayload(order)
        );

        kafkaTemplate.send("commerce.orders.events",
            order.getId().toString(),  // Key for partitioning
            event);
    }
}
```

## Event Schema Evolution

```java
// Version 1 of event
public record OrderConfirmedV1(
    UUID orderId,
    Money totalAmount
) {}

// Version 2: Adding customer email (backward compatible addition)
public record OrderConfirmedV2(
    UUID orderId,
    Money totalAmount,
    String customerEmail  // New field with default in older consumers
) {
    public String customerEmail() {
        return customerEmail != null ? customerEmail : "unknown";
    }
}

// Upcasting: Transform old events to new format
@Service
public class OrderEventUpcaster {
    @EventListener
    public void upcast(OrderConfirmedEvent event) {
        if (event instanceof OrderConfirmedV1 v1) {
            OrderConfirmedV2 v2 = new OrderConfirmedV2(
                v1.orderId(),
                v1.totalAmount(),
                null  // Unknown email, will use default
            );
            applicationEventPublisher.publishEvent(v2);
        }
    }
}
```

## Outbox Pattern for Reliability

```java
@Entity
@Table(name = "domain_events_outbox")
public class OutboxEvent {
    @Id
    private UUID id;
    private String eventType;
    private String aggregateType;
    private UUID aggregateId;
    private String payload;  // JSON serialized
    private Instant createdAt;
    @Enumerated(EnumType.STRING)
    private OutboxStatus status;
    private Instant processedAt;

    public enum OutboxStatus { PENDING, PROCESSED }
}

@Service
public class OutboxEventPublisher {
    private final EntityManager entityManager;

    @Transactional
    public void saveAndPublish(DomainEvent event) {
        OutboxEvent outbox = new OutboxEvent();
        outbox.setId(UUID.randomUUID());
        outbox.setEventType(event.getClass().getSimpleName());
        outbox.setPayload(toJson(event));
        outbox.setCreatedAt(Instant.now());
        outbox.setStatus(OutboxEvent.OutboxStatus.PENDING);

        entityManager.persist(outbox);
        // Transaction commits, event is saved
    }
}

@Component
public class OutboxPoller {
    private final EntityManager entityManager;
    private final KafkaTemplate kafkaTemplate;

    @Scheduled(fixedDelay = 100)
    @Transactional
    public void poll() {
        List<OutboxEvent> events = entityManager.createQuery("""
            SELECT e FROM OutboxEvent e
            WHERE e.status = 'PENDING'
            ORDER BY e.createdAt
            LIMIT 100
            """, OutboxEvent.class).getResultList();

        for (OutboxEvent event : events) {
            try {
                publishToKafka(event);
                event.setStatus(OutboxEvent.OutboxStatus.PROCESSED);
                event.setProcessedAt(Instant.now());
            } catch (Exception e) {
                log.error("Failed to publish outbox event {}", event.getId(), e);
            }
        }
    }
}
```

## Key Insight

> **Domain events are records of what happened in your domain, not what the system did.** Include all data needed to react to the event, but nothing more. Events should be immutable — once occurred, they shouldn't change. For reliability, use the outbox pattern so event publishing is atomic with domain changes.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Events as commands | Sentient events that expect responses | Events are facts, one-way |
| Missing critical data | Consumers can't act | Include all needed context |
| Changing event schemas | Breaks old consumers | Versioning, upcasting |
| No ordering guarantee |因果关系 lost | Include sequence/vector clocks |
| Publishing in transactions | Network failure can rollback | Use outbox pattern |
| Events with behavior | Hard to serialize | Events are data records only |
