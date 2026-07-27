# 06 - Deploy Completo de Spring Boot en Kubernetes

## Visión general

Este documento cubre el despliegue completo de una aplicación Spring Boot en Kubernetes, desde los manifiestos YAML base hasta la gestión con Helm charts.

```mermaid
graph TB
    subgraph "Cluster Kubernetes"
        ING[Ingress<br/>api.midominio.com]

        subgraph "Namespace: production"
            SVC[Service: api-svc<br/>ClusterIP]
            DEP[Deployment: api<br/>3 réplicas]
            HPA[HPA: 2-10 réplicas]
            CM[ConfigMap: api-config]
            SEC[Secret: api-secrets]

            subgraph "Pods"
                P1[Pod 1: Spring Boot]
                P2[Pod 2: Spring Boot]
                P3[Pod 3: Spring Boot]
            end

            PGSVC[Service: postgres-svc]
            PGSTS[StatefulSet: postgres]
            PGPVC[(PVC: pg-data)]

            RDSVC[Service: redis-svc]
            RDDEP[Deployment: redis]
        end
    end

    ING --> SVC --> P1 & P2 & P3
    HPA --> DEP
    DEP --> P1 & P2 & P3
    P1 & P2 & P3 --> PGSVC --> PGSTS
    P1 & P2 & P3 --> RDSVC --> RDDEP
    PGSTS --- PGPVC
    CM -.-> P1
    SEC -.-> P1
```

## Estructura del proyecto

```
mi-app/
├── src/
├── pom.xml
├── Dockerfile
├── k8s/                           # Manifiestos K8s planos
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   ├── pdb.yaml
│   └── postgres/
│       ├── statefulset.yaml
│       ├── service.yaml
│       └── secret.yaml
└── helm/                          # Helm chart
    └── mi-app/
        ├── Chart.yaml
        ├── values.yaml
        ├── values-staging.yaml
        ├── values-production.yaml
        └── templates/
            ├── deployment.yaml
            ├── service.yaml
            ├── ingress.yaml
            ├── configmap.yaml
            ├── secret.yaml
            ├── hpa.yaml
            └── _helpers.tpl
```

## Deploy con manifiestos YAML

### 1. Namespace

```yaml
# k8s/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    environment: production
    team: backend
```

### 2. ConfigMap

```yaml
# k8s/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
  namespace: production
data:
  SPRING_PROFILES_ACTIVE: "kubernetes,production"
  SERVER_PORT: "8080"
  LOGGING_LEVEL_ROOT: "WARN"
  LOGGING_LEVEL_COM_EMPRESA: "INFO"

  application-kubernetes.yml: |
    spring:
      datasource:
        url: jdbc:postgresql://postgres-svc:5432/miapp
        hikari:
          maximum-pool-size: 20
          minimum-idle: 5
          connection-timeout: 20000
          idle-timeout: 300000
      data:
        redis:
          host: redis-svc
          port: 6379
          timeout: 5000
      jpa:
        hibernate:
          ddl-auto: validate
        show-sql: false
        open-in-view: false

    server:
      shutdown: graceful

    management:
      endpoints:
        web:
          exposure:
            include: health,info,metrics,prometheus
      endpoint:
        health:
          probes:
            enabled: true
          show-details: always
```

### 3. Secret

```yaml
# k8s/secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: api-secrets
  namespace: production
type: Opaque
stringData:
  SPRING_DATASOURCE_USERNAME: admin
  SPRING_DATASOURCE_PASSWORD: SuperSecret123!
  SPRING_DATA_REDIS_PASSWORD: RedisPass456!
  APP_JWT_SECRET: mi-clave-jwt-super-segura-256-bits
```

### 4. Deployment

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: production
  labels:
    app: api
    version: "1.0.0"
