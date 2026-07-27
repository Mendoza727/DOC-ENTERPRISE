# 04 - Utility Types

## Tabla de contenidos

1. [Introducción](#introducción)
2. [Partial y Required](#partial-y-required)
3. [Pick y Omit](#pick-y-omit)
4. [Record](#record)
5. [Readonly y ReadonlyArray](#readonly-y-readonlyarray)
6. [ReturnType y Parameters](#returntype-y-parameters)
7. [Extract y Exclude](#extract-y-exclude)
8. [NonNullable](#nonnullable)
9. [Awaited](#awaited)
10. [Combinaciones prácticas](#combinaciones-prácticas)
11. [Utility types en React](#utility-types-en-react)
12. [Ejercicios](#ejercicios)
13. [FAQ](#faq)
14. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

Los **utility types** son tipos genéricos que TypeScript incluye de forma nativa para transformar tipos existentes. En lugar de redefinir tipos manualmente, puedes derivar nuevos tipos a partir de los existentes. Esto promueve el principio DRY (Don't Repeat Yourself) en tu sistema de tipos.

---

## Partial y Required

### Partial<T>: todas las propiedades opcionales

```typescript
interface Usuario {
  id: number;
  nombre: string;
  email: string;
  activo: boolean;
}

// Partial<Usuario> hace que TODAS las propiedades sean opcionales
type UsuarioParcial = Partial<Usuario>;
// Equivale a:
// {
//   id?: number;
//   nombre?: string;
//   email?: string;
//   activo?: boolean;
// }

// Uso principal: funciones de actualización parcial
const actualizarUsuario = (id: number, datos: Partial<Usuario>): void => {
  // Solo envías los campos que quieres actualizar
  console.log(`Actualizando usuario ${id}`, datos);
};

actualizarUsuario(1, { nombre: "Ana María" });          // Solo nombre
actualizarUsuario(1, { email: "nuevo@test.com" });      // Solo email
actualizarUsuario(1, { nombre: "Ana", activo: false }); // Nombre + activo
```

### Required<T>: todas las propiedades requeridas

```typescript
interface ConfigOpcional {
  tema?: string;
  idioma?: string;
  notificaciones?: boolean;
  fontSize?: number;
}

// Required<ConfigOpcional> hace que TODAS sean requeridas
type ConfigCompleta = Required<ConfigOpcional>;
// {
//   tema: string;
//   idioma: string;
//   notificaciones: boolean;
//   fontSize: number;
// }

// Uso: asegurar que la configuración esté completa antes de usar
const inicializarApp = (config: Required<ConfigOpcional>): void => {
  console.log(`Tema: ${config.tema}, Idioma: ${config.idioma}`);
};

// Patrón: defaults + merge
const DEFAULTS: Required<ConfigOpcional> = {
  tema: "claro",
  idioma: "es",
  notificaciones: true,
  fontSize: 16,
};

const crearConfig = (parcial: ConfigOpcional): Required<ConfigOpcional> => {
  return { ...DEFAULTS, ...parcial };
};
```

### Implementación interna (para entender cómo funcionan)

```typescript
// Así implementa TypeScript Partial internamente:
type MiPartial<T> = {
  [K in keyof T]?: T[K]; // Mapped type: itera sobre las claves, añade ?
};

// Así implementa Required:
type MiRequired<T> = {
  [K in keyof T]-?: T[K]; // -? elimina el modificador opcional
};
```

---

## Pick y Omit

### Pick<T, K>: seleccionar propiedades

```typescript
interface Usuario {
  id: number;
  nombre: string;
  email: string;
  password: string;
  rol: "admin" | "user";
  createdAt: Date;
  updatedAt: Date;
}

// Pick: selecciona SOLO las propiedades indicadas
type UsuarioPublico = Pick<Usuario, "id" | "nombre" | "email">;
// { id: number; nombre: string; email: string }

// Uso: respuesta de API sin datos sensibles
const obtenerUsuarioPublico = (usuario: Usuario): UsuarioPublico => {
  return {
    id: usuario.id,
    nombre: usuario.nombre,
    email: usuario.email,
  };
};

// Pick para formularios: solo los campos editables
type FormularioUsuario = Pick<Usuario, "nombre" | "email">;
```

### Omit<T, K>: excluir propiedades

```typescript
// Omit: excluye las propiedades indicadas
type UsuarioSinPassword = Omit<Usuario, "password">;
// { id, nombre, email, rol, createdAt, updatedAt }

type UsuarioSinTimestamps = Omit<Usuario, "createdAt" | "updatedAt">;
// { id, nombre, email, password, rol }

// Uso muy común: crear sin ID (el ID lo genera el servidor)
type CrearUsuario = Omit<Usuario, "id" | "createdAt" | "updatedAt">;
// { nombre, email, password, rol }

const crearUsuario = async (datos: CrearUsuario): Promise<Usuario> => {
  const response = await fetch("/api/usuarios", {
    method: "POST",
    body: JSON.stringify(datos),
  });
  return response.json();
};
```

### Pick vs Omit: ¿cuándo usar cada uno?

| Situación | Usar | Razón |
|---|---|---|
| Quieres **pocas** propiedades de un tipo grande | `Pick` | Más explícito y seguro |
| Quieres **casi todas** excepto pocas | `Omit` | Más conciso |
| Crear datos (sin id, timestamps) | `Omit` | `Omit<T, "id" \| "createdAt">` |
| Datos públicos (pocas propiedades) | `Pick` | `Pick<T, "id" \| "nombre">` |

---

## Record

### Record<K, V>: crear objetos con claves y valores tipados

```typescript
// Record<Keys, ValueType>: mapea claves a un tipo de valor

// Record con union de strings como claves
type Rol = "admin" | "editor" | "viewer";

const permisos: Record<Rol, string[]> = {
  admin: ["crear", "leer", "actualizar", "eliminar"],
  editor: ["crear", "leer", "actualizar"],
  viewer: ["leer"],
};

// Record para diccionarios
type Traducciones = Record<string, string>;
const es: Traducciones = {
  hello: "hola",
  goodbye: "adiós",
};

// Record con enum-like keys
type EstadoPedido = "pendiente" | "enviado" | "entregado" | "cancelado";

interface ConfigEstado {
  color: string;
  icono: string;
  label: string;
}

const ESTADOS: Record<EstadoPedido, ConfigEstado> = {
  pendiente:  { color: "yellow", icono: "clock", label: "Pendiente" },
  enviado:    { color: "blue",   icono: "truck", label: "Enviado" },
  entregado:  { color: "green",  icono: "check", label: "Entregado" },
  cancelado:  { color: "red",    icono: "x",     label: "Cancelado" },
};

// TypeScript asegura que TODOS los estados tienen configuración
// Si añades un nuevo estado al union, TypeScript te avisará

// Record vs index signature
type DiccionarioA = Record<string, number>;          // Record
type DiccionarioB = { [key: string]: number };       // Index signature
// Son equivalentes, pero Record es más legible
```

---

## Readonly y ReadonlyArray

```typescript
// Readonly<T>: todas las propiedades son de solo lectura
interface Punto {
  x: number;
  y: number;
}

type PuntoInmutable = Readonly<Punto>;
// { readonly x: number; readonly y: number }

const origen: PuntoInmutable = { x: 0, y: 0 };
// origen.x = 5; // Error: Cannot assign to 'x' because it is a read-only property

// ReadonlyArray<T>: array de solo lectura
const numeros: ReadonlyArray<number> = [1, 2, 3, 4, 5];
// numeros.push(6);     // Error
// numeros[0] = 10;     // Error
// numeros.sort();      // Error

// Sintaxis alternativa
const nombres: readonly string[] = ["Ana", "Luis"];

// Uso en React: props que no deben mutarse
interface ListaProps {
  readonly items: ReadonlyArray<string>;
  // Equivalente a: readonly items: readonly string[];
}
```

---

## ReturnType y Parameters

### ReturnType<T>: obtener el tipo de retorno

```typescript
// ReturnType extrae el tipo de retorno de una función
const crearUsuario = () => ({
  id: 1,
  nombre: "Ana",
  email: "ana@test.com",
  activo: true,
});

type Usuario = ReturnType<typeof crearUsuario>;
// { id: number; nombre: string; email: string; activo: boolean }

// Útil cuando no tienes el tipo definido explícitamente
const fetchDatos = async (): Promise<{ usuarios: string[]; total: number }> => {
  return { usuarios: ["Ana"], total: 1 };
};

type DatosResponse = ReturnType<typeof fetchDatos>;
// Promise<{ usuarios: string[]; total: number }>

// Combinar con Awaited para quitar el Promise
type Datos = Awaited<ReturnType<typeof fetchDatos>>;
// { usuarios: string[]; total: number }
```

### Parameters<T>: obtener los tipos de parámetros

```typescript
const sumar = (a: number, b: number, c?: string): number => a + b;

type ParamsSumar = Parameters<typeof sumar>;
// [a: number, b: number, c?: string]

// Acceder a parámetros individuales
type PrimerParam = Parameters<typeof sumar>[0]; // number
type SegundoParam = Parameters<typeof sumar>[1]; // number

// Uso práctico: crear funciones wrapper que acepten los mismos parámetros
const sumarConLog = (...args: Parameters<typeof sumar>): ReturnType<typeof sumar> => {
  console.log("Sumando:", args);
  return sumar(...args);
};
```

---

## Extract y Exclude

### Exclude<T, U>: excluir tipos de un union

```typescript
type Colores = "rojo" | "verde" | "azul" | "amarillo" | "naranja";

// Excluir colores específicos del union
type ColoresFrios = Exclude<Colores, "rojo" | "amarillo" | "naranja">;
// "verde" | "azul"

// Excluir null y undefined
type MaybeString = string | null | undefined;
type DefiniteString = Exclude<MaybeString, null | undefined>;
// string

// Uso en React: excluir variantes de props
type Variante = "primaria" | "secundaria" | "ghost" | "danger" | "link";
type VarianteSolida = Exclude<Variante, "ghost" | "link">;
// "primaria" | "secundaria" | "danger"
```

### Extract<T, U>: extraer tipos de un union

```typescript
// Extract: lo opuesto a Exclude
type Colores = "rojo" | "verde" | "azul" | "amarillo" | "naranja";

type ColoresCalidos = Extract<Colores, "rojo" | "amarillo" | "naranja">;
// "rojo" | "amarillo" | "naranja"

// Extraer solo strings de un union mixto
type Mixto = string | number | boolean | null;
type SoloStrings = Extract<Mixto, string>;
// string

// Uso: extraer tipos de eventos
type EventoUI = "click" | "hover" | "focus" | "blur" | "scroll" | "resize";
type EventoMouse = Extract<EventoUI, "click" | "hover">;
// "click" | "hover"
```

---

## NonNullable

```typescript
// NonNullable<T>: elimina null y undefined del tipo
type MaybeUsuario = Usuario | null | undefined;
type UsuarioSeguro = NonNullable<MaybeUsuario>;
// Usuario

// Equivale a: Exclude<T, null | undefined>

// Uso en React: asegurar que un valor existe
const PanelUsuario = ({ usuario }: { usuario: Usuario | null }): JSX.Element => {
  if (!usuario) return <p>No hay usuario</p>;

  // Aquí usuario es NonNullable<typeof usuario> = Usuario
  return <h1>{usuario.nombre}</h1>;
};
```

---

## Awaited

```typescript
// Awaited<T>: desenvuelve el tipo de una Promise
type PromesaString = Promise<string>;
type Resultado = Awaited<PromesaString>;
// string

// Funciona con Promises anidadas
type PromesaAnidada = Promise<Promise<number>>;
type ResultadoAnidado = Awaited<PromesaAnidada>;
// number

// Combinar con ReturnType para obtener el tipo resuelto de una función async
const fetchUsuarios = async (): Promise<Usuario[]> => {
  const res = await fetch("/api/usuarios");
  return res.json();
};

type Usuarios = Awaited<ReturnType<typeof fetchUsuarios>>;
// Usuario[]
```

---

## Combinaciones prácticas

### Patrón CRUD completo

```typescript
// Tipo base
interface Producto {
  id: number;
  nombre: string;
  descripcion: string;
  precio: number;
  stock: number;
  categoria: string;
  imagenUrl: string;
  createdAt: Date;
  updatedAt: Date;
}

// Crear: sin id ni timestamps
type CrearProducto = Omit<Producto, "id" | "createdAt" | "updatedAt">;

// Actualizar: parcial, sin id ni timestamps
type ActualizarProducto = Partial<Omit<Producto, "id" | "createdAt" | "updatedAt">>;

// Listar: solo campos necesarios para la lista
type ProductoEnLista = Pick<Producto, "id" | "nombre" | "precio" | "imagenUrl">;

// Detalle: todo excepto campos internos
type ProductoDetalle = Omit<Producto, "createdAt" | "updatedAt">;

// Búsqueda: campos por los que se puede buscar
type FiltrosProducto = Partial<Pick<Producto, "nombre" | "categoria" | "precio">>;
```

### Componente con props derivadas

```typescript
// Tipo base del modelo
interface Articulo {
  id: number;
  titulo: string;
  contenido: string;
  autor: string;
  fecha: Date;
  tags: string[];
  publicado: boolean;
}

// Props del componente Card: solo los campos necesarios + callbacks
interface ArticuloCardProps extends Pick<Articulo, "id" | "titulo" | "autor" | "fecha"> {
  resumen: string; // Campo derivado, no existe en el modelo
  onClick?: (id: number) => void;
}

// Props del formulario: campos editables
type ArticuloFormProps = {
  initialValues?: Partial<Omit<Articulo, "id">>;
  onSubmit: (datos: Omit<Articulo, "id">) => void;
};
```

---

## Utility types en React

### Tabla de utility types más usados en React

| Utility Type | Uso en React |
|---|---|
| `Partial<Props>` | Actualización parcial de estado/formularios |
| `Required<Props>` | Asegurar que todas las props estén presentes |
| `Pick<Props, K>` | Seleccionar props específicas para sub-componentes |
| `Omit<Props, K>` | Excluir props (crear sin id, ocultar internas) |
| `Record<K, V>` | Mapas de configuración, lookups |
| `Readonly<Props>` | Props inmutables |
| `ReturnType<F>` | Inferir tipos de retorno de funciones/hooks |
| `Parameters<F>` | Inferir tipos de parámetros |
| `NonNullable<T>` | Eliminar null/undefined después de verificaciones |
| `Awaited<T>` | Tipo resuelto de Promises (datos de fetch) |

### Ejemplo integrado

```typescript
import { useState, useCallback } from "react";

// Modelo
interface Tarea {
  id: number;
  titulo: string;
  descripcion: string;
  completada: boolean;
  prioridad: "alta" | "media" | "baja";
  createdAt: Date;
}

// Tipos derivados con utility types
type CrearTarea = Omit<Tarea, "id" | "createdAt" | "completada">;
type ActualizarTarea = Partial<Pick<Tarea, "titulo" | "descripcion" | "prioridad">>;
type FiltrosTarea = Partial<Pick<Tarea, "completada" | "prioridad">>;

// Hook que usa los tipos derivados
const useTareas = () => {
  const [tareas, setTareas] = useState<Tarea[]>([]);
  const [filtros, setFiltros] = useState<FiltrosTarea>({});

  const agregar = useCallback((datos: CrearTarea) => {
    const nueva: Tarea = {
      ...datos,
      id: Date.now(),
      completada: false,
      createdAt: new Date(),
    };
    setTareas((prev) => [...prev, nueva]);
  }, []);

  const actualizar = useCallback((id: number, datos: ActualizarTarea) => {
    setTareas((prev) =>
      prev.map((t) => (t.id === id ? { ...t, ...datos } : t))
    );
  }, []);

  const tareasFiltradas = tareas.filter((t) => {
    if (filtros.completada !== undefined && t.completada !== filtros.completada) return false;
    if (filtros.prioridad && t.prioridad !== filtros.prioridad) return false;
    return true;
  });

  return { tareas: tareasFiltradas, agregar, actualizar, setFiltros };
};
```

---

## Ejercicios

### Ejercicio 1: Derivar tipos

Dado el tipo `Empleado`, crea los tipos derivados indicados:

```typescript
interface Empleado {
  id: number;
  nombre: string;
  email: string;
  departamento: string;
  salario: number;
  fechaIngreso: Date;
  activo: boolean;
}

// 1. EmpleadoCrear: para crear (sin id ni fechaIngreso)
// 2. EmpleadoActualizar: parcial, sin id
// 3. EmpleadoListado: solo id, nombre, departamento
// 4. EmpleadoPublico: sin salario
// 5. FiltrosEmpleado: parcial de departamento y activo
```

### Ejercicio 2: Record con estados

Crea un `Record` que mapee estados de carga a configuración visual:

```typescript
type EstadoCarga = "idle" | "loading" | "success" | "error";
// Crea: Record<EstadoCarga, { mensaje: string; color: string; icono: string }>
```

### Ejercicio 3: ReturnType y Awaited

Dada esta función, extrae el tipo de retorno resuelto:

```typescript
const fetchProductos = async (categoria: string): Promise<{
  productos: Array<{ id: number; nombre: string; precio: number }>;
  total: number;
  pagina: number;
}> => { /* ... */ };

// Extrae: el tipo del objeto { productos, total, pagina }
// Extrae: el tipo de un producto individual
```

### Ejercicio 4: Combinaciones

Crea un sistema de tipos para un formulario de registro:
1. Tipo completo del usuario
2. Tipo para el formulario (sin id, sin timestamps, con confirmPassword)
3. Tipo para validación (Record de campos a mensajes de error)
4. Tipo para el estado del formulario (datos + errores + submitting)

---

## FAQ

**¿Los utility types generan código JavaScript?**
No. Se eliminan completamente en compilación. Son solo para verificación estática.

**¿Puedo crear mis propios utility types?**
Sí. Los utility types son simplemente mapped types y conditional types. Puedes crear los tuyos propios.

**¿Pick o Omit?**
Usa `Pick` cuando quieres pocas propiedades de un tipo grande. Usa `Omit` cuando quieres casi todas excepto algunas.

**¿Partial hace deep partial?**
No. `Partial` solo hace opcionales las propiedades de primer nivel. Para deep partial, necesitas crear tu propio tipo recursivo o usar una librería como `ts-toolbelt`.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "Partial hace todo nullable" | `Partial` añade `undefined` (opcional), no `null` |
| "Record es un array" | `Record<K, V>` crea un **objeto** con claves de tipo K y valores de tipo V |
| "ReturnType funciona con cualquier valor" | `ReturnType` requiere un **tipo función**; para valores usa `typeof` primero |
| "Pick y Omit crean nuevos objetos en runtime" | Son transformaciones de **tipos**, no de valores. No generan código |
| "Readonly previene toda mutación" | `Readonly` es **superficial**: las propiedades anidadas siguen siendo mutables |

---

## Checklist de comprensión

- [ ] Sé usar Partial y Required para modificar la opcionalidad
- [ ] Puedo usar Pick y Omit para seleccionar/excluir propiedades
- [ ] Uso Record para crear tipos de objetos con claves tipadas
- [ ] Puedo extraer tipos con ReturnType, Parameters y Awaited
- [ ] Sé la diferencia entre Extract y Exclude
- [ ] Puedo combinar utility types para patrones CRUD
- [ ] Aplico utility types en props de componentes React

---

> **Anterior:** [03 - Genéricos](./03-generics.md) | **Siguiente:** [05 - Tipos avanzados](./05-tipos-avanzados.md)
