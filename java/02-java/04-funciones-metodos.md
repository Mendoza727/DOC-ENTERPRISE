# Funciones y Métodos en Java

## Explicación Teórica

En Java, las funciones se llaman **métodos** y siempre pertenecen a una clase. No existen funciones independientes. Un método define un bloque de código reutilizable.

```java
// Anatomía de un método
modificador tipoRetorno nombreMetodo(tipoParametro parametro) {
    // cuerpo
    return valor; // si no es void
}
```

---

## Tipos de Métodos

### Métodos de Instancia

```java
public class Calculadora {
    private int memoria = 0;

    // Método de instancia - necesita un objeto para ser invocado
    public int sumar(int a, int b) {
        return a + b;
    }

    public void guardarEnMemoria(int valor) {
        this.memoria = valor; // this referencia la instancia actual
    }
}

// Uso
var calc = new Calculadora();
int resultado = calc.sumar(5, 3);
```

### Métodos Estáticos

```java
public class MathUtils {
    // Método estático - se invoca sin crear objeto
    public static double calcularIVA(double precio, double tasa) {
        return precio * tasa;
    }

    public static int max(int a, int b) {
        return a > b ? a : b;
    }
}

// Uso
double iva = MathUtils.calcularIVA(100.0, 0.21);
```

### Sobrecarga de Métodos (Overloading)

```java
public class Formateador {
    // Misma funcionalidad, diferentes parámetros
    public String formatear(int numero) {
        return String.valueOf(numero);
    }

    public String formatear(double numero) {
        return "%.2f".formatted(numero);
    }

    public String formatear(double numero, int decimales) {
        return ("%." + decimales + "f").formatted(numero);
    }

    public String formatear(String texto) {
        return texto.strip().toUpperCase();
    }
}
```

### Varargs (Argumentos Variables)

```java
public class Utilidades {
    // varargs debe ser el último parámetro
    public static int sumar(int... numeros) {
        int total = 0;
        for (int n : numeros) {
            total += n;
        }
        return total;
    }

    // Con otros parámetros
    public static String concatenar(String separador, String... valores) {
        return String.join(separador, valores);
    }
}

// Uso
int total = Utilidades.sumar(1, 2, 3, 4, 5); // 15
int total2 = Utilidades.sumar(); // 0
String csv = Utilidades.concatenar(",", "a", "b", "c"); // "a,b,c"
```

---

## Paso por Valor vs Referencia

Java **siempre pasa por valor**. Para objetos, pasa una **copia de la referencia**.

```java
public class Demo {
    // Primitivos: se pasa una COPIA del valor
    public static void duplicar(int numero) {
        numero = numero * 2; // modifica la copia local
    }

    // Objetos: se pasa una COPIA de la referencia
    public static void agregar(List<String> lista) {
        lista.add("nuevo"); // modifica el MISMO objeto
    }

    public static void reemplazar(List<String> lista) {
        lista = new ArrayList<>(); // crea nueva referencia LOCAL
        lista.add("otro"); // no afecta la lista original
    }

    public static void main(String[] args) {
        int x = 5;
        duplicar(x);
        System.out.println(x); // 5 (no cambió)

        var lista = new ArrayList<>(List.of("a", "b"));
        agregar(lista);
        System.out.println(lista); // [a, b, nuevo] (sí cambió)

        reemplazar(lista);
        System.out.println(lista); // [a, b, nuevo] (no cambió)
    }
}
```

```mermaid
graph LR
    subgraph "Paso de Primitivos"
        A[x = 5] -->|copia valor 5| B[numero = 5]
        B -->|modifica copia| C[numero = 10]
        A -->|x sigue siendo| D[x = 5]
    end
```

---

## Ejemplo Empresarial

```java
@Service
@RequiredArgsConstructor
public class PedidoService {

    private final PedidoRepository pedidoRepository;
    private final ProductoService productoService;
    private final NotificacionService notificacionService;

    // Método público del servicio - lógica de negocio
    @Transactional
    public PedidoDTO crearPedido(CrearPedidoRequest request) {
        validarStock(request.items());
        var pedido = construirPedido(request);
        var guardado = pedidoRepository.save(pedido);
        notificarCreacion(guardado);
        return mapearADTO(guardado);
    }

    // Métodos privados - separación de responsabilidades
    private void validarStock(List<ItemRequest> items) {
        items.forEach(item -> {
            if (!productoService.hayStock(item.productoId(), item.cantidad())) {
                throw new SinStockException(item.productoId());
            }
        });
    }

    private Pedido construirPedido(CrearPedidoRequest request) {
        var items = request.items().stream()
            .map(this::crearLineaPedido)
            .toList();
        return new Pedido(request.clienteId(), items, LocalDateTime.now());
    }

    private LineaPedido crearLineaPedido(ItemRequest item) {
        var producto = productoService.buscarPorId(item.productoId());
        return new LineaPedido(producto, item.cantidad(), producto.getPrecio());
    }

    private void notificarCreacion(Pedido pedido) {
        notificacionService.enviarAsync("Pedido #%d creado".formatted(pedido.getId()));
    }

    private PedidoDTO mapearADTO(Pedido pedido) {
        // mapping logic
        return new PedidoDTO(pedido.getId(), pedido.getTotal(), pedido.getEstado());
    }
}
```

---

## Errores Comunes

1. **Pensar que Java pasa objetos por referencia** → Pasa una copia de la referencia
2. **Métodos muy largos** → Extraer a métodos privados más pequeños
3. **Sobrecarga ambigua** → El compilador no puede resolver qué método llamar
4. **Varargs no al final** → `void metodo(int... nums, String s)` no compila
5. **Confundir sobrecarga con sobreescritura** → Overload ≠ Override

---

## Buenas Prácticas

- ✅ Métodos cortos (máximo 15-20 líneas)
- ✅ Un método = una responsabilidad
- ✅ Nombres descriptivos: `calcularDescuento()` no `calc()`
- ✅ Preferir pocos parámetros (máximo 3-4, sino usar un objeto/record)
- ✅ Usar `final` en parámetros si no se modifican
- ❌ No retornar `null` si puedes usar `Optional`
- ❌ No usar parámetros de salida (modificar objetos pasados como parámetro)

---

## Checklist Final

- [ ] Entiendo la diferencia entre métodos de instancia y estáticos
- [ ] Sé qué es sobrecarga de métodos
- [ ] Entiendo que Java SIEMPRE pasa por valor
- [ ] Conozco varargs y sus restricciones
- [ ] Escribo métodos cortos y con nombre descriptivo

---

## Errores Típicos en Entrevistas

1. **Decir que Java pasa objetos por referencia** → Es por valor (copia de la referencia)
2. **No saber la diferencia entre overload y override** → Overload: mismo nombre, diferentes parámetros. Override: misma firma en subclase
3. **No saber que varargs crea un array** → `int... nums` es equivalente a `int[] nums`

---

[← Anterior: Control de Flujo](./03-control-flujo.md) | [Siguiente: Arrays y Strings →](./05-arrays-strings.md)
