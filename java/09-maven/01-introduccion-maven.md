# 01 - Introduccion a Maven

[← Volver al indice](./README.md) | [Siguiente: POM XML →](./02-pom-xml.md)

---

## Tabla de Contenidos

1. [Que es Maven](#que-es-maven)
2. [Historia y Evolucion](#historia-y-evolucion)
3. [Por que usar Maven](#por-que-usar-maven)
4. [Principio de Convencion sobre Configuracion](#principio-de-convencion-sobre-configuracion)
5. [Maven vs Construcciones Manuales](#maven-vs-construcciones-manuales)
6. [Arquitectura de Maven](#arquitectura-de-maven)
7. [Cuando usar y cuando no usar Maven](#cuando-usar-y-cuando-no-usar-maven)
8. [Ventajas y Desventajas](#ventajas-y-desventajas)
9. [Errores Comunes](#errores-comunes)
10. [Buenas Practicas](#buenas-practicas)
11. [Ejemplos de Codigo](#ejemplos-de-codigo)
12. [Comparaciones](#comparaciones)
13. [Diagramas](#diagramas)
14. [Checklist](#checklist)
15. [Errores Frecuentes en Entrevistas](#errores-frecuentes-en-entrevistas)
16. [Enlaces Oficiales](#enlaces-oficiales)

---

## Que es Maven

Apache Maven es una herramienta de **gestion de proyectos y automatizacion de construccion** para Java (y otros lenguajes JVM). Su nombre proviene del yiddish y significa "acumulador de conocimiento". Maven se basa en el concepto de **Project Object Model (POM)**, un archivo XML que describe el proyecto, sus dependencias, plugins y configuracion de build.

Maven no es solo una herramienta de build: es un **framework de gestion de proyectos** que abarca:

- **Construccion** del proyecto (compilar, empaquetar)
- **Gestion de dependencias** (descarga automatica de librerias)
- **Documentacion** (generacion de sitios y reportes)
- **Gestion de releases** (versionado y publicacion)
- **Estandarizacion** (estructura de proyecto uniforme)

### Explicacion Teorica

Maven resuelve un problema fundamental en el desarrollo Java: **la complejidad de construir y gestionar proyectos**. Antes de Maven, cada proyecto tenia su propia estructura, sus propios scripts de build y su propia forma de manejar dependencias. Maven introduce un modelo estandarizado que permite a cualquier desarrollador entender y construir cualquier proyecto Maven sin conocimiento previo de su estructura interna.

El nucleo de Maven funciona asi:

1. Lee el archivo `pom.xml` del proyecto
2. Descarga las dependencias necesarias desde repositorios remotos
3. Ejecuta las fases del ciclo de vida solicitadas
4. Genera los artefactos resultantes (JAR, WAR, etc.)

---

## Historia y Evolucion

| Anio | Evento |
|------|--------|
| 2002 | Jason van Zyl crea Maven 1.0 como subproyecto de Apache Turbine |
| 2004 | Maven 2.0 - Reescritura completa, introduce POM XML y ciclo de vida |
| 2005 | Maven se convierte en proyecto top-level de Apache |
| 2010 | Maven 3.0 - Mejoras de rendimiento, mejor manejo de errores |
| 2014 | Maven 3.2 - Soporte para JDK 8 |
| 2019 | Maven 3.6 - Mejoras de seguridad y reproducibilidad |
| 2023 | Maven 3.9 - Mejoras incrementales, preparacion para Maven 4 |
| 2024 | Maven 4.0 (alpha) - Nuevo modelo POM, builds reactivos |

Maven 2 fue el punto de inflexion que lo convirtio en el estandar de la industria. La introduccion del POM XML, el ciclo de vida estandarizado y el repositorio central de dependencias revolucionaron la forma de construir proyectos Java.

---

## Por que usar Maven

### El problema antes de Maven

Sin Maven, construir un proyecto Java requeria:

```bash
# Compilacion manual - TEDIOSO Y PROPENSO A ERRORES

# 1. Descargar manualmente cada libreria (.jar) y sus dependencias
# 2. Colocarlas en un directorio lib/
# 3. Compilar con classpath manual
javac -cp "lib/gson-2.10.jar:lib/slf4j-api-2.0.jar:lib/logback-1.4.jar" \
      -d build/classes \
      src/com/empresa/App.java

# 4. Crear el JAR manualmente
jar cvf mi-app.jar -C build/classes .

# 5. Ejecutar tests manualmente
java -cp "build/classes:lib/*:test-lib/*" org.junit.runner.JUnitCore \
     com.empresa.AppTest

# 6. Repetir TODO esto en cada maquina de desarrollo y CI/CD
```

### Con Maven

```bash
# UNA sola linea hace todo
mvn clean package
```

Maven automatiza:
- Descarga de dependencias y sus dependencias transitivas
- Compilacion con la configuracion correcta
- Ejecucion de tests
- Empaquetado del artefacto
- Todo es reproducible en cualquier maquina

---

## Principio de Convencion sobre Configuracion

Maven aplica el principio de **Convention over Configuration**: si sigues las convenciones establecidas, no necesitas configurar nada. Solo configuras lo que difiere de las convenciones.

| Convencion | Valor por defecto |
|------------|-------------------|
| Codigo fuente | `src/main/java` |
| Recursos | `src/main/resources` |
| Tests | `src/test/java` |
| Recursos de test | `src/test/resources` |
| Salida compilada | `target/classes` |
| Artefacto final | `target/` |
| Tipo de empaquetado | `jar` |
| Version de codigo fuente | Depende del plugin compiler |

Si tu proyecto sigue estas convenciones, el POM puede ser minimo:

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.empresa</groupId>
    <artifactId>mi-app</artifactId>
    <version>1.0.0</version>
</project>
```

Con solo esas 6 lineas, Maven ya sabe donde encontrar el codigo, como compilarlo y como empaquetarlo.

---

## Maven vs Construcciones Manuales

### Comparacion Detallada

| Aspecto | Build Manual (javac/jar) | Maven |
|---------|--------------------------|-------|
| Descarga de librerias | Manual, una por una | Automatica desde repositorios |
| Dependencias transitivas | Hay que rastrearlas a mano | Resolucion automatica |
| Compilacion | Script personalizado | `mvn compile` |
| Ejecucion de tests | Script personalizado | `mvn test` |
| Empaquetado | Script personalizado | `mvn package` |
| Reproducibilidad | Baja (depende del entorno) | Alta (POM declarativo) |
| Documentacion | No estandarizada | Generacion automatica |
| Colaboracion | Cada dev necesita instrucciones | Mismo comando para todos |
| CI/CD | Scripts complejos | Integracion directa |
| Actualizacion de librerias | Manual y riesgosa | Cambiar version en POM |

---

## Arquitectura de Maven

```mermaid
graph TB
    subgraph "Maquina del Desarrollador"
        A[pom.xml] --> B[Maven Core]
        B --> C[Plugin API]
        C --> D[Plugins]
        B --> E[Repositorio Local<br>~/.m2/repository]
    end

    subgraph "Red"
        F[Maven Central<br>repo.maven.apache.org]
        G[Repositorio Corporativo<br>Nexus / Artifactory]
    end

    E -->|"descarga si no existe"| F
    E -->|"descarga si no existe"| G
    G -->|"proxy/cache"| F

    B --> H[target/]
    H --> I[Artefacto<br>JAR/WAR/EAR]
```

### Flujo de Resolucion de Dependencias

```mermaid
sequenceDiagram
    participant Dev as Desarrollador
    participant Maven as Maven Core
    participant Local as Repo Local (~/.m2)
    participant Remote as Repo Remoto

    Dev->>Maven: mvn compile
    Maven->>Maven: Lee pom.xml
    Maven->>Local: Busca dependencia X
    alt Existe en local
        Local-->>Maven: Devuelve JAR
    else No existe
        Maven->>Remote: Descarga dependencia X
        Remote-->>Maven: Envia JAR + POM
        Maven->>Local: Almacena en cache
    end
    Maven->>Maven: Compila proyecto
    Maven-->>Dev: BUILD SUCCESS
```

---

## Cuando usar y cuando no usar Maven

### Cuando USAR Maven

- Proyectos Java/JVM empresariales
- Equipos grandes que necesitan estandarizacion
- Proyectos que requieren gestion de dependencias compleja
- Cuando se trabaja con Spring Boot (soporte nativo)
- Proyectos que necesitan integracion con CI/CD empresarial
- Cuando la estabilidad y la madurez de la herramienta son prioritarias
- Proyectos legacy que ya usan Maven

### Cuando NO usar Maven

- Proyectos muy pequenos (un solo archivo Java)
- Cuando se necesitan builds altamente personalizados con logica condicional compleja
- Proyectos que requieren rendimiento extremo en builds (considerar Gradle)
- Proyectos Android (Gradle es el estandar)
- Cuando el equipo ya domina Gradle y no hay razon para cambiar

---

## Ventajas y Desventajas

### Ventajas

| Ventaja | Descripcion |
|---------|-------------|
| Estandarizacion | Todos los proyectos Maven tienen la misma estructura |
| Gestion de dependencias | Resolucion automatica transitiva |
| Gran ecosistema | Miles de plugins disponibles |
| Madurez | Mas de 20 anios de desarrollo y uso |
| Documentacion | Abundante documentacion y comunidad |
| Integracion CI/CD | Soporte nativo en Jenkins, GitHub Actions, GitLab CI |
| Reproducibilidad | Builds declarativos y deterministas |
| Repositorio Central | Mayor repositorio de librerias Java del mundo |

### Desventajas

| Desventaja | Descripcion |
|------------|-------------|
| XML verboso | El pom.xml puede volverse extenso y dificil de leer |
| Rigidez | Desviarse de las convenciones es complicado |
| Rendimiento | Builds mas lentos que Gradle (sin cache incremental) |
| Curva de aprendizaje | Entender el ciclo de vida y plugins lleva tiempo |
| Debugging | Los errores de plugins pueden ser crípticos |
| Logica condicional | Dificil implementar logica de build condicional |

---

## Errores Comunes

### 1. No tener JAVA_HOME configurado

```bash
# ERROR: JAVA_HOME is not set
# SOLUCION:
export JAVA_HOME=/usr/lib/jvm/java-21
export PATH=$JAVA_HOME/bin:$PATH
```

### 2. Problemas con el repositorio local corrupto

```bash
# ERROR: Could not resolve dependencies
# SOLUCION: Limpiar la dependencia problematica
rm -rf ~/.m2/repository/com/grupo/artefacto-problematico

# O forzar actualizacion
mvn clean install -U
```

### 3. Version de Maven incompatible con el proyecto

```bash
# Verificar version de Maven
mvn -version

# Usar Maven Wrapper para asegurar la version correcta
mvn wrapper:wrapper -Dmaven=3.9.6
./mvnw clean package
```

### 4. No usar Maven Wrapper en proyectos compartidos

```bash
# INCORRECTO: depende de la version instalada del desarrollador
mvn clean package

# CORRECTO: usar wrapper para garantizar la misma version
./mvnw clean package  # Linux/Mac
mvnw.cmd clean package  # Windows
```

---

## Buenas Practicas

1. **Siempre usar Maven Wrapper** (`mvnw`) en proyectos compartidos
2. **Definir versiones de Java explicitamente** en el POM con `maven.compiler.source` y `maven.compiler.target`
3. **Usar propiedades** para centralizar versiones de dependencias
4. **No guardar el directorio `target/`** en control de versiones (agregar a `.gitignore`)
5. **No guardar JARs en el proyecto** - usar dependencias Maven
6. **Mantener el POM organizado**: propiedades arriba, dependencias agrupadas
7. **Usar `dependencyManagement`** en proyectos multi-modulo
8. **Actualizar dependencias regularmente** para evitar vulnerabilidades
9. **Usar perfiles** para configuraciones especificas de entorno
10. **Documentar plugins no estandar** con comentarios en el POM

---

## Ejemplos de Codigo

### Ejemplo Simple: Proyecto Basico

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <!-- Coordenadas del proyecto -->
    <groupId>com.miempresa</groupId>
    <artifactId>mi-primera-app</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <name>Mi Primera App Maven</name>
    <description>Proyecto de ejemplo para aprender Maven</description>

    <!-- Propiedades -->
    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <!-- Dependencias -->
    <dependencies>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.13.2</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

```java
// src/main/java/com/miempresa/App.java
package com.miempresa;

public class App {
    public String saludar(String nombre) {
        return "Hola, " + nombre + "!";
    }

    public static void main(String[] args) {
        App app = new App();
        System.out.println(app.saludar("Maven"));
    }
}
```

```java
// src/test/java/com/miempresa/AppTest.java
package com.miempresa;

import org.junit.Test;
import static org.junit.Assert.*;

public class AppTest {
    @Test
    public void testSaludar() {
        App app = new App();
        assertEquals("Hola, Maven!", app.saludar("Maven"));
    }
}
```

```bash
# Compilar y ejecutar tests
mvn clean test

# Empaquetar
mvn clean package

# Ejecutar la aplicacion
java -jar target/mi-primera-app-1.0.0.jar
```

### Ejemplo Empresarial: Proyecto Spring Boot

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <!-- POM Padre de Spring Boot -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
        <relativePath/>
    </parent>

    <groupId>com.empresa</groupId>
    <artifactId>servicio-usuarios</artifactId>
    <version>2.1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>Servicio de Usuarios</name>
    <description>Microservicio REST para gestion de usuarios</description>

    <properties>
        <java.version>21</java.version>
        <mapstruct.version>1.5.5.Final</mapstruct.version>
        <testcontainers.version>1.19.3</testcontainers.version>
    </properties>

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
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <!-- Base de datos -->
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- MapStruct -->
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
            <version>${mapstruct.version}</version>
        </dependency>

        <!-- Testing -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>postgresql</artifactId>
            <version>${testcontainers.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

    <!-- Perfiles para diferentes entornos -->
    <profiles>
        <profile>
            <id>dev</id>
            <properties>
                <spring.profiles.active>dev</spring.profiles.active>
            </properties>
        </profile>
        <profile>
            <id>prod</id>
            <properties>
                <spring.profiles.active>prod</spring.profiles.active>
            </properties>
        </profile>
    </profiles>
</project>
```

---

## Comparaciones

### Maven vs Compilacion Manual

| Tarea | Compilacion Manual | Maven |
|-------|-------------------|-------|
| Agregar una libreria | Descargar JAR, ponerlo en lib/ | Agregar 5 lineas al POM |
| Actualizar libreria | Descargar nueva version, reemplazar | Cambiar numero de version |
| Resolver dependencias transitivas | Investigar y descargar manualmente | Automatico |
| Compilar | `javac -cp lib/* ...` | `mvn compile` |
| Ejecutar tests | Script personalizado | `mvn test` |
| Empaquetar | `jar cvf ...` | `mvn package` |
| Nuevo desarrollador entra al equipo | Leer documentacion extensa | `mvn clean install` |

### Maven vs Make/Ant

| Aspecto | Make | Ant | Maven |
|---------|------|-----|-------|
| Paradigma | Imperativo | Imperativo | Declarativo |
| Dependencias | No gestiona | Con Ivy | Integrado |
| Convenciones | Ninguna | Ninguna | Estandarizadas |
| Curva aprendizaje | Media | Baja | Media |
| Flexibilidad | Alta | Alta | Media |
| Mantenibilidad | Baja | Media | Alta |

---

## Diagramas

### Componentes de Maven

```mermaid
graph LR
    subgraph "Entrada"
        A[pom.xml]
        B[Codigo Fuente]
        C[Recursos]
    end

    subgraph "Maven Core"
        D[Lector de POM]
        E[Resolutor de Dependencias]
        F[Ejecutor de Ciclo de Vida]
        G[Gestor de Plugins]
    end

    subgraph "Salida"
        H[JAR / WAR / EAR]
        I[Reportes]
        J[Sitio Web]
    end

    A --> D
    B --> F
    C --> F
    D --> E
    D --> F
    F --> G
    G --> H
    G --> I
    G --> J
```

### Repositorios de Maven

```mermaid
graph TD
    A[Proyecto Maven] -->|busca| B[Repositorio Local<br>~/.m2/repository]
    B -->|no encontrado| C{Repositorio Corporativo<br>Nexus/Artifactory?}
    C -->|si| D[Nexus / Artifactory]
    C -->|no| E[Maven Central]
    D -->|no encontrado| E
    E -->|descarga| D
    D -->|descarga| B
    E -->|descarga directa| B
```

---

## Checklist

- [ ] Instalacion de Maven verificada con `mvn -version`
- [ ] JAVA_HOME configurado correctamente
- [ ] Entender la diferencia entre build manual y Maven
- [ ] Conocer el principio de convencion sobre configuracion
- [ ] Saber crear un proyecto desde archetype
- [ ] Entender la estructura de directorios estandar
- [ ] Conocer los comandos basicos: `compile`, `test`, `package`, `install`
- [ ] Saber usar Maven Wrapper (`mvnw`)
- [ ] Conocer la ubicacion del repositorio local (`~/.m2/repository`)
- [ ] Entender el flujo de resolucion de dependencias

---

## Errores Frecuentes en Entrevistas

| Error | Correccion |
|-------|------------|
| "Maven es solo para compilar" | Maven gestiona todo el ciclo de vida: dependencias, build, test, documentacion, deploy |
| "Maven y Ant son lo mismo" | Ant es imperativo (dices COMO), Maven es declarativo (dices QUE) |
| "Maven solo funciona con Java" | Maven soporta Kotlin, Scala, Groovy y otros lenguajes JVM |
| "Maven descarga dependencias de internet cada vez" | Maven usa un repositorio local como cache (`~/.m2/repository`) |
| "El pom.xml reemplaza al codigo" | El POM describe el proyecto, no contiene logica de negocio |
| Confundir `mvn install` con instalacion de software | `mvn install` instala el artefacto en el repositorio local Maven |
| No mencionar las coordenadas GAV | Son fundamentales: groupId, artifactId, version |
| Decir que Maven no soporta multi-modulo | Maven tiene excelente soporte para proyectos multi-modulo |

---

## Enlaces Oficiales

- [Sitio oficial de Apache Maven](https://maven.apache.org/)
- [Historia de Maven](https://maven.apache.org/background/history-of-maven.html)
- [Guia en 5 minutos](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
- [Convencion de directorios](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
- [Descargar Maven](https://maven.apache.org/download.cgi)
- [Maven Wrapper](https://maven.apache.org/wrapper/)

---

[← Volver al indice](./README.md) | [Siguiente: POM XML →](./02-pom-xml.md)
