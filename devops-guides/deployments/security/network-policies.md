# Kubernetes Network Policies

*A practical guide to securing service-to-service communication with NetworkPolicy*

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph "Default State (No Policy)"
        PUB[Public Internet]
        SVC[auth-service]
        DB[(PostgreSQL)]

        PUB --> SVC
        SVC --> DB
    end

    subgraph "With NetworkPolicy (Secure)"
        PUB2[Public Internet]
        SVC2[auth-service]
        DB2[(PostgreSQL)]
        REDIS[(Redis)]

        PUB2 -.x SVC2
        SVC2 -->|only from frontend| DB2
        SVC2 -->|only from frontend| REDIS2
    end
```

---

## 1. Default-Deny All

### Why Default-Deny First

Without any NetworkPolicy, all pods can communicate with all other pods. A default-deny ensures only explicitly allowed traffic is permitted.

```yaml
# security/default-deny-all.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: auth-service
spec:
  podSelector: {}   # Matches all pods in namespace
  policyTypes:
    - Ingress
    - Egress
```

### Apply to Every Namespace

```yaml
# security/default-deny-all-namespaces.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  # No namespace = applies to this namespace only
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

```bash
# Apply to all production namespaces
for ns in auth-service order-service product-service; do
    kubectl apply -f default-deny-all.yaml -n $ns
done
```

---

## 2. Web Service (HTTP API)

### Allow Ingress from Ingress Controller Only

```yaml
# security/auth-service-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: auth-service-policy
  namespace: auth-service
spec:
  podSelector:
    matchLabels:
      app: auth-service
  policyTypes:
    - Ingress
    - Egress

  # Allow traffic from Ingress Controller only
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: ingress-nginx
        - podSelector:
            matchLabels:
              app: nginx-ingress
      ports:
        - protocol: TCP
          port: 8080

  # Allow DNS for service discovery
  egress:
    - to:
        - namespaceSelector: {}
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
```

### Allow Egress to Database

```yaml
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - protocol: TCP
          port: 5432
    - to:
        - namespaceSelector: {}
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
```

---

## 3. Database (PostgreSQL)

### Allow Ingress from App Services Only

```yaml
# security/postgres-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-network-policy
  namespace: database
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
    - Ingress
    - Egress

  ingress:
    # Only allow from application namespaces
    - from:
        - namespaceSelector:
            matchLabels:
              name: auth-service
        - namespaceSelector:
            matchLabels:
              name: order-service
        - namespaceSelector:
            matchLabels:
              name: product-service
      ports:
        - protocol: TCP
          port: 5432

  egress: []   # No egress needed for database
```

### Complete Database Namespace Policy

```yaml
# security/database-namespace-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-policy
  namespace: database
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              environment: production
          podSelector:
            matchLabels:
              app.kubernetes.io/component: backend
      ports:
        - protocol: TCP
          port: 5432
  egress:
    # Allow backup to object storage
    - to:
        - namespaceSelector: {}
          podSelector:
            matchLabels:
              app: velero
      ports:
        - protocol: TCP
          port: 443
```

---

## 4. Redis Cache

### Allow Ingress from App Services, Egress to Nothing

```yaml
# security/redis-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: redis-policy
  namespace: cache
spec:
  podSelector:
    matchLabels:
      app: redis
  policyTypes:
    - Ingress
    - Egress

  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              environment: production
          podSelector:
            matchLabels:
              app.kubernetes.io/component: backend
      ports:
        - protocol: TCP
          port: 6379

  egress: []   # Redis should not initiate outbound connections
```

---

## 5. Service Mesh (Istio) AuthorizationPolicy

### Alternative: Use Istio AuthorizationPolicy

When using Istio, NetworkPolicies are supplemental to AuthorizationPolicies:

