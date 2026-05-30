# Clean Architecture with Spring Boot

## What It Does

Separates code into concentric layers with strict dependency rules — inner layers know nothing about outer layers. Business logic stays testable and independent of frameworks, databases, and external systems.

## Why It Matters

Without clean architecture, business logic couples to framework concerns:

```
Problem: You write business rules in @Service classes that depend on Spring Data,
         Hibernate, and REST controllers. To test business logic, you need all of it.

        @Service → extends JpaRepository → requires database
        @Service → uses EntityManager → requires database
        @Service → annotated with @Transactional → requires Spring context

        Result: Tests are slow, fragile, require database, can't run in CI without DB
```

Clean architecture fixes this by inverting dependencies and layering:

```mermaid
flowchart TB
    subgraph Presentation["Presentation Layer<br/>(Controllers, DTOs)"]
        P[REST Controller]
    end

    subgraph Application["Application Layer<br/>(Use Cases, Commands)"]
        A[ConfirmOrderUseCase]
    end

    subgraph Domain["Domain Layer<br/>(Entities, Services)"]
        D1[Order Entity]
        D2[Money Value Object]
        D3[OrderDomainService]
    end

    subgraph Infrastructure["Infrastructure Layer<br/>(Repositories, IO, DB)"]
        I1[JPA OrderRepository]
        I2[DomainEventPublisher]
    end

    P --> A
    A --> D1
    D1 --> D2
    D1 --> D3

    I1 -.->|implements| D1
    I2 -.->|implements| D2

    style Presentation fill:#e3f2fd
    style Application fill:#e8f5e9
    style Domain fill:#fff9c4
    style Infrastructure fill:#fce4ec
```

## Layer Dependency Rules

1. **Domain layer depends on nothing** — Pure Java, no annotations, no framework imports
2. **Application layer depends on Domain** — Contains use cases, depends only on domain interfaces
3. **Infrastructure layer implements Domain interfaces** — Adapters for external concerns
4. **Presentation layer depends on Application** — Controllers call use cases

## Domain Layer (Pure Business Logic)

```java
// Domain entity - no framework annotations
public class Order {
    private final OrderId id;
    private final CustomerId customerId;
    private final List<OrderLine> lines;
    private OrderStatus status;
    private Money totalAmount;

    public Order(CustomerId customerId, List<OrderLine> lines) {
        this.id = OrderId.generate();
        this.customerId = customerId;
        this.lines = List.copyOf(lines);
        this.status = OrderStatus.DRAFT;
        this.totalAmount = calculateTotal();
        validateOrder();
    }

    public void confirm() {
        if (status != OrderStatus.DRAFT) {
            throw new OrderStateException("Only draft orders can be confirmed");
        }
        if (totalAmount.isGreaterThan(customerId.availableCredit())) {
            throw new CreditExceededException();
        }
        this.status = OrderStatus.CONFIRMED;
    }

    public void cancel() {
        if (!Set.of(OrderStatus.DRAFT, OrderStatus.CONFIRMED).contains(status)) {
            throw new OrderStateException("Cannot cancel order in status: " + status);
        }
        this.status = OrderStatus.CANCELLED;
    }

    private void validateOrder() {
        if (lines.isEmpty()) {
            throw new InvalidOrderException("Order must have at least one line");
        }
    }

    private Money calculateTotal() {
        return lines.stream()
            .map(OrderLine::subtotal)
            .reduce(Money.ZERO, Money::add);
    }
}

// Value objects
public record Money(BigDecimal amount, Currency currency) {
    public static Money ZERO = new Money(BigDecimal.ZERO, Currency.USD);

    public boolean isGreaterThan(Money other) {
        return amount.compareTo(other.amount) > 0;
    }

    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new IllegalArgumentException("Cannot add different currencies");
        }
        return new Money(this.amount.add(other.amount), this.currency);
    }
}

// Domain service
public class OrderDomainService {
    public Money calculateDiscount(Order order, CustomerTier tier) {
        if (tier == CustomerTier.PREMIUM && order.totalAmount().isGreaterThan(Money.of(1000))) {
            return order.totalAmount().multiply(BigDecimal.valueOf(0.1));
        }
        return Money.ZERO;
    }
}
```

## Application Layer (Use Cases)

```java
// Use case / command handler
public class ConfirmOrderUseCase {
    private final OrderRepository orderRepository;
    private final EventPublisher eventPublisher;

    public ConfirmOrderUseCase(OrderRepository orderRepository,
                               EventPublisher eventPublisher) {
        this.orderRepository = orderRepository;
        this.eventPublisher = eventPublisher;
    }

    public Order confirm(ConfirmOrderCommand command) {
        Order order = orderRepository.findById(command.orderId())
            .orElseThrow(() -> new OrderNotFoundException(command.orderId()));

        order.confirm();

        Order saved = orderRepository.save(order);
        eventPublisher.publish(new OrderConfirmedEvent(saved));

        return saved;
    }
}

// Command
public record ConfirmOrderCommand(OrderId orderId, UserId confirmedBy) {}

// Query
public record GetOrderQuery(OrderId orderId) {}

public record OrderDTO(
    OrderId id,
    CustomerDTO customer,
    List<OrderLineDTO> lines,
    OrderStatus status,
    MoneyDTO totalAmount
) {}
```

