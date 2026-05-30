# Layered Architecture Evolution

## What It Does

Traces the evolution of application architecture from simple layered designs (MVC) to cleaner forms (Domain-Driven Design with Hexagonal Architecture).

## Why It Matters

Architecture improves over time as complexity grows:

```mermaid
flowchart TB
    subgraph MVC["1. Classic MVC X"]
        C1[Controller]
        S1[Service]
        R1[Repository]
        DB1[(Database)]
        C1 --> S1 --> R1 --> DB1
    end

    subgraph HEAVY["2. Service Layer Heavy X"]
        C2[Controller]
        S2[Service ← Smart]
        DO[Domain Objects ← Anemic]
        R2[Repository]
        C2 --> S2
        S2 --> DO
        S2 --> R2
    end

    subgraph TXSCRIPT["3. Transaction Scripts X"]
        C3[Controller]
        TS[TransactionScript]
        R3[Repository]
        C3 --> TS --> R3
    end

    subgraph RICH["4. Rich Domain Model Check"]
        C4[Controller]
        AS[Application Service]
        D[Domain]
        R4[Repository]
        AS --> D
        C4 --> AS
        D --> R4
    end

    subgraph HEXAGONAL["5. Hexagonal Check"]
        DA[Driving Adapters]
        IP[Input Ports]
        DOM[Domain<br/>(Pure)]
        OP[Output Ports]
        DR[Driven Adapters]
        DA --> IP --> DOM --> OP <--> DR
    end

    MVC --> HEAVY --> TXSCRIPT --> RICH --> HEXAGONAL

    style MVC fill:#ffcdd2
    style HEAVY fill:#ffcdd2
    style TXSCRIPT fill:#ffcdd2
    style RICH fill:#c8e6c9
    style HEXAGONAL fill:#c8e6c9
```

## Classic MVC to Service Layer

```java
// BEFORE: Fat Service (Classic Anti-pattern)
@Service
public class OrderService {
    @Autowired private OrderRepository orderRepo;
    @Autowired private ProductRepository productRepo;
    @Autowired private EmailService emailService;

    public Order createOrder(UUID customerId, List<OrderItemRequest> items) {
        // Validation logic in service
        if (items.isEmpty()) throw new IllegalArgumentException("Empty order");

        // Business logic in service
        BigDecimal total = BigDecimal.ZERO;
        for (OrderItemRequest item : items) {
            Product p = productRepo.findById(item.getProductId()).get();
            if (p.getStock() < item.getQuantity()) {
                throw new IllegalArgumentException("Out of stock");
            }
            total = total.add(p.getPrice().multiply(BigDecimal.valueOf(item.getQuantity())));
        }

        // Creation logic in service
        Order order = new Order(customerId, total);
        order = orderRepo.save(order);

        // Notification in service
        emailService.sendOrderConfirmation(order.getCustomerEmail(), order.getId());

        return order;
    }
}

// AFTER: Domain logic in Domain
@Service
public class OrderService {
    private final OrderRepository orderRepo;
    private final DomainEventPublisher events;

    public Order createOrder(UUID customerId, List<OrderItemRequest> items) {
        // Thin service delegates to domain
        Order order = Order.create(customerId);
        for (OrderItemRequest item : items) {
            order.addLine(item.productId(), item.quantity());
        }
        Order saved = orderRepo.save(order);
        events.publish(new OrderCreatedEvent(saved));
        return saved;
    }
}

@Entity
public class Order {
    // Domain logic in domain
    public void addLine(UUID productId, int quantity) {
        if (this.status != OrderStatus.DRAFT) {
            throw new IllegalStateException("Can only add to draft order");
        }
        // Business invariants enforced here
    }

    public static Order create(UUID customerId) {
        return new Order(UUID.randomUUID(), customerId, OrderStatus.DRAFT);
    }
}
```

## Domain Model Example

```java
// Domain: Pure Java, no framework annotations
public class Order {
    private final UUID id;
    private final CustomerId customerId;
    private final List<OrderLine> lines;
    private OrderStatus status;
    private Money totalAmount;

    private Order(UUID id, CustomerId customerId, OrderStatus status) {
        this.id = id;
        this.customerId = customerId;
        this.lines = new ArrayList<>();
        this.status = status;
    }

    // Factory method
    public static Order create(CustomerId customerId) {
        return new Order(UUID.randomUUID(), customerId, OrderStatus.DRAFT);
    }

    // Domain logic - invariants with the Order aggregate
    public void addLine(ProductId productId, Money price, int quantity) {
        if (status != OrderStatus.DRAFT) {
            throw new OrderStateException("Can only add items to draft order");
        }
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive");
        }
        this.lines.add(new OrderLine(productId, price, quantity));
        recalculateTotal();
    }

    public void confirm() {
        if (lines.isEmpty()) {
            throw new OrderStateException("Cannot confirm empty order");
        }
        if (status != OrderStatus.DRAFT) {
            throw new OrderStateException("Only draft orders can be confirmed");
        }
        this.status = OrderStatus.CONFIRMED;
    }
}
```

## DTO Mapping

```java
// DTO: Separate from domain (domain shouldn't have annotations)
public record OrderDTO(
    UUID id,
    CustomerDTO customer,
    List<OrderLineDTO> lines,
    OrderStatus status,
    MoneyDTO totalAmount,
    Instant createdAt
) {}

// Mapper handles translation
public class OrderMapper {
    public OrderDTO toDTO(Order order) {
        return new OrderDTO(
            order.getId(),
            customerMapper.toDTO(order.getCustomer()),
            order.getLines().stream()
                .map(this::toLineDTO)
                .toList(),
            order.getStatus(),
            toMoneyDTO(order.getTotalAmount()),
            order.getCreatedAt()
        );
    }

    public Order toDomain(CreateOrderRequest request) {
        return Order.create(customerId(request.customerId()));
    }
}
```

## Infrastructure Ports

```java
// Port: Interface defined by domain, implemented by infrastructure
public interface OrderRepository {
    Optional<Order> findById(OrderId id);
    Optional<Order> findByIdWithLines(OrderId id);
    Order save(Order order);
}

public interface EventPublisher {
    void publish(DomainEvent event);
}

// JPA Adapter implementing port
@Repository
public class JpaOrderRepository implements OrderRepository {
    private final SpringDataOrderRepository jpaRepo;

    @Override
    public Optional<Order> findById(OrderId id) {
        return jpaRepo.findById(id.value())
            .map(entity -> toDomain(entity));
    }

    private Order toDomain(OrderEntity entity) {
        return new Order(entity.getId(), ...);  // No JPA annotations on domain
    }
}
```

## Key Insight

> **Architecture evolves to handle complexity.** Start simple with MVC, evolve when business logic complexity grows. The goal is to push behavior into domain objects and keep infrastructure at the edges. Each evolution reduces coupling and improves testability.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Business logic in services | Reuse, duplication | Move to domain objects |
| Domain entity has JPA annotations | Domain coupled to framework | Separate entity from domain |
| DTOs equal domain objects | Changing one affects all | Map between layers |
| Anemic domain model | No behavior on objects | Add domain logic |
| Services calling services | Tight coupling | Use domain events |
