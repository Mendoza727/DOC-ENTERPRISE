# 04 - Benchmarking con JMH

## Explicacion Teorica

**JMH (Java Microbenchmark Harness)** es el framework estandar para escribir benchmarks en Java, desarrollado por los mismos ingenieros que trabajan en el JIT compiler de OpenJDK. JMH maneja correctamente las complejidades de medir rendimiento en la JVM, como el warmup del JIT, la eliminacion de codigo muerto (dead code elimination) y el constant folding.

Los microbenchmarks miden el rendimiento de porciones pequenas de codigo de forma aislada y repetible. Sin JMH, los benchmarks manuales con `System.nanoTime()` producen resultados incorrectos porque no consideran las optimizaciones del JIT compiler.

## Arquitectura de JMH

```mermaid
graph TD
    A[Benchmark Class] --> B[JMH Runner]
    B --> C[Fork - Nuevo Proceso JVM]
    C --> D[Warmup Iterations]
    D --> E[Measurement Iterations]
    E --> F[Resultados Estadisticos]

    subgraph "Cada Fork"
        D
        E
    end

    F --> G[Throughput ops/s]
    F --> H[Average Time]
    F --> I[Sample Time]
    F --> J[Single Shot]

    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style E fill:#4CAF50,color:#fff
    style F fill:#9C27B0,color:#fff
```

## Cuando Usar / Cuando NO Usar JMH

### Cuando Usar

- Comparar dos implementaciones alternativas
- Validar el impacto de una optimizacion
- Medir el rendimiento de librerias o algoritmos
- Crear baselines de rendimiento para regresiones
- Investigar comportamiento del JIT compiler

### Cuando NO Usar

- Para medir rendimiento de aplicaciones completas (usar load testing)
- Para medir operaciones de I/O (latencia de red, disco)
- Sin entender que se esta midiendo (resultados enganosos)
- Como unica herramienta de performance (complementar con profiling)

## Configuracion del Proyecto

### Maven

```xml
<dependencies>
    <dependency>
        <groupId>org.openjdk.jmh</groupId>
        <artifactId>jmh-core</artifactId>
        <version>1.37</version>
    </dependency>
    <dependency>
        <groupId>org.openjdk.jmh</groupId>
        <artifactId>jmh-generator-annprocess</artifactId>
        <version>1.37</version>
        <scope>provided</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>3.5.1</version>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals><goal>shade</goal></goals>
                    <configuration>
                        <transformers>
                            <transformer implementation=
                                "org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                <mainClass>org.openjdk.jmh.Main</mainClass>
                            </transformer>
                        </transformers>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

### Gradle

```groovy
plugins {
    id 'me.champeau.jmh' version '0.7.2'
}

dependencies {
    jmh 'org.openjdk.jmh:jmh-core:1.37'
    jmhAnnotationProcessor 'org.openjdk.jmh:jmh-generator-annprocess:1.37'
}

jmh {
    iterations = 5
    warmupIterations = 3
    fork = 2
    benchmarkMode = ['thrpt', 'avgt']
}
```

## Anotaciones Principales de JMH

| Anotacion | Descripcion | Ejemplo |
|-----------|-------------|---------|
| `@Benchmark` | Marca un metodo como benchmark | Obligatoria en cada metodo a medir |
| `@BenchmarkMode` | Modo de medicion | `Mode.Throughput`, `Mode.AverageTime` |
| `@OutputTimeUnit` | Unidad de tiempo en resultados | `TimeUnit.MILLISECONDS` |
| `@Warmup` | Configuracion de warmup | `iterations = 5, time = 1` |
| `@Measurement` | Configuracion de medicion | `iterations = 10, time = 1` |
| `@Fork` | Numero de procesos JVM | `value = 2` |
| `@State` | Estado compartido entre iteraciones | `Scope.Thread`, `Scope.Benchmark` |
| `@Setup` | Inicializacion antes del benchmark | `Level.Trial`, `Level.Iteration` |
| `@TearDown` | Limpieza despues del benchmark | Similar a `@Setup` |
| `@Param` | Parametros variables | `{"10", "100", "1000"}` |

## Modos de Benchmark

| Modo | Descripcion | Unidad | Mejor Para |
|------|-------------|--------|-----------|
| `Throughput` | Operaciones por segundo | ops/s | Medir capacidad maxima |
| `AverageTime` | Tiempo promedio por operacion | ns/op | Comparar velocidad |
| `SampleTime` | Distribucion de tiempos | ns/op (percentiles) | Analizar variabilidad |
| `SingleShotTime` | Una sola ejecucion (cold start) | ns/op | Startup time |
| `All` | Todos los modos | Variado | Analisis completo |

## Ejemplo Simple - Benchmark Basico

```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 5, time = 1, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 10, time = 1, timeUnit = TimeUnit.SECONDS)
@Fork(2)
@State(Scope.Thread)
public class StringConcatBenchmark {

