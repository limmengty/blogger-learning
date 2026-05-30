# 8. Jenkins Pipelines

## Overview

Jenkins is a self-contained, open-source automation server used for building, deploying, and automating CI/CD pipelines. While newer tools like GitLab CI/CD are popular, Jenkins remains widely deployed due to its flexibility, extensive plugin ecosystem, and ability to run on-premises.

**Why Jenkins:**
- Self-hosted — full control over infrastructure and data
- Extensive plugin ecosystem — 1800+ plugins for every integration
- Distributed builds — master-agent architecture scales horizontally
- Declarative pipeline syntax — code-as-code approach
- Shared libraries — reusable pipeline components across teams
- Wide adoption — large community and enterprise support

---

## Core Concepts

### Key Terms

| Term | Description |
|------|-------------|
| **Pipeline** | A workflow defined in code (Jenkinsfile) |
| **Stage** | A logical grouping of steps (build, test, deploy) |
| **Step** | A single atomic action (checkout, compile, etc.) |
| **Agent** | A machine that executes pipeline stages |
| **Node** | A machine with a Jenkins agent installed |
| **Workspace** | Directory on the agent where work happens |
| **Artifact** | Files produced by a build (JARs, binaries) |
| **Agent Label** | Tag to direct jobs to specific agents |

### Pipeline Types

| Type | Description |
|------|-------------|
| **Scripted** | Groovy-based DSL, legacy format |
| **Declarative** | Structured YAML-like syntax, recommended |
| **Freestyle** | GUI-based, for simple jobs |

---

## Declarative Pipeline

### Basic Jenkinsfile

```groovy
// Jenkinsfile
pipeline {
    agent any  // Run on any available agent

    environment {
        DOCKER_REGISTRY = 'registry.example.com'
        APP_NAME = 'auth-service'
    }

    options {
        timestamps()
        timeout(time: 1, unit: 'HOURS')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building...'
                sh './mvnw package -DskipTests'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing...'
                sh './mvnw test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
                }
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'
                sh '''
                    docker build -t $DOCKER_REGISTRY/$APP_NAME:$GIT_COMMIT .
                    docker push $DOCKER_REGISTRY/$APP_NAME:$GIT_COMMIT
                '''
            }
        }

        stage('Deploy to Staging') {
            when {
                branch 'develop'
            }
            steps {
                echo 'Deploying to staging...'
                sh 'kubectl set image deployment/$APP_NAME $APP_NAME=$DOCKER_REGISTRY/$APP_NAME:$GIT_COMMIT'
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                echo 'Deploying to production...'
                sh 'kubectl set image deployment/$APP_NAME $APP_NAME=$DOCKER_REGISTRY/$APP_NAME:$GIT_COMMIT'
            }
            post {
                failure {
                    emailext (
                        subject: "FAILED: ${env.JOB_NAME}",
                        body: "Check console output: ${env.BUILD_URL}",
                        to: 'team@example.com'
                    )
                }
            }
        }
    }

    post {
        always {
            cleanWs()  // Clean workspace
        }
    }
}
```

---

## Agent and Node Configuration

### Agent Labels

```groovy
pipeline {
    agent {
        label 'docker && linux'  // Must have docker and linux label
    }
    stages {
        stage('Build') {
            steps {
                sh 'docker build -t myapp .'
            }
        }
    }
}
```

### Docker Agent

```groovy
pipeline {
    agent {
        docker {
            image 'maven:3.9-eclipse-temurin-21'
            args '-v $HOME/.m2:/root/.m2'  // Mount Maven cache
        }
    }
    stages {
        stage('Build') {
            steps {
                sh 'mvn package'
            }
        }
    }
}
```

### Kubernetes Agent

```groovy
pipeline {
    agent {
        kubernetes {
            yaml '''
                apiVersion: v1
                kind: Pod
                spec:
                  containers:
                    - name: maven
                      image: maven:3.9-eclipse-temurin-21
                      command: ["cat"]
                      tty: true
                    - name: docker
                      image: docker:24-dind
                      securityContext:
                        privileged: true
                      command: ["cat"]
                      tty: true
            '''
        }
    }
    stages {
        stage('Build') {
            steps {
                container('maven') {
                    sh 'mvn package'
                }
            }
        }
        stage('Docker') {
            steps {
                container('docker') {
                    sh 'docker build -t myapp .'
                }
            }
        }
    }
}
```