spec:
  replicas: 3
  revisionHistoryLimit: 5
  selector:
    matchLabels:
      app: api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: api
        version: "1.0.0"
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/actuator/prometheus"
    spec:
      terminationGracePeriodSeconds: 30
      serviceAccountName: api-sa

      # Distribuir Pods en diferentes nodos
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchExpressions:
                    - key: app
                      operator: In
                      values: ["api"]
                topologyKey: kubernetes.io/hostname

      # Init container: esperar a que PostgreSQL esté listo
      initContainers:
        - name: wait-for-postgres
          image: busybox:1.36
          command: ['sh', '-c',
            'until nc -z postgres-svc 5432; do echo "Esperando PostgreSQL..."; sleep 2; done']

      containers:
        - name: api
          image: registry.example.com/mi-app:1.0.0
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
              name: http
              protocol: TCP

          # Configuración desde ConfigMap
          envFrom:
            - configMapRef:
                name: api-config

          # Secretos como variables individuales
          env:
            - name: SPRING_DATASOURCE_USERNAME
              valueFrom:
                secretKeyRef:
                  name: api-secrets
                  key: SPRING_DATASOURCE_USERNAME
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: api-secrets
                  key: SPRING_DATASOURCE_PASSWORD
            - name: SPRING_DATA_REDIS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: api-secrets
                  key: SPRING_DATA_REDIS_PASSWORD
            - name: APP_JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: api-secrets
                  key: APP_JWT_SECRET
            - name: JAVA_TOOL_OPTIONS
              value: >-
                -XX:+UseContainerSupport
                -XX:MaxRAMPercentage=75.0
                -XX:InitialRAMPercentage=50.0
                -XX:+UseG1GC
                -XX:+UseStringDeduplication

          # Configuración montada como archivo
          volumeMounts:
            - name: config-volume
              mountPath: /config
              readOnly: true

          # Recursos
          resources:
            requests:
              memory: "384Mi"
              cpu: "250m"
            limits:
              memory: "768Mi"
              cpu: "1000m"

          # Probes
          startupProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 5
            failureThreshold: 30

          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10
            failureThreshold: 3
            timeoutSeconds: 5

          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 5
            failureThreshold: 3
            timeoutSeconds: 3

          # Graceful shutdown
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 5"]

      volumes:
        - name: config-volume
          configMap:
            name: api-config
            items:
              - key: application-kubernetes.yml
                path: application-kubernetes.yml

      imagePullSecrets:
        - name: registry-credentials
```

### 5. Service

```yaml
# k8s/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: api-svc
  namespace: production
  labels:
    app: api
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

### 6. Ingress

```yaml
# k8s/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/limit-rps: "100"
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
spec:
  tls:
    - hosts:
        - api.midominio.com
      secretName: api-tls-secret
  rules:
    - host: api.midominio.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api-svc
                port:
                  number: 80
```

### 7. HPA y PDB

```yaml
# k8s/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 3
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
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
---
# k8s/pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-pdb
  namespace: production
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: api
```

### Aplicar todos los manifiestos

```bash
# Crear namespace
kubectl apply -f k8s/namespace.yaml

# Aplicar todos los recursos
kubectl apply -f k8s/

# O en orden específico
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/postgres/
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/ingress.yaml
kubectl apply -f k8s/hpa.yaml
kubectl apply -f k8s/pdb.yaml

# Verificar
kubectl get all -n production
kubectl get ingress -n production
```

## Deploy con Helm

### ¿Qué es Helm?

Helm es el **gestor de paquetes** de Kubernetes. Un **chart** es un paquete que contiene todos los manifiestos necesarios para desplegar una aplicación, parametrizados con templates.

```mermaid
graph LR
    VAL[values.yaml<br/>Parámetros] --> HELM[Helm Engine]
    TPL[Templates<br/>*.yaml] --> HELM
    HELM --> MANIFESTS[Manifiestos K8s<br/>renderizados]
    MANIFESTS --> K8S[Kubernetes API]

    style HELM fill:#4CAF50,color:#fff
```

### Instalar Helm

```bash
# macOS
brew install helm

# Linux
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Windows (Chocolatey)
choco install kubernetes-helm

# Verificar
helm version
```

### Crear un Helm Chart

