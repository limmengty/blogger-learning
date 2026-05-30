# Security Best Practices

## Overview

Security in deployment automation spans the entire pipeline — from secrets management to container hardening to network policies. A breach at any layer can compromise the entire system, so security must be baked in at every stage.

**Key Areas:**
- Secrets management — never store passwords in Git
- Container security — run as non-root, use minimal images
- Network isolation — restrict traffic between services
- Pipeline security — protect CI/CD credentials and configurations
- Infrastructure security — secure Kubernetes, cloud resources, and access controls

---

## Related Documents

- [→ Kubernetes](../kubernetes/) — Pod security context, RBAC, resource quotas
- [→ GitLab CI/CD](../cicd/) — Pipeline security (Vault integration, OIDC)
- [→ Argo CD](../gitops/) — GitOps security considerations
- [→ Monitoring](../observability/) — Security incident detection via monitoring
- [→ Secrets Management](secrets-management.md) — Vault, ESO, Sealed Secrets
- [→ Network Policies](network-policies.md) — Pod-to-pod isolation

---

## Secrets Management

### Principles

1. **Never commit secrets to Git** — even encrypted secrets in the repo are a risk
2. **Use short-lived credentials** — rotate tokens and keys frequently
3. **Grant least privilege** — only the permissions each service actually needs
4. **Audit access** — log who accessed what and when

### HashiCorp Vault

```bash
# Store a secret
vault kv put secret/prod/auth-service db_password="secretpassword"

# Read a secret
vault kv get -format=json secret/prod/auth-service

# Use with Kubernetes
vault kv get -format=json secret/prod/auth-service | jq -r '.data.data.db_password'
```

### External Secrets Operator (Kubernetes)

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: auth-service-secrets
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: app-secrets
    creationPolicy: Owner
  data:
    - secretKey: db-password
      remoteRef:
        key: secret/prod/auth-service
        property: db_password
```

### GitLab CI/CD Secrets

```yaml
# .gitlab-ci.yml
variables:
  # Register in Settings → CI/CD → Variables
  DOCKER_REGISTRY_PASSWORD: $REGISTRY_PASSWORD

deploy:
  stage: deploy
  script:
    - echo "$DOCKER_REGISTRY_PASSWORD" | docker login -u ci-user --password-stdin
```

### Ansible Vault

```bash
# Encrypt a file
ansible-vault create vault.yml

# Encrypt a string
ansible-vault encrypt_string "mypassword" --name "db_password"
```

```yaml
# playbook.yml
vars_files:
  - vault.yml  # Decrypted at runtime with vault password

tasks:
  - name: Set database password
    set_fact:
      db_pass: "{{ vault_db_password }}"
```

---

## Container Security

### Non-Root User

```dockerfile
FROM eclipse-temurin:21-jre-alpine
RUN addgroup -S app && adduser -S app -G app
USER app
COPY --chown=app:app app.jar /app/
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

```yaml
# Kubernetes security context
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  runAsGroup: 1000
  fsGroup: 1000
```

### Minimal Base Images

```dockerfile
# Good: Minimal distroless image
FROM gcr.io/distroless/java17-debian11

# Good: Alpine (small footprint)
FROM eclipse-temurin:21-jre-alpine

# Bad: Full Ubuntu (large attack surface)
FROM ubuntu:22.04
```

### Read-Only Root Filesystem

```yaml
securityContext:
  readOnlyRootFilesystem: true
```

### Drop Capabilities

```yaml
securityContext:
  capabilities:
    drop:
      - ALL
```

### Multi-Stage Builds (No Build Tools in Final Image)

```dockerfile
# Build stage
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY . .
RUN ./mvnw package -DskipTests

# Runtime stage
FROM eclipse-temurin:21-jre-alpine
RUN addgroup -S app && adduser -S app -G app
USER app
COPY --from=builder --chown=app:app /app/target/app.jar /app/
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

---

## Kubernetes Security

### Network Policies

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
        - podSelector:
            matchLabels:
              app: redis
      ports:
        - port: 6379
    - to:
        - namespaceSelector: {}  # Allow DNS
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - port: 53
```

### Pod Security Standards

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

### Resource Quotas

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: production-quota
spec:
  hard:
    pods: "100"
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
```

### Security Context at Namespace Level

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  annotations:
    seccomp.security.alpha.kubernetes.io/pod: RuntimeDefault
```

---

## CI/CD Pipeline Security

### GitLab CI/CD

```yaml
# Limit job permissions
deploy-production:
  stage: deploy
  environment:
    name: production
  # Use protected variables (masked, not logged)
  variables:
    KUBECONFIG: $KUBECONFIG_PROD
  script:
    - kubectl apply -f k8s/
```

### Jenkins Pipeline Security

```groovy
pipeline {
    agent any

    // Use credentials (masked in logs)
    environment {
        VAULT_PASSWORD = credentials('vault-password')
    }

    stages {
        stage('Deploy') {
            steps {
                withCredentials([
                    string(credentialsId: 'db-password', variable: 'DB_PASS') {
                        sh './deploy.sh --password $DB_PASS'
                    }
                ])
            }
        }
    }
}
```

