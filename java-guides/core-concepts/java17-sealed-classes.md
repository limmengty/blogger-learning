# Sealed Classes in Java 17

## What It Does

Restricts which classes can extend or implement a type, creating a closed type hierarchy. Makes patterns exhaustive and enables the compiler to catch missing cases when adding new subtypes.

## Why It Matters

Without sealed classes, any class can extend your type — you can't guarantee coverage:

```java
// Before sealed classes: no enforcement
sealed class Shape permits Circle, Rectangle, Triangle { }

// Compiler knows exactly which subtypes exist
// Adding new Square without updating permits → compile error
```

## Sealed Class Declaration

```java
// Sealed with explicit permits
public sealed class PaymentMethod
    permits CreditCard, DebitCard, BankTransfer, CryptoPayment {

    private final String identifier;

    protected PaymentMethod(String identifier) {
        this.identifier = identifier;
    }

    public abstract BigDecimal processingFee();

    public String identifier() {
        return identifier;
    }
}

// Final subclass — cannot be further extended
public final class CreditCard extends PaymentMethod {
    private final String lastFourDigits;

    public CreditCard(String identifier, String lastFourDigits) {
        super(identifier);
        this.lastFourDigits = lastFourDigits;
    }

    @Override
    public BigDecimal processingFee() {
        return new BigDecimal("0.029");  // 2.9%
    }
}

// Non-sealed subclass — can be extended further
public non-sealed class BankTransfer extends PaymentMethod {
    private final String iban;

    public BankTransfer(String identifier, String iban) {
        super(identifier);
        this.iban = iban;
    }

    @Override
    public BigDecimal processingFee() {
        return new BigDecimal("0.001");  // 0.1%
    }
}

// Permitted sealed subclass
public sealed class CryptoPayment extends PaymentMethod
    permits Ethereum, Bitcoin {

    protected CryptoPayment(String identifier) {
        super(identifier);
    }
}

public final class Bitcoin extends CryptoPayment {
    public Bitcoin(String identifier) {
        super(identifier);
    }

    @Override
    public BigDecimal processingFee() {
        return new BigDecimal("0.001");  // 0.1%
    }
}

public final class Ethereum extends CryptoPayment {
    public Ethereum(String identifier) {
        super(identifier);
    }

    @Override
    public BigDecimal processingFee() {
        return new BigDecimal("0.002");  // 0.2%
    }
}
```

## Exhaustive Switch

```java
public class PaymentProcessor {
    public BigDecimal calculateFee(PaymentMethod method) {
        return switch (method) {
            case CreditCard cc -> cc.processingFee();
            case DebitCard dc -> dc.processingFee();
            case BankTransfer bt -> bt.processingFee();
            case CryptoPayment cp -> switch (cp) {
                case Bitcoin btc -> btc.processingFee();
                case Ethereum eth -> eth.processingFee();
            };
            // No default needed — compiler catches missing cases
        };
    }

    // Exhaustive with no body needed
    public String getPaymentTypeName(PaymentMethod method) {
        return switch (method) {
            case CreditCard cc -> "Credit Card";
            case DebitCard dc -> "Debit Card";
            case BankTransfer bt -> "Bank Transfer";
            case CryptoPayment cp -> "Cryptocurrency";
        };
    }
}
```

## Sealed Interfaces

```java
// Sealed interface for strategy pattern
public sealed interface PricingStrategy
    permits StandardPricing, DiscountPricing, VIPPricing {

    BigDecimal calculatePrice(Product product);
}

public final class StandardPricing implements PricingStrategy {
    @Override
    public BigDecimal calculatePrice(Product product) {
        return product.basePrice();
    }
}

public final class DiscountPricing implements PricingStrategy {
    private final BigDecimal discountPercent;

    public DiscountPricing(BigDecimal discountPercent) {
        this.discountPercent = discountPercent;
    }

    @Override
    public BigDecimal calculatePrice(Product product) {
        return product.basePrice()
            .multiply(BigDecimal.ONE.subtract(this.discountPercent));
    }
}

public non-sealed class VIPPricing implements PricingStrategy {
    @Override
    public BigDecimal calculatePrice(Product product) {
        // VIP gets tiered discount
        return product.basePrice()
            .multiply(new BigDecimal("0.85"));
    }
}
```

