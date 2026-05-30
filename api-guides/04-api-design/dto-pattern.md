# DTO Pattern in Spring Boot APIs

## What It Does

A DTO (Data Transfer Object) carries data between processes. In Spring Boot APIs, DTOs separate the API contract from your internal entity model, allowing both to evolve independently.

## Entity vs DTO

```mermaid
graph TD
    subgraph "Internal (Private)"
        A["Order Entity<br/>- id: Long<br/>- version: Integer<br/>- customerId: Long<br/>- internalNotes: String<br/>- createdAt: LocalDateTime<br/>- updatedAt: LocalDateTime"]
    end

    subgraph "API Contract (Public)"
        B["OrderResponse DTO<br/>- id: UUID<br/>- customerEmail: String<br/>- status: String<br/>- totalAmount: BigDecimal<br/>- items: List<ItemDto>"]
    end

    subgraph "API Contract (Input)"
        C["CreateOrderRequest DTO<br/>- customerEmail: String<br/>- items: List<CreateItemDto>"]
    end
```

## Request DTO

```java
public record CreateOrderRequest(
    @NotBlank(message = "Customer email is required")
    @Email
    String customerEmail,

    @NotEmpty(message = "At least one item is required")
    List<CreateOrderItemRequest> items,

    @Nullable
    String specialInstructions  // Optional field
) {}

public record CreateOrderItemRequest(
    @NotNull
    Long productId,

    @NotNull
    @Min(1)
    @Max(1000)
    Integer quantity
) {}
```

## Response DTO

```java
public record OrderResponse(
    UUID id,
    String customerEmail,
    String status,
    BigDecimal totalAmount,
    List<OrderItemResponse> items,
    Instant createdAt,

    // HATEOAS link
    @JsonProperty("_links")
    Map<String, Link> links
) {}

public record OrderItemResponse(
    Long productId,
    String productName,
    Integer quantity,
    BigDecimal unitPrice,
    BigDecimal lineTotal
) {}

// Paginated response wrapper
public record PagedResponse<T>(
    List<T> content,
    int page,
    int size,
    long totalElements,
    int totalPages,
    boolean hasNext,
    boolean hasPrevious
) {
    public static <T> PagedResponse<T> of(Page<T> page) {
        return new PagedResponse<>(
            page.getContent(),
            page.getNumber(),
            page.getSize(),
            page.getTotalElements(),
            page.getTotalPages(),
            page.hasNext(),
            page.hasPrevious()
        );
    }
}
```

## DTO Mapping with MapStruct

```xml
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct-processor</artifactId>
    <scope>provided</scope>
</dependency>
```

```java
@Mapper(componentModel = "spring", unmappedTargetPolicy = ReportingPolicy.IGNORE)
public interface OrderMapper {

    // Entity → Response (includes nested mapping)
    OrderResponse toResponse(Order order);

    // Request → Entity (manual construction needed for complex logic)
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "status", constant = "PENDING")
    @Mapping(target = "createdAt", expression = "java(java.time.Instant.now())")
    Order toEntity(CreateOrderRequest request);

    // Entity → ItemResponse
    OrderItemResponse toItemResponse(OrderItem item);

    // Update mapping (PATCH — only non-null fields)
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "customerEmail", ignore = true)  // Not updatable via PATCH
    void updateFromRequest(UpdateOrderRequest request, @MappingTarget Order order);
}
```

## Manual Mapping (without MapStruct)

```java
@Service
public class OrderMapper {

    public OrderResponse toResponse(Order order) {
        List<OrderItemResponse> items = order.getItems().stream()
            .map(this::toItemResponse)
            .toList();

        Map<String, Link> links = Map.of(
            "self", Link.of("/api/orders/" + order.getId()),
            "cancel", Link.of("/api/orders/" + order.getId() + "/cancellation")
        );

        return new OrderResponse(
            order.getId(),
            order.getCustomerEmail(),
            order.getStatus(),
            order.getTotalAmount(),
            items,
            order.getCreatedAt(),
            links
        );
    }

    public OrderItemResponse toItemResponse(OrderItem item) {
        return new OrderItemResponse(
            item.getProductId(),
            item.getProductName(),
            item.getQuantity(),
            item.getUnitPrice(),
            item.getUnitPrice().multiply(BigDecimal.valueOf(item.getQuantity()))
        );
    }
}
```

## Key Insight

> **Entities are for persistence. DTOs are for contracts.** Never return a JPA entity from a controller. A client does not need your `version` column or `internalNotes`. Every field you expose is a commitment.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Exposing JPA entity in API | DB changes break clients, over-fetching | Use DTO |
| Using same DTO for create + update | Cannot make fields optional for PATCH | Separate CreateRequest from UpdateRequest |
| Returning entities from service | Couples service to persistence | Service returns DTO, calls repository internally |
| @Transactional in controller | Should be in service | Keep transaction boundary in service |
| Ignoring null handling in mapper | Partial updates lose existing values | Handle nulls explicitly in PATCH |

## Docs

- [MapStruct Reference](https://mapstruct.org/documentation/stable/reference/html/)
- [Spring MVC - Request Body](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/annotation-requestbody.html)
- [Java Guides: API Design Principles](https://github.com/mengty/mengt.github.io/blob/main/java-guides/architecture/api-design-principles.md)
