# API Design Principles

## What It Does

Guidelines for designing RESTful APIs that are intuitive, consistent, and evolvable. Covers naming, resource modeling, error handling, versioning, and pagination.

## Why It Matters

Poor API design causes chaos:

```
Bad API:
GET /getOrdersForCustomer?customerid=123  # Verb in URL
GET /customer/123/orders/all?page=1&limit=100&sort=asc  # Inconsistent
POST /api/orders  # Returns order object
PUT /api/order/123  # Singular vs plural
Response: "error": "Something went wrong"  # No actionable error

Good API:
GET /api/customers/5f4e1a2b/orders?status=pending&limit=20&cursor=abc
POST /api/orders  # Returns 201 with Location header
Response: { "error": "VALIDATION_FAILED", "message": "...", "details": [...] }
```

## Resource Naming

```java
// Use nouns, not verbs
// Bad
GET /api/getOrders
GET /api/fetchCustomerById?id=123
POST /api/createOrder
DELETE /api/removeOrder

// Good
GET /api/orders
GET /api/customers/123/orders
POST /api/orders
DELETE /api/orders/456

// Nesting for relationships (limit to 2 levels)
GET /api/customers/123/orders           // Customer's orders
GET /api/customers/123/orders/456/items // Specific order's items
// Deeper nesting: use query params
GET /api/order-items?customer=123&order=456
```

## Request/Response Patterns

```java
// CREATE response - 201 Created
@RestController
public class OrderController {
    @PostMapping
    public ResponseEntity<OrderResponse> createOrder(
            @Valid @RequestBody CreateOrderRequest request) {

        Order order = orderService.createOrder(request);

        return ResponseEntity
            .created(URI.create("/api/orders/" + order.getId()))
            .body(toResponse(order));
    }
}

// GET response - 200 OK
@GetMapping("/{id}")
public ResponseEntity<OrderResponse> getOrder(@PathVariable UUID id) {
    return orderService.findById(id)
        .map(this::toResponse)
        .map(ResponseEntity::ok)
        .orElseThrow(() -> new OrderNotFoundException(id));
}

// UPDATE response - 200 OK or 204 No Content
@PutMapping("/{id}")
public ResponseEntity<Void> updateOrder(
        @PathVariable UUID id,
        @Valid @RequestBody UpdateOrderRequest request) {

    orderService.update(id, request);
    return ResponseEntity.noContent().build();
}
```

## Error Handling

```java
// Standard error response
public record ErrorResponse(
    String error,           // Machine-readable code
    String message,         // Human-readable message
    Instant timestamp,       // When error occurred
    String path,            // Request path
    Map<String, List<String>> details  // Field validation errors
) {}

@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(OrderNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(OrderNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ErrorResponse(
                "ORDER_NOT_FOUND",
                ex.getMessage(),
                Instant.now(),
                "/api/orders",
                Map.of()
            ));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, List<String>> errors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .collect(Collectors.groupingBy(
                FieldError::getField,
                Collectors.mapping(FieldError::getDefaultMessage, Collectors.toList())
            ));

        return ResponseEntity.badRequest()
            .body(new ErrorResponse(
                "VALIDATION_FAILED",
                "Request validation failed",
                Instant.now(),
                "/api/orders",
                errors
            ));
    }
}
```

## Pagination

```java
// Cursor-based pagination (preferred)
public record CursorPage<T>(
    List<T> items,
    boolean hasNext,
    String nextCursor,
    int remaining
) {}

@RestController
@RequestMapping("/api/orders")
public class OrderController {
    @GetMapping
    public ResponseEntity<CursorPage<OrderResponse>> getOrders(
            @RequestParam(required = false) String cursor,
            @RequestParam(defaultValue = "20") int limit) {

        CursorPage<Order> page = orderService.findOrders(cursor, limit);

        return ResponseEntity.ok(new CursorPage<>(
            page.getItems().stream().map(this::toResponse).toList(),
            page.hasNext(),
            page.nextCursor(),
            page.remaining()
        ));
    }
}
```

## Key Insight

> **APIs are contracts — design them with care and version them thoughtfully.** Use consistent naming, standard HTTP status codes, machine-readable errors with actionable details, and paginated responses. An API should be discoverable from its documentation alone.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Verbs in URLs | REST isn't RESTful | Use HTTP methods + nouns |
| Inconsistent naming | Confusing API | Document + enforce conventions |
| Generic error messages | Users can't act | Structured error codes |
| No pagination | Massive responses | Cursor-based pagination |
| Exposing internals in API | Coupling on structure | Use DTOs, not entities |
