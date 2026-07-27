# 04 - SWR (Stale-While-Revalidate)

## Introducción

SWR es una librería de Vercel para data fetching en React. Su nombre viene de la estrategia HTTP `stale-while-revalidate`: primero devuelve datos del cache (stale), luego hace un fetch (revalidate), y finalmente actualiza con los datos frescos. Es más ligera que TanStack Query y está optimizada para Next.js.

---

## Instalación

```bash
npm install swr
```

---

## Diagrama de la Estrategia SWR

```mermaid
sequenceDiagram
    participant C as Componente
    participant Cache as Cache SWR
    participant API as API Server

    C->>Cache: useSWR('/api/users')
    alt Cache disponible
        Cache->>C: Datos stale (inmediato)
    end
    Cache->>API: Revalidar (fetch)
    API->>Cache: Datos frescos
    Cache->>C: Actualizar UI con datos frescos

    Note over C: El usuario ve datos instantáneamente
    Note over C: La UI se actualiza cuando llegan datos frescos
```

---

## useSWR Básico

```typescript
// src/hooks/useUsers.ts
import useSWR from 'swr';

interface User {
  id: number;
  name: string;
  email: string;
}

/**
 * Fetcher genérico — SWR requiere una función fetcher separada.
 * La key de useSWR se pasa como primer argumento al fetcher.
 */
const fetcher = async <T>(url: string): Promise<T> => {
  const response = await fetch(url);
  if (!response.ok) {
    throw new Error(`Error ${response.status}: ${response.statusText}`);
  }
  return response.json();
};

export function useUsers() {
  const { data, error, isLoading, isValidating, mutate } = useSWR<User[]>(
    '/api/users',  // key: identificador único + URL del fetch
    fetcher        // función que realiza la petición
  );

  return {
    users: data,
    isLoading,        // true en la primera carga (sin cache)
    isValidating,     // true durante cualquier revalidación
    isError: !!error,
    error,
    refresh: mutate,  // función para forzar revalidación
  };
}
```

### Uso en Componente

```typescript
export function UserList(): JSX.Element {
  const { users, isLoading, isError, error, refresh } = useUsers();

  if (isLoading) return <Spinner />;
  if (isError) return <ErrorMessage message={error.message} />;

  return (
    <div>
      <button onClick={() => refresh()}>Actualizar</button>
      <ul>
        {users?.map((user) => (
          <li key={user.id}>{user.name} - {user.email}</li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Configuración Global

```typescript
// src/main.tsx
import { SWRConfig } from 'swr';

// Fetcher global que usa Axios
const globalFetcher = async (url: string) => {
  const { data } = await api.get(url);
  return data;
};

export function App(): JSX.Element {
  return (
    <SWRConfig
      value={{
        fetcher: globalFetcher,
        // Revalidar al volver a la pestaña
        revalidateOnFocus: true,
        // Revalidar al reconectar
        revalidateOnReconnect: true,
        // No revalidar automáticamente al montar si hay cache
        revalidateIfStale: true,
        // Retry con backoff exponencial
        errorRetryCount: 3,
        // Deduplicar peticiones en un intervalo de 2 segundos
        dedupingInterval: 2000,
        // Intervalo de revalidación (polling) — 0 = deshabilitado
        refreshInterval: 0,
      }}
    >
      <Router />
    </SWRConfig>
  );
}
```

---

## useSWR con Parámetros

```typescript
// Key dinámica: cuando cambia el parámetro, SWR hace un nuevo fetch
export function useUser(userId: string | null) {
  const { data, error, isLoading } = useSWR<User>(
    // Si userId es null, SWR no ejecuta el fetch (query condicional)
    userId ? `/api/users/${userId}` : null
  );

  return { user: data, isLoading, error };
}

// Key como array (para keys complejas)
export function useProducts(category: string, page: number) {
  return useSWR<PaginatedResponse<Product>>(
    ['/api/products', category, page],
    // El fetcher recibe la key completa
    ([url, cat, pg]) => fetchProducts(url, { category: cat, page: pg })
  );
}
```

---

## Mutate - Actualización del Cache

### Mutate Bound (de la instancia)

```typescript
export function useCreateUser() {
  const { mutate } = useSWR<User[]>('/api/users');

  const createUser = async (newUser: CreateUserDTO): Promise<void> => {
    // Optimistic update: actualizar cache antes del fetch
    await mutate(
      async (currentData) => {
        const { data } = await api.post<User>('/api/users', newUser);
        // Retornar los datos actualizados
        return [...(currentData ?? []), data];
      },
      {
        // Optimistic: actualizar la UI inmediatamente
        optimisticData: (current) => [
          ...(current ?? []),
          { ...newUser, id: Date.now() } as User,
        ],
        // Revalidar después para asegurar consistencia
        revalidate: true,
        // No revertir en caso de error (false = revertir)
        rollbackOnError: true,
      }
    );
  };

  return { createUser };
}
```

### Mutate Global

```typescript
import { mutate } from 'swr';

// Revalidar una key específica desde cualquier lugar
async function onUserUpdated(): Promise<void> {
  // Forzar revalidación de la lista de usuarios
  await mutate('/api/users');
}

