# 04 - Asincronía en JavaScript

## Tabla de contenidos

1. [Introducción](#introducción)
2. [El Event Loop](#el-event-loop)
3. [Callbacks y Callback Hell](#callbacks-y-callback-hell)
4. [Promises](#promises)
5. [async/await](#asyncawait)
6. [Manejo de errores](#manejo-de-errores)
7. [Promise.all, Promise.allSettled, Promise.race, Promise.any](#métodos-estáticos-de-promise)
8. [Fetch API](#fetch-api)
9. [AbortController](#abortcontroller)
10. [Patrones asíncronos en React](#patrones-asíncronos-en-react)
11. [Ejercicios](#ejercicios)
12. [FAQ](#faq)
13. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

JavaScript es un lenguaje **single-threaded** (un solo hilo de ejecución), pero puede manejar operaciones asíncronas gracias al **Event Loop**. En React, la asincronía es fundamental para obtener datos de APIs, gestionar temporizadores y manejar interacciones complejas.

---

## El Event Loop

El Event Loop es el mecanismo que permite a JavaScript ejecutar código asíncrono sin bloquear el hilo principal.

```mermaid
flowchart TD
    A["Call Stack<br/>(Pila de ejecución)"] --> B{¿Está vacía?}
    B -->|No| A
    B -->|Sí| C["Microtask Queue<br/>(Promises, queueMicrotask)"]
    C --> D{¿Hay microtasks?}
    D -->|Sí| E["Ejecutar TODAS las microtasks"]
    E --> B
    D -->|No| F["Macrotask Queue<br/>(setTimeout, setInterval, I/O)"]
    F --> G{¿Hay macrotasks?}
    G -->|Sí| H["Ejecutar UNA macrotask"]
    H --> B
    G -->|No| I["Esperar..."]
    I --> B

    style A fill:#e74c3c,color:#fff
    style C fill:#3498db,color:#fff
    style F fill:#f39c12,color:#fff
```

### Orden de ejecución

```typescript
console.log("1 - Síncrono"); // 1. Call Stack

setTimeout(() => {
  console.log("2 - Macrotask (setTimeout)"); // 4. Macrotask Queue
}, 0);

Promise.resolve().then(() => {
  console.log("3 - Microtask (Promise)"); // 3. Microtask Queue
});

console.log("4 - Síncrono"); // 2. Call Stack

// Orden de salida:
// "1 - Síncrono"
// "4 - Síncrono"
// "3 - Microtask (Promise)"
// "2 - Macrotask (setTimeout)"
```

### Prioridad de las colas

| Cola | Ejemplos | Prioridad |
|---|---|---|
| **Call Stack** | Código síncrono | Se ejecuta primero |
| **Microtask Queue** | Promises, `queueMicrotask()`, `MutationObserver` | Se ejecutan TODAS antes de cualquier macrotask |
| **Macrotask Queue** | `setTimeout`, `setInterval`, I/O, eventos del DOM | Se ejecuta UNA por iteración del Event Loop |

---

## Callbacks y Callback Hell

### Callbacks simples

```typescript
// Un callback es una función pasada a otra función para ejecutarse después
const obtenerDatos = (
  url: string,
  onExito: (datos: unknown) => void,
  onError: (error: Error) => void
): void => {
  fetch(url)
    .then((res) => res.json())
    .then(onExito)
    .catch(onError);
};

obtenerDatos(
  "/api/usuarios",
  (datos) => console.log("Datos:", datos),
  (error) => console.error("Error:", error)
);
```

### Callback Hell (Pyramid of Doom)

```typescript
// El problema de los callbacks anidados: ilegible e inmantenible
obtenerUsuario(id, (usuario) => {
  obtenerPedidos(usuario.id, (pedidos) => {
    obtenerDetalles(pedidos[0].id, (detalles) => {
      obtenerProducto(detalles.productoId, (producto) => {
        console.log(producto); // 4 niveles de anidamiento
      }, handleError);
    }, handleError);
  }, handleError);
}, handleError);
```

Las **Promises** y **async/await** solucionan este problema.

---

## Promises

Una **Promise** es un objeto que representa el resultado eventual de una operación asíncrona.

### Estados de una Promise

```mermaid
stateDiagram-v2
    [*] --> Pending: Creación
    Pending --> Fulfilled: resolve(valor)
    Pending --> Rejected: reject(error)
    Fulfilled --> [*]
    Rejected --> [*]

    note right of Pending: Estado inicial
    note right of Fulfilled: Operación exitosa
    note right of Rejected: Operación fallida
```

### Crear y consumir Promises

```typescript
// Crear una Promise
const esperar = (ms: number): Promise<string> => {
  return new Promise((resolve, reject) => {
    if (ms < 0) {
      reject(new Error("El tiempo no puede ser negativo"));
      return;
    }
    setTimeout(() => {
      resolve(`Esperé ${ms}ms`);
    }, ms);
  });
};

// Consumir con .then() / .catch() / .finally()
esperar(1000)
  .then((mensaje) => {
    console.log(mensaje); // "Esperé 1000ms"
    return mensaje.toUpperCase(); // Se puede encadenar
  })
  .then((mayusculas) => {
    console.log(mayusculas); // "ESPERÉ 1000MS"
  })
  .catch((error) => {
    console.error("Error:", error.message);
  })
  .finally(() => {
    console.log("Siempre se ejecuta (como finally en try/catch)");
  });
```

### Encadenar Promises (solución al callback hell)

```typescript
// El callback hell de arriba, pero con Promises encadenadas
obtenerUsuario(id)
  .then((usuario) => obtenerPedidos(usuario.id))
  .then((pedidos) => obtenerDetalles(pedidos[0].id))
  .then((detalles) => obtenerProducto(detalles.productoId))
  .then((producto) => console.log(producto))
  .catch((error) => console.error(error)); // Un solo catch para todos
```

---

## async/await

`async/await` es **azúcar sintáctica** sobre Promises que permite escribir código asíncrono con aspecto síncrono.

### Sintaxis básica

```typescript
// La palabra 'async' hace que la función retorne una Promise automáticamente
// La palabra 'await' pausa la ejecución hasta que la Promise se resuelva

const obtenerUsuario = async (id: number): Promise<Usuario> => {
  // await pausa aquí hasta que fetch se resuelva
  const response = await fetch(`/api/usuarios/${id}`);

  // Verificar si la respuesta es correcta
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${response.statusText}`);
  }

  // await pausa aquí hasta que .json() se resuelva
  const usuario: Usuario = await response.json();
  return usuario;
};

// Llamar a la función async
const usuario = await obtenerUsuario(1);
console.log(usuario.nombre);
```

### El callback hell resuelto con async/await

```typescript
// Limpio, legible, mantenible
const obtenerProductoCompleto = async (id: number): Promise<Producto> => {
  const usuario = await obtenerUsuario(id);
  const pedidos = await obtenerPedidos(usuario.id);
  const detalles = await obtenerDetalles(pedidos[0].id);
  const producto = await obtenerProducto(detalles.productoId);
  return producto;
};
```

### Ejecución secuencial vs paralela

```typescript
// SECUENCIAL: cada await espera al anterior (lento si son independientes)
const obtenerDatosSecuencial = async (): Promise<void> => {
  const usuarios = await fetch("/api/usuarios").then((r) => r.json());   // 500ms
  const productos = await fetch("/api/productos").then((r) => r.json()); // 500ms
  const pedidos = await fetch("/api/pedidos").then((r) => r.json());     // 500ms
  // Total: ~1500ms (secuencial)
};

// PARALELO: las llamadas independientes se ejecutan simultáneamente
const obtenerDatosParalelo = async (): Promise<void> => {
  const [usuarios, productos, pedidos] = await Promise.all([
    fetch("/api/usuarios").then((r) => r.json()),
    fetch("/api/productos").then((r) => r.json()),
    fetch("/api/pedidos").then((r) => r.json()),
  ]);
  // Total: ~500ms (paralelo, el más lento)
};
```

---

## Manejo de errores

### try/catch con async/await

```typescript
const obtenerDatosSeguro = async (url: string): Promise<unknown> => {
  try {
    const response = await fetch(url);

    if (!response.ok) {
      // Lanzar error para respuestas HTTP no exitosas
      throw new Error(`Error HTTP: ${response.status} ${response.statusText}`);
    }

    const datos = await response.json();
    return datos;
  } catch (error) {
    // Manejar tanto errores de red como HTTP
    if (error instanceof TypeError) {
      // Error de red (sin conexión, DNS, CORS, etc.)
      console.error("Error de red:", error.message);
    } else if (error instanceof Error) {
      // Error HTTP u otro error conocido
      console.error("Error:", error.message);
    }
    throw error; // Re-lanzar para que el llamador pueda manejar
  } finally {
    // Se ejecuta siempre (limpiar spinners, etc.)
    console.log("Petición finalizada");
  }
};
```

### Patrón Result (sin excepciones)

```typescript
// Patrón que evita try/catch devolviendo un objeto resultado
type Result<T> =
  | { success: true; data: T }
  | { success: false; error: string };

const fetchSeguro = async <T>(url: string): Promise<Result<T>> => {
  try {
    const response = await fetch(url);
    if (!response.ok) {
      return { success: false, error: `HTTP ${response.status}` };
    }
    const data: T = await response.json();
    return { success: true, data };
  } catch {
    return { success: false, error: "Error de red" };
  }
};

// Uso limpio sin try/catch
const resultado = await fetchSeguro<Usuario[]>("/api/usuarios");
if (resultado.success) {
  console.log(resultado.data); // TypeScript sabe que data existe
} else {
  console.error(resultado.error); // TypeScript sabe que error existe
}
```

---

## Métodos estáticos de Promise

### Tabla comparativa

| Método | Comportamiento | Se resuelve cuando | Se rechaza cuando |
|---|---|---|---|
| `Promise.all()` | Paralelo, todo o nada | TODAS se resuelven | CUALQUIERA falla |
| `Promise.allSettled()` | Paralelo, siempre completa | TODAS terminan (éxito o fallo) | Nunca se rechaza |
| `Promise.race()` | La primera que termine | La primera que se resuelve | La primera que falla |
| `Promise.any()` | La primera exitosa | La primera que se resuelve | TODAS fallan |

### Promise.all()

```typescript
// Ejecuta todas en paralelo. Si UNA falla, todo falla.
const obtenerTodo = async (): Promise<void> => {
  try {
    const [usuarios, productos, categorias] = await Promise.all([
      fetch("/api/usuarios").then((r) => r.json()),
      fetch("/api/productos").then((r) => r.json()),
      fetch("/api/categorias").then((r) => r.json()),
    ]);
    console.log({ usuarios, productos, categorias });
  } catch (error) {
    // Si CUALQUIERA falla, entramos aquí
    console.error("Al menos una petición falló:", error);
  }
};
```

### Promise.allSettled()

```typescript
// Ejecuta todas en paralelo. Nunca falla. Retorna el resultado de cada una.
const obtenerConEstado = async (): Promise<void> => {
  const resultados = await Promise.allSettled([
    fetch("/api/usuarios").then((r) => r.json()),
    fetch("/api/endpoint-roto").then((r) => r.json()),
    fetch("/api/productos").then((r) => r.json()),
  ]);

  resultados.forEach((resultado, i) => {
    if (resultado.status === "fulfilled") {
      console.log(`Petición ${i}: OK`, resultado.value);
    } else {
      console.log(`Petición ${i}: FALLÓ`, resultado.reason);
    }
  });

  // Extraer solo los exitosos
  const exitosos = resultados
    .filter((r): r is PromiseFulfilledResult<unknown> => r.status === "fulfilled")
    .map((r) => r.value);
};
```

### Promise.race()

```typescript
// Retorna la primera Promise que termine (éxito o fallo)
const conTimeout = async <T>(
  promesa: Promise<T>,
  ms: number
): Promise<T> => {
  // Si la promesa no se resuelve en 'ms' milisegundos, lanzar timeout
  return Promise.race([
    promesa,
    new Promise<never>((_, reject) =>
      setTimeout(() => reject(new Error(`Timeout: ${ms}ms`)), ms)
    ),
  ]);
};

// Uso: fetch con timeout de 5 segundos
const datos = await conTimeout(
  fetch("/api/datos").then((r) => r.json()),
  5000
);
```

### Promise.any()

```typescript
// Retorna la primera Promise que se RESUELVA (ignora rechazos)
const obtenerDeCualquierServidor = async (): Promise<unknown> => {
  return Promise.any([
    fetch("https://api1.ejemplo.com/datos").then((r) => r.json()),
    fetch("https://api2.ejemplo.com/datos").then((r) => r.json()),
    fetch("https://api3.ejemplo.com/datos").then((r) => r.json()),
  ]);
  // Retorna la respuesta del primer servidor que responda exitosamente
};
```

---

## Fetch API

```typescript
// GET: obtener datos
const obtenerUsuarios = async (): Promise<Usuario[]> => {
  const response = await fetch("/api/usuarios");
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
};

// POST: enviar datos
const crearUsuario = async (usuario: Omit<Usuario, "id">): Promise<Usuario> => {
  const response = await fetch("/api/usuarios", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${token}`,
    },
    body: JSON.stringify(usuario),
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
};

// PUT: actualizar datos
const actualizarUsuario = async (id: number, datos: Partial<Usuario>): Promise<Usuario> => {
  const response = await fetch(`/api/usuarios/${id}`, {
    method: "PUT",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(datos),
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
};

// DELETE: eliminar
const eliminarUsuario = async (id: number): Promise<void> => {
  const response = await fetch(`/api/usuarios/${id}`, {
    method: "DELETE",
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
};
```

---

## AbortController

`AbortController` permite **cancelar** peticiones fetch. Es fundamental en React para evitar actualizaciones de estado en componentes desmontados.

```typescript
// Uso básico de AbortController
const controller = new AbortController();

fetch("/api/datos", { signal: controller.signal })
  .then((r) => r.json())
  .then((data) => console.log(data))
  .catch((error) => {
    if (error.name === "AbortError") {
      console.log("Petición cancelada");
    }
  });

// Cancelar la petición
controller.abort();
```

### AbortController en React useEffect

```typescript
import { useState, useEffect } from "react";

const UsuarioDetalle = ({ id }: { id: number }): JSX.Element => {
  const [usuario, setUsuario] = useState<Usuario | null>(null);
  const [cargando, setCargando] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    // Crear un AbortController para este efecto
    const controller = new AbortController();

    const fetchUsuario = async (): Promise<void> => {
      try {
        setCargando(true);
        setError(null);

        const response = await fetch(`/api/usuarios/${id}`, {
          signal: controller.signal, // Pasar la señal de cancelación
        });

        if (!response.ok) throw new Error(`HTTP ${response.status}`);

        const data: Usuario = await response.json();
        setUsuario(data);
      } catch (err) {
        // No actualizar estado si la petición fue cancelada
        if (err instanceof Error && err.name !== "AbortError") {
          setError(err.message);
        }
      } finally {
        if (!controller.signal.aborted) {
          setCargando(false);
        }
      }
    };

    fetchUsuario();

    // Cleanup: cancelar la petición si el componente se desmonta
    // o si 'id' cambia antes de que la petición termine
    return () => controller.abort();
  }, [id]);

  if (cargando) return <p>Cargando...</p>;
  if (error) return <p>Error: {error}</p>;
  if (!usuario) return <p>No encontrado</p>;
  return <h1>{usuario.nombre}</h1>;
};
```

---

## Patrones asíncronos en React

### Patrón de fetching con estado

```typescript
// Hook personalizado reutilizable para fetching
function useFetch<T>(url: string) {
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

// Uso del hook
const Usuarios = (): JSX.Element => {
  const { data: usuarios, loading, error } = useFetch<Usuario[]>("/api/usuarios");

  if (loading) return <p>Cargando...</p>;
  if (error) return <p>Error: {error}</p>;
  return <ul>{usuarios?.map((u) => <li key={u.id}>{u.nombre}</li>)}</ul>;
};
```

---

## Ejercicios

### Ejercicio 1: Promise básica

Crea una función `simularPeticion(exito: boolean, ms: number)` que retorne una Promise que se resuelva o rechace después de `ms` milisegundos.

### Ejercicio 2: Promise.all vs Promise.allSettled

Dado un array de URLs, crea dos funciones:
1. `fetchTodas(urls)` que use `Promise.all` y falle si cualquiera falla.
2. `fetchTodasSeguro(urls)` que use `Promise.allSettled` y retorne los resultados exitosos.

### Ejercicio 3: Fetch con retry

Crea una función `fetchConReintentos(url, maxReintentos)` que reintente la petición si falla, con un delay exponencial entre reintentos.

### Ejercicio 4: Race condition

Explica el bug en este código y corrígelo:

```typescript
const Buscador = () => {
  const [query, setQuery] = useState("");
  const [resultados, setResultados] = useState([]);

  useEffect(() => {
    fetch(`/api/buscar?q=${query}`)
      .then((r) => r.json())
      .then(setResultados);
  }, [query]);
  // Bug: si query cambia rápido, una respuesta lenta puede sobrescribir una rápida
};
```

---

## FAQ

**¿Cuál es la diferencia entre microtasks y macrotasks?**
Las microtasks (Promises) se ejecutan TODAS antes de la siguiente macrotask (setTimeout). Esto significa que un Promise.resolve().then() se ejecuta antes que un setTimeout(fn, 0).

**¿async/await reemplaza a Promises?**
No. async/await es azúcar sintáctica sobre Promises. Por debajo siguen siendo Promises. Los métodos estáticos (Promise.all, etc.) se usan directamente con await.

**¿Debo usar try/catch o .catch()?**
Con async/await, usa `try/catch`. Con Promises encadenadas, usa `.catch()`. No mezcles ambos estilos en el mismo bloque.

**¿Por qué necesito AbortController en useEffect?**
Para evitar actualizar el estado de un componente que ya se desmontó (memory leak warning). Si el usuario navega a otra página mientras una petición está en curso, hay que cancelarla.

**¿fetch lanza error en respuestas 4xx/5xx?**
No. `fetch` solo rechaza la Promise por errores de red. Las respuestas HTTP 404 o 500 son "exitosas" para fetch. Debes verificar `response.ok` manualmente.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "await detiene todo el programa" | `await` solo pausa la función `async` actual; el resto del programa sigue ejecutándose |
| "Promise.all ejecuta en secuencia" | `Promise.all` ejecuta en **paralelo** y espera a que TODAS terminen |
| "fetch lanza error en 404" | `fetch` **no** rechaza en errores HTTP. Solo rechaza por errores de red |
| "async/await es síncrono" | Es **asíncrono** con sintaxis que parece síncrona |
| "Las microtasks van después de las macrotasks" | Las microtasks tienen **mayor prioridad** que las macrotasks |
| "No necesito cancelar peticiones en React" | Sin cancelación puedes tener **race conditions** y **memory leaks** |

---

## Checklist de comprensión

- [ ] Entiendo el Event Loop y la diferencia entre microtasks y macrotasks
- [ ] Puedo crear y consumir Promises
- [ ] Domino async/await con try/catch
- [ ] Sé cuándo usar Promise.all vs Promise.allSettled vs Promise.race
- [ ] Uso fetch correctamente verificando response.ok
- [ ] Implemento AbortController en useEffect para cancelar peticiones
- [ ] Entiendo las race conditions y cómo prevenirlas

---

> **Anterior:** [03 - Arrays y Objetos](./03-arrays-objetos.md) | **Siguiente:** [05 - Módulos](./05-modulos.md)
