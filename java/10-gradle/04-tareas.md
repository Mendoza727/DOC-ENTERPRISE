# Tareas en Gradle

[<- Anterior: Dependencias](./03-dependencias.md) | [Siguiente: Plugins y Multi-Proyecto ->](./05-plugins-multi-proyecto.md)

---

## Tabla de Contenidos

1. [Explicacion Teorica](#explicacion-teorica)
2. [Anatomia de una Tarea](#anatomia-de-una-tarea)
3. [Tareas Personalizadas](#tareas-personalizadas)
4. [Dependencias entre Tareas](#dependencias-entre-tareas)
5. [Tipos de Tareas](#tipos-de-tareas)
6. [doFirst y doLast](#dofirst-y-dolast)
7. [Inputs y Outputs](#inputs-y-outputs)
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

Las tareas (tasks) son la unidad fundamental de trabajo en Gradle. Todo lo que Gradle hace -- compilar codigo, ejecutar tests, empaquetar JARs, desplegar artefactos -- se ejecuta mediante tareas.

### Conceptos Fundamentales

**Tarea (Task)**: Una unidad atomica de trabajo con inputs, outputs y acciones. Cada tarea tiene un nombre unico dentro de un proyecto.

**Accion (Action)**: El codigo que se ejecuta cuando la tarea se invoca. Se define con `doFirst` y `doLast`.

**Grafo de Tareas (DAG)**: Gradle construye un Directed Acyclic Graph de tareas que determina el orden de ejecucion basado en las dependencias entre tareas.

**Build incremental**: Gradle puede omitir la ejecucion de una tarea si sus inputs no han cambiado desde la ultima ejecucion exitosa, marcandola como `UP-TO-DATE`.

### Fases de una Tarea

Una tarea pasa por dos fases:

1. **Configuracion**: Se ejecuta durante la fase de configuracion del build. Se establecen propiedades, inputs, outputs y dependencias.
2. **Ejecucion**: Se ejecuta durante la fase de ejecucion. Se ejecutan las acciones (`doFirst`, `doLast`).

Es crucial entender esta distincion, ya que codigo en la fase de configuracion se ejecuta **siempre**, incluso si la tarea no se va a ejecutar.

---

## Anatomia de una Tarea

```kotlin
tasks.register("miTarea") {
    // ---- FASE DE CONFIGURACION ----
    // Esto se ejecuta SIEMPRE que Gradle evalua el build script

    group = "custom"                          // Grupo para organizacion
    description = "Describe que hace la tarea" // Descripcion para ./gradlew tasks

    // Inputs y outputs (para build incremental)
    inputs.property("version", project.version)
    outputs.file(layout.buildDirectory.file("output.txt"))

    // Dependencias
    dependsOn("otaTarea")

    // ---- FASE DE EJECUCION ----
    // Esto se ejecuta SOLO cuando la tarea se invoca

    doFirst {
        println("Antes de la accion principal")
    }

    doLast {
        println("Accion principal de la tarea")
    }
}
```

---

## Tareas Personalizadas

### Crear Tareas con tasks.register (Recomendado)

`tasks.register` usa configuration avoidance: la tarea solo se configura si realmente se va a ejecutar.

```kotlin
// Tarea simple
tasks.register("saludo") {
    group = "custom"
    description = "Imprime un saludo"
    doLast {
        println("Hola desde Gradle!")
    }
}

// Tarea con parametros
tasks.register("saludar") {
    group = "custom"
    description = "Saluda con nombre configurable"

    val nombre = project.findProperty("nombre") as String? ?: "Mundo"

    doLast {
        println("Hola, $nombre!")
    }
}
// Ejecutar: ./gradlew saludar -Pnombre=Juan
```

### Crear Tareas con tasks.create (Evitar)

`tasks.create` configura la tarea inmediatamente, sin configuration avoidance. Es menos eficiente.

```kotlin
// NO RECOMENDADO - se configura siempre, aunque no se ejecute
tasks.create("tareaAntigua") {
    doLast {
        println("Este estilo esta desaconsejado")
    }
}
```

### Comparativa: register vs create

| Aspecto | `tasks.register` | `tasks.create` |
|---------|-----------------|----------------|
| Configuration Avoidance | Si | No |
| Rendimiento | Mejor | Peor |
| Momento de configuracion | Lazy (solo si necesario) | Eager (siempre) |
| Recomendacion | Si | No |
| Disponible desde | Gradle 4.9 | Siempre |

---

## Dependencias entre Tareas

Las dependencias entre tareas definen el orden de ejecucion. Gradle ejecuta primero las tareas de las que depende la tarea solicitada.

### dependsOn

La tarea actual se ejecuta despues de las tareas especificadas.

```kotlin
tasks.register("compilar") {
    doLast { println("Compilando...") }
}

tasks.register("testear") {
    dependsOn("compilar")
    doLast { println("Testeando...") }
}

tasks.register("empaquetar") {
    dependsOn("testear")
    doLast { println("Empaquetando...") }
}
// ./gradlew empaquetar -> compilar, testear, empaquetar
```

### finalizedBy

La tarea especificada se ejecuta **despues** de la tarea actual, sin importar si fue exitosa o no.

```kotlin
tasks.register("ejecutarTests") {
    doLast { println("Ejecutando tests...") }
    finalizedBy("generarReporte")
}

tasks.register("generarReporte") {
    doLast { println("Generando reporte...") }
}
// ./gradlew ejecutarTests -> ejecutarTests, generarReporte
```

### mustRunAfter y shouldRunAfter

Definen orden cuando ambas tareas estan en el grafo, pero **no crean dependencia**.

```kotlin
tasks.register("tareaA") {
    doLast { println("Tarea A") }
}

tasks.register("tareaB") {
    mustRunAfter("tareaA")  // B se ejecuta despues de A, solo si ambas estan en el grafo
    doLast { println("Tarea B") }
}

// ./gradlew tareaB -> solo ejecuta tareaB (no agrega tareaA)
// ./gradlew tareaA tareaB -> ejecuta tareaA, luego tareaB
```

| Mecanismo | Crea dependencia? | Fuerza ejecucion? | Uso tipico |
|-----------|-------------------|-------------------|------------|
| `dependsOn` | Si | Si | Prerequisitos obligatorios |
| `finalizedBy` | Si (inversa) | Si | Limpieza, reportes post-ejecucion |
| `mustRunAfter` | No | No | Orden cuando ambas se ejecutan |
| `shouldRunAfter` | No | No | Orden preferido (puede ignorarse para evitar ciclos) |

---

## Tipos de Tareas

Gradle incluye tipos de tareas predefinidos para operaciones comunes. Son clases que extienden `DefaultTask` y proveen funcionalidad lista para usar.

### Copy

```kotlin
tasks.register<Copy>("copiarRecursos") {
    group = "build"
    description = "Copia recursos de configuracion al directorio de build"

    from("src/main/resources/config")
    into(layout.buildDirectory.dir("config"))

    include("*.properties", "*.yml", "*.xml")
    exclude("*-local.*")

    // Renombrar archivos
    rename("application.properties", "app.properties")

    // Filtrar contenido (reemplazar tokens)
    filter { line ->
        line.replace("@version@", project.version.toString())
    }
}
```

### Delete

```kotlin
tasks.register<Delete>("limpiarLogs") {
    group = "cleanup"
    description = "Elimina archivos de log antiguos"

    delete(fileTree("logs") {
        include("*.log")
        exclude("current.log")
    })
}
```

### Zip y Tar

```kotlin
tasks.register<Zip>("empaquetarDistribucion") {
    group = "distribution"
    description = "Crea ZIP de distribucion"

    archiveFileName.set("${project.name}-${project.version}.zip")
    destinationDirectory.set(layout.buildDirectory.dir("distributions"))

    from(layout.buildDirectory.dir("libs")) {
        into("lib")
    }
    from("src/main/resources/config") {
        into("config")
    }
    from("README.md")
}

tasks.register<Tar>("empaquetarTar") {
    group = "distribution"
    description = "Crea TAR.GZ de distribucion"

    archiveFileName.set("${project.name}-${project.version}.tar.gz")
    compression = Compression.GZIP

    from(layout.buildDirectory.dir("libs"))
}
```

### Exec

```kotlin
tasks.register<Exec>("ejecutarScript") {
    group = "custom"
    description = "Ejecuta un script externo"

    commandLine("bash", "-c", "echo 'Ejecutando desde Gradle'")

    // Configuracion avanzada
    workingDir = projectDir
    environment("APP_ENV", "development")

    // Capturar salida
    standardOutput = System.out
    errorOutput = System.err
}
```

### JavaExec

```kotlin
tasks.register<JavaExec>("ejecutarMigraciones") {
    group = "database"
    description = "Ejecuta migraciones de base de datos"

    classpath = sourceSets["main"].runtimeClasspath
    mainClass.set("com.ejemplo.MigrationRunner")

    args("--url=jdbc:postgresql://localhost:5432/midb")
    jvmArgs("-Xmx512m")

    environment("DB_PASSWORD", System.getenv("DB_PASSWORD") ?: "")
}
```

### Tabla de Tipos de Tareas Comunes

| Tipo | Descripcion | Ejemplo de Uso |
|------|-------------|---------------|
| `Copy` | Copiar archivos | Copiar configs, recursos |
| `Delete` | Eliminar archivos | Limpiar logs, temporales |
| `Zip` | Crear archivos ZIP | Distribuciones |
| `Tar` | Crear archivos TAR | Distribuciones Linux |
| `Exec` | Ejecutar comando externo | Scripts de shell |
| `JavaExec` | Ejecutar clase Java | Herramientas, migraciones |
| `Test` | Ejecutar tests | Tests unitarios e integracion |
| `Jar` | Crear archivo JAR | Empaquetado |
| `Javadoc` | Generar documentacion | API docs |
| `WriteProperties` | Escribir archivo .properties | Generar configuracion |

---

## doFirst y doLast

`doFirst` y `doLast` son metodos que agregan acciones (closures) al inicio o al final de la lista de acciones de una tarea.

```kotlin
tasks.register("demostrarOrden") {
    // Las acciones doFirst se agregan al INICIO de la lista
    doFirst {
        println("3. doFirst - segundo (se agrega al inicio)")
    }
    doFirst {
        println("1. doFirst - primero (se agrega al inicio, queda primero)")
    }

    // Las acciones doLast se agregan al FINAL de la lista
    doLast {
        println("4. doLast - primero")
    }
    doLast {
        println("5. doLast - segundo")
    }
}

// Salida:
// 1. doFirst - primero
// 3. doFirst - segundo
// 4. doLast - primero
// 5. doLast - segundo
```

### Agregar Acciones a Tareas Existentes

```kotlin
// Agregar logging a la tarea de compilacion
tasks.compileJava {
    doFirst {
        println("Iniciando compilacion de Java...")
        println("Source compatibility: ${sourceCompatibility}")
    }
    doLast {
        println("Compilacion de Java completada!")
    }
}

// Agregar acciones al test
tasks.test {
    doFirst {
        println("Ejecutando tests con JUnit Platform...")
    }
    doLast {
        println("Tests finalizados. Ver reporte en: ${reports.html.outputLocation.get()}")
    }
}
```

### Error Comun: Codigo en Configuracion vs Ejecucion

```kotlin
// INCORRECTO - se ejecuta en fase de configuracion (siempre)
tasks.register("malaIdea") {
    println("Esto se ejecuta SIEMPRE, incluso si no invocas esta tarea!")
    val datos = file("datos.txt").readText() // Se lee siempre
}

// CORRECTO - se ejecuta solo en fase de ejecucion
tasks.register("buenaIdea") {
    doLast {
        println("Esto solo se ejecuta cuando invocas esta tarea")
        val datos = file("datos.txt").readText() // Se lee solo al ejecutar
    }
}
```

---

## Inputs y Outputs

Declarar inputs y outputs permite a Gradle determinar si una tarea esta `UP-TO-DATE` y puede omitirse, habilitando builds incrementales.

### Tipos de Inputs

```kotlin
tasks.register("procesar") {
    // Input: un archivo
    inputs.file("src/main/resources/datos.csv")

    // Input: un directorio
    inputs.dir("src/main/resources/templates")

    // Input: una propiedad
    inputs.property("version", project.version)

    // Input: archivos con patron
    inputs.files(fileTree("src") { include("**/*.java") })

    // Output: un archivo
    outputs.file(layout.buildDirectory.file("procesado/resultado.txt"))

    // Output: un directorio
    outputs.dir(layout.buildDirectory.dir("generado"))

    doLast {
        // Logica de procesamiento
        val salida = layout.buildDirectory.file("procesado/resultado.txt").get().asFile
        salida.parentFile.mkdirs()
        salida.writeText("Procesado version: ${project.version}")
    }
}
```

### Tarea Tipada con Inputs/Outputs

```kotlin
abstract class GenerarConfiguracion : DefaultTask() {

    @get:Input
    abstract val entorno: Property<String>

    @get:Input
    abstract val version: Property<String>

    @get:InputFile
    abstract val plantilla: RegularFileProperty

    @get:OutputFile
    abstract val archivoSalida: RegularFileProperty

    @TaskAction
    fun generar() {
        val contenido = plantilla.get().asFile.readText()
            .replace("{{entorno}}", entorno.get())
            .replace("{{version}}", version.get())

        archivoSalida.get().asFile.writeText(contenido)
        logger.lifecycle("Configuracion generada: ${archivoSalida.get().asFile.path}")
    }
}

tasks.register<GenerarConfiguracion>("generarConfig") {
    group = "build"
    description = "Genera archivo de configuracion a partir de plantilla"

    entorno.set("produccion")
    version.set(project.version.toString())
    plantilla.set(file("src/main/resources/application.template.yml"))
    archivoSalida.set(layout.buildDirectory.file("resources/application.yml"))
}
```

### Estados de Ejecucion de Tareas

| Estado | Significado |
|--------|------------|
| `(no label)` | Ejecutada normalmente |
| `UP-TO-DATE` | Inputs/outputs no cambiaron, omitida |
| `FROM-CACHE` | Resultado obtenido de la cache de build |
| `SKIPPED` | Omitida por condicion (`onlyIf`) |
| `NO-SOURCE` | No hay archivos de entrada |

---

## Cuando Usar y Cuando No Usar

### Cuando Crear Tareas Personalizadas

- Automatizar procesos repetitivos del proyecto
- Integracion con herramientas externas
- Generacion de codigo o recursos
- Despliegue y publicacion de artefactos
- Verificaciones personalizadas de calidad

### Cuando No Crear Tareas Personalizadas

- Cuando un plugin existente ya cubre la necesidad
- Para logica que deberia estar en el codigo de la aplicacion
- Cuando la tarea es tan compleja que deberia ser un plugin propio
- Para tareas que solo se ejecutan una vez (usar scripts directamente)

---

## Ventajas y Desventajas

### Ventajas del Sistema de Tareas de Gradle

| Ventaja | Descripcion |
|---------|-------------|
| Build incremental | Solo ejecuta tareas cuyos inputs cambiaron |
| Paralelizacion | Ejecuta tareas independientes en paralelo |
| DAG | Orden de ejecucion determinista basado en dependencias |
| Tipos reutilizables | Tipos predefinidos para operaciones comunes |
| Configuration Avoidance | Solo configura tareas que se van a ejecutar |
| Cache | Almacena resultados para reutilizar entre builds |

### Desventajas

| Desventaja | Descripcion |
|------------|-------------|
| Configuracion vs ejecucion | Confusion entre fases causa errores sutiles |
| Depuracion | Errores en DAG pueden ser dificiles de diagnosticar |
| Complejidad | Sistema de tipos y API extensa |
| Documentacion | Cambios frecuentes entre versiones de Gradle |

---

## Ejemplos de Codigo

### Ejemplo Simple: Pipeline de Build Personalizado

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
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.1")
}

application {
    mainClass.set("com.ejemplo.App")
}

tasks.test {
    useJUnitPlatform()
}

// --- Tareas Personalizadas ---

tasks.register("limpiarLogs") {
    group = "mantenimiento"
    description = "Elimina archivos de log"
    doLast {
        delete(fileTree("logs") { include("*.log") })
        println("Logs eliminados")
    }
}

tasks.register<Copy>("prepararDespliegue") {
    group = "despliegue"
    description = "Prepara archivos para despliegue"
    dependsOn("build")

    from(layout.buildDirectory.dir("libs"))
    from("src/main/resources/config") {
        into("config")
    }
    into(layout.buildDirectory.dir("deploy"))
}

tasks.register("verificarEntorno") {
    group = "verificacion"
    description = "Verifica que el entorno este correctamente configurado"
    doLast {
        val javaHome = System.getenv("JAVA_HOME")
        check(javaHome != null) { "JAVA_HOME no esta configurado" }
        println("JAVA_HOME: $javaHome")
        println("Java version: ${System.getProperty("java.version")}")
        println("Gradle version: ${gradle.gradleVersion}")
    }
}

tasks.register("desplegarLocal") {
    group = "despliegue"
    description = "Despliega la aplicacion localmente"
    dependsOn("prepararDespliegue", "verificarEntorno")
    doLast {
        println("Desplegando version ${project.version} localmente...")
        println("Despliegue completado!")
    }
}
```

### Ejemplo Empresarial: Tareas Tipadas y Reutilizables

```kotlin
// buildSrc/src/main/kotlin/com/empresa/tasks/DatabaseMigrationTask.kt
import org.gradle.api.DefaultTask
import org.gradle.api.provider.Property
import org.gradle.api.tasks.*
import java.io.File

abstract class DatabaseMigrationTask : DefaultTask() {

    @get:Input
    abstract val jdbcUrl: Property<String>

    @get:Input
    abstract val username: Property<String>

    @get:Input
    abstract val password: Property<String>

    @get:InputDirectory
    abstract val migrationsDir: DirectoryProperty

    @get:OutputFile
    abstract val reportFile: RegularFileProperty

    init {
        group = "database"
        description = "Ejecuta migraciones de base de datos"
    }

    @TaskAction
    fun migrate() {
        val migrations = migrationsDir.get().asFile
            .listFiles { file -> file.extension == "sql" }
            ?.sortedBy { it.name }
            ?: emptyList()

        logger.lifecycle("Ejecutando ${migrations.size} migraciones...")
        logger.lifecycle("URL: ${jdbcUrl.get()}")

        val reporte = StringBuilder()
        reporte.appendLine("Reporte de Migraciones")
        reporte.appendLine("=".repeat(50))

        migrations.forEach { migration ->
            logger.lifecycle("  Aplicando: ${migration.name}")
            reporte.appendLine("OK: ${migration.name}")
        }

        val report = reportFile.get().asFile
        report.parentFile.mkdirs()
        report.writeText(reporte.toString())

        logger.lifecycle("Migraciones completadas. Reporte: ${report.path}")
    }
}
```

```kotlin
// build.gradle.kts - Usando la tarea tipada
tasks.register<DatabaseMigrationTask>("migrarDB") {
    jdbcUrl.set("jdbc:postgresql://localhost:5432/miapp")
    username.set(project.findProperty("db.user") as String? ?: "admin")
    password.set(project.findProperty("db.pass") as String? ?: "")
    migrationsDir.set(file("src/main/resources/db/migration"))
    reportFile.set(layout.buildDirectory.file("reports/migration-report.txt"))
}

tasks.register<DatabaseMigrationTask>("migrarDBTest") {
    jdbcUrl.set("jdbc:h2:mem:testdb")
    username.set("sa")
    password.set("")
    migrationsDir.set(file("src/main/resources/db/migration"))
    reportFile.set(layout.buildDirectory.file("reports/test-migration-report.txt"))
}
```

### Tareas con Condiciones

```kotlin
tasks.register("desplegarProduccion") {
    group = "despliegue"
    description = "Despliega a produccion (solo en CI)"
    dependsOn("build")

    // Solo ejecutar si estamos en el entorno CI
    onlyIf {
        System.getenv("CI") == "true"
    }

    doLast {
        println("Desplegando a produccion...")
    }
}

tasks.register("verificarCobertura") {
    group = "verificacion"
    description = "Verifica cobertura minima de tests"
    dependsOn("jacocoTestReport")

    // Solo ejecutar si hay archivos de test
    onlyIf {
        fileTree("src/test").matching { include("**/*.java") }.files.isNotEmpty()
    }

    doLast {
        println("Verificando cobertura...")
    }
}
```

---

## Errores Comunes

| Error | Descripcion | Solucion |
|-------|-------------|----------|
| Codigo en configuracion | Logica pesada fuera de `doFirst`/`doLast` | Mover toda la logica a bloques `doFirst` o `doLast` |
| Usar `tasks.create` | No aplica configuration avoidance | Usar `tasks.register` siempre |
| Dependencia circular | Tarea A depende de B y B depende de A | Reestructurar el grafo de dependencias |
| No declarar inputs/outputs | Tarea se ejecuta siempre | Declarar inputs y outputs para build incremental |
| Acceder a tarea por string | `tasks["nombre"]` fuerza la creacion | Usar `tasks.named("nombre")` |
| No asignar group/description | Tarea no aparece en `./gradlew tasks` | Siempre asignar `group` y `description` |
| Modificar outputs de otra tarea | Conflictos y errores impredecibles | Cada tarea debe tener sus propios outputs |
| Usar `dependsOn` con tarea de otro proyecto sin declarar | Tarea no encontrada | Usar `dependsOn(":subproyecto:tarea")` |

---

## Buenas Practicas

1. **Siempre usar `tasks.register`**: Para beneficiarse de configuration avoidance.

2. **Declarar inputs y outputs**: Permite builds incrementales y cache.

3. **Asignar group y description**: Facilita la descubribilidad con `./gradlew tasks`.

4. **Separar configuracion de ejecucion**: Toda la logica en `doFirst`/`doLast`.

5. **Crear tipos de tareas reutilizables**: Para logica compleja, crear clases en `buildSrc`.

6. **Usar `onlyIf` para condiciones**: En vez de logica condicional dentro de `doLast`.

7. **Preferir `finalizedBy` sobre `dependsOn` para reportes**: Asegura que se generen incluso si la tarea falla.

8. **No abusar de tareas personalizadas**: Si un plugin ya lo hace, usarlo.

9. **Documentar con logs**: Usar `logger.lifecycle()` para mensajes informativos.

```kotlin
tasks.register("miTareaBienHecha") {
    group = "custom"
    description = "Ejemplo de tarea bien estructurada"

    inputs.property("version", project.version)
    outputs.file(layout.buildDirectory.file("output/resultado.txt"))

    onlyIf { project.hasProperty("ejecutar") }

    doFirst {
        logger.lifecycle("Iniciando procesamiento v${project.version}...")
    }

    doLast {
        val salida = layout.buildDirectory.file("output/resultado.txt").get().asFile
        salida.parentFile.mkdirs()
        salida.writeText("Resultado: ${project.version}")
        logger.lifecycle("Procesamiento completado: ${salida.path}")
    }
}
```

---

## Diagramas

### DAG de Tareas del Plugin Java

```mermaid
graph TD
    CLEAN[clean]
    CJ[compileJava]
    PR[processResources]
    CL[classes]
    JAR[jar]
    CTJ[compileTestJava]
    PTR[processTestResources]
    TCL[testClasses]
    TEST[test]
    CHECK[check]
    BUILD[build]
    ASSEMBLE[assemble]

    CJ --> CL
    PR --> CL
    CL --> JAR
    CL --> CTJ
    CTJ --> TCL
    PTR --> TCL
    TCL --> TEST
    TEST --> CHECK
    JAR --> ASSEMBLE
    CHECK --> BUILD
    ASSEMBLE --> BUILD
```

### Flujo de Build Incremental

```mermaid
flowchart TD
    A[Tarea Invocada] --> B{Tiene inputs/outputs?}
    B -->|No| C[Ejecutar siempre]
    B -->|Si| D{Inputs cambiaron?}
    D -->|Si| E{Existe en cache?}
    D -->|No| F[UP-TO-DATE - Omitir]
    E -->|Si| G[FROM-CACHE - Restaurar]
    E -->|No| H[Ejecutar tarea]
    H --> I[Almacenar outputs en cache]
    G --> J[Resultado]
    F --> J
    C --> J
    I --> J
```

### Ciclo de Vida de una Tarea

```mermaid
stateDiagram-v2
    [*] --> Registrada: tasks.register
    Registrada --> Configurada: Primera referencia
    Configurada --> EnEspera: DAG construido
    EnEspera --> Ejecutando: Turno en DAG
    EnEspera --> Omitida: UP-TO-DATE / SKIPPED
    Ejecutando --> Completada: Exito
    Ejecutando --> Fallida: Error
    Omitida --> [*]
    Completada --> [*]
    Fallida --> [*]
```

---

## Checklist

- [ ] Entender la diferencia entre fase de configuracion y ejecucion
- [ ] Usar `tasks.register` en lugar de `tasks.create`
- [ ] Declarar inputs y outputs para builds incrementales
- [ ] Asignar `group` y `description` a todas las tareas personalizadas
- [ ] Conocer los mecanismos de dependencia: dependsOn, finalizedBy, mustRunAfter
- [ ] Saber usar tipos de tareas predefinidos: Copy, Delete, Zip, Exec, JavaExec
- [ ] Entender doFirst y doLast y su orden de ejecucion
- [ ] Saber crear tipos de tareas personalizados en buildSrc
- [ ] Usar `onlyIf` para condiciones de ejecucion
- [ ] Entender los estados UP-TO-DATE, FROM-CACHE, SKIPPED
- [ ] Poder inspeccionar el DAG con `./gradlew tasks --all`
- [ ] No colocar logica pesada fuera de doFirst/doLast

---

## Enlaces Oficiales

- [Authoring Tasks](https://docs.gradle.org/current/userguide/more_about_tasks.html)
- [Task Configuration Avoidance](https://docs.gradle.org/current/userguide/task_configuration_avoidance.html)
- [Incremental Build](https://docs.gradle.org/current/userguide/incremental_build.html)
- [Lazy Configuration](https://docs.gradle.org/current/userguide/lazy_configuration.html)
- [Custom Task Types](https://docs.gradle.org/current/userguide/custom_tasks.html)
- [Build Cache](https://docs.gradle.org/current/userguide/build_cache.html)
- [Working with Files](https://docs.gradle.org/current/userguide/working_with_files.html)

---

## Errores Comunes en Entrevistas

| Pregunta | Error Frecuente | Respuesta Correcta |
|----------|----------------|---------------------|
| Que es una tarea en Gradle? | "Un comando que se ejecuta" | Es una unidad atomica de trabajo con inputs, outputs y acciones, organizada en un DAG |
| Diferencia entre doFirst y doLast? | "doFirst se ejecuta antes del build" | `doFirst` agrega acciones al inicio de la lista de acciones de la tarea; `doLast` al final. Ambas se ejecutan en fase de ejecucion |
| Que es Configuration Avoidance? | No conocerlo | Patron que evita configurar tareas que no se van a ejecutar, usando `tasks.register` en vez de `tasks.create` |
| Que es UP-TO-DATE? | "Que ya esta instalado" | Significa que los inputs de la tarea no han cambiado desde la ultima ejecucion, por lo que Gradle omite la tarea |
| Diferencia entre dependsOn y finalizedBy? | Confundirlos | `dependsOn` ejecuta la dependencia ANTES; `finalizedBy` ejecuta la tarea especificada DESPUES, incluso si la tarea actual falla |
| Que es el DAG? | No saber que es | Directed Acyclic Graph: grafo que define el orden de ejecucion de tareas basado en sus dependencias |
| Como funciona el build incremental? | "Gradle recompila solo lo cambiado" | Gradle compara inputs/outputs de cada tarea con la ejecucion anterior; si no cambiaron, marca la tarea como UP-TO-DATE |
| Cuando crear una tarea personalizada? | "Siempre que necesite algo" | Solo cuando no existe un plugin que lo haga; para logica compleja, crear un tipo de tarea reutilizable |

---

[<- Anterior: Dependencias](./03-dependencias.md) | [Siguiente: Plugins y Multi-Proyecto ->](./05-plugins-multi-proyecto.md)
