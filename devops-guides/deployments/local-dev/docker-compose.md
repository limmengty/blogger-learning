# 6. Docker Compose for Development

## Overview

Docker Compose is a tool for defining and running multi-container Docker applications. While Kubernetes targets production, Docker Compose excels at local development, testing, and CI environments where you need multiple services running on a single host.

**Why Docker Compose:**
- Define all services in one YAML file — no manual `docker run` chains
- Reproducible environment — same setup on every developer machine
- Fast startup — `docker compose up` brings up everything in seconds
- Service discovery via DNS — containers communicate by service name
- Volume mounts for live code reloading — no rebuild needed for code changes
- Easy cleanup — `docker compose down` removes everything

---

## Related Documents

- [→ Kubernetes](../kubernetes/) — Production container orchestration
- [→ GitLab CI/CD](../cicd/) — Docker in CI/CD pipelines
- [→ Security](../security/) — Container hardening (non-root, minimal images, scanning)
- [→ Deployment Strategy](../strategy/) — Deployment-time validation

---

## Core Concepts

### Key Terms

| Term | Description |
|------|-------------|
| **Service** | A container definition with its configuration |
| **Volume** | Persistent storage that survives container restarts |
| **Network** | Isolated network where containers communicate |
| **Compose File** | `docker-compose.yml` defining the entire stack |
| **Project** | A collection of services with shared name prefix |

### Version Reference

```yaml
# Always specify version — behavior varies by version
version: "3.9"  # Latest stable

services:
  app:
    image: myapp:latest
```

---

## Basic Docker Compose File

```yaml
# docker-compose.yml
version: "3.9"

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=development
      - DB_HOST=postgres
    depends_on:
      - postgres
      - redis
    volumes:
      - ./src:/app/src  # Live reload mount
    networks:
      - backend

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    networks:
      - backend

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    networks:
      - backend

volumes:
  postgres_data:  # Named volume persists data

networks:
  backend:  # Isolated network for service-to-service communication
```

---

## Multi-Container Patterns

### Microservices with API Gateway

```yaml
version: "3.9"

services:
  api-gateway:
    build: ./api-gateway
    ports:
      - "80:80"
    depends_on:
      - auth-service
      - order-service
      - product-service
    networks:
      - microservices

  auth-service:
    build: ./auth-service
    environment:
      - SPRING_PROFILES_ACTIVE=development
      - DB_HOST=postgres
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - microservices

  order-service:
    build: ./order-service
    environment:
      - SPRING_PROFILES_ACTIVE=development
      - DB_HOST=postgres
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - microservices

  product-service:
    build: ./product-service
    environment:
      - SPRING_PROFILES_ACTIVE=development
      - DB_HOST=postgres
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - microservices

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d mydb"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - microservices

networks:
  microservices:

volumes:
  postgres_data:
```

### Running Services in Dependency Order

```yaml
services:
  postgres:
    image: postgres:16-alpine
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d mydb"]
      interval: 5s
      timeout: 5s
      retries: 5

  app:
    depends_on:
      postgres:
        condition: service_healthy  # Wait for healthy, not just started
      redis:
        condition: service_started
```

---

## Health Checks

### Container-Level Health Check

```yaml
services:
  postgres:
    image: postgres:16-alpine
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d mydb"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s

  app:
    depends_on:
      postgres:
        condition: service_healthy
```

### Application-Level Health Check

```yaml
services:
  app:
    build: .
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

---

## Environment Variables

###.env File

```bash
# .env file
COMPOSE_PROJECT_NAME=myapp
POSTGRES_DB=mydb
POSTGRES_USER=user
POSTGRES_PASSWORD=password
REDIS_PASSWORD=redispass
```

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
```

### Multiple Environment Files

```yaml
services:
  app:
    env_file:
      - .env.common
      - .env.development  # Overrides common
```

---

## Volume Mounts

### Bind Mounts (live code reload)

```yaml
services:
  app:
    build: .
    volumes:
      - ./src:/app/src:ro        # Read-only source code
      - ./config:/app/config:ro  # Read-only config
```

### Named Volumes (persistent data)

```yaml
services:
  postgres:
    image: postgres:16-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### Temporary File Mount

```yaml
services:
  app:
    tmpfs:
      - /tmp:size=100m,mode=1777
```

---

## Networks

### Custom Networks

```yaml
services:
  app:
    networks:
      - frontend
      - backend

  postgres:
    networks:
      - backend  # Postgres not accessible from frontend

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true  # No external access
```

### DNS Resolution

Containers can reach each other by service name:
```bash
# From app container
psql -h postgres -U user -d mydb
redis-cli -h redis
```

---

## Building with Docker Compose

### Build and Run

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        JAR_FILE: build/libs/app.jar
    image: myapp:latest  # Optional: tagged image name
```

```bash
# Build and start
docker compose up --build

# Build without starting
docker compose build

# Rebuild without cache
docker compose build --no-cache
```

### Build Arguments

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        BUILD_VERSION: "1.2.3"
        JDK_VERSION: "21"
```

```dockerfile
# Dockerfile
ARG JDK_VERSION
FROM eclipse-temurin:${JDK_VERSION}-alpine
```

---

## Scaling Services

```bash
# Scale app service to 3 replicas
docker compose up -d --scale app=3

# Scale with port conflicts handled
docker compose up -d --scale app=3 -p 8080:8080
```

Note: When scaling, you need a reverse proxy or load balancer to distribute traffic across replicas. For local dev, keep `scale: 1`.

---

## Logging and Debugging

### View Logs

```bash
# All services
docker compose logs

# Follow log stream
docker compose logs -f

# Specific service
docker compose logs -f app

# Last 100 lines
docker compose logs --tail 100 app
```

### Execute Commands in Container

```bash
# Open shell in running container
docker compose exec app sh

# Run against specific container (scaled)
docker compose exec app-1 sh

# Run database client
docker compose exec postgres psql -U user -d mydb
```

### Inspect Container

```bash
# View container details
docker compose ps

# Inspect running container
docker compose exec app cat /app/config/application.yml
```

---

## Common Patterns

### Pattern 1: Database with Persistent Volume

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d mydb"]

volumes:
  postgres_data:
```

### Pattern 2: Redis with Password

```yaml
services:
  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD}
    ports:
      - "6379:6379"
```

### Pattern 3: Full-Stack with Multiple Dockerfiles

```yaml
services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    volumes:
      - ./frontend/src:/app/src
    environment:
      - API_URL=http://localhost:8080

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile.dev
    ports:
      - "8080:8080"
    volumes:
      - ./backend/src:/app/src
    environment:
      - SPRING_PROFILES_ACTIVE=development
      - DB_HOST=postgres
    depends_on:
      postgres:
        condition: service_healthy
```

---

## Docker Compose in CI/CD

### Use Same Compose File in CI

```yaml
# docker-compose.yml (production-ready)
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
```

```bash
# In CI pipeline
docker compose up -d --build
docker compose exec -T app ./gradlew test
docker compose logs app
```

### Docker Compose Config Validation

```bash
# Validate and show merged config
docker compose config

# Validate without running
docker compose config --quiet
```

---

## Next Steps

- **[→ Kubernetes](../kubernetes/)** — for production container orchestration
- **[→ Argo CD](../gitops/)** — for GitOps workflows in Kubernetes
- **[→ Terraform](../iac/)** — for provisioning the infrastructure running Docker