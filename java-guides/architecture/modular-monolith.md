# Modularity and Modular Monolith

## What It Does

Conscious module boundaries within an application, independent of deployment topology. A modular monolith is a single deployable unit with strong internal boundaries — giving you the best of monolith (simple operations) while future-proofing for decomposition.

## Why It Matters

The "monolith vs microservices" false dilemma ignores the real question: **what matters is module boundaries.** Whether you deploy as one process or many, poorly defined boundaries destroy maintainability:

```mermaid
flowchart TB
    subgraph WithoutBoundaries["X Without Module Boundaries"]
        BIG["Big Ball of Mud<br/>All logic in one package"]
    end

    subgraph WithBoundaries["Check With Module Boundaries"]
        subgraph MOD1["Order Module"]
            O1[Order Domain]
            O2[Order Service]
            O3[Order Repository]
        end
        subgraph MOD2["Customer Module"]
            C1[Customer Domain]
            C2[Customer Service]
        end
        subgraph MOD3["Inventory Module"]
            I1[Inventory Domain]
            I2[Inventory Service]
        end
        subgraph SHARED["Shared Kernel"]
            SK[Shared Entities<br/>Events Only]
        end
    end

    WithoutBoundaries --> WithBoundaries

    style WithoutBoundaries fill:#ffcdd2
    style WithBoundaries fill:#c8e6c9
```

## Module Definition with Java Modules

```java
// module-info.java for each module
module com.ecommerce.order {
    requires com.ecommerce.sharedkernel;
    requires com.ecommerce.customer.api;  // Explicit dependencies

    exports com.ecommerce.order.domain;
    exports com.ecommerce.order.application;
    exports com.ecommerce.order.port;

    // Internal packages not exported
    internal exports com.ecommerce.order.infrastructure;
}
```

### Maven Module Structure

```
ecommerce/
├── pom.xml (parent)
├── order-module/
│   ├── pom.xml
│   └── src/main/java/com/ecommerce/order/...
├── customer-module/
│   ├── pom.xml
│   └── src/main/java/com/ecommerce/customer/...
├── inventory-module/
│   ├── pom.xml
│   └── src/main/java/com/ecommerce/inventory/...
└── shared-kernel/
    ├── pom.xml
    └── src/main/java/com/ecommerce/sharedkernel/...
```

## Package-by-Feature Structure

```
com.ecommerce.order/
├── domain/                    # Domain entities and logic
│   ├── Order.java
│   ├── OrderLine.java
│   ├── OrderStatus.java
│   └── OrderDomainService.java
├── application/               # Use cases
│   ├── ConfirmOrderCommand.java
│   ├── OrderApplicationService.java
│   └── dto/
├── port/                      # Interfaces for infrastructure
│   ├── OrderRepository.java
│   ├── EventPublisher.java
│   └── CustomerPort.java
├── infrastructure/            # Implementations
│   ├── persistence/
│   │   └── JpaOrderRepository.java
│   └── messaging/
│       └── OrderEventPublisher.java
└── OrderModule.java           # Module configuration
```

## Spring Module Configuration

```java
@Configuration
@ImportAutoConfiguration(
    classes = {
        JdbcTransactionAutoConfiguration.class,
        DataSourceAutoConfiguration.class,
        JpaJpaAutoConfiguration.class
    }
)
@ConditionalOnModule("order")
public class OrderModuleConfiguration {
    @Bean
    public OrderModule orderModule() {
        return new OrderModule();
    }
}

public class OrderModule {
    @Autowired
    private OrderRepository orderRepository;

    @Autowired
    private EventPublisher eventPublisher;

    @Bean
    public OrderApplicationService orderService() {
        return new OrderApplicationService(orderRepository, eventPublisher);
    }
}
```

## Cross-Module Communication

### Via Domain Events (Preferred)

