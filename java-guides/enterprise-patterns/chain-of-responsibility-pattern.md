# Chain of Responsibility Pattern

## What It Does

Passes a request through a chain of handlers sequentially. Each handler either processes the request or passes it to the next handler. If any handler fails, all previously executed handlers are rolled back in reverse order.

## When to Use

- Pipeline processing: validate → transform → persist → notify
- Sequential business rules where any rule can short-circuit the chain
- Operations requiring compensation/rollback on failure (e.g., inventory reservation → payment → if payment fails, release inventory)
- Plugin systems where plugins execute in defined order

## Why It Matters

Without this pattern, business flows become tangled if/else chains or God services. The chain pattern:
- **Separates concerns**: Each handler does one thing
- **Extensible**: Add new handlers without modifying existing ones
- **Rollback support**: Failed operations can be compensated automatically
- **Testable**: Each handler tested in isolation

## Java Implementation

### ChainHandler Interface

```java
/**
 * Base interface for chain handlers.
 * Each handler decides either to process the request or pass to the next handler.
 */
public interface ChainHandler<TSchema extends ContextSchema, TResult> {

    /**
     * Processes the context and optionally passes to the next handler.
     * @param context The context to process
     * @return Result, or null to continue to next handler
     */
    Result<TSchema, TResult> handle(TSchema context);

    /**
     * Sets the next handler in the chain.
     */
    ChainHandler<TSchema, TResult> setNext(ChainHandler<TSchema, TResult> nextHandler);

    /**
     * Gets the next handler.
     */
    ChainHandler<TSchema, TResult> getNext();

    /**
     * Rollback/compensate for operations performed by this handler.
     * Called in reverse order (LIFO) when a later handler fails.
     */
    void rollback(TSchema context, Exception error);

    /**
     * Checks if this handler can process the given context.
     * Override for conditional processing.
     */
    boolean canHandle(TSchema context);
}
```

### Abstract Chain Handler (Base Implementation)

```java
/**
 * Abstract base class with common chain logic.
 * Subclasses override doHandle() for specific processing.
 */
public abstract class AbstractChainHandler<TSchema extends ContextSchema, TResult>
        implements ChainHandler<TSchema, TResult> {

    private ChainHandler<TSchema, TResult> nextHandler;
    private final List<ChainHandler<TSchema, TResult>> executedHandlers = new ArrayList<>();
    protected final String handlerName = this.getClass().getSimpleName();

    @Override
    public ChainHandler<TSchema, TResult> setNext(ChainHandler<TSchema, TResult> nextHandler) {
        this.nextHandler = nextHandler;
        return this;
    }

    @Override
    public ChainHandler<TSchema, TResult> getNext() {
        return this.nextHandler;
    }

    @Override
    public Result<TSchema, TResult> handle(TSchema context) {
        if (!canHandle(context)) {
            return handleNext(context);
        }

        try {
            Result<TSchema, TResult> result = doHandle(context);

            if (result != null && result.hasValue()) {
                executedHandlers.add(this);
                return result;
            }

            return handleNext(context);

        } catch (Exception e) {
            rollbackExecutedHandlers(context, e);
            return handleError(context, e);
        }
    }

    /**
     * Actual processing logic. Return null to continue to next handler.
     */
    protected abstract Result<TSchema, TResult> doHandle(TSchema context);

    /**
     * Pass context to next handler.
     */
    protected Result<TSchema, TResult> handleNext(TSchema context) {
        if (nextHandler != null) {
            return nextHandler.handle(context);
        }
        return Result.nullResult();
    }

    /**
     * Override for custom error handling.
     */
    protected Result<TSchema, TResult> handleError(TSchema context, Exception e) {
        log.warn("Continuing to next handler after error: {}", e.getMessage());
        return handleNext(context);
    }

    private void rollbackExecutedHandlers(TSchema context, Exception error) {
        // Rollback in reverse order (LIFO)
        for (int i = executedHandlers.size() - 1; i >= 0; i--) {
            try {
                executedHandlers.get(i).rollback(context, error);
            } catch (Exception rollbackError) {
                log.error("Rollback failed for handler: {}", rollbackError.getMessage());
                // Continue rollback even if one fails
            }
        }
        executedHandlers.clear();
    }

    @Override
    public void rollback(TSchema context, Exception error) {
        // Default: no-op. Override for actual compensation logic.
    }

    @Override
    public boolean canHandle(TSchema context) {
        return true;
    }
}
```

