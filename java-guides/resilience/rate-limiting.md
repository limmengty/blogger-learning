# Rate Limiting

## What It Does

Protects downstream services from being overwhelmed by too many requests. Clients exceeding their limit receive 429 Too Many Requests with a Retry-After header.

## Why It Matters

Without rate limiting:
- Traffic spike → downstream services overwhelmed → cascade failure
- One abusive client → all other clients degraded
- API costs explode unexpectedly

With rate limiting:
- Traffic spike → excess requests rejected with 429 → graceful degradation
- Fair access for all clients
- Predictable API costs

## Rate Limiting Algorithms

### Token Bucket

```java
@Service
public class TokenBucketRateLimiter {
    private final Map<String, Bucket> buckets = new ConcurrentHashMap<>();

    public TokenBucketRateLimiter() {
        // Cleanup stale entries periodically
        Executors.newSingleThreadScheduledExecutor()
            .scheduleAtFixedRate(() -> buckets.keySet().removeIf(k ->
                buckets.get(k).hasNoMetrics()), 1, 1, TimeUnit.HOURS);
    }

    public boolean allow(String clientId, int tokens) {
        Bucket bucket = buckets.computeIfAbsent(clientId, this::createBucket);
        return bucket.tryConsume(tokens);
    }

    private Bucket createBucket(String clientId) {
        // Refill: 100 requests per minute, burst of 20
        BucketConfiguration config = BucketConfiguration.builder()
            .addLimit(Bandwidth.classic(100, Refill.greedy(100, Duration.ofMinutes(1))))
            .addLimit(Bandwidth.classic(20, Refill.interval(20, Duration.ofSeconds(1))))
            .build();
        return Bucket.builder().addLimit(Bandwidth.classic(100,
            Refill.greedy(100, Duration.ofMinutes(1)))).build();
    }
}
```

### Sliding Window Log

```java
@Service
public class SlidingWindowRateLimiter {
    private final Map<String, TreeSet<Instant>> windows = new ConcurrentHashMap<>();
    private final int maxRequests;
    private final Duration window;

    public SlidingWindowRateLimiter(int maxRequests, Duration window) {
        this.maxRequests = maxRequests;
        this.window = window;
    }

    public boolean allow(String clientId) {
        Instant now = Instant.now();
        Instant cutoff = now.minus(window);

        TreeSet<Instant> timestamps = windows.computeIfAbsent(clientId, k -> new TreeSet<>());

        synchronized (timestamps) {
            // Remove expired entries
            timestamps.headSet(cutoff).clear();

            // Check limit
            if (timestamps.size() >= maxRequests) {
                return false;
            }

            timestamps.add(now);
            return true;
        }
    }
}
```

### Fixed Window Counter

```java
@Service
public class FixedWindowRateLimiter {
    private final Map<String, AtomicInteger> counts = new ConcurrentHashMap<>();
    private final Map<String, Instant> windows = new ConcurrentHashMap<>();
    private final int maxRequests;
    private final Duration window;

    public synchronized boolean allow(String clientId) {
        Instant now = Instant.now();
        Instant windowStart = now.minus(window);

        if (windows.get(clientId) == null || windows.get(clientId).isBefore(windowStart)) {
            // New window
            counts.put(clientId, new AtomicInteger(1));
            windows.put(clientId, now);
            return true;
        }

        return counts.get(clientId).incrementAndGet() <= maxRequests;
    }
}
```

## Spring Boot Rate Limiting with Bucket4j

```yaml
# application.yml
app:
  ratelimit:
    default-limit: 100
    window: PT1M   # 1 minute
```

```java
@Configuration
public class RateLimitingConfig {
    @Bean
    public FilterRegistrationBean<RateLimitFilter> rateLimitFilter(
            RateLimiterService rateLimiterService) {
        FilterRegistrationBean<RateLimitFilter> bean = new FilterRegistrationBean<>();
        bean.addUrlPatterns("/api/*");
        bean.setFilter(new RateLimitFilter(rateLimiterService));
        return bean;
    }
}

@Component
public class RateLimitFilter extends OncePerRequestFilter {
    private final RateLimiterService rateLimiterService;

    @Override
    protected void doFilterInternal(HttpServletRequest req,
                                    HttpServletResponse res,
                                    FilterChain chain)
            throws ServletException, IOException {

        String clientId = resolveClientId(req);
        long retryAfter = rateLimiterService.getRetryAfter(clientId);

        if (retryAfter > 0) {
            res.setStatus(429);
            res.setHeader("Retry-After", String.valueOf(retryAfter));
            res.getWriter().write("Rate limit exceeded. Retry after " + retryAfter + " seconds.");
            return;
        }

        chain.doFilter(req, res);
    }
}
```

## Client Identification

```java
private String resolveClientId(HttpServletRequest req) {
    // Priority: API Key > Client IP > Anonymous
    String apiKey = req.getHeader("X-API-Key");
    if (apiKey != null) {
        return "api-key:" + apiKey;
    }

    String tenantId = req.getHeader("X-Tenant-ID");
    if (tenantId != null) {
        return "tenant:" + tenantId;
    }

    return "ip:" + req.getRemoteAddr();
}
```

## Tiered Rate Limits

```java
@Service
public class TieredRateLimiter {
    private final Map<String, TierConfig> tiers = Map.of(
        "free", TierConfig.of(10, Duration.ofMinutes(1)),
        "pro", TierConfig.of(100, Duration.ofMinutes(1)),
        "enterprise", TierConfig.of(10000, Duration.ofMinutes(1))
    );

    public boolean allow(String clientId, String plan) {
        TierConfig config = tiers.getOrDefault(plan, tiers.get("free"));
        return rateLimiter.allow(clientId, config.maxRequests(), config.window());
    }
}
```

## Key Insight

> **Rate limiting protects the system; it's not punishment for users.** Rejecting excess requests with 429 + Retry-After is better than letting the system crash and returning 500 to everyone. Users can handle retries; system crashes affect all users.

## Comparison: Token Bucket vs Sliding Window vs Fixed Window

| Algorithm | Memory | Accuracy | Behavior |
|-----------|--------|----------|----------|
| Token Bucket | Low | Good | Allows bursts, smooth rate |
| Sliding Window | Medium | Precise | Tracks every request in window |
| Fixed Window | Low | Approximate | Simplest, slight boundary spike |

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Rate limiting after auth | Wasted auth computation | Rate limit at API gateway first |
| No Retry-After header | Clients don't know when to retry | Always include Retry-After |
| Same limit for all clients | Heavy users limited, light users unaffected | Tiered rate limits |
| Rate limit without monitoring | Can't see which clients hitting limits | Metrics per client + per endpoint |
