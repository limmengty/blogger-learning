# Senior Developer Summary: Java/Spring Boot Enterprise Patterns

> Quick reference for experienced developers implementing enterprise e-commerce patterns in Java/Spring Boot.

---

## 1. Five Core Patterns

| Pattern | What It Does | Java/Spring Implementation |
|--------|-------------|---------------------------|
| **State Machine** | Enforces valid state transitions with lifecycle hooks | `FiniteStateMachine<S,D>` + enum with transition map |
| **Strategy** | Swappable backends (storage, auth, shipping) | Interface + `@Component` with `@Qualifier` selection |
| **Observer** | Decoupled event handling after DB commit | `ApplicationEventPublisher` + `@TransactionalEventListener(AFTER_COMMIT)` |
| **Builder** | Fluent composition for complex objects like email handlers | Chainable builder class with functional callbacks |
| **Job Queue + JobBuffer** | Async processing with deduplication | `@Async` + `@Scheduled` + RabbitMQ; JobBuffer prevents duplicate jobs |

---

## 2. State Machine — Order Flow Example

```java
// Define valid transitions in the enum itself
public enum OrderState {
    CREATED(Set.of(ADDING_ITEMS, DRAFT)),
    ADDING_ITEMS(Set.of(ARRANGING_PAYMENT, CANCELLED)),
    ARRANGING_PAYMENT(Set.of(PAYMENT_AUTHORIZED, PAYMENT_SETTLED, CANCELLED)),
    PAYMENT_SETTLED(Set.of(SHIPPED, CANCELLED, MODIFYING)),
    // ...
    ;

    private final Set<OrderState> allowedTransitions;

    OrderState(Set<OrderState> allowed) {
        this.allowedTransitions = allowed;
    }

    public boolean canTransitionTo(OrderState target) {
        return allowedTransitions.contains(target);
    }
}

// FSM with validation and side effects
public class FiniteStateMachine<S extends Enum<S>, D> {
    private S currentState;
    private final StateMachineConfig<S, D> config;

    public TransitionResult<S, D> transitionTo(S targetState, D data) {
        if (!canTransitionTo(targetState)) {
            throw new IllegalStateException("Cannot transition from " + currentState + " to " + targetState);
        }

        // Validate before transition
        if (config.getOnTransitionStart() != null) {
            Boolean canTransition = config.getOnTransitionStart().apply(currentState, targetState, data);
            if (Boolean.FALSE.equals(canTransition)) {
                return TransitionResult.noOp();
            }
        }

        S from = currentState;
        currentState = targetState;

        // Side effects after transition
        return new TransitionResult<>(from, targetState, () -> {
            if (config.getOnTransitionEnd() != null) {
                config.getOnTransitionEnd().accept(from, targetState, data);
            }
        });
    }

    public boolean canTransitionTo(S state) {
        return config.getTransitions().getOrDefault(currentState, Set.of()).contains(state);
    }
}

// Usage in service
@Service
public class OrderService {
    @Transactional
    public void transition(Order order, OrderState targetState) {
        var result = orderStateMachine.transitionTo(order, targetState, context);
        order.setState(result.to());
        result.finalize().run(); // Executes onTransitionEnd side effects
    }
}
```

**Key insight**: Validation happens at boundary (before transition). Side effects run after commit. Plugins extend via `mergeTransitions()`.

---

## 3. Observer/Event Bus — Transaction-Aware

```java
// Domain event
public abstract class DomainEvent {
    private final Instant occurredAt = Instant.now();
    private final String eventId = UUID.randomUUID().toString();
}

public record OrderPaymentSettledEvent(UUID orderId, Money amount) extends DomainEvent {}

// Publisher — publishes after transaction commits
@Service
public class DomainEventPublisher {
    private final ApplicationEventPublisher publisher;
    private final TransactionTemplate transactionTemplate;

    public void publish(DomainEvent event) {
        transactionTemplate.executeWithoutResult(status -> {
            publisher.publishEvent(event);
        });
    }
}

// Listener — executes AFTER_COMMIT only
@Service
public class OrderEventListener {
    @Async("eventExecutor")
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void onPaymentSettled(OrderPaymentSettledEvent event) {
        // Only runs after DB transaction commits
        emailService.sendConfirmation(event.orderId());
        inventoryService.allocateStock(event.orderId());
    }
}
```

