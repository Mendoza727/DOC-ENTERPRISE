# 07 - Hooks de React 19

## Introducción

React 19 introdujo nuevos hooks y mejoras significativas que transforman la forma de manejar transiciones, datos asíncronos y formularios. Estos hooks representan la evolución del modelo mental de React hacia un enfoque más orientado a Server Components, acciones y concurrencia.

---

## Mapa de Hooks de React 19

```mermaid
graph TD
    A[React 19 Hooks] --> B[Concurrencia]
    A --> C[Datos Asíncronos]
    A --> D[Formularios]

    B --> B1[useTransition]
    B --> B2[useDeferredValue]

    C --> C1["use()"]

    D --> D1[useFormStatus]
    D --> D2[useActionState]

    B1 --> E["Transiciones no-urgentes"]
    B2 --> F["Valores diferidos"]
    C1 --> G["Resolver promesas y contextos"]
    D1 --> H["Estado del formulario padre"]
    D2 --> I["Estado de acciones de formulario"]
```

---

## 1. useTransition

Permite marcar actualizaciones de estado como **no urgentes** (transiciones), evitando que bloqueen la UI. React puede interrumpir una transición para procesar actualizaciones más urgentes (como input del usuario).

### Sintaxis

```tsx
const [isPending, startTransition] = useTransition();
```

### Ejemplo: Filtrado de Lista Grande

```tsx
const LargeList = ({ items }: { items: Product[] }) => {
  const [query, setQuery] = useState("");
  const [filteredItems, setFilteredItems] = useState(items);
  const [isPending, startTransition] = useTransition();

  const handleSearch = (e: React.ChangeEvent<HTMLInputElement>) => {
    const value = e.target.value;

    // Actualización URGENTE: el input responde inmediatamente
    setQuery(value);

    // Actualización NO URGENTE: filtrar la lista grande puede esperar
    startTransition(() => {
      const filtered = items.filter((item) =>
        item.name.toLowerCase().includes(value.toLowerCase())
      );
      setFilteredItems(filtered);
    });
  };

  return (
    <div>
      <input
        type="text"
        value={query}
        onChange={handleSearch}
        placeholder="Buscar entre 10,000 productos..."
      />
      {isPending && <div className="spinner">Filtrando...</div>}
      <ul>
        {filteredItems.map((item) => (
          <li key={item.id}>{item.name} - ${item.price}</li>
        ))}
      </ul>
    </div>
  );
};
```

### Ejemplo: Navegación entre Tabs

```tsx
const TabNavigation = () => {
  const [activeTab, setActiveTab] = useState("posts");
  const [isPending, startTransition] = useTransition();

  const handleTabChange = (tab: string) => {
    startTransition(() => {
      setActiveTab(tab); // El tab con contenido pesado puede tardar
    });
  };

  return (
    <div>
      <nav>
        {["posts", "comments", "analytics"].map((tab) => (
          <button
            key={tab}
            onClick={() => handleTabChange(tab)}
            className={activeTab === tab ? "active" : ""}
          >
            {tab}
          </button>
        ))}
      </nav>

      <div className={isPending ? "opacity-50" : ""}>
        {activeTab === "posts" && <PostsTab />}
        {activeTab === "comments" && <CommentsTab />}
        {activeTab === "analytics" && <AnalyticsTab />} {/* Componente pesado */}
      </div>
    </div>
  );
};
```

### React 19: useTransition con Async

En React 19, `startTransition` acepta funciones **async**, lo que permite usarlo para navegación, fetch y mutaciones.

```tsx
const SubmitButton = () => {
  const [isPending, startTransition] = useTransition();
  const [error, setError] = useState<string | null>(null);

  const handleSubmit = () => {
    startTransition(async () => {
      try {
        const response = await fetch("/api/submit", {
          method: "POST",
          body: JSON.stringify(formData),
        });
        if (!response.ok) throw new Error("Error al enviar");
        // Actualizar estado después del fetch
        setSuccess(true);
      } catch (err) {
        setError(err instanceof Error ? err.message : "Error");
      }
    });
  };

  return (
    <div>
      <button onClick={handleSubmit} disabled={isPending}>
        {isPending ? "Enviando..." : "Enviar"}
      </button>
      {error && <p className="error">{error}</p>}
    </div>
  );
};
```

