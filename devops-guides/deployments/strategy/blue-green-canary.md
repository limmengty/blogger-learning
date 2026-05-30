# Blue-Green & Canary Deployment Patterns

*A practical guide to zero-downtime deployments and progressive traffic shifting in Kubernetes*

---

## Architecture Overview

```mermaid
flow TB
    subgraph "Blue-Green Deployment"
        BGS[Service Selector: version=blue]
        BGD1[Deployment: blue v1]
        BGD2[Deployment: blue v2]
        BGP[(Traffic 100%)]

        BGD1 --> BGS
        BGD2 -.->|standby| BGS
        BGS --> BGP
    end

    subgraph "Canary Deployment"
        CGS[Service Selector: version=stable]
        CGDC[Deployment: canary v2]
        CGDS[Deployment: stable v1]
        CGT[(Traffic Split)]

        CGDS --> CGS
        CGDC --> CGS
        CGS --> CGT
    end

    subgraph "Progressive Canary"
        PC1[10% Traffic] --> PC2[30% Traffic] --> PC3[50% Traffic] --> PC4[100% Traffic]
    end
```

---

## 1. Blue-Green Deployment

### What It Is

Two identical production environments (blue and green). At any time, one serves all traffic. Deploy to the idle environment, verify, then switch traffic atomically.

### When to Use

- Database schema changes that cannot run concurrently
- Instant rollback with zero user impact
- Compliance testing in production-like environment before go-live
- Major version upgrades requiring full environment swap

### Kubernetes Implementation

#### Step 1: Deploy Blue (current version)

```yaml
# blue-green/blue-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service-blue
  labels:
    app: auth-service
    version: blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: auth-service
      version: blue
  template:
    metadata:
      labels:
        app: auth-service
        version: blue
    spec:
      containers:
        - name: auth-service
          image: registry.example.com/auth-service:v1.0.0
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
```

#### Step 2: Service Points to Blue

```yaml
# blue-green/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: auth-service
spec:
  selector:
    app: auth-service
    version: blue    # Currently serving
  ports:
    - port: 80
      targetPort: 8080
```

#### Step 3: Deploy Green (new version, standby)

```yaml
# blue-green/green-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service-green
  labels:
    app: auth-service
    version: green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: auth-service
      version: green
  template:
    metadata:
      labels:
        app: auth-service
        version: green
    spec:
      containers:
        - name: auth-service
          image: registry.example.com/auth-service:v2.0.0
          ports:
            - containerPort: 8080
```

#### Step 4: Verify Green (smoke test before switching)

```bash
# Get green pod IPs
GREEN_PODS=$(kubectl get pods -l app=auth-service,version=green -o jsonpath='{.items[*].status.podIP}')
for pod in $GREEN_PODS; do
    curl -f "http://$pod:8080/actuator/health/readiness" && echo "OK" || echo "FAIL"
done

# Run integration tests against green
kubectl run test-suite --image=registry.example.com/test-suite:latest --rm -i -- \
    --target "http://auth-service-green.auth-service.svc:8080" \
    --tests smoke
```

#### Step 5: Switch Traffic to Green (atomic)

```bash
# One command to switch all traffic
kubectl patch service auth-service -p '{"spec":{"selector":{"version":"green"}}}'

# Verify switch
kubectl get svc auth-service -o jsonpath='{.spec.selector.version}'
# Expected output: green

# Rollback if issues: switch back to blue
kubectl patch service auth-service -p '{"spec":{"selector":{"version":"blue"}}}'
```

#### Step 6: Tear Down Blue (after verification period)

```bash
# Wait for confidence period (e.g., 30 minutes or after next deploy)
kubectl delete deployment auth-service-blue
```

---

## 2. Canary Deployment

### What It Is

Run two versions simultaneously. Route a small percentage of traffic to the new version (canary) while the rest goes to stable. Gradually increase canary traffic as confidence builds.

### When to Use

