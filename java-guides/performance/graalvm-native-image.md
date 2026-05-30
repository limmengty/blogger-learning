# GraalVM Native Image for Spring Boot

## What It Does

Compiles Java applications ahead-of-time into native executables, dramatically reducing startup time and memory footprint. Ideal for containers and serverless workloads.

## Why It Matters

```
JVM Application:
Container Start → JVM starts → Bytecode interpreted → JIT compiles → Ready
Time: 2-10 seconds                      Time: 30-120 seconds

Native Image:
Container Start → Ready
Time: 50-200ms
Memory: 50-100MB vs 300-500MB
```

## Build Configuration

```xml
<!-- pom.xml -->
<plugin>
    <groupId>org.graalvm.buildtools</groupId>
    <artifactId>native-maven-plugin</artifactId>
    <configuration>
        <buildArgs>
            --initialize-at-build-time=org.springframework.boot.loader.JarLauncher
            --no-fallback
        </buildArgs>
    </configuration>
</plugin>
```

## Spring Boot 3.x Native Support

```properties
# application.properties
spring.main.banner-mode=off
spring.native.remove-jmx-support=true
spring.sbean.ignore.patch=false
```

### Build Command

```bash
# Build native image
./mvnw -Pnative native:compile

# Or with Docker (no local GraalVM needed)
./mvnw -Pnative spring-boot:build-image
```

## Configuration for AOT

```java
// For dynamic proxies and reflection (required by many Spring libraries)
@ImportRuntimeHints(ProductServiceRuntimeHints.class)
public class ProductService {
    // ...
}

public class ProductServiceRuntimeHints implements RuntimeHintsRegistrar {
    @Override
    public void registerHints(Hints hints, ClassLoader classLoader) {
        // Register reflection for Product entity
        hints.reflection().registerType(Product.class, HintBuilder.INTENSIVE);
    }
}
```

## Reflection Configuration

```java
// META-INF/native-image/reflect-config.json
[
  {
    "name": "com.example.entity.Order",
    "allDeclaredConstructors": true,
    "allDeclaredMethods": true,
    "allDeclaredFields": true,
    "allPublicMethods": true
  },
  {
    "name": "com.example.entity.OrderLine",
    "allDeclaredConstructors": true,
    "allDeclaredMethods": true
  }
]
```

## Resource Configuration

```json
// META-INF/native-image/resource-config.json
{
  "resources": {
    "includes": [
      {"pattern": "org/springframework/boot/logging/.*"},
      {"pattern": "META-INF/resources/.*"},
      {"pattern": "static/.*"},
      {"pattern": "templates/.*"},
      {"pattern": "db/migration/.*"}
    ]
  }
}
```

## Limitations

| Not Supported | Workaround |
|--------------|------------|
| Dynamic class loading | Pre-register classes, use Class.forName alternatives |
| Reflection without config | Add to reflect-config.json |
| JMX (default) | Disable with spring.native.remove-jmx-support=true |
| Late binding of native libraries | Use static linking or GraalVM reachability metadata |
| Some bytecode manipulation | Use static proxies where possible |

## Spring AOT Processing

```java
// Build-time bean processing
@Component
public class MyServiceAotProcessor implements BeanFactoryGenerationalClassFactoring {
    @Override
    public GenerationType getGenerationType() {
        return GenerationType.BUILD_TIME;
    }
}
```

## Key Insight

> Native image works best for services that start fresh frequently — Kubernetes pods, serverless functions, short-lived containers. For long-running services where JVM JIT optimization pays off, the startup savings may not justify the build complexity and limitations.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Using reflection without config | Runtime errors, missing classes | Add to reflect-config.json |
| Build without GraalVM reachability metadata | Incomplete image | Use Spring Native's hint APIs |
| Expecting JVM perf from native | Different optimization profile | Test thoroughly, understand JIT vs AOT |
| Overly dynamic applications | Native image can't handle | Use GraalVM reachability metadata or stay on JVM |