### Result Wrapper

```java
public class Result<TSchema, TResult> {
    private final TResult value;
    private final boolean hasValue;
    private final boolean failed;
    private final Exception error;
    private final TSchema context;

    private Result(TResult value, boolean hasValue, boolean failed, Exception error, TSchema context) {
        this.value = value;
        this.hasValue = hasValue;
        this.failed = failed;
        this.error = error;
        this.context = context;
    }

    public static <TSchema, TResult> Result<TSchema, TResult> of(TResult value, TSchema context) {
        return new Result<>(value, true, false, null, context);
    }

    public static <TSchema, TResult> Result<TSchema, TResult> nullResult() {
        return new Result<>(null, false, false, null, null);
    }

    public static <TSchema, TResult> Result<TSchema, TResult> failed(Exception error, TSchema context) {
        return new Result<>(null, false, true, error, context);
    }

    public boolean hasValue() { return hasValue; }
    public boolean isFailed() { return failed; }
    public TResult getValue() { return value; }
    public Exception getError() { return error; }
    public TSchema getContext() { return context; }
}
```

### Chain Builder (Fluent API)

```java
public class ChainBuilder<TSchema extends ContextSchema, TResult> {
    private final List<ChainHandler<TSchema, TResult>> handlers = new ArrayList<>();

    public static <TSchema extends ContextSchema, TResult> ChainBuilder<TSchema, TResult> builder() {
        return new ChainBuilder<>();
    }

    public ChainBuilder<TSchema, TResult> add(ChainHandler<TSchema, TResult> handler) {
        if (handler != null) {
            handlers.add(handler);
        }
        return this;
    }

    public ChainBuilder<TSchema, TResult> addIf(boolean condition,
            ChainHandler<TSchema, TResult> handler) {
        if (condition && handler != null) {
            handlers.add(handler);
        }
        return this;
    }

    public ChainBuilder<TSchema, TResult> addAll(ChainHandler<TSchema, TResult>... handlers) {
        for (ChainHandler<TSchema, TResult> h : handlers) {
            if (h != null) {
                this.handlers.add(h);
            }
        }
        return this;
    }

    public ChainHandler<TSchema, TResult> build() {
        if (handlers.isEmpty()) {
            return null;
        }
        for (int i = 0; i < handlers.size() - 1; i++) {
            handlers.get(i).setNext(handlers.get(i + 1));
        }
        return handlers.get(0);
    }

    public ChainExecutor<TSchema, TResult> buildExecutor() {
        return new ChainExecutor<>(build());
    }

    public int size() { return handlers.size(); }
    public boolean isEmpty() { return handlers.isEmpty(); }
}
```

### Chain Executor

```java
public class ChainExecutor<TSchema extends ContextSchema, TResult> {
    private final ChainHandler<TSchema, TResult> firstHandler;

    public ChainExecutor(ChainHandler<TSchema, TResult> firstHandler) {
        this.firstHandler = firstHandler;
    }

    public Result<TSchema, TResult> execute(TSchema context) {
        if (firstHandler == null) {
            log.warn("No handlers in chain");
            return Result.nullResult();
        }
        return firstHandler.handle(context);
    }

    public TResult executeOrDefault(TSchema context, TResult defaultValue) {
        Result<TSchema, TResult> result = execute(context);
        return result.hasValue() ? result.getValue() : defaultValue;
    }

    public TResult executeOrThrow(TSchema context,
            Supplier<? extends RuntimeException> exceptionSupplier) {
        Result<TSchema, TResult> result = execute(context);
        if (!result.hasValue()) {
            throw exceptionSupplier.get();
        }
        return result.getValue();
    }

    public static <TSchema extends ContextSchema, TResult>
            ChainBuilder<TSchema, TResult> builder() {
        return ChainBuilder.builder();
    }

    public static <TSchema extends ContextSchema, TResult>
            ChainExecutor<TSchema, TResult> fromHandlers(
                    ChainHandler<TSchema, TResult>... handlers) {
        return ChainBuilder.<TSchema, TResult>builder()
                .addAll(handlers)
                .buildExecutor();
    }
}
```

