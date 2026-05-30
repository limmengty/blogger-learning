# Kafka Partition Strategy

## What It Does

Determines how records are distributed across Kafka partitions. Partition count governs parallelism (consumer count), ordering guarantees, and throughput.

## Why It Matters

A partition is the unit of parallelism in Kafka:
- **One partition, one consumer** in a consumer group
- **Ordering guaranteed only per partition** (not across partitions)
- **Throughput scales linearly with partitions** (up to broker/network limits)

Wrong partition strategy causes:
- Hot partitions (one partition overloaded while others idle)
- Out-of-order events (payments before order creation)
- Consumer rebalance storms (bad partition count)

## Partition Assignment

```
Producer with key:
key=UUID_A → hash(key) % numPartitions = partition 2
key=UUID_B → hash(key) % numPartitions = partition 0
key=UUID_C → hash(key) % numPartitions = partition 2 ← same partition as A

Producer without key (round-robin):
Records distributed round-robin across all partitions
```

## Key-Based Partitioning (Ordered Per Entity)

```java
@Service
@RequiredArgsConstructor
public class OrderEventProducer {
    private final KafkaTemplate<String, Object> kafkaTemplate;
    private static final String TOPIC = "order-events";

    public void publishOrderCreated(Order order) {
        // Use orderId as key — all events for same order go to same partition
        kafkaTemplate.send(TOPIC, order.getId().toString(), new OrderCreatedEvent(order));
    }

    public void publishPaymentSettled(UUID orderId, Money amount) {
        // Same orderId → same partition → ordered relative to other order events
        kafkaTemplate.send(TOPIC, orderId.toString(), new PaymentSettledEvent(orderId, amount));
    }
}
```

## Choosing Partition Count

| Throughput Target | Partitions | Consumer Min | Notes |
|-----------------|-----------|--------------|-------|
| Dev / Testing | 3-6 | 3 | Low volume |
| Production (moderate) | 12-24 | 12 | Medium load, good parallelism |
| High throughput | 48-96 | 48 | Netflix-level scale |
| Ultra high throughput | 200+ | 200 | Requires careful broker config |

### Formula: Partition Count = max(consumer throughput needed, throughput target)

```java
// Estimate partitions based on throughput
// Assumptions: single partition can do ~10MB/s sustained
//             consumer can process ~1MB/s
long targetMBps = 100;  // Target throughput
int partitionsForThroughput = (int) Math.ceil(targetMBps / 10.0);

int targetConsumers = 16;  // Desired parallelism
int targetPartitions = Math.max(partitionsForThroughput, targetConsumers);

log.info("Recommended partitions: {}", targetPartitions);
```

## Partition Strategy by Event Type

### Strategy 1: Entity-Based (Order Events)

```
Topic: order-events
Key: orderId (UUID)

Benefits:
- All events for same order in same partition → ordering preserved
- Payment → Inventory → Fulfillment all ordered correctly

Use: Events where order of events matters per entity
```

### Strategy 2: Tenant-Based (Multi-Tenant SaaS)

```
Topic: tenant-events
Key: tenantId

Benefits:
- Same tenant's events in same partition → tenant isolation
- Consumer can track per-tenant lag easily

Use: Multi-tenant with per-tenant event ordering
```

### Strategy 3: Broadcast (No Key)

```
Topic: config-updates
(no key)

All consumers in group receive all messages
Ordering not important (config updates are idempotent snapshots)
```

## Consumer Group Scaling

```java
@Bean
public ConcurrentKafkaListenerContainerFactory<String, Object> kafkaListenerContainerFactory(
        ConsumerFactory<String, Object> consumerFactory,
        ConcurrentKafkaListenerContainerFactoryConfigurer configurer) {

    configurer.configure(
        consumerFactory.setConcurrency(3)  // 3 threads per consumer instance
    );

    // Each thread is a separate consumer in the group
    // All 3 consume from assigned partitions
}
```

### Scaling Rules

```
1 partition  = 1 consumer max per group (others idle)
2 partitions = up to 2 concurrent consumers
N partitions = up to N concurrent consumers

To scale: add partitions (doesn't affect key→partition mapping)

DO NOT reduce partitions (only increase)
```

## Common Problems

### Hot Partition (Skew)

```java
// Problem: User activity skewed toward "power users"
// key=userId on user-activity topic
// 20% of users = 80% of activity → 1 partition overloaded

// Solutions:
// 1. Partition by composite key: tenantId + userId
kafkaTemplate.send("user-activity", tenantId + "|" + userId, event);

// 2. Use sticky session producer to spread load
KafkaProducer producer = new KafkaProducer<>(props);
producer.send(new ProducerRecord<>(topic, null, value), // null key = round robin
    (metadata, exception) -> {});

// 3. Separate hot data into dedicated topic
```

### Partition Misallocation

```yaml
# Kafka broker config — per-broker allocation
# If you have 3 brokers, minimum 3 partitions per topic
# Partitions can be distributed across brokers automatically

# Check partition distribution
kafka-topics.sh --describe --topic order-events --bootstrap-server broker:9092
```

### Exactly-Once Pitfalls

```java
// Problem: With key-based partitioning, re-delivery on retry
// goes to same partition (good for order, bad for exact-once processing)

// Solution: Idempotent producer + idempotent consumers
@Bean
public ProducerFactory<?, ?> idempotentProducerFactory() {
    DefaultKafkaProducerFactory<?, ?> factory = new DefaultKafkaProducerFactory<>(props);
    factory.setTransactionIdPrefix("orderSvc");  // Exactly-once transaction
    return factory;
}

// Consumer must handle duplicates idempotently
@Service
public class OrderEventConsumer {
    private final Set<String> processedEventIds = ConcurrentHashSet.newKeySet();

    @KafkaListener(topics = "order-events")
    public void consume(OrderEvent event, @Header(KafkaHeaders.RECEIVED_PARTITION) int partition) {
        if (!processedEventIds.add(event.getEventId())) {
            return;  // Already processed — skip
        }
        processEvent(event);
    }
}
```

## Monitoring Partition Lag

```java
// Spring Boot actuator endpoint
@GetMapping("/actuator/kafkaconsumer")
public Map<String, Object> kafkaMetrics() {
    Map<String, Object> metrics = new HashMap<>();
    // Consumer lag: how far behind consumer is from producer
    // Critical metric for scaling decisions
    return metrics;
}
```

### Key Metrics per Partition

| Metric | Alert If |
|--------|---------|
| `consumer_lag` | > 10000 messages |
| `records_per_partition` | Highly skewed (> 3x average) |
| `produce_rate` | Low on some partitions |

## Key Insight

> **Use entity ID as partition key for ordered events.** If order matters (`PaymentSettled` must come after `PaymentAuthorized` for same order), use `orderId` as key. This guarantees both ordering and colocation of related events.

## Partition Count vs Retention

```yaml
# Retention is independent of partition count
# But more partitions = more open file handles on brokers

# Tune for high-throughput scenarios
Offsets.topic.partition.count=32       # Internal topic for offsets
Offsets.topic.segment.bytes=104857600 # 100MB segments (faster cleanup)
```

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Too few partitions | Can't scale consumers beyond partition count | Estimate growth; over-provision partitions |
| Too many partitions | Broker resource exhaustion (file handles, memory) | Stay under ~4000 partitions per broker |
| No key on ordered events | Events for same entity scattered → wrong order | Use entity ID as key |
| Random partition key | Can't track per-entity lag, hot partition | Composite key or tenant isolation |