---

## Shared Libraries

### Library Structure

```
@Library('shared-library')_

shared-library/
├── vars/
│   ├── buildApp.groovy
│   ├── deployToK8s.groovy
│   └── sendNotification.groovy
└── src/
    └── com/
        └── example/
            └── Util.groovy
```

### Shared Library: buildApp.groovy

```groovy
// vars/buildApp.groovy
def call(Map config) {
    def appName = config.appName ?: 'app'
    def version = config.version ?: env.GIT_COMMIT

    pipeline {
        stages {
            stage('Build') {
                steps {
                    sh "./mvnw package -DskipTests -Dapp.name=${appName}"
                }
            }
            stage('Test') {
                steps {
                    sh "./mvnw test"
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
    }
}
```

### Using Shared Library

```groovy
@Library('shared-library')_

pipeline {
    agent any

    stages {
        stage('Build and Test') {
            steps {
                buildApp(appName: 'auth-service', version: '1.2.3')
            }
        }
        stage('Deploy') {
            steps {
                deployToK8s(appName: 'auth-service', environment: 'staging')
            }
        }
    }
}
```

---

## Environment and Credentials

### Environment Block

```groovy
pipeline {
    environment {
        DOCKER_REGISTRY = 'registry.example.com'
        APP_NAME = 'auth-service'
        HOME = '/root'  // Fix HOME for Docker
    }
    stages {
        stage('Build') {
            steps {
                sh 'docker build -t $DOCKER_REGISTRY/$APP_NAME:$GIT_COMMIT .'
            }
        }
    }
}
```

### Using Credentials

```groovy
pipeline {
    environment {
        DOCKER_REGISTRY = credentials('docker-registry-credentials')
        AWS_ACCESS_KEY_ID = credentials('aws-access-key')
        AWS_SECRET_ACCESS_KEY = credentials('aws-secret-key')
    }
    stages {
        stage('Login to Registry') {
            steps {
                sh 'echo $DOCKER_REGISTRY | docker login -u user --password-stdin registry.example.com'
            }
        }
    }
}
```

---

## Conditional Execution

### Branch Conditions

```groovy
stage('Deploy Production') {
    when {
        branch 'main'
    }
    steps {
        sh './deploy.sh production'
    }
}
```

### Expression Conditions

```groovy
stage('Deploy on Tag') {
    when {
        expression { env.TAG_NAME =~ /^v[0-9]+/ }
    }
    steps {
        sh './deploy.sh production'
    }
}
```

### Building Tag Dependencies

```groovy
stage('Deploy on Release Tag') {
    when {
        buildingTag()
    }
    steps {
        echo "Deploying release tag ${env.TAG_NAME}"
        sh './deploy.sh production'
    }
}
```

---

## Complex Stages

### Stage with Retry

```groovy
stage('Deploy to Kubernetes') {
    steps {
        retry(3) {
            sh './deploy.sh production'
        }
    }
}
```

### Stage with Timeout

```groovy
stage('Health Check') {
            timeout(time: 5, unit: 'MINUTES') {
                waitUntil {
                    script {
                        def response = httpRequest 'http://api.example.com/health'
                        return response.status == 200
                    }
                }
            }
        }
```

### Parallel Stages

```groovy
stage('Test in Parallel') {
    parallel {
        stage('Unit Tests') {
            steps {
                sh './mvnw test'
            }
        }
        stage('Integration Tests') {
            steps {
                sh './mvnw verify -Pintegration'
            }
        }
        stage('Security Scan') {
            steps {
                sh './mvnw dependency:check'
            }
        }
    }
}
```

---

## Parameters

