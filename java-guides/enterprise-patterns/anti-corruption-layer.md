# Anti-Corruption Layer

## What It Does

A translation layer that sits between two systems, converting one system's model and protocols into another. Prevents "upstream"/external system concepts from leaking into your codebase.

## Why It Matters

When integrating with legacy systems or external APIs, their model rarely matches your domain model. Without an ACL:

```mermaid
flowchart LR
    YS[YourService] -->|uses| LE[LegacyCustomer]
    LE -->|has| LF[cust_id<br/>customer_nm<br/>CUST_ADDR_TBL]
    LF -.->|pollutes| YS

    Note: Without ACL, your domain is constrained by the legacy model.
```

With an ACL, your code speaks your language:

```mermaid
flowchart LR
    YS[YourService<br/>Customer, Address, Order] --> ACL[ACL Translator]
    ACL --> LS[LegacySystem<br/>cust_id, customer_nm<br/>CUST_ADDR_TBL]

    style YS fill:#e8f5e9
    style ACL fill:#fff9c4
    style LS fill:#ffcdd2

    Note over YS,LS: Legacy concerns don't leak into your domain.
```

## Implementation Pattern

### Context Map

```mermaid
flowchart TB
    subgraph YourSystem["Your System"]
        subgraph Domain["Your Domain Model"]
            D1[Customer]
            D2[Order]
            D3[Product]
        end

        subgraph ACL["ACL (Translator)"]
            A1[CustomerMapper]
            A2[OrderMapper]
            A3[AddressMapper]
            A4[ProtocolAdapter]
        end

        Domain <--> ACL
    end

    subgraph External["External/Legacy System"]
        L1[LegacyCustomer<br/>cust_id, ...]
        L2[LegacyOrder<br/>order_hdr, ...]
        L3[ProductCatalog<br/>PROD_XREF, ...]
    end

    ACL --> External

    style YourSystem fill:#e8f5e9
    style Domain fill:#c8e6c9
    style ACL fill:#fff9c4
    style External fill:#ffcdd2
```

### Mapper Implementations

```java
@Component
public class CustomerMapper {
    public Customer toDomain(LegacyCustomer legacy) {
        if (legacy == null) return null;

        return Customer.builder()
            .id(CustomerId.of(legacy.getCustId()))
            .name(legacy.getCustomerNm())
            .email(Email.of(legacy.getEmailAddr()))
            .addresses(toDomainAddresses(legacy.getCustAddrTbl()))
            .createdAt(legacy.getCustCrDt())
            .tier(mapTier(legacy.getCustTierCd()))
            .build();
    }

    public Customer toDomainWithFallback(ExternalCustomerResponse response) {
        // Handle "not found" from external system
        if (response == null || response.getCustomerId() == null) {
            return Customer.anonymous();
        }
        return toDomain(response.getCustomer());
    }

    private List<Address> toDomainAddresses(List<LegacyAddress> legacyAddresses) {
        if (legacyAddresses == null || legacyAddresses.isEmpty()) {
            return List.of();
        }
        return legacyAddresses.stream()
            .map(this::toDomainAddress)
            .toList();
    }

    private CustomerTier mapTier(String legacyTierCode) {
        return switch (legacyTierCode) {
            case "1", "GOLD" -> CustomerTier.PREMIUM;
            case "2", "SILVER" -> CustomerTier.GOLD;
            default -> CustomerTier.STANDARD;
        };
    }
}
```

## Protocol Translation

### Legacy SOAP to Modern REST

```java
@Component
public class LegacySoapClient {
    private final WebServiceTemplate webServiceTemplate;

    public LegacyCustomerResponse findCustomerById(Long custId) {
        FindCustomerRequest request = new FindCustomerRequest();
        request.setCustomerId(custId);

        // SOAP request to legacy system
        Jaxb2Marshalling marshaller = new Jaxb2Marshalling();
        marshaller.setContextPath("com.legacy.customer");

        webServiceTemplate.setMarshaller(marshaller);
        webServiceTemplate.setUnmarshaller(marshaller);

        return (LegacyCustomerResponse) webServiceTemplate.marshalSendAndReceive(
            "http://legacy-erp:8080/ws/customer",
            request
        );
    }
}

@Service
public class CustomerAclAdapter {
    private final LegacySoapClient soapClient;
    private final CustomerMapper mapper;

    public Optional<Customer> findCustomerById(CustomerId id) {
        LegacyCustomerResponse response = soapClient.findCustomerById(id.value());

        if (response == null || response.getCustomer() == null) {
            return Optional.empty();
        }

        return Optional.of(mapper.toDomain(response.getCustomer()));
    }
}
```

