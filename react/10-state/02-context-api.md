# 02 - Context API

## Introducción

Context API es el mecanismo nativo de React para compartir estado entre componentes sin prop drilling. Es ideal para datos que cambian con poca frecuencia y son necesarios en muchos componentes: tema, idioma, autenticación, preferencias del usuario.

---

## Diagrama de Flujo

```mermaid
graph TD
    A["createContext()"] --> B["Provider (provee el valor)"]
    B --> C["Componente Intermedio (no necesita el dato)"]
    C --> D["useContext() - Consumer (accede al valor)"]
    C --> E["useContext() - Consumer (accede al valor)"]

    style A fill:#FF9800,color:#fff
    style B fill:#4CAF50,color:#fff
    style D fill:#2196F3,color:#fff
    style E fill:#2196F3,color:#fff
```

---

## Patrón Completo con TypeScript

### 1. Definir el Contexto

```typescript
// src/contexts/AuthContext.tsx
import { createContext, useContext, useState, useCallback } from 'react';

// Tipos del estado y acciones
interface User {
  id: string;
  email: string;
  name: string;
  role: 'admin' | 'user' | 'editor';
}

interface AuthState {
  user: User | null;
  isAuthenticated: boolean;
  isLoading: boolean;
}

interface AuthActions {
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
  updateProfile: (data: Partial<User>) => void;
}

// Combinar estado y acciones en el tipo del contexto
type AuthContextType = AuthState & AuthActions;

// Crear contexto con undefined como valor por defecto
// Esto nos permite detectar si se usa fuera del Provider
const AuthContext = createContext<AuthContextType | undefined>(undefined);
```

### 2. Crear el Provider

```typescript
// src/contexts/AuthContext.tsx (continuación)

interface AuthProviderProps {
  children: React.ReactNode;
}

export function AuthProvider({ children }: AuthProviderProps): JSX.Element {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(false);

  // useCallback para estabilizar la referencia de las funciones
  const login = useCallback(
    async (email: string, password: string): Promise<void> => {
      setIsLoading(true);
      try {
        const response = await authService.login({ email, password });
        setUser(response.user);
        localStorage.setItem('token', response.token);
      } catch (error) {
        throw error;
      } finally {
        setIsLoading(false);
      }
    },
    []
  );

  const logout = useCallback((): void => {
    setUser(null);
    localStorage.removeItem('token');
  }, []);

  const updateProfile = useCallback((data: Partial<User>): void => {
    setUser((prev) => (prev ? { ...prev, ...data } : null));
  }, []);

  // Construir el valor del contexto
  const value: AuthContextType = {
    user,
    isAuthenticated: user !== null,
    isLoading,
    login,
    logout,
    updateProfile,
  };

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
}
```

### 3. Crear el Hook Personalizado

```typescript
// src/contexts/AuthContext.tsx (continuación)

/**
 * Hook para acceder al contexto de autenticación.
 * Lanza error si se usa fuera del AuthProvider.
 */
export function useAuth(): AuthContextType {
  const context = useContext(AuthContext);

  if (context === undefined) {
    throw new Error(
      'useAuth debe usarse dentro de un <AuthProvider>. ' +
      'Verifica que el componente esté envuelto por el Provider.'
    );
  }

  return context;
}
```

### 4. Uso

```typescript
// src/main.tsx
export function App(): JSX.Element {
  return (
    <AuthProvider>
      <ThemeProvider>
        <Router />
      </ThemeProvider>
    </AuthProvider>
  );
}

// src/components/Navbar.tsx
export function Navbar(): JSX.Element {
  const { user, isAuthenticated, logout } = useAuth();

  return (
    <nav>
      {isAuthenticated ? (
        <>
          <span>Hola, {user?.name}</span>
          <button onClick={logout}>Cerrar Sesión</button>
        </>
      ) : (
        <Link to="/login">Iniciar Sesión</Link>
      )}
    </nav>
  );
}
```

---

## Context con useReducer

