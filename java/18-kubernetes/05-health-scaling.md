# 05 - Health Checks y Escalado

## Probes: Verificación de salud

Kubernetes usa **probes** para determinar si un contenedor está vivo, listo para recibir tráfico y si ha terminado de arrancar.

```mermaid
graph LR
    subgraph "Ciclo de vida del Pod"
        START[Pod inicia] --> SP[startupProbe<br/>¿Terminó de arrancar?]
        SP -->|Pasa| LP[livenessProbe<br/>¿Está vivo?]
        SP -->|Pasa| RP[readinessProbe<br/>¿Puede recibir tráfico?]
        LP -->|Falla| RESTART[Reiniciar contenedor]
        RP -->|Falla| REMOVE[Quitar de Service endpoints]
    end

    style SP fill:#2196F3,color:#fff
    style LP fill:#f44336,color:#fff
    style RP fill:#FF9800,color:#fff
```

### Los tres tipos de probes

| Probe | Propósito | Al fallar | Cuándo usar |
|-------|----------|-----------|-------------|
| **startupProbe** | ¿Terminó de arrancar? | Reinicia el contenedor | Apps con arranque lento (JVM + Spring Boot) |
| **livenessProbe** | ¿Está vivo? | Reinicia el contenedor | Detectar deadlocks, estados irrecuperables |
| **readinessProbe** | ¿Puede recibir tráfico? | Quita del Service (sin tráfico) | Calentamiento, mantenimiento, sobrecarga |

### Métodos de verificación

| Método | Descripción | Ejemplo |
|--------|-------------|---------|
| `httpGet` | Petición HTTP al contenedor | `GET /actuator/health` |
| `tcpSocket` | Conexión TCP al puerto | Puerto 8080 abierto |
| `exec` | Ejecutar comando en el contenedor | `cat /tmp/healthy` |
| `grpc` | Health check gRPC | Puerto gRPC |

### Configuración para Spring Boot

```yaml
# deployment-con-probes.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mi-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mi-app
  template:
    metadata:
      labels:
        app: mi-app
    spec:
      containers:
        - name: mi-app
          image: mi-app:1.0
          ports:
            - containerPort: 8080

          # ============================================================
          # STARTUP PROBE
          # Protege el arranque lento de la JVM + Spring Boot
          # Mientras no pase, liveness y readiness NO se ejecutan
          # ============================================================
          startupProbe:
            httpGet:
              path: /actuator/health       # Endpoint de Spring Actuator
              port: 8080
            initialDelaySeconds: 10        # Esperar 10s antes del primer check
            periodSeconds: 5               # Verificar cada 5 segundos
            failureThreshold: 30           # 30 intentos * 5s = 150s máximo de arranque
            # Si en 150s no arranca, se reinicia el contenedor

          # ============================================================
          # LIVENESS PROBE
          # Detecta si la app está en un estado irrecuperable
          # Si falla: Kubernetes REINICIA el contenedor
          # ============================================================
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10              # Verificar cada 10 segundos
            failureThreshold: 3            # 3 fallos consecutivos = restart
            timeoutSeconds: 5              # Timeout por intento

          # ============================================================
          # READINESS PROBE
          # Determina si puede recibir tráfico
          # Si falla: se QUITA del Service (no recibe tráfico)
          # NO reinicia el contenedor
          # ============================================================
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 5
            failureThreshold: 3
            timeoutSeconds: 3

          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "1000m"
```

### Configurar Spring Boot Actuator para probes

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: always
      probes:
        enabled: true      # Habilita /actuator/health/liveness y /readiness
  health:
    # Indicadores de liveness (¿está vivo?)
    livenessState:
      enabled: true
    # Indicadores de readiness (¿puede recibir tráfico?)
    readinessState:
      enabled: true
    # Verificar conexión a BD en readiness
    db:
      enabled: true
    # Verificar Redis en readiness
    redis:
      enabled: true
```

### Respuestas de los endpoints

```json
// GET /actuator/health/liveness → 200 OK
{
  "status": "UP"
}

// GET /actuator/health/readiness → 200 OK
{
  "status": "UP",
  "components": {
    "db": { "status": "UP" },
    "redis": { "status": "UP" }
  }
}

