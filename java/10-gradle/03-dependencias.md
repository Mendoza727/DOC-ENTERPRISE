# Dependencias en Gradle

[<- Anterior: Estructura de build.gradle](./02-build-gradle.md) | [Siguiente: Tareas ->](./04-tareas.md)

---

## Tabla de Contenidos

1. [Explicacion Teorica](#explicacion-teorica)
2. [Configuraciones de Dependencias](#configuraciones-de-dependencias)
3. [implementation vs api](#implementation-vs-api)
4. [compileOnly y runtimeOnly](#compileonly-y-runtimeonly)
5. [testImplementation](#testimplementation)
6. [Version Catalogs](#version-catalogs)
7. [Cuando Usar Cada Configuracion](#cuando-usar-cada-configuracion)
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

La gestion de dependencias es una de las funcionalidades mas importantes de Gradle. Permite declarar las librerias externas que necesita el proyecto, y Gradle se encarga de descargarlas, resolver conflictos de version y organizarlas en el classpath correcto.

### Conceptos Fundamentales

**Dependencia**: Un artefacto externo (JAR, AAR, etc.) que el proyecto necesita para compilar, ejecutar o testear.

**Configuracion**: Define el alcance (scope) de una dependencia, es decir, cuando y como esta disponible. Cada configuracion genera un classpath diferente.

**Dependencia transitiva**: Una dependencia que es requerida por otra dependencia. Por ejemplo, si A depende de B y B depende de C, entonces C es una dependencia transitiva de A.

**Resolucion de dependencias**: El proceso por el cual Gradle determina que version de cada dependencia utilizar, especialmente cuando hay conflictos de versiones.

### Coordenadas de una Dependencia

Cada dependencia se identifica por tres coordenadas (GAV):

```
group:artifact:version
```

Ejemplo: `org.springframework.boot:spring-boot-starter-web:3.2.1`

- **group**: Identificador de la organizacion (`org.springframework.boot`)
- **artifact**: Nombre del modulo (`spring-boot-starter-web`)
- **version**: Version especifica (`3.2.1`)

---

## Configuraciones de Dependencias

Gradle define varias configuraciones para controlar el alcance de las dependencias. Las principales son:

### Tabla Resumen de Configuraciones

| Configuracion | Compilacion | Runtime | Transitiva | Caso de Uso |
|--------------|-------------|---------|-----------|-------------|
| `implementation` | Si | Si | No | Dependencias internas del modulo |
| `api` | Si | Si | Si | API publica de una libreria |
| `compileOnly` | Si | No | No | Anotaciones, Lombok, Servlet API |
| `runtimeOnly` | No | Si | No | Drivers JDBC, implementaciones SLF4J |
| `testImplementation` | Solo tests | Solo tests | No | Frameworks de testing |
| `testRuntimeOnly` | No | Solo tests | No | Engines de testing |
| `testCompileOnly` | Solo tests | No | No | Anotaciones solo para tests |
| `annotationProcessor` | Compilacion | No | No | Procesadores de anotaciones |

> **Nota**: La configuracion `api` solo esta disponible con el plugin `java-library`.

---

## implementation vs api

Esta es una de las distinciones mas importantes en Gradle y una fuente frecuente de confusion.

### implementation

La dependencia esta disponible en compilacion y runtime del modulo actual, pero **no se expone** a los consumidores del modulo. Si el modulo A usa `implementation("lib-X")`, y el modulo B depende del modulo A, el modulo B **no puede ver** lib-X.

```kotlin
// modulo-servicio/build.gradle.kts
plugins {
    `java-library`
}

dependencies {
    // Guava es interna - los consumidores no la ven
    implementation("com.google.guava:guava:32.1.3-jre")
}
```

### api

La dependencia esta disponible en compilacion y runtime del modulo actual **y tambien** se expone a los consumidores del modulo. Si el modulo A usa `api("lib-X")`, y el modulo B depende del modulo A, el modulo B **si puede ver** lib-X.

```kotlin
// modulo-comun/build.gradle.kts
plugins {
    `java-library`
}

dependencies {
    // Los tipos de Jackson se usan en la API publica
    api("com.fasterxml.jackson.core:jackson-databind:2.16.1")

    // Guava es interna del modulo
    implementation("com.google.guava:guava:32.1.3-jre")
}
```

### Regla de Oro

- Si un tipo de la dependencia aparece en la interfaz publica de tu modulo (metodos publicos, tipos de retorno, parametros), usa `api`.
- Si la dependencia se usa solo internamente, usa `implementation`.

### Impacto en Recompilacion

| Cambio en... | `implementation` | `api` |
|-------------|-----------------|-------|
| La dependencia cambia | Solo recompila el modulo actual | Recompila el modulo actual Y todos los que dependen de el |
| Velocidad de build | Mas rapido | Mas lento (propagacion) |
| Encapsulamiento | Mejor | Menor |

---

## compileOnly y runtimeOnly

### compileOnly

La dependencia esta disponible solo durante la compilacion, pero **no se incluye** en el runtime. Es el equivalente al scope `provided` de Maven.

```kotlin
dependencies {
    // Lombok: genera codigo en compilacion, no se necesita en runtime
    compileOnly("org.projectlombok:lombok:1.18.30")
    annotationProcessor("org.projectlombok:lombok:1.18.30")

    // Servlet API: la provee el contenedor (Tomcat, Jetty)
    compileOnly("jakarta.servlet:jakarta.servlet-api:6.0.0")

    // SpotBugs annotations
    compileOnly("com.github.spotbugs:spotbugs-annotations:4.8.3")
}
```

### runtimeOnly

La dependencia esta disponible solo en runtime, pero **no se puede usar** en compilacion. Util para implementaciones concretas de interfaces que se resuelven en tiempo de ejecucion.

```kotlin
dependencies {
    // API de logging (compilacion)
    implementation("org.slf4j:slf4j-api:2.0.9")

    // Implementacion de logging (runtime)
    runtimeOnly("ch.qos.logback:logback-classic:1.4.14")

    // Driver JDBC (runtime, se carga por reflexion)
    runtimeOnly("org.postgresql:postgresql:42.7.1")
    runtimeOnly("com.mysql:mysql-connector-j:8.2.0")
}
```

---

## testImplementation

Las configuraciones de test extienden a las configuraciones principales. `testImplementation` extiende `implementation`, lo que significa que todas las dependencias de `implementation` tambien estan disponibles en los tests.

```kotlin
dependencies {
    // Dependencias de produccion (tambien disponibles en tests)
    implementation("org.springframework.boot:spring-boot-starter-web")

    // Dependencias solo para tests
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.1")
    testImplementation("org.mockito:mockito-core:5.8.0")
    testImplementation("org.mockito:mockito-junit-jupiter:5.8.0")
    testImplementation("org.assertj:assertj-core:3.25.1")
    testImplementation("org.springframework.boot:spring-boot-starter-test")

    // Engine de JUnit (solo runtime de tests)
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")

    // Lombok en tests
    testCompileOnly("org.projectlombok:lombok:1.18.30")
    testAnnotationProcessor("org.projectlombok:lombok:1.18.30")
}
```

### Jerarquia de Configuraciones de Test

```
testImplementation extiende implementation
testCompileOnly extiende compileOnly
testRuntimeOnly extiende runtimeOnly
```

---

## Version Catalogs

Los Version Catalogs (Catalogos de Versiones) son una funcionalidad introducida en Gradle 7.0 que permite centralizar las versiones de dependencias en un archivo TOML. Es la forma recomendada para gestionar versiones en proyectos multi-modulo.

### Archivo gradle/libs.versions.toml

```toml
# gradle/libs.versions.toml

[versions]
spring-boot = "3.2.1"
spring-dependency-management = "1.1.4"
junit-jupiter = "5.10.1"
mockito = "5.8.0"
assertj = "3.25.1"
lombok = "1.18.30"
mapstruct = "1.5.5.Final"
jackson = "2.16.1"
slf4j = "2.0.9"
logback = "1.4.14"
postgresql = "42.7.1"
testcontainers = "1.19.3"
guava = "32.1.3-jre"
spotbugs = "4.8.3"

[libraries]
# Spring Boot
spring-boot-starter-web = { module = "org.springframework.boot:spring-boot-starter-web" }
spring-boot-starter-data-jpa = { module = "org.springframework.boot:spring-boot-starter-data-jpa" }
spring-boot-starter-validation = { module = "org.springframework.boot:spring-boot-starter-validation" }
spring-boot-starter-actuator = { module = "org.springframework.boot:spring-boot-starter-actuator" }
spring-boot-starter-test = { module = "org.springframework.boot:spring-boot-starter-test" }

# Jackson
jackson-databind = { module = "com.fasterxml.jackson.core:jackson-databind", version.ref = "jackson" }

# Testing
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter", version.ref = "junit-jupiter" }
mockito-core = { module = "org.mockito:mockito-core", version.ref = "mockito" }
mockito-junit = { module = "org.mockito:mockito-junit-jupiter", version.ref = "mockito" }
assertj-core = { module = "org.assertj:assertj-core", version.ref = "assertj" }

# Utilidades
lombok = { module = "org.projectlombok:lombok", version.ref = "lombok" }
mapstruct = { module = "org.mapstruct:mapstruct", version.ref = "mapstruct" }
mapstruct-processor = { module = "org.mapstruct:mapstruct-processor", version.ref = "mapstruct" }
guava = { module = "com.google.guava:guava", version.ref = "guava" }

# Logging
slf4j-api = { module = "org.slf4j:slf4j-api", version.ref = "slf4j" }
logback-classic = { module = "ch.qos.logback:logback-classic", version.ref = "logback" }

# Base de datos
postgresql = { module = "org.postgresql:postgresql", version.ref = "postgresql" }

# Testcontainers
testcontainers-junit = { module = "org.testcontainers:junit-jupiter", version.ref = "testcontainers" }
testcontainers-postgresql = { module = "org.testcontainers:postgresql", version.ref = "testcontainers" }

[bundles]
testing = ["junit-jupiter", "mockito-core", "mockito-junit", "assertj-core"]
testcontainers = ["testcontainers-junit", "testcontainers-postgresql"]
spring-web = ["spring-boot-starter-web", "spring-boot-starter-validation", "spring-boot-starter-actuator"]

[plugins]
spring-boot = { id = "org.springframework.boot", version.ref = "spring-boot" }
spring-dependency-management = { id = "io.spring.dependency-management", version.ref = "spring-dependency-management" }
```

### Uso en build.gradle.kts

```kotlin
// build.gradle.kts - usando Version Catalog
plugins {
    java
    alias(libs.plugins.spring.boot)
    alias(libs.plugins.spring.dependency.management)
}

dependencies {
    // Usar librerias individuales
    implementation(libs.spring.boot.starter.web)
    implementation(libs.spring.boot.starter.data.jpa)
    implementation(libs.jackson.databind)

    // Usar bundles (grupos de dependencias)
    implementation(libs.bundles.spring.web)

    runtimeOnly(libs.postgresql)
    runtimeOnly(libs.logback.classic)

    compileOnly(libs.lombok)
    annotationProcessor(libs.lombok)

    // Bundle de testing
    testImplementation(libs.bundles.testing)
    testImplementation(libs.bundles.testcontainers)
}
```

### Tabla: Version Catalogs vs Otras Estrategias

| Estrategia | Centralizacion | Autocompletado IDE | Multi-proyecto | Compartible |
|-----------|---------------|-------------------|---------------|-------------|
| Version Catalogs (TOML) | Excelente | Si | Si | Si (via plugin) |
| Variables en buildSrc | Buena | Si | Si | No |
| ext/extra properties | Parcial | No | Parcial | No |
| Variables en build.gradle | No | No | No | No |
| BOM/Platform | Buena (solo versiones) | No | Si | Si |

---

## Cuando Usar Cada Configuracion

### Arbol de Decision

```
Necesito esta dependencia para...

├── Compilar Y ejecutar mi modulo?
│   ├── Mis tipos publicos la exponen? → api
│   └── Es interna del modulo? → implementation
│
├── Solo compilar (el runtime la provee)?
│   └── compileOnly
│
├── Solo ejecutar (se carga por reflexion/SPI)?
│   └── runtimeOnly
│
├── Solo para tests?
│   ├── Compilar tests? → testImplementation
│   ├── Solo runtime de tests? → testRuntimeOnly
│   └── Solo compilar tests? → testCompileOnly
│
└── Procesar anotaciones?
    └── annotationProcessor
```

---

## Ventajas y Desventajas

### Ventajas del Sistema de Dependencias de Gradle

| Ventaja | Descripcion |
|---------|-------------|
| Configuraciones granulares | Control fino del classpath con `implementation`, `api`, etc. |
| Resolucion inteligente | Manejo automatico de conflictos de version |
| Version Catalogs | Centralizacion elegante de versiones |
| BOM/Platform | Gestion de versiones coordinadas |
| Cache local | Descarga una vez, reutiliza siempre |
| Dependencias dinamicas | Soporte para rangos de version (con precaucion) |

### Desventajas

| Desventaja | Descripcion |
|------------|-------------|
| Complejidad | Muchas configuraciones pueden confundir al principio |
| Migracion desde Maven | `compile` -> `implementation/api` requiere analisis |
| Versiones dinamicas | Pueden causar builds no reproducibles |
| Conflictos silenciosos | Gradle elige la version mas alta por defecto |

---

## Ejemplos de Codigo

### Ejemplo Simple: Aplicacion con Dependencias Basicas

```kotlin
// build.gradle.kts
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
    // Libreria de utilidades
    implementation("org.apache.commons:commons-lang3:3.14.0")

    // Logging
    implementation("org.slf4j:slf4j-api:2.0.9")
    runtimeOnly("ch.qos.logback:logback-classic:1.4.14")

    // JSON
    implementation("com.google.code.gson:gson:2.10.1")

    // Testing
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.1")
    testImplementation("org.assertj:assertj-core:3.25.1")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

application {
    mainClass.set("com.ejemplo.App")
}

tasks.test {
    useJUnitPlatform()
}
```

### Ejemplo Empresarial: Multi-Modulo con Version Catalog

**gradle/libs.versions.toml** (ver seccion Version Catalogs arriba)

**Modulo API (api/build.gradle.kts)**:

```kotlin
plugins {
    `java-library`
}

dependencies {
    // Jackson es parte de la API publica (DTOs)
    api(libs.jackson.databind)

    // Validacion en API publica
    api("jakarta.validation:jakarta.validation-api:3.0.2")

    // Guava es interna
    implementation(libs.guava)

    testImplementation(libs.bundles.testing)
}
```

**Modulo Service (service/build.gradle.kts)**:

```kotlin
plugins {
    java
    alias(libs.plugins.spring.boot)
    alias(libs.plugins.spring.dependency.management)
}

dependencies {
    // Depende del modulo API
    implementation(project(":api"))

    // Spring Boot
    implementation(libs.bundles.spring.web)
    implementation(libs.spring.boot.starter.data.jpa)

    // Base de datos
    runtimeOnly(libs.postgresql)

    // Lombok
    compileOnly(libs.lombok)
    annotationProcessor(libs.lombok)

    // MapStruct
    implementation(libs.mapstruct)
    annotationProcessor(libs.mapstruct.processor)

    // Testing
    testImplementation(libs.spring.boot.starter.test)
    testImplementation(libs.bundles.testcontainers)
}
```

### Gestion de Conflictos de Version

```kotlin
configurations.all {
    resolutionStrategy {
        // Forzar una version especifica
        force("com.google.guava:guava:32.1.3-jre")

        // Fallar si hay conflictos (en vez de elegir la mas alta)
        failOnVersionConflict()

        // Preferir modulos del proyecto sobre dependencias externas
        preferProjectModules()

        // Cache de dependencias dinamicas
        cacheDynamicVersionsFor(10, "minutes")
        cacheChangingModulesFor(0, "seconds")
    }
}

// Excluir dependencias transitivas globalmente
configurations.all {
    exclude(group = "commons-logging", module = "commons-logging")
}
```

### Uso de BOM (Bill of Materials)

```kotlin
dependencies {
    // Importar BOM - gestiona versiones de todo Spring Boot
    implementation(platform("org.springframework.boot:spring-boot-dependencies:3.2.1"))

    // Ya no necesitan version
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")

    // BOM de Testcontainers
    testImplementation(platform("org.testcontainers:testcontainers-bom:1.19.3"))
    testImplementation("org.testcontainers:postgresql")
    testImplementation("org.testcontainers:junit-jupiter")
}
```

---

## Errores Comunes

| Error | Descripcion | Solucion |
|-------|-------------|----------|
| Usar `implementation` cuando deberia ser `api` | Los consumidores no ven tipos necesarios | Si el tipo aparece en tu API publica, usar `api` |
| Usar `api` para todo | Rompe encapsulamiento, builds lentos | Usar `api` solo cuando el tipo esta en la interfaz publica |
| No declarar `annotationProcessor` | Lombok o MapStruct no funcionan | Agregar `annotationProcessor` ademas de `compileOnly` |
| Versiones hardcodeadas | Duplicacion, dificil actualizar | Usar Version Catalogs o variables |
| Usar `compile` (eliminado) | Error de build en Gradle 7+ | Migrar a `implementation` o `api` |
| Dependencias dinamicas en produccion | `implementation("lib:+")` causa builds no reproducibles | Siempre fijar versiones exactas |
| No excluir transitivas problematicas | Conflictos de classpath en runtime | Usar `exclude` o `resolutionStrategy` |
| Confundir `platform` con `implementation` | BOM no funciona correctamente | `platform()` solo importa restricciones de version |

---

## Buenas Practicas

1. **Usar `implementation` por defecto**: Solo cambiar a `api` cuando sea necesario.

2. **Centralizar versiones con Version Catalogs**: Archivo `gradle/libs.versions.toml`.

3. **Usar bundles para grupos de dependencias**: Simplifica la declaracion.

4. **Revisar dependencias periodicamente**: `./gradlew dependencies` para ver el arbol completo.

5. **Usar BOMs cuando esten disponibles**: Spring Boot, JUnit, Testcontainers proveen BOMs.

6. **Excluir transitivas problematicas**: Especialmente `commons-logging` con Spring.

7. **Fijar versiones exactas**: Nunca usar `+` o rangos en produccion.

8. **Separar dependencias de test**: Usar `testImplementation`, no `implementation` para dependencias de testing.

9. **Verificar licencias**: `./gradlew dependencies` permite auditar librerias.

10. **Actualizar regularmente**: Usar el plugin `com.github.ben-manes.versions` para detectar actualizaciones.

```kotlin
// Verificar dependencias desactualizadas
plugins {
    id("com.github.ben-manes.versions") version "0.50.0"
}

// Ejecutar: ./gradlew dependencyUpdates
```

---

## Diagramas

### Flujo de Resolucion de Dependencias

```mermaid
flowchart TD
    A[Declarar Dependencia] --> B{Existe en cache local?}
    B -->|Si| C[Usar desde cache]
    B -->|No| D[Buscar en repositorios]
    D --> E[Repositorio 1: mavenCentral]
    D --> F[Repositorio 2: Privado]
    D --> G[Repositorio 3: mavenLocal]
    E --> H{Encontrada?}
    F --> H
    G --> H
    H -->|Si| I[Descargar y cachear]
    H -->|No| J[Error: Dependencia no encontrada]
    I --> K[Resolver transitivas]
    K --> L{Conflicto de version?}
    L -->|Si| M[Aplicar resolutionStrategy]
    L -->|No| N[Agregar al classpath]
    M --> N
    C --> N
```

### Alcance de Configuraciones

```mermaid
graph TB
    subgraph "Classpaths"
        subgraph "Compilacion"
            API[api]
            IMPL[implementation]
            CO[compileOnly]
            AP[annotationProcessor]
        end

        subgraph "Runtime"
            API2[api]
            IMPL2[implementation]
            RO[runtimeOnly]
        end

        subgraph "Test Compilacion"
            TI[testImplementation]
            TCO[testCompileOnly]
            IMPL3[implementation heredada]
        end

        subgraph "Test Runtime"
            TI2[testImplementation]
            TRO[testRuntimeOnly]
            IMPL4[implementation heredada]
            RO2[runtimeOnly heredada]
        end
    end
```

---

## Checklist

- [ ] Conocer las configuraciones principales: implementation, api, compileOnly, runtimeOnly
- [ ] Entender la diferencia entre implementation y api
- [ ] Saber cuando usar compileOnly (Lombok, Servlet API)
- [ ] Saber cuando usar runtimeOnly (drivers JDBC, Logback)
- [ ] Configurar testImplementation con JUnit 5 y testRuntimeOnly con el launcher
- [ ] Implementar Version Catalogs con libs.versions.toml
- [ ] Usar bundles para agrupar dependencias relacionadas
- [ ] Saber gestionar conflictos de version con resolutionStrategy
- [ ] Usar BOMs con platform() para gestion coordinada de versiones
- [ ] Saber excluir dependencias transitivas problematicas
- [ ] Revisar el arbol de dependencias con ./gradlew dependencies
- [ ] Nunca usar versiones dinamicas en produccion

---

## Enlaces Oficiales

- [Declaring Dependencies](https://docs.gradle.org/current/userguide/declaring_dependencies.html)
- [Dependency Management](https://docs.gradle.org/current/userguide/core_dependency_management.html)
- [Java Library Plugin - API vs Implementation](https://docs.gradle.org/current/userguide/java_library_plugin.html)
- [Version Catalogs](https://docs.gradle.org/current/userguide/platforms.html#sub:version-catalog)
- [Dependency Resolution](https://docs.gradle.org/current/userguide/dependency_resolution.html)
- [Managing Transitive Dependencies](https://docs.gradle.org/current/userguide/dependency_downgrade_and_exclude.html)
- [Sharing Dependency Versions (BOMs)](https://docs.gradle.org/current/userguide/platforms.html)

---

## Errores Comunes en Entrevistas

| Pregunta | Error Frecuente | Respuesta Correcta |
|----------|----------------|---------------------|
| Diferencia entre implementation y api? | "Son lo mismo" | `implementation` no expone la dependencia a consumidores; `api` si la expone. Esto afecta la recompilacion y el encapsulamiento |
| Que reemplaza a compile? | No saber que fue eliminado | `compile` fue eliminado en Gradle 7; se reemplaza por `implementation` (no transitiva) o `api` (transitiva) |
| Cuando usar compileOnly? | No dar ejemplos concretos | Para dependencias que provee el entorno: Lombok, Servlet API, anotaciones de SpotBugs |
| Cuando usar runtimeOnly? | Confundir con implementation | Para dependencias que se cargan por reflexion o SPI: drivers JDBC, Logback, implementaciones de SLF4J |
| Que son Version Catalogs? | No conocerlos | Son un mecanismo de Gradle 7+ para centralizar versiones en un archivo TOML, con soporte de autocompletado en IDE |
| Que es un BOM? | No saber explicarlo | Bill of Materials: un POM especial que solo define versiones de dependencias coordinadas, se importa con `platform()` |
| Como resolver conflictos de version? | "Gradle lo resuelve solo" | Gradle elige la version mas alta por defecto, pero se puede customizar con `resolutionStrategy`, `force`, o `failOnVersionConflict` |
| Que son dependencias transitivas? | No entender la transitividad | Son dependencias de tus dependencias. Si A depende de B y B depende de C, entonces C es transitiva para A |

---

[<- Anterior: Estructura de build.gradle](./02-build-gradle.md) | [Siguiente: Tareas ->](./04-tareas.md)