```typescript
// src/contexts/CartContext.tsx
interface CartItem {
  id: number;
  name: string;
  price: number;
  quantity: number;
}

interface CartState {
  items: CartItem[];
  total: number;
}

type CartAction =
  | { type: 'ADD_ITEM'; payload: Omit<CartItem, 'quantity'> }
  | { type: 'REMOVE_ITEM'; payload: { id: number } }
  | { type: 'UPDATE_QUANTITY'; payload: { id: number; quantity: number } }
  | { type: 'CLEAR_CART' };

function cartReducer(state: CartState, action: CartAction): CartState {
  switch (action.type) {
    case 'ADD_ITEM': {
      const existing = state.items.find((i) => i.id === action.payload.id);
      const items = existing
        ? state.items.map((i) =>
            i.id === action.payload.id
              ? { ...i, quantity: i.quantity + 1 }
              : i
          )
        : [...state.items, { ...action.payload, quantity: 1 }];

      return {
        items,
        total: items.reduce((sum, i) => sum + i.price * i.quantity, 0),
      };
    }

    case 'REMOVE_ITEM': {
      const items = state.items.filter((i) => i.id !== action.payload.id);
      return {
        items,
        total: items.reduce((sum, i) => sum + i.price * i.quantity, 0),
      };
    }

    case 'UPDATE_QUANTITY': {
      const items = state.items.map((i) =>
        i.id === action.payload.id
          ? { ...i, quantity: action.payload.quantity }
          : i
      );
      return {
        items,
        total: items.reduce((sum, i) => sum + i.price * i.quantity, 0),
      };
    }

    case 'CLEAR_CART':
      return { items: [], total: 0 };

    default:
      return state;
  }
}

// Crear contexto separando estado y dispatch
const CartStateContext = createContext<CartState | undefined>(undefined);
const CartDispatchContext = createContext<React.Dispatch<CartAction> | undefined>(
  undefined
);

export function CartProvider({ children }: { children: React.ReactNode }) {
  const [state, dispatch] = useReducer(cartReducer, { items: [], total: 0 });

  return (
    <CartStateContext.Provider value={state}>
      <CartDispatchContext.Provider value={dispatch}>
        {children}
      </CartDispatchContext.Provider>
    </CartStateContext.Provider>
  );
}

export function useCartState(): CartState {
  const context = useContext(CartStateContext);
  if (!context) throw new Error('useCartState debe usarse dentro de CartProvider');
  return context;
}

export function useCartDispatch(): React.Dispatch<CartAction> {
  const context = useContext(CartDispatchContext);
  if (!context) throw new Error('useCartDispatch debe usarse dentro de CartProvider');
  return context;
}
```

---

## Optimización: Separar Estado y Acciones

```mermaid
graph TD
    A["Un solo Context"] --> B["Todos los consumers re-renderizan"]
    A --> C["Problema de rendimiento"]

    D["State Context + Dispatch Context"] --> E["Solo re-renderizan los que leen estado"]
    D --> F["Dispatch nunca cambia de referencia"]

    style A fill:#f44336,color:#fff
    style D fill:#4CAF50,color:#fff
```

El patrón de separar en dos contextos (CartStateContext + CartDispatchContext) evita que componentes que solo disparan acciones se re-rendericen cuando cambia el estado.

---

## Composición de Providers

```typescript
// src/providers/AppProviders.tsx

/**
 * Componente que compone todos los providers de la aplicación.
 * Evita el "Provider Hell" en el componente raíz.
 */
interface AppProvidersProps {
  children: React.ReactNode;
}

export function AppProviders({ children }: AppProvidersProps): JSX.Element {
  return (
    <ErrorBoundary>
      <QueryClientProvider client={queryClient}>
        <AuthProvider>
          <ThemeProvider>
            <CartProvider>
              <NotificationProvider>
                {children}
              </NotificationProvider>
            </CartProvider>
          </ThemeProvider>
        </AuthProvider>
      </QueryClientProvider>
    </ErrorBoundary>
  );
}

// Uso limpio en main.tsx
ReactDOM.createRoot(document.getElementById('root')!).render(
  <AppProviders>
    <App />
  </AppProviders>
);
```

---

## Cuándo Usar y Cuándo No Usar Context

| Caso de Uso | ¿Context? | Mejor Alternativa |
|-------------|-----------|-------------------|
| Tema (dark/light) | Sí | - |
| Idioma/i18n | Sí | - |
| Autenticación | Sí | - |
| Datos de formulario | No | Props / useReducer local |
| Lista de productos del server | No | TanStack Query / SWR |
| Estado UI que cambia mucho | No | Zustand / Jotai |
| Preferencias del usuario | Sí | - |
| Estado de un modal | No | Props / estado local |

---

## Ejercicios Propuestos

1. **Básico:** Crea un ThemeContext con toggle entre dark/light y persistencia en localStorage
2. **Intermedio:** Implementa un CartContext con useReducer separando estado y dispatch
3. **Avanzado:** Crea un NotificationContext con queue de notificaciones y auto-dismiss
4. **Experto:** Implementa un sistema de permisos con PermissionContext y componente `<Can>`

## Checklist

- [ ] Crear contextos con TypeScript estricto
- [ ] Implementar hook personalizado con validación
- [ ] Separar estado y dispatch en dos contextos
- [ ] Componer providers en un componente dedicado
- [ ] Memoizar valores del contexto cuando sea necesario
- [ ] Evitar usar Context para estado que cambia frecuentemente

## FAQ

**¿Context causa re-renders innecesarios?**
Sí. Todos los consumidores de un contexto se re-renderizan cuando cambia CUALQUIER valor del contexto. Separa en múltiples contextos y usa useMemo en el value.

**¿Context reemplaza a Redux?**
Para casos simples (tema, auth), sí. Para estado complejo con muchos cambios, no. Redux/Zustand tienen optimizaciones de rendimiento superiores.

## Enlaces

- [React Context Docs](https://react.dev/learn/passing-data-deeply-with-context)
- [Before You Use Context](https://react.dev/learn/passing-data-deeply-with-context#before-you-use-context)

---
> Siguiente: [03 - Zustand](./03-zustand.md)