**Key insight**: `@TransactionalEventListener(AFTER_COMMIT)` prevents dirty reads. Use `@Order` for handler sequencing.

---

## 4. Strategy Pattern — Swappable Backends

```java
// Strategy interface
public interface AssetStorageStrategy {
    String writeFileFromBuffer(String fileName, byte[] data);
    byte[] readFileToBuffer(String identifier);
    void deleteFile(String identifier);
    default URL toAbsoluteUrl(String identifier) { return null; }
    default void init() {}
    default void destroy() {}
}

// Two implementations
@Component @Primary
public class LocalAssetStorageStrategy implements AssetStorageStrategy {
    @Value("${app.asset.local.path}") Path basePath;
    // ...
}

@Component
public class S3AssetStorageStrategy implements AssetStorageStrategy {
    private final AmazonS3 s3Client;
    // ...
}

// Usage — Spring injects the @Primary by default
@Service
public class AssetService {
    private final AssetStorageStrategy storage;
    // storage.writeFileFromBuffer(...) works with the configured impl
}
```

**Key insight**: Add new backend by creating new `@Component`. No code changes to `AssetService`.

---

## 5. Job Queue + JobBuffer (Deduplication)

```java
// Problem: 100 order cancellations → 100 identical emails
// Solution: JobBuffer absorbs duplicates in 500ms window, then flushes one

@Service
public class JobBufferService {
    private final Map<String, BufferedJob> buffers = new ConcurrentHashMap<>();
    private final Duration bufferWindow = Duration.ofMillis(500);

    public Optional<Job> tryBuffer(Job job) {
        String key = computeBufferKey(job);
        BufferedJob existing = buffers.get(key);

        if (existing != null) {
            existing.merge(job); // Absorb into existing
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
                return true;
            }
            return false;
        });
    }
}
```

**Key insight**: Same key (e.g., `email:customer123:welcome`) absorbs duplicates. 100 cancellations → 1 email.

---

## 6. Outbox Pattern — Transactional Messaging

```java
// Core problem: Entity saved, then event published → if publish fails, system inconsistent
// Solution: Store event in same transaction as entity, then publish later

@Entity
@Table(name = "outbox_events")
public class OutboxEvent {
    @Id @GeneratedValue UUID id;
    String eventType;
    String payload; // JSON
    Instant createdAt;
    @Enumerated(EnumType.STRING) OutboxStatus status = OutboxStatus.PENDING;
    Instant processedAt;
}

@Entity
public class Order {
    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    List<OutboxEvent> outboxEvents = new ArrayList<>();

    public void cancel() {
        this.status = OrderState.CANCELLED;
        // Add event atomically with entity change
        outboxEvents.add(OutboxEvent.create("OrderCancelledEvent", this));
    }
}

// Processor reads and publishes
@Component
@Slf4j
public class OutboxProcessor {
    @Scheduled(fixedDelay = 100)
    @Transactional
    public void processOutbox() {
        List<OutboxEvent> events = em.createQuery(
            "SELECT e FROM OutboxEvent e WHERE e.status = 'PENDING' ORDER BY e.createdAt",
            OutboxEvent.class).setMaxResults(100).getResultList();

        for (OutboxEvent event : events) {
            try {
                event.setStatus(OutboxStatus.PROCESSING);
                em.save(event);

                rabbitTemplate.convertAndSend(getExchange(event), getRoutingKey(event), parsePayload(event));

                event.setStatus(OutboxStatus.COMPLETED);
                event.setProcessedAt(Instant.now());
            } catch (Exception e) {
                event.setStatus(OutboxStatus.FAILED);
            }
        }
    }
}
```

**Key insight**: Event and entity saved in same transaction. If app crashes after persist but before publish, scheduler publishes it.

---

## 7. JPA Query Optimization

