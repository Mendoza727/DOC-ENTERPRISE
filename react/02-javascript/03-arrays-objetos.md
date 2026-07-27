# 03 - Arrays y Objetos

## Tabla de contenidos

1. [Introducción](#introducción)
2. [Métodos de arrays inmutables](#métodos-de-arrays-inmutables)
3. [map()](#map)
4. [filter()](#filter)
5. [reduce()](#reduce)
6. [find() y findIndex()](#find-y-findindex)
7. [some() y every()](#some-y-every)
8. [sort() y toSorted()](#sort-y-tosorted)
9. [flat() y flatMap()](#flat-y-flatmap)
10. [Métodos de Object](#métodos-de-object)
11. [Inmutabilidad en React](#inmutabilidad-en-react)
12. [Patrones de actualización de estado](#patrones-de-actualización-de-estado)
13. [Ejercicios](#ejercicios)
14. [FAQ](#faq)
15. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

Los arrays y objetos son las estructuras de datos fundamentales en React. Renderizar listas, filtrar datos, transformar respuestas de APIs y actualizar estado inmutablemente son operaciones que harás cientos de veces. Este documento cubre todos los métodos que necesitas dominar.

---

## Métodos de arrays inmutables

### Clasificación: mutables vs inmutables

| Método | Retorna | ¿Muta el original? | Uso en React |
|---|---|---|---|
| `map()` | Nuevo array | No | Renderizar listas |
| `filter()` | Nuevo array | No | Filtrar datos |
| `reduce()` | Valor acumulado | No | Transformar datos |
| `find()` | Elemento o undefined | No | Buscar un elemento |
| `findIndex()` | Índice o -1 | No | Buscar posición |
| `some()` | boolean | No | Verificar condición |
| `every()` | boolean | No | Verificar todos |
| `slice()` | Nuevo array | No | Extraer porción |
| `concat()` | Nuevo array | No | Unir arrays |
| `flat()` | Nuevo array | No | Aplanar arrays |
| `flatMap()` | Nuevo array | No | Map + flat |
| `toSorted()` | Nuevo array | No | Ordenar (ES2023) |
| `toReversed()` | Nuevo array | No | Invertir (ES2023) |
| `toSpliced()` | Nuevo array | No | Splice inmutable (ES2023) |
| `with()` | Nuevo array | No | Reemplazar por índice (ES2023) |
| --- | --- | --- | --- |
| `push()` | length | **Sí** | **Evitar en React** |
| `pop()` | Elemento | **Sí** | **Evitar en React** |
| `splice()` | Array eliminados | **Sí** | **Evitar en React** |
| `sort()` | Mismo array | **Sí** | **Evitar en React** |
| `reverse()` | Mismo array | **Sí** | **Evitar en React** |

---

## map()

Crea un **nuevo array** transformando cada elemento del original.

```typescript
// Sintaxis: array.map((elemento, índice, arrayOriginal) => nuevoElemento)

const numeros = [1, 2, 3, 4, 5];

// Transformación simple
const dobles = numeros.map((n) => n * 2);
// [2, 4, 6, 8, 10]

// Transformar objetos
interface UsuarioAPI {
  id: number;
  first_name: string;
  last_name: string;
  email: string;
}

interface Usuario {
  id: number;
  nombreCompleto: string;
  email: string;
}

const usuariosAPI: UsuarioAPI[] = [
  { id: 1, first_name: "Ana", last_name: "García", email: "ana@test.com" },
  { id: 2, first_name: "Luis", last_name: "Pérez", email: "luis@test.com" },
];

// Mapear de formato API a formato de la aplicación
const usuarios: Usuario[] = usuariosAPI.map((u) => ({
  id: u.id,
  nombreCompleto: `${u.first_name} ${u.last_name}`,
  email: u.email,
}));
```

### map() en React: renderizado de listas

```typescript
interface Producto {
  id: number;
  nombre: string;
  precio: number;
  enStock: boolean;
}

const ListaProductos = ({ productos }: { productos: Producto[] }): JSX.Element => {
  return (
    <ul>
      {/* map() transforma cada producto en un elemento JSX */}
      {productos.map((producto) => (
        <li key={producto.id} className={producto.enStock ? "" : "agotado"}>
          <strong>{producto.nombre}</strong>
          <span>${producto.precio.toFixed(2)}</span>
          {!producto.enStock && <span className="badge">Agotado</span>}
        </li>
      ))}
    </ul>
  );
};
```

---

## filter()

Crea un **nuevo array** con los elementos que cumplen una condición.

```typescript
// Sintaxis: array.filter((elemento, índice) => booleano)

const numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Filtrar pares
const pares = numeros.filter((n) => n % 2 === 0);
// [2, 4, 6, 8, 10]

// Filtrar mayores a 5
const mayores = numeros.filter((n) => n > 5);
// [6, 7, 8, 9, 10]

// Filtrar objetos
interface Tarea {
  id: number;
  titulo: string;
  completada: boolean;
  prioridad: "alta" | "media" | "baja";
}

const tareas: Tarea[] = [
  { id: 1, titulo: "Aprender React", completada: true, prioridad: "alta" },
  { id: 2, titulo: "Aprender TypeScript", completada: false, prioridad: "alta" },
  { id: 3, titulo: "Hacer ejercicio", completada: false, prioridad: "baja" },
];

// Tareas pendientes de alta prioridad
const urgentes = tareas.filter((t) => !t.completada && t.prioridad === "alta");
// [{ id: 2, titulo: "Aprender TypeScript", ... }]
```

### filter() en React: filtrar antes de renderizar

```typescript
const ListaTareas = ({ tareas }: { tareas: Tarea[] }): JSX.Element => {
  const [filtro, setFiltro] = useState<"todas" | "pendientes" | "completadas">("todas");

  // Filtrar las tareas según el filtro seleccionado
  const tareasFiltradas = tareas.filter((tarea) => {
    if (filtro === "pendientes") return !tarea.completada;
    if (filtro === "completadas") return tarea.completada;
    return true; // "todas"
  });

  return (
    <div>
      <div>
        <button onClick={() => setFiltro("todas")}>Todas</button>
        <button onClick={() => setFiltro("pendientes")}>Pendientes</button>
        <button onClick={() => setFiltro("completadas")}>Completadas</button>
      </div>
      <ul>
        {tareasFiltradas.map((tarea) => (
          <li key={tarea.id}>{tarea.titulo}</li>
        ))}
      </ul>
    </div>
  );
};
```

### Encadenar map() y filter()

```typescript
// Patrón muy común: filtrar y luego transformar
const productosEnOferta = productos
  .filter((p) => p.enStock && p.precio > 20)    // Filtrar
  .map((p) => ({                                 // Transformar
    ...p,
    precioConDescuento: p.precio * 0.9,
  }))
  .sort((a, b) => a.precioConDescuento - b.precioConDescuento); // Ordenar
```

---

## reduce()

Acumula los elementos de un array en un **único valor** (número, string, objeto, array, etc.).

```typescript
// Sintaxis: array.reduce((acumulador, elemento, índice, array) => nuevoAcumulador, valorInicial)

const numeros = [1, 2, 3, 4, 5];

// Sumar todos los elementos
const suma = numeros.reduce((acc, n) => acc + n, 0);
// 15

// Contar ocurrencias
const frutas = ["manzana", "banana", "manzana", "naranja", "banana", "manzana"];
const conteo = frutas.reduce<Record<string, number>>((acc, fruta) => {
  acc[fruta] = (acc[fruta] ?? 0) + 1;
  return acc;
}, {});
// { manzana: 3, banana: 2, naranja: 1 }

// Agrupar por propiedad
interface Producto {
  id: number;
  nombre: string;
  categoria: string;
  precio: number;
}

const productos: Producto[] = [
  { id: 1, nombre: "Laptop", categoria: "electrónica", precio: 999 },
  { id: 2, nombre: "Camiseta", categoria: "ropa", precio: 29 },
  { id: 3, nombre: "Teléfono", categoria: "electrónica", precio: 699 },
  { id: 4, nombre: "Pantalón", categoria: "ropa", precio: 49 },
];

const porCategoria = productos.reduce<Record<string, Producto[]>>((acc, prod) => {
  const categoria = prod.categoria;
  if (!acc[categoria]) {
    acc[categoria] = [];
  }
  acc[categoria].push(prod);
  return acc;
}, {});
// { electrónica: [{...}, {...}], ropa: [{...}, {...}] }
```

### Alternativa moderna a reduce para agrupación: Object.groupBy (ES2024)

```typescript
// Object.groupBy es más legible que reduce para agrupaciones
const porCategoria = Object.groupBy(productos, (prod) => prod.categoria);
// { electrónica: [{...}, {...}], ropa: [{...}, {...}] }
```

### reduce() en React

```typescript
// Calcular totales en un carrito de compras
interface ItemCarrito {
  id: number;
  nombre: string;
  precio: number;
  cantidad: number;
}

const ResumenCarrito = ({ items }: { items: ItemCarrito[] }): JSX.Element => {
  // Calcular el total usando reduce
  const total = items.reduce((acc, item) => acc + item.precio * item.cantidad, 0);
  const totalItems = items.reduce((acc, item) => acc + item.cantidad, 0);

  return (
    <div>
      <p>Artículos: {totalItems}</p>
      <p>Total: ${total.toFixed(2)}</p>
    </div>
  );
};
```

---

## find() y findIndex()

```typescript
// find(): retorna el PRIMER elemento que cumple la condición (o undefined)
// findIndex(): retorna el ÍNDICE del primer elemento (o -1)

interface Usuario {
  id: number;
  nombre: string;
  email: string;
  activo: boolean;
}

const usuarios: Usuario[] = [
  { id: 1, nombre: "Ana", email: "ana@test.com", activo: true },
  { id: 2, nombre: "Luis", email: "luis@test.com", activo: false },
  { id: 3, nombre: "María", email: "maria@test.com", activo: true },
];

// Encontrar un usuario por ID
const usuario = usuarios.find((u) => u.id === 2);
// { id: 2, nombre: "Luis", ... }

// Encontrar el índice
const indice = usuarios.findIndex((u) => u.id === 2);
// 1

// Si no existe
const noExiste = usuarios.find((u) => u.id === 99);
// undefined

// Uso en React: buscar un elemento para editarlo
const UsuarioDetalle = ({ id }: { id: number }): JSX.Element => {
  const [usuarios, setUsuarios] = useState<Usuario[]>([]);
  const usuario = usuarios.find((u) => u.id === id);

  if (!usuario) {
    return <p>Usuario no encontrado</p>;
  }

  return <h1>{usuario.nombre}</h1>;
};
```

---

## some() y every()

```typescript
// some(): ¿ALGÚN elemento cumple la condición? → boolean
// every(): ¿TODOS los elementos cumplen la condición? → boolean

const numeros = [1, 2, 3, 4, 5];

const hayPares = numeros.some((n) => n % 2 === 0);     // true
const todosPares = numeros.every((n) => n % 2 === 0);   // false
const todosPositivos = numeros.every((n) => n > 0);      // true

// Uso en React: validación de formularios
interface CampoFormulario {
  nombre: string;
  valor: string;
  requerido: boolean;
  valido: boolean;
}

const FormularioValidado = (): JSX.Element => {
  const [campos, setCampos] = useState<CampoFormulario[]>([
    { nombre: "email", valor: "", requerido: true, valido: false },
    { nombre: "nombre", valor: "", requerido: true, valido: false },
    { nombre: "telefono", valor: "", requerido: false, valido: true },
  ]);

  // ¿Todos los campos requeridos son válidos?
  const formularioValido = campos
    .filter((c) => c.requerido)
    .every((c) => c.valido);

  // ¿Hay algún campo con error?
  const hayErrores = campos.some((c) => c.requerido && !c.valido);

  return (
    <form>
      {/* ... campos del formulario ... */}
      <button disabled={!formularioValido}>Enviar</button>
      {hayErrores && <p className="error">Corrige los errores antes de enviar</p>}
    </form>
  );
};
```

---

## sort() y toSorted()

### sort() muta el array original (evitar en React)

```typescript
const numeros = [3, 1, 4, 1, 5, 9, 2, 6];

// PELIGRO: sort() MUTA el array original
numeros.sort((a, b) => a - b); // [1, 1, 2, 3, 4, 5, 6, 9]
// numeros ahora está modificado
```

### toSorted() no muta (ES2023, recomendado)

```typescript
const numeros = [3, 1, 4, 1, 5, 9, 2, 6];

// toSorted() retorna un NUEVO array (inmutable)
const ordenados = numeros.toSorted((a, b) => a - b);
// numeros sigue siendo [3, 1, 4, 1, 5, 9, 2, 6]
// ordenados es [1, 1, 2, 3, 4, 5, 6, 9]

// Alternativa si toSorted no está disponible:
const ordenados2 = [...numeros].sort((a, b) => a - b);
```

### Ordenar objetos

```typescript
interface Producto {
  nombre: string;
  precio: number;
  fecha: string;
}

const productos: Producto[] = [
  { nombre: "C", precio: 30, fecha: "2024-03-01" },
  { nombre: "A", precio: 10, fecha: "2024-01-15" },
  { nombre: "B", precio: 20, fecha: "2024-02-20" },
];

// Ordenar por precio ascendente
const porPrecio = productos.toSorted((a, b) => a.precio - b.precio);

// Ordenar por nombre alfabético
const porNombre = productos.toSorted((a, b) => a.nombre.localeCompare(b.nombre));

// Ordenar por fecha descendente (más reciente primero)
const porFecha = productos.toSorted(
  (a, b) => new Date(b.fecha).getTime() - new Date(a.fecha).getTime()
);
```

---

## flat() y flatMap()

```typescript
// flat(): aplana arrays anidados
const anidado = [1, [2, 3], [4, [5, 6]]];
const plano1 = anidado.flat();     // [1, 2, 3, 4, [5, 6]] — profundidad 1
const plano2 = anidado.flat(2);    // [1, 2, 3, 4, 5, 6] — profundidad 2
const planoMax = anidado.flat(Infinity); // [1, 2, 3, 4, 5, 6] — todo

// flatMap(): equivale a map() seguido de flat(1)
const frases = ["Hola mundo", "React es genial"];
const palabras = frases.flatMap((frase) => frase.split(" "));
// ["Hola", "mundo", "React", "es", "genial"]

// Uso práctico: expandir datos
interface Pedido {
  id: number;
  productos: string[];
}

const pedidos: Pedido[] = [
  { id: 1, productos: ["React", "TypeScript"] },
  { id: 2, productos: ["Next.js"] },
];

const todosLosProductos = pedidos.flatMap((p) => p.productos);
// ["React", "TypeScript", "Next.js"]
```

---

## Métodos de Object

```typescript
interface Config {
  tema: string;
  idioma: string;
  notificaciones: boolean;
}

const config: Config = {
  tema: "oscuro",
  idioma: "es",
  notificaciones: true,
};

// Object.keys(): array de claves
const claves = Object.keys(config);
// ["tema", "idioma", "notificaciones"]

// Object.values(): array de valores
const valores = Object.values(config);
// ["oscuro", "es", true]

// Object.entries(): array de pares [clave, valor]
const entradas = Object.entries(config);
// [["tema", "oscuro"], ["idioma", "es"], ["notificaciones", true]]

// Object.fromEntries(): inverso de entries (crea objeto desde pares)
const pares: [string, string][] = [["a", "1"], ["b", "2"]];
const objeto = Object.fromEntries(pares);
// { a: "1", b: "2" }

// Object.assign(): copiar/combinar objetos (alternativa a spread)
const copia = Object.assign({}, config, { tema: "claro" });

// Object.freeze(): hacer un objeto inmutable (superficial)
const constante = Object.freeze({ PI: 3.14159, E: 2.71828 });
// constante.PI = 3; // Error en strict mode

// Object.hasOwn() (ES2022): verificar si tiene propiedad propia
Object.hasOwn(config, "tema"); // true
Object.hasOwn(config, "color"); // false
```

### Object.entries() en React: renderizar objetos como listas

```typescript
const Configuracion = ({ config }: { config: Record<string, string> }): JSX.Element => {
  return (
    <table>
      <thead>
        <tr><th>Opción</th><th>Valor</th></tr>
      </thead>
      <tbody>
        {/* Object.entries convierte el objeto en un array iterable */}
        {Object.entries(config).map(([clave, valor]) => (
          <tr key={clave}>
            <td>{clave}</td>
            <td>{valor}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
};
```

---

## Inmutabilidad en React

### ¿Por qué es importante?

React detecta cambios en el estado comparando **referencias** (no valores profundos). Si mutas un objeto/array directamente, React no detecta el cambio y no re-renderiza.

```mermaid
flowchart TD
    A["setEstado(nuevoObjeto)"] --> B{¿Es la misma referencia?}
    B -->|"Sí (mutación)"| C["React NO re-renderiza"]
    B -->|"No (nuevo objeto)"| D["React SÍ re-renderiza"]

    style C fill:#e74c3c,color:#fff
    style D fill:#2ecc71,color:#fff
```

```typescript
// INCORRECTO: mutar el estado directamente
const [usuarios, setUsuarios] = useState([{ id: 1, nombre: "Ana" }]);

const agregarMal = (): void => {
  usuarios.push({ id: 2, nombre: "Luis" }); // MUTACIÓN
  setUsuarios(usuarios); // Misma referencia → React NO re-renderiza
};

// CORRECTO: crear un nuevo array
const agregarBien = (): void => {
  setUsuarios((prev) => [...prev, { id: 2, nombre: "Luis" }]); // Nueva referencia
};
```

---

## Patrones de actualización de estado

### Actualizar arrays en el estado

```typescript
interface Todo {
  id: number;
  texto: string;
  completada: boolean;
}

const [todos, setTodos] = useState<Todo[]>([]);

// AGREGAR un elemento
const agregar = (nuevoTodo: Todo): void => {
  setTodos((prev) => [...prev, nuevoTodo]);
};

// ELIMINAR un elemento por ID
const eliminar = (id: number): void => {
  setTodos((prev) => prev.filter((todo) => todo.id !== id));
};

// ACTUALIZAR un elemento específico
const toggleCompletar = (id: number): void => {
  setTodos((prev) =>
    prev.map((todo) =>
      todo.id === id ? { ...todo, completada: !todo.completada } : todo
    )
  );
};

// REEMPLAZAR un elemento en una posición específica (ES2023)
const reemplazar = (id: number, nuevoTodo: Todo): void => {
  setTodos((prev) => {
    const index = prev.findIndex((t) => t.id === id);
    return index === -1 ? prev : prev.with(index, nuevoTodo);
  });
};

// INSERTAR en una posición específica
const insertarEn = (indice: number, nuevoTodo: Todo): void => {
  setTodos((prev) => [
    ...prev.slice(0, indice),
    nuevoTodo,
    ...prev.slice(indice),
  ]);
};

// MOVER un elemento (reordenar)
const mover = (fromIndex: number, toIndex: number): void => {
  setTodos((prev) => {
    const copia = [...prev];
    const [elemento] = copia.splice(fromIndex, 1);
    copia.splice(toIndex, 0, elemento);
    return copia;
  });
};
```

### Actualizar objetos anidados en el estado

```typescript
interface Perfil {
  nombre: string;
  direccion: {
    calle: string;
    ciudad: string;
    pais: string;
  };
  preferencias: {
    tema: string;
    idioma: string;
  };
}

const [perfil, setPerfil] = useState<Perfil>({
  nombre: "Ana",
  direccion: { calle: "Gran Vía 1", ciudad: "Madrid", pais: "España" },
  preferencias: { tema: "claro", idioma: "es" },
});

// Actualizar propiedad de primer nivel
const cambiarNombre = (nombre: string): void => {
  setPerfil((prev) => ({ ...prev, nombre }));
};

// Actualizar propiedad anidada
const cambiarCiudad = (ciudad: string): void => {
  setPerfil((prev) => ({
    ...prev,
    direccion: { ...prev.direccion, ciudad },
  }));
};

// Actualizar múltiples propiedades anidadas
const cambiarPreferencias = (nuevas: Partial<Perfil["preferencias"]>): void => {
  setPerfil((prev) => ({
    ...prev,
    preferencias: { ...prev.preferencias, ...nuevas },
  }));
};
```

---

## Ejercicios

### Ejercicio 1: Transformar datos de API

Dado un array de datos de API, transforma y filtra:

```typescript
const datosAPI = [
  { user_id: 1, full_name: "Ana García", is_active: true, join_date: "2023-01-15" },
  { user_id: 2, full_name: "Luis Pérez", is_active: false, join_date: "2022-06-20" },
  { user_id: 3, full_name: "María López", is_active: true, join_date: "2024-03-01" },
  { user_id: 4, full_name: "Carlos Ruiz", is_active: true, join_date: "2023-11-10" },
];

// 1. Filtra solo los usuarios activos
// 2. Transforma a formato { id, nombre, fechaIngreso: Date }
// 3. Ordena por fecha de ingreso (más reciente primero)
// 4. Retorna solo el nombre y la antigüedad en días
```

### Ejercicio 2: Reduce avanzado

Implementa estas funciones usando `reduce()`:

```typescript
// 1. Calcular el promedio de un array de números
// 2. Aplanar un array de arrays (sin usar flat)
// 3. Agrupar un array de objetos por una propiedad
// 4. Crear un pipe de funciones
```

### Ejercicio 3: CRUD de estado

Crea un componente `ListaCompras` con estas operaciones (todas inmutables):
1. Agregar item con nombre y cantidad
2. Eliminar item por id
3. Marcar item como comprado/no comprado
4. Actualizar la cantidad de un item
5. Filtrar por estado (todos, pendientes, comprados)

### Ejercicio 4: Object methods

Dado un objeto de configuración, crea una función que lo convierta en query string:

```typescript
const params = { busqueda: "react", pagina: 1, orden: "asc", activo: true };
// Resultado esperado: "busqueda=react&pagina=1&orden=asc&activo=true"
```

---

## FAQ

**¿Por qué no puedo usar .push() en React?**
`.push()` muta el array original. React compara referencias para detectar cambios. Si mutas y pasas la misma referencia, React no re-renderiza. Usa `[...prev, nuevoElemento]`.

**¿Cuándo uso reduce() vs un bucle for?**
`reduce()` es ideal para transformar un array en un único valor. Si la lógica es muy compleja, un `for` puede ser más legible. Prioriza la legibilidad.

**¿structuredClone() vs spread para copias?**
`spread` hace copia **superficial** (shallow). `structuredClone()` hace copia **profunda** (deep). Usa `structuredClone` cuando necesites clonar objetos con anidamiento profundo.

**¿Qué es Object.groupBy()?**
Es un método de ES2024 que agrupa elementos de un array por una clave, reemplazando el patrón de `reduce` para agrupaciones.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "sort() retorna un nuevo array" | `sort()` **muta** el array original y lo retorna. Usa `toSorted()` o `[...arr].sort()` |
| "Puedo mutar el estado directamente en React" | React requiere **nuevas referencias** para detectar cambios. Siempre crear nuevos objetos/arrays |
| "map() y forEach() son lo mismo" | `map()` **retorna** un nuevo array; `forEach()` retorna `undefined` |
| "reduce() es solo para sumar números" | `reduce()` puede retornar **cualquier tipo**: objetos, arrays, strings, etc. |
| "Object.keys() retorna las keys en orden de inserción" | Para claves numéricas, se ordenan numéricamente primero; luego strings en orden de inserción |

---

## Checklist de comprensión

- [ ] Distingo métodos mutables (push, sort) de inmutables (map, filter, toSorted)
- [ ] Puedo usar map() para renderizar listas en React con keys correctas
- [ ] Puedo encadenar filter().map() para procesar datos
- [ ] Sé usar reduce() para transformar arrays en objetos, números o strings
- [ ] Conozco find(), some(), every() y cuándo usarlos
- [ ] Puedo actualizar estado de arrays y objetos anidados sin mutar
- [ ] Conozco Object.keys(), Object.values(), Object.entries()
- [ ] Entiendo por qué la inmutabilidad es fundamental en React

---

> **Anterior:** [02 - Funciones](./02-funciones.md) | **Siguiente:** [04 - Async](./04-async.md)
