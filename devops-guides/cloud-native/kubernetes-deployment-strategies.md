# Kubernetes Deployment Strategies

## What It Does

Kubernetes supports multiple deployment strategies that trade off between deployment speed, availability, and risk during updates.

## When to Use

- Deploying new versions to production
- Rolling updates across a cluster
- Traffic migration between versions
- Canary releases to validate before full rollout

## Strategy Comparison

| Strategy | Availability | Risk | Speed | Use When |
|----------|-------------|------|-------|----------|
| **Rolling Update** | High | Low | Medium | Default, most use cases |
| **Blue-Green** | Zero-downtime | Medium | Fast switch | Critical deployments |
| **Canary** | High | Medium | Gradual | Feature validation, A/B testing |
| **Recreate** | Some downtime | Low | Fast | Dev/test, non-critical |

## Rolling Update

Pods are replaced one by one. At least the minimum number of replicas stay available.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 6
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2        # Can exceed replicas by 2 during update
      maxUnavailable: 0  # No pods unavailable during update
  selector:
    matchLabels:
      app: order-service
  template:
    spec:
      containers:
        - name: order-service
          image: myregistry/order-service:v1.2.0
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 20
            periodSeconds: 5
            failureThreshold: 3
```

### How Rolling Update Works

```
Replicas: 6, maxUnavailable: 0, maxSurge: 2

Step 1: 6 old pods + 2 new pods (surge)
Step 2: 5 old pods + 3 new pods
Step 3: 4 old pods + 4 new pods
Step 4: 3 old pods + 5 new pods
Step 5: 2 old pods + 6 new pods
Step 6: 0 old pods + 6 new pods (complete)
```

## Blue-Green Deployment

Two identical environments; traffic switches instantly from blue (old) to green (new).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  selector:
    app: order-service
    slot: green          # Switch between blue/green
  ports:
    - port: 80
      targetPort: 8080
---
# Green deployment (new version)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service-green
spec:
  replicas: 6
  selector:
    matchLabels:
      app: order-service
      slot: green
  template:
    metadata:
      labels:
        app: order-service
        slot: green
    spec:
      containers:
        - name: order-service
          image: myregistry/order-service:v1.3.0
---
# Blue deployment (old version kept for rollback)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service-blue  # kept in case of rollback
```

Switch traffic: change Service selector `slot: blue` → `slot: green`.

### Blue-Green with ArgoCD / Flux

```yaml
# Application for green slot
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: order-service-green
spec:
  source:
    repoURL: https://git.example.com/k8s.git
    targetRevision: HEAD
    path: overlays/production-green
  destination:
    server: https://kubernetes.default.svc
```

## Canary Deployment

Gradually shift traffic to new version, monitoring metrics before full rollout.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service-canary
spec:
  selector:
    app: order-service
    track: canary     # Stable vs canary
  ports:
    - port: 80
      targetPort: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service-canary
spec:
  replicas: 1           # Small initial canary
  selector:
    matchLabels:
      app: order-service
      track: canary
  template:
    metadata:
      labels:
        app: order-service
        track: canary
    spec:
      containers:
        - name: order-service
          image: myregistry/order-service:v1.3.0
---

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: order-service
  annotations:
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "10"  # 10% to new version
```

### Argo Rollouts (Advanced Canary)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: order-service
spec:
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: {duration: 5m}  # Monitor for 5 minutes
        - setWeight: 50
        - pause: {duration: 10m}
        - setWeight: 100
      analysis:
        templates:
          - templateName: success-rate
        args:
          - name: service-name
            value: order-service-canary
```

## Recreate Strategy

Kills all pods before creating new ones — causes downtime.

```yaml
spec:
  strategy:
    type: Recreate
```

Use only for:
- Development/test environments
- Stateful workloads that can't support running two versions simultaneously
- Database schema migrations that require exclusive access

## Readiness vs Liveness Probes

Critical for rolling updates — these determine when pod is ready to receive traffic:

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30   # Wait before first check
  periodSeconds: 10          # Check every 10s
  failureThreshold: 3        # 3 failures = restart pod

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 10   # Wait before first check
  periodSeconds: 5           # Check every 5s
  failureThreshold: 1         # 1 failure = remove from endpoints
```

**Important**: During shutdown initiated by SIGTERM:
- Readiness probe should FAIL (stop new traffic)
- Liveness probe should stay UP (prevent restart)

If both probes report same health endpoint, Kubernetes will restart the pod instead of draining it.

## Key Insight

> **Readiness probe should fail during shutdown, not liveness.** When you receive SIGTERM, your shutdown handler should set the readiness health indicator to DOWN (so Kubernetes removes pod from load balancer) while keeping the liveness probe UP (so Kubernetes keeps the pod running. The pod exits gracefully after all in-flight requests complete).

## Deployment Checklist

- [ ] `readinessProbe` configured (not just `livenessProbe`)
- [ ] `terminationGracePeriodSeconds` >= graceful shutdown time + pre-stop sleep
- [ ] `preStop` hook with sleep (for kube-proxy propagation)
- [ ] `strategy.type` matches deployment risk tolerance
- [ ] `maxUnavailable` = 0 for zero-downtime requirements
- [ ] `maxSurge` bounded (not 100% if you need resource headroom)