```bash
# Crear estructura del chart
helm create mi-app

# Estructura generada:
# mi-app/
# ├── Chart.yaml           # Metadatos del chart
# ├── values.yaml           # Valores por defecto
# ├── charts/               # Dependencias
# └── templates/
#     ├── deployment.yaml
#     ├── service.yaml
#     ├── ingress.yaml
#     ├── hpa.yaml
#     ├── serviceaccount.yaml
#     ├── _helpers.tpl      # Funciones helper
#     ├── NOTES.txt          # Notas post-instalación
#     └── tests/
```

### Chart.yaml

```yaml
# helm/mi-app/Chart.yaml
apiVersion: v2
name: mi-app
description: API REST con Spring Boot
type: application
version: 1.0.0          # Versión del chart
appVersion: "1.0.0"     # Versión de la aplicación

maintainers:
  - name: Equipo Backend
    email: backend@empresa.com

dependencies:
  - name: postgresql
    version: "15.x.x"
    repository: https://charts.bitnami.com/bitnami
    condition: postgresql.enabled
  - name: redis
    version: "19.x.x"
    repository: https://charts.bitnami.com/bitnami
    condition: redis.enabled
```

### values.yaml (valores por defecto)

```yaml
# helm/mi-app/values.yaml

# --- Imagen Docker ---
image:
  repository: registry.example.com/mi-app
  tag: "1.0.0"
  pullPolicy: IfNotPresent

imagePullSecrets:
  - name: registry-credentials

# --- Réplicas y escalado ---
replicaCount: 2

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80

# --- Recursos ---
resources:
  requests:
    memory: "384Mi"
    cpu: "250m"
  limits:
    memory: "768Mi"
    cpu: "1000m"

# --- Service ---
service:
  type: ClusterIP
  port: 80
  targetPort: 8080

# --- Ingress ---
ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
  hosts:
    - host: api.midominio.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: api-tls
      hosts:
        - api.midominio.com

# --- Spring Boot config ---
spring:
  profiles: "kubernetes"
  datasource:
    url: jdbc:postgresql://mi-app-postgresql:5432/miapp
    username: admin
  redis:
    host: mi-app-redis-master
    port: 6379

jvm:
  opts: >-
    -XX:+UseContainerSupport
    -XX:MaxRAMPercentage=75.0
    -XX:+UseG1GC

# --- Probes ---
probes:
  startup:
    path: /actuator/health
    initialDelaySeconds: 15
    periodSeconds: 5
    failureThreshold: 30
  liveness:
    path: /actuator/health/liveness
    periodSeconds: 10
    failureThreshold: 3
  readiness:
    path: /actuator/health/readiness
    periodSeconds: 5
    failureThreshold: 3

# --- Secretos ---
secrets:
  dbPassword: ""          # Se provee en --set o values override
  redisPassword: ""
  jwtSecret: ""

# --- PostgreSQL (subchart Bitnami) ---
postgresql:
  enabled: true
  auth:
    database: miapp
    username: admin
    existingSecret: mi-app-db-secret
  primary:
    persistence:
      size: 20Gi

# --- Redis (subchart Bitnami) ---
redis:
  enabled: true
  auth:
    existingSecret: mi-app-redis-secret
  master:
    persistence:
      size: 5Gi
```

### Template del Deployment

