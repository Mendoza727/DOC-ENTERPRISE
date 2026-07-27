# 02 - useEffect

## Introducción

`useEffect` es el hook para manejar **side effects** (efectos secundarios) en componentes funcionales. Un side effect es cualquier operación que interactúa con el mundo fuera del componente: llamadas a API, suscripciones, manipulación del DOM, timers, etc.

```tsx
useEffect(() => {
  // Código del efecto
  return () => {
    // Cleanup (opcional)
  };
}, [dependencies]);
```

---

## Anatomía de useEffect

```mermaid
graph TD
    A[useEffect] --> B[Callback - El efecto]
    A --> C[Array de dependencias]
    B --> D["Cleanup function (return)"]

    C --> E["[] - Solo al montar"]
    C --> F["[dep1, dep2] - Cuando cambian"]
    C --> G["Sin array - Cada render"]
```

### Tres Formas de Usar useEffect

```tsx
// 1. Sin dependencias - se ejecuta después de CADA render
useEffect(() => {
  console.log("Se ejecuta en cada render");
});

// 2. Array vacío - se ejecuta SOLO al montar (mount)
useEffect(() => {
  console.log("Solo al montar");
}, []);

// 3. Con dependencias - se ejecuta al montar Y cuando cambian las dependencias
useEffect(() => {
  console.log("Cuando userId cambia");
}, [userId]);
```

---

## Ciclo de Vida con useEffect

```mermaid
sequenceDiagram
    participant M as Mount
    participant R as Re-render
    participant U as Unmount

    Note over M: Primer render
    M->>M: Render JSX
    M->>M: React actualiza DOM
    M->>M: useEffect callback se ejecuta

    Note over R: Actualización (dep cambia)
    R->>R: Re-render JSX
    R->>R: React actualiza DOM
    R->>R: Cleanup del efecto anterior
    R->>R: useEffect callback se ejecuta

    Note over U: Desmontaje
    U->>U: Cleanup del último efecto
```

---

## Ejemplos Prácticos

### Fetch de Datos

```tsx
interface User {
  id: number;
  nombre: string;
  email: string;
}

const UserProfile = ({ userId }: { userId: number }) => {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    // Flag para evitar actualizar estado en componente desmontado
    let cancelled = false;

    const fetchUser = async () => {
      setLoading(true);
      setError(null);

      try {
        const response = await fetch(`/api/users/${userId}`);
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const data: User = await response.json();

        if (!cancelled) {
          setUser(data);
        }
      } catch (err) {
        if (!cancelled) {
          setError(err instanceof Error ? err.message : "Error desconocido");
        }
      } finally {
        if (!cancelled) {
          setLoading(false);
        }
      }
    };

    fetchUser();

    // Cleanup: marcar como cancelado
    return () => {
      cancelled = true;
    };
  }, [userId]); // Re-ejecutar cuando userId cambie

  if (loading) return <p>Cargando...</p>;
  if (error) return <p>Error: {error}</p>;
  if (!user) return <p>Usuario no encontrado</p>;

  return (
    <div>
      <h1>{user.nombre}</h1>
      <p>{user.email}</p>
    </div>
  );
};
```

### AbortController para Cancelar Fetch

```tsx
useEffect(() => {
  const controller = new AbortController();

  const fetchData = async () => {
    try {
      const response = await fetch(`/api/search?q=${query}`, {
        signal: controller.signal,
      });
      const data = await response.json();
      setResults(data);
    } catch (err) {
      if (err instanceof DOMException && err.name === "AbortError") {
        // Fetch fue cancelado - no hacer nada
        return;
      }
      setError("Error en la búsqueda");
    }
  };

  if (query.length >= 3) {
    fetchData();
  }

  return () => controller.abort();
}, [query]);
```

### Event Listeners

```tsx
const useWindowSize = () => {
  const [size, setSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight,
  });

  useEffect(() => {
    const handleResize = () => {
      setSize({
        width: window.innerWidth,
        height: window.innerHeight,
      });
    };

    window.addEventListener("resize", handleResize);

    // Cleanup: remover listener
    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []); // Solo al montar

  return size;
};
```

### Timers

```tsx
const useInterval = (callback: () => void, delay: number | null) => {
  const savedCallback = useRef(callback);

  // Actualizar la referencia al callback
  useEffect(() => {
    savedCallback.current = callback;
  }, [callback]);

  useEffect(() => {
    if (delay === null) return; // Pausar si delay es null

    const id = setInterval(() => savedCallback.current(), delay);

    return () => clearInterval(id);
  }, [delay]);
};

// Uso
const Timer = () => {
  const [count, setCount] = useState(0);
  const [running, setRunning] = useState(true);

  useInterval(
    () => setCount((c) => c + 1),
    running ? 1000 : null // null pausa el intervalo
  );

  return (
    <div>
      <p>Tiempo: {count}s</p>
      <button onClick={() => setRunning(!running)}>
        {running ? "Pausar" : "Reanudar"}
      </button>
    </div>
  );
};
```

