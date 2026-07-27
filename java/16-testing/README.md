# Módulo 16: Testing en Java con Spring Boot

## Descripción General

Este módulo cubre de forma exhaustiva el testing en aplicaciones Java con Spring Boot, desde los fundamentos teóricos hasta técnicas avanzadas como TestContainers y cobertura de código con JaCoCo.

## Contenido del Módulo

| # | Archivo | Tema Principal | Nivel |
|---|---------|---------------|-------|
| 01 | `01-fundamentos-testing.md` | Pirámide de testing, TDD, patrón AAA | Fundamental |
| 02 | `02-junit5.md` | JUnit 5, anotaciones, assertions, ciclo de vida | Fundamental |
| 03 | `03-mockito.md` | Mockito, mocks, stubs, verificaciones | Intermedio |
| 04 | `04-service-test.md` | Testing de servicios, mocking de repositorios | Intermedio |
| 05 | `05-controller-test.md` | @WebMvcTest, MockMvc, testing de controladores | Intermedio |
| 06 | `06-repository-test.md` | @DataJpaTest, TestEntityManager | Intermedio |
| 07 | `07-integration-test.md` | @SpringBootTest, TestRestTemplate | Avanzado |
| 08 | `08-testcontainers.md` | TestContainers, contenedores para testing | Avanzado |
| 09 | `09-cobertura-buenas-practicas.md` | JaCoCo, métricas, anti-patterns | Avanzado |

## Arquitectura del Testing en Spring Boot

```mermaid
graph TB
    subgraph "Pirámide de Testing"
        E2E["Tests E2E<br/>Pocos, lentos, costosos"]
        INT["Tests de Integración<br/>Moderados"]
        UNIT["Tests Unitarios<br/>Muchos, rápidos, baratos"]
    end

    subgraph "Herramientas"
        JUNIT["JUnit 5"]
        MOCKITO["Mockito"]
        MOCKMVC["MockMvc"]
        TESTREST["TestRestTemplate"]
        TC["TestContainers"]
        JACOCO["JaCoCo"]
    end

    UNIT --> JUNIT
    UNIT --> MOCKITO
    INT --> MOCKMVC
    INT --> TESTREST
    INT --> TC
    E2E --> TC
    E2E --> TESTREST

    style E2E fill:#e74c3c,color:#fff
    style INT fill:#f39c12,color:#fff
    style UNIT fill:#27ae60,color:#fff
```

## Dependencias Maven Necesarias

```xml
<!-- pom.xml - Dependencias de Testing -->
<dependencies>
    <!-- Spring Boot Starter Test (incluye JUnit 5, Mockito, AssertJ, etc.) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- TestContainers -->
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>testcontainers</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>junit-jupiter</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>postgresql</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- JaCoCo se configura como plugin -->
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <version>0.8.11</version>
            <executions>
                <execution>
                    <goals>
                        <goal>prepare-agent</goal>
                    </goals>
                </execution>
                <execution>
                    <id>report</id>
                    <phase>test</phase>
                    <goals>
                        <goal>report</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

## Prerrequisitos

- [x] Java 17+ instalado
- [x] Maven o Gradle configurado
- [x] IDE con soporte para JUnit (IntelliJ IDEA, VS Code, Eclipse)
- [x] Docker instalado (para TestContainers)
- [x] Conocimientos de Spring Boot (Módulos anteriores)

## Comandos Rápidos

```bash
# Ejecutar todos los tests
mvn test

# Ejecutar tests de una clase específica
mvn test -Dtest=UsuarioServiceTest

# Ejecutar un método de test específico
mvn test -Dtest=UsuarioServiceTest#debeCrearUsuario

# Ejecutar tests con cobertura JaCoCo
mvn test jacoco:report

# Ejecutar solo tests de integración
mvn verify -Pfailsafe

# Ver reporte de cobertura
open target/site/jacoco/index.html
```

## Flujo de Aprendizaje Recomendado

```mermaid
graph LR
    A["01 Fundamentos"] --> B["02 JUnit 5"]
    B --> C["03 Mockito"]
    C --> D["04 Service Test"]
    D --> E["05 Controller Test"]
    D --> F["06 Repository Test"]
    E --> G["07 Integration Test"]
    F --> G
    G --> H["08 TestContainers"]
    H --> I["09 Cobertura"]

    style A fill:#3498db,color:#fff
    style I fill:#e74c3c,color:#fff
```

## Recursos Externos

- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Mockito Documentation](https://javadoc.io/doc/org.mockito/mockito-core/latest/org.mockito/org/mockito/Mockito.html)
- [Spring Boot Testing](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.testing)
- [TestContainers](https://www.testcontainers.org/)
- [JaCoCo](https://www.jacoco.org/jacoco/)

---

> **Nota:** Cada archivo del módulo contiene ejercicios prácticos, preguntas frecuentes de entrevistas y errores comunes a evitar.
