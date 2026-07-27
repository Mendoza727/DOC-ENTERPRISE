# 01 - Tipos Básicos en TypeScript

## Tabla de contenidos

1. [Introducción](#introducción)
2. [Inferencia de tipos](#inferencia-de-tipos)
3. [Tipos primitivos](#tipos-primitivos)
4. [Arrays](#arrays)
5. [Tuplas](#tuplas)
6. [Enums](#enums)
7. [any, unknown y never](#any-unknown-y-never)
8. [void y undefined](#void-y-undefined)
9. [Tipo null y checks estrictos](#tipo-null-y-checks-estrictos)
10. [Type assertions](#type-assertions)
11. [Tipos literales](#tipos-literales)
12. [Union types](#union-types)
13. [Tipado de funciones](#tipado-de-funciones)
14. [Ejercicios](#ejercicios)
15. [FAQ](#faq)
16. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

TypeScript extiende JavaScript añadiendo un **sistema de tipos estáticos**. Esto permite detectar errores en tiempo de compilación, antes de ejecutar el código. En este documento cubrimos todos los tipos fundamentales que necesitas dominar.

---

## Inferencia de tipos

TypeScript puede **inferir** (deducir) el tipo automáticamente en muchos casos. No siempre necesitas declarar el tipo explícitamente.

```typescript
// TypeScript INFIERE el tipo a partir del valor asignado
const nombre = "Ana";        // Tipo inferido: string (literal "Ana" con const)
let edad = 28;               // Tipo inferido: number
const activo = true;         // Tipo inferido: true (literal con const)
const numeros = [1, 2, 3];   // Tipo inferido: number[]

// ¿Cuándo declarar el tipo explícitamente?
// 1. Cuando no hay valor inicial
let resultado: string;

// 2. Cuando quieres un tipo más amplio que el inferido
let estado: string = "activo"; // Sin anotación sería "activo" (literal)

// 3. Cuando el tipo inferido no es correcto
const ids: number[] = []; // Sin anotación sería never[]

// 4. Para documentar claramente (parámetros de función, retornos)
const sumar = (a: number, b: number): number => a + b;
```

### Regla general

> Deja que TypeScript infiera cuando pueda. Anota explícitamente los parámetros de funciones, retornos complejos y variables sin valor inicial.

---

## Tipos primitivos

```typescript
// string: textos
const nombre: string = "React";
const saludo: string = `Hola, ${nombre}`; // Template literal

// number: enteros y decimales (no hay int/float separados)
const edad: number = 28;
const precio: number = 49.99;
const hex: number = 0xff;
const infinito: number = Infinity;
const noEsNumero: number = NaN; // NaN es de tipo number

// boolean: true o false
const activo: boolean = true;
const verificado: boolean = false;

// bigint: números enteros grandes (ES2020+)
const numGrande: bigint = 9007199254740991n;

// symbol: valores únicos e inmutables
const id: symbol = Symbol("id");
const otroId: symbol = Symbol("id");
// id === otroId → false (cada Symbol es único)
```

### Tabla de tipos primitivos

| Tipo | Ejemplo | Descripción |
|---|---|---|
| `string` | `"hola"`, `` `template` `` | Cadenas de texto |
| `number` | `42`, `3.14`, `NaN`, `Infinity` | Enteros y decimales |
| `boolean` | `true`, `false` | Verdadero o falso |
| `bigint` | `100n` | Enteros arbitrariamente grandes |
| `symbol` | `Symbol("id")` | Valores únicos |
| `null` | `null` | Ausencia intencional de valor |
| `undefined` | `undefined` | Variable no inicializada |

---

## Arrays

```typescript
// Dos sintaxis equivalentes para tipar arrays
const numeros: number[] = [1, 2, 3, 4, 5];
const nombres: Array<string> = ["Ana", "Luis", "María"];

// Array de objetos
interface Usuario {
  id: number;
  nombre: string;
}
const usuarios: Usuario[] = [
  { id: 1, nombre: "Ana" },
  { id: 2, nombre: "Luis" },
];

// Array de tipos mixtos (union type)
const mixto: (string | number)[] = ["React", 19, "TypeScript", 5];

// Array readonly (no se puede modificar)
const constantes: readonly number[] = [1, 2, 3];
// constantes.push(4); // Error: Property 'push' does not exist on readonly number[]

// const assertion para arrays literales
const ROLES = ["admin", "editor", "viewer"] as const;
// Tipo: readonly ["admin", "editor", "viewer"]
type Rol = (typeof ROLES)[number]; // "admin" | "editor" | "viewer"
```

---

## Tuplas

Las **tuplas** son arrays de longitud fija donde cada posición tiene un tipo específico.

```typescript
// Tupla básica: [tipo1, tipo2, ...]
const coordenada: [number, number] = [40.4168, -3.7038];
const entrada: [string, number] = ["React", 19];

// Tupla con etiquetas (mejora la legibilidad)
type Coordenada = [latitud: number, longitud: number];
const madrid: Coordenada = [40.4168, -3.7038];

// Tupla con elemento opcional
type Respuesta = [number, string, string?];
const ok: Respuesta = [200, "OK"];
const error: Respuesta = [404, "Not Found", "Recurso no encontrado"];

// Tupla con rest
type StringYNumeros = [string, ...number[]];
const datos: StringYNumeros = ["Total", 10, 20, 30];

// Uso real en React: useState retorna una tupla
// const [estado, setEstado] = useState<number>(0);
// Tipo de useState: [number, Dispatch<SetStateAction<number>>]

// Destructuring de tuplas
const [lat, lng] = coordenada;
console.log(lat); // 40.4168

// Tupla readonly
const punto: readonly [number, number] = [10, 20];
// punto[0] = 5; // Error
```

### Tupla vs Array

| Característica | Tupla | Array |
|---|---|---|
| **Longitud** | Fija | Variable |
| **Tipos por posición** | Diferentes por posición | Mismo tipo para todos |
| **Uso común** | Retornos de funciones, pares clave-valor | Listas de datos |
| **Ejemplo React** | `useState` retorna `[T, SetStateAction<T>]` | Lista de usuarios `Usuario[]` |

---

## Enums

Los **enums** definen un conjunto de constantes con nombre.

```typescript
// Enum numérico (por defecto empieza en 0)
enum Direccion {
  Arriba,     // 0
  Abajo,      // 1
  Izquierda,  // 2
  Derecha,    // 3
}

const mover = (dir: Direccion): void => {
  if (dir === Direccion.Arriba) {
    console.log("Moviendo arriba");
  }
};

mover(Direccion.Arriba); // OK
// mover(99); // También compila (problema de los enums numéricos)

// Enum de string (recomendado: más seguro y legible)
enum EstadoPedido {
  Pendiente = "PENDIENTE",
  Procesando = "PROCESANDO",
  Enviado = "ENVIADO",
  Entregado = "ENTREGADO",
  Cancelado = "CANCELADO",
}

const badge = (estado: EstadoPedido): string => {
  switch (estado) {
    case EstadoPedido.Pendiente: return "Esperando...";
    case EstadoPedido.Enviado: return "En camino";
    default: return estado;
  }
};

// const enum: se elimina en compilación (inline)
const enum Color {
  Rojo = "#FF0000",
  Verde = "#00FF00",
  Azul = "#0000FF",
}
const fondo = Color.Rojo; // Se reemplaza por "#FF0000" en el JS compilado
```

### Alternativa moderna: objetos const + as const

Muchos equipos prefieren evitar enums y usar objetos constantes con `as const`:

```typescript
// Alternativa a enum (preferida en muchos proyectos React)
const ESTADO_PEDIDO = {
  Pendiente: "PENDIENTE",
  Procesando: "PROCESANDO",
  Enviado: "ENVIADO",
  Entregado: "ENTREGADO",
  Cancelado: "CANCELADO",
} as const;

// Extraer el tipo union de los valores
type EstadoPedido = (typeof ESTADO_PEDIDO)[keyof typeof ESTADO_PEDIDO];
// "PENDIENTE" | "PROCESANDO" | "ENVIADO" | "ENTREGADO" | "CANCELADO"

// Ventajas sobre enum:
// 1. No genera código JavaScript extra
// 2. Funciona con tree-shaking
// 3. Más predecible en compilación
```

---

## any, unknown y never

### any: desactivar el tipado

```typescript
// any: CUALQUIER tipo, sin verificación
// Es como volver a JavaScript. Evitar siempre que sea posible.
let valor: any = 42;
valor = "texto";       // OK
valor = true;          // OK
valor.metodoFalso();   // OK en compilación, ERROR en runtime
valor.propiedad.otra;  // OK en compilación, ERROR en runtime

// ¿Cuándo se acepta usar any?
// 1. Migración gradual de JS a TS
// 2. Librerías sin tipos (@ts-ignore)
// 3. Prototipos rápidos (nunca en producción)
```

### unknown: seguro pero flexible

```typescript
// unknown: como any pero SEGURO. Debes verificar el tipo antes de usar.
let valor: unknown = 42;
valor = "texto";          // OK: se puede asignar cualquier valor
// valor.toUpperCase();   // Error: Object is of type 'unknown'

// Debes verificar (narrow) el tipo antes de usar
if (typeof valor === "string") {
  console.log(valor.toUpperCase()); // OK: TypeScript sabe que es string
}

// Uso típico: datos externos no confiables
const procesarRespuesta = (data: unknown): string => {
  if (typeof data === "string") return data;
  if (typeof data === "number") return String(data);
  if (data && typeof data === "object" && "message" in data) {
    return (data as { message: string }).message;
  }
  return "Dato desconocido";
};
```

### never: el tipo imposible

```typescript
// never: representa valores que NUNCA ocurren
// Uso 1: funciones que nunca retornan
const lanzarError = (mensaje: string): never => {
  throw new Error(mensaje);
  // Nunca llega aquí
};

// Uso 2: bucles infinitos
const bucleInfinito = (): never => {
  while (true) {
    // Nunca sale del bucle
  }
};

// Uso 3: exhaustive check (verificar que se cubren todos los casos)
type Forma = "circulo" | "cuadrado" | "triangulo";

const calcularArea = (forma: Forma): number => {
  switch (forma) {
    case "circulo": return Math.PI * 5 ** 2;
    case "cuadrado": return 10 * 10;
    case "triangulo": return (10 * 5) / 2;
    default:
      // Si llegas aquí, hay un caso sin cubrir
      const _exhaustive: never = forma;
      return _exhaustive;
  }
};
// Si añades "rectangulo" al union type Forma, TypeScript te avisará
// que no está cubierto en el switch
```

### Tabla comparativa

| Tipo | Asignar cualquier valor | Usar sin verificar | Propósito |
|---|---|---|---|
| `any` | Sí | Sí (peligroso) | Desactivar tipado (evitar) |
| `unknown` | Sí | No (requiere narrowing) | Datos de origen desconocido |
| `never` | No (nada se asigna) | No aplica | Valores imposibles, exhaustive check |

---

## void y undefined

```typescript
// void: función que no retorna un valor
const logear = (mensaje: string): void => {
  console.log(mensaje);
  // No hay return, o return sin valor
};

// undefined: variable sin valor asignado
let sinValor: undefined = undefined;

// Diferencia en funciones
const retornaVoid = (): void => {};           // No retorna nada
const retornaUndefined = (): undefined => {   // Retorna undefined explícitamente
  return undefined;
};

// En React: event handlers retornan void
const handleClick = (e: React.MouseEvent): void => {
  e.preventDefault();
  console.log("Click");
};
```

---

## Tipo null y checks estrictos

Con `strictNullChecks: true` (recomendado), `null` y `undefined` no son asignables a otros tipos.

```typescript
// Con strictNullChecks: true
let nombre: string = "Ana";
// nombre = null;      // Error: Type 'null' is not assignable to type 'string'
// nombre = undefined; // Error

// Para permitir null, usar union type
let nombreOpcional: string | null = "Ana";
nombreOpcional = null; // OK

// Verificar antes de usar
const saludar = (nombre: string | null): string => {
  if (nombre === null) {
    return "Hola, desconocido";
  }
  return `Hola, ${nombre}`; // TypeScript sabe que aquí es string
};

// Operador non-null assertion (!)
// Solo usar cuando ESTÁS SEGURO de que no es null
const input = document.getElementById("email")!; // HTMLElement (no null)
// Equivale a: const input = document.getElementById("email") as HTMLElement;
```

---

## Type assertions

Las **type assertions** le dicen a TypeScript que confíe en ti sobre el tipo de un valor.

```typescript
// Sintaxis con 'as' (recomendada en React)
const input = document.getElementById("email") as HTMLInputElement;
input.value = "test@test.com"; // OK: TypeScript sabe que es HTMLInputElement

// Sintaxis con <> (no funciona en archivos .tsx)
// const input = <HTMLInputElement>document.getElementById("email");

// Assertions dobles (evitar, indica problema de diseño)
const valor = "texto" as unknown as number; // Forzar conversión

// const assertion: hace todo readonly y literal
const config = {
  api: "https://api.ejemplo.com",
  version: 3,
  debug: false,
} as const;
// Tipo: { readonly api: "https://api.ejemplo.com"; readonly version: 3; readonly debug: false }
```

---

## Tipos literales

Los tipos literales restringen un valor a un valor específico, no solo a un tipo general.

```typescript
// Tipo literal de string
type Tema = "claro" | "oscuro" | "auto";
let tema: Tema = "claro";
// tema = "azul"; // Error: Type '"azul"' is not assignable to type 'Tema'

// Tipo literal numérico
type DiceRoll = 1 | 2 | 3 | 4 | 5 | 6;
const tirada: DiceRoll = 4;

// Tipo literal boolean (poco útil solo, pero usado en unions)
type Respuesta = true;

// const hace que TypeScript use tipos literales
const nombre = "React";        // Tipo: "React" (literal)
let nombreVar = "React";       // Tipo: string (general)

// Uso en React: restringir valores de props
interface BadgeProps {
  variante: "info" | "success" | "warning" | "error";
  tamaño: "sm" | "md" | "lg";
  children: React.ReactNode;
}
```

---

## Union types

```typescript
// Union type: el valor puede ser uno DE varios tipos
type ID = string | number;

const buscarUsuario = (id: ID): void => {
  // Narrowing: verificar qué tipo es
  if (typeof id === "string") {
    console.log(id.toUpperCase()); // TypeScript sabe: string
  } else {
    console.log(id.toFixed(2));    // TypeScript sabe: number
  }
};

buscarUsuario("abc-123"); // OK
buscarUsuario(42);         // OK
// buscarUsuario(true);    // Error

// Union de tipos literales (patrón muy común en React)
type MetodoHTTP = "GET" | "POST" | "PUT" | "DELETE" | "PATCH";
type EstadoCarga = "idle" | "loading" | "success" | "error";

const Componente = (): JSX.Element => {
  const [estado, setEstado] = useState<EstadoCarga>("idle");

  return (
    <div>
      {estado === "loading" && <p>Cargando...</p>}
      {estado === "error" && <p>Error</p>}
      {estado === "success" && <p>Datos cargados</p>}
    </div>
  );
};
```

---

## Tipado de funciones

```typescript
// Tipar parámetros y retorno
const sumar = (a: number, b: number): number => {
  return a + b;
};

// Parámetro opcional (?)
const saludar = (nombre: string, titulo?: string): string => {
  return titulo ? `${titulo} ${nombre}` : nombre;
};

// Parámetro con valor por defecto
const crearConfig = (tema: string = "claro"): { tema: string } => {
  return { tema };
};

// Rest parameters
const sumarTodos = (...numeros: number[]): number => {
  return numeros.reduce((acc, n) => acc + n, 0);
};

// Type alias para funciones
type Comparador<T> = (a: T, b: T) => number;
const compararNumeros: Comparador<number> = (a, b) => a - b;

// Sobrecarga de funciones (function overloads)
function formatear(valor: string): string;
function formatear(valor: number): string;
function formatear(valor: string | number): string {
  if (typeof valor === "string") return valor.toUpperCase();
  return valor.toFixed(2);
}

formatear("hola");  // Retorna string
formatear(3.14159); // Retorna string
```

---

## Ejercicios

### Ejercicio 1: Tipar variables

Asigna el tipo correcto a cada variable:

```typescript
const nombre = ?;          // "TypeScript"
let version = ?;           // 5.6
const esNuevo = ?;         // true
let estado = ?;            // Puede ser "activo", "inactivo" o "pendiente"
const coordenadas = ?;     // Par de números: [latitud, longitud]
let respuesta = ?;         // Puede ser un string o null
```

### Ejercicio 2: any vs unknown

Refactoriza este código reemplazando `any` por `unknown` con las verificaciones necesarias:

```typescript
const procesarDato = (dato: any): string => {
  return dato.toString().toUpperCase();
};
```

### Ejercicio 3: Exhaustive check

Crea un type `Semaforo = "rojo" | "amarillo" | "verde"` y una función que retorne la acción correspondiente, usando exhaustive check con `never` para asegurar que todos los casos están cubiertos.

### Ejercicio 4: Tuplas

Define tipos tupla para:
1. Un resultado de API: `[status: number, data: unknown, headers: Record<string, string>]`
2. Un par clave-valor: `[key: string, value: T]` (genérico)
3. El retorno de un hook personalizado similar a useState

---

## FAQ

**¿Debo tipar todo explícitamente?**
No. Deja que TypeScript infiera cuando sea claro. Tipa explícitamente los parámetros de funciones, retornos complejos y variables sin valor inicial.

**¿Enum o union de literales?**
En proyectos React modernos, muchos equipos prefieren `as const` + union de literales sobre enums. Los enums generan código extra y pueden tener comportamientos inesperados.

**¿Cuándo uso `unknown` vs `any`?**
Siempre prefiere `unknown`. Úsalo para datos externos (APIs, localStorage, JSON.parse). `any` solo como último recurso en migraciones.

**¿Qué es la opción `strict` en tsconfig?**
Habilita todas las verificaciones estrictas: `strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`, etc. Siempre actívala.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "any y unknown son iguales" | `unknown` requiere **verificación de tipo** antes de usarse; `any` no verifica nada |
| "never es lo mismo que void" | `void` es "no retorna valor útil"; `never` es "nunca retorna" (throw, bucle infinito) |
| "Los enums no generan código JavaScript" | Los enums regulares **sí** generan código. Solo `const enum` se elimina |
| "Las tuplas son como arrays" | Las tuplas tienen **longitud fija** y **tipos por posición**; los arrays no |
| "null y undefined son lo mismo" | `null` indica ausencia intencional; `undefined` indica "no inicializado" |
| "TypeScript tiene int y float" | TypeScript (y JavaScript) solo tiene `number` para todos los números |

---

## Checklist de comprensión

- [ ] Sé cuándo dejar que TypeScript infiera y cuándo anotar explícitamente
- [ ] Conozco todos los tipos primitivos (string, number, boolean, bigint, symbol)
- [ ] Entiendo la diferencia entre any, unknown y never
- [ ] Puedo crear y usar tuplas
- [ ] Sé las diferencias entre enum y `as const` con unions
- [ ] Puedo tipar funciones con parámetros opcionales, defaults y rest
- [ ] Entiendo el exhaustive check con never
- [ ] Uso tipos literales y union types correctamente

---

> **Siguiente:** [02 - Interfaces y Types](./02-interfaces-types.md)
