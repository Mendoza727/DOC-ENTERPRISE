# Gradle - Sistema de Construccion Moderno para Java

[<- Anterior: Maven](../09-maven/README.md) | [Siguiente: Spring Framework ->](../11-spring/README.md)

---

## Indice del Modulo

Este modulo cubre Gradle como herramienta de construccion y gestion de dependencias para proyectos Java, desde los fundamentos hasta configuraciones empresariales avanzadas.

| # | Tema | Descripcion |
|---|------|-------------|
| 01 | [Introduccion a Gradle](./01-introduccion-gradle.md) | Que es Gradle, Groovy vs Kotlin DSL, comparacion con Maven |
| 02 | [Estructura de build.gradle](./02-build-gradle.md) | Estructura del archivo build.gradle, plugins, repositorios, dependencias, tareas |
| 03 | [Dependencias](./03-dependencias.md) | Configuraciones de dependencias, implementation, api, compileOnly, runtimeOnly, testImplementation, catalogo de versiones |
| 04 | [Tareas](./04-tareas.md) | Tareas personalizadas, dependencias entre tareas, tipos de tareas, doFirst/doLast, inputs/outputs |
| 05 | [Plugins y Multi-Proyecto](./05-plugins-multi-proyecto.md) | Plugins java, application, spring-boot, builds multi-proyecto, includeBuild, composite builds |

---

## Mapa de Aprendizaje

```mermaid
graph LR
    A[01 Introduccion a Gradle] --> B[02 build.gradle]
    B --> C[03 Dependencias]
    B --> D[04 Tareas]
    C --> E[05 Plugins y Multi-Proyecto]
    D --> E
```

## Prerrequisitos

Antes de abordar este modulo, se recomienda tener conocimientos en:

- Java SE fundamentals (modulos 01-08)
- Conceptos basicos de Maven (modulo 09)
- Linea de comandos basica
- Java 17+ instalado (JAVA_HOME configurado)
- Gradle 8.x instalado (o usar wrapper, que es lo recomendado)

## Que es Gradle

Gradle es un sistema de automatizacion de construccion de codigo abierto que combina lo mejor de Apache Ant y Apache Maven. Utiliza un DSL basado en Groovy o Kotlin en lugar de XML, lo que permite configuraciones mas expresivas y flexibles.

## Mapa Conceptual del Modulo

```mermaid
graph TB
    A[Gradle] --> B[Introduccion]
    A --> C[build.gradle]
    A --> D[Dependencias]
    A --> E[Tareas]
    A --> F[Plugins y Multi-Proyecto]

    B --> B1[Groovy DSL]
    B --> B2[Kotlin DSL]
    B --> B3[Gradle vs Maven]

    C --> C1[Plugins Block]
    C --> C2[Repositorios]
    C --> C3[Dependencias]
    C --> C4[Tasks]

    D --> D1[implementation]
    D --> D2[api]
    D --> D3[compileOnly]
    D --> D4[runtimeOnly]
    D --> D5[testImplementation]
    D --> D6[Version Catalogs]

    E --> E1[Tareas Custom]
    E --> E2[Dependencias entre Tareas]
    E --> E3[doFirst / doLast]
    E --> E4[Inputs / Outputs]

    F --> F1[Plugin java]
    F --> F2[Plugin application]
    F --> F3[Plugin spring-boot]
    F --> F4[Multi-project builds]
    F --> F5[Composite builds]
```

## Versiones Cubiertas

| Herramienta | Version | Notas |
|-------------|---------|-------|
| Gradle | 8.x | Version estable actual |
| Groovy DSL | 3.x | DSL tradicional |
| Kotlin DSL | 1.9.x | DSL moderno recomendado |
| Java | 17+ | LTS recomendada |

## Estructura Tipica de un Proyecto Gradle

```
mi-proyecto/
├── build.gradle(.kts)
├── settings.gradle(.kts)
├── gradle/
│   ├── wrapper/
│   │   ├── gradle-wrapper.jar
│   │   └── gradle-wrapper.properties
│   └── libs.versions.toml
├── gradlew
├── gradlew.bat
└── src/
    ├── main/
    │   ├── java/
    │   └── resources/
    └── test/
        ├── java/
        └── resources/
```

## Comandos Esenciales

```bash
# Crear proyecto nuevo
gradle init --type java-application

# Compilar
./gradlew build

# Ejecutar tests
./gradlew test

# Limpiar
./gradlew clean

# Ver dependencias
./gradlew dependencies

# Ver tareas disponibles
./gradlew tasks

# Ejecutar aplicacion
./gradlew run
```

## Checklist de Aprendizaje

- [ ] Entender la diferencia entre Gradle y Maven
- [ ] Saber elegir entre Groovy DSL y Kotlin DSL
- [ ] Configurar build.gradle correctamente
- [ ] Gestionar dependencias con las configuraciones adecuadas
- [ ] Crear y configurar tareas personalizadas
- [ ] Configurar builds multi-proyecto
- [ ] Utilizar plugins oficiales y de terceros
- [ ] Implementar Version Catalogs
- [ ] Optimizar tiempos de build con cache y builds incrementales

## Errores Comunes de Entrevista

| Error | Correccion |
|-------|------------|
| Decir que Gradle solo usa Groovy | Gradle soporta tanto Groovy DSL como Kotlin DSL |
| Confundir `implementation` con `compile` | `compile` esta deprecado desde Gradle 7; usar `implementation` |
| No conocer el Gradle Wrapper | El wrapper garantiza versiones consistentes del build |
| Pensar que Gradle es solo para Java | Gradle soporta Java, Kotlin, Scala, C++, y mas |
| Ignorar la cache de build | La cache de Gradle es una de sus mayores ventajas de rendimiento |

## Ventajas de Gradle sobre Maven

| Aspecto | Gradle | Maven |
|---------|--------|-------|
| Configuracion | DSL programatico | XML declarativo |
| Rendimiento | Cache incremental, paralelo | Secuencial por defecto |
| Flexibilidad | Alta (scripting completo) | Limitada (plugins) |
| Curva de aprendizaje | Media-Alta | Media |
| Ecosistema Android | Estandar oficial | No soportado |

## Enlaces Oficiales

- [Documentacion Oficial de Gradle](https://docs.gradle.org/current/userguide/userguide.html)
- [Guia de Inicio Rapido](https://docs.gradle.org/current/samples/index.html)
- [Gradle Plugin Portal](https://plugins.gradle.org/)
- [Gradle Kotlin DSL Primer](https://docs.gradle.org/current/userguide/kotlin_dsl.html)
- [Repositorio GitHub de Gradle](https://github.com/gradle/gradle)

---

[<- Anterior: Maven](../09-maven/README.md) | [Siguiente: Spring Framework ->](../11-spring/README.md)
