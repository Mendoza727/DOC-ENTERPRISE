# 05 - Plugins de Maven

[← Anterior: Ciclo de Vida](./04-ciclo-vida.md) | [Volver al indice](./README.md)

---

## Tabla de Contenidos

1. [Que son los Plugins](#que-son-los-plugins)
2. [Arquitectura de Plugins](#arquitectura-de-plugins)
3. [Plugin Compiler](#plugin-compiler)
4. [Plugin Surefire](#plugin-surefire)
5. [Plugin Failsafe](#plugin-failsafe)
6. [Plugin Shade](#plugin-shade)
7. [Plugin Spring Boot](#plugin-spring-boot)
8. [Otros Plugins Comunes](#otros-plugins-comunes)
9. [Creacion de Plugins Personalizados](#creacion-de-plugins-personalizados)
10. [Configuracion Avanzada de Plugins](#configuracion-avanzada-de-plugins)
11. [Cuando usar y cuando no usar](#cuando-usar-y-cuando-no-usar)
12. [Ventajas y Desventajas](#ventajas-y-desventajas)
13. [Errores Comunes](#errores-comunes)
14. [Buenas Practicas](#buenas-practicas)
15. [Diagramas](#diagramas)
16. [Checklist](#checklist)
17. [Errores Frecuentes en Entrevistas](#errores-frecuentes-en-entrevistas)
18. [Enlaces Oficiales](#enlaces-oficiales)

---

## Que son los Plugins

Los **plugins** son el mecanismo de extension de Maven. Toda la funcionalidad real de Maven (compilar, testear, empaquetar, desplegar) se ejecuta a traves de plugins. Maven Core es solo un framework que orquesta la ejecucion de plugins segun el ciclo de vida.

### Explicacion Teorica

Un plugin es un artefacto Maven (JAR) que contiene uno o mas **goals** (metas). Cada goal es una tarea especifica que el plugin puede realizar. Los goals se asocian a fases del ciclo de vida.

Cuando ejecutas `mvn compile`, Maven no compila directamente. Lo que hace es:
1. Identifica que la fase `compile` tiene asociado el goal `compiler:compile`
2. Descarga el plugin `maven-compiler-plugin` si no esta en el repositorio local
3. Ejecuta el goal `compile` del plugin

### Plugin vs Dependencia

| Aspecto | Plugin | Dependencia |
|---------|--------|-------------|
| Proposito | Ejecutar tareas durante el build | Proveer librerias al codigo |
| Seccion del POM | `<build><plugins>` | `<dependencies>` |
| Cuando se usa | Durante la construccion | En compilacion/ejecucion |
| Ejemplo | `maven-compiler-plugin` | `spring-boot-starter-web` |
| Se incluye en el JAR final | No | Si (si scope=compile) |

---

## Arquitectura de Plugins

```mermaid
graph TD
    A[Maven Core] -->|"orquesta"| B[Plugin API]
    B --> C[maven-compiler-plugin]
    B --> D[maven-surefire-plugin]
    B --> E[maven-jar-plugin]
    B --> F[spring-boot-maven-plugin]
    B --> G[Plugin Personalizado]

    C --> C1["goal: compile"]
    C --> C2["goal: testCompile"]
    D --> D1["goal: test"]
    E --> E1["goal: jar"]
    F --> F1["goal: repackage"]
    F --> F2["goal: run"]
    G --> G1["goal: miGoal"]
```

### Estructura de Configuracion de un Plugin

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>  <!-- Grupo del plugin -->
            <artifactId>maven-compiler-plugin</artifactId> <!-- Nombre del plugin -->
            <version>3.12.0</version>                      <!-- Version -->
            <configuration>                                 <!-- Config global -->
                <source>21</source>
                <target>21</target>
            </configuration>
            <executions>                                    <!-- Ejecuciones especificas -->
                <execution>
                    <id>mi-ejecucion</id>                  <!-- ID unico -->
                    <phase>compile</phase>                  <!-- Fase asociada -->
                    <goals>
                        <goal>compile</goal>               <!-- Goal a ejecutar -->
                    </goals>
                    <configuration>                        <!-- Config especifica -->
                        <compilerArgs>
                            <arg>-parameters</arg>
                        </compilerArgs>
                    </configuration>
                </execution>
            </executions>
            <dependencies>                                 <!-- Deps del plugin -->
                <dependency>
                    <groupId>org.ow2.asm</groupId>
                    <artifactId>asm</artifactId>
                    <version>9.6</version>
                </dependency>
            </dependencies>
        </plugin>
    </plugins>
</build>
```

### plugins vs pluginManagement

Similar a `dependencies` vs `dependencyManagement`:

```xml
<!-- pluginManagement: DECLARA configuracion, NO ejecuta -->
<build>
    <pluginManagement>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.12.0</version>
                <configuration>
                    <source>21</source>
                    <target>21</target>
                </configuration>
            </plugin>
        </plugins>
    </pluginManagement>
</build>

<!-- plugins: EJECUTA el plugin, hereda config de pluginManagement -->
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <!-- version y configuration heredadas de pluginManagement -->
        </plugin>
    </plugins>
</build>
```

---

## Plugin Compiler

El **maven-compiler-plugin** compila el codigo fuente Java. Es probablemente el plugin mas importante.

### Configuracion Basica

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.12.0</version>
    <configuration>
        <source>21</source>
        <target>21</target>
        <encoding>UTF-8</encoding>
    </configuration>
</plugin>
```

### Configuracion con Release (Java 9+, recomendado)

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.12.0</version>
    <configuration>
        <!-- release reemplaza source+target y valida APIs -->
        <release>21</release>
        <encoding>UTF-8</encoding>
        <compilerArgs>
            <arg>-parameters</arg>  <!-- Preserva nombres de parametros -->
        </compilerArgs>
    </configuration>
</plugin>
```

### Alternativa con Propiedades (mas simple)

```xml
<!-- En lugar de configurar el plugin, usar propiedades -->
<properties>
    <maven.compiler.source>21</maven.compiler.source>
    <maven.compiler.target>21</maven.compiler.target>
    <!-- O con release (Java 9+) -->
    <maven.compiler.release>21</maven.compiler.release>
</properties>
```

### Configuracion con Procesadores de Anotaciones

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.12.0</version>
    <configuration>
        <release>21</release>
        <annotationProcessorPaths>
            <!-- MapStruct -->
            <path>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct-processor</artifactId>
                <version>1.5.5.Final</version>
            </path>
            <!-- Lombok (debe ir ANTES de MapStruct) -->
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>1.18.30</version>
            </path>
            <!-- Lombok-MapStruct binding -->
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok-mapstruct-binding</artifactId>
                <version>0.2.0</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

### Goals del Compiler Plugin

| Goal | Fase | Descripcion |
|------|------|-------------|
| `compiler:compile` | `compile` | Compila `src/main/java` |
| `compiler:testCompile` | `test-compile` | Compila `src/test/java` |

---

## Plugin Surefire

El **maven-surefire-plugin** ejecuta tests unitarios durante la fase `test`.

### Configuracion Basica

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.2.3</version>
    <configuration>
        <!-- Patrones de inclusion (por defecto) -->
        <includes>
            <include>**/*Test.java</include>
            <include>**/*Tests.java</include>
            <include>**/Test*.java</include>
        </includes>
        <!-- Excluir tests de integracion -->
        <excludes>
            <exclude>**/*IT.java</exclude>
            <exclude>**/*IntegrationTest.java</exclude>
        </excludes>
    </configuration>
</plugin>
```

### Configuracion Avanzada

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.2.3</version>
    <configuration>
        <!-- Ejecutar tests en paralelo -->
        <parallel>methods</parallel>
        <threadCount>4</threadCount>

        <!-- Fork de JVM para aislamiento -->
        <forkCount>2</forkCount>
        <reuseForks>true</reuseForks>

        <!-- Argumentos de JVM -->
        <argLine>-Xmx512m -XX:+UseG1GC</argLine>

        <!-- Variables de sistema para tests -->
        <systemPropertyVariables>
            <spring.profiles.active>test</spring.profiles.active>
            <db.url>jdbc:h2:mem:test</db.url>
        </systemPropertyVariables>

        <!-- Fallar al primer error -->
        <failIfNoTests>true</failIfNoTests>

        <!-- Reportes -->
        <reportFormat>xml</reportFormat>
    </configuration>
</plugin>
```

### Convenciones de Nombrado

| Patron | Plugin | Fase |
|--------|--------|------|
| `*Test.java` | Surefire | test |
| `*Tests.java` | Surefire | test |
| `Test*.java` | Surefire | test |
| `*IT.java` | Failsafe | integration-test |
| `*IntegrationTest.java` | Failsafe | integration-test |

---

## Plugin Failsafe

El **maven-failsafe-plugin** ejecuta tests de integracion durante las fases `integration-test` y `verify`. A diferencia de Surefire, si un test falla, el build no se detiene inmediatamente (permite ejecutar `post-integration-test` para limpiar recursos).

### Configuracion

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-failsafe-plugin</artifactId>
    <version>3.2.3</version>
    <executions>
        <execution>
            <goals>
                <goal>integration-test</goal> <!-- Ejecuta los tests -->
                <goal>verify</goal>           <!-- Verifica resultados -->
            </goals>
        </execution>
    </executions>
    <configuration>
        <includes>
            <include>**/*IT.java</include>
            <include>**/*IntegrationTest.java</include>
        </includes>
        <systemPropertyVariables>
            <spring.profiles.active>integration</spring.profiles.active>
        </systemPropertyVariables>
    </configuration>
</plugin>
```

### Diferencia Surefire vs Failsafe

| Aspecto | Surefire | Failsafe |
|---------|----------|----------|
| Tipo de test | Unitario | Integracion |
| Fase | `test` | `integration-test` + `verify` |
| Fallo del test | Detiene el build inmediatamente | Permite limpieza antes de fallar |
| Patron archivos | `*Test.java` | `*IT.java` |
| Goal verify | No tiene | Si (verifica despues de post-integration-test) |
| Uso tipico | Tests rapidos sin dependencias externas | Tests con DB, APIs, contenedores |

```mermaid
graph LR
    A[test<br>Surefire] -->|"Tests unitarios<br>rapidos, aislados"| B[package]
    B --> C[pre-integration-test<br>Iniciar contenedores]
    C --> D[integration-test<br>Failsafe]
    D -->|"Tests de integracion<br>DB, APIs"| E[post-integration-test<br>Detener contenedores]
    E --> F[verify<br>Failsafe verify]
```

---

## Plugin Shade

El **maven-shade-plugin** crea un **uber-JAR** (fat JAR) que contiene todas las dependencias empaquetadas dentro del mismo JAR. Util para aplicaciones standalone que se ejecutan con `java -jar`.

### Configuracion Basica

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.5.1</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <transformers>
                    <!-- Definir clase principal -->
                    <transformer implementation=
                        "org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>com.empresa.App</mainClass>
                    </transformer>
                </transformers>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### Configuracion Avanzada con Relocalizacion

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.5.1</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <!-- Reubicar paquetes para evitar conflictos -->
                <relocations>
                    <relocation>
                        <pattern>com.google.guava</pattern>
                        <shadedPattern>com.empresa.shaded.guava</shadedPattern>
                    </relocation>
                </relocations>
                <!-- Filtrar archivos innecesarios -->
                <filters>
                    <filter>
                        <artifact>*:*</artifact>
                        <excludes>
                            <exclude>META-INF/*.SF</exclude>
                            <exclude>META-INF/*.DSA</exclude>
                            <exclude>META-INF/*.RSA</exclude>
                        </excludes>
                    </filter>
                </filters>
                <!-- Combinar archivos de servicio -->
                <transformers>
                    <transformer implementation=
                        "org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>com.empresa.App</mainClass>
                    </transformer>
                    <transformer implementation=
                        "org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                </transformers>
            </configuration>
        </execution>
    </executions>
</plugin>
```

---

## Plugin Spring Boot

El **spring-boot-maven-plugin** es esencial para proyectos Spring Boot. Proporciona funcionalidades especificas como repackage, ejecucion directa y creacion de imagenes Docker.

### Configuracion Basica

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <!-- version heredada de spring-boot-starter-parent -->
</plugin>
```

### Goals del Plugin Spring Boot

| Goal | Descripcion | Comando |
|------|-------------|---------|
| `repackage` | Crea JAR ejecutable con todas las dependencias | Automatico en `package` |
| `run` | Ejecuta la aplicacion directamente | `mvn spring-boot:run` |
| `start` | Inicia la app en background (para tests de integracion) | `mvn spring-boot:start` |
| `stop` | Detiene la app en background | `mvn spring-boot:stop` |
| `build-image` | Crea imagen Docker con Buildpacks | `mvn spring-boot:build-image` |
| `build-info` | Genera `build-info.properties` | Automatico |

### Configuracion Avanzada

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <!-- Clase principal (auto-detectada normalmente) -->
        <mainClass>com.empresa.Application</mainClass>

        <!-- Excluir dependencias del JAR final -->
        <excludes>
            <exclude>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
            </exclude>
        </excludes>

        <!-- Layers para Docker (optimiza cache de capas) -->
        <layers>
            <enabled>true</enabled>
        </layers>
    </configuration>
    <executions>
        <!-- Generar info de build -->
        <execution>
            <goals>
                <goal>build-info</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

### Crear Imagen Docker

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <image>
            <name>registro.empresa.com/${project.artifactId}:${project.version}</name>
            <env>
                <BP_JVM_VERSION>21</BP_JVM_VERSION>
            </env>
        </image>
    </configuration>
</plugin>
```

```bash
# Crear imagen Docker sin Dockerfile
mvn spring-boot:build-image
```

### Shade vs Spring Boot Plugin

| Aspecto | Shade Plugin | Spring Boot Plugin |
|---------|-------------|-------------------|
| Empaquetado | Uber-JAR (todo en un JAR) | JAR con estructura especial |
| Estructura | Clases mezcladas | `BOOT-INF/classes` + `BOOT-INF/lib` |
| Tamano | Similar | Similar |
| Docker layers | No soporta | Soporta nativamente |
| Relocalizacion | Si | No necesaria |
| Uso tipico | Librerias, herramientas CLI | Aplicaciones Spring Boot |
| Ejecucion | `java -jar app.jar` | `java -jar app.jar` |

---

## Otros Plugins Comunes

### Tabla de Plugins Populares

| Plugin | Proposito | Fase tipica |
|--------|-----------|-------------|
| `maven-resources-plugin` | Copiar recursos | `process-resources` |
| `maven-jar-plugin` | Crear JAR | `package` |
| `maven-war-plugin` | Crear WAR | `package` |
| `maven-source-plugin` | Adjuntar fuentes | `package` |
| `maven-javadoc-plugin` | Generar Javadoc | `package` |
| `maven-deploy-plugin` | Desplegar a repositorio | `deploy` |
| `maven-enforcer-plugin` | Validar reglas | `validate` |
| `jacoco-maven-plugin` | Cobertura de codigo | `test` / `verify` |
| `maven-dependency-plugin` | Analizar dependencias | - (goal directo) |
| `versions-maven-plugin` | Gestionar versiones | - (goal directo) |
| `maven-release-plugin` | Gestionar releases | - (goal directo) |
| `dockerfile-maven-plugin` | Construir imagenes Docker | `package` |
| `maven-checkstyle-plugin` | Validar estilo de codigo | `validate` |
| `spotbugs-maven-plugin` | Detectar bugs estaticamente | `verify` |

### Ejemplo: Enforcer Plugin

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-enforcer-plugin</artifactId>
    <version>3.4.1</version>
    <executions>
        <execution>
            <id>enforce-rules</id>
            <goals><goal>enforce</goal></goals>
            <configuration>
                <rules>
                    <!-- Requerir version minima de Maven -->
                    <requireMavenVersion>
                        <version>[3.8.0,)</version>
                        <message>Maven 3.8+ requerido</message>
                    </requireMavenVersion>
                    <!-- Requerir version de Java -->
                    <requireJavaVersion>
                        <version>[21,)</version>
                        <message>Java 21+ requerido</message>
                    </requireJavaVersion>
                    <!-- Prohibir dependencias peligrosas -->
                    <bannedDependencies>
                        <excludes>
                            <exclude>log4j:log4j</exclude>
                        </excludes>
                    </bannedDependencies>
                    <!-- No permitir SNAPSHOTS en releases -->
                    <requireReleaseDeps>
                        <onlyWhenRelease>true</onlyWhenRelease>
                    </requireReleaseDeps>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### Ejemplo: Versions Plugin

```bash
# Ver actualizaciones disponibles de dependencias
mvn versions:display-dependency-updates

# Ver actualizaciones de plugins
mvn versions:display-plugin-updates

# Actualizar version del padre
mvn versions:update-parent

# Actualizar todas las propiedades de version
mvn versions:update-properties
```

### Ejemplo: JaCoCo Plugin

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.11</version>
    <executions>
        <execution>
            <id>prepare-agent</id>
            <goals><goal>prepare-agent</goal></goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals><goal>report</goal></goals>
        </execution>
        <execution>
            <id>check</id>
            <phase>verify</phase>
            <goals><goal>check</goal></goals>
            <configuration>
                <rules>
                    <rule>
                        <element>BUNDLE</element>
                        <limits>
                            <limit>
                                <counter>LINE</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.80</minimum>
                            </limit>
                            <limit>
                                <counter>BRANCH</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.70</minimum>
                            </limit>
                        </limits>
                    </rule>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

---

## Creacion de Plugins Personalizados

Puedes crear tus propios plugins Maven cuando necesitas logica de build especifica que ningun plugin existente cubre.

### Estructura del Proyecto

```
mi-maven-plugin/
├── pom.xml
└── src/main/java/com/empresa/
    └── SaludoMojo.java
```

### POM del Plugin

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.empresa</groupId>
    <artifactId>mi-maven-plugin</artifactId>
    <version>1.0.0</version>
    <packaging>maven-plugin</packaging> <!-- IMPORTANTE -->

    <properties>
        <maven.compiler.release>21</maven.compiler.release>
    </properties>

    <dependencies>
        <!-- API de Plugin Maven -->
        <dependency>
            <groupId>org.apache.maven</groupId>
            <artifactId>maven-plugin-api</artifactId>
            <version>3.9.6</version>
            <scope>provided</scope>
        </dependency>
        <!-- Anotaciones para Mojo -->
        <dependency>
            <groupId>org.apache.maven.plugin-tools</groupId>
            <artifactId>maven-plugin-annotations</artifactId>
            <version>3.10.2</version>
            <scope>provided</scope>
        </dependency>
        <!-- Acceso al proyecto Maven -->
        <dependency>
            <groupId>org.apache.maven</groupId>
            <artifactId>maven-project</artifactId>
            <version>2.2.1</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-plugin-plugin</artifactId>
                <version>3.10.2</version>
            </plugin>
        </plugins>
    </build>
</project>
```

### Implementacion del Mojo (Goal)

```java
package com.empresa;

import org.apache.maven.plugin.AbstractMojo;
import org.apache.maven.plugin.MojoExecutionException;
import org.apache.maven.plugins.annotations.LifecyclePhase;
import org.apache.maven.plugins.annotations.Mojo;
import org.apache.maven.plugins.annotations.Parameter;

import java.io.File;
import java.time.LocalDateTime;

/**
 * Goal que genera un archivo con informacion del build.
 * Mojo = Maven Old Java Object (similar a POJO)
 */
@Mojo(name = "generar-info", defaultPhase = LifecyclePhase.GENERATE_RESOURCES)
public class GenerarInfoMojo extends AbstractMojo {

    /** Directorio de salida */
    @Parameter(defaultValue = "${project.build.directory}",
               property = "outputDir", required = true)
    private File outputDirectory;

    /** Nombre del proyecto */
    @Parameter(defaultValue = "${project.name}", readonly = true)
    private String projectName;

    /** Version del proyecto */
    @Parameter(defaultValue = "${project.version}", readonly = true)
    private String projectVersion;

    /** Mensaje personalizable por el usuario */
    @Parameter(property = "saludo.mensaje", defaultValue = "Build exitoso")
    private String mensaje;

    @Override
    public void execute() throws MojoExecutionException {
        getLog().info("=================================");
        getLog().info("Proyecto: " + projectName);
        getLog().info("Version: " + projectVersion);
        getLog().info("Mensaje: " + mensaje);
        getLog().info("Fecha: " + LocalDateTime.now());
        getLog().info("=================================");

        // Crear directorio de salida si no existe
        if (!outputDirectory.exists()) {
            outputDirectory.mkdirs();
        }

        // Generar archivo de informacion
        File infoFile = new File(outputDirectory, "build-info.txt");
        try (var writer = new java.io.FileWriter(infoFile)) {
            writer.write("proyecto=" + projectName + "\n");
            writer.write("version=" + projectVersion + "\n");
            writer.write("fecha=" + LocalDateTime.now() + "\n");
            writer.write("mensaje=" + mensaje + "\n");
        } catch (java.io.IOException e) {
            throw new MojoExecutionException("Error generando build-info", e);
        }

        getLog().info("Archivo generado: " + infoFile.getAbsolutePath());
    }
}
```

### Uso del Plugin Personalizado

```xml
<!-- En el proyecto que usa el plugin -->
<build>
    <plugins>
        <plugin>
            <groupId>com.empresa</groupId>
            <artifactId>mi-maven-plugin</artifactId>
            <version>1.0.0</version>
            <executions>
                <execution>
                    <goals>
                        <goal>generar-info</goal>
                    </goals>
                </execution>
            </executions>
            <configuration>
                <mensaje>Build de produccion</mensaje>
            </configuration>
        </plugin>
    </plugins>
</build>
```

```bash
# Instalar el plugin en el repositorio local
cd mi-maven-plugin
mvn clean install

# Ejecutar el goal directamente
mvn com.empresa:mi-maven-plugin:generar-info

# Ejecutar con parametro
mvn com.empresa:mi-maven-plugin:generar-info -Dsaludo.mensaje="Hola Mundo"
```

---

## Configuracion Avanzada de Plugins

### Ejecuciones Multiples

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-resources-plugin</artifactId>
    <version>3.3.1</version>
    <executions>
        <!-- Primera ejecucion: copiar configuracion -->
        <execution>
            <id>copiar-config</id>
            <phase>validate</phase>
            <goals><goal>copy-resources</goal></goals>
            <configuration>
                <outputDirectory>${project.build.directory}/config</outputDirectory>
                <resources>
                    <resource>
                        <directory>src/main/config</directory>
                        <filtering>true</filtering>
                    </resource>
                </resources>
            </configuration>
        </execution>
        <!-- Segunda ejecucion: copiar scripts -->
        <execution>
            <id>copiar-scripts</id>
            <phase>package</phase>
            <goals><goal>copy-resources</goal></goals>
            <configuration>
                <outputDirectory>${project.build.directory}/scripts</outputDirectory>
                <resources>
                    <resource>
                        <directory>src/main/scripts</directory>
                    </resource>
                </resources>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### Plugins con Perfiles

```xml
<profiles>
    <profile>
        <id>calidad</id>
        <build>
            <plugins>
                <!-- Solo se ejecuta con -Pcalidad -->
                <plugin>
                    <groupId>com.github.spotbugs</groupId>
                    <artifactId>spotbugs-maven-plugin</artifactId>
                    <version>4.8.3.0</version>
                    <executions>
                        <execution>
                            <phase>verify</phase>
                            <goals><goal>check</goal></goals>
                        </execution>
                    </executions>
                </plugin>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-checkstyle-plugin</artifactId>
                    <version>3.3.1</version>
                    <executions>
                        <execution>
                            <phase>validate</phase>
                            <goals><goal>check</goal></goals>
                        </execution>
                    </executions>
                    <configuration>
                        <configLocation>checkstyle.xml</configLocation>
                        <failOnViolation>true</failOnViolation>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    </profile>
</profiles>
```

```bash
# Activar perfil de calidad
mvn clean verify -Pcalidad
```

---

## Cuando usar y cuando no usar

### Cuando USAR cada plugin

| Plugin | Cuando usarlo |
|--------|---------------|
| Compiler | Siempre (viene por defecto, configurar version Java) |
| Surefire | Siempre que tengas tests unitarios |
| Failsafe | Cuando tengas tests de integracion separados |
| Shade | Aplicaciones CLI, librerias con dependencias conflictivas |
| Spring Boot | Todos los proyectos Spring Boot |
| Enforcer | Proyectos empresariales con estandares |
| JaCoCo | Cuando necesites metricas de cobertura |
| Checkstyle | Equipos que quieren estilo de codigo uniforme |

### Cuando NO usar

- **No uses Shade con Spring Boot**: Spring Boot Plugin hace lo mismo y mejor
- **No uses Failsafe para tests unitarios**: es mas lento y permite fallos
- **No crees plugins personalizados** si un plugin existente resuelve el problema
- **No abuses de perfiles**: demasiados perfiles complican el build
- **No configures plugins sin fijar version**: resultados impredecibles

---

## Ventajas y Desventajas

| Ventaja | Desventaja |
|---------|------------|
| Extensibilidad infinita | Demasiados plugins pueden complicar el POM |
| Ecosistema enorme | Plugins abandonados pueden tener vulnerabilidades |
| Configuracion declarativa | XML verboso para configuraciones complejas |
| Reutilizacion via pluginManagement | Debugging de plugins puede ser dificil |
| Cualquiera puede crear plugins | Calidad variable entre plugins de terceros |
| Integracion con IDEs | Algunos plugins no funcionan bien con IDEs |

---

## Errores Comunes

### 1. No fijar la version del plugin

```xml
<!-- INCORRECTO: version no especificada, puede cambiar -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <release>21</release>
    </configuration>
</plugin>

<!-- CORRECTO: version fija -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.12.0</version>
    <configuration>
        <release>21</release>
    </configuration>
</plugin>
```

### 2. Confundir plugins con pluginManagement

```xml
<!-- INCORRECTO: solo pluginManagement, el plugin NO se ejecuta -->
<build>
    <pluginManagement>
        <plugins>
            <plugin>
                <groupId>org.jacoco</groupId>
                <artifactId>jacoco-maven-plugin</artifactId>
                <version>0.8.11</version>
            </plugin>
        </plugins>
    </pluginManagement>
    <!-- Falta la seccion plugins! -->
</build>

<!-- CORRECTO: pluginManagement + plugins -->
<build>
    <pluginManagement>
        <plugins>
            <plugin>
                <groupId>org.jacoco</groupId>
                <artifactId>jacoco-maven-plugin</artifactId>
                <version>0.8.11</version>
            </plugin>
        </plugins>
    </pluginManagement>
    <plugins>
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <!-- Hereda version y config de pluginManagement -->
        </plugin>
    </plugins>
</build>
```

### 3. Orden incorrecto de procesadores de anotaciones

```xml
<!-- INCORRECTO: MapStruct no ve los getters/setters de Lombok -->
<annotationProcessorPaths>
    <path>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct-processor</artifactId>
        <version>1.5.5.Final</version>
    </path>
    <path>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.30</version>
    </path>
</annotationProcessorPaths>

<!-- CORRECTO: Lombok PRIMERO, luego MapStruct -->
<annotationProcessorPaths>
    <path>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.30</version>
    </path>
    <path>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct-processor</artifactId>
        <version>1.5.5.Final</version>
    </path>
</annotationProcessorPaths>
```

---

## Buenas Practicas

1. **Siempre fijar versiones de plugins** en el POM o en `pluginManagement`
2. **Usar `pluginManagement`** en el POM padre para centralizar versiones
3. **Separar tests unitarios (Surefire) de integracion (Failsafe)** con convenciones de nombrado
4. **Usar `maven-enforcer-plugin`** para validar requisitos del proyecto
5. **Configurar JaCoCo** con cobertura minima en proyectos empresariales
6. **Usar Spring Boot Plugin** (no Shade) para aplicaciones Spring Boot
7. **Documentar plugins no estandar** con comentarios XML
8. **Ejecutar `mvn versions:display-plugin-updates`** periodicamente
9. **No crear plugins personalizados** si existe un plugin que hace lo mismo
10. **Usar perfiles** para activar plugins de calidad solo cuando sea necesario

---

## Diagramas

### Flujo de Plugins en el Ciclo de Vida

```mermaid
graph TD
    A["validate<br>enforcer:enforce"] --> B["compile<br>compiler:compile"]
    B --> C["test<br>surefire:test"]
    C --> D["package<br>jar:jar / spring-boot:repackage"]
    D --> E["integration-test<br>failsafe:integration-test"]
    E --> F["verify<br>failsafe:verify + jacoco:check"]
    F --> G["install<br>install:install"]
    G --> H["deploy<br>deploy:deploy"]

    style A fill:#ffe6e6
    style B fill:#e6f0ff
    style C fill:#e6ffe6
    style D fill:#fff0e6
    style E fill:#f0e6ff
    style F fill:#e6ffff
    style G fill:#ffe6f0
    style H fill:#f0ffe6
```

### Ecosystem de Plugins Maven

```mermaid
graph TB
    subgraph "Plugins Oficiales Apache"
        A[compiler]
        B[surefire]
        C[failsafe]
        D[jar]
        E[war]
        F[resources]
        G[deploy]
        H[enforcer]
        I[dependency]
        J[site]
    end

    subgraph "Plugins de Terceros"
        K[spring-boot]
        L[jacoco]
        M[shade]
        N[spotbugs]
        O[checkstyle]
        P[versions]
        Q[dockerfile]
    end

    subgraph "Plugins Personalizados"
        R[mi-plugin]
    end
```

---

## Checklist

- [ ] Entender la diferencia entre plugin y dependencia
- [ ] Saber configurar el plugin compiler con la version de Java
- [ ] Configurar Surefire para tests unitarios
- [ ] Configurar Failsafe para tests de integracion
- [ ] Conocer la diferencia entre Shade y Spring Boot Plugin
- [ ] Saber usar el Spring Boot Plugin (repackage, run, build-image)
- [ ] Diferenciar `plugins` de `pluginManagement`
- [ ] Saber configurar procesadores de anotaciones (Lombok, MapStruct)
- [ ] Conocer plugins de calidad (JaCoCo, Enforcer, Checkstyle)
- [ ] Entender como crear un plugin personalizado (Mojo)
- [ ] Saber fijar versiones de plugins
- [ ] Conocer `mvn versions:display-plugin-updates`

---

## Errores Frecuentes en Entrevistas

| Error | Correccion |
|-------|------------|
| "Los plugins se declaran en dependencies" | Se declaran en `<build><plugins>` |
| Confundir Surefire con Failsafe | Surefire = unitarios (fase test), Failsafe = integracion (fase verify) |
| "Shade y Spring Boot Plugin hacen lo mismo" | Shade crea uber-JAR mezclando clases; Spring Boot usa estructura BOOT-INF |
| "pluginManagement ejecuta plugins" | Solo declara configuracion; hay que activarlos en `<plugins>` |
| No saber que es un Mojo | Mojo = Maven Old Java Object, la clase que implementa un goal |
| "Los plugins se empaquetan en el JAR final" | Los plugins se ejecutan durante el build, no se incluyen en el artefacto |
| No conocer el Enforcer Plugin | Es fundamental para validar reglas en proyectos empresariales |
| Confundir `<configuration>` global con la de `<execution>` | Global aplica a todos los goals; en execution aplica solo a esa ejecucion |
| No saber el orden de Lombok + MapStruct | Lombok debe procesarse ANTES que MapStruct |
| Decir que no se pueden crear plugins propios | Cualquier desarrollador puede crear un plugin Maven |

---

## Enlaces Oficiales

- [Lista de plugins oficiales](https://maven.apache.org/plugins/)
- [Guia de desarrollo de plugins](https://maven.apache.org/guides/plugin/guide-java-plugin-development.html)
- [maven-compiler-plugin](https://maven.apache.org/plugins/maven-compiler-plugin/)
- [maven-surefire-plugin](https://maven.apache.org/surefire/maven-surefire-plugin/)
- [maven-failsafe-plugin](https://maven.apache.org/surefire/maven-failsafe-plugin/)
- [maven-shade-plugin](https://maven.apache.org/plugins/maven-shade-plugin/)
- [spring-boot-maven-plugin](https://docs.spring.io/spring-boot/docs/current/maven-plugin/reference/htmlsingle/)
- [maven-enforcer-plugin](https://maven.apache.org/enforcer/maven-enforcer-plugin/)
- [jacoco-maven-plugin](https://www.jacoco.org/jacoco/trunk/doc/maven.html)
- [versions-maven-plugin](https://www.mojohaus.org/versions/versions-maven-plugin/)

---

[← Anterior: Ciclo de Vida](./04-ciclo-vida.md) | [Volver al indice](./README.md)
