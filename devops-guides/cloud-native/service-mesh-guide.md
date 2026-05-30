# Service Mesh Architecture

## What It Does

A dedicated infrastructure layer that handles service-to-service communication, providing observability, traffic management, and security without embedding this logic in application code.

## Why It Matters

Without service mesh, cross-cutting concerns live in each service:

```
Without Mesh:
Service A → [auth, routing, retries, metrics] → Service B
Service C → [auth, routing, retries, metrics] → Service D
                    ↑
            Duplicated in every service

With Mesh:
Service A ──────────── Envoy ──────────── Service B
Service C ──────────── Envoy ──────────── Service D
                ↑
        All cross-cutting in sidecar
```

## Envoy Sidecar Proxy

```yaml
# envoy sidecar config (auto-injected by mesh)
static_resources:
  listeners:
    - address:
        socket_address:
          address: 0.0.0.0
          port_value: 15001
      filter_chains:
        - filters:
            - name: envoy.filters.network.http_connection_manager
              typed_config:
                "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
                stat_prefix: ingress_http
                route_config:
                  virtual_hosts:
                    - name: service
                      domains: ["*"]
                      routes:
                        - match: { prefix: / }
                          route:
                            cluster: target_service
                http_filters:
                  - name: envoy.filters.http.router

  clusters:
    - name: target_service
      type: STRICT_DNS
      lb_policy: ROUND_ROBIN
      health_checks:
        - timeout: 5s
          interval: 10s
          unhealthy_threshold: 3
          healthy_threshold: 1
          tcp_health_check:
            send:
              text: "SELECT 1"
```

## Traffic Management

### Canary Deployment

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: order-service
spec:
  hosts:
    - order-service
  http:
    - match:
        - headers:
            x-canary-weight:
              exact: "10"
      route:
        - destination:
            host: order-service-v2
          weight: 100
    - route:
        - destination:
            host: order-service-v1
          weight: 90
        - destination:
            host: order-service-v2
          weight: 10
```

### Circuit Breaking

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: order-service
spec:
  host: order-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        h2UpgradePolicy: UPGRADE
        http1MaxPendingRequests: 100
        http2MaxRequests: 1000
        maxRequestsPerConnection: 100
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
```

## mTLS Configuration

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
---
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: order-service-policy
spec:
  selector:
    matchLabels:
      app: order-service
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/default/sa/payment-service"]
      to:
        - operation:
            methods: ["POST"]
            paths: ["/api/orders/*"]
```

## Metrics Collection

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: envoy-metrics
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: order-service
  endpoints:
    - port: admin
      path: /stats/prometheus
```

```java
// Accessing mesh metrics in application
@Component
public class MeshMetricsCollector {
    private final MeterRegistry registry;

    public void recordUpstreamLatency(String service, Duration duration) {
        registry.timer("upstream_latency",
            "service", service,
            "mesh", "istio"
        ).record(duration);
    }
}
```

## Key Insight

> Service mesh replaces library-based cross-cutting concerns (Hystrix, Feign interceptors, metrics libraries) with infrastructure. The trade-off: operational complexity moves from application teams to platform team. If you have 50 services, mesh pays off. If you have 5, it adds more than it removes.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Mesh on small service count | Operational overhead > benefit | Wait until service count > 10 |
| No observability integration | Can't debug traffic issues | Wire mesh metrics to Prometheus/Grafana |
| Permissive mTLS | Security gap | Enforce STRICT mTLS everywhere |
| Ignoring sidecar resource limits | Memory/CPU contention | Set appropriate resource requests/limits |