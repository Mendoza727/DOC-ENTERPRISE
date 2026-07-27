# 04 - Ciclo de Vida de Maven

[← Anterior: Dependencias](./03-dependencias.md) | [Siguiente: Plugins →](./05-plugins.md)

---

## Tabla de Contenidos

1. [Que es el Ciclo de Vida](#que-es-el-ciclo-de-vida)
2. [Los Tres Ciclos de Vida](#los-tres-ciclos-de-vida)
3. [Ciclo de Vida Clean](#ciclo-de-vida-clean)
4. [Ciclo de Vida Default](#ciclo-de-vida-default)
5. [Ciclo de Vida Site](#ciclo-de-vida-site)
6. [Fases y Goals](#fases-y-goals)
7. [Bindings por Defecto](#bindings-por-defecto)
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

## Que es el Ciclo de Vida

El **ciclo de vida de Maven** es una secuencia ordenada de fases que definen el proceso de construccion de un proyecto. Cada fase representa una etapa del proceso y se ejecuta en orden secuencial. Cuando ejecutas una fase, **todas las fases anteriores se ejecutan automaticamente**.

### Explicacion Teorica

El ciclo de vida es uno de los conceptos mas importantes de Maven. A diferencia de herramientas como Ant o Make, donde el desarrollador define cada paso del build, Maven proporciona un proceso estandarizado. Tu solo dices "quiero empaquetar" (`mvn package`) y Maven sabe que antes debe validar, compilar y ejecutar tests.

Este enfoque tiene dos beneficios fundamentales:
1. **Consistencia**: todos los proyectos Maven siguen el mismo proceso
2. **Simplicidad**: no necesitas definir el proceso de build, solo configurar las particularidades

### Concepto Clave: Fase vs Goal

- **Fase**: etapa del ciclo de vida (ej: `compile`, `test`, `package`)
- **Goal**: tarea especifica de un plugin que se ejecuta en una fase (ej: `compiler:compile`, `surefire:test`)
- Una fase puede tener cero o mas goals asociados
- Un goal puede ejecutarse independientemente: `mvn compiler:compile`

---

## Los Tres Ciclos de Vida

Maven tiene exactamente **tres ciclos de vida** independientes:

```mermaid
graph LR
    subgraph "1. clean"
        A1[pre-clean] --> A2[clean] --> A3[post-clean]
    end

    subgraph "2. default"
        B1[validate] --> B2[compile] --> B3[test] --> B4[package] --> B5[verify] --> B6[install] --> B7[deploy]
    end

    subgraph "3. site"
        C1[pre-site] --> C2[site] --> C3[post-site] --> C4[site-deploy]
    end
```

| Ciclo | Proposito | Fases principales |
|-------|-----------|-------------------|
| **clean** | Limpiar archivos generados | `clean` |
| **default** | Construir y desplegar el proyecto | `validate`, `compile`, `test`, `package`, `verify`, `install`, `deploy` |
| **site** | Generar documentacion del proyecto | `site`, `site-deploy` |

Los ciclos son **independientes**. Ejecutar `mvn package` no ejecuta `clean`. Por eso es comun combinarlos:

```bash
# Combinar clean + default hasta package
mvn clean package

# Combinar clean + default hasta install
mvn clean install

# Solo clean
mvn clean

# Solo site
mvn site
```

---

## Ciclo de Vida Clean

El ciclo **clean** elimina los archivos generados por builds anteriores (directorio `target/`).

### Fases del Ciclo Clean

| Fase | Descripcion | Goal asociado |
|------|-------------|---------------|
| `pre-clean` | Ejecutar procesos antes de la limpieza | Ninguno por defecto |
| `clean` | Eliminar el directorio `target/` | `maven-clean-plugin:clean` |
| `post-clean` | Ejecutar procesos despues de la limpieza | Ninguno por defecto |

```bash
# Ejecutar clean
mvn clean

# Equivalente a ejecutar: pre-clean -> clean
# Elimina el directorio target/ completo
```

### Configuracion del Plugin Clean

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-clean-plugin</artifactId>
            <version>3.3.2</version>
            <configuration>
                <!-- Directorios adicionales a limpiar -->
                <filesets>
                    <fileset>
                        <directory>logs</directory>
                    </fileset>
                    <fileset>
                        <directory>generated-sources</directory>
                    </fileset>
                </filesets>
            </configuration>
        </plugin>
    </plugins>
</build>
```

---

## Ciclo de Vida Default

El ciclo **default** es el principal y contiene todas las fases para construir y desplegar el proyecto. Tiene 23 fases en total, pero las mas importantes son 7.

### Todas las Fases del Ciclo Default

| # | Fase | Descripcion |
|---|------|-------------|
| 1 | `validate` | Valida que el proyecto es correcto y toda la informacion necesaria esta disponible |
| 2 | `initialize` | Inicializa el estado del build (propiedades, directorios) |
| 3 | `generate-sources` | Genera codigo fuente para inclusion en compilacion |
| 4 | `process-sources` | Procesa el codigo fuente (filtrado de recursos) |
| 5 | `generate-resources` | Genera recursos para inclusion en el paquete |
| 6 | `process-resources` | Copia y procesa recursos al directorio destino |
| 7 | **`compile`** | **Compila el codigo fuente del proyecto** |
| 8 | `process-classes` | Post-procesamiento de archivos generados (bytecode enhancement) |
| 9 | `generate-test-sources` | Genera codigo fuente de test |
| 10 | `process-test-sources` | Procesa el codigo fuente de test |
| 11 | `generate-test-resources` | Genera recursos de test |
| 12 | `process-test-resources` | Copia y procesa recursos de test |
| 13 | **`test`** | **Ejecuta tests unitarios (no requiere empaquetado)** |
| 14 | `prepare-package` | Operaciones necesarias antes de empaquetar |
| 15 | **`package`** | **Empaqueta el codigo en formato distribuible (JAR/WAR)** |
| 16 | `pre-integration-test` | Preparar entorno para tests de integracion |
| 17 | `integration-test` | Ejecuta tests de integracion |
| 18 | `post-integration-test` | Limpieza del entorno de tests de integracion |
| 19 | **`verify`** | **Verifica que el paquete es valido y cumple criterios de calidad** |
| 20 | **`install`** | **Instala el paquete en el repositorio local (~/.m2/repository)** |
| 21 | **`deploy`** | **Copia el paquete al repositorio remoto (Nexus/Artifactory)** |

### Las 7 Fases Principales

```mermaid
graph LR
    A[validate] -->|"Proyecto valido?"| B[compile]
    B -->|"javac"| C[test]
    C -->|"surefire"| D[package]
    D -->|"JAR/WAR"| E[verify]
    E -->|"calidad"| F[install]
    F -->|"~/.m2"| G[deploy]
    G -->|"Nexus"| H((Fin))

    style A fill:#e6f3ff
    style B fill:#cce5ff
    style C fill:#b3d9ff
    style D fill:#99ccff
    style E fill:#80bfff
    style F fill:#66b3ff
    style G fill:#4da6ff
```

### Que hace cada fase principal

#### validate

```bash
mvn validate
# Verifica que el POM es valido y tiene toda la informacion necesaria
# Verifica que las propiedades requeridas estan definidas
# NO compila ni ejecuta nada
```

#### compile

```bash
mvn compile
# Ejecuta: validate -> ... -> compile
# Compila src/main/java -> target/classes
# Procesa src/main/resources -> target/classes
# NO compila ni ejecuta tests
```

#### test

```bash
mvn test
# Ejecuta: validate -> ... -> compile -> ... -> test
# Compila src/test/java -> target/test-classes
# Ejecuta tests unitarios con Surefire
# Genera reportes en target/surefire-reports/
```

#### package

```bash
mvn package
# Ejecuta: validate -> ... -> test -> ... -> package
# Crea el artefacto: target/mi-app-1.0.0.jar (o .war)
# El artefacto NO se instala en el repositorio local
```

#### verify

```bash
mvn verify
# Ejecuta: validate -> ... -> package -> ... -> verify
# Ejecuta tests de integracion con Failsafe
# Verifica calidad del paquete (checksums, firmas)
```

#### install

```bash
mvn install
# Ejecuta: validate -> ... -> verify -> install
# Copia el artefacto a ~/.m2/repository/com/empresa/mi-app/1.0.0/
# Disponible como dependencia para otros proyectos locales
```

#### deploy

```bash
mvn deploy
# Ejecuta: validate -> ... -> install -> deploy
# Sube el artefacto al repositorio remoto (Nexus/Artifactory)
# Requiere configuracion de distributionManagement en el POM
# Requiere credenciales en settings.xml
```

---

## Ciclo de Vida Site

El ciclo **site** genera documentacion del proyecto como un sitio web.

### Fases del Ciclo Site

| Fase | Descripcion |
|------|-------------|
| `pre-site` | Procesos antes de generar el sitio |
| `site` | Genera la documentacion del proyecto |
| `post-site` | Procesos despues de generar el sitio |
| `site-deploy` | Publica el sitio generado en un servidor web |

```bash
# Generar sitio
mvn site

# El sitio se genera en target/site/index.html
# Incluye: Javadoc, reportes de dependencias, licencia, etc.
```

### Configuracion del Sitio

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-site-plugin</artifactId>
            <version>4.0.0-M13</version>
        </plugin>
    </plugins>
</build>

<reporting>
    <plugins>
        <!-- Javadoc -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-javadoc-plugin</artifactId>
            <version>3.6.3</version>
        </plugin>
        <!-- Reporte de dependencias -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-project-info-reports-plugin</artifactId>
            <version>3.5.0</version>
        </plugin>
        <!-- Cobertura con JaCoCo -->
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <version>0.8.11</version>
        </plugin>
    </plugins>
</reporting>
```

---

## Fases y Goals

### Relacion entre Fases y Goals

Una **fase** es un paso abstracto del ciclo de vida. Un **goal** es una tarea concreta de un plugin. Las fases se ejecutan a traves de los goals que tienen asociados.

```mermaid
graph TD
    subgraph "Fase: compile"
        A["compiler:compile"]
    end

    subgraph "Fase: test"
        B["compiler:testCompile"]
        C["surefire:test"]
    end

    subgraph "Fase: package"
        D["jar:jar (para packaging=jar)"]
        E["war:war (para packaging=war)"]
    end

    subgraph "Fase: install"
        F["install:install"]
    end

    subgraph "Fase: deploy"
        G["deploy:deploy"]
    end
```

### Ejecutar Goals Directamente

No es necesario ejecutar todo el ciclo de vida. Puedes ejecutar goals individuales:

```bash
# Ejecutar goal directamente (sin pasar por el ciclo de vida)
mvn compiler:compile        # Solo compila, sin validate
mvn surefire:test           # Solo ejecuta tests, sin compilar
mvn dependency:tree         # Goal del plugin dependency
mvn help:effective-pom      # Goal del plugin help
mvn versions:display-dependency-updates  # Ver actualizaciones disponibles

# Combinar fases y goals
mvn clean package dependency:tree

# Ejecutar multiples fases
mvn clean install
```

### Diferencia Practica: Fase vs Goal

```bash
# FASE: ejecuta TODAS las fases anteriores
mvn test
# Ejecuta: validate -> initialize -> ... -> compile -> ... -> test
# Resultado: compila Y ejecuta tests

# GOAL: ejecuta SOLO esa tarea
mvn surefire:test
# Ejecuta: SOLO la ejecucion de tests
# Si no compilaste antes, FALLA
```

---

## Bindings por Defecto

Cada tipo de empaquetado (`jar`, `war`, `pom`, `ear`) tiene diferentes goals asociados por defecto a las fases.

### Bindings para packaging=jar

| Fase | Plugin:Goal |
|------|-------------|
| `process-resources` | `resources:resources` |
| `compile` | `compiler:compile` |
| `process-test-resources` | `resources:testResources` |
| `test-compile` | `compiler:testCompile` |
| `test` | `surefire:test` |
| `package` | `jar:jar` |
| `install` | `install:install` |
| `deploy` | `deploy:deploy` |

### Bindings para packaging=war

| Fase | Plugin:Goal |
|------|-------------|
| `process-resources` | `resources:resources` |
| `compile` | `compiler:compile` |
| `process-test-resources` | `resources:testResources` |
| `test-compile` | `compiler:testCompile` |
| `test` | `surefire:test` |
| `package` | `war:war` |
| `install` | `install:install` |
| `deploy` | `deploy:deploy` |

### Bindings para packaging=pom

| Fase | Plugin:Goal |
|------|-------------|
| `install` | `install:install` |
| `deploy` | `deploy:deploy` |

El tipo `pom` tiene muy pocos bindings porque es solo un contenedor de configuracion (POM padre o BOM).

---

## Cuando usar y cuando no usar

### Cuando usar cada fase

| Situacion | Comando | Justificacion |
|-----------|---------|---------------|
| Desarrollo rapido | `mvn compile` | Solo verificar que compila |
| Antes de commit | `mvn test` | Asegurar que los tests pasan |
| Crear JAR/WAR | `mvn package` | Generar artefacto |
| Probar integracion | `mvn verify` | Ejecutar tests de integracion |
| Proyecto como dependencia local | `mvn install` | Disponible en `~/.m2` |
| Publicar artefacto | `mvn deploy` | Subir a Nexus/Artifactory |
| Build limpio | `mvn clean package` | Limpiar antes de empaquetar |
| Generar documentacion | `mvn site` | Javadoc y reportes |

### Cuando NO hacer ciertas cosas

- **No uses `mvn deploy` sin configurar `distributionManagement`**: fallara
- **No uses `mvn install` en CI/CD sin necesidad**: contamina el repositorio local del agente
- **No saltes tests en CI/CD**: `mvn package -DskipTests` es aceptable solo en desarrollo local
- **No ejecutes `mvn site` en cada build**: es lento y solo necesario para documentacion

---

## Ventajas y Desventajas

| Ventaja | Desventaja |
|---------|------------|
| Proceso estandarizado y predecible | No se puede reordenar fases |
| Ejecucion secuencial automatica | Ejecutar una fase tarda porque ejecuta todas las anteriores |
| Facil de entender y recordar | 23 fases del ciclo default es mucho para memorizar |
| Extensible con plugins | Agregar goals a fases incorrectas causa confusion |
| Convencion uniforme para todos los proyectos | Dificil hacer builds condicionales |
| Separa tests unitarios (test) de integracion (verify) | No hay paralelismo nativo entre fases |

---

## Errores Comunes

### 1. Creer que `mvn package` ejecuta `clean`

```bash
# INCORRECTO: puede usar archivos viejos del target/
mvn package

# CORRECTO: limpiar antes de empaquetar
mvn clean package
```

### 2. Confundir `mvn install` con instalar software

```bash
# mvn install NO instala la aplicacion en el sistema operativo
# INSTALA el artefacto en el repositorio local de Maven (~/.m2/repository)
mvn install
# Resultado: ~/.m2/repository/com/empresa/mi-app/1.0.0/mi-app-1.0.0.jar
```

### 3. Saltarse tests incorrectamente

```bash
# Salta compilacion Y ejecucion de tests
mvn package -Dmaven.test.skip=true

# Compila tests pero no los ejecuta (PREFERIDO)
mvn package -DskipTests

# La diferencia importa: -DskipTests aun compila los tests,
# detectando errores de compilacion en el codigo de test
```

### 4. No entender la ejecucion secuencial

```bash
# Cuando ejecutas mvn verify, se ejecutan TODAS estas fases:
# validate -> initialize -> generate-sources -> process-sources ->
# generate-resources -> process-resources -> compile -> process-classes ->
# generate-test-sources -> process-test-sources -> generate-test-resources ->
# process-test-resources -> test-compile -> test -> prepare-package ->
# package -> pre-integration-test -> integration-test ->
# post-integration-test -> verify

# No puedes ejecutar verify sin pasar por compile y test
```

### 5. Usar deploy sin configuracion

```xml
<!-- mvn deploy falla sin distributionManagement -->

<!-- CORRECTO: configurar repositorio de destino -->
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

<!-- Y credenciales en ~/.m2/settings.xml -->
```

---

## Buenas Practicas

1. **Siempre usar `mvn clean` antes de builds importantes**: asegura un build limpio
2. **Usar `mvn verify` en CI/CD**, no `mvn install`: evita contaminar el repositorio local del agente
3. **Separar tests unitarios (`test`) de integracion (`verify`)**: unitarios con Surefire, integracion con Failsafe
4. **No saltar tests en pipelines de CI/CD**: solo es aceptable en desarrollo local temporal
5. **Usar `mvn package -DskipTests`** en lugar de `-Dmaven.test.skip=true`: al menos compila los tests
6. **Configurar `distributionManagement`** antes de usar `mvn deploy`
7. **Asociar plugins a las fases correctas**: tests de integracion en `integration-test`, no en `test`
8. **Usar Maven Wrapper** para garantizar la version del ciclo de vida
9. **Ejecutar builds con `-T` para paralelismo** en multi-modulo: `mvn -T 4 clean install`
10. **Monitorear tiempos** de cada fase para identificar cuellos de botella

---

## Ejemplos de Codigo

### Ejemplo Simple: Build Basico con Fases

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.ejemplo</groupId>
    <artifactId>ciclo-vida-demo</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.1</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

```bash
# Flujo tipico de desarrollo:

# 1. Validar proyecto
mvn validate
# [INFO] BUILD SUCCESS

# 2. Compilar
mvn compile
# [INFO] --- compiler:3.11.0:compile (default-compile) ---
# [INFO] Compiling 5 source files to target/classes

# 3. Ejecutar tests
mvn test
# [INFO] --- surefire:3.2.2:test (default-test) ---
# [INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0

# 4. Empaquetar
mvn clean package
# [INFO] --- jar:3.3.0:jar (default-jar) ---
# [INFO] Building jar: target/ciclo-vida-demo-1.0.0.jar

# 5. Instalar en repositorio local
mvn clean install
# [INFO] --- install:3.1.1:install (default-install) ---
# [INFO] Installing target/ciclo-vida-demo-1.0.0.jar to ~/.m2/repository/...
```

### Ejemplo Empresarial: Pipeline Completo con Fases Personalizadas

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
    <artifactId>servicio-completo</artifactId>
    <version>1.0.0</version>

    <properties>
        <java.version>21</java.version>
        <jacoco.version>0.8.11</jacoco.version>
        <minimum.coverage>0.80</minimum.coverage>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- FASE compile: compilador Java -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <source>${java.version}</source>
                    <target>${java.version}</target>
                    <compilerArgs>
                        <arg>-parameters</arg>
                    </compilerArgs>
                </configuration>
            </plugin>

            <!-- FASE test: tests unitarios con Surefire -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <configuration>
                    <includes>
                        <include>**/*Test.java</include>
                        <include>**/*Tests.java</include>
                    </includes>
                    <excludes>
                        <exclude>**/*IT.java</exclude>
                        <exclude>**/*IntegrationTest.java</exclude>
                    </excludes>
                </configuration>
            </plugin>

            <!-- FASE integration-test: tests de integracion con Failsafe -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-failsafe-plugin</artifactId>
                <executions>
                    <execution>
                        <goals>
                            <goal>integration-test</goal>
                            <goal>verify</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <includes>
                        <include>**/*IT.java</include>
                        <include>**/*IntegrationTest.java</include>
                    </includes>
                </configuration>
            </plugin>

            <!-- FASE verify: cobertura de codigo con JaCoCo -->
            <plugin>
                <groupId>org.jacoco</groupId>
                <artifactId>jacoco-maven-plugin</artifactId>
                <version>${jacoco.version}</version>
                <executions>
                    <!-- Preparar agente antes de tests -->
                    <execution>
                        <id>prepare-agent</id>
                        <goals>
                            <goal>prepare-agent</goal>
                        </goals>
                    </execution>
                    <!-- Verificar cobertura en fase verify -->
                    <execution>
                        <id>check-coverage</id>
                        <phase>verify</phase>
                        <goals>
                            <goal>check</goal>
                        </goals>
                        <configuration>
                            <rules>
                                <rule>
                                    <element>BUNDLE</element>
                                    <limits>
                                        <limit>
                                            <counter>LINE</counter>
                                            <value>COVEREDRATIO</value>
                                            <minimum>${minimum.coverage}</minimum>
                                        </limit>
                                    </limits>
                                </rule>
                            </rules>
                        </configuration>
                    </execution>
                </executions>
            </plugin>

            <!-- FASE package: Spring Boot -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>

            <!-- FASE validate: enforcer -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-enforcer-plugin</artifactId>
                <version>3.4.1</version>
                <executions>
                    <execution>
                        <id>enforce-versions</id>
                        <phase>validate</phase>
                        <goals>
                            <goal>enforce</goal>
                        </goals>
                        <configuration>
                            <rules>
                                <requireMavenVersion>
                                    <version>[3.8,)</version>
                                </requireMavenVersion>
                                <requireJavaVersion>
                                    <version>[21,)</version>
                                </requireJavaVersion>
                            </rules>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

```bash
# Pipeline tipico en CI/CD:

# 1. Build completo con verificacion de calidad
mvn clean verify

# 2. Deploy a Nexus (solo en rama main)
mvn clean deploy -Pprod

# 3. Build paralelo para multi-modulo
mvn -T 4 clean verify

# 4. Build con cache de Maven (GitHub Actions)
# Se cachea ~/.m2/repository entre builds
```

---

## Diagramas

### Ciclo de Vida Default Detallado

```mermaid
flowchart TD
    A[mvn verify] -->|"Ejecuta TODO esto"| B[validate]
    B --> C[initialize]
    C --> D[generate-sources]
    D --> E[process-sources]
    E --> F[generate-resources]
    F --> G[process-resources]
    G --> H["compile<br>(compiler:compile)"]
    H --> I[process-classes]
    I --> J[generate-test-sources]
    J --> K[process-test-sources]
    K --> L[generate-test-resources]
    L --> M[process-test-resources]
    M --> N["test-compile<br>(compiler:testCompile)"]
    N --> O["test<br>(surefire:test)"]
    O --> P[prepare-package]
    P --> Q["package<br>(jar:jar)"]
    Q --> R[pre-integration-test]
    R --> S["integration-test<br>(failsafe:integration-test)"]
    S --> T[post-integration-test]
    T --> U["verify<br>(failsafe:verify)"]

    style H fill:#b3d9ff
    style O fill:#b3d9ff
    style Q fill:#b3d9ff
    style S fill:#b3d9ff
    style U fill:#b3d9ff
```

### Comparacion de Comandos Comunes

```mermaid
graph LR
    subgraph "mvn compile"
        A1[validate] --> A2[compile]
    end

    subgraph "mvn test"
        B1[validate] --> B2[compile] --> B3[test]
    end

    subgraph "mvn package"
        C1[validate] --> C2[compile] --> C3[test] --> C4[package]
    end

    subgraph "mvn install"
        D1[validate] --> D2[compile] --> D3[test] --> D4[package] --> D5[verify] --> D6[install]
    end
```

---

## Checklist

- [ ] Conocer los 3 ciclos de vida: clean, default, site
- [ ] Saber las 7 fases principales del ciclo default
- [ ] Entender que ejecutar una fase ejecuta todas las anteriores
- [ ] Diferenciar entre fase y goal
- [ ] Saber que `mvn clean package` combina dos ciclos
- [ ] Conocer la diferencia entre `-DskipTests` y `-Dmaven.test.skip`
- [ ] Entender la diferencia entre `install` y `deploy`
- [ ] Saber asociar plugins a fases correctas
- [ ] Conocer los bindings por defecto segun el packaging
- [ ] Saber usar `-T` para builds paralelos en multi-modulo

---

## Errores Frecuentes en Entrevistas

| Error | Correccion |
|-------|------------|
| "Maven tiene 2 ciclos de vida" | Tiene 3: clean, default, site |
| "clean es una fase del ciclo default" | clean es un ciclo independiente |
| "`mvn package` incluye clean" | Son ciclos independientes; hay que combinar: `mvn clean package` |
| "install instala la app en el servidor" | install copia el artefacto al repositorio local `~/.m2` |
| "deploy sube al servidor de produccion" | deploy publica en un repositorio Maven (Nexus/Artifactory) |
| No saber el orden de las fases | validate -> compile -> test -> package -> verify -> install -> deploy |
| Confundir fase con goal | Fase es una etapa del ciclo; goal es una tarea concreta de un plugin |
| "Se puede ejecutar package sin compilar" | No, package ejecuta automaticamente compile y test antes |
| "test e integration-test son lo mismo" | test usa Surefire (unitarios), integration-test usa Failsafe (integracion) |
| No saber que es el ciclo site | Genera documentacion del proyecto como sitio web |

---

## Enlaces Oficiales

- [Introduccion al ciclo de vida](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
- [Referencia del ciclo de vida](https://maven.apache.org/ref/3.9.6/maven-core/lifecycles.html)
- [Bindings por defecto](https://maven.apache.org/ref/3.9.6/maven-core/default-bindings.html)
- [Plugin Clean](https://maven.apache.org/plugins/maven-clean-plugin/)
- [Plugin Site](https://maven.apache.org/plugins/maven-site-plugin/)
- [Plugin Surefire](https://maven.apache.org/surefire/maven-surefire-plugin/)
- [Plugin Failsafe](https://maven.apache.org/surefire/maven-failsafe-plugin/)

---

[← Anterior: Dependencias](./03-dependencias.md) | [Siguiente: Plugins →](./05-plugins.md)
