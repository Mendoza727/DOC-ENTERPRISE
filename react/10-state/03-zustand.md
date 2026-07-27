# 03 - Zustand

## Introducción

Zustand es una librería de gestión de estado minimalista y performante para React. Con una API basada en hooks y sin boilerplate, es la alternativa más popular a Redux para proyectos que necesitan estado global sin la complejidad de un framework de estado completo.

---

## Instalación

```bash
npm install zustand
```

---

## Store Básico

```typescript
// src/stores/counterStore.ts
import { create } from 'zustand';

interface CounterState {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
  incrementBy: (amount: number) => void;
}

/**
 * create() define el store y retorna un hook.
 * set() es la función para actualizar el estado.
 * No necesita Provider ni Context.
 */
export const useCounterStore = create<CounterState>((set) => ({
  // Estado inicial
  count: 0,

  // Acciones (mutaciones del estado)
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
  incrementBy: (amount) => set((state) => ({ count: state.count + amount })),
}));

// Uso en componente — sin Provider, directamente
export function Counter(): JSX.Element {
  const { count, increment, decrement, reset } = useCounterStore();

  return (
    <div>
      <p>Contador: {count}</p>
      <button onClick={increment}>+1</button>
      <button onClick={decrement}>-1</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}
```

---

## Store de Producción

```typescript
// src/stores/authStore.ts
import { create } from 'zustand';
import { authService } from '../services/auth.service';

interface User {
  id: string;
  email: string;
  name: string;
  role: 'admin' | 'user';
}

interface AuthState {
  // Estado
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  isLoading: boolean;

  // Acciones
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
  setUser: (user: User) => void;
  checkAuth: () => Promise<void>;
}

export const useAuthStore = create<AuthState>((set, get) => ({
  user: null,
  token: null,
  isAuthenticated: false,
  isLoading: false,

  login: async (email, password) => {
    set({ isLoading: true });
    try {
      const response = await authService.login({ email, password });
      set({
        user: response.user,
        token: response.token,
        isAuthenticated: true,
        isLoading: false,
      });
    } catch (error) {
      set({ isLoading: false });
      throw error;
    }
  },

  logout: () => {
    authService.logout();
    set({
      user: null,
      token: null,
      isAuthenticated: false,
    });
  },

  setUser: (user) => set({ user }),

  checkAuth: async () => {
    set({ isLoading: true });
    try {
      const user = await authService.me();
      set({ user, isAuthenticated: true, isLoading: false });
    } catch {
      // get() accede al estado actual dentro de una acción
      get().logout();
      set({ isLoading: false });
    }
  },
}));
```

---

## Selectores (Rendimiento)

```typescript
// SIN selector: el componente re-renderiza con CUALQUIER cambio del store
const { count } = useCounterStore(); // re-render si count O actions cambian

// CON selector: solo re-renderiza cuando count cambia
const count = useCounterStore((state) => state.count);
const increment = useCounterStore((state) => state.increment);
```

```mermaid
graph TD
    A[Store cambia] --> B{Selector?}
    B -->|Sin selector| C[Re-render SIEMPRE]
    B -->|Con selector| D{Valor seleccionado cambió?}
    D -->|Sí| E[Re-render]
    D -->|No| F[NO re-render]

    style C fill:#f44336,color:#fff
    style E fill:#FF9800,color:#fff
    style F fill:#4CAF50,color:#fff
```

### Múltiples Selectores

```typescript
// Seleccionar múltiples valores con shallow comparison
import { useShallow } from 'zustand/react/shallow';

// Solo re-renderiza si user O isAuthenticated cambian
const { user, isAuthenticated } = useAuthStore(
  useShallow((state) => ({
    user: state.user,
    isAuthenticated: state.isAuthenticated,
  }))
);
```

---

## Middleware

### persist - Persistencia en localStorage

```typescript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';

interface ThemeState {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

export const useThemeStore = create<ThemeState>()(
  persist(
    (set) => ({
      theme: 'light',
      toggleTheme: () =>
        set((state) => ({
          theme: state.theme === 'light' ? 'dark' : 'light',
        })),
    }),
    {
      name: 'theme-storage',           // key en localStorage
      storage: createJSONStorage(() => localStorage),
      // Seleccionar qué propiedades persistir (no guardar funciones)
      partialize: (state) => ({ theme: state.theme }),
    }
  )
);
```

### devtools - Integración con Redux DevTools

```typescript
import { devtools } from 'zustand/middleware';

export const useCartStore = create<CartState>()(
  devtools(
    (set) => ({
      items: [],
      addItem: (item) =>
        set(
          (state) => ({ items: [...state.items, item] }),
          false,
          'cart/addItem' // Nombre de la acción en DevTools
        ),
    }),
    { name: 'CartStore' } // Nombre del store en DevTools
  )
);
```

