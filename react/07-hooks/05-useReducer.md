# 05 - useReducer

## Introducción

`useReducer` es una alternativa a `useState` para manejar estado complejo o con múltiples sub-valores relacionados. Sigue el patrón Flux/Redux: un **reducer** recibe el estado actual y una **acción**, y retorna el nuevo estado.

```tsx
const [state, dispatch] = useReducer(reducer, initialState);
```

---

## Anatomía

```mermaid
graph LR
    A[Componente] -->|"dispatch(action)"| B[Reducer]
    B -->|"nuevo estado"| A
    C[Estado Actual] --> B
    D[Acción] --> B

    style B fill:#4f46e5,color:white
```

### Estructura Básica

```tsx
// 1. Definir el estado
interface CounterState {
  count: number;
  min: number;
  max: number;
  step: number;
}

// 2. Definir las acciones (discriminated union)
type CounterAction =
  | { type: "INCREMENT" }
  | { type: "DECREMENT" }
  | { type: "RESET" }
  | { type: "SET"; payload: number }
  | { type: "SET_STEP"; payload: number };

// 3. Crear el reducer (función pura)
const counterReducer = (state: CounterState, action: CounterAction): CounterState => {
  switch (action.type) {
    case "INCREMENT":
      return {
        ...state,
        count: Math.min(state.count + state.step, state.max),
      };
    case "DECREMENT":
      return {
        ...state,
        count: Math.max(state.count - state.step, state.min),
      };
    case "RESET":
      return { ...state, count: 0 };
    case "SET":
      return { ...state, count: action.payload };
    case "SET_STEP":
      return { ...state, step: action.payload };
    default:
      return state;
  }
};

// 4. Estado inicial
const initialState: CounterState = {
  count: 0,
  min: -100,
  max: 100,
  step: 1,
};

// 5. Usar en el componente
const Counter = () => {
  const [state, dispatch] = useReducer(counterReducer, initialState);

  return (
    <div>
      <p>Contador: {state.count}</p>
      <p>Paso: {state.step}</p>
      <button onClick={() => dispatch({ type: "DECREMENT" })}>-</button>
      <button onClick={() => dispatch({ type: "INCREMENT" })}>+</button>
      <button onClick={() => dispatch({ type: "RESET" })}>Reset</button>
      <input
        type="number"
        value={state.step}
        onChange={(e) => dispatch({ type: "SET_STEP", payload: Number(e.target.value) })}
      />
    </div>
  );
};
```

---

## Ejemplo Real: Formulario Multi-Paso

```tsx
// Estado
interface FormState {
  step: number;
  data: {
    personalInfo: {
      nombre: string;
      email: string;
      telefono: string;
    };
    address: {
      calle: string;
      ciudad: string;
      codigoPostal: string;
      pais: string;
    };
    preferences: {
      newsletter: boolean;
      notifications: boolean;
      theme: "light" | "dark";
    };
  };
  errors: Record<string, string>;
  isSubmitting: boolean;
  isComplete: boolean;
}

// Acciones
type FormAction =
  | { type: "NEXT_STEP" }
  | { type: "PREV_STEP" }
  | { type: "GO_TO_STEP"; payload: number }
  | { type: "UPDATE_PERSONAL"; payload: Partial<FormState["data"]["personalInfo"]> }
  | { type: "UPDATE_ADDRESS"; payload: Partial<FormState["data"]["address"]> }
  | { type: "UPDATE_PREFERENCES"; payload: Partial<FormState["data"]["preferences"]> }
  | { type: "SET_ERRORS"; payload: Record<string, string> }
  | { type: "CLEAR_ERRORS" }
  | { type: "SUBMIT_START" }
  | { type: "SUBMIT_SUCCESS" }
  | { type: "SUBMIT_ERROR"; payload: string }
  | { type: "RESET" };

const TOTAL_STEPS = 3;

// Reducer
const formReducer = (state: FormState, action: FormAction): FormState => {
  switch (action.type) {
    case "NEXT_STEP":
      return {
        ...state,
        step: Math.min(state.step + 1, TOTAL_STEPS),
        errors: {},
      };
    case "PREV_STEP":
      return {
        ...state,
        step: Math.max(state.step - 1, 1),
        errors: {},
      };
    case "GO_TO_STEP":
      return { ...state, step: action.payload, errors: {} };
    case "UPDATE_PERSONAL":
      return {
        ...state,
        data: {
          ...state.data,
          personalInfo: { ...state.data.personalInfo, ...action.payload },
        },
      };
    case "UPDATE_ADDRESS":
      return {
        ...state,
        data: {
          ...state.data,
          address: { ...state.data.address, ...action.payload },
        },
      };
    case "UPDATE_PREFERENCES":
      return {
        ...state,
        data: {
          ...state.data,
          preferences: { ...state.data.preferences, ...action.payload },
        },
      };
    case "SET_ERRORS":
      return { ...state, errors: action.payload };
    case "CLEAR_ERRORS":
      return { ...state, errors: {} };
    case "SUBMIT_START":
      return { ...state, isSubmitting: true, errors: {} };
    case "SUBMIT_SUCCESS":
      return { ...state, isSubmitting: false, isComplete: true };
    case "SUBMIT_ERROR":
      return {
        ...state,
        isSubmitting: false,
        errors: { submit: action.payload },
      };
    case "RESET":
      return initialFormState;
    default:
      return state;
  }
};

const initialFormState: FormState = {
  step: 1,
  data: {
    personalInfo: { nombre: "", email: "", telefono: "" },
    address: { calle: "", ciudad: "", codigoPostal: "", pais: "" },
    preferences: { newsletter: false, notifications: true, theme: "light" },
  },
  errors: {},
  isSubmitting: false,
  isComplete: false,
};
```

