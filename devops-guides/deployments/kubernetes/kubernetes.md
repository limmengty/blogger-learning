# Kubernetes Deployment Patterns

## Overview

Kubernetes (K8s) is a container orchestration platform that automates deploying, scaling, and managing containerized applications across a cluster of machines. It is the de facto standard for production container deployments.

**Why Kubernetes:**
- Self-healing — restarts failed containers, replaces and reschedules containers when nodes die
- Horizontal scaling — scale applications up and down with a command or based on CPU usage
- Service discovery and load balancing — assigns DNS names to containers, load balances traffic
- Rolling updates — update application versions without downtime
- Secret management — store and manage sensitive information separately from application code

---

## Related Documents

- [→ Security](../security/) — Full security hardening (NetworkPolicy, RBAC, pod security context, image scanning)
- [→ GitLab CI/CD](../cicd/) — CI/CD pipelines that deploy to Kubernetes
- [→ Argo CD](../gitops/) — GitOps continuous delivery on Kubernetes
- [→ Monitoring](../observability/) — Observability in Kubernetes (Prometheus, Grafana)
- [→ Docker Compose](../local-dev/) — Local development before Kubernetes

---

## Core Concepts

### Key Objects

| Object | Description |
|--------|-------------|
| **Pod** | Smallest deployable unit; wraps one or more containers with shared storage/network |
| **Deployment** | Declarative way to manage Pods; handles rolling updates, rollbacks, scaling |
| **Service** | Stable network endpoint to access a set of Pods; provides load balancing |
| **Ingress** | HTTP/HTTPS routing rules for external access to Services |
| **ConfigMap** | Non-sensitive configuration data as key-value pairs |
| **Secret** | Sensitive data (passwords, tokens, keys) stored base64-encoded |
| **PersistentVolume** | Storage resource that persists beyond the life of a Pod |
| **Namespace** | Virtual cluster within a physical cluster for resource isolation |

### Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                        CONTROL PLANE                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ kube-apiserver│  │  etcd      │  │ kube-scheduler│         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└────────────────────────────┬────────────────────────────────┘
                             │
         ┌───────────────────┼───────────────────┐
         ▼                   ▼                   ▼
┌─────────────┐       ┌─────────────┐      ┌─────────────┐
│   Node 1    │       │   Node 2    │      │   Node 3    │
│ ┌─────────┐ │       │ ┌─────────┐ │      │ ┌─────────┐ │
│ │   Pod   │ │       │ │   Pod   │ │      │ │   Pod   │ │
│ └─────────┘ │       │ └─────────┘ │      │ └─────────┘ │
│ ┌─────────┐ │       │ ┌─────────┐ │      │ ┌─────────┐ │
│ │   Pod   │ │       │ │   Pod   │ │      │ │   Pod   │ │
│ └─────────┘ │       └─────────┘ │      └─────────┘ │
└─────────────┘                   └────────────────────┘
```

---

## Deployments

### Basic Deployment

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service
  labels:
    app: auth-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: auth-service
  template:
    metadata:
      labels:
        app: auth-service
    spec:
      containers:
        - name: auth-service
          image: registry.example.com/auth-service:latest
          ports:
            - containerPort: 8080
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: production
            - name: DB_HOST
              value: postgres.internal
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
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

### Rolling Update Strategy

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1    # Max pods that can be unavailable during update
      maxSurge: 1          # Max pods that can be created above desired
```

### Recreate Strategy (for databases)

```yaml
spec:
  strategy:
    type: Recreate  # Kills all pods before creating new ones
```

---

## Services

### ClusterIP (internal only)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: auth-service
spec:
  type: ClusterIP
  selector:
    app: auth-service
  ports:
    - port: 80         # Service port
      targetPort: 8080  # Container port
```

### NodePort (exposes via node IP)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: auth-service
spec:
  type: NodePort
  selector:
    app: auth-service
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080  # Port on each node (30000-32767)
```

### LoadBalancer (cloud provider)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: auth-service
spec:
  type: LoadBalancer
  selector:
    app: auth-service
  ports:
    - port: 80
      targetPort: 8080
```

### Headless Service (for StatefulSets)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  type: ClusterIP
  clusterIP: None  # No cluster IP — returns pod IPs directly
  selector:
    app: postgres
```

---

## Ingress

### Basic Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.example.com
      secretName: api-tls-secret
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /auth
            pathType: Prefix
            backend:
              service:
                name: auth-service
                port:
                  number: 80
          - path: /orders
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 80
```

---

## ConfigMaps and Secrets

### ConfigMap

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  application.yml: |
    spring:
      profiles:
        active: production
      datasource:
        url: jdbc:postgresql://postgres.internal:5432/mydb
  log-level: "INFO"
```

```yaml
# In pod spec
envFrom:
  - configMapRef:
      name: app-config
```

### Secret

```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  # Encode with: echo -n "password" | base64
  db-password: cGFzc3dvcmQ=
  api-key: YXBpLWtleS1oZXJl
```

```yaml
# In pod spec
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: app-secrets
        key: db-password
```

---

## Horizontal Pod Autoscaling

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: auth-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: auth-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

---

## Resource Management

### Resource Requests and Limits

```yaml
resources:
  requests:
    memory: "256Mi"    # Guaranteed allocation
    cpu: "250m"        # 0.25 CPU cores
  limits:
    memory: "512Mi"    # OOM kill if exceeded
    cpu: "500m"        # Throttled if exceeded
```

