# 1. Introduction to Deployment Automation

## What Is Deployment Automation?

Deployment automation transforms manual, error-prone processes into reproducible, auditable workflows. It replaces "someone SSHs in and runs a script" with "a system executes a defined pipeline every time code changes."

**The maturity ladder:**

```
Manual → Scripted → Pipeline → GitOps → Policy-as-Code
  │         │           │          │          │
  │         │           │          │          └── Rules enforced automatically
  │         │           │          └── Git is source of truth
  │         │           └── CI tool triggers on code changes
  │         └── Bash/Python scripts automate steps
  └── Human runs each step manually
```

Each step up the ladder removes human intervention and increases consistency.

---

## Why Automation Matters

### The Cost of Manual Deployments

| Problem | Impact |
|---------|--------|
| Inconsistent environments | "Works on my machine" — production fails |
| No audit trail | Unknown who deployed what and when |
| Long lead times | Days between code complete and prod |
| Highfailure rate | Manual steps fail under pressure |
| No rollback plan | Recovery takes hours instead of minutes |

### What Automation Provides

- **Reproducibility** — the same pipeline runs the same way every time
- **Auditability** — every deployment is a Git commit with a timestamp
- **Speed** — human time replaced by machine time
- **Safety** — automated testing and rollback reduce blast radius
- **Confidence** — engineers can deploy without fear

---

## The Deployment Pipeline Architecture

A modern deployment pipeline has distinct layers, each with a specific responsibility:

```
┌─────────────────────────────────────────────────────────────┐
│                     CI/CD ORCHESTRATION                       │
│  GitLab CI / Jenkins / GitHub Actions                       │
│  Triggers on push, runs build, calls downstream tools        │
└────────────────────┬────────────────────────────────────────┘
                     │
         ┌───────────┼───────────┐
         ▼           ▼           ▼
┌─────────────┐ ┌─────────┐ ┌──────────────────┐
│ INFRA AS    │ │  BUILD  │ │ CONFIG MANAGEMENT│
│    CODE     │ │  IMAGES │ │    (ANSIBLE)     │
│ Terraform   │ │  Docker │ │ Configure servers │
└─────────────┘ └─────────┘ └──────────────────┘
         │           │
         └───────────┼───────────┐
                     ▼           ▼
           ┌─────────────────┐ ┌──────────────┐
           │   RUNTIME        │ │   GITOPS      │
           │   Kubernetes     │ │   Argo CD     │
           │   Deploy, scale  │ │   Sync state  │
           └─────────────────┘ └──────────────┘
```

### Layer Responsibilities

| Layer | Tools | Responsibility |
|-------|-------|----------------|
| **Orchestration** | GitLab CI, Jenkins | Trigger pipeline, coordinate stages |
| **Infrastructure** | Terraform | Provision cloud resources, networking, DNS |
| **Build** | Docker, Maven/Gradle | Compile code, package into images |
| **Configuration** | Ansible | Configure OS, install packages, set up services |
| **Runtime** | Kubernetes | Deploy containers, manage scaling, health |
| **GitOps** | Argo CD | Ensure cluster matches Git; rollback on Git revert |

---

## Key Principles

### 1. Everything as Code

Infrastructure (Terraform), configuration (Ansible), pipeline (Jenkinsfile), and policy (OPA) should all live in Git. This makes every change:
- Reviewable via pull request
- Reversible via `git revert`
- Auditable via `git log`

### 2. Immutability

Prefer replacing resources over modifying them. A new EC2 instance with updated config is safer than SSH-ing into an existing one and tweaking it.

### 3. Idempotency

Automation should produce the same result regardless of how many times it runs. Ansible tasks are inherently idempotent — running a playbook twice should not cause side effects.

### 4. Single Source of Truth

Git is the source of truth. Not the running Kubernetes cluster. Not the running database. If they diverge, Git wins and you resync.

### 5. Fail Fast

Automate testing at every stage. Catching a bad image in CI is fast and cheap. Catching it in production at 3 AM is expensive and stressful.

---

## Tool Selection Framework

### Which Tools to Use and When

| Need | First Choice | Alternative |
|------|-------------|-------------|
| Cloud infrastructure provision | Terraform | Pulumi, CloudFormation |
| Server configuration | Ansible | Chef, SaltStack |
| Container orchestration | Kubernetes | Nomad, Docker Swarm |
| CI/CD pipeline | GitLab CI/CD | Jenkins, GitHub Actions |
| GitOps in Kubernetes | Argo CD | Flux, Jenkins X |
| Local development | Docker Compose | None |
| Secret management | Vault, External Secrets Operator | Kubernetes Sealed Secrets |

### Tool Composition Examples

**Startup small team (docker-compose + GitLab CI):**
```
GitLab CI → docker-compose build → docker-compose up
```

**Growing team (Terraform + Ansible + Kubernetes):**
```
GitLab CI → Terraform → Ansible → Kubernetes manifests
```

**Enterprise (full GitOps):**
```
GitLab CI → Build image → Update GitOps repo → Argo CD → Kubernetes
                ↑ Git commit is the deployment trigger
```

---

## The Deployment Workflow Step by Step

### Standard Flow

1. **Developer pushes code** → triggers CI pipeline
2. **CI builds** → compiles code, runs unit tests
3. **CI packages** → builds Docker image, pushes to registry
4. **CI executes IaC** → Terraform provisions/updates infrastructure
5. **CI runs config** → Ansible configures servers if needed
6. **CI updates GitOps** → commits new image tag to GitOps repo
7. **Argo CD syncs** → detects changed manifests, deploys to Kubernetes
8. **Monitoring watches** → alerts on failure, triggers rollback if needed

### Argo CD Sync Flow

```
Developer Push
     │
     ▼
GitLab CI Build & Push Image
     │
     ▼
GitLab CI commits new image tag to GitOps repo
     │
     ▼
Argo CD detects drift (cluster ≠ Git)
     │
     ▼
Argo CD syncs manifests to cluster
     │
     ▼
Kubernetes rolls out new pods
```

---

## Next Steps

Now that you understand the landscape, choose your path:

- **[→ GitLab CI/CD Pipelines](../cicd/)** — if you want to implement build and deployment automation
- **[→ Ansible](../iac/)** — if you need server configuration management
- **[→ Terraform](../iac/)** — if you want to understand infrastructure as code
- **[→ Kubernetes](kubernetes.md)** — if you're deploying containers in production

If you're building a complete pipeline, follow the docs in order. If you're solving a specific problem, jump directly to the relevant section.
