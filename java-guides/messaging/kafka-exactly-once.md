# Kafka Exactly-Once Semantics

## What It Does

Ensures each message is processed exactly once, even in the presence of failures. Kafka exactly-once combines idempotent producers, transactional producers, and consumer-side deduplication.

## Why It Matters

At-least-once causes duplicates:

```
At-Least-Once Problem:
Producer sends message → Kafka stores
Consumer processes → Database updated
Consumer crashes (before commit) → Message reprocessed
                          → Database updated AGAIN
                          → Duplicate order, duplicate charge, etc.

Exactly-Once Problem is Harder:
Network failure can look identical to "message needs retry"
But retry = duplicate, no retry = lost message
```

Kafka exactly-once solution:

```
Kafka Exactly-Once:
1. Producer: Idempotent producer (same message sent twice, stored once)
2. Producer: Transactional (send batch atomically)
3. Consumer: Deduplicate with unique ID
```

## Idempotent Producer

```java
@Service
public class IdempotentKafkaProducer {
    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public void sendOrderEvent(Order order) {
        kafkaTemplate.executeInTransaction(operations -> {
            operations.send("order-events",
                order.getIdempotencyKey(),  // Unique key = deduplication
                toEvent(order));
            return null;
        });
    }

    // or configure producer for idempotency
}

@Configuration
public class KafkaProducerConfig {
    @Bean
    public ProducerFactory<String, Object> producerFactory() {
        Map<String, Object> config = new HashMap<>();
        config.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
        config.put(ProducerConfig.ACKS_CONFIG, "all");  // Wait for all replicas
        config.put(ProducerConfig.RETRIES_CONFIG, Integer.MAX_VALUE);
        config.put(ProducerConfig.MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION, 1);
        return new DefaultKafkaProducerFactory<>(config);
    }
}
```

## Transactional Producer

```java
@Service
public class TransactionalOrderService {
    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    @Transactional
    public void createOrderWithEvents(Order order) {
        // Save to database
        Order saved = orderRepository.save(order);

        // Send events transactionally - both commit or both rollback
        kafkaTemplate.executeInTransaction(operations -> {
            operations.send("order-events", order.getId(), toCreatedEvent(saved));
            operations.send("inventory-events", order.getId(), toInventoryEvent(saved));
            return null;
        });
    }
}
```

## Consumer Deduplication

```java
@Service
public class IdempotentOrderConsumer {
    private final OrderRepository orderRepository;
    private final JdbcTemplate jdbcTemplate;

    @KafkaListener(topics = "order-events", groupId = "order-processor")
    @Transactional
    public void consume(OrderEvent event, Acknowledgment ack) {
        // Check if already processed
        if (orderRepository.hasProcessedEvent(event.getEventId())) {
            log.info("Duplicate event {} ignored", event.getEventId());
            ack.acknowledge();
            return;
        }

        // Process
        processEvent(event);

        // Mark as processed
        markEventProcessed(event.getEventId());

        ack.acknowledge();
    }

    private void markEventProcessed(String eventId) {
        jdbcTemplate.update("""
            INSERT INTO processed_events (event_id, processed_at)
            VALUES (?, ?)
            ON CONFLICT DO NOTHING
            """, eventId, Instant.now());
    }
}
```

## Key Insight

> **Exactly-once in Kafka requires work at every stage.** Enable idempotent producers, use transactions for atomic multi-partition sends, and deduplicate at the consumer using event IDs. No single setting gives you exactly-once.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Relying on Kafka alone | Consumer deduplication needed | Consume with deduplication |
| No idempotency key | Can't deduplicate | Use business ID as key |
| Transactions without idempotency | Consumer crash causes reprocess | Consumer idempotency |
| Ignoring exactly-once overhead | Performance cost | Use only where needed |