## Ports (Interfaces for Infrastructure)

```java
// Inbound port (used by presentation layer)
public interface OrderService {
    OrderDTO confirmOrder(ConfirmOrderCommand command);
    OrderDTO getOrder(GetOrderQuery query);
    List<OrderDTO> getCustomerOrders(GetCustomerOrdersQuery query);
}

// Outbound port (implemented by infrastructure)
public interface OrderRepository {
    Optional<Order> findById(OrderId id);
    Optional<Order> findByIdWithLines(OrderId id);
    Order save(Order order);
    List<Order> findByCustomerId(CustomerId customerId);
}

// Event publisher port
public interface EventPublisher {
    void publish(DomainEvent event);
    void publish(List<DomainEvent> events);
}
```

## Infrastructure Layer (Adapters)

```java
@Repository
public class JpaOrderRepository implements OrderRepository {
    private final SpringDataOrderRepository jpaRepository;

    @Override
    public Optional<Order> findById(OrderId id) {
        return jpaRepository.findById(id.value())
            .map(this::toDomain);
    }

    @Override
    public Optional<Order> findByIdWithLines(OrderId id) {
        return jpaRepository.findByIdWithLines(id.value())
            .map(entity -> toDomain(entity));
    }

    @Override
    public Order save(Order order) {
        OrderEntity entity = toEntity(order);
        OrderEntity saved = jpaRepository.save(entity);
        return toDomain(saved);
    }

    private Order toDomain(OrderEntity entity) {
        return new Order(
            new CustomerId(entity.getCustomerId()),
            entity.getLines().stream()
                .map(this::toDomainLine)
                .toList(),
            entity.getId(),
            OrderStatus.valueOf(entity.getStatus()),
            new Money(entity.getTotalAmount(), Currency.of(entity.getCurrency()))
        );
    }
}

@Component
public class DomainEventPublisher implements EventPublisher {
    private final ApplicationEventPublisher applicationPublisher;

    @Override
    public void publish(DomainEvent event) {
        applicationPublisher.publishEvent(event);
    }
}
```

## Presentation Layer (Controllers)

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    private final OrderService orderService;

    @PostMapping
    public ResponseEntity<OrderDTO> createOrder(@RequestBody @Valid CreateOrderRequest request) {
        ConfirmOrderCommand command = new ConfirmOrderCommand(
            orderService.createOrder(request)
        );
        return ResponseEntity.ok(orderService.confirmOrder(command));
    }

    @GetMapping("/{id}")
    public ResponseEntity<OrderDTO> getOrder(@PathVariable UUID id) {
        return orderService.getOrder(new GetOrderQuery(OrderId.of(id)))
            .map(ResponseEntity::ok)
            .orElseThrow(() -> new OrderNotFoundException(OrderId.of(id)));
    }
}
```

## Unit Testing Domain

```java
class OrderTest {
    @Test
    void confirmOrder_withValidOrder_confirmsSuccessfully() {
        // Arrange
        CustomerId customerId = CustomerId.generate();
        Order order = new Order(customerId, List.of(
            new OrderLine(ProductId.generate(), Money.of(100), 1)
        ));

        // Act
        order.confirm();

        // Assert
        assertEquals(OrderStatus.CONFIRMED, order.getStatus());
    }

    @Test
    void confirmOrder_withInsufficientCredit_throwsCreditExceeded() {
        // Arrange - customer with no credit
        Customer customer = Customer.createWithCredit(Money.ZERO);
        Order order = new Order(customer.getId(), List.of(
            new OrderLine(ProductId.generate(), Money.of(100), 1)
        ));

        // Act & Assert
        assertThrows(CreditExceededException.class, order::confirm);
    }
}
```

## Integration with Dependency Injection

```java
@Configuration
@ComponentScan(basePackages = "com.example")
@Import(DomainServiceConfiguration.class)
public class ApplicationConfiguration {

    // Spring auto-discovers @Repository, @Service, @Controller
    // Spring Data JPA auto-implements JpaRepository interfaces
}

@Configuration
public class DomainServiceConfiguration {
    @Bean
    public OrderDomainService orderDomainService() {
        return new OrderDomainService();
    }
}
```

## Key Insight

> **Clean architecture's power isn't in the layers — it's in the dependency direction.** By having infrastructure depend on domain interfaces (not the reverse), you can test business logic without databases, swap out implementations, and keep frameworks from leaking into your business code.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Entity has JPA annotations | Domain leaks framework concerns | Use @Embedded, separate entity from domain |
| Domain calls repositories | Violates dependency rule | Domain has no IO, pure logic only |
| Use case has @Service | Use case depends on Spring | Use case is plain Java class |
| Test uses@SpringBootTest for unit tests | Slow, fragile tests | Test domain with plain JUnit |
| Business logic in controllers | Hard to test, framework coupling | Controllers call use cases |
| Anemic domain (entities with no behavior) | Business logic scattered | Entities encapsulate invariants |
