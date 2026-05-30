# Idempotency in API Design

## What It Does

An idempotent operation produces the same result regardless of how many times it executes. POST requests are not idempotent — retrying a payment twice should not charge twice. Idempotency keys let clients safely retry requests.

## Idempotency in REST

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    Note over C,S: Client generates idempotency key, sends with request
    C->>S: POST /api/payments<br/>Idempotency-Key: abc-123<br/>{amount: 99.99}
    S->>S: Check idempotency store
    S-->>S: New key → process payment
    S-->>C: 201 Created<br/>Payment ID: pay-789

    Note over C,S: Client retries (network error, timeout)
    C->>S: POST /api/payments<br/>Idempotency-Key: abc-123<br/>{amount: 99.99}
    S->>S: Key exists → return cached response
    S-->>C: 201 Created<br/>Payment ID: pay-789<br/>X-Idempotent-Replayed: true

    Note over C,S: Different key = different payment
    C->>S: POST /api/payments<br/>Idempotency-Key: def-456<br/>{amount: 99.99}
    S->>S: New key → process new payment
    S-->>C: 201 Created<br/>Payment ID: pay-790
```

| Method | Idempotent? | Safe to Retry? |
|---|---|---|
| GET | Yes | Yes |
| PUT | Yes (if same data) | Yes |
| DELETE | Yes | Yes |
| PATCH | No (usually) | Only with idempotency key |
| POST | No | Only with idempotency key |

## Idempotency Key Implementation

```java
@Service
public class IdempotencyService {

    private final Map<String, IdempotencyRecord> store = new ConcurrentHashMap<>();
    private final Duration ttl = Duration.ofHours(24);

    public Optional<IdempotencyRecord> get(String key) {
        IdempotencyRecord record = store.get(key);
        if (record == null) return Optional.empty();
        if (Instant.now().isAfter(record.expiresAt())) {
            store.remove(key);
            return Optional.empty();
        }
        return Optional.of(record);
    }

    public void put(String key, Object response, HttpStatus status) {
        store.put(key, new IdempotencyRecord(response, status, Instant.now().plus(ttl)));
    }

    public record IdempotencyRecord(Object response, HttpStatus status, Instant expiresAt) {}
}
```

```java
@RestController
@RequestMapping("/api/payments")
public class PaymentController {

    private final PaymentService paymentService;
    private final IdempotencyService idempotencyService;

    @PostMapping
    public ResponseEntity<PaymentResponse> createPayment(
            @RequestHeader("Idempotency-Key") String idempotencyKey,
            @Valid @RequestBody CreatePaymentRequest request) {

        // Check for existing request with this key
        return idempotencyService.get(idempotencyKey)
            .map(record -> {
                // Return cached response
                return ResponseEntity.status(record.status())
                    .header("X-Idempotent-Replayed", "true")
                    .body((PaymentResponse) record.response());
            })
            .orElseGet(() -> {
                // Process new payment
                PaymentResponse response = paymentService.charge(request);
                idempotencyService.put(idempotencyKey, response, HttpStatus.CREATED);
                return ResponseEntity.status(HttpStatus.CREATED).body(response);
            });
    }
}
```

## Database-Level Idempotency

```java
@Service
public class PaymentService {

    private final PaymentRepository paymentRepository;

    @Transactional
    public PaymentResponse charge(CreatePaymentRequest request) {
        // Check if already processed (unique constraint on idempotency key)
        Optional<Payment> existing = paymentRepository
            .findByIdempotencyKey(request.idempotencyKey());

        if (existing.isPresent()) {
            return toResponse(existing.get());
        }

        // Process payment
        Payment payment = new Payment(
            request.idempotencyKey(),
            request.amount(),
            request.paymentMethod()
        );

        Payment saved = paymentRepository.save(payment);
        return toResponse(saved);
    }
}
```

```sql
-- Unique constraint on idempotency key prevents duplicates
CREATE UNIQUE INDEX idx_payments_idempotency_key ON payments(idempotency_key);
```

## PUT vs POST Idempotency

```java
// PUT is idempotent by definition — same PUT with same data = same state
// No idempotency key needed for PUT
@PutMapping("/{id}")
public ResponseEntity<OrderResponse> updateOrder(
        @PathVariable UUID id,
        @RequestBody UpdateOrderRequest request) {

    Order updated = orderService.update(id, request);
    return ResponseEntity.ok(toResponse(updated));
}

// Idempotency key still useful for PUT if network fails mid-request
@PutMapping("/{id}")
public ResponseEntity<OrderResponse> updateOrder(
        @PathVariable UUID id,
        @RequestBody UpdateOrderRequest request,
        @RequestHeader(value = "Idempotency-Key", required = false) String key) {

    return idempotencyService.get(key)
        .orElseGet(() -> {
            Order updated = orderService.update(id, request);
            idempotencyService.put(key, toResponse(updated), HttpStatus.OK);
            return ResponseEntity.ok(toResponse(updated));
        });
}
```

## Key Insight

> **Treat POST with side effects (payments, orders) as non-idempotent unless you add an idempotency key.** Network errors happen. A client that doesn't hear back will retry. Without idempotency protection, a retry is a duplicate charge.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| POST without idempotency key | Retry causes duplicate | Add Idempotency-Key header support |
| Idempotency key without TTL | Memory leak | Expire after 24h |
| Using timestamp as idempotency key | Clocks differ, duplicates | UUID per request |
| Storing full response for large payloads | Memory bloat | Store hash + reference |
| Not handling race conditions | Two requests with same key at once | DB unique constraint + atomic upsert |

## Docs

- [REST Idempotency Patterns](https://docs.microsoft.com/en-us/azure/architecture/microservices/design/api-design#idempotent-operations)
- [Stripe API Idempotency](https://stripe.com/docs/idempotency)
- [Java Guides: API Design Principles](https://github.com/mengty/mengt.github.io/blob/main/java-guides/architecture/api-design-principles.md)
