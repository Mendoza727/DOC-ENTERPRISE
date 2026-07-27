# 05 - Tipos Avanzados en TypeScript

## Tabla de contenidos

1. [Introducción](#introducción)
2. [Union types y discriminated unions](#union-types-y-discriminated-unions)
3. [Narrowing (estrechamiento de tipos)](#narrowing)
4. [Type guards personalizados](#type-guards-personalizados)
5. [Conditional types](#conditional-types)
6. [infer](#infer)
7. [Template literal types](#template-literal-types)
8. [satisfies](#satisfies)
9. [Mapped types](#mapped-types)
10. [Recursive types](#recursive-types)
11. [Ejercicios](#ejercicios)
12. [FAQ](#faq)
13. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

Los tipos avanzados de TypeScript permiten modelar lógica compleja en el sistema de tipos. Estos patrones son esenciales para crear APIs de componentes React robustas, manejar estados complejos y escribir código genérico reutilizable.

---

## Union types y discriminated unions

### Union types básicos

```typescript
// Union type: el valor puede ser UNO de varios tipos
type Resultado = string | number | boolean;

// Union de tipos literales (muy común en React)
type EstadoCarga = "idle" | "loading" | "success" | "error";
type Tamaño = "xs" | "sm" | "md" | "lg" | "xl";
```

### Discriminated unions (uniones discriminadas)

Las **discriminated unions** son unions donde cada miembro tiene una propiedad literal compartida (discriminante) que permite a TypeScript distinguir entre ellos.

```typescript
// Propiedad discriminante: 'tipo'
type Notificacion =
  | { tipo: "exito"; mensaje: string }
  | { tipo: "error"; mensaje: string; codigo: number; reintentable: boolean }
  | { tipo: "advertencia"; mensaje: string; expira: number }
  | { tipo: "info"; mensaje: string; enlace?: string };

// TypeScript narrowing automático por el discriminante
const mostrarNotificacion = (notif: Notificacion): string => {
  switch (notif.tipo) {
    case "exito":
      return `OK: ${notif.mensaje}`;
    case "error":
      // TypeScript sabe que aquí 'codigo' y 'reintentable' existen
      return `Error ${notif.codigo}: ${notif.mensaje}`;
    case "advertencia":
      return `Aviso (expira en ${notif.expira}s): ${notif.mensaje}`;
    case "info":
      return notif.enlace
        ? `Info: ${notif.mensaje} (${notif.enlace})`
        : `Info: ${notif.mensaje}`;
  }
};
```

### Discriminated unions para estado en React

```typescript
// Patrón para modelar estados de carga con datos asociados
type EstadoAsync<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: string; retryCount: number };

const Usuarios = (): JSX.Element => {
  const [estado, setEstado] = useState<EstadoAsync<Usuario[]>>({ status: "idle" });

  // TypeScript estrecha el tipo según el status
  switch (estado.status) {
    case "idle":
      return <p>Presiona buscar para cargar usuarios</p>;
    case "loading":
      return <p>Cargando...</p>;
    case "success":
      // estado.data está disponible aquí (TypeScript lo sabe)
      return <ul>{estado.data.map((u) => <li key={u.id}>{u.nombre}</li>)}</ul>;
    case "error":
      // estado.error y estado.retryCount disponibles
      return <p>Error: {estado.error} (intento {estado.retryCount})</p>;
  }
};
```

### Diagrama de discriminated union

```mermaid
flowchart TD
    A["EstadoAsync&lt;T&gt;"] --> B{status?}
    B -->|"idle"| C["{ status: 'idle' }<br/>Sin datos adicionales"]
    B -->|"loading"| D["{ status: 'loading' }<br/>Sin datos adicionales"]
    B -->|"success"| E["{ status: 'success', data: T }<br/>Datos disponibles"]
    B -->|"error"| F["{ status: 'error', error: string }<br/>Mensaje de error"]

    style C fill:#95a5a6,color:#fff
    style D fill:#3498db,color:#fff
    style E fill:#2ecc71,color:#fff
    style F fill:#e74c3c,color:#fff
```

---

## Narrowing

**Narrowing** es el proceso por el cual TypeScript estrecha (reduce) el tipo de una variable dentro de un bloque de código.

### Técnicas de narrowing

```typescript
// 1. typeof guard
const procesar = (valor: string | number): string => {
  if (typeof valor === "string") {
    return valor.toUpperCase(); // TypeScript sabe: string
  }
  return valor.toFixed(2); // TypeScript sabe: number
};

// 2. Truthiness narrowing
const saludar = (nombre: string | null | undefined): string => {
  if (nombre) {
    return `Hola, ${nombre}`; // TypeScript sabe: string (no null/undefined)
  }
  return "Hola, visitante";
};

// 3. Equality narrowing
const comparar = (a: string | number, b: string | boolean): void => {
  if (a === b) {
    // Ambos son string (el único tipo en común)
    console.log(a.toUpperCase()); // TypeScript sabe: string
  }
};

// 4. in operator narrowing
interface Perro { ladrar(): void; nombre: string; }
interface Gato { maullar(): void; nombre: string; }

const hacerSonido = (animal: Perro | Gato): void => {
  if ("ladrar" in animal) {
    animal.ladrar(); // TypeScript sabe: Perro
  } else {
    animal.maullar(); // TypeScript sabe: Gato
  }
};

// 5. instanceof narrowing
const formatearFecha = (fecha: Date | string): string => {
  if (fecha instanceof Date) {
    return fecha.toISOString(); // TypeScript sabe: Date
  }
  return new Date(fecha).toISOString(); // TypeScript sabe: string
};

// 6. Discriminated union narrowing (switch)
type Forma =
  | { tipo: "circulo"; radio: number }
  | { tipo: "rectangulo"; ancho: number; alto: number }
  | { tipo: "triangulo"; base: number; altura: number };

const calcularArea = (forma: Forma): number => {
  switch (forma.tipo) {
    case "circulo":
      return Math.PI * forma.radio ** 2;
    case "rectangulo":
      return forma.ancho * forma.alto;
    case "triangulo":
      return (forma.base * forma.altura) / 2;
  }
};
```

### Tabla resumen de narrowing

| Técnica | Sintaxis | Ideal para |
|---|---|---|
| `typeof` | `typeof x === "string"` | Primitivos (string, number, boolean) |
| Truthiness | `if (x)` | Eliminar null/undefined |
| Igualdad | `x === y` | Comparar con valor conocido |
| `in` | `"prop" in obj` | Distinguir entre interfaces |
| `instanceof` | `x instanceof Date` | Instancias de clases |
| Discriminante | `x.type === "a"` | Discriminated unions |
| Type guard | `function isX(v): v is X` | Lógica de verificación personalizada |

---

## Type guards personalizados

Los **type guards** son funciones que retornan `valor is Tipo`, indicando a TypeScript el tipo del valor.

```typescript
// Type guard básico
interface Usuario {
  tipo: "usuario";
  nombre: string;
  email: string;
}

interface Admin {
  tipo: "admin";
  nombre: string;
  email: string;
  permisos: string[];
}

// La sintaxis 'persona is Admin' es el type predicate
const esAdmin = (persona: Usuario | Admin): persona is Admin => {
  return persona.tipo === "admin";
};

const mostrarPanel = (persona: Usuario | Admin): void => {
  if (esAdmin(persona)) {
    // TypeScript sabe que persona es Admin
    console.log("Permisos:", persona.permisos);
  } else {
    // TypeScript sabe que persona es Usuario
    console.log("Usuario regular:", persona.nombre);
  }
};

// Type guard para null/undefined (muy útil para .filter())
const estaDefinido = <T>(valor: T | null | undefined): valor is T => {
  return valor !== null && valor !== undefined;
};

// Uso: filtrar nulls de un array manteniendo el tipo correcto
const valores: (string | null)[] = ["a", null, "b", null, "c"];
const definidos: string[] = valores.filter(estaDefinido);
// ["a", "b", "c"] — TypeScript sabe que son strings

// Type guard para verificar una propiedad
const tienePropiedad = <T extends object, K extends string>(
  obj: T,
  prop: K
): obj is T & Record<K, unknown> => {
  return prop in obj;
};

const dato: unknown = { nombre: "Ana", edad: 28 };
if (typeof dato === "object" && dato !== null && tienePropiedad(dato, "nombre")) {
  console.log(dato.nombre); // OK: TypeScript sabe que existe
}
```

### Type guard con assertion function

```typescript
// assertion function: lanza error si no se cumple la condición
function assertEsString(valor: unknown): asserts valor is string {
  if (typeof valor !== "string") {
    throw new Error(`Se esperaba string, se recibió ${typeof valor}`);
  }
}

const procesar = (dato: unknown): void => {
  assertEsString(dato);
  // A partir de aquí, TypeScript sabe que dato es string
  console.log(dato.toUpperCase());
};
```

---

## Conditional types

Los **tipos condicionales** permiten crear tipos que dependen de una condición.

```typescript
// Sintaxis: T extends U ? TrueType : FalseType
type EsString<T> = T extends string ? "sí" : "no";

type A = EsString<string>;  // "sí"
type B = EsString<number>;  // "no"

// Tipo condicional práctico: extraer el elemento de un array
type ElementoDe<T> = T extends Array<infer E> ? E : T;

type X = ElementoDe<string[]>;   // string
type Y = ElementoDe<number[]>;   // number
type Z = ElementoDe<boolean>;    // boolean (no es array, retorna T)

// Conditional type distributivo
// Cuando T es un union, se distribuye sobre cada miembro
type SinNull<T> = T extends null | undefined ? never : T;

type Resultado = SinNull<string | null | number | undefined>;
// string | number (se elimina null y undefined)

// Ejemplo práctico: tipo de respuesta según el método HTTP
type MetodoHTTP = "GET" | "POST" | "PUT" | "DELETE";

type RespuestaHTTP<M extends MetodoHTTP> =
  M extends "GET" ? { data: unknown; status: number } :
  M extends "POST" ? { data: unknown; id: number; status: 201 } :
  M extends "PUT" ? { data: unknown; status: 200 } :
  M extends "DELETE" ? { status: 204 } :
  never;

type GetResponse = RespuestaHTTP<"GET">;
// { data: unknown; status: number }

type DeleteResponse = RespuestaHTTP<"DELETE">;
// { status: 204 }
```

---

## infer

La keyword `infer` permite **extraer** un tipo dentro de un conditional type.

```typescript
// Extraer el tipo de retorno de una función (como ReturnType)
type MiReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type A = MiReturnType<() => string>;          // string
type B = MiReturnType<(x: number) => boolean>; // boolean

// Extraer el tipo de los parámetros (como Parameters)
type MiParameters<T> = T extends (...args: infer P) => any ? P : never;

type C = MiParameters<(a: string, b: number) => void>;
// [a: string, b: number]

// Extraer el tipo de una Promise (como Awaited)
type Desempaquetar<T> = T extends Promise<infer U> ? U : T;

type D = Desempaquetar<Promise<string>>;  // string
type E = Desempaquetar<number>;            // number

// Extraer el tipo de las props de un componente React
type PropsDeComponente<T> = T extends React.ComponentType<infer P> ? P : never;

// Si tienes un componente Button con ButtonProps:
// type ButtonProps = PropsDeComponente<typeof Button>;

// Extraer el tipo del primer argumento
type PrimerArgumento<T> = T extends (first: infer F, ...rest: any[]) => any ? F : never;

type F = PrimerArgumento<(x: string, y: number) => void>; // string

// infer con constraints (TypeScript 5+)
type ObtenerNumero<T> = T extends `${infer N extends number}` ? N : never;
type G = ObtenerNumero<"42">; // 42 (el tipo literal número 42)
```

---

## Template literal types

Los **template literal types** permiten crear tipos string basados en templates.

```typescript
// Template literal type básico
type Saludo = `Hola, ${string}`;
const s1: Saludo = "Hola, Ana";     // OK
// const s2: Saludo = "Adiós, Ana"; // Error

// Combinar con unions para crear combinaciones
type Color = "rojo" | "verde" | "azul";
type Tamaño = "sm" | "md" | "lg";

type ClaseCSS = `${Color}-${Tamaño}`;
// "rojo-sm" | "rojo-md" | "rojo-lg" | "verde-sm" | "verde-md" | ...
// (9 combinaciones automáticas)

// Tipos para event handlers estilo React
type EventoDOM = "click" | "focus" | "blur" | "change" | "submit";
type NombreHandler = `on${Capitalize<EventoDOM>}`;
// "onClick" | "onFocus" | "onBlur" | "onChange" | "onSubmit"

// Intrinsic string manipulation types
type A = Uppercase<"hola">;    // "HOLA"
type B = Lowercase<"HOLA">;    // "hola"
type C = Capitalize<"hola">;   // "Hola"
type D = Uncapitalize<"Hola">; // "hola"

// Uso práctico: tipo para rutas de API
type Recurso = "usuarios" | "productos" | "pedidos";
type RutaAPI = `/api/${Recurso}` | `/api/${Recurso}/${number}`;

// Template literal con infer: parsear tipos string
type ExtraerRuta<T extends string> = T extends `/api/${infer Recurso}/${infer Id}`
  ? { recurso: Recurso; id: Id }
  : T extends `/api/${infer Recurso}`
    ? { recurso: Recurso }
    : never;

type R1 = ExtraerRuta<"/api/usuarios/123">;
// { recurso: "usuarios"; id: "123" }
type R2 = ExtraerRuta<"/api/productos">;
// { recurso: "productos" }
```

---

## satisfies

El operador `satisfies` (TypeScript 4.9+) verifica que un valor cumple con un tipo **sin cambiar el tipo inferido**.

```typescript
// Problema sin satisfies:
type Color = "rojo" | "verde" | "azul" | [number, number, number];

// Con anotación de tipo: pierde la especificidad
const colores1: Record<string, Color> = {
  fondo: "rojo",
  texto: [255, 255, 255],
};
// colores1.fondo es tipo Color (no se sabe si es string o array)
// colores1.fondo.toUpperCase(); // Error: Color podría ser un array

// Con satisfies: verifica el tipo PERO conserva el tipo inferido
const colores2 = {
  fondo: "rojo",
  texto: [255, 255, 255],
} satisfies Record<string, Color>;

// colores2.fondo es tipo "rojo" (literal, TypeScript lo sabe)
colores2.fondo.toUpperCase(); // OK: TypeScript sabe que es string
// colores2.texto es tipo [number, number, number]
colores2.texto[0]; // OK: TypeScript sabe que es un array
```

### satisfies en React

```typescript
// Configuración de rutas con satisfies
interface RutaConfig {
  path: string;
  label: string;
  icon: string;
  requiereAuth: boolean;
}

const RUTAS = {
  inicio: { path: "/", label: "Inicio", icon: "home", requiereAuth: false },
  perfil: { path: "/perfil", label: "Mi perfil", icon: "user", requiereAuth: true },
  ajustes: { path: "/ajustes", label: "Ajustes", icon: "cog", requiereAuth: true },
} satisfies Record<string, RutaConfig>;

// Ventaja: TypeScript sabe las claves exactas
type NombreRuta = keyof typeof RUTAS; // "inicio" | "perfil" | "ajustes"
const pathInicio = RUTAS.inicio.path; // Tipo: "/" (literal, no string)
```

---

## Mapped types

Los **mapped types** transforman un tipo iterando sobre sus claves.

```typescript
// Mapped type básico: hacer todo opcional (como Partial)
type MiPartial<T> = {
  [K in keyof T]?: T[K];
};

// Mapped type: hacer todo readonly
type MiReadonly<T> = {
  readonly [K in keyof T]: T[K];
};

// Mapped type: cambiar el tipo de todos los valores a string
type TodoStrings<T> = {
  [K in keyof T]: string;
};

interface Usuario {
  id: number;
  nombre: string;
  activo: boolean;
}

type UsuarioStrings = TodoStrings<Usuario>;
// { id: string; nombre: string; activo: string }

// Mapped type con transformación de claves (as)
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type UsuarioGetters = Getters<Usuario>;
// { getId: () => number; getNombre: () => string; getActivo: () => boolean }

// Mapped type con filtro de claves
type SoloStrings<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K];
};

type UsuarioSoloStrings = SoloStrings<Usuario>;
// { nombre: string }

// Mapped type para formulario de errores
type Errores<T> = {
  [K in keyof T]?: string;
};

type ErroresFormulario = Errores<{ email: string; password: string }>;
// { email?: string; password?: string }
```

---

## Recursive types

Los tipos recursivos se referencian a sí mismos para modelar estructuras anidadas.

```typescript
// Tipo recursivo: estructura de árbol (menú de navegación)
interface MenuNode {
  label: string;
  href?: string;
  children?: MenuNode[];
}

const menu: MenuNode[] = [
  { label: "Inicio", href: "/" },
  {
    label: "Productos",
    children: [
      { label: "Categoría A", href: "/productos/a" },
      {
        label: "Categoría B",
        children: [
          { label: "Subcategoría B1", href: "/productos/b/b1" },
        ],
      },
    ],
  },
];

// Deep Partial recursivo (Partial solo es superficial)
type DeepPartial<T> = {
  [K in keyof T]?: T[K] extends object ? DeepPartial<T[K]> : T[K];
};

// Deep Readonly recursivo
type DeepReadonly<T> = {
  readonly [K in keyof T]: T[K] extends object ? DeepReadonly<T[K]> : T[K];
};

// JSON type recursivo
type JSONValue =
  | string
  | number
  | boolean
  | null
  | JSONValue[]
  | { [key: string]: JSONValue };

// Validar que un valor es JSON serializable
const datosJSON: JSONValue = {
  nombre: "Ana",
  edad: 28,
  hobbies: ["leer", "programar"],
  direccion: {
    ciudad: "Madrid",
    cp: 28001,
  },
};
```

---

## Ejercicios

### Ejercicio 1: Discriminated Union

Crea un tipo `Accion` para un reducer de tareas con las acciones: agregar, eliminar, toggle, editar. Cada acción debe tener un `type` discriminante y los datos necesarios.

### Ejercicio 2: Type Guard

Crea un type guard `esRespuestaExitosa` que determine si un objeto es una respuesta exitosa o un error:

```typescript
type Respuesta<T> = { ok: true; data: T } | { ok: false; error: string };
// Implementa: function esRespuestaExitosa<T>(r: Respuesta<T>): r is { ok: true; data: T }
```

### Ejercicio 3: Template Literal Types

Crea un tipo que genere nombres de métodos CRUD para cualquier entidad:

```typescript
type MetodosCRUD<T extends string> = ???;
// MetodosCRUD<"Usuario"> debería generar:
// "crearUsuario" | "obtenerUsuario" | "actualizarUsuario" | "eliminarUsuario"
```

### Ejercicio 4: satisfies

Refactoriza este código para mantener tipos literales con `satisfies`:

```typescript
const TEMAS: Record<string, { fondo: string; texto: string }> = {
  claro: { fondo: "#ffffff", texto: "#000000" },
  oscuro: { fondo: "#1a1a1a", texto: "#ffffff" },
};
// Problema: typeof TEMAS.claro.fondo es string, no "#ffffff"
```

---

## FAQ

**¿Cuándo debo usar discriminated unions?**
Siempre que tengas variantes con diferentes propiedades. Es el patrón preferido para estados, acciones de reducers y respuestas de API.

**¿satisfies reemplaza a las anotaciones de tipo?**
No. Es complementario. Úsalo cuando quieras verificar cumplimiento de un tipo pero conservar el tipo inferido más específico.

**¿Los conditional types son como if/else?**
Sí, conceptualmente. `T extends U ? A : B` es "si T es asignable a U, entonces A, sino B".

**¿infer se puede usar fuera de conditional types?**
No. `infer` solo funciona dentro de la cláusula `extends` de un conditional type.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "typeof en types es igual que en runtime" | En contexto de tipos, `typeof` extrae el **tipo** de una variable. En runtime, retorna un string |
| "Narrowing solo funciona con typeof" | Funciona con `typeof`, `instanceof`, `in`, igualdad, truthiness y discriminated unions |
| "satisfies cambia el tipo de la variable" | `satisfies` **verifica** el tipo pero la variable mantiene su tipo **inferido** |
| "Los mapped types son loops en runtime" | Son transformaciones de **tipos en compilación**; no generan código |
| "never es lo mismo que void o undefined" | `never` = imposibilidad; `void` = sin valor de retorno; `undefined` = valor válido |

---

## Checklist de comprensión

- [ ] Puedo crear y usar discriminated unions con un discriminante
- [ ] Entiendo las diferentes técnicas de narrowing
- [ ] Puedo crear type guards personalizados con `valor is Tipo`
- [ ] Entiendo conditional types y cuándo usarlos
- [ ] Sé usar `infer` para extraer tipos
- [ ] Puedo crear template literal types
- [ ] Entiendo `satisfies` y cuándo usarlo
- [ ] Puedo crear mapped types básicos y con filtro de claves

---

> **Anterior:** [04 - Utility Types](./04-utility-types.md) | **Siguiente:** [06 - TypeScript + React](./06-typescript-react.md)
