# Async Processing and Event-Driven APIs

## What It Does

Synchronous APIs block until the operation completes. Asynchronous APIs return immediately and process in the background. Event-driven architectures decouple producers from consumers through a message broker.

## Sync vs Async Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Server
    participant MQ as Message Queue
    participant WORKER as Worker

    Note over C,WORKER: Synchronous (blocking)
    C->>API: POST /api/orders<br/>{productId, qty}
    API->>API: Process payment (3s)
    API->>API: Reserve inventory (2s)
    API->>API: Send email (1s)
    API-->>C: 201 Created (6s total)

    Note over C,WORKER: Asynchronous (non-blocking)
    C->>API: POST /api/orders<br/>{productId, qty}
    API->>MQ: Publish OrderCreated event
    API-->>C: 202 Accepted<br/>Location: /api/orders/123/status
    MQ->>WORKER: OrderCreated event
    WORKER->>WORKER: Process payment (3s)
    WORKER->>WORKER: Reserve inventory (2s)
    WORKER->>WORKER: Send email (1s)
```

## Spring @Async

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean
    public Executor asyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-");
        executor.initialize();
        return executor;
    }
}
```

```java
@Service
public class OrderService {

    @Async("asyncExecutor")
    @Retryable(
        maxAttempts = 3,
        backoff = @Backoff(delay = 1000, multiplier = 2)
    )
    public void sendOrderConfirmationAsync(UUID orderId) {
        // Runs in background thread pool
        Order order = orderRepository.findById(orderId).orElseThrow();
        emailService.sendOrderConfirmation(order.getCustomerEmail(), order);
    }
}
```

## Outbox Pattern (Transactional Messaging)

The outbox pattern ensures messages are sent exactly-once, in-order, with the business transaction:

```mermaid
graph LR
    A["Order Service"] --> B["Database Transaction"]
    B --> C["orders table"]
    B --> D["outbox table"]
    D --> E["Outbox Relay"]
    E --> F["Message Broker"]

    Note over A,F: Atomic: both commit or both rollback
```

```java
@Entity
@Table(name = "outbox_events")
public class OutboxEvent {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String aggregateType;  // "Order", "Payment", etc.

    @Column(nullable = false)
    private String aggregateId;    // Order UUID

    @Column(nullable = false)
    private String eventType;      // "ORDER_CREATED", "ORDER_CANCELLED"

    @Column(columnDefinition = "jsonb")
    private String payload;

    @Column(nullable = false)
    private Instant createdAt;

    @Column
    private Instant publishedAt;
}
```

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final EntityManager entityManager;

    @Transactional
    public Order createOrder(CreateOrderRequest request) {
        Order order = new Order(request.customerEmail(), "PENDING");
        order = orderRepository.save(order);

        // Outbox event in same transaction
        OutboxEvent event = new OutboxEvent(
            "Order",
            order.getId().toString(),
            "ORDER_CREATED",
            toJson(new OrderCreatedEvent(order.getId(), order.getCustomerEmail())),
            Instant.now(),
            null
        );
        entityManager.persist(event);

        return order;
        // Transaction commits → order AND outbox event committed atomically
    }
}
```

```java
@Component
public class OutboxRelay {

    private final EntityManager em;
    private final RabbitTemplate rabbitTemplate;
    private final TransactionTemplate transactionTemplate;

    public OutboxRelay(EntityManager em,
                       RabbitTemplate rabbitTemplate,
                       TransactionTemplate transactionTemplate) {
        this.em = em;
        this.rabbitTemplate = rabbitTemplate;
        this.transactionTemplate = transactionTemplate;
    }

