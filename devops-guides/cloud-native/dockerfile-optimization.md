# Docker Image Optimization

## What It Does

Techniques to build smaller, faster, more secure Docker images. Smaller images mean faster builds, faster deploys, smaller storage costs, and reduced attack surface.

## Why It Matters

Unoptimized Dockerfiles are bloated:

```dockerfile
# Bad: 2GB image, 30 minute build
FROM ubuntu                           # 80MB
RUN apt-get update && apt-get install -y \
    build-essential \                # 500MB+
    python3 \                        # 300MB
    nodejs \                         # 200MB
    maven \                           # 200MB
    git \                             # 50MB
    curl \                            # 50MB
    vim \                             # 50MB
    # ... hundreds of tools used during build
COPY . /app
RUN chmod -R 777 /app
CMD ["java", "-jar", "app.jar"]
# Final size: 2.4GB, layers: 127
```

Optimized is lean:

```dockerfile
# Good: 200MB image, 3 minute build
FROM eclipse-temurin:21-jre-alpine     # 120MB
COPY --chmod=755 target/app.jar /app/app.jar
HEALTHCHECK --interval=30s CMD curl -f http://localhost:8080/actuator/health || exit 1
CMD ["java", "-XX:+UseG1GC", "-Xmx256m", "-jar", "/app/app.jar"]
# Final size: 210MB, layers: 4
```

## Multi-Stage Builds

```dockerfile
# syntax=docker/dockerfile:1.4
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
# Download dependencies first (layer caching)
RUN --mount=type=cache,target=/root/.m2 \
    mvn dependency:go-offline -B
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 \
    mvn package -DskipTests -B

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
# Only copy the artifact, not the build environment
COPY --from=build /app/target/app.jar ./app.jar
# Only root filesystem contents:
# - Java runtime (120MB)
# - Application JAR
# - Alpine OS base (3MB)
# Final size: ~180MB
```

## Layer Caching

```dockerfile
# Layer ordering: things that change LEAST should be FIRST
# Cache invalidation: COPY, RUN invalidate all subsequent layers

# GOOD: Dependency files first, source code second
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 \
    mvn dependency:go-offline -B
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 \
    mvn package -DskipTests -B

# BAD: Source code before dependencies
COPY src ./src     # Changes frequently → invalidates cache
COPY pom.xml .     # Changes less frequently → should be first
```

## Minimal Base Images

```dockerfile
# Alpine: 3MB minimal OS with apk package manager
FROM alpine:3.19
RUN apk add --no-cache openjdk21-jre
# ~125MB

# Distroless: Google minimal images, no shell, no package manager
FROM gcr.io/distroless/java17-debian11
# 80MB, contains only JDK and runtime
# Can't install packages, limited shell access

# Eclipse Temurin: OpenJDK builds from Adoptium
FROM eclipse-temurin:21-jre-alpine
# ~120MB, well-maintained, security updates

# Never use: ubuntu, debian (full OS), python (with all dev tools), node (with npm)
```

## Security Best Practices

```dockerfile
# Non-root user
FROM eclipse-temurin:21-jre-alpine
USER app
# Run as non-root user

# read-only filesystem
# docker run --read-only

# No secrets in image
# BAD: COPY credentials.json /app/
# GOOD: Mount secrets at runtime, use Docker secrets or K8s secrets

# Explicitly set UID to avoid UID collisions
RUN addgroup -S app && adduser -S app -u 10000 -G app
USER app

# Health check
HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
    CMD curl -f http://localhost:8080/actuator/health || exit 1
```

## JIB for Spring Boot

```xml
<!-- pom.xml -->
<plugin>
    <groupId>com.google.cloud.tools</groupId>
    <artifactId>jib-maven-plugin</artifactId>
    <configuration>
        <from>
            <image>eclipse-temurin:21-jre-alpine</image>
        </from>
        <to>
            <image>registry.example.com/order-service</image>
            <tags>
                <tag>${project.version}</tag>
                <tag>latest</tag>
            </tags>
        </to>
        <container>
            <jvmFlags>
                <jvmFlag>-XX:+UseG1GC</jvmFlag>
                <jvmFlag>-Xmx256m</jvmFlag>
            </jvmFlags>
            <ports>
                <port>8080</port>
            </port>
            <readinessProbe>
                <httpGet>
                    <path>/actuator/health/readiness</path>
                    <port>8080</port>
                </httpGet>
            </readinessProbe>
        </container>
    </configuration>
</plugin>
```

```bash
# Build without Docker daemon
mvn compile jib:build -DskipTests

# Build to Docker tarball locally
mvn compile jib:dockerBuild -DskipTests
```

## Docker Build Secrets

```dockerfile
# Mount secret for dependency downloading
RUN --mount=type=secret,id=npmrc \
    npm install --production

# Or for Maven settings
RUN --mount=type=cache,target=/root/.m2 \
    --mount=type=secret,id=mvnsettings \
    MAVEN_CONFIG=$(cat /run/secrets/mvnsettings) \
    mvn package -DskipTests
```

## Image Size Monitoring

```bash
# Check image sizes in CI
docker images --format "{{.Repository}}:{{.Tag}} {{.Size}}"

# Build with size output
DOCKER_BUILDKIT=1 docker build --progress=plain -t app .

# Analyze build layers
dive app:latest
```

## Key Insight

> **Each layer in your image has cost — minimize layers, minimize size, remove anything your application doesn't need at runtime.** The build environment (compilers, build tools) should exist only in intermediate stages. Use multi-stage builds and layer caching to keep images lean and builds fast.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Including build tools in final image | Bloats image, security risk | Use multi-stage build |
| No layer caching strategy | Slow builds | Order COPY commands to maximize cache hits |
| Running as root | Security vulnerability | USER directive |
| Using `:latest` tag | Non-reproducible | Use specific version tags |
| Not setting memory limits | Unbounded resource usage | Limit with `-m` in docker run |