- Validating new features with real production traffic
- A/B testing user experience changes
- Performance validation under real load
- Lower-risk alternative to blue-green for frequent deployments

### Implementation Approaches

#### Approach A: Kubernetes Service Weight (Nginx Ingress)

```yaml
# canary/nginx-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: auth-service
  annotations:
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "10"   # 10% to canary
spec:
  ingressClassName: nginx
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: auth-service-canary
                port:
                  number: 80
```

```yaml
# canary/canary-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service-canary
spec:
  replicas: 1    # Single canary pod
  selector:
    matchLabels:
      app: auth-service
      track: canary
  template:
    metadata:
      labels:
        app: auth-service
        track: canary
    spec:
      containers:
        - name: auth-service
          image: registry.example.com/auth-service:v2.0.0
```

#### Approach B: Argo CD Rollout (Progressive Delivery)

```yaml
# canary/rollout.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: auth-service
spec:
  replicas: 10
  strategy:
    canary:
      canaryService: auth-service-canary
      stableService: auth-service-stable
      trafficRouting:
        nginx:
          stableIngress: auth-service
      steps:
        - setWeight: 5
        - pause: {duration: 10m}
        - setWeight: 25
        - pause: {duration: 10m}
        - setWeight: 50
        - pause: {duration: 10m}
        - setWeight: 100
      canaryMetadata:
        labels:
          track: canary
      stableMetadata:
        labels:
          track: stable
```

#### Approach C: Istio VirtualService

```yaml
# canary/istio-virtualservice.yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: auth-service
spec:
  hosts:
    - auth-service
  http:
    - route:
        - destination:
            host: auth-service-stable
            subset: v1
          weight: 90
        - destination:
            host: auth-service-canary
            subset: v2
          weight: 10
---
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: auth-service
spec:
  host: auth-service
  subsets:
    - name: v1
      labels:
        version: stable
    - name: v2
      labels:
        version: canary
```

### Traffic Shifting Schedule

```mermaid
flowchart LR
    A[Deploy canary<br/>replicas=1] --> B{Traffic 10%<br/>Run for 10min}
    B --> |Pass| C[Traffic 25%<br/>Run for 10min]
    B --> |Fail| Z[Abort - Full rollback]
    C --> |Pass| D[Traffic 50%<br/>Run for 10min]
    C --> |Fail| Y[Rollback to 10%]
    D --> |Pass| E[Traffic 100%<br/>Promote stable]
    D --> |Fail| X[Rollback to 25%]
    E --> F[Delete canary]
```

### Monitoring During Canary

```bash
# Key metrics to watch during canary
# Compare stable vs canary error rates

# Prometheus queries
canary_error_rate = rate(http_server_requests_seconds_count{service="auth-service", version="canary", status=~"5.."}[5m])
stable_error_rate = rate(http_server_requests_seconds_count{service="auth-service", version="stable", status=~"5.."}[5m])

canary_p99 = histogram_quantile(0.99, rate(http_server_requests_seconds_bucket{service="auth-service", version="canary"}[5m]))
stable_p99 = histogram_quantile(0.99, rate(http_server_requests_seconds_bucket{service="auth-service", version="stable"}[5m]))
```

---

## 3. Rolling Update (Default Kubernetes)

### When to Use

- Stateless services with no schema changes
- Frequent, low-risk deployments
- When blue-green infrastructure cost is not acceptable

```yaml
# rolling-update/deployment.yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1    # Max pods that can be unavailable
      maxSurge: 1         # Max pods above desired during update
```

### Rolling Update vs Blue-Green vs Canary

| Aspect | Rolling Update | Blue-Green | Canary |
|--------|---------------|-----------|--------|
| **Downtime** | Zero (if maxUnavailable: 0) | Zero | Zero |
| **Infrastructure cost** | 1x | 2x | 1-1.2x |
| **Traffic switch** | Automatic | Atomic (service patch) | Gradual |
| **Rollback speed** | Minutes (undo rollout) | Seconds (patch back) | Minutes |
| **Database changes** | Limited (backward-compatible only) | Full control | Limited |
| **Risk validation** | Limited | Full smoke test | Real traffic |
| **Best for** | Stateless, frequent deploys | Critical changes, schema | High confidence, gradual rollout |

