# 2. GitLab CI/CD Pipelines

## Overview

GitLab CI/CD is GitLab's built-in continuous integration and deployment engine. Pipelines are defined in `.gitlab-ci.yml` in the repository root, making them version-controlled and reviewable like application code.

**Why GitLab CI/CD:**
- Built into GitLab — no separate server to maintain
- YAML-based configuration — easy to read and version
- Native Docker support — first-class container workflow
- Auto DevOps — can auto-detect and build many application types
- Native Kubernetes integration — deploy directly to cluster

---

## Related Documents

- [→ Kubernetes](../kubernetes/) — Kubernetes deployments, HPA, probes, security context
- [→ Security](../security/) — Container scanning, secrets management, image hardening
- [→ Argo CD](../gitops/) — GitOps sync after image build
- [→ Docker Compose](../local-dev/) — Local development Docker setup
- [→ Monitoring](../observability/) — Observability pipeline integration

---

## Core Concepts

### Pipeline Structure

```mermaid
flowchart LR
    subgraph "Stage 1: test"
        UT[unit-tests]
        IT[integration-tests]
    end

    subgraph "Stage 2: build"
        BI[build-image]
    end

    subgraph "Stage 3: security"
        CS[container-scan]
    end

    subgraph "Stage 4: deploy"
        DS[deploy-staging]
        DP[deploy-production]
    end

    UT --> IT --> BI --> CS --> DS --> DP
```

| Concept | Description |
|---------|-------------|
| **Pipeline** | Top-level workflow, contains all stages |
| **Stage** | A group of jobs that run in parallel |
| **Job** | Smallest unit of work; runs a script in a defined environment |
| **Runner** | The machine that executes jobs |

### Key Concepts

| Concept | Description |
|---------|-------------|
| `stages` | Ordered list of stage names; jobs in earlier stages run first |
| `image` | Docker image used to run the job |
| `script` | Commands executed inside the container |
| `only/except` | Conditions for when to run a job |
| `needs` | Jobs from other stages to wait for before starting |
| `artifacts` | Files passed between jobs |
| `variables` | Environment variables available in jobs |
| `before_script` | Commands that run before every job's `script` |

---

## Basic Pipeline Structure

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - deploy

variables:
  DOCKER_REGISTRY: registry.example.com
  APP_NAME: auth-service

build:
  stage: build
  image: docker:24-dind
  services:
    - docker:24-dind
  script:
    - docker build -t $DOCKER_REGISTRY/$APP_NAME:$CI_COMMIT_SHA .
    - docker push $DOCKER_REGISTRY/$APP_NAME:$CI_COMMIT_SHA
  only:
    - main
    - develop

