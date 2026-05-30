# Request Context Pattern

## What It Does

Propagates per-request data (tenant ID, user ID, language, correlation ID) through the call stack without explicit parameter passing, using `ThreadLocal` storage. A filter populates the context at request entry; services retrieve it anywhere in the call chain.

## When to Use

- Multi-tenant applications where tenant ID must be available at every service layer call
- Language/localization needed in deeply nested business logic
- Correlation IDs for distributed tracing across service calls
- Security context (user ID, roles) accessible without passing it through every method signature

## Why It Matters

Passing context through every method signature pollutes APIs and is error-prone. Request context makes tenant ID, user ID, and correlation ID available everywhere without explicit DI or parameter passing.

## Implementation

```java
// Context holder — ThreadLocal storage
public class StoreContext {
    private static final ThreadLocal<StoreContext> CONTEXT = new ThreadLocal<>();

    String language;
    UUID channelId;
    String userId;
    String correlationId;

    // Builder for construction
    public static Builder builder() { return new Builder(); }

    public static void set(StoreContext ctx) { CONTEXT.set(ctx); }
    public static StoreContext get() { return CONTEXT.get(); }
    public static void clear() { CONTEXT.remove(); }

    // Builder pattern
    public static class Builder {
        String language;
        UUID channelId;
        String userId;
        String correlationId;

        public Builder language(String v) { this.language = v; return this; }
        public Builder channelId(UUID v) { this.channelId = v; return this; }
        public Builder userId(String v) { this.userId = v; return this; }
        public Builder correlationId(String v) { this.correlationId = v; return this; }
        public StoreContext build() { return new StoreContext(this); }
    }
}
```

```java
// Filter populates context on every request
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class StoreContextFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req,
                                    HttpServletResponse res,
                                    FilterChain chain)
            throws ServletException, IOException {

        StoreContext ctx = StoreContext.builder()
            .language(req.getHeader("Accept-Language"))
            .channelId(parseChannelId(req))
            .userIdextractUserId(req))
            .correlationId(req.getHeader("X-Correlation-ID"))
            .build();

        StoreContext.set(ctx);
        try {
            chain.doFilter(req, res);
        } finally {
            StoreContext.clear();  // Critical — prevent memory leaks
        }
    }
}
```

## Usage in Business Logic

```java
// Deep in service layer — no explicit parameter passing
@Service
public class ProductService {
    public ProductDTO findBySlug(String slug) {
        StoreContext ctx = StoreContext.get();
        UUID channelId = ctx.channelId();  // Available without passing it

        return productRepository.findByChannelAndSlug(channelId, slug)
            .map(mapper::toDTO)
            .orElseThrow(() -> new ProductNotFoundException(slug));
    }
}
```

## Correlation ID for Logging

```java
// MDC integration — include in log patterns
@Component
public class CorrelationIdFilter extends OncePerRequestFilter {
    public static final String CORRELATION_ID_HEADER = "X-Correlation-ID";

    @Override
    protected void doFilterInternal(HttpServletRequest req,
                                    HttpServletResponse res,
                                    FilterChain chain) {
        String correlationId = req.getHeader(CORRELATION_ID_HEADER);
        if (correlationId == null) {
            correlationId = UUID.randomUUID().toString();
        }

        MDC.put("correlationId", correlationId);  // Log pattern includes this
        try {
            chain.doFilter(req, res);
        } finally {
            MDC.clear();
        }
    }
}
```

## Key Insight

> ThreadLocal context is request-scoped — always clear in a `finally` block to prevent memory leaks from thread pools.

## Comparison: ThreadLocal vs Spring's RequestContextHolder

| Aspect | Custom ThreadLocal | RequestContextHolder |
|--------|-------------------|---------------------|
| Control | Full control over lifecycle | Spring-managed |
| Lifecycle callback | Must manually `clear()` | Handled by Spring |
| Multi-tenant | Easy to extend | Works but generic |
| Testing | Must mock manually | `RequestContextHolder.setRequestAttributes()` |

## Pitfalls

| Pitfall | Problem | Solution |
|---------|---------|---------|
| Not cleared on exception | Thread returns to pool with stale context | Always use `try/finally` to `clear()` |
| Thread pool reuse | Previous request's context leaks | Filter at highest precedence + `finally` clear |
| Async execution | ThreadLocal not propagated to async threads | Use `InheritableThreadLocal` or pass context explicitly |
| Testing | Hard to mock context | Create test utility `StoreContext.set(testCtx)` in `@BeforeEach` |

## Best Practice: High Precedence Filter

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)  // Ensures context set before any other filter
public class StoreContextFilter extends OncePerRequestFilter { ... }
```

## Request Context + Multi-Tenant Example

```java
// In repository — automatically filters by tenant
@Repository
public interface ProductRepository extends JpaRepository<Product, UUID> {
    default List<Product> findAllAvailable() {
        UUID channelId = StoreContext.get().channelId();
        return findByChannelIdAndDeletedAtIsNull(channelId);
    }
}
```
