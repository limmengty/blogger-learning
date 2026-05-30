# API Developer Quick Reference

## HTTP Status Codes

| Code | Meaning | When to Use |
|---|---|---|
| **200 OK** | Success | GET, PATCH, PUT successful |
| **201 Created** | Resource created | POST that creates |
| **204 No Content** | Success, no body | DELETE, PUT with no response |
| **400 Bad Request** | Client error | Validation failure, malformed request |
| **401 Unauthorized** | Not authenticated | Missing/invalid auth |
| **403 Forbidden** | Authenticated but not authorized | Valid auth, no permission |
| **404 Not Found** | Resource doesn't exist | GET on non-existent resource |
| **409 Conflict** | State conflict | Duplicate, optimistic lock |
| **422 Unprocessable** | Valid syntax, semantic error | Business rule violation |
| **429 Too Many Requests** | Rate limited | Exceeded rate limit |
| **500 Internal Error** | Server error | Unexpected exception |
| **503 Unavailable** | Service down | Maintenance, overload |

## Error Response Format

```java
public record ErrorResponse(
    String code,       // Machine-readable: "ORDER_NOT_FOUND"
    String message,    // Human-readable: "Order abc-123 not found"
    Instant timestamp,  // "2024-10-15T14:30:00Z"
    String path,       // "/api/orders/abc-123"
    Map<String, List<String>> details  // Field errors
) {}
```

## Validation Annotations

| Annotation | Use | Example |
|---|---|---|
| `@NotNull` | Any non-primitive | `User user` |
| `@NotBlank` | String not null/empty | `String email` |
| `@NotEmpty` | Collection not empty | `List<OrderItem> items` |
| `@Email` | Valid email format | `String email` |
| `@Min` / `@Max` | Numeric bounds | `@Min(1) int quantity` |
| `@Size` | Length/size | `@Size(min=2, max=100) String name` |
| `@Pattern` | Regex match | `@Pattern(regexp="^(ON\|OFF)$")` |
| `@Valid` | Nested object | `@Valid @RequestBody Request request` |

## Spring Data JPA Method Names

```java
// Basic
findByFieldName(Type value)           // WHERE field = ?
findByFieldNameContaining(String val) // WHERE field LIKE %val%
findByFieldNameStartingWith(String)    // WHERE field LIKE val%
findByFieldNameIn(List<Type>)          // WHERE field IN (...)

// Combinations
findByStatusAndCustomerEmail(String s, String e)
findByStatusOrCustomerEmail(String s, String e)
findByStatusOrderByCreatedAtDesc(String status)

// Pagination
Page<Order> findByStatus(String status, Pageable pageable)
```

## @Transactional Propagation

| Propagation | Behavior |
|---|---|
| `REQUIRED` (default) | Join existing or create new |
| `REQUIRES_NEW` | Always create new (suspend existing) |
| `NESTED` | Savepoint (not supported by PostgreSQL with pg_jdbc) |
| `SUPPORTS` | Use existing or run non-transactional |
| `MANDATORY` | Must be in existing transaction |
| `NOT_SUPPORTED` | Run non-transactional |
| `NEVER` | Must NOT be in transaction |

## Security Annotations

```java
@EnableWebSecurity
@EnableMethodSecurity  // Enables @PreAuthorize

@PreAuthorize("hasRole('ADMIN')")
@PreAuthorize("hasAuthority('ORDER_VIEW')")
@PreAuthorize("#email == authentication.principal.email")
@PostAuthorize("returnObject.body.userId == authentication.principal.userId")

// Custom bean reference
@PreAuthorize("@orderSecurity.canUpdate(#orderId, authentication)")
```

## JWT Token Claims

```java
// Generate
Jwts.builder()
    .subject(userId)
    .claim("email", user.getEmail())
    .claim("roles", roles)
    .issuedAt(Date.from(now))
    .expiration(Date.from(expiry))
    .signWith(secretKey, Jwts.SIG.HS256)
    .compact();

// Validate
Jwts.parser().verifyWith(secretKey).build().parseSignedClaims(token);
```

## Circuit Breaker States

```mermaid
stateDiagram-v2
    [*] --> Closed: Circuit created
    Closed --> Open: Failure threshold reached
    Open --> HalfOpen: Wait duration elapsed
    HalfOpen --> Closed: Test call succeeds
    HalfOpen --> Open: Test call fails
    Open --> [*]
```

## Resilience4j Annotations

```java
@Retry(maxAttempts = 3, backoff = @Backoff(delay = 500, multiplier = 2))
@CircuitBreaker(name = "service", fallbackMethod = "fallback")
@Bulkhead(name = "service")
@Timeout(name = "service")
```

