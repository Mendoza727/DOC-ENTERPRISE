# 04 - Cheatsheet: State Management

[<< Anterior: TypeScript React](./03-typescript-react.md) | [Siguiente: Tailwind y Estilos >>](./05-tailwind-estilos.md)

---

## Explicacion Teorica

El **manejo de estado** en React determina como se almacenan, comparten y actualizan los datos a traves de una aplicacion. No existe una solucion unica: la eleccion depende del tipo de estado (local, compartido, servidor, URL) y la complejidad de la aplicacion. El ecosistema moderno ha evolucionado hacia soluciones mas simples y especializadas, alejandose del "store global para todo" hacia una separacion clara entre estado del cliente y estado del servidor.

Las cuatro categorias principales de estado son:
- **Estado local**: Pertenece a un componente (`useState`, `useReducer`)
- **Estado compartido**: Varios componentes lo necesitan (Context, Zustand, Redux)
- **Estado del servidor**: Datos de APIs remotas (TanStack Query, SWR)
- **Estado de URL**: Parametros de busqueda, rutas (URLSearchParams, nuqs)

---

## Cuando Usar / Cuando NO Usar Cada Solucion

| Solucion | Usar cuando | NO usar cuando |
|----------|-------------|----------------|
| useState/useReducer | Estado local de 1-2 componentes | Estado compartido entre ramas |
| Context API | Estado que cambia poco (tema, idioma, auth) | Estado que cambia frecuentemente (causa re-renders) |
| Zustand | Estado compartido sin boilerplate | Solo necesitas estado local |
| Redux Toolkit | Aplicacion grande con logica de negocio compleja | Proyectos pequenos o medianos |
| TanStack Query | Datos del servidor con cache y sync | Estado puramente del cliente |

---

## Ventajas y Desventajas

| Herramienta | Ventajas | Desventajas |
|-------------|----------|-------------|
| Context | Nativo, sin dependencias | Re-renders innecesarios, no escala |
| Zustand | Minimalista, sin providers, TS excelente | Menos ecosistema que Redux |
| Redux Toolkit | Ecosistema maduro, DevTools, middleware | Boilerplate aun significativo |
| TanStack Query | Cache, deduplicacion, revalidacion | Solo para estado del servidor |
| Jotai | Atomico, granular, sin providers | Menos conocido, paradigma diferente |

---

## Context API

```typescript
// 1. Definir tipos
type AuthState = {
  user: User | null;
  isAuthenticated: boolean;
  login: (credentials: Credentials) => Promise<void>;
  logout: () => void;
};

// 2. Crear contexto
const AuthContext = createContext<AuthState | null>(null);

// 3. Hook personalizado
function useAuth(): AuthState {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error('useAuth debe estar dentro de AuthProvider');
  return ctx;
}

// 4. Provider
function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);

  const login = useCallback(async (credentials: Credentials) => {
    const user = await authApi.login(credentials);
    setUser(user);
  }, []);

  const logout = useCallback(() => {
    authApi.logout();
    setUser(null);
  }, []);

  const value = useMemo(
    () => ({ user, isAuthenticated: !!user, login, logout }),
    [user, login, logout]
  );

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

// 5. Uso
function UserMenu() {
  const { user, logout } = useAuth();
  return user ? <button onClick={logout}>{user.name}</button> : <LoginButton />;
}
```

---

## Zustand