// GET /actuator/health/readiness → 503 Service Unavailable
{
  "status": "DOWN",
  "components": {
    "db": { "status": "DOWN", "details": { "error": "Connection refused" } },
    "redis": { "status": "UP" }
  }
}
```

### Parámetros de probes

| Parámetro | Descripción | Default | Recomendación para Spring Boot |
|-----------|-------------|---------|-------------------------------|
| `initialDelaySeconds` | Espera antes del primer check | 0 | 10-30s (startup probe) |
| `periodSeconds` | Intervalo entre checks | 10 | 5-10s |
| `timeoutSeconds` | Timeout por intento | 1 | 3-5s |
| `failureThreshold` | Fallos para considerar down | 3 | 3 (liveness), 3 (readiness) |
| `successThreshold` | Éxitos para considerar up | 1 | 1 |

## Diagrama de decisión de probes

```mermaid
flowchart TD
    A[Pod inicia] --> B{startupProbe pasa?}
    B -->|No, dentro del threshold| B
    B -->|No, excede threshold| C[Reiniciar contenedor]
    B -->|Sí| D[Activar liveness y readiness]

    D --> E{livenessProbe}
    E -->|OK| F{readinessProbe}
    E -->|Falla x3| G[Reiniciar contenedor]

    F -->|OK| H[Pod recibe tráfico]
    F -->|Falla| I[Quitar de endpoints<br/>No recibe tráfico]
    I --> J{readinessProbe}
    J -->|OK| H
    J -->|Falla| I

    style C fill:#f44336,color:#fff
    style G fill:#f44336,color:#fff
    style H fill:#4CAF50,color:#fff
    style I fill:#FF9800,color:#fff
```

## Horizontal Pod Autoscaler (HPA)

El **HPA** ajusta automáticamente el número de réplicas de un Deployment basándose en métricas como CPU, memoria o métricas custom.

```mermaid
graph TB
    MS[Metrics Server] -->|Recopila métricas| HPA[HPA Controller]
    HPA -->|Escalar| DEP[Deployment]
    DEP --> P1[Pod 1]
    DEP --> P2[Pod 2]
    DEP --> P3[Pod 3 - nuevo]

    subgraph "Métricas"
        CPU[CPU: 80%]
        MEM[Memoria: 70%]
        CUSTOM[RPS: 1000]
    end

    CPU --> MS
    MEM --> MS
    CUSTOM --> MS
```

### Prerrequisito: Metrics Server

```bash
# Instalar Metrics Server (necesario para HPA)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Minikube
minikube addons enable metrics-server

# Verificar
kubectl top nodes
kubectl top pods
```

### HPA basado en CPU

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: mi-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: mi-app                    # Deployment a escalar

  minReplicas: 2                    # Mínimo de réplicas
  maxReplicas: 10                   # Máximo de réplicas

  metrics:
    # Escalar por uso de CPU
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70    # Objetivo: 70% de CPU promedio

    # Escalar por uso de memoria
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80    # Objetivo: 80% de memoria promedio

  # Comportamiento de escalado
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60     # Esperar 60s antes de escalar hacia arriba
      policies:
        - type: Pods
          value: 2                       # Agregar máximo 2 pods por vez
          periodSeconds: 60
        - type: Percent
          value: 50                      # O máximo 50% más pods
          periodSeconds: 60
      selectPolicy: Max                  # Usar la política más agresiva

    scaleDown:
      stabilizationWindowSeconds: 300    # Esperar 5 min antes de reducir
      policies:
        - type: Pods
          value: 1                       # Quitar máximo 1 pod por vez
          periodSeconds: 120
```

### Crear HPA con kubectl

```bash
# HPA simple basado en CPU
kubectl autoscale deployment mi-app \
  --min=2 --max=10 --cpu-percent=70

# Ver HPAs
kubectl get hpa
kubectl describe hpa mi-app-hpa

# Resultado:
# NAME         REFERENCE        TARGETS   MINPODS   MAXPODS   REPLICAS
# mi-app-hpa   Deployment/mi-app  45%/70%   2         10        3
```

### Fórmula de escalado

```
réplicas deseadas = ceil(réplicas actuales × (métrica actual / métrica objetivo))

Ejemplo:
  - Réplicas actuales: 3
  - CPU actual promedio: 90%
  - CPU objetivo: 70%
  - Réplicas deseadas = ceil(3 × 90/70) = ceil(3.86) = 4
```

### HPA con métricas custom (peticiones por segundo)

```yaml
# hpa-custom-metrics.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: mi-app-hpa-custom
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: mi-app
  minReplicas: 2
  maxReplicas: 20
  metrics:
    # Métrica custom de Prometheus: peticiones por segundo
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: "100"       # Objetivo: 100 RPS por Pod
```

> Para métricas custom se necesita un **Prometheus Adapter** o **KEDA**.

## Vertical Pod Autoscaler (VPA)

El VPA ajusta los **requests y limits** de CPU/memoria automáticamente.

```yaml
# vpa.yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: mi-app-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: mi-app
  updatePolicy:
    updateMode: "Auto"        # Auto | Off | Initial
  resourcePolicy:
    containerPolicies:
      - containerName: mi-app
        minAllowed:
          cpu: "100m"
          memory: "128Mi"
        maxAllowed:
          cpu: "2000m"
          memory: "2Gi"
```

### HPA vs VPA

| Característica | HPA | VPA |
|---------------|-----|-----|
| **Escala** | Número de réplicas | Recursos por Pod |
| **Dirección** | Horizontal (más Pods) | Vertical (más CPU/RAM por Pod) |
| **Uso típico** | Apps stateless (APIs) | Apps stateful, workers |
| **Reinicio** | No (agrega Pods) | Sí (reinicia Pods con nuevos resources) |
| **Compatibilidad** | Se puede usar con VPA | No usar con HPA en la misma métrica |

