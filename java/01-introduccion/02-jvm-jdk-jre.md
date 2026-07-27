# JVM, JDK y JRE

## Explicación Teórica

Uno de los conceptos más preguntados en entrevistas de Java es la diferencia entre **JVM**, **JDK** y **JRE**. Entender estos tres componentes es fundamental para comprender cómo funciona Java.

```mermaid
graph TD
    JDK[JDK - Java Development Kit] --> JRE[JRE - Java Runtime Environment]
    JDK --> TOOLS[Herramientas de Desarrollo]
    JRE --> JVM[JVM - Java Virtual Machine]
    JRE --> LIBS[Bibliotecas Estándar]
    TOOLS --> JAVAC[javac - Compilador]
    TOOLS --> JAR[jar - Empaquetador]
    TOOLS --> JAVADOC[javadoc - Documentación]
    TOOLS --> JSHELL[jshell - REPL]
    TOOLS --> JLINK[jlink - Custom Runtime]
    JVM --> CLASSLOADER[Class Loader]
    JVM --> BYTECODE[Bytecode Verifier]
    JVM --> JIT[JIT Compiler]
    JVM --> GC[Garbage Collector]
```

---

## JVM (Java Virtual Machine)

La JVM es una **máquina virtual** que ejecuta bytecode Java. Es el corazón de la plataforma Java y es lo que permite la portabilidad.

### Arquitectura de la JVM

```mermaid
graph TD
    subgraph "JVM Architecture"
        A[".class files (Bytecode)"] --> B[Class Loader Subsystem]
        B --> C[Runtime Data Areas]
        C --> D[Execution Engine]

        subgraph "Class Loader"
            B1[Bootstrap ClassLoader]
            B2[Extension ClassLoader]
            B3[Application ClassLoader]
        end

        subgraph "Runtime Data Areas"
            C1[Method Area / Metaspace]
            C2[Heap]
            C3[Stack - por thread]
            C4[PC Register - por thread]
            C5[Native Method Stack]
        end

        subgraph "Execution Engine"
            D1[Interpreter]
            D2[JIT Compiler]
            D3[Garbage Collector]
        end
    end
```

### Áreas de Memoria de la JVM

| Área | Descripción | Compartida entre threads |
|------|-------------|--------------------------|
| **Heap** | Almacena objetos e instancias. Dividido en Young Gen y Old Gen | ✅ Sí |
| **Stack** | Variables locales, referencias, frames de métodos | ❌ No (una por thread) |
| **Metaspace** | Metadata de clases, métodos, constant pool (reemplazó a PermGen en Java 8) | ✅ Sí |
| **PC Register** | Dirección de la instrucción actual del thread | ❌ No (uno por thread) |
| **Native Method Stack** | Para métodos nativos (JNI) | ❌ No (una por thread) |

### Proceso de Ejecución

```mermaid
sequenceDiagram
    participant Dev as Desarrollador
    participant Javac as javac (Compilador)
    participant CL as Class Loader
    participant BV as Bytecode Verifier
    participant INT as Interpreter
    participant JIT as JIT Compiler
    participant OS as Sistema Operativo

    Dev->>Javac: Código fuente (.java)
    Javac->>CL: Bytecode (.class)
    CL->>BV: Carga clases
    BV->>INT: Verifica bytecode
    INT->>OS: Interpreta instrucciones
    Note over INT,JIT: Métodos "calientes" (hot spots)
    INT->>JIT: Detecta código frecuente
    JIT->>OS: Compila a código nativo
```

### JIT Compiler (Just-In-Time)

El JIT compiler es lo que hace que Java sea **rápido en ejecución prolongada**:

1. **Interpreta** el bytecode inicialmente
2. **Identifica** "hot spots" (código ejecutado frecuentemente)
3. **Compila** esos hot spots a código nativo
4. **Optimiza** con técnicas como inlining, escape analysis, loop unrolling
5. **Reemplaza** el bytecode interpretado por código nativo optimizado

```java
// Este loop se ejecutará miles de veces
// El JIT lo detectará como "hot" y lo compilará a código nativo
for (int i = 0; i < 1_000_000; i++) {
    resultado += calcularAlgo(i); // El JIT puede hacer inlining aquí
}
```

### Garbage Collectors Disponibles (Java 21)

