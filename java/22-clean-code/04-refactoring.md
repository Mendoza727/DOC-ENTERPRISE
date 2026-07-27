# 04 - Tecnicas de Refactoring

## Que es Refactoring?

Refactoring es el proceso de reestructurar codigo existente sin cambiar su comportamiento externo.
El objetivo es mejorar la legibilidad, mantenibilidad y diseno del codigo sin alterar lo que hace.

> "Refactoring es como reorganizar una habitacion: todo sigue ahi, pero ahora esta ordenado."

## Cuando Refactorizar

```mermaid
graph TD
    A{Hay Code Smell?} -->|Si| B{Hay Tests?}
    B -->|Si| C[Refactorizar]
    B -->|No| D[Escribir Tests Primero]
    D --> C
    A -->|No| E[No Refactorizar]

    C --> F[Verificar Tests]
    F --> G{Pasan?}
    G -->|Si| H[Commit]
    G -->|No| I[Revertir y Reintentar]

    style C fill:#4CAF50,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#2196F3,color:#fff
```

## Code Smells y sus Refactorings

| Code Smell | Descripcion | Refactoring |
|------------|-------------|-------------|
| **Long Method** | Metodo de mas de 20 lineas | Extract Method |
| **Large Class** | Clase con demasiadas responsabilidades | Extract Class |
| **Long Parameter List** | Metodo con mas de 3 parametros | Introduce Parameter Object |
| **Duplicated Code** | Codigo repetido | Extract Method / Template Method |
| **Feature Envy** | Un metodo usa mas datos de otra clase | Move Method |
| **Data Clumps** | Grupos de datos que viajan juntos | Extract Class / Record |
| **Primitive Obsession** | Usar primitivos para conceptos de dominio | Value Object |
| **Switch Statements** | Switch largos o repetidos | Replace with Polymorphism |
| **Speculative Generality** | Codigo "por si acaso" | Remove Dead Code |
| **Magic Numbers** | Numeros sin contexto | Replace with Named Constant |

---

## 1. Extract Method

```java
// ANTES: Metodo largo que hace demasiado
public void imprimirFactura(Factura factura) {
    System.out.println("=== FACTURA ===");
    System.out.println("Numero: " + factura.getNumero());
    System.out.println("Fecha: " + factura.getFecha());
    System.out.println("Cliente: " + factura.getCliente().getNombre());
    System.out.println("");

    BigDecimal subtotal = BigDecimal.ZERO;
    for (LineaFactura linea : factura.getLineas()) {
        BigDecimal lineaTotal = linea.getPrecio().multiply(BigDecimal.valueOf(linea.getCantidad()));
        subtotal = subtotal.add(lineaTotal);
        System.out.printf("  %s x%d = $%s%n",
            linea.getDescripcion(), linea.getCantidad(), lineaTotal);
    }

    BigDecimal iva = subtotal.multiply(new BigDecimal("0.16"));
    BigDecimal total = subtotal.add(iva);
    System.out.println("");
    System.out.printf("Subtotal: $%s%n", subtotal);
    System.out.printf("IVA (16%%): $%s%n", iva);
    System.out.printf("Total: $%s%n", total);
}

// DESPUES: Metodos pequenos y descriptivos
public void imprimirFactura(Factura factura) {
    imprimirEncabezado(factura);
    imprimirLineas(factura.getLineas());
    imprimirTotales(factura);
}

private void imprimirEncabezado(Factura factura) {
    System.out.println("=== FACTURA ===");
    System.out.println("Numero: " + factura.getNumero());
    System.out.println("Fecha: " + factura.getFecha());
    System.out.println("Cliente: " + factura.getCliente().getNombre());
    System.out.println();
}

private void imprimirLineas(List<LineaFactura> lineas) {
    lineas.forEach(linea -> {
        BigDecimal lineaTotal = linea.calcularSubtotal();
        System.out.printf("  %s x%d = $%s%n",
            linea.getDescripcion(), linea.getCantidad(), lineaTotal);
    });
    System.out.println();
}

private void imprimirTotales(Factura factura) {
    BigDecimal subtotal = factura.calcularSubtotal();
    BigDecimal iva = factura.calcularIVA();
    BigDecimal total = factura.calcularTotal();

    System.out.printf("Subtotal: $%s%n", subtotal);
    System.out.printf("IVA (16%%): $%s%n", iva);
    System.out.printf("Total: $%s%n", total);
}
```

---

## 2. Replace Primitive with Value Object