## Record as Sealed Component

```java
public sealed interface AuthenticationResult
    permits AuthenticationSuccess, AuthenticationFailure {

    record AuthenticationSuccess(
        UserId userId,
        String sessionToken,
        Instant expiresAt
    ) implements AuthenticationResult {
        public boolean isExpired() {
            return Instant.now().isAfter(expiresAt);
        }
    }

    record AuthenticationFailure(
        String reason,
        int attemptsRemaining
    ) implements AuthenticationResult {
        public boolean isAccountLocked() {
            return attemptsRemaining == 0;
        }
    }
}

// Usage
public class AuthService {
    public AuthenticationResult authenticate(Credentials creds) {
        return switch (authenticateInternal(creds)) {
            case Success s -> new AuthenticationSuccess(s.userId(), s.token(), s.expiry());
            case Failure f -> new AuthenticationFailure(f.reason(), f.remainingAttempts());
        };
    }
}
```

## Pattern Matching with Sealed

```java
public sealed class ApiResponse<T>
    permits ApiResponse.Success, ApiResponse.Error, ApiResponse.Loading {

    public record Success<T>(T data) extends ApiResponse<T> {}
    public record Error(String message, int code) extends ApiResponse<Void> {}
    public record Loading<T>() extends ApiResponse<T> {}

    // Pattern matching in instanceof (Java 16+)
    public String extractMessage() {
        return switch (this) {
            case Success<T>(var data) -> "Data: " + data;
            case Error(var msg, var code) -> "Error " + code + ": " + msg;
            case Loading<T>() -> "Loading...";
        };
    }

    public <R> R map(
        Function<T, R> onSuccess,
        Function<String, R> onError
    ) {
        return switch (this) {
            case Success<T>(var data) -> onSuccess.apply(data);
            case Error(var msg, var code) -> onError.apply(msg);
            case Loading<T>() -> onError.apply("Still loading");
        };
    }
}
```

## Practical Example: State Machine

```java
public sealed class OrderState
    permits OrderState.Draft,
             OrderState.Confirmed,
             OrderState.Processing,
             OrderState.Shipped,
             OrderState.Delivered,
             OrderState.Cancelled {

    public record Draft() extends OrderState {}

    public record Confirmed(Instant confirmedAt) extends OrderState {}

    public record Processing(UUID processorId) extends OrderState {}

    public record Shipped(String trackingNumber, Instant shippedAt) extends OrderState {}

    public record Delivered(Instant deliveredAt) extends OrderState {}

    public record Cancelled(String reason, Instant cancelledAt) extends OrderState {}

    // State transition validation
    public OrderState transitionTo(OrderState newState) {
        return switch (this) {
            case Draft() -> switch (newState) {
                case Confirmed c -> c;
                case Cancelled c -> c;
                default -> throw new IllegalStateException(
                    "Draft can only transition to Confirmed or Cancelled");
            };
            case Confirmed c -> switch (newState) {
                case Processing p -> p;
                case Cancelled c -> c;
                default -> throw new IllegalStateException(
                    "Confirmed can only transition to Processing or Cancelled");
            };
            case Processing p -> switch (newState) {
                case Shipped s -> s;
                default -> throw new IllegalStateException(
                    "Processing can only transition to Shipped");
            };
            case Shipped s -> switch (newState) {
                case Delivered d -> d;
                default -> throw new IllegalStateException(
                    "Shipped can only transition to Delivered");
            };
            case Delivered d -> throw new IllegalStateException(
                "Delivered is terminal state");
            case Cancelled c -> throw new IllegalStateException(
                "Cancelled is terminal state");
        };
    }
}
```

## Key Insight

> **Sealed classes make illegal states unrepresentable at compile time.** When you seal a class, the compiler knows every possible subtype, enabling exhaustive switch and preventing forgotten cases. Combined with records and pattern matching, you get a powerful tool for modeling domain constraints.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Sealing too early | Can't anticipate future extensions | Seal when hierarchy is stable |
| Too many permits | Hierarchy becomes hard to reason about | Group with sealed interfaces |
| Missing default in switch | Compiler error if case forgotten | Add all cases explicitly |
| Sealing framework types | Couples domain to framework | Model domain concepts, not framework |