---

## 4. Choosing the Right Pattern

```mermaid
flowchart TD
    A[Deployment Type?] --> B{Schema change?}
    B --> |Yes| C[Blue-Green]
    B --> |No| D{How risky?}
    D --> |Critical / Compliance| C
    D --> |Feature validation| E[Canary]
    D --> |Frequent / Low risk| F[Rolling Update]
    C --> G[Test in idle env<br/>then atomically switch]
    E --> H[Deploy canary pod<br/>gradually shift traffic]
    F --> I[Update pods<br/>one by one automatically]
```

### Decision Checklist

```
Deployment Pattern Decision
├── Schema change or breaking API?  → Blue-Green
├── Need instant rollback capability?  → Blue-Green
├── Validating feature with real traffic?  → Canary
├── A/B testing user behavior?  → Canary (with metrics)
├── Stateless microservice?  → Rolling Update
├── Cost-constrained environment?  → Rolling Update or Canary
└── Multiple concurrent versions not supported?  → Blue-Green
```

---

## 5. Pre-Deployment Checklist

Before any zero-downtime deployment:

- [ ] Database migrations are backward-compatible (add column, not rename)
- [ ] API is backward-compatible (add field, don't remove)
- [ ] Health endpoints return 200 OK
- [ ] Readiness probe validates critical dependencies (DB, Redis)
- [ ] Metrics show current baseline (error rate, latency)
- [ ] Rollback plan documented and tested
- [ ] On-call engineer is aware

---

## 6. Post-Deployment Validation

```bash
#!/bin/bash
# post-deploy-verify.sh

DEPLOYMENT=$1
NAMESPACE=${2:-default}
THRESHOLD_ERROR_RATE=0.01
THRESHOLD_P99=1000

echo "Validating deployment: $DEPLOYMENT in namespace: $NAMESPACE"

# Check all pods are ready
not_ready=$(kubectl get pods -n $NAMESPACE -l app=$DEPLOYMENT --field-selector=status.phase!=Running -o name)
if [ -n "$not_ready" ]; then
    echo "FAIL: Not all pods running"
    exit 1
fi

# Check error rate via Prometheus
error_rate=$(curl -s "http://prometheus:9090/api/v1/query?query=rate(http_server_requests_seconds_count{service=\"$DEPLOYMENT\",status=~\"5..\"}[5m])" | jq -r '.data.result[0].value[1] // "0"')
if (( $(echo "$error_rate > $THRESHOLD_ERROR_RATE" | bc -l) )); then
    echo "FAIL: Error rate $error_rate exceeds threshold $THRESHOLD_ERROR_RATE"
    exit 1
fi

# Check P99 latency
p99=$(curl -s "http://prometheus:9090/api/v1/query?query=histogram_quantile(0.99, rate(http_server_requests_seconds_bucket{service=\"$DEPLOYMENT\"}[5m]))" | jq -r '.data.result[0].value[1] // "0"')
if (( $(echo "$p99 > $THRESHOLD_P99" | bc -l) )); then
    echo "FAIL: P99 latency ${p99}ms exceeds threshold ${THRESHOLD_P99}ms"
    exit 1
fi

echo "PASS: All health checks passed"
```

---

## Related Documents

- [→ Kubernetes](../kubernetes/) — Core K8s deployment patterns
- [→ Argo CD](../gitops/) — GitOps automated sync and rollback
- [→ Monitoring](../observability/) — Metrics and alerting during deploy
- [→ Security](../security/) — Network policies, RBAC
- [→ Deployment Strategy Guide](../strategy/) — Full deployment operations