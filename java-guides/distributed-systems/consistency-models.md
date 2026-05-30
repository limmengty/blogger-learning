# Consistency Models

## What It Does

Explains different consistency guarantees in distributed systems — from strong consistency (linearizability) to eventual consistency. Each model represents a different trade-off between correctness and performance.

## Why It Matters

You can't have perfect consistency AND perfect performance:

```mermaid
flowchart LR
    subgraph Spectrum["Consistency Spectrum"]
        direction LR
        S["Strong<br/>Linearizability"] --> Seq["Sequential"] --> C["Causal"] --> E["Eventual"]
    end

    subgraph Properties["Trade-offs"]
        L["Latency: High"] --- E2["Low"]
        A["Availability: Low"] --- A2["High"]
        CX["Complexity: High"] --- CX2["Low"]
    end

    S --- L
    E --- E2

    style S fill:#ffcdd2
    style E fill:#c8e6c9
```

Understanding consistency models helps you choose the right level for each operation:
- Bank balance: Strong consistency (financial accuracy)
- Product prices: Eventual consistency (a few seconds lag fine)
- Social likes: Weak consistency (approximate is fine)

## Linearizability

```java
// Linearizability: Reads see the most recent completed write
// - Highest consistency
// - Highest latency (requires quorum)

public class LinearizableKeyValueStore {
    private final RaftConsensus consensus;

    public void write(String key, String value) {
        // Write goes through Raft consensus
        // Not visible to readers until majority acknowledges
        consensus.replicate(new LogEntry(command(key, value)));
    }

    public String read(String key) {
        // Must read from leader to ensure linearizability
        // Or read from any node with lease or quorum
        return consensus.read(key);
    }
}
```

## Sequential Consistency

```java
// Sequential: All nodes see same order of writes, but may lag
// Relaxed from linearizability
// Reads can lag slightly

public class SequentialKeyValueStore {
    private final KafkaLog<String, String> kafkaLog;

    // Writes to single partition (ordered within partition)
    public void write(String key, String value) {
        kafkaLog.append(key, value);  // Kafka ordering per partition
    }

    // Reads see writes in order, but not necessarily latest
    public String read(String key) {
        return kafkaLog.get(key);  // May lag due to consumer lag
    }
}
```

## Eventual Consistency

```java
// Eventual: Updates propagate asynchronously
// Reads may see stale data, eventually converges

public class EventuallyConsistentStore {
    private final RedisTemplate<String, String> redis;
    private final PostgresTemplate postgres;

    public void write(String key, String value) {
        // Write to primary (PostgreSQL)
        postgres.update(key, value);

        // Async propagation to replicas (Redis)
        redis.opsForValue().setAsync(key, value);
    }

    public String read(String key) {
        // Read from cache
        String cached = redis.opsForValue().get(key);
        if (cached != null) {
            return cached;  // May be stale
        }
        return postgres.read(key);  // Fallback to primary
    }
}
```

## Causal Consistency

```java
// Causal: Causally related operations are seen in order
// Not casually related may be seen in different orders
// Example: "user posts comment" → "user sees comment" (causal)
// But: "user posts comment A" → "user posts comment B" (concurrent)

public class CausalOrderService {
    private final VectorClockService clocks;

    public TimelineEntry post(UUID userId, String content) {
        VectorClock clock = clocks.getClock(userId);
        clock.increment(userId);

        return new TimelineEntry(
            content,
            clock.timestamp(),
            clock
        );
    }

    public List<TimelineEntry> getTimeline(UUID userId) {
        // Return entries ordered by vector clock
        return timeline.get(userId).stream()
            .sorted((a, b) -> VectorClock.compare(a.clock(), b.clock()))
            .collect(Collectors.toList());
    }
}
```

## Per-Operation Consistency Selection

```java
@Service
public class MixedConsistencyService {
    // Strong consistency: Money operations
    @StronglyConsistent
    public void transfer(UUID fromAccount, UUID toAccount, Money amount) {
        // Requires quorum, linearizability
    }

    // Eventual consistency: Analytics writes
    @EventuallyConsistent
    public void recordAnalyticsEvent(AnalyticsEvent event) {
        // Async to analytics store
    }

    // Causal consistency: Social feed
    @CausallyConsistent
    public void postComment(UUID postId, Comment comment) {
        // Preserve causal ordering
    }
}
```

## Key Insight

> **Consistency is a spectrum, not binary.** Choose the weakest consistency that still guarantees correctness for each operation. Most operations can tolerate eventual consistency. Reserve strong consistency for operations with financial or safety-critical implications.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Uniform strong consistency | Unnecessary overhead | Mix consistency models |
| Not knowing your model's guarantees | Data corruption | Document consistency per operation |
| Mixing consistency mid-request | Unpredictable behavior | Consistent model per operation |
| Assuming eventual = no consistency | Dangerous for some operations | Eventual still converges |
