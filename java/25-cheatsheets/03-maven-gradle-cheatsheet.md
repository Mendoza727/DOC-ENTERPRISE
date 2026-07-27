# Maven y Gradle Cheatsheet

## Maven - Comandos Principales

| Comando | Descripcion |
|---------|-------------|
| `mvn clean` | Eliminar directorio target/ |
| `mvn compile` | Compilar fuentes |
| `mvn test` | Ejecutar tests unitarios |
| `mvn package` | Empaquetar (JAR/WAR) |
| `mvn verify` | Ejecutar integration tests |
| `mvn install` | Instalar en repositorio local |
| `mvn deploy` | Subir al repositorio remoto |
| `mvn clean package -DskipTests` | Empaquetar sin tests |
| `mvn dependency:tree` | Arbol de dependencias |
| `mvn dependency:resolve` | Resolver dependencias |
| `mvn versions:display-dependency-updates` | Dependencias desactualizadas |
| `mvn spring-boot:run` | Ejecutar Spring Boot |
| `mvn clean package -Pprod` | Build con perfil prod |

## Ciclo de Vida de Maven

```mermaid
graph LR
    A[validate] --> B[compile]
    B --> C[test]
    C --> D[package]
    D --> E[verify]
    E --> F[install]
    F --> G[deploy]

    style A fill:#4CAF50,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#2196F3,color:#fff
    style G fill:#f44336,color:#fff
```

| Fase | Que Hace |
|------|----------|
| validate | Verifica que el proyecto es correcto |
| compile | Compila el codigo fuente |
| test | Ejecuta tests unitarios |
| package | Empaqueta en JAR/WAR |
| verify | Ejecuta integration tests |
| install | Instala en ~/.m2/repository |
| deploy | Sube al repositorio remoto |

## pom.xml Esencial (Spring Boot)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <!-- Heredar de Spring Boot -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.5</version>
    </parent>

    <!-- Coordenadas del proyecto -->
    <groupId>com.example</groupId>
    <artifactId>mi-app</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <!-- Propiedades -->
    <properties>
        <java.version>21</java.version>
        <mapstruct.version>1.5.5.Final</mapstruct.version>
    </properties>

    <!-- Dependencias -->
    <dependencies>
        <!-- Spring Boot Starters -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <!-- Base de datos -->
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- Test -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <!-- Build -->
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

    <!-- Perfiles -->
    <profiles>
        <profile>
            <id>prod</id>
            <properties>
                <spring.profiles.active>prod</spring.profiles.active>
            </properties>
        </profile>
    </profiles>
</project>
```

## Scopes de Dependencias Maven

| Scope | Compilacion | Test | Runtime | Empaquetado |
|-------|:-----------:|:----:|:-------:|:-----------:|
| compile (default) | Si | Si | Si | Si |
| provided | Si | Si | No | No |
| runtime | No | Si | Si | Si |
| test | No | Si | No | No |
| system | Si | Si | No | No |

---

## Gradle - Comandos Principales

| Comando | Descripcion |
|---------|-------------|
| `./gradlew build` | Build completo |
| `./gradlew clean` | Limpiar build/ |
| `./gradlew test` | Ejecutar tests |
| `./gradlew bootRun` | Ejecutar Spring Boot |
| `./gradlew dependencies` | Arbol de dependencias |
| `./gradlew build -x test` | Build sin tests |
| `./gradlew bootJar` | Generar JAR de Spring Boot |
| `./gradlew tasks` | Listar tareas disponibles |
| `./gradlew build --scan` | Build con reporte en linea |

## build.gradle.kts (Kotlin DSL)

```kotlin
// build.gradle.kts
plugins {
    java
    id("org.springframework.boot") version "3.2.5"
    id("io.spring.dependency-management") version "1.1.4"
}

group = "com.example"
version = "1.0.0-SNAPSHOT"

java {
    sourceCompatibility = JavaVersion.VERSION_21
}

repositories {
    mavenCentral()
}

dependencies {
    // Spring Boot Starters
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-actuator")

    // Base de datos
    runtimeOnly("org.postgresql:postgresql")

    // Test
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testRuntimeOnly("com.h2database:h2")
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

## Maven vs Gradle

| Aspecto | Maven | Gradle |
|---------|-------|--------|
| Configuracion | XML (pom.xml) | Groovy/Kotlin DSL |
| Velocidad | Lento | Rapido (cache incremental) |
| Flexibilidad | Rigido (convenciones) | Muy flexible |
| Curva aprendizaje | Facil | Media |
| Ecosistema | Muy maduro | En crecimiento |
| Build cache | No (plugin) | Si, nativo |
| Daemon | No | Si |
| Multi-modulo | Funcional | Excelente |
| IDE support | Excelente | Excelente |

## Maven Wrapper

```bash
# Generar wrapper (incluir en el proyecto)
mvn wrapper:wrapper -Dmaven=3.9.6

# Usar wrapper (no requiere Maven instalado)
./mvnw clean package

# Archivos generados (commitear al repo)
.mvn/wrapper/maven-wrapper.jar
.mvn/wrapper/maven-wrapper.properties
mvnw       # Script Unix
mvnw.cmd   # Script Windows
```

## Plugins Utiles

### Maven

```xml
<!-- JaCoCo - Coverage -->
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.11</version>
</plugin>

<!-- Checkstyle - Estilo de codigo -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-checkstyle-plugin</artifactId>
    <version>3.3.1</version>
</plugin>

<!-- SpotBugs - Bugs -->
<plugin>
    <groupId>com.github.spotbugs</groupId>
    <artifactId>spotbugs-maven-plugin</artifactId>
    <version>4.8.3.1</version>
</plugin>

<!-- Flyway - Migraciones -->
<plugin>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-maven-plugin</artifactId>
    <version>10.8.1</version>
</plugin>

<!-- jib - Docker sin Dockerfile -->
<plugin>
    <groupId>com.google.cloud.tools</groupId>
    <artifactId>jib-maven-plugin</artifactId>
    <version>3.4.0</version>
</plugin>
```

## Multi-Modulo Maven

```xml
<!-- pom.xml padre -->
<packaging>pom</packaging>
<modules>
    <module>domain</module>
    <module>application</module>
    <module>infrastructure</module>
    <module>api</module>
</modules>

<!-- pom.xml hijo -->
<parent>
    <groupId>com.example</groupId>
    <artifactId>parent</artifactId>
    <version>1.0.0</version>
</parent>
<artifactId>domain</artifactId>
```

## Comandos de Diagnostico

```bash
# Maven
mvn dependency:tree                        # Arbol completo
mvn dependency:tree -Dincludes=org.hibernate  # Filtrar por grupo
mvn help:effective-pom                     # POM efectivo (con herencia)
mvn help:effective-settings                # Settings efectivos
mvn versions:display-dependency-updates    # Updates disponibles
mvn versions:display-plugin-updates        # Plugin updates

# Gradle
./gradlew dependencies --configuration runtimeClasspath
./gradlew dependencyInsight --dependency hibernate-core
./gradlew build --scan                     # Analisis detallado
```

---

> **Referencia**: [Maven Docs](https://maven.apache.org/guides/) | [Gradle Docs](https://docs.gradle.org/)
