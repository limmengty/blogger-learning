# Validation in Spring Boot APIs

## What It Does

Input validation ensures the data your API receives is valid before it reaches your business logic. Spring uses the Bean Validation (JSR-380) specification with Hibernate Validator as the implementation.

## Why It Matters

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Spring API
    participant V as Validator
    participant SV as Service

    C->>S: POST /api/orders<br/>{email: "not-an-email", quantity: -5}
    S->>V: @Valid on request body
    V-->>S: ConstraintViolation:
         email: "must be valid email"
         quantity: "must be > 0"
    S-->>C: 400 Bad Request<br/>{VALIDATION_FAILED, details: {...}}

    Note over C,S: If validation passed:
    C->>S: POST /api/orders<br/>{email: "john@email.com", quantity: 3}
    S->>V: @Valid on request body
    V-->>S: No violations
    S->>SV: createOrder(request)
    SV-->>S: Order created
    S-->>C: 201 Created
```

## Standard Validation Annotations

```java
public record CreateOrderRequest(
    @NotBlank(message = "Customer email is required")
    @Email(message = "Must be a valid email address")
    String customerEmail,

    @NotEmpty(message = "At least one item is required")
    @Size(max = 100, message = "Cannot exceed 100 items")
    List<CreateOrderItemRequest> items,

    @NotNull(message = "Payment method is required")
    @Pattern(regexp = "^(CREDIT_CARD|DEBIT_CARD|PAYPAL)$",
             message = "Invalid payment method")
    String paymentMethod,

    @Min(value = 0, message = "Discount cannot be negative")
    @Max(value = 100, message = "Discount cannot exceed 100")
    Integer discountPercent
) {}
```

| Annotation | Purpose | Example |
|---|---|---|
| `@NotNull` | Cannot be null | Any non-primitive type |
| `@NotBlank` | Cannot be null/empty/whitespace | String |
| `@NotEmpty` | Cannot be null/empty/zero-size | String, Collection, Map, Array |
| `@Size` | Length/size constraints | String, Collection |
| `@Email` | Valid email format | String |
| `@Min` / `@Max` | Numeric minimum/maximum | Number |
| `@DecimalMin` / `@DecimalMax` | BigDecimal/BigInteger | BigDecimal |
| `@Pattern` | Regex pattern match | String |
| `@Positive` / `@Negative` | Positive/negative numbers | Number |
| `@Past` / `@Future` | Date in past/future | Date/Time types |
| `@Range` | Numeric range (min/max) | Long/Integer |

## Custom Validation Messages

```java
// Per-field custom messages
public record CreateOrderRequest(
    @NotBlank(message = "Email address cannot be blank")
    @Email(message = "'${validatedValue}' is not a valid email")
    String customerEmail,

    @Min(value = 1, message = "Quantity must be at least ${validatedValue}, got ${validatedValue}")
    Integer quantity
) {}

// Messages in ValidationMessages.properties
// notBlank.customerEmail=Customer email is required
// email.customerEmail='{validatedValue}' is not a valid email
// min.quantity=Quantity must be at least {value}
```

## Custom Validators

```java
// Custom annotation
@Constraint(validatedBy = ValidOrderItemsValidator.class)
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@NotNull
public @interface ValidOrderItems {
    String message() default "Invalid order items";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// Validator implementation
public class ValidOrderItemsValidator implements ConstraintValidator<ValidOrderItems, List<CreateOrderItemRequest>> {

    @Override
    public boolean isValid(List<CreateOrderItemRequest> items, ConstraintValidatorContext context) {
        if (items == null || items.isEmpty()) {
            return false;
        }

        // Check for duplicate product IDs
        Set<Long> seen = new HashSet<>();
        for (CreateOrderItemRequest item : items) {
            if (!seen.add(item.productId())) {
                context.disableDefaultConstraintViolation();
                context.buildConstraintViolationWithTemplate("Duplicate product ID: " + item.productId())
                    .addConstraintViolation();
                return false;
            }
        }

        return true;
    }
}

// Usage
public record CreateOrderRequest(
    @ValidOrderItems
    List<CreateOrderItemRequest> items
) {}
```

## Controller Validation Setup

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    // @Valid triggers validation on request body
    // MethodArgumentNotValidException thrown if invalid
    @PostMapping
    public ResponseEntity<OrderResponse> createOrder(
            @Valid @RequestBody CreateOrderRequest request) {

        return orderService.createOrder(request)
            .map(ResponseEntity::ok);
    }

    // @Validated on method parameter triggers validation
    @GetMapping("/{id}")
    public ResponseEntity<OrderResponse> getOrder(
            @PathVariable @Min(1) Long id) {

        return orderService.findById(id)
            .map(ResponseEntity::ok)
            .orElseThrow(() -> new OrderNotFoundException(id));
    }
}
```

```java
// Enable method-level validation on @Service
@Service
@Validated
public class OrderService {

    public Order createOrder(
            @Valid CreateOrderRequest request) {
        // ConstraintViolationException thrown if invalid
    }
}
```

## Global Exception handling for Validation

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, List<String>> fieldErrors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .collect(Collectors.groupingBy(
                FieldError::getField,
                Collectors.mapping(
                    fe -> fe.getDefaultMessage() != null ? fe.getDefaultMessage() : "Invalid value",
                    Collectors.toList()
                )
            ));

        ErrorResponse error = new ErrorResponse(
            "VALIDATION_FAILED",
            "Request validation failed",
            Instant.now(),
            null,
            fieldErrors
        );

        return ResponseEntity.badRequest().body(error);
    }

    @ExceptionHandler(ConstraintViolationException.class)
    public ResponseEntity<ErrorResponse> handleConstraintViolation(ConstraintViolationException ex) {
        Map<String, List<String>> errors = ex.getConstraintViolations()
            .stream()
            .collect(Collectors.groupingBy(
                v -> v.getPropertyPath().toString(),
                Collectors.mapping(ConstraintViolation::getMessage, Collectors.toList())
            ));

        return ResponseEntity.badRequest().body(new ErrorResponse(
            "VALIDATION_FAILED",
            "Validation failed",
            Instant.now(),
            null,
            errors
        ));
    }
}
```

## Key Insight

> **Validate at the boundary, fail fast.** Never let invalid data reach your service layer. Use `@Valid` on every `@RequestBody` and `@RequestParam`. Custom validators enforce business rules that annotations alone cannot.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| No @Valid on request body | Invalid data reaches service | Add @Valid |
| Validating in service layer only | Duplication, easy to miss | Validate at controller boundary |
| Exposing entity constraint messages | Leaks DB internals to clients | Custom error messages |
| Using JPA column constraints as API validation | Wrong layer, wrong messages | Separate API validation |
| @NotBlank on Integer field | Annotation mismatch | Use @NotNull for primitives |

## Docs

- [Spring Validation Reference](https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html)
- [Hibernate Validator Constraints](https://hibernate.org/validator/documentation/)
- [Bean Validation Specification](https://jakarta.ee/specifications/bean-validation/3.0/jakarta-beans-validation-spec-3.0.html)