```typescript
// store/useCartStore.ts
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

type CartItem = { id: string; name: string; price: number; quantity: number };

type CartStore = {
  items: CartItem[];
  totalItems: number;
  totalPrice: number;
  addItem: (item: Omit<CartItem, 'quantity'>) => void;
  removeItem: (id: string) => void;
  updateQuantity: (id: string, quantity: number) => void;
  clearCart: () => void;
};

export const useCartStore = create<CartStore>()(
  devtools(
    persist(
      (set, get) => ({
        items: [],
        totalItems: 0,
        totalPrice: 0,

        addItem: (item) =>
          set((state) => {
            const existing = state.items.find((i) => i.id === item.id);
            const items = existing
              ? state.items.map((i) =>
                  i.id === item.id ? { ...i, quantity: i.quantity + 1 } : i
                )
              : [...state.items, { ...item, quantity: 1 }];
            return {
              items,
              totalItems: items.reduce((sum, i) => sum + i.quantity, 0),
              totalPrice: items.reduce((sum, i) => sum + i.price * i.quantity, 0),
            };
          }),

        removeItem: (id) =>
          set((state) => {
            const items = state.items.filter((i) => i.id !== id);
            return {
              items,
              totalItems: items.reduce((sum, i) => sum + i.quantity, 0),
              totalPrice: items.reduce((sum, i) => sum + i.price * i.quantity, 0),
            };
          }),

        updateQuantity: (id, quantity) =>
          set((state) => {
            const items = state.items.map((i) =>
              i.id === id ? { ...i, quantity } : i
            );
            return {
              items,
              totalItems: items.reduce((sum, i) => sum + i.quantity, 0),
              totalPrice: items.reduce((sum, i) => sum + i.price * i.quantity, 0),
            };
          }),

        clearCart: () => set({ items: [], totalItems: 0, totalPrice: 0 }),
      }),
      { name: 'cart-storage' }
    ),
    { name: 'CartStore' }
  )
);

// Selectores para evitar re-renders
const useCartItems = () => useCartStore((s) => s.items);
const useCartTotal = () => useCartStore((s) => s.totalPrice);
const useAddToCart = () => useCartStore((s) => s.addItem);

// Uso en componente
function CartBadge() {
  const totalItems = useCartStore((s) => s.totalItems);
  return <span className="badge">{totalItems}</span>;
}

function ProductCard({ product }: { product: Product }) {
  const addItem = useAddToCart();
  return (
    <div>
      <h3>{product.name}</h3>
      <button onClick={() => addItem(product)}>Agregar</button>
    </div>
  );
}
```

---

## Redux Toolkit

```typescript
// store/features/todosSlice.ts
import { createSlice, createAsyncThunk, PayloadAction } from '@reduxjs/toolkit';

type Todo = { id: string; title: string; completed: boolean };
type TodosState = { items: Todo[]; status: 'idle' | 'loading' | 'error'; error: string | null };

const initialState: TodosState = { items: [], status: 'idle', error: null };

export const fetchTodos = createAsyncThunk('todos/fetch', async () => {
  const res = await fetch('/api/todos');
  return res.json() as Promise<Todo[]>;
});

const todosSlice = createSlice({
  name: 'todos',
  initialState,
  reducers: {
    addTodo: (state, action: PayloadAction<string>) => {
      state.items.push({ id: crypto.randomUUID(), title: action.payload, completed: false });
    },
    toggleTodo: (state, action: PayloadAction<string>) => {
      const todo = state.items.find((t) => t.id === action.payload);
      if (todo) todo.completed = !todo.completed;
    },
    removeTodo: (state, action: PayloadAction<string>) => {
      state.items = state.items.filter((t) => t.id !== action.payload);
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchTodos.pending, (state) => { state.status = 'loading'; })
      .addCase(fetchTodos.fulfilled, (state, action) => {
        state.status = 'idle';
        state.items = action.payload;
      })
      .addCase(fetchTodos.rejected, (state, action) => {
        state.status = 'error';
        state.error = action.error.message ?? 'Error desconocido';
      });
  },
});

export const { addTodo, toggleTodo, removeTodo } = todosSlice.actions;
export default todosSlice.reducer;

// store/index.ts
import { configureStore } from '@reduxjs/toolkit';
import todosReducer from './features/todosSlice';

export const store = configureStore({
  reducer: { todos: todosReducer },
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;

// hooks tipados
import { useDispatch, useSelector } from 'react-redux';
export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();
```

---

## TanStack Query