---

## 2. useDeferredValue

Permite "diferir" la actualización de un valor. React muestra el valor anterior mientras calcula el nuevo, evitando que la UI se bloquee.

### Sintaxis

```tsx
const deferredValue = useDeferredValue(value);
```

### Ejemplo: Búsqueda con Preview Diferido

```tsx
const SearchWithPreview = () => {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Buscar..."
      />
      <div style={{ opacity: isStale ? 0.5 : 1, transition: "opacity 0.2s" }}>
        <SearchResults query={deferredQuery} />
      </div>
    </div>
  );
};

// El componente pesado recibe el valor diferido
const SearchResults = memo(({ query }: { query: string }) => {
  // Simular cálculo pesado
  const results = useMemo(() => {
    return heavySearch(query); // 10,000 items
  }, [query]);

  return (
    <ul>
      {results.map((r) => (
        <li key={r.id}>{r.title}</li>
      ))}
    </ul>
  );
});
```

### useTransition vs useDeferredValue

| Aspecto | useTransition | useDeferredValue |
|---------|--------------|------------------|
| Qué difiere | Actualización de estado | Un valor |
| Control | `startTransition` envuelve `setState` | Envuelve el valor resultante |
| `isPending` | Sí | Manual (`value !== deferredValue`) |
| Cuándo usar | Controlas el setState | No controlas el setState (viene por props) |
| Ejemplo | Click que actualiza estado | Prop que llega del padre |

```tsx
// useTransition: controlas el setState
const [isPending, startTransition] = useTransition();
const handleClick = () => {
  startTransition(() => setState(newValue));
};

// useDeferredValue: el valor viene de fuera
const Component = ({ searchQuery }: Props) => {
  const deferredQuery = useDeferredValue(searchQuery);
  // Usar deferredQuery para cálculos pesados
};
```

---

## 3. use()

`use()` es una nueva API (no exactamente un hook, ya que puede usarse condicionalmente) que permite:

1. **Resolver Promesas** durante el renderizado
2. **Leer Context** condicionalmente

### Resolver Promesas con use()

```tsx
import { use, Suspense } from "react";

// Función que retorna una promesa (no un hook)
const fetchUser = async (id: string): Promise<User> => {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) throw new Error("Usuario no encontrado");
  return response.json();
};

// Componente que usa use() para resolver la promesa
const UserProfile = ({ userPromise }: { userPromise: Promise<User> }) => {
  // use() suspende el componente hasta que la promesa se resuelve
  const user = use(userPromise);

  return (
    <div>
      <h1>{user.nombre}</h1>
      <p>{user.email}</p>
    </div>
  );
};

// Componente padre con Suspense boundary
const UserPage = ({ userId }: { userId: string }) => {
  // La promesa se crea aquí, NO dentro del componente hijo
  const userPromise = fetchUser(userId);

  return (
    <Suspense fallback={<UserSkeleton />}>
      <UserProfile userPromise={userPromise} />
    </Suspense>
  );
};
```

### use() con Context (Condicional)

```tsx
const ThemeContext = createContext<"light" | "dark">("light");

const ConditionalComponent = ({ useCustomTheme }: { useCustomTheme: boolean }) => {
  // use() PUEDE usarse condicionalmente (a diferencia de useContext)
  let theme: string;

  if (useCustomTheme) {
    theme = use(ThemeContext); // Válido dentro de condicional
  } else {
    theme = "system";
  }

  return <div className={`theme-${theme}`}>Contenido</div>;
};
```

### Patrón: Cache de Promesas

```tsx
// Cache simple para evitar re-fetch
const promiseCache = new Map<string, Promise<unknown>>();

function cachedFetch<T>(url: string): Promise<T> {
  if (!promiseCache.has(url)) {
    promiseCache.set(
      url,
      fetch(url).then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
    );
  }
  return promiseCache.get(url) as Promise<T>;
}

// Uso con use()
const ProductList = () => {
  const products = use(cachedFetch<Product[]>("/api/products"));

  return (
    <ul>
      {products.map((p) => (
        <li key={p.id}>{p.nombre} - ${p.precio}</li>
      ))}
    </ul>
  );
};

// Envuelto en Suspense
<Suspense fallback={<LoadingSkeleton />}>
  <ProductList />
</Suspense>
```