```yaml
# security/istio-authz.yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: auth-service-policy
  namespace: auth-service
spec:
  selector:
    matchLabels:
      app: auth-service
  rules:
    # Allow only from ingress gateway
    - from:
        - source:
            principals:
              - cluster.local/ns/ingress-nginx/sa/nginx-ingress
      to:
        - operation:
            ports:
              - "8080"
    # Allow only to postgres
    - to:
        - operation:
            ports:
              - "5432"
            method: SELECT
    # Deny access to metadata endpoint
    - to:
        - operation:
            paths:
              - "/metadata*"
```

### NetworkPolicy + Istio Together

```mermaid
flowchart LR
    subgraph "Layer 3-4: NetworkPolicy"
        NP[NetworkPolicy<br/>podSelector<br/>namespaceSelector<br/>ports]
    end

    subgraph "Layer 7: Istio AuthorizationPolicy"
        AZ[AuthorizationPolicy<br/>source principals<br/>operation paths<br/>methods]
    end

    ING[Ingress] --> NP
    NP --> AZ
    AZ --> SVC[Service Pod]
```

Use both — NetworkPolicy for L3/L4 isolation, AuthorizationPolicy for L7 authorization.

---

## 6. Namespace Isolation

### Per-Namespace RBAC + NetworkPolicy

```yaml
# security/namespace-isolation.yaml
---
# auth-service namespace
apiVersion: v1
kind: Namespace
metadata:
  name: auth-service
  labels:
    environment: production
    app.kubernetes.io/component: backend
---
# order-service namespace
apiVersion: v1
kind: Namespace
metadata:
  name: order-service
  labels:
    environment: production
    app.kubernetes.io/component: backend
---
# Frontend namespace (public-facing)
apiVersion: v1
kind: Namespace
metadata:
  name: frontend
  labels:
    environment: production
    app.kubernetes.io/component: frontend
```

### Cross-Namespace Communication Rules

| From | To | Allowed |
|------|-----|---------|
| `ingress-nginx` | `auth-service`, `order-service`, `product-service` | ✅ Yes (port 8080) |
| `auth-service` | `postgres` (namespace: database) | ✅ Yes (port 5432) |
| `auth-service` | `order-service` | ✅ Yes (port 8080) |
| `auth-service` | `frontend` | ❌ No (not needed) |
| `order-service` | `auth-service` | ✅ Yes (port 8080) |
| `frontend` | `postgres` (namespace: database) | ❌ No (must go through backend) |
| Any pod | Kubernetes API server | ❌ No (unless explicitly needed) |

---

## 7. Egress Control

### Restrict All Egress Except Required Services

```yaml
# security/egress-only-dns-and-db.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: egress-control
  namespace: auth-service
spec:
  podSelector: {}
  policyTypes:
    - Egress

  egress:
    # Allow DNS (required for service discovery)
    - to:
        - namespaceSelector: {}
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53

    # Allow HTTPS to public internet (for external APIs)
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 10.0.0.0/8
              - 172.16.0.0/12
              - 192.168.0.0/16
      ports:
        - protocol: TCP
          port: 443

    # Allow to specific internal services
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - protocol: TCP
          port: 5432

    - to:
        - podSelector:
            matchLabels:
              app: redis
      ports:
        - protocol: TCP
          port: 6379
```

---

## 8. Complete Multi-Service Example

### Architecture

```mermaid
flowchart TB
    ING[Ingress Controller] --> AUTH[auth-service<br/>:8080]
    ING --> ORD[order-service<br/>:8080]
    ING --> PROD[product-service<br/>:8080]

    AUTH --> DB[(postgres<br/>:5432)]
    ORD --> DB
    PROD --> DB

    AUTH --> REDIS[(redis<br/>:6379)]
    ORD --> REDIS

    PROD --> S3[(S3<br/>:443)]

    subgraph "Allowed Paths"
        AUTH --> ORD
        ORD --> PROD
    end
```

### auth-service Policy