```typescript
// hooks/useUsers.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

type User = { id: string; name: string; email: string };

// Keys tipadas
const userKeys = {
  all: ['users'] as const,
  lists: () => [...userKeys.all, 'list'] as const,
  list: (filters: UserFilters) => [...userKeys.lists(), filters] as const,
  details: () => [...userKeys.all, 'detail'] as const,
  detail: (id: string) => [...userKeys.details(), id] as const,
};

// Query: leer datos
export function useUsers(filters: UserFilters) {
  return useQuery({
    queryKey: userKeys.list(filters),
    queryFn: () => api.getUsers(filters),
    staleTime: 5 * 60 * 1000,       // 5 minutos antes de refetch
    gcTime: 10 * 60 * 1000,          // 10 minutos en cache
    placeholderData: keepPreviousData, // Mantener datos anteriores durante carga
  });
}

export function useUser(id: string) {
  return useQuery({
    queryKey: userKeys.detail(id),
    queryFn: () => api.getUser(id),
    enabled: !!id, // Solo ejecutar si hay id
  });
}

// Mutation: escribir datos
export function useCreateUser() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (data: CreateUserDto) => api.createUser(data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: userKeys.lists() });
    },
    // Optimistic update
    onMutate: async (newUser) => {
      await queryClient.cancelQueries({ queryKey: userKeys.lists() });
      const previous = queryClient.getQueryData(userKeys.lists());
      queryClient.setQueryData(userKeys.lists(), (old: User[] | undefined) =>
        old ? [...old, { ...newUser, id: 'temp' }] : [{ ...newUser, id: 'temp' }]
      );
      return { previous };
    },
    onError: (_err, _vars, context) => {
      queryClient.setQueryData(userKeys.lists(), context?.previous);
    },
  });
}

// Uso en componente
function UsersList() {
  const { data: users, isLoading, error } = useUsers({ page: 1 });
  const createUser = useCreateUser();

  if (isLoading) return <Spinner />;
  if (error) return <ErrorAlert error={error} />;

  return (
    <div>
      {users?.map(user => <UserCard key={user.id} user={user} />)}
      <button
        onClick={() => createUser.mutate({ name: 'Nuevo', email: 'n@e.com' })}
        disabled={createUser.isPending}
      >
        {createUser.isPending ? 'Creando...' : 'Crear Usuario'}
      </button>
    </div>
  );
}
```

---

## Diagrama: Arbol de Decision

```mermaid
graph TD
    A[Necesito manejar estado] --> B{Que tipo de estado?}
    B -->|Datos del servidor| C[TanStack Query / SWR]
    B -->|Estado del cliente| D{Cuantos componentes lo usan?}
    D -->|1-2 componentes| E[useState / useReducer]
    D -->|Varios componentes| F{Cambia frecuentemente?}
    F -->|No - tema, auth, idioma| G[Context API]
    F -->|Si - UI, formularios| H{Complejidad del proyecto?}
    H -->|Pequeno-mediano| I[Zustand]
    H -->|Grande, equipo grande| J[Redux Toolkit]
    B -->|Estado de URL| K[nuqs / URLSearchParams]
    B -->|Estado de formulario| L[React Hook Form / Zod]
```

```mermaid
graph LR
    subgraph "Estado del Cliente"
        A[useState] --> B[useReducer]
        B --> C[Context]
        C --> D[Zustand]
        D --> E[Redux Toolkit]
    end
    subgraph "Estado del Servidor"
        F[fetch + useEffect] --> G[SWR]
        G --> H[TanStack Query]
    end
    style A fill:#d4edda
    style D fill:#d4edda
    style H fill:#d4edda
```

---

## Tabla Comparativa Detallada