```groovy
pipeline {
    parameters {
        string(name: 'VERSION', defaultValue: '', description: 'Version to deploy')
        booleanParam(name: 'SKIP_TESTS', defaultValue: false, description: 'Skip tests')
        choice(name: 'ENVIRONMENT', choices: ['staging', 'production'], description: 'Target environment')
        password(name: 'VAULT_PASSWORD', defaultValue: '', description: 'Vault password')
    }
    stages {
        stage('Deploy') {
            steps {
                echo "Deploying ${params.VERSION} to ${params.ENVIRONMENT}"
                sh './deploy.sh ${params.ENVIRONMENT} ${params.VERSION}'
            }
        }
    }
}
```

---

## Post Actions

```groovy
pipeline {
    // ... stages ...
    post {
        always {
            echo "Pipeline finished: ${currentBuild.result}"
            cleanWs()
        }
        success {
            echo "Build succeeded!"
            emailext (
                subject: "SUCCESS: ${env.JOB_NAME}",
                body: "Build ${env.BUILD_NUMBER} succeeded",
                to: 'team@example.com'
            )
        }
        failure {
            echo "Build failed!"
            emailext (
                subject: "FAILED: ${env.JOB_NAME}",
                body: "Build ${env.BUILD_NUMBER} failed: ${env.BUILD_URL}",
                to: 'team@example.com'
            )
        }
        unstable {
            echo "Build unstable"
        }
        cleanup {
            echo "Cleaning up..."
        }
    }
}
```

---

## Jenkinsfile for Microservices

```groovy
@Library('shared-library')_

def services = ['auth-service', 'order-service', 'product-service']

pipeline {
    agent { label 'docker-node' }

    environment {
        DOCKER_REGISTRY = 'registry.example.com'
    }

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
    }

    stages {
        stage('Build All Services') {
            steps {
                script {
                    for (service in services) {
                        def svc = service
                        stage("Build ${svc}") {
                            sh """
                                cd services/${svc}
                                ./mvnw package -DskipTests
                                docker build -t $DOCKER_REGISTRY/${svc}:$GIT_COMMIT .
                                docker push $DOCKER_REGISTRY/${svc}:$GIT_COMMIT
                            """
                        }
                    }
                }
            }
        }

        stage('Deploy to Staging') {
            when { branch 'develop' }
            steps {
                script {
                    for (service in services) {
                        def svc = service
                        sh "kubectl set image deployment/${svc} ${svc}=$DOCKER_REGISTRY/${svc}:$GIT_COMMIT -n staging"
                    }
                }
            }
        }

        stage('Deploy to Production') {
            when { branch 'main' }
            steps {
                input message: 'Deploy to production?', ok: 'Deploy'
                script {
                    for (service in services) {
                        def svc = service
                        sh "kubectl set image deployment/${svc} ${svc}=$DOCKER_REGISTRY/${svc}:$GIT_COMMIT -n production"
                    }
                }
            }
        }
    }

    post {
        failure {
            emailext to: 'team@example.com',
                subject: "Pipeline Failed: ${env.JOB_NAME}",
                body: "Check ${env.BUILD_URL}"
        }
    }
}
```

---

## Best Practices

### 1. Use Declarative Syntax

Always prefer declarative over scripted — it's more readable and has better IDE support.

### 2. Checkout with Credentials

```groovy
stage('Checkout') {
    steps {
        checkout scm
    }
}
```

### 3. Use Credentials Properly

```groovy
environment {
    SECRET = credentials('secret-id')  // Automatically masked in logs
}
```

### 4. Clean Workspace

```groovy
options {
    skipDefaultCheckout()  // Disable automatic checkout
}
post {
    always {
        cleanWs()
    }
}
```

### 5. Use Timestamps

```groovy
options {
    timestamps()
}
```

### 6. Set Timeouts

```groovy
options {
    timeout(time: 1, unit: 'HOURS')
}
```

---

## Next Steps

- **[→ Argo CD](../gitops/)** — for GitOps continuous delivery on Kubernetes
- **[→ Security](../security/)** — for securing Jenkins and pipeline secrets
- **[→ Monitoring](../observability/)** — for observability of CI/CD pipelines