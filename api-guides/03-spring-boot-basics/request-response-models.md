# Request and Response Models in Spring Boot

## What It Does

Request and response models define the data contract between client and server. Using proper DTOs (Data Transfer Objects) instead of exposing JPA entities keeps your API stable as your database schema evolves.

## Why Separate DTOs from Entities

```mermaid
graph LR
    subgraph "API Contract (Stable)"
        A["CreateOrderRequest (DTO)"]
        B["OrderResponse (DTO)"]
    end

    subgraph "Internal Model (Can Change Freely)"
        C["Order (JPA Entity)"]
        D["OrderItem (JPA Entity)"]
        E["Customer (JPA Entity)"]
    end

    A --> C
    C --> D
    C --> E
    C --> B
```

If you expose `Order` entity directly and later rename a column or split into two tables, your API breaks. With DTOs, the internal model can change independently.

## Request DTOs

```java
// Request DTO using Java record (immutable)
public record CreateOrderRequest(
    @NotBlank(message = "Customer email is required")
    @Email(message = "Must be a valid email address")
    String customerEmail,

    @NotEmpty(message = "At least one item is required")
    List<OrderItemRequest> items
) {}

public record OrderItemRequest(
    @NotNull(message = "Product ID is required")
    Long productId,

    @NotNull(message = "Quantity is required")
    @Min(value = 1, message = "Quantity must be at least 1")
    @Max(value = 999, message = "Quantity cannot exceed 999")
    Integer quantity
) {}
```

## Response DTOs

```java
// Response DTO using record
public record OrderResponse(
    UUID id,
    String customerEmail,
    String status,
    BigDecimal totalAmount,
    List<OrderItemResponse> items,
    Instant createdAt
) {}

public record OrderItemResponse(
    Long productId,
    String productName,
    Integer quantity,
    BigDecimal unitPrice,
    BigDecimal lineTotal
) {}

// For PATCH updates (partial)
public record UpdateOrderStatusRequest(
    @NotBlank(message = "Status is required")
    @Pattern(regexp = "^(PENDING|CONFIRMED|SHIPPED|DELIVERED|CANCELLED)$",
             message = "Invalid status value")
    String status
) {}
```

## Jackson Configuration

### LocalDateTime Serialization

```java
// Configure Jackson to use ISO-8601 for dates
@Configuration
public class JacksonConfig {

    @Bean
    public ObjectMapper objectMapper(Jackson2ObjectMapperBuilder builder) {
        JavaTimeModule javaTimeModule = new JavaTimeModule();
        javaTimeModule.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);

        return builder.modules(javaTimeModule)
            .featuresToDisable(SerializationFeature.FAIL_ON_EMPTY_BEANS)
            .build();
    }
}
```

### Field-Level Jackson Annotations

```java
public record OrderResponse(
    UUID id,

    // Include field in JSON
    @JsonProperty("customer_email")  // Custom JSON key
    String customerEmail,

    // Ignore field entirely
    @JsonIgnore
    String internalNotes,

    // Only include on write, not read
    @JsonIgnore(access = Access.WRITE_ONLY)
    String rawPassword,

    // Provide default if null
    @JsonInclude(Include.NON_NULL)
    String trackingNumber,

    // Rename discriminator for polymorphic types
    @JsonTypeInfo(use = Id.NAME, property = "type")
    OrderType type
) {}
```

## Mapping Between DTOs and Entities

### Manual Mapping (simple cases)

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public OrderResponse createOrder(CreateOrderRequest request) {
        Order order = toEntity(request);
        Order saved = orderRepository.save(order);
        return toResponse(saved);
    }

    private Order toEntity(CreateOrderRequest request) {
        Order order = new Order(request.customerEmail(), "PENDING");
        for (OrderItemRequest itemReq : request.items()) {
            OrderItem item = new OrderItem(itemReq.productId(), itemReq.quantity());
            order.addItem(item);
        }
        return order;
    }

    private OrderResponse toResponse(Order order) {
        List<OrderItemResponse> items = order.getItems().stream()
            .map(item -> new OrderItemResponse(
                item.getProductId(),
                item.getProductName(),
                item.getQuantity(),
                item.getUnitPrice(),
                item.getUnitPrice().multiply(BigDecimal.valueOf(item.getQuantity()))
            ))
            .toList();

        return new OrderResponse(
            order.getId(),
            order.getCustomerEmail(),
            order.getStatus(),
            order.getTotalAmount(),
            items,
            order.getCreatedAt()
        );
    }
}
```

### MapStruct (automatic mapping)

```xml
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
</dependency>
```

```java
@Mapper(componentModel = "spring")
public interface OrderMapper {

    Order toEntity(CreateOrderRequest request);

    OrderResponse toResponse(Order order);

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    Order toEntity(UpdateOrderStatusRequest request);
}
```

## ResponseEntity for Full Control

```java
@GetMapping("/{id}")
public ResponseEntity<OrderResponse> getOrder(@PathVariable UUID id) {
    return orderService.findById(id)
        .map(this::toResponse)
        .map(ResponseEntity::ok)
        .orElseThrow(() -> new OrderNotFoundException(id));
}

@PostMapping
public ResponseEntity<OrderResponse> createOrder(@Valid @RequestBody CreateOrderRequest request) {
    OrderResponse response = orderService.createOrder(request);

    return ResponseEntity
        .created(URI.create("/api/orders/" + response.id()))
        .header("X-Request-Id", UUID.randomUUID().toString())
        .body(response);
}

@DeleteMapping("/{id}")
public ResponseEntity<Void> deleteOrder(@PathVariable UUID id) {
    orderService.delete(id);
    return ResponseEntity.noContent().build();
}
```

## Key Insight

> **Treat your API DTOs as a published contract.** Once a client uses it, changing field names or types breaks their code. Keep entities private, expose only DTOs, and version your API contract when changes are necessary.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Exposing JPA entity directly | DB changes break API, over-fetching | Use DTOs |
| Using entity as request DTO | Validation rules leak to DB annotations | Separate request DTO |
| Date as java.util.Date | Timezone issues, verbose JSON | Use LocalDateTime + JavaTimeModule |
| Returning null body on error | Inconsistent, ambiguous | Return 404/204 with no body |
| @ResponseBody on method + ResponseEntity | Redundant, confusing | Use ResponseEntity directly |
| Missing @Valid on @RequestBody | Input never validated | Add @Valid |

## Docs

- [Spring MVC - @RequestBody](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/annotation-requestbody.html)
- [Jackson Annotations](https://github.com/FasterXML/jackson-annotations)
- [Spring Boot - JSON](https://docs.spring.io/spring-boot/docs/current/reference/html/web.html#web.servlet.spring-mvc.message-converters)
- [MapStruct](https://mapstruct.org/documentation/stable/reference/html/)