```java
// OrderModule publishes event
public class OrderApplicationService {
    private final EventPublisher eventPublisher;

    public Order confirm(ConfirmOrderCommand command) {
        Order order = order.findById(command.orderId());
        order.confirm();
        Order saved = orderRepository.save(order);

        // Publish event, other modules subscribe
        eventPublisher.publish(new OrderConfirmedEvent(
            saved.getId(),
            saved.getCustomerId(),
            saved.getTotalAmount()
        ));

        return saved;
    }
}

// CustomerModule subscribes
@Component
public class CustomerModuleEventHandler {
    @EventListener
    @Async("moduleEventExecutor")
    public void onOrderConfirmed(OrderConfirmedEvent event) {
        customerService.updateCustomerStats(
            event.customerId(),
            event.orderId()
        );
    }
}
```

### Via Explicit Ports

```java
// OrderModule defines what it needs from Customer
public interface CustomerPortForOrder {
    Customer findById(CustomerId id);
    CreditLimit getCreditLimit(CustomerId id);
    void reserveCredit(CustomerId id, Money amount);
}

// CustomerModule implements explicitly
@Service
@Profile("customer-module")
public class CustomerServiceForOrder implements CustomerPortForOrder {
    @Override
    public Customer findById(CustomerId id) {
        return customerRepository.findById(id)
            .orElseThrow(() -> new CustomerNotFoundException(id));
    }

    @Override
    public CreditLimit getCreditLimit(CustomerId id) {
        Customer customer = findById(id);
        return new CreditLimit(customer.availableCredit());
    }

    @Override
    public void reserveCredit(CustomerId id, Money amount) {
        creditService.reserve(id, amount);
    }
}
```

## Avoiding Dependency Cycles

```
Problem: Circular dependencies
OrderModule → CustomerPort → CustomerModule → needs OrderModule
                           → OrderPort → OrderModule (CYCLE!)
```

```
Solution: Shared Kernel Pattern
                    ┌─────────────────┐
                    │  Shared Kernel   │
                    │  (events, value │
                    │   objects only)  │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         ▼                   ▼                   ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│Order Module  │   │Customer Mod │   │Inventory Mod │
│              │   │              │   │              │
└──────────────┘   └──────────────┘   └──────────────┘

Shared kernel: only contains truly cross-module concerns:
- DomainEvent base class
- Value objects used everywhere (Money, Address)
- Cross-module IDs (OrderId, CustomerId - can be in kernel)
```

```java
// Shared Kernel - only value objects and base classes
package com.ecommerce.sharedkernel;

public abstract class DomainEvent {
    private final Instant occurredAt;
    private final String eventId;

    protected DomainEvent() {
        this.occurredAt = Instant.now();
        this.eventId = UUID.randomUUID().toString();
    }
}

public record Money(BigDecimal amount, Currency currency) {
    public static Money ZERO = new Money(BigDecimal.ZERO, Currency.USD);
}

public record Address(String street, String city, String zip) {}
```

## Module Isolation Testing

```java
@SpringBootTest(classes = OrderModuleTest.Config.class)
@TestInstance(TestInstance.Lifecycle.PER_CLASS)
class OrderModuleTest {
    @Configuration
    @ImportAutoConfiguration(exclusions = {
        CustomerModuleAutoConfiguration.class,
        InventoryModuleAutoConfiguration.class
    })
    static class Config {
        // Only load OrderModule beans, mock others
    }

    @MockBean
    CustomerPortForOrder customerPort;

    @MockBean
    OrderRepository orderRepository;

    @Autowired
    OrderApplicationService orderService;

    @Test
    void confirmOrder_reservesCreditFromCustomer() {
        when(customerPort.getCreditLimit(any()))
            .thenReturn(new CreditLimit(Money.of(1000)));

        orderService.confirm(testOrder());

        verify(customerPort).reserveCredit(any(), any());
    }
}
```

## Key Insight

> **Modular monolith is the right starting point, microservices are the destination for when you need them.** Strong internal boundaries give you team autonomy and keep modules extractable. Until you have traffic requiring separate scaling, the monolith is simpler to operate.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| No module definition | Team stepping on each other | Define modules, enforce boundaries |
| Deep module dependencies | Changes cascade | Module should only depend on kernel + ports |
| Cross-module entity sharing | Leakage of internal state | Share only value objects/events |
| Module knows about infrastructure | Framework coupling | Infrastructure in module, domain pure |
| Feature tunneling through module | One module blocks another | Shared kernel only, clear ports |