### Suscripciones

```tsx
const useOnlineStatus = () => {
  const [isOnline, setIsOnline] = useState(navigator.onLine);

  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);

    window.addEventListener("online", handleOnline);
    window.addEventListener("offline", handleOffline);

    return () => {
      window.removeEventListener("online", handleOnline);
      window.removeEventListener("offline", handleOffline);
    };
  }, []);

  return isOnline;
};
```

### Sincronizar con Sistema Externo

```tsx
const useDocumentTitle = (title: string) => {
  useEffect(() => {
    const previousTitle = document.title;
    document.title = title;

    return () => {
      document.title = previousTitle;
    };
  }, [title]);
};

// Uso
const Page = ({ pageName }: { pageName: string }) => {
  useDocumentTitle(`${pageName} | Mi App`);
  return <div>...</div>;
};
```

### IntersectionObserver

```tsx
const useIntersectionObserver = (
  ref: React.RefObject<HTMLElement>,
  options?: IntersectionObserverInit
) => {
  const [entry, setEntry] = useState<IntersectionObserverEntry | null>(null);

  useEffect(() => {
    const element = ref.current;
    if (!element) return;

    const observer = new IntersectionObserver(([entry]) => {
      setEntry(entry);
    }, options);

    observer.observe(element);

    return () => {
      observer.disconnect();
    };
  }, [ref, options?.threshold, options?.root, options?.rootMargin]);

  return entry;
};

// Uso: lazy loading de imágenes
const LazyImage = ({ src, alt }: { src: string; alt: string }) => {
  const imgRef = useRef<HTMLDivElement>(null);
  const entry = useIntersectionObserver(imgRef, { threshold: 0.1 });
  const isVisible = entry?.isIntersecting ?? false;

  return (
    <div ref={imgRef}>
      {isVisible ? (
        <img src={src} alt={alt} loading="lazy" />
      ) : (
        <div className="placeholder" style={{ height: 200 }} />
      )}
    </div>
  );
};
```

---

## Cleanup: Por Qué es Fundamental

El cleanup previene memory leaks, actualizaciones de estado en componentes desmontados y comportamiento inesperado.

| Efecto | Necesita Cleanup | Cómo |
|--------|-----------------|------|
| `fetch` | Sí | `AbortController` o flag |
| `addEventListener` | Sí | `removeEventListener` |
| `setInterval` / `setTimeout` | Sí | `clearInterval` / `clearTimeout` |
| `WebSocket` | Sí | `socket.close()` |
| `IntersectionObserver` | Sí | `observer.disconnect()` |
| `MutationObserver` | Sí | `observer.disconnect()` |
| `document.title` | Opcional | Restaurar valor anterior |
| Logging / analytics | No | - |

---

## Dependencias: La Parte Más Difícil

### Regla de Oro

**Incluir TODAS las variables reactivas usadas dentro del efecto en el array de dependencias.**

```tsx
// BIEN - todas las dependencias listadas
useEffect(() => {
  const url = `${baseUrl}/users/${userId}?lang=${language}`;
  fetch(url).then(/* ... */);
}, [baseUrl, userId, language]);

// MAL - dependencia faltante
useEffect(() => {
  fetch(`/api/users/${userId}`).then(/* ... */);
}, []); // userId falta - el efecto no se re-ejecuta cuando cambia
```

### Valores Estables (No Son Dependencias)

```tsx
// Estas funciones NUNCA cambian entre renders, no son dependencias:
// - setState (de useState)
// - dispatch (de useReducer)
// - refs (de useRef) - el objeto ref es estable, .current puede cambiar

useEffect(() => {
  setCount(5);         // setCount es estable
  dispatch({ type: "INCREMENT" }); // dispatch es estable
  ref.current = value; // ref es estable
}, []); // Correcto sin dependencias
```

### Evitar Dependencias Innecesarias

```tsx
// MAL - el objeto se recrea en cada render, causando re-ejecución infinita
const Component = () => {
  const options = { page: 1, limit: 10 }; // Nuevo objeto cada render

  useEffect(() => {
    fetchData(options);
  }, [options]); // Se ejecuta en cada render
};

// BIEN - mover la constante fuera o usar useMemo
const DEFAULT_OPTIONS = { page: 1, limit: 10 }; // Fuera del componente

const Component = () => {
  useEffect(() => {
    fetchData(DEFAULT_OPTIONS);
  }, []); // Estable
};

// O usar useMemo
const Component = ({ page }: { page: number }) => {
  const options = useMemo(() => ({ page, limit: 10 }), [page]);

  useEffect(() => {
    fetchData(options);
  }, [options]);
};
```

---

## useEffect vs Alternativas

### No Usar useEffect Para...

