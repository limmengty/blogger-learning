# Spring Factory FactoryBean

## What It Does

FactoryBean is a Spring interface for creating objects via factory pattern, where the bean itself acts as a factory. Enables custom instantiation logic beyond standard constructor-based bean creation.

## Why It Matters

Without FactoryBean, you can't customize bean creation:

```
Scenarios where FactoryBean is needed:
1. Creating beans from apipeline API (DataSource, TransactionManager)
2. Builder-style bean creation with fluent API3. Creating multiple bean variants from single implementation
4. Dynamic bean creation based on configuration

Without FactoryBean:
- Use @Bean methods with manual new X()
- Encode all creation logic in configuration classes
- Cannot participate in Spring's bean lifecycle

With FactoryBean:
- Bean creation encapsulates in factory
- Factory is a Spring bean itself (can inject dependencies)Factory participates in Spring's lifecycle (InitDestroy, Aware)
```

## Basic FactoryBean Pattern

```java
@Component
public class OrderClientFactoryBean implements FactoryBean<OrderClient> {
    private final RestTemplate restTemplate;
    private final OrderClientProperties properties;

    @Override
    public OrderClient getObject() {
        return OrderClient.builder()
            .baseUrl(properties.getBaseUrl())
            .timeout(properties.getTimeout())
            .restTemplate(restTemplate)
            .build();
    }

    @Override
    public Class<?> getObjectType() {
        return OrderClient.class;
    }

    @Override
    public boolean isSingleton() {
        return true;  // Single instance
    }
}
```

## Multi-Instance FactoryBean

```java
@Component
public class DataSourceFactoryBean implements FactoryBean<DataSource> {
    private final Map<String, DataSourceProperties> dataSourceConfigs;

    @Override
    public DataSource getObject() {
        return createDataSource(primaryConfig);
    }

    @Override
    public Class<?> getObjectType() {
        return DataSource.class;
    }

    @Override
    public boolean isSingleton() {
        return false;  // Return new instance each time
    }
}

// Usage with qualifier to distinguish instances
@Bean(name = "primary")
public DataSource primaryDataSource(DataSourceFactoryBean factory) {
    return factory.getObject();  // Gets new instance
}

@Bean(name = "replica")
public DataSource replicaDataSource(DataSourceFactoryBean factory) {
    return factory.getObject();  // Gets another new instance
}
```

## Builder-Style FactoryBean

```java
@Component
public class WebClientBuilderFactory implements FactoryBean<WebClient> {
    private final WebClient.Builder builder;

    public WebClientBuilderFactory(ObjectProvider<WebClientSslConfigurer> sslConfigurers) {
        this.builder = WebClient.builder()
            .codecs(configurer -> configurer
                .defaultCodecs()
                .maxInMemorySize(256 * 1024));
        
        sslConfigurers.ifAvailable(configurer ->
            configurer.configureSsl(this.builder));
    }

    @Override
    public WebClient getObject() {
        return builder.build();
    }

    @Override
    public Class<?> getObjectType() {
        return WebClient.class;
    }
}

@Service
public class WebClientSslConfigurer {
    private final SSLContext sslContext;

    public void configureSsl(WebClient.Builder builder) {
        builder
            .clientConnector(new ReactorClientHttpConnector(
                HttpClient.create()
                    .secure(ssl -> ssl.sslContext(sslContext))
            ));
    }
}
```

## FactoryBean for Infrastructure Beans

```java
@Component
public class TransactionManagerFactoryBean implements FactoryBean<PlatformTransactionManager> {
    private final DataSource dataSource;

    @Override
    public PlatformTransactionManager getObject() {
        DataSourceTransactionManager manager = 
            new DataSourceTransactionManager(dataSource);
        manager.setDefaultTimeout(30);
        return manager;
    }

    @Override
    public Class<?> getObjectType() {
        return PlatformTransactionManager.class;
    }
}

@Component
public class ObjectMapperFactoryBean implements FactoryBean<ObjectMapper> {
    @Override
    public ObjectMapper getObject() {
        return new ObjectMapper()
            .registerModule(new JavaTimeModule())
            .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
            .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
    }

    @Override
    public Class<?> getObjectType() {
        return ObjectMapper.class;
    }
}
```

## BeanFactory Implementation Comparison

```java
/*
FactoryBean vs @Bean in @Configuration:
Both create beans, but with different use cases:

FactoryBean:
- Can participate in Spring bean lifecycle
- Can implement InitializingBean, DisposableBean
- Can inject other Spring beans easily
- Better for infrastructure beans (DataSource, TransactionManager)
- Can be affected by bean post processors

@Bean methods:
- Simpler for straightforward creation
- Good for creating third-party objects
- Cannot use @Autowired fields directly (use method params)
- No lifecycle callbacks unless manually added
*/

@Configuration
public class FactoryBeanVsBeanConfig {
    @Autowired
    private BeanFactory beanFactory;

    @Bean
    public DataSource dataSourceViaBean() {
        // @Bean approach
        HikariConfig config = new HikariConfig();
        return new HikariDataSource(config);
    }

    // FactoryBean approach for same DataSource:
    // Create a @Component class implementing FactoryBean<DataSource>
}
```

## Key Insight

> **FactoryBean is for infrastructure beans where creation logic needs to participate in Spring's lifecycle or requires dependency injection.** For simple object creation, @Bean methods are simpler. Use FactoryBean when you need the factory itself to be a Spring bean with access to other dependencies.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| FactoryBean for simple objects | Overengineering | Use @Bean methods |
| Returning wrong class in getObjectType | Container confusion | Return accurate class |
| isSingleton returning wrong value | Not shared when needed | Return true only if truly singleton |
| Creating new instance each time but should cache | Performance | Implement proper caching |