test:
  stage: test
  image: maven:3.9-eclipse-temurin-21
  script:
    - mvn test -Dspring.profiles.active=test
  coverage: '/Total:.*?([0-9]{1,3})%/'
  artifacts:
    reports:
      junit: target/surefire-reports/*.xml

deploy-staging:
  stage: deploy
  script:
    - kubectl config use-context staging
    - kubectl set image deployment/$APP_NAME $APP_NAME=$DOCKER_REGISTRY/$APP_NAME:$CI_COMMIT_SHA
    - kubectl rollout status deployment/$APP_NAME --timeout=5m
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - develop

deploy-production:
  stage: deploy
  script:
    - kubectl config use-context production
    - kubectl set image deployment/$APP_NAME $APP_NAME=$DOCKER_REGISTRY/$APP_NAME:$CI_COMMIT_SHA
    - kubectl rollout status deployment/$APP_NAME --timeout=5m
  environment:
    name: production
    url: https://api.example.com
  when: manual
  only:
    - main
```

---

## Microservices Pipeline Architecture

When managing microservices, each service should have its own pipeline triggered by changes to its directory.

### Parent Pipeline

```yaml
# .gitlab-ci.yml (root)
stages:
  - build
  - test
  - security
  - build-images
  - deploy

include:
  - local: 'services/auth-service/.gitlab-ci.yml'
  - local: 'services/order-service/.gitlab-ci.yml'
  - local: 'services/product-service/.gitlab-ci.yml'
```

### Service-Specific Pipeline

```yaml
# services/auth-service/.gitlab-ci.yml
stages:
  - test
  - build
  - deploy

auth-test:
  stage: test
  image: maven:3.9-eclipse-temurin-21
  script:
    - mvn test -Dspring.profiles.active=test
  only:
    changes:
      - services/auth-service/**
      - pom.xml

auth-build:
  stage: build
  needs: [auth-test]
  image: docker:24-dind
  services:
    - docker:24-dind
  script:
    - docker login $CI_REGISTRY -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD
    - docker build --cache-from $CI_REGISTRY/auth-service:latest -t $CI_REGISTRY/auth-service:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY/auth-service:$CI_COMMIT_SHA
  variables:
    DOCKER_TLS_CERTDIR: "/certs/client"
  only:
    - main
    - develop

auth-deploy-staging:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - kubectl config use-context staging
    - kubectl set image deployment/auth-service auth-service=$CI_REGISTRY/auth-service:$CI_COMMIT_SHA
  environment:
    name: staging
  only:
    - develop
```

---

### Trigger-Based Filtering

The `changes` keyword prevents pipeline runs when unrelated files change:

```yaml
auth-test:
  stage: test
  only:
    changes:
      - services/auth-service/**
      - pom.xml
      - shared-library/**  # If using shared modules
```

This is especially useful in monorepos where changing `order-service` should not trigger `auth-service` tests.

---

## Docker Layer Caching

Building Docker images from scratch on every pipeline run is slow. Layer caching reuses layers from the previous build.

```yaml
docker-build:
  stage: build
  image: docker:24-dind
  services:
    - docker:24-dind
  script:
    - docker login $CI_REGISTRY -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD
    - docker build --pull --cache-from $CI_REGISTRY/$APP_NAME:latest -t $CI_REGISTRY/$APP_NAME:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY/$APP_NAME:$CI_COMMIT_SHA
    - docker push $CI_REGISTRY/$APP_NAME:latest  # Update cache tag
  variables:
    DOCKER_TLS_CERTDIR: "/certs/client"
```

**How it works:**
1. `--cache-from $CI_REGISTRY/$APP_NAME:latest` pulls the image layers from the registry
2. Docker uses those layers as a cache during build
3. Only changed layers rebuild
4. The new latest tag updates the cache for the next run

---

## Multi-Stage Docker Builds

Build the application in one stage, extract only the runtime artifacts in the final stage:

```dockerfile
# Dockerfile
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY mvnw pom.xml ./
COPY .mvn .mvn
RUN ./mvnw dependency:go-offline -q
COPY src src
RUN ./mvnw package -DskipTests -q
RUN java -Djarmode=layertools -jar target/*.jar extract --destination target/extracted

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN addgroup -S app && adduser -S app -G app
USER app
COPY --from=builder /app/target/extracted/dependencies/ ./
COPY --from=builder /app/target/extracted/spring-boot-loader/ ./
COPY --from=builder /app/target/extracted/snapshot-dependencies/ ./
COPY --from=builder /app/target/extracted/application/ ./
EXPOSE 8080
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

This produces a small final image (JRE + app layers only) without build tools or source code.

---

## Environment-Specific Deployments

### Sequential Promotion

```yaml
deploy-dev:
  stage: deploy
  only:
    - develop
  script:
    - kubectl config use-context dev
    - kubectl apply -k k8s/overlays/dev
  environment:
    name: development

deploy-staging:
  stage: deploy
  needs: [deploy-dev]
  only:
    - develop
  script:
    - kubectl config use-context staging
    - kubectl apply -k k8s/overlays/staging
  environment:
    name: staging

deploy-production:
  stage: deploy
  needs: [deploy-staging]
  when: manual  # Requires human approval
  only:
    - main
  script:
    - kubectl config use-context production
    - kubectl apply -k k8s/overlays/production
    - kubectl rollout status deployment/auth-service --timeout=10m
  environment:
    name: production
```

### When to Use Manual Gates

The `when: manual` directive creates a "Deploy" button in the GitLab UI. Use it for:
- Production deployments (require explicit sign-off)
- Database-migrating changes (require DBA approval)
- High-risk feature releases (require team lead review)

---

## Secrets Management in GitLab CI

### CI/CD Variables

Store secrets in GitLab CI/CD settings (Settings → CI/CD → Variables) and inject them as environment variables:

```yaml
deploy-production:
  stage: deploy
  script:
    - kubectl config use-context production
    - kubectl create secret docker-registry regcred --docker-server=$CI_REGISTRY --docker-username=$CI_REGISTRY_USER --docker-password=$CI_REGISTRY_PASSWORD --docker-email=$GITLAB_USER_EMAIL -o yaml | kubectl apply -f-
    - kubectl set image secret regcred -n default
    - kubectl rollout status deployment/auth-service
```

### Vault Integration

For production-grade secrets, use HashiCorp Vault:

```yaml
deploy-production:
  stage: deploy
  image: hashicorp/vault:latest
  script:
    - export VAULT_ADDR="$VAULT_ADDR"
    - export VAULT_TOKEN="$(vault login -method=userpass username=$CI_VAULT_USER password=$CI_VAULT_PASSWORD -format=json | jq -r '.auth.client_token')"
    - DB_PASSWORD=$(vault kv get -format=json secret/prod/db | jq -r '.data.data.password')
    - kubectl create secret generic db-creds --from-literal=password=$DB_PASSWORD --dry-run=client -o yaml | kubectl apply -f-
```

---

## GitLab CI/CD Best Practices

### 1. Use `changes` to Skip Unnecessary Pipelines

```yaml
# Only test auth-service when auth files change
auth-test:
  only:
    changes:
      - services/auth-service/**
      - shared/commons/**
```

### 2. Cache Dependencies Between Runs

```yaml
mvn-test:
  stage: test
  image: maven:3.9-eclipse-temurin-21
  cache:
    key: maven-$CI_COMMIT_REF_SLUG
    paths:
      - .m2/repository
  script:
    - mvn test
```

### 3. Set Resource Limits

```yaml
docker-build:
  stage: build
  image: docker:24-dind
  resource_group: docker-builder  # Prevents parallel builds
  script:
    - docker build ...
```

### 4. Use `needs` for Directed Acyclic Graph (DAG) Pipelines

Instead of waiting for all previous stages to complete, `needs` lets a job depend only on specific jobs:

```yaml
deploy-staging:
  stage: deploy
  needs: [docker-build]  # Don't wait for test stage if tests passed
  script:
    - kubectl apply -f k8s/
```

This reduces pipeline duration when early stages have expensive jobs.

### 5. Monitor Pipeline Health

```yaml
deploy-production:
  stage: deploy
  scripts:
    - kubectl rollout status deployment/$APP_NAME --timeout=10m
  after_script:
    - if [ $? -ne 0 ]; then kubectl rollout undo deployment/$APP_NAME; fi
```

Automatic rollback on failed deployment ensures no prolonged downtime.

---

## Common Patterns

### Pattern 1: Build Once, Deploy Many

Build the Docker image once (on main), then reference that image tag throughout the pipeline:

```yaml
build:
  stage: build
  only:
    - main
  script:
    - docker build -t $IMG:$COMMIT_SHA .

deploy-staging:
  stage: deploy
  needs: [build]
  script:
    - kubectl set image deployment/$APP $IMG=repo/$APP:$COMMIT_SHA based-on:build

deploy-production:
  stage: deploy
  needs: [deploy-staging]
  script:
    - kubectl set image deployment/$APP $IMG=repo/$APP:$COMMIT_SHA based-on:build
```

### Pattern 2: GitOps Update After Successful Deploy

After deploying to staging, update the GitOps repo with the new image tag:

```yaml
update-gitops:
  stage: post-deploy
  needs: [deploy-staging]
  only:
    - develop
  script:
    - git clone $GITOPS_REPO /gitops
    - cd /gitops
    - yq e ".images[0].newTag = \"$CI_COMMIT_SHA\"" -i k8s/overlays/staging/kustomization.yaml
    - git add k8s/overlays/staging/kustomization.yaml
    - git commit -m "Update auth-service to $CI_COMMIT_SHA"
    - git push
```

This commits to the GitOps repo, causing Argo CD to sync the new state.

---

## Next Steps

- **[→ Argo CD](../gitops/)** — to understand how GitOps works in Kubernetes
- **[→ Ansible](../iac/)** — if you need server configuration before deployment
- **[→ Security](../security/)** — for secrets management and container hardening
