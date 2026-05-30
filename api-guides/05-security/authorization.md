# Authorization in Spring Boot APIs

## What It Does

Authorization determines what an authenticated user is allowed to do. Spring Security provides method-level security annotations and filter-level access control to enforce permission checks.

## Authorization Architecture

```mermaid
graph TD
    A["HTTP Request<br/>/api/orders"] --> B["Security Filter Chain"]
    B --> C{"Is authenticated?"}
    C -->|No| D["401 Unauthorized"]
    C -->|Yes| E{"Has ADMIN role?"}
    E -->|No| F["403 Forbidden"]
    E -->|Yes| G["Controller method executes"]

    subgraph "Authorization Types"
        H["Role-based<br/>hasRole('ADMIN')"]
        I["Permission-based<br/>@PreAuthorize"]
        J["Resource-based<br/>@PostAuthorize"]
    end
```

## Role-Based Access Control (RBAC)

### Security Configuration

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity  // Enables @PreAuthorize, @Secured, @RolesAllowed
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/api/health").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .requestMatchers("/api/orders/**").hasAnyRole("USER", "ADMIN")
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtAuthenticationFilter(),
                UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}
```

### Method-Level Security

```java
@RestController
@RequestMapping("/api/orders")
@PreAuthorize("isAuthenticated()")  // Applied to all methods in class
public class OrderController {

    // Accessible by USER and ADMIN
    @GetMapping("/{id}")
    @PreAuthorize("hasRole('USER') or hasRole('ADMIN')")
    public ResponseEntity<OrderResponse> getOrder(@PathVariable UUID id) {
        // ...
    }

    // Only ADMIN can delete
    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<Void> deleteOrder(@PathVariable UUID id) {
        // ...
    }

    // Only ADMIN can access all orders
    @GetMapping
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<Page<OrderResponse>> getAllOrders(Pageable pageable) {
        // ...
    }
}
```

### @PreAuthorize with Custom Expressions

```java
@Service
public class OrderService {

    // Only the order owner or ADMIN can update
    @Transactional
    @PreAuthorize("@orderSecurity.canUpdate(#orderId, authentication)")
    public void updateOrderStatus(UUID orderId, String newStatus) {
        // Business logic
    }

    // SpEL lookup bean and call method
    @PreAuthorize("#email == authentication.principal.email or hasRole('ADMIN')")
    public List<Order> getOrdersForCustomer(String email) {
        return orderRepository.findByCustomerEmail(email);
    }
}

@Component("orderSecurity")
public class OrderSecurity {

    private final OrderRepository orderRepository;

    public boolean canUpdate(UUID orderId, Authentication authentication) {
        String userId = authentication.getName();
        boolean isAdmin = authentication.getAuthorities()
            .stream().anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));

        if (isAdmin) return true;

        Order order = orderRepository.findById(orderId).orElse(null);
        return order != null && order.getUserId().toString().equals(userId);
    }
}
```

### @PostAuthorize for Return Value Filtering

```java
// Only return the order if the authenticated user owns it
@GetMapping("/{id}")
@PostAuthorize("returnObject.body.userId == authentication.principal.userId or hasRole('ADMIN')")
public ResponseEntity<OrderDto> getOrder(@PathVariable UUID id) {
    // ...
}
```

## Permission-Based Access Control

### Custom Permissions

```java
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@PreAuthorize("hasAuthority('ORDER_VIEW')")
public @interface ViewOrder {}

@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@PreAuthorize("hasAuthority('ORDER_MANAGE')")
public @interface ManageOrder {}

// Usage
@GetMapping("/{id}")
@ViewOrder  // Requires ORDER_VIEW permission
public ResponseEntity<OrderDto> getOrder(@PathVariable UUID id) { }

// DELETE /api/orders/{id}
@DeleteMapping("/{id}")
@ManageOrder  // Requires ORDER_MANAGE permission
public ResponseEntity<Void> deleteOrder(@PathVariable UUID id) { }
```

### Permission Enum

```java
public enum Permission {
    ORDER_VIEW,
    ORDER_CREATE,
    ORDER_MANAGE,
    ORDER_DELETE,
    USER_VIEW,
    USER_MANAGE,
    ADMIN_ALL
}

public enum Role {
    ROLE_USER(Permission.ORDER_VIEW, Permission.ORDER_CREATE),
    ROLE_MANAGER(Permission.ORDER_VIEW, Permission.ORDER_CREATE,
                 Permission.ORDER_MANAGE, Permission.USER_VIEW),
    ROLE_ADMIN(Permission.values());

    private final Set<Permission> permissions;

    Role(Permission... permissions) {
        this.permissions = Set.of(permissions);
    }

    public Set<Permission> getPermissions() { return permissions; }
}
```

## Key Insight

> **Authorize at the method level with @PreAuthorize, not just at the URL level.** URL-level security can be bypassed if routes change. Method annotations ensure authorization is always enforced regardless of how the method is called.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| No authorization checks | Anyone can access any resource | Add @PreAuthorize |
| Trusting user ID from token without verification | User can access other users' data | Check ownership in service |
| Role checks without permission checks | Permissions can't be granular | Use permission-based access |
| Authorizing in controller only | Direct method calls bypass security | Authorize in service layer |
| Hardcoded role strings | Typos, no compile checking | Use constants or enums |

## Docs

- [Spring Security Authorization](https://docs.spring.io/spring-security/reference/servlet/authorization/index.html)
- [Spring @PreAuthorize](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)
- [Java Guides: Spring Security Architecture](https://github.com/mengty/mengt.github.io/blob/main/java-guides/spring-security/spring-security-architecture.md)
