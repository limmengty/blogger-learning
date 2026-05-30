# Rate Limiting in API Design

## What It Does

Rate limiting controls how many requests a client can make in a given time window. When exceeded, the server returns 429 Too Many Requests with a Retry-After header telling the client when to retry.

## Rate Limiting Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant F as Rate Limit Filter
    participant R as Redis

    Note over C,F: 1st request (token bucket: 100/min)
    C->>F: GET /api/orders
    F->>R: DECR client:abc:minute
    R-->>F: 99 remaining
    F->>F: Allow
    F-->>C: 200 OK<br/>X-RateLimit-Remaining: 99

    Note over C,F: 100th request
    C->>F: GET /api/orders
    F->>R: DECR client:abc:minute
    R-->>F: 0 remaining
    F->>F: Allow (bucket exhausted now)
    F-->>C: 200 OK<br/>X-RateLimit-Remaining: 0

    Note over C,F: 101st request
    C->>F: GET /api/orders
    F->>R: DECR client:abc:minute
    R-->>F: -1
    F->>F: Reject
    F-->>C: 429 Too Many Requests<br/>Retry-After: 30
```

## Token Bucket Implementation

```java
@Service
public class TokenBucketRateLimiter {

    private final RedisTemplate<String, String> redis;
    private final int maxTokens;
    private final Duration refillDuration;

    public TokenBucketRateLimiter(RedisTemplate<String, String> redis) {
        this.redis = redis;
        this.maxTokens = 100;
        this.refillDuration = Duration.ofMinutes(1);
    }

    public RateLimitResult tryConsume(String clientId, int tokens) {
        String key = "ratelimit:" + clientId;
        long now = Instant.now().toEpochMilli();

        // Lua script for atomic token bucket
        String script = """
            local key = KEYS[1]
            local max_tokens = tonumber(ARGV[1])
            local refill_ms = tonumber(ARGV[2])
            local now = tonumber(ARGV[3])
            local requested = tonumber(ARGV[4])

            local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
            local tokens = tonumber(bucket[1])
            local last_refill = tonumber(bucket[2])

            if tokens == nil then
                tokens = max_tokens
                last_refill = now
            end

            -- Refill tokens
            local elapsed = now - last_refill
            local refill = math.floor(elapsed / refill_ms * max_tokens)
            tokens = math.min(max_tokens, tokens + refill)
            last_refill = now

            if tokens >= requested then
                tokens = tokens - requested
                redis.call('HMSET', key, 'tokens', tokens, 'last_refill', last_refill)
                redis.call('EXPIRE', key, 120)
                return {1, tokens, 0}
            else
                local retry_after = math.ceil((requested - tokens) * refill_ms / max_tokens / 1000)
                return {0, tokens, retry_after}
            end
            """;

        ExecutionResult result = redis.execute(
            new DefaultRedisScript<>(script, ArrayList.class),
            List.of(key),
            maxTokens,
            refillDuration.toMillis(),
            now,
            tokens
        );

        List<?> list = (List<?>) result.get(0);
        boolean allowed = ((Number) list.get(0)).intValue() == 1;
        int remaining = ((Number) list.get(1)).intValue();
        int retryAfter = ((Number) list.get(2)).intValue();

        return new RateLimitResult(allowed, remaining, retryAfter);
    }

    public record RateLimitResult(boolean allowed, int remaining, int retryAfterSeconds) {}
}
```

## Rate Limit Filter

```java
@Component
public class RateLimitFilter extends OncePerRequestFilter {

    private final TokenBucketRateLimiter rateLimiter;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        String clientId = extractClientId(request);  // API key, user ID, or IP

        RateLimitResult result = rateLimiter.tryConsume(clientId, 1);

        response.setHeader("X-RateLimit-Remaining", String.valueOf(result.remaining()));

        if (!result.allowed()) {
            response.setHeader("Retry-After", String.valueOf(result.retryAfterSeconds()));
            response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            response.setContentType("application/json");
            response.getWriter().write("""
                {"code":"RATE_LIMIT_EXCEEDED","message":"Too many requests","retryAfter":%d}
                """.formatted(result.retryAfterSeconds()));
            return;
        }

        filterChain.doFilter(request, response);
    }

    private String extractClientId(HttpServletRequest request) {
        // API key from header
        String apiKey = request.getHeader("X-API-Key");
        if (apiKey != null) return "apikey:" + apiKey;

        // Or user ID from auth context
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth != null && auth.isAuthenticated()) {
            return "user:" + auth.getName();
        }

        // Fall back to IP
        return "ip:" + request.getRemoteAddr();
    }
}
```

## Different Limits Per Tier

```java
@Configuration
public class RateLimitConfig {

    public enum Tier {
        FREE(60, Duration.ofMinutes(1)),      // 60 req/min
        BASIC(1000, Duration.ofMinutes(1)),   // 1000 req/min
        PREMIUM(10000, Duration.ofMinutes(1)), // 10000 req/min
        ENTERPRISE(Integer.MAX_VALUE, Duration.ofMinutes(1)); // Unlimited

        private final int requests;
        private final Duration window;

        Tier(int requests, Duration window) {
            this.requests = requests;
            this.window = window;
        }
    }

    public RateLimitConfig(@Value("${rate-limit.tier:FREE}") String tier) {
        // Configure based on tier from config
    }
}
```

## Key Insight

> **Return 429 with Retry-After, not 403.** 429 explicitly tells the client they can retry after a specific time. 403 says they never can. Use X-RateLimit-Remaining in every response so clients know how much budget they have left.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Dropping requests instead of 429 | Client doesn't know to retry | Return 429 + Retry-After |
| No Retry-After header | Client doesn't know when to retry | Always include Retry-After |
| Rate limiting without per-client tracking | One abusive client affects all | Extract client ID (API key, user ID, IP) |
| Limiting by IP behind NAT | All users same IP get throttled | Use API key or auth ID |
| No burst allowance | API unusable even briefly | Token bucket with burst capacity |

## Docs

- [REST Rate Limiting](https://docs.microsoft.com/en-us/azure/architecture/patterns/rate-limiting)
- [IETF Rate Limiting Header](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)
- [Java Guides: Rate Limiting](https://github.com/mengty/mengt.github.io/blob/main/java-guides/resilience/rate-limiting.md)
