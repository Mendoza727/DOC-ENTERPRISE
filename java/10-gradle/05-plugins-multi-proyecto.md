# Plugins y Multi-Proyecto en Gradle

[<- Anterior: Tareas](./04-tareas.md) | [Siguiente: Spring Framework ->](../11-spring/README.md)

---

## Tabla de Contenidos

1. [Explicacion Teorica](#explicacion-teorica)
2. [Plugin java](#plugin-java)
3. [Plugin application](#plugin-application)
4. [Plugin spring-boot](#plugin-spring-boot)
5. [Otros Plugins Importantes](#otros-plugins-importantes)
6. [Builds Multi-Proyecto](#builds-multi-proyecto)
7. [includeBuild y Composite Builds](#includebuild-y-composite-builds)
8. [Cuando Usar y Cuando No Usar](#cuando-usar-y-cuando-no-usar)
9. [Ventajas y Desventajas](#ventajas-y-desventajas)
10. [Ejemplos de Codigo](#ejemplos-de-codigo)
11. [Errores Comunes](#errores-comunes)
12. [Buenas Practicas](#buenas-practicas)
13. [Diagramas](#diagramas)
14. [Checklist](#checklist)
15. [Enlaces Oficiales](#enlaces-oficiales)
16. [Errores Comunes en Entrevistas](#errores-comunes-en-entrevistas)

---

## Explicacion Teorica

### Que son los Plugins en Gradle

Los plugins son mecanismos de extension que agregan funcionalidad a un proyecto Gradle. Un plugin puede agregar tareas, configuraciones, convenciones y extensiones al modelo del proyecto. Permiten reutilizar logica de build entre proyectos sin duplicar codigo.

Gradle distingue entre dos tipos de plugins:

1. **Plugins de script**: Archivos `.gradle(.kts)` que se aplican con `apply from:`. Son simples pero no reutilizables fuera del proyecto.

2. **Plugins binarios**: Clases compiladas que implementan la interfaz `Plugin<Project>`. Son distribuibles y reutilizables.

### Que son los Builds Multi-Proyecto

Un build multi-proyecto es una estructura donde un proyecto raiz contiene multiples subproyectos, cada uno con su propio `build.gradle(.kts)`. Esto permite organizar aplicaciones grandes en modulos con responsabilidades separadas.

### Que son los Composite Builds

Los composite builds (builds compuestos) permiten combinar builds independientes como si fueran uno solo, usando `includeBuild`. Esto es util para desarrollar librerias y aplicaciones simultaneamente sin publicar a un repositorio.

---

## Plugin java

El plugin `java` es el plugin mas fundamental para proyectos Java. Agrega la capacidad de compilar codigo Java, ejecutar tests y generar JARs.

### Tareas que Agrega

| Tarea | Descripcion |
|-------|-------------|
| `compileJava` | Compila el codigo fuente Java en `src/main/java` |
| `processResources` | Copia recursos de `src/main/resources` al directorio de build |
| `classes` | Agrega compileJava y processResources |
| `compileTestJava` | Compila el codigo de test en `src/test/java` |
| `processTestResources` | Copia recursos de test |
| `testClasses` | Agrega compileTestJava y processTestResources |
| `test` | Ejecuta los tests unitarios |
| `jar` | Genera el archivo JAR |
| `javadoc` | Genera la documentacion Javadoc |
| `clean` | Elimina el directorio de build |
| `build` | Ejecuta check y assemble |
| `assemble` | Genera todos los artefactos |
| `check` | Ejecuta todas las verificaciones |

### Configuracion Tipica

```kotlin
plugins {
    java
}

java {
    // Fijar version de Java con Toolchain (recomendado)
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(17))
    }

    // Alternativa: source y target compatibility
    // sourceCompatibility = JavaVersion.VERSION_17
    // targetCompatibility = JavaVersion.VERSION_17

    // Generar JAR de fuentes y Javadoc
    withSourcesJar()
    withJavadocJar()
}

// Configurar encoding y opciones del compilador
tasks.compileJava {
    options.encoding = "UTF-8"
    options.compilerArgs.addAll(listOf(
        "-Xlint:unchecked",
        "-Xlint:deprecation",
        "-parameters"  // Preservar nombres de parametros
    ))
}
```

### Plugin java-library

Extiende el plugin `java` con la configuracion `api` para librerias que exponen tipos publicos.

```kotlin
plugins {
    `java-library`
}

dependencies {
    // API publica - visible para consumidores
    api("com.fasterxml.jackson.core:jackson-databind:2.16.1")

    // Implementacion interna - NO visible para consumidores
    implementation("com.google.guava:guava:32.1.3-jre")
}
```

| Plugin | Configuracion `api` | Caso de Uso |
|--------|---------------------|-------------|
| `java` | No disponible | Aplicaciones finales |
| `java-library` | Disponible | Librerias reutilizables |

---

## Plugin application

El plugin `application` extiende el plugin `java` para crear aplicaciones ejecutables. Agrega tareas para ejecutar la aplicacion y generar distribuciones.

### Tareas que Agrega

| Tarea | Descripcion |
|-------|-------------|
| `run` | Ejecuta la aplicacion |
| `startScripts` | Genera scripts de inicio (bash y bat) |
| `installDist` | Instala la distribucion en el directorio de build |
| `distZip` | Crea un archivo ZIP con la distribucion |
| `distTar` | Crea un archivo TAR con la distribucion |

### Configuracion

```kotlin
plugins {
    application
}

application {
    // Clase principal (obligatorio)
    mainClass.set("com.ejemplo.Main")

    // Argumentos de la JVM
    applicationDefaultJvmArgs = listOf(
        "-Xmx512m",
        "-Dfile.encoding=UTF-8"
    )

    // Nombre de la aplicacion (para scripts)
    applicationName = "mi-app"
}

// Personalizar la distribucion
distributions {
    main {
        distributionBaseName.set("mi-aplicacion")
        contents {
            from("config") {
                into("config")
            }
            from("README.md")
        }
    }
}
```

### Estructura de la Distribucion Generada

```
mi-aplicacion-1.0.0/
├── bin/
│   ├── mi-app          # Script bash
│   └── mi-app.bat      # Script Windows
├── lib/
│   ├── mi-app-1.0.0.jar
│   ├── guava-32.1.3-jre.jar
│   └── ... (dependencias)
├── config/
│   └── application.properties
└── README.md
```

---

## Plugin spring-boot

El plugin `org.springframework.boot` es el plugin oficial de Spring Boot para Gradle. Permite empaquetar aplicaciones como JARs ejecutables y proporciona integracion con el ecosistema Spring.

### Configuracion Basica

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.2.1"
    id("io.spring.dependency-management") version "1.1.4"
}

group = "com.empresa"
version = "1.0.0"

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("org.springframework.boot:spring-boot-starter-actuator")

    runtimeOnly("org.postgresql:postgresql")

    testImplementation("org.springframework.boot:spring-boot-starter-test")
}

tasks.test {
    useJUnitPlatform()
}
```

### Tareas que Agrega

| Tarea | Descripcion |
|-------|-------------|
| `bootJar` | Genera un JAR ejecutable con todas las dependencias embebidas |
| `bootRun` | Ejecuta la aplicacion Spring Boot directamente |
| `bootBuildImage` | Construye una imagen OCI (Docker) usando Cloud Native Buildpacks |
| `bootBuildInfo` | Genera el archivo `build-info.properties` |

### Configuracion Avanzada

```kotlin
// Configurar bootJar
tasks.bootJar {
    archiveFileName.set("${project.name}.jar")

    // Hacer el JAR ejecutable como script
    launchScript()

    // Excluir DevTools de produccion
    classpath = classpath.filter {
        !it.name.contains("spring-boot-devtools")
    }
}

// Configurar bootRun
tasks.bootRun {
    // Perfil activo
    systemProperty("spring.profiles.active", "dev")

    // Argumentos de JVM
    jvmArgs = listOf("-Xmx1g", "-XX:+UseG1GC")

    // Variables de entorno
    environment("SERVER_PORT", "8080")

    // Pasar argumentos de la linea de comandos
    // ./gradlew bootRun --args='--server.port=9090'
}

// Generar informacion de build
springBoot {
    buildInfo {
        properties {
            additional.set(mapOf(
                "encoding" to "UTF-8",
                "java.source" to java.sourceCompatibility.toString()
            ))
        }
    }
}

// Construir imagen Docker
tasks.bootBuildImage {
    imageName.set("empresa/${project.name}:${project.version}")
    environment.set(mapOf(
        "BP_JVM_VERSION" to "21",
        "BPE_JAVA_TOOL_OPTIONS" to "-XX:MaxDirectMemorySize=64M"
    ))
}
```

### Plugin spring-dependency-management

El plugin `io.spring.dependency-management` importa automaticamente el BOM de Spring Boot, eliminando la necesidad de especificar versiones para dependencias gestionadas por Spring.

```kotlin
// SIN dependency-management - necesitas versiones
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web:3.2.1")
    implementation("org.springframework:spring-core:6.1.2")
}

// CON dependency-management - versiones gestionadas automaticamente
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework:spring-core") // Version del BOM
}
```

---

## Otros Plugins Importantes

### Tabla de Plugins Populares

| Plugin | ID | Proposito |
|--------|----|-----------|
| Jacoco | `jacoco` | Cobertura de codigo |
| Checkstyle | `checkstyle` | Analisis de estilo de codigo |
| PMD | `pmd` | Deteccion de patrones problematicos |
| SpotBugs | `com.github.spotbugs` | Deteccion de bugs |
| Shadow | `com.github.johnrengelman.shadow` | Fat/Uber JARs |
| Jib | `com.google.cloud.tools.jib` | Imagenes Docker sin Dockerfile |
| Flyway | `org.flywaydb.flyway` | Migraciones de base de datos |
| Versions | `com.github.ben-manes.versions` | Verificar actualizaciones de dependencias |
| Maven Publish | `maven-publish` | Publicar a repositorios Maven |
| Protobuf | `com.google.protobuf` | Generacion de codigo Protobuf |
| OWASP | `org.owasp.dependencycheck` | Escaneo de vulnerabilidades |

### Ejemplo: Configuracion de Jacoco

```kotlin
plugins {
    java
    jacoco
}

jacoco {
    toolVersion = "0.8.11"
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
        rule {
            element = "CLASS"
            excludes = listOf(
                "com.ejemplo.config.*",
                "com.ejemplo.dto.*"
            )
            limit {
                counter = "LINE"
                minimum = "0.70".toBigDecimal()
            }
        }
    }
}

tasks.check {
    dependsOn(tasks.jacocoTestCoverageVerification)
}
```

---

## Builds Multi-Proyecto

Un build multi-proyecto permite organizar una aplicacion en modulos con responsabilidades separadas. El proyecto raiz coordina los subproyectos.

### Estructura Tipica

```
empresa-platform/
├── settings.gradle.kts
├── build.gradle.kts           # Proyecto raiz
├── gradle/
│   └── libs.versions.toml
├── common/
│   ├── build.gradle.kts
│   └── src/
├── api/
│   ├── build.gradle.kts
│   └── src/
├── service/
│   ├── build.gradle.kts
│   └── src/
└── web/
    ├── build.gradle.kts
    └── src/
```

### settings.gradle.kts

```kotlin
// settings.gradle.kts
rootProject.name = "empresa-platform"

// Incluir subproyectos
include("common")
include("api")
include("service")
include("web")

// Subproyectos anidados
// include("modulos:autenticacion")
// include("modulos:notificaciones")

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

### build.gradle.kts del Proyecto Raiz

```kotlin
// build.gradle.kts (raiz)
plugins {
    java
}

// Configuracion comun para TODOS los subproyectos
subprojects {
    apply(plugin = "java")

    group = "com.empresa.platform"

    java {
        toolchain {
            languageVersion.set(JavaLanguageVersion.of(21))
        }
    }

    tasks.compileJava {
        options.encoding = "UTF-8"
    }

    tasks.test {
        useJUnitPlatform()
    }

    dependencies {
        testImplementation("org.junit.jupiter:junit-jupiter:5.10.1")
        testImplementation("org.assertj:assertj-core:3.25.1")
        testRuntimeOnly("org.junit.platform:junit-platform-launcher")
    }
}

// Configuracion solo para proyectos especificos
project(":service") {
    dependencies {
        implementation(project(":common"))
        implementation(project(":api"))
    }
}
```

### Alternativa Moderna: Convention Plugins

En lugar de usar `subprojects` o `allprojects`, la practica recomendada es crear **convention plugins** en `buildSrc`.

```
empresa-platform/
├── buildSrc/
│   ├── build.gradle.kts
│   └── src/main/kotlin/
│       ├── empresa.java-conventions.gradle.kts
│       ├── empresa.library-conventions.gradle.kts
│       └── empresa.spring-boot-conventions.gradle.kts
├── settings.gradle.kts
├── common/
│   └── build.gradle.kts
├── api/
│   └── build.gradle.kts
└── service/
    └── build.gradle.kts
```

**buildSrc/build.gradle.kts**:
```kotlin
plugins {
    `kotlin-dsl`
}

repositories {
    gradlePluginPortal()
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-gradle-plugin:3.2.1")
}
```

**buildSrc/src/main/kotlin/empresa.java-conventions.gradle.kts**:
```kotlin
plugins {
    java
}

group = "com.empresa.platform"

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

repositories {
    mavenCentral()
}

tasks.compileJava {
    options.encoding = "UTF-8"
    options.compilerArgs.addAll(listOf("-parameters", "-Xlint:unchecked"))
}

tasks.test {
    useJUnitPlatform()
    testLogging {
        events("passed", "skipped", "failed")
    }
}

dependencies {
    "testImplementation"("org.junit.jupiter:junit-jupiter:5.10.1")
    "testImplementation"("org.assertj:assertj-core:3.25.1")
    "testRuntimeOnly"("org.junit.platform:junit-platform-launcher")
}
```

**buildSrc/src/main/kotlin/empresa.spring-boot-conventions.gradle.kts**:
```kotlin
plugins {
    id("empresa.java-conventions")
    id("org.springframework.boot")
    id("io.spring.dependency-management")
}

dependencies {
    "implementation"("org.springframework.boot:spring-boot-starter-actuator")
    "testImplementation"("org.springframework.boot:spring-boot-starter-test")
}
```

**service/build.gradle.kts** (usando convention plugin):
```kotlin
plugins {
    id("empresa.spring-boot-conventions")
}

dependencies {
    implementation(project(":common"))
    implementation(project(":api"))
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    runtimeOnly("org.postgresql:postgresql")
}
```

### Dependencias entre Subproyectos

```kotlin
// service/build.gradle.kts
dependencies {
    // Dependencia de otro subproyecto
    implementation(project(":common"))
    implementation(project(":api"))

    // api() si los tipos del subproyecto se exponen en tu API publica
    // (requiere java-library)
    api(project(":api"))
}
```

### Comparativa: subprojects vs Convention Plugins

| Aspecto | `subprojects`/`allprojects` | Convention Plugins |
|---------|---------------------------|-------------------|
| Ubicacion | `build.gradle.kts` raiz | `buildSrc/` |
| Reutilizacion | Solo en el proyecto actual | Compartible entre proyectos |
| Tipado | Limitado | Completo (Kotlin) |
| Configuration Avoidance | No | Si |
| Mantenibilidad | Se complica con muchos modulos | Modular y organizado |
| Recomendacion oficial | Legacy | Recomendado |
| Testing | Dificil | Posible con TestKit |

---

## includeBuild y Composite Builds

Los composite builds permiten combinar builds independientes. Es especialmente util cuando se desarrolla una libreria y una aplicacion simultaneamente.

### includeBuild

```kotlin
// settings.gradle.kts de la aplicacion
rootProject.name = "mi-aplicacion"

// Incluir un build externo (libreria en desarrollo)
includeBuild("../mi-libreria") {
    dependencySubstitution {
        // Reemplazar la dependencia de Maven por el build local
        substitute(module("com.empresa:mi-libreria"))
            .using(project(":"))
    }
}

includeBuild("../otra-libreria")
```

### Estructura de Composite Build

```
workspace/
├── mi-libreria/              # Build independiente
│   ├── settings.gradle.kts
│   ├── build.gradle.kts
│   └── src/
├── otra-libreria/             # Build independiente
│   ├── settings.gradle.kts
│   ├── build.gradle.kts
│   └── src/
└── mi-aplicacion/             # Build principal
    ├── settings.gradle.kts    # includeBuild("../mi-libreria")
    ├── build.gradle.kts
    └── src/
```

### Caso de Uso: Desarrollo de Plugin

```kotlin
// settings.gradle.kts
rootProject.name = "mi-proyecto"

// Incluir plugin en desarrollo
includeBuild("../mi-gradle-plugin")

// El plugin se aplica como si estuviera publicado
// build.gradle.kts
plugins {
    id("com.empresa.mi-plugin")
}
```

### Diferencia entre include e includeBuild

| Aspecto | `include` | `includeBuild` |
|---------|-----------|----------------|
| Relacion | Subproyecto del mismo build | Build independiente |
| settings.gradle | Comparten el mismo | Cada uno tiene el suyo |
| Ciclo de vida | Mismo ciclo de build | Ciclos de build separados |
| Publicacion | No se puede publicar individualmente | Se puede publicar independientemente |
| Caso de uso | Modulos de una misma aplicacion | Librerias en desarrollo, plugins |
| Referencia | `project(":modulo")` | Sustitucion de dependencia |

---

## Cuando Usar y Cuando No Usar

### Cuando Usar Multi-Proyecto

- Aplicaciones con multiples modulos logicos (API, servicio, web)
- Monorepos con multiples microservicios
- Librerias con modulos separados (core, extensions, integrations)
- Cuando se necesita compartir codigo entre subproyectos

### Cuando No Usar Multi-Proyecto

- Aplicaciones pequenas con un solo modulo
- Microservicios verdaderamente independientes (usar builds separados)
- Cuando la complejidad adicional no se justifica
- Equipos distribuidos que trabajan en modulos independientes

### Cuando Usar Composite Builds

- Desarrollo simultaneo de libreria y aplicacion
- Desarrollo de plugins de Gradle
- Testing de librerias antes de publicar
- Monorepos donde cada equipo tiene su propio build

### Cuando No Usar Composite Builds

- Dependencias estables que no cambian frecuentemente
- Equipos que no desarrollan las librerias internamente
- Cuando las dependencias estan en un repositorio bien gestionado

---

## Ventajas y Desventajas

### Ventajas de Plugins

| Ventaja | Descripcion |
|---------|-------------|
| Reutilizacion | Logica de build compartida entre proyectos |
| Estandarizacion | Convenciones consistentes en la organizacion |
| Encapsulamiento | Complejidad oculta detras de una API simple |
| Ecosistema | Miles de plugins disponibles en Gradle Plugin Portal |

### Desventajas de Plugins

| Desventaja | Descripcion |
|------------|-------------|
| Compatibilidad | Actualizaciones de Gradle pueden romper plugins |
| Debugging | Errores dentro de plugins son dificiles de depurar |
| Opacidad | Puede ser dificil entender que hace un plugin por dentro |
| Dependencias | Plugins pueden traer dependencias no deseadas |

### Ventajas de Multi-Proyecto

| Ventaja | Descripcion |
|---------|-------------|
| Modularidad | Separacion clara de responsabilidades |
| Builds parciales | Solo construir lo que cambio |
| Reutilizacion | Codigo compartido entre modulos |
| Paralelizacion | Modulos independientes se construyen en paralelo |

### Desventajas de Multi-Proyecto

| Desventaja | Descripcion |
|------------|-------------|
| Complejidad | Configuracion mas compleja que un proyecto simple |
| Tiempos de configuracion | La fase de configuracion es mas lenta |
| Dependencias circulares | Facil caer en dependencias circulares |
| Curva de aprendizaje | Requiere entender el modelo de proyecto de Gradle |

---

## Ejemplos de Codigo

### Ejemplo Simple: Multi-Proyecto con Dos Modulos

**settings.gradle.kts**:
```kotlin
rootProject.name = "mi-app"
include("core", "web")
```

**build.gradle.kts (raiz)**:
```kotlin
subprojects {
    apply(plugin = "java")

    group = "com.ejemplo"
    version = "1.0.0"

    repositories {
        mavenCentral()
    }

    java {
        toolchain {
            languageVersion.set(JavaLanguageVersion.of(17))
        }
    }

    tasks.test {
        useJUnitPlatform()
    }
}
```

**core/build.gradle.kts**:
```kotlin
plugins {
    `java-library`
}

dependencies {
    api("com.fasterxml.jackson.core:jackson-databind:2.16.1")
    implementation("org.apache.commons:commons-lang3:3.14.0")
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.1")
}
```

**web/build.gradle.kts**:
```kotlin
plugins {
    java
    application
}

dependencies {
    implementation(project(":core"))
    implementation("io.javalin:javalin:5.6.3")
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.1")
}

application {
    mainClass.set("com.ejemplo.web.Server")
}
```

### Ejemplo Empresarial: Plataforma Multi-Modulo con Convention Plugins

**settings.gradle.kts**:
```kotlin
rootProject.name = "empresa-platform"

include(
    "platform-common",
    "platform-api",
    "platform-persistence",
    "platform-service",
    "platform-web",
    "platform-batch"
)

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

**buildSrc/src/main/kotlin/empresa.java-conventions.gradle.kts**:
```kotlin
plugins {
    java
    jacoco
    checkstyle
}

group = "com.empresa.platform"

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
    withSourcesJar()
}

tasks.compileJava {
    options.encoding = "UTF-8"
    options.compilerArgs.addAll(listOf("-parameters", "-Xlint:all"))
}

tasks.test {
    useJUnitPlatform()
    maxHeapSize = "1g"
    finalizedBy(tasks.jacocoTestReport)
}

tasks.jacocoTestReport {
    reports {
        xml.required.set(true)
        html.required.set(true)
    }
}

checkstyle {
    toolVersion = "10.12.5"
    maxWarnings = 0
}

dependencies {
    "compileOnly"("org.projectlombok:lombok:1.18.30")
    "annotationProcessor"("org.projectlombok:lombok:1.18.30")
    "testCompileOnly"("org.projectlombok:lombok:1.18.30")
    "testAnnotationProcessor"("org.projectlombok:lombok:1.18.30")

    "testImplementation"("org.junit.jupiter:junit-jupiter:5.10.1")
    "testImplementation"("org.assertj:assertj-core:3.25.1")
    "testImplementation"("org.mockito:mockito-core:5.8.0")
    "testImplementation"("org.mockito:mockito-junit-jupiter:5.8.0")
    "testRuntimeOnly"("org.junit.platform:junit-platform-launcher")
}
```

**platform-common/build.gradle.kts**:
```kotlin
plugins {
    id("empresa.java-conventions")
    `java-library`
}

dependencies {
    api("com.fasterxml.jackson.core:jackson-databind:2.16.1")
    api("jakarta.validation:jakarta.validation-api:3.0.2")
    implementation("org.apache.commons:commons-lang3:3.14.0")
}
```

**platform-service/build.gradle.kts**:
```kotlin
plugins {
    id("empresa.java-conventions")
    id("org.springframework.boot") version "3.2.1"
    id("io.spring.dependency-management") version "1.1.4"
}

dependencies {
    implementation(project(":platform-common"))
    implementation(project(":platform-api"))
    implementation(project(":platform-persistence"))

    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    implementation("org.springframework.boot:spring-boot-starter-cache")

    implementation("org.mapstruct:mapstruct:1.5.5.Final")
    annotationProcessor("org.mapstruct:mapstruct-processor:1.5.5.Final")

    testImplementation("org.springframework.boot:spring-boot-starter-test")
}

tasks.bootJar {
    archiveFileName.set("platform-service.jar")
    launchScript()
}
```

---

## Errores Comunes

| Error | Descripcion | Solucion |
|-------|-------------|----------|
| No incluir subproyecto en settings | Gradle no reconoce el modulo | Agregar `include("modulo")` en `settings.gradle.kts` |
| Dependencia circular entre modulos | A depende de B y B depende de A | Extraer codigo comun a un tercer modulo |
| Usar `allprojects` para configurar plugins | Aplica plugins innecesarios al proyecto raiz | Usar `subprojects` o convention plugins |
| No usar `repositoriesMode` | Repositorios duplicados en subproyectos | Usar `dependencyResolutionManagement` en settings |
| Plugin version en subproyecto multi-proyecto | Error de version conflictiva | Centralizar versiones en `pluginManagement` |
| `includeBuild` sin `dependencySubstitution` | La dependencia no se sustituye | Configurar `dependencySubstitution` correctamente |
| Usar `subprojects` en vez de convention plugins | Configuracion fragil y no reutilizable | Migrar a convention plugins en `buildSrc` |
| No declarar plugin `java-library` en librerias | No se puede usar `api` | Usar `java-library` en modulos que exponen API publica |

---

## Buenas Practicas

1. **Usar Convention Plugins**: En lugar de `subprojects`/`allprojects`, crear convention plugins en `buildSrc`.

2. **Centralizar configuracion de repositorios**: Usar `dependencyResolutionManagement` en `settings.gradle.kts`.

3. **Centralizar versiones de plugins**: Usar `pluginManagement` en `settings.gradle.kts`.

4. **Minimizar dependencias entre modulos**: Cada modulo debe tener una responsabilidad clara.

5. **Usar `java-library` para modulos de libreria**: Distinguir entre `api` e `implementation`.

6. **Evitar logica en el build.gradle raiz**: Usar convention plugins para configuracion compartida.

7. **Usar Version Catalogs**: Centralizar versiones de dependencias en `gradle/libs.versions.toml`.

8. **Configurar builds paralelos**: Agregar `org.gradle.parallel=true` en `gradle.properties`.

9. **Usar composite builds para librerias en desarrollo**: En vez de `mavenLocal()`.

10. **Documentar la estructura del proyecto**: Explicar la relacion entre modulos.

```properties
# gradle.properties - Optimizaciones para multi-proyecto
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.daemon=true
org.gradle.configureondemand=true
org.gradle.jvmargs=-Xmx4g -XX:+HeapDumpOnOutOfMemoryError
```

---

## Diagramas

### Estructura de Build Multi-Proyecto

```mermaid
graph TB
    ROOT[Proyecto Raiz<br>settings.gradle.kts<br>build.gradle.kts]

    ROOT --> COMMON[platform-common<br>java-library]
    ROOT --> API[platform-api<br>java-library]
    ROOT --> PERSIST[platform-persistence<br>java-library]
    ROOT --> SERVICE[platform-service<br>spring-boot]
    ROOT --> WEB[platform-web<br>spring-boot]
    ROOT --> BATCH[platform-batch<br>application]

    API --> COMMON
    PERSIST --> COMMON
    SERVICE --> API
    SERVICE --> PERSIST
    SERVICE --> COMMON
    WEB --> SERVICE
    BATCH --> SERVICE
```

### Flujo de Composite Build

```mermaid
sequenceDiagram
    participant APP as mi-aplicacion
    participant LIB as mi-libreria (includeBuild)
    participant REPO as Maven Central

    APP->>APP: Leer settings.gradle.kts
    APP->>LIB: includeBuild detectado
    LIB->>LIB: Compilar mi-libreria
    APP->>APP: Sustituir dependencia
    APP->>REPO: Descargar otras dependencias
    APP->>APP: Compilar mi-aplicacion
    APP->>APP: Build completo
```

### Convention Plugins vs subprojects

```mermaid
graph LR
    subgraph "Enfoque Legacy"
        R1[build.gradle.kts raiz] -->|subprojects| S1[modulo-a]
        R1 -->|subprojects| S2[modulo-b]
        R1 -->|subprojects| S3[modulo-c]
    end

    subgraph "Enfoque Moderno"
        BS[buildSrc] --> CP1[java-conventions]
        BS --> CP2[spring-conventions]
        BS --> CP3[library-conventions]
        M1[modulo-a] -->|aplica| CP1
        M2[modulo-b] -->|aplica| CP2
        M3[modulo-c] -->|aplica| CP3
    end
```

---

## Checklist

- [ ] Conocer los plugins core: java, java-library, application
- [ ] Saber configurar el plugin spring-boot correctamente
- [ ] Entender la diferencia entre java y java-library
- [ ] Saber crear un build multi-proyecto con settings.gradle
- [ ] Conocer las tareas del plugin application: run, distZip, installDist
- [ ] Conocer las tareas del plugin spring-boot: bootJar, bootRun, bootBuildImage
- [ ] Saber crear convention plugins en buildSrc
- [ ] Entender la diferencia entre include e includeBuild
- [ ] Saber usar composite builds para desarrollo de librerias
- [ ] Configurar dependencyResolutionManagement en settings
- [ ] Usar pluginManagement para centralizar versiones de plugins
- [ ] Configurar gradle.properties para builds paralelos y cache
- [ ] Saber cuando usar subprojects vs convention plugins
- [ ] Poder explicar la sustitucion de dependencias en composite builds

---

## Enlaces Oficiales

- [Using Plugins](https://docs.gradle.org/current/userguide/plugins.html)
- [Java Plugin](https://docs.gradle.org/current/userguide/java_plugin.html)
- [Java Library Plugin](https://docs.gradle.org/current/userguide/java_library_plugin.html)
- [Application Plugin](https://docs.gradle.org/current/userguide/application_plugin.html)
- [Multi-Project Builds](https://docs.gradle.org/current/userguide/multi_project_builds.html)
- [Composite Builds](https://docs.gradle.org/current/userguide/composite_builds.html)
- [Sharing Build Logic](https://docs.gradle.org/current/userguide/sharing_build_logic_between_subprojects.html)
- [Convention Plugins](https://docs.gradle.org/current/samples/sample_convention_plugins.html)
- [Spring Boot Gradle Plugin](https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/htmlsingle/)
- [Gradle Plugin Portal](https://plugins.gradle.org/)
- [Plugin Management](https://docs.gradle.org/current/userguide/plugins.html#sec:plugin_management)

---

## Errores Comunes en Entrevistas

| Pregunta | Error Frecuente | Respuesta Correcta |
|----------|----------------|---------------------|
| Diferencia entre java y java-library? | "Son iguales" | `java-library` agrega la configuracion `api` para exponer dependencias transitivas a consumidores |
| Que hace el plugin application? | "Compila Java" | Agrega tareas para ejecutar la app (`run`), generar scripts de inicio y crear distribuciones (`distZip`, `distTar`) |
| Que hace bootJar? | "Genera un JAR normal" | Genera un fat JAR ejecutable con todas las dependencias embebidas y un class loader especial de Spring Boot |
| Que son convention plugins? | No conocerlos | Son plugins en `buildSrc` que encapsulan configuracion comun, reemplazando `subprojects`/`allprojects` de forma modular |
| Diferencia entre include e includeBuild? | Confundirlos | `include` agrega subproyectos al mismo build; `includeBuild` combina builds independientes con sustitucion de dependencias |
| Para que sirve pluginManagement? | "Para instalar plugins" | Centraliza la configuracion de repositorios y versiones de plugins en `settings.gradle.kts` |
| Que es un composite build? | No saber explicarlo | Es la combinacion de builds independientes usando `includeBuild`, permitiendo desarrollo simultaneo sin publicar a un repositorio |
| Cuando usar multi-proyecto? | "Siempre" | Cuando la aplicacion tiene modulos logicos que comparten codigo; para microservicios independientes es mejor builds separados |
| Que es dependency-management de Spring? | Confundir con Gradle nativo | Es un plugin de Spring que importa el BOM de Spring Boot para gestionar versiones de dependencias automaticamente |

---

[<- Anterior: Tareas](./04-tareas.md) | [Siguiente: Spring Framework ->](../11-spring/README.md)
