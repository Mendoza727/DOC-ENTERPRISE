# Módulo 17: Docker para Desarrolladores Java

## Descripción General

Este módulo cubre Docker desde la perspectiva de un desarrollador Java/Spring Boot. Aprenderás a contenerizar aplicaciones, optimizar imágenes con multi-stage builds, orquestar múltiples servicios con Docker Compose y aplicar buenas prácticas de seguridad y producción.

## Contenido del Módulo

| # | Archivo | Tema Principal | Nivel |
|---|---------|---------------|-------|
| 01 | `01-fundamentos-docker.md` | Contenedores vs VMs, arquitectura, comandos básicos | Fundamental |
| 02 | `02-dockerfile.md` | Instrucciones, multi-stage builds, .dockerignore | Intermedio |
| 03 | `03-dockerizar-springboot.md` | Dockerfile para Spring Boot, Jib, Buildpacks, JVM tuning | Intermedio |
| 04 | `04-docker-compose.md` | docker-compose.yml, Spring Boot + PostgreSQL + Redis | Avanzado |
| 05 | `05-buenas-practicas.md` | Optimización, seguridad, producción | Avanzado |

## Arquitectura Docker para Java

```mermaid
graph TB
    subgraph "Desarrollo Local"
        DEV["Código Java"]
        MVN["Maven / Gradle"]
        JAR["JAR empaquetado"]
    end

    subgraph "Contenerización"
        DF["Dockerfile"]
        IMG["Docker Image"]
        CONT["Container en ejecución"]
    end

    subgraph "Orquestación"
        DC["Docker Compose"]
        APP["Spring Boot Container"]
        DB["PostgreSQL Container"]
        CACHE["Redis Container"]
    end

    subgraph "Registry"
        HUB["Docker Hub"]
        ECR["Amazon ECR"]
        GCR["Google GCR"]
    end

    DEV --> MVN --> JAR
    JAR --> DF --> IMG --> CONT
    IMG --> HUB
    IMG --> ECR
    IMG --> GCR

    DC --> APP
    DC --> DB
    DC --> CACHE

    style DF fill:#3498db,color:#fff
    style IMG fill:#27ae60,color:#fff
    style DC fill:#f39c12,color:#fff
```

## Prerrequisitos

- [x] Docker Desktop instalado y corriendo
- [x] Java 17+ instalado
- [x] Maven o Gradle configurado
- [x] Conocimientos de Spring Boot (módulos anteriores)
- [x] Terminal / línea de comandos básico

## Comandos de Referencia Rápida

```bash
# === Construcción ===
docker build -t mi-app:1.0 .                    # Construir imagen
docker build -t mi-app:1.0 -f Dockerfile.prod .  # Con Dockerfile específico

# === Ejecución ===
docker run -p 8080:8080 mi-app:1.0              # Ejecutar con mapeo de puertos
docker run -d --name app -p 8080:8080 mi-app:1.0 # En segundo plano

# === Docker Compose ===
docker compose up -d                             # Levantar todos los servicios
docker compose down                              # Detener y eliminar
docker compose logs -f app                       # Ver logs de un servicio
docker compose ps                                # Estado de los servicios

# === Gestión ===
docker ps                                        # Contenedores corriendo
docker images                                    # Imágenes locales
docker logs -f <container>                       # Seguir logs
docker exec -it <container> bash                 # Shell interactivo
docker system prune -a                           # Limpieza total
```

## Flujo de Aprendizaje

```mermaid
graph LR
    A["01 Fundamentos<br/>Docker"] --> B["02 Dockerfile"]
    B --> C["03 Dockerizar<br/>Spring Boot"]
    C --> D["04 Docker<br/>Compose"]
    D --> E["05 Buenas<br/>Prácticas"]

    style A fill:#3498db,color:#fff
    style C fill:#27ae60,color:#fff
    style E fill:#e74c3c,color:#fff
```

## Recursos Externos

- [Docker Documentation](https://docs.docker.com/)
- [Spring Boot Docker Guide](https://spring.io/guides/topicals/spring-boot-docker)
- [Docker Hub - Imágenes oficiales](https://hub.docker.com/)
- [Jib - Google Container Tools](https://github.com/GoogleContainerTools/jib)
- [Cloud Native Buildpacks](https://buildpacks.io/)
- [Docker Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)

---

> **Nota:** Este módulo se complementa con el Módulo 18: Kubernetes para el despliegue y orquestación en producción.
