# Comprehensive Deployment Strategy Guide

*A reference guide for expert DevOps engineers managing production-grade deployments*

---

## Table of Contents

1. [Deployment Philosophy](#1-deployment-philosophy)
2. [Deployment Processes](#2-deployment-processes)
3. [Managing Mounted Data](#3-managing-mounted-data)
4. [Security Best Practices](#4-security-best-practices)
5. [Rollback Procedures](#5-rollback-procedures)
6. [Backup Strategies](#6-backup-strategies)
7. [Post-Deployment Validation](#7-post-deployment-validation)

---

## 1. Deployment Philosophy

### Core Principles

Every deployment should be:

- **Reproducible** — the same artifact deployed to any environment produces identical results
- **Atomic** — either the full deployment succeeds or nothing changes (no partial state)
- **Auditable** — every deployment is traceable to a commit, author, and timestamp
- **Reversible** — the previous working state is always recoverable

### The Deployment Contract

Before any deployment, define:

| Element | Question | Example |
|---------|----------|---------|
| **What** | What is being deployed? | `auth-service v2.3.1` |
| **Where** | Target environment and region | `production-us-east-1` |
| **When** | Deployment window | `Tuesday 2:00 AM UTC` |
| **Who** | Authorized deployer | Platform team |
| **How** | Deployment method | Rolling update via Argo CD |
| **Rollback** | How to revert | `git revert` + automated sync |

### Risk Assessment Checklist

```
Deployment Risk Assessment
├── Change type:   [ ] Configuration  [ ] Application  [ ] Infrastructure  [ ] Data
├── Impact:        [ ] Low  [ ] Medium  [ ] High
├── Data impact:   [ ] None  [ ] Schema  [ ] Migration required
├── Traffic shift: [ ] None  [ ] Partial  [ ] Full cutover
├── Time to verify: [ ] < 5min  [ ] 5-15min  [ ] > 15min
└── Rollback time: [ ] < 5min  [ ] 5-15min  [ ] > 15min
```

---

## 2. Deployment Processes

### Standard Deployment Pipeline

```
Code Commit → CI Build → Security Scan → Container Registry → GitOps Sync → Kubernetes Deploy
     │            │             │                │                  │               │
     ▼            ▼             ▼                ▼                  ▼               ▼
  Gated       Unit tests    Vulnerability     Image tagged     Argo CD detects   Rolling
  checks       pass         scan pass         and signed        drift, syncs      update
```

### Pre-Deployment Checklist

- [ ] All tests pass in CI (unit, integration, e2e)
- [ ] Security scan completed with no critical vulnerabilities
- [ ] Database migrations tested in staging
- [ ] Configuration changes reviewed and approved
- [ ] Rollback plan documented and tested
- [ ] Monitoring and alerting verified
- [ ] On-call engineer notified
- [ ] Deployment window confirmed

### Deployment Execution

#### 1. Environment Preparation

```bash
# Verify target environment is healthy
kubectl get nodes -o wide
kubectl get pods --all-namespaces | grep -v Running

# Check resource headroom
kubectl describe nodes | grep -A 5 "Allocated resources"

# Verify critical services are healthy
kubectl get svc -A | grep -v ClusterIP
```

#### 2. Deployment Execution

```bash
# For GitOps (Argo CD) — preferred
argocd app sync auth-service --force
argocd app wait auth-service --health

# For direct kubectl — only when GitOps is unavailable
kubectl set image deployment/auth-service auth-service=registry.example.com/auth-service:v2.3.1
kubectl rollout status deployment/auth-service --timeout=10m
```

#### 3. Post-Deployment Verification

```bash
# Verify all replicas are ready
kubectl rollout status deployment/auth-service

# Run smoke tests
curl -f https://api.example.com/actuator/health
curl -f https://api.example.com/actuator/health/readiness
curl -f https://api.example.com/actuator/health/liveness

# Check error rates in monitoring
# PromQL: rate(http_server_requests_seconds_count{status=~"5.."}[5m])
```

### Deployment Patterns

> **See also:** For detailed YAML examples of rolling updates, blue-green, and canary deployments, see [→ Blue-Green & Canary Patterns](blue-green-canary.md) and [→ Kubernetes](../kubernetes/).

| Pattern | Best For | Zero-Downtime |
|---------|----------|---------------|
| **Rolling Update** | Stateless services, most applications | ✅ Yes |
| **Blue-Green** | Database schema changes, instant switchover | ✅ Yes |
| **Canary** | High-risk changes, production feature validation | ✅ Yes |

**Key principle:** Never use `kubectl replace` — it causes downtime. Always use `kubectl apply` or rolling update strategies.

For detailed Kubernetes YAML configurations, see [→ Kubernetes](../kubernetes/).

### Deployment Failures

When a deployment fails:

1. **Stop the deployment** — prevent further damage
2. **Assess the blast radius** — how many users affected
3. **Communicate** — notify stakeholders immediately
4. **Rollback** — restore previous working state
5. **Investigate** — root cause analysis
6. **Remediate** — fix issues before re-deploying

---

## 3. Managing Mounted Data

### Types of Mounted Data

| Type | Description | Examples |
|------|-------------|----------|
| **ConfigMaps** | Non-sensitive configuration | Application settings, feature flags |
| **Secrets** | Sensitive data | Passwords, tokens, keys |
| **PersistentVolumes** | Persistent storage | Databases, file storage |
| **EmptyDir** | Temporary storage | Scratch space, caches |
| **HostPath** | Node filesystem access | Log collection, socket files |

### ConfigMaps

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  application.yml: |
    server:
      port: 8080
    spring:
      profiles:
        active: production
  log-level: "INFO"
```

**Update without restart:**
```bash
kubectl create configmap app-config --from-file=application.yml -o yaml --dry-run=client | kubectl apply -f -
kubectl rollout restart deployment/auth-service
```

### Secrets Management

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  # Always encode: echo -n "value" | base64
  db-password: cGFzc3dvcmQ=
```

**Better: Use External Secrets Operator**

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-secrets
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: app-secrets
  data:
    - secretKey: db-password
      remoteRef:
        key: secret/prod/auth-service
        property: db_password
```

### PersistentVolume Claims

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 50Gi
```

**Never delete a PVC containing data without explicit backup confirmation.**

### Data Persistence Checklist

- [ ] All persistent data has a backup
- [ ] PVC uses `ReadWriteOnce` or appropriate access mode
- [ ] StorageClass has appropriate performance characteristics
- [ ] Data is not stored in `EmptyDir` or `hostPath`
- [ ] Volumes are included in backup rotation

### Handling State

**Pre-deployment:**
```bash
# For StatefulSets, backup data before updating
kubectl exec postgres-0 -- pg_dumpall -U postgres > pre-deploy-backup.sql
```

**Post-deployment:**
```bash
# Verify data integrity
kubectl exec postgres-0 -- psql -U postgres -c "SELECT 1" | grep -q "1"
```

---

## 4. Security Best Practices

> **See also:** For full Kubernetes security hardening (pod security contexts, network policies, RBAC, image scanning), see [→ Security](../security/). The key deployment-specific practices are summarized below.

### Secrets Management Hierarchy

```
1. External Secrets Operator + HashiCorp Vault (preferred)
2. Kubernetes Secrets (minimum)
3. Environment variables in deployment (last resort)
4. NEVER commit secrets to Git
```

### Quick Security Checklist

- [ ] Containers run as non-root
- [ ] Root filesystem is read-only
- [ ] Linux capabilities are dropped
- [ ] Images are scanned in CI
- [ ] Secrets come from Vault, not Git
- [ ] Network policies restrict traffic
- [ ] RBAC follows least privilege
- [ ] TLS is enforced end-to-end

For detailed YAML examples (hardened pod specs, network policies, RBAC roles, multi-stage Dockerfiles), see [→ Security Best Practices](../security/).

---

## 5. Rollback Procedures

### Automated Rollback Triggers

```yaml
# Argo CD — auto-heal on drift
spec:
  syncPolicy:
    automated:
      selfHeal: true
      prune: true
```

```yaml
# Kubernetes — rollback on failed probe
livenessProbe:
  failureThreshold: 3
  # Pod is restarted after 3 failures
```

### Manual Rollback via GitOps

```bash
# Revert the Git commit
git revert HEAD
git push

# Argo CD detects drift and syncs to previous state
argocd app get auth-service  # Verify status
argocd app sync auth-service # Force sync if needed
```

### Manual Rollback via kubectl

```bash
# View rollout history
kubectl rollout history deployment/auth-service

# Rollback to previous version
kubectl rollout undo deployment/auth-service

# Rollback to specific revision
kubectl rollout undo deployment/auth-service --to-revision=2
```

### Database Rollback

**Never automatically rollback database migrations.**

```bash
# If migration failed:
# 1. Verify the failure
kubectl logs job/db-migration

# 2. Check database state
kubectl exec -it postgres-0 -- psql -U postgres -c "SELECT * FROM schema_migrations;"

# 3. If migration partially ran, apply compensating transaction manually
# 4. Document the incident
# 5. Fix the migration, test, then re-run
```

### Rollback Decision Matrix

| Situation | Action |
|-----------|--------|
| Deployment succeeds, app crashes immediately | **Rollback immediately** |
| Deployment succeeds, errors spike gradually | **Investigate first, rollback if severe** |
| Database migration fails | **Do not rollback, fix migration** |
| Config change causes issues | **Rollback config via ConfigMap revert** |
| Single pod fails | **Auto-restart, no full rollback** |

### Rollback Communication

```bash
# Notify stakeholders
# Slack: "⚠️ ROLLBACK IN PROGRESS: auth-service v2.3.0 → v2.2.9
# Reason: Error rate spike to 15%. ETA 2 minutes."

# After rollback
# Slack: "✅ ROLLED BACK: auth-service restored to v2.2.9
# Error rate normalized to 0.1%. Incident post-mortem scheduled."
```

---

## 6. Backup Strategies

### Backup Scope

| Component | Frequency | Retention | Location |
|-----------|-----------|-----------|----------|
| Application code | On every release | 90 days | Artifact registry |
| Database | Every 6 hours | 30 days | Backup storage + cross-region |
| Persistent volumes | Weekly + before changes | 4 weeks | Object storage |
| Secrets (Vault) | Continuous | 90 days | Vault snapshots |
| ConfigMaps | On change | 30 days | Git |
| TLS certificates | On renewal | 1 year | Secrets manager |

### Database Backup

```bash
# PostgreSQL — full backup
kubectl exec postgres-0 -- pg_dumpall -U postgres | gzip > backup-$(date +%Y%m%d-%H%M%S).sql.gz

# Automated with CronJob
apiVersion: batch/v1
kind: CronJob
metadata:
  name: postgres-backup
spec:
  schedule: "0 */6 * * *"  # Every 6 hours
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: backup
              image: postgres:16-alpine
              command:
                - /bin/sh
                - -c
                - |
                  pg_dumpall -U postgres | gzip | aws s3 cp - s3://backups/postgres-$(date +%Y%m%d-%H%M%S).sql.gz
              env:
                - name: PGPASSWORD
                  valueFrom:
                    secretKeyRef:
                      name: postgres-credentials
                      key: password
          restartPolicy: OnFailure
```

### Persistent Volume Backup

```bash
# Velero (recommended for Kubernetes)
velero backup create auth-service-backup \
  --include-namespaces auth-service \
  --snapshot-volumes \
  --ttl 720h  # 30 days

# Check backup status
velero backup get
velero backup describe auth-service-backup --details
```

### Restore Procedures

#### Database Restore

```bash
# From backup file
kubectl exec -i postgres-0 -- psql -U postgres < backup.sql

# From S3
aws s3 cp s3://backups/postgres-20260526-120000.sql.gz - | zcat | kubectl exec -i postgres-0 -- psql -U postgres
```

#### Volume Restore

```bash
# Using Velero
velero restore create auth-service-restore \
  --from-backup auth-service-backup \
  --wait

# Verify
kubectl get pods -n auth-service
```

### Backup Verification

**Never consider a backup valid until you've tested restoring it.**

```bash
# Test restore to isolated environment
kubectl apply -f restore-test-namespace.yaml
kubectl exec postgres-test-0 -- psql -U postgres < backup.sql
# Run integrity checks
```

---

## 7. Post-Deployment Validation

> **See also:** For comprehensive monitoring, alerting, and observability setup, see [→ Monitoring](../observability/). For Spring Boot health endpoints and actuator probes, see that doc's Health Endpoints section.

### Immediate Validation (0-15 minutes)

```bash
# 1. Health check
curl -f https://api.example.com/actuator/health || echo "HEALTH CHECK FAILED"

# 2. Error rate
# Monitor: rate(http_server_requests_seconds_count{status=~"5.."}[5m])

# 3. Latency
# Monitor: histogram_quantile(0.99, rate(http_server_requests_seconds_bucket[5m]))

# 4. Pod status
kubectl get pods -l app=auth-service -o wide
```

### Smoke Test Suite

```bash
#!/bin/bash
set -e

API="https://api.example.com"
AUTH_TOKEN=$(curl -s -X POST $API/auth/login -d '{"username":"test","password":"test"}' | jq -r .token)

# Test 1: Health
curl -f $API/actuator/health || exit 1

# Test 2: User lookup
curl -f -H "Authorization: Bearer $AUTH_TOKEN" $API/users/1 || exit 1

# Test 3: Order creation
curl -f -X POST -H "Authorization: Bearer $AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"userId":1,"items":[{"productId":1,"quantity":2}]}' \
  $API/orders || exit 1

echo "All smoke tests passed"
```

### Monitoring for 24 Hours

After deployment, monitor:

| Metric | Threshold | Action |
|--------|-----------|--------|
| Error rate | > 1% | Page on-call |
| P99 latency | > 2s | Investigate |
| Pod restart count | > 0 | Check logs |
| Memory usage | > 80% | Scale or investigate |
| Disk usage | > 85% | Alert |

---

## Quick Reference

### Deployment Commands

```bash
# GitOps sync
argocd app sync <app-name> --force

# kubectl rollout
kubectl set image deployment/<name> <container>=<image>:<tag>
kubectl rollout status deployment/<name>
kubectl rollout undo deployment/<name>

# Check status
kubectl get pods -l app=<name>
kubectl describe deployment <name>
```

### Emergency Contacts

```
On-Call Engineer:    [PAGERDUTY LINK]
Platform Lead:       [CONTACT]
DBA Team:            [CONTACT]
Security Team:       [CONTACT]
```

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.1 | 2026-05-30 | Platform Team | Trimmed duplicate content; security and deployment pattern details moved to authoritative docs with cross-references |
| 1.0 | 2026-05-26 | Platform Team | Initial release |

---

**Related Documents:**
- [→ Kubernetes](../kubernetes/) — Rolling update, blue-green, canary deployment patterns
- [→ Security](../security/) — Kubernetes security hardening, network policies, RBAC, image scanning
- [→ Monitoring](../observability/) — Metrics, logging, tracing, alerting, health endpoints
- [→ Argo CD](../gitops/) — GitOps sync, drift detection

*This document is maintained by the Platform Engineering team. For questions or updates, contact #platform-engineering.*