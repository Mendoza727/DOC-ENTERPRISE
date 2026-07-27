# Introduccion a Gradle

[<- Anterior: Maven](../09-maven/README.md) | [Siguiente: Estructura de build.gradle ->](./02-build-gradle.md)

---

## Tabla de Contenidos

1. [Que es Gradle](#que-es-gradle)
2. [Explicacion Teorica](#explicacion-teorica)
3. [Groovy DSL vs Kotlin DSL](#groovy-dsl-vs-kotlin-dsl)
4. [Gradle vs Maven](#gradle-vs-maven)
5. [Cuando Usar y Cuando No Usar Gradle](#cuando-usar-y-cuando-no-usar-gradle)
6. [Ventajas y Desventajas](#ventajas-y-desventajas)
7. [Ejemplos de Codigo](#ejemplos-de-codigo)
8. [Errores Comunes](#errores-comunes)
9. [Buenas Practicas](#buenas-practicas)
10. [Diagramas](#diagramas)
11. [Checklist](#checklist)
12. [Enlaces Oficiales](#enlaces-oficiales)
13. [Errores Comunes en Entrevistas](#errores-comunes-en-entrevistas)

---

## Que es Gradle

Gradle es un sistema de automatizacion de construccion (build automation tool) de codigo abierto, disenado para ser lo suficientemente flexible como para construir casi cualquier tipo de software. Se basa en los conceptos de Apache Ant y Apache Maven, pero introduce un DSL (Domain-Specific Language) basado en Groovy o Kotlin que reemplaza el XML de Maven.

Gradle fue creado en 2007 por Hans Dockter y lanzado oficialmente en 2012. Desde entonces se ha convertido en la herramienta de build estandar para el desarrollo Android y ha ganado una adopcion significativa en proyectos Java empresariales, especialmente con Spring Boot.

## Explicacion Teorica

### Arquitectura de Gradle

Gradle funciona mediante un modelo basado en tres fases principales:

1. **Fase de Inicializacion (Initialization)**: Gradle determina cuales proyectos participaran en el build leyendo el archivo `settings.gradle(.kts)`. En esta fase se crean las instancias de `Project` para cada proyecto.

2. **Fase de Configuracion (Configuration)**: Se ejecutan los scripts de build (`build.gradle(.kts)`) de todos los proyectos participantes. Se construye el DAG (Directed Acyclic Graph) de tareas que define el orden de ejecucion.

3. **Fase de Ejecucion (Execution)**: Gradle ejecuta las tareas seleccionadas en el orden definido por el DAG, respetando las dependencias entre tareas.

### El Gradle Daemon

El Gradle Daemon es un proceso de larga duracion que se ejecuta en segundo plano para evitar el costo de inicializacion de la JVM en cada build. Esto mejora significativamente los tiempos de construccion en builds repetidos.

```bash
# Verificar el estado del daemon
./gradlew --status

# Detener todos los daemons
./gradlew --stop
```

### El Gradle Wrapper

El Wrapper es un script que permite ejecutar Gradle sin necesidad de instalarlo previamente. Garantiza que todos los desarrolladores del equipo usen la misma version de Gradle.

```bash
# Generar el wrapper
gradle wrapper --gradle-version 8.7

# Archivos generados
# gradlew          - Script para Unix/Mac
# gradlew.bat      - Script para Windows
# gradle/wrapper/gradle-wrapper.jar
# gradle/wrapper/gradle-wrapper.properties
```

El archivo `gradle-wrapper.properties` contiene la version y URL de descarga:

```properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.7-bin.zip
networkTimeout=10000
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

---

## Groovy DSL vs Kotlin DSL

Gradle soporta dos lenguajes para sus scripts de construccion:

### Groovy DSL (build.gradle)

```groovy
// build.gradle - Groovy DSL
plugins {
    id 'java'
    id 'application'
}

group = 'com.ejemplo'
version = '1.0.0'

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.slf4j:slf4j-api:2.0.9'
    testImplementation 'org.junit.jupiter:junit-jupiter:5.10.1'
}

application {
    mainClass = 'com.ejemplo.Main'
}

test {
    useJUnitPlatform()
}
```

### Kotlin DSL (build.gradle.kts)

```kotlin
// build.gradle.kts - Kotlin DSL
plugins {
    java
    application
}

group = "com.ejemplo"
version = "1.0.0"

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.slf4j:slf4j-api:2.0.9")
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.1")
}

application {
    mainClass.set("com.ejemplo.Main")
}

tasks.test {
    useJUnitPlatform()
}
```

### Tabla Comparativa: Groovy DSL vs Kotlin DSL

| Aspecto | Groovy DSL | Kotlin DSL |
|---------|-----------|------------|
| Extension de archivo | `.gradle` | `.gradle.kts` |
| Tipado | Dinamico | Estatico |
| Autocompletado IDE | Limitado | Completo |
| Documentacion | Amplia (legada) | Creciente |
| Curva de aprendizaje | Baja | Media |
| Deteccion de errores | En ejecucion | En compilacion |
| Rendimiento del script | Rapido | Ligeramente mas lento en primera carga |
| Refactorizacion | Dificil | Facil con IDE |
| Recomendacion oficial | Soportado | Recomendado para nuevos proyectos |
| Sintaxis de strings | Comillas simples o dobles | Solo comillas dobles |
| Parentesis en llamadas | Opcionales | Obligatorios |

---

## Gradle vs Maven

### Tabla Comparativa Detallada

| Caracteristica | Gradle | Maven |
|---------------|--------|-------|
| Lenguaje de configuracion | Groovy / Kotlin DSL | XML (pom.xml) |
| Modelo de build | Basado en tareas (Task-based) | Basado en ciclo de vida (Lifecycle) |
| Rendimiento | Builds incrementales, cache, daemon | Sin cache nativa, builds completos |
| Flexibilidad | Alta (lenguaje programatico) | Media (modelo rigido) |
| Convencion sobre configuracion | Si, pero personalizable | Si, rigida |
| Build incremental | Nativo | Via plugins |
| Build paralelo | Nativo y eficiente | Basico |
| Cache de build | Local y remota | No nativo |
| Wrapper | Incluido | Incluido (desde 3.7+) |
| Ecosistema de plugins | Grande (Gradle Plugin Portal) | Muy grande (Maven Central) |
| Android | Estandar oficial | No soportado |
| Adopcion empresarial | Creciente | Dominante |
| IDE Support | Excelente | Excelente |
| Verbosidad | Baja | Alta (XML) |
| Madurez | 2012+ | 2004+ |

### Ejemplo Comparativo: Mismo Proyecto

**Maven (pom.xml)**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.ejemplo</groupId>
    <artifactId>mi-app</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>com.google.guava</groupId>
            <artifactId>guava</artifactId>
            <version>32.1.3-jre</version>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.1</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

**Gradle (build.gradle.kts)** - equivalente:
```kotlin
plugins {
    java
}

group = "com.ejemplo"
version = "1.0.0"

java {
    sourceCompatibility = JavaVersion.VERSION_17
    targetCompatibility = JavaVersion.VERSION_17
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("com.google.guava:guava:32.1.3-jre")
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.1")
}
```

Maven requiere 27 lineas de XML; Gradle logra lo mismo en 17 lineas de Kotlin.

---

## Cuando Usar y Cuando No Usar Gradle

### Cuando Usar Gradle

- Proyectos Android (es el estandar obligatorio)
- Proyectos nuevos que buscan rendimiento en builds
- Builds complejos con logica personalizada
- Proyectos multi-modulo con muchos subproyectos
- Cuando se necesita cache de build distribuida
- Equipos que prefieren DSL programatico sobre XML
- Proyectos con Spring Boot (soporte nativo excelente)

### Cuando No Usar Gradle

- Equipos con fuerte experiencia en Maven y sin motivacion para migrar
- Proyectos legados estables con Maven donde la migracion no aporta valor
- Organizaciones con infraestructura CI/CD fuertemente acoplada a Maven
- Proyectos muy simples donde la complejidad adicional no se justifica
- Cuando el equipo no tiene disponibilidad para aprender un nuevo sistema

---

## Ventajas y Desventajas

### Ventajas

| Ventaja | Descripcion |
|---------|-------------|
| Rendimiento | Builds incrementales y cache reducen tiempos drasticamente |
| Flexibilidad | DSL programatico permite cualquier logica de build |
| Daemon | Proceso residente acelera builds sucesivos |
| Kotlin DSL | Tipado estatico y autocompletado completo en IDE |
| Multi-proyecto | Gestion eficiente de monorepos y builds compuestos |
| Plugins | Ecosistema rico y API clara para crear plugins propios |
| Cache remota | Gradle Enterprise permite compartir cache entre equipos |

### Desventajas

| Desventaja | Descripcion |
|------------|-------------|
| Curva de aprendizaje | Mas empinada que Maven para principiantes |
| Documentacion fragmentada | Cambios frecuentes entre versiones |
| Compatibilidad | Actualizaciones pueden romper builds existentes |
| Consumo de memoria | El Daemon consume memoria constantemente |
| Depuracion | Los errores de script pueden ser dificiles de diagnosticar |
| Dos DSLs | Mantener conocimiento de Groovy y Kotlin puede ser confuso |

---

## Ejemplos de Codigo

### Ejemplo Simple: Proyecto Java Basico

**settings.gradle.kts**:
```kotlin
rootProject.name = "mi-primera-app-gradle"
```

**build.gradle.kts**:
```kotlin
plugins {
    java
    application
}

group = "com.ejemplo"
version = "1.0.0-SNAPSHOT"

repositories {
    mavenCentral()
}

dependencies {
    implementation("com.google.guava:guava:32.1.3-jre")
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.1")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(17))
    }
}

application {
    mainClass.set("com.ejemplo.App")
}

tasks.test {
    useJUnitPlatform()
}
```

### Ejemplo Empresarial: Proyecto Spring Boot con Gradle

**settings.gradle.kts**:
```kotlin
rootProject.name = "empresa-api"

pluginManagement {
    repositories {
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenCentral()
        maven {
            url = uri("https://repo.empresa.com/maven-releases")
            credentials {
                username = providers.gradleProperty("repoUser").orNull
                password = providers.gradleProperty("repoPass").orNull
            }
        }
    }
}
```

**build.gradle.kts**:
```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.2.1"
    id("io.spring.dependency-management") version "1.1.4"
    jacoco
}

group = "com.empresa"
version = "2.0.0"

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-actuator")

    runtimeOnly("org.postgresql:postgresql")

    compileOnly("org.projectlombok:lombok")
    annotationProcessor("org.projectlombok:lombok")

    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testImplementation("org.testcontainers:postgresql")
    testImplementation("org.testcontainers:junit-jupiter")
}

tasks.test {
    useJUnitPlatform()
    finalizedBy(tasks.jacocoTestReport)
}

tasks.jacocoTestReport {
    dependsOn(tasks.test)
    reports {
        xml.required.set(true)
        html.required.set(true)
    }
}

tasks.jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit {
                minimum = "0.80".toBigDecimal()
            }
        }
    }
}
```

---

## Errores Comunes

| Error | Descripcion | Solucion |
|-------|-------------|----------|
| No usar el Wrapper | Instalar Gradle globalmente causa inconsistencias | Siempre usar `./gradlew` en lugar de `gradle` |
| Usar `compile` en lugar de `implementation` | `compile` fue eliminado en Gradle 7 | Migrar a `implementation`, `api`, etc. |
| No configurar `settings.gradle` | El build no encuentra subproyectos | Siempre crear `settings.gradle` con `rootProject.name` |
| Mezclar Groovy y Kotlin DSL | Archivos `.gradle` y `.gradle.kts` en el mismo proyecto | Elegir un DSL y ser consistente |
| Ignorar el Daemon | Builds lentos por reiniciar la JVM | Dejar el Daemon activo, configurar memoria adecuada |
| No definir `java.toolchain` | Compilar con version incorrecta de Java | Usar `java.toolchain` para fijar la version |
| Copiar configuracion de Maven directamente | Las convenciones son diferentes | Aprender las convenciones propias de Gradle |

---

## Buenas Practicas

1. **Siempre usar el Gradle Wrapper**: Incluir `gradlew`, `gradlew.bat` y los archivos del wrapper en el control de versiones.

2. **Preferir Kotlin DSL para proyectos nuevos**: Ofrece tipado estatico y mejor soporte de IDE.

3. **Configurar Java Toolchain**: Garantiza la version correcta del JDK independientemente del entorno.

4. **Usar Version Catalogs**: Centralizar versiones de dependencias en `gradle/libs.versions.toml`.

5. **Evitar logica compleja en build scripts**: Mover logica a plugins personalizados o convention plugins.

6. **Configurar el Daemon correctamente**: Ajustar memoria en `gradle.properties`.

```properties
# gradle.properties
org.gradle.daemon=true
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.jvmargs=-Xmx2g -XX:+HeapDumpOnOutOfMemoryError
```

7. **Usar `tasks.named` en lugar de acceso directo**: Mejora la configuration avoidance.

8. **No commitear archivos generados**: Agregar `build/` y `.gradle/` al `.gitignore`.

---

## Diagramas

### Ciclo de Vida de un Build Gradle

```mermaid
sequenceDiagram
    participant U as Usuario
    participant W as Wrapper
    participant D as Daemon
    participant I as Inicializacion
    participant C as Configuracion
    participant E as Ejecucion

    U->>W: ./gradlew build
    W->>D: Conectar o iniciar Daemon
    D->>I: Leer settings.gradle
    I->>C: Evaluar build.gradle de cada proyecto
    C->>C: Construir DAG de tareas
    C->>E: Ejecutar tareas en orden
    E->>E: compileJava
    E->>E: processResources
    E->>E: classes
    E->>E: jar
    E->>E: test
    E->>E: check
    E->>E: build
    E->>U: Resultado del build
```

### Ecosistema Gradle

```mermaid
graph TB
    G[Gradle Core] --> DSL[DSL Layer]
    DSL --> GR[Groovy DSL]
    DSL --> KT[Kotlin DSL]

    G --> DAEMON[Gradle Daemon]
    G --> WRAPPER[Gradle Wrapper]
    G --> CACHE[Build Cache]

    CACHE --> LOCAL[Cache Local]
    CACHE --> REMOTE[Cache Remota]

    G --> PLUGINS[Plugins]
    PLUGINS --> JAVA[java]
    PLUGINS --> APP[application]
    PLUGINS --> SB[spring-boot]
    PLUGINS --> CUSTOM[Plugins Custom]

    G --> DEP[Gestion de Dependencias]
    DEP --> MC[Maven Central]
    DEP --> GP[Google Maven]
    DEP --> PRIV[Repo Privado]
```

---

## Checklist

- [ ] Instalar Gradle o generar el Wrapper para el proyecto
- [ ] Entender las tres fases del build: inicializacion, configuracion, ejecucion
- [ ] Conocer la diferencia entre Groovy DSL y Kotlin DSL
- [ ] Saber comparar Gradle con Maven y justificar la eleccion
- [ ] Configurar `gradle.properties` con opciones de rendimiento
- [ ] Entender el rol del Gradle Daemon
- [ ] Conocer la estructura de directorios estandar de Gradle
- [ ] Saber generar y actualizar el Gradle Wrapper
- [ ] Configurar Java Toolchain para fijar la version del JDK
- [ ] Poder explicar el DAG de tareas y su importancia

---

## Enlaces Oficiales

- [Documentacion Oficial de Gradle](https://docs.gradle.org/current/userguide/userguide.html)
- [Gradle vs Maven](https://gradle.org/maven-vs-gradle/)
- [Kotlin DSL Primer](https://docs.gradle.org/current/userguide/kotlin_dsl.html)
- [Gradle Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html)
- [Gradle Daemon](https://docs.gradle.org/current/userguide/gradle_daemon.html)
- [Build Lifecycle](https://docs.gradle.org/current/userguide/build_lifecycle.html)
- [Java Toolchains](https://docs.gradle.org/current/userguide/toolchains.html)

---

## Errores Comunes en Entrevistas

| Pregunta Tipica | Error Frecuente | Respuesta Correcta |
|----------------|----------------|---------------------|
| Que es Gradle? | "Es como Maven pero con Groovy" | Gradle es un sistema de build basado en tareas con DSL programatico (Groovy/Kotlin), que ofrece builds incrementales, cache y alta flexibilidad |
| Groovy o Kotlin DSL? | "Da igual, es lo mismo" | Kotlin DSL ofrece tipado estatico y mejor soporte de IDE; Groovy es mas conciso pero sin validacion en compilacion |
| Gradle vs Maven? | "Gradle es mejor en todo" | Cada uno tiene fortalezas: Gradle en rendimiento y flexibilidad, Maven en madurez y ecosistema empresarial |
| Que es el Daemon? | No saber que existe | Es un proceso residente que evita reiniciar la JVM, acelerando builds sucesivos |
| Que es el Wrapper? | "Es para instalar Gradle" | Es un script que descarga y ejecuta una version especifica de Gradle sin instalacion previa |
| Fases del build? | Nombrar solo dos | Son tres: Inicializacion (settings.gradle), Configuracion (build.gradle), Ejecucion (tareas) |
| Que es Configuration Avoidance? | No conocerlo | Es un patron que evita configurar tareas que no se van a ejecutar, mejorando el rendimiento |
| Build incremental? | Confundir con cache | Build incremental reutiliza outputs de tareas anteriores si los inputs no cambiaron; la cache almacena resultados entre builds |

---

[<- Anterior: Maven](../09-maven/README.md) | [Siguiente: Estructura de build.gradle ->](./02-build-gradle.md)
