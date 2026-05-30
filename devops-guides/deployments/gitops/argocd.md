# 7. GitOps with Argo CD

## Overview

Argo CD is a declarative, GitOps continuous delivery tool for Kubernetes. It continuously monitors Git repositories and compares the desired application state (in Git) against the live state in the cluster. When drift is detected, it syncs the cluster back to the desired state.

**Why Argo CD:**
- Git as single source of truth — cluster state always matches Git
- Drift detection — alerts when cluster diverges from Git
- Automated sync — no manual `kubectl apply` needed
- Rollback via Git — revert to any previous deployment by reverting a commit
- Multi-cluster support — manage multiple clusters from one control plane
- Progressive delivery — supports canary and blue-green via Integrations

---

## Related Documents

- [→ Kubernetes](../kubernetes/) — Kubernetes cluster setup that Argo CD manages
- [→ GitLab CI/CD](../cicd/) — CI/CD that commits image tags to GitOps repo
- [→ Security](../security/) — Argo CD access control, RBAC, secrets
- [→ Monitoring](../observability/) — Argo CD metrics and sync status alerting
- [→ Deployment Strategy](../strategy/) — Argo CD rollback and sync commands

---

## Core Concepts

### Key Objects

| Object | Description |
|--------|-------------|
| **Application** | A Kubernetes custom resource defining what to deploy |
| **ApplicationSet** | Generate multiple Applications from a template |
| **Project** | Namespace for grouping applications with access control |
| **Repository** | Git repository containing application manifests |
| **Sync** | Process of applying Git state to the cluster |
| **Drift** | When cluster state differs from Git state |

### Architecture

```mermaid
flowchart TB
    subgraph Git["GIT REPOSITORY"]
        KM[K8s Manifests<br/>Kustomize / Helm]
    end

    subgraph Argo["ARGO CD SERVER"]
        API[API Server<br/>REST / CLI]
        Repo[Repo Server<br/>Pulls manifests]
        Controller[Controller<br/>Syncs state]
    end

    subgraph K8s["KUBERNETES CLUSTER"]
        Pods[Application Pods]
        Svc[Services]
        Ingress[Ingress]
    end

    Git -->|pull| Repo
    API -->|triggers| Controller
    Repo -->|reads| Controller
    Controller -->|apply| K8s
    K8s -->|health| Controller
```

| Component | Role |
|-----------|------|
| **Repo Server** | Pulls and caches Git manifests |
| **API Server** | REST/CLI interface for Argo CD |
| **Controller** | Watches cluster state, syncs to Git state |

---

## Application CRD

### Basic Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: auth-service
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/example/k8s-manifests.git
    targetRevision: main
    path: apps/auth-service/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: auth-service
  syncPolicy:
    automated:
      selfHeal: true
      prune: true
```

### Sync Policy Options

```yaml
spec:
  syncPolicy:
    automated:
      selfHeal: true      # Auto-sync when drift detected
      prune: true         # Delete resources removed from Git
      allowEmpty: false   # Don't delete pods when 0 replicas desired
    syncOptions:
      - CreateNamespace=true
      - PrunePropagation=foreground
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

---

## ApplicationSet

Deploy to multiple clusters or namespaces from one template.

### List Generator

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: auth-service-all
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - cluster: staging
            url: https://staging.k8s.example.com
          - cluster: production
            url: https://production.k8s.example.com
  template:
    metadata:
      name: auth-service-{{cluster}}
    spec:
      project: default
      source:
        repoURL: https://github.com/example/k8s-manifests.git
        targetRevision: main
        path: apps/auth-service/overlays/{{cluster}}
      destination:
        server: "{{url}}"
        namespace: auth-service
      syncPolicy:
        automated:
          selfHeal: true
          prune: true