```yaml
# helm/mi-app/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "mi-app.fullname" . }}
  labels:
    {{- include "mi-app.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "mi-app.selectorLabels" . | nindent 6 }}
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        {{- include "mi-app.selectorLabels" . | nindent 8 }}
      annotations:
        # Forzar rollout cuando ConfigMap cambia
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
    spec:
      terminationGracePeriodSeconds: 30
      {{- with .Values.imagePullSecrets }}
      imagePullSecrets:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - containerPort: {{ .Values.service.targetPort }}
              name: http
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: {{ .Values.spring.profiles | quote }}
            - name: JAVA_TOOL_OPTIONS
              value: {{ .Values.jvm.opts | quote }}
            - name: SPRING_DATASOURCE_URL
              value: {{ .Values.spring.datasource.url | quote }}
            - name: SPRING_DATASOURCE_USERNAME
              value: {{ .Values.spring.datasource.username | quote }}
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: {{ include "mi-app.fullname" . }}-secrets
                  key: db-password
            - name: SPRING_DATA_REDIS_HOST
              value: {{ .Values.spring.redis.host | quote }}
            - name: SPRING_DATA_REDIS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: {{ include "mi-app.fullname" . }}-secrets
                  key: redis-password
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          startupProbe:
            httpGet:
              path: {{ .Values.probes.startup.path }}
              port: http
            initialDelaySeconds: {{ .Values.probes.startup.initialDelaySeconds }}
            periodSeconds: {{ .Values.probes.startup.periodSeconds }}
            failureThreshold: {{ .Values.probes.startup.failureThreshold }}
          livenessProbe:
            httpGet:
              path: {{ .Values.probes.liveness.path }}
              port: http
            periodSeconds: {{ .Values.probes.liveness.periodSeconds }}
            failureThreshold: {{ .Values.probes.liveness.failureThreshold }}
          readinessProbe:
            httpGet:
              path: {{ .Values.probes.readiness.path }}
              port: http
            periodSeconds: {{ .Values.probes.readiness.periodSeconds }}
            failureThreshold: {{ .Values.probes.readiness.failureThreshold }}
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 5"]
```

### values-production.yaml (override para producción)

```yaml
# helm/mi-app/values-production.yaml
replicaCount: 3

image:
  tag: "1.0.0"
  pullPolicy: Always

resources:
  requests:
    memory: "512Mi"
    cpu: "500m"
  limits:
    memory: "1Gi"
    cpu: "2000m"

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 15
  targetCPUUtilizationPercentage: 65

spring:
  profiles: "kubernetes,production"

jvm:
  opts: >-
    -XX:+UseContainerSupport
    -XX:MaxRAMPercentage=75.0
    -XX:+UseG1GC
    -XX:+UseStringDeduplication
    -XX:+OptimizeStringConcat

ingress:
  enabled: true
  hosts:
    - host: api.midominio.com
      paths:
        - path: /
          pathType: Prefix

postgresql:
  primary:
    persistence:
      size: 50Gi
```

### Comandos Helm

```bash
# Agregar repositorio de dependencias
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Descargar dependencias
helm dependency update ./helm/mi-app

# Previsualizar los manifiestos renderizados (dry-run)
helm template mi-app ./helm/mi-app \
  -f ./helm/mi-app/values-production.yaml \
  --set secrets.dbPassword=MySecretPass

# Instalar el chart
helm install mi-app ./helm/mi-app \
  -n production --create-namespace \
  -f ./helm/mi-app/values-production.yaml \
  --set secrets.dbPassword=MySecretPass \
  --set secrets.redisPassword=RedisPass \
  --set secrets.jwtSecret=JwtSecret123

# Actualizar (upgrade)
helm upgrade mi-app ./helm/mi-app \
  -n production \
  -f ./helm/mi-app/values-production.yaml \
  --set image.tag=1.1.0

# Ver releases instalados
helm list -n production

# Ver historial de releases
helm history mi-app -n production

# Rollback a una revisión anterior
helm rollback mi-app 1 -n production

# Desinstalar
helm uninstall mi-app -n production

# Ver valores actuales
helm get values mi-app -n production
```

## Pipeline CI/CD completo

```mermaid
graph TD
    A[Push a main] --> B[Build JAR<br/>mvn package]
    B --> C[Tests unitarios<br/>mvn test]
    C --> D[Build imagen Docker<br/>docker build]
    D --> E[Scan vulnerabilidades<br/>trivy / scout]
    E --> F{CVEs críticos?}
    F -->|Sí| G[Fallar pipeline]
    F -->|No| H[Push imagen<br/>docker push]
    H --> I[Deploy staging<br/>helm upgrade]
    I --> J[Tests E2E en staging]
    J --> K{Tests OK?}
    K -->|No| L[Notificar y detener]
    K -->|Sí| M[Aprobación manual]
    M --> N[Deploy producción<br/>helm upgrade]
    N --> O[Smoke tests]
    O --> P{OK?}
    P -->|No| Q[Rollback automático<br/>helm rollback]
    P -->|Sí| R[Deploy exitoso]

    style G fill:#f44336,color:#fff
    style R fill:#4CAF50,color:#fff
    style Q fill:#FF9800,color:#fff
```

