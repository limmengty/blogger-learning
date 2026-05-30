# Autoconfiguration Deep Dive

## What It Does

Spring Boot's mechanism for automatically configuring beans based on classpath presence and property settings. Enables "just works" defaults while remaining customizable.

## Why It Matters

Without autoconfiguration, you'd configure everything by hand:

```java
// Without autoconfiguration:
@Configuration
public class DatabaseConfig {
    @Bean
    public DataSource dataSource() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl(env.getProperty("db.url"));
        config.setUsername(env.getProperty("db.username"));
        config.setPassword(env.getProperty("db.password"));
        config.setMaximumPoolSize(10);
        // ... 50 more lines of configuration
        return new HikariDataSource(config);
    }

    @Bean
    public JdbcTemplate jdbcTemplate(DataSource ds) {
        return new JdbcTemplate(ds);
    }

    @Bean
    public TransactionManager txManager(DataSource ds) {
        return new DataSourceTransactionManager(ds);
    }
}

// With autoconfiguration:
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/mydb
    username: user
    password: pass
# Done! Spring Boot auto-configures DataSource, JdbcTemplate, TransactionManager
```

## Autoconfiguration Structure

```java
// Each autoconfiguration is a @Configuration class
// with @Conditional annotations

@Configuration
@ConditionalOnClass(DataSource.class)           // DataSource on classpath
@ConditionalOnProperty(                        // spring.datasource.url present
    prefix = "spring.datasource",
    name = "url"
)
@ConditionalOnMissingBean(DataSource.class)     // No user-provided DataSource
@EnableConfigurationProperties(DataSourceProperties.class)
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public DataSource dataSource(DataSourceProperties properties) {
        return createDataSource(properties);
    }
}
```

## Creating Custom Autoconfiguration

```java
// Step 1: Create the configuration properties
@ConfigurationProperties(prefix = "myapp.cache")
public class CacheProperties {
    private int ttlSeconds = 300;
    private int maxSize = 1000;
    private boolean enabled = true;

    // getters/setters
}

// Step 2: Create the autoconfiguration
@Configuration
@ConditionalOnClass(CacheManager.class)
@ConditionalOnProperty(prefix = "myapp.cache", name = "enabled", havingValue = "true", matchIfMissing = false)
@EnableConfigurationProperties(CacheProperties.class)
public class CacheAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public CacheManager cacheManager(CacheProperties props) {
        return new CaffeineCacheManagerBuilder()
            .expireAfterWrite(Duration.ofSeconds(props.getTtlSeconds()))
            .maximumSize(props.getMaxSize())
            .build();
    }
}

// Step 3: Register in META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
// (Spring Boot 3.x)
```

## Conditional Annotations

```java
/*
Common @Conditional annotations:

@ConditionalOnClass        - Class exists on classpath
@ConditionalOnMissingClass  - Class NOT on classpath
@ConditionalOnBean         - Bean already exists
@ConditionalOnMissingBean   - Bean NOT yet created
@ConditionalOnProperty      - Property matches condition
@ConditionalOnResource     - Resource exists on classpath
@ConditionalOnWarDeployment - Running in WAR context
@ConditionalOnNotWarDeployment - Not WAR context
@ConditionalOnWebApplication - Using web framework
@ConditionalOnNotWebApplication - Not web
@ConditionalOnCloudPlatform - Running on specific cloud
*/

// Example: Only configure if Redis is on classpath
@Configuration
@ConditionalOnClass(StringRedisTemplate.class)
@EnableConfigurationProperties(RedisProperties.class)
public class RedisAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean(StringRedisTemplate.class)
    public StringRedisTemplate stringRedisTemplate(
            RedisConnectionFactory factory) {
        return new StringRedisTemplate(factory);
    }
}
```

## Autoconfiguration Internals

```java
/*
Spring Boot's autoconfiguration chain:
1. @EnableAutoConfiguration triggers
2. AutoConfigurationImportSelector called
3. Reads META-INF/spring.factories (Spring Boot 2.x)
   or META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports (Spring Boot 3.x)
4. Loads all registered autoconfiguration classes
5. Applies @Conditional checks to each
6. Resolves @EnableConfigurationProperties properties
7. Creates beans that passed all conditions
8. Applies bean post processing

Important: Order matters!
@AutoConfigureBefore / @AutoConfigureAfter control ordering
@AutoConfigureOrder for subtle ordering without dependency
*/

// Controlling order:
@Configuration
@AutoConfigureAfter(DataSourceAutoConfiguration.class)
@AutoConfigureOrder(0)  // Very early
public class CacheAutoConfiguration {
    // Runs after DataSource but with low priority
}
```

## Spring Boot 3.x Changes

```properties
# Spring Boot 2.x used spring.factories
# META-INF/spring.factories:
# org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
#   com.example.CacheAutoConfiguration

# Spring Boot 3.x uses AutoConfiguration.imports
# META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports:
# com.example.CacheAutoConfiguration
```

## Key Insight

> **Autoconfiguration uses @Conditional annotations to enable beans only when needed and not overridden.** The order is determined by @AutoConfigureBefore/After. Always check that your @Conditional conditions don't conflict with other autoconfiguration.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Overly broad @ConditionalOnClass | Configures when not needed | Add specific property check |
| Missing @ConditionalOnMissingBean | Overrides user beans | Always add for user customization |
| Disabling autoconfiguration incorrectly | Breaks other configs | Use property to disable, not exclusion |
| Not using EnableConfigurationProperties | Properties don't bind | Always annotate properties class |
