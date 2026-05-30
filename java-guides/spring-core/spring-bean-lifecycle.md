# Spring Bean Lifecycle

## What It Does

Spring beans pass through a well-defined lifecycle from instantiation to destruction. Hooks exist at each phase for initialization logic, property setting, and cleanup.

## Lifecycle Phases

```mermaid
flowchart TB
    subgraph INSTANTIATION["1. Instantiation"]
        I1["new MyBean()"]
    end

    subgraph POPULATE["2. Populate Properties"]
        I2["Set bean property values"]
        I3["Inject other beans (autowiring)"]
    end

    subgraph AWARE_INTERFACES["Aware Interfaces"]
        I4["BeanNameAware<br/>setBeanName(name)"]
        I5["BeanFactoryAware<br/>setBeanFactory(beanFactory)"]
        I6["ApplicationContextAware<br/>setApplicationContext(context)"]
    end

    subgraph POST_PROCESS["3. BeanPostProcessor"]
        PP1["postProcessBeforeInitialization()"]
    end

    subgraph INIT["4. Initialization"]
        PC["@PostConstruct called"]
        IPS["InitializingBean.afterPropertiesSet()"]
        BM["@Bean(init='...') called"]
        CM["Custom init method called"]
    end

    subgraph POST_INIT["5. BeanPostProcessor"]
        PP2["postProcessAfterInitialization()"]
    end

    subgraph READY["BEAN READY FOR USE"]

    subgraph DESTROY["6. Destruction"]
        D1["DisposableBean.destroy()"]
        PD["@PreDestroy called"]
        CD["Custom destroy method called"]
    end

    I1 --> I2 --> I3 --> I4 --> I5 --> I6 --> PP1 --> PC
    PC --> IPS --> BM --> CM --> PP2 --> READY
    READY --> D1 --> PD --> CD

    style INSTANTIATION fill:#e3f2fd
    style POPULATE fill:#e3f2fd
    style AWARE_INTERFACES fill:#bbdefb
    style POST_PROCESS fill:#bbdefb
    style INIT fill:#c8e6c9
    style POST_INIT fill:#bbdefb
    style READY fill:#fff9c4
    style DESTROY fill:#ffcdd2
```

## Initialization Hooks

### @PostConstruct

```java
@Service
public class CacheWarmupService {
    private final ProductRepository productRepository;
    private Map<UUID, ProductDTO> productCache;

    @PostConstruct
    public void warmup() {
        // Runs after bean is created AND dependencies injected
        log.info("Warming up product cache");
        productCache = productRepository.findAll().stream()
            .map(this::toDTO)
            .collect(Collectors.toMap(ProductDTO::getId, Function.identity()));
    }
}
```

### InitializingBean

```java
@Service
public class ComplexInitService implements InitializingBean {
    @Override
    public void afterPropertiesSet() throws Exception {
        // Alternative to @PostConstruct
        // Less commonly used directly (more legacy Spring 2.x pattern)
    }
}
```

### @Bean init / destroy

```java
@Configuration
public class BeanConfig {
    @Bean(initMethod = "init", destroyMethod = "cleanup")
    public DataSource dataSource() {
        return new HikariDataSource();
    }

    // in DataSource class:
    public void init() {
        log.info("DataSource initialized");
    }

    public void cleanup() {
        log.info("DataSource shutting down");
    }
}
```

## Destruction Hooks

### @PreDestroy

```java
@Service
public class ResourceCleanupService {
    private final FileService fileService;

    @PreDestroy
    public void cleanup() {
        // Close file handles, cancel background threads
        log.info("Cleaning up resources before shutdown");
    }
}
```

### DisposableBean

```java
@Service
public class GracefulCleanup implements DisposableBean {
    @Override
    public void destroy() throws Exception {
        // Legacy pattern
    }
}
```

## SmartInitializingSingleton

Use when you need to run logic after ALL singleton beans are created:

```java
@Component
public class ServiceRegistry implements SmartInitializingSingleton {
    private final Map<String, Service> services = new ConcurrentHashMap<>();

    @Override
    public void afterSingletonsInstantiated() {
        // All @Service beans are ready
        // Useful for self-registration patterns, warmup aggregates
        log.info("All {} singleton beans initialized", services.size());
    }
}
```

## BeanFactoryPostProcessor — Before Beans Created

```java
@Component
public class ConfigurationOverride implements BeanFactoryPostProcessor {
    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory bf) {
        // Modify bean definitions BEFORE any beans are created
        // Can get bean definitions but not bean instances
        BeanDefinition bd = bf.getBeanDefinition("dataSource");
        bd.setLazyInit(true);

        // Override property values
        bd.getPropertyValues().add("username", "override_user");
    }
}
```

## BeanPostProcessor — Around Bean Creation

```java
@Component
public class TracingBeanPostProcessor implements BeanPostProcessor {
    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) {
        log.debug("About to initialize bean: {}", beanName);
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        log.debug("Bean initialized: {}", beanName);
        return bean;
    }

    // For conditional processing
    @Override
    public int getOrder() {
        return Ordered.LOWEST_PRECEDENCE;
    }
}
```

## Custom Scopes

### Prototype Bean Behavior

```java
@Scope("prototype")
@Service
public class RequestScopedProcessor {
    // Each .getBean() call creates new instance
    // Spring does NOT track prototype destruction automatically
    // Client must manually destroy if cleanup needed:

    public void process() {
        RequestScopedProcessor processor = ctx.getBean(RequestScopedProcessor.class);
        try {
            processor.doWork();
        } finally {
            ((ConfigurableBeanFactory) ctx.getAutowireCapableBeanFactory())
                .destroyBean(RequestScopedProcessor.class, processor);
        }
    }
}
```

## Startup Ordering

Spring does NOT guarantee annotation-based ordering unless `@Order` is present:

```java
// For @PostConstruct ordering:
@PostConstruct
@Order(1)  // Lower = runs first
public void first() { ... }

@PostConstruct
@Order(2)
public void second() { ... }

// Better: use ApplicationListener<ContextRefreshedEvent>
@Component
public class StartupSequence {
    @EventListener
    public void onContextRefreshed(ContextRefreshedEvent e) {
        // All @PostConstruct done here
    }
}
```

## Key Insight

> **@PostConstruct runs after dependency injection but before the bean is used.** If your `@PostConstruct` tries to call another bean method that itself has `@PostConstruct`, that bean might not be fully initialized yet. Use `SmartInitializingSingleton.afterSingletonsInstantiated()` for cross-bean initialization that must run after ALL beans are ready.

## Lifecycle Annotations Summary

| Phase | Annotation | Interface | @Bean attribute |
|-------|-----------|-----------|----------------|
| Before init | — | — | — |
| Init | `@PostConstruct` | `InitializingBean.afterPropertiesSet()` | `init = "methodName"` |
| Use | — | — | — |
| Destroy | `@PreDestroy` | `DisposableBean.destroy()` | `destroy = "methodName"` |

## Startup Sequence Logging

```yaml
# Enable debug logging to trace lifecycle
logging:
  level:
    org.springframework.beans: DEBUG
    org.springframework.context: DEBUG
```
