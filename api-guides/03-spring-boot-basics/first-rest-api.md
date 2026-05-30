# Building Your First REST API with Spring Boot

## What It Does

A Spring Boot REST API maps HTTP requests to Java method calls. The standard flow is: HTTP request → Controller → Service → Repository → Database. Each layer has a single responsibility.

## Architecture

```mermaid
graph LR
    A["HTTP Request<br/>GET /api/orders/123"] --> B["OrderController"]
    B --> C["OrderService"]
    C --> D["OrderRepository<br/>extends JpaRepository"]
    D --> E["PostgreSQL<br/>orders table"]
    E --> D
    D --> C
    C --> B
    B --> F["HTTP Response<br/>200 OK + JSON"]
```

## Project Setup

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

```properties
# application.properties
spring.datasource.url=jdbc:h2:mem:ordersdb
spring.datasource.driver-class-name=org.h2.Driver
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true
```

## Entity (Database Table)

```java
@Entity
@Table(name = "orders")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "customer_email", nullable = false)
    private String customerEmail;

    @Column(nullable = false, length = 20)
    private String status;  // PENDING, CONFIRMED, SHIPPED, DELIVERED

    @Column(name = "total_amount", precision = 10, scale = 2)
    private BigDecimal totalAmount;

    @Column(name = "created_at", nullable = false)
    private LocalDateTime createdAt;

    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    // Default constructor for JPA
    protected Order() {}

    public Order(String customerEmail, String status) {
        this.customerEmail = customerEmail;
        this.status = status;
        this.createdAt = LocalDateTime.now();
    }

    // Getters and setters
    public Long getId() { return id; }
    public String getCustomerEmail() { return customerEmail; }
    public String getStatus() { return status; }
    public BigDecimal getTotalAmount() { return totalAmount; }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public LocalDateTime getUpdatedAt() { return updatedAt; }

    public void setTotalAmount(BigDecimal totalAmount) {
        this.totalAmount = totalAmount;
        this.updatedAt = LocalDateTime.now();
    }

    public void setStatus(String status) {
        this.status = status;
        this.updatedAt = LocalDateTime.now();
    }
}
```

## Repository (Data Access)

```java
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {

    // Method name query — Spring derives query from method name
    List<Order> findByCustomerEmail(String customerEmail);

    // Multiple conditions
    List<Order> findByStatusAndCustomerEmail(String status, String customerEmail);

    // With pagination
    Page<Order> findByStatus(String status, Pageable pageable);

    // Custom JPQL query
    @Query("SELECT o FROM Order o WHERE o.customerEmail = :email ORDER BY o.createdAt DESC")
    List<Order> findLatestByCustomerEmail(@Param("email") String email);
}
```

## Service (Business Logic)

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public Order createOrder(String customerEmail, BigDecimal totalAmount) {
        Order order = new Order(customerEmail, "PENDING");
        order.setTotalAmount(totalAmount);
        return orderRepository.save(order);
    }

    public Optional<Order> findById(Long id) {
        return orderRepository.findById(id);
    }

    public List<Order> findByCustomerEmail(String email) {
        return orderRepository.findByCustomerEmail(email);
    }

    public void updateStatus(Long id, String newStatus) {
        Order order = orderRepository.findById(id)
            .orElseThrow(() -> new OrderNotFoundException(id));
        order.setStatus(newStatus);
        orderRepository.save(order);
    }

    public void deleteOrder(Long id) {
        orderRepository.deleteById(id);
    }
}
```

## Controller (HTTP Layer)

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    // GET /api/orders/{id}
    @GetMapping("/{id}")
    public ResponseEntity<Order> getOrder(@PathVariable Long id) {
        return orderService.findById(id)
            .map(ResponseEntity::ok)
            .orElseThrow(() -> new OrderNotFoundException(id));
    }

    // GET /api/orders?email=john@email.com
    @GetMapping
    public ResponseEntity<List<Order>> getOrders(@RequestParam String email) {
        List<Order> orders = orderService.findByCustomerEmail(email);
        return ResponseEntity.ok(orders);
    }

    // POST /api/orders
    @PostMapping
    public ResponseEntity<Order> createOrder(@RequestBody OrderRequest request) {
        Order order = orderService.createOrder(request.email(), request.totalAmount());
        return ResponseEntity
            .created(URI.create("/api/orders/" + order.getId()))
            .body(order);
    }

    // PUT /api/orders/{id}/status
    @PutMapping("/{id}/status")
    public ResponseEntity<Void> updateStatus(
            @PathVariable Long id,
            @RequestBody Map<String, String> body) {
        orderService.updateStatus(id, body.get("status"));
        return ResponseEntity.noContent().build();
    }

    // DELETE /api/orders/{id}
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteOrder(@PathVariable Long id) {
        orderService.deleteOrder(id);
        return ResponseEntity.noContent().build();
    }
}
```

## Exception Handling

```java
public class OrderNotFoundException extends RuntimeException {
    private final Long orderId;

    public OrderNotFoundException(Long orderId) {
        super("Order not found: " + orderId);
        this.orderId = orderId;
    }

    public Long getOrderId() { return orderId; }
}
```

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    public ResponseEntity<Map<String, Object>> handleNotFound(OrderNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(Map.of(
            "error", "ORDER_NOT_FOUND",
            "message", ex.getMessage(),
            "timestamp", Instant.now()
        ));
    }
}
```

## Testing the API

```bash
# Create order
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -d '{"email":"john@email.com","totalAmount":99.99}'

# Get order
curl http://localhost:8080/api/orders/1

# Get orders by email
curl "http://localhost:8080/api/orders?email=john@email.com"

# Update status
curl -X PUT http://localhost:8080/api/orders/1/status \
  -H "Content-Type: application/json" \
  -d '{"status":"SHIPPED"}'

# Delete order
curl -X DELETE http://localhost:8080/api/orders/1
```

## Key Insight

> **Controller receives HTTP and calls Service. Service holds business logic. Repository handles persistence.** Never let your controller directly access the repository — it breaks testability and mixes HTTP concerns with data access.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Business logic in controller | Untestable, violates single responsibility | Move to @Service |
| Entity exposed directly in response | Leaks DB structure, over-fetching | Use DTO |
| No exception handling | 500 for everything, no error details | @RestControllerAdvice |
| @Transactional missing on writes | Partial updates on failure | Add @Transactional to service |
| H2 in production | Differences from real DB | Use same DB in prod and test |

## Docs

- [Spring REST Tutorial](https://spring.io/guides/tutorials/rest/)
- [Spring Boot Reference - Web](https://docs.spring.io/spring-boot/docs/current/reference/html/web.html)
- [Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/)
- [Java Guides: API Design Principles](https://github.com/mengty/mengt.github.io/blob/main/java-guides/architecture/api-design-principles.md)
