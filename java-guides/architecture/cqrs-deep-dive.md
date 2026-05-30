# CQRS (Command Query Responsibility Segregation)

## What It Does

Separates read and write operations into different models, different data stores, and different APIs. Writes go to an aggregate; reads come from a materialized read model updated asynchronously via events.

## When to Use

- Read-heavy workloads where query models differ significantly from write models
- Multiple read views (dashboard, list, detail) with different schemas
- Need to scale reads and writes independently
- Event sourcing with temporal queries (get state at point in time)

## Why It Matters

In a conventional approach, the same model serves both reads and writes. This creates friction:
- Read queries might join 20 tables for a dashboard → ORM hack
- Writes have to load entire aggregate just to change one field
- Read optimization (indexes, denormalization) hurts write performance

CQRS separates these concerns entirely.

## Architecture

```mermaid
flowchart LR
    subgraph Commands["WRITES (Command Side)"]
        C1[Controller] --> C2[CommandHandler]
        C2 --> C3[Aggregate]
        C3 --> C4[EventPublisher]
    end

    subgraph Events["Events"]
        direction LR
        E1[Domain Events] --> E2[Event Bus]
    end

    subgraph Queries["READS (Query Side)"]
        Q1[QueryService] --> Q2[ReadModel]
        Q2 --> Q3[EventHandler]
    end

    C4 -->|publish| E1
    E1 -->|async| E2
    E2 -->|consume| Q3
 Q3 -->|update| Q2

    style Commands fill:#e1f5fe
    style Queries fill:#f3e5f5
    style Events fill:#fff3e0
```

**Commands change state via aggregate and publish events → Projection rebuilds read model from event log**

## Implementation

### Command Side

```java
// Command — immutable, describes intent
public record CreateOrderCommand(
    UUID customerId,
    List<OrderLineRequest> lines
) implements Command {}

// Command handler — executes on aggregate
@Service
@RequiredArgsConstructor
public class CreateOrderCommandHandler
        implements CommandHandler<CreateOrderCommand> {

    private final OrderRepository orderRepository;
    private final EventPublisher eventPublisher;

    @Transactional
    @Override
    public void handle(CreateOrderCommand command) {
        Order order = Order.create(command.customerId(), command.lines());
        orderRepository.save(order);

        // Publish domain event for async read model update
        eventPublisher.publish(new OrderCreatedEvent(order.getId(), order.getCustomerId()));
    }
}
```

### Query Side — Read Model

```java
@Entity
@Table(name = "order_read_model")
public class OrderReadModel {
    @Id
    private UUID id;
    private UUID customerId;
    private String customerEmail;
    private BigDecimal totalPrice;
    private String status;
    private Instant createdAt;

    // Derived data (denormalized for fast reads)
    private int lineCount;
    private List<LineSummary> lines;

    // JPA constructor
    public OrderReadModel() {}

    // Projection constructor from entity
    public static OrderReadModel from(Order order) {
        OrderReadModel rm = new OrderReadModel();
        rm.id = order.getId();
        rm.customerId = order.getCustomerId();
        rm.customerEmail = order.getCustomer().getEmail();
        rm.totalPrice = order.getTotalPrice();
        rm.status = order.getStatus().name();
        rm.createdAt = order.getCreatedAt();
        rm.lineCount = order.getLines().size();
        rm.lines = order.getLines().stream()
            .map(LineSummary::from)
            .toList();
        return rm;
    }
}

public record LineSummary(UUID productId, String productName, int quantity, BigDecimal subtotal) {
    public static LineSummary from(OrderLine line) {
        return new LineSummary(line.getProductId(), line.getProductName(),
            line.getQuantity(), line.getSubtotal());
    }
}
```

### Projection Handler (Event → Read Model)

```java
@Service
@RequiredArgsConstructor
public class OrderProjectionHandler {
    private final OrderReadModelRepository readModelRepository;

    @TransactionalEventListener(phase = AFTER_COMMIT)
    @Async("projectionExecutor")
    public void onOrderCreated(OrderCreatedEvent event) {
        Order order = orderRepository.findById(event.orderId()).orElseThrow();
        OrderReadModel readModel = OrderReadModel.from(order);
        readModelRepository.save(readModel);
    }

    @TransactionalEventListener(phase = AFTER_COMMIT)
    @Async("projectionExecutor")
    public void onOrderLineAdded(OrderLineAddedEvent event) {
        // Fetch full order and rebuild read model (simple approach)
        Order order = orderRepository.findById(event.orderId()).orElseThrow();
        OrderReadModel readModel = OrderReadModel.from(order);
        readModelRepository.save(readModel);
    }

    @TransactionalEventListener(phase = AFTER_COMMIT)
    @Async("projectionExecutor")
    public void onOrderStatusChanged(OrderStatusChangedEvent event) {
        readModelRepository.findById(event.orderId())
            .ifPresent(rm -> {
                rm.setStatus(event.newStatus().name());
                readModelRepository.save(rm);
            });
    }
}
```