### Pod Disruption Budget

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: auth-service-pdb
spec:
  minAvailable: 2  # At least 2 pods must be available
  # OR
  # maxUnavailable: 1  # No more than 1 pod can be unavailable
```

### Priority Classes

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 100000
globalDefault: false
```

```yaml
# In pod spec
priorityClassName: high-priority
```

---

## Health Probes

### Liveness Probe (is the container alive?)

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 3  # Restart after 3 failures
```

### Readiness Probe (can the container serve traffic?)

```yaml
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
  failureThreshold: 3
```

### Startup Probe (for slow-starting containers)

```yaml
startupProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  failureThreshold: 30
  periodSeconds: 10
```

---

## Init Containers

```yaml
spec:
  initContainers:
    - name: wait-for-db
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          echo "Waiting for database..."
          until nc -z postgres.internal 5432; do
            echo "Database not ready, retrying..."
            sleep 2
          done
          echo "Database is ready!"
    - name: migrate-db
      image: registry.example.com/auth-service:latest
      command: ["java", "-jar", "app.jar", "migrate"]
  containers:
    - name: auth-service
      image: registry.example.com/auth-service:latest
```

---

## Jobs and CronJobs

### Job

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  backoffLimit: 3
  template:
    spec:
      restartPolicy: OnFailure
      containers:
        - name: migrator
          image: registry.example.com/auth-service:latest
          command: ["java", "-jar", "app.jar", "migrate"]
```

### CronJob

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-report
spec:
  schedule: "0 2 * * *"  # 2 AM daily
  concurrencyPolicy: Forbid  # Skip if previous still running
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: reporter
              image: registry.example.com/reporter:latest
              env:
                - name: REPORT_DATE
                  value: "$(date +\%Y-\%m-\%d)"
```

---

## Kustomize for Environment Overlays

### Base Configuration

```
k8s/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── staging/
    │   ├── kustomization.yaml
    │   └── replica-count.yaml
    └── production/
        ├── kustomization.yaml
        └── replica-count.yaml
```

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
commonLabels:
  app.kubernetes.io/part-of: myapp
```

```yaml
# overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
bases:
  - ../../base
patchesStrategicMerge:
  - replica-count.yaml
replicas:
  - name: auth-service
    count: 5
```

```yaml
# overlays/production/replica-count.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service
spec:
  replicas: 5
```

Apply with:
```bash
kubectl apply -k k8s/overlays/production
```

---

## Helm Charts

### Helm Structure

```
mychart/
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    └── ingress.yaml
```

```yaml
# values.yaml
replicaCount: 3
image:
  repository: registry.example.com/auth-service
  tag: latest
  pullPolicy: IfNotPresent
service:
  type: ClusterIP
  port: 80
resources:
  limits:
    cpu: 500m
    memory: 512Mi
```

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: {{ .Values.service.port }}
```

Install and upgrade:
```bash
helm install auth-service ./mychart
helm upgrade auth-service ./mychart --set replicaCount=5
```

---

## Network Policies

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: auth-service-policy
spec:
  podSelector:
    matchLabels:
      app: auth-service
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
              app: postgres
      ports:
        - port: 5432
    - to:
        - namespaceSelector:
            matchLabels:
              name: redis
      ports:
        - port: 6379
```

---

## Pod Security Standards

```yaml
#禁止 privileged pods
apiVersion: v1
kind: Pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
```

---

## Common Patterns

### Pattern 1: Blue-Green Deployment

```yaml
# Blue deployment (current)
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service-blue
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
          image: registry.example.com/auth-service:blue
```

```yaml
# Update Service to point to green
apiVersion: v1
kind: Service
metadata:
  name: auth-service
spec:
  selector:
    app: auth-service
    version: green  # Switch to green
```

### Pattern 2: Canary Deployment

```yaml
# Canary deployment (10% of traffic)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service-canary
spec:
  replicas: 1  # 1 canary vs 9 stable
  selector:
    matchLabels:
      app: auth-service
  template:
    metadata:
      labels:
        app: auth-service
        track: canary
    spec:
      containers:
        - name: auth-service
          image: registry.example.com/auth-service:canary
```

Update Ingress to split traffic:
```yaml
annotations:
  nginx.ingress.kubernetes.io/canary-weight: "10"
```

### Pattern 3: Sidecar Pattern

```yaml
# Sidecar for log collection
apiVersion: v1
kind: Pod
metadata:
  name: auth-service
spec:
  containers:
    - name: auth-service
      image: registry.example.com/auth-service:latest
      volumeMounts:
        - name: logs
          mountPath: /app/logs

    - name: log-sidecar
      image: busybox:1.36
      command: ["sh", "-c", "tail -f /app/logs/*.log | logger -t auth-service"]
      volumeMounts:
        - name: logs
          mountPath: /app/logs
  volumes:
    - name: logs
      emptyDir: {}
```

---

## Next Steps

- **[→ Docker Compose](../local-dev/)** — for local development environments
- **[→ Argo CD](../gitops/)** — for GitOps-based continuous delivery
- **[→ Security](../security/)** — for securing Kubernetes clusters and workloads
- **[→ Monitoring](../observability/)** — for observability in Kubernetes