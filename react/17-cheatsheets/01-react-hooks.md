# 01 - Cheatsheet: React Hooks

[<< Anterior: README](./README.md) | [Siguiente: Next.js 15 >>](./02-nextjs.md)

---

## Explicacion Teorica

Los **React Hooks** son funciones que permiten usar estado, efectos secundarios y otras caracteristicas de React en componentes funcionales. Introducidos en React 16.8, eliminaron la necesidad de componentes de clase para la mayoria de los casos de uso. Los hooks siguen dos reglas fundamentales: solo pueden llamarse en el nivel superior de un componente (no dentro de condicionales o bucles) y solo pueden usarse dentro de componentes funcionales o custom hooks.

Los hooks resuelven problemas historicos como la "wrapper hell" de HOCs, la complejidad de render props y la dificultad de reutilizar logica con estado entre componentes. Cada hook tiene un proposito especifico y puede combinarse con otros para crear patrones avanzados.

---

## Cuando Usar / Cuando NO Usar

### Usar hooks cuando:
- Necesitas estado local en un componente funcional
- Requieres efectos secundarios (fetching, suscripciones, DOM)
- Quieres reutilizar logica con estado entre componentes
- Necesitas optimizar rendimiento con memoizacion
- Trabajas con refs para acceder al DOM o almacenar valores mutables

### NO usar hooks cuando:
- Un componente es puramente presentacional sin estado
- La logica puede resolverse con props simples
- Usas `useMemo`/`useCallback` prematuramente sin medir rendimiento
- El estado deberia vivir en un gestor de estado global

---

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Codigo mas conciso que clases | Curva de aprendizaje con `useEffect` |
| Composicion de logica reutilizable | Closures stale si no se manejan bien |
| Mejor tree-shaking y minificacion | Reglas estrictas de orden de llamada |
| Testing mas sencillo | Dependencias de `useEffect` complejas |
| Patron mental mas funcional | Exceso de re-renders si se usan mal |

---

## Referencia Rapida de Hooks

### useState

```typescript
// Basico
const [count, setCount] = useState(0);
const [user, setUser] = useState<User | null>(null);

// Actualizacion funcional (depende del valor anterior)
setCount(prev => prev + 1);

// Inicializacion lazy (calculo costoso solo en primer render)
const [data, setData] = useState(() => computeExpensiveValue());

// Estado con objetos (siempre crear nuevo objeto)
const [form, setForm] = useState({ name: '', email: '' });
setForm(prev => ({ ...prev, name: 'Juan' }));
```

### useEffect

```typescript
// Ejecutar en cada render
useEffect(() => { /* ... */ });

// Solo al montar
useEffect(() => { /* ... */ }, []);

// Cuando cambian dependencias
useEffect(() => { /* ... */ }, [userId, page]);

// Con cleanup
useEffect(() => {
  const controller = new AbortController();
  fetch(`/api/users/${id}`, { signal: controller.signal })
    .then(res => res.json())
    .then(setUser);
  return () => controller.abort();
}, [id]);

// Suscripcion a eventos
useEffect(() => {
  const handler = (e: KeyboardEvent) => {
    if (e.key === 'Escape') onClose();
  };
  window.addEventListener('keydown', handler);
  return () => window.removeEventListener('keydown', handler);
}, [onClose]);
```

### useRef

```typescript
// Referencia al DOM
const inputRef = useRef<HTMLInputElement>(null);
const focusInput = () => inputRef.current?.focus();

// Valor mutable que NO causa re-render
const renderCount = useRef(0);
useEffect(() => { renderCount.current += 1; });

// Referencia al valor anterior
function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T | undefined>(undefined);
  useEffect(() => { ref.current = value; });
  return ref.current;
}

// Timer reference
const intervalRef = useRef<ReturnType<typeof setInterval>>();
```

### useMemo

```typescript
// Memoizar calculo costoso
const sortedItems = useMemo(
  () => items.sort((a, b) => a.price - b.price),
  [items]
);

// Memoizar objeto para evitar re-renders en hijos
const filters = useMemo(
  () => ({ category, minPrice, maxPrice }),
  [category, minPrice, maxPrice]
);

// Memoizar componente derivado
const chartData = useMemo(
  () => rawData.map(transformForChart).filter(isValid),
  [rawData]
);
```

### useCallback

```typescript
// Memoizar funcion para componentes hijos con React.memo
const handleSubmit = useCallback(
  async (data: FormData) => {
    await api.save(data);
    refetch();
  },
  [refetch]
);

// Event handler estable
const handleClick = useCallback((id: string) => {
  setSelected(prev => prev.includes(id)
    ? prev.filter(x => x !== id)
    : [...prev, id]
  );
}, []);

// Con useCallback + useRef para funciones que no necesitan re-render
const callbackRef = useRef(onChange);
callbackRef.current = onChange;
const stableCallback = useCallback(
  (...args: Parameters<typeof onChange>) => callbackRef.current(...args),
  []
);
```

