# 04 - Docker Compose: Orquestación Local

## Tabla de Contenidos

- [Introducción](#introducción)
- [Estructura de docker-compose.yml](#estructura-de-docker-composeyml)
- [Spring Boot + PostgreSQL](#spring-boot--postgresql)
- [Spring Boot + PostgreSQL + Redis](#spring-boot--postgresql--redis)
- [Volúmenes y Redes en Compose](#volúmenes-y-redes-en-compose)
- [Variables de Entorno y .env](#variables-de-entorno-y-env)
- [Dependencias y Health Checks](#dependencias-y-health-checks)
- [Comandos de Docker Compose](#comandos-de-docker-compose)
- [Compose para Desarrollo vs Producción](#compose-para-desarrollo-vs-producción)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

Docker Compose es una herramienta para definir y ejecutar aplicaciones multi-contenedor. Con un archivo YAML (`docker-compose.yml`), defines todos los servicios, redes y volúmenes de tu aplicación y los levantas con un solo comando.

```mermaid
graph TB
    subgraph "docker-compose.yml"
        DC["Docker Compose"]
    end

    subgraph "Servicios Orquestados"
        APP["Spring Boot<br/>Puerto 8080"]
        DB["PostgreSQL<br/>Puerto 5432"]
        CACHE["Redis<br/>Puerto 6379"]
        ADMIN["pgAdmin<br/>Puerto 5050"]
    end

    subgraph "Red Interna"
        NET["app-network (bridge)"]
    end

    subgraph "Volúmenes"
        PGDATA["pgdata"]
        REDISDATA["redisdata"]
    end

    DC --> APP
    DC --> DB
    DC --> CACHE
    DC --> ADMIN

    APP --> NET
    DB --> NET
    CACHE --> NET
    ADMIN --> NET

    DB --> PGDATA
    CACHE --> REDISDATA

    style DC fill:#3498db,color:#fff
    style APP fill:#27ae60,color:#fff
    style DB fill:#f39c12,color:#fff
    style CACHE fill:#e74c3c,color:#fff
```

---

## Estructura de docker-compose.yml

```yaml
# docker-compose.yml - Estructura general
# Versión del schema (opcional en Compose V2+)

services:
  # Cada servicio define un contenedor
  nombre-servicio:
    image: imagen:tag          # Imagen de Docker Hub
    # O construir desde Dockerfile:
    build:
      context: .               # Directorio de contexto
      dockerfile: Dockerfile   # Archivo Dockerfile

    container_name: nombre     # Nombre del contenedor (opcional)
    ports:
      - "host:container"       # Mapeo de puertos
    environment:               # Variables de entorno
      - VARIABLE=valor
    env_file:                  # Archivo con variables
      - .env
    volumes:                   # Montaje de volúmenes
      - volumen:/path/en/container
    networks:                  # Redes
      - mi-red
    depends_on:                # Dependencias
      - otro-servicio
    restart: unless-stopped    # Política de reinicio
    healthcheck:               # Verificación de salud
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3

# Declarar volúmenes nombrados
volumes:
  volumen:

# Declarar redes personalizadas
networks:
  mi-red:
    driver: bridge
```

---

## Spring Boot + PostgreSQL

```yaml
# docker-compose.yml
# Aplicación Spring Boot con PostgreSQL
services:

  # ============================================
  # Servicio: Base de Datos PostgreSQL
  # ============================================
  db:
    image: postgres:16-alpine
    container_name: app-postgres
    restart: unless-stopped
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: miapp
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: ${DB_PASSWORD:-secreto123}
      PGDATA: /var/lib/postgresql/data/pgdata
    volumes:
      # Volumen nombrado para persistir datos
      - pgdata:/var/lib/postgresql/data/pgdata
      # Script de inicialización (se ejecuta solo la primera vez)
      - ./docker/postgres/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin -d miapp"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    networks:
      - app-network

  # ============================================
  # Servicio: Aplicación Spring Boot
  # ============================================
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: app-spring
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      # Configuración de Spring Boot vía variables de entorno
      SPRING_PROFILES_ACTIVE: docker
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/miapp
      SPRING_DATASOURCE_USERNAME: admin
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD:-secreto123}
      SPRING_JPA_HIBERNATE_DDL_AUTO: update
      JAVA_OPTS: "-XX:MaxRAMPercentage=75.0 -XX:+UseContainerSupport"
    depends_on:
      db:
        condition: service_healthy  # Esperar a que PostgreSQL esté sano
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    networks:
      - app-network

# ============================================
# Volúmenes
# ============================================
volumes:
  pgdata:
    driver: local

# ============================================
# Redes
# ============================================
networks:
  app-network:
    driver: bridge
```

### application-docker.yml para el perfil docker

```yaml
# src/main/resources/application-docker.yml
# Perfil de Spring Boot para Docker Compose
spring:
  datasource:
    url: ${SPRING_DATASOURCE_URL:jdbc:postgresql://db:5432/miapp}
    username: ${SPRING_DATASOURCE_USERNAME:admin}
    password: ${SPRING_DATASOURCE_PASSWORD:secreto123}
    driver-class-name: org.postgresql.Driver
  jpa:
    hibernate:
      ddl-auto: ${SPRING_JPA_HIBERNATE_DDL_AUTO:update}
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
        format_sql: true

server:
  port: 8080

# Actuator para health checks
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always
```

---

## Spring Boot + PostgreSQL + Redis

```yaml
# docker-compose.yml
# Stack completo: Spring Boot + PostgreSQL + Redis + pgAdmin
services:

  # ============================================
  # PostgreSQL
  # ============================================
  db:
    image: postgres:16-alpine
    container_name: app-postgres
    restart: unless-stopped
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: ${DB_NAME:-miapp}
      POSTGRES_USER: ${DB_USER:-admin}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-secreto123}
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./docker/postgres/init.sql:/docker-entrypoint-initdb.d/01-init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-admin} -d ${DB_NAME:-miapp}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    networks:
      - backend

  # ============================================
  # Redis (Caché y Sesiones)
  # ============================================
  redis:
    image: redis:7-alpine
    container_name: app-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    command: redis-server --requirepass ${REDIS_PASSWORD:-redis123} --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD:-redis123}", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - backend

  # ============================================
  # Aplicación Spring Boot
  # ============================================
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: app-spring
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: docker
      # PostgreSQL
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/${DB_NAME:-miapp}
      SPRING_DATASOURCE_USERNAME: ${DB_USER:-admin}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD:-secreto123}
      SPRING_JPA_HIBERNATE_DDL_AUTO: update
      # Redis
      SPRING_DATA_REDIS_HOST: redis
      SPRING_DATA_REDIS_PORT: 6379
      SPRING_DATA_REDIS_PASSWORD: ${REDIS_PASSWORD:-redis123}
      # JVM
      JAVA_OPTS: >-
        -XX:MaxRAMPercentage=75.0
        -XX:+UseContainerSupport
        -XX:+UseG1GC
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    networks:
      - backend
      - frontend

  # ============================================
  # pgAdmin (Administración de PostgreSQL)
  # ============================================
  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: app-pgadmin
    restart: unless-stopped
    ports:
      - "5050:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@empresa.com
      PGADMIN_DEFAULT_PASSWORD: admin123
      PGADMIN_CONFIG_SERVER_MODE: "False"
    depends_on:
      db:
        condition: service_healthy
    networks:
      - backend
    profiles:
      - dev  # Solo se levanta con --profile dev

# ============================================
# Volúmenes
# ============================================
volumes:
  pgdata:
    driver: local
    name: miapp-pgdata
  redisdata:
    driver: local
    name: miapp-redisdata

# ============================================
# Redes
# ============================================
networks:
  backend:
    driver: bridge
    name: miapp-backend
  frontend:
    driver: bridge
    name: miapp-frontend
```

---

## Variables de Entorno y .env

```bash
# .env (en el mismo directorio que docker-compose.yml)
# Docker Compose lee automáticamente este archivo

# Base de Datos
DB_NAME=miapp
DB_USER=admin
DB_PASSWORD=supersecret123

# Redis
REDIS_PASSWORD=redis_secret_456

# Aplicación
APP_VERSION=1.0.0
SPRING_PROFILES_ACTIVE=docker

# Puertos
APP_PORT=8080
DB_PORT=5432
REDIS_PORT=6379
```

```yaml
# Uso en docker-compose.yml
services:
  app:
    image: mi-api:${APP_VERSION:-latest}
    ports:
      - "${APP_PORT:-8080}:8080"
    environment:
      # ${VARIABLE:-valor_default} usa el valor de .env o el default
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD:-password}
```

---

## Dependencias y Health Checks

```mermaid
graph LR
    DB["db<br/>(PostgreSQL)"] -->|healthy| APP["app<br/>(Spring Boot)"]
    REDIS["redis"] -->|healthy| APP
    APP -->|healthy| NGINX["nginx<br/>(Reverse Proxy)"]

    style DB fill:#3498db,color:#fff
    style REDIS fill:#e74c3c,color:#fff
    style APP fill:#27ae60,color:#fff
```

```yaml
services:
  app:
    depends_on:
      db:
        condition: service_healthy    # Esperar hasta que db esté sano
      redis:
        condition: service_healthy    # Esperar hasta que redis esté sano
      # Alternativas:
      # condition: service_started    # Solo esperar a que inicie (no checa salud)
      # condition: service_completed_successfully  # Esperar a que termine OK
```

### Script wait-for-it (Alternativa)

```yaml
services:
  app:
    command: >
      sh -c "
        echo 'Esperando a PostgreSQL...' &&
        while ! nc -z db 5432; do sleep 1; done &&
        echo 'PostgreSQL listo!' &&
        java -jar app.jar
      "
```

---

## Comandos de Docker Compose

```bash
# ============================================
# LEVANTAR SERVICIOS
# ============================================
docker compose up                # Levantar todo (foreground)
docker compose up -d             # Levantar en segundo plano (detached)
docker compose up -d app db      # Levantar solo servicios específicos
docker compose up -d --build     # Reconstruir imágenes antes de levantar
docker compose up -d --force-recreate  # Forzar recreación de contenedores
docker compose up --profile dev  # Levantar servicios del perfil "dev"

# ============================================
# DETENER SERVICIOS
# ============================================
docker compose stop              # Detener servicios (mantiene contenedores)
docker compose down              # Detener y eliminar contenedores y redes
docker compose down -v           # También eliminar volúmenes (CUIDADO: borra datos)
docker compose down --rmi all    # También eliminar imágenes

# ============================================
# VER ESTADO
# ============================================
docker compose ps                # Estado de los servicios
docker compose ps -a             # Todos, incluso detenidos
docker compose top               # Procesos de cada servicio

# ============================================
# LOGS
# ============================================
docker compose logs              # Logs de todos los servicios
docker compose logs -f           # Seguir logs en tiempo real
docker compose logs -f app       # Logs solo del servicio "app"
docker compose logs --tail 50 app # Últimas 50 líneas

# ============================================
# EJECUTAR COMANDOS
# ============================================
docker compose exec db psql -U admin -d miapp   # Shell PostgreSQL
docker compose exec app bash                     # Shell del contenedor
docker compose exec redis redis-cli              # CLI de Redis

# ============================================
# GESTIÓN
# ============================================
docker compose build             # Construir/reconstruir imágenes
docker compose build --no-cache  # Sin caché
docker compose pull              # Actualizar imágenes del registry
docker compose restart app       # Reiniciar un servicio
docker compose scale app=3       # Escalar a 3 instancias (sin port fijo)

# ============================================
# CONFIGURACIÓN
# ============================================
docker compose config            # Validar y mostrar la configuración final
docker compose config --services # Listar servicios definidos
```

---

## Compose para Desarrollo vs Producción

### docker-compose.yml (Base)

```yaml
# docker-compose.yml - Configuración base compartida
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: miapp
      POSTGRES_USER: admin
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - app-network

  app:
    build: .
    depends_on:
      - db
    networks:
      - app-network

volumes:
  pgdata:

networks:
  app-network:
```

### docker-compose.dev.yml (Override para desarrollo)

```yaml
# docker-compose.dev.yml - Solo desarrollo
services:
  db:
    ports:
      - "5432:5432"
    environment:
      POSTGRES_PASSWORD: dev_password

  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    ports:
      - "8080:8080"
      - "5005:5005"  # Debug remoto
    environment:
      SPRING_PROFILES_ACTIVE: dev
      SPRING_DATASOURCE_PASSWORD: dev_password
      JAVA_OPTS: "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"
    volumes:
      # Hot-reload: montar código fuente
      - ./src:/app/src:ro
      - ./pom.xml:/app/pom.xml:ro

  # pgAdmin solo en desarrollo
  pgadmin:
    image: dpage/pgadmin4
    ports:
      - "5050:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@dev.com
      PGADMIN_DEFAULT_PASSWORD: admin
    networks:
      - app-network
```

### docker-compose.prod.yml (Override para producción)

```yaml
# docker-compose.prod.yml - Solo producción
services:
  db:
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}  # Desde .env o secreto
    deploy:
      resources:
        limits:
          memory: 1G
          cpus: "1.0"

  app:
    image: registry.empresa.com/mi-api:${APP_VERSION}
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: production
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
    deploy:
      replicas: 2
      resources:
        limits:
          memory: 512M
          cpus: "0.5"
    restart: always
```

### Comandos para Diferentes Entornos

```bash
# Desarrollo (base + dev override)
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Producción (base + prod override)
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d

# Alias en Makefile
# make dev  -> docker compose -f ... -f docker-compose.dev.yml up -d
# make prod -> docker compose -f ... -f docker-compose.prod.yml up -d
```

---

## Ejercicios

### Ejercicio 1: Compose Básico
Crea un `docker-compose.yml` que levante Spring Boot + PostgreSQL. Verifica que la aplicación se conecta a la BD y puede crear tablas.

### Ejercicio 2: Agregar Redis
Extiende el compose del Ejercicio 1 para incluir Redis. Configura Spring Boot para usar Redis como caché. Verifica el funcionamiento.

### Ejercicio 3: Múltiples Entornos
Crea archivos `docker-compose.yml`, `docker-compose.dev.yml` y `docker-compose.prod.yml` con configuraciones diferentes para desarrollo y producción.

### Ejercicio 4: Health Checks
Configura health checks para todos los servicios. Usa `depends_on` con `condition: service_healthy` para controlar el orden de inicio.

### Ejercicio 5: Stack Completo
Crea un compose con: Spring Boot API, PostgreSQL, Redis, Nginx (reverse proxy), pgAdmin y Prometheus (monitoreo). Configura redes separadas para backend y frontend.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Docker Compose es para producción?**
R: Docker Compose es ideal para desarrollo local y entornos simples. Para producción a escala, se recomienda Kubernetes, Docker Swarm o servicios gestionados como ECS. Sin embargo, para aplicaciones pequeñas, Compose en producción es viable.

**P: ¿Cómo se comunican los servicios entre sí?**
R: Los servicios en la misma red Docker pueden comunicarse usando el nombre del servicio como hostname. En el compose, si el servicio se llama `db`, la URL de conexión es `jdbc:postgresql://db:5432/miapp`.

**P: ¿Qué pasa si un servicio falla?**
R: Con `restart: unless-stopped`, Docker reinicia automáticamente el contenedor si falla. Los health checks detectan servicios no saludables. En producción, un orquestador (Kubernetes) gestiona los reintentos.

**P: ¿Cómo manejo secretos en Compose?**
R: Para desarrollo, `.env` es suficiente. Para producción, usa Docker Secrets (`docker secret create`), variables de entorno del CI/CD, o un gestor de secretos como Vault o AWS Secrets Manager. Nunca hardcodees secretos en el YAML.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Hardcodear contraseñas en docker-compose.yml | Usar variables de entorno con `.env` o secretos |
| No usar health checks en `depends_on` | Sin health checks, la app puede intentar conectar antes de que la BD esté lista |
| No persistir datos con volúmenes | Sin volúmenes, los datos de la BD se pierden al hacer `docker compose down` |
| Confundir `docker compose down` con `down -v` | `down -v` elimina los volúmenes y todos los datos |
| No crear redes separadas | Todos los servicios quedan en la misma red por defecto |
| No saber que Compose V2 usa `docker compose` (sin guion) | `docker-compose` es V1 (legacy), `docker compose` es V2 |

### Checklist de Docker Compose

- [ ] Cada servicio tiene nombre descriptivo
- [ ] Las contraseñas vienen de variables de entorno (.env)
- [ ] Los datos críticos tienen volúmenes nombrados
- [ ] Los health checks están configurados para todos los servicios
- [ ] `depends_on` usa `condition: service_healthy`
- [ ] Las redes separan frontend de backend
- [ ] Hay archivos override para dev y prod
- [ ] Los puertos solo se exponen cuando es necesario
- [ ] La política de reinicio está configurada
- [ ] El archivo `.env` está en `.gitignore`

---

> **Siguiente:** [05 - Buenas Prácticas Docker](./05-buenas-practicas.md) - Optimización, seguridad y preparación para producción.
