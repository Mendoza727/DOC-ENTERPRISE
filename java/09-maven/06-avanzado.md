# 06 - Maven Avanzado

## Multi-Module Projects

### Explicacion Teorica

Un proyecto multi-modulo Maven permite dividir una aplicacion grande en modulos independientes con un POM padre que coordina versiones, dependencias y plugins.

```mermaid
graph TD
    subgraph "Proyecto Multi-Module"
        P[parent-pom] --> API[api-module]
        P --> CORE[core-module]
        P --> WEB[web-module]
        P --> INFRA[infrastructure-module]

        WEB --> API
        WEB --> CORE
        INFRA --> CORE
        API --> CORE
    end

    style P fill:#6DB33F,color:#fff
```

### Estructura Real

```
my-app/
├── pom.xml                    (Parent POM)
├── core/
│   ├── pom.xml
│   └── src/main/java/...     (Domain, Value Objects, Interfaces)
├── application/
│   ├── pom.xml
│   └── src/main/java/...     (Use Cases, Services)
├── infrastructure/
│   ├── pom.xml
│   └── src/main/java/...     (JPA, REST clients, Kafka)
├── api/
│   ├── pom.xml
│   └── src/main/java/...     (Controllers, DTOs)
└── launcher/
    ├── pom.xml
    └── src/main/java/...     (Main class, Spring Boot config)
```

