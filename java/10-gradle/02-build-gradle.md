# Estructura de build.gradle

[<- Anterior: Introduccion a Gradle](./01-introduccion-gradle.md) | [Siguiente: Dependencias ->](./03-dependencias.md)

---

## Tabla de Contenidos

1. [Explicacion Teorica](#explicacion-teorica)
2. [Estructura del Archivo build.gradle](#estructura-del-archivo-buildgradle)
3. [Bloque plugins](#bloque-plugins)
4. [Bloque repositories](#bloque-repositories)
5. [Bloque dependencies](#bloque-dependencies)
6. [Bloque tasks](#bloque-tasks)
7. [Cuando Usar y Cuando No Usar](#cuando-usar-y-cuando-no-usar)
8. [Ventajas y Desventajas](#ventajas-y-desventajas)
9. [Ejemplos de Codigo](#ejemplos-de-codigo)
10. [Errores Comunes](#errores-comunes)
11. [Buenas Practicas](#buenas-practicas)
12. [Diagramas](#diagramas)
13. [Checklist](#checklist)
14. [Enlaces Oficiales](#enlaces-oficiales)
15. [Errores Comunes en Entrevistas](#errores-comunes-en-entrevistas)

---

## Explicacion Teorica

El archivo `build.gradle` (Groovy) o `build.gradle.kts` (Kotlin) es el corazon de cualquier proyecto Gradle. Define la configuracion completa del build: que plugins aplicar, de donde obtener dependencias, cuales dependencias incluir y que tareas ejecutar.

Cada archivo `build.gradle` esta asociado a un objeto `Project` de Gradle. Cuando se ejecuta un build, Gradle evalua este archivo y configura el proyecto correspondiente. En builds multi-proyecto, cada subproyecto tiene su propio `build.gradle`.

El archivo `settings.gradle(.kts)` acompana al build script y define la estructura del proyecto (nombre, subproyectos y configuracion de plugin management). Es evaluado durante la fase de inicializacion, antes que cualquier `build.gradle`.

### Relacion entre settings.gradle y build.gradle

- **settings.gradle(.kts)**: Se evalua primero. Define que proyectos participan en el build.
- **build.gradle(.kts)**: Se evalua despues. Configura cada proyecto individual.

```
settings.gradle.kts    ->  Fase de Inicializacion
build.gradle.kts       ->  Fase de Configuracion
tareas ejecutadas      ->  Fase de Ejecucion
```

---

## Estructura del Archivo build.gradle

Un archivo `build.gradle.kts` tipico sigue esta estructura ordenada:

```kotlin
// 1. Bloque de plugins
plugins {
    java
    application
    id("com.example.mi-plugin") version "1.0"
}

// 2. Metadatos del proyecto
group = "com.ejemplo"
version = "1.0.0"
description = "Mi aplicacion de ejemplo"

// 3. Configuracion de Java
java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(17))
    }
}

// 4. Repositorios
repositories {
    mavenCentral()
    mavenLocal()
}

// 5. Dependencias
dependencies {
    implementation("com.google.guava:guava:32.1.3-jre")
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.1")
}

// 6. Configuracion de tareas
tasks.test {
    useJUnitPlatform()
}

// 7. Tareas personalizadas
tasks.register("saludo") {
    doLast {
        println("Hola desde Gradle!")
    }
}
```

### Orden Recomendado de Secciones

| Orden | Seccion | Proposito |
|-------|---------|-----------|
| 1 | `plugins {}` | Declarar plugins del proyecto |
| 2 | Metadatos | group, version, description |
| 3 | Configuracion Java | Toolchain, source/target compatibility |
| 4 | `repositories {}` | Donde buscar dependencias |
| 5 | `dependencies {}` | Que dependencias incluir |
| 6 | Configuracion de tareas | Personalizar tareas existentes |
| 7 | Tareas personalizadas | Definir nuevas tareas |
| 8 | Extensiones de plugins | Configurar plugins aplicados |

---

## Bloque plugins

El bloque `plugins` es la forma moderna y recomendada de aplicar plugins en Gradle. Reemplaza al antiguo metodo `apply plugin:`.

### Sintaxis Moderna (Recomendada)

```kotlin
// build.gradle.kts
plugins {
    // Plugins del core de Gradle (sin version)
    java
    `java-library`
    application
    `maven-publish`
    jacoco

    // Plugins de terceros (requieren version)
    id("org.springframework.boot") version "3.2.1"
    id("io.spring.dependency-management") version "1.1.4"
    id("com.github.ben-manes.versions") version "0.50.0"
}
```

```groovy
// build.gradle (Groovy)
plugins {
    id 'java'
    id 'java-library'
    id 'application'
    id 'org.springframework.boot' version '3.2.1'
    id 'io.spring.dependency-management' version '1.1.4'
}
```

### Sintaxis Legacy (Evitar)

```groovy
// NO recomendado - estilo antiguo
apply plugin: 'java'
apply plugin: 'application'

buildscript {
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath 'org.springframework.boot:spring-boot-gradle-plugin:3.2.1'
    }
}
apply plugin: 'org.springframework.boot'
```

### Plugin Management en settings.gradle.kts

Para centralizar versiones de plugins:

```kotlin
// settings.gradle.kts
pluginManagement {
    plugins {
        id("org.springframework.boot") version "3.2.1"
        id("io.spring.dependency-management") version "1.1.4"
    }
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}
```

```kotlin
// build.gradle.kts - ya no necesita version
plugins {
    id("org.springframework.boot")
    id("io.spring.dependency-management")
}
```

### Tabla de Plugins Core Comunes

| Plugin | Descripcion | Tareas Principales |
|--------|-------------|-------------------|
| `java` | Compilacion Java basica | `compileJava`, `test`, `jar` |
| `java-library` | Libreria Java con API publica | Agrega configuracion `api` |
| `application` | Aplicacion ejecutable | `run`, `installDist`, `distZip` |
| `maven-publish` | Publicar a repositorios Maven | `publish`, `publishToMavenLocal` |
| `jacoco` | Cobertura de codigo | `jacocoTestReport` |
| `checkstyle` | Analisis estatico de estilo | `checkstyleMain`, `checkstyleTest` |
| `war` | Empaquetado WAR | `war` |

---

## Bloque repositories

Los repositorios definen desde donde Gradle descarga las dependencias.

```kotlin
repositories {
    // Repositorio Maven Central (el mas comun)
    mavenCentral()

    // Repositorio local de Maven (~/.m2/repository)
    mavenLocal()

    // Google Maven (para Android y librerias de Google)
    google()

    // Gradle Plugin Portal
    gradlePluginPortal()

    // Repositorio Maven personalizado
    maven {
        url = uri("https://repo.empresa.com/maven-releases")
        credentials {
            username = project.findProperty("repoUser") as String? ?: ""
            password = project.findProperty("repoPass") as String? ?: ""
        }
    }

    // Repositorio Maven con autenticacion por token
    maven {
        url = uri("https://maven.pkg.github.com/OWNER/REPO")
        credentials {
            username = System.getenv("GITHUB_USER") ?: ""
            password = System.getenv("GITHUB_TOKEN") ?: ""
        }
    }

    // Repositorio de directorio plano (flat)
    flatDir {
        dirs("libs")
    }
}
```

### Orden de Resolucion

Gradle busca las dependencias en los repositorios en el orden en que se declaran. Se recomienda:

1. `mavenCentral()` - Siempre primero para dependencias publicas
2. Repositorios privados - Para artefactos internos
3. `mavenLocal()` - Solo para desarrollo local (evitar en CI)

---

## Bloque dependencies

Las dependencias se declaran usando configuraciones que determinan su alcance:

```kotlin
dependencies {
    // Disponible en compilacion y runtime, no transitiva
    implementation("org.slf4j:slf4j-api:2.0.9")

    // Disponible y transitiva para consumidores (solo con java-library)
    api("com.google.guava:guava:32.1.3-jre")

    // Solo en compilacion, no en runtime
    compileOnly("org.projectlombok:lombok:1.18.30")

    // Solo en runtime, no en compilacion
    runtimeOnly("ch.qos.logback:logback-classic:1.4.14")

    // Procesador de anotaciones
    annotationProcessor("org.projectlombok:lombok:1.18.30")

    // Solo para tests
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.1")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")

    // Dependencia de otro proyecto (multi-proyecto)
    implementation(project(":modulo-comun"))

    // Dependencia con exclusiones
    implementation("org.springframework:spring-core:6.1.2") {
        exclude(group = "commons-logging", module = "commons-logging")
    }

    // Plataforma (BOM) para gestion de versiones
    implementation(platform("org.springframework.boot:spring-boot-dependencies:3.2.1"))
}
```

---

## Bloque tasks

Las tareas son las unidades de trabajo en Gradle. Se pueden configurar tareas existentes o crear nuevas.

### Configurar Tareas Existentes

```kotlin
// Configurar la tarea de compilacion Java
tasks.compileJava {
    options.encoding = "UTF-8"
    options.compilerArgs.addAll(listOf("-Xlint:unchecked", "-Xlint:deprecation"))
}

// Configurar tests
tasks.test {
    useJUnitPlatform()
    maxHeapSize = "1g"
    testLogging {
        events("passed", "skipped", "failed")
        showStandardStreams = true
    }
}

// Configurar el JAR
tasks.jar {
    manifest {
        attributes(
            "Main-Class" to "com.ejemplo.Main",
            "Implementation-Version" to project.version
        )
    }
}

// Configurar Javadoc
tasks.javadoc {
    options.encoding = "UTF-8"
    (options as StandardJavadocDocletOptions).addBooleanOption("html5", true)
}
```

### Crear Tareas Personalizadas

```kotlin
// Tarea simple
tasks.register("hola") {
    group = "custom"
    description = "Imprime un saludo"
    doLast {
        println("Hola desde Gradle!")
    }
}

// Tarea tipada
tasks.register<Copy>("copiarConfigs") {
    from("src/main/resources/config")
    into("$buildDir/config")
    include("*.properties", "*.yml")
}

// Tarea con dependencias
tasks.register("buildCompleto") {
    group = "build"
    description = "Ejecuta build completo con verificaciones"
    dependsOn("clean", "build", "jacocoTestReport")
}
```

---

## Cuando Usar y Cuando No Usar

### Cuando estructurar el build.gradle de forma elaborada

- Proyectos con multiples modulos que comparten configuracion
- Cuando se necesitan repositorios privados con autenticacion
- Proyectos con pipelines CI/CD complejos
- Cuando se requiere control fino sobre tareas de empaquetado

### Cuando mantener el build.gradle simple

- Proyectos pequenos con pocas dependencias
- Prototipos y pruebas de concepto
- Aplicaciones de consola simples
- Cuando el equipo esta aprendiendo Gradle

---

## Ventajas y Desventajas

### Ventajas del Modelo build.gradle

| Ventaja | Descripcion |
|---------|-------------|
| Expresividad | DSL programatico permite logica condicional |
| Concision | Menos verboso que XML de Maven |
| Extensibilidad | Facil agregar tareas y configuraciones |
| Tipado (Kotlin) | Deteccion de errores en tiempo de edicion |
| Reutilizacion | Convention plugins para compartir configuracion |

### Desventajas

| Desventaja | Descripcion |
|------------|-------------|
| Complejidad potencial | Puede volverse dificil de mantener si se abusa del scripting |
| Dos lenguajes | Groovy y Kotlin DSL pueden confundir |
| Migracion | Cambiar de Groovy a Kotlin DSL requiere esfuerzo |
| Depuracion | Errores en scripts pueden ser crípticos |

---

## Ejemplos de Codigo

### Ejemplo Simple: Aplicacion de Consola

```kotlin
// settings.gradle.kts
rootProject.name = "calculadora"
```

```kotlin
// build.gradle.kts
plugins {
    java
    application
}

group = "com.ejemplo"
version = "1.0.0"

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(17))
    }
}

repositories {
    mavenCentral()
}

dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.1")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

application {
    mainClass.set("com.ejemplo.Calculadora")
}

tasks.test {
    useJUnitPlatform()
}

tasks.jar {
    manifest {
        attributes("Main-Class" to "com.ejemplo.Calculadora")
    }
}
```

### Ejemplo Empresarial: Microservicio con Spring Boot

```kotlin
// settings.gradle.kts
rootProject.name = "pedidos-service"

pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenCentral()
    }
}
```

```kotlin
// build.gradle.kts
import org.gradle.api.tasks.testing.logging.TestLogEvent

plugins {
    java
    id("org.springframework.boot") version "3.2.1"
    id("io.spring.dependency-management") version "1.1.4"
    jacoco
    checkstyle
}

group = "com.empresa.pedidos"
version = "2.1.0"

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

val lombokVersion = "1.18.30"

dependencies {
    // Spring Boot starters
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    implementation("org.springframework.boot:spring-boot-starter-cache")

    // Documentacion API
    implementation("org.springdoc:springdoc-openapi-starter-webmvc-ui:2.3.0")

    // Base de datos
    runtimeOnly("org.postgresql:postgresql")
    runtimeOnly("com.h2database:h2")

    // Lombok
    compileOnly("org.projectlombok:lombok:$lombokVersion")
    annotationProcessor("org.projectlombok:lombok:$lombokVersion")

    // MapStruct
    implementation("org.mapstruct:mapstruct:1.5.5.Final")
    annotationProcessor("org.mapstruct:mapstruct-processor:1.5.5.Final")

    // Testing
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testImplementation("org.testcontainers:postgresql:1.19.3")
    testImplementation("org.testcontainers:junit-jupiter:1.19.3")

    // Testing - Lombok
    testCompileOnly("org.projectlombok:lombok:$lombokVersion")
    testAnnotationProcessor("org.projectlombok:lombok:$lombokVersion")
}

tasks.compileJava {
    options.encoding = "UTF-8"
    options.compilerArgs.addAll(listOf(
        "-Xlint:unchecked",
        "-Xlint:deprecation",
        "-Amapstruct.defaultComponentModel=spring"
    ))
}

tasks.test {
    useJUnitPlatform()
    maxHeapSize = "1g"
    testLogging {
        events(TestLogEvent.PASSED, TestLogEvent.SKIPPED, TestLogEvent.FAILED)
        showStandardStreams = false
        showExceptions = true
        showCauses = true
    }
    finalizedBy(tasks.jacocoTestReport)
}

tasks.jacocoTestReport {
    dependsOn(tasks.test)
    reports {
        xml.required.set(true)
        html.required.set(true)
        csv.required.set(false)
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

checkstyle {
    toolVersion = "10.12.5"
    maxWarnings = 0
    configFile = file("config/checkstyle/checkstyle.xml")
}

tasks.bootJar {
    archiveFileName.set("${project.name}-${project.version}.jar")
    launchScript()
}

springBoot {
    buildInfo()
}

// Tarea personalizada para generar reporte de dependencias
tasks.register("dependencyReport") {
    group = "reporting"
    description = "Genera reporte HTML de dependencias"
    dependsOn("htmlDependencyReport")
}
```

---

## Errores Comunes

| Error | Descripcion | Solucion |
|-------|-------------|----------|
| `plugins` fuera del inicio | El bloque `plugins` debe ser lo primero en el archivo | Mover `plugins {}` al inicio del build script |
| Version en plugin core | `java version "x"` no es valido | Plugins core no llevan version: simplemente `java` |
| Repositorio no declarado | Dependencia no encontrada | Agregar `mavenCentral()` en `repositories {}` |
| `buildDir` deprecado | Usar `buildDir` directamente esta deprecado | Usar `layout.buildDirectory` en Gradle 8.x |
| Configuracion en fase de ejecucion | Acceder a dependencias en `doLast` | Resolver dependencias en la fase de configuracion |
| `apply` con bloque `plugins` | Mezclar ambos estilos | Usar solo el bloque `plugins {}` |
| `compile` deprecado | Usar configuracion eliminada | Cambiar a `implementation` o `api` |

---

## Buenas Practicas

1. **Ordenar secciones consistentemente**: Siempre seguir el orden plugins, metadatos, java, repositories, dependencies, tasks.

2. **Usar `tasks.named` o `tasks.register`**: Evitar acceso directo por nombre de string para configuration avoidance.

3. **Externalizar versiones**: Usar variables, `gradle.properties` o Version Catalogs.

4. **No abusar del scripting**: Si la logica es compleja, moverla a un plugin.

5. **Documentar tareas personalizadas**: Siempre asignar `group` y `description`.

6. **Configurar encoding UTF-8**: Evitar problemas con caracteres especiales.

7. **Usar `layout.buildDirectory`**: En lugar del deprecado `buildDir`.

```kotlin
// Correcto - Gradle 8.x
tasks.register<Copy>("copiar") {
    from("src/config")
    into(layout.buildDirectory.dir("config"))
}

// Deprecado
tasks.register<Copy>("copiar") {
    from("src/config")
    into("$buildDir/config")  // Evitar
}
```

---

## Diagramas

### Estructura de Evaluacion de build.gradle

```mermaid
flowchart TD
    A[settings.gradle.kts] -->|Fase Inicializacion| B[Determinar proyectos]
    B --> C[build.gradle.kts - Proyecto root]
    B --> D[build.gradle.kts - Subproyecto A]
    B --> E[build.gradle.kts - Subproyecto B]

    C -->|Fase Configuracion| F[Evaluar plugins]
    F --> G[Evaluar repositories]
    G --> H[Evaluar dependencies]
    H --> I[Evaluar tasks]
    I --> J[Construir DAG]

    J -->|Fase Ejecucion| K[Ejecutar tareas solicitadas]
    K --> L[Resultado del build]
```

### Anatomia de build.gradle.kts

```mermaid
graph LR
    subgraph build.gradle.kts
        P[plugins] --> M[Metadatos]
        M --> JC[Java Config]
        JC --> R[repositories]
        R --> DEP[dependencies]
        DEP --> T[tasks]
        T --> EXT[Extensiones]
    end

    P -.->|Aplica| JAVA[java plugin]
    P -.->|Aplica| SB[spring-boot plugin]
    R -.->|Resuelve de| MC[Maven Central]
    DEP -.->|Descarga| LIBS[Librerias]
    T -.->|Ejecuta| BUILD[Build pipeline]
```

---

## Checklist

- [ ] Crear `settings.gradle.kts` con `rootProject.name`
- [ ] Usar el bloque `plugins {}` al inicio del archivo
- [ ] Declarar `repositories` con `mavenCentral()` como minimo
- [ ] Configurar Java Toolchain para fijar la version del JDK
- [ ] Declarar dependencias con las configuraciones correctas
- [ ] Configurar `tasks.test` con `useJUnitPlatform()` para JUnit 5
- [ ] Agregar `group` y `description` a tareas personalizadas
- [ ] Configurar encoding UTF-8 en `compileJava`
- [ ] Externalizar versiones de dependencias
- [ ] Usar `tasks.named` o `tasks.register` para configuration avoidance
- [ ] Configurar `gradle.properties` con opciones de rendimiento

---

## Enlaces Oficiales

- [Build Script Basics](https://docs.gradle.org/current/userguide/tutorial_using_tasks.html)
- [Plugins DSL](https://docs.gradle.org/current/userguide/plugins.html)
- [Declaring Repositories](https://docs.gradle.org/current/userguide/declaring_repositories.html)
- [Declaring Dependencies](https://docs.gradle.org/current/userguide/declaring_dependencies.html)
- [Authoring Tasks](https://docs.gradle.org/current/userguide/more_about_tasks.html)
- [Java Plugin](https://docs.gradle.org/current/userguide/java_plugin.html)
- [Application Plugin](https://docs.gradle.org/current/userguide/application_plugin.html)
- [Configuration Avoidance](https://docs.gradle.org/current/userguide/task_configuration_avoidance.html)

---

## Errores Comunes en Entrevistas

| Pregunta | Error Frecuente | Respuesta Correcta |
|----------|----------------|---------------------|
| Que contiene build.gradle? | "Las dependencias del proyecto" | Contiene la configuracion completa: plugins, metadatos, repositorios, dependencias, tareas y configuraciones de plugins |
| Diferencia entre settings.gradle y build.gradle? | Confundir sus roles | `settings.gradle` define la estructura del build (proyectos); `build.gradle` configura cada proyecto individual |
| Como se aplican plugins? | Usar `apply plugin:` | Se usa el bloque `plugins {}` al inicio del archivo (forma moderna y recomendada) |
| Que es el bloque repositories? | "Donde se suben las librerias" | Define de donde Gradle descarga las dependencias (Maven Central, repositorios privados, etc.) |
| Para que sirve Java Toolchain? | No conocerlo | Permite especificar la version exacta del JDK a usar, independientemente del JDK instalado en el sistema |
| Que es Configuration Avoidance? | No saber explicarlo | Es un patron que evita crear y configurar tareas que no se van a ejecutar, usando `tasks.register` en vez de `tasks.create` |
| Que pasa si no declaro repositories? | "Usa Maven Central por defecto" | Gradle NO tiene repositorios por defecto; sin `repositories {}`, no puede resolver ninguna dependencia |
| Orden de evaluacion? | No conocer las fases | Inicializacion (settings), Configuracion (build scripts), Ejecucion (tareas seleccionadas) |

---

[<- Anterior: Introduccion a Gradle](./01-introduccion-gradle.md) | [Siguiente: Dependencias ->](./03-dependencias.md)