// Revalidar múltiples keys que coincidan
async function onGlobalChange(): Promise<void> {
  // Revalidar todas las keys que empiecen con /api/
  await mutate(
    (key) => typeof key === 'string' && key.startsWith('/api/'),
    undefined,
    { revalidate: true }
  );
}

// Actualizar cache directamente sin revalidar
mutate('/api/users', updatedUsers, { revalidate: false });
```

---

## Paginación

```typescript
import useSWR from 'swr';

interface PaginatedResponse<T> {
  items: T[];
  total: number;
  page: number;
  totalPages: number;
}

export function usePaginatedProducts(page: number) {
  const { data, error, isLoading } = useSWR<PaginatedResponse<Product>>(
    `/api/products?page=${page}&limit=20`
  );

  return {
    products: data?.items ?? [],
    total: data?.total ?? 0,
    totalPages: data?.totalPages ?? 0,
    isLoading,
    error,
  };
}
```

### Infinite Loading con useSWRInfinite

```typescript
import useSWRInfinite from 'swr/infinite';

export function useInfiniteProducts() {
  const getKey = (pageIndex: number, previousPageData: Product[] | null) => {
    // Si la página anterior no tiene datos, hemos llegado al final
    if (previousPageData && previousPageData.length === 0) return null;
    return `/api/products?page=${pageIndex + 1}&limit=20`;
  };

  const { data, error, size, setSize, isLoading, isValidating } =
    useSWRInfinite<Product[]>(getKey);

  // Aplanar los datos de todas las páginas
  const products = data ? data.flat() : [];
  const isLoadingMore = isLoading || (size > 0 && data && typeof data[size - 1] === 'undefined');
  const isEmpty = data?.[0]?.length === 0;
  const isReachingEnd = isEmpty || (data && data[data.length - 1]?.length < 20);

  return {
    products,
    isLoading,
    isLoadingMore,
    isReachingEnd,
    loadMore: () => setSize(size + 1),
    error,
  };
}
```

---

## Polling (Revalidación Periódica)

```typescript
// Refrescar datos cada 5 segundos
export function useNotifications() {
  return useSWR<Notification[]>('/api/notifications', fetcher, {
    // Polling cada 5 segundos
    refreshInterval: 5000,
    // Solo hacer polling cuando la pestaña está activa
    refreshWhenHidden: false,
    // Solo hacer polling cuando hay conexión
    refreshWhenOffline: false,
  });
}
```

---

## SWR con Axios

```typescript
// src/lib/swrFetcher.ts
import api from './api';
import type { AxiosError } from 'axios';

/**
 * Fetcher para SWR que usa nuestra instancia de Axios.
 * Incluye interceptors, token, y manejo de errores.
 */
export const axiosFetcher = async <T>(url: string): Promise<T> => {
  const { data } = await api.get<T>(url);
  return data;
};

// En SWRConfig
<SWRConfig value={{ fetcher: axiosFetcher }}>
```

---

## Comparativa SWR vs TanStack Query

| Característica | SWR | TanStack Query |
|----------------|-----|----------------|
| Bundle size | ~12 KB | ~39 KB |
| Mutations | `mutate()` manual | `useMutation` dedicado |
| Optimistic Updates | Sí | Sí (más ergonómico) |
| Devtools | Plugin externo | Integradas |
| Infinite queries | `useSWRInfinite` | `useInfiniteQuery` |
| Query invalidation | `mutate(key)` | `invalidateQueries` |
| Prefetching | `preload()` | `prefetchQuery()` |
| Suspense | Sí | Sí |
| SSR/Next.js | Excelente | Bueno |
| Comunidad | Grande | Más grande |

---

## Ejercicios Propuestos

1. **Básico:** Implementa un listado de usuarios con useSWR y manejo de loading/error
2. **Intermedio:** Crea un CRUD con mutate para actualizaciones optimistas
3. **Avanzado:** Implementa infinite scroll con useSWRInfinite
4. **Experto:** Configura SWR con Axios, refresh token interceptor y polling para notificaciones

## Checklist

- [ ] Configurar SWRConfig global con fetcher
- [ ] Usar useSWR para obtener datos
- [ ] Implementar queries condicionales con key null
- [ ] Usar mutate para actualizar cache
- [ ] Implementar optimistic updates
- [ ] Configurar polling con refreshInterval
- [ ] Implementar paginación con useSWRInfinite

## FAQ

**¿SWR o TanStack Query?**
SWR es ideal para proyectos con Next.js o cuando se busca simplicidad. TanStack Query es más completo para aplicaciones con muchas mutaciones y estados complejos.

**¿SWR funciona con Server Components?**
SWR es un hook de cliente. En Next.js App Router, se usa en Client Components. Para Server Components, usa `fetch` directamente.

**¿Cómo deshabilitar la revalidación en focus?**
`useSWR(key, fetcher, { revalidateOnFocus: false })` o en SWRConfig global.

## Enlaces

- [SWR Documentation](https://swr.vercel.app/es)
- [SWR GitHub](https://github.com/vercel/swr)

---
> Siguiente: [05 - Patrones de Fetch](./05-patrones-fetch.md)