```tsx
// 1. Transformar datos para renderizar
// MAL
const [filteredList, setFilteredList] = useState(items);
useEffect(() => {
  setFilteredList(items.filter(i => i.active));
}, [items]);

// BIEN - calcular en render
const filteredList = items.filter(i => i.active);


// 2. Manejar eventos del usuario
// MAL
useEffect(() => {
  if (submitted) {
    sendForm(formData);
  }
}, [submitted]);

// BIEN - en el handler del evento
const handleSubmit = () => {
  sendForm(formData);
};


// 3. Resetear estado cuando cambia una prop
// MAL
useEffect(() => {
  setSelection(null);
}, [items]);

// BIEN - usar key para forzar remount
<SelectList key={categoryId} items={items} />
```

### Tabla de Decisión

| Necesidad | Solución | No useEffect |
|-----------|----------|--------------|
| Calcular datos derivados | Variable en render | `useMemo` si es costoso |
| Responder a evento de usuario | Event handler | - |
| Resetear estado al cambiar prop | `key` prop | - |
| Sincronizar con sistema externo | `useEffect` | Es el caso correcto |
| Fetch de datos | `useEffect` o TanStack Query | Mejor usar librería |
| Suscripciones | `useEffect` + cleanup | `useSyncExternalStore` |

---

## Strict Mode y useEffect

En desarrollo con React 18+, `StrictMode` ejecuta los efectos **dos veces** (mount -> cleanup -> mount) para detectar bugs. Esto solo ocurre en desarrollo, no en producción.

```tsx
useEffect(() => {
  console.log("Montado"); // Se imprime 2 veces en dev
  const connection = createConnection();
  connection.connect();

  return () => {
    console.log("Cleanup"); // Se ejecuta entre las 2 llamadas
    connection.disconnect();
  };
}, []);

// Secuencia en dev: Montado -> Cleanup -> Montado
// Secuencia en prod: Montado
```

---

## Errores Comunes

### 1. Loop infinito

```tsx
// MAL - objeto nuevo en cada render como dependencia
useEffect(() => {
  fetch("/api/data", { headers: { auth: token } });
}, [{ auth: token }]); // Nuevo objeto cada vez = loop infinito

// BIEN
useEffect(() => {
  fetch("/api/data", { headers: { auth: token } });
}, [token]);
```

### 2. Olvidar el cleanup

```tsx
// MAL - memory leak
useEffect(() => {
  const id = setInterval(() => setCount(c => c + 1), 1000);
  // Sin cleanup - el intervalo sigue corriendo después del desmontaje
}, []);

// BIEN
useEffect(() => {
  const id = setInterval(() => setCount(c => c + 1), 1000);
  return () => clearInterval(id);
}, []);
```

### 3. Dependencia eslint-disable sin justificación

```tsx
// MAL - silenciar el warning sin entender por qué
useEffect(() => {
  fetchUser(userId);
  // eslint-disable-next-line react-hooks/exhaustive-deps
}, []);

// BIEN - incluir la dependencia
useEffect(() => {
  fetchUser(userId);
}, [userId]);
```

---

## Ejercicios Prácticos

### Ejercicio 1: useDebounce
Crea un hook `useDebounce(value, delay)` que retorne el valor debounced. Úsalo para implementar búsqueda con debounce de 300ms.

### Ejercicio 2: useMediaQuery
Crea un hook `useMediaQuery(query)` que retorne `true/false` según si la media query CSS se cumple. Usa `matchMedia` y cleanup.

### Ejercicio 3: Chat con WebSocket
Implementa un componente de chat que se conecte a un WebSocket, envíe y reciba mensajes, y limpie la conexión al desmontar.

### Ejercicio 4: Infinite Scroll
Crea un hook `useInfiniteScroll` que detecte cuando el usuario llega al final de la página y ejecute un callback para cargar más datos.

---

## FAQ

**¿Puedo usar async/await directamente en useEffect?**
No. El callback de useEffect no puede ser async (porque devolvería una Promise en vez de la cleanup function). Define una función async dentro y llámala inmediatamente.

**¿Cuántos useEffect puedo tener?**
Los que necesites. Es mejor tener múltiples useEffect separados por responsabilidad que uno gigante.

**¿useEffect se ejecuta antes o después del render?**
Después. React renderiza, actualiza el DOM, y luego ejecuta los efectos. Para ejecutar antes del paint del navegador, usa `useLayoutEffect` (raro).

**¿Debo usar useEffect para fetch?**
Para proyectos simples sí, pero en producción se recomienda TanStack Query, SWR, o el `use()` de React 19, que manejan cache, deduplicación y race conditions automáticamente.

---

## Recursos

- [React Docs - useEffect](https://react.dev/reference/react/useEffect)
- [React Docs - You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [React Docs - Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [Dan Abramov - A Complete Guide to useEffect](https://overreacted.io/a-complete-guide-to-useeffect/)