    @Scheduled(fixedDelay = 100)  // Poll every 100ms
    public void relayEvents() {
        transactionTemplate.executeWithoutResult(status -> {
            // Runs in its own transaction — @Scheduled creates a new thread,
            // and TransactionTemplate ensures proper transaction boundary
            List<OutboxEvent> events = em.createQuery("""
                SELECT e FROM OutboxEvent e
                WHERE e.publishedAt IS NULL
                ORDER BY e.createdAt ASC
                LIMIT 100
                """, OutboxEvent.class)
                .setLockMode(LockModeType.PESSIMISTIC_WRITE)
                .getResultList();

            for (OutboxEvent event : events) {
                try {
                    rabbitTemplate.convertAndSend(
                        "orders.exchange",
                        "order." + event.getEventType().toLowerCase(),
                        event.getPayload()
                    );
                    event.setPublishedAt(Instant.now());
                    em.merge(event);
                } catch (Exception ex) {
                    // Mark transaction rollback — event will be retried on next poll
                    // Do NOT setPublishedAt on failure — event stays unpublished
                    log.error("Failed to publish outbox event {}: {}",
                        event.getId(), ex.getMessage());
                }
            }
        });
    }
}
```

## Webhook Callbacks

```java
@Service
public class WebhookService {

    private final Map<String, WebhookSubscription> subscriptions = new ConcurrentHashMap<>();

    public void notifyOrderStatusChanged(UUID orderId, String newStatus) {
        List<WebhookSubscription> subs = subscriptions.get(orderId.toString());

        for (WebhookSubscription sub : subs) {
            try {
                WebhookPayload payload = new WebhookPayload(orderId, newStatus, Instant.now());
                HttpHeaders headers = new HttpHeaders();
                headers.setContentType(MediaType.APPLICATION_JSON);
                headers.set("X-Webhook-Signature", sign(payload));

                restTemplate.postForEntity(sub.callbackUrl(),
                    new HttpEntity<>(payload, headers),
                    Void.class);
            } catch (Exception ex) {
                log.error("Webhook delivery failed for {}: {}", sub.callbackUrl(), ex.getMessage());
                // Schedule retry with exponential backoff
            }
        }
    }
}
```

## CompletableFuture for Parallel Calls

```java
@Service
public class OrderService {

    public OrderDetailsDto getOrderDetails(UUID orderId) {
        // Fetch order, customer, and items in parallel
        CompletableFuture<Order> orderFuture = CompletableFuture
            .supplyAsync(() -> orderRepository.findById(orderId).orElseThrow());

        CompletableFuture<Customer> customerFuture = CompletableFuture
            .supplyAsync(() -> customerRepository.findById(customerId).orElseThrow());

        CompletableFuture<List<OrderItem>> itemsFuture = CompletableFuture
            .supplyAsync(() -> orderItemRepository.findByOrderId(orderId));

        // Wait for all to complete
        CompletableFuture.allOf(orderFuture, customerFuture, itemsFuture).join();

        return new OrderDetailsDto(
            orderFuture.get(),
            customerFuture.get(),
            itemsFuture.get()
        );
    }
}
```

## Key Insight

> **Use async for operations that outlast the HTTP request (email, webhooks, long-running computation).** For critical business operations like payments, use the outbox pattern — it guarantees the event is sent exactly once with the transaction, without needing a distributed transaction.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Fire-and-forget without retry | Message lost on failure | Outbox pattern or dead letter queue |
| Async email in request thread | Slow response, exceptions lost | @Async in separate thread pool |
| No timeout on async calls | Indefinite waiting | Always add @Timeout |
| Publishing to broker inside transaction | Two-phase commit required | Outbox pattern |
| Forgetting dead letter queue | Failed messages disappear | DLQ for all queues |
| No idempotency on event handlers | Duplicate processing | Idempotent handlers with deduplication |

## Docs

- [Spring @Async](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Spring Events](https://docs.spring.io/spring-framework/reference/core/container/using.html#context-functionality-events)
- [Java Guides: Outbox Pattern](https://github.com/mengty/mengt.github.io/blob/main/java-guides/messaging/outbox-pattern.md)
- [Java Guides: Transactional Messaging](https://github.com/mengty/mengt.github.io/blob/main/java-guides/messaging/transactional-messaging.md)