### Query Service (Optimized Read Queries)

```java
@Service
@RequiredArgsConstructor
public class OrderQueryService {
    private final OrderReadModelRepository readModelRepository;

    public List<OrderSummaryDTO> findByCustomer(UUID customerId) {
        return readModelRepository.findByCustomerIdOrderByCreatedAtDesc(customerId)
            .stream()
            .map(this::toSummaryDTO)
            .toList();
    }

    public OrderDetailDTO findDetail(UUID orderId) {
        return readModelRepository.findById(orderId)
            .map(this::toDetailDTO)
            .orElseThrow();
    }

    public Page<OrderListDTO> search(OrderSearchRequest request, Pageable pageable) {
        return readModelRepository.findWithCriteria(
            request.status(),
            request.customerId(),
            pageable
        );
    }
}
```

## Read Model Database (Separate)

Many CQRS implementations use a **separate read database** — optimized for queries:

```java
@Configuration
public class DatasourceConfig {
    @Bean
    @Primary
    public DataSource writeDataSource(...) { /* PostgreSQL main */ }

    @Bean
    @Qualifier("read")
    public DataSource readDataSource(...) { /* PostgreSQL read replica */ }
}

@Service
@Qualifier("read")
public class ReadModelRepository extends JpaRepository<OrderReadModel, UUID> {
    // Queries against read replica
    // Separate transaction, separate connection pool
}
```

## Event Sourcing + CQRS (Production Combination)

```java
// Aggregate stores events, replay reconstructs state
public class Order {
    private List<OrderEvent> uncommittedEvents = new ArrayList<>();

    public void addLine(Product product, int quantity) {
        if (state.isImmutable()) throw new OrderDomainException();

        OrderLine line = new OrderLine(this, product, quantity);
        lines.add(line);
        recalculateTotal();

        // Store event (not direct state mutation)
        uncommittedEvents.add(new OrderLineAddedEvent(id, line.getId(), quantity));
    }

    public void apply(OrderLineAddedEvent event) {
        // Replay logic
    }
}

// Projection rebuilds read model from event stream
@Service
public class OrderReadModelProjector {
    public void project(Order order) {
        OrderReadModel rm = readModelRepository.findById(order.getId())
            .orElse(new OrderReadModel());
        rm.setLines(order.getLines().stream().map(LineSummary::from).toList());
        rm.setTotalPrice(order.getTotalPrice());
        // ...
        readModelRepository.save(rm);
    }
}
```

## Key Decisions

| Decision | Tradeoff |
|----------|---------|
| Same DB vs Different DB | Different DB = independent scaling, replication lag to manage |
| Synchronous vs Async projection | Sync = consistent reads, Async = faster writes, eventual consistency |
| Full rebuild vs Incremental | Full rebuild = simpler, slower; Incremental = complex, faster |
| Event replay vs Direct update | Event replay = all views consistent, replay can be slow |

## Eventual Consistency in CQRS

```java
// After a write commits, read model is eventually consistent
// Client reads might return stale data briefly

// Solution 1: Return from write (most recent)
@PostMapping
public ResponseEntity<OrderDTO> createOrder(CreateOrderCommand cmd) {
    OrderDTO result = commandGateway.execute(cmd);
    return ResponseEntity.status(CREATED).body(result); // Based on write model
}

// Solution 2: Wait for projection (slower, consistent)
@PostMapping
public ResponseEntity<OrderDTO> createOrder(CreateOrderCommand cmd) {
    OrderId orderId = commandGateway.execute(cmd);
    // Poll until read model updated
    awaitProjection(orderId);
    return ResponseEntity.ok(queryGateway.findById(orderId));
}

// Solution 3: Read-your-writes (optimistic)
@PostMapping
public ResponseEntity<OrderDTO> createOrder(CreateOrderCommand cmd) {
    OrderDTO result = commandGateway.execute(cmd);
    // Add correlation ID, read model tags events with correlation ID
    queryGateway.findByIdWithCorrelation(result.getId(), result.getCorrelationId());
}
```

## Comparison: CQRS vs Simple Repository

| Aspect | Repository (simple) | CQRS |
|--------|--------------------|------|
| Code complexity | Low | High |
| Read optimization | Limited (JPQL/EntityGraph) | Full flexibility |
| Write simplicity | High | Medium |
| Scaling | Single DB scales to a point | Read/write can scale independently |
| Consistency | Immediate | Eventual (read may lag) |
| Use when | < 1000 reads/sec, simple views | > 1000 reads/sec, complex views |

## Pitfalls

| Pitfall | Problem | Solution |
|---------|---------|---------|
| Synchronous projection lag | Read model stale after write | Use sync projection or accept lag |
| Separate DB replication lag | Read replica behind primary | Async waits, read-replica is acceptable for SLA |
| Projection rebuild bottleneck | Rebuilding all events takes too long | Incremental projection with snapshots |
| Over-engineering for simple CRUD | CQRS adds complexity and indirection | Use simple repository for < 5 entity types |
