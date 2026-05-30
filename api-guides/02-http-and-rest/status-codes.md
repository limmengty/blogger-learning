# HTTP Status Codes for API Development

## What It Does

HTTP status codes are the server's way of telling the client the outcome of a request. Every API response includes one. Using the correct code is part of the contract between client and server.

## Status Code Categories

```mermaid
pie title Response Distribution
    "2xx Success" : 65
    "4xx Client Error" : 25
    "5xx Server Error" : 8
    "3xx Redirection" : 2
```

| Range | Meaning |
|---|---|
| 1xx | Informational (rarely used in APIs) |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client error (request is wrong) |
| 5xx | Server error (request was fine, server failed) |

## 2xx Success Codes

| Code | When to Use | Spring Return |
|---|---|---|
| **200 OK** | Successful GET, PATCH, PUT | `ResponseEntity.ok(body)` |
| **201 Created** | Successful POST that created resource | `ResponseEntity.created(uri).body(body)` |
| **204 No Content** | Successful DELETE, PUT with no body to return | `ResponseEntity.noContent().build()` |

```java
// 200 OK — GET successful
@GetMapping("/{id}")
public ResponseEntity<OrderDto> getOrder(@PathVariable UUID id) {
    return orderService.findById(id)
        .map(this::toDto)
        .map(ResponseEntity::ok)
        .orElseThrow(() -> new OrderNotFoundException(id));
}

// 201 Created — POST created resource
@PostMapping
public ResponseEntity<OrderDto> createOrder(@Valid @RequestBody CreateOrderRequest request) {
    Order order = orderService.createOrder(request);
    URI location = URI.create("/api/orders/" + order.getId());
    return ResponseEntity.created(location).body(toDto(order));
}

// 204 No Content — DELETE successful
@DeleteMapping("/{id}")
public ResponseEntity<Void> deleteOrder(@PathVariable UUID id) {
    orderService.delete(id);
    return ResponseEntity.noContent().build();
}
```

## 4xx Client Error Codes

| Code | When to Use | Spring Return |
|---|---|---|
| **400 Bad Request** | Invalid request syntax, validation failure | `ResponseEntity.badRequest()` |
| **401 Unauthorized** | Missing or invalid authentication | `ResponseEntity.status(401)` |
| **403 Forbidden** | Authenticated but not authorized | `ResponseEntity.status(403)` |
| **404 Not Found** | Resource does not exist | `ResponseEntity.notFound()` |
| **409 Conflict** | State conflict (duplicate, optimistic lock) | `ResponseEntity.status(409)` |
| **422 Unprocessable Entity** | Valid syntax but semantic errors | `ResponseEntity.unprocessable()` |
| **429 Too Many Requests** | Rate limit exceeded | `ResponseEntity.status(429)` |

```java
// 400 Bad Request — validation failure
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, List<String>> fieldErrors = ex.getBindingResult().getFieldErrors().stream()
            .collect(Collectors.groupingBy(
                FieldError::getField,
                Collectors.mapping(FieldError::getDefaultMessage, Collectors.toList())
            ));

        return ResponseEntity.badRequest().body(new ErrorResponse(
            "VALIDATION_FAILED",
            "Request validation failed",
            fieldErrors
        ));
    }
}
```

```java
// 404 Not Found
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(OrderNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ErrorResponse(
                "ORDER_NOT_FOUND",
                "Order not found: " + ex.getOrderId(),
                Map.of()
            ));
    }
}
```

```java
// 409 Conflict — duplicate resource
@PostMapping
public ResponseEntity<OrderDto> createOrder(@RequestBody CreateOrderRequest request) {
    if (orderRepository.existsByExternalReference(request.externalReference())) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
            .body(null);  // Or return error response body
    }
    return orderService.createOrder(request);
}
```

## 5xx Server Error Codes

| Code | When to Use | Spring Return |
|---|---|---|
| **500 Internal Server Error** | Unexpected exception, broken code | Never return intentionally |
| **502 Bad Gateway** | Upstream service failure | Return from API gateway |
| **503 Service Unavailable** | Server down for maintenance | `ResponseEntity.status(503)` |
| **504 Gateway Timeout** | Upstream timed out | Return from API gateway |

```java
// 503 for scheduled maintenance
@GetMapping("/api/health")
public ResponseEntity<HealthDto> health() {
    if (maintenanceMode) {
        return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE)
            .body(new HealthDto("DOWN", "Scheduled maintenance"));
    }
    return ResponseEntity.ok(new HealthDto("UP", "All systems operational"));
}
```

## 3xx Redirection Codes

| Code | When to Use |
|---|---|
| **301 Moved Permanently** | Resource moved permanently (update bookmarks) |
| **302 Found** | Temporary redirect (do not update bookmarks) |
| **304 Not Modified** | Client can use cached response (with ETag) |

```java
// 304 Not Modified
@GetMapping(value = "/api/products/{id}")
public ResponseEntity<ProductDto> getProduct(
        @PathVariable Long id,
        @RequestHeader(value = "If-None-Match", required = false) String ifNoneMatch) {

    return productRepository.findById(id)
        .map(product -> {
            String eTag = "\"v" + product.getVersion() + "\"";
            if (eTag.equals(ifNoneMatch)) {
                return ResponseEntity.status(HttpStatus.NOT_MODIFIED).build();
            }
            return ResponseEntity.ok()
                .eTag(eTag)
                .body(toDto(product));
        })
        .orElseThrow(() -> new ProductNotFoundException(id));
}
```

## Standard Error Response Format

```java
public record ErrorResponse(
    String code,         // Machine-readable error code
    String message,     // Human-readable description
    Instant timestamp,   // When error occurred
    String path,         // Request path that caused error
    Map<String, List<String>> details  // Field-level errors (for 400)
) {}
```

```json
// Example 400 response
{
    "code": "VALIDATION_FAILED",
    "message": "Request validation failed",
    "timestamp": "2024-10-15T14:30:00Z",
    "path": "/api/orders",
    "details": {
        "email": ["must be a valid email address"],
        "quantity": ["must be greater than 0"]
    }
}
```

## Key Insight

> **The status code is the most important part of an API response.** A 200 with an error body is a broken contract. A 404 when a resource exists is confusing. A 500 when your code is wrong is acceptable — a 500 when the request was bad is lazy. Use every code intentionally.

## Common Mistakes

| Anti-Pattern | Problem | Correct Status |
|---|---|---|
| 200 OK for validation failure | Client can't detect error | 400 Bad Request |
| 200 OK when resource deleted | Ambiguous — was it deleted or not found? | 204 No Content |
| 404 when resource already deleted | Confusing — was it never there? | 204 No Content |
| 500 for all errors | Tells client nothing actionable | Map specific errors to 4xx |
| 301 for temporary redirects | Cached permanently | 302 or 307 |
| 201 without Location header | Client doesn't know new resource URL | Include Location header |

## Docs

- [MDN HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [MDN HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [Spring REST Tutorial - REST responses](https://spring.io/guides/tutorials/rest/)
