# 06 - Preguntas de Docker y Kubernetes

## Docker

### 1. ¿Cual es la diferencia entre una imagen y un contenedor?

- **Imagen:** Template inmutable con el filesystem y configuracion. Es como una clase.
- **Contenedor:** Instancia en ejecucion de una imagen. Es como un objeto.
- Una imagen puede tener multiples contenedores corriendo simultaneamente.

### 2. ¿Como optimizas un Dockerfile para Spring Boot?

```dockerfile
# Multi-stage build optimizado
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY pom.xml mvnw ./
COPY .mvn .mvn
# Descargar dependencias primero (cachea esta capa)
RUN ./mvnw dependency:resolve -B
COPY src src
RUN ./mvnw package -DskipTests -B

# Imagen de produccion minima
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
# Usuario no-root
RUN addgroup -S app && adduser -S app -G app
USER app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Optimizaciones clave:**
- Multi-stage: imagen final solo tiene JRE (~200MB vs 600MB+)
- Copiar pom.xml antes que src (cachea dependencias)
- alpine base (minima superficie de ataque)
- Non-root user (seguridad)
- `.dockerignore` para excluir target/, .git/, etc.

### 3. ¿Diferencia entre CMD y ENTRYPOINT?

| Aspecto | ENTRYPOINT | CMD |
|---------|-----------|-----|
| Proposito | Define el ejecutable | Argumentos por defecto |
| Override | Requiere `--entrypoint` | Se overridea pasando args al docker run |
| Combinados | `ENTRYPOINT ["java", "-jar"]` + `CMD ["app.jar"]` | CMD se agrega como argumento a ENTRYPOINT |

### 4. ¿Como manejas configuracion en Docker?

```yaml
# docker-compose.yml
services:
  app:
    build: .
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - DB_HOST=postgres
      - DB_PASSWORD=${DB_PASSWORD}  # Desde .env file
    env_file:
      - .env.docker
    volumes:
      - ./config:/app/config:ro   # Read-only config
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

### 5. ¿Que es Docker layer caching y como lo aprovechas?

Cada instruccion en Dockerfile crea una capa. Si una capa no cambia, Docker reutiliza el cache.

**Orden optimo:**
1. Instrucciones que cambian menos (FROM, RUN apt-get)
2. Dependencias (COPY pom.xml + RUN mvn dependency:resolve)
3. Codigo fuente (COPY src) - cambia en cada build

### 6. ¿Diferencia entre COPY y ADD?

- **COPY:** Copia archivos del host al contenedor (preferido)
- **ADD:** Como COPY pero tambien descomprime .tar y puede descargar URLs
- **Regla:** Siempre usar COPY a menos que necesites descomprimir

### 7. ¿Como debuggeas un contenedor?

```bash
# Entrar a un contenedor en ejecucion
docker exec -it <container> sh

# Ver logs
docker logs -f --tail 100 <container>

# Inspeccionar configuracion
docker inspect <container>

# Ver consumo de recursos
docker stats

# Ver procesos dentro del contenedor
docker top <container>

# Health check
docker inspect --format='{{.State.Health.Status}}' <container>
```

### 8. ¿Networking en Docker?

| Network Type | Uso |
|-------------|-----|
| bridge (default) | Comunicacion entre containers en el mismo host |
| host | Container usa la red del host directamente |
| none | Sin red |
| overlay | Multi-host (Docker Swarm/K8s) |

```yaml
# docker-compose networking
services:
  app:
    networks:
      - backend
  postgres:
    networks:
      - backend
  nginx:
    networks:
      - frontend
      - backend

networks:
  frontend:
  backend:
```

---

## Kubernetes

### 9. ¿Que es un Pod y por que no solo un container?

- **Pod:** Unidad minima de deployment en K8s. Puede tener 1+ containers.
- Containers en un Pod comparten: IP, localhost, volumes
- **Uso de multi-container pods:** Sidecar (logging, proxy), init containers (migrations)
- En la practica, 95% de los pods tienen un solo container

### 10. ¿Diferencia entre Deployment, StatefulSet y DaemonSet?

