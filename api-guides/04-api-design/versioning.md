# API Versioning Strategies

## What It Does

API versioning allows you to evolve your API while maintaining backward compatibility with existing clients. When a breaking change is unavoidable, versioning lets old and new clients coexist.

## When to Version

```mermaid
graph TD
    A["Breaking Change?"] --> B["Rename field"]
    A --> C["Remove field"]
    A --> D["Change field type"]
    A --> E["Change validation rules"]
    A --> F["Change authentication"]

    B --> G["Version Required"]
    C --> G
    D --> G
    E --> G
    F --> G

    A --> H["Add new optional field"]
    A --> I["Add new endpoint"]
    A --> J["Add new optional parameter"]

    H --> K["No Version Needed"]
    I --> K
    J --> K
```

Only version on breaking changes. Adding fields, endpoints, and optional parameters are backward-compatible and do not require a new version.

## Versioning Strategies

### URL Path Versioning (most common)

```http
GET /api/v1/orders
GET /api/v2/orders
```

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderControllerV1 {
    // Returns: {id, customerEmail, status, totalAmount}
}

@RestController
@RequestMapping("/api/v2/orders")
public class OrderControllerV2 {
    // Returns: {id, customerEmail, status, totalAmount, createdAt, lineItems}
}
```

### Header Versioning

```http
GET /api/orders HTTP/1.1
X-API-Version: 2
```

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    @GetMapping
    public ResponseEntity<?> getOrders(
            @RequestHeader(value = "X-API-Version", defaultValue = "1") int version) {

        if (version >= 2) {
            return ResponseEntity.ok(orderServiceV2.findOrders());
        }
        return ResponseEntity.ok(orderServiceV1.findOrders());
    }
}
```

### Accept Header Versioning

```http
GET /api/orders HTTP/1.1
Accept: application/vnd.example.v2+json
```

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void configureContentNegotiation(ContentNegotiationConfigurer configurer) {
        configurer
            .favorParameter(false)
            .favorHeader(true)
            .mappingMediaType("vnd.example", MediaType.APPLICATION_JSON_TYPE)
            .defaultContentType(MediaType.APPLICATION_JSON_TYPE);
    }
}
```

### Query Parameter Versioning

```http
GET /api/orders?version=2
```

```java
@GetMapping
public ResponseEntity<?> getOrders(
        @RequestParam(defaultValue = "1") int version) {
    return version >= 2
        ? ResponseEntity.ok(orderServiceV2.findOrders())
        : ResponseEntity.ok(orderServiceV1.findOrders());
}
```

## Versioning in Practice (URL Path)

```java
// V1: Original API
@RestController
@RequestMapping("/api/v1/orders")
public class OrderControllerV1 {

    @GetMapping("/{id}")
    public ResponseEntity<OrderV1Dto> getOrder(@PathVariable Long id) {
        return orderService.findById(id)
            .map(order -> new OrderV1Dto(order.getId(), order.getCustomerEmail(), order.getStatus()))
            .map(ResponseEntity::ok)
            .orElseThrow(() -> new OrderNotFoundException(id));
    }
}

// V2: Added new fields, changed response shape
@RestController
@RequestMapping("/api/v2/orders")
public class OrderControllerV2 {

    @GetMapping("/{id}")
    public ResponseEntity<OrderV2Dto> getOrder(@PathVariable Long id) {
        return orderService.findById(id)
            .map(this::toV2Dto)
            .map(ResponseEntity::ok)
            .orElseThrow(() -> new OrderNotFoundException(id));
    }

    private OrderV2Dto toV2Dto(Order order) {
        return new OrderV2Dto(
            order.getId(),
            order.getCustomerEmail(),
            order.getStatus(),
            order.getTotalAmount(),
            order.getCreatedAt(),
            order.getItems().stream()
                .map(item -> new OrderItemV2Dto(
                    item.getProductId(),
                    item.getProductName(),
                    item.getQuantity()
                ))
                .toList()
        );
    }
}
```

## Deprecation Strategy

```java
// Mark old version as deprecated
@RestController
@RequestMapping("/api/v1/orders")
@Deprecated  // Marks the class as deprecated
public class OrderControllerV1 {

    @GetMapping("/{id}")
    @Deprecated
    public ResponseEntity<OrderV1Dto> getOrder(@PathVariable Long id) {
        // Log deprecation warning
        return orderService.findById(id)
            .map(order -> new OrderV1Dto(order.getId(), order.getCustomerEmail(), order.getStatus()))
            .map(ResponseEntity::ok)
            .orElseThrow(() -> new OrderNotFoundException(id));
    }
}
```

```properties
# application.properties — add deprecation headers
server.servlet.deprecation-warnings=true
```

```java
// Add deprecation header in response
@RestControllerAdvice
public class DeprecationHeaderAdvice {

    @ControllerAdvice
    public static class AddDeprecationHeader implements ResponseBodyAdvice<?> {

        @Override
        public boolean supports(MethodParameter returnType, Class<? extends HttpMessageConverter<?>> converterType) {
            return returnType.getDeclaringClass().isAnnotationPresent(Deprecated.class)
                || returnType.getMethod().isAnnotationPresent(Deprecated.class);
        }

        @Override
        public Object beforeBodyWrite(Object body, MethodParameter returnType,
                MediaType contentType, Class<? extends HttpMessageConverter<?>> converterType,
                ServerHttpRequest request, ServerHttpResponse response) {

            response.getHeaders().add("Deprecation",
                "true; url=\"https://api.example.com/docs/v2/orders\"");
            return body;
        }
    }
}
```

## API Gateway Version Routing

```yaml
# Kong / nginx configuration
# Route v1 requests to legacy service
- path: /api/v1/orders
  upstream: orders-service-v1

# Route v2 requests to current service
- path: /api/v2/orders
  upstream: orders-service-v2
```

## Key Insight

> **URL path versioning is the most explicit and easiest to debug.** Clients know exactly which version they are using. Header versioning keeps URLs clean but is less visible. Choose URL versioning unless you have a specific reason not to.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Versioning for every change | Version explosion | Only version breaking changes |
| No deprecation timeline | Clients stranded | Communicate deprecation 6+ months ahead |
| Keeping old versions forever | Maintenance burden | Sunset dates with clear migration path |
| Different response structure per version | Duplication | Extract shared logic to mapper |
| Version in URL without redirects | Old URLs break | Maintain old URLs, redirect to new |

## Docs

- [REST Versioning Best Practices](https://docs.microsoft.com/en-us/azure/architecture/best-practices/api-implementation#api-versioning)
- [GOV.UK API Versioning Guidance](https://www.gov.uk/guidance/how-to-document-apis)
- [Java Guides: API Versioning](https://github.com/mengty/mengt.github.io/blob/main/java-guides/resilience/api-versioning.md)
