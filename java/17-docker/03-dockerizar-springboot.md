# 03 - Dockerizar una Aplicación Spring Boot

## Tabla de Contenidos

- [Introducción](#introducción)
- [Dockerfile para Spring Boot](#dockerfile-para-spring-boot)
- [Dockerfile con Layers de Spring Boot](#dockerfile-con-layers-de-spring-boot)
- [Google Jib: Sin Dockerfile](#google-jib-sin-dockerfile)
- [Spring Boot Buildpacks](#spring-boot-buildpacks)
- [JVM Tuning para Contenedores](#jvm-tuning-para-contenedores)
- [Perfiles de Spring en Docker](#perfiles-de-spring-en-docker)
- [Debug Remoto en Docker](#debug-remoto-en-docker)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

Existen múltiples formas de contenerizar una aplicación Spring Boot. Cada enfoque tiene sus ventajas y desventajas. En esta sección cubrimos las cuatro estrategias principales.

```mermaid
graph TB
    SB["Spring Boot App"]

    DF["1. Dockerfile Manual<br/>Control total"]
    LAYERS["2. Spring Boot Layers<br/>Caché optimizado"]
    JIB["3. Google Jib<br/>Sin Dockerfile ni Docker"]
    BP["4. Buildpacks<br/>Zero-config"]

    SB --> DF
    SB --> LAYERS
    SB --> JIB
    SB --> BP

    style DF fill:#3498db,color:#fff
    style LAYERS fill:#27ae60,color:#fff
    style JIB fill:#f39c12,color:#fff
    style BP fill:#9b59b6,color:#fff
```

| Estrategia | Dockerfile | Docker | Ventaja | Desventaja |
|-----------|-----------|--------|---------|------------|
| **Dockerfile Manual** | Sí | Sí | Control total | Más trabajo manual |
| **Spring Boot Layers** | Sí | Sí | Caché de capas optimizado | Requiere configuración |
| **Google Jib** | No | No | Sin Docker en build | Menos flexible |
| **Buildpacks** | No | Sí | Zero-config | Imágenes más grandes |

---

## Dockerfile para Spring Boot

### Dockerfile Básico (Multi-Stage)

```dockerfile
# ============================================
# Stage 1: Compilar con Maven
# ============================================
FROM eclipse-temurin:17-jdk-alpine AS builder

WORKDIR /build

# Copiar archivos de Maven (para cachear dependencias)
COPY pom.xml .
COPY .mvn/ .mvn/
COPY mvnw .
RUN chmod +x mvnw

# Descargar dependencias (cacheado si pom.xml no cambia)
RUN ./mvnw dependency:go-offline -B

# Copiar código fuente
COPY src/ src/

# Compilar el JAR sin ejecutar tests
RUN ./mvnw package -DskipTests -B

# ============================================
# Stage 2: Runtime (solo JRE + JAR)
# ============================================
FROM eclipse-temurin:17-jre-alpine

# Metadata
LABEL maintainer="equipo@empresa.com"
LABEL description="API REST Spring Boot"

# Crear usuario no-root
RUN addgroup --system --gid 1001 spring && \
    adduser --system --uid 1001 --ingroup spring spring

WORKDIR /app

# Copiar el JAR desde el stage de build
COPY --from=builder --chown=spring:spring /build/target/*.jar app.jar

# Cambiar a usuario no-root
USER spring

# Documentar puerto
EXPOSE 8080

# Health check con Spring Boot Actuator
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD wget -qO- http://localhost:8080/actuator/health || exit 1

# Ejecutar con flags JVM optimizados para contenedores
ENTRYPOINT ["java", \
    "-XX:+UseContainerSupport", \
    "-XX:MaxRAMPercentage=75.0", \
    "-XX:InitialRAMPercentage=50.0", \
    "-Djava.security.egd=file:/dev/./urandom", \
    "-jar", "app.jar"]
```

### Dockerfile con Gradle

```dockerfile
# Stage 1: Build con Gradle
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /build

COPY build.gradle settings.gradle gradlew ./
COPY gradle/ gradle/
RUN chmod +x gradlew

# Cachear dependencias
RUN ./gradlew dependencies --no-daemon

COPY src/ src/
RUN ./gradlew bootJar --no-daemon -x test

# Stage 2: Runtime
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup --system --gid 1001 spring && \
    adduser --system --uid 1001 --ingroup spring spring

COPY --from=builder --chown=spring:spring /build/build/libs/*.jar app.jar

USER spring
EXPOSE 8080

ENTRYPOINT ["java", "-XX:+UseContainerSupport", "-XX:MaxRAMPercentage=75.0", "-jar", "app.jar"]
```

### Construir y Ejecutar

```bash
# Construir la imagen
docker build -t mi-api:1.0 .

# Ejecutar el contenedor
docker run -d \
  --name mi-api \
  -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=production \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/miapp \
  mi-api:1.0

# Ver los logs
docker logs -f mi-api

# Probar el endpoint
curl http://localhost:8080/actuator/health
```

---

## Dockerfile con Layers de Spring Boot

Spring Boot 2.3+ soporta la extracción de capas del JAR. Esto permite que Docker cachee las dependencias por separado del código, haciendo que los rebuilds sean mucho más rápidos.

```mermaid
graph TB
    subgraph "JAR Tradicional (1 capa)"
        JAR["app.jar (~80MB)<br/>Todo junto"]
    end

    subgraph "Spring Boot Layers (4 capas)"
        L1["dependencies (~60MB)<br/>spring-boot-starter, etc.<br/>Cambia raramente"]
        L2["spring-boot-loader (~300KB)<br/>Loader de Spring Boot<br/>Casi nunca cambia"]
        L3["snapshot-dependencies (~5MB)<br/>Dependencias SNAPSHOT<br/>Cambia con releases internos"]
        L4["application (~2MB)<br/>Tu código compilado<br/>Cambia frecuentemente"]
    end

    JAR --> L1
    JAR --> L2
    JAR --> L3
    JAR --> L4

    style JAR fill:#e74c3c,color:#fff
    style L1 fill:#27ae60,color:#fff
    style L2 fill:#27ae60,color:#fff
    style L3 fill:#f39c12,color:#fff
    style L4 fill:#3498db,color:#fff
```

```dockerfile
# ============================================
# Stage 1: Compilar
# ============================================
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /build

COPY pom.xml .
COPY .mvn/ .mvn/
COPY mvnw .
RUN chmod +x mvnw
RUN ./mvnw dependency:go-offline -B

COPY src/ src/
RUN ./mvnw package -DskipTests -B

# Extraer las capas del JAR
RUN java -Djarmode=layertools -jar target/*.jar extract --destination extracted

# ============================================
# Stage 2: Runtime con capas separadas
# ============================================
FROM eclipse-temurin:17-jre-alpine

RUN addgroup --system --gid 1001 spring && \
    adduser --system --uid 1001 --ingroup spring spring

WORKDIR /app

# Copiar cada capa por separado (de menos a más volátil)
# Si las dependencias no cambian, Docker reutiliza las capas cacheadas
COPY --from=builder --chown=spring:spring /build/extracted/dependencies/ ./
COPY --from=builder --chown=spring:spring /build/extracted/spring-boot-loader/ ./
COPY --from=builder --chown=spring:spring /build/extracted/snapshot-dependencies/ ./
COPY --from=builder --chown=spring:spring /build/extracted/application/ ./

USER spring
EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD wget -qO- http://localhost:8080/actuator/health || exit 1

# Usar el launcher de Spring Boot (en lugar de java -jar)
ENTRYPOINT ["java", \
    "-XX:+UseContainerSupport", \
    "-XX:MaxRAMPercentage=75.0", \
    "org.springframework.boot.loader.launch.JarLauncher"]
```

### Configurar Layers en pom.xml

```xml
<!-- pom.xml: Habilitar layers (habilitado por defecto desde Spring Boot 2.3) -->
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <configuration>
                <layers>
                    <enabled>true</enabled>
                </layers>
            </configuration>
        </plugin>
    </plugins>
</build>
```

---

## Google Jib: Sin Dockerfile

Jib construye imágenes Docker **sin necesidad de Docker instalado** y sin Dockerfile. Es un plugin de Maven/Gradle que construye la imagen directamente.

```mermaid
graph LR
    subgraph "Tradicional"
        CODE1["Código"] --> MVN1["Maven"] --> JAR1["JAR"]
        JAR1 --> DF1["Dockerfile"]
        DF1 --> DOCKER["Docker Daemon"]
        DOCKER --> IMG1["Image"]
    end

    subgraph "Con Jib"
        CODE2["Código"] --> MVN2["Maven + Jib"]
        MVN2 --> IMG2["Image<br/>(directo al registry)"]
    end

    style DOCKER fill:#e74c3c,color:#fff
    style MVN2 fill:#27ae60,color:#fff
```

### Configuración Maven

```xml
<!-- pom.xml: Plugin de Jib -->
<build>
    <plugins>
        <plugin>
            <groupId>com.google.cloud.tools</groupId>
            <artifactId>jib-maven-plugin</artifactId>
            <version>3.4.1</version>
            <configuration>
                <!-- Imagen base -->
                <from>
                    <image>eclipse-temurin:17-jre-alpine</image>
                </from>
                <!-- Imagen de destino -->
                <to>
                    <image>miusuario/mi-api</image>
                    <tags>
                        <tag>${project.version}</tag>
                        <tag>latest</tag>
                    </tags>
                </to>
                <!-- Configuración del contenedor -->
                <container>
                    <jvmFlags>
                        <jvmFlag>-XX:+UseContainerSupport</jvmFlag>
                        <jvmFlag>-XX:MaxRAMPercentage=75.0</jvmFlag>
                        <jvmFlag>-Djava.security.egd=file:/dev/./urandom</jvmFlag>
                    </jvmFlags>
                    <ports>
                        <port>8080</port>
                    </ports>
                    <environment>
                        <SPRING_PROFILES_ACTIVE>production</SPRING_PROFILES_ACTIVE>
                    </environment>
                    <creationTime>USE_CURRENT_TIMESTAMP</creationTime>
                    <user>1001</user>
                </container>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### Comandos Jib

```bash
# Construir y subir al registry (sin Docker instalado)
mvn compile jib:build

# Construir imagen en el daemon local de Docker
mvn compile jib:dockerBuild

# Construir como archivo tar
mvn compile jib:buildTar
```

### Ventajas de Jib

| Ventaja | Descripción |
|---------|-------------|
| No necesita Docker | Construye imágenes directamente sin daemon Docker |
| No necesita Dockerfile | Configuración en pom.xml/build.gradle |
| Caché inteligente | Separa dependencias y código automáticamente |
| Reproducible | Misma imagen independiente del entorno |
| Rápido | Builds incrementales, solo reconstruye lo que cambió |
| Seguro | Imagen base de solo lectura, usuario no-root |

---

## Spring Boot Buildpacks

Spring Boot incluye soporte nativo para Cloud Native Buildpacks, que construyen imágenes OCI sin Dockerfile.

```bash
# Construir imagen con Maven (Spring Boot 2.3+)
./mvnw spring-boot:build-image \
  -Dspring-boot.build-image.imageName=miusuario/mi-api:1.0

# Construir con Gradle
./gradlew bootBuildImage --imageName=miusuario/mi-api:1.0
```

### Configuración en pom.xml

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <configuration>
                <image>
                    <!-- Nombre de la imagen -->
                    <name>miusuario/mi-api:${project.version}</name>
                    <!-- Imagen builder (Paketo por defecto) -->
                    <builder>paketobuildpacks/builder-jammy-base</builder>
                    <!-- Variables de entorno para el buildpack -->
                    <env>
                        <BP_JVM_VERSION>17</BP_JVM_VERSION>
                        <BP_JVM_TYPE>JRE</BP_JVM_TYPE>
                    </env>
                </image>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### Comparativa de Estrategias

| Característica | Dockerfile | Jib | Buildpacks |
|---------------|-----------|-----|-----------|
| **Requiere Docker** | Sí | No | Sí |
| **Requiere Dockerfile** | Sí | No | No |
| **Tamaño imagen** | ~150MB (Alpine) | ~150MB | ~280MB |
| **Control** | Total | Alto | Limitado |
| **Complejidad** | Media | Baja | Muy baja |
| **Seguridad** | Manual | Automática | Automática |
| **CI/CD** | Cualquiera | Cualquiera (sin Docker) | Con Docker |

---

## JVM Tuning para Contenedores

La JVM dentro de un contenedor necesita configuración especial para respetar los límites de memoria y CPU del contenedor.

```mermaid
graph TB
    subgraph "Sin Container Support"
        JVM1["JVM ve 16GB del host<br/>Asigna heap ~4GB<br/>Container tiene 512MB<br/>OOM Kill!"]
    end

    subgraph "Con Container Support"
        JVM2["JVM ve 512MB del container<br/>Asigna heap ~384MB (75%)<br/>Container tiene 512MB<br/>Funciona correctamente"]
    end

    style JVM1 fill:#e74c3c,color:#fff
    style JVM2 fill:#27ae60,color:#fff
```

### Flags JVM Esenciales para Contenedores

```dockerfile
# Flags JVM recomendados para contenedores Docker
ENTRYPOINT ["java", \
    # --- Soporte de contenedores ---
    # Habilitar detección de recursos del contenedor (habilitado por defecto en JDK 10+)
    "-XX:+UseContainerSupport", \

    # --- Memoria ---
    # Usar 75% de la RAM del contenedor para el heap
    "-XX:MaxRAMPercentage=75.0", \
    # RAM inicial: 50% para un arranque más rápido
    "-XX:InitialRAMPercentage=50.0", \

    # --- Garbage Collector ---
    # G1GC es el GC por defecto en JDK 9+, bueno para contenedores
    "-XX:+UseG1GC", \
    # ZGC para baja latencia (JDK 15+)
    # "-XX:+UseZGC", \

    # --- Rendimiento ---
    # Reducir tiempo de inicio usando /dev/urandom
    "-Djava.security.egd=file:/dev/./urandom", \

    # --- Diagnóstico ---
    # Habilitar JMX para monitoreo (opcional, solo en desarrollo)
    # "-Dcom.sun.management.jmxremote", \

    # --- Spring Boot ---
    "-jar", "app.jar"]
```

### Tabla de Flags JVM para Contenedores

| Flag | Propósito | Valor Recomendado |
|------|----------|------------------|
| `-XX:+UseContainerSupport` | Detectar recursos del contenedor | Habilitado por defecto (JDK 10+) |
| `-XX:MaxRAMPercentage` | % máximo de RAM para heap | 75.0 |
| `-XX:InitialRAMPercentage` | % inicial de RAM para heap | 50.0 |
| `-XX:+UseG1GC` | Garbage Collector G1 | Default en JDK 9+ |
| `-XX:+UseZGC` | Garbage Collector ZGC (baja latencia) | JDK 15+ |
| `-Xms` / `-Xmx` | Heap fijo (alternativa a porcentaje) | `-Xms256m -Xmx512m` |
| `-XX:+ExitOnOutOfMemoryError` | Salir en OOM (para reinicio por orquestador) | Producción |
| `-XX:ActiveProcessorCount` | Forzar número de CPUs | Si cgroups no es preciso |

### Ejemplo: Configuración con Variable de Entorno

```dockerfile
# Permitir personalización de flags JVM con variable de entorno
ENV JAVA_OPTS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0"

# shell form para expandir la variable
CMD java ${JAVA_OPTS} -jar app.jar

# Alternativa más robusta con script de entrypoint
COPY --chown=spring:spring entrypoint.sh .
ENTRYPOINT ["./entrypoint.sh"]
```

```bash
#!/bin/sh
# entrypoint.sh - Script de arranque personalizable
set -e

# Flags JVM por defecto (sobrescribibles con JAVA_OPTS)
DEFAULT_OPTS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0"

exec java \
    ${DEFAULT_OPTS} \
    ${JAVA_OPTS} \
    -jar /app/app.jar \
    "$@"
```

---

## Perfiles de Spring en Docker

```bash
# Activar perfil de Spring Boot con variable de entorno
docker run -d \
  -e SPRING_PROFILES_ACTIVE=production \
  -p 8080:8080 \
  mi-api:1.0

# Múltiples perfiles
docker run -d \
  -e SPRING_PROFILES_ACTIVE=production,docker \
  mi-api:1.0

# Sobrescribir cualquier propiedad de Spring con variables de entorno
docker run -d \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/prod \
  -e SPRING_DATASOURCE_USERNAME=admin \
  -e SPRING_DATASOURCE_PASSWORD=secreto \
  -e SERVER_PORT=9090 \
  mi-api:1.0
```

---

## Debug Remoto en Docker

```dockerfile
# Dockerfile para desarrollo con debug remoto
FROM eclipse-temurin:17-jdk-alpine

WORKDIR /app
COPY target/*.jar app.jar

# Exponer puerto de debug (5005) además del de la app (8080)
EXPOSE 8080 5005

# Habilitar debug remoto en la JVM
ENTRYPOINT ["java", \
    "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005", \
    "-jar", "app.jar"]
```

```bash
# Ejecutar con debug habilitado
docker run -d \
  --name mi-api-debug \
  -p 8080:8080 \
  -p 5005:5005 \
  mi-api:dev

# Conectar IDE al puerto 5005 de localhost
# IntelliJ: Run > Edit Configurations > Remote JVM Debug > Port: 5005
```

---

## Ejercicios

### Ejercicio 1: Dockerfile Multi-Stage
Crea un Dockerfile multi-stage completo para una aplicación Spring Boot. Incluye caché de dependencias, usuario no-root, health check y flags JVM optimizados.

### Ejercicio 2: Spring Boot Layers
Modifica el Dockerfile del Ejercicio 1 para usar Spring Boot Layers. Compara los tiempos de rebuild cuando solo cambias el código fuente.

### Ejercicio 3: Google Jib
Configura Jib en un proyecto Spring Boot y construye la imagen sin Docker. Compara el tamaño y la estructura de capas con un Dockerfile manual.

### Ejercicio 4: JVM Tuning
Ejecuta un contenedor con 256MB de memoria y sin flags JVM. Observa el comportamiento. Luego agrega `UseContainerSupport` y `MaxRAMPercentage` y compara.

### Ejercicio 5: Buildpacks
Usa `spring-boot:build-image` para construir una imagen. Compara su tamaño y configuración con la imagen del Dockerfile manual.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Qué imagen base usar para Spring Boot en producción?**
R: `eclipse-temurin:17-jre-alpine` es la recomendación. Eclipse Temurin es la distribución OpenJDK de Adoptium (antes AdoptOpenJDK). Alpine reduce el tamaño. Solo JRE porque no necesitas compilar en producción.

**P: ¿Por qué usar `-XX:MaxRAMPercentage` en lugar de `-Xmx`?**
R: Porque `MaxRAMPercentage` se adapta automáticamente al límite de memoria del contenedor. Si cambias el límite de 512MB a 1GB, el heap se ajusta automáticamente. Con `-Xmx` tendrías que actualizar el valor manualmente.

**P: ¿Jib o Dockerfile?**
R: Jib es más simple y no requiere Docker instalado, ideal para CI/CD. Dockerfile ofrece control total y es más flexible. En equipos que necesitan personalización avanzada, Dockerfile es mejor. Para simplicidad, Jib.

**P: ¿Qué es el Spring Boot Layered JAR?**
R: Spring Boot puede extraer el JAR en 4 capas: dependencies, spring-boot-loader, snapshot-dependencies y application. Esto permite que Docker cachee las dependencias (que raramente cambian) por separado del código de la aplicación (que cambia frecuentemente).

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| No usar multi-stage build | Incluir JDK + Maven en la imagen final la hace enorme (~800MB) |
| No configurar JVM para contenedores | Sin `-XX:MaxRAMPercentage`, la JVM puede exceder la memoria del contenedor |
| Usar JDK en lugar de JRE en producción | JDK incluye compilador y herramientas innecesarias (~100MB extra) |
| Ejecutar como root | Siempre crear y usar un usuario no-root |
| No separar dependencias del código en el Dockerfile | Rompe el caché en cada cambio de código fuente |
| No conocer alternativas a Dockerfile (Jib, Buildpacks) | Muestra falta de conocimiento del ecosistema |

### Checklist de Dockerización de Spring Boot

- [ ] Multi-stage build (JDK para compilar, JRE para runtime)
- [ ] Caché de dependencias Maven/Gradle optimizado
- [ ] Imagen base Alpine para tamaño mínimo
- [ ] Usuario no-root (USER 1001)
- [ ] Health check con Spring Boot Actuator
- [ ] Flags JVM para contenedores (-XX:MaxRAMPercentage, UseContainerSupport)
- [ ] Variables de entorno para configuración (SPRING_PROFILES_ACTIVE)
- [ ] .dockerignore completo
- [ ] Labels de metadata (version, maintainer)
- [ ] Exec form en ENTRYPOINT (para señales correctas)

---

> **Siguiente:** [04 - Docker Compose](./04-docker-compose.md) - Orquesta múltiples servicios con Docker Compose.
