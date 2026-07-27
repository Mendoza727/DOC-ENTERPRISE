# 09 - Apache Maven

[← Anterior: Concurrencia](../08-concurrencia/README.md) | [Siguiente: Gradle →](../10-gradle/README.md)

---

## Indice del Modulo

Este modulo cubre Apache Maven, la herramienta de construccion y gestion de dependencias mas utilizada en el ecosistema Java. Desde los fundamentos hasta configuraciones avanzadas para proyectos empresariales.

| # | Tema | Descripcion |
|---|------|-------------|
| 01 | [Introduccion a Maven](./01-introduccion-maven.md) | Que es Maven, historia, por que usarlo, Maven vs construcciones manuales |
| 02 | [POM XML](./02-pom-xml.md) | Estructura del POM, groupId/artifactId/version, propiedades, POM padre, BOM |
| 03 | [Dependencias](./03-dependencias.md) | Dependencias, scopes (compile/test/provided/runtime), gestion, exclusiones, transitivas |
| 04 | [Ciclo de Vida](./04-ciclo-vida.md) | Ciclos de vida (clean, default, site), fases, goals |
| 05 | [Plugins](./05-plugins.md) | Plugins comunes, creacion de plugins personalizados, configuracion |

---

## Mapa Conceptual del Modulo

```mermaid
graph TD
    A[Apache Maven] --> B[POM XML]
    A --> C[Dependencias]
    A --> D[Ciclo de Vida]
    A --> E[Plugins]

    B --> B1[Coordenadas GAV]
    B --> B2[Propiedades]
    B --> B3[POM Padre / BOM]

    C --> C1[Scopes]
    C --> C2[Transitivas]
    C --> C3[Exclusiones]
    C --> C4[Dependency Management]

    D --> D1[clean]
    D --> D2[default]
    D --> D3[site]

    E --> E1[compiler]
    E --> E2[surefire]
    E --> E3[failsafe]
    E --> E4[shade]
    E --> E5[spring-boot]
```

---

## Prerequisitos

Antes de abordar este modulo, se recomienda tener conocimiento de:

- Java basico (compilacion con `javac`, ejecucion con `java`)
- Linea de comandos / terminal
- Conceptos basicos de XML
- Estructura de proyectos Java (paquetes, clases)

---

## Comparacion Rapida: Maven vs Otras Herramientas

| Caracteristica | Maven | Gradle | Ant |
|----------------|-------|--------|-----|
| Configuracion | XML (pom.xml) | Groovy/Kotlin DSL | XML (build.xml) |
| Convencion sobre configuracion | Si | Si | No |
| Gestion de dependencias | Integrada | Integrada | Requiere Ivy |
| Ciclo de vida estandar | Si | Parcial | No |
| Curva de aprendizaje | Media | Media-Alta | Baja |
| Rendimiento (builds grandes) | Medio | Alto (cache, incremental) | Bajo |
| Ecosistema de plugins | Muy amplio | Amplio | Limitado |
| Soporte multi-modulo | Excelente | Excelente | Manual |

---

## Instalacion Rapida

### Requisitos

- **JDK 8+** instalado y `JAVA_HOME` configurado
- Conexion a internet para descargar dependencias

### Pasos

```bash
# Verificar Java
java -version

# Descargar Maven desde https://maven.apache.org/download.cgi
# Descomprimir en directorio deseado

# Configurar variables de entorno
export M2_HOME=/ruta/a/apache-maven-3.9.x
export PATH=$M2_HOME/bin:$PATH

# Verificar instalacion
mvn -version
```

### Con SDKMAN (recomendado en Linux/Mac)

```bash
sdk install maven
mvn -version
```

### Con Chocolatey (Windows)

```powershell
choco install maven
mvn -version
```

---

## Estructura Estandar de un Proyecto Maven

```
mi-proyecto/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/empresa/app/
│   │   │       └── App.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       ├── java/
│       │   └── com/empresa/app/
│       │       └── AppTest.java
│       └── resources/
├── target/
└── .mvn/
    └── wrapper/
        └── maven-wrapper.properties
```

---

## Comandos Esenciales

```bash
# Crear proyecto desde archetype
mvn archetype:generate -DgroupId=com.empresa -DartifactId=mi-app

# Compilar
mvn compile

# Ejecutar tests
mvn test

# Empaquetar (JAR/WAR)
mvn package

# Instalar en repositorio local
mvn install

# Limpiar y empaquetar
mvn clean package

# Saltar tests
mvn package -DskipTests

# Ver arbol de dependencias
mvn dependency:tree

# Ver POM efectivo
mvn help:effective-pom
```

---

## Checklist de Aprendizaje

- [ ] Entender que es Maven y por que usarlo
- [ ] Dominar la estructura del POM XML
- [ ] Conocer las coordenadas GAV (groupId, artifactId, version)
- [ ] Manejar dependencias y sus scopes
- [ ] Comprender el ciclo de vida y sus fases
- [ ] Configurar plugins comunes
- [ ] Crear proyectos multi-modulo
- [ ] Usar perfiles (profiles) para diferentes entornos
- [ ] Publicar artefactos en repositorios remotos

---

## Recursos Oficiales

- [Sitio oficial de Maven](https://maven.apache.org/)
- [Guia de inicio rapido](https://maven.apache.org/guides/getting-started/)
- [Repositorio Central de Maven](https://search.maven.org/)
- [Referencia del POM](https://maven.apache.org/pom.html)
- [Ciclo de vida de Maven](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
- [Lista de plugins oficiales](https://maven.apache.org/plugins/)

---

## Preguntas Frecuentes en Entrevistas

1. Que es Maven y para que sirve?
2. Cual es la diferencia entre `mvn install` y `mvn deploy`?
3. Que es el POM y cuales son las coordenadas GAV?
4. Cuales son los scopes de dependencia y cuando se usa cada uno?
5. Cuantos ciclos de vida tiene Maven y cuales son sus fases?
6. Que diferencia hay entre un plugin y una dependencia?
7. Como se manejan conflictos de dependencias transitivas?
8. Que es un BOM y para que se usa?
9. Cual es la diferencia entre `dependencies` y `dependencyManagement`?
10. Como se crea un proyecto multi-modulo en Maven?

---

## Versiones Recomendadas

| Herramienta | Version |
|-------------|---------|
| Maven | 3.9.x |
| Java | 17 / 21 |
| Spring Boot | 3.x (usa Maven wrapper) |

---

[← Anterior: Concurrencia](../08-concurrencia/README.md) | [Siguiente: Gradle →](../10-gradle/README.md)