| GC | Uso Recomendado | Flag |
|----|----------------|------|
| **G1** (default) | Propósito general, balance entre throughput y latencia | `-XX:+UseG1GC` |
| **ZGC** | Latencia ultra-baja (< 1ms pauses), heaps grandes | `-XX:+UseZGC` |
| **Shenandoah** | Latencia baja, similar a ZGC | `-XX:+UseShenandoahGC` |
| **Parallel** | Máximo throughput, pausas aceptables | `-XX:+UseParallelGC` |
| **Serial** | Aplicaciones pequeñas, single-core | `-XX:+UseSerialGC` |

---

## JRE (Java Runtime Environment)

El JRE es el **entorno de ejecución** de Java. Incluye:

- **JVM**: La máquina virtual
- **Bibliotecas estándar**: java.lang, java.util, java.io, etc.
- **Archivos de configuración**: Propiedades, seguridad, etc.

> **Nota**: Desde Java 11, Oracle ya no distribuye el JRE por separado. El JDK incluye todo.

### ¿Quién necesita el JRE?
- **Usuarios finales** que ejecutan aplicaciones Java
- **Servidores** que despliegan aplicaciones Java
- **Contenedores Docker** que ejecutan JARs

---

## JDK (Java Development Kit)

El JDK es el **kit de desarrollo** completo. Incluye el JRE + herramientas de desarrollo:

| Herramienta | Descripción |
|------------|-------------|
| `javac` | Compilador de Java |
| `java` | Ejecutor de aplicaciones |
| `jar` | Empaquetador de archivos JAR |
| `javadoc` | Generador de documentación |
| `jshell` | REPL interactivo (desde Java 9) |
| `jlink` | Crea runtime customizado (desde Java 9) |
| `jpackage` | Crea instaladores nativos (desde Java 14) |
| `jfr` | Java Flight Recorder |
| `jcmd` | Diagnóstico de JVM |
| `jmap` | Heap dumps |
| `jstack` | Thread dumps |
| `jconsole` | Monitoreo gráfico |

### Distribuciones de JDK

| Distribución | Mantenedor | Gratuita | Notas |
|-------------|-----------|----------|-------|
| **Eclipse Temurin** | Adoptium | ✅ | Recomendada para producción |
| **Amazon Corretto** | Amazon | ✅ | Optimizada para AWS |
| **Azul Zulu** | Azul Systems | ✅ | Soporte comercial disponible |
| **Oracle JDK** | Oracle | ⚠️ Licencia | Requiere licencia comercial |
| **GraalVM** | Oracle | ✅ CE / ⚠️ EE | Native Image, polyglot |
| **Microsoft Build** | Microsoft | ✅ | Optimizada para Azure |
| **SAP Machine** | SAP | ✅ | Optimizada para SAP |

---

## Comparación Directa

| Aspecto | JVM | JRE | JDK |
|---------|-----|-----|-----|
| **Propósito** | Ejecutar bytecode | Entorno de ejecución | Desarrollo + ejecución |
| **Incluye** | Execution engine, GC | JVM + bibliotecas | JRE + herramientas dev |
| **¿Quién lo usa?** | Internamente por JRE | Usuarios finales | Desarrolladores |
| **¿Incluye javac?** | ❌ | ❌ | ✅ |
| **¿Ejecuta .class?** | ✅ | ✅ | ✅ |
| **Instalación** | No se instala solo | No disponible desde Java 11 | Se instala el JDK |

---

## Ejemplo Práctico: Proceso Completo

```bash
# 1. Verificar instalación del JDK
java -version
# openjdk version "21.0.2" 2024-01-16

javac -version
# javac 21.0.2

# 2. Crear archivo fuente
echo 'public class Demo { public static void main(String[] args) { System.out.println("Java 21!"); } }' > Demo.java

# 3. Compilar (javac es parte del JDK)
javac Demo.java
# Genera Demo.class (bytecode)

# 4. Ejecutar (java es parte del JRE/JDK)
java Demo
# Output: Java 21!

# 5. Ver bytecode (herramienta del JDK)
javap -c Demo.class

# 6. Desde Java 11: ejecutar directamente sin compilar
java Demo.java
# Output: Java 21!
```

### Ver el Bytecode

```bash
# javap -c muestra las instrucciones de bytecode
javap -c Demo.class
```

```
Compiled from "Demo.java"
public class Demo {
  public Demo();
    Code:
       0: aload_0
       1: invokespecial #1  // Method java/lang/Object."<init>":()V
       4: return

  public static void main(java.lang.String[]);
    Code:
       0: getstatic     #7  // Field java/lang/System.out:Ljava/io/PrintStream;
       3: ldc           #13 // String Java 21!
       5: invokevirtual #15 // Method java/io/PrintStream.println:(Ljava/lang/String;)V
       8: return
}
```

