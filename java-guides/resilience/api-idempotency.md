# API Idempotency

## What It Does

Ensures that retrying the same operation multiple times produces the same result without side effects. Critical for:
- Payment processing
- Order creation
- Any state-mutating API call over an unreliable network

## Why It Matters

HTTP calls are not guaranteed to be executed exactly once. Due to network timeouts, clients may retry:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: Request (timeout)
    S-->>C: Response lost X
    C->>S: Retry
    S->>S: Duplicate execution Warning

    Note over C,S: Without idempotency = double charges, duplicate orders
```

## Idempotency Key Design

```mermaid
flowchart TB
    Start[Client generates<br/>unique idempotency key] --> Req[Send request +<br/>Idempotency-Key: <uuid>]
    Req --> Check{"Have I seen<br/>this key?"}
    Check -->|Yes| Cached[Return cached<br/>original response]
    Check -->|No| Process[Process request,<br/>store result]
    Process --> Cached

    style Cached fill:#c8e6c9
    style Process fill:#e3f2fd
```

## Implementation

### Idempotency Filter

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class IdempotencyFilter extends OncePerRequestFilter {
    private final IdempotencyStore idempotencyStore;

    @Override
    protected void doFilterInternal(HttpServletRequest req,
                                    HttpServletResponse res,
                                    FilterChain chain)
            throws ServletException, IOException {

        String idempotencyKey = req.getHeader("Idempotency-Key");
        if (idempotencyKey == null) {
            res.sendError(HttpServletResponse.SC_BAD_REQUEST,
                "Missing Idempotency-Key header");
            return;
        }

        if (!idempotencyKey.matches("[a-zA-Z0-9-]{16,64}")) {
            res.sendError(HttpServletResponse.SC_BAD_REQUEST,
                "Invalid Idempotency-Key format");
            return;
        }

        // Try to acquire lock for this key (prevent concurrent processing)
        Optional<String> lock = idempotencyStore.tryAcquireLock(idempotencyKey);
        if (lock.isEmpty()) {
            res.setStatus(423); // Locked — another request with same key in progress
            return;
        }

        // Check if already processed
        Optional<IdempotentResponse> cached = idempotencyStore.get(idempotencyKey);
        if (cached.isPresent()) {
            res.setStatus(HttpServletResponse.SC_OK);
            writeResponse(res, cached.get());
            return;
        }

        // Store key as "processing" (for case where we want to detect concurrent)
        idempotencyStore.putProcessing(idempotencyKey);

        // Continue to controller, wrap response to capture it
        chain.doFilter(req, new IdempotencyResponseWrapper(res, idempotencyKey, idempotencyStore));

        // After chain: store result
        // (wrapper handles this in committed callback)
    }
}
```

### Response Wrapper Captures Controller Response

```java
public class IdempotencyResponseWrapper extends HttpServletResponseWrapper {
    private final String idempotencyKey;
    private final IdempotencyStore idempotencyStore;
    private ByteArrayOutputStream capture;

    public IdempotencyResponseWrapper(HttpServletResponse delegate,
                                      String idempotencyKey,
                                      IdempotencyStore idempotencyStore) {
        super(delegate);
        this.idempotencyKey = idempotencyKey;
        this.idempotencyStore = idempotencyStore;
        this.capture = new ByteArrayOutputStream();
    }

    @Override
    public PrintWriter getWriter() {
        return new PrintWriter(new OutputStreamWriter(capture, getCharacterEncoding()));
    }

    @Override
    public ServletOutputStream getOutputStream() {
        return new ServletOutputStream() {
            private final ByteArrayOutputStream baos = new ByteArrayOutputStream();

            @Override
            public void write(int b) { baos.write(b); }
            @Override
            public void flush() throws IOException {
                baos.flush();
                super.write(baos.toByteArray());
                super.flush();
            }

            public byte[] getCaptured() { return baos.toByteArray(); }
        };
    }

    @Override
    public void setStatus(int sc) {
        super.setStatus(sc);
        captureResponse(sc, null);
    }

    @Override
    public void setStatus(int sc, String sm) {
        super.setStatus(sc, sm);
        captureResponse(sc, sm);
    }

    @Override
    public void sendError(int sc) throws IOException {
        super.sendError(sc);
        captureResponse(sc, null);
    }

    @Override
    public void sendError(int sc, String msg) throws IOException {
        super.sendError(sc, msg);
        captureResponse(sc, msg);
    }

    @Override
    public void reset() {
        super.reset();
        capture.reset();
    }

    private void captureResponse(int status, String message) {
        // Store only after commit (exception or successful)
        if (capture != null) {
            idempotencyStore.putCompleted(idempotencyKey,
                new IdempotentResponse(status, capture.toByteArray(), message));
            capture = null; // prevent double store
        }
    }
}
```

