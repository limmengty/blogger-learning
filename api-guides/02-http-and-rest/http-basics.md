# HTTP Fundamentals for API Developers

## What It Does

HTTP is the protocol that clients and servers use to communicate. Every REST API request and response flows over HTTP. Understanding HTTP headers, methods, and status codes is essential for building correct APIs.

## Request/Response Flow

```mermaid
sequenceDiagram
    participant C as HTTP Client
    participant S as Spring Boot API

    Note over C,S: GET /api/orders/123
    C->>S: GET /api/orders/123 HTTP/1.1<br/>Host: api.example.com<br/>Accept: application/json<br/>Authorization: Bearer eyJ...
    S->>S: Route to OrderController<br/>Query DB<br/>Serialize JSON
    S->>C: HTTP/1.1 200 OK<br/>Content-Type: application/json<br/>Cache-Control: max-age=3600<br/>ETag: "abc123"<br/><br/>{"id":123,"status":"SHIPPED"...}
```

## HTTP Methods

| Method | Purpose | Idempotent | Safe |
|---|---|---|---|
| GET | Retrieve resource | Yes | Yes |
| POST | Create resource | No | No |
| PUT | Replace resource | Yes | No |
| PATCH | Partial update | No | No |
| DELETE | Remove resource | Yes | No |
| HEAD | Headers only (no body) | Yes | Yes |
| OPTIONS | Allowed methods | Yes | Yes |

### Safe vs Idempotent

- **Safe**: Method does not modify resource (GET, HEAD, OPTIONS)
- **Idempotent**: Multiple identical requests produce same result as one (GET, PUT, DELETE)

## Core Request Headers

```http
GET /api/orders HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json        # For POST/PUT/PATCH with body
Accept-Language: en-US
Cache-Control: no-cache
```

## Core Response Headers

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 512
Cache-Control: max-age=3600
ETag: "abc123def"
Last-Modified: Tue, 15 Oct 2024 12:00:00 GMT
Location: /api/orders/456
Strict-Transport-Security: max-age=31536000
```

## Important Headers for APIs

### Content Negotiation

```http
# Client says "I only accept JSON"
Accept: application/json

# Client says "I prefer JSON but will accept XML"
Accept: application/json, application/xml

# Server responds with what it chose
Content-Type: application/json
```

Spring extracts the `Accept` header via `ContentNegotiationManager`. Configure in `application.properties`:

```properties
spring.contentnegotiation.favor-parameter=true
spring.mvc.contentnegotiation.formats.media-types.json=application/json
```

### Caching with ETag

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: GET /api/products/1
    S-->>C: 200 OK<br/>ETag: "v2"<br/>Body: {"name":"Widget"...}

    Note over C: Client caches Body and ETag

    C->>S: GET /api/products/1<br/>If-None-Match: "v2"
    S->>S: ETag matches "v2" → nothing changed
    S-->>C: 304 Not Modified<br/>(no body)
```

```java
@GetMapping("/api/products/{id}")
public ResponseEntity<ProductDto> getProduct(@PathVariable Long id) {
    Product product = productRepository.findById(id)
        .orElseThrow(() -> new ProductNotFoundException(id));

    // Return ETag based on version/updated timestamp
    String eTag = "\"v" + product.getVersion() + "\"";

    return ResponseEntity.ok()
        .eTag(eTag)
        .body(toDto(product));
}

@GetMapping("/api/products/{id}")
public ResponseEntity<ProductDto> getProduct(
        @PathVariable Long id,
        @RequestHeader("If-None-Match") String ifNoneMatch) {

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

### Location Header for Created Resources

```java
@PostMapping("/api/orders")
public ResponseEntity<OrderDto> createOrder(@Valid @RequestBody CreateOrderRequest request) {
    Order order = orderService.createOrder(request);

    return ResponseEntity
        .created(URI.create("/api/orders/" + order.getId()))
        .body(toDto(order));
}
```

```http
HTTP/1.1 201 Created
Location: /api/orders/456
Content-Type: application/json

{"id":456,"status":"PENDING"...}
```

## HTTP/1.1 vs HTTP/2

| Feature | HTTP/1.1 | HTTP/2 |
|---|---|---|
| Multiplexing | No (one request at a time per connection) | Yes (multiple requests in parallel) |
| Headers | Plain text | Compressed (HPACK) |
| Server Push | No | Yes |
| Connection | One TCP connection, multiple requests queued | Single connection, frames interleaved |

Spring Boot with Undertow or Netty supports HTTP/2:

```properties
server.http2.enabled=true
```

## Key Insight

> **HTTP is the contract between client and server.** Every header has meaning. Returning 200 OK for a validation error is a broken contract. Using GET for state-changing operations breaks the protocol. Know the headers and use them correctly.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Returning 200 for errors | Client cannot distinguish success from failure | Use 4xx/5xx status codes |
| GET with request body | Not reliably cached, not standard | Use query parameters |
| No Content-Type | Client doesn't know how to parse response | Always set Content-Type |
| Ignoring Accept header | Doesn't respect client preferences | Use content negotiation |
| Cache-Control: no-store on GET | Prevents legitimate caching | Use max-age for immutable resources |

## Docs

- [MDN HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [MDN HTTP Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
- [MDN HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)
- [Spring HTTP Interface](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/annotation-requestmapping.html)