```mermaid
graph LR
    subgraph "HPA - Escalado Horizontal"
        H1[Pod 256Mi] --> H2[Pod 256Mi<br/>Pod 256Mi]
        H2 --> H3[Pod 256Mi<br/>Pod 256Mi<br/>Pod 256Mi]
    end

    subgraph "VPA - Escalado Vertical"
        V1[Pod 256Mi] --> V2[Pod 512Mi] --> V3[Pod 1Gi]
    end
```

## Pod Disruption Budget (PDB)

Garantiza un mínimo de Pods disponibles durante mantenimiento del cluster (drain de nodos, actualizaciones).

```yaml
# pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: mi-app-pdb
spec:
  # Opción 1: mínimo de Pods disponibles
  minAvailable: 2
  # Opción 2: máximo de Pods no disponibles
  # maxUnavailable: 1
  selector:
    matchLabels:
      app: mi-app
```

## Prueba de carga para HPA

```bash
# Generar carga para probar el autoescalado
kubectl run -it --rm loadtest --image=busybox -- /bin/sh -c \
  "while true; do wget -q -O- http://mi-app-svc:80/api/health; done"

# Observar el HPA en tiempo real
kubectl get hpa -w

# Observar Pods escalando
kubectl get pods -l app=mi-app -w
```

## Graceful Shutdown para Spring Boot

```yaml
# application.yml
server:
  shutdown: graceful                    # Esperar a que terminen las peticiones en curso

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s     # Timeout para el apagado graceful
```

```yaml
# En el Deployment
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 30   # Debe ser >= timeout de Spring Boot
      containers:
        - name: mi-app
          lifecycle:
            preStop:
              exec:
                # Esperar un momento para que K8s actualice los endpoints
                command: ["sh", "-c", "sleep 5"]
```

```mermaid
graph LR
    A[K8s envía SIGTERM] --> B[preStop: sleep 5s]
    B --> C[Spring Boot: graceful shutdown]
    C --> D[Completar peticiones en curso]
    D --> E[Cerrar conexiones BD/Redis]
    E --> F[Pod terminado]

    G[K8s quita Pod de endpoints] --> H[No más tráfico nuevo]

    style F fill:#4CAF50,color:#fff
```

## FAQ

**¿Por qué necesito startupProbe además de livenessProbe?**
Sin startupProbe, la livenessProbe podría reiniciar el Pod antes de que termine de arrancar (la JVM + Spring Boot pueden tardar 30-60s). startupProbe protege ese periodo.

**¿Puedo usar HPA y VPA juntos?**
Sí, pero no sobre la misma métrica. Por ejemplo: HPA en CPU y VPA en memoria.

**¿Qué pasa si el HPA escala a maxReplicas y sigue habiendo carga?**
Los Pods se saturan. Necesitas aumentar `maxReplicas`, optimizar la aplicación o escalar el cluster (Cluster Autoscaler).

**¿Cómo evito que el readinessProbe falle durante un deploy?**
Configura `initialDelaySeconds` y usa `startupProbe` para que el Pod no reciba tráfico hasta estar completamente listo.

## Errores comunes en entrevistas

| Error | Corrección |
|-------|-----------|
| "livenessProbe debe verificar la base de datos" | Si la BD cae, el Pod se reinicia innecesariamente; la BD en readiness, no en liveness |
| "readinessProbe reinicia el Pod" | Solo lo quita del Service; el Pod sigue corriendo |
| "HPA funciona sin Metrics Server" | Metrics Server es obligatorio para métricas de CPU/memoria |
| "Escalar siempre horizontalmente es mejor" | Depende de la aplicación; las stateful se benefician más de VPA |
| "No necesito graceful shutdown en K8s" | Sin graceful shutdown, las peticiones en curso se cortan abruptamente |

## Ejercicios

1. **Básico:** Configura startupProbe, livenessProbe y readinessProbe para un Deployment de Spring Boot.
2. **Intermedio:** Crea un HPA que escale de 2 a 8 réplicas al 70% de CPU. Genera carga y observa el escalado.
3. **Avanzado:** Implementa graceful shutdown completo (preStop + Spring Boot graceful) y verifica con una prueba de carga que no se pierden peticiones durante un rolling update.

## Checklist

- [ ] Entiendo los tres tipos de probes y cuándo usar cada uno
- [ ] Sé configurar probes para Spring Boot con Actuator
- [ ] Puedo crear y configurar HPA basado en CPU y memoria
- [ ] Conozco la diferencia entre HPA y VPA
- [ ] Sé implementar graceful shutdown
- [ ] Entiendo Pod Disruption Budget para alta disponibilidad

---

> **Siguiente:** [06 - Deploy de Spring Boot con Helm](./06-deploy-springboot.md)
