# 03 - Efectos (useEffect)

## Tabla de contenidos

1. [Introducción](#introducción)
2. [¿Qué es un efecto?](#qué-es-un-efecto)
3. [Sintaxis de useEffect](#sintaxis-de-useeffect)
4. [Array de dependencias](#array-de-dependencias)
5. [Cleanup (limpieza)](#cleanup-limpieza)
6. [Fetching de datos](#fetching-de-datos)
7. [Errores comunes con useEffect](#errores-comunes-con-useeffect)
8. [¿Necesitas realmente un efecto?](#necesitas-realmente-un-efecto)
9. [useEffect vs useLayoutEffect](#useeffect-vs-uselayouteffect)
10. [Ejercicios](#ejercicios)
11. [FAQ](#faq)
12. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

Los **efectos** son la forma de sincronizar un componente con sistemas externos: APIs, el DOM del navegador, timers, suscripciones, etc. `useEffect` es el hook que React proporciona para manejar efectos secundarios (side effects) en componentes funcionales.

---

## ¿Qué es un efecto?

Un **efecto secundario** es cualquier operación que va más allá de calcular la salida (JSX) a partir de las entradas (props y estado):

| Es un efecto (useEffect) | NO es un efecto (calcular en render) |
|---|---|
| Fetch de datos de una API | Filtrar un array |
| Suscribirse a un WebSocket | Calcular un total |
| Manipular el DOM directamente | Formatear una fecha |
| Configurar un timer (setInterval) | Derivar estado |
| Escribir en localStorage | Transformar props |
| Registrar analytics | Validar un formulario |

```mermaid
flowchart TD
    A["Render del componente"] --> B{¿Es un efecto?}
    B -->|"Sí: API, timer, DOM, suscripción"| C["useEffect"]
    B -->|"No: cálculo, transformación"| D["Directamente en el cuerpo<br/>del componente"]

    style C fill:#3498db,color:#fff
    style D fill:#2ecc71,color:#fff
```

---

## Sintaxis de useEffect

```typescript
import { useState, useEffect } from "react";

const Componente = (): JSX.Element => {
  const [datos, setDatos] = useState<string[]>([]);

  // useEffect recibe dos argumentos:
  // 1. Función efecto (se ejecuta DESPUÉS del render)
  // 2. Array de dependencias (controla cuándo se re-ejecuta)
  useEffect(() => {
    // Código del efecto
    console.log("Efecto ejecutado");

    // Opcionalmente retorna una función de limpieza (cleanup)
    return () => {
      console.log("Limpieza ejecutada");
    };
  }, [/* dependencias */]);

  return <div>{/* ... */}</div>;
};
```

### Ciclo de vida del efecto

```mermaid
sequenceDiagram
    participant R as React
    participant C as Componente
    participant E as useEffect

    R->>C: Render (ejecuta la función)
    C->>R: Retorna JSX
    R->>R: Actualiza el DOM
    R->>R: Pinta la pantalla
    R->>E: Ejecuta el efecto
    Note over E: El efecto corre DESPUÉS<br/>de pintar la pantalla

    R->>C: Re-render (props/estado cambiaron)
    C->>R: Retorna nuevo JSX
    R->>R: Actualiza el DOM
    R->>E: Ejecuta cleanup del efecto anterior
    R->>E: Ejecuta nuevo efecto
```

---

## Array de dependencias

El array de dependencias controla **cuándo** se ejecuta el efecto.

```typescript
// 1. Sin array: se ejecuta DESPUÉS de CADA render
useEffect(() => {
  console.log("Cada render");
});
// Uso: casi nunca. Puede causar bucles infinitos.

// 2. Array vacío []: se ejecuta solo DESPUÉS del primer render (mount)
useEffect(() => {
  console.log("Solo al montar");
  // Equivale a componentDidMount en class components
}, []);

// 3. Con dependencias: se ejecuta cuando ALGUNA dependencia cambia
useEffect(() => {
  console.log(`El usuario cambió: ${userId}`);
  fetchUsuario(userId);
}, [userId]); // Se re-ejecuta cuando userId cambia

// 4. Múltiples dependencias
useEffect(() => {
  const resultados = buscar(query, pagina, filtros);
  setResultados(resultados);
}, [query, pagina, filtros]); // Se re-ejecuta si CUALQUIERA cambia
```

### Reglas de dependencias

| Regla | Ejemplo |
|---|---|
| **Incluir** todo valor reactivo usado dentro del efecto | `[userId, query]` |
| **No mentir** sobre las dependencias | No omitir valores usados |
| **Funciones y objetos** creados en render son nuevas referencias cada vez | Usar `useCallback` / `useMemo` o moverlos dentro del efecto |
| **refs** (.current) no necesitan estar en dependencias | `ref.current` no causa re-render |

```typescript
// INCORRECTO: falta la dependencia 'userId'
useEffect(() => {
  fetchUsuario(userId); // Usa userId pero no está en dependencias
}, []); // Bug: siempre usa el userId del primer render

// CORRECTO: incluir userId
useEffect(() => {
  fetchUsuario(userId);
}, [userId]);
```

---

## Cleanup (limpieza)

La función de cleanup se ejecuta:
1. **Antes** de que el efecto se re-ejecute (cuando cambian las dependencias)
2. Cuando el componente se **desmonta**

```typescript
// Cleanup de un timer
useEffect(() => {
  const intervalId = setInterval(() => {
    setSegundos((prev) => prev + 1);
  }, 1000);

  // Cleanup: limpiar el timer
  return () => {
    clearInterval(intervalId);
  };
}, []);

// Cleanup de un event listener
useEffect(() => {
  const handleResize = (): void => {
    setWidth(window.innerWidth);
  };

  window.addEventListener("resize", handleResize);

  return () => {
    window.removeEventListener("resize", handleResize);
  };
}, []);

// Cleanup de una suscripción
useEffect(() => {
  const ws = new WebSocket("wss://api.ejemplo.com/ws");

  ws.onmessage = (event) => {
    const data = JSON.parse(event.data);
    setMensajes((prev) => [...prev, data]);
  };

  return () => {
    ws.close(); // Cerrar la conexión al desmontar
  };
}, []);
```

---

## Fetching de datos

### Patrón completo con AbortController

```typescript
interface Usuario {
  id: number;
  nombre: string;
  email: string;
}

const UsuarioDetalle = ({ id }: { id: number }): JSX.Element => {
  const [usuario, setUsuario] = useState<Usuario | null>(null);
  const [cargando, setCargando] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    // AbortController para cancelar la petición si el componente
    // se desmonta o si 'id' cambia antes de que termine
    const controller = new AbortController();

    const fetchUsuario = async (): Promise<void> => {
      try {
        setCargando(true);
        setError(null);

        const response = await fetch(`/api/usuarios/${id}`, {
          signal: controller.signal,
        });

        if (!response.ok) {
          throw new Error(`HTTP ${response.status}`);
        }

        const data: Usuario = await response.json();

        // Solo actualizar si la petición no fue cancelada
        if (!controller.signal.aborted) {
          setUsuario(data);
        }
      } catch (err) {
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

    // Cleanup: cancelar la petición pendiente
    return () => controller.abort();
  }, [id]); // Re-ejecutar cuando cambie el id

  if (cargando) return <p>Cargando...</p>;
  if (error) return <p>Error: {error}</p>;
  if (!usuario) return <p>No encontrado</p>;

  return (
    <div>
      <h1>{usuario.nombre}</h1>
      <p>{usuario.email}</p>
    </div>
  );
};
```

---

## Errores comunes con useEffect

### 1. Bucle infinito

```typescript
// BUG: bucle infinito - el efecto actualiza el estado,
// lo que causa un re-render, lo que ejecuta el efecto otra vez...
useEffect(() => {
  setDatos([1, 2, 3]); // Cambia el estado → re-render → efecto → ...
}); // Sin array de dependencias: se ejecuta en cada render

// SOLUCIÓN: añadir array de dependencias
useEffect(() => {
  setDatos([1, 2, 3]);
}, []); // Solo en el mount
```

### 2. Objeto/array como dependencia

```typescript
// BUG: el objeto se recrea en cada render → efecto se ejecuta siempre
const Componente = ({ filtros }: { filtros: { query: string } }): JSX.Element => {
  useEffect(() => {
    buscar(filtros);
  }, [filtros]); // filtros es un nuevo objeto en cada render

  // SOLUCIÓN: usar las propiedades primitivas como dependencias
  useEffect(() => {
    buscar({ query: filtros.query });
  }, [filtros.query]); // string primitivo: comparación correcta

  return <div />;
};
```

### 3. useEffect no puede ser async

```typescript
// INCORRECTO: useEffect no puede retornar una Promise
// useEffect(async () => {  // Error: retorna Promise, no void/cleanup
//   const data = await fetch("/api/datos");
// }, []);

// CORRECTO: definir la función async dentro del efecto
useEffect(() => {
  const fetchData = async (): Promise<void> => {
    const data = await fetch("/api/datos");
    // ...
  };
  fetchData();
}, []);
```

### 4. Stale closure

```typescript
// BUG: el callback del timer siempre ve el valor del primer render
useEffect(() => {
  const id = setInterval(() => {
    setCount(count + 1); // count siempre es 0 (closure stale)
  }, 1000);
  return () => clearInterval(id);
}, []); // [] = no se re-ejecuta, count siempre es 0

// SOLUCIÓN: usar la forma funcional de setState
useEffect(() => {
  const id = setInterval(() => {
    setCount((prev) => prev + 1); // prev siempre es el valor actual
  }, 1000);
  return () => clearInterval(id);
}, []);
```

---

## ¿Necesitas realmente un efecto?

Muchas veces **no necesitas un useEffect**. La documentación oficial de React tiene una guía completa: "You Might Not Need an Effect".

```typescript
// NO necesitas efecto para transformar datos durante el render
// MALO:
const [filtrado, setFiltrado] = useState<string[]>([]);
useEffect(() => {
  setFiltrado(items.filter((i) => i.includes(query)));
}, [items, query]);

// BUENO: calcular directamente
const filtrado = items.filter((i) => i.includes(query));

// NO necesitas efecto para resetear estado cuando cambia una prop
// MALO:
useEffect(() => {
  setSeleccion(null);
}, [categoria]);

// BUENO: usar key para resetear el componente completo
// <Selector key={categoria} categoria={categoria} />

// NO necesitas efecto para comunicar con el padre
// MALO:
useEffect(() => {
  onCambio(valor);
}, [valor]);

// BUENO: llamar al callback directamente en el handler
const handleChange = (nuevoValor: string): void => {
  setValor(nuevoValor);
  onCambio(nuevoValor);
};
```

---

## useEffect vs useLayoutEffect

| Aspecto | `useEffect` | `useLayoutEffect` |
|---|---|---|
| **Cuándo se ejecuta** | Después de pintar la pantalla | Antes de pintar la pantalla |
| **Bloquea el pintado** | No | Sí |
| **Uso principal** | Fetch, suscripciones, analytics | Medir DOM, ajustar layout |
| **Frecuencia de uso** | 99% de los casos | Raro, solo para layout |
| **Equivalente en clases** | `componentDidMount/Update` | `componentDidMount/Update` (síncrono) |

```typescript
// useLayoutEffect: se ejecuta ANTES de pintar
// Uso: medir un elemento del DOM y ajustar posición
useLayoutEffect(() => {
  const rect = elementoRef.current?.getBoundingClientRect();
  if (rect) {
    setTooltipPosition({ x: rect.left, y: rect.top - 30 });
  }
}, [mostrarTooltip]);
```

---

## Ejercicios

### Ejercicio 1: Timer

Crea un componente `Cronometro` con: inicio, pausa, reset. Muestra minutos:segundos. Limpia el interval al desmontar.

### Ejercicio 2: Fetch con estados

Crea un componente que fetche datos de `https://jsonplaceholder.typicode.com/posts`, mostrando estados de carga, error y datos. Incluye un botón de retry.

### Ejercicio 3: Window resize

Crea un hook `useWindowSize()` que retorne `{ width, height }` y se actualice al redimensionar la ventana. Implementa cleanup correcto.

### Ejercicio 4: Debounced search

Crea un buscador que solo haga fetch después de 300ms sin escribir (debounce), con cancelación de peticiones anteriores.

---

## FAQ

**¿useEffect se ejecuta en el servidor (SSR)?**
No. useEffect solo se ejecuta en el navegador (client-side). Para efectos en el servidor, usa Server Actions o loader patterns en Next.js.

**¿Puedo tener múltiples useEffect?**
Sí. Es mejor tener múltiples efectos pequeños y enfocados que uno grande con lógica mezclada.

**¿Por qué React ejecuta los efectos dos veces en StrictMode?**
Para detectar bugs de cleanup. Si tu efecto funciona correctamente con cleanup, ejecutarlo dos veces no debe causar problemas.

**¿useEffect reemplaza a componentDidMount?**
Conceptualmente sí, pero no son idénticos. useEffect se ejecuta después de pintar la pantalla (asíncrono), mientras que componentDidMount era síncrono.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "useEffect se ejecuta antes del render" | Se ejecuta **después** del render y **después** de pintar la pantalla |
| "[] significa que no tiene dependencias" | `[]` significa que **no depende de ningún valor reactivo** y se ejecuta solo en el mount |
| "No necesito cleanup para fetch" | Sin cleanup (AbortController), puedes tener **race conditions** y **memory leaks** |
| "useEffect puede ser async" | useEffect no puede retornar una Promise. Define la función async **dentro** del efecto |
| "Uso useEffect para todo lo que no sea JSX" | Muchos usos de useEffect son innecesarios. Valores derivados, handlers de eventos, etc. no necesitan efecto |

---

## Checklist de comprensión

- [ ] Sé cuándo usar useEffect y cuándo no (valores derivados, handlers)
- [ ] Entiendo el array de dependencias y sus tres variantes
- [ ] Implemento cleanup para timers, suscripciones y fetch
- [ ] Uso AbortController para cancelar fetch en cleanup
- [ ] Evito los errores comunes: bucles infinitos, stale closures, async
- [ ] Sé la diferencia entre useEffect y useLayoutEffect

---

> **Anterior:** [02 - Estado y Eventos](./02-estado-eventos.md) | **Siguiente:** [04 - Context](./04-context.md)
