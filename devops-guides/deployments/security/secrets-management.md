# Secrets Management in Kubernetes

*A practical guide to handling sensitive data securely — from Git to production*

---

## Architecture Overview

```mermaid
flowchart LR
    subgraph "Secret Sources"
        VAULT[HashiCorp Vault]
        ESO[External Secrets Operator]
        SS[Sealed Secrets]
        K8S[Kubernetes Secrets]
    end

    subgraph "In-Cluster"
        ESO -->|sync| K8S
        SS -->|decrypt| K8S
        VAULT -->|dynamic| APP[App Pod]
    end

    subgraph "CI/CD"
        CI[GitLab CI] -->|oidc| VAULT
        CI -->|push image| REG[Registry]
    end
```

---

## 1. The Security Hierarchy

### The Right Tool for the Right Use Case

| Level | Method | Use When |
|-------|--------|----------|
| **1 (Best)** | External Secrets Operator + Vault | Production workloads, dynamic secrets |
| **2** | Sealed Secrets | GitOps, cluster-only decryption |
| **3** | Kubernetes Secrets | Single cluster, manually managed |
| **4 (Last Resort)** | Env vars in Deployment | Legacy systems only |

### Golden Rule: Never Commit Secrets to Git

```
NEVER: password = "super-secret" in ConfigMap YAML
ALWAYS: password = {{ vault:secret/prod/db#password }}
```

---

## 2. External Secrets Operator (ESO)

### What It Is

ESO syncs secrets from external secret stores (Vault, AWS SM, GCP SM, Azure KV) into Kubernetes Secrets. The cluster polls the store periodically or on-demand.

### Architecture

```mermaid
flowchart TB
    subgraph "External"
        V[Vault Server]
    end

    subgraph "Cluster"
        ESO[ESO Controller] -->|watch| CRD[ExternalSecret CRD]
        ESO -->|create/update| KS[Kubernetes Secret]
        APP[App Pod] -->|mount| KS
    end

    CRD -->|defines sync| V
```

### Installation

```bash
# Install ESO with Helm
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets \
    -n external-secrets \
    --create-namespace \
    --set controller.clusterScope=false
```

### ClusterSecretStore (Vault Provider)

```yaml
# eso/cluster-secret-store.yaml
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: vault-backend
spec:
  provider:
    vault:
      server: "https://vault.internal:8200"
      path: "secret"
      version: "v2"
      auth:
        kubernetes:
          mountPath: kubernetes
          role: "my-app-role"
```

### ExternalSecret CRD

```yaml
# eso/external-secret-db.yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
  namespace: auth-service
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: db-credentials
    creationPolicy: Owner
    deletionPolicy: Retain
  data:
    - secretKey: host
      remoteRef:
        key: secret/prod/auth-service
        property: db_host
    - secretKey: password
      remoteRef:
        key: secret/prod/auth-service
        property: db_password
    - secretKey: username
      remoteRef:
        key: secret/prod/auth-service
        property: db_username
```

### Vault Policy for App Role

```hcl
# vault/policies/my-app-policy.hcl
path "secret/data/prod/auth-service" {
  capabilities = ["read"]
}

# Create role binding Kubernetes auth
vault write auth/kubernetes/role/my-app-role \
    bound_service_account_names=auth-service \
    bound_service_account_namespaces=auth-service \
    policies=my-app-policy \
    ttl=1h
```

### Usage in Pod

```yaml
# app/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service
spec:
  template:
    spec:
      serviceAccountName: auth-service
      containers:
        - name: auth-service
          env:
            - name: DB_HOST
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: host
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: password
```

---

## 3. Sealed Secrets

### What It Is

Sealed Secrets encrypt secrets using the cluster's asymmetric public key. The encrypted SealedSecret can be committed to Git. Only the cluster's Sealed Secrets controller can decrypt it.

### Installation

```bash
# Install controller
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/latest/download/controller.yaml

# Get the public key (for sealing locally)
kubeseal --fetch-cert \
    --controller-name=sealed-secrets \
    --controller-namespace=sealed-secrets \
    > pub-cert.pem
```

### Create and Seal a Secret

```bash
# Create a secret normally
kubectl create secret generic db-creds \
    --from-literal=password=secret123 \
    -n auth-service \
    --dry-run=client \
    -o yaml > secret.yaml

# Seal it (encrypt for this cluster)
kubeseal --cert=pub-cert.pem \
    -n auth-service \
    < secret.yaml > sealed-secret.yaml

# Now safe to commit sealed-secret.yaml to Git
rm secret.yaml
```

### SealedSecret YAML

```yaml
# sealed-secret.yaml (safe to commit to Git)
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: db-creds
  namespace: auth-service
spec:
  encryptedData:
    password: AgA...  # Encrypted by kubeseal
```

### Why Not Vault + ESO?

| Aspect | Sealed Secrets | ESO + Vault |
|--------|---------------|-------------|
| **External dependency** | None (self-contained) | Requires Vault running |
| **Dynamic secrets** | Static only | Supports dynamic DB creds |
| **Secret rotation** | Manual re-seal | Auto-poll with refreshInterval |
| **Best for** | GitOps-only clusters | Production with rotation needs |

---

## 4. Kubernetes Secrets (Baseline)

### Limitation: Base64 Encoding, Not Encryption

```bash
# Kubernetes Secrets are base64-encoded, NOT encrypted
# Anyone with API access can read them

echo "secret123" | base64
# Output: c2VjcmV0MTIzCg==

# Decode
echo "c2VjcmV0MTIzCg==" | base64 -d
# Output: secret123
```

