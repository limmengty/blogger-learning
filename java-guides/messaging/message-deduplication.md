# Message Deduplication

## What It Does

Mechanisms for detecting and handling duplicate messages in messaging systems. Ensures that processing the same message multiple times produces the same result as processing it once.

## Why It Matters

Duplicate messages are inevitable:

```
Why duplicates happen:
1. Producer retry on timeout (doesn't know if broker received it)
2. Consumer crash after processing but before commit
3. NetworkPartition → Broker thinks message sent, consumer didn't receive it
4. At-least-once delivery semantics

Result: Without deduplication = duplicate actions = money lost, data corrupted
```

## Producer-Side Idempotency

```java
@Service
public class IdempotentOrderProducer {
    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public void sendOrderEvent(Order order) {
        // Use idempotency key - Kafka uses it to deduplicate
        ProducerRecord<String, OrderEvent> record = new ProducerRecord<>(
            "order-events",
            order.getIdempotencyKey(),  // Kafka uses this as deduplication key
            toEvent(order)
        );
        kafkaTemplate.send(record);
    }

    @Bean
    public ProducerFactory<String, OrderEvent> producerFactory() {
        Map<String, Object> config = new HashMap<>();
        config.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
        config.put(ProducerConfig.ACKS_CONFIG, "all");
        config.put(ProducerConfig.MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION, 1);
        return new DefaultKafkaProducerFactory<>(config);
    }
}
```

## Consumer-Side Deduplication

```java
@Service
public class IdempotentOrderConsumer {
    private final JdbcTemplate jdbcTemplate;

    @KafkaListener(topics = "order-events", groupId = "order-consumer")
    @Transactional
    public void consume(OrderEvent event, Acknowledgment ack) {
        // Insert into processed_events - primary key = event ID
        // If duplicate, this fails and we skip processing
        try {
            jdbcTemplate.update("""
                INSERT INTO processed_events(event_id, order_id, processed_at)
                VALUES (?, ?, ?)
                """,
                event.getEventId(),
                event.getOrderId(),
                Instant.now()
            );
        } catch (DataIntegrityViolationException e) {
            log.info("Duplicate event {} already processed", event.getEventId());
            ack.acknowledge();
            return;
        }

        // Process the event
        processOrderEvent(event);
        ack.acknowledge();
    }
}
```

## Filter-Based Deduplication

```java
@Service
public class DeduplicatingMessageProcessor {
    private final RedisTemplate<String, String> redis;
    private final Duration deduplicationWindow = Duration.ofHours(1);

    public <T> Optional<T> processWithDedup(String messageId,
                                           Supplier<T> processor) {
        String redisKey = "dedup:" + messageId;

        // Try to set - if key exists, this is a duplicate
        Boolean wasSet = redis.opsForValue()
            .setIfAbsent(redisKey, "1", deduplicationWindow);

        if (Boolean.FALSE.equals(wasSet)) {
            log.debug("Duplicate message detected: {}", messageId);
            return Optional.empty();
        }

        T result = processor.get();
        return Optional.ofNullable(result);
    }
}
```

## Database-Level Deduplication

```java
@Service
public class IdempotentOrderService {
    private final OrderRepository orderRepository;

    @Transactional
    public OrderResult processOrderCommand(OrderCommand command) {
        // Check if already processed
        if (orderRepository.existsByCommandId(command.getCommandId())) {
            log.info("Command {} already processed, returning existing result",
                command.getCommandId());
            return orderRepository.findResultByCommandId(command.getCommandId());
        }

        // Execute command
        OrderResult result = executeOrderCommand(command);

        // Store result with command ID
        orderRepository.saveResult(command.getCommandId(), result);

        return result;
    }
}

@Entity
@Table(name = "order_results")
public class OrderResult {
    @Id
    private UUID id;

    @Column(name = "command_id", unique = true)
    private String commandId;

    private Instant processedAt;
}
```

## Key Insight

> **Deduplication is easier when your operations are idempotent.** Designing operations to be safely retried is better than building deduplication infrastructure. When you need deduplication, use database unique constraints for guaranteed exactly-once semantics.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Relying only on producer deduplication | Consumer crashes cause duplicates | Consumer deduplication |
| In-memory deduplication | Doesn't work across instances | Use database or Redis |
| No deduplication window | Memory grows forever | TTL-based deduplication |
| Deduplication without idempotent ops | Same event processed multiple times | Make operations idempotent |
