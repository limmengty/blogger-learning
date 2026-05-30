# Backpressure Handling

## What It Does

Prevents fast producers from overwhelming slow consumers by signaling when the consumer is overwhelmed, allowing the producer to slow down or buffer gracefully.

## Why It Matters

Without backpressure, consumer overload cascades to system failure:

```
Producer (1000 msg/s) → Queue (unbounded) → Consumer (100 msg/s)
                                                    ↓
                               Queue grows until memory exhausted
                               → OOM crash OR message loss
```

With backpressure:
```
Producer (1000 msg/s) → Consumer (100 msg/s)
Consumer signals: "I can't keep up"
Producer reduces rate OR pauses producing
Queue stays bounded, system stays stable
```

## Backpressure Mechanisms

### 1. Bounded Queue (Foundation)

```java
// Bounded queue — blocks orReject producer when full
BlockingQueue<Task> taskQueue = new LinkedBlockingQueue<>(1000);

// Producer: offer with timeout
public void submit(Task task) {
    boolean offered = taskQueue.offer(task, 5, TimeUnit.SECONDS);
    if (!offered) {
        throw new QueueFullException("Consumer can't keep up, rejecting task");
    }
}

// Alternative: wait indefinitely when full
public void submitBlocking(Task task) throws InterruptedException {
    taskQueue.put(task);  // Blocks until space available
}
```

### 2. Kafka Consumer Backpressure

```java
// Kafka: slow consumer automatically gets less data
@Bean
public ConcurrentKafkaListenerContainerFactory<String, Object> factory(
        ConsumerFactory<String, Object> cf) {
    ConcurrentKafkaListenerContainerFactory<String, Object> factory =
        new ConcurrentKafkaListenerContainerFactory<>();
    factory.setConsumerFactory(cf);
    factory.setConcurrency(3);                      // 3 consumer threads
    factory.setPollTimeout(Duration.ofSeconds(3));  // Wait up to 3s for records
    factory.setMaxPollRecords(100);                 // Limit records per poll

    // Also enable manual offset commit for true backpressure
    factory.getContainerProperties().setAckMode(
        ContainerProperties.AckMode.MANUAL);
    return factory;
}
```

### 3. Reactive Streams Backpressure (Project Reactor)

```java
// Flux with backpressure: onRequest limits how much data flows
@Service
public class ReactiveOrderService {
    public Flux<Order> getOrders(UUID customerId) {
        return orderRepository.findByCustomerId(customerId)
            .limitRate(100)  // Request max 100 at a time
            .onBackpressureBuffer(1000)  // Buffer up to 1000, then FAIL
            .onBackpressureDrop(dropped ->
                log.warn("Backpressure drop: {} orders dropped", dropped));
    }
}

// Downstream consumer controls rate
@GetMapping("/orders/stream")
public Flux<Order> streamOrders() {
    return orderService.getOrders(customerId)
        .delayElements(Duration.ofMillis(100));  // Process slowly
}
```

## Backpressure Strategies

### 1. Load Shedding (Drop Non-Critical)

```java
@Service
public class OrderProcessingService {
    private final Queue<Task> taskQueue = new LinkedBlockingQueue<>(1000);

    public void submitTask(Task task) {
        // Priorities: CRITICAL tasks to front, LOW priority dropped
        if (task.getPriority() == Priority.CRITICAL) {
            taskQueue.offer(task);  // Always accept
        } else if (!taskQueue.offer(task)) {
            metrics.increment("tasks.dropped");
            throw new ServiceOverloadedException("System at capacity");
        }
    }
}
```

### 2. Rate Limiting Producer

```java
@Service
public class RateLimitedProducer {
    private final ScheduledExecutorService scheduler = Executors.newSingleThreadScheduledExecutor();
    private final AtomicInteger pendingCount = new AtomicInteger(0);
    private volatile boolean paused = false;

    // Pull model: consumer asks for data, not push model
    public void consume(TaskConsumer consumer) {
        while (!Thread.currentThread().isInterrupted()) {
            // If consumer has capacity
            if (!paused && pendingCount.get() < MAX_PENDING) {
                Task task = taskQueue.poll(100, TimeUnit.MILLISECONDS);
                if (task != null) {
                    pendingCount.incrementAndGet();
                    try {
                        consumer.process(task);
                    } finally {
                        pendingCount.decrementAndGet();
                    }
                }
            } else {
                // Backpressure signal: consumer can't keep up
                // Wait for pending to drain
                Thread.sleep(100);
            }
        }
    }
}
```

### 3. Consumer Feedback Loop

```java
// Consumer adjusts its poll rate based on processing time
@Service
public class AdaptiveConsumer {
    private volatile int pollRecords = 100;
    private final MovingAverage processingTime = new MovingAverage(100);

    @KafkaListener(topics = "orders", groupId = "order-consumer")
    public void consume(OrderEvent event) {
        long start = System.currentTimeMillis();
        try {
            processOrder(event);
        } finally {
            processingTime.add(System.currentTimeMillis() - start);
            adjustPollRate();
        }
    }

    private void adjustPollRate() {
        double avgProcessingTime = processingTime.getAverage();
        if (avgProcessingTime > 500) {
            // Processing taking too long — reduce incoming load
            pollRecords = Math.max(10, pollRecords / 2);
            log.info("Reducing poll batch to {}", pollRecords);
        } else if (avgProcessingTime < 100) {
            // Processing fast — can handle more
            pollRecords = Math.min(500, pollRecords + 10);
        }
    }
}
```

## Health-Based Rejection

```java
@Service
public class BackpressureHealthIndicator implements HealthIndicator {
    private final AtomicInteger queueSize = new AtomicInteger(0);
    private volatile boolean overloaded = false;

    @Override
    public Health health() {
        if (overloaded) {
            return Health.down()
                .withDetail("reason", "Consumer overloaded, queue full")
                .withDetail("queueSize", queueSize.get())
                .build();
        }
        return Health.up().build();
    }

    public void reportQueueSize(int size) {
        queueSize.set(size);
        overloaded = size > 800;  // Threshold
    }
}
```

## Key Insight

> **Backpressure is a conversation between producer and consumer.** The consumer must signal when it's overwhelmed — via bounded queues, HTTP 429 responses, or reactive streams `request()`. Without these signals, producers have no way to know they should slow down and will keep sending until systems fail.

## Backpressure in HTTP

```java
@RestController
public class DownloadController {
    @GetMapping("/api/download/large")
    public void downloadLargeFile(HttpServletResponse response) {
        // Don't buffer entire file in memory
        // Stream directly to response
        response.setContentType("application/octet-stream");
        try (OutputStream out = response.getOutputStream()) {
            for (Chunk chunk : largeFileReader.chunks()) {
                out.write(chunk.getBytes());
                out.flush();  // Flush each chunk
            }
        }
    }

    // Or use 429 + Retry-After header
    @GetMapping("/api/heavy-calculation")
    public ResponseEntity<?> heavyCalculation() {
        if (service.isOverloaded()) {
            return ResponseEntity.status(429)
                .header("Retry-After", "30")
                .body("Service at capacity, retry after 30 seconds");
        }
        return ResponseEntity.ok(service.calculate());
    }
}
```

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Unbounded queues | Memory grows until OOM | Always use bounded queues |
| Ignoring backpressure signal | Producer keeps sending, system crashes | Honor 429, backpressure signals |
| Blocking producer | Backpressure delays entire system | Buffer then shed OR slow gracefully |
| No monitoring | Can't see backlog building | Metric: queue depth, consumer lag |