| Criterio | Context | Zustand | Redux Toolkit | TanStack Query |
|----------|---------|---------|---------------|----------------|
| Bundle size | 0 KB (nativo) | ~1 KB | ~11 KB | ~13 KB |
| Boilerplate | Medio | Minimo | Medio-Alto | Bajo |
| DevTools | React DevTools | Zustand DevTools | Redux DevTools | React Query DevTools |
| Middleware | No | Si (persist, devtools) | Si (thunk, saga) | No aplica |
| Selectores | No (re-render total) | Si (granular) | Si (reselect) | Automatico |
| SSR | Manual | Manual | Si | Si |
| Persistencia | Manual | Plugin persist | Plugin | Cache automatico |
| Curva aprendizaje | Baja | Baja | Media-Alta | Media |
| Caso ideal | Auth, tema | Estado UI global | Apps enterprise | Server state |

---

## Errores Comunes

### 1. Usar Context para todo

```typescript
// MAL - Context para estado que cambia cada keystroke
const SearchContext = createContext<{ query: string; setQuery: (q: string) => void }>(/*...*/);
// Cada cambio re-renderiza TODOS los consumidores

// BIEN - Zustand con selectores
const useSearchStore = create<SearchState>((set) => ({
  query: '',
  setQuery: (query: string) => set({ query }),
}));
// Solo re-renderiza componentes que usan 'query'
```

### 2. No separar estado servidor vs cliente

```typescript
// MAL - Redux para datos de API
dispatch(fetchUsers()); // Reinventar cache, loading, error...

// BIEN - TanStack Query para servidor
const { data: users } = useQuery({ queryKey: ['users'], queryFn: fetchUsers });
```

### 3. Store monolitico

```typescript
// MAL - un store con todo
const useStore = create((set) => ({
  user: null, cart: [], theme: 'light', notifications: [], filters: {},
  // 50 acciones...
}));

// BIEN - stores separados por dominio
const useAuthStore = create(/* ... */);
const useCartStore = create(/* ... */);
const useUIStore = create(/* ... */);
```

---

## Buenas Practicas

1. **Separar estado servidor vs cliente** - TanStack Query para API, Zustand para UI
2. **Selectores granulares** - Nunca suscribirse al store completo
3. **Stores por dominio** - Un store por feature, no un mega-store
4. **Derivar estado** - Calcular valores derivados, no almacenarlos
5. **Tipar todo** - Stores, acciones y selectores con TypeScript
6. **Persistencia selectiva** - Solo persistir lo necesario (no todo el store)
7. **DevTools en desarrollo** - Siempre activar para debugging
8. **Evitar prop drilling** - Pero tampoco globalizar estado local

---

## Checklist State Management

- [ ] Estado clasificado correctamente (servidor vs cliente vs URL)
- [ ] TanStack Query para datos de API con cache y revalidacion
- [ ] Zustand o Redux para estado global del cliente
- [ ] Context solo para estado que cambia infrecuentemente
- [ ] Selectores granulares configurados para evitar re-renders
- [ ] Stores separados por dominio funcional
- [ ] DevTools habilitadas en desarrollo
- [ ] Persistencia configurada solo para datos necesarios
- [ ] TypeScript estricto en stores y acciones
- [ ] Sin duplicacion entre estado del servidor y estado local

---

## Errores Comunes en Entrevistas

1. **No conocer TanStack Query** - Es el estandar actual para server state
2. **Proponer Redux para todo** - Demuestra falta de criterio sobre alternativas modernas
3. **No saber la diferencia entre server state y client state** - Concepto fundamental
4. **No poder explicar selectores** - Son clave para rendimiento en stores globales
5. **Ignorar Context API** - Es valido para casos simples, no hay que descartarlo

---

## Enlaces Oficiales

- [Zustand](https://zustand-demo.pmnd.rs/)
- [Redux Toolkit](https://redux-toolkit.js.org/)
- [TanStack Query](https://tanstack.com/query/latest)
- [React Context](https://react.dev/reference/react/useContext)
- [Jotai](https://jotai.org/)

---

[<< Anterior: TypeScript React](./03-typescript-react.md) | [Siguiente: Tailwind y Estilos >>](./05-tailwind-estilos.md)
