# Hexagonal Architecture (Ports & Adapters)

## What It Does

Separates your core domain logic from the external systems it depends on (databases, APIs, UI). The domain has no dependencies on infrastructure; instead, infrastructure implements interfaces (ports) defined by the domain.

## When to Use

- Domain that needs to be testable without Spring, Hibernate, or any framework
- Multiple delivery mechanisms (REST API, messaging, CLI) sharing the same domain
- Legacy system modernization using the Anti-Corruption Layer
- Teams building multiple applications sharing a common domain

## Why It Matters

Without hexagonal architecture, domain logic becomes   to the web framework (Spring MVC), Persistence (JPA), or messaging (RabbitMQ). Switching any of these requires rewriting business logic.

```mermaid
flowchart LR
    subgraph Traditional["Traditional (Coupled) X"]
        C1["[Controller]"]
        S1["[Service]"]
        R1["[JPA Repository]"]
        DB1["[PostgreSQL]"]
        C1 --> S1 --> R1 --> DB1
    end

    subgraph Hexagonal["Hexagonal (Decoupled) Check"]
        DA["[REST Adapter]"]
        AS["[Service]"]
        PI["[Port Interface]"]
        JA["[JPA Adapter]"]
        DB2["[PostgreSQL]"]
        DA --> AS --> PI <-- JA <-- DB2
    end

    style Traditional fill:#ffcdd2
    style Hexagonal fill:#c8e6c9
```

## Architecture Layers

```mermaid
flowchart TB
    subgraph DRIVING_ADAPTERS["DRIVING ADAPTERS"]
        DA1["REST Controller"]
        DA2["CLI"]
        DA3["Message Handler"]
    end

    subgraph INPUT_PORTS["INPUT PORTS"]
        IP1["OrderService (interface)"]
        IP2["CustomerService (interface)"]
    end

    subgraph DOMAIN["DOMAIN"]
        D1["Order Entity"]
        D2["Money Value Object"]
        D3["OrderDomainService"]
    end

    subgraph OUTPUT_PORTS["OUTPUT PORTS"]
        OP1["OrderRepository (interface)"]
        OP2["ProductRepository (interface)"]
        OP3["EventPublisher (interface)"]
    end

    subgraph DRIVEN_ADAPTERS["DRIVEN ADAPTERS"]
        DR1["JPA OrderRepository"]
        DR2["JPA ProductRepository"]
        DR3["DomainEventPublisher"]
    end

    DRIVING_ADAPTERS --> INPUT_PORTS
    INPUT_PORTS --> DOMAIN
    DOMAIN --> OUTPUT_PORTS
    OUTPUT_PORTS <--> DRIVEN_ADAPTERS

    style DRIVING_ADAPTERS fill:#e3f2fd
    style INPUT_PORTS fill:#bbdefb
    style DOMAIN fill:#fff9c4
    style OUTPUT_PORTS fill:#ffe0b2
    style DRIVEN_ADAPTERS fill:#fce4ec
```

## Domain Layer (Pure Java, No Dependencies)

```java
// Domain has NO annotations, NO Spring imports, NO framework dependencies
// This code can run in a plain main() method

/**
 * Domain entity — no persistence annotation
 */
public class Order {
    private final OrderId id;
    private CustomerId customerId;
    private OrderState state;
    private Money totalPrice;
    private final List<OrderLine> lines;

    private Order(OrderId id, CustomerId customerId) {
        this.id = id;
        this.customerId = customerId;
        this.state = OrderState.DRAFT;
        this.lines = new ArrayList<>();
    }

    public static Order create(CustomerId customerId) {
        return new Order(OrderId.generate(), customerId);
    }

    public void addLine(Product product, int quantity) {
        if (state != OrderState.DRAFT) {
            throw new OrderDomainException("Cannot add line to order in state " + state);
        }
        lines.add(new OrderLine(product.getId(), product.getPrice(), quantity));
        recalculateTotal();
    }

    public void transitionTo(OrderState targetState) {
        if (!state.canTransitionTo(targetState)) {
            throw new OrderDomainException("Invalid transition from " + state + " to " + targetState);
        }
        state = targetState;
    }

    // ... getters, value equality
}

/**
 * Input port — defined by domain, implemented by driving adapter
 */
public interface OrderService {
    OrderDTO createOrder(CreateOrderCommand command);
    OrderDTO addLine(OrderId orderId, AddLineCommand command);
    void cancel(OrderId orderId);
}

/**
 * Output port — defined by domain, implemented by driven adapter
 */
public interface OrderRepository {
    Optional<Order> findById(OrderId id);
    Order save(Order order);
}

public interface ProductRepository {
    Optional<Product> findById(ProductId id);
}
```

