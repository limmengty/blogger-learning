# Feature Flag System

## What It Does

Mechanism to toggle features on/off without deploying code. Enables trunk-based development, A/B testing, canary releases, and operational kill switches.

## Why It Matters

Without feature flags, every change requires deployment:

```
Without Feature Flags:
Feature A complete → Deploy → Release (all-or-nothing)
Feature B complete → Deploy → Release

Problem: Coupling deployment with release
         Can't enable for internal users first
         Rollback requires redeployment
         A/B testing requires separate branches
```

With Feature Flags:
```
With Feature Flags:
Feature A complete → Deploy (hidden behind flag)
                    → Enable for internal users
                    → Enable for 5% rollout
                    → Enable for 100%
Feature B complete → Same rollout pattern

Result: Deployment ≠ Release
         Instant enable/disable
         Gradual rollout with fast rollback
```

## Feature Flag Architecture

```java
public enum FlagType {
    BOOLEAN,       // On/off
    PERCENTAGE,    // Gradual rollout
    USER_LIST,     // Whitelist
    USER_TIER,     // Premium/free
    SERVER_MODE    // Enable per server/region
}

public record FeatureFlag(
    String key,
    FlagType type,
    boolean enabled,
    List<FlagConfig> configs  // Type-specific config
) {}

public record FlagConfig(
    Map<String, String> parameters  // E.g., "percentage": "10"
) {}
```

## Spring Boot Implementation

### Flag Registry

```java
@Service
public class FeatureFlagRegistry {
    private final Map<String, FeatureFlag> flags = new ConcurrentHashMap<>();
    private final RedisTemplate<String, FeatureFlag> redis;
    private final MeterRegistry metrics;
    private final boolean localCache;
    private volatile long lastRefresh = 0;
    private static final long REFRESH_INTERVAL_MS = 5000;

    public boolean isEnabled(String flagKey) {
        FeatureFlag flag = getFlag(flagKey);
        if (flag == null) {
            return false;
        }

        boolean enabled = switch (flag.type()) {
            case BOOLEAN -> flag.enabled();
            case PERCENTAGE -> isInPercentage(flag);
            case USER_LIST -> isInUserList(flag);
            case USER_TIER -> isCorrectTier(flag);
            case SERVER_MODE -> isServerEnabled(flag);
        };

        if (enabled) {
            metrics.counter("feature_flag.enabled", "flag", flagKey).increment();
        }

        return enabled;
    }

    public boolean isEnabled(String flagKey, String userId) {
        FeatureFlag flag = getFlag(flagKey);
        if (flag == null) {
            return false;
        }

        return switch (flag.type()) {
            case BOOLEAN -> flag.enabled();
            case PERCENTAGE -> evaluatePercentage(flag, userId);
            case USER_LIST -> flag.enabled() && isInUserList(flag, userId);
            case USER_TIER -> flag.enabled() && isCorrectTier(flag, userId);
            case SERVER_MODE -> flag.enabled() && isServerEnabled(flag);
        };
    }

    private FeatureFlag getFlag(String flagKey) {
        if (localCache && System.currentTimeMillis() - lastRefresh < REFRESH_INTERVAL_MS) {
            return flags.get(flagKey);
        }
        return refreshFromRedis(flagKey);
    }

    private FeatureFlag refreshFromRedis(String flagKey) {
        FeatureFlag flag = redis.opsForValue().get("flag:" + flagKey);
        flags.put(flagKey, flag);
        lastRefresh = System.currentTimeMillis();
        return flag;
    }
}
```

## Annotation-Based Usage

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface FeatureGate {
    String flag();
    String fallback() default "";
    boolean defaultValue() default false;
}

@Aspect
@Component
public class FeatureGateAspect {
    private final FeatureFlagRegistry registry;
    private final ApplicationContext context;

    @Around("@annotation(featureGate)")
    public Object around(ProceedingJoinPoint joinPoint,
                        FeatureGate featureGate) throws Throwable {
        String flag = featureGate.flag();

        if (registry.isEnabled(flag)) {
            return joinPoint.proceed();
        }

        // Fallback or default behavior
        if (!featureGate.fallback().isEmpty()) {
            return invokeFallback(featureGate.fallback(), joinPoint.getArgs());
        }

        if (featureGate.defaultValue()) {
            return joinPoint.proceed();
        }

        log.debug("Feature {} disabled, returning default", flag);
        return null;
    }
}

@Service
public class OrderService {
    @FeatureGate(flag = "new-checkout-flow")
    public CheckoutResult checkout(Order order) {
        // New checkout implementation
    }

    @FeatureGate(flag = "new-checkout-flow", fallback = "legacyCheckout")
    public CheckoutResult checkoutFallback(Order order) {
        return legacyCheckout(order);
    }
}
```

## A/B Testing with Flags

```java
@Service
public class ABTestService {
    private final FeatureFlagRegistry registry;
    private final MetricsService metrics;

    public CheckoutPage renderCheckoutPage(UUID userId) {
        String variant = registry.getVariant("checkout-variant", userId);
        metrics.gauge("ab_test.variant", variant, Map.of("test", "checkout-variant"));

        return switch (variant) {
            case "B" -> renderNewCheckoutPage(userId);
            default -> renderOldCheckoutPage(userId);
        };
    }

    private String getVariant(String flagKey, String userId) {
        FeatureFlag flag = registry.getFlag(flagKey);
        if (!flag.enabled()) {
            return "control";
        }
        return evaluatePercentage(flag, userId) ? "B" : "control";
    }
}
```

## Admin API

```java
@RestController
@RequestMapping("/api/admin/flags")
public class FeatureFlagAdminController {
    private final FeatureFlagRepository repository;

    @GetMapping
    public ResponseEntity<List<FeatureFlag>> getAllFlags() {
        return ResponseEntity.ok(repository.findAll());
    }

    @PutMapping("/{key}")
    public ResponseEntity<FeatureFlag> updateFlag(
            @PathVariable String key,
            @RequestBody UpdateFlagRequest request) {
        FeatureFlag updated = repository.update(key, request.toFlag());
        return ResponseEntity.ok(updated);
    }

    @PostMapping("/{key}/enable")
    public ResponseEntity<Void> enableFlag(@PathVariable String key) {
        repository.enable(key);
        return ResponseEntity.ok().build();
    }

    @PostMapping("/{key}/disable")
    public ResponseEntity<Void> disableFlag(@PathVariable String key) {
        repository.disable(key);
        return ResponseEntity.ok().build();
    }

    @PostMapping("/{key}/rollout")
    public ResponseEntity<FeatureFlag> rollout(
            @PathVariable String key,
            @RequestBody RolloutRequest request) {
        FeatureFlag flag = repository.findByKey(key).orElseThrow();
        int newPercentage = Math.min(request.percentage() + 10, 100);
        flag.configs().add(new FlagConfig(Map.of("percentage", String.valueOf(newPercentage))));
        return ResponseEntity.ok(repository.update(key, flag));
    }
}
```

## Key Insight

> **Feature flags decouple deployment from release.** Deploy your code behind a flag, test in production with internal users, then gradually roll out. When something breaks, flip the flag off — no redeployment needed. This is the foundation of trunk-based development and continuous delivery.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Flags never cleaned up | Flag archaeology in code | Remove flags after full rollout |
| Flag explosion | Hard to maintain | Consolidate related flags |
| No monitoring | Don't know if flag works | Track flag evaluation metrics |
| Hard-coded flag values | Can't change at runtime | External flag store |
| Flags in critical path | Complexity, risk | Keep flagged paths simple |
