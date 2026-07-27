# 01 - Fundamentos de Docker

## Tabla de Contenidos

- [Introducción](#introducción)
- [Contenedores vs Máquinas Virtuales](#contenedores-vs-máquinas-virtuales)
- [Arquitectura de Docker](#arquitectura-de-docker)
- [Instalación y Verificación](#instalación-y-verificación)
- [Conceptos Clave](#conceptos-clave)
- [Comandos Básicos de Imágenes](#comandos-básicos-de-imágenes)
- [Comandos Básicos de Contenedores](#comandos-básicos-de-contenedores)
- [Volúmenes y Persistencia](#volúmenes-y-persistencia)
- [Redes en Docker](#redes-en-docker)
- [Docker para Desarrolladores Java](#docker-para-desarrolladores-java)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

Docker es una plataforma de contenedorización que empaqueta aplicaciones con todas sus dependencias en unidades estandarizadas llamadas **contenedores**. Para los desarrolladores Java, Docker resuelve el clásico problema de "en mi máquina funciona" al garantizar que la aplicación se ejecuta de manera idéntica en desarrollo, testing, CI/CD y producción.

Un contenedor Docker incluye todo lo necesario para ejecutar una aplicación: el código, el runtime (JDK/JRE), las librerías del sistema, las variables de entorno y la configuración. Todo empaquetado en una imagen inmutable y portátil.

---

## Contenedores vs Máquinas Virtuales

```mermaid
graph TB
    subgraph "Máquinas Virtuales"
        HW1["Hardware Físico"]
        HOST_OS1["Sistema Operativo Host"]
        HV["Hypervisor<br/>(VMware, VirtualBox, Hyper-V)"]

        subgraph VM1["VM 1 (~2GB)"]
            OS1["SO Completo (Ubuntu)"]
            LIBS1["Librerías"]
            APP1["App Java + JDK"]
        end

        subgraph VM2["VM 2 (~2GB)"]
            OS2["SO Completo (CentOS)"]
            LIBS2["Librerías"]
            APP2["App Java + JDK"]
        end

        HW1 --> HOST_OS1 --> HV
        HV --> VM1
        HV --> VM2
    end

    subgraph "Contenedores Docker"
        HW2["Hardware Físico"]
        HOST_OS2["Sistema Operativo Host"]
        ENGINE["Docker Engine"]

        subgraph C1["Container 1 (~200MB)"]
            CLIBS1["Librerías mínimas"]
            CAPP1["App Java + JRE"]
        end

        subgraph C2["Container 2 (~200MB)"]
            CLIBS2["Librerías mínimas"]
            CAPP2["App Java + JRE"]
        end

        HW2 --> HOST_OS2 --> ENGINE
        ENGINE --> C1
        ENGINE --> C2
    end

    style HV fill:#e74c3c,color:#fff
    style ENGINE fill:#3498db,color:#fff
    style OS1 fill:#f39c12,color:#fff
    style OS2 fill:#f39c12,color:#fff
```

### Comparativa Detallada

| Característica | Máquinas Virtuales | Contenedores Docker |
|---------------|-------------------|---------------------|
| **Tamaño** | GBs (incluye SO completo) | MBs (solo dependencias necesarias) |
| **Tiempo de inicio** | Minutos | Segundos (o menos) |
| **Aislamiento** | Completo (hardware virtual) | A nivel de proceso (namespaces, cgroups) |
| **Sistema Operativo** | Cada VM tiene su SO completo | Comparten el kernel del host |
| **Consumo de recursos** | Alto (RAM, CPU, disco) | Bajo, mucho más eficiente |
| **Portabilidad** | Limitada (imágenes pesadas) | Alta (imágenes ligeras, Docker Hub) |
| **Densidad** | 5-20 VMs por servidor | Cientos de contenedores por servidor |
| **Rendimiento** | Overhead del hypervisor | Casi nativo |
| **Uso principal** | Aislar SO diferentes | Aislar aplicaciones y servicios |
| **Seguridad** | Aislamiento fuerte | Aislamiento más débil (comparten kernel) |

### Tecnologías del Kernel Linux que habilitan contenedores

| Tecnología | Función |
|-----------|---------|
| **Namespaces** | Aislamiento de procesos, red, sistema de archivos, usuarios |
| **cgroups** | Control de recursos (CPU, memoria, I/O) |
| **Union File Systems** | Sistema de archivos por capas (OverlayFS) |
| **chroot** | Cambiar el directorio raíz de un proceso |

---

## Arquitectura de Docker

```mermaid
graph TB
    subgraph "Cliente"
        CLI["Docker CLI<br/>docker build, run, push"]
        DESKTOP["Docker Desktop<br/>GUI"]
        API_CLIENT["REST API Client"]
    end

    subgraph "Docker Host"
        DAEMON["Docker Daemon (dockerd)"]

        subgraph "Objetos"
            IMAGES["Images<br/>(Plantillas inmutables)"]
            CONTAINERS["Containers<br/>(Instancias en ejecución)"]
            VOLUMES["Volumes<br/>(Almacenamiento persistente)"]
            NETWORKS["Networks<br/>(Redes virtuales)"]
        end
    end

    subgraph "Registry"
        HUB["Docker Hub"]
        PRIVATE["Registry Privado<br/>(ECR, GCR, Harbor)"]
    end

    CLI --> DAEMON
    DESKTOP --> DAEMON
    API_CLIENT --> DAEMON

    DAEMON --> IMAGES
    DAEMON --> CONTAINERS
    DAEMON --> VOLUMES
    DAEMON --> NETWORKS

    DAEMON <-->|push/pull| HUB
    DAEMON <-->|push/pull| PRIVATE

    style DAEMON fill:#3498db,color:#fff
    style HUB fill:#27ae60,color:#fff
```

### Componentes Principales

| Componente | Descripción | Ejemplo |
|-----------|-------------|---------|
| **Docker Client** | CLI para interactuar con Docker | `docker run`, `docker build` |
| **Docker Daemon** | Servicio que gestiona objetos Docker | Corre como `dockerd` |
| **Docker Registry** | Almacén de imágenes | Docker Hub, Amazon ECR |
| **Docker Image** | Plantilla inmutable por capas | `openjdk:17-slim`, `postgres:16` |
| **Docker Container** | Instancia ejecutable de una imagen | Un proceso aislado con su filesystem |
| **Docker Volume** | Almacenamiento persistente | Datos de BD que sobreviven al contenedor |
| **Docker Network** | Red virtual | Comunicación entre contenedores |

---

## Instalación y Verificación

```bash
# ============================================
# Verificar que Docker está instalado
# ============================================
docker --version
# Docker version 27.0.3, build 7d4bcd8

docker compose version
# Docker Compose version v2.28.1

# Verificar que el daemon está corriendo
docker info

# ============================================
# Test de funcionamiento: Hello World
# ============================================
docker run hello-world
# Descarga la imagen hello-world y ejecuta un contenedor
# Si funciona, Docker está correctamente instalado

# ============================================
# Verificar con Java
# ============================================
# Ejecutar Java dentro de un contenedor
docker run --rm openjdk:17-slim java -version
# openjdk version "17.0.x" ...

# Abrir un shell interactivo dentro de un contenedor con JDK
docker run --rm -it openjdk:17-slim bash
# Dentro del contenedor:
#   java -version
#   javac -version
#   exit
```

---

## Conceptos Clave

```mermaid
graph LR
    DF["Dockerfile<br/>(Receta/Plano)"] -->|"docker build"| IMG["Image<br/>(Plantilla inmutable)"]
    IMG -->|"docker run"| CONT["Container<br/>(Instancia ejecutable)"]
    IMG -->|"docker push"| REG["Registry<br/>(Almacén remoto)"]
    REG -->|"docker pull"| IMG2["Image<br/>(copia local)"]
    CONT -->|"docker commit"| IMG3["New Image<br/>(no recomendado)"]

    style DF fill:#e74c3c,color:#fff
    style IMG fill:#3498db,color:#fff
    style CONT fill:#27ae60,color:#fff
    style REG fill:#f39c12,color:#fff
```

| Concepto | Analogía Java | Descripción |
|----------|--------------|-------------|
| **Dockerfile** | Código fuente (.java) | Instrucciones para construir una imagen |
| **Image** | Archivo .class compilado | Paquete inmutable con código + dependencias |
| **Container** | Instancia de un objeto (new) | Proceso vivo creado a partir de una imagen |
| **Registry** | Maven Central / Artifactory | Repositorio remoto de imágenes |
| **Tag** | Versión en pom.xml | Etiqueta para identificar versiones (`1.0`, `latest`) |
| **Layer** | Dependencia transitiva | Cada instrucción del Dockerfile crea una capa cacheable |
| **Volume** | Archivo externo / BD | Datos persistentes fuera del ciclo de vida del contenedor |

### El Sistema de Capas

```mermaid
graph TB
    subgraph "Imagen: mi-app:1.0"
        L1["Capa 1: FROM openjdk:17-slim<br/>(~200MB, base OS + JRE)"]
        L2["Capa 2: COPY pom.xml<br/>(~5KB)"]
        L3["Capa 3: RUN mvn dependency:resolve<br/>(~100MB, dependencias)"]
        L4["Capa 4: COPY src/<br/>(~500KB, código fuente)"]
        L5["Capa 5: RUN mvn package<br/>(~50MB, JAR compilado)"]
    end

    L1 --> L2 --> L3 --> L4 --> L5

    subgraph "Cache"
        CACHE["Si una capa no cambia,<br/>Docker reutiliza la caché.<br/>Solo se reconstruyen las<br/>capas que cambiaron y<br/>las posteriores."]
    end

    style L1 fill:#3498db,color:#fff
    style L3 fill:#f39c12,color:#fff
    style L5 fill:#27ae60,color:#fff
```

---

## Comandos Básicos de Imágenes

```bash
# ============================================
# PULL: Descargar imagen desde el registry
# ============================================
docker pull postgres:16-alpine        # PostgreSQL 16 (versión Alpine, más ligera)
docker pull redis:7-alpine            # Redis 7
docker pull eclipse-temurin:17-jre    # Eclipse Temurin JRE 17 (recomendado para Java)
docker pull nginx:alpine              # Nginx ligero

# ============================================
# IMAGES: Listar imágenes locales
# ============================================
docker images
docker image ls

# Ejemplo de salida:
# REPOSITORY          TAG           IMAGE ID       CREATED       SIZE
# postgres            16-alpine     abc123def456   2 days ago    238MB
# eclipse-temurin     17-jre        789ghi012jkl   1 week ago    280MB
# mi-app              1.0           mno345pqr678   5 min ago     320MB

# Filtrar imágenes
docker images --filter "dangling=true"    # Imágenes huérfanas (<none>)
docker images postgres                     # Solo imágenes de postgres

# ============================================
# SEARCH: Buscar imágenes en Docker Hub
# ============================================
docker search postgres
docker search --filter is-official=true java
docker search --filter stars=100 spring

# ============================================
# TAG: Etiquetar imágenes
# ============================================
docker tag mi-app:1.0 miusuario/mi-app:1.0
docker tag mi-app:1.0 miusuario/mi-app:latest
docker tag mi-app:1.0 registry.ejemplo.com/mi-app:1.0

# ============================================
# PUSH / PULL: Subir y descargar
# ============================================
docker login                              # Autenticarse en Docker Hub
docker push miusuario/mi-app:1.0         # Subir imagen
docker pull miusuario/mi-app:1.0         # Descargar imagen

# Login en registry privado
docker login registry.ejemplo.com

# ============================================
# HISTORY: Ver capas de una imagen
# ============================================
docker history eclipse-temurin:17-jre
# Muestra cada capa, su tamaño y el comando que la creó

# ============================================
# INSPECT: Información detallada
# ============================================
docker image inspect postgres:16-alpine
# Retorna JSON con toda la metadata de la imagen

# ============================================
# SAVE / LOAD: Exportar/importar como archivo
# ============================================
docker save mi-app:1.0 -o mi-app.tar     # Exportar a archivo
docker load -i mi-app.tar                 # Importar desde archivo
# Útil para transferir imágenes sin registry

# ============================================
# LIMPIEZA
# ============================================
docker rmi postgres:16-alpine             # Eliminar una imagen
docker image prune                        # Eliminar imágenes huérfanas (dangling)
docker image prune -a                     # Eliminar TODAS las no utilizadas
docker system prune -a --volumes          # Limpieza total del sistema
```

---

## Comandos Básicos de Contenedores

### Ciclo de Vida

```mermaid
stateDiagram-v2
    [*] --> Created: docker create
    Created --> Running: docker start
    Running --> Paused: docker pause
    Paused --> Running: docker unpause
    Running --> Stopped: docker stop / SIGTERM
    Running --> Dead: docker kill / SIGKILL
    Stopped --> Running: docker start
    Stopped --> Removed: docker rm
    Dead --> Removed: docker rm
    Removed --> [*]
```

```bash
# ============================================
# RUN: Crear y ejecutar un contenedor
# ============================================
# Forma básica
docker run nginx

# Con opciones típicas para una BD
docker run \
  --name mi-postgres \
  -d \
  -p 5432:5432 \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=miapp \
  -v pgdata:/var/lib/postgresql/data \
  --restart unless-stopped \
  postgres:16-alpine

# Desglose de flags:
#   --name mi-postgres           Nombre del contenedor
#   -d                           Detached: ejecutar en segundo plano
#   -p 5432:5432                 Mapeo de puertos HOST:CONTAINER
#   -e POSTGRES_PASSWORD=secret  Variables de entorno
#   -v pgdata:/data              Montar volumen para persistencia
#   --restart unless-stopped     Política de reinicio

# Ejecutar contenedor interactivo y eliminarlo al salir
docker run -it --rm openjdk:17-slim bash
#   -it     Interactivo con terminal
#   --rm    Eliminar contenedor al salir

# Limitar recursos
docker run -d \
  --name mi-app \
  --memory=512m \
  --cpus=1.5 \
  -p 8080:8080 \
  mi-app:1.0

# ============================================
# GESTIÓN DE CONTENEDORES
# ============================================
docker ps                     # Contenedores corriendo
docker ps -a                  # Todos (incluso detenidos)
docker ps -q                  # Solo IDs (útil para scripts)
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

docker start mi-postgres      # Iniciar contenedor detenido
docker stop mi-postgres       # Detener (envía SIGTERM, espera 10s, luego SIGKILL)
docker restart mi-postgres    # Reiniciar
docker kill mi-postgres       # Matar inmediatamente (SIGKILL)
docker pause mi-postgres      # Pausar (congela procesos)
docker unpause mi-postgres    # Reanudar

docker rm mi-postgres         # Eliminar contenedor detenido
docker rm -f mi-postgres      # Forzar eliminación (incluso corriendo)
docker container prune        # Eliminar todos los contenedores detenidos

# ============================================
# INSPECCIONAR Y DEPURAR
# ============================================
docker logs mi-postgres           # Ver todos los logs
docker logs -f mi-postgres        # Seguir logs en tiempo real (tail -f)
docker logs --tail 100 mi-postgres # Últimas 100 líneas
docker logs --since 1h mi-postgres # Logs de la última hora

docker inspect mi-postgres        # Información detallada en JSON
docker inspect --format '{{.State.Status}}' mi-postgres  # Campo específico

docker stats                      # Uso de recursos en tiempo real (CPU, RAM, I/O)
docker stats mi-postgres          # Stats de un contenedor específico

docker top mi-postgres            # Procesos dentro del contenedor

# ============================================
# EXEC: Ejecutar comandos dentro de un contenedor
# ============================================
docker exec -it mi-postgres bash                    # Abrir shell
docker exec -it mi-postgres psql -U admin -d miapp # Conectar a PostgreSQL
docker exec mi-postgres cat /etc/os-release         # Ejecutar un comando

# ============================================
# COPY: Copiar archivos
# ============================================
docker cp script.sql mi-postgres:/tmp/              # Host -> Container
docker cp mi-postgres:/var/log/postgresql/ ./logs/   # Container -> Host

# ============================================
# RENAME: Renombrar contenedor
# ============================================
docker rename mi-postgres postgres-prod
```

---

## Volúmenes y Persistencia

Los contenedores son **efímeros**: cuando se eliminan, todos sus datos internos desaparecen. Los volúmenes resuelven este problema proporcionando almacenamiento persistente fuera del ciclo de vida del contenedor.

```mermaid
graph TB
    subgraph "Tipos de Montaje"
        direction LR
        VOL["Docker Volume<br/>(Recomendado)"]
        BIND["Bind Mount<br/>(Desarrollo)"]
        TMPFS["tmpfs Mount<br/>(Temporal, solo RAM)"]
    end

    subgraph "Ubicación"
        DOCKER_DIR["/var/lib/docker/volumes/<br/>(Gestionado por Docker)"]
        HOST_DIR["/home/user/proyecto/<br/>(Directorio del host)"]
        RAM_DIR["Memoria RAM<br/>(No persiste)"]
    end

    VOL --> DOCKER_DIR
    BIND --> HOST_DIR
    TMPFS --> RAM_DIR

    style VOL fill:#27ae60,color:#fff
    style BIND fill:#3498db,color:#fff
    style TMPFS fill:#f39c12,color:#fff
```

| Tipo | Cuándo usar | Ejemplo |
|------|------------|---------|
| **Volume** | Datos que deben persistir (BD, archivos) | `docker run -v pgdata:/var/lib/postgresql/data` |
| **Bind Mount** | Desarrollo (compartir código fuente) | `docker run -v $(pwd)/src:/app/src` |
| **tmpfs** | Datos temporales sensibles (tokens) | `docker run --tmpfs /tmp` |

```bash
# ============================================
# Volúmenes Docker (Recomendado para producción)
# ============================================
docker volume create pgdata              # Crear volumen
docker volume ls                          # Listar volúmenes
docker volume inspect pgdata             # Información detallada

# Usar un volumen con un contenedor
docker run -d \
  --name mi-postgres \
  -v pgdata:/var/lib/postgresql/data \
  postgres:16-alpine

# Eliminar y recrear el contenedor - los datos persisten en el volumen
docker rm -f mi-postgres
docker run -d \
  --name mi-postgres-nuevo \
  -v pgdata:/var/lib/postgresql/data \
  postgres:16-alpine
# Los datos de la BD siguen ahí porque están en el volumen

# Limpieza de volúmenes
docker volume rm pgdata                  # Eliminar un volumen
docker volume prune                      # Eliminar volúmenes huérfanos

# ============================================
# Bind Mounts (Recomendado para desarrollo)
# ============================================
# Montar directorio del host en el contenedor
docker run -d \
  -v /home/user/config:/app/config:ro \
  mi-app:1.0
# :ro = read-only (el contenedor no puede modificar el host)

# En desarrollo: montar código fuente para hot-reload
docker run -d \
  -v $(pwd)/src:/app/src \
  -v $(pwd)/pom.xml:/app/pom.xml \
  mi-app:dev
```

---

## Redes en Docker

Docker proporciona redes virtuales para la comunicación entre contenedores. Cuando dos contenedores están en la misma red, pueden comunicarse usando el **nombre del contenedor** como hostname.

```mermaid
graph TB
    subgraph "Red Docker: mi-red (bridge)"
        APP["mi-app<br/>172.18.0.3<br/>Puerto: 8080"]
        PG["mi-postgres<br/>172.18.0.2<br/>Puerto: 5432"]
        REDIS["mi-redis<br/>172.18.0.4<br/>Puerto: 6379"]
    end

    APP -->|"jdbc:postgresql://mi-postgres:5432/miapp"| PG
    APP -->|"redis://mi-redis:6379"| REDIS

    HOST["Host<br/>localhost"] -->|"localhost:8080"| APP
    HOST -.->|"No expuesto"| PG
    HOST -.->|"No expuesto"| REDIS

    style APP fill:#27ae60,color:#fff
    style PG fill:#3498db,color:#fff
    style REDIS fill:#e74c3c,color:#fff
```

```bash
# ============================================
# Gestión de Redes
# ============================================
docker network ls                         # Listar redes
docker network create mi-red             # Crear red personalizada
docker network inspect mi-red            # Información detallada

# Ejecutar contenedores en la misma red
docker run -d --name mi-postgres --network mi-red \
  -e POSTGRES_PASSWORD=secret \
  postgres:16-alpine

docker run -d --name mi-redis --network mi-red \
  redis:7-alpine

docker run -d --name mi-app --network mi-red \
  -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://mi-postgres:5432/postgres \
  -e SPRING_REDIS_HOST=mi-redis \
  mi-app:1.0

# Docker resuelve automáticamente "mi-postgres" a 172.18.0.2
# No se necesita IP, solo el nombre del contenedor

# Conectar contenedor existente a otra red
docker network connect mi-red mi-contenedor
docker network disconnect mi-red mi-contenedor

# Eliminar red
docker network rm mi-red
```

### Tipos de Redes Docker

| Tipo | Descripción | Caso de Uso |
|------|-------------|-------------|
| **bridge** | Red privada por defecto en un host | Comunicación entre contenedores locales |
| **host** | Sin aislamiento de red (usa la red del host) | Rendimiento máximo, sin aislamiento |
| **none** | Sin red | Contenedores completamente aislados |
| **overlay** | Red entre múltiples hosts Docker | Docker Swarm, Kubernetes |

---

## Docker para Desarrolladores Java

### Imágenes Base Recomendadas para Java

| Imagen | Tamaño | Uso |
|--------|--------|-----|
| `eclipse-temurin:17-jre-alpine` | ~110MB | Producción (solo JRE, Alpine Linux) |
| `eclipse-temurin:17-jdk-alpine` | ~240MB | Desarrollo (incluye compilador) |
| `eclipse-temurin:17-jre` | ~270MB | Producción (Ubuntu base) |
| `amazoncorretto:17-alpine` | ~200MB | AWS (Amazon Corretto) |
| `openjdk:17-slim` | ~400MB | General (Debian slim) |

```bash
# Ejecutar una aplicación Java directamente en un contenedor
docker run --rm -v $(pwd):/app -w /app eclipse-temurin:17-jdk javac Main.java
docker run --rm -v $(pwd):/app -w /app eclipse-temurin:17-jre java Main

# Ejecutar un JAR de Spring Boot
docker run --rm \
  -v $(pwd)/target:/app \
  -p 8080:8080 \
  eclipse-temurin:17-jre \
  java -jar /app/mi-app.jar
```

---

## Ejercicios

### Ejercicio 1: Primer Contenedor PostgreSQL
Descarga y ejecuta PostgreSQL 16 con un volumen para persistencia. Conecta con `psql` desde dentro del contenedor, crea una tabla e inserta datos. Detén el contenedor, elimínalo, recréalo con el mismo volumen y verifica que los datos persisten.

### Ejercicio 2: Red entre Contenedores
Crea una red `app-network`. Levanta PostgreSQL y Redis en esa red. Desde un contenedor con OpenJDK, verifica la conectividad haciendo ping a ambos servicios por nombre.

### Ejercicio 3: Limitar Recursos
Ejecuta un contenedor Java con `--memory=256m --cpus=0.5`. Crea un programa Java que intente consumir más de 256MB de memoria y observa el comportamiento (OOM Kill).

### Ejercicio 4: Explorar Imágenes
Compara el tamaño de `eclipse-temurin:17-jdk`, `eclipse-temurin:17-jre`, `eclipse-temurin:17-jre-alpine` y `openjdk:17-slim`. Usa `docker images` y `docker history` para analizar las capas.

### Ejercicio 5: Script de Entorno Completo
Escribe un script bash que levante PostgreSQL, Redis y un contenedor con OpenJDK en la misma red, con variables de entorno configuradas y volúmenes para persistencia.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Cuál es la diferencia entre un contenedor y una imagen?**
R: Una imagen es una plantilla inmutable (como una clase Java). Un contenedor es una instancia en ejecución de esa imagen (como un objeto creado con `new`). Puedes crear múltiples contenedores a partir de la misma imagen, cada uno con su propio estado.

**P: ¿Los contenedores Docker son máquinas virtuales?**
R: No. Los contenedores comparten el kernel del sistema operativo host y usan namespaces y cgroups del kernel Linux para el aislamiento. Las VMs virtualizan el hardware completo e incluyen un SO completo. Los contenedores son más ligeros, rápidos y eficientes.

**P: ¿Qué pasa con los datos cuando un contenedor se elimina?**
R: Se pierden permanentemente, a menos que se use un volumen (`-v`) o bind mount para almacenar los datos fuera del filesystem del contenedor.

**P: ¿Por qué usar Alpine en las imágenes?**
R: Alpine Linux es una distribución minimalista (~5MB). Las imágenes basadas en Alpine son significativamente más pequeñas (ej: `eclipse-temurin:17-jre-alpine` ~110MB vs `eclipse-temurin:17-jre` ~270MB), lo que reduce tiempos de descarga y superficie de ataque.

**P: ¿Puedo ejecutar contenedores Windows en Linux?**
R: No directamente. Los contenedores Linux requieren un host Linux (o Docker Desktop con una VM Linux). Los contenedores Windows requieren un host Windows. No son intercambiables porque comparten el kernel del host.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Decir que Docker es una máquina virtual | Docker usa contenedores que comparten el kernel del host |
| Confundir imagen con contenedor | La imagen es la plantilla inmutable; el contenedor es la instancia |
| No saber que `-p 8080:80` es Host:Container | El primer puerto es del host, el segundo del contenedor |
| Pensar que los datos persisten sin volúmenes | Los contenedores son efímeros por diseño |
| No conocer el sistema de capas | Las capas son fundamentales para entender el caché y la optimización |
| Decir que Docker solo sirve para producción | Docker se usa en desarrollo, testing, CI/CD y producción |

### Checklist de Fundamentos Docker

- [ ] Entiendo la diferencia entre contenedores y máquinas virtuales
- [ ] Conozco la arquitectura de Docker (Client, Daemon, Registry)
- [ ] Sé ejecutar contenedores con `docker run` y todas sus flags
- [ ] Puedo mapear puertos, variables de entorno y volúmenes
- [ ] Conozco los comandos de gestión (ps, logs, exec, inspect, stats)
- [ ] Entiendo la diferencia entre volúmenes y bind mounts
- [ ] Puedo crear redes y comunicar contenedores por nombre
- [ ] Sé buscar, descargar y gestionar imágenes
- [ ] Entiendo el sistema de capas y el caché
- [ ] Conozco las imágenes base recomendadas para Java

---

> **Siguiente:** [02 - Dockerfile](./02-dockerfile.md) - Aprende a crear tus propias imágenes Docker con Dockerfile.
