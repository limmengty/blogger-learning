# Custom Starter Development

## What It Does

A Spring Boot starter is a distributable JAR containing auto-configuration classes and default properties. It lets teams ship reusable library configurations that "just work" when added to any Spring Boot application.

## Why It Matters

Internal platform teams need to distribute shared configuration (DataSource, Redis, custom clients) across dozens of services. Without starters, each service copies+pastes configuration — inconsistency and maintenance burden.

```mermaid
flowchart TB
    subgraph Without["X Without Starter"]
        OS[OrderService]
        IS[InventoryService]
        PS[PaymentService]
        OS --> DC1[DataSource config]
        IS --> DC2[DataSource config]
        PS --> DC3[DataSource config]
        Note1["30 copies = 30 maintenance burdens"]
    end

    subgraph With["Check With Starter"]
        Dep[dependencies<br/>example-autoconfigure]
        AC[Auto-configuration]
        OS2[OrderService]
        IS2[InventoryService]
        PS2[PaymentService]
        Dep --> AC --> OS2
        AC --> IS2
        AC --> PS2
        Note2["Single source of truth"]
    end

    Without --> With

    style Without fill:#ffcdd2
    style With fill:#c8e6c9
```

## Starter Structure

```
example-starter/
├── example-starter-autoconfigure/
│   ├── src/main/java/com/example/example/
│   │   ├── ExampleAutoConfiguration.java   ← Main config
│   │   ├── ExampleProperties.java          ← @ConfigurationProperties
│   │   ├── ExampleClient.java               ← The client class
│   │   └── ExampleMetrics.java              ← Optional metrics
│   └── src/main/resources/
│       └── META-INF/
│           └── spring/
│               └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
└── example-starter/                         ← Empty POM, declaring dependency only
    └── pom.xml
```

## Auto Configuration Class

```java
@AutoConfiguration
@EnableConfigurationProperties(ExampleProperties.class)
@ConditionalOnClass(ExampleClient.class)
@ConditionalOnProperty(prefix = "app.example", name = "enabled", havingValue = "true", matchIfMissing = false)
public class ExampleAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public ExampleClient exampleClient(ExampleProperties properties) {
        return new ExampleClient(properties);
    }

    @Bean
    @ConditionalOnMissingBean
    public ExampleMetrics exampleMetrics(MeterRegistry registry) {
        return new ExampleMetrics(registry);
    }
}
```

## Configuration Properties

```java
@ConfigurationProperties(prefix = "app.example")
public class ExampleProperties {
    private String host = "localhost";
    private int port = 8080;
    private Duration timeout = Duration.ofSeconds(30);
    private boolean enabled = true;
    private RetryProperties retry = new RetryProperties();

    // Getters and setters
    public static class RetryProperties {
        private int maxAttempts = 3;
        private Duration backoff = Duration.ofMillis(500);
        // ...
    }
}
```

## Registration via AutoConfiguration.imports (Spring Boot 3.x)

```
# File: META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
# One fully qualified class name per line

com.example.example.autoconfigure.ExampleAutoConfiguration
com.example.example.autoconfigure.SecondAutoConfiguration
```

For older Spring Boot 2.x, use `spring.factories`:
```properties
# META-INF/spring.factories
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
  com.example.example.autoconfigure.ExampleAutoConfiguration
```

## Conditional Annotations Reference

```java
@ConditionalOnClass(Client.class)           // Class is on classpath
@ConditionalOnMissingBean(Client.class)     // No bean of type already defined
@ConditionalOnProperty(prefix = "app", name = "enabled", havingValue = "true")
@ConditionalOnBean(DataSource.class)       // DataSource bean exists
@ConditionalOnMissingBean(DataSource.class) // DataSource bean does NOT exist
@ConditionalOnWebApplication               // Web application
@ConditionalOnNotWebApplication            // Not web application
@ConditionalOnJava(os = JavaVersion.JAVA_17)
```

## Providing Default Properties

```java
# In autoconfigure module: src/main/resources/application.properties
# These become defaults when starter is present

app.example.host=localhost
app.example.port=8080
app.example.timeout=30s
```

## Best Practices

### 1. Always provide @ConditionalOnMissingBean

```java
@Bean
@ConditionalOnMissingBean  // Let users override your configuration
public Client client() {
    return new DefaultClient();
}
```

### 2. Expose metrics via MeterRegistry

```java
public class ExampleMetrics {
    private final Counter requestCount;
    private final Timer requestDuration;

    public ExampleMetrics(MeterRegistry registry) {
        requestCount = Counter.builder("example.client.requests")
            .description("Number of requests")
            .register(registry);
        requestDuration = Timer.builder("example.client.duration")
            .description("Request duration")
            .register(registry);
    }
}
```

### 3. Provide health indicator

```java
@Bean
@ConditionalOnClass({HealthIndicator.class, Client.class})
public HealthIndicator exampleHealthIndicator(Client client) {
    return () -> client.isHealthy() ? Health.up() : Health.down();
}
```

### 4. Version alignment

| Spring Boot Version | Required Gradle/Spring Boot Version |
|---------------------|-------------------------------------|
| 3.x | Spring Boot 3.x |
| 2.7.x | Spring Boot 2.7.x |
| 2.5.x | Spring Boot 2.5.x |

Mixing versions causes `NoSuchMethodError` at runtime.

## Key Insight

> **Starter vs Autoconfigure vs Auto-configuration only.** The starter module is just a POM dependency declaration. The autoconfigure module contains the actual configuration classes. Your consuming service only needs the autoconfigure artifact on classpath — Spring Boot discovers it via `AutoConfiguration.imports`.

## Testing the Starter

```java
@SpringBootTest
@AutoConfigureConfiguration
@EnableConfigurationProperties(ExampleProperties.class)
class ExampleAutoConfigurationTest {

    @Autowired
    ExampleClient client;  // Should be auto-wired

    @Test
    void shouldUseDefaults() {
        // Verify properties map correctly
    }
}
```

Include test dependencies:
```groovy
testImplementation 'org.springframework.boot:spring-boot-starter-test'
testImplementation 'org.springframework.boot:spring-boot-autoconfigure-test'
```