```yaml
# security/auth-service-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: auth-service
  namespace: auth-service
spec:
  podSelector:
    matchLabels:
      app: auth-service
  policyTypes: [Ingress, Egress]

  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: ingress-nginx

  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports: [{port: 5432}]

    - to:
        - podSelector:
            matchLabels:
              app: redis
      ports: [{port: 6379}]

    - to:
        - podSelector:
            matchLabels:
              app: order-service
      ports: [{port: 8080}]

    - to:
        - namespaceSelector: {}
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports: [{port: 53, protocol: UDP}]
```

### order-service Policy

```yaml
# security/order-service-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: order-service
  namespace: order-service
spec:
  podSelector:
    matchLabels:
      app: order-service
  policyTypes: [Ingress, Egress]

  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: ingress-nginx
        - namespaceSelector:
            matchLabels:
              name: auth-service

  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports: [{port: 5432}]

    - to:
        - podSelector:
            matchLabels:
              app: redis
      ports: [{port: 6379}]

    - to:
        - podSelector:
            matchLabels:
              app: product-service
      ports: [{port: 8080}]

    - to:
        - namespaceSelector: {}
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports: [{port: 53, protocol: UDP}]
```

### product-service Policy

```yaml
# security/product-service-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: product-service
  namespace: product-service
spec:
  podSelector:
    matchLabels:
      app: product-service
  policyTypes: [Ingress, Egress]

  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: ingress-nginx
        - namespaceSelector:
            matchLabels:
              name: auth-service
        - namespaceSelector:
            matchLabels:
              name: order-service

  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports: [{port: 5432}]

    - to:
        - ipBlock:
            cidr: 10.0.0.0/8
            except:
              - 10.0.0.0/16
      ports: [{port: 443}]   # S3 via internal endpoint

    - to:
        - namespaceSelector: {}
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports: [{port: 53, protocol: UDP}]
```

---

## 9. Testing NetworkPolicies

### Dry Run with kubectl

```bash
# Check current policy
kubectl get networkpolicies -n auth-service

# Describe a specific policy
kubectl describe networkpolicy auth-service-policy -n auth-service

# List all policies across namespaces
kubectl get networkpolicies -A
```

### Test Connectivity

```bash
# From a pod in namespace A to service in namespace B
kubectl run test --rm -it --image=busybox -- \
    wget -qO- --timeout=5 http://postgres.database.svc:5432

# If connection refused → policy is blocking (expected)
# If connected → either policy allows or no policy exists
```

### Use curl from App Pod

```bash
# Get pod name
POD=$(kubectl get pods -n auth-service -l app=auth-service -o jsonpath='{.items[0].metadata.name}')

# Test connectivity
kubectl exec -n auth-service $POD -- nc -zv postgres.database.svc 5432
kubectl exec -n auth-service $POD -- nc -zv redis.cache.svc 6379

# Test HTTP endpoint
kubectl exec -n auth-service $POD -- curl -s http://order-service.order-service.svc:8080/health
```

---

## 10. Troubleshooting

### Common Issues

| Symptom | Cause | Solution |
|---------|-------|----------|
| Pod can't reach database | Missing egress rule or wrong namespace | Add egress rule to postgres namespace |
| DNS resolution fails | Missing DNS egress rule | Allow UDP 53 to kube-dns |
| Ingress can't reach service | Missing ingress namespace in ingress rule | Add `namespaceSelector` for ingress-nginx |
| Canaries work but stable fails | Stable deployment missing label | Add missing pod label `app: service-name` |
| Connection timeout | Policy type not set (Ingress/Egress) | Add both `policyTypes` |

### Check Policy Order

```bash
# NetworkPolicy evaluation order:
# 1. If any policy matches and allows → ALLOW
# 2. If no policy matches → ALLOW (no default-deny)
# 3. With default-deny: if no policy matches → DENY

# Verify default-deny is active
kubectl get networkpolicy default-deny-all -n auth-service
```

---

## Related Documents

- [→ Security Hardening](../security/) — Pod security context, RBAC, container hardening
- [→ Kubernetes](../kubernetes/) — Pod networking basics, service types
- [→ GitOps](../gitops/) — Applying policies via Argo CD