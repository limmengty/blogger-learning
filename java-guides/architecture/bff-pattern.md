# BFF Pattern (Backend for Frontend)

## What It Does

A dedicated API layer per frontend client (mobile, web, third-party) that aggregates data from multiple backend services into a format optimized for that specific client's needs.

## When to Use

- Mobile app has different data requirements than web (mobile = smaller payloads, fewer fields)
- Multiple client versions need different response shapes
- Third-party developers need stable API while internal services change
- Client-specific authentication (mobile uses OAuth PKCE, web uses sessions)

## Why It Matters

Without BFF, either:
1. **Backend serves all clients** → bloated responses, version coupling, fast/powerful clients penalized
2. **Backend-for-each-service** → client aggregator code scattered, duplication

```mermaid
flowchart TB
    subgraph WithoutBFF["X Without BFF (Coupled)"]
        M["[Mobile App]"]
        W["[Web App]"]
        T["[3rd Party]"]
        PS["ProductService<br/>(one-size-fits-all)"]
        M --> PS
        W --> PS
        T --> PS
    end

    subgraph WithBFF["Check With BFF (Decoupled)"]
        MBFF["MobileBFF<br/>/mobile-api/products"]
        WBFF["WebBFF<br/>/web-api/products"]
        PBFF["PartnerBFF<br/>/partners-api/products"]
        PS2["ProductService"]
        IS["InventoryService"]
        CRS["PriceService"]
        MBFF --> PS2
        MBFF --> IS
        WBFF --> PS2
        WBFF --> IS
        WBFF --> CRS
        PBFF --> PS2
    end

    WithoutBFF --> WithBFF

    style WithoutBFF fill:#ffcdd2
    style WithBFF fill:#c8e6c9
```

## Implementation

### BFF Service Structure

```java
@RestController
@RequestMapping("/mobile/v1")
@Profile("mobile")
public class MobileBFFController {
    private final ProductClient productClient;
    private final InventoryClient inventoryClient;

    @GetMapping("/products/{id}")
    public MobileProductDetail getProduct(@PathVariable UUID id) {
        // Parallel fetch to minimize latency
        CompletableFuture<ProductDTO> productFuture =
            CompletableFuture.supplyAsync(() -> productClient.get(id));
        CompletableFuture<StockDTO> stockFuture =
            CompletableFuture.supplyAsync(() -> inventoryClient.getStock(id));

        CompletableFuture.allOf(productFuture, stockFuture).join();

        return new MobileProductDetail(
            productFuture.join().getId(),
            productFuture.join().getName(),
            productFuture.join().getImageUrl(),       // Only fields mobile needs
            stockFuture.join().isAvailable(),
            stockFuture.join().getQuantity()
        );
    }
}
```

### Web BFF — Richer Response

```java
@RestController
@RequestMapping("/web/v1")
@Profile("web")
public class WebBFFController {
    private final ProductClient productClient;
    private final InventoryClient inventoryClient;
    private final PriceClient priceClient;
    private final ReviewClient reviewClient;

    @GetMapping("/products/{id}")
    public WebProductDetail getProduct(@PathVariable UUID id) {
        // Fetch all data for web (richer client)
        ProductDTO product = productClient.get(id);
        StockDTO stock = inventoryClient.getStock(id);
        PriceDTO price = priceClient.getPrice(id);
        List<ReviewDTO> reviews = reviewClient.getReviews(id);

        return new WebProductDetail(
            product.getId(),
            product.getName(),
            product.getDescription(),
            product.getSpecifications(),     // Web gets full specs
            product.getImages(),              // All images
            price.getCurrentPrice(),
            price.getOriginalPrice(),
            price.getDiscount(),
            stock.getQuantity(),
            reviews                 // Web gets reviews too
        );
    }
}
```

### Partner/Third-Party BFF — Stable Contract

```java
@RestController
@RequestMapping("/partners/v1")
@Profile("partners")
public class PartnerBFFController {
    private final ProductClient productClient;

    @GetMapping("/products")
    public PartnerProductListResponse listProducts(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "50") int limit,
            @RequestParam(required = false) String category,
            @RequestParam(required = false) String status) {

        // Stable contract: never break Partners even when internal API changes
        ProductListResponse products = productClient.list(page, limit, category, status);

        return new PartnerProductListResponse(
            products.getItems().stream()
                .map(p -> new PartnerProduct(
                    p.getSku(),           // Partners rely on SKU
                    p.getName(),
                    p.getPartnerPrice(),
                    p.isActive()
                ))
                .toList(),
            products.getTotalCount(),
            products.getHasMore()
        );
    }
}
```

## Shared vs Individual APIs

| Aspect | Shared BFF | Separate BFFs per Client |
|--------|-----------|-------------------------|
| Code reuse | High | Low (some duplication) |
| Deployment coupling | Client features coupled | Independent release |
| Performance | Good (shared caching) | Optimal per-client |
| Maintenance | Centralized | Multiple teams |
| Use when | Few clients, similar needs | Many clients, diverging needs |

## Cross-Cutting Concerns (Rate Limiting, Auth)

```java
// BFF sits in front of auth + rate limiting
@Configuration
public class BFFSecurityConfig {
    @Bean
    public SecurityFilterChain mobileBffFilterChain(HttpSecurity http) throws Exception {
        return http
            .securityMatcher("/mobile/**")
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/mobile/auth/**").permitAll()
                .anyRequest().authenticated())
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .jwtAuthenticationConverter(mobileJwtConverter())))
            .rateLimiting(r -> r
                .addPolicy("mobile", Policy.rateLimiting()
                    . permitsPerSecond(100)
                    .forEndpoints(PathRequestMatchers.toPattern("/mobile/**"))))
            .build();
    }
}
```

## Key Insight

> **BFF returns what the client needs, not what the service provides.** Mobile BFF collapses fields, webs returns rich data, Partner BFF maintains stable external contract. The backend services don't need to know which client is calling.

## When NOT to Use BFF

- Only one client type (simplicity over optimization)
- Clients are very similar in data needs
- Team structure doesn't support multiple BFF services
- Resources don't justify multiple deployments

## Anti-Pattern: BFF Becoming God Service

| Anti-Pattern | Problem | Correct Approach |
|-------------|---------|-----------------|
| BFF has business logic | Becomes deduplication target for everything | Keep business logic in domain services; BFF only aggregates |
| Versioned BFF for each client | Proliferation of near-identical services | Consolidate if differences are small |
| BFF has database access | Mixes presentation with data | BFF should call other services, not DB directly |