---

## Ejemplo: Fetch con useReducer

```tsx
// Estado genérico para cualquier fetch
interface FetchState<T> {
  data: T | null;
  loading: boolean;
  error: string | null;
}

type FetchAction<T> =
  | { type: "FETCH_START" }
  | { type: "FETCH_SUCCESS"; payload: T }
  | { type: "FETCH_ERROR"; payload: string }
  | { type: "RESET" };

function fetchReducer<T>(state: FetchState<T>, action: FetchAction<T>): FetchState<T> {
  switch (action.type) {
    case "FETCH_START":
      return { ...state, loading: true, error: null };
    case "FETCH_SUCCESS":
      return { data: action.payload, loading: false, error: null };
    case "FETCH_ERROR":
      return { data: null, loading: false, error: action.payload };
    case "RESET":
      return { data: null, loading: false, error: null };
    default:
      return state;
  }
}

// Custom hook reutilizable
function useFetch<T>(url: string) {
  const [state, dispatch] = useReducer(fetchReducer<T>, {
    data: null,
    loading: true,
    error: null,
  });

  useEffect(() => {
    const controller = new AbortController();

    const fetchData = async () => {
      dispatch({ type: "FETCH_START" });
      try {
        const response = await fetch(url, { signal: controller.signal });
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const data = await response.json();
        dispatch({ type: "FETCH_SUCCESS", payload: data });
      } catch (err) {
        if (err instanceof DOMException && err.name === "AbortError") return;
        dispatch({
          type: "FETCH_ERROR",
          payload: err instanceof Error ? err.message : "Error",
        });
      }
    };

    fetchData();
    return () => controller.abort();
  }, [url]);

  return state;
}

// Uso
const UserList = () => {
  const { data: users, loading, error } = useFetch<User[]>("/api/users");

  if (loading) return <p>Cargando...</p>;
  if (error) return <p>Error: {error}</p>;
  return <ul>{users?.map(u => <li key={u.id}>{u.nombre}</li>)}</ul>;
};
```

---

## Lazy Initialization

Para estados iniciales costosos de calcular:

```tsx
const initializeState = (userId: string): FormState => {
  const savedData = localStorage.getItem(`form-${userId}`);
  if (savedData) {
    return JSON.parse(savedData);
  }
  return defaultFormState;
};

// Tercer argumento: función de inicialización
const [state, dispatch] = useReducer(formReducer, userId, initializeState);
// initializeState(userId) se ejecuta solo una vez
```

---

## useState vs useReducer

| Criterio | useState | useReducer |
|----------|----------|------------|
| Estado simple (boolean, string, number) | Preferido | Overkill |
| Múltiples sub-valores relacionados | Varios useState | Preferido |
| Transiciones de estado complejas | Difícil | Natural |
| Lógica de actualización reutilizable | No | Sí (el reducer es una función pura) |
| Testing | Más difícil | Fácil (función pura) |
| Debugging | console.log | Logger middleware, acción con type |
| Número de actualizaciones por evento | Múltiples setters | Un dispatch |

### Regla de Decisión

```mermaid
graph TD
    A["¿Cuántos valores de estado?"] -->|"1-2"| B["useState"]
    A -->|"3+"| C["¿Están relacionados?"]
    C -->|"No"| B
    C -->|"Sí"| D["¿Transiciones complejas?"]
    D -->|"No"| E["useState con objeto"]
    D -->|"Sí"| F["useReducer"]
```

---

## Patrón: Reducer + Context

