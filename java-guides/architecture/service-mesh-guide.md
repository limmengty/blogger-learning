# Service Mesh Guide

## What It Does

Infrastructure layer that provides cross-service communication features (mTLS, load balancing, circuit breaking, observability) without embedding them in application code. Service mesh moves these concerns to the network layer.

## Why It Matters

Without service mesh, infrastructure concerns couple to application code:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'lineColor': '#333'}}}%%
flowchart TB
    subgraph WithoutMesh["X Without Service Mesh (App Code Pollution)"]
        SA[Service A]
        SB[Service B]
        SC[Service C]
        SA -->|mTLS| M1[implement mTLS]
        SA -->|retry| M2[implement retry]
        SA -->|cb| M3[implement circuit breaker]
        SA -->|tracing| M4[implement tracing]
    end

    subgraph WithMesh["Check With Service Mesh (Sidecar Pattern)"]
        A1[Service A] -->|envoy| E1[Envoy Sidecar]
        A2[Service B] -->|envoy| E2[Envoy Sidecar]
        A3[Service C] -->|envoy| E3[Envoy Sidecar]
        E1 --> NET[Network]
        E2 --> NET
        E3 --> NET
        Note1["App code: No infrastructure awareness!"]
        Note2["Mesh provides: mTLS, retries, circuit breaking, tracing, metrics"]
    end

    style SA fill:#ffcccc stroke:#c62828 stroke-width:2px
    style A1 fill:#c8e6c9 stroke:#2e7d32 stroke-width:2px
    style E1 fill:#bbdefb stroke:#1565c0 stroke-width:2px
    style E2 fill:#bbdefb stroke:#1565c0 stroke-width:2px
    style E3 fill:#bbdefb stroke:#1565c0 stroke-width:2px
```

## Istio vs Linkerd vs Consul Connect

| Feature | Istio | Linkerd | Consul |
|---------|-------|---------|--------|
| mTLS | Yes | Yes | Yes |
| Traffic splitting | Yes | Yes | Yes |
| Circuit breaking | Yes | Limited | Yes |
| Tracing | Yes | Yes | Yes |
| Complexity | High | Medium | Medium |
| Kubernetes focus | Yes | Yes | Multi-platform |
| Performance | Lower | Higher | Medium |

## Istio Architecture

```yaml
# installation.yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: istio-default
spec:
  profile: default
  components:
    ingressGateways:
      - name: istio-ingressgateway
        enabled: true
    egressGateways:
      - name: istio-egressgateway
        enabled: true
  meshConfig:
    enableAutoMtls: true
```

## Sidecar Injection

```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    istio-injection: enabled  # All pods get Envoy sidecar
```

```java
// Application code - no mesh awareness
@RestController
public class OrderController {
    @GetMapping("/api/orders")
    public List<Order> getOrders() {
        // This simple code automatically gets:
        // - mTLS to other services
        // - Retries on failure
        // - Distributed tracing
        // - Metrics
        // Just by being in the mesh
        return orderService.findAll();
    }

    @GetMapping("/api/orders/{id}")
    public Order getOrder(@PathVariable UUID id) {
        // Calls to other services automatically load-balanced
        Product product = productService.findById(id);
        return order.getProduct(product);
    }
}
```

## Traffic Management

### VirtualService for Canary Release

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: order-service
spec:
  hosts:
    - order-service
  http:
    - match:
        - headers:
            x-canary:
              exact: "new"
      route:
        - destination:
            host: order-service
            subset: v2
          weight: 100
    - route:
        - destination:
            host: order-service
            subset: v1
          weight: 90
        - destination:
            host: order-service
            subset: v2
          weight: 10
```

### DestinationRule for Load Balancing

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: order-service
spec:
  host: order-service
  trafficPolicy:
    loadBalancer:
      simple: LEAST_REQUEST  # Use least-loaded instance
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        h2UpgradePolicy: UPGRADE
        http1MaxPendingRequests: 100
    outlierDetection:
      baseEjectionTime: 30s
      consecutive5xxErrors: 5
      interval: 10s
      maxEjectionPercent: 50
```

## Security

### mTLS Configuration

```yaml
# Strict mTLS - reject non-mTLS traffic
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT

---
# Permissive during migration
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: PERMISSIVE  # Allow plain traffic for migration
```

### Authorization Policies

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: order-service-auth
  namespace: production
spec:
  selector:
    matchLabels:
      app: order-service
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/production/sa/order-service
              - cluster.local/ns/production/sa/payment-service
      to:
        - operation:
            methods: ["POST"]
            paths: ["/api/orders/*"]
    - from:
        - source:
            principals:
              - cluster.local/ns/production/sa/frontend-service
      to:
        - operation:
            methods: ["GET"]
```

## Observability

### Automatic Metrics

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: istio-components
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: istio-ingressgateway
  endpoints:
    - port: http-metrics
      interval: 15s
```

```java
// Metrics automatically collected:
// - request_total (counter)
// - request_duration_seconds (histogram)
// - responses_total (counter with status code labels)
// - istio_requests_total (with direction, reporter labels)

@Service
public class OrderService {
    // Simply add meter registry - mesh handles collection
    private final MeterRegistry meterRegistry;

    public Order getOrder(UUID id) {
        meterRegistry.counter("orders.fetch.total").increment();
        // Business logic...
    }
}
```

### Distributed Tracing

```yaml
# Jaeger integration
apiVersion: v1
kind: ConfigMap
metadata:
  name: istio-config
  namespace: istio-system
data:
  mesh:
    enableTracing: true
    tracing:
      sampling: 10  # Sample 10% of traffic
```

## Key Insight

> **Service mesh externalizes infrastructure from application code.** Services speak plain HTTP or gRPC and get mTLS, retries, circuit breaking, and observability for free. The trade-off is added complexity and resource usage for the sidecar proxies.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Mesh too large | High overhead | Start with minimal config |
| No monitoring | Blind to issues | Enable full telemetry |
| STRICT mTLS too early | Breaks non-mTLS services | PERMISSIVE first |
| Sidecar bypass | Traffic escapes mesh | Use egress gateway |
| Ignoring egress control | Data exfiltration risk | Lock down egress |
