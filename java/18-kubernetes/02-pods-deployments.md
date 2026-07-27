# 02 - Pods y Deployments en Kubernetes

## Tabla de Contenidos

- [Introducción](#introducción)
- [Pods](#pods)
- [Definición YAML de un Pod](#definición-yaml-de-un-pod)
- [ReplicaSet](#replicaset)
- [Deployments](#deployments)
- [Scaling: Escalado de Pods](#scaling-escalado-de-pods)
- [Rolling Updates y Rollbacks](#rolling-updates-y-rollbacks)
- [Estrategias de Despliegue](#estrategias-de-despliegue)
- [Labels y Selectors](#labels-y-selectors)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

Los Pods y Deployments son los objetos fundamentales de Kubernetes. Un Pod es la unidad mínima de ejecución y un Deployment gestiona el ciclo de vida de los Pods de forma declarativa.

```mermaid
graph TB
    DEPLOY["Deployment<br/>Gestión declarativa"]
    RS["ReplicaSet<br/>Mantiene 3 réplicas"]
    POD1["Pod 1<br/>Container: Spring Boot"]
    POD2["Pod 2<br/>Container: Spring Boot"]
    POD3["Pod 3<br/>Container: Spring Boot"]

    DEPLOY --> RS
    RS --> POD1
    RS --> POD2
    RS --> POD3

    style DEPLOY fill:#3498db,color:#fff
    style RS fill:#f39c12,color:#fff
    style POD1 fill:#27ae60,color:#fff
    style POD2 fill:#27ae60,color:#fff
    style POD3 fill:#27ae60,color:#fff
```

---

## Pods

Un Pod es la unidad más pequeña y simple en Kubernetes. Representa un grupo de uno o más contenedores que comparten almacenamiento, red y especificación de ejecución.

### Características del Pod

| Característica | Descripción |
|---------------|-------------|
| **Efímero** | Los Pods son temporales; se crean y destruyen según la necesidad |
| **IP única** | Cada Pod recibe una IP interna del clúster |
| **Red compartida** | Los contenedores dentro del Pod comparten la misma IP y puertos |
| **Almacenamiento compartido** | Los contenedores pueden montar los mismos volúmenes |
| **Co-scheduled** | Todos los contenedores del Pod corren en el mismo nodo |

### Pod con un Solo Contenedor (Lo más común)

```yaml
# pod-simple.yaml
apiVersion: v1
kind: Pod
metadata:
  name: mi-app
  labels:
    app: mi-app
    version: "1.0"
spec:
  containers:
    - name: mi-app
      image: mi-registro/mi-app:1.0
      ports:
        - containerPort: 8080
          name: http
      resources:
        requests:
          memory: "256Mi"
          cpu: "250m"
        limits:
          memory: "512Mi"
          cpu: "500m"
```

### Pod con Múltiples Contenedores (Sidecar Pattern)

```yaml
# pod-sidecar.yaml
# Patrón Sidecar: un contenedor auxiliar junto al principal
apiVersion: v1
kind: Pod
metadata:
  name: app-con-sidecar
  labels:
    app: mi-app
spec:
  containers:
    # Contenedor principal: Spring Boot
    - name: app
      image: mi-registro/mi-app:1.0
      ports:
        - containerPort: 8080
      volumeMounts:
        - name: logs
          mountPath: /app/logs

    # Sidecar: recolector de logs (Fluentd)
    - name: log-collector
      image: fluentd:latest
      volumeMounts:
        - name: logs
          mountPath: /var/log/app

  # Volumen compartido entre contenedores
  volumes:
    - name: logs
      emptyDir: {}
```

---

## Definición YAML de un Pod

### Estructura General

```yaml
apiVersion: v1                    # Versión del API de Kubernetes
kind: Pod                         # Tipo de recurso
metadata:                         # Metadata del recurso
  name: mi-app-pod                # Nombre único del Pod
  namespace: default              # Namespace (default si se omite)
  labels:                         # Etiquetas para selección y organización
    app: mi-app
    environment: production
    team: backend
  annotations:                    # Anotaciones (metadata adicional)
    description: "API REST de usuarios"
spec:                             # Especificación del Pod
  restartPolicy: Always           # Always | OnFailure | Never
  containers:                     # Lista de contenedores
    - name: mi-app                # Nombre del contenedor
      image: mi-registro/mi-app:1.0  # Imagen Docker
      imagePullPolicy: IfNotPresent   # Always | IfNotPresent | Never
      ports:
        - containerPort: 8080     # Puerto del contenedor
          name: http              # Nombre del puerto
          protocol: TCP           # TCP | UDP
      env:                        # Variables de entorno
        - name: SPRING_PROFILES_ACTIVE
          value: "kubernetes"
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
      resources:                  # Recursos del contenedor
        requests:                 # Mínimo garantizado
          memory: "256Mi"
          cpu: "250m"             # 250 milicores = 0.25 CPU
        limits:                   # Máximo permitido
          memory: "512Mi"
          cpu: "500m"
      livenessProbe:              # Verificación de que está vivo
        httpGet:
          path: /actuator/health/liveness
          port: 8080
        initialDelaySeconds: 60
        periodSeconds: 10
      readinessProbe:             # Verificación de que está listo
        httpGet:
          path: /actuator/health/readiness
          port: 8080
        initialDelaySeconds: 30
        periodSeconds: 5
      volumeMounts:               # Montaje de volúmenes
        - name: config
          mountPath: /app/config
          readOnly: true
  volumes:                        # Definición de volúmenes
    - name: config
      configMap:
        name: app-config
  imagePullSecrets:               # Credenciales para registries privados
    - name: registry-secret
```

### Unidades de Recursos

| Unidad | Tipo | Equivalencia |
|--------|------|-------------|
| `100m` | CPU | 0.1 CPU (100 milicores) |
| `500m` | CPU | 0.5 CPU |
| `1` | CPU | 1 CPU completa |
| `128Mi` | Memoria | 128 Mebibytes |
| `1Gi` | Memoria | 1 Gibibyte |
| `256M` | Memoria | 256 Megabytes (decimal) |

---

## ReplicaSet

Un ReplicaSet asegura que un número específico de réplicas de un Pod estén corriendo en todo momento. Normalmente no se crea directamente; el Deployment lo gestiona.

```yaml
# replicaset.yaml (raramente se crea manualmente)
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: mi-app-rs
  labels:
    app: mi-app
spec:
  replicas: 3                    # Número deseado de réplicas
  selector:
    matchLabels:
      app: mi-app                # Seleccionar Pods con esta etiqueta
  template:                      # Plantilla del Pod
    metadata:
      labels:
        app: mi-app
    spec:
      containers:
        - name: mi-app
          image: mi-registro/mi-app:1.0
          ports:
            - containerPort: 8080
```

```mermaid
graph TB
    RS["ReplicaSet<br/>replicas: 3<br/>selector: app=mi-app"]

    POD1["Pod 1<br/>labels: app=mi-app<br/>Status: Running"]
    POD2["Pod 2<br/>labels: app=mi-app<br/>Status: Running"]
    POD3["Pod 3<br/>labels: app=mi-app<br/>Status: Running"]

    RS --> POD1
    RS --> POD2
    RS --> POD3

    DEAD["Pod 3 muere"] -.->|"K8s detecta solo 2 Pods"| RS
    RS -.->|"Crea Pod nuevo"| POD4["Pod 4<br/>labels: app=mi-app<br/>Status: Running"]

    style RS fill:#f39c12,color:#fff
    style POD1 fill:#27ae60,color:#fff
    style POD2 fill:#27ae60,color:#fff
    style POD3 fill:#e74c3c,color:#fff
    style POD4 fill:#27ae60,color:#fff
```

---

## Deployments

Un Deployment es la forma recomendada de desplegar aplicaciones en Kubernetes. Gestiona ReplicaSets y proporciona rolling updates, rollbacks y escalado.

```yaml
# deployment.yaml - Deployment completo para Spring Boot
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mi-app
  namespace: default
  labels:
    app: mi-app
    version: "1.0"
spec:
  replicas: 3                         # Número de réplicas
  selector:
    matchLabels:
      app: mi-app                     # Debe coincidir con template.metadata.labels
  strategy:
    type: RollingUpdate               # RollingUpdate | Recreate
    rollingUpdate:
      maxSurge: 1                     # Máximo de Pods extra durante update
      maxUnavailable: 0               # Máximo de Pods no disponibles
  template:
    metadata:
      labels:
        app: mi-app
        version: "1.0"
    spec:
      terminationGracePeriodSeconds: 30  # Tiempo para shutdown graceful
      containers:
        - name: mi-app
          image: mi-registro/mi-app:1.0
          ports:
            - containerPort: 8080
              name: http
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "kubernetes"
            - name: JAVA_OPTS
              value: "-XX:MaxRAMPercentage=75.0 -XX:+UseContainerSupport"
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 60
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 5
            failureThreshold: 3
          startupProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
            failureThreshold: 30      # 30 * 5 = 150s máximo para arrancar
```

### Comandos de Deployment

```bash
# Crear deployment
kubectl apply -f deployment.yaml

# Ver deployments
kubectl get deployments
kubectl get deploy              # Forma corta

# Detalle del deployment
kubectl describe deployment mi-app

# Ver rollout status
kubectl rollout status deployment/mi-app

# Ver historial de rollouts
kubectl rollout history deployment/mi-app

# Rollback al revision anterior
kubectl rollout undo deployment/mi-app

# Rollback a una revisión específica
kubectl rollout undo deployment/mi-app --to-revision=2
```

---

## Scaling: Escalado de Pods

```bash
# ============================================
# Escalado Manual
# ============================================
# Escalar a 5 réplicas
kubectl scale deployment mi-app --replicas=5

# Escalar a 1 réplica (scale down)
kubectl scale deployment mi-app --replicas=1

# Escalar a 0 réplicas (detener todos los pods)
kubectl scale deployment mi-app --replicas=0

# Ver las réplicas
kubectl get deployment mi-app
# NAME     READY   UP-TO-DATE   AVAILABLE   AGE
# mi-app   5/5     5            5           10m
```

```mermaid
graph LR
    subgraph "Antes: replicas=2"
        P1["Pod 1"]
        P2["Pod 2"]
    end

    subgraph "Después: replicas=5"
        PA["Pod 1"]
        PB["Pod 2"]
        PC["Pod 3 (nuevo)"]
        PD["Pod 4 (nuevo)"]
        PE["Pod 5 (nuevo)"]
    end

    P1 --> PA
    P2 --> PB

    style PC fill:#27ae60,color:#fff
    style PD fill:#27ae60,color:#fff
    style PE fill:#27ae60,color:#fff
```

---

## Rolling Updates y Rollbacks

### Rolling Update (Zero-Downtime)

```mermaid
sequenceDiagram
    participant K8s as Kubernetes
    participant Old as Pods v1
    participant New as Pods v2

    Note over K8s: Deployment actualizado a v2
    K8s->>New: Crear Pod v2 (1/3)
    Note over New: Pod v2 se inicia y pasa readiness
    K8s->>Old: Terminar Pod v1 (1/3)
    K8s->>New: Crear Pod v2 (2/3)
    Note over New: Pod v2 se inicia
    K8s->>Old: Terminar Pod v1 (2/3)
    K8s->>New: Crear Pod v2 (3/3)
    Note over New: Pod v2 se inicia
    K8s->>Old: Terminar Pod v1 (3/3)
    Note over K8s: Update completado: 3 Pods v2
```

```bash
# Actualizar la imagen del deployment
kubectl set image deployment/mi-app mi-app=mi-registro/mi-app:2.0

# Ver el progreso del rolling update
kubectl rollout status deployment/mi-app

# Si algo falla, hacer rollback
kubectl rollout undo deployment/mi-app

# Pausar un rollout
kubectl rollout pause deployment/mi-app

# Reanudar un rollout pausado
kubectl rollout resume deployment/mi-app
```

---

## Estrategias de Despliegue

| Estrategia | Descripción | Downtime | Uso |
|-----------|-------------|----------|-----|
| **RollingUpdate** | Reemplaza pods gradualmente | No | Producción (default) |
| **Recreate** | Elimina todos los pods y crea nuevos | Sí | BD stateful, cambios incompatibles |
| **Blue/Green** | Dos entornos completos | No | Zero-risk, rollback instantáneo |
| **Canary** | Enviar tráfico parcial a la nueva versión | No | Testing en producción |

```yaml
# Estrategia RollingUpdate (recomendada)
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # Crear 1 pod extra durante el update
      maxUnavailable: 0    # Nunca tener menos pods del mínimo
```

```yaml
# Estrategia Recreate (para BD o cambios incompatibles)
spec:
  strategy:
    type: Recreate
    # Elimina todos los pods primero, luego crea los nuevos
```

---

## Labels y Selectors

Los Labels son pares key-value que se asignan a objetos. Los Selectors filtran objetos basándose en sus labels.

```yaml
# Labels en un Deployment
metadata:
  labels:
    app: mi-app            # Nombre de la aplicación
    version: "2.0"         # Versión
    environment: production # Entorno
    team: backend          # Equipo responsable
    tier: api              # Capa de la arquitectura
```

```bash
# Filtrar por labels
kubectl get pods -l app=mi-app                    # Pods con label app=mi-app
kubectl get pods -l 'environment=production'      # Pods de producción
kubectl get pods -l 'app=mi-app,version=2.0'      # Múltiples labels
kubectl get pods -l 'environment in (dev,staging)' # Operador IN
kubectl get pods -l 'app!=mi-app'                 # No es mi-app

# Agregar label a un pod
kubectl label pod mi-app-abc123 debug=true

# Eliminar label
kubectl label pod mi-app-abc123 debug-
```

---

## Ejercicios

### Ejercicio 1: Pod Básico
Crea un Pod con la imagen `eclipse-temurin:17-jre-alpine` que ejecute un comando de Java. Verifica que se crea correctamente, revisa los logs y elimínalo.

### Ejercicio 2: Deployment
Crea un Deployment con 3 réplicas de Nginx. Verifica que los 3 pods están corriendo. Elimina un pod manualmente y observa cómo Kubernetes lo recrea automáticamente.

### Ejercicio 3: Rolling Update
Actualiza el Deployment de Nginx de la versión `1.24` a `1.25`. Observa el rolling update en tiempo real con `kubectl rollout status`. Luego haz rollback a la versión anterior.

### Ejercicio 4: Escalado
Escala el Deployment a 5 réplicas, luego a 1, y finalmente a 0. Observa cómo Kubernetes crea y destruye pods.

### Ejercicio 5: Spring Boot
Crea un Deployment completo para una aplicación Spring Boot con: imagen, puertos, variables de entorno, recursos (requests/limits), y probes de salud.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Cuál es la diferencia entre un Pod y un Deployment?**
R: Un Pod es la unidad mínima de ejecución (uno o más contenedores). Un Deployment gestiona Pods de forma declarativa: mantiene el número de réplicas, realiza rolling updates, y permite rollbacks. Nunca crees Pods directamente en producción; usa Deployments.

**P: ¿Por qué el Deployment crea un ReplicaSet en lugar de Pods directamente?**
R: El ReplicaSet mantiene el número deseado de réplicas. Cuando haces un rolling update, el Deployment crea un nuevo ReplicaSet (con la nueva versión) y reduce gradualmente el antiguo. Esto permite rollbacks simplemente escalando el ReplicaSet anterior.

**P: ¿Qué pasa si un Pod muere?**
R: Si el Pod fue creado por un Deployment/ReplicaSet, Kubernetes lo detecta y crea uno nuevo automáticamente para mantener el número de réplicas deseado. Si fue creado manualmente (`kubectl run`), no se recrea.

**P: ¿Qué son requests y limits de recursos?**
R: `requests` es la cantidad de recursos que Kubernetes garantiza al Pod (usado para scheduling). `limits` es la cantidad máxima que puede usar. Si un Pod excede el límite de memoria, es killed (OOMKilled). Si excede CPU, es throttled.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Crear Pods directamente en producción | Siempre usar Deployments para gestionar Pods |
| No configurar resources (requests/limits) | Sin limits, un Pod puede consumir todos los recursos del nodo |
| No entender rolling updates | Es el mecanismo de zero-downtime deployment en K8s |
| No saber qué es un ReplicaSet | Es el componente que mantiene N réplicas, gestionado por Deployment |
| Confundir `maxSurge` y `maxUnavailable` | maxSurge = pods extra; maxUnavailable = pods que pueden faltar |
| No configurar probes de salud | Sin probes, K8s no sabe si la app está lista o muerta |

### Checklist de Pods y Deployments

- [ ] Uso Deployments (nunca Pods directos) en producción
- [ ] Configuro `replicas` según la carga esperada
- [ ] Defino `resources.requests` y `resources.limits`
- [ ] Configuro `livenessProbe` y `readinessProbe`
- [ ] Uso `RollingUpdate` como estrategia de despliegue
- [ ] Los labels son descriptivos y consistentes
- [ ] Sé hacer rolling updates y rollbacks
- [ ] `terminationGracePeriodSeconds` permite shutdown graceful
- [ ] Entiendo `maxSurge` y `maxUnavailable`

---

> **Siguiente:** [03 - Services y Networking](./03-services-networking.md) - Aprende a exponer y conectar Pods.
