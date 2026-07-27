# 02 - POM XML (Project Object Model)

[← Anterior: Introduccion a Maven](./01-introduccion-maven.md) | [Siguiente: Dependencias →](./03-dependencias.md)

---

## Tabla de Contenidos

1. [Que es el POM](#que-es-el-pom)
2. [Estructura del POM](#estructura-del-pom)
3. [Coordenadas GAV](#coordenadas-gav)
4. [Propiedades](#propiedades)
5. [POM Padre (Parent POM)](#pom-padre-parent-pom)
6. [BOM (Bill of Materials)](#bom-bill-of-materials)
7. [Super POM y POM Efectivo](#super-pom-y-pom-efectivo)
8. [Cuando usar y cuando no usar](#cuando-usar-y-cuando-no-usar)
9. [Ventajas y Desventajas](#ventajas-y-desventajas)
10. [Errores Comunes](#errores-comunes)
11. [Buenas Practicas](#buenas-practicas)
12. [Ejemplos de Codigo](#ejemplos-de-codigo)
13. [Diagramas](#diagramas)
14. [Checklist](#checklist)
15. [Errores Frecuentes en Entrevistas](#errores-frecuentes-en-entrevistas)
16. [Enlaces Oficiales](#enlaces-oficiales)

---

## Que es el POM

El **POM (Project Object Model)** es el archivo fundamental de todo proyecto Maven. Es un archivo XML llamado `pom.xml` ubicado en la raiz del proyecto que contiene toda la informacion necesaria para que Maven construya el proyecto.

El POM es **declarativo**: describes QUE necesitas, no COMO hacerlo. Maven interpreta el POM y ejecuta las acciones correspondientes. Cada proyecto Maven DEBE tener un `pom.xml`. Sin el, Maven no puede funcionar.

### Conceptos Clave

- **Herencia**: Un POM puede heredar configuracion de un POM padre
- **Agregacion**: Un POM padre puede agregar multiples modulos hijos
- **Interpolacion**: Las propiedades definidas en el POM se resuelven automaticamente con `${propiedad}`
- **Super POM**: Todos los POMs heredan implicitamente del Super POM de Maven

---

## Estructura del POM

El POM tiene una estructura jerarquica bien definida. A continuacion se muestra la estructura completa con todas las secciones posibles:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <!-- Version del modelo POM (siempre 4.0.0) -->
    <modelVersion>4.0.0</modelVersion>

    <!-- === COORDENADAS (obligatorias) === -->
    <groupId>com.empresa</groupId>
    <artifactId>mi-proyecto</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>jar</packaging>  <!-- jar, war, ear, pom -->

    <!-- === METADATOS (opcionales) === -->
    <name>Mi Proyecto</name>
    <description>Descripcion del proyecto</description>
    <url>https://github.com/empresa/mi-proyecto</url>

    <!-- === POM PADRE (opcional) === -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
        <relativePath/>
    </parent>

    <!-- === PROPIEDADES === -->
    <properties>
        <java.version>21</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <!-- === DEPENDENCIAS === -->
    <dependencies>
        <!-- Dependencias del proyecto -->
    </dependencies>

    <!-- === GESTION DE DEPENDENCIAS === -->
    <dependencyManagement>
        <dependencies>
            <!-- Versiones centralizadas -->
        </dependencies>
    </dependencyManagement>

    <!-- === BUILD === -->
    <build>
        <plugins>
            <!-- Plugins de construccion -->
        </plugins>
    </build>

    <!-- === PERFILES === -->
    <profiles>
        <!-- Configuraciones por entorno -->
    </profiles>

    <!-- === REPOSITORIOS === -->
    <repositories>
        <!-- Repositorios remotos adicionales -->
    </repositories>

    <!-- === MODULOS (para proyectos multi-modulo) === -->
    <modules>
        <module>modulo-api</module>
        <module>modulo-core</module>
    </modules>
</project>
```

### Secciones del POM

| Seccion | Proposito | Obligatoria |
|---------|-----------|-------------|
| `modelVersion` | Version del modelo POM | Si (siempre 4.0.0) |
| `groupId` | Identificador del grupo/organizacion | Si |
| `artifactId` | Nombre unico del artefacto | Si |
| `version` | Version del artefacto | Si |
| `packaging` | Tipo de empaquetado | No (default: jar) |
| `parent` | POM padre del que hereda | No |
| `properties` | Variables reutilizables | No |
| `dependencies` | Librerias necesarias | No |
| `dependencyManagement` | Versiones centralizadas | No |
| `build` | Configuracion de construccion | No |
| `profiles` | Configuraciones condicionales | No |
| `repositories` | Repositorios de dependencias | No |
| `modules` | Sub-modulos del proyecto | No |

---

## Coordenadas GAV

Las coordenadas **GAV** (GroupId, ArtifactId, Version) son el sistema de identificacion unico de Maven. Cada artefacto en el ecosistema Maven se identifica de forma unica por estas tres coordenadas.

### GroupId

Identifica la organizacion o grupo que produce el artefacto. Sigue la convencion de paquetes Java (nombre de dominio invertido).

```xml
<groupId>com.empresa.proyecto</groupId>
<!-- Ejemplos reales -->
<!-- org.springframework -->
<!-- com.google.guava -->
<!-- org.apache.commons -->
```

### ArtifactId

Nombre unico del artefacto dentro del grupo. Debe ser descriptivo y usar guiones para separar palabras.

```xml
<artifactId>servicio-usuarios</artifactId>
<!-- Ejemplos reales -->
<!-- spring-boot-starter-web -->
<!-- guava -->
<!-- commons-lang3 -->
```

### Version

Numero de version del artefacto. Maven distingue entre versiones **release** y **SNAPSHOT**:

```xml
<!-- Version release (inmutable, para produccion) -->
<version>1.0.0</version>
<version>2.3.1</version>

<!-- Version SNAPSHOT (en desarrollo, puede cambiar) -->
<version>1.0.0-SNAPSHOT</version>
<version>2.4.0-SNAPSHOT</version>
```

### Tabla de Convenciones para Versiones

| Tipo | Formato | Ejemplo | Uso |
|------|---------|---------|-----|
| Release | `X.Y.Z` | `1.2.3` | Produccion, inmutable |
| SNAPSHOT | `X.Y.Z-SNAPSHOT` | `1.2.3-SNAPSHOT` | Desarrollo activo |
| Release Candidate | `X.Y.Z-RC1` | `2.0.0-RC1` | Pre-release |
| Milestone | `X.Y.Z-M1` | `3.0.0-M1` | Version temprana |
| Alpha/Beta | `X.Y.Z-alpha1` | `1.0.0-beta2` | Pruebas |

### Versionado Semantico (Recomendado)

```
MAJOR.MINOR.PATCH
  |      |     |
  |      |     └── Correcciones de bugs (compatibles)
  |      └──────── Nuevas funcionalidades (compatibles)
  └─────────────── Cambios incompatibles (breaking changes)
```

---

## Propiedades

Las propiedades permiten definir valores reutilizables en el POM, facilitando el mantenimiento y la consistencia.

### Tipos de Propiedades

```xml
<properties>
    <!-- 1. Propiedades personalizadas -->
    <java.version>21</java.version>
    <spring.version>6.1.0</spring.version>
    <junit.version>5.10.1</junit.version>

    <!-- 2. Propiedades de proyecto Maven -->
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>

    <!-- 3. Propiedades del compilador -->
    <maven.compiler.source>21</maven.compiler.source>
    <maven.compiler.target>21</maven.compiler.target>
</properties>

<!-- Uso de propiedades con ${} -->
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-core</artifactId>
        <version>${spring.version}</version>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>${junit.version}</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### Propiedades Predefinidas de Maven

| Propiedad | Descripcion | Ejemplo de valor |
|-----------|-------------|-----------------|
| `${project.groupId}` | GroupId del proyecto | `com.empresa` |
| `${project.artifactId}` | ArtifactId del proyecto | `mi-app` |
| `${project.version}` | Version del proyecto | `1.0.0` |
| `${project.basedir}` | Directorio raiz del proyecto | `/home/user/mi-app` |
| `${project.build.directory}` | Directorio target | `/home/user/mi-app/target` |
| `${maven.home}` | Directorio de instalacion Maven | `/usr/share/maven` |
| `${settings.localRepository}` | Repositorio local | `~/.m2/repository` |
| `${env.VARIABLE}` | Variables de entorno | `${env.JAVA_HOME}` |

---

## POM Padre (Parent POM)

Un POM padre permite compartir configuracion comun entre multiples proyectos o modulos. Los hijos heredan dependencias, plugins, propiedades y configuraciones del padre.

### Estructura de Herencia

```mermaid
graph TD
    A[Super POM<br>Maven interno] --> B[POM Padre<br>com.empresa:parent:1.0]
    B --> C[Modulo API<br>com.empresa:api:1.0]
    B --> D[Modulo Core<br>com.empresa:core:1.0]
    B --> E[Modulo Web<br>com.empresa:web:1.0]

    style A fill:#e6e6e6
    style B fill:#b3d9ff
    style C fill:#ccffcc
    style D fill:#ccffcc
    style E fill:#ccffcc
```

### POM Padre - Ejemplo

```xml
<!-- parent/pom.xml -->
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.empresa</groupId>
    <artifactId>parent-proyecto</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging> <!-- IMPORTANTE: packaging debe ser "pom" -->

    <properties>
        <java.version>21</java.version>
        <spring-boot.version>3.2.0</spring-boot.version>
        <mapstruct.version>1.5.5.Final</mapstruct.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <!-- dependencyManagement: define versiones sin incluirlas -->
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
            <dependency>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct</artifactId>
                <version>${mapstruct.version}</version>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <!-- Plugins comunes para todos los hijos -->
    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.12.0</version>
                    <configuration>
                        <source>${java.version}</source>
                        <target>${java.version}</target>
                    </configuration>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>

    <modules>
        <module>modulo-api</module>
        <module>modulo-core</module>
        <module>modulo-web</module>
    </modules>
</project>
```

### POM Hijo - Ejemplo

```xml
<!-- modulo-api/pom.xml -->
<project>
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.empresa</groupId>
        <artifactId>parent-proyecto</artifactId>
        <version>1.0.0</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <!-- groupId y version se heredan del padre -->
    <artifactId>modulo-api</artifactId>

    <dependencies>
        <!-- No necesita version: la hereda de dependencyManagement -->
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
        </dependency>
    </dependencies>
</project>
```

---

## BOM (Bill of Materials)

Un **BOM** es un POM especial cuyo unico proposito es centralizar versiones de dependencias. Se importa en la seccion `dependencyManagement` y permite declarar dependencias sin especificar version.

### Diferencia entre Parent POM y BOM

| Aspecto | Parent POM | BOM |
|---------|-----------|-----|
| Relacion | Herencia (`<parent>`) | Importacion (`<scope>import</scope>`) |
| Limite | Solo un padre | Multiples BOMs |
| Incluye | Todo (plugins, propiedades, deps) | Solo versiones de dependencias |
| packaging | `pom` | `pom` |
| Uso tipico | Proyectos multi-modulo | Plataformas y frameworks |

### Ejemplo: Crear un BOM

```xml
<!-- bom/pom.xml -->
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.empresa</groupId>
    <artifactId>empresa-bom</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>com.empresa</groupId>
                <artifactId>libreria-comun</artifactId>
                <version>2.1.0</version>
            </dependency>
            <dependency>
                <groupId>com.empresa</groupId>
                <artifactId>libreria-seguridad</artifactId>
                <version>3.0.5</version>
            </dependency>
            <dependency>
                <groupId>com.empresa</groupId>
                <artifactId>libreria-persistencia</artifactId>
                <version>1.8.2</version>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

### Ejemplo: Usar un BOM

```xml
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.empresa</groupId>
    <artifactId>mi-servicio</artifactId>
    <version>1.0.0</version>

    <dependencyManagement>
        <dependencies>
            <!-- Importar BOM propio -->
            <dependency>
                <groupId>com.empresa</groupId>
                <artifactId>empresa-bom</artifactId>
                <version>1.0.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
            <!-- Importar BOM de Spring Boot -->
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>3.2.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <!-- Sin version: se resuelve desde el BOM -->
        <dependency>
            <groupId>com.empresa</groupId>
            <artifactId>libreria-comun</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>
</project>
```

---

## Super POM y POM Efectivo

### Super POM

Todos los POMs heredan implicitamente del **Super POM** de Maven. Este define los valores por defecto como:

- Repositorio central (`https://repo.maven.apache.org/maven2`)
- Directorio de salida (`target`)
- Directorio de fuentes (`src/main/java`)
- Directorio de tests (`src/test/java`)
- Plugin de compilacion, surefire, etc.

### POM Efectivo

El **POM Efectivo** es la combinacion del Super POM + POMs padre + POM del proyecto. Para verlo:

```bash
# Ver el POM efectivo (resultado de toda la herencia)
mvn help:effective-pom

# Guardarlo en un archivo
mvn help:effective-pom -Doutput=effective-pom.xml
```

```mermaid
graph TD
    A[Super POM<br>Valores por defecto de Maven] --> B[POM Padre<br>spring-boot-starter-parent]
    B --> C[POM del Proyecto<br>mi-servicio/pom.xml]
    C --> D[POM Efectivo<br>Combinacion de todo]

    style D fill:#ffcc00
```

---

## Cuando usar y cuando no usar

### Cuando USAR configuraciones avanzadas del POM

- **Parent POM**: proyectos multi-modulo o cuando multiples proyectos comparten configuracion
- **BOM**: cuando se gestionan plataformas con muchas librerias interrelacionadas
- **Propiedades**: siempre que una version o valor se repita mas de una vez
- **Perfiles**: cuando el build varia segun el entorno (dev, staging, prod)

### Cuando NO usar

- **Parent POM**: no forzar herencia solo por reutilizar una dependencia
- **BOM**: no crear un BOM para menos de 3-4 dependencias
- **Propiedades**: no crear propiedades para valores que se usan una sola vez
- **Modulos**: no dividir en modulos un proyecto pequeno que no lo necesita

---

## Ventajas y Desventajas

| Ventaja | Desventaja |
|---------|------------|
| Estructura estandarizada y predecible | XML verboso y dificil de leer en POMs grandes |
| Herencia permite reutilizar configuracion | La herencia excesiva complica el debugging |
| BOM centraliza versiones | Multiples BOMs pueden generar conflictos |
| Propiedades evitan repeticion | Propiedades mal nombradas confunden |
| POM efectivo muestra la configuracion real | POM efectivo puede tener miles de lineas |

---

## Errores Comunes

### 1. Olvidar `<packaging>pom</packaging>` en el padre

```xml
<!-- INCORRECTO: sin packaging pom, Maven intentara generar un JAR -->
<project>
    <groupId>com.empresa</groupId>
    <artifactId>padre</artifactId>
    <version>1.0.0</version>
    <modules>
        <module>hijo-a</module>
    </modules>
</project>

<!-- CORRECTO -->
<project>
    <groupId>com.empresa</groupId>
    <artifactId>padre</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>
    <modules>
        <module>hijo-a</module>
    </modules>
</project>
```

### 2. Confundir `dependencies` con `dependencyManagement`

```xml
<!-- dependencyManagement: solo DECLARA versiones, NO incluye la dependencia -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.google.guava</groupId>
            <artifactId>guava</artifactId>
            <version>32.1.3-jre</version>
        </dependency>
    </dependencies>
</dependencyManagement>

<!-- dependencies: INCLUYE la dependencia en el proyecto -->
<dependencies>
    <dependency>
        <groupId>com.google.guava</groupId>
        <artifactId>guava</artifactId>
        <!-- version tomada de dependencyManagement -->
    </dependency>
</dependencies>
```

### 3. Usar `<relativePath>` incorrecto

```xml
<!-- INCORRECTO: busca en directorio padre por defecto -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.0</version>
    <!-- Sin relativePath, Maven busca en ../ -->
</parent>

<!-- CORRECTO: para padres remotos, usar relativePath vacio -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.0</version>
    <relativePath/> <!-- Busca en repositorio, no en directorio padre -->
</parent>
```

### 4. No definir encoding

```xml
<!-- INCORRECTO: sin encoding puede variar entre plataformas -->
<properties>
    <java.version>21</java.version>
</properties>

<!-- CORRECTO: siempre definir encoding -->
<properties>
    <java.version>21</java.version>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
</properties>
```

---

## Buenas Practicas

1. **Siempre definir encoding UTF-8** en propiedades
2. **Usar propiedades para versiones** que se repiten
3. **Usar `dependencyManagement`** para centralizar versiones en proyectos multi-modulo
4. **Usar BOM** de frameworks (Spring Boot, Jakarta EE) en lugar de gestionar versiones manualmente
5. **No hardcodear rutas** en el POM; usar propiedades de Maven (`${project.basedir}`)
6. **Mantener el POM ordenado**: coordenadas, parent, properties, dependencies, build, profiles
7. **Usar `<relativePath/>`** vacio para padres que estan en repositorios remotos
8. **Versionar el padre y BOM** con cuidado; cambios impactan a todos los hijos
9. **Preferir convencion sobre configuracion**: no redefinir lo que Maven ya hace por defecto
10. **Documentar propiedades no obvias** con comentarios XML

---

## Ejemplo Empresarial Completo

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
        <relativePath/>
    </parent>

    <groupId>com.empresa.plataforma</groupId>
    <artifactId>plataforma-parent</artifactId>
    <version>2.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <name>Plataforma Empresarial - Parent</name>
    <description>POM padre para todos los microservicios de la plataforma</description>

    <properties>
        <!-- Java -->
        <java.version>21</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>

        <!-- Versiones de dependencias propias -->
        <plataforma-commons.version>1.5.0</plataforma-commons.version>
        <plataforma-security.version>2.0.1</plataforma-security.version>

        <!-- Versiones de terceros -->
        <mapstruct.version>1.5.5.Final</mapstruct.version>
        <testcontainers.version>1.19.3</testcontainers.version>
        <archunit.version>1.2.1</archunit.version>

        <!-- Plugin versions -->
        <jacoco.version>0.8.11</jacoco.version>
        <sonar.version>3.10.0.2594</sonar.version>

        <!-- Configuracion de calidad -->
        <jacoco.minimum.coverage>0.80</jacoco.minimum.coverage>
        <sonar.host.url>https://sonar.empresa.com</sonar.host.url>
    </properties>

    <dependencyManagement>
        <dependencies>
            <!-- BOM de Testcontainers -->
            <dependency>
                <groupId>org.testcontainers</groupId>
                <artifactId>testcontainers-bom</artifactId>
                <version>${testcontainers.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

            <!-- Librerias internas -->
            <dependency>
                <groupId>com.empresa.plataforma</groupId>
                <artifactId>plataforma-commons</artifactId>
                <version>${plataforma-commons.version}</version>
            </dependency>
            <dependency>
                <groupId>com.empresa.plataforma</groupId>
                <artifactId>plataforma-security</artifactId>
                <version>${plataforma-security.version}</version>
            </dependency>

            <!-- MapStruct -->
            <dependency>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct</artifactId>
                <version>${mapstruct.version}</version>
            </dependency>

            <!-- ArchUnit -->
            <dependency>
                <groupId>com.tngtech.archunit</groupId>
                <artifactId>archunit-junit5</artifactId>
                <version>${archunit.version}</version>
                <scope>test</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <!-- Dependencias comunes a TODOS los modulos -->
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.jacoco</groupId>
                    <artifactId>jacoco-maven-plugin</artifactId>
                    <version>${jacoco.version}</version>
                </plugin>
            </plugins>
        </pluginManagement>

        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

    <modules>
        <module>servicio-usuarios</module>
        <module>servicio-pedidos</module>
        <module>servicio-notificaciones</module>
        <module>libreria-comun</module>
    </modules>

    <!-- Repositorios corporativos -->
    <repositories>
        <repository>
            <id>empresa-releases</id>
            <url>https://nexus.empresa.com/repository/maven-releases</url>
        </repository>
        <repository>
            <id>empresa-snapshots</id>
            <url>https://nexus.empresa.com/repository/maven-snapshots</url>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>

    <distributionManagement>
        <repository>
            <id>empresa-releases</id>
            <url>https://nexus.empresa.com/repository/maven-releases</url>
        </repository>
        <snapshotRepository>
            <id>empresa-snapshots</id>
            <url>https://nexus.empresa.com/repository/maven-snapshots</url>
        </snapshotRepository>
    </distributionManagement>
</project>
```

---

## Diagramas

### Flujo de Resolucion del POM

```mermaid
graph TD
    A[Leer pom.xml del proyecto] --> B{Tiene parent?}
    B -->|Si| C[Resolver POM padre]
    B -->|No| D[Usar Super POM]
    C --> E{Padre tiene parent?}
    E -->|Si| C
    E -->|No| D
    D --> F[Combinar toda la cadena de herencia]
    F --> G[Interpolar propiedades $]
    G --> H[Resolver dependencyManagement]
    H --> I[POM Efectivo final]
```

### Relacion entre Secciones del POM

```mermaid
graph LR
    A[properties] -->|"${version}"| B[dependencies]
    A -->|"${version}"| C[dependencyManagement]
    C -->|versiones| B
    A -->|"${config}"| D[build/plugins]
    E[parent] -->|herencia| A
    E -->|herencia| C
    E -->|herencia| D
    F[profiles] -->|sobreescribe| A
    F -->|sobreescribe| B
    F -->|sobreescribe| D
```

---

## Checklist

- [ ] Conocer las coordenadas GAV y sus convenciones
- [ ] Entender la diferencia entre SNAPSHOT y release
- [ ] Saber definir y usar propiedades
- [ ] Comprender la herencia de POMs (parent)
- [ ] Diferenciar `dependencies` de `dependencyManagement`
- [ ] Saber que es un BOM y como importarlo
- [ ] Conocer el Super POM y como ver el POM efectivo
- [ ] Configurar encoding y version de Java correctamente
- [ ] Saber usar `<relativePath/>` para padres remotos
- [ ] Entender la estructura de un proyecto multi-modulo

---

## Errores Frecuentes en Entrevistas

| Error | Correccion |
|-------|------------|
| "dependencyManagement agrega la dependencia al proyecto" | Solo declara versiones; hay que agregar la dependencia en `<dependencies>` |
| "Solo puedes tener un BOM" | Puedes importar multiples BOMs en `dependencyManagement` |
| "El POM padre debe estar en el mismo repositorio" | Puede estar en un repositorio remoto (Nexus, Artifactory) |
| Confundir `<parent>` con `<dependencyManagement>` | Parent es herencia completa; BOM (import) solo centraliza versiones |
| No saber que es SNAPSHOT | SNAPSHOT indica version en desarrollo, puede cambiar; release es inmutable |
| "modelVersion puede ser diferente de 4.0.0" | Actualmente siempre es 4.0.0 (Maven 4 introducira 4.1.0) |
| No mencionar el Super POM | Todos los POMs heredan del Super POM implicitamente |
| Decir que groupId debe ser el dominio exacto | Es una convencion, no una regla tecnica; pero se recomienda seguirla |

---

## Enlaces Oficiales

- [Referencia del POM](https://maven.apache.org/pom.html)
- [Guia de herencia y agregacion](https://maven.apache.org/guides/introduction/introduction-to-the-pom.html)
- [Super POM](https://maven.apache.org/ref/3.9.6/maven-model-builder/super-pom.html)
- [Dependency Management](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#dependency-management)
- [BOM - Bill of Materials](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#bill-of-materials-bom-poms)
- [Propiedades disponibles](https://maven.apache.org/ref/3.9.6/maven-model-builder/)

---

[← Anterior: Introduccion a Maven](./01-introduccion-maven.md) | [Siguiente: Dependencias →](./03-dependencias.md)