### Combinar Middleware

```typescript
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

export const useSettingsStore = create<SettingsState>()(
  devtools(
    persist(
      (set) => ({
        language: 'es',
        notifications: true,
        setLanguage: (lang) => set({ language: lang }, false, 'settings/setLanguage'),
        toggleNotifications: () =>
          set(
            (s) => ({ notifications: !s.notifications }),
            false,
            'settings/toggleNotifications'
          ),
      }),
      { name: 'settings-storage' }
    ),
    { name: 'SettingsStore' }
  )
);
```

### immer - Mutaciones inmutables con sintaxis mutable

```typescript
import { create } from 'zustand';
import { immer } from 'zustand/middleware/immer';

interface TodoState {
  todos: Todo[];
  addTodo: (text: string) => void;
  toggleTodo: (id: number) => void;
}

export const useTodoStore = create<TodoState>()(
  immer((set) => ({
    todos: [],

    // Con immer puedes "mutar" el estado directamente
    // Internamente crea una copia inmutable
    addTodo: (text) =>
      set((state) => {
        state.todos.push({ id: Date.now(), text, completed: false });
      }),

    toggleTodo: (id) =>
      set((state) => {
        const todo = state.todos.find((t) => t.id === id);
        if (todo) {
          todo.completed = !todo.completed; // Parece mutación, pero es inmutable
        }
      }),
  }))
);
```

---

## Slices Pattern (Stores Modulares)

```typescript
// src/stores/slices/userSlice.ts
import type { StateCreator } from 'zustand';

export interface UserSlice {
  user: User | null;
  setUser: (user: User | null) => void;
}

export const createUserSlice: StateCreator<
  UserSlice & CartSlice, // Tipo completo del store
  [],
  [],
  UserSlice
> = (set) => ({
  user: null,
  setUser: (user) => set({ user }),
});

// src/stores/slices/cartSlice.ts
export interface CartSlice {
  items: CartItem[];
  addItem: (item: CartItem) => void;
  clearCart: () => void;
}

export const createCartSlice: StateCreator<
  UserSlice & CartSlice,
  [],
  [],
  CartSlice
> = (set) => ({
  items: [],
  addItem: (item) => set((s) => ({ items: [...s.items, item] })),
  clearCart: () => set({ items: [] }),
});

// src/stores/appStore.ts - Combinar slices
import { create } from 'zustand';

export const useAppStore = create<UserSlice & CartSlice>()((...a) => ({
  ...createUserSlice(...a),
  ...createCartSlice(...a),
}));
```

---

## Acceso al Store fuera de React

```typescript
// Zustand permite acceder al store fuera de componentes React
// Útil en interceptors de Axios, funciones utilitarias, etc.

const token = useAuthStore.getState().token;
const logout = useAuthStore.getState().logout;

// Suscribirse a cambios
const unsubscribe = useAuthStore.subscribe(
  (state) => {
    console.log('Auth cambió:', state.isAuthenticated);
  }
);

// Ejemplo: en un interceptor de Axios
api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().token;
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

---

## Tabla Resumen de API

| API | Propósito |
|-----|-----------|
| `create(fn)` | Crear store y hook |
| `set(partial)` | Actualizar estado |
| `get()` | Leer estado actual dentro de acciones |
| `subscribe(fn)` | Escuchar cambios fuera de React |
| `getState()` | Leer estado fuera de React |
| `persist()` | Middleware de persistencia |
| `devtools()` | Middleware para Redux DevTools |
| `immer()` | Middleware para mutaciones "mutables" |

---

## Ejercicios Propuestos

1. **Básico:** Crea un store de tema con persist en localStorage
2. **Intermedio:** Implementa un carrito de compras con selectores optimizados
3. **Avanzado:** Crea un store modular con slices pattern para una app e-commerce
4. **Experto:** Implementa un store de autenticación con persist, devtools y acceso desde Axios interceptors

## Checklist

- [ ] Crear stores con tipado TypeScript
- [ ] Usar selectores para optimizar re-renders
- [ ] Implementar persist middleware
- [ ] Configurar devtools middleware
- [ ] Usar immer para estado complejo
- [ ] Aplicar slices pattern para modularidad
- [ ] Acceder al store fuera de React

## FAQ

**¿Zustand necesita Provider?**
No. A diferencia de Redux y Context, Zustand funciona sin Provider.

**¿Zustand vs Redux Toolkit?**
Zustand: menos boilerplate, más simple, ideal para equipos pequeños/medianos. Redux Toolkit: más estructurado, mejor para equipos grandes con convenciones estrictas.

## Enlaces

- [Zustand Docs](https://zustand-demo.pmnd.rs/)
- [Zustand GitHub](https://github.com/pmndrs/zustand)

---
> Siguiente: [04 - Redux Toolkit](./04-redux-toolkit.md)
