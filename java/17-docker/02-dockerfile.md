# 02 - Dockerfile: Construcción de Imágenes Docker

## Tabla de Contenidos

- [Introducción](#introducción)
- [Instrucciones del Dockerfile](#instrucciones-del-dockerfile)
- [FROM: Imagen Base](#from-imagen-base)
- [COPY y ADD](#copy-y-add)
- [RUN: Ejecutar Comandos](#run-ejecutar-comandos)
- [CMD y ENTRYPOINT](#cmd-y-entrypoint)
- [ENV, ARG y EXPOSE](#env-arg-y-expose)
- [WORKDIR, USER y LABEL](#workdir-user-y-label)
- [HEALTHCHECK](#healthcheck)
- [Multi-Stage Builds](#multi-stage-builds)
- [.dockerignore](#dockerignore)
- [Optimización de Capas y Caché](#optimización-de-capas-y-caché)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

Un Dockerfile es un archivo de texto con instrucciones para construir una imagen Docker. Cada instrucción crea una nueva capa en la imagen. Docker cachea estas capas, por lo que el orden de las instrucciones afecta significativamente los tiempos de construcción.

```mermaid
graph LR
    DF["Dockerfile"] -->|"docker build"| IMG["Docker Image"]
    IMG -->|"docker run"| CONT["Container"]

    subgraph "Capas de la imagen"
        L1["FROM base"]
        L2["RUN install"]
        L3["COPY source"]
        L4["RUN build"]
        L5["CMD run"]
    end

    IMG --> L1 --> L2 --> L3 --> L4 --> L5

    style DF fill:#e74c3c,color:#fff
    style IMG fill:#3498db,color:#fff
    style CONT fill:#27ae60,color:#fff
```

---

## Instrucciones del Dockerfile

### Tabla de Referencia Completa

| Instrucción | Propósito | Ejemplo |
|------------|----------|---------|
| `FROM` | Imagen base | `FROM eclipse-temurin:17-jre-alpine` |
| `COPY` | Copiar archivos del host | `COPY target/*.jar app.jar` |
| `ADD` | Copiar + descomprimir + URLs | `ADD app.tar.gz /opt/` |
| `RUN` | Ejecutar comandos en build time | `RUN apt-get update && apt-get install -y curl` |
| `CMD` | Comando por defecto al ejecutar | `CMD ["java", "-jar", "app.jar"]` |
| `ENTRYPOINT` | Punto de entrada fijo | `ENTRYPOINT ["java", "-jar"]` |
| `ENV` | Variable de entorno | `ENV JAVA_OPTS="-Xms256m"` |
| `ARG` | Argumento de build time | `ARG JAR_FILE=app.jar` |
| `EXPOSE` | Documentar puerto | `EXPOSE 8080` |
| `WORKDIR` | Directorio de trabajo | `WORKDIR /app` |
| `USER` | Usuario para ejecutar | `USER 1001` |
| `VOLUME` | Punto de montaje | `VOLUME /data` |
| `LABEL` | Metadata de la imagen | `LABEL version="1.0"` |
| `HEALTHCHECK` | Verificación de salud | `HEALTHCHECK CMD curl -f http://localhost:8080/health` |
| `STOPSIGNAL` | Señal de parada | `STOPSIGNAL SIGTERM` |

---

## FROM: Imagen Base

```dockerfile
# ============================================
# FROM establece la imagen base
# Toda imagen Docker parte de una imagen base
# ============================================

# Imagen oficial de Eclipse Temurin (recomendada para Java)
FROM eclipse-temurin:17-jre-alpine

# Con tag específico (SIEMPRE usar tag específico, NUNCA :latest en producción)
FROM eclipse-temurin:17.0.10_7-jre-alpine

# Amazon Corretto (para entornos AWS)
FROM amazoncorretto:17-alpine

# Multi-stage: nombrar etapas con AS
FROM eclipse-temurin:17-jdk-alpine AS builder
# ... instrucciones de construcción ...

FROM eclipse-temurin:17-jre-alpine AS runtime
# ... instrucciones de runtime ...

# Imagen "scratch" (vacía, para binarios nativos)
FROM scratch
```

### Elegir la Imagen Base Correcta

| Imagen | Tamaño Base | JDK/JRE | SO | Uso |
|--------|------------|---------|-----|-----|
| `eclipse-temurin:17-jre-alpine` | ~110MB | JRE 17 | Alpine | Producción (ligera) |
| `eclipse-temurin:17-jdk-alpine` | ~240MB | JDK 17 | Alpine | Build stage |
| `eclipse-temurin:17-jre` | ~270MB | JRE 17 | Ubuntu | Producción (compatible) |
| `amazoncorretto:17-alpine` | ~200MB | JDK 17 | Alpine | Producción en AWS |
| `openjdk:17-slim` | ~400MB | JDK 17 | Debian | General, no recomendado |

---

## COPY y ADD

```dockerfile
# ============================================
# COPY: Copiar archivos del contexto de build al contenedor
# ============================================

# Copiar un archivo
COPY target/mi-app.jar /app/app.jar

# Copiar un directorio completo
COPY config/ /app/config/

# Copiar con wildcard
COPY target/*.jar /app/

# Copiar y cambiar propietario (--chown)
COPY --chown=1001:1001 target/mi-app.jar /app/app.jar

# Copiar desde otra etapa del multi-stage build
COPY --from=builder /app/target/*.jar /app/app.jar

# ============================================
# ADD: Similar a COPY pero con funcionalidades extra
# - Puede descomprimir archivos .tar automáticamente
# - Puede descargar archivos desde URLs
# ============================================

# Descomprime automáticamente el tar
ADD app.tar.gz /opt/

# Descargar desde URL (NO RECOMENDADO - usar RUN curl en su lugar)
ADD https://example.com/file.txt /app/

# ============================================
# REGLA: Usar COPY siempre, ADD solo si necesitas descomprimir
# ============================================
```

---

## RUN: Ejecutar Comandos

```dockerfile
# ============================================
# RUN ejecuta comandos durante la construcción de la imagen
# Cada RUN crea una nueva capa
# ============================================

# Shell form (ejecuta con /bin/sh -c)
RUN apt-get update && apt-get install -y curl

# Exec form (ejecuta directamente, sin shell)
RUN ["apt-get", "update"]

# ============================================
# BUENA PRÁCTICA: Combinar comandos con && para reducir capas
# ============================================

# MAL: Cada RUN crea una capa separada (3 capas)
RUN apt-get update
RUN apt-get install -y curl wget
RUN rm -rf /var/lib/apt/lists/*

# BIEN: Un solo RUN con múltiples comandos (1 capa)
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        curl \
        wget \
    && rm -rf /var/lib/apt/lists/*

# ============================================
# Para Java: Construir el proyecto
# ============================================
RUN ./mvnw package -DskipTests

# Con caché de dependencias Maven
COPY pom.xml .
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests -o
```

---

## CMD y ENTRYPOINT

```dockerfile
# ============================================
# CMD: Comando por defecto al ejecutar el contenedor
# Se puede sobrescribir con docker run <imagen> <comando>
# ============================================

# Exec form (RECOMENDADO - ejecuta como PID 1)
CMD ["java", "-jar", "app.jar"]

# Shell form (ejecuta con /bin/sh -c, NO recibe señales correctamente)
CMD java -jar app.jar

# ============================================
# ENTRYPOINT: Punto de entrada fijo del contenedor
# NO se sobrescribe fácilmente con docker run
# ============================================

# Exec form (RECOMENDADO)
ENTRYPOINT ["java", "-jar"]

# ============================================
# ENTRYPOINT + CMD: Combinación poderosa
# ENTRYPOINT define el ejecutable fijo
# CMD define los argumentos por defecto (sobrescribibles)
# ============================================
ENTRYPOINT ["java"]
CMD ["-jar", "app.jar"]

# docker run mi-app                    -> java -jar app.jar
# docker run mi-app -version           -> java -version (CMD sobrescrito)

# ============================================
# Patrón recomendado para Spring Boot
# ============================================
ENTRYPOINT ["java", \
    "-XX:+UseContainerSupport", \
    "-XX:MaxRAMPercentage=75.0", \
    "-jar", "app.jar"]
# Los flags JVM son fijos, no se pueden sobrescribir
```

### Diferencia entre CMD y ENTRYPOINT

| Característica | CMD | ENTRYPOINT |
|---------------|-----|-----------|
| **Propósito** | Comando/argumentos por defecto | Ejecutable fijo del contenedor |
| **Sobrescribible** | Sí, con `docker run <img> <cmd>` | Solo con `--entrypoint` |
| **Combinación** | CMD provee args a ENTRYPOINT | ENTRYPOINT define el ejecutable |
| **Solo puede haber** | Uno (el último gana) | Uno (el último gana) |
| **Uso típico** | Argumentos por defecto | Ejecutable principal |

---

## ENV, ARG y EXPOSE

```dockerfile
# ============================================
# ENV: Variables de entorno (persisten en el contenedor)
# ============================================
ENV JAVA_HOME=/opt/java/openjdk
ENV APP_HOME=/app
ENV SPRING_PROFILES_ACTIVE=production
ENV JAVA_OPTS="-Xms256m -Xmx512m"

# Usar variable de entorno en instrucciones
WORKDIR ${APP_HOME}
RUN echo "Java home: ${JAVA_HOME}"

# ============================================
# ARG: Argumentos de build time (NO persisten en el contenedor)
# Se pasan con docker build --build-arg
# ============================================
ARG JAR_FILE=target/*.jar
ARG APP_VERSION=1.0.0

COPY ${JAR_FILE} app.jar
LABEL version=${APP_VERSION}

# Uso:
# docker build --build-arg JAR_FILE=target/mi-app-2.0.jar .
# docker build --build-arg APP_VERSION=2.0.0 .

# ============================================
# EXPOSE: Documentar qué puertos usa el contenedor
# NO publica el puerto, solo lo documenta
# Para publicar: docker run -p 8080:8080
# ============================================
EXPOSE 8080
EXPOSE 8443
EXPOSE 5005  # Puerto de debug JVM
```

### Diferencia entre ENV y ARG

| Característica | ENV | ARG |
|---------------|-----|-----|
| **Disponible en** | Build + Runtime | Solo Build |
| **Persiste en contenedor** | Sí | No |
| **Sobrescribible en run** | `docker run -e VAR=val` | N/A |
| **Sobrescribible en build** | N/A | `docker build --build-arg` |
| **Visible en inspect** | Sí | No |
| **Uso típico** | Configuración de la app | Versiones, paths en build |

---

## WORKDIR, USER y LABEL

```dockerfile
# ============================================
# WORKDIR: Establecer directorio de trabajo
# Afecta a RUN, CMD, ENTRYPOINT, COPY, ADD
# ============================================
WORKDIR /app
# Equivalente a: RUN mkdir -p /app && cd /app
# Si no existe, lo crea automáticamente

# ============================================
# USER: Ejecutar como usuario no-root (SEGURIDAD)
# ============================================
# Crear usuario y grupo sin privilegios
RUN addgroup --system --gid 1001 appgroup && \
    adduser --system --uid 1001 --ingroup appgroup appuser

# Cambiar propietario de archivos
COPY --chown=appuser:appgroup target/*.jar app.jar

# Ejecutar como usuario no-root
USER appuser
# A partir de aquí, todo se ejecuta como appuser

# Alternativa: usar UID directamente
USER 1001

# ============================================
# LABEL: Metadata de la imagen
# ============================================
LABEL maintainer="equipo@empresa.com"
LABEL version="1.0.0"
LABEL description="API REST de usuarios"
LABEL org.opencontainers.image.source="https://github.com/empresa/api"
LABEL org.opencontainers.image.created="2024-01-15"
```

---

## HEALTHCHECK

```dockerfile
# ============================================
# HEALTHCHECK: Verificar que el contenedor está sano
# Docker marca el contenedor como healthy/unhealthy
# ============================================

# Para una aplicación Spring Boot con Actuator
HEALTHCHECK --interval=30s \
            --timeout=10s \
            --start-period=60s \
            --retries=3 \
    CMD curl -f http://localhost:8080/actuator/health || exit 1

# Desglose de opciones:
#   --interval=30s      Cada 30 segundos verificar
#   --timeout=10s       Si el check tarda más de 10s, falla
#   --start-period=60s  Esperar 60s antes del primer check (startup de Spring Boot)
#   --retries=3         Después de 3 fallos consecutivos, marcar como unhealthy

# Alternativa sin curl (usando wget, disponible en Alpine)
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD wget -qO- http://localhost:8080/actuator/health || exit 1

# Deshabilitar healthcheck heredado
HEALTHCHECK NONE
```

---

## Multi-Stage Builds

Los multi-stage builds permiten usar múltiples instrucciones `FROM` en un solo Dockerfile. El resultado final solo contiene la última etapa, reduciendo drásticamente el tamaño de la imagen.

```mermaid
graph TB
    subgraph "Stage 1: Builder (~800MB)"
        B_FROM["FROM eclipse-temurin:17-jdk-alpine AS builder"]
        B_COPY["COPY código fuente"]
        B_RUN["RUN mvn package<br/>(compila, descarga dependencias)"]
        B_JAR["Produce: target/app.jar"]
    end

    subgraph "Stage 2: Runtime (~150MB)"
        R_FROM["FROM eclipse-temurin:17-jre-alpine"]
        R_COPY["COPY --from=builder app.jar"]
        R_CMD["CMD java -jar app.jar"]
    end

    B_JAR -->|"Solo copia el JAR"| R_COPY

    subgraph "Resultado"
        FINAL["Imagen Final: ~150MB<br/>(solo JRE + JAR, sin JDK ni Maven)"]
    end

    R_CMD --> FINAL

    style B_FROM fill:#e74c3c,color:#fff
    style R_FROM fill:#27ae60,color:#fff
    style FINAL fill:#3498db,color:#fff
```

```dockerfile
# ============================================
# STAGE 1: Compilar la aplicación
# Esta etapa tiene JDK + Maven + código fuente + dependencias
# Pero NO se incluye en la imagen final
# ============================================
FROM eclipse-temurin:17-jdk-alpine AS builder

WORKDIR /build

# Copiar archivos de configuración de Maven primero (para cache de dependencias)
COPY pom.xml .
COPY .mvn/ .mvn/
COPY mvnw .
RUN chmod +x mvnw

# Descargar dependencias (esta capa se cachea si pom.xml no cambia)
RUN ./mvnw dependency:go-offline -B

# Copiar código fuente (cambia frecuentemente, rompe cache aquí)
COPY src/ src/

# Compilar el JAR
RUN ./mvnw package -DskipTests -B

# ============================================
# STAGE 2: Imagen de producción
# Solo contiene JRE + JAR (mucho más pequeña)
# ============================================
FROM eclipse-temurin:17-jre-alpine AS runtime

# Crear usuario no-root para seguridad
RUN addgroup --system --gid 1001 spring && \
    adduser --system --uid 1001 --ingroup spring spring

WORKDIR /app

# Copiar SOLO el JAR desde la etapa builder
COPY --from=builder --chown=spring:spring /build/target/*.jar app.jar

# Ejecutar como usuario no-root
USER spring

# Documentar el puerto
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD wget -qO- http://localhost:8080/actuator/health || exit 1

# Comando de ejecución con flags JVM optimizados para contenedores
ENTRYPOINT ["java", \
    "-XX:+UseContainerSupport", \
    "-XX:MaxRAMPercentage=75.0", \
    "-Djava.security.egd=file:/dev/./urandom", \
    "-jar", "app.jar"]
```

### Comparativa de Tamaños

| Enfoque | Tamaño | Contenido |
|---------|--------|-----------|
| Sin multi-stage (JDK) | ~800MB | JDK + Maven + dependencias + código + JAR |
| Multi-stage (JRE) | ~280MB | JRE + JAR |
| Multi-stage (JRE Alpine) | ~150MB | JRE Alpine + JAR |
| Con jlink (JRE custom) | ~100MB | JRE mínimo + JAR |

---

## .dockerignore

El archivo `.dockerignore` excluye archivos del contexto de build, reduciendo el tamaño del contexto y acelerando la construcción.

```text
# .dockerignore - Archivos excluidos del contexto de build

# === Directorios de IDE ===
.idea/
.vscode/
*.iml

# === Directorios de build ===
target/
build/
out/
bin/

# === Control de versiones ===
.git/
.gitignore

# === Docker (evitar recursión) ===
Dockerfile*
docker-compose*.yml
.dockerignore

# === Documentación ===
README.md
docs/
*.md

# === Archivos temporales ===
*.log
*.tmp
*.swp
*~

# === Node.js (si hay frontend) ===
node_modules/
npm-debug.log

# === Archivos de entorno ===
.env
.env.local
.env.*.local

# === Tests ===
src/test/

# === Excepciones (incluir algo excluido)
!target/*.jar
```

---

## Optimización de Capas y Caché

```dockerfile
# ============================================
# MAL: El orden de instrucciones rompe el caché frecuentemente
# ============================================

FROM eclipse-temurin:17-jdk-alpine
WORKDIR /app
# Si cualquier archivo del código cambia, se invalida todo el caché
COPY . .
RUN ./mvnw package -DskipTests

# ============================================
# BIEN: Ordenar de menos a más volátil
# ============================================

FROM eclipse-temurin:17-jdk-alpine
WORKDIR /app

# 1. Copiar archivos de configuración (cambian raramente)
COPY pom.xml .
COPY mvnw .
COPY .mvn/ .mvn/

# 2. Descargar dependencias (solo se re-ejecuta si pom.xml cambia)
RUN ./mvnw dependency:go-offline -B

# 3. Copiar código fuente (cambia frecuentemente)
COPY src/ src/

# 4. Compilar (se re-ejecuta cuando el código cambia)
RUN ./mvnw package -DskipTests -B
```

```mermaid
graph TB
    subgraph "Orden Óptimo de Instrucciones"
        I1["1. FROM (base, rara vez cambia)"]
        I2["2. RUN apt-get install (dependencias SO)"]
        I3["3. COPY pom.xml (dependencias Maven)"]
        I4["4. RUN mvn dependency:resolve (descargar deps)"]
        I5["5. COPY src/ (código fuente, cambia mucho)"]
        I6["6. RUN mvn package (compilar)"]
        I7["7. CMD (comando de ejecución)"]
    end

    I1 -->|"Rara vez cambia"| I2
    I2 -->|"Rara vez cambia"| I3
    I3 -->|"Cambia con nuevas deps"| I4
    I4 -->|"Cache roto aquí si pom.xml cambia"| I5
    I5 -->|"Cambia frecuentemente"| I6
    I6 --> I7

    style I1 fill:#27ae60,color:#fff
    style I2 fill:#27ae60,color:#fff
    style I3 fill:#f39c12,color:#fff
    style I5 fill:#e74c3c,color:#fff
```

### Reglas de Caché de Docker

1. Si una capa cambia, todas las capas posteriores se invalidan.
2. Poner las instrucciones que cambian menos arriba.
3. Poner las instrucciones que cambian más abajo.
4. Separar la descarga de dependencias de la copia del código fuente.

---

## Construir la Imagen

```bash
# Construir imagen básica
docker build -t mi-app:1.0 .

# Construir con Dockerfile específico
docker build -t mi-app:1.0 -f Dockerfile.prod .

# Construir con argumentos
docker build -t mi-app:1.0 \
  --build-arg JAR_FILE=target/api-2.0.jar \
  --build-arg APP_VERSION=2.0.0 \
  .

# Construir sin caché (reconstruir todo)
docker build --no-cache -t mi-app:1.0 .

# Construir con target (solo hasta una etapa específica)
docker build --target builder -t mi-app:builder .

# Ver el progreso detallado
docker build --progress=plain -t mi-app:1.0 .
```

---

## Ejercicios

### Ejercicio 1: Dockerfile Básico
Escribe un Dockerfile que copie un JAR de Spring Boot y lo ejecute. Usa `eclipse-temurin:17-jre-alpine` como base. Incluye WORKDIR, EXPOSE y HEALTHCHECK.

### Ejercicio 2: Multi-Stage Build
Convierte el Dockerfile del Ejercicio 1 en un multi-stage build que compile el proyecto desde el código fuente (stage 1 con JDK) y produzca una imagen ligera (stage 2 con JRE).

### Ejercicio 3: Optimización de Caché
Dado un Dockerfile que copia todo el proyecto de una vez (`COPY . .`), refactorízalo para separar las dependencias del código fuente y aprovechar el caché de Docker.

### Ejercicio 4: .dockerignore
Crea un `.dockerignore` completo para un proyecto Spring Boot que excluya IDE, build artifacts, git, docs y tests.

### Ejercicio 5: Seguridad
Modifica un Dockerfile para ejecutar como usuario no-root. Incluye un HEALTHCHECK, labels de metadata y el flag `--no-install-recommends` en las instalaciones de paquetes.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Cuál es la diferencia entre COPY y ADD?**
R: `COPY` simplemente copia archivos del host al contenedor. `ADD` tiene funcionalidades extra: puede descomprimir archivos tar automáticamente y descargar archivos desde URLs. La recomendación es usar siempre `COPY` a menos que necesites descomprimir tar.

**P: ¿Cuál es la diferencia entre CMD y ENTRYPOINT?**
R: `CMD` define el comando por defecto que se puede sobrescribir fácilmente. `ENTRYPOINT` define el ejecutable fijo del contenedor. Se combinan: ENTRYPOINT define el ejecutable y CMD define los argumentos por defecto.

**P: ¿Qué es un multi-stage build y por qué usarlo?**
R: Un multi-stage build usa múltiples instrucciones `FROM`. La primera etapa compila (con JDK + Maven), la segunda solo contiene el runtime (JRE + JAR). Reduce el tamaño de la imagen final de ~800MB a ~150MB.

**P: ¿Por qué ejecutar como usuario no-root?**
R: Por seguridad. Si un atacante compromete el contenedor, con usuario root tendría acceso total al filesystem del contenedor. Con usuario no-root, el daño es limitado.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Usar `FROM openjdk:latest` | Siempre especificar tag de versión; usar `eclipse-temurin` |
| No usar multi-stage builds | Reduce drásticamente el tamaño de la imagen |
| COPY de todo el proyecto antes de descargar dependencias | Rompe el caché en cada cambio de código |
| Ejecutar como root | Usar `USER 1001` o crear un usuario sin privilegios |
| No tener `.dockerignore` | El contexto de build es más grande y lento |
| Usar ADD cuando COPY es suficiente | ADD tiene comportamiento implícito (descomprime tar) |
| Shell form en CMD/ENTRYPOINT | Usar exec form para que el proceso reciba señales correctamente |

### Checklist de Dockerfile

- [ ] Usar imagen base con tag específico (nunca :latest)
- [ ] Usar multi-stage build para separar build y runtime
- [ ] Separar `COPY pom.xml` de `COPY src/` para aprovechar caché
- [ ] Ejecutar como usuario no-root
- [ ] Incluir `.dockerignore` completo
- [ ] Usar exec form en CMD/ENTRYPOINT
- [ ] Incluir HEALTHCHECK
- [ ] Agregar labels de metadata
- [ ] Combinar comandos RUN con `&&` para reducir capas
- [ ] Documentar puertos con EXPOSE

---

> **Siguiente:** [03 - Dockerizar Spring Boot](./03-dockerizar-springboot.md) - Dockerización específica para aplicaciones Spring Boot.
