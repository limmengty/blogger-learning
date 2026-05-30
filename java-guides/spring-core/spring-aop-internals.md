# Spring AOP Internals

## What It Does

Spring's Aspect-Oriented Programming internals — how aspects are woven into targets, the difference between proxy-based AOP (JDK dynamic proxy, CGLIB) and compile-time weaving, and how the self-invocation trap works.

## Why It Matters

AOP seems magical until it doesn't work:

```java
@Service
public class OrderService {
    @Transactional
    public void createOrder(Order order) {
        // This works because proxy intercepts the call
        orderRepository.save(order);
    }
}

// Problem: Internal method calls bypass proxy
@Service
public class OrderService {
    @Transactional
    public void createOrder(Order order) {
        saveOrderDirectly(order);  // Self-invocation = no proxy!
        saveOrderViaPublicAPI(order);  // This also bypasses!
    }

    private void saveOrderDirectly(Order order) {
        orderRepository.save(order);  // No @Transactional!
    }

    public void saveOrderViaPublicAPI(Order order) {
        orderRepository.save(order);  // No @Transactional!
    }
}
```

## AOP Proxy Mechanisms

```java
/*
Two ways Spring creates AOP proxies:

1. JDK Dynamic Proxy ( interface-based)
   - Requires interface
   - Creates proxy implementing the interface
   - Faster creation, slower invocation

2. CGLIB Proxy ( subclass-based)
   - No interface required
   - Creates subclass of target
   - Slower creation, faster invocation (in Java 17+ nearly equal)
   - Cannot proxy final methods/classes

Spring auto-selects: interface present → JDK, otherwise → CGLIB
Override with: spring.aop.proxy-target-class=false
```

## Proxy Creation Process

```java
/*
Spring AOP proxy creation:

1. BeanPostProcessor detects @Aspect or @ advice on bean
2. Creates proxy using ProxyFactory or AnnotationAwareAspectJAutoProxyCreator
3. Proxy wraps target bean
4. Client code getBean() returns proxy, not target
5. Method call on proxy → interceptor chain → target method
*/

// How to verify which proxy you're getting:
@Service
public class DebugProxyService {
    public void debugProxy() {
        System.out.println("Proxy class: " + getClass().getName());
        // If original class name → not proxied or target injected wrong
        // If class name contains "$Proxy" or "$$" → JDK or CGLIB proxy
    }
}
```

## Self-Invocation Problem

```java
/*
Self-invocation trap:

OrderService proxy → createOrder() → @Transactional applied
                    → Inner method calls bypass proxy → No transaction!

Why: Proxy only intercepts calls through the proxy.
     Direct method calls on 'this' are not through proxy.

Solutions:

1. ExposeProxy + AopContext
   ((OrderService) AopContext.currentProxy()).createOrder()

2. Autowire self
   @Autowired OrderService self;  // Injects proxy, not target

3. Programmatic transaction
   TransactionTemplate tx;
   tx.execute(() -> saveOrderDirectly())

4. AspectJ compile-time weaving (not proxy-based)
*/

@Service
public class SelfInvocationSolution {
    @Autowired
    private SelfInvocationSolution self;  // Proxy injection

    @Transactional
    public void createOrder(Order order) {
        orderRepository.save(order);
    }

    // This now works because 'self' is the proxy
    public void doSomethingWithOrder(Order order) {
        self.createOrder(order);  // Goes through proxy = @Transactional works
    }
}
```

## CGLIB vs JDK Proxy

```java
/*
Performance difference in Java 17+:

JDK Proxy:
- InvocationHandler.invoke() has overhead
- Method reflection on each call
- indy (invokedynamic) helps but still overhead

CGLIB:
- Creates subclass with overridden methods
- Direct method calls on super
- No reflection after class creation
- Fast method calls

Best Practice:
@EnableAspectJAutoProxy(proxyTargetClass = true)  // Default since Spring 4
// Note: This forces CGLIB even for interface-based beans
```

## Key Insight

> AOP proxies fail for self-invocation because the proxy only intercepts calls through the proxy object. Use AspectJ compile-time weaving or inject self to bypass this. For most cases, refactoring to separate beans on different layers avoids self-invocation entirely.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Self-invocation | Proxy bypassed | Inject self or AspectJ |
| @Aspect on private methods | Cannot proxy | Methods must be public |
| Confusing proxy vs target | Debug confusion | Log getClass() to verify |
| ProxyTargetClass=false with interfaces | CGLIB unusable | Keep true |
| Too many aspects | Complexity | Limit advice points |