    @Param({"10", "100", "1000"})
    private int tamano;

    private List<String> items;

    @Setup
    public void setup() {
        items = new ArrayList<>();
        for (int i = 0; i < tamano; i++) {
            items.add("item" + i);
        }
    }

    @Benchmark
    public String concatenarConPlus() {
        String resultado = "";
        for (String item : items) {
            resultado += item;
        }
        return resultado;
    }

    @Benchmark
    public String concatenarConStringBuilder() {
        StringBuilder sb = new StringBuilder(tamano * 10);
        for (String item : items) {
            sb.append(item);
        }
        return sb.toString();
    }

    @Benchmark
    public String concatenarConStringJoin() {
        return String.join("", items);
    }

    @Benchmark
    public String concatenarConCollectorsJoining() {
        return items.stream()
            .collect(Collectors.joining());
    }

    public static void main(String[] args) throws RunnerException {
        Options opt = new OptionsBuilder()
            .include(StringConcatBenchmark.class.getSimpleName())
            .resultFormat(ResultFormatType.JSON)
            .result("benchmark-results.json")
            .build();
        new Runner(opt).run();
    }
}
```

### Interpretacion de Resultados

```
Benchmark                                    (tamano)  Mode  Cnt       Score      Error  Units
StringConcatBenchmark.concatenarConPlus            10  avgt   20     245.123 ±    5.234  ns/op
StringConcatBenchmark.concatenarConPlus           100  avgt   20   15234.567 ±  234.567  ns/op
StringConcatBenchmark.concatenarConPlus          1000  avgt   20  987654.321 ± 1234.567  ns/op
StringConcatBenchmark.concatenarConSB              10  avgt   20      89.456 ±    2.345  ns/op
StringConcatBenchmark.concatenarConSB             100  avgt   20     678.901 ±   12.345  ns/op
StringConcatBenchmark.concatenarConSB            1000  avgt   20    5678.901 ±   67.890  ns/op
```

**Como leer los resultados:**
- **Score**: Valor medido (menor es mejor en `avgt`)
- **Error**: Margen de error al 99.9% de confianza
- **Cnt**: Numero de muestras
- **Units**: Unidad de medida (ns/op = nanosegundos por operacion)

## Ejemplo Empresarial - Benchmark de Serializacion

```java
@BenchmarkMode({Mode.Throughput, Mode.AverageTime})
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 5, time = 2)
@Measurement(iterations = 10, time = 2)
@Fork(2)
@State(Scope.Benchmark)
public class SerializacionBenchmark {

    private ObjectMapper jackson;
    private Gson gson;
    private Producto producto;
    private String productoJson;

    @Setup(Level.Trial)
    public void setup() {
        jackson = new ObjectMapper();
        jackson.registerModule(new JavaTimeModule());

        gson = new GsonBuilder()
            .registerTypeAdapter(LocalDate.class, new LocalDateAdapter())
            .create();

        producto = new Producto(1L, "Laptop Gaming", new BigDecimal("1299.99"),
            "Laptop de alto rendimiento", LocalDate.now(),
            List.of("electronica", "gaming"));

        productoJson = """
            {"id":1,"nombre":"Laptop Gaming","precio":1299.99,
             "descripcion":"Laptop de alto rendimiento",
             "fechaCreacion":"2024-01-15","categorias":["electronica","gaming"]}
            """;
    }

