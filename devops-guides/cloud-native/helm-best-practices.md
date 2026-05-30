# Helm Best Practices

## What It Does

Structuring Helm charts for production use — reusable, maintainable, and secure Kubernetes deployments.

## Why It Matters

Poorly structured Helm charts create chaos:

```
Without best practices:
templates/ → all templates crammed together
             values.yaml → 500 lines, everything in default
             no validation
             secrets mixed with config
             deploying means: helm install --set X=Y --set A=B...


Result: Unreliable deployments, insecure, hard to maintain
```

With best practices:
```
Good chart structure:
Chart.yaml          # Metadata, dependencies
values.yaml         # Defaults, commented, organized sections
values.schema.json  # Validation
templates/          # Modular, named clearly
  _helpers.tpl       # Reusable template functions
 /_.tpl             # Common resources
secrets/             # Separate, not in templates/
tests/              # Integration tests
```

## Chart Structure

```
myapp/
├── Chart.yaml
├── values.yaml
├── values.schema.json    # JSON schema validation
├── .helmignore
├── templates/
│   ├── NOTES.txt
│   ├── _helpers.tpl
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   ├── serviceaccount.yaml
│   └── tests/
│       └── test-connection.yaml
└── charts/              # Dependency charts
```

## values.yaml Organization

```yaml
# values.yaml - Well-structured with comments
# Application configuration
 replicaCount: 3

image:
  repository: myorg/myapp
  pullPolicy: IfNotPresent
  # Overrides for different environments
  tag: ""

# Common labels applied to all resources
commonLabels:
  app.kubernetes.io/name: myapp
  app.kubernetes.io/version: "{{ .Chart.AppVersion }}"
  app.kubernetes.io/managed-by: Helm

# Image pull secrets for private registries
imagePullSecrets: []

serviceAccount:
  create: true
  name: ""
  annotations: {}

service:
  type: ClusterIP
  port: 8080
  metricsPort: 9090

# Ingress configuration
ingress:
  enabled: true
  className: nginx
  host: myapp.example.com
  path: /
  pathType: Prefix
  tls:
    enabled: true
    secretName: myapp-tls
  annotations: {}

# Resource limits
resources:
  limits:
    cpu: 1000m
    memory: 1Gi
  requests:
    cpu: 100m
    memory: 256Mi

# Autoscaling
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80

# Environment-specific overrides
env: &env
  - name: LOG_LEVEL
    value: info
  - name: DATABASE_HOST
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: host

# Secrets (loaded from external secret)
secrets:
  enabled: true
  name: myapp-secret
  keys:
    - DATABASE_PASSWORD
    - API_KEY

# Node affinity/selector/tolerations
nodeSelector: {}
tolerations: []
affinity: {}
```

## Template Helpers

```yaml
# templates/_helpers.tpl
{{/* Expand the name of the chart */}}
{{- define "myapp.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/* Common labels */}}
{{- define "myapp.labels" -}}
app.kubernetes.io/name: {{ include "myapp.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{/* Selector labels */}}
{{- define "myapp.selectorLabels" -}}
app.kubernetes.io/name: {{ include "myapp.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{/* Image pull policy */}}
{{- define "myapp.imagePullPolicy" -}}
{{- default .Values.image.pullPolicy "IfNotPresent" }}
{{- end }}

{{/* Service account name */}}
{{- define "myapp.serviceAccountName" -}}
{{- default (include "myapp.name" .) .Values.serviceAccount.name }}
{{- end }}
```

## Using Helpers in Templates

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "myapp.name" . }}
  labels: {{ include "myapp.labels" . | toYaml | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels: {{ include "myapp.selectorLabels" . | toYaml | nindent 6 }}
  template:
    metadata:
      labels: {{ include "myapp.selectorLabels" . | toYaml | nindent 8 }}
    spec:
      serviceAccountName: {{ include "myapp.serviceAccountName" . }}
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ include "myapp.imagePullPolicy" . }}
          ports:
            - name: http
              containerPort: {{ .Values.service.port }}
              protocol: TCP
```

## Environment-Specific Values

```yaml
# values.staging.yaml
replicaCount: 2
image:
  tag: "staging-latest"

resources:
  limits:
    cpu: 500m
    memory: 512Mi

autoscaling:
  enabled: false

ingress:
  enabled: false

env:
  - name: LOG_LEVEL
    value: debug
  - name: DATABASE_HOST
    valueFrom:
      configMapKeyRef:
        name: staging-config
        key: database-host
```

```bash
helm install myapp ./myapp -f values.staging.yaml
helm upgrade myapp ./myapp -f values.staging.yaml --install
```

## Secret Management

```yaml
# templates/secrets.yaml - NEVER commit real secrets
apiVersion: v1
kind: Secret
metadata:
  name: {{ include "myapp.name" . }}
  labels: {{ include "myapp.labels" . | toYaml | nindent 4 }}
type: Opaque
stringData:
  {{- range $key := .Values.secrets.keys }}
  {{ $key }}: {{ $.Values.secrets.$key }}
  {{- end }}

# Better: Use external secrets
# templates/external-secret.yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: {{ include "myapp.name" . }}
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: {{ include "myapp.name" . }}
    creationPolicy: Owner
  data:
    - secretKey: DATABASE_PASSWORD
      remoteRef:
        key: production/myapp
        property: password
```

## Schema Validation

```json
// values.schema.json
{
  "$schema": "https://json-schema.org/draft/07/schema#",
  "type": "object",
  "properties": {
    "replicaCount": {
      "type": "integer",
      "minimum": 1,
      "maximum": 100
    },
    "service": {
      "type": "object",
      "properties": {
        "port": {
          "type": "integer",
          "minimum": 1,
          "maximum": 65535
        }
      }
    },
    "resources": {
      "type": "object",
      "properties": {
        "limits": {
          "type": "object",
          "properties": {
            "cpu": { "type": "string", "pattern": "^\\d+m?$" },
            "memory": { "type": "string", "pattern": "^\\d+(Gi|Mi|Ki)$" }
          }
        }
      }
    }
  }
}
```

## Testing Charts

```yaml
# templates/tests/test-connection.yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "myapp.name" . }}-test-connection"
  labels: {{ include "myapp.labels" . | toYaml | nindent 4 }}
  annotations:
    "helm.sh/hook": test
spec:
  containers:
    - name: wget
      image: busybox:latest
      command:
        - sh
        - -c
        - |
          wget -qO- http://{{ include "myapp.name" . }}:{{ .Values.service.port }}/actuator/health | grep UP || exit 1
  restartPolicy: Never
```

```bash
helm test myapp
```

## Key Insight

> **Helm charts are code — treat them with the same rigor.** Use schema validation, test templates, keep values organized by concern, and never commit secrets. A well-structured chart can be understood by any team member and deployed with confidence.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| No values schema | Invalid configs deployed | Add values.schema.json |
| Secrets in values.yaml | Secrets in git | Use external-secrets or vault |
| Monolithic values | Unmaintainable | Break into environment-specific files |
| No tests | Broken templates fail in prod | Add helm tests |
| Deeply nested template logic | Unreadable | Extract to helpers, simplify |
| Copy-pasted charts | Duplicated code | Use library charts |