---

## 4. useFormStatus

Permite a un componente hijo acceder al estado de envío del formulario `<form>` padre más cercano que use una Server Action o action prop.

### Sintaxis

```tsx
const { pending, data, method, action } = useFormStatus();
```

### Ejemplo

```tsx
import { useFormStatus } from "react-dom";

// Componente hijo que lee el estado del form padre
const SubmitButton = ({ label = "Enviar" }: { label?: string }) => {
  const { pending } = useFormStatus();

  return (
    <button type="submit" disabled={pending}>
      {pending ? (
        <span>
          <Spinner size="sm" /> Enviando...
        </span>
      ) : (
        label
      )}
    </button>
  );
};

// El formulario padre
const ContactForm = () => {
  const handleSubmit = async (formData: FormData) => {
    const nombre = formData.get("nombre") as string;
    const email = formData.get("email") as string;
    const mensaje = formData.get("mensaje") as string;

    await fetch("/api/contact", {
      method: "POST",
      body: JSON.stringify({ nombre, email, mensaje }),
    });
  };

  return (
    <form action={handleSubmit}>
      <input name="nombre" required placeholder="Nombre" />
      <input name="email" type="email" required placeholder="Email" />
      <textarea name="mensaje" required placeholder="Mensaje" />
      <SubmitButton label="Enviar Mensaje" />
    </form>
  );
};
```

### Componente de Feedback Genérico

```tsx
const FormFeedback = () => {
  const { pending, data } = useFormStatus();

  if (!pending) return null;

  return (
    <div className="form-feedback" role="status">
      <Spinner />
      <span>Procesando formulario...</span>
    </div>
  );
};
```

> **Importante**: `useFormStatus` debe usarse en un componente **hijo** del `<form>`, no en el mismo componente que contiene el `<form>`.

---

## 5. useActionState

Reemplaza al anterior `useFormState`. Maneja el estado de una acción de formulario, incluyendo el resultado, el estado pendiente y la acción en sí.

### Sintaxis

```tsx
const [state, formAction, isPending] = useActionState(actionFn, initialState);
```

### Ejemplo: Login con Validación Server-Side

```tsx
import { useActionState } from "react";

interface LoginState {
  error: string | null;
  success: boolean;
  fieldErrors?: {
    email?: string;
    password?: string;
  };
}

const initialState: LoginState = {
  error: null,
  success: false,
};

// Acción del formulario
const loginAction = async (
  prevState: LoginState,
  formData: FormData
): Promise<LoginState> => {
  const email = formData.get("email") as string;
  const password = formData.get("password") as string;

  // Validación
  const fieldErrors: LoginState["fieldErrors"] = {};
  if (!email.includes("@")) fieldErrors.email = "Email inválido";
  if (password.length < 8) fieldErrors.password = "Mínimo 8 caracteres";

  if (Object.keys(fieldErrors).length > 0) {
    return { error: null, success: false, fieldErrors };
  }

  try {
    const response = await fetch("/api/auth/login", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ email, password }),
    });

    if (!response.ok) {
      return { error: "Credenciales inválidas", success: false };
    }

    return { error: null, success: true };
  } catch {
    return { error: "Error de conexión", success: false };
  }
};

// Componente
const LoginForm = () => {
  const [state, formAction, isPending] = useActionState(loginAction, initialState);

  if (state.success) {
    return <p>Login exitoso. Redirigiendo...</p>;
  }

  return (
    <form action={formAction}>
      <div>
        <label htmlFor="email">Email</label>
        <input id="email" name="email" type="email" required />
        {state.fieldErrors?.email && (
          <span className="error">{state.fieldErrors.email}</span>
        )}
      </div>

      <div>
        <label htmlFor="password">Contraseña</label>
        <input id="password" name="password" type="password" required />
        {state.fieldErrors?.password && (
          <span className="error">{state.fieldErrors.password}</span>
        )}
      </div>

      {state.error && <div className="error-banner">{state.error}</div>}

      <button type="submit" disabled={isPending}>
        {isPending ? "Iniciando sesión..." : "Iniciar Sesión"}
      </button>
    </form>
  );
};
```