```java
// ANTES: Primitivos para representar conceptos de dominio
public class Empleado {
    private String nombre;
    private String email;          // Solo un String
    private String telefono;       // Solo un String
    private double salario;        // Solo un double
    private String moneda;         // Solo un String

    // Sin validaciones, sin comportamiento
    public void setEmail(String email) {
        this.email = email; // Acepta cualquier cosa
    }
}

// DESPUES: Value Objects con validacion y comportamiento
public class Empleado {
    private String nombre;
    private Email email;           // Value Object con validacion
    private Telefono telefono;     // Value Object con formato
    private Dinero salario;        // Value Object con moneda

    public void cambiarEmail(Email nuevoEmail) {
        // El Value Object YA valida el formato
        this.email = nuevoEmail;
    }
}

// Value Object: Email
public record Email(String valor) {
    private static final Pattern PATTERN =
        Pattern.compile("^[\\w.-]+@[\\w.-]+\\.[a-zA-Z]{2,}$");

    public Email {
        if (valor == null || !PATTERN.matcher(valor).matches()) {
            throw new EmailInvalidoException(valor);
        }
        valor = valor.toLowerCase().trim();
    }

    public String dominio() {
        return valor.substring(valor.indexOf('@') + 1);
    }
}

// Value Object: Dinero
public record Dinero(BigDecimal cantidad, Moneda moneda) {
    public Dinero {
        Objects.requireNonNull(cantidad);
        Objects.requireNonNull(moneda);
        if (cantidad.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("La cantidad no puede ser negativa");
        }
        cantidad = cantidad.setScale(2, RoundingMode.HALF_UP);
    }

    public Dinero sumar(Dinero otro) {
        if (!this.moneda.equals(otro.moneda)) {
            throw new MonedaIncompatibleException(this.moneda, otro.moneda);
        }
        return new Dinero(this.cantidad.add(otro.cantidad), this.moneda);
    }

    public static Dinero cero(Moneda moneda) {
        return new Dinero(BigDecimal.ZERO, moneda);
    }
}

// Value Object: Telefono
public record Telefono(String numero, CodigoPais pais) {
    public Telefono {
        Objects.requireNonNull(numero);
        numero = numero.replaceAll("[^0-9]", ""); // Solo digitos
        if (numero.length() < 7 || numero.length() > 15) {
            throw new TelefonoInvalidoException(numero);
        }
    }

    public String formatoInternacional() {
        return "+" + pais.codigo() + " " + numero;
    }
}
```

---

## 3. Replace Conditional with Polymorphism

```java
// ANTES: Switch que crece con cada nuevo tipo
public class CalculadoraImpuestos {

    public BigDecimal calcularImpuesto(Contribuyente contribuyente) {
        return switch (contribuyente.getTipo()) {
            case "PERSONA_NATURAL" -> {
                BigDecimal base = contribuyente.getIngresos().subtract(contribuyente.getDeducciones());
                if (base.compareTo(new BigDecimal("50000000")) > 0) {
                    yield base.multiply(new BigDecimal("0.35"));
                } else if (base.compareTo(new BigDecimal("20000000")) > 0) {
                    yield base.multiply(new BigDecimal("0.28"));
                } else {
                    yield base.multiply(new BigDecimal("0.19"));
                }
            }
            case "PERSONA_JURIDICA" -> contribuyente.getIngresos()
                .multiply(new BigDecimal("0.33"));
            case "REGIMEN_SIMPLE" -> contribuyente.getIngresos()
                .multiply(new BigDecimal("0.10"));
            // Cada nuevo tipo = modificar este switch
            default -> throw new TipoNoSoportadoException(contribuyente.getTipo());
        };
    }
}

// DESPUES: Polimorfismo - cada tipo sabe calcular su impuesto
public sealed interface RegimenFiscal permits
        PersonaNatural, PersonaJuridica, RegimenSimple {

    BigDecimal calcularImpuesto(BigDecimal ingresos, BigDecimal deducciones);
}

public record PersonaNatural() implements RegimenFiscal {
    @Override
    public BigDecimal calcularImpuesto(BigDecimal ingresos, BigDecimal deducciones) {
        BigDecimal base = ingresos.subtract(deducciones);
        BigDecimal tasa = determinarTasa(base);
        return base.multiply(tasa);
    }

    private BigDecimal determinarTasa(BigDecimal base) {
        if (base.compareTo(new BigDecimal("50000000")) > 0) return new BigDecimal("0.35");
        if (base.compareTo(new BigDecimal("20000000")) > 0) return new BigDecimal("0.28");
        return new BigDecimal("0.19");
    }
}

public record PersonaJuridica() implements RegimenFiscal {
    private static final BigDecimal TASA = new BigDecimal("0.33");

    @Override
    public BigDecimal calcularImpuesto(BigDecimal ingresos, BigDecimal deducciones) {
        return ingresos.multiply(TASA);
    }
}

// Agregar un nuevo tipo = crear NUEVA clase, sin modificar las existentes
public record RegimenSimple() implements RegimenFiscal {
    private static final BigDecimal TASA = new BigDecimal("0.10");

    @Override
    public BigDecimal calcularImpuesto(BigDecimal ingresos, BigDecimal deducciones) {
        return ingresos.multiply(TASA);
    }
}

// La calculadora ahora es simple y estable
public class CalculadoraImpuestos {
    public BigDecimal calcular(Contribuyente contribuyente) {
        return contribuyente.getRegimen()
            .calcularImpuesto(contribuyente.getIngresos(), contribuyente.getDeducciones());
    }
}
```

---

## 4. Introduce Parameter Object

