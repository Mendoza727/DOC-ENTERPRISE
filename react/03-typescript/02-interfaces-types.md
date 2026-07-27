# 02 - Interfaces y Types

## Tabla de contenidos

1. [Introducción](#introducción)
2. [Interface](#interface)
3. [Type alias](#type-alias)
4. [Interface vs Type: diferencias](#interface-vs-type-diferencias)
5. [Extends (herencia de interfaces)](#extends-herencia-de-interfaces)
6. [Intersection types](#intersection-types)
7. [Declaration merging](#declaration-merging)
8. [Propiedades opcionales y readonly](#propiedades-opcionales-y-readonly)
9. [Index signatures](#index-signatures)
10. [Interfaces para funciones y clases](#interfaces-para-funciones-y-clases)
11. [Patrones en React](#patrones-en-react)
12. [Ejercicios](#ejercicios)
13. [FAQ](#faq)
14. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

En TypeScript hay dos formas principales de definir la forma (shape) de un objeto: `interface` y `type`. Ambas son poderosas y en muchos casos intercambiables, pero tienen diferencias importantes que debes conocer para tomar decisiones informadas.

---

## Interface

Las interfaces definen la **estructura** que un objeto debe tener.

```typescript
// Definir una interface
interface Usuario {
  id: number;
  nombre: string;
  email: string;
  activo: boolean;
}

// Usar la interface como tipo
const usuario: Usuario = {
  id: 1,
  nombre: "Ana García",
  email: "ana@test.com",
  activo: true,
};

// TypeScript verifica que el objeto tenga TODAS las propiedades requeridas
// const incompleto: Usuario = { id: 1, nombre: "Ana" };
// Error: Property 'email' is missing

// TypeScript verifica que NO tenga propiedades extra (en asignación directa)
// const conExtra: Usuario = { ...usuario, edad: 28 };
// Error: Object literal may only specify known properties
```

### Propiedades opcionales y readonly

```typescript
interface Producto {
  readonly id: number;          // No se puede modificar después de crear
  nombre: string;               // Requerido
  descripcion?: string;         // Opcional (string | undefined)
  precio: number;
  readonly sku: string;         // No modificable
  tags?: string[];              // Opcional
}

const producto: Producto = {
  id: 1,
  nombre: "React Pro",
  precio: 49.99,
  sku: "REACT-001",
};

// producto.id = 2;     // Error: Cannot assign to 'id' because it is a read-only property
producto.nombre = "React Pro v2"; // OK: no es readonly
producto.descripcion = "Curso completo"; // OK: propiedad opcional
```

---

## Type alias

Los `type` alias crean un nombre para cualquier tipo, no solo objetos.

```typescript
// Type para objetos (similar a interface)
type Usuario = {
  id: number;
  nombre: string;
  email: string;
};

// Type para union (NO se puede con interface)
type ID = string | number;

// Type para tipos literales
type Tema = "claro" | "oscuro" | "auto";

// Type para tuplas
type Coordenada = [number, number];

// Type para funciones
type EventHandler = (event: React.MouseEvent) => void;

// Type para tipos computados
type LlavesDeUsuario = keyof Usuario; // "id" | "nombre" | "email"

// Type para mapped types
type UsuarioOpcional = {
  [K in keyof Usuario]?: Usuario[K];
};

// Type para template literal types
type Evento = `on${Capitalize<string>}`; // "onClick", "onChange", etc.
```

---

## Interface vs Type: diferencias

### Tabla comparativa completa

| Característica | `interface` | `type` |
|---|---|---|
| Definir objetos | Sí | Sí |
| Union types | No | Sí (`A \| B`) |
| Intersection types | No (usa extends) | Sí (`A & B`) |
| Tuplas | No | Sí |
| Primitivos | No | Sí (`type ID = string`) |
| Mapped types | No | Sí |
| Conditional types | No | Sí |
| Declaration merging | **Sí** | No |
| `extends` (herencia) | Sí | No (usa `&`) |
| `implements` (clases) | Sí | Sí |
| Rendimiento compilador | Ligeramente mejor para objetos | Igual en la mayoría de casos |

### ¿Cuándo usar cada uno?

```mermaid
flowchart TD
    A{¿Qué necesitas definir?} --> B{¿Es un objeto/shape?}
    A --> C{¿Es un union, tupla o primitivo?}
    A --> D{¿Necesitas declaration merging?}

    B -->|"Sí"| E["Usa interface<br/>(convención React para props)"]
    C -->|"Sí"| F["Usa type<br/>(obligatorio)"]
    D -->|"Sí"| G["Usa interface<br/>(obligatorio)"]

    style E fill:#3498db,color:#fff
    style F fill:#2ecc71,color:#fff
    style G fill:#3498db,color:#fff
```

### Recomendación práctica

```typescript
// INTERFACE: para props de componentes y shapes de objetos
interface ButtonProps {
  texto: string;
  onClick: () => void;
  variante?: "primaria" | "secundaria";
}

// TYPE: para unions, utilidades y tipos derivados
type ID = string | number;
type EstadoCarga = "idle" | "loading" | "success" | "error";
type ButtonVariante = ButtonProps["variante"]; // Extraer tipo de una prop
```

---

## Extends (herencia de interfaces)

```typescript
// Interface base
interface Entidad {
  id: number;
  createdAt: Date;
  updatedAt: Date;
}

// Herencia simple: Usuario EXTIENDE Entidad
interface Usuario extends Entidad {
  nombre: string;
  email: string;
  activo: boolean;
}
// Usuario tiene: id, createdAt, updatedAt, nombre, email, activo

// Herencia múltiple
interface Auditable {
  creadoPor: string;
  modificadoPor: string;
}

interface Producto extends Entidad, Auditable {
  nombre: string;
  precio: number;
  stock: number;
}
// Producto tiene todas las propiedades de Entidad + Auditable + las propias

// Sobreescribir propiedades (narrowing)
interface Animal {
  nombre: string;
  patas: number;
}

interface Perro extends Animal {
  patas: 4;         // Restringir: siempre 4 patas
  raza: string;
}

// Extender una interface para React props
interface InputBaseProps {
  label: string;
  error?: string;
}

interface TextInputProps extends InputBaseProps {
  type: "text" | "email" | "password";
  maxLength?: number;
}

interface NumberInputProps extends InputBaseProps {
  type: "number";
  min?: number;
  max?: number;
}
```

---

## Intersection types

Los **intersection types** (`&`) combinan múltiples tipos en uno. Es el equivalente a `extends` pero para `type`.

```typescript
// Intersection: combina dos tipos
type Entidad = {
  id: number;
  createdAt: Date;
};

type ConNombre = {
  nombre: string;
  apellido: string;
};

// El tipo resultante tiene TODAS las propiedades de ambos
type Usuario = Entidad & ConNombre;
// { id: number; createdAt: Date; nombre: string; apellido: string }

// Intersection con interface
interface Base {
  id: number;
}

type ConTimestamps = Base & {
  createdAt: Date;
  updatedAt: Date;
};

// Uso práctico en React: combinar props propias con props HTML
type ButtonProps = {
  variante: "primaria" | "secundaria";
  cargando?: boolean;
} & React.ButtonHTMLAttributes<HTMLButtonElement>;
// Tiene variante, cargando, onClick, disabled, className, etc.

// Intersection con conflicto de tipos → never
type A = { valor: string };
type B = { valor: number };
type C = A & B;
// C.valor es string & number = never (imposible satisfacer)
```

### Extends vs Intersection

```typescript
// Con interface extends:
interface Animal {
  nombre: string;
}
interface Perro extends Animal {
  raza: string;
}

// Equivalente con type intersection:
type Animal = {
  nombre: string;
};
type Perro = Animal & {
  raza: string;
};

// Diferencia clave: extends da error si hay conflicto de tipos
// Intersection crea un tipo never silenciosamente
```

---

## Declaration merging

Las **interfaces** permiten declaration merging: si declaras la misma interface dos veces, TypeScript las **fusiona**.

```typescript
// Declaration merging: las dos declaraciones se fusionan
interface Config {
  tema: string;
}

interface Config {
  idioma: string;
}

// Config resultante tiene AMBAS propiedades
const config: Config = {
  tema: "oscuro",
  idioma: "es",
};

// Los types NO permiten declaration merging
// type Config = { tema: string };
// type Config = { idioma: string }; // Error: Duplicate identifier 'Config'
```

### ¿Cuándo es útil declaration merging?

```typescript
// Uso real: extender tipos de librerías externas
// Ejemplo: añadir propiedades al objeto Window
interface Window {
  analytics: {
    track: (event: string, data?: unknown) => void;
  };
}

// Ahora window.analytics está tipado
window.analytics.track("click", { button: "comprar" });

// Ejemplo: extender tipos de Next.js
declare module "next" {
  interface NextApiRequest {
    userId?: string;
    role?: "admin" | "user";
  }
}
```

---

## Index signatures

Permiten definir tipos para propiedades con nombres dinámicos.

```typescript
// Index signature: cualquier string como clave, string como valor
interface Diccionario {
  [clave: string]: string;
}

const traducciones: Diccionario = {
  hello: "hola",
  goodbye: "adiós",
  thanks: "gracias",
};

// Index signature con propiedades fijas
interface ConfigFlexible {
  nombre: string;                    // Propiedad fija requerida
  version: number;                   // Propiedad fija requerida
  [clave: string]: string | number;  // Propiedades dinámicas
}

// Record type (alternativa más limpia)
type Diccionario2 = Record<string, string>;

// Index signature con template literal keys
interface Eventos {
  [clave: `on${string}`]: (...args: unknown[]) => void;
}

const eventos: Eventos = {
  onClick: () => console.log("click"),
  onChange: (value) => console.log(value),
  // nombre: "test", // Error: no empieza con "on"
};
```

---

## Interfaces para funciones y clases

### Interface para funciones

```typescript
// Definir la firma de una función
interface Comparador<T> {
  (a: T, b: T): number;
}

const compararPorNombre: Comparador<{ nombre: string }> = (a, b) => {
  return a.nombre.localeCompare(b.nombre);
};

// Interface callable con propiedades
interface Formatter {
  (value: number): string;
  precision: number;
  currency: string;
}

const moneda = ((value: number) => `$${value.toFixed(moneda.precision)}`) as Formatter;
moneda.precision = 2;
moneda.currency = "USD";
```

### Interface para clases (implements)

```typescript
interface Serializable {
  toJSON(): string;
  fromJSON(json: string): void;
}

interface Validatable {
  validate(): boolean;
  errors: string[];
}

// Una clase puede implementar múltiples interfaces
class Producto implements Serializable, Validatable {
  errors: string[] = [];

  constructor(
    public nombre: string,
    public precio: number
  ) {}

  toJSON(): string {
    return JSON.stringify({ nombre: this.nombre, precio: this.precio });
  }

  fromJSON(json: string): void {
    const data = JSON.parse(json);
    this.nombre = data.nombre;
    this.precio = data.precio;
  }

  validate(): boolean {
    this.errors = [];
    if (!this.nombre) this.errors.push("Nombre requerido");
    if (this.precio < 0) this.errors.push("Precio inválido");
    return this.errors.length === 0;
  }
}
```

---

## Patrones en React

### Props con interface (convención estándar)

```typescript
// Componente con props tipadas via interface
interface CardProps {
  titulo: string;
  descripcion: string;
  imagen?: string;
  onClick?: () => void;
  children?: React.ReactNode;
}

const Card = ({ titulo, descripcion, imagen, onClick, children }: CardProps): JSX.Element => {
  return (
    <article onClick={onClick} style={{ cursor: onClick ? "pointer" : "default" }}>
      {imagen && <img src={imagen} alt={titulo} />}
      <h2>{titulo}</h2>
      <p>{descripcion}</p>
      {children}
    </article>
  );
};
```

### Extender props HTML nativas

```typescript
// Extender las props nativas de un elemento HTML
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variante?: "primaria" | "secundaria" | "ghost";
  tamaño?: "sm" | "md" | "lg";
  cargando?: boolean;
}

const Button = ({
  variante = "primaria",
  tamaño = "md",
  cargando = false,
  children,
  disabled,
  ...rest  // Todas las props HTML nativas
}: ButtonProps): JSX.Element => {
  return (
    <button
      className={`btn btn-${variante} btn-${tamaño}`}
      disabled={disabled || cargando}
      {...rest}
    >
      {cargando ? "Cargando..." : children}
    </button>
  );
};
```

### Discriminated union para variantes de componentes

```typescript
// Type con union discriminada para props que dependen de un tipo
type AlertProps =
  | { tipo: "exito"; mensaje: string; onClose?: () => void }
  | { tipo: "error"; mensaje: string; reintentable: boolean; onRetry?: () => void }
  | { tipo: "info"; mensaje: string };

const Alert = (props: AlertProps): JSX.Element => {
  switch (props.tipo) {
    case "exito":
      return <div className="alert-exito">{props.mensaje}</div>;
    case "error":
      return (
        <div className="alert-error">
          {props.mensaje}
          {props.reintentable && <button onClick={props.onRetry}>Reintentar</button>}
        </div>
      );
    case "info":
      return <div className="alert-info">{props.mensaje}</div>;
  }
};
```

---

## Ejercicios

### Ejercicio 1: Modelar un sistema

Define las interfaces/types para un sistema de blog:
- `Post`: id, titulo, contenido, autor (referencia a Usuario), fechaPublicacion, tags, publicado
- `Usuario`: id, nombre, email, rol ("admin" | "editor" | "lector"), avatar opcional
- `Comentario`: id, texto, autor (referencia a Usuario), post (referencia a Post), fecha

### Ejercicio 2: Extends y intersection

Crea una jerarquía de tipos para un e-commerce:
1. `EntidadBase` con id, createdAt, updatedAt
2. `Producto` que extienda EntidadBase
3. `ProductoConDescuento` que extienda Producto con porcentajeDescuento y precioFinal

### Ejercicio 3: Props de componentes

Crea las interfaces de props para:
1. Un componente `Modal` con isOpen, onClose, titulo, children, tamaño
2. Un componente `DataTable<T>` genérico con data, columnas, onRowClick
3. Un componente `Input` que extienda las props HTML nativas de input

### Ejercicio 4: Interface vs Type

Indica si debes usar `interface` o `type` y por qué:
1. Props de un componente React
2. Un union type para estados de carga
3. Un tipo que necesita declaration merging
4. Un mapped type para hacer todas las propiedades opcionales

---

## FAQ

**¿Interface o type para props de React?**
Ambos funcionan. La convención más extendida es usar `interface` para props y `type` para unions y utilidades.

**¿Puedo usar extends con type?**
No directamente. Usa `&` (intersection) para combinar types. El resultado es equivalente.

**¿Declaration merging es bueno o malo?**
Depende. Es útil para extender tipos de librerías externas. Puede ser confuso si se usa accidentalmente (dos interfaces con el mismo nombre en archivos diferentes).

**¿Cuándo uso Record vs index signature?**
`Record<K, V>` es más legible y restrictivo. Index signatures son necesarias cuando combinas propiedades fijas con dinámicas.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "interface y type son iguales" | Tienen diferencias: declaration merging, unions, mapped types |
| "extends y & son iguales" | `extends` lanza error en conflictos; `&` crea tipos `never` silenciosamente |
| "No se puede extender una interface con un type" | Sí se puede: `interface X extends SomeType { }` funciona si SomeType es un object type |
| "Declaration merging es un bug" | Es una **feature** diseñada para extender tipos de librerías |
| "readonly impide toda modificación" | `readonly` es superficial; las propiedades anidadas siguen siendo mutables |

---

## Checklist de comprensión

- [ ] Puedo definir interfaces con propiedades requeridas, opcionales y readonly
- [ ] Sé la diferencia entre interface y type y cuándo usar cada uno
- [ ] Puedo usar extends para herencia de interfaces
- [ ] Entiendo intersection types y sus diferencias con extends
- [ ] Sé qué es declaration merging y cuándo es útil
- [ ] Puedo crear index signatures para propiedades dinámicas
- [ ] Puedo tipar props de componentes React extendiendo props HTML nativas

---

> **Anterior:** [01 - Tipos básicos](./01-tipos-basicos.md) | **Siguiente:** [03 - Genéricos](./03-generics.md)
