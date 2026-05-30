# Spring Application Context Internals

## What It Does

Deep dive into Spring's IoC container — bean definition loading, bean instantiation lifecycle, bean post-processing, and context refresh mechanics.

## Why It Matters

Understanding context internals helps debug startup issues:

```java
/*
Context refresh phases:
1. prepareRefresh() - Set up state
2. obtainFreshBeanFactory() - Load @Bean definitions
3. prepareBeanFactory() - Configure factory (add weaver, scanner)
4. postProcessBeanFactory() - Subclass hooks
5. invokeBeanFactoryPostProcessors() - Run @Configuration processors
6. registerBeanPostProcessors() - Register BP processors
7. initMessageSource() - i18n
8. initApplicationEventMulticaster() - Event system
9. onRefresh() - Subclass hooks (creates internal beans)
10. registerListeners() - Register @EventListeners
11. finishBeanFactoryInitialization() - instantiation
12. finishRefresh() - Lifecycle, ContextRefreshedEvent
*/

@Component
public class DebugContextInitializer
        implements ApplicationContextInitializer<ConfigurableApplicationContext> {

    @Override
    public void initialize(ConfigurableApplicationContext context) {
        System.out.println("Parent: " + context.getParent());
        System.out.println("Display name: " + context.getDisplayName());
    }
}
```

## Bean Lifecycle

```java
/*
Bean instantiation lifecycle:
1. Instantiate bean (constructor)
2. Populate properties (setters, @Autowired)
3. BeanNameAware.setBeanName()
4. BeanFactoryAware.setBeanFactory()
5. ApplicationContextAware.setApplicationContext()
6. @PostConstruct method
7. init-method (if configured)
8. BeanPostProcessor.postProcessBeforeInitialization()
9. BeanPostProcessor.postProcessAfterInitialization()
10. Destroy (DisposableBean.destroy(), @PreDestroy, destroy-method)
*/

@Service
public class ComplexBean implements BeanNameAware, InitializingBean {
    private String beanName;

    @Override
    public void setBeanName(String name) {
        this.beanName = name;  // Called after construction
    }

    @Override
    public void afterPropertiesSet() {
        // Called after all properties set - use instead of constructor for Spring init
    }

    @PostConstruct
    public void init() {
        // Called after afterPropertiesSet
    }
}
```

## Key Insight

> Spring's context goes through predictable phases during refresh. Understanding this ordering helps diagnose bean creation failures, circular dependency issues, and post-processor behavior. The context is not just a bean factory — it's a full container with event propagation and lifecycle management.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| @PostConstruct throwing | Error swallowed | Use init-method or afterPropertiesSet wisely |
| Constructor with autowiring | Too many dependencies | Use setter injection or afterPropertiesSet |
| Not calling super in custom initializers | Missing context state | Always call super |
| Bean creation in refresh() | Premature bean access | Use onRefresh() hook |
