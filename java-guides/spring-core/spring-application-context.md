# Spring ApplicationContext

## What It Does

The central container for managing Spring beans. Understanding its lifecycle, hierarchy, and refresh mechanisms is critical for debugging and advanced usage.

## Why It Matters

The ApplicationContext is more than a bean factory:

```
BeanFactory vs ApplicationContext:

BeanFactory:
- Lazy loading by default
- Basic bean instantiation
- No post-processing

ApplicationContext:
- Eager loading at startup
- Bean post-processing
- Event propagation
- Message resolution
- Resource loading
- AOP proxy creation
- Child context hierarchy
```

## Context Hierarchy

```java
// Parent/Child context hierarchy for modular applications
@Configuration
public class ParentContextConfig {
    @Bean
    public static ApplicationContext parentContext() {
        AnnotationConfigApplicationContext context =
            new AnnotationConfigApplicationContext();
        context.setParent(null);
        context.register(ParentConfig.class);
        context.refresh();
        return context;
    }
}

@Configuration
public class ChildContextConfig {
    @Bean
    public static ApplicationContext childContext(
            ApplicationContext parent) {
        AnnotationConfigApplicationContext context =
            new AnnotationConfigApplicationContext();
        context.setParent(parent);
        context.register(ChildConfig.class);
        context.refresh();
        return context;
    }
}

// Child context beans can see parent beans
// Parent context beans cannot see child beans
```

## Context Lifecycle Phases

```java
/*
ApplicationContext refresh() phases:

1. prepareRefresh()
   - Initialize state
   - Validate required properties
   - Initialize early property sources

2. obtainFreshBeanFactory()
   - Close existing bean factory
   - Create new BeanFactory
   - Load bean definitions

3. prepareBeanFactory(beanFactory)
   - Configure bean factory
   - add weaver/scanner
   - register special beans

4. postProcessBeanFactory(beanFactory)
   - Subclasses can do further processing

5. invokeBeanFactoryPostProcessors(beanFactory)
   - Run BeanFactoryPostProcessors
   - Include @Configuration ones

6. registerBeanPostProcessors(beanFactory)
   - Register BeanPostProcessors

7. initMessageSource()
   - Initialize message source (i18n)

8. initApplicationEventMulticaster()
   - Initialize event multicaster

9. onRefresh()
   - Subclasses can do specific initialization

10. registerListeners()
    - Register listeners

11. finishBeanFactoryInitialization(beanFactory)
    - Instantiate remaining singletons
    - Pre-instantiate @Bean

12. finishRefresh()
    - Lifecycle processors
    - publish ContextRefreshedEvent
    - Initialize default filters
*/

public class CustomContextInitializer
        implements ApplicationContextInitializer<ConfigurableApplicationContext> {

    @Override
    public void initialize(ConfigurableApplicationContext context) {
        // Phase 9: onRefresh()
        System.out.println("Context refreshing...");
    }
}

// Register in META-INF/spring.factories:
com.springframework.context.ApplicationContextInitializer=\
  com.example.CustomContextInitializer
```

## Context Refresh and Reload

```java
@Service
public class ReloadableContextService {
    private final GenericApplicationContext context;

    public ReloadableContextService() {
        this.context = new GenericApplicationContext();
        registerBeans(context);
        context.refresh();
    }

    public void reload() {
        // Close and recreate
        context.close();
        registerBeans(context);
        context.refresh();
    }

    private void registerBeans(GenericApplicationContext ctx) {
        // Dynamically register beans
        BeanDefinitionBuilder builder = BeanDefinitionBuilder
            .genericBeanDefinition(MyService.class);
        ctx.registerBeanDefinition("myService", builder.getBeanDefinition());
    }
}
```

## Bean Definition Scopes

```java
/*
Bean scopes:
- singleton: One instance per Spring container (default)
- prototype: New instance each time requested
- request: One per HTTP request (web)
- session: One per HTTP session (web)
- application: One per ServletContext (web)
- websocket: One per WebSocket (web)
- thread: One per Thread (custom, not Spring scope)
*/

@Configuration
public class ScopeExamples {
    // Prototype: New instance each injection point
    @Bean
    @Scope("prototype")
    public Command prototypeCommand() {
        return new DefaultCommand();
    }

    // Custom thread scope
    @Bean
    @Scope(scopeName = "thread", proxyMode = ScopedProxyMode.TARGET_CLASS)
    public ThreadLocalHolder threadScopedBean() {
        return new ThreadLocalHolder();
    }
}

// Custom scope registration:
@Component
public class ThreadScopeRegistrar implements BeanFactoryPostProcessor {
    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory bf) {
        bf.registerScope("thread", new ThreadScope());
    }
}
```

## Key Insight

> **ApplicationContext orchestration lifecycle through predictable phases.** Understanding refresh() helps you debug startup issues. The hierarchy separates concerns: parent for infrastructure, child for module-specific beans.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Calling refresh() in production | Destroys existing beans | Use reload methods, not refresh |
| Forgetting parent on child context | Child can't see parent beans | Always setParent() |
| Multiple contexts without hierarchy | No bean sharing | Use hierarchy or common parent |
| Deep context hierarchy | Debugging complexity | Limit to 2-3 levels |
