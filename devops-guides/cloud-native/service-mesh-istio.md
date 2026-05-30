# Service Mesh with Istio

## What It Does

Infrastructure layer that handles cross-service communication, providing observability, security, and traffic management without embedding these concerns in application code.

## Why It Matters

Without service mesh, cross-cutting concerns scatter across services:

```
Without Service Mesh:
Service A → has mTLS logic (custom implementation)
          → has retry logic
          → has circuit breaker
          → has observability (metrics, traces)
          → has auth token propagation
          → SAME in Service B, Service C...

Problem: Custom implementations vary between services
         Updates to these behaviors require code changes
         Testing requires deploying multiple services
```

With Service Mesh (Istio):
```
With Service Mesh:
┌─────────────────────────────────────────────────────────────┐
│                    Istio Control Plane                      │
│  ┌──────────────────────────────────────────────────────┐  │
│  │      Envoy Sidecar Proxies (in each pod)            │  │
│  │                                                        │  │
│  │  mTLS ◄─► mTLS  |  Retry  |  Circuit  |  Metrics   │  │
│  │                       │        Breaker     │           │  │
│  │                    │                       │           │  │
│  │  Service A ◄────► Service B ◄────► Service C        │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘

Application code: Pure business logic, no infrastructure code
```

## Istio Architecture

```yaml
# Istio installation
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: istio-production
spec:
  profile: default
  components:
    ingressGateways:
      - name: istio-ingressgateway
        namespace: istio-system
        label:
          istio: ingressgateway
    egressGateways:
      - name: istio-egressgateway
        namespace: istio-system
  meshConfig:
    enableAutoMtls: true
    defaultConfig:
      proxyMetadata:
        DISABLE_HTTP2: "false"
      tracing:
        sampling: 10.0  # 10% trace sampling in prod
```

## Sidecar Injection

```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    istio-injection: enabled  # Auto-inject Envoy sidecars
```

```java
// Application code — no mesh awareness needed
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    @GetMapping("/{id}")
    public OrderDTO getOrder(@PathVariable UUID id) {
        return orderService.findById(id);
    }
}
// This simple code gets:
// - Automatic mTLS
// - Distributed tracing
// - Retries on failure
// - All metrics collected
// Just by being in the mesh
```

## Traffic Management

### VirtualService for Routing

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
            Authorization:
              regex: ".*role=admin.*"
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
          weight: 10  # 10% traffic to v2 for canary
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
      simple: LEAST_REQUEST  # Healthy min-load balancer
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        h2UpgradePolicy: UPGRADE
        http1MaxPendingRequests: 100
        http2MaxRequests: 1000
    tls:
      mode: ISTIO_MUTUAL  # mTLS
```

## Circuit Breaker Configuration

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: payment-service
spec:
  host: payment-service
  trafficPolicy:
    outlierDetection:
      baseEjectionTime: 30s
      consecutive5xxErrors: 5
      interval: 10s
      maxEjectionPercent: 50  # Max 50% of pods can be ejected
      minHealthPercent: 50   # Don't eject if < 50% healthy
```

## retries with Istio

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: inventory-service
spec:
  hosts:
    - inventory-service
  http:
    - route:
        - destination:
            host: inventory-service
      retries:
        attempts: 3
        perTryTimeout: 2s
        retryOn: gateway-error,connect-error,reset
        retryRemoteLocalities: false
```

## mTLS Configuration

```yaml
# Enforce STRICT mTLS across mesh
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT  # Reject any non-mTLS traffic

---
# Permissive mTLS (during migration)
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: permissive
  namespace: production
spec:
  mtls:
    mode: PERMISSIVE  # Allow plain traffic during migration
```

## Authorization Policies

```yaml
# Only order-service can call payment-service
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: payment-service-auth
  namespace: production
spec:
  selector:
    matchLabels:
      app: payment-service
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/production/sa/order-service
      to:
        - operation:
            methods: ["POST"]
            paths: ["/api/payments/*"]
```

## Observability Integration

```java
// Without changing application code, you get:
// 1. Distributed traces (Jaeger/Zipkin)
// 2. Metrics (Prometheus)
// 3. Access logs

// Kiali dashboard shows service map
@Service
public class OrderService {
    // Just normal business logic
    public OrderDTO getOrder(UUID id) {
        log.info("Fetching order {}", id);
        return orderRepository.findById(id)
            .map(this::toDTO)
            .orElseThrow(() -> new OrderNotFoundException(id));
    }
}

// The above automatically generates:
// - Trace ID propagated across services
// - Request duration metrics per endpoint
// - Access logs with latency, status codes
// - Service dependency graph in Kiali
```

## Key Insight

> **Service mesh moves infrastructure concerns out of application code.** With Istio, your services speak plain HTTP/gRPC and get mTLS, retries, circuit breaking, and observability for free. Updates to these behaviors are configuration changes, not code changes.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Mesh too large | Latency from sidecar overhead | Profile first, minimal config |
| STRICT mTLS without testing | Breaks non-mTLS services | Use PERMISSIVE during rollout |
| No traffic monitoring | Don't know what's happening | Enable all telemetry |
| Sidecar injection too late | Old pods outside mesh | Use namespace injection |
| Ignoring egress control | Compromised pod can exfiltrate | Lock down egress with egressgateway |