## Comandos de operación día a día

```bash
# Ver estado general
kubectl get all -n production

# Ver logs de la app
kubectl logs -f -l app=api -n production --tail=100

# Conectar a un Pod para debugging
kubectl exec -it deployment/api -n production -- /bin/sh

# Port-forward para acceso local
kubectl port-forward svc/api-svc 8080:80 -n production

# Ver eventos (útil para debugging)
kubectl get events -n production --sort-by='.lastTimestamp'

# Forzar reinicio de Pods (sin downtime)
kubectl rollout restart deployment/api -n production

# Ver estado del rollout
kubectl rollout status deployment/api -n production

# Escalar manualmente (si HPA no está activo)
kubectl scale deployment/api --replicas=5 -n production

# Ver consumo de recursos
kubectl top pods -n production
kubectl top nodes
```

## FAQ

**¿Helm o manifiestos YAML planos?**
Para proyectos pequeños con un solo entorno, YAML plano es suficiente. Helm brilla cuando tienes múltiples entornos (dev, staging, production) con configuraciones diferentes.

**¿Cómo manejo las migraciones de base de datos?**
Usa un init container con Flyway/Liquibase, o un Job de Kubernetes que se ejecute antes del Deployment.

**¿Debo incluir PostgreSQL en el cluster?**
Para desarrollo sí. En producción, usa un servicio gestionado (RDS, Cloud SQL) y apunta con ExternalName Service o URL directa.

**¿Cómo hago rollback si algo sale mal?**
Con `helm rollback mi-app <revision>` o `kubectl rollout undo deployment/api`.

## Errores comunes en entrevistas

| Error | Corrección |
|-------|-----------|
| "Helm reemplaza kubectl" | Helm usa kubectl internamente; es una capa de abstracción |
| "Los Helm charts no se versionan" | `Chart.yaml` tiene `version` (chart) y `appVersion` (app) |
| "No necesito health checks en producción" | Son esenciales para rolling updates sin downtime |
| "Las migraciones de BD van en el Deployment" | Deben ir en init containers o Jobs separados |
| "Poner todo en un solo chart es lo mejor" | Separar BD, cache y app en charts independientes facilita la gestión |

## Ejercicios

1. **Básico:** Despliega una app Spring Boot en Minikube con manifiestos YAML (Deployment + Service + port-forward).
2. **Intermedio:** Crea un Helm chart con ConfigMap, Secret, Ingress y HPA. Despliega en dos entornos con diferentes values.
3. **Avanzado:** Implementa un pipeline CI/CD que construya la imagen, la pushee y haga deploy con Helm, con rollback automático si los smoke tests fallan.

## Checklist de producción

- [ ] Namespace dedicado para la aplicación
- [ ] ConfigMap para configuración no sensible
- [ ] Secrets cifrados (Sealed Secrets o Vault)
- [ ] Deployment con rolling update (maxUnavailable: 0)
- [ ] Resources definidos (requests y limits)
- [ ] Las tres probes configuradas (startup, liveness, readiness)
- [ ] HPA configurado con métricas de CPU y memoria
- [ ] PDB para garantizar disponibilidad durante mantenimiento
- [ ] Ingress con TLS (cert-manager + Let's Encrypt)
- [ ] Graceful shutdown (preStop + Spring Boot)
- [ ] Anti-affinity para distribuir Pods en nodos
- [ ] Init container para verificar dependencias
- [ ] Logging estructurado (JSON) hacia stdout
- [ ] Métricas expuestas para Prometheus
- [ ] Pipeline CI/CD con rollback automático
- [ ] Helm chart parametrizado para múltiples entornos

---

> **Fin del módulo 18 - Kubernetes**