### OIDC for Cloud Access

```yaml
# GitLab CI — no long-lived AWS keys
deploy:
  image: registry.gitlab.com/kanufy/kane:latest
  oidc:
    audience: https://gitlab.com
  script:
    - unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY  # Ensure no hardcoded keys
    - aws configure import --from-session-manager
```

---

## Docker Security

### Scan Images

```bash
# Scan local image
docker scan myapp:latest

# In CI/CD — fail on critical vulnerabilities
docker scout cves --exit-code --only-severity critical myapp:latest
```

### Content Trust

```bash
# Enable Docker Content Trust
export DOCKER_CONTENT_TRUST=1
export DOCKER_CONTENT_TRUST_SERVER=https://notary.example.com

# Sign and push
docker trust sign myapp:latest
```

### Registry Security

```yaml
# Require HTTPS and authentication
services:
  registry:
    image: registry:2
    environment:
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: "Registry Realm"
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
    volumes:
      - ./auth/htpasswd:/auth/htpasswd
```

---

## Cloud Security

### AWS IAM — Least Privilege

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "s3:GetObject",
      "s3:PutObject"
    ],
    "Resource": "arn:aws:s3:::my-bucket/my-prefix/*"
  }]
}
```

### Terraform — S3 Bucket Policies

```hcl
resource "aws_s3_bucket" "app_bucket" {
  bucket = "my-app-bucket"
}

resource "aws_s3_bucket_policy" "app_policy" {
  bucket = aws_s3_bucket.app_bucket.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "HTTPSOnly"
        Effect = "Deny"
        Principal = "*"
        Action = "s3:*"
        Resource = [
          aws_s3_bucket.app_bucket.arn,
          "${aws_s3_bucket.app_bucket.arn}/*"
        ]
        Condition = {
          Bool = {
            "aws:SecureTransport" = "false"
          }
        }
      }
    ]
  })
}
```

### Terraform — RDS Encryption

```hcl
resource "aws_db_instance" "main" {
  identifier           = "mydb"
  engine              = "postgres"
  engine_version      = "16.3"
  instance_class      = "db.t3.medium"
  allocated_storage   = 100
  storage_encrypted   = true
  deletion_protection = true  # Prevent accidental deletion
  backup_retention_period = 7
  multi_az            = true
}
```

---

## Keycloak / OAuth2 Security

### Service-to-Service Auth

```yaml
# Kubernetes: Use ServiceAccount tokens
apiVersion: v1
kind: ServiceAccount
metadata:
  name: auth-service
---
apiVersion: v1
kind: Secret
metadata:
  name: auth-service-token
  annotations:
    kubernetes.io/service-account.name: auth-service
type: kubernetes.io/service-account-token
```

```yaml
# In pod spec
spec:
  serviceAccountName: auth-service
```

### Network Policies — Service Mesh

```yaml
# Istio AuthorizationPolicy
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: auth-service-policy
spec:
  selector:
    matchLabels:
      app: auth-service
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/default/sa/api-gateway"]
```

---

## Supply Chain Security

### SLSA Framework

```yaml
# GitHub Actions — Generate provenance
- name: Generate provenance
  uses: actions/attest-build-provenance@v1
  with:
    subject-path: 'myapp.jar'
```

### Signed Images (Cosign)

```bash
# Sign an image
cosign sign --yes myregistry/myapp:latest

# Verify
cosign verify myregistry/myapp:latest
```

### SBOM (Software Bill of Materials)

```bash
# Generate SBOM with Syft
syft myapp:latest -o cyclonedx-json > sbom.json

# Scan SBOM with Grype
grype sbom:sbom.json
```

---

## Compliance Checklist

### Container Security
- [ ] Run containers as non-root user
- [ ] Use minimal base images (Alpine, distroless)
- [ ] Scan images for vulnerabilities in CI/CD
- [ ] Use read-only root filesystem where possible
- [ ] Drop all Linux capabilities
- [ ] No secrets in Dockerfile or environment variables
- [ ] Multi-stage builds to exclude build tools

### Kubernetes Security
- [ ] Network policies to restrict traffic
- [ ] Pod Security Standards enforced
- [ ] Resource quotas to prevent DoS
- [ ] No privileged pods
- [ ] ServiceAccount tokens mounted only when needed
- [ ] etcd encryption at rest
- [ ] API server authentication and authorization

### CI/CD Security
- [ ] Secrets stored in vault, not in Git
- [ ] Pipeline credentials are short-lived (OIDC preferred)
- [ ] Build logs do not expose secrets
- [ ] Container images signed and verified
- [ ] Dependencies scanned for vulnerabilities

---

## Next Steps

- **[→ Monitoring](../observability/)** — for observability that detects security incidents
- **[→ Argo CD](../gitops/)** — for secure GitOps workflows
- **[→ Terraform](../iac/)** — for secure infrastructure provisioning