### Ejemplo: CRUD con useActionState

```tsx
interface TodoState {
  todos: Todo[];
  error: string | null;
  lastAction: string | null;
}

const todoAction = async (
  prevState: TodoState,
  formData: FormData
): Promise<TodoState> => {
  const action = formData.get("_action") as string;
  const text = formData.get("text") as string;
  const id = formData.get("id") as string;

  switch (action) {
    case "add": {
      if (!text.trim()) {
        return { ...prevState, error: "El texto no puede estar vacío" };
      }
      const newTodo: Todo = { id: crypto.randomUUID(), text, completed: false };
      return {
        todos: [...prevState.todos, newTodo],
        error: null,
        lastAction: `Agregado: ${text}`,
      };
    }
    case "toggle": {
      return {
        todos: prevState.todos.map((t) =>
          t.id === id ? { ...t, completed: !t.completed } : t
        ),
        error: null,
        lastAction: `Toggled: ${id}`,
      };
    }
    case "delete": {
      return {
        todos: prevState.todos.filter((t) => t.id !== id),
        error: null,
        lastAction: `Eliminado: ${id}`,
      };
    }
    default:
      return prevState;
  }
};
```

---

## Comparativa de Hooks de React 19

| Hook | Propósito | Cuándo Usar |
|------|-----------|-------------|
| `useTransition` | Marcar actualizaciones como no-urgentes | Filtros pesados, navegación, tabs |
| `useDeferredValue` | Diferir un valor para cálculos pesados | Búsqueda en tiempo real, props que cambian rápido |
| `use()` | Resolver promesas y leer context | Data fetching con Suspense, context condicional |
| `useFormStatus` | Estado del form padre (pending) | Botones de submit, indicadores de carga |
| `useActionState` | Estado de acciones de form | Formularios con validación server-side |

---

## Ejercicios Prácticos

### Ejercicio 1: Búsqueda Concurrente
Crea un buscador con `useTransition` que filtre 50,000 items sin bloquear el input. Muestra un indicador visual de "filtrando".

### Ejercicio 2: Suspense + use()
Crea una página de dashboard que use `use()` con `Suspense` para cargar 3 secciones independientes en paralelo (usuarios, métricas, notificaciones).

### Ejercicio 3: Formulario con useActionState
Implementa un formulario de registro con validación progresiva usando `useActionState`, mostrando errores por campo y estado global.

### Ejercicio 4: Optimistic UI
Combina `useTransition` con un patrón optimista: actualizar la UI inmediatamente y revertir si el servidor falla.

---

## FAQ

**¿use() reemplaza a useEffect para fetch?**
Para componentes que usan Suspense, sí. `use()` es declarativo y se integra con el modelo de concurrencia de React. Sin embargo, TanStack Query sigue siendo más completo (cache, retry, etc.).

**¿useActionState reemplaza a React Hook Form?**
No completamente. `useActionState` es ideal para formularios simples o con Server Actions. React Hook Form sigue siendo preferible para formularios complejos del lado del cliente.

**¿Puedo usar estos hooks sin Next.js?**
Sí. Todos estos hooks funcionan en aplicaciones React puras (con Vite, por ejemplo). No requieren framework de servidor.

**¿useTransition afecta el rendimiento?**
Mejora la experiencia percibida. Las actualizaciones transicionales se ejecutan con menor prioridad, permitiendo que el input del usuario responda al instante.

---

## Recursos

- [React 19 Blog Post](https://react.dev/blog/2024/12/05/react-19)
- [React Docs - useTransition](https://react.dev/reference/react/useTransition)
- [React Docs - useDeferredValue](https://react.dev/reference/react/useDeferredValue)
- [React Docs - use](https://react.dev/reference/react/use)
- [React Docs - useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)
- [React Docs - useActionState](https://react.dev/reference/react/useActionState)