### External API V1 to Internal V2 Translation

```java
@Component
public class OrderAclMapper {
    public Order toDomain(ExternalV1Order v1Order) {
        return Order.builder()
            .id(OrderId.of(v1Order.getOrderId()))
            .status(mapStatus(v1Order.getStatus()))
            .items(mapOrderLines(v1Order.getLineItems()))
            .shippingAddress(toDomainAddress(v1Order.getShipTo()))
            .totalAmount(Money.of(v1Order.getTotal(), v1Order.getCurrency()))
            .notes(v1Order.getSpecialInstructions())
            .build();
    }

    private OrderStatus mapStatus(String v1Status) {
        return switch (v1Status.toUpperCase()) {
            case "OP" -> OrderStatus.OPEN;
            case "PD" -> OrderStatus.PAID;
            case "SH" -> OrderStatus.SHIPPED;
            case "DL" -> OrderStatus.DELIVERED;
            case "CA" -> OrderStatus.CANCELLED;
            default -> OrderStatus.UNKNOWN;
        };
    }

    private List<OrderLine> mapOrderLines(List<V1OrderLine> v1Lines) {
        return v1Lines.stream()
            .map(line -> new OrderLine(
                ProductId.of(line.getProductId()),
                Money.of(line.getUnitPrice()),
                line.getQuantity()
            ))
            .toList();
    }
}
```

## Bidirectional ACL

```java
@Service
public class CustomerAclPort {
    private final CustomerRepository repository;
    private final CustomerMapper mapper;

    // Inbound: External → Internal
    public Customer findById(CustomerId id) {
        return repository.findById(id)
            .orElseThrow(() -> new CustomerNotFoundException(id));
    }

    // Outbound: Internal → External (for sending orders back to legacy)
    public ExternalV1Order toLegacyFormat(Order order) {
        return ExternalV1Order.builder()
            .orderId(order.getId().value())
            .customerId(order.getCustomerId().value())
            .lineItems(order.getLines().stream()
                .map(this::toV1Line)
                .toList())
            .shipTo(toV1Address(order.getShippingAddress()))
            .total(order.getTotalAmount().amount().doubleValue())
            .build();
    }
}
```

## Error Translation

```java
@Service
public class LegacyErrorTranslator {
    public RuntimeException translate(LegacySystemException ex) {
        return switch (ex.getErrorCode()) {
            case "CUST_NOT_FOUND" -> new CustomerNotFoundException(ex.getCustomerId());
            case "CREDIT_EXCEEDED" -> new CreditLimitExceededException(ex.getLimit());
            case "INVALID_ADDRESS" -> new InvalidAddressException(ex.getAddressId());
            case "ORDER_TOO_OLD" -> new OrderModificationException(
                "Cannot modify order older than 30 days");
            default -> new ExternalSystemException(
                "Legacy system error: " + ex.getErrorCode(), ex);
        };
    }
}

@Aspect
@Component
public classAclExceptionHandlingAspect {
    @Around("execution(* com.yourdomain.acl..*.*(..))")
    public Object handleLegacyException(ProceedingJoinPoint joinPoint) throws Throwable {
        try {
            return joinPoint.proceed();
        } catch (LegacySystemException ex) {
            throw legacyErrorTranslator.translate(ex);
        }
    }
}
```

## Key Insight

> **The ACL is a protective boundary, not a dumping ground for translation logic.** Keep mappers focused and testable. If your ACL classes grow complex, extract sub-contexts. When you catch yourself saying "the legacy system uses X," that's a smell — your code should speak your language, not the legacy system's.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| ACL methods do business logic | Translation layer becomes second domain | ACLs translate, nothing else |
| Domain entity has legacy adapter comments | Leakage of external concerns | Domain stays clean |
| ACL called everywhere in codebase | Couples code to external system shape | ACL behind port, inject it |
| Translation error handling is an afterthought | Unhandled legacy errors propagate | Map all legacy error codes |
| Using external types in domain methods | External types leak into domain | Map to domain types at ACL boundary |
