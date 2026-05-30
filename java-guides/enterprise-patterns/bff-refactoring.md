# BFF Refactoring Pattern

## What It Does

Backend-for-Frontend (BFF) creates separate API layers per frontend client (web, mobile, third-party), aggregating internal services into client-optimized responses. Reduces client complexity and enables frontend-specific optimization.

## Why It Matters

Single API for multiple clients leads to problems:

```
Problem: One API trying to serve all clients
REST API → Returns generic data
         → Web needs 50 fields, mobile needs 5
         → Mobile downloads 45 unnecessary fields
         → Web gets field A and B mixed together, needs separate calls

Solution: BFF per client
Order BFF (for Web)    → Aggregates orders + products + reviews, optimized for web
Order BFF (for Mobile) → Returns minimal fields, compressed responses
Order BFF (for 3rd Party) → Stable API, versioning, rate limiting
```

## BFF Implementation

```java
@Service
public class WebBFFService {
    private final WebClient webClient;
    private final ProductService productService;
    private final ReviewService reviewService;

    public Mono<WebOrderDetail> getWebOrderDetail(UUID orderId) {
        return Mono.zip(
            orderService.getOrder(orderId),           // Full order
            productService.getProducts(orderId),       // Full products
            reviewService.getReviews(orderId)          // All reviews
        ).map(tuple -> new WebOrderDetail(            // Optimized for web
            tuple.getT1(),
            tuple.getT2(),
            tuple.getT3(),
            enrichWithRecommendations(tuple.getT1())
        ));
    }
}

@Service
public class MobileBFFService {
    public Mono<MobileOrderDetail> getMobileOrderDetail(UUID orderId) {
        return orderService.getOrderMinimal(orderId)  // Minimal fields only
            .map(this::toMobileDTO);                 // Compressed, mobile-friendly
    }
}
```

## GraphQL Federation (Alternative)

```java
// GraphQL Federation: Different approach, same goal
// Single GraphQL layer, client requests specific fields
@Service
public class ProductGraphQLService {
    @Query
    public Product product(@Arg UUID id) {
        return productRepository.findById(id);
    }

    @Field
    public String getName() {
        return product.getName();  // Client specifies which fields
    }

    @Field
    public String getDescription() {
        return product.getDescription();
    }
}

// Mobile query:
// { product(id: "123") { name } }
// Web query:
// { product(id: "123") { name, description, reviews { ... }, related { ... } } }
```

## Key Insight

> BFF is ideal when different clients have significantly different data needs, API versions, or security requirements. For similar clients, a well-designed REST API with field filtering may be simpler. GraphQL/Federation is an alternative that puts field selection in the client's hands.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| BFF with business logic | Logic duplication | Keep BFF as aggregator only |
| Too many BFFs | Maintenance burden | Consolidate similar clients |
| No versioning strategy | Client breakage | Version BFF separately |
| BFF as data warehouse | Performance issues | Use CQRS for reporting |
