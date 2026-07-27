# 03 - Dependencias en Maven

[← Anterior: POM XML](./02-pom-xml.md) | [Siguiente: Ciclo de Vida →](./04-ciclo-vida.md)

---

## Tabla de Contenidos

1. [Que son las Dependencias](#que-son-las-dependencias)
2. [Declaracion de Dependencias](#declaracion-de-dependencias)
3. [Scopes de Dependencias](#scopes-de-dependencias)
4. [Dependencias Transitivas](#dependencias-transitivas)
5. [Exclusiones de Dependencias](#exclusiones-de-dependencias)
6. [Dependency Management](#dependency-management)
7. [Conflictos y Resolucion](#conflictos-y-resolucion)
8. [Cuando usar y cuando no usar cada Scope](#cuando-usar-y-cuando-no-usar-cada-scope)
9. [Ventajas y Desventajas](#ventajas-y-desventajas)
10. [Errores Comunes](#errores-comunes)
11. [Buenas Practicas](#buenas-practicas)
12. [Ejemplos de Codigo](#ejemplos-de-codigo)
13. [Diagramas](#diagramas)
14. [Checklist](#checklist)
15. [Errores Frecuentes en Entrevistas](#errores-frecuentes-en-entrevistas)
16. [Enlaces Oficiales](#enlaces-oficiales)

---

## Que son las Dependencias

Las **dependencias** en Maven son librerias externas que tu proyecto necesita para compilar, ejecutar o probar. Maven gestiona automaticamente la descarga, almacenamiento y resolucion de estas librerias y todas sus sub-dependencias (dependencias transitivas).

### Explicacion Teorica

Antes de Maven, agregar una libreria como Hibernate a un proyecto significaba:
1. Descargar el JAR de Hibernate
2. Descubrir que Hibernate necesita 15+ librerias adicionales
3. Descargar cada una manualmente
4. Verificar compatibilidad de versiones
5. Agregar todas al classpath

Con Maven, basta una declaracion en el POM:

```xml
<dependency>
    <groupId>org.hibernate.orm</groupId>
    <artifactId>hibernate-core</artifactId>
    <version>6.4.0.Final</version>
</dependency>
```

Maven descarga Hibernate y todas sus dependencias transitivas automaticamente.

---

## Declaracion de Dependencias

### Estructura Basica

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>    <!-- Organizacion -->
        <artifactId>spring-boot-starter-web</artifactId> <!-- Nombre -->
        <version>3.2.0</version>                         <!-- Version -->
        <scope>compile</scope>                           <!-- Alcance (opcional) -->
        <type>jar</type>                                 <!-- Tipo (opcional, default: jar) -->
        <optional>false</optional>                       <!-- Opcional (default: false) -->
        <exclusions>                                     <!-- Exclusiones (opcional) -->
            <exclusion>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-tomcat</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
</dependencies>
```

### Elementos de una Dependencia

| Elemento | Obligatorio | Descripcion |
|----------|-------------|-------------|
| `groupId` | Si | Identificador del grupo |
| `artifactId` | Si | Nombre del artefacto |
| `version` | Si* | Version (*puede heredarse de `dependencyManagement`) |
| `scope` | No | Alcance de la dependencia (default: `compile`) |
| `type` | No | Tipo de artefacto (default: `jar`) |
| `classifier` | No | Clasificador adicional (ej: `sources`, `javadoc`) |
| `optional` | No | Si es opcional para dependientes (default: `false`) |
| `exclusions` | No | Dependencias transitivas a excluir |

---

## Scopes de Dependencias

El **scope** define en que fases del build y en que classpaths estara disponible una dependencia. Maven tiene 6 scopes:

### Tabla Comparativa de Scopes

| Scope | Compilacion | Tests | Runtime | Empaquetado | Transitiva |
|-------|:-----------:|:-----:|:-------:|:-----------:|:----------:|
| `compile` | Si | Si | Si | Si | Si |
| `provided` | Si | Si | No | No | No |
| `runtime` | No | Si | Si | Si | Si |
| `test` | No | Si | No | No | No |
| `system` | Si | Si | No | No | No |
| `import` | - | - | - | - | - |

### compile (por defecto)

La dependencia esta disponible en todas las fases. Se incluye en el artefacto final y se propaga como transitiva.

```xml
<!-- Scope compile: disponible siempre, se empaqueta -->
<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>32.1.3-jre</version>
    <!-- scope omitido = compile por defecto -->
</dependency>
```

**Usar para**: librerias que tu codigo usa directamente y necesita en produccion (Jackson, Apache Commons, Guava).

### provided

La dependencia es necesaria para compilar pero NO se incluye en el artefacto final. Se espera que el entorno de ejecucion la proporcione.

```xml
<!-- Scope provided: el servidor de aplicaciones la proporciona -->
<dependency>
    <groupId>jakarta.servlet</groupId>
    <artifactId>jakarta.servlet-api</artifactId>
    <version>6.0.0</version>
    <scope>provided</scope>
</dependency>

<!-- Lombok: solo necesario en compilacion -->
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.18.30</version>
    <scope>provided</scope>
</dependency>
```

**Usar para**: APIs de servlet (las proporciona Tomcat/Jetty), Lombok, anotaciones de procesamiento.

### runtime

La dependencia NO es necesaria para compilar, pero SI para ejecutar. No esta en el classpath de compilacion.

```xml
<!-- Scope runtime: driver JDBC, no se usa en import directos -->
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>42.7.1</version>
    <scope>runtime</scope>
</dependency>

<!-- Implementacion de SLF4J -->
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.4.14</version>
    <scope>runtime</scope>
</dependency>
```

**Usar para**: drivers JDBC, implementaciones de logging, implementaciones de interfaces SPI.

### test

La dependencia solo esta disponible para compilar y ejecutar tests. No se incluye en el artefacto final.

```xml
<!-- Scope test: solo para pruebas -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.1</version>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>5.8.0</version>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.assertj</groupId>
    <artifactId>assertj-core</artifactId>
    <version>3.25.1</version>
    <scope>test</scope>
</dependency>
```

**Usar para**: JUnit, Mockito, AssertJ, Testcontainers, H2 para tests.

### system

Similar a `provided`, pero requiere especificar la ruta al JAR en el sistema de archivos. **No recomendado**.

```xml
<!-- Scope system: NO RECOMENDADO, evitar en lo posible -->
<dependency>
    <groupId>com.legacy</groupId>
    <artifactId>legacy-lib</artifactId>
    <version>1.0</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/lib/legacy-lib-1.0.jar</systemPath>
</dependency>
```

**Usar para**: Nunca si es posible evitarlo. Solo para JARs propietarios sin repositorio.

### import

Scope especial que solo se usa dentro de `<dependencyManagement>` para importar un BOM.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.2.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

---

## Dependencias Transitivas

Las **dependencias transitivas** son las dependencias de tus dependencias. Maven las resuelve automaticamente.

### Ejemplo Visual

```mermaid
graph TD
    A[Tu Proyecto] -->|"dependencia directa"| B[spring-boot-starter-web]
    B -->|"transitiva"| C[spring-web]
    B -->|"transitiva"| D[spring-boot-starter-tomcat]
    B -->|"transitiva"| E[spring-boot-starter-json]
    D -->|"transitiva"| F[tomcat-embed-core]
    D -->|"transitiva"| G[tomcat-embed-websocket]
    E -->|"transitiva"| H[jackson-databind]
    H -->|"transitiva"| I[jackson-core]
    H -->|"transitiva"| J[jackson-annotations]

    style A fill:#ffcc00
    style B fill:#b3d9ff
    style C fill:#ccffcc
    style D fill:#ccffcc
    style E fill:#ccffcc
    style F fill:#e6ffe6
    style G fill:#e6ffe6
    style H fill:#e6ffe6
    style I fill:#f0fff0
    style J fill:#f0fff0
```

Tu proyecto declara **una** dependencia directa, pero Maven descarga y gestiona **nueve** JARs.

### Como la Transitiva Hereda el Scope

Cuando una dependencia tiene dependencias transitivas, el scope de la transitiva se ve afectado:

| Dependencia Directa | Transitiva Original | Scope Resultante |
|---------------------|--------------------|-|
| compile | compile | compile |
| compile | runtime | runtime |
| compile | provided | - (omitida) |
| compile | test | - (omitida) |
| provided | compile | provided |
| provided | runtime | provided |
| runtime | compile | runtime |
| runtime | runtime | runtime |
| test | compile | test |
| test | runtime | test |

### Ver el Arbol de Dependencias

```bash
# Arbol completo
mvn dependency:tree

# Filtrar por grupo
mvn dependency:tree -Dincludes=org.springframework

# Formato verbose (muestra conflictos)
mvn dependency:tree -Dverbose

# Guardar en archivo
mvn dependency:tree -DoutputFile=deps.txt
```

Ejemplo de salida:

```
com.empresa:mi-app:jar:1.0.0
├── org.springframework.boot:spring-boot-starter-web:jar:3.2.0:compile
│   ├── org.springframework.boot:spring-boot-starter:jar:3.2.0:compile
│   │   ├── org.springframework.boot:spring-boot:jar:3.2.0:compile
│   │   ├── org.springframework.boot:spring-boot-autoconfigure:jar:3.2.0:compile
│   │   └── org.yaml:snakeyaml:jar:2.2:compile
│   ├── org.springframework:spring-web:jar:6.1.1:compile
│   └── org.springframework.boot:spring-boot-starter-tomcat:jar:3.2.0:compile
│       └── org.apache.tomcat.embed:tomcat-embed-core:jar:10.1.16:compile
└── org.junit.jupiter:junit-jupiter:jar:5.10.1:test
```

---

## Exclusiones de Dependencias

Las exclusiones permiten eliminar dependencias transitivas no deseadas. Casos comunes:

- Conflictos de version entre librerias
- Reemplazar una implementacion por otra (ej: Tomcat por Jetty)
- Eliminar librerias con vulnerabilidades conocidas

```xml
<!-- Ejemplo: Reemplazar Tomcat por Jetty en Spring Boot -->
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <exclusions>
            <!-- Excluir Tomcat -->
            <exclusion>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-tomcat</artifactId>
            </exclusion>
        </exclusions>
    </dependency>

    <!-- Agregar Jetty como reemplazo -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-jetty</artifactId>
    </dependency>
</dependencies>
```

```xml
<!-- Ejemplo: Resolver conflicto de logging -->
<dependency>
    <groupId>org.apache.hadoop</groupId>
    <artifactId>hadoop-client</artifactId>
    <version>3.3.6</version>
    <exclusions>
        <!-- Excluir SLF4J viejo que trae Hadoop -->
        <exclusion>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-log4j12</artifactId>
        </exclusion>
        <!-- Excluir Log4J 1.x (vulnerabilidades) -->
        <exclusion>
            <groupId>log4j</groupId>
            <artifactId>log4j</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

### Exclusion Global (Maven 3.2+)

```xml
<!-- Excluir una dependencia de TODAS las transitivas -->
<!-- Se puede hacer con un plugin o con exclusiones individuales -->
<!-- Maven no tiene exclusion global nativa; alternativa con plugin: -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-enforcer-plugin</artifactId>
    <version>3.4.1</version>
    <executions>
        <execution>
            <id>ban-bad-dependencies</id>
            <goals>
                <goal>enforce</goal>
            </goals>
            <configuration>
                <rules>
                    <bannedDependencies>
                        <excludes>
                            <exclude>log4j:log4j</exclude>
                            <exclude>commons-logging:commons-logging</exclude>
                        </excludes>
                    </bannedDependencies>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

---

## Dependency Management

`dependencyManagement` centraliza las versiones de dependencias sin agregarlas al proyecto. Los modulos hijos solo necesitan declarar `groupId` y `artifactId`.

### Diferencia Clave

```mermaid
graph LR
    subgraph "dependencyManagement"
        A["Define VERSION<br>No agrega al classpath"]
    end

    subgraph "dependencies"
        B["Agrega al classpath<br>Hereda version de mgmt"]
    end

    A -->|"version disponible"| B
```

### Ejemplo Practico

```xml
<!-- POM Padre -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>2.16.0</version>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-core</artifactId>
            <version>2.16.0</version>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.datatype</groupId>
            <artifactId>jackson-datatype-jsr310</artifactId>
            <version>2.16.0</version>
        </dependency>
    </dependencies>
</dependencyManagement>

<!-- POM Hijo: solo groupId + artifactId, sin version -->
<dependencies>
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <!-- version 2.16.0 se hereda automaticamente -->
    </dependency>
    <dependency>
        <groupId>com.fasterxml.jackson.datatype</groupId>
        <artifactId>jackson-datatype-jsr310</artifactId>
        <!-- version 2.16.0 se hereda automaticamente -->
    </dependency>
</dependencies>
```

---

## Conflictos y Resolucion

Cuando dos dependencias transitivas traen versiones diferentes de una misma libreria, Maven debe resolver el conflicto.

### Reglas de Resolucion de Maven

1. **Nearest Definition (Definicion mas cercana)**: la version mas cercana al proyecto en el arbol de dependencias gana
2. **First Declaration (Primera declaracion)**: en caso de empate en profundidad, gana la que se declaro primero en el POM

```mermaid
graph TD
    A[Mi Proyecto] --> B[Libreria A]
    A --> C[Libreria B]
    B --> D["Guava 31.0 (profundidad 2)"]
    C --> E[Libreria C]
    E --> F["Guava 32.0 (profundidad 3)"]

    style D fill:#ccffcc
    style F fill:#ffcccc

    A -.->|"Maven elige"| D
```

En este ejemplo, Guava 31.0 gana porque esta a profundidad 2 (mas cerca), aunque Guava 32.0 es mas reciente.

### Forzar una Version Especifica

```xml
<!-- Opcion 1: Declarar como dependencia directa (profundidad 1 = gana siempre) -->
<dependencies>
    <dependency>
        <groupId>com.google.guava</groupId>
        <artifactId>guava</artifactId>
        <version>32.1.3-jre</version> <!-- Forzar esta version -->
    </dependency>
</dependencies>

<!-- Opcion 2: Usar dependencyManagement -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.google.guava</groupId>
            <artifactId>guava</artifactId>
            <version>32.1.3-jre</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### Analizar Conflictos

```bash
# Ver conflictos en verbose
mvn dependency:tree -Dverbose

# Ejemplo de salida con conflicto:
# [INFO] +- org.apache.hadoop:hadoop-client:jar:3.3.6:compile
# [INFO] |  \- com.google.guava:guava:jar:27.0-jre:compile
# [INFO] +- com.google.cloud:google-cloud-storage:jar:2.30.0:compile
# [INFO] |  \- (com.google.guava:guava:jar:32.1.3-jre:compile - omitted for conflict)

# Analizar dependencias no usadas o faltantes
mvn dependency:analyze
```

---

## Cuando usar y cuando no usar cada Scope

### Guia de Decision

| Pregunta | Si | No |
|----------|----|----|
| Tu codigo importa clases de esta libreria? | `compile` o `provided` | `runtime` |
| La necesitas solo en tests? | `test` | Otro scope |
| El servidor la proporciona en runtime? | `provided` | `compile` |
| Es un driver o implementacion SPI? | `runtime` | `compile` |
| Es un JAR local sin repositorio? | Publicar en Nexus | No usar `system` |

### Cuando NO usar

- **No uses `compile` para drivers JDBC**: usa `runtime` para evitar acoplar tu codigo a un driver especifico
- **No uses `compile` para APIs de servlet**: usa `provided`, el servidor las proporciona
- **No uses `system`**: publicar en un repositorio corporativo (Nexus/Artifactory) es la solucion correcta
- **No omitas `test` para librerias de testing**: contamina el artefacto final

---

## Ventajas y Desventajas

| Ventaja | Desventaja |
|---------|------------|
| Resolucion automatica de transitivas | Puede traer librerias inesperadas |
| Scopes permiten control granular | Scope incorrecto causa errores en runtime |
| dependencyManagement centraliza versiones | Anadir complejidad en proyectos simples |
| Exclusiones resuelven conflictos | Muchas exclusiones indican problemas de diseno |
| Repositorio local como cache | La primera build descarga todo (puede ser lento) |
| Reproducibilidad con versiones fijas | SNAPSHOT puede romper la reproducibilidad |

---

## Errores Comunes

### 1. No especificar scope test para librerias de testing

```xml
<!-- INCORRECTO: JUnit se empaqueta en el JAR final -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.1</version>
    <!-- Sin scope = compile = se incluye en produccion -->
</dependency>

<!-- CORRECTO -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.1</version>
    <scope>test</scope>
</dependency>
```

### 2. Usar versiones SNAPSHOT en produccion

```xml
<!-- INCORRECTO en produccion: SNAPSHOT puede cambiar -->
<dependency>
    <groupId>com.empresa</groupId>
    <artifactId>libreria-interna</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>

<!-- CORRECTO en produccion: version release inmutable -->
<dependency>
    <groupId>com.empresa</groupId>
    <artifactId>libreria-interna</artifactId>
    <version>1.0.0</version>
</dependency>
```

### 3. No usar dependencyManagement en multi-modulo

```xml
<!-- INCORRECTO: cada modulo tiene su propia version -->
<!-- modulo-a/pom.xml -->
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.15.0</version>
</dependency>

<!-- modulo-b/pom.xml - VERSION DIFERENTE! -->
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.16.0</version>
</dependency>

<!-- CORRECTO: centralizar en el padre con dependencyManagement -->
```

### 4. ClassNotFoundException en runtime por scope provided

```xml
<!-- Si la dependencia NO la proporciona el servidor, no uses provided -->
<!-- Esto causa ClassNotFoundException al ejecutar -->
<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>32.1.3-jre</version>
    <scope>provided</scope> <!-- INCORRECTO si no la proporciona nadie -->
</dependency>
```

---

## Buenas Practicas

1. **Siempre especificar scope** explicitamente para dependencias no-compile
2. **Usar `dependencyManagement`** en proyectos multi-modulo
3. **Importar BOMs** de frameworks en lugar de fijar versiones manualmente
4. **Ejecutar `mvn dependency:analyze`** regularmente para detectar dependencias no usadas o no declaradas
5. **Evitar `system` scope** a toda costa; publicar en repositorio corporativo
6. **No usar rangos de versiones** (`[1.0,2.0)`) en produccion; son impredecibles
7. **Revisar `mvn dependency:tree -Dverbose`** antes de releases para detectar conflictos
8. **Usar `<optional>true</optional>`** para dependencias que los consumidores podrian no necesitar
9. **No depender de versiones SNAPSHOT** de terceros en produccion
10. **Agrupar dependencias** logicamente en el POM (Spring, testing, base de datos, etc.)

---

## Ejemplos de Codigo

### Ejemplo Simple: Aplicacion con Dependencias Basicas

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.ejemplo</groupId>
    <artifactId>app-simple</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
    </properties>

    <dependencies>
        <!-- compile: se usa en codigo y se empaqueta -->
        <dependency>
            <groupId>com.google.code.gson</groupId>
            <artifactId>gson</artifactId>
            <version>2.10.1</version>
        </dependency>

        <!-- runtime: driver, no se importa directamente -->
        <dependency>
            <groupId>org.xerial</groupId>
            <artifactId>sqlite-jdbc</artifactId>
            <version>3.44.1.0</version>
            <scope>runtime</scope>
        </dependency>

        <!-- test: solo para pruebas -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.1</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

### Ejemplo Empresarial: Microservicio con Gestion Avanzada

```xml
<project>
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
        <relativePath/>
    </parent>

    <groupId>com.empresa</groupId>
    <artifactId>servicio-pedidos</artifactId>
    <version>3.1.0</version>

    <properties>
        <java.version>21</java.version>
        <testcontainers.version>1.19.3</testcontainers.version>
        <mapstruct.version>1.5.5.Final</mapstruct.version>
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
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <!-- === SPRING BOOT === -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <exclusions>
                <exclusion>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-starter-tomcat</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jetty</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <!-- === MAPEO === -->
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
            <version>${mapstruct.version}</version>
        </dependency>

        <!-- === BASE DE DATOS === -->
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-core</artifactId>
        </dependency>

        <!-- === TESTING === -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>postgresql</artifactId>
            <scope>test</scope>
            <!-- version del BOM -->
        </dependency>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
            <!-- Enforcer: prohibir dependencias peligrosas -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-enforcer-plugin</artifactId>
                <version>3.4.1</version>
                <executions>
                    <execution>
                        <id>enforce-banned-deps</id>
                        <goals><goal>enforce</goal></goals>
                        <configuration>
                            <rules>
                                <bannedDependencies>
                                    <excludes>
                                        <exclude>log4j:log4j</exclude>
                                        <exclude>junit:junit</exclude>
                                    </excludes>
                                    <message>Usar SLF4J+Logback y JUnit 5</message>
                                </bannedDependencies>
                            </rules>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## Diagramas

### Flujo de Resolucion de Dependencias

```mermaid
flowchart TD
    A[Maven lee pom.xml] --> B[Identifica dependencias directas]
    B --> C[Para cada dependencia]
    C --> D{Existe en repo local?}
    D -->|Si| E[Usar JAR local]
    D -->|No| F[Descargar de repo remoto]
    F --> G[Guardar en repo local]
    G --> E
    E --> H[Leer POM de la dependencia]
    H --> I[Identificar dependencias transitivas]
    I --> J{Conflicto de version?}
    J -->|Si| K[Aplicar regla nearest-wins]
    J -->|No| L[Agregar al classpath]
    K --> L
    L --> M{Mas dependencias?}
    M -->|Si| C
    M -->|No| N[Classpath resuelto]
```

### Scopes y sus Classpaths

```mermaid
graph TB
    subgraph "Classpath de Compilacion"
        A[compile]
        B[provided]
    end

    subgraph "Classpath de Test"
        C[compile]
        D[provided]
        E[runtime]
        F[test]
    end

    subgraph "Classpath de Runtime"
        G[compile]
        H[runtime]
    end

    subgraph "Empaquetado Final"
        I[compile]
        J[runtime]
    end
```

---

## Checklist

- [ ] Saber declarar dependencias con coordenadas GAV
- [ ] Conocer los 6 scopes y cuando usar cada uno
- [ ] Entender que son las dependencias transitivas
- [ ] Saber excluir dependencias transitivas no deseadas
- [ ] Diferenciar `dependencies` de `dependencyManagement`
- [ ] Usar `mvn dependency:tree` para analizar dependencias
- [ ] Usar `mvn dependency:analyze` para detectar problemas
- [ ] Conocer las reglas de resolucion de conflictos (nearest wins)
- [ ] Saber importar un BOM con `scope=import`
- [ ] Evitar `system` scope y versiones SNAPSHOT en produccion

---

## Errores Frecuentes en Entrevistas

| Error | Correccion |
|-------|------------|
| No saber los scopes | Son 6: compile, provided, runtime, test, system, import |
| Confundir provided con optional | `provided` es sobre el classpath; `optional` es sobre la transitividad |
| "runtime significa que solo se ejecuta en runtime" | `runtime` SI esta en test; solo NO esta en compilacion |
| No saber como resolver conflictos | Nearest wins + declaracion directa o dependencyManagement |
| Decir que Maven descarga cada vez | Maven usa cache local en `~/.m2/repository` |
| No conocer `mvn dependency:tree` | Es la herramienta principal para diagnosticar problemas de dependencias |
| Confundir dependencies con dependencyManagement | `dependencyManagement` solo declara versiones, no agrega al classpath |
| No saber que es una dependencia transitiva | Es la dependencia de una dependencia, resuelta automaticamente |

---

## Enlaces Oficiales

- [Mecanismo de dependencias](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)
- [Scopes de dependencias](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#dependency-scope)
- [Plugin dependency:tree](https://maven.apache.org/plugins/maven-dependency-plugin/tree-mojo.html)
- [Plugin dependency:analyze](https://maven.apache.org/plugins/maven-dependency-plugin/analyze-mojo.html)
- [Maven Central Search](https://search.maven.org/)
- [Plugin Enforcer](https://maven.apache.org/enforcer/maven-enforcer-plugin/)

---

[← Anterior: POM XML](./02-pom-xml.md) | [Siguiente: Ciclo de Vida →](./04-ciclo-vida.md)
