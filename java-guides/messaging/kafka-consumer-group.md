# Kafka Consumer Group

## What It Does

A set of consumers that cooperate to process messages from Kafka topics. Partitions are distributed among group members — adding consumers scales processing throughput; losing a consumer triggers rebalance.

## Why It Matters

Without consumer groups, you'd have to manually coordinate who's processing what:

```mermaid
flowchart TB
    subgraph WithoutCG["X Without Consumer Groups"]
        P[Producer]
        T[Topic<br/>12 partitions]
        C1[Consumer 1]
        C2[Consumer 2]
        C3[Consumer 3]
        C4[Consumer 4]
        P --> T
        T -->|manual assignment| C1
        T -->|manual assignment| C2
        T -->|manual assignment| C3
        T -->|manual assignment| C4
        C3 -.x|"dies"| T
    end

    subgraph WithCG["Check With Consumer Groups"]
        P2[Producer]
        T2[Topic<br/>12 partitions]
        G["order-processor<br/>group"]
        C21[Consumer 1]
        C22[Consumer 2]
        C23[Consumer 3<br/>Warning died]
        C24[Consumer 4]
        P2 --> T2
        T2 -->|auto-assign| G
        G -->|3 part| C21
        G -->|3 part| C22
        G -->|3 part| C24
        C23 -.x|"rebalance"| G
    end

    WithoutCG --> WithCG

    style WithoutCG fill:#ffcdd2
    style WithCG fill:#c8e6c9
```

## Consumer Group Configuration

```yaml
# application.yml
spring:
  kafka:
    consumer:
      group-id: order-processing-group  # Consumer group ID
      auto-offset-reset: earliest       # Where to start if no committed offset
      enable-auto-commit: false        # Manual commit for exactly-once
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      properties:
        max.poll.records: 100           # Records per poll
        max.poll.interval.ms: 300000   # Max time between polls (5 min)
        session.timeout.ms: 10000      # Consumer group session timeout
        heartbeat.interval.ms: 3000    # Heartbeat to coordinator
```

### Java Configuration

```java
@Configuration
@EnableKafka
public class KafkaConsumerConfig {
    @Bean
    public ConsumerFactory<String, OrderEvent> consumerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ConsumerConfig.GROUP_ID_CONFIG, "order-processing-group");
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);
        props.put(JsonDeserializer.TRUSTED_PACKAGES, "com.ecommerce.events");
        props.put(JsonDeserializer.VALUE_DEFAULT_TYPE, OrderEvent.class.getName());

        return new DefaultKafkaConsumerFactory<>(props);
    }

    @Bean
    public KafkaListenerContainerFactory<ConcurrentMessageListenerContainer<String, OrderEvent>>
            kafkaListenerContainerFactory(ConsumerFactory<String, OrderEvent> factory) {

        ConcurrentKafkaListenerContainerFactory<String, OrderEvent> factory =
            new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(factory);
        factory.setConcurrency(3);           // 3 consumer threads per instance
        factory.getContainerProperties().setAckMode(AckMode.MANUAL);

        return factory;
    }
}
```

## Processing with Manual Offset Management

```java
@Service
@Slf4j
public class OrderEventConsumer {
    private final OrderService orderService;
    private final IndexService indexService;

    @KafkaListener(
        topics = "order-events",
        groupId = "order-processing-group",
        containerFactory = "kafkaListenerContainerFactory"
    )
    public void consume(OrderEvent event, Acknowledgment ack) {
        try {
            processEvent(event);
            ack.acknowledge();  // Commit offset after successful processing
        } catch (Exception e) {
            log.error("Failed to process order event {}", event.orderId(), e);
            // Don't acknowledge — will be reprocessed after retry
            handleProcessingFailure(event, e);
        }
    }

    private void processEvent(OrderEvent event) {
        switch (event.type()) {
            case CREATED -> orderService.createOrder(event.order());
            case UPDATED -> orderService.updateOrder(event.order());
            case CANCELLED -> orderService.cancelOrder(event.orderId());
            default -> log.warn("Unknown event type: {}", event.type());
        }
    }
}
```

## Concurrent Consumer Processing

