# API Versioning Strategy

## What It Does

Mechanisms for evolving APIs while maintaining backward compatibility. Multiple versioning approaches exist, each with tradeoffs in visibility, simplicity, and URL design.

## Why It Matters

APIs need to evolve without breaking existing clients:

```
Without versioning:
Client v1 app → Server changes API → Client v1 app broke

With versioning:
Client v1 app → Server keeps v1 API + new v2 API → Client v1 app works
Client v2 app → Server gives v2 API → Client v2 app gets new features
```

## Versioning Approaches

### 1. URL Path Versioning (Most Visible)

```yaml
# Most explicit, good for API documentation
GET /api/v1/orders
GET /api/v2/orders

@RestController
@RequestMapping("/api/v2/orders")
public class OrderControllerV2 {
    @GetMapping
    public List<OrderDTO> getOrders() {
        return orderServiceV2.findAll();
    }
}
```

Pros: Easy to see in logs, browser-testable, explicit
Cons: URL pollution, version proliferates everywhere

### 2. Header Versioning (Cleaner URLs)

```http
GET /api/orders HTTP/1.1
API-Version: 2024-01-01
Accept: application/json

# Or using content negotiation
GET /api/orders HTTP/1.1
Accept: application/vnd.ecommerce.v2+json
```

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    @GetMapping
    public List<OrderDTO> getOrders(
            @RequestHeader("API-Version") String version) {
        return orderService.forVersion(version).findAll();
    }
}
```

### 3. Query Parameter Versioning (Simplest)

```http
GET /api/orders?version=2
```

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    @GetMapping
    public List<OrderDTO> getOrders(
            @RequestParam(defaultValue = "1") int version) {
        return orderService.forVersion(version).findAll();
    }
}
```

## Version Router Pattern

```java
@Service
public class VersionedOrderService {
    private final OrderServiceV1 v1Service;
    private final OrderServiceV2 v2Service;

    public OrderDTO findById(UUID id, String version) {
        return switch (parseVersion(version)) {
            case V1 -> v1Service.findById(id);
            case V2 -> v2Service.findById(id);
        };
    }

    public List<OrderDTO> findAll(String version) {
        return switch (parseVersion(version)) {
            case V1 -> v1Service.findAllOrders();
            case V2 -> v2Service.findAll();
        };
    }

    private ApiVersion parseVersion(String version) {
        if (version == null || version.startsWith("1")) {
            return ApiVersion.V1;
        }
        return ApiVersion.V2;
    }
}

public enum ApiVersion { V1, V2 }
```

## Spring Boot Implementation

### Path-Based Versioning

```java
@Configuration
public class VersioningConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
            .allowedOrigins("*")
            .allowedMethods("GET", "POST", "PUT", "DELETE")
            .allowedHeaders("*");
    }
}

@RestController
@RequestMapping("/api/{version}/orders")
public class VersionedOrderController {
    @GetMapping
    public List<OrderDTO> getOrders(@PathVariable String version) {
        log.debug("Version header: {}", version);
        return switch (version) {
            case "v2" -> getOrdersV2();
            default -> getOrdersV1();
        };
    }

    private List<OrderDTO> getOrdersV2() {
        // V2 returns enriched OrderDTO with more fields
        return orderService.findAllV2();
    }

    private List<OrderDTO> getOrdersV1() {
        // V1 returns basic OrderDTO
        return orderService.findAllV1();
    }
}
```

### Header-Based Versioning

```java
@RestController
@RequestMapping("/api/orders")
public class HeaderVersionedOrderController {
    @GetMapping
    public ResponseEntity<List<OrderDTO>> getOrders(
            @RequestHeader(value = "API-Version", required = false,
                           defaultValue = "v1") String apiVersion) {

        List<OrderDTO> orders = switch (apiVersion) {
            case "v2", "2024-01-01" -> orderService.findAllV2();
            default -> orderService.findAllV1();
        };

        return ResponseEntity.ok()
            .header("API-Version", apiVersion)
            .body(orders);
    }
}
```

## Deprecation Strategy

```java
@RestController
@RequestMapping("/api/v1/orders")
@Deprecated  // IDE shows as deprecated
public class OrderControllerV1 {
    private final AlertService alertService;

    @GetMapping
    public List<OrderDTO> getOrders() {
        // Alert when deprecated endpoint used
        alertService.notifyDeprecatedUsage(
            "GET /api/v1/orders",
            correlationId
        );

        log.warn("Deprecated endpoint /api/v1/orders called");
        return orderServiceV1.findAll();
    }
}
```

## Response Header Information

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    @GetMapping
    public ResponseEntity<List<OrderDTO>> getOrders(
            HttpServletRequest request,
            @RequestHeader(value = "X-API-Version", required = false,
                           defaultValue = "1") String version) {

        String deprecationDate = "2025-12-31";  // When v1 sunsets

        ResponseEntity.BodyBuilder response = ResponseEntity.ok()
            .header("X-API-Version", version)
            .header("X-API-Deprecation-Date", deprecationDate)
            .header("X-API-Related-Version", "v2");

        if (isDeprecatedVersion(version)) {
            response.header("X-API-Deprecation-Warning",
                "This API version will be removed after "
                + deprecationDate);
        }

        return response.body(orderService.findAll(version));
    }
}
```

## Version Migration Guide

```yaml
# api-versioning.yaml in config repo
versionMappings:
  v1:
    sunsetDate: "2025-12-31"
    migrationGuide: "/docs/migration/v1-to-v2"
    features:
      removedEndpoints:
        - GET /api/v1/orders/deprecated-endpoint
      breakingChanges:
        - "orderId changed from UUID to String"
        - "response field 'customer_name' renamed to 'customerName'"
    alternatives:
      deprecated-endpoint: "GET /api/v2/orders/modernized"

  v2:
    current: true
    supportedUntil: "2026-12-31"
```

## Key Insight

> **Version your API when you make breaking changes — not for every change.** Adding fields, new endpoints, or improving response format doesn't require versioning. Only break clients when the change would cause incorrect parsing or logic (removed fields, changed semantics, different response shapes).

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Versioning every change | Version explosion | Version only breaking changes |
| No deprecation timeline | Clients stuck on old version | Announce deprecation early |
| JSON versioning (v1.1) | Too granular | Use date or major.minor |
| Version in response only | Clients don't know | Version in header AND response |
| No rollback plan | Breaking change deployed | Test with version detection first |