    @Benchmark
    public String jacksonSerializar() throws Exception {
        return jackson.writeValueAsString(producto);
    }

    @Benchmark
    public String gsonSerializar() {
        return gson.toJson(producto);
    }

    @Benchmark
    public Producto jacksonDeserializar() throws Exception {
        return jackson.readValue(productoJson, Producto.class);
    }

    @Benchmark
    public Producto gsonDeserializar() {
        return gson.fromJson(productoJson, Producto.class);
    }

    @Benchmark
    public void jacksonRoundTrip(Blackhole bh) throws Exception {
        bh.consume(jackson.writeValueAsString(producto));
        bh.consume(jackson.readValue(productoJson, Producto.class));
    }
}
```

## Benchmark de Colecciones

```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 3, time = 1)
@Measurement(iterations = 5, time = 1)
@Fork(2)
@State(Scope.Thread)
public class ColeccionesBenchmark {

    @Param({"100", "10000", "1000000"})
    private int tamano;

    private List<Integer> arrayList;
    private Set<Integer> hashSet;
    private int elementoBuscar;

    @Setup
    public void setup() {
        arrayList = new ArrayList<>();
        hashSet = new HashSet<>();
        for (int i = 0; i < tamano; i++) {
            arrayList.add(i);
            hashSet.add(i);
        }
        elementoBuscar = tamano / 2;
    }

    @Benchmark
    public boolean buscarEnArrayList() {
        return arrayList.contains(elementoBuscar);
    }

    @Benchmark
    public boolean buscarEnHashSet() {
        return hashSet.contains(elementoBuscar);
    }

    @Benchmark
    public int sumarConForLoop() {
        int sum = 0;
        for (int i = 0; i < arrayList.size(); i++) {
            sum += arrayList.get(i);
        }
        return sum;
    }

    @Benchmark
    public int sumarConStream() {
        return arrayList.stream().mapToInt(Integer::intValue).sum();
    }

    @Benchmark
    public int sumarConParallelStream() {
        return arrayList.parallelStream().mapToInt(Integer::intValue).sum();
    }
}
```

## Pitfalls Comunes en Benchmarks

```mermaid
graph TD
    A[Pitfalls de JMH] --> B[Dead Code Elimination]
    A --> C[Constant Folding]
    A --> D[No Warmup]
    A --> E[Loop Optimization]
    A --> F[Benchmark en mismo proceso]

    B --> B1[Retornar resultado o usar Blackhole]
    C --> C1[Usar State con datos variables]
    D --> D1[Configurar Warmup adecuado]
    E --> E1[Dejar que JMH maneje los loops]
    F --> F1[Usar Fork >= 1]

    style A fill:#f44336,color:#fff
    style B1 fill:#4CAF50,color:#fff
    style C1 fill:#4CAF50,color:#fff
    style D1 fill:#4CAF50,color:#fff
    style E1 fill:#4CAF50,color:#fff
    style F1 fill:#4CAF50,color:#fff
```

### Ejemplos de Pitfalls

```java
@State(Scope.Thread)
public class PitfallsBenchmark {

    private double x = Math.PI;

    // PITFALL 1: Dead Code Elimination
    // MAL: El JIT elimina el calculo porque no se usa el resultado
    @Benchmark
    public void sinResultadoMal() {
        Math.sin(x);  // El JIT puede eliminar esto
    }

    // BIEN: Retornar el resultado
    @Benchmark
    public double sinResultadoBien() {
        return Math.sin(x);
    }

    // BIEN: Usar Blackhole
    @Benchmark
    public void sinBlackhole(Blackhole bh) {
        bh.consume(Math.sin(x));
    }

    // PITFALL 2: Constant Folding
    // MAL: El JIT precalcula el resultado
    @Benchmark
    public double constantFoldingMal() {
        return Math.sin(Math.PI);  // Constante, el JIT la precalcula
    }