```tsx
// Combinar useReducer con Context para estado semi-global

interface CartItem {
  id: string;
  nombre: string;
  precio: number;
  cantidad: number;
}

interface CartState {
  items: CartItem[];
  total: number;
}

type CartAction =
  | { type: "ADD_ITEM"; payload: Omit<CartItem, "cantidad"> }
  | { type: "REMOVE_ITEM"; payload: string }
  | { type: "UPDATE_QUANTITY"; payload: { id: string; cantidad: number } }
  | { type: "CLEAR" };

const cartReducer = (state: CartState, action: CartAction): CartState => {
  switch (action.type) {
    case "ADD_ITEM": {
      const existing = state.items.find((i) => i.id === action.payload.id);
      const items = existing
        ? state.items.map((i) =>
            i.id === action.payload.id ? { ...i, cantidad: i.cantidad + 1 } : i
          )
        : [...state.items, { ...action.payload, cantidad: 1 }];
      return { items, total: items.reduce((s, i) => s + i.precio * i.cantidad, 0) };
    }
    case "REMOVE_ITEM": {
      const items = state.items.filter((i) => i.id !== action.payload);
      return { items, total: items.reduce((s, i) => s + i.precio * i.cantidad, 0) };
    }
    case "UPDATE_QUANTITY": {
      const items = state.items.map((i) =>
        i.id === action.payload.id ? { ...i, cantidad: action.payload.cantidad } : i
      );
      return { items, total: items.reduce((s, i) => s + i.precio * i.cantidad, 0) };
    }
    case "CLEAR":
      return { items: [], total: 0 };
    default:
      return state;
  }
};

// Context
const CartContext = createContext<{
  state: CartState;
  dispatch: React.Dispatch<CartAction>;
} | null>(null);

export const CartProvider = ({ children }: { children: React.ReactNode }) => {
  const [state, dispatch] = useReducer(cartReducer, { items: [], total: 0 });

  const value = useMemo(() => ({ state, dispatch }), [state]);

  return <CartContext.Provider value={value}>{children}</CartContext.Provider>;
};

export const useCart = () => {
  const ctx = useContext(CartContext);
  if (!ctx) throw new Error("useCart debe usarse dentro de CartProvider");
  return ctx;
};
```

---

## Testing de Reducers

Una de las grandes ventajas de useReducer: el reducer es una función pura, fácil de testear sin React.

```tsx
import { describe, it, expect } from "vitest";

describe("cartReducer", () => {
  const initialState: CartState = { items: [], total: 0 };

  it("agrega un item nuevo", () => {
    const action: CartAction = {
      type: "ADD_ITEM",
      payload: { id: "1", nombre: "Camiseta", precio: 25 },
    };

    const newState = cartReducer(initialState, action);

    expect(newState.items).toHaveLength(1);
    expect(newState.items[0].cantidad).toBe(1);
    expect(newState.total).toBe(25);
  });

  it("incrementa cantidad si el item ya existe", () => {
    const stateWithItem: CartState = {
      items: [{ id: "1", nombre: "Camiseta", precio: 25, cantidad: 1 }],
      total: 25,
    };

    const action: CartAction = {
      type: "ADD_ITEM",
      payload: { id: "1", nombre: "Camiseta", precio: 25 },
    };

    const newState = cartReducer(stateWithItem, action);

    expect(newState.items).toHaveLength(1);
    expect(newState.items[0].cantidad).toBe(2);
    expect(newState.total).toBe(50);
  });

  it("limpia el carrito", () => {
    const stateWithItems: CartState = {
      items: [{ id: "1", nombre: "Item", precio: 10, cantidad: 3 }],
      total: 30,
    };

    const newState = cartReducer(stateWithItems, { type: "CLEAR" });

    expect(newState.items).toHaveLength(0);
    expect(newState.total).toBe(0);
  });
});
```

---

## Ejercicios Prácticos

### Ejercicio 1: Todo App con useReducer
Implementa una aplicación de tareas completa con: agregar, eliminar, toggle, editar, filtrar (all/active/completed) y limpiar completadas.

### Ejercicio 2: Wizard Multi-Paso
Crea un formulario de registro de 4 pasos con validación por paso, navegación, y persistencia en localStorage.

### Ejercicio 3: Undo/Redo
Extiende un reducer con funcionalidad de undo/redo manteniendo un historial de estados anteriores.

### Ejercicio 4: Reducer Middleware
Crea un wrapper que agregue logging automático a cualquier reducer, imprimiendo la acción y el estado antes/después.

---

## FAQ

**¿useReducer es mini-Redux?**
Conceptualmente sí, pero sin middleware, devtools, ni selectores. Para estado global complejo, usa Redux Toolkit o Zustand.

**¿Puedo usar async en un reducer?**
No. Los reducers deben ser funciones puras síncronas. Para operaciones async, despacha acciones desde un `useEffect` o usa un patrón middleware.

**¿dispatch causa re-render?**
Sí, cada dispatch que produce un estado diferente causa un re-render. Si el reducer retorna el mismo estado (`Object.is`), React hace bail-out.

---

## Recursos

- [React Docs - useReducer](https://react.dev/reference/react/useReducer)
- [React Docs - Extracting State Logic](https://react.dev/learn/extracting-state-logic-into-a-reducer)
- [Kent C. Dodds - Should I useState or useReducer?](https://kentcdodds.com/blog/should-i-usestate-or-usereducer)