| Resource | Uso | Identidad | Storage |
|----------|-----|-----------|---------|
| Deployment | Stateless apps (APIs) | No | No persistente |
| StatefulSet | Stateful apps (DBs, Kafka) | Nombre estable | PVC persistente |
| DaemonSet | Un pod por nodo (monitoring, logging) | N/A | Opcional |

### 11. ¿Como configuras un Deployment de Spring Boot?

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0  # Zero downtime
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: registry.example.com/order-service:1.2.0
          ports:
            - containerPort: 8080
          resources:
            requests:
              memory: "512Mi"
              cpu: "250m"
            limits:
              memory: "1Gi"
              cpu: "1000m"
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "kubernetes"
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: password
          volumeMounts:
            - name: config
              mountPath: /app/config
      volumes:
        - name: config
          configMap:
            name: order-service-config
```

### 12. ¿Diferencia entre liveness y readiness probes?

| Probe | Proposito | Si falla |
|-------|-----------|----------|
| **Liveness** | ¿Esta vivo el proceso? | K8s REINICIA el pod |
| **Readiness** | ¿Puede recibir trafico? | K8s REMUEVE del Service (no envia trafico) |
| **Startup** | ¿Termino de iniciar? | Espera antes de activar liveness/readiness |

**Error comun:** Usar el mismo endpoint para ambos. El liveness debe ser muy simple (app responde), el readiness puede verificar dependencias (DB, cache).

### 13. ¿Como manejas secretos en K8s?

```yaml
# Secret (base64, NO es encriptacion)
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  username: cG9zdGdyZXM=  # echo -n 'postgres' | base64
  password: c2VjcmV0MTIz

# En produccion usar:
# - External Secrets Operator (AWS Secrets Manager, Vault)
# - Sealed Secrets (encriptados en Git)
# - HashiCorp Vault con CSI driver
```

### 14. ¿Como escalas una aplicacion en K8s?

```yaml
# Horizontal Pod Autoscaler
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 2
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
```

### 15. ¿Que es un Ingress y como lo configuras?

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
    - hosts:
        - api.example.com
      secretName: api-tls
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /orders
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 80
          - path: /users
            pathType: Prefix
            backend:
              service:
                name: user-service
                port:
                  number: 80
```

### 16. ¿Como haces zero-downtime deployments?

1. **RollingUpdate** con `maxUnavailable: 0`
2. **Readiness probe** correctamente configurada
3. **Graceful shutdown** en la app (Spring Boot lo hace por defecto)
4. **preStop hook** para dar tiempo al Service de actualizar endpoints

```yaml
lifecycle:
  preStop:
    exec:
      command: ["sh", "-c", "sleep 10"]  # Espera a que el Service se actualice
```

```yaml
# application.yml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

### 17. ¿Diferencia entre ConfigMap y Secret?

| Aspecto | ConfigMap | Secret |
|---------|-----------|--------|
| Datos | Configuracion no sensible | Credenciales, tokens |
| Encoding | Plain text | Base64 |
| Montaje | Env vars o volume | Env vars o volume |
| RBAC | Permisos normales | Permisos restrictivos |

### 18. ¿Como monitoreas aplicaciones en K8s?

**Stack recomendado:**
- **Prometheus:** Metricas (scraping /actuator/prometheus)
- **Grafana:** Dashboards y alertas
- **Loki:** Logs agregados
- **Jaeger/Tempo:** Distributed tracing
- **AlertManager:** Notificaciones de alertas

### 19. ¿Que son los resource requests y limits?

- **Requests:** Recursos GARANTIZADOS (scheduler los usa para decidir donde colocar el pod)
- **Limits:** Recursos MAXIMOS (si los excede: CPU throttled, Memory OOM killed)

**Buena practica:**
- Request = uso tipico de la app
- Limit = pico maximo aceptable
- Memory limit = 2x request (para evitar OOM kills innecesarios)
- CPU sin limit (throttling causa latencia impredecible)

### 20. ¿Como haces rollback en K8s?

```bash
# Ver historial de deployments
kubectl rollout history deployment/order-service

# Rollback al revision anterior
kubectl rollout undo deployment/order-service

# Rollback a revision especifica
kubectl rollout undo deployment/order-service --to-revision=3

# Ver estado del rollout
kubectl rollout status deployment/order-service
```
