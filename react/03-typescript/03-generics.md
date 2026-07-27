# 03 - Genéricos en TypeScript

## Tabla de contenidos

1. [Introducción](#introducción)
2. [¿Qué son los genéricos?](#qué-son-los-genéricos)
3. [Funciones genéricas](#funciones-genéricas)
4. [Interfaces y types genéricos](#interfaces-y-types-genéricos)
5. [Constraints (restricciones)](#constraints-restricciones)
6. [keyof y typeof](#keyof-y-typeof)
7. [Genéricos con valores por defecto](#genéricos-con-valores-por-defecto)
8. [Múltiples parámetros genéricos](#múltiples-parámetros-genéricos)
9. [Genéricos en React](#genéricos-en-react)
10. [Patrones avanzados](#patrones-avanzados)
11. [Ejercicios](#ejercicios)
12. [FAQ](#faq)
13. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

Los **genéricos** son una de las características más poderosas de TypeScript. Permiten crear funciones, interfaces y clases que trabajan con **cualquier tipo** sin perder la seguridad de tipos. Son la base de muchas utilidades de TypeScript y de la tipación de hooks y componentes en React.

---

## ¿Qué son los genéricos?

Los genéricos son **parámetros de tipo**: variables que representan un tipo que se define al momento de usar la función/tipo.

```typescript
// SIN genéricos: necesitas una función por tipo
const primerElementoNumber = (arr: number[]): number | undefined => arr[0];
const primerElementoString = (arr: string[]): string | undefined => arr[0];

// CON any: pierdes la seguridad de tipos
const primerElementoAny = (arr: any[]): any => arr[0];

// CON genéricos: un tipo flexible pero SEGURO
const primerElemento = <T>(arr: T[]): T | undefined => arr[0];

// TypeScript infiere T a partir del argumento
const num = primerElemento([1, 2, 3]);       // T = number → num: number | undefined
const str = primerElemento(["a", "b", "c"]); // T = string → str: string | undefined
const bool = primerElemento([true, false]);   // T = boolean → bool: boolean | undefined

// También puedes especificar T explícitamente
const val = primerElemento<string>(["hola"]); // T = string
```

### Diagrama conceptual

```mermaid
flowchart LR
    A["Función genérica<br/>primerElemento&lt;T&gt;(arr: T[])"] --> B{Se llama con...}
    B --> C["number[] → T = number<br/>Retorna: number | undefined"]
    B --> D["string[] → T = string<br/>Retorna: string | undefined"]
    B --> E["Usuario[] → T = Usuario<br/>Retorna: Usuario | undefined"]

    style A fill:#3498db,color:#fff
    style C fill:#2ecc71,color:#fff
    style D fill:#2ecc71,color:#fff
    style E fill:#2ecc71,color:#fff
```

---

## Funciones genéricas

```typescript
// Función identidad: retorna el mismo tipo que recibe
const identidad = <T>(valor: T): T => valor;

// Función que envuelve en array
const envolver = <T>(valor: T): T[] => [valor];

// Función que invierte un par
const invertir = <A, B>(par: [A, B]): [B, A] => [par[1], par[0]];

const resultado = invertir(["hola", 42]); // [number, string] → [42, "hola"]

// Función con múltiples genéricos
const mapear = <TInput, TOutput>(
  arr: TInput[],
  transformar: (item: TInput) => TOutput
): TOutput[] => {
  return arr.map(transformar);
};

const nombres = mapear([1, 2, 3], (n) => `Número ${n}`);
// TInput = number, TOutput = string → string[]

// Función genérica con retorno condicional
const esArray = <T>(valor: T | T[]): valor is T[] => Array.isArray(valor);
```

### Sintaxis en arrow functions con JSX

```typescript
// En archivos .tsx, la sintaxis <T> puede confundirse con JSX
// Solución 1: añadir una coma después del parámetro genérico
const miFunc = <T,>(valor: T): T => valor;

// Solución 2: usar extends
const miFunc2 = <T extends unknown>(valor: T): T => valor;

// Solución 3: usar function declaration (no tiene el problema)
function miFunc3<T>(valor: T): T {
  return valor;
}
```

---

## Interfaces y types genéricos

```typescript
// Interface genérica para respuesta de API
interface ApiResponse<T> {
  data: T;
  status: number;
  message: string;
  timestamp: Date;
}

// Usar con diferentes tipos
type UsuariosResponse = ApiResponse<Usuario[]>;
type ProductoResponse = ApiResponse<Producto>;
type CountResponse = ApiResponse<{ total: number }>;

// Type genérico
type Estado<T> = {
  datos: T | null;
  cargando: boolean;
  error: string | null;
};

// Usar el type genérico
const estadoUsuarios: Estado<Usuario[]> = {
  datos: null,
  cargando: true,
  error: null,
};

// Interface genérica para un repositorio (patrón Repository)
interface Repositorio<T extends { id: number }> {
  obtenerTodos(): Promise<T[]>;
  obtenerPorId(id: number): Promise<T | null>;
  crear(entidad: Omit<T, "id">): Promise<T>;
  actualizar(id: number, datos: Partial<T>): Promise<T>;
  eliminar(id: number): Promise<void>;
}

// Implementar para un tipo específico
class UsuarioRepo implements Repositorio<Usuario> {
  async obtenerTodos(): Promise<Usuario[]> { /* ... */ return []; }
  async obtenerPorId(id: number): Promise<Usuario | null> { /* ... */ return null; }
  async crear(entidad: Omit<Usuario, "id">): Promise<Usuario> { /* ... */ return {} as Usuario; }
  async actualizar(id: number, datos: Partial<Usuario>): Promise<Usuario> { /* ... */ return {} as Usuario; }
  async eliminar(id: number): Promise<void> { /* ... */ }
}
```

---

## Constraints (restricciones)

Los **constraints** restringen qué tipos se pueden pasar como argumento genérico usando `extends`.

```typescript
// Sin constraint: T puede ser cualquier cosa
const longitud = <T>(valor: T): number => {
  // return valor.length; // Error: Property 'length' does not exist on type 'T'
  return 0;
};

// Con constraint: T debe tener la propiedad 'length'
const longitud2 = <T extends { length: number }>(valor: T): number => {
  return valor.length; // OK: TypeScript sabe que T tiene 'length'
};

longitud2("hola");        // OK: string tiene length
longitud2([1, 2, 3]);     // OK: array tiene length
// longitud2(42);          // Error: number no tiene length

// Constraint con interface
interface ConId {
  id: number;
}

const obtenerIds = <T extends ConId>(items: T[]): number[] => {
  return items.map((item) => item.id);
};

const ids = obtenerIds([
  { id: 1, nombre: "Ana" },
  { id: 2, nombre: "Luis" },
]); // [1, 2]

// Constraint con keyof
const obtenerPropiedad = <T, K extends keyof T>(obj: T, key: K): T[K] => {
  return obj[key];
};

const usuario = { nombre: "Ana", edad: 28, email: "ana@test.com" };
const nombre = obtenerPropiedad(usuario, "nombre"); // string
const edad = obtenerPropiedad(usuario, "edad");     // number
// obtenerPropiedad(usuario, "telefono"); // Error: no existe la propiedad
```

### Diagrama de constraints

```mermaid
flowchart TD
    A["T (sin constraint)"] --> B["Acepta: any, string, number,<br/>object, null, undefined..."]
    C["T extends string"] --> D["Acepta: string, 'hola',<br/>'mundo', template literal"]
    E["T extends { id: number }"] --> F["Acepta: { id: 1 },<br/>{ id: 2, nombre: 'Ana' }"]
    G["T extends keyof Usuario"] --> H["Acepta: 'nombre',<br/>'edad', 'email'"]

    style A fill:#e74c3c,color:#fff
    style C fill:#3498db,color:#fff
    style E fill:#2ecc71,color:#fff
    style G fill:#f39c12,color:#fff
```

---

## keyof y typeof

### keyof: obtener las claves de un tipo

```typescript
interface Usuario {
  id: number;
  nombre: string;
  email: string;
  activo: boolean;
}

// keyof extrae las claves como un union type
type ClavesUsuario = keyof Usuario;
// "id" | "nombre" | "email" | "activo"

// Uso con genéricos: acceso seguro a propiedades
const obtener = <T, K extends keyof T>(obj: T, key: K): T[K] => obj[key];

const usuario: Usuario = { id: 1, nombre: "Ana", email: "ana@test.com", activo: true };
const nombre = obtener(usuario, "nombre");  // Tipo: string
const id = obtener(usuario, "id");          // Tipo: number
// obtener(usuario, "inexistente");          // Error en compilación

// keyof con index signature
type Diccionario = { [key: string]: unknown };
type ClavesDiccionario = keyof Diccionario; // string | number
```

### typeof: obtener el tipo de un valor

```typescript
// typeof en TypeScript obtiene el tipo de una variable/constante
const config = {
  apiUrl: "https://api.ejemplo.com",
  timeout: 5000,
  debug: false,
};

// typeof extrae el tipo del objeto
type Config = typeof config;
// { apiUrl: string; timeout: number; debug: boolean }

// Combinar typeof con keyof
type ClavesConfig = keyof typeof config;
// "apiUrl" | "timeout" | "debug"

// typeof con as const para tipos literales
const COLORES = {
  rojo: "#FF0000",
  verde: "#00FF00",
  azul: "#0000FF",
} as const;

type Colores = typeof COLORES;
// { readonly rojo: "#FF0000"; readonly verde: "#00FF00"; readonly azul: "#0000FF" }

type NombreColor = keyof typeof COLORES;
// "rojo" | "verde" | "azul"

type ValorColor = (typeof COLORES)[keyof typeof COLORES];
// "#FF0000" | "#00FF00" | "#0000FF"

// typeof con funciones
const sumar = (a: number, b: number): number => a + b;
type FuncionSumar = typeof sumar;
// (a: number, b: number) => number
```

---

## Genéricos con valores por defecto

```typescript
// Valor por defecto para el parámetro genérico
interface Estado<T = unknown> {
  datos: T | null;
  cargando: boolean;
  error: string | null;
}

// Sin especificar T: usa unknown
const estadoGeneral: Estado = { datos: null, cargando: false, error: null };

// Especificando T
const estadoUsuarios: Estado<Usuario[]> = { datos: [], cargando: false, error: null };

// Múltiples genéricos con defaults
type Resultado<TData = unknown, TError = Error> = {
  data: TData | null;
  error: TError | null;
};

const res1: Resultado = { data: null, error: null };
const res2: Resultado<string> = { data: "ok", error: null };
const res3: Resultado<string, string> = { data: null, error: "fallo" };
```

---

## Múltiples parámetros genéricos

```typescript
// Función con dos parámetros genéricos
const crearPar = <A, B>(primero: A, segundo: B): [A, B] => {
  return [primero, segundo];
};

const par = crearPar("nombre", 42); // [string, number]

// Función de transformación con input y output genéricos
const transformar = <TInput, TOutput>(
  datos: TInput[],
  fn: (item: TInput, index: number) => TOutput
): TOutput[] => {
  return datos.map(fn);
};

interface UsuarioAPI { user_id: number; full_name: string; }
interface UsuarioApp { id: number; nombre: string; }

const usuarios = transformar<UsuarioAPI, UsuarioApp>(
  [{ user_id: 1, full_name: "Ana García" }],
  (u) => ({ id: u.user_id, nombre: u.full_name })
);

// Función con tres genéricos: merge de objetos
const merge = <A extends object, B extends object, C extends object>(
  a: A, b: B, c: C
): A & B & C => {
  return { ...a, ...b, ...c };
};
```

---

## Genéricos en React

### Hook genérico personalizado

```typescript
// Hook genérico para fetch de datos
function useFetch<T>(url: string): {
  data: T | null;
  loading: boolean;
  error: string | null;
} {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    const fetchData = async () => {
      try {
        setLoading(true);
        const res = await fetch(url, { signal: controller.signal });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const json: T = await res.json();
        setData(json);
        setError(null);
      } catch (err) {
        if (err instanceof Error && err.name !== "AbortError") {
          setError(err.message);
        }
      } finally {
        if (!controller.signal.aborted) setLoading(false);
      }
    };

    fetchData();
    return () => controller.abort();
  }, [url]);

  return { data, loading, error };
}

// Uso: TypeScript infiere el tipo de data
const { data: usuarios } = useFetch<Usuario[]>("/api/usuarios");
// usuarios es Usuario[] | null
```

### Componente genérico

```typescript
// Componente de lista genérico que funciona con cualquier tipo
interface ListaProps<T> {
  items: T[];
  renderItem: (item: T, index: number) => React.ReactNode;
  keyExtractor: (item: T) => string | number;
  emptyMessage?: string;
}

function Lista<T>({
  items,
  renderItem,
  keyExtractor,
  emptyMessage = "No hay elementos",
}: ListaProps<T>): JSX.Element {
  if (items.length === 0) {
    return <p>{emptyMessage}</p>;
  }

  return (
    <ul>
      {items.map((item, index) => (
        <li key={keyExtractor(item)}>{renderItem(item, index)}</li>
      ))}
    </ul>
  );
}

// Uso con Usuario
<Lista<Usuario>
  items={usuarios}
  keyExtractor={(u) => u.id}
  renderItem={(u) => <span>{u.nombre} - {u.email}</span>}
/>

// Uso con Producto (mismo componente, diferente tipo)
<Lista<Producto>
  items={productos}
  keyExtractor={(p) => p.id}
  renderItem={(p) => <span>{p.nombre} - ${p.precio}</span>}
/>
```

### Tabla genérica

```typescript
interface Columna<T> {
  key: keyof T;
  header: string;
  render?: (value: T[keyof T], item: T) => React.ReactNode;
}

interface TablaProps<T extends { id: number | string }> {
  data: T[];
  columnas: Columna<T>[];
  onRowClick?: (item: T) => void;
}

function Tabla<T extends { id: number | string }>({
  data,
  columnas,
  onRowClick,
}: TablaProps<T>): JSX.Element {
  return (
    <table>
      <thead>
        <tr>
          {columnas.map((col) => (
            <th key={String(col.key)}>{col.header}</th>
          ))}
        </tr>
      </thead>
      <tbody>
        {data.map((item) => (
          <tr key={item.id} onClick={() => onRowClick?.(item)}>
            {columnas.map((col) => (
              <td key={String(col.key)}>
                {col.render
                  ? col.render(item[col.key], item)
                  : String(item[col.key])}
              </td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

---

## Patrones avanzados

### Factory pattern genérico

```typescript
// Función factory que crea instancias tipadas
const crearEstado = <T>(valorInicial: T) => {
  let valor = valorInicial;

  return {
    obtener: (): T => valor,
    establecer: (nuevo: T): void => { valor = nuevo; },
    resetear: (): void => { valor = valorInicial; },
  };
};

const contador = crearEstado(0);
contador.establecer(5);
console.log(contador.obtener()); // 5
contador.resetear();
console.log(contador.obtener()); // 0
```

### Genéricos condicionales

```typescript
// Tipo condicional genérico
type EsString<T> = T extends string ? true : false;

type A = EsString<string>;  // true
type B = EsString<number>;  // false

// Tipo que extrae el elemento de un array
type ElementoDeArray<T> = T extends (infer E)[] ? E : never;

type X = ElementoDeArray<string[]>;   // string
type Y = ElementoDeArray<number[]>;   // number
type Z = ElementoDeArray<boolean>;    // never (no es array)
```

---

## Ejercicios

### Ejercicio 1: Función genérica básica

Crea una función `ultimo<T>(arr: T[]): T | undefined` que retorne el último elemento de un array.

### Ejercicio 2: Genérico con constraint

Crea una función `fusionar<T extends object, U extends object>(a: T, b: U): T & U` que fusione dos objetos.

### Ejercicio 3: Hook genérico

Crea un hook `useLocalStorage<T>(key: string, initialValue: T)` que lea y escriba en localStorage de forma tipada.

### Ejercicio 4: Componente genérico

Crea un componente `Select<T>` genérico que reciba:
- `options: T[]`
- `getLabel: (item: T) => string`
- `getValue: (item: T) => string`
- `onChange: (item: T) => void`

---

## FAQ

**¿Los genéricos afectan el rendimiento?**
No. Los genéricos se eliminan completamente en la compilación. Son solo para verificación estática.

**¿Cuándo debo usar genéricos?**
Cuando una función o tipo necesita trabajar con múltiples tipos manteniendo la relación entre input y output.

**¿Puedo tener genéricos infinitamente anidados?**
Técnicamente sí, pero TypeScript tiene un límite de profundidad de recursión de tipos (~1000 niveles). Para uso práctico, nunca es un problema.

**¿Los genéricos de TypeScript son como los de Java?**
Conceptualmente sí, pero TypeScript usa **borrado de tipos** (type erasure) en compilación, similar a Java. Sin embargo, TypeScript es estructural y Java es nominal.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "Los genéricos generan código diferente por tipo" | Los genéricos se **borran** en compilación; no generan código |
| "No se puede restringir un genérico" | `extends` permite **constraints** que restringen qué tipos acepta |
| "keyof retorna un array de strings" | `keyof` retorna un **union type** de string literals |
| "typeof en TypeScript es igual que en JavaScript" | En TypeScript, `typeof` en contexto de tipos extrae el tipo de una variable; en JS verifica el tipo en runtime |
| "Los genéricos son solo para funciones" | Se usan en funciones, interfaces, types, clases y type aliases |

---

## Checklist de comprensión

- [ ] Puedo crear funciones genéricas con uno o más parámetros de tipo
- [ ] Sé usar constraints con `extends` para restringir genéricos
- [ ] Entiendo `keyof` y `typeof` y cómo combinarlos
- [ ] Puedo crear interfaces y types genéricos
- [ ] Sé usar genéricos con valores por defecto
- [ ] Puedo crear hooks personalizados genéricos en React
- [ ] Puedo crear componentes genéricos (listas, tablas, selects)
- [ ] Conozco la sintaxis especial para genéricos en archivos .tsx

---

> **Anterior:** [02 - Interfaces y Types](./02-interfaces-types.md) | **Siguiente:** [04 - Utility Types](./04-utility-types.md)
