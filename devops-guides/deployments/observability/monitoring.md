# 10. Monitoring and Observability

## Overview

Monitoring and observability are critical for understanding system health, diagnosing issues, and ensuring reliability in production. Modern monitoring goes beyond simple metrics — it encompasses logs, traces, and metrics (the "three pillars") to provide full visibility into distributed systems.

**Key Components:**
- **Metrics** — numerical measurements over time (CPU %, request latency)
- **Logs** — timestamped events from applications and infrastructure
- **Traces** — end-to-end request paths through distributed services
- **Alerts** — notifications when metrics exceed thresholds

---

## Related Documents

- [→ Kubernetes](../kubernetes/) — Monitoring workloads in Kubernetes, probe health endpoints
- [→ Security](../security/) — Detecting security incidents via logs/metrics
- [→ GitLab CI/CD](../cicd/) — CI/CD pipeline observability integration
- [→ Argo CD](../gitops/) — GitOps sync status monitoring
- [→ Deployment Strategy](../strategy/) — Post-deployment smoke test validation

---

## The Three Pillars

### Metrics

Numerical data that can be aggregated:

| Type | Examples | Tools |
|------|----------|-------|
| **System** | CPU, memory, disk I/O | node_exporter |
| **Application** | Request rate, error rate, latency | Prometheus |
| **Business** | Orders per minute, signups | Custom metrics |

### Logs

Timestamped events that provide context:

```
2026-05-26T10:15:30.123Z INFO  [auth-service] User login successful: userId=123
2026-05-26T10:15:31.456Z ERROR [order-service] Database connection failed: timeout
```

### Traces

End-to-end request flow through services:

```
trace-12345
├── [auth-service] 50ms
│   └── [db] 20ms
├── [order-service] 120ms
│   ├── [db] 80ms
│   └── [inventory-service] 30ms
│       └── [db] 15ms
└── [payment-service] 200ms
    └── [external-api] 180ms
```

---

## Prometheus

### Architecture

```
┌─────────────┐     scrape     ┌─────────────┐
│ Application │ ────────────▶  │ Prometheus  │
│ (metrics)   │               │  Server     │
└─────────────┘               └──────┬──────┘
                                     │
                     store &          │ query
                        ◀────────────┤
                                     ▼
                              ┌─────────────┐
                              │  Grafana    │
                              │  (dashboards)│
                              └─────────────┘
```

### Application Metrics (Micrometer)

```java
// Spring Boot with Micrometer
@RestController
public class OrderController {

    private final MeterRegistry meterRegistry;

    public OrderController(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
    }

    @GetMapping("/orders/{id}")
    public Order getOrder(@PathVariable Long id) {
        Timer.Sample sample = Timer.start(meterRegistry);
        try {
            return orderService.findById(id);
        } finally {
            sample.stop(Timer.builder("order.get")
                .tag("status", "success")
                .register(meterRegistry));
        }
    }
}
```

### Prometheus Configuration

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'kubernetes-apiservers'
    kubernetes_sd_configs:
      - role: endpoints

  - job_name: 'auth-service'
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ['auth-service:8080']
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod

  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']
```

### Prometheus Operator (Kubernetes)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: auth-service
  labels:
    release: prometheus  # Label must match Prometheus selector
spec:
  selector:
    matchLabels:
      app: auth-service
  endpoints:
    - port: metrics
      path: /actuator/prometheus
      interval: 15s
```

---

## Grafana

### Dashboard Panels

```json
{
  "title": "Order Service Overview",
  "panels": [
    {
      "title": "Request Rate",
      "type": "graph",
      "targets": [
        {
          "expr": "rate(http_server_requests_seconds_count{service=\"order-service\"}[5m])",
          "legendFormat": "{{method}} {{uri}}"
        }
      ]
    },
    {
      "title": "P99 Latency",
      "type": "graph",
      "targets": [
        {
          "expr": "histogram_quantile(0.99, rate(http_server_requests_seconds_bucket{service=\"order-service\"}[5m]))",
          "legendFormat": "P99"
        }
      ]
    },
    {
      "title": "Error Rate",
      "type": "stat",
      "targets": [
        {
          "expr": "rate(http_server_requests_seconds_count{service=\"order-service\", status=~\"5..\"}[5m])",
          "legendFormat": "5xx errors/sec"
        }
      ]
    }
  ]
}
```

