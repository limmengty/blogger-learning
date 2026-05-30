# Input Validation and SQL Injection Prevention

## What It Does

SQL injection exploits unsanitized input by injecting malicious SQL that your application executes. Parameterized queries prevent injection by separating SQL structure from data. Combined with input validation, they form the first line of defense.

## SQL Injection Attack Flow

```mermaid
sequenceDiagram
    participant M as Attacker
    participant A as Vulnerable API
    participant DB as Database

    Note over M,DB: Malicious input: ' OR 1=1 --
    M->>A: GET /api/customers?email=' OR 1=1 --
    A->>DB: SELECT * FROM customers WHERE email = '' OR 1=1 --'
    DB-->>A: ALL customers returned!
    A-->>M: 200 OK + all customer data

    Note over M,DB: Data exfiltration via UNION
    M->>A: GET /api/customers?email=' UNION SELECT * FROM users --
    A->>DB: SELECT * FROM customers WHERE email = '' UNION SELECT * FROM users --'
    DB-->>A: All users including passwords!
```

## Parameterized Queries (JPA)

Spring Data JPA uses parameterized queries by default — never concatenate user input:

```java
// SAFE: Parameterized query via method name
@Repository
public interface CustomerRepository extends JpaRepository<Customer, Long> {
    List<Customer> findByEmail(String email);  // Parameterized
    List<Customer> findByNameContaining(String name);  // Parameterized
}

// SAFE: JPQL with named parameters
@Query("SELECT c FROM Customer c WHERE c.email = :email")
Optional<Customer> findByEmailJpql(@Param("email") String email);

// SAFE: Native query with parameterized values
@Query(value = "SELECT * FROM customers WHERE email = :email",
       nativeQuery = true)
Optional<Customer> findByEmailNative(@Param("email") String email);
```

## The Danger: String Concatenation

```java
// DANGEROUS: Never do this
@Query("SELECT c FROM Customer c WHERE c.email = '" + email + "'")
List<Customer> findByEmailDangerous(String email);

// DANGEROUS: Native query with concatenation
@Query(value = "SELECT * FROM customers WHERE email = '" + email + "'",
       nativeQuery = true)
List<Customer> findByEmailUnsafe(String email);
```

## Input Validation Layer

```java
public record CustomerSearchRequest(
    @Email(message = "Must be a valid email")
    String email,

    @Size(min = 2, max = 100, message = "Name must be 2-100 characters")
    String name,

    @Pattern(regexp = "^[a-zA-Z0-9\\s]*$", message = "Invalid characters in name")
    String address
) {}

// Controller
@GetMapping("/api/customers/search")
public ResponseEntity<List<CustomerDto>> searchCustomers(
        @Valid CustomerSearchRequest request) {
    return customerService.search(request)
        .map(ResponseEntity::ok)
        .orElseThrow(() -> new InvalidSearchException("Invalid search parameters"));
}
```

## Whitelist Validation for Dynamic Queries

```java
// Whitelist allowed sort fields to prevent injection
@Service
public class OrderService {

    private static final Set<String> ALLOWED_SORT_FIELDS = Set.of(
        "createdAt", "status", "totalAmount", "id"
    );

    public Page<Order> searchOrders(String status, String sortField, Sort.Direction direction) {
        Sort sort = Sort.by(
            ALLOWED_SORT_FIELDS.contains(sortField) ? direction : Sort.Direction.DESC,
            ALLOWED_SORT_FIELDS.contains(sortField) ? sortField : "createdAt"
        );

        return orderRepository.findByStatus(status, PageRequest.of(0, 20, sort));
    }
}
```

## Path Variable and Request Parameter Validation

```java
@RestController
@RequestMapping("/api/orders")
@Validated
public class OrderController {

    // Validate path variable
    @GetMapping("/{id}")
    public ResponseEntity<OrderDto> getOrder(
            @PathVariable @Min(1) Long id) {  // Rejected if < 1
        // ...
    }

    // Validate request parameters
    @GetMapping
    public ResponseEntity<Page<OrderDto>> getOrders(
            @RequestParam(defaultValue = "0") @Min(0) int page,
            @RequestParam(defaultValue = "20") @Min(1) @Max(100) int size) {
        // ...
    }
}
```

```java
// Enable method validation
@Configuration
@EnableMethodSecurity
public class MethodSecurityConfig {
    // Throws ConstraintViolationException for invalid parameters
}
```

## LIKE Queries with Escape

```java
// SAFE: Escape special LIKE characters
@Query("SELECT c FROM Customer c WHERE c.name LIKE %:name%")
List<Customer> findByNameContaining(@Param("name") String name);

// Escape user input before search
public List<Customer> searchByName(String userInput) {
    // Escape %, _, \ which have special meaning in LIKE
    String escaped = userInput
        .replace("\\", "\\\\")
        .replace("%", "\\%")
        .replace("_", "\\_");

    return customerRepository.findByNameContaining(escaped);
}
```

## JPA Entity Injection Prevention

```java
// Entity should never receive raw user input directly mapped to queries
// SAFE: Using Spring Data JPA parameterized queries
@Entity
public class Customer {
    // JPA uses parameterized queries for all field access
}

// Never concatenate entity field names from user input
// DANGEROUS: Field name from user input
@GetMapping("/api/customers")
public ResponseEntity<List<Customer>> getCustomers(
        @RequestParam String sortBy) {
    // sortBy should be validated against whitelist!
}
```

## Key Insight

> **Use Spring Data JPA method name queries and JPQL with @Param by default — they use parameterized queries automatically. Never concatenate user input into any SQL string, even for sort field names. Input validation is a second layer of defense, not a replacement for parameterized queries.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| SQL concatenation with user input | Full SQL injection | Use parameterized queries |
| Trusting input length limits | Payload can be encoded | Validate format, not just length |
| Whitelisting vs blacklisting fields | Miss edge cases | Whitelist allowed values only |
| LIKE without escaping wildcards | % and _ match unexpected | Escape before LIKE |
| No validation on sort/filter params | Sort field injection | Whitelist allowed field names |
| Using entity directly as query param | Leaks DB internals | Use DTO with validation |

## Docs

- [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [Spring Data JPA Query Creation](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Spring Validation](https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html)
- [Java Guides: JPA Query Optimization](https://github.com/mengty/mengt.github.io/blob/main/java-guides/database-engineering/jpa-query-optimization.md)
