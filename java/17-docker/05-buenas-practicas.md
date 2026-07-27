# 05 - Buenas Prácticas Docker para Java

## Tabla de Contenidos

- [Introducción](#introducción)
- [Optimización de Imágenes](#optimización-de-imágenes)
- [Seguridad en Contenedores](#seguridad-en-contenedores)
- [Logging y Monitoreo](#logging-y-monitoreo)
- [Manejo de Secretos](#manejo-de-secretos)
- [CI/CD con Docker](#cicd-con-docker)
- [Producción: Checklist Completo](#producción-checklist-completo)
- [Anti-Patterns de Docker](#anti-patterns-de-docker)
- [Herramientas de Análisis](#herramientas-de-análisis)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

Dockerizar una aplicación es fácil. Dockerizar una aplicación para producción de forma segura, eficiente y mantenible requiere seguir buenas prácticas. Esta sección cubre las prácticas esenciales para imágenes Docker de aplicaciones Java/Spring Boot.

```mermaid
graph TB
    subgraph "Pilares de Docker en Producción"
        OPT["Optimización<br/>Imágenes pequeñas<br/>Builds rápidos"]
        SEC["Seguridad<br/>No root<br/>Escaneo de vulnerabilidades"]
        OBS["Observabilidad<br/>Logging<br/>Monitoreo<br/>Health checks"]
        AUTO["Automatización<br/>CI/CD<br/>Builds reproducibles"]
    end

    style OPT fill:#3498db,color:#fff
    style SEC fill:#e74c3c,color:#fff
    style OBS fill:#27ae60,color:#fff
    style AUTO fill:#f39c12,color:#fff
```

---

## Optimización de Imágenes

### 1. Usar Imágenes Base Mínimas

```dockerfile
# MAL: Imagen base grande con herramientas innecesarias (~400MB)
FROM openjdk:17

# BIEN: Solo JRE, base Alpine (~110MB)
FROM eclipse-temurin:17-jre-alpine

# MEJOR: JRE custom con jlink (solo módulos necesarios, ~80MB)
FROM eclipse-temurin:17-jdk-alpine AS jre-builder
RUN jlink \
    --add-modules java.base,java.sql,java.naming,java.desktop,java.management,java.security.jgss,java.instrument \
    --strip-debug \
    --no-man-pages \
    --no-header-files \
    --compress=2 \
    --output /custom-jre

FROM alpine:3.19
COPY --from=jre-builder /custom-jre /opt/java
ENV PATH="/opt/java/bin:${PATH}"
```

### 2. Reducir Capas y Limpiar en el Mismo RUN

```dockerfile
# MAL: Tres capas separadas, la capa de apt-get update persiste
RUN apt-get update
RUN apt-get install -y curl wget
RUN rm -rf /var/lib/apt/lists/*

# BIEN: Una sola capa, limpieza incluida
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        curl \
        wget \
    && rm -rf /var/lib/apt/lists/* \
    && apt-get clean
```

### 3. Orden Óptimo de Instrucciones para Caché

```dockerfile
# Orden: de menos volátil a más volátil
FROM eclipse-temurin:17-jre-alpine

# 1. Instalar dependencias del SO (casi nunca cambia)
RUN apk add --no-cache curl

# 2. Copiar configuración de build (cambia con nuevas dependencias)
COPY pom.xml .
COPY mvnw .

# 3. Descargar dependencias (solo se re-ejecuta si pom.xml cambia)
RUN ./mvnw dependency:go-offline

# 4. Copiar código fuente (cambia frecuentemente)
COPY src/ src/

# 5. Compilar
RUN ./mvnw package -DskipTests
```

### 4. Usar .dockerignore

```text
# .dockerignore
.git/
.gitignore
.idea/
.vscode/
target/
build/
node_modules/
*.md
Dockerfile*
docker-compose*
.env*
*.log
```

### Comparativa de Tamaños

| Imagen Base | Tamaño | Seguridad | Compatibilidad |
|------------|--------|-----------|----------------|
| `openjdk:17` | ~470MB | Baja (muchos paquetes) | Alta |
| `eclipse-temurin:17-jre` | ~270MB | Media | Alta |
| `eclipse-temurin:17-jre-alpine` | ~110MB | Alta (mínima superficie) | Media |
| `Custom JRE (jlink)` | ~80MB | Muy alta | Baja (módulos específicos) |
| `GraalVM Native Image` | ~30MB | Muy alta | Baja (AOT) |

---

## Seguridad en Contenedores

### 1. Ejecutar como Usuario No-Root

```dockerfile
# Crear usuario y grupo sin privilegios
RUN addgroup --system --gid 1001 appgroup && \
    adduser --system --uid 1001 --ingroup appgroup appuser

# Copiar archivos con el propietario correcto
COPY --chown=appuser:appgroup target/*.jar app.jar

# Cambiar a usuario no-root ANTES del ENTRYPOINT
USER appuser

# A partir de aquí, todo se ejecuta como appuser (no root)
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 2. Usar Imágenes Base Oficiales y Actualizadas

```dockerfile
# SIEMPRE usar tags específicos, NUNCA :latest
FROM eclipse-temurin:17.0.10_7-jre-alpine

# Verificar la imagen con Docker Content Trust
# export DOCKER_CONTENT_TRUST=1
# docker pull eclipse-temurin:17-jre-alpine
```

### 3. Escanear Vulnerabilidades

```bash
# Escanear imagen con Docker Scout
docker scout cves mi-app:1.0
docker scout recommendations mi-app:1.0

# Escanear con Trivy (gratis, popular)
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image mi-app:1.0

# Escanear con Snyk
docker scan mi-app:1.0
```

### 4. Filesystem de Solo Lectura

```yaml
# docker-compose.yml: filesystem read-only
services:
  app:
    image: mi-app:1.0
    read_only: true
    tmpfs:
      - /tmp
      - /app/logs
    security_opt:
      - no-new-privileges:true
```

### 5. Limitar Capabilities

```yaml
# docker-compose.yml: eliminar todas las capabilities innecesarias
services:
  app:
    image: mi-app:1.0
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE  # Solo si necesita puertos < 1024
```

### Tabla de Prácticas de Seguridad

| Práctica | Prioridad | Descripción |
|---------|-----------|-------------|
| Usuario no-root | Alta | Nunca ejecutar como root |
| Imagen base oficial | Alta | Usar imágenes de editores de confianza |
| Tag específico | Alta | No usar `:latest` en producción |
| Escaneo de vulnerabilidades | Alta | Escanear en CI/CD con cada build |
| .dockerignore | Media | No incluir archivos sensibles |
| Filesystem read-only | Media | Solo escritura en directorios específicos |
| Drop all capabilities | Media | Principio de mínimo privilegio |
| No instalar paquetes innecesarios | Media | Menos software = menos superficie de ataque |
| Multi-stage build | Media | El JDK y Maven no van a producción |
| Secretos fuera de la imagen | Alta | Nunca hardcodear contraseñas en el Dockerfile |

---

## Logging y Monitoreo

### Logging con Docker

```java
// Spring Boot: configurar logging para Docker
// Los logs deben ir a stdout/stderr (Docker los captura automáticamente)

// application.yml
// logging:
//   pattern:
//     console: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n"
//   file:
//     name: /dev/null  # No escribir a archivo, solo stdout
```

```dockerfile
# No crear archivos de log dentro del contenedor
# Los logs van a stdout y Docker los gestiona

# Configurar driver de logging
# docker run --log-driver json-file --log-opt max-size=10m --log-opt max-file=3 mi-app:1.0
```

```yaml
# docker-compose.yml: configurar logging
services:
  app:
    image: mi-app:1.0
    logging:
      driver: json-file
      options:
        max-size: "10m"      # Tamaño máximo por archivo de log
        max-file: "3"        # Máximo 3 archivos rotados
        tag: "{{.Name}}"     # Etiquetar logs con nombre del contenedor
```

### Monitoreo con Actuator y Prometheus

```yaml
# docker-compose.yml: Stack de monitoreo
services:
  app:
    image: mi-app:1.0
    ports:
      - "8080:8080"

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./docker/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana-data:/var/lib/grafana
    networks:
      - monitoring

volumes:
  grafana-data:

networks:
  monitoring:
```

---

## Manejo de Secretos

```mermaid
graph TB
    subgraph "NO hacer"
        BAD1["Hardcodear en Dockerfile"]
        BAD2["Hardcodear en docker-compose.yml"]
        BAD3["Commitear .env a git"]
    end

    subgraph "Hacer"
        GOOD1["Variables de entorno en CI/CD"]
        GOOD2["Docker Secrets"]
        GOOD3["Vault / AWS Secrets Manager"]
        GOOD4[".env en .gitignore"]
    end

    style BAD1 fill:#e74c3c,color:#fff
    style BAD2 fill:#e74c3c,color:#fff
    style BAD3 fill:#e74c3c,color:#fff
    style GOOD1 fill:#27ae60,color:#fff
    style GOOD2 fill:#27ae60,color:#fff
    style GOOD3 fill:#27ae60,color:#fff
    style GOOD4 fill:#27ae60,color:#fff
```

```dockerfile
# MAL: Secreto hardcodeado en el Dockerfile
ENV DB_PASSWORD=mi_password_secreto

# MAL: Secreto pasado como ARG (queda en el historial de la imagen)
ARG DB_PASSWORD
ENV DB_PASSWORD=${DB_PASSWORD}

# BIEN: Secreto inyectado en tiempo de ejecución
# docker run -e DB_PASSWORD=secreto mi-app:1.0

# BIEN: Secreto desde archivo
# docker run --env-file .env mi-app:1.0
```

```yaml
# docker-compose.yml: Docker Secrets (Docker Swarm)
services:
  app:
    image: mi-app:1.0
    secrets:
      - db_password
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
    # O desde un secreto externo:
    # external: true
```

---

## CI/CD con Docker

### GitHub Actions

```yaml
# .github/workflows/docker.yml
name: Build and Push Docker Image

on:
  push:
    branches: [main]
    tags: ['v*']

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: maven

      - name: Run Tests
        run: mvn test

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=semver,pattern={{version}}
            type=sha

      - name: Build and Push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Scan for vulnerabilities
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:sha-${{ github.sha }}
          format: 'sarif'
          output: 'trivy-results.sarif'
```

---

## Producción: Checklist Completo

### Dockerfile

- [ ] Imagen base con tag específico (nunca `:latest`)
- [ ] Multi-stage build (JDK build, JRE runtime)
- [ ] Usuario no-root
- [ ] `.dockerignore` completo
- [ ] Health check configurado
- [ ] Labels de metadata (version, maintainer, source)
- [ ] Exec form en ENTRYPOINT
- [ ] Flags JVM para contenedores
- [ ] Sin secretos hardcodeados
- [ ] Capas optimizadas para caché

### Docker Compose

- [ ] Volúmenes para datos persistentes
- [ ] Health checks en todos los servicios
- [ ] `depends_on` con `condition: service_healthy`
- [ ] Límites de recursos (memory, cpus)
- [ ] Política de reinicio configurada
- [ ] Logging con rotación
- [ ] Redes separadas (frontend, backend)
- [ ] Variables de entorno desde `.env`
- [ ] `.env` en `.gitignore`
- [ ] Archivos override para dev/prod

### CI/CD

- [ ] Build automatizado en cada push
- [ ] Tests ejecutados antes de construir la imagen
- [ ] Escaneo de vulnerabilidades (Trivy, Scout)
- [ ] Tags semánticos (v1.0.0, sha)
- [ ] Push a registry privado
- [ ] Caché de Docker layers en CI
- [ ] Rollback automatizado si falla el deploy

---

## Anti-Patterns de Docker

| Anti-Pattern | Problema | Solución |
|-------------|---------|----------|
| **Imagen monolítica** | Imagen con JDK + Maven + código + tests | Multi-stage build |
| **Root en producción** | Vulnerabilidad de seguridad | `USER 1001` |
| **:latest en producción** | No se sabe qué versión corre | Tags semánticos (v1.0.0) |
| **Secretos en imagen** | Credenciales expuestas | Variables de entorno en runtime |
| **No .dockerignore** | Contexto de build enorme y lento | .dockerignore completo |
| **Un contenedor, muchos procesos** | Difícil de gestionar y escalar | Un proceso por contenedor |
| **SSH en contenedores** | Innecesario, rompe la inmutabilidad | `docker exec` para debug |
| **Datos dentro del contenedor** | Se pierden al recrear | Volúmenes para persistencia |
| **Builds no reproducibles** | "En mi máquina funciona" | CI/CD con Docker |
| **No monitorear contenedores** | No saber si están sanos | Health checks + Prometheus |

---

## Herramientas de Análisis

```bash
# === Analizar tamaño de imagen con dive ===
# Dive muestra cada capa y su contenido
docker run --rm -it \
  -v /var/run/docker.sock:/var/run/docker.sock \
  wagoodman/dive mi-app:1.0

# === Escanear vulnerabilidades con Trivy ===
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image --severity HIGH,CRITICAL mi-app:1.0

# === Docker Scout (integrado en Docker Desktop) ===
docker scout cves mi-app:1.0
docker scout recommendations mi-app:1.0

# === Hadolint: Linter para Dockerfile ===
docker run --rm -i hadolint/hadolint < Dockerfile

# === Docker Bench Security ===
docker run --rm --net host --pid host \
  -v /var/run/docker.sock:/var/run/docker.sock \
  docker/docker-bench-security
```

---

## Ejercicios

### Ejercicio 1: Optimización
Toma un Dockerfile de ~500MB y optimízalo a menos de 150MB usando multi-stage builds, Alpine, y eliminación de archivos innecesarios.

### Ejercicio 2: Seguridad
Analiza un Dockerfile con al menos 5 problemas de seguridad. Corrígelos uno por uno y documenta cada corrección.

### Ejercicio 3: CI/CD Pipeline
Configura un pipeline de GitHub Actions que construya una imagen Docker, la escanee con Trivy, y la suba a GitHub Container Registry.

### Ejercicio 4: Monitoreo
Configura un stack de monitoreo (Prometheus + Grafana) con Docker Compose para una aplicación Spring Boot con Actuator.

### Ejercicio 5: Producción Checklist
Toma una aplicación Spring Boot existente y aplica el checklist completo de producción. Documenta cada cambio y su justificación.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Cómo reduzco el tamaño de una imagen Docker para Java?**
R: Multi-stage build (JDK para compilar, JRE para runtime), usar Alpine como base, crear JRE custom con jlink, limpiar cachés en el mismo RUN, y usar .dockerignore.

**P: ¿Por qué no usar root en contenedores?**
R: Si un atacante compromete el contenedor, con root tiene acceso total al filesystem del contenedor y posiblemente al host (si hay una vulnerabilidad de escape). Con usuario no-root, el daño está limitado.

**P: ¿Cómo gestiono secretos en Docker?**
R: Nunca en el Dockerfile ni en la imagen. Usar variables de entorno inyectadas en runtime (`-e`), Docker Secrets (Swarm), Kubernetes Secrets, o un vault externo (HashiCorp Vault, AWS Secrets Manager).

**P: ¿Cómo optimizo los builds de Docker?**
R: Ordenar instrucciones de menos a más volátil, separar dependencias del código fuente, usar BuildKit con caché, tener un .dockerignore completo, y usar el patrón de capas de Spring Boot.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| No conocer multi-stage builds | Es la práctica más importante para imágenes Java |
| Ejecutar como root sin justificación | Siempre usar USER no-root en producción |
| No saber qué es un escaneo de vulnerabilidades | Trivy, Scout, Snyk son herramientas esenciales |
| Mezclar concerns en un contenedor | Un proceso por contenedor (app, BD, cache separados) |
| No tener estrategia de logging | Los logs van a stdout, Docker los gestiona |
| Usar `:latest` en producción | Tags inmutables y semánticos (v1.2.3) |

### Checklist Final de Buenas Prácticas

- [ ] Imágenes pequeñas con multi-stage y Alpine
- [ ] Seguridad: no-root, escaneo, capabilities mínimas
- [ ] Logging a stdout/stderr con rotación
- [ ] Health checks en todos los servicios
- [ ] Secretos fuera de la imagen
- [ ] CI/CD automatizado con Docker
- [ ] Tags semánticos en producción
- [ ] Monitoreo con Prometheus/Grafana
- [ ] .dockerignore completo
- [ ] Documentación del Dockerfile (comments, labels)

---

> **Fin del Módulo 17: Docker** - Continúa con el Módulo 18: Kubernetes para orquestación en producción.