## Example: Order Processing Chain

```java
// Validation handler
public class ValidateOrderHandler extends AbstractChainHandler<OrderContext, OrderResult> {
    @Override
    public boolean canHandle(OrderContext ctx) {
        return ctx.getOrder() != null;
    }

    @Override
    protected Result<OrderContext, OrderResult> doHandle(OrderContext ctx) {
        if (ctx.getOrder().getLines().isEmpty()) {
            return Result.failed(new ValidationException("Order has no lines"), ctx);
        }
        return Result.nullResult();  // Continue to next handler
    }
}

// Inventory reservation handler (with rollback)
public class ReserveInventoryHandler extends AbstractChainHandler<OrderContext, OrderResult> {
    private final InventoryService inventoryService;

    @Override
    protected Result<OrderContext, OrderResult> doHandle(OrderContext ctx) {
        List<InventoryReservation> reservations = inventoryService.reserve(ctx.getOrder().getLines());
        ctx.setReservations(reservations);
        return Result.of(new OrderResult(ctx.getOrder()), ctx);
    }

    @Override
    public void rollback(OrderContext ctx, Exception error) {
        if (ctx.getReservations() != null) {
            inventoryService.releaseAll(ctx.getReservations());
        }
    }
}

// Payment handler
public class ProcessPaymentHandler extends AbstractChainHandler<OrderContext, OrderResult> {
    private final PaymentService paymentService;

    @Override
    protected Result<OrderContext, OrderResult> doHandle(OrderContext ctx) {
        PaymentResult payment = paymentService.charge(ctx.getOrder());
        ctx.setPaymentResult(payment);
        return Result.of(new OrderResult(ctx.getOrder()), ctx);
    }

    @Override
    public void rollback(OrderContext ctx, Exception error) {
        paymentService.refund(ctx.getPaymentResult());
    }
}

// Usage
@Service
public class OrderProcessingService {
    public OrderResult processOrder(Order order) {
        OrderContext ctx = new OrderContext(order);

        ChainExecutor<OrderContext, OrderResult> executor = ChainExecutor
            .<OrderContext, OrderResult>builder()
            .add(new ValidateOrderHandler())
            .add(new ReserveInventoryHandler())
            .add(new ProcessPaymentHandler())
            .buildExecutor();

        return executor.executeOrThrow(ctx, OrderProcessingException::new);
    }
}
```

## Chain Status Enum

```java
public enum ChainStatus {
    SUCCESS,
    FAILED,
    PARTIAL_SUCCESS,  // Some handlers ran, but chain didn't complete
}
```

## Chain Result

```java
public interface ChainResult<T> {
    ChainStatus getStatus();
    T getData();
    List<String> getErrors();
    List<String> getWarnings();
    Map<String, Object> getMetadata();
}
```

## Key Insight

> Handlers that produce a **result stop the chain** — subsequent handlers don't run. Handlers that return `null` **continue to the next handler**. On failure, all previously-executed handlers roll back in **reverse order (LIFO)**.

## Comparison: Chain vs Pipeline

| Aspect | Chain of Responsibility | Pipeline (Listener) |
|-------|------------------------|---------------------|
| Short-circuit | Yes — result stops chain | No — all listeners run |
| Ordering | Sequential (linked list) | Unordered (set) |
| Rollback | Built-in LIFO rollback | Manual compensation |
| Use when | One handler must produce result | All handlers must run |
| Typical use | Checkout flow, validation chains | Event listeners, plugins |

## Comparison: Chain vs State Machine

| Aspect | Chain of Responsibility | State Machine |
|-------|------------------------|---------------|
| Purpose | Process request sequentially | Enforce valid state transitions |
| Short-circuit | Optional (handler returns value) | Enforced (transition rules) |
| State | Stateless (each handler) | Stateful (current state) |
| Use when | Processing pipeline | Lifecycle management |