## Driving Adapter (Spring MVC Controller)

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    private final OrderService orderService;  // Interface defined by domain

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    public ResponseEntity<OrderDTO> createOrder(
            @RequestBody @Valid CreateOrderRequest request) {
        CreateOrderCommand command = new CreateOrderCommand(
            CustomerId.of(request.customerId()),
            request.lines().stream()
                .map(l -> new AddLineCommand(ProductId.of(l.productId()), l.quantity()))
                .toList()
        );
        OrderDTO order = orderService.createOrder(command);
        return ResponseEntity.status(HttpStatus.CREATED).body(order);
    }
}
```

## Driven Adapter (JPA Implementation)

```java
@Repository
public class JpaOrderRepository implements OrderRepository {
    private final OrderJpaRepository jpaRepository;

    @Override
    public Optional<Order> findById(OrderId id) {
        return jpaRepository.findById(id.value())
            .map(this::toDomain);
    }

    @Override
    public Order save(Order order) {
        OrderEntity entity = toEntity(order);
        OrderEntity saved = jpaRepository.save(entity);
        return toDomain(saved);
    }

    // Mapping methods
    private OrderEntity toEntity(Order order) { /* ... */ }
    private Order toDomain(OrderEntity entity) { /* ... */ }
}

@Repository
public class JpaProductRepository implements ProductRepository {
    private final ProductJpaRepository jpaRepository;

    @Override
    public Optional<Product> findById(ProductId id) {
        return jpaRepository.findById(id.value())
            .map(this::toDomain);
    }
}
```

## Application Service (Orchestration Layer)

```java
/**
 * Application service — orchestrates domain objects and ports
 * Has Spring dependencies but domain has none
 */
@Service
@RequiredArgsConstructor
@Transactional
public class OrderApplicationService implements OrderService {
    private final OrderRepository orderRepository;
    private final ProductRepository productRepository;
    private final DomainEventPublisher eventPublisher;

    @Override
    public OrderDTO createOrder(CreateOrderCommand command) {
        Order order = Order.create(CustomerId.of(command.customerId()));
        order = orderRepository.save(order);

        eventPublisher.publish(new OrderCreatedEvent(order.getId()));

        return toDTO(order);
    }

    @Override
    public OrderDTO addLine(OrderId orderId, AddLineCommand command) {
        Order order = orderRepository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));

        Product product = productRepository.findById(command.productId())
            .orElseThrow(() -> new ProductNotFoundException(command.productId()));

        order.addLine(product, command.quantity());
        order = orderRepository.save(order);

        return toDTO(order);
    }

    private OrderDTO toDTO(Order order) { /* ... */ }
}
```

## Key Insight

> **The domain has zero framework imports.** Only plain Java classes. If your domain imports `jakarta.persistence.`* or `org.springframework.stereotype.*`, it's not hexagonal — it's just layered with extra ceremony.

## Comparison: Hexagonal vs Layered vs Clean Architecture


| Aspect                 | Layered                 | Hexagonal               | Clean Architecture  |
| ---------------------- | ----------------------- | ----------------------- | ------------------- |
| Domain dependencies    | Depends on lower layers | **No dependencies**     | No dependencies     |
| Frameworks in domain   | Yes (JPA annotations)   | **No**                  | No                  |
| Multiple adapters      | Supported               | **Supported**           | Supported           |
| Use case orchestration | Service layer           | **Application service** | Use case interactor |
| Complexity             | Low                     | Medium                  | Higher              |
| Testability            | Partial                 | **Full**                | Full                |


## Testing Without Spring

```java
class OrderServiceTest {
    private InMemoryOrderRepository orderRepository;
    private InMemoryProductRepository productRepository;
    private OrderApplicationService service;

    @BeforeEach
    void setUp() {
        orderRepository = new InMemoryOrderRepository();
        productRepository = new InMemoryProductRepository();
        service = new OrderApplicationService(orderRepository, productRepository,
            event -> {}); // noop publisher
    }

    @Test
    void shouldCreateOrder() {
        // Given: no setup needed beyond empty repo

        // When
        OrderDTO order = service.createOrder(
            new CreateOrderCommand(UUID.randomUUID(), List.of()));

        // Then
        assertThat(order.getId()).isNotNull();
        assertThat(orderRepository.findAll()).hasSize(1);
    }
    // No Spring mocks, no @SpringBootTest, no embedded DB
}
```

## Port Interface Naming Convention


| Port Type       | Naming               | Example                |
| --------------- | -------------------- | ---------------------- |
| Input (driving) | `[Entity]Service`    | `OrderService`         |
| Output (driven) | `[Entity]Repository` | `OrderRepository`      |
| Output (driven) | `[External]Client`   | `PaymentGatewayClient` |
| Output (driven) | `[Capability]Port`   | `EventPublisher`       |


