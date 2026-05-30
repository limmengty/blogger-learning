# Transactions and Isolation Levels for API Developers

## What It Does

A transaction groups multiple database operations into a single atomic unit. Either all operations succeed together, or all roll back. Isolation levels control how much one transaction can see the changes of another concurrent transaction.

## Why It Matters

```mermaid
sequenceDiagram
    participant T1 as Transaction A
    participant DB as Database
    participant T2 as Transaction B

    Note over T1,DB: READ COMMITTED (default)
    T1->>DB: SELECT balance FROM accounts WHERE id = 1
    DB-->>T1: balance = 1000
    T2->>DB: UPDATE accounts SET balance = 900 WHERE id = 1
    T2->>DB: COMMIT
    T1->>DB: SELECT balance FROM accounts WHERE id = 1
    DB-->>T1: balance = 900 (sees T2's committed changes)

    Note over T1,DB: REPEATABLE READ
    T1->>DB: SELECT balance FROM accounts WHERE id = 1
    DB-->>T1: balance = 1000
    T2->>DB: UPDATE accounts SET balance = 900 WHERE id = 1
    T2->>DB: COMMIT
    T1->>DB: SELECT balance FROM accounts WHERE id = 1
    DB-->>T1: balance = 1000 (snapshot from start of transaction)
```

## ACID Properties

| Property | Description | Failure Without |
|---|---|---|
| **Atomicity** | All or nothing | Partial updates (order placed but no inventory deducted) |
| **Consistency** | Valid state to valid state | Invalid data (negative balance, orphaned records) |
| **Isolation** | Concurrent transactions don't interfere | Dirty reads, lost updates |
| **Durability** | Committed data survives crash | Data loss after commit |

## Isolation Levels

| Level | Dirty Read | Non-repeatable Read | Phantom Read |
|---|---|---|---|
| READ UNCOMMITTED | Not possible | Possible | Possible |
| READ COMMITTED | Not possible | Possible | Possible |
| REPEATABLE READ | Not possible | Not possible | Not possible* |
| SERIALIZABLE | Not possible | Not possible | Not possible |

PostgreSQL default: **READ COMMITTED**
MySQL default: **REPEATABLE READ**

### READ COMMITTED

Each query sees only rows committed before that specific query runs. The most common choice.

```sql
-- PostgreSQL default
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

### REPEATABLE READ

The transaction sees a snapshot as of the first query. Same SELECT returns same results throughout.

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

### SERIALIZABLE

The database ensures the result of running concurrent transactions is the same as running them sequentially. Highest isolation, highest cost.

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

## Spring @Transactional

### Basic Usage

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final InventoryService inventoryService;
    private final PaymentService paymentService;

    public OrderService(OrderRepository orderRepository,
                        InventoryService inventoryService,
                        PaymentService paymentService) {
        this.orderRepository = orderRepository;
        this.inventoryService = inventoryService;
        this.paymentService = paymentService;
    }

    @Transactional  // Spring proxies intercept this
    public Order createOrder(CreateOrderRequest request) {
        // If ANY exception escapes this method → rollback
        Order order = new Order(request.customerId(), request.items());
        order = orderRepository.save(order);

        inventoryService.reserveItems(request.items());  // Also transactional

        Payment payment = paymentService.charge(request.paymentMethod(), order.getTotal());
        order.setPaymentId(payment.getId());
        order.setStatus(OrderStatus.CONFIRMED);

        return orderRepository.save(order);
    }
}
```

### Propagation

```java
@Transactional(propagation = Propagation.REQUIRED)  // Default: join existing or create new
@Transactional(propagation = Propagation.REQUIRES_NEW)  // Always a new transaction (suspends existing)
@Transactional(propagation = Propagation.NESTED)  // Savepoint (PostgreSQL: not supported with pg_jdbc, use REQUIREDSAME instead)
@Transactional(propagation = Propagation.SUPPORTS)  // Execute in existing transaction or non-transactional
@Transactional(propagation = Propagation.MANDATORY)  // Must be in existing transaction
@Transactional(propagation = Propagation.NOT_SUPPORTED)  // Execute non-transactional, suspend existing
@Transactional(propagation = Propagation.NEVER)  // Must NOT be in a transaction
```

### Read-Only Transactions

```java
@Transactional(readOnly = true)  // Hints to JPA provider, can enable optimizations
public List<Order> findByCustomerId(Long customerId) {
    return orderRepository.findByCustomerId(customerId);
}
```

### Rollback Rules

```java
// Default: rolls back on unchecked exceptions (RuntimeException, Error)
// Does NOT roll back on checked exceptions by default

@Transactional
public void processOrder(Long orderId) {
    // RuntimeException → rollback (default)
    throw new RuntimeException("Inventory unavailable");

    // checked exception → does NOT rollback by default
    // Use: @Transactional(rollbackFor = IOException.class)
    throw new IOException("Payment gateway unreachable");
}
```

```java
// Explicit rollback control
@Transactional(rollbackFor = OrderValidationException.class)
public void placeOrder(Order order) {
    // Rolls back on OrderValidationException
}
```

## Common Pitfalls

### 1. Calling another @Transactional method (self-invocation)

```java
@Service
public class BadOrderService {

    @Transactional
    public void createOrder(Order order) {
        // This SAVEPOINT creation happens outside Spring's proxy
        // → No transaction!
        this.validateAndSave(order);  // Internal call bypasses proxy
    }

    @Transactional
    public void validateAndSave(Order order) {
        // This runs WITHOUT a transaction!
        orderRepository.save(order);
    }
}
```

```java
// Solution: inject self or use TransactionTemplate
@Service
public class GoodOrderService {

    private final OrderRepository orderRepository;

    @Transactional
    public void createOrder(Order order) {
        // Delegate through the proxy (via injected service)
        orderRepository.save(order);
    }
}
```

### 2. Lazy loading outside transaction

```java
@RestController
public class OrderController {

    @Transactional(readOnly = true)  // Session open
    public ResponseEntity<OrderDto> getOrder(Long id) {
        Order order = orderRepository.findById(id).orElseThrow();
        // order.getCustomer() is a proxy — accessed outside transaction
        return ResponseEntity.ok(new OrderDto(order.getCustomer().getName()));  // LazyLoadException!
    }
}
```

```java
// Solution: use JOIN FETCH or EntityGraph to load needed relations
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    @EntityGraph(attributePaths = {"customer"})
    Optional<Order> findWithCustomerById(Long id);
}
```

### 3. Long-running transactions holding locks

```java
// Anti-pattern: long operation inside transaction
@Transactional
public void exportOrders(Long customerId) {
    List<Order> orders = orderRepository.findByCustomerId(customerId);
    // Sending email while holding transaction → locks held, connection pool exhausted
    emailService.sendExport(orders);
    // All while other requests wait for DB connections
}
```

## Key Insight

> **Keep transactions short.** Every transaction holds locks and occupies a connection. A 10-second transaction that calls an external API can exhaust your connection pool under load. Do external calls first, then the transaction.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Long-running transactions | Lock contention, connection pool exhaustion | Keep short, move external calls outside |
| Catching exceptions without re-throw | Silent rollback suppression | Re-throw or use `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()` |
| Self-invocation | @Transactional ignored on internal calls | Inject self or use programmatic transactions |
| @Transactional on public void in non-Spring class | Proxy not created | Move to @Service/@Component |
| Serializable for "safety" | Dramatically slower, more deadlocks | Use READ COMMITTED + optimistic locking |

## Docs

- [Spring @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/transaction.html)
- [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [Spring Data JPA Transactions](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html)
