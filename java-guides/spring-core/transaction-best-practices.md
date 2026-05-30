# Transaction Best Practices

## What It Does

Transactions define atomic boundaries where all DB operations succeed or fail together. Proper transaction management prevents partial updates, dirty reads, and inconsistent state.

## When to Use

- Any sequence of reads and writes that must be atomic (create order + reserve inventory + send event)
- Read operations that should be optimized with `readOnly = true`
- Methods that must commit independently of their caller (e.g., sending a notification that shouldn't roll back if caller fails)

## Why It Matters

Improper transaction boundaries cause subtle, hard-to-debug issues:
- Dirty reads from uncommitted transactions
- Partial updates when exceptions occur mid-flow
- Lock contention from long-running transactions
- Stale data from `readOnly = true` flush mode on writes

## Class-Level Default

```java
// Class-level read-only default — all methods default to readOnly
@Service
@Transactional(readOnly = true)
public class OrderService {

    // Override for writes - explicit write transaction
    @Transactional
    public Order createOrder(CreateOrderRequest req) {
        Order order = Order.create(req.customerId(), req.items());
        return orderRepository.save(order);
    }

    // Reads — uses class-level readOnly = true
    public Optional<Order> findById(UUID id) {
        return orderRepository.findById(id);
    }
}
```

## Propagation Options

```java
@Transactional  // REQUIRED — joins existing tx or creates new (default)
// Use for: standard CRUD, most business operations

@Transactional(propagation = Propagation.REQUIRES_NEW)
// Use for: methods that must commit independently (notifications, logging)

@Transactional(propagation = Propagation.MANDATORY)
// Use for: methods that must be called within an existing transaction

@Transactional(propagation = Propagation.NEVER)
// Use for: methods that should NOT be called within a transaction
```

## Self-Invocation Trap

```java
@Service
public class BadTransactionExample {
    
    public void createOrder(Order order) {
        // BAD: Self-invocation bypasses proxy
        doSave(order);  // No transaction!
    }

    @Transactional
    public void doSave(Order order) {
        orderRepository.save(order);  // Not executed in transaction
    }
}

@Service
public class GoodTransactionExample {
    
    @Autowired
    private GoodTransactionExample self;  // Injects proxy

    public void createOrder(Order order) {
        // GOOD: Through proxy
        self.doSave(order);  // Transaction is created
    }

    @Transactional
    public void doSave(Order order) {
        orderRepository.save(order);
    }
}
```

## Rollback Rules

```java
// Default: Rollback only on RuntimeException (unchecked)
@Transactional
public void defaultBehavior() {
    throw new RuntimeException("Rolls back");      // ✓ Rolls back
    throw new IOException("Commits!");             // ✗ Commits (checked)
}

// Explicit rollback for checked exceptions
@Transactional(rollbackFor = IOException.class)
public void explicitRollback() throws IOException {
    throw new IOException("Now rolls back");
}

// Suppress rollback for business exceptions
@Transactional(noRollbackFor = OrderValidationException.class)
public void businessExceptionNoRollback() {
    throw new OrderValidationException("Business rule violated");
}
```

## Key Insight

> @Transactional ties transaction scope to proxy method calls. Self-invocation bypasses the proxy. Default rollback is for runtime exceptions only. Use REQUIRES_NEW for operations that must commit independently. Keep transactions short — long-running transactions hold locks.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Self-invocation | No proxy, no transaction | Inject self or extract bean |
| Checked exception without rollbackFor | Silent commit on failure | Add rollbackFor |
| @Transactional on interface (JDK proxy) | Ignored with JDK proxy | Use class annotation |
| Long-running @Transactional | Holds locks, blocks other txns | Split into smaller transactions |
| readOnly=true with writes | Writes silently ignored | Verify no writes in transaction |