```java
// ANTES: Demasiados parametros
public List<Producto> buscarProductos(
    String nombre, String categoria, BigDecimal precioMin, BigDecimal precioMax,
    String marca, Boolean disponible, String ordenarPor, String direccion,
    int pagina, int tamano) {
    // ... logica con 10 parametros
}

// DESPUES: Objeto de parametros con record
public record BusquedaProducto(
    String nombre,
    String categoria,
    BigDecimal precioMin,
    BigDecimal precioMax,
    String marca,
    Boolean disponible,
    String ordenarPor,
    String direccion,
    int pagina,
    int tamano
) {
    // Valores por defecto con constructor
    public BusquedaProducto {
        if (pagina < 0) pagina = 0;
        if (tamano <= 0 || tamano > 100) tamano = 20;
        if (ordenarPor == null) ordenarPor = "nombre";
        if (direccion == null) direccion = "ASC";
    }

    // Builder para construccion fluida
    public static Builder builder() { return new Builder(); }

    public static class Builder {
        private String nombre;
        private String categoria;
        private BigDecimal precioMin;
        private BigDecimal precioMax;
        private String marca;
        private Boolean disponible;
        private String ordenarPor;
        private String direccion;
        private int pagina = 0;
        private int tamano = 20;

        public Builder nombre(String nombre) { this.nombre = nombre; return this; }
        public Builder categoria(String cat) { this.categoria = cat; return this; }
        public Builder precioEntre(BigDecimal min, BigDecimal max) {
            this.precioMin = min; this.precioMax = max; return this;
        }
        public Builder pagina(int pagina) { this.pagina = pagina; return this; }
        public Builder tamano(int tamano) { this.tamano = tamano; return this; }

        public BusquedaProducto build() {
            return new BusquedaProducto(nombre, categoria, precioMin, precioMax,
                marca, disponible, ordenarPor, direccion, pagina, tamano);
        }
    }
}

// Uso limpio
List<Producto> resultados = productoService.buscar(
    BusquedaProducto.builder()
        .categoria("electronica")
        .precioEntre(new BigDecimal("100"), new BigDecimal("5000"))
        .pagina(0)
        .tamano(10)
        .build()
);
```

---

## 5. Replace Null with Optional

```java
// ANTES: Null por todas partes
public class UsuarioService {
    public Usuario buscarPorEmail(String email) {
        return repository.findByEmail(email); // Puede retornar null
    }
}

// Codigo cliente propenso a NullPointerException
Usuario usuario = service.buscarPorEmail("test@mail.com");
String nombre = usuario.getNombre(); // BOOM si es null

// DESPUES: Optional explicito
public class UsuarioService {
    public Optional<Usuario> buscarPorEmail(String email) {
        return repository.findByEmail(email);
    }
}

// Codigo cliente seguro y expresivo
String nombre = service.buscarPorEmail("test@mail.com")
    .map(Usuario::getNombre)
    .orElse("Desconocido");

// O lanzar excepcion controlada
Usuario usuario = service.buscarPorEmail("test@mail.com")
    .orElseThrow(() -> new UsuarioNoEncontradoException("test@mail.com"));
```

## Catalogo de Refactorings

```mermaid
graph TD
    subgraph "Composicion de Metodos"
        R1[Extract Method]
        R2[Inline Method]
        R3[Replace Temp with Query]
    end

    subgraph "Mover Funcionalidad"
        R4[Move Method]
        R5[Extract Class]
        R6[Inline Class]
    end

    subgraph "Organizar Datos"
        R7[Replace Primitive with Object]
        R8[Introduce Parameter Object]
        R9[Replace Null with Optional]
    end

    subgraph "Simplificar Condicionales"
        R10[Replace Conditional with Polymorphism]
        R11[Introduce Guard Clauses]
        R12[Decompose Conditional]
    end
```

## Proceso Seguro de Refactoring

1. **Verificar que hay tests** - Si no hay, escribirlos primero
2. **Hacer un cambio pequeno** - Un solo refactoring a la vez
3. **Ejecutar los tests** - Deben seguir pasando
4. **Commit** - Guardar el progreso
5. **Repetir** - Siguiente refactoring

## Errores Comunes

1. **Refactorizar sin tests** - Es como hacer cirugia a ciegas
2. **Cambios demasiado grandes** - Hacer refactorings atomicos
3. **Refactorizar y agregar features al mismo tiempo** - Son actividades separadas
4. **No hacer commit despues de cada refactoring** - Perder la posibilidad de revertir

## Ejercicios

1. Identificar 5 code smells en un proyecto y proponer refactorings
2. Aplicar Extract Method a un metodo de 50+ lineas
3. Convertir primitivos a Value Objects en una entidad
4. Reemplazar un switch con polimorfismo

## Links

- [Refactoring Catalog - Martin Fowler](https://refactoring.com/catalog/)
- [Refactoring Guru](https://refactoring.guru/refactoring)
- [Working Effectively with Legacy Code](https://www.oreilly.com/library/view/working-effectively-with/0131177052/)