    // BIEN: Usar variable de @State
    @Benchmark
    public double constantFoldingBien() {
        return Math.sin(x);  // Variable, no se puede precalcular
    }

    // PITFALL 3: Loop manual dentro del benchmark
    // MAL: El JIT puede optimizar el loop
    @Benchmark
    public int loopManualMal() {
        int sum = 0;
        for (int i = 0; i < 1000; i++) {
            sum += i;
        }
        return sum;
    }
}
```

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Resultados estadisticamente significativos | Curva de aprendizaje |
| Maneja warmup del JIT automaticamente | Microbenchmarks no reflejan escenarios reales |
| Evita dead code elimination | Configuracion incorrecta da resultados erroneos |
| Comparaciones reproducibles | No mide I/O ni latencia de red |
| Soporte de parametrizacion | Puede dar falsa sensacion de seguridad |
| Desarrollado por equipo de OpenJDK | Requiere tiempo para ejecutarse correctamente |

## Errores Comunes

1. **Medir con System.nanoTime()**: No maneja warmup ni optimizaciones del JIT
2. **No retornar el resultado del benchmark**: Dead code elimination invalida la medicion
3. **Usar constantes como entrada**: Constant folding precalcula el resultado
4. **No configurar Fork**: Sin fork, el estado del JIT de un benchmark afecta al siguiente
5. **Warmup insuficiente**: El JIT no tiene tiempo de optimizar el codigo
6. **Interpretar mal el margen de error**: Si error > diferencia, no hay diferencia real
7. **Poner loops manuales en benchmarks**: JMH controla las iteraciones

## Mejores Practicas

1. Siempre usar `@Fork` >= 1 para aislar procesos JVM
2. Retornar resultados o usar Blackhole para evitar dead code elimination
3. Usar `@State` para datos variables, evitando constant folding
4. Configurar warmup suficiente (al menos 5 iteraciones)
5. Ejecutar multiples forks (2-3) para resultados confiables
6. Verificar que el margen de error sea menor que la diferencia medida
7. Comparar siempre contra la implementacion actual (baseline)
8. Documentar el entorno: JDK version, OS, hardware, flags JVM
9. No optimizar basandose en un solo benchmark
10. Complementar con profiling en escenarios reales

## Checklist de Benchmarking

- [ ] JMH esta configurado correctamente en el proyecto
- [ ] Los benchmarks retornan resultados o usan Blackhole
- [ ] Los datos de entrada estan en @State (no constantes)
- [ ] Warmup configurado con suficientes iteraciones
- [ ] Fork >= 1 para aislar procesos JVM
- [ ] Los resultados tienen margen de error aceptable
- [ ] Se compara contra la implementacion actual (baseline)
- [ ] El entorno de ejecucion esta documentado
- [ ] Los resultados se interpretan correctamente
- [ ] Se complementa con profiling en escenarios reales

## Enlaces Oficiales

- [JMH - OpenJDK](https://openjdk.org/projects/code-tools/jmh/)
- [JMH Samples](https://github.com/openjdk/jmh/tree/master/jmh-samples)
- [JMH Visualizer](https://jmh.morethan.io/)
- [Baeldung - JMH Guide](https://www.baeldung.com/java-microbenchmark-harness)

## Errores Comunes en Entrevistas

1. **No conocer JMH**: Es la herramienta estandar de benchmarking en Java
2. **Medir con System.nanoTime()**: No maneja warmup ni dead code elimination
3. **No saber que es dead code elimination**: El JIT elimina codigo sin efectos secundarios
4. **Confundir microbenchmark con load test**: JMH mide porciones de codigo, no aplicaciones completas
5. **Ignorar el warmup del JIT**: Las primeras ejecuciones son interpretadas, no compiladas
6. **No entender el margen de error**: Si el error es mayor que la diferencia, no hay diferencia significativa
7. **Creer que un benchmark con for loop y nanoTime es suficiente**: El JIT optimiza loops de formas inesperadas

---

[← Anterior: Clean Code](../22-clean-code/README.md) | [Siguiente: DevOps →](../24-devops/README.md)
