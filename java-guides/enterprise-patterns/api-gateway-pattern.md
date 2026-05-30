# API Gateway Pattern

## What It Does

Single entry point for all client requests. Handles cross-cutting concerns (auth, rate limiting, routing, aggregation) without embedding them in each microservice.

## Why It Matters

Without a gateway, cross-cutting concerns scatter across services:

```mermaid
flowchart TB
    subgraph WithoutGW["X Without Gateway (Duplicated)"]
        C[Client]
        SA[Service A]
        SB[Service B]
        SC[Service C]
        C --> SA
        C --> SB
        C --> SC
        SA -.->|auth| A1[Auth Logic]
        SA -.->|rate| R1[Rate Limit]
        SB -.->|auth| A2[Auth Logic]
        SB -.->|rate| R2[Rate Limit]
        SC -.->|auth| A3[Auth Logic]
        SC -.->|rate| R3[Rate Limit]
    end

    subgraph WithGW["Check With Gateway (Centralized)"]
        C2[Client]
        GW[API Gateway]
        A[Auth]
        RL[Rate Limit]
        RT[Route]
        SA2[Service A]
        SB2[Service B]
        SC2[Service C]
        C2 --> GW
        GW --> A --> RL --> RT
        RT --> SA2
        RT --> SB2
        RT --> SC2
    end

    WithoutGW --> WithGW

    style WithoutGW fill:#ffcdd2
    style WithGW fill:#c8e6c9
```

## Spring Cloud Gateway Implementation

### Route Configuration

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/orders/**
          filters:
            - StripAuth=0
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 100
                redis-rate-limiter.burstCapacity: 200

        - id: product-service
          uri: lb://product-service
          predicates:
            - Path=/api/products/**
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 500
                redis-rate-limiter.burstCapacity: 1000
```

### Java DSL Route Definition

```java
@Configuration
public class GatewayConfig {
    @Bean
    public RouteLocator customRouteLocator(RouteLocatorBuilder builder) {
        return builder.routes()
            .route("order-service", r -> r
                .path("/api/orders/**")
                .filters(f -> f
                    .stripPrefix(0)
                    .addRequestHeader("X-Gateway", "order-gateway")
                    .circuitBreaker(c -> c
                        .setName("orderCircuit")
                        .setFallbackUri("forward:/fallback/orders")))
                .uri("lb://order-service"))
            .route("product-service", r -> r
                .path("/api/products/**")
                .filters(f -> f
                    .addRequestHeader("X-Gateway", "product-gateway")
                    .rateLimiter(r -> r
                        .setRateLimiter(redisRateLimiter)))
                .uri("lb://product-service"))
            .build();
    }
}
```

## Authentication at Gateway

```java
@Configuration
public class GatewayAuthConfig {
    @Bean
    public SecurityFilterChain gatewaySecurity(HttpSecurity http) {
        return http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health", "/health").permitAll()
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated())
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())))
            .build();
    }
}

// JWT claims propagation to downstream services
@Configuration
public class JwtPropagationFilter {
    @Bean
    public GlobalFilter jwtPropagationFilter() {
        return (exchange, chain) -> {
            String auth = exchange.getRequest().getHeaders().getFirst("Authorization");
            if (auth != null) {
                exchange.getRequest().mutate()
                    .header("X-User-Id", extractClaim(auth, "sub"))
                    .header("X-Tenant-Id", extractClaim(auth, "tenant_id"))
                    .build();
            }
            return chain.filter(exchange);
        };
    }
}
```

## Request Aggregation

```java
@RestController
@RequestMapping("/gateway/product-dashboard")
public class ProductDashboardGateway {
    private final WebClient webClient;

    @GetMapping("/{productId}")
    public Mono<ProductDashboard> getDashboard(@PathVariable UUID productId) {
        Mono<ProductDTO> productMono = webClient.get()
            .uri("http://product-service/api/products/{id}", productId)
            .retrieve().bodyToMono(ProductDTO.class);

        Mono<InventoryDTO> inventoryMono = webClient.get()
            .uri("http://inventory-service/api/stock/{id}", productId)
            .retrieve().bodyToMono(InventoryDTO.class);

        Mono<List<ReviewDTO>> reviewsMono = webClient.get()
            .uri("http://review-service/api/products/{id}/reviews", productId)
            .retrieve().bodyToMono(new ParameterizedTypeReference<List<ReviewDTO>>() {});

        return Mono.zip(productMono, inventoryMono, reviewsMono)
            .map(tuple -> new ProductDashboard(tuple.getT1(), tuple.getT2(), tuple.getT3()));
    }
}
```

## Circuit Breaker at Gateway

```java
@Configuration
public class GatewayCircuitBreakerConfig {
    @Bean
    public CircuitBreakerFactory circuitBreakerFactory() {
        SpringCloudCircuitBreakerFactory factory = new SpringCloudCircuitBreakerFactory(
            new Resilience4JConfigurationFactory());
        factory.configureDefault(id -> Resilience4JConfigBuilder
            .defaultConfig(id)
            .circuitBreaker("gateway")
            .build());
        return factory;
    }
}

@RestController
@RequestMapping("/fallback")
public class GatewayFallbackController {
    @GetMapping("/orders/{id}")
    public ResponseEntity<?> orderFallback(@PathVariable UUID id) {
        return ResponseEntity.ok()
            .body(Map.of(
                "orderId", id,
                "status", "UNAVAILABLE",
                "message", "Order service temporarily unavailable"
            ));
    }
}
```

## Key Insight

> **Gateway is for network boundary concerns, not business logic.** Auth, rate limiting, routing, protocol translation belong at the gateway. Business logic (order validation, inventory check) belongs in the services. If your gateway has business rules, it has grown beyond its role.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Gateway handles business logic | Gateway becomes bottleneck, hard to test | Keep gateway thin, business logic in services |
| No circuit breaker at gateway | Gateway passes traffic to failing downstream | Always add circuit breaker for downstream calls |
| Gateway is single point of failure | Gateway down → all services unreachable | Deploy multiple gateway instances, load balance |
| Gateway routes not monitored | Don't know which routes are slow/failing | Log route timing, alert on high latency |