### Alert Rules

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: auth-service-alerts
spec:
  groups:
    - name: auth-service
      rules:
        - alert: HighErrorRate
          expr: |
            rate(http_server_requests_seconds_count{service="auth-service", status=~"5.."}[5m]) > 0.01
          for: 2m
          labels:
            severity: critical
          annotations:
            summary: "High error rate on auth-service"
            description: "Error rate is {{ $value | humanizePercentage }}"

        - alert: HighLatency
          expr: |
            histogram_quantile(0.99, rate(http_server_requests_seconds_bucket{service="auth-service"}[5m])) > 2
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High latency on auth-service"
            description: "P99 latency is {{ $value | humanizeDuration }}"
```

---

## Logging

### Structured Logging (JSON)

```java
// Spring Boot — JSON structured logging
@RestController
public class OrderController {

    private final Logger log = LoggerFactory.getLogger(OrderController.class);

    @GetMapping("/orders/{id}")
    public Order getOrder(@PathVariable Long id) {
        MDC.put("orderId", id.toString());
        log.info("Fetching order");
        try {
            return orderService.findById(id);
        } catch (Exception e) {
            log.error("Failed to fetch order", e);
            throw e;
        } finally {
            MDC.remove("orderId");
        }
    }
}
```

Output:
```json
{"timestamp":"2026-05-26T10:15:30.123Z","level":"INFO","logger":"OrderController","message":"Fetching order","orderId":"12345"}
{"timestamp":"2026-05-26T10:15:30.456Z","level":"ERROR","logger":"OrderController","message":"Failed to fetch order","orderId":"12345","exception":"..."}
```

### Fluentd/Fluent Bit Configuration

```yaml
# fluentd.conf
<source>
  @type tail
  path /var/log/containers/*.log
  pos_file /var/log/app.log.pos
  tag kubernetes.*
  @type json
</source>

<filter kubernetes.**>
  @type record_transformer
  add:
    cluster: production
    environment: production
</filter>

<match kubernetes.**>
  @type elasticsearch
  host elasticsearch.internal
  port 9200
  logstash_format true
  logstash_prefix kubernetes
</match>
```

### Loki (Grafana Stack)

```yaml
# Promtail configuration
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: kubernetes
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        target_label: app
```

---

## Distributed Tracing

### OpenTelemetry Setup

```java
// Spring Boot with OpenTelemetry
@Configuration
public class TracingConfig {

    @Bean
    public OpenTelemetry openTelemetry() {
        return OpenTelemetrySdk.builder()
            .setTracerProvider(TracerProvider.builder()
                .addSpanProcessor(SimpleSpanProcessor.create(ConsoleSpanExporter.create()))
                .build())
            .build();
    }

    @Bean
    public RestTemplate restTemplate(OpenTelemetry openTelemetry) {
        return new RestTemplateInterceptors(Collections.singletonList(
            TracingClientHttpRequestInterceptor.create(openTelemetry.getTracer("rest-template"))
        )).get();
    }
}
```

### Jaeger

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jaeger
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jaeger
  template:
    metadata:
      labels:
        app: jaeger
    spec:
      containers:
        - name: jaeger
          image: jaegertracing/all-in-one:latest
          ports:
            - containerPort: 16686  # UI
            - containerPort: 6831   # Jaeger agent
          env:
            - name: COLLECTOR_ZIPKIN_HOST_PORT
              value: ":9411"
```

### Trace Context Propagation

```
# HTTP headers for trace propagation
traceparent: 00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01
tracestate:congo=t61rcWkgMzE
```

---

## Alerting

### Alertmanager Configuration

```yaml
# alertmanager.yml
global:
  resolve_timeout: 5m

route:
  group_by: ['alertname', 'cluster']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: 'team-notifications'
  routes:
    - match:
        severity: critical
      receiver: 'pagerduty'
    - match:
        severity: warning
      receiver: 'slack'

receivers:
  - name: 'slack'
    slack_configs:
      - channel: '#alerts'
        api_url: 'https://hooks.slack.com/services/XXX'

  - name: 'pagerduty'
    pagerduty_configs:
      - service_key: 'xxx'
        severity: critical
```

### Alerting Rules

```yaml
groups:
  - name: kubernetes
    rules:
      - alert: KubePodNotReady
        expr: |
          kube_pod_status_phase{phase=~"Pending|Unknown"} > 0
        for: 5m
        labels:
          severity: warning
        annotations:
          description: "Pod {{ $labels.namespace }}/{{ $labels.pod }} has been in {{ $labels.phase }} state for more than 5 minutes"

      - alert: KubeDeploymentReplicasMismatch
        expr: |
          kube_deployment_spec_replicas{job="kube-state-metrics"}
            != kube_deployment_status_replicas_available
        for: 2m
        labels:
          severity: warning
```

---

## Health Endpoints

### Spring Boot Actuator

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: when_authorized
  health:
    livenessState:
      enabled: true
    readinessState:
      enabled: true
    probes:
      enabled: true
```

### Kubernetes Probes

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

---

## SLO Monitoring

### Service Level Objectives

```yaml
# SLO definition
apiVersion: sloth.dev/v1
kind: SLO
metadata:
  name: auth-service-availability
spec:
  service: auth-service
  sli:
    plugin:
      id: prometheus/v4
      options:
        total_query: |
          sum(rate(http_server_requests_seconds_count{service="auth-service"}[{{.window}}]))
        bad_query: |
          sum(rate(http_server_requests_seconds_count{service="auth-service", status=~"5.."}[{{.window}}]))
  targets:
    - ratio: 0.999
      window: 30d
```

### Error Budget

```
SLO: 99.9% availability (43.8 minutes downtime/month)

Error Budget = 1 - SLO
            = 0.001 (0.1%)
            = 43.8 minutes/month

Burn Rate Alert: If 10% of errors are happening, budget burns 10x faster
```

---

## SRE Principles

### The Four Golden Signals

| Signal | Description | What to Measure |
|--------|-------------|-----------------|
| **Latency** | Time to process requests | P50, P95, P99 response time |
| **Traffic** | Volume of requests | Requests per second |
| **Errors** | Failed requests | Error rate (5xx) |
| **Saturation** | How full the system is | CPU, memory, queue depth |

### SLI/SLO/SLA

```yaml
# SLI (Service Level Indicator) — what we measure
- Request latency P99 < 500ms
- Error rate < 0.1%
- Availability > 99.9%

# SLO (Service Level Objective) — what we target
- P99 latency < 500ms for 30 days
- Error rate < 0.1% for 30 days

# SLA (Service Level Agreement) — contract with users
- 99.9% uptime guarantee
- If breached: service credits or refund
```

---

## Dashboard Templates

### Kubernetes Dashboard

```json
{
  "dashboard": {
    "title": "Kubernetes Cluster Overview",
    "panels": [
      {
        "title": "CPU Usage",
        "targets": [{"expr": "sum(rate(container_cpu_usage_seconds_total[5m])) by (pod)"}]
      },
      {
        "title": "Memory Usage",
        "targets": [{"expr": "sum(container_memory_working_set_bytes) by (pod) / 1024 / 1024"}]
      },
      {
        "title": "Network I/O",
        "targets": [
          {"expr": "sum(rate(container_network_receive_bytes_total[5m])) by (pod)", "legendFormat": "Received"},
          {"expr": "sum(rate(container_network_transmit_bytes_total[5m])) by (pod)", "legendFormat": "Transmitted"}
        ]
      },
      {
        "title": "Pod Count",
        "targets": [{"expr": "count(kube_pod_info) by (namespace)"}]
      }
    ]
  }
}
```

---

## Next Steps

- **[→ Terraform](../iac/)** — for provisioning monitoring infrastructure
- **[→ Kubernetes](../kubernetes/)** — for running observability stacks on K8s
- **[→ Security](../security/)** — for securing monitoring data and access controls