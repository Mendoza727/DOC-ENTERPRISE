# Docker y Kubernetes Cheatsheet

## Docker - Comandos Esenciales

### Imagenes

| Comando | Descripcion |
|---------|-------------|
| `docker build -t mi-app:1.0 .` | Construir imagen |
| `docker images` | Listar imagenes |
| `docker pull openjdk:21-jdk` | Descargar imagen |
| `docker push registry/mi-app:1.0` | Subir imagen |
| `docker rmi imagen:tag` | Eliminar imagen |
| `docker image prune` | Eliminar imagenes sin usar |
| `docker tag mi-app:1.0 registry/mi-app:latest` | Etiquetar imagen |
| `docker history mi-app:1.0` | Historial de capas |

### Contenedores

| Comando | Descripcion |
|---------|-------------|
| `docker run -d --name app -p 8080:8080 mi-app` | Ejecutar |
| `docker ps` | Contenedores activos |
| `docker ps -a` | Todos los contenedores |
| `docker stop app` | Detener |
| `docker start app` | Iniciar |
| `docker restart app` | Reiniciar |
| `docker rm app` | Eliminar |
| `docker logs app` | Ver logs |
| `docker logs -f app` | Seguir logs |
| `docker exec -it app bash` | Entrar al contenedor |
| `docker inspect app` | Detalles del contenedor |
| `docker stats` | Uso de recursos en vivo |
| `docker cp archivo.txt app:/tmp/` | Copiar archivos |

### Redes y Volumenes

```bash
# Redes
docker network create mi-red
docker network ls
docker run --network mi-red mi-app

# Volumenes
docker volume create mis-datos
docker volume ls
docker run -v mis-datos:/data mi-app
docker run -v $(pwd)/config:/app/config mi-app  # Bind mount
```

## Dockerfile para Spring Boot

```dockerfile
# Multi-stage build optimizado
# ===========================

# Stage 1: Build
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /build

# Cache de dependencias (solo cambia si pom.xml cambia)
COPY pom.xml .
COPY .mvn .mvn
COPY mvnw .
RUN chmod +x mvnw && ./mvnw dependency:go-offline -B

# Copiar codigo y compilar
COPY src ./src
RUN ./mvnw package -DskipTests -B

# Extraer capas de Spring Boot
RUN java -Djarmode=layertools -jar target/*.jar extract --destination extracted

# Stage 2: Runtime
FROM eclipse-temurin:21-jre-alpine

# Seguridad: usuario no-root
RUN addgroup -g 1001 -S appgroup && \
    adduser -u 1001 -S appuser -G appgroup
USER appuser

WORKDIR /app

# Copiar capas (de menos a mas frecuente cambio)
COPY --from=builder /build/extracted/dependencies/ ./
COPY --from=builder /build/extracted/spring-boot-loader/ ./
COPY --from=builder /build/extracted/snapshot-dependencies/ ./
COPY --from=builder /build/extracted/application/ ./

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --retries=3 \
    CMD wget -qO- http://localhost:8080/actuator/health || exit 1

# Configuracion JVM para containers
ENV JAVA_OPTS="-XX:+UseG1GC \
               -XX:MaxRAMPercentage=75.0 \
               -XX:+ExitOnOutOfMemoryError \
               -Djava.security.egd=file:/dev/./urandom"

EXPOSE 8080

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS org.springframework.boot.loader.launch.JarLauncher"]
```

## Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  # Aplicacion Spring Boot
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/mydb
      - SPRING_DATASOURCE_USERNAME=admin
      - SPRING_DATASOURCE_PASSWORD=secret
    depends_on:
      db:
        condition: service_healthy
    networks:
      - backend
    restart: unless-stopped

  # PostgreSQL
  db:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin -d mydb"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - backend

  # Redis (cache)
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    networks:
      - backend

  # Prometheus
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    networks:
      - backend

  # Grafana
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    networks:
      - backend

volumes:
  pgdata:

networks:
  backend:
    driver: bridge