```java
@Component
public class ParallelOrderConsumer {
    private final ExecutorService executor = Executors.newFixedThreadPool(10);

    @KafkaListener(
        topics = "order-events",
        groupId = "parallel-order-group",
        containerFactory = "kafkaListenerContainerFactory"
    )
    public void consume(OrderEvent event, Acknowledgment ack) {
        CompletableFuture.runAsync(() -> processWithRetry(event), executor)
            .whenComplete((result, ex) -> {
                if (ex != null) {
                    handleFailure(event, ex);
                } else {
                    ack.acknowledge();
                }
            });
    }

    private void processWithRetry(OrderEvent event) {
        int retryCount = 0;
        while (retryCount < 3) {
            try {
                orderService.processOrderEvent(event);
                return;
            } catch (TransientException e) {
                retryCount++;
                log.warn("Retry {} for order {}", retryCount, event.orderId());
                if (retryCount < 3) {
                    Thread.sleep(1000L * retryCount);
                }
            }
        }
    }
}
```

## Consumer Group Rebalance Handling

```java
@Component
@Slf4j
public class RebalanceListener implements ConsumerRebalanceListener {
    private final OffsetManager offsetManager;

    @Override
    public void onPartitionsRevoked(Collection<TopicPartition> partitions) {
        // Called BEFORE partitions are revoked
        log.info("Partitions revoked: {}", partitions);

        // Commit offsets for partitions being revoked
        for (TopicPartition partition : partitions) {
            long offset = offsetManager.getLastProcessedOffset(partition);
            if (offset > 0) {
                offsetManager.commitOffset(partition, offset);
                log.debug("Committed offset {} for partition {}",
                    offset, partition);
            }
        }
    }

    @Override
    public void onPartitionsAssigned(Collection<TopicPartition> partitions) {
        // Called AFTER partitions are assigned
        log.info("Partitions assigned: {}", partitions);

        for (TopicPartition partition : partitions) {
            // Seek to committed offset
            long committedOffset = offsetManager.getCommittedOffset(partition);
            if (committedOffset > 0) {
                // positioned for next message after committed offset
            }
        }
    }

    @Override
    public void onPartitionsLost(Collection<TopicPartition> partitions) {
        // Called when partitions are taken away (not revoked normally)
        log.warn("Partitions lost unexpectedly: {}", partitions);
    }
}
```

## Partition Assignment Strategies

```java
@Configuration
public class CustomPartitionAssignorConfig {
    @Bean
    public KafkaConsumerFactory<String, OrderEvent> consumerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ConsumerConfig.GROUP_ID_CONFIG, "sticky-order-group");
        props.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG,
            StickyAssignor.class.getName());  // Minimize partition movement
        // Default: RangeAssignor (balance evenly but can cause reassignment)
        // RoundRobinAssignor: Strict round-robin across consumers
        // StickyAssignor: Minimize partition movement on rebalance

        return new DefaultKafkaConsumerFactory<>(props);
    }
}
```

## Consumer Lag Monitoring

```java
@Service
public class ConsumerLagMonitor {
    private final KafkaConsumer<String, Object> adminConsumer;
    private final MeterRegistry meterRegistry;

    public void monitorLag(String groupId, String topic) {
        List<TopicPartition> partitions = adminConsumer.partitionsFor(topic).stream()
            .map(p -> new TopicPartition(topic, p.partition()))
            .toList();

        Map<TopicPartition, Long> endOffsets = adminConsumer.endOffsets(partitions);

        for (TopicPartition partition : partitions) {
            long committed = getCommittedOffset(groupId, partition);
            long end = endOffsets.get(partition);
            long lag = end - committed;

            if (lag > 10000) {
                log.warn("High consumer lag detected: topic={}, partition={}, lag={}",
                    topic, partition.partition(), lag);
                alertOnHighLag(groupId, topic, partition, lag);
            }

            meterRegistry.gauge("kafka.consumer.lag",
                Tags.of(
                    "group", groupId,
                    "topic", topic,
                    "partition", String.valueOf(partition.partition())
                ),
                lag
            );
        }
    }
}
```

## Key Insight

> **Consumer groups handle the hard part: coordination and failure recovery.** You add consumers, Kafka rebalances. A partition can only be processed by one consumer at a time within a group. Set `session.timeout.ms` appropriately — too short and you'll get spurious rebalances; too long and failure detection is slow.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| More consumers than partitions | Some consumers idle | Max consumers = partition count |
| No manual offset commit | At-least-once not exactly-once | Commit after successful processing |
| Processing in listener thread | Blocking slows rebalance | Use async processing |
| session.timeout too short | Spurious rebalances | Allow network delays |
| Consumer group with single consumer | No parallelism | Ensure concurrency ≤ partition count |
