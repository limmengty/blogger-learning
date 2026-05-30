# Job Queue + JobBuffer Pattern (Deduplication)

## What It Does

Buffers incoming jobs with identical keys, absorbing duplicates within a time window, then flushes only one job per key — preventing duplicate processing from repeated events.

## When to Use

- Mass webhook events that trigger the same action (e.g., 100 order cancellations → 1 email)
- User double-clicks that create duplicate operations
- High-frequency events that would overwhelm a downstream service
- Idempotency at the batch level while allowing eventual completion

## Why It Matters

Without buffering, a burst of 100 identical events creates 100 database writes, 100 API calls, 100 emails. With deduplication, you process 1 and discard 99. This transforms a scalability problem into a manageable steady state.

## Problem It Solves

```
Problem: 100 order cancellations from external system (same order, same customer)
Without Buffer:    → 100 identical emails to customer
With JobBuffer:     → 1 email to customer
```

## Implementation

```java
@Service
public class JobBufferService {
    private final Map<String, BufferedJob> buffers = new ConcurrentHashMap<>();
    private final Duration bufferWindow = Duration.ofMillis(500);

    public Optional<Job> tryBuffer(Job job) {
        String key = computeBufferKey(job);
        BufferedJob existing = buffers.get(key);

        if (existing != null) {
            existing.merge(job); // Absorb into existing (deduplicate)
            return Optional.of(existing.getJob());
        }

        // Start buffering
        BufferedJob buffered = new BufferedJob(job, this::flush);
        buffers.put(key, buffered);
        return Optional.empty(); // Not flushed yet
    }

    @Scheduled(fixedDelay = 500)
    public void flushExpiredBuffers() {
        Instant cutoff = Instant.now().minus(bufferWindow);
        buffers.entrySet().removeIf(e -> {
            if (e.getValue().getCreatedAt().isBefore(cutoff)) {
                jobQueueService.enqueue(e.getValue().getJob());
                return true;  // remove from buffer
            }
            return false;  // keep buffering
        });
    }

    private String computeBufferKey(Job job) {
        // e.g., "email:customer123:welcome" — groups identical jobs
        return job.getType() + ":" + job.getTargetId() + ":" + job.getAction();
    }
}

public class BufferedJob {
    private final Job job;
    private final Instant createdAt;
    private final Runnable flushCallback;
    private int absorbedCount = 1;

    public BufferedJob(Job job, Runnable flushCallback) {
        this.job = job;
        this.createdAt = Instant.now();
        this.flushCallback = flushCallback;
    }

    public void merge(Job other) {
        // Combine or ignore — depends on job semantics
        // e.g., quantities add up, or most recent wins
        this.absorbedCount++;
    }

    public Job getJob() { return job; }
    public Instant getCreatedAt() { return createdAt; }
}
```

## Flushing Strategy

```java
// Caller checks if job was buffered
@Service
public class OrderCancellationService {
    private final JobBufferService jobBuffer;

    public void cancelOrder(UUID orderId) {
        Job job = new Job("cancel-order", orderId, null);
        Optional<Job> flushed = jobBuffer.tryBuffer(job);

        if (flushed.isPresent()) {
            // This instance was selected as the flusher
            jobQueueService.enqueue(flushed.get());
        }
        // else: absorbed by another concurrent call
    }
}
```

## Key Insight

> Same key (e.g., `email:customer123:welcome`) absorbs duplicates. 100 cancellations with identical key → 1 email sent.

## Granularity of Key Design

| Key Design | What Gets Buffered | Use Case |
|-----------|-------------------|----------|
| `"job:orderId"` | Same order, multiple requests | Cancellation, status update |
| `"email:customerId:welcome"` | Same customer, same type | Welcome email, reset password |
| `"inventory:productId"` | Same product, high frequency | Stock level updates |
| `"*"` (very coarse) | Everything buffered | Emergency throttle |

## Pitfalls

| Pitfall | Problem | Solution |
|---------|---------|---------|
| Buffer window too short | Concurrent requests split across windows | Increase window (500ms~2s) or use distributed lock |
| Non-idempotent jobs | Buffered but still fires multiple times | Design flush to be idempotent |
| Memory growth | Unbounded buffer fills heap | Evict old entries via scheduled cleanup |
| No flush on shutdown | Jobs lost when app stops | Register shutdown hook to flush remaining |

## Comparison with Distributed Approaches

| Aspect | In-memory JobBuffer | Redis-backed deduplication |
|--------|---------------------|---------------------------|
| Scope | Single JVM instance | All JVM instances |
| Distribution | Not synchronized | Synchronized across nodes |
| Use when | Single instance, low volume | Multi-instance, high volume |
| Complexity | Simple `ConcurrentHashMap` | Pub/sub or Redis streams |

## Related Patterns

- **Outbox Pattern** (this file): Ensures entity + event saved atomically. JobBuffer sits downstream, reducing load on the outbox processor.
- **CQRS**: JobBuffer can feed into read model updates.
