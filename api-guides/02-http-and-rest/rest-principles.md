# REST Architecture Principles

## What It Does

REST (Representational State Transfer) is an architectural style for distributed systems. It defines constraints that, when followed, make APIs predictable, scalable, and evolvable.

## Why It Matters

```mermaid
graph TD
    subgraph "REST Constraints"
        A["Client-Server"] --> B["Stateless"]
        B --> C["Cacheable"]
        C --> D["Uniform Interface"]
        D --> E["Layered System"]
    end

    subgraph "Benefits"]
        F["Scalable (stateless)"]
        G["Performant (caching)"]
        H["Independent components"]
        I["Evolvable API"]
    end

    E --> F
    E --> G
    E --> H
    E --> I
```

## The Six REST Constraints

### 1. Client-Server

Client and server are independent. The server does not need to know anything about the client state. This allows server and client to evolve independently.

### 2. Stateless

Each request contains all information the server needs. The server does not store session state between requests.

```http
# Good: all auth info in request
GET /api/orders HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...

# Bad: server relies on stored session
GET /api/orders HTTP/1.1
Cookie: SESSION=abc123  # Server must look up session state
```

### 3. Cacheable

Responses can be marked as cacheable to eliminate redundant client-server interactions.

```java
@GetMapping("/api/products/{id}")
public ResponseEntity<ProductDto> getProduct(@PathVariable Long id) {
    return productRepository.findById(id)
        .map(product -> ResponseEntity.ok()
            .cacheControl(CacheControl.maxAge(Duration.ofHours(1)))
            .eTag("\"" + product.getVersion() + "\"")
            .body(toDto(product)))
        .orElseThrow(() -> new ProductNotFoundException(id));
}
```

### 4. Uniform Interface

Resources are identified by URIs. Manipulation of resources through representations. Self-descriptive messages. Hypermedia as the engine of application state (HATEOAS).

```java
// HATEOAS: links tell the client what actions are available
@RestController
public class OrderController {

    @GetMapping("/api/orders/{id}")
    public ResponseEntity<EntityModel<OrderDto>> getOrder(@PathVariable Long id) {
        return orderService.findById(id)
            .map(this::toModel)
            .map(ResponseEntity::ok)
            .orElseThrow(() -> new OrderNotFoundException(id));
    }

    private EntityModel<OrderDto> toModel(Order order) {
        OrderDto dto = toDto(order);

        return EntityModel.of(dto,
            linkTo(methodOn(OrderController.class).getOrder(order.getId())).withSelfRel(),
            linkTo(methodOn(OrderController.class).cancelOrder(order.getId())).withRel("cancel"),
            linkTo(methodOn(PaymentController.class).getPayment(order.getPaymentId()))
                .withRel("payment")
        );
    }
}
```

### 5. Layered System

The client cannot tell if it's talking directly to the server or through intermediaries (proxies, load balancers, API gateways).

### 6. Code on Demand (optional)

Servers can extend client functionality by sending executable code (e.g., JavaScript). Rarely used in practice.

## Resource Naming

Resources are nouns, not verbs:

```http
# Anti-patterns: verbs in URLs
GET  /api/getOrdersByCustomer?id=123
POST /api/createOrder
PUT  /api/updateOrderStatus
DELETE /api/deleteOrder

# Correct: nouns, plural resources, HTTP verbs for action
GET    /api/customers/123/orders
POST   /api/orders
PUT    /api/orders/456
PATCH  /api/orders/456/status
DELETE /api/orders/456
```

## URL Structure

```http
# Resource hierarchy (limit to 2 levels of nesting)
GET  /api/customers/123/orders              # All orders for customer 123
GET  /api/customers/123/orders/789           # Order 789 for customer 123

# Deeper nesting: use query params
GET  /api/order-items?customer=123&order=789  # Instead of /customers/123/orders/789/items

# Actions on resources (use sub-resources for complex actions)
POST   /api/orders/456/cancellations         # Cancel order 456
POST   /api/invoices/123/payments             # Pay invoice 123
POST   /api/orders/456/returns                # Return order 456
```

## API Design in Spring

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    // GET /api/orders?customer=123&status=pending&page=0&size=20
    @GetMapping
    public ResponseEntity<Page<OrderDto>> getOrders(
            @RequestParam(required = false) Long customer,
            @RequestParam(required = false) String status,
            Pageable pageable) {

        Page<Order> orders = orderService.findOrders(customer, status, pageable);
        return ResponseEntity.ok(orders.map(this::toDto));
    }

    // GET /api/orders/{id}
    @GetMapping("/{id}")
    public ResponseEntity<EntityModel<OrderDto>> getOrder(@PathVariable UUID id) {
        return orderService.findById(id)
            .map(this::toModel)
            .map(ResponseEntity::ok)
            .orElseThrow(() -> new OrderNotFoundException(id));
    }

    // POST /api/orders
    @PostMapping
    public ResponseEntity<EntityModel<OrderDto>> createOrder(
            @Valid @RequestBody CreateOrderRequest request) {

        Order order = orderService.createOrder(request);
        return ResponseEntity
            .created(URI.create("/api/orders/" + order.getId()))
            .body(toModel(order));
    }

    // PATCH /api/orders/{id}/status
    @PatchMapping("/{id}/status")
    public ResponseEntity<Void> updateOrderStatus(
            @PathVariable UUID id,
            @RequestBody UpdateStatusRequest request) {

        orderService.updateStatus(id, request.status());
        return ResponseEntity.noContent().build();
    }

    // DELETE /api/orders/{id}
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> cancelOrder(@PathVariable UUID id) {
        orderService.cancel(id);
        return ResponseEntity.noContent().build();
    }
}
```

## Richardson Maturity Model

```mermaid
graph LR
    A["Level 0: RPC<br/>POST /api/placeOrder"] --> B["Level 1: Resources<br/>POST /api/orders"]
    B --> C["Level 2: HTTP Verbs<br/>GET/POST/PUT/DELETE /api/orders"]
    C --> D["Level 3: HATEOAS<br/>+ Links in responses"]
```

| Level | Description | Example |
|---|---|---|
| 0 | Single endpoint, action in body | `POST /api` with `{action: "placeOrder"}` |
| 1 | Multiple endpoints, nouns | `POST /api/orders`, `GET /api/customers` |
| 2 | Proper HTTP methods | `GET /api/orders`, `DELETE /api/orders/1` |
| 3 | Hypermedia (HATEOAS) | Response includes `_links` |

## Key Insight

> **REST is a style, not a specification.** Richardson Level 2 (proper HTTP verbs + status codes) is the practical minimum for a useful API. Level 3 HATEOAS is ideal but rarely fully implemented. The goal is a predictable, cacheable, stateless interface — not strict adherence to academic REST.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Verbs in URLs | Violates uniform interface | Use HTTP methods on noun URLs |
| Mixed singular/plural | Inconsistent, confusing | Use plural nouns consistently |
| No pagination | Returns unlimited data | Use Pageable with sensible defaults |
| Ignoring HTTP methods semantics | PUT is not PATCH | Use PUT for full replace, PATCH for partial |
| No versioning strategy | Breaking changes without notice | URL or header versioning from day one |

## Docs

- [Spring REST Tutorial](https://spring.io/guides/tutorials/rest/)
- [REST Architectural Constraints](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [GOV.UK API Documentation Guidance](https://www.gov.uk/guidance/how-to-document-apis)
