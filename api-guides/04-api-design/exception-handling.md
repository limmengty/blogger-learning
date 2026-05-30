# Global Exception Handling in Spring Boot APIs

## What It Does

@RestControllerAdvice provides centralized exception handling. Instead of try/catch in every controller method, exceptions map to consistent error responses with correct HTTP status codes.

## Architecture

```mermaid
sequenceDiagram
    participant C as Client
    participant CT as Controller
    participant SV as Service
    participant R as Repository
    participant H as @RestControllerAdvice
    participant DB as Database

    C->>CT: POST /api/orders<br/>{id: 999}
    CT->>SV: createOrder(request)
    SV->>R: findById(999)
    R-->>SV: Optional.empty()
    SV-->>CT: throws OrderNotFoundException(999)
    CT-->>H: OrderNotFoundException
    H->>H: Map to 404 + ErrorResponse
    H-->>C: 404 NOT_FOUND<br/>{"code": "ORDER_NOT_FOUND"...}
```

## Standard Error Response

```java
public record ErrorResponse(
    String code,       // Machine-readable error code
    String message,    // Human-readable description
    Instant timestamp,  // When error occurred
    String path,       // Request path
    Map<String, List<String>> details  // Field errors (for 400)
) {
    public ErrorResponse(String code, String message) {
        this(code, message, Instant.now(), null, Map.of());
    }

    public ErrorResponse(String code, String message, String path) {
        this(code, message, Instant.now(), path, Map.of());
    }
}
```

## @RestControllerAdvice Implementation

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    // 404 — Resource not found
    @ExceptionHandler(OrderNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleOrderNotFound(OrderNotFoundException ex, HttpServletRequest request) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ErrorResponse(
                "ORDER_NOT_FOUND",
                ex.getMessage(),
                request.getRequestURI()
            ));
    }

    // 404 — Generic not found
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFound(ResourceNotFoundException ex, HttpServletRequest request) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ErrorResponse(
                "RESOURCE_NOT_FOUND",
                ex.getMessage(),
                request.getRequestURI()
            ));
    }

    // 400 — Validation errors
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex, HttpServletRequest request) {
        Map<String, List<String>> fieldErrors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .collect(Collectors.groupingBy(
                FieldError::getField,
                Collectors.mapping(fe -> fe.getDefaultMessage() != null ? fe.getDefaultMessage() : "Invalid", Collectors.toList())
            ));

        ErrorResponse error = new ErrorResponse(
            "VALIDATION_FAILED",
            "Request validation failed",
            Instant.now(),
            request.getRequestURI(),
            fieldErrors
        );

        return ResponseEntity.badRequest().body(error);
    }

    // 400 — Invalid request (e.g., malformed JSON)
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ResponseEntity<ErrorResponse> handleUnreadable(HttpMessageNotReadableException ex, HttpServletRequest request) {
        return ResponseEntity.badRequest().body(new ErrorResponse(
            "INVALID_REQUEST",
            "Malformed request body: " + ex.getMostSpecificCause().getMessage(),
            request.getRequestURI()
        ));
    }

    // 409 — Conflict (duplicate, optimistic lock)
    @ExceptionHandler(OrderConflictException.class)
    public ResponseEntity<ErrorResponse> handleConflict(OrderConflictException ex, HttpServletRequest request) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
            .body(new ErrorResponse(
                "ORDER_CONFLICT",
                ex.getMessage(),
                request.getRequestURI()
            ));
    }

    // 422 — Business rule violation
    @ExceptionHandler(BusinessRuleViolationException.class)
    public ResponseEntity<ErrorResponse> handleBusinessRule(BusinessRuleViolationException ex, HttpServletRequest request) {
        return ResponseEntity.status(HttpStatus.UNPROCESSABLE_ENTITY)
            .body(new ErrorResponse(
                "BUSINESS_RULE_VIOLATION",
                ex.getMessage(),
                request.getRequestURI()
            ));
    }

    // 429 — Rate limited
    @ExceptionHandler(RateLimitExceededException.class)
    public ResponseEntity<ErrorResponse> handleRateLimit(RateLimitExceededException ex, HttpServletRequest request) {
        return ResponseEntity.status(HttpStatus.TOO_MANY_REQUESTS)
            .header("Retry-After", String.valueOf(ex.getRetryAfterSeconds()))
            .body(new ErrorResponse(
                "RATE_LIMIT_EXCEEDED",
                ex.getMessage(),
                request.getRequestURI()
            ));
    }

    // 500 — Unexpected errors
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneral(Exception ex, HttpServletRequest request) {
        log.error("Unexpected error on {} {}", request.getMethod(), request.getRequestURI(), ex);

        // Don't expose internal details to clients
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(new ErrorResponse(
                "INTERNAL_ERROR",
                "An unexpected error occurred",
                request.getRequestURI()
            ));
    }
}
```

## Custom Exception Classes

```java
// 404 Not Found
public class OrderNotFoundException extends RuntimeException {
    private final UUID orderId;

    public OrderNotFoundException(UUID orderId) {
        super("Order not found: " + orderId);
        this.orderId = orderId;
    }

    public UUID getOrderId() { return orderId; }
}

// 409 Conflict — duplicate resource
public class DuplicateOrderException extends RuntimeException {
    private final String externalReference;

    public DuplicateOrderException(String externalReference) {
        super("Order already exists with reference: " + externalReference);
        this.externalReference = externalReference;
    }

    public String getExternalReference() { return externalReference; }
}

// 422 — Business rule
public class InsufficientInventoryException extends RuntimeException {
    private final Long productId;
    private final int requested;
    private final int available;

    public InsufficientInventoryException(Long productId, int requested, int available) {
        super(String.format("Product %d: requested %d, available %d", productId, requested, available));
        this.productId = productId;
        this.requested = requested;
        this.available = available;
    }
}
```

## Service Layer Exception Throwing

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final InventoryService inventoryService;

    public Order createOrder(CreateOrderRequest request) {
        // Check for duplicate
        orderRepository.findByExternalReference(request.externalReference())
            .ifPresent(existing -> {
                throw new DuplicateOrderException(request.externalReference());
            });

        // Check inventory
        for (CreateOrderItemRequest item : request.items()) {
            if (!inventoryService.hasStock(item.productId(), item.quantity())) {
                throw new InsufficientInventoryException(
                    item.productId(),
                    item.quantity(),
                    inventoryService.getAvailable(item.productId())
                );
            }
        }

        // Create order...
        return orderRepository.save(order);
    }
}
```

## Key Insight

> **One @RestControllerAdvice handles all exceptions for all controllers.** Map exceptions to HTTP status codes, never return 200 OK for an error. The ErrorResponse structure should be consistent — never return a raw exception message to clients.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| 200 OK with error in body | Client can't detect failure reliably | Use 4xx/5xx status codes |
| Exposing stack traces to clients | Information leakage, security risk | Log internally, return generic message |
| No 404 distinction (missing vs deleted) | Ambiguous client behavior | Return 204 for already-deleted |
| Catching Exception broadly | Hides real bugs | Only catch specific exceptions |
| No logging in exception handler | No audit trail | Log with correlation ID |
| Different error formats per controller | Inconsistent client experience | Single @RestControllerAdvice |

## Docs

- [Spring @ExceptionHandler](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/annotation-exceptionhandler.html)
- [Spring @RestControllerAdvice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/annotation-controllers.html)
- [Java Guides: API Design Principles](https://github.com/mengty/mengt.github.io/blob/main/java-guides/architecture/api-design-principles.md)