```java
// N+1 problem: 100 orders → 1 query + 100 customer queries
// Solution: JOIN FETCH

@Query("""
    SELECT o FROM Order o
    JOIN FETCH o.customer
    LEFT JOIN FETCH o.lines
    WHERE o.id = :id
    """)
Optional<Order> findByIdWithRelations(@Param("id") UUID id);

// Batch fetching for collections
@Entity
public class Order {
    @OneToMany(mappedBy = "order")
    @BatchSize(size = 20) // Loads 20 collections at once when accessed
    List<OrderLine> lines;
}

// Dynamic queries with Specifications
@Service
public class OrderQueryService {
    public Page<Order> search(OrderSearchRequest req, Pageable pageable) {
        Specification<Order> spec = Specification
            .where(hasCustomerId(req.customerId()))
            .and(hasStatus(req.status()))
            .and(nameContains(req.name()));

        return orderRepository.findAll(spec, pageable);
    }
}

public class OrderSpecifications {
    public static Specification<Order> hasStatus(OrderStatus status) {
        return (root, query, cb) ->
            status != null ? cb.equal(root.get("status"), status) : null;
    }

    public static Specification<Order> nameContains(String name) {
        return (root, query, cb) ->
            StringUtils.hasText(name)
                ? cb.like(cb.lower(root.get("customer").get("name")), "%" + name.toLowerCase() + "%")
                : null;
    }
}
```

---

## 8. Key Annotations Reference

| Annotation | Purpose |
|-----------|---------|
| `@Transactional(readOnly = true)` | Class-level default; override for writes |
| `@TransactionalEventListener(AFTER_COMMIT)` | Only fire handler after tx commits |
| `@Async("namedExecutor")` | Run in thread pool, not caller thread |
| `@Cacheable(key = "#id")` | Redis cache result |
| `@CacheEvict(key = "#id")` | Remove from cache after mutate |
| `@ConfigurationProperties(prefix = "app")` | Type-safe config binding |
| `@PreAuthorize("hasRole('ADMIN')")` | Method-level security |
| `@Validated` | Enable method param validation |

---

## 9. Transaction Best Practices

```java
// Class-level read-only default
@Service
@Transactional(readOnly = true)
public class OrderService {

    // Override for write
    @Transactional
    public Order createOrder(CreateOrderRequest req) {
        Order order = Order.create(req.customerId(), req.items());
        return orderRepository.save(order);
    }

    // REQUIRES_NEW for independent transaction
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void sendNotification(UUID orderId) {
        // Commits independently of caller tx
        notificationService.send(orderId);
    }

    // Pitfall: private method — proxy can't intercept
    private void helper() { } // DON'T

    // Pitfall: self-invocation — bypasses proxy
    public void methodA() { this.methodB(); } // methodB() has no tx
}
```

---

## 10. Request Context Pattern

```java
// ThreadLocal for request-scoped data
public class StoreContext {
    private static final ThreadLocal<StoreContext> CONTEXT = new ThreadLocal<>();

    String language;
    UUID channelId;
    String userId;
    String correlationId;

    public static void set(StoreContext ctx) { CONTEXT.set(ctx); }
    public static StoreContext get() { return CONTEXT.get(); }
    public static void clear() { CONTEXT.remove(); }
}

// Filter populates on every request
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class StoreContextFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain) {
        StoreContext ctx = StoreContext.builder()
            .language(req.getHeader("Accept-Language"))
            .channelId(parseChannelId(req))
            .correlationId(req.getHeader("X-Correlation-ID"))
            .build();
        StoreContext.set(ctx);
        try {
            chain.doFilter(req, res);
        } finally {
            StoreContext.clear();
        }
    }
}
```

---

## Quick Decision Guide

| Scenario | Solution |
|---------|---------|
| Order state transitions | State Machine (`FiniteStateMachine<S,D>`) |
| Multiple storage backends | Strategy Pattern (Interface + `@Component`) |
| Entity changed → notify others | `@TransactionalEventListener(AFTER_COMMIT)` |
| Complex email config | Builder Pattern (`EmailEventHandler`) |
| Prevent duplicate emails | JobBuffer (500ms deduplication window) |
| Event + entity must succeed together | Outbox Pattern (same transaction) |
| Dynamic search/filter | JPA `Specification` |
| Slow query + repeatable result | `@Cacheable` with Redis |

---

*Based on: architecture patterns, design patterns, Spring Boot best practices across java-guides*