### useReducer

```typescript
// Definir tipos
type State = { count: number; step: number };
type Action =
  | { type: 'increment' }
  | { type: 'decrement' }
  | { type: 'setStep'; payload: number }
  | { type: 'reset' };

const initialState: State = { count: 0, step: 1 };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'increment':
      return { ...state, count: state.count + state.step };
    case 'decrement':
      return { ...state, count: state.count - state.step };
    case 'setStep':
      return { ...state, step: action.payload };
    case 'reset':
      return initialState;
    default:
      return state;
  }
}

// Uso en componente
const [state, dispatch] = useReducer(reducer, initialState);
dispatch({ type: 'increment' });
dispatch({ type: 'setStep', payload: 5 });
```

### useContext

```typescript
// Crear contexto tipado
type Theme = 'light' | 'dark';
type ThemeContextType = {
  theme: Theme;
  toggleTheme: () => void;
};

const ThemeContext = createContext<ThemeContextType | null>(null);

// Hook personalizado para consumir contexto
function useTheme(): ThemeContextType {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme debe usarse dentro de ThemeProvider');
  return ctx;
}

// Provider
function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>('light');
  const toggleTheme = useCallback(
    () => setTheme(t => (t === 'light' ? 'dark' : 'light')),
    []
  );
  const value = useMemo(() => ({ theme, toggleTheme }), [theme, toggleTheme]);
  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}
```

---

## Custom Hooks

### Ejemplo Simple: useLocalStorage

```typescript
function useLocalStorage<T>(key: string, initialValue: T) {
  const [storedValue, setStoredValue] = useState<T>(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? (JSON.parse(item) as T) : initialValue;
    } catch {
      return initialValue;
    }
  });

  const setValue = useCallback(
    (value: T | ((val: T) => T)) => {
      setStoredValue(prev => {
        const valueToStore = value instanceof Function ? value(prev) : value;
        window.localStorage.setItem(key, JSON.stringify(valueToStore));
        return valueToStore;
      });
    },
    [key]
  );

  return [storedValue, setValue] as const;
}
```

### Ejemplo Empresarial: useApi

```typescript
type UseApiState<T> = {
  data: T | null;
  error: Error | null;
  isLoading: boolean;
};

function useApi<T>(url: string, options?: RequestInit): UseApiState<T> & { refetch: () => void } {
  const [state, setState] = useState<UseApiState<T>>({
    data: null,
    error: null,
    isLoading: true,
  });

  const fetchData = useCallback(async () => {
    setState(prev => ({ ...prev, isLoading: true, error: null }));
    try {
      const controller = new AbortController();
      const res = await fetch(url, { ...options, signal: controller.signal });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      setState({ data, error: null, isLoading: false });
    } catch (err) {
      if (err instanceof Error && err.name !== 'AbortError') {
        setState({ data: null, error: err, isLoading: false });
      }
    }
  }, [url, options]);

  useEffect(() => { fetchData(); }, [fetchData]);

  return { ...state, refetch: fetchData };
}

// Uso
function UserProfile({ id }: { id: string }) {
  const { data: user, isLoading, error, refetch } = useApi<User>(`/api/users/${id}`);

  if (isLoading) return <Skeleton />;
  if (error) return <ErrorAlert error={error} onRetry={refetch} />;
  return <ProfileCard user={user!} />;
}
```

---

## Diagrama de Flujo de Hooks

```mermaid
graph TD
    A[Componente se renderiza] --> B{Tiene useState?}
    B -->|Si| C[Inicializa/recupera estado]
    B -->|No| D[Continua render]
    C --> D
    D --> E{Tiene useRef?}
    E -->|Si| F[Crea/recupera ref]
    E -->|No| G[Continua]
    F --> G
    G --> H[Retorna JSX]
    H --> I{Tiene useEffect?}
    I -->|Si| J{Dependencias cambiaron?}
    I -->|No| K[Fin del ciclo]
    J -->|Si| L[Ejecuta cleanup anterior]
    J -->|No| K
    L --> M[Ejecuta efecto]
    M --> K
```

```mermaid
graph LR
    A[useState] -->|Estado simple| B[Valor + Setter]
    C[useReducer] -->|Estado complejo| D[State + Dispatch]
    E[useContext] -->|Estado compartido| F[Valor del contexto]
    G[useRef] -->|Valor mutable| H[Ref object]
    I[useMemo] -->|Valor cacheado| J[Resultado memoizado]
    K[useCallback] -->|Funcion cacheada| L[Funcion memoizada]
```