### Enable Encryption at Rest

```yaml
# etcd-encryption.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aesgcm:
          keys:
            - name: key1
              secret: c2VjcmV0MTIzCg==  # Base64 key
      - identity: {}  # Fallback for existing secrets
```

```bash
# Enable in kube-apiserver
--encryption-provider-config=/path/to/etc/etcd-encryption.yaml
```

### Best Practice: Use short-lived ServiceAccount tokens

```yaml
# app/service-account.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: auth-service
  namespace: auth-service
---
# Automatically creates token secret (Kubernetes 1.24+)
apiVersion: v1
kind: Secret
metadata:
  name: auth-service-token
  annotations:
    kubernetes.io/service-account.name: auth-service
type: kubernetes.io/service-account-token
```

---

## 5. Vault Integration via CSI Provider

### What CSI Is

Container Storage Interface driver for Vault. Pods mount secrets as files from a volume. Secrets are injected at mount time, not as env vars.

### Benefits Over Env Vars

- Secrets never appear in `kubectl describe pod` output
- Secrets are mounted read-only into the container filesystem
- Automatic re-mount when secret rotates

### Setup

```bash
# Install Vault CSI provider
helm repo add hashicorp https://helm.releases.hashicorp.com
helm install vault-csi hashicorp/vault-csi \
    -n vault-csi \
    --create-namespace
```

### CSI SecretProviderClass

```yaml
# vault/csi-secret-provider.yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: db-credentials
  namespace: auth-service
spec:
  provider: vault
  parameters:
    roleName: "auth-service"
    vaultAddress: "http://vault:8200"
    vaultBaseSecrets:
      - secretName: "db-credentials"
        path: "secret/data/prod/auth-service"
        keys:
          - "db_password"
          - "db_username"
```

### Pod Using CSI Volume

```yaml
# app/deployment-csi.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service
spec:
  template:
    spec:
      serviceAccountName: auth-service
      containers:
        - name: auth-service
          volumeMounts:
            - name: vault-db-creds
              mountPath: /mnt/secrets
              readOnly: true
      volumes:
        - name: vault-db-creds
          csi:
            driver: secrets-store.csi.k8s.io
            readOnly: true
            secretProviderClassName: db-credentials
```

---

## 6. GitLab CI/CD Secrets Integration

### OIDC (Preferred — No Long-Lived Credentials)

```yaml
# .gitlab-ci.yml
deploy-production:
  stage: deploy
  image: hashicorp/vault:latest
  id_tokens:
    VAULT_OIDC_TOKEN:
      aud: https://gitlab.com
  script:
    - |
      # Login to Vault using OIDC
      VAULT_TOKEN=$(vault write -field=token auth/gitlab/login \
        role=auth-service-prod \
        jwt=$VAULT_OIDC_TOKEN)
      export VAULT_TOKEN

      # Read secret
      DB_PASS=$(vault kv get -field=password secret/prod/auth-service)
      echo $DB_PASS | kubectl create secret generic db-creds \
        --from-literal=password=- \
        --dry-run=client -o yaml | kubectl apply -f-
```

### Vault Policy for OIDC

```hcl
# vault/policies/gitlab-oidc.hcl
path "auth/gitlab/role/auth-service-prod" {
  capabilities = ["read"]
}

# Allow reading specific secret path
path "secret/data/prod/auth-service" {
  capabilities = ["read"]
}
```

### Vault Role (GitLab OIDC)

```bash
vault write auth/gitlab/role/auth-service-prod \
    project_id=12345 \
    policies=gitlab-oidc \
    ttl=1h
```

---

## 7. Secret Scanning in CI

### Trivy Scanner

```yaml
# .gitlab-ci.yml
security-scan:
  stage: security
  image: aquasec/trivy:latest
  script:
    - trivy image --exit-code 1 --severity HIGH,CRITICAL $IMAGE
  only:
    changes:
      - src/**
```

### Checkov (Infrastructure as Code)

```bash
# Scan Kubernetes YAML for secret issues
checkov -f k8s/deployment.yaml \
    --check KCV0032,KCV0033 \
    --skip-check KCV0000

# KCV0032: Container not running as non-root
# KCV0033: Container not dropping all capabilities
```

---

## 8. Security Checklist

### Secrets Management

- [ ] No secrets in Git (check with `git log --all --full-history -S "password"`)
- [ ] ESO or Sealed Secrets used for GitOps compatibility
- [ ] Vault dynamic secrets for database credentials (auto-rotate)
- [ ] ServiceAccount tokens mounted with `automountServiceAccountToken: false` where not needed
- [ ] Secrets encrypted at rest (etcd encryption)

### Network

- [ ] NetworkPolicy default-deny on all namespaces
- [ ] Only necessary ports exposed
- [ ] No hostPort or hostNetwork unless explicitly required

### RBAC

- [ ] ServiceAccount has minimal Role (not ClusterRole unless needed)
- [ ] No wildcard (`"*"`) in `resourceNames` for Secrets access
- [ ] Regular audit of ServiceAccount usage: `kubectl get serviceaccounts -A -o wide`

---

## Related Documents

- [→ Security Hardening](../security/) — Container security, RBAC, network policies
- [→ Kubernetes](../kubernetes/) — Pod security context, service accounts
- [→ GitLab CI/CD](../cicd/) — OIDC configuration, Vault integration
- [→ Argo CD](../gitops/) — Sealed Secrets in GitOps workflows