# Security in Docker Containers

## What It Does

Hardening container images and Kubernetes deployments against security threats. Covers image security, runtime security, network policies, and secrets management.

## Why It Matters

Containers share the kernel — a container escape affects the entire host:

```
Container Security Concerns:
1. Image vulnerabilities: Outdated base images with known CVEs
2. Secrets in images: Passwords baked into layers
3. Runtime privileges: Containers running as root
4. Network access: Containers can reach each other freely
5. Resource abuse: Container DoS affecting other containers
```

## Image Hardening

```dockerfile
# syntax=docker/dockerfile:1.4

# Use minimal base image
FROM eclipse-temurin:21-jre-alpine

# Create non-root user
RUN addgroup -S app && adduser -S app -u 10000 -G app

# Use distroless or scratch for production
FROM gcr.io/distroless/java17-debian11
COPY --from=build /app/app.jar /app/app.jar
USER nonroot
ENTRYPOINT ["/app/app.jar"]
```

```dockerfile
# Security-related best practices
# No package manager access
# No shell
# read-only root filesystem
# Health check without shell
```

## Kubernetes Security Context

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: order-service
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10000
    runAsGroup: 10000
    fsGroup: 10000
  containers:
    - name: order-service
      image: order-service:latest
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
      resources:
        limits:
          memory: 256Mi
          cpu: 500m
        requests:
          memory: 128Mi
          cpu: 100m
```

## Network Policies

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: order-service-policy
spec:
  podSelector:
    matchLabels:
      app: order-service
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api-gateway
      ports:
        - port: 8080
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: database
      ports:
        - port: 5432
    - to:
        - podSelector:
            matchLabels:
              app: cache
      ports:
        - port: 6379
    - to:
        - namespaceSelector: {}  # Allow DNS
      ports:
        - port: 53
```

## Container Scanning

```bash
# Scan image for vulnerabilities
trivy image order-service:latest

# Inline in Dockerfile
# syntax=docker/dockerfile:1.4
RUN --mount=type=cache,target=/root/.cache/trivy \
    trivy image \
    --severity HIGH,CRITICAL \
    --exit-code 1 \
    --no-progress \
    order-service:latest

# GitHub Actions integration
- name: Trivy Vulnerability Scanner
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: order-service:latest
    format: 'sarif'
    severity: 'HIGH,CRITICAL'
    exit-code: '1'
```

## Key Insight

> **Defense in depth: scan images for CVEs, run containers as non-root, use read-only root filesystem, restrict network access with policies, and store secrets in Vault or Kubernetes secrets.** Container security is a continuous process — images go stale and new vulnerabilities appear.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Running as root in container | Container escape = host compromise | USER directive, runAsNonRoot |
| Latest tag in image | Non-reproducible, possible CVE | Use specific version tags |
| No resource limits | Resource exhaustion attacks | Set memory/CPU limits |
| Privileged containers | Full host access | Never use privileged mode |
| Network access unconstrained | Lateral movement | Network policies |