## Cache-Aside Pattern

```
Read:
1. Check cache → hit → return
2. Miss → query DB → store in cache → return

Write:
1. Update DB → invalidate cache (don't update cache)
```

## Pagination

```java
// Offset (Pageable)
Page<Order> findByStatus(String status, Pageable pageable);
GET /api/orders?page=0&size=20&sort=createdAt,desc

// Cursor (no COUNT)
@Query("SELECT o FROM Order o WHERE ... AND (o.createdAt < :cursor ORDER BY o.createdAt DESC) LIMIT :limit")
List<Order> findNextPage(@Param("cursor") LocalDateTime cursor, @Param("limit") int limit);
GET /api/orders?cursor=base64EncodedCursor&limit=20
```

## Idempotency Keys

```
Client: POST /api/payments
        Idempotency-Key: uuid-v4
        { amount: 99.99 }

Server:
- New key → process, store response with key
- Existing key → return cached response + X-Idempotent-Replayed: true
- TTL: 24 hours
```

## HTTP Caching

```java
// ETag
return ResponseEntity.ok()
    .eTag("\"" + entity.getVersion() + "\"")
    .body(dto);

// Conditional GET
if (eTag.equals(request.getHeader("If-None-Match"))) {
    return ResponseEntity.status(NOT_MODIFIED).build();
}

// Cache-Control
.cacheControl(CacheControl.maxAge(Duration.ofHours(1)))
```

## Common HTTP Headers

| Header | Purpose |
|---|---|
| `Authorization: Bearer <token>` | JWT auth |
| `Content-Type: application/json` | Request body format |
| `Accept: application/json` | Response format preference |
| `Idempotency-Key: <uuid>` | Retry safety for POST |
| `X-API-Key: <key>` | API key auth |
| `X-Request-ID: <uuid>` | Request tracing |
| `Retry-After: <seconds>` | Rate limit retry |
| `ETag: "<version>"` | Cache validation |
| `Location: /uri` | Created resource URL |
| `X-RateLimit-Remaining: N` | Remaining quota |

## Mermaid Diagrams Quick Reference

```mermaid
graph LR
    A["Node A"] --> B["Node B"]

sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Request
    S-->>C: Response

stateDiagram-v2
    A --> B
```

## Quick Command Reference

```bash
# Test API endpoints
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"customerEmail":"john@email.com","items":[]}'

# Run with specific profile
java -jar app.jar --spring.profiles.active=prod

# Enable SQL logging
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

## Spring Boot Annotations Quick Ref

```java
@RestController              // @Controller + @ResponseBody
@RequestMapping("/api/orders")  // URL prefix
@GetMapping("/{id}")         // HTTP GET
@PostMapping                 // HTTP POST
@PutMapping                  // HTTP PUT
@PatchMapping                // HTTP PATCH
@DeleteMapping("/{id}")       // HTTP DELETE

@PathVariable UUID id        // URL path param
@RequestParam String email   // Query param
@RequestBody OrderRequest    // JSON body
@RequestHeader("X-Key")      // Header value

@Valid                       // Trigger bean validation
@Validated                    // Enable method validation

@RestControllerAdvice       // Global exception handler
@ExceptionHandler(Exception)  // Map exception to response
@ResponseStatus(HttpStatus.NOT_FOUND)  // HTTP status on exception

@Cacheable("name")           // Cache result
@CacheEvict("name")          // Invalidate cache
@Async                       // Run in thread pool

@Configuration               // Spring configuration
@Bean                        // Spring bean
@Primary                     // Default bean implementation
```

## Official Documentation Links

```
Spring
- REST Tutorial:        https://spring.io/guides/tutorials/rest/
- Boot Reference:       https://docs.spring.io/spring-boot/docs/current/reference/html/
- Data JPA:             https://docs.spring.io/spring-data/jpa/reference/
- Validation:           https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html
- Security:            https://spring.io/guides/topicals/spring-security-architecture

HTTP / Security
- MDN HTTP:             https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- OWASP REST Security:  https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html
- OWASP SQL Injection:  https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- OWASP CSRF:          https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html

Database
- PostgreSQL:           https://www.postgresql.org/docs/

API Design
- OpenAPI Spec:         https://spec.openapis.org/oas/latest.html
- GOV.UK API Guide:     https://www.gov.uk/guidance/how-to-document-apis

Resilience
- Resilience4j:         https://resilience4j.io/
- Testcontainers:      https://testcontainers.com/
```