---

## Errores Comunes

### 1. Olvidar dependencias en useEffect

```typescript
// MAL - dependencia faltante
useEffect(() => {
  fetchUser(userId); // userId no esta en deps
}, []);

// BIEN
useEffect(() => {
  fetchUser(userId);
}, [userId]);
```

### 2. Mutar estado directamente

```typescript
// MAL - mutacion directa
const [items, setItems] = useState([1, 2, 3]);
items.push(4); // NO provoca re-render

// BIEN - nuevo array
setItems(prev => [...prev, 4]);
```

### 3. useEffect como controlador de eventos

```typescript
// MAL - useEffect para responder a clicks
useEffect(() => {
  if (submitted) {
    sendForm(data);
    setSubmitted(false);
  }
}, [submitted]);

// BIEN - handler directo
const handleSubmit = () => sendForm(data);
```

### 4. useMemo/useCallback innecesarios

```typescript
// MAL - memoizacion sin beneficio
const name = useMemo(() => `${first} ${last}`, [first, last]);

// BIEN - calculo simple, no necesita memoizacion
const name = `${first} ${last}`;
```

### 5. Closure stale con useState

```typescript
// MAL - closure captura valor viejo
const handleClick = () => setCount(count + 1);
// Si se llama 3 veces rapido, solo incrementa 1

// BIEN - updater function
const handleClick = () => setCount(prev => prev + 1);
```

---

## Buenas Practicas

1. **Nombrar custom hooks con `use`** - Siempre empezar con `use` para que el linter detecte errores
2. **Extraer logica a custom hooks** - Si un componente tiene mas de 2-3 hooks, extraer a un hook
3. **Usar updater functions** - Cuando el nuevo estado depende del anterior
4. **Tipar correctamente** - Usar genericos en `useState<T>` y `useRef<T>`
5. **Cleanup en useEffect** - Siempre limpiar suscripciones, timers y fetch
6. **Evitar objetos/arrays en deps** - Usar `useMemo` para referencias estables
7. **useReducer para estado complejo** - Mas de 3 estados relacionados
8. **No sincronizar estado** - Evitar `useEffect` para derivar estado de props

---

## Tabla Comparativa: Cuando Usar Cada Hook

| Necesidad | Hook | Alternativa |
|-----------|------|-------------|
| Estado simple (boolean, number, string) | `useState` | - |
| Estado complejo (multiples transiciones) | `useReducer` | Zustand |
| Efecto secundario | `useEffect` | TanStack Query para fetch |
| Referencia DOM | `useRef` | callback ref |
| Valor mutable sin re-render | `useRef` | variable fuera del componente |
| Calculo costoso cacheado | `useMemo` | Mover fuera del componente |
| Funcion estable para hijo memo | `useCallback` | `useRef` + callback |
| Estado compartido en arbol | `useContext` | Zustand, Jotai |
| Logica reutilizable | Custom Hook | HOC, render props |

---

## Checklist de Hooks

- [ ] Cada `useEffect` tiene un unico proposito claro
- [ ] Todas las dependencias estan declaradas correctamente
- [ ] Los efectos con suscripciones tienen funcion de cleanup
- [ ] `useMemo` y `useCallback` se usan solo donde hay beneficio medible
- [ ] Los custom hooks empiezan con `use` y siguen las reglas de hooks
- [ ] El estado derivable se calcula durante el render, no con `useEffect`
- [ ] `useReducer` se usa cuando hay mas de 3 estados relacionados
- [ ] Los contextos tienen un hook helper con validacion de provider
- [ ] Las refs de DOM usan el tipo correcto (`HTMLInputElement`, etc.)
- [ ] No hay llamadas a hooks dentro de condicionales o bucles

---

## Errores Comunes en Entrevistas

1. **No saber explicar el array de dependencias** - Muchos candidatos no pueden explicar por que existe
2. **Confundir useRef con useState** - useRef no provoca re-render
3. **No saber cuando useCallback es necesario** - Solo cuando se pasa a componentes memoizados
4. **Olvidar que useEffect se ejecuta despues del paint** - No es lo mismo que componentDidMount
5. **No mencionar las reglas de hooks** - Solo en nivel superior, solo en componentes/hooks

---

## Enlaces Oficiales

- [React Hooks Reference](https://react.dev/reference/react/hooks)
- [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [Built-in Hooks](https://react.dev/reference/react)
- [Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [useEffect Guide](https://react.dev/learn/synchronizing-with-effects)

---

[<< Anterior: README](./README.md) | [Siguiente: Next.js 15 >>](./02-nextjs.md)
