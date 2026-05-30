# Deployment Automation Fundamentals

*A comprehensive guide to modern deployment workflows — from local dev to production Kubernetes*

---

## Architecture Overview

```mermaid
flow LR
    subgraph CI["CI / Build"]
        A[GitLab CI] --> B[GitHub Actions]
        A --> C[Jenkins]
    end

    subgraph Provision["Infrastructure"]
        D[Terraform] --> E[Cloud APIs]
        F[Ansible] --> E
    end

    subgraph Runtime["Runtime"]
        G[Kubernetes]
        H[Docker Compose]
    end

    subgraph GitOps["GitOps"]
        I[Argo CD] --> G
        J[Flux] --> G
    end

    subgraph Observe["Observability"]
        K[Prometheus] --> L[Grafana]
        M[Logs] --> N[ELK / Loki]
    end

    CI --> Provision
    CI --> G
    Provision --> G
    G --> GitOps
    G --> Observe
    H -.->|local dev| G
```

---

## Folder Structure

```
deployments/
├── README.md                        # This file
│
├── kubernetes/                      # Container orchestration
│   ├── introduction.md              # Deployment automation landscape
│   └── kubernetes.md                # K8s core concepts, deployments, services, HPA
│
├── cicd/                            # CI/CD pipelines
│   ├── gitlab-cicd.md              # GitLab CI/CD pipelines
│   └── jenkins-pipelines.md         # Jenkins declarative pipelines
│
├── iac/                             # Infrastructure as Code
│   ├── terraform.md                 # Terraform provisioning (AWS/GCP/Azure)
│   └── ansible.md                   # Ansible server configuration
│
├── gitops/                          # GitOps delivery
│   └── argocd.md                    # Argo CD continuous delivery
│
├── observability/                    # Monitoring & logging
│   └── monitoring.md                # Prometheus, Grafana, alerting, SLOs
│
├── security/                         # Security hardening
│   └── security.md                  # Secrets, container hardening, network policies
│
├── strategy/                        # Deployment operations
│   └── deployment-strategy-guide.md # Rollback, backup, post-deploy validation
│
└── local-dev/                       # Local development
    └── docker-compose.md           # Docker Compose for local dev & testing
```

---

## Reading Paths

Choose a path based on your goal:

### Path 1: Understand the Full Landscape
```
kubernetes/introduction.md → cicd/gitlab-cicd.md → kubernetes/kubernetes.md → gitops/argocd.md → security/security.md → observability/monitoring.md
```

### Path 2: Implement CI/CD from Scratch
```
kubernetes/introduction.md → cicd/gitlab-cicd.md (or cicd/jenkins-pipelines.md) → local-dev/docker-compose.md
```

### Path 3: Deploy to Kubernetes
```
kubernetes/introduction.md → iac/terraform.md → iac/ansible.md → kubernetes/kubernetes.md → gitops/argocd.md → security/security.md
```

### Path 4: Secure Your Deployment Pipeline
```
security/security.md → cicd/gitlab-cicd.md → observability/monitoring.md → strategy/deployment-strategy-guide.md
```

---

## Tool Decision Matrix

| Need | First Choice | Alternative |
|------|-------------|--------------|
| Cloud infrastructure provision | Terraform | Pulumi, CloudFormation |
| Server configuration | Ansible | Chef, SaltStack |
| Container orchestration (prod) | Kubernetes | Nomad, Docker Swarm |
| Local dev multi-container | Docker Compose | None |
| GitOps sync in Kubernetes | Argo CD | Flux |
| Build & test automation | GitLab CI/CD | Jenkins, GitHub Actions |
| Container registry | Harbor | AWS ECR, GCR |
| Secrets management | HashiCorp Vault + ESO | Kubernetes Sealed Secrets |
| Monitoring | Prometheus + Grafana | Datadog, CloudWatch |

---

## Quick Reference: Common Commands

```bash
# GitOps sync
argocd app sync <app-name> --force

# Kubernetes rollout
kubectl set image deployment/<name> <container>=<image>:<tag>
kubectl rollout status deployment/<name>
kubectl rollout undo deployment/<name>

# Docker Compose
docker compose up --build
docker compose logs -f <service>

# Terraform
terraform init && terraform plan && terraform apply
terraform workspace select production

# Ansible
ansible-playbook playbooks/deploy.yml -i inventory/prod/hosts.yml
```

---

## Prerequisites

- Familiarity with Linux command line
- Basic understanding of containers (Docker)
- Some experience with cloud providers (AWS, GCP, Azure)
- Awareness of CI/CD concepts

---

## Related Documents

For Java/Spring Boot-specific patterns and code examples, see the parent `java-guides/` collection:

- [→ Architecture Patterns](../architecture/) — CQRS, Event Sourcing, Clean Architecture
- [→ Messaging](../messaging/) — Kafka, RabbitMQ, Outbox Pattern
- [→ Resilience](../resilience/) — Circuit Breaker, Retry, Rate Limiting
- [→ Observability](../observability/) — Distributed tracing, structured logging

---

## Contributing

When adding new deployment docs:
1. Place in the appropriate subfolder
2. Add Mermaid diagrams for architecture/pipeline flows
3. Include a "Related Documents" section with cross-links
4. Update this README's Table of Contents