### Idempotency Store (Redis)

```java
@Service
@Slf4j
public class RedisIdempotencyStore implements IdempotencyStore {
    private final RedisTemplate<String, Object> redis;
    private final Duration TTL = Duration.ofHours(24);

    @Override
    public Optional<String> tryAcquireLock(String key) {
        String lockKey = "idempotency:lock:" + key;
        Boolean acquired = redis.opsForValue()
            .setIfAbsent(lockKey, "processing", Duration.ofSeconds(10));
        return Boolean.TRUE.equals(acquired) ? Optional.of(lockKey) : Optional.empty();
    }

    @Override
    public Optional<IdempotentResponse> get(String key) {
        String dataKey = "idempotency:data:" + key;
        Object value - redis.opsForValue().get(dataKey);
        return Optional.ofNullable(value)
            .filter(IdempotentResponse.class::isInstance)
            .map(IdempotentResponse.class::cast);
    }

    @Override
    public void putProcessing(String key) {
        String lockKey = "idempotency:lock:" + key;
        redis.opsForValue().set(lockKey, "processing", Duration.ofSeconds(30));
    }

    @Override
    public void putCompleted(String key, IdempotentResponse response) {
        String dataKey = "idempotency:data:" + key;
        redis.opsForValue().set(dataKey, response, TTL);
        // Release processing lock
        redis.delete("idempotency:lock:" + key);
    }
}
```

### Controller (Simple Form)

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    private final OrderService orderService;

    @PostMapping
    public ResponseEntity<OrderDTO> createOrder(
            @RequestBody @Valid CreateOrderRequest request,
            @RequestHeader("Idempotency-Key") String idempotencyKey) {
        OrderDTO order = orderService.createOrder(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(order);
    }
}
```

## Idempotency Key Header Standards

```
Private-Token: x-idempotency-key  (old/Akamai)
Standard:       Idempotency-Key (IETF draft)
```

## What Can Be Idempotent?

| Operation | Safe Retries? | Idempotency Strategy |
|-----------|---------------|---------------------|
| GET /orders | Check Yes | No key needed (read-only) |
| POST /orders | X No | POST /orders with Idempotency-Key: UUID |
| PUT /orders/{id} | Warning Conditional | PUT with same key + ETag |
| DELETE /orders/{id} | Warning Conditional | Use last-modified-based conditional |
| Payment charge | X No | POST /payments + Idempotency-Key |

## Return Cached vs Replay

Cached approach is simplest: _store original response_, return it on duplicate. Works for any operation.

Replay approach (return result plus reprocess the intent) is harder because:
- Some operations aren't fully deterministic (timestamps, generated IDs)
- Replay requires understanding the business logic

**Cache original response** is the standard approach.

## Key Insight

> **Idempotency key must be opaque to server.** Client chooses a UUID per logical operation. Server only stores `(key → response)`. If two identical keys arrive, server serves cached response — doesn't re-execute.

## Stale Key Cleanup

```java
@Scheduled(cron = "0 0 3 * * *")  // Nightly at 3am
public void cleanupExpiredKeys() {
    // Redis TTL handles this automatically if set on insert
    // Additional cleanup for DB-backed implementation:
    int deleted = idempotencyRepository.deleteOlderThan(Instant.now().minus(Duration.ofDays(7)));
    log.info("Cleaned up {} expired idempotency records", deleted);
}
```

## Comparison: Idempotency vs Deduplication

| Aspect | Idempotency (API) | Deduplication |
|-------|------------------|--------------|
| Scope | Per-client logical operation | Per-server event |
| Mechanism | Key → Cache | Unique constraint in DB |
| Typical use | REST API retries | Consumer-side duplicate filtering |
| Guarantees | Same client retries | Any client, any retry |