---

## Ejemplo Empresarial: Custom Runtime con jlink

```bash
# Crear un runtime mínimo para tu aplicación (reduce tamaño del contenedor Docker)
jlink \
  --module-path $JAVA_HOME/jmods \
  --add-modules java.base,java.logging,java.sql \
  --output custom-jre \
  --strip-debug \
  --compress zip-6 \
  --no-header-files \
  --no-man-pages

# El runtime resultante pesa ~30MB en vez de ~300MB
ls -lh custom-jre/
```

---

## Errores Comunes

1. **Instalar JRE en vez de JDK**: Como desarrollador, siempre necesitas el JDK
2. **No configurar JAVA_HOME**: Muchas herramientas (Maven, Gradle) lo requieren
3. **Tener múltiples versiones sin gestionar**: Usar sdkman o jenv para gestionar versiones
4. **Confundir compilación con ejecución**: `javac` compila, `java` ejecuta
5. **No entender que la JVM NO es Java**: La JVM ejecuta bytecode de cualquier lenguaje JVM (Kotlin, Scala, Groovy)

---

## Buenas Prácticas

- ✅ Usar **sdkman** para gestionar versiones de JDK: `sdk install java 21.0.2-tem`
- ✅ Siempre instalar el **JDK**, no solo el JRE
- ✅ Configurar `JAVA_HOME` correctamente
- ✅ En Docker, usar **jlink** para crear runtimes mínimos
- ✅ Conocer los flags de JVM básicos para tuning
- ✅ Usar Eclipse Temurin o Amazon Corretto para producción
- ❌ No usar Oracle JDK sin verificar la licencia
- ❌ No ignorar la versión de Java en el proyecto (especificar en pom.xml/build.gradle)

---

## Checklist Final

- [ ] Entiendo la diferencia entre JVM, JDK y JRE
- [ ] Conozco las áreas de memoria de la JVM (Heap, Stack, Metaspace)
- [ ] Entiendo qué es el JIT compiler y por qué Java es rápido
- [ ] Conozco los diferentes Garbage Collectors
- [ ] Sé qué distribución de JDK usar en producción
- [ ] Puedo crear y ejecutar un programa Java desde la terminal
- [ ] Conozco herramientas del JDK (javac, javap, jshell, jlink)

---

## Links Oficiales

- [JVM Specification](https://docs.oracle.com/javase/specs/jvms/se21/html/index.html)
- [Adoptium (Eclipse Temurin)](https://adoptium.net/)
- [Amazon Corretto](https://aws.amazon.com/corretto/)
- [SDKMan](https://sdkman.io/)
- [GraalVM](https://www.graalvm.org/)

---

## Ejercicios Propuestos

1. **Básico**: Instala Java 21 con sdkman y verifica con `java -version`
2. **Intermedio**: Compila un `.java`, examina el bytecode con `javap -c` e identifica las instrucciones
3. **Avanzado**: Crea un custom runtime con `jlink` para una aplicación simple y compara tamaños

---

## Preguntas Frecuentes

### ¿Necesito el JRE si tengo el JDK?
No. El JDK incluye todo lo que tiene el JRE. Además, desde Java 11 el JRE no se distribuye por separado.

### ¿Qué pasa si tengo varias versiones de Java?
Usa **sdkman** (Linux/Mac) o configura `JAVA_HOME` manualmente. En el proyecto, especifica la versión en el `pom.xml` o `build.gradle`.

### ¿Qué es GraalVM?
Es una JVM alternativa que incluye un compilador AOT (Ahead-of-Time) para generar binarios nativos. Útil para microservicios con arranque rápido.

---

## Errores Típicos en Entrevistas

1. **Decir que el JRE incluye el compilador** → No, el compilador está solo en el JDK
2. **No saber qué es el JIT** → Es clave para explicar por qué Java es rápido
3. **Confundir Stack con Heap** → Stack es por thread (locales), Heap es compartido (objetos)
4. **Decir que PermGen existe en Java moderno** → Fue reemplazado por Metaspace en Java 8
5. **No conocer ningún Garbage Collector por nombre** → Al menos saber G1 (default) y ZGC

---

[← Anterior: ¿Qué es Java?](./01-que-es-java.md) | [Siguiente: Instalación y Configuración →](./03-instalacion-configuracion.md)