```

### Docker Compose Comandos

| Comando | Descripcion |
|---------|-------------|
| `docker compose up -d` | Iniciar todos los servicios |
| `docker compose down` | Detener y eliminar |
| `docker compose down -v` | Detener, eliminar y borrar volumenes |
| `docker compose logs -f app` | Seguir logs de un servicio |
| `docker compose ps` | Estado de servicios |
| `docker compose build` | Reconstruir imagenes |
| `docker compose up -d --build` | Reconstruir y reiniciar |
| `docker compose exec app bash` | Entrar a un servicio |
| `docker compose restart app` | Reiniciar un servicio |

---

## Kubernetes - Comandos Esenciales

### kubectl Basico

| Comando | Descripcion |
|---------|-------------|
| `kubectl get pods` | Listar pods |
| `kubectl get svc` | Listar servicios |
| `kubectl get deploy` | Listar deployments |
| `kubectl get all` | Listar todo |
| `kubectl get pods -o wide` | Pods con detalles |
| `kubectl describe pod mi-pod` | Detalles de un pod |
| `kubectl logs mi-pod` | Ver logs |
| `kubectl logs -f mi-pod` | Seguir logs |
| `kubectl exec -it mi-pod -- bash` | Entrar al pod |
| `kubectl apply -f deployment.yml` | Aplicar configuracion |
| `kubectl delete -f deployment.yml` | Eliminar recursos |
| `kubectl scale deploy mi-app --replicas=3` | Escalar |
| `kubectl rollout status deploy mi-app` | Estado del rollout |
| `kubectl rollout undo deploy mi-app` | Rollback |
| `kubectl port-forward svc/mi-app 8080:80` | Port forward |
| `kubectl top pods` | Uso de recursos |

### Deployment

```yaml
# deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pedidos-service
  labels:
    app: pedidos-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: pedidos-service
  template:
    metadata:
      labels:
        app: pedidos-service
    spec:
      containers:
        - name: pedidos-service
          image: registry/pedidos-service:1.0
          ports:
            - containerPort: 8080
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "k8s"
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: password

          # Recursos
          resources:
            requests:
              memory: "512Mi"
              cpu: "250m"
            limits:
              memory: "1Gi"
              cpu: "500m"

          # Health checks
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
            initialDelaySeconds: 15
            periodSeconds: 5

          startupProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            failureThreshold: 30
            periodSeconds: 5
```

### Service

```yaml
# service.yml
apiVersion: v1
kind: Service
metadata:
  name: pedidos-service
spec:
  selector:
    app: pedidos-service
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP      # ClusterIP | NodePort | LoadBalancer
```

### ConfigMap y Secret

```yaml
# configmap.yml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  SPRING_PROFILES_ACTIVE: "k8s"
  SERVER_PORT: "8080"
  LOGGING_LEVEL_ROOT: "INFO"

---
# secret.yml (valores en base64)
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  username: YWRtaW4=    # echo -n "admin" | base64
  password: c2VjcmV0    # echo -n "secret" | base64
```

### Ingress

```yaml
# ingress.yml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /pedidos
            pathType: Prefix
            backend:
              service:
                name: pedidos-service
                port:
                  number: 80
          - path: /productos
            pathType: Prefix
            backend:
              service:
                name: productos-service
                port:
                  number: 80
```

## Buenas Practicas Docker

| Practica | Descripcion |
|----------|-------------|
| Multi-stage build | Imagen final mas pequena |
| `.dockerignore` | Excluir archivos innecesarios |
| Usuario no-root | Seguridad |
| JRE en vez de JDK | Imagen mas pequena |
| Health checks | Monitoreo de salud |
| Capas de Spring Boot | Cache eficiente |
| Alpine base | Imagen base minima |
| Tags especificos | No usar :latest en produccion |

## .dockerignore

```
target/
build/
.git/
.idea/
*.md
*.iml
.env
docker-compose*.yml
```

---

> **Referencia**: [Docker Docs](https://docs.docker.com/) | [Kubernetes Docs](https://kubernetes.io/docs/)