### Parent POM

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.0</version>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>my-app-parent</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>core</module>
        <module>application</module>
        <module>infrastructure</module>
        <module>api</module>
        <module>launcher</module>
    </modules>

    <properties>
        <java.version>21</java.version>
        <mapstruct.version>1.5.5.Final</mapstruct.version>
        <testcontainers.version>1.19.8</testcontainers.version>
    </properties>

    <!-- Dependency Management: versiones centralizadas -->
    <dependencyManagement>
        <dependencies>
            <!-- Modulos internos -->
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>core</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>application</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>infrastructure</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>api</artifactId>
                <version>${project.version}</version>
            </dependency>

            <!-- BOM externo -->
            <dependency>
                <groupId>org.testcontainers</groupId>
                <artifactId>testcontainers-bom</artifactId>
                <version>${testcontainers.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <!-- Plugins compartidos -->
    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <configuration>
                        <source>21</source>
                        <target>21</target>
                        <annotationProcessorPaths>
                            <path>
                                <groupId>org.mapstruct</groupId>
                                <artifactId>mapstruct-processor</artifactId>
                                <version>${mapstruct.version}</version>
                            </path>
                        </annotationProcessorPaths>
                    </configuration>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
</project>
```

### Modulo Child (core)

```xml
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>my-app-parent</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>core</artifactId>

    <!-- Core NO tiene dependencias de Spring ni infraestructura -->
    <dependencies>
        <dependency>
            <groupId>jakarta.validation</groupId>
            <artifactId>jakarta.validation-api</artifactId>
        </dependency>
    </dependencies>
</project>
```

## Profiles

```xml
<profiles>
    <!-- Profile de desarrollo (activo por defecto) -->
    <profile>
        <id>dev</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <spring.profiles.active>dev</spring.profiles.active>
            <skip.integration.tests>true</skip.integration.tests>
        </properties>
    </profile>

    <!-- Profile de produccion -->
    <profile>
        <id>prod</id>
        <properties>
            <spring.profiles.active>prod</spring.profiles.active>
        </properties>
        <build>
            <plugins>
                <plugin>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-maven-plugin</artifactId>
                    <configuration>
                        <layers>
                            <enabled>true</enabled>
                        </layers>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    </profile>

    <!-- Profile para integration tests -->
    <profile>
        <id>integration</id>
        <build>
            <plugins>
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
                </plugin>
            </plugins>
        </build>
    </profile>

    <!-- Activacion condicional -->
    <profile>
        <id>ci</id>
        <activation>
            <property>
                <name>env.CI</name>
                <value>true</value>
            </property>
        </activation>
    </profile>
</profiles>
```

```bash
# Usar profiles
mvn clean install -Pprod
mvn verify -Pintegration
mvn package -Pprod,integration
```

## Maven Shade Plugin

Crea un uber-JAR con todas las dependencias incluidas:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.5.3</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>com.example.Main</mainClass>
                    </transformer>
                    <!-- Merge META-INF/services -->
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                </transformers>
                <!-- Relocation: evitar conflictos de version -->
                <relocations>
                    <relocation>
                        <pattern>com.google.common</pattern>
                        <shadedPattern>com.example.shaded.guava</shadedPattern>
                    </relocation>
                </relocations>
                <filters>
                    <filter>
                        <artifact>*:*</artifact>
                        <excludes>
                            <exclude>META-INF/*.SF</exclude>
                            <exclude>META-INF/*.DSA</exclude>
                        </excludes>
                    </filter>
                </filters>
            </configuration>
        </execution>
    </executions>
</plugin>
```

**Cuando usar Shade:** Librerias que se distribuyen como un solo JAR. Para Spring Boot, usar spring-boot-maven-plugin en su lugar.

## Spring Boot Maven Plugin

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <!-- Layers para Docker optimizado -->
        <layers>
            <enabled>true</enabled>
        </layers>
        <!-- Excluir devtools en produccion -->
        <excludes>
            <exclude>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-devtools</artifactId>
            </exclude>
        </excludes>
    </configuration>
    <executions>
        <execution>
            <goals>
                <goal>repackage</goal>
                <goal>build-info</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

```bash
# Empaquetar
mvn spring-boot:repackage

# Ejecutar
mvn spring-boot:run

# Build Docker image con Buildpacks (sin Dockerfile!)
mvn spring-boot:build-image -Dspring-boot.build-image.imageName=myapp:latest

# Ver layers del JAR
java -Djarmode=layertools -jar app.jar list
# dependencies
# spring-boot-loader
# snapshot-dependencies
# application
```

## BOM (Bill of Materials)

```xml
<!-- Crear tu propio BOM -->
<project>
    <groupId>com.example</groupId>
    <artifactId>my-bom</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>common-utils</artifactId>
                <version>2.1.0</version>
            </dependency>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>security-lib</artifactId>
                <version>1.5.0</version>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>

<!-- Consumir un BOM -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>my-bom</artifactId>
            <version>1.0.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<!-- Ahora puedes usar sin version -->
<dependencies>
    <dependency>
        <groupId>com.example</groupId>
        <artifactId>common-utils</artifactId>
        <!-- version viene del BOM -->
    </dependency>
</dependencies>
```

## Maven Wrapper

```bash
# Generar wrapper (incluir en el repo)
mvn wrapper:wrapper -Dmaven=3.9.7

# Estructura generada
.mvn/
  wrapper/
    maven-wrapper.jar
    maven-wrapper.properties
mvnw      # Unix
mvnw.cmd  # Windows

# Usar siempre mvnw en vez de mvn
./mvnw clean install
```

## Enforcer Plugin

```xml
<!-- Garantizar reglas del proyecto -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-enforcer-plugin</artifactId>
    <executions>
        <execution>
            <id>enforce-rules</id>
            <goals>
                <goal>enforce</goal>
            </goals>
            <configuration>
                <rules>
                    <!-- Java 21 minimo -->
                    <requireJavaVersion>
                        <version>[21,)</version>
                    </requireJavaVersion>
                    <!-- Maven 3.9+ minimo -->
                    <requireMavenVersion>
                        <version>[3.9,)</version>
                    </requireMavenVersion>
                    <!-- No dependencias duplicadas -->
                    <banDuplicatePomDependencyVersions/>
                    <!-- No SNAPSHOTS en release -->
                    <requireReleaseDeps>
                        <onlyWhenRelease>true</onlyWhenRelease>
                    </requireReleaseDeps>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

## Comandos Maven Utiles

```bash
# Build
./mvnw clean install                    # Build completo
./mvnw package -DskipTests             # Sin tests
./mvnw install -pl launcher -am        # Solo un modulo + dependencias

# Dependencias
./mvnw dependency:tree                  # Arbol de dependencias
./mvnw dependency:analyze              # Dependencias no usadas / no declaradas
./mvnw versions:display-dependency-updates  # Updates disponibles
./mvnw versions:display-plugin-updates     # Plugin updates

# Debug
./mvnw help:effective-pom              # POM efectivo (resuelto)
./mvnw help:effective-settings         # Settings efectivo
./mvnw -X clean install                # Output verbose

# Release
./mvnw versions:set -DnewVersion=1.0.0
./mvnw deploy -Pprod
```

## Buenas Practicas

1. **Siempre usar Maven Wrapper** - Garantiza version consistente
2. **dependencyManagement en parent** - Versiones centralizadas
3. **pluginManagement en parent** - Configuracion de plugins centralizada
4. **No heredar dependencias innecesarias** - Cada modulo declara solo lo que necesita
5. **BOM para librerias con multiples artefactos** - TestContainers, Spring Cloud
6. **Profiles para entornos** - No para logica de build fundamental
7. **Enforcer para reglas** - Prevenir problemas antes de que ocurran

## Errores Comunes

1. **Poner version en modulos hijos** - Usar `${project.version}` del parent
2. **Dependencias circulares** - Indica mal diseño de modulos
3. **Scope incorrecto** - test scope en dependencias que necesitas en runtime
4. **No usar -pl -am** - Rebuilds innecesarios en multi-module
5. **SNAPSHOT en produccion** - Usar enforcer para prevenir

## Checklist

- [ ] Maven Wrapper configurado y commiteado
- [ ] Versiones centralizadas en parent (properties + dependencyManagement)
- [ ] Enforcer plugin con reglas minimas
- [ ] Profiles para dev/prod/integration
- [ ] BOM para dependencias con multiples artefactos
- [ ] .mvn/jvm.config para flags de memoria del build
- [ ] CI usa ./mvnw (no mvn del sistema)

## Links Oficiales

- [Maven Multi-Module](https://maven.apache.org/guides/mini/guide-multiple-modules.html)
- [Maven Shade Plugin](https://maven.apache.org/plugins/maven-shade-plugin/)
- [Spring Boot Maven Plugin](https://docs.spring.io/spring-boot/docs/current/maven-plugin/reference/htmlsingle/)
- [Maven Enforcer](https://maven.apache.org/enforcer/maven-enforcer-plugin/)