```

### Git Generator

```yaml
generators:
  - git:
      repoURL: https://github.com/example/k8s-manifests.git
      revision: main
      directories:
        - path: clusters/*
  template:
    spec:
      project: default
      source:
        repoURL: https://github.com/example/k8s-manifests.git
        path: "{{path}}/manifests"
      destination:
        server: https://kubernetes.default.svc
        namespace: default
```

---

## Projects

### Basic Project

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: myproject
  namespace: argocd
spec:
  description: My project
  sourceRepos:
    - https://github.com/example/k8s-manifests.git
    - https://github.com/example/helm-charts.git
  destinations:
    - namespace: auth-service
      server: https://kubernetes.default.svc
    - namespace: order-service
      server: https://kubernetes.default.svc
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace
  namespaceResourceBlacklist:
    - group: ""
      kind: ResourceQuota
```

### RBAC in Projects

```yaml
spec:
  roles:
    - name: developer
      description: Developer role
      policies:
        - p, proj:myproject:developer,applications,get,myproject/*
        - p, proj:myproject:developer,applications,sync,myproject/*
```

---

## Kustomize Integration

### GitOps Repo Structure

```
k8s-manifests/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── staging/
    │   ├── kustomization.yaml
    │   └── replica-patch.yaml
    └── production/
        ├── kustomization.yaml
        └── replica-patch.yaml
```

### Argo CD with Kustomize

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: auth-service-production
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/example/k8s-manifests.git
    targetRevision: main
    path: overlays/production
    kustomize:
      images:
        - registry.example.com/auth-service:v1.2.3
  destination:
    server: https://kubernetes.default.svc
    namespace: auth-service
```

---

## Helm Integration

### Helm Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: auth-service
  namespace: argocd
spec:
  source:
    repoURL: https://github.com/example/helm-charts.git
    chart: auth-service
    targetRevision: 1.2.3
    helm:
      releaseName: auth-service
      valueFiles:
        - values-production.yaml
      parameters:
        - name: replicaCount
          value: "3"
      values: |
        image:
          tag: "v1.2.3"
  destination:
    server: https://kubernetes.default.svc
    namespace: auth-service
```

---

## Sync and Drift

### Manual Sync via CLI

```bash
# Sync single application
argocd app sync auth-service

# Sync with force replace (for stuck resources)
argocd app sync auth-service --force

# Sync multiple applications
argocd app sync -l app.kubernetes.io/instance=auth-service
```

### Drift Detection

```bash
# Check application status and drift
argocd app get auth-service

# View diff between Git and cluster
argocd app diff auth-service
```

---

## Webhook Integration

### GitHub Webhook

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: github-webhook-secret
  namespace: argocd
stringData:
  secret: my-webhook-secret
type: Opaque
```

```bash
# Register webhook in GitHub
# Payload URL: https://argocd.example.com/api/webhook
# Secret: my-webhook-secret
```

### Generic Webhook

```bash
# Trigger sync via webhook
curl -X POST https://argocd.example.com/api/webhook \
  -H "Content-Type: application/json" \
  -d '{"eventType": "push", "payload": {...}}'
```

---

## Notifications and Monitoring

### Argo CD Notifications

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-notifications-cm
  namespace: argocd
data:
  service.slack: |
    apiUrl: https://hooks.slack.com/services/XXX
    username: ArgoCD
    icon: |
      {{if .Status.Health.Status == "Healthy"}}:green_circle:{{else}}:red_circle:{{end}}
  trigger.sync-status-change: |
    - when: app.status.sync.status == 'OutOfSync'
      send: [slack]
    - when: app.status.health.status == 'Healthy'
      send: [slack]
```

### Prometheus Metrics

```yaml
# argocd-server metrics endpoint
- url: http://argocd-server:8080/metrics
```

Metrics to monitor:
- `argocd_app_sync_total` — sync count
- `argocd_app_sync_status` — sync status by app
- `argocd_app Health status` — health status

---

## CLI Reference

```bash
# Login
argocd login argocd.example.com --username admin --password xxx

# Create application
argocd app create auth-service \
  --repo https://github.com/example/k8s-manifests.git \
  --path apps/auth-service/overlays/production \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace auth-service

# Get application status
argocd app get auth-service

# Sync application
argocd app sync auth-service

# Rollback
argocd app rollback auth-service

# List applications
argocd app list

# Delete application
argocd app delete auth-service

# Sync with wait
argocd app sync auth-service --wait
```

---

## Common Patterns

### Pattern 1: Environment Promotion

```yaml
# staging application
spec:
  source:
    path: apps/auth-service/overlays/staging

# production application (same repo, different path)
spec:
  source:
    path: apps/auth-service/overlays/production
```

Promotion flow:
1. Merge to `main` branch → auto-deploys to staging
2. After testing, update `targetRevision` in production App → deploys to prod

### Pattern 2: Image Updater

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: auth-service
  annotations:
    argocd-image-updater.argoproj.io/image-list: auth=registry.example.com/auth-service
    argocd-image-updater.argoproj.io/auth.update-strategy: semver
spec:
  # ...
```

Argo CD Image Updater automatically updates the Git repo when a new image tag is pushed.

### Pattern 3: App of Apps

```yaml
# Root application that creates other applications
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: app-of-apps
spec:
  source:
    repoURL: https://github.com/example/k8s-manifests.git
    path: apps
  syncPolicy:
    automated:
      selfHeal: true
```

---

## Next Steps

- **[→ Jenkins](../cicd/)** — for CI/CD pipeline orchestration before GitOps sync
- **[→ Kubernetes](../kubernetes/)** — for understanding the cluster layer Argo CD manages
- **[→ Security](../security/)** — for securing Argo CD and GitOps workflows