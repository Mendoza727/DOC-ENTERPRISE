# 04 - Redux Toolkit

## Introducción

Redux Toolkit (RTK) es la forma oficial y recomendada de usar Redux. Simplifica drásticamente la configuración, reduce el boilerplate y incluye utilidades como `createSlice`, `configureStore` y RTK Query. Es el estándar en proyectos enterprise.

---

## Instalación

```bash
npm install @reduxjs/toolkit react-redux
```

---

## Arquitectura Redux

```mermaid
graph LR
    A[Componente] -->|dispatch action| B[Store]
    B --> C[Reducer]
    C -->|nuevo estado| B
    B -->|useSelector| A
    D[Middleware] --> B

    style A fill:#61dafb,color:#000
    style B fill:#764abc,color:#fff
    style C fill:#FF9800,color:#fff
```

---

## configureStore

```typescript
// src/store/index.ts
import { configureStore } from '@reduxjs/toolkit';
import { authReducer } from './slices/authSlice';
import { cartReducer } from './slices/cartSlice';
import { uiReducer } from './slices/uiSlice';
import { apiSlice } from './api/apiSlice';

/**
 * configureStore configura automáticamente:
 * - Redux DevTools
 * - redux-thunk middleware
 * - Checks de inmutabilidad y serialización (en desarrollo)
 */
export const store = configureStore({
  reducer: {
    auth: authReducer,
    cart: cartReducer,
    ui: uiReducer,
    // RTK Query reducer
    [apiSlice.reducerPath]: apiSlice.reducer,
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware()
      // Agregar middleware de RTK Query
      .concat(apiSlice.middleware),
  devTools: import.meta.env.DEV, // Solo en desarrollo
});

// Tipos inferidos del store
export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

### Hooks Tipados

```typescript
// src/store/hooks.ts
import { useDispatch, useSelector, type TypedUseSelectorHook } from 'react-redux';
import type { RootState, AppDispatch } from './index';

/**
 * Hooks tipados para usar en toda la aplicación.
 * Evitan tener que tipar useSelector y useDispatch cada vez.
 */
export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

### Provider

```typescript
// src/main.tsx
import { Provider } from 'react-redux';
import { store } from './store';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

---

## createSlice

```typescript
// src/store/slices/authSlice.ts
import { createSlice, createAsyncThunk, type PayloadAction } from '@reduxjs/toolkit';
import { authService } from '../../services/auth.service';

interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user';
}

interface AuthState {
  user: User | null;
  token: string | null;
  isLoading: boolean;
  error: string | null;
}

const initialState: AuthState = {
  user: null,
  token: null,
  isLoading: false,
  error: null,
};

// Async Thunk: acción asíncrona con manejo de loading/success/error
export const loginUser = createAsyncThunk(
  'auth/login', // nombre único de la acción
  async (
    credentials: { email: string; password: string },
    { rejectWithValue }
  ) => {
    try {
      const response = await authService.login(credentials);
      return response; // Esto se pasa a fulfilled
    } catch (error) {
      // rejectWithValue pasa el error a rejected
      return rejectWithValue('Credenciales inválidas');
    }
  }
);

export const checkAuth = createAsyncThunk(
  'auth/check',
  async (_, { rejectWithValue }) => {
    try {
      return await authService.me();
    } catch {
      return rejectWithValue('Sesión expirada');
    }
  }
);

/**
 * createSlice genera automáticamente:
 * - Action creators tipados
 * - Reducer con manejo inmutable (usa Immer internamente)
 */
const authSlice = createSlice({
  name: 'auth',
  initialState,
  // Reducers síncronos
  reducers: {
    logout: (state) => {
      // Immer permite "mutar" el estado directamente
      state.user = null;
      state.token = null;
      state.error = null;
    },
    setUser: (state, action: PayloadAction<User>) => {
      state.user = action.payload;
    },
    clearError: (state) => {
      state.error = null;
    },
  },
  // Extra reducers para acciones asíncronas
  extraReducers: (builder) => {
    builder
      // Login
      .addCase(loginUser.pending, (state) => {
        state.isLoading = true;
        state.error = null;
      })
      .addCase(loginUser.fulfilled, (state, action) => {
        state.isLoading = false;
        state.user = action.payload.user;
        state.token = action.payload.token;
      })
      .addCase(loginUser.rejected, (state, action) => {
        state.isLoading = false;
        state.error = action.payload as string;
      })
      // Check auth
      .addCase(checkAuth.fulfilled, (state, action) => {
        state.user = action.payload;
      })
      .addCase(checkAuth.rejected, (state) => {
        state.user = null;
        state.token = null;
      });
  },
});

// Exportar acciones generadas automáticamente
export const { logout, setUser, clearError } = authSlice.actions;

// Exportar selectores
export const selectUser = (state: RootState) => state.auth.user;
export const selectIsAuthenticated = (state: RootState) => !!state.auth.user;
export const selectAuthLoading = (state: RootState) => state.auth.isLoading;

// Exportar reducer
export const authReducer = authSlice.reducer;
```

### Uso en Componentes

```typescript
import { useAppDispatch, useAppSelector } from '../store/hooks';
import { loginUser, logout, selectUser, selectAuthLoading } from '../store/slices/authSlice';

export function LoginPage(): JSX.Element {
  const dispatch = useAppDispatch();
  const user = useAppSelector(selectUser);
  const isLoading = useAppSelector(selectAuthLoading);

  const handleLogin = async (credentials: LoginCredentials) => {
    // dispatch retorna una promesa con unwrap() para manejar errores
    try {
      await dispatch(loginUser(credentials)).unwrap();
      navigate('/dashboard');
    } catch (error) {
      toast.error(error as string);
    }
  };

  return (
    <form onSubmit={handleSubmit(handleLogin)}>
      <button type="submit" disabled={isLoading}>
        {isLoading ? 'Cargando...' : 'Iniciar Sesión'}
      </button>
    </form>
  );
}
```

---

## Cart Slice (Ejemplo CRUD)

```typescript
// src/store/slices/cartSlice.ts
import { createSlice, type PayloadAction } from '@reduxjs/toolkit';

interface CartItem {
  id: number;
  name: string;
  price: number;
  quantity: number;
}

interface CartState {
  items: CartItem[];
}

const initialState: CartState = {
  items: [],
};

const cartSlice = createSlice({
  name: 'cart',
  initialState,
  reducers: {
    addItem: (state, action: PayloadAction<Omit<CartItem, 'quantity'>>) => {
      const existing = state.items.find((i) => i.id === action.payload.id);
      if (existing) {
        existing.quantity += 1; // Immer permite mutación directa
      } else {
        state.items.push({ ...action.payload, quantity: 1 });
      }
    },
    removeItem: (state, action: PayloadAction<number>) => {
      state.items = state.items.filter((i) => i.id !== action.payload);
    },
    updateQuantity: (
      state,
      action: PayloadAction<{ id: number; quantity: number }>
    ) => {
      const item = state.items.find((i) => i.id === action.payload.id);
      if (item) {
        item.quantity = action.payload.quantity;
      }
    },
    clearCart: (state) => {
      state.items = [];
    },
  },
});

export const { addItem, removeItem, updateQuantity, clearCart } = cartSlice.actions;

// Selectores memoizados con createSelector
import { createSelector } from '@reduxjs/toolkit';

const selectCartItems = (state: RootState) => state.cart.items;

export const selectCartTotal = createSelector(
  [selectCartItems],
  (items) => items.reduce((sum, item) => sum + item.price * item.quantity, 0)
);

export const selectCartCount = createSelector(
  [selectCartItems],
  (items) => items.reduce((sum, item) => sum + item.quantity, 0)
);

export const cartReducer = cartSlice.reducer;
```

---

## RTK Query

RTK Query es la solución integrada de Redux Toolkit para data fetching y caching. Genera automáticamente hooks, reducers y middleware.

```typescript
// src/store/api/apiSlice.ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';
import type { RootState } from '../index';

interface User {
  id: number;
  name: string;
  email: string;
}

interface CreateUserDTO {
  name: string;
  email: string;
}

export const apiSlice = createApi({
  reducerPath: 'api',
  baseQuery: fetchBaseQuery({
    baseUrl: '/api',
    // Adjuntar token automáticamente
    prepareHeaders: (headers, { getState }) => {
      const token = (getState() as RootState).auth.token;
      if (token) {
        headers.set('Authorization', `Bearer ${token}`);
      }
      return headers;
    },
  }),
  // Tags para invalidación de cache
  tagTypes: ['User', 'Product'],
  endpoints: (builder) => ({
    // GET /api/users
    getUsers: builder.query<User[], void>({
      query: () => '/users',
      providesTags: ['User'],
    }),

    // GET /api/users/:id
    getUser: builder.query<User, number>({
      query: (id) => `/users/${id}`,
      providesTags: (result, error, id) => [{ type: 'User', id }],
    }),

    // POST /api/users
    createUser: builder.mutation<User, CreateUserDTO>({
      query: (body) => ({
        url: '/users',
        method: 'POST',
        body,
      }),
      // Invalidar la lista de usuarios al crear uno nuevo
      invalidatesTags: ['User'],
    }),

    // PUT /api/users/:id
    updateUser: builder.mutation<User, { id: number; data: Partial<User> }>({
      query: ({ id, data }) => ({
        url: `/users/${id}`,
        method: 'PUT',
        body: data,
      }),
      invalidatesTags: (result, error, { id }) => [
        { type: 'User', id },
        'User',
      ],
    }),

    // DELETE /api/users/:id
    deleteUser: builder.mutation<void, number>({
      query: (id) => ({
        url: `/users/${id}`,
        method: 'DELETE',
      }),
      invalidatesTags: ['User'],
    }),
  }),
});

// Hooks auto-generados
export const {
  useGetUsersQuery,
  useGetUserQuery,
  useCreateUserMutation,
  useUpdateUserMutation,
  useDeleteUserMutation,
} = apiSlice;
```

### Uso de RTK Query en Componentes

```typescript
export function UserList(): JSX.Element {
  // Hook auto-generado con loading, error, data
  const { data: users, isLoading, error } = useGetUsersQuery();
  const [deleteUser, { isLoading: isDeleting }] = useDeleteUserMutation();

  if (isLoading) return <Spinner />;
  if (error) return <ErrorMessage />;

  return (
    <ul>
      {users?.map((user) => (
        <li key={user.id}>
          {user.name}
          <button
            onClick={() => deleteUser(user.id)}
            disabled={isDeleting}
          >
            Eliminar
          </button>
        </li>
      ))}
    </ul>
  );
}
```

---

## Estructura de Carpetas Recomendada

```
src/store/
  index.ts          # configureStore
  hooks.ts          # useAppDispatch, useAppSelector
  slices/
    authSlice.ts
    cartSlice.ts
    uiSlice.ts
  api/
    apiSlice.ts     # RTK Query base
    userApi.ts      # Endpoints de usuarios (injectEndpoints)
    productApi.ts   # Endpoints de productos
```

---

## Tabla Comparativa Redux vs Zustand

| Característica | Redux Toolkit | Zustand |
|----------------|---------------|---------|
| Boilerplate | Moderado | Mínimo |
| DevTools | Excelentes | Vía middleware |
| Middleware | Extenso ecosistema | Básico |
| Provider | Requerido | No requerido |
| Data fetching | RTK Query integrado | Externo (TanStack Query) |
| Immer | Integrado | Middleware opcional |
| Learning curve | Media | Baja |
| Ecosistema | Muy grande | Creciendo |
| Ideal para | Enterprise, equipos grandes | Proyectos medianos |

---

## Ejercicios Propuestos

1. **Básico:** Crea un slice de todos con CRUD y selectores memoizados
2. **Intermedio:** Implementa un carrito con createSlice y createSelector
3. **Avanzado:** Configura RTK Query con endpoints CRUD y tags de invalidación
4. **Experto:** Implementa optimistic updates con RTK Query `onQueryStarted`

## Checklist

- [ ] Configurar store con configureStore
- [ ] Crear hooks tipados (useAppDispatch, useAppSelector)
- [ ] Implementar slices con createSlice
- [ ] Usar createAsyncThunk para acciones asíncronas
- [ ] Crear selectores memoizados con createSelector
- [ ] Configurar RTK Query con endpoints
- [ ] Implementar invalidación de cache con tags

## FAQ

**¿Redux sigue siendo relevante en 2026?**
Sí. Redux Toolkit + RTK Query es una solución madura y completa, especialmente para proyectos enterprise con equipos grandes.

**¿RTK Query o TanStack Query?**
Si ya usas Redux, RTK Query. Si no, TanStack Query es más ligero y no requiere Redux.

## Enlaces

- [Redux Toolkit Docs](https://redux-toolkit.js.org/)
- [RTK Query Docs](https://redux-toolkit.js.org/rtk-query/overview)

---
> Siguiente: [05 - Jotai](./05-jotai.md)
