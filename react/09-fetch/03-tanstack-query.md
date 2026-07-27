# 03 - TanStack Query (React Query)

## Introducción

TanStack Query (antes React Query) es la librería estándar para gestionar el estado del servidor en React. Proporciona caching inteligente, revalidación automática, retry, optimistic updates y devtools. Elimina la necesidad de escribir manualmente lógica de fetch, loading y error en cada componente.

---

## Instalación

```bash
npm install @tanstack/react-query @tanstack/react-query-devtools
```

---

## Configuración Inicial

```typescript
// src/main.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

// QueryClient mantiene la configuración global y el cache
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,     // Datos frescos por 5 minutos
      gcTime: 10 * 60 * 1000,       // Garbage collection después de 10 min
      retry: 3,                      // Reintentar 3 veces en caso de error
      refetchOnWindowFocus: true,    // Refetch al volver a la pestaña
      refetchOnReconnect: true,      // Refetch al reconectar
    },
    mutations: {
      retry: 1,
    },
  },
});

export function App(): JSX.Element {
  return (
    <QueryClientProvider client={queryClient}>
      <Router />
      {/* DevTools solo visibles en desarrollo */}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

---

## Diagrama de Ciclo de Vida del Cache

```mermaid
stateDiagram-v2
    [*] --> Fresh: useQuery ejecutado
    Fresh --> Stale: staleTime expira
    Stale --> Fetching: Trigger de refetch
    Fetching --> Fresh: Datos actualizados
    Stale --> Inactive: Componente desmontado
    Inactive --> [*]: gcTime expira (garbage collected)
    Inactive --> Fetching: Componente remontado

    note right of Fresh: Datos frescos, no se refetcha
    note right of Stale: Se refetcha en triggers
    note right of Inactive: En cache pero sin observers
```

---

## useQuery - Obtener Datos

```typescript
// src/hooks/useUsers.ts
import { useQuery } from '@tanstack/react-query';
import api from '../lib/api';

interface User {
  id: number;
  name: string;
  email: string;
}

/**
 * Hook para obtener la lista de usuarios.
 * TanStack Query gestiona automáticamente cache, loading, error y refetch.
 */
export function useUsers() {
  return useQuery({
    // queryKey identifica de forma única esta query en el cache
    queryKey: ['users'],

    // queryFn es la función que obtiene los datos
    queryFn: async (): Promise<User[]> => {
      const { data } = await api.get<User[]>('/users');
      return data;
    },
  });
}

// Uso en componente
export function UserList(): JSX.Element {
  const { data, isLoading, isError, error, refetch } = useUsers();

  if (isLoading) return <Spinner />;
  if (isError) return <ErrorMessage message={error.message} />;

  return (
    <div>
      <button onClick={() => refetch()}>Actualizar</button>
      <ul>
        {data?.map((user) => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </div>
  );
}
```

### Query con Parámetros

```typescript
// src/hooks/useUser.ts

/**
 * Hook para obtener un usuario por ID.
 * El queryKey incluye el ID para que cada usuario tenga su propia cache.
 */
export function useUser(userId: string) {
  return useQuery({
    queryKey: ['users', userId],
    queryFn: async (): Promise<User> => {
      const { data } = await api.get<User>(`/users/${userId}`);
      return data;
    },
    // Solo ejecutar si hay un userId
    enabled: !!userId,
  });
}
```

### Query con Filtros y Paginación

```typescript
interface ProductFilters {
  category?: string;
  page: number;
  limit: number;
  sortBy?: string;
}

export function useProducts(filters: ProductFilters) {
  return useQuery({
    // Incluir filtros en queryKey: cada combinación es una cache diferente
    queryKey: ['products', filters],
    queryFn: async (): Promise<PaginatedResponse<Product>> => {
      const { data } = await api.get<PaginatedResponse<Product>>('/products', {
        params: filters,
      });
      return data;
    },
    // Mantener datos anteriores mientras se cargan los nuevos (mejor UX en paginación)
    placeholderData: (previousData) => previousData,
  });
}
```

---

## useMutation - Operaciones de Escritura

```typescript
// src/hooks/useCreateUser.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';

interface CreateUserDTO {
  name: string;
  email: string;
  role: string;
}

export function useCreateUser() {
  const queryClient = useQueryClient();

  return useMutation({
    // La función que ejecuta la mutación
    mutationFn: async (newUser: CreateUserDTO): Promise<User> => {
      const { data } = await api.post<User>('/users', newUser);
      return data;
    },

    // Callbacks del ciclo de vida
    onSuccess: (createdUser) => {
      // Invalidar la query de usuarios para que se refetcheen
      queryClient.invalidateQueries({ queryKey: ['users'] });

      // Alternativamente, actualizar el cache directamente
      queryClient.setQueryData<User[]>(['users'], (old) =>
        old ? [...old, createdUser] : [createdUser]
      );
    },

    onError: (error) => {
      console.error('Error al crear usuario:', error);
    },
  });
}
```

```typescript
// Uso de la mutación en componente
export function CreateUserForm(): JSX.Element {
  const { mutate, isPending, isError, error } = useCreateUser();

  const handleSubmit = (formData: CreateUserDTO): void => {
    mutate(formData, {
      // Callbacks a nivel de llamada (opcionales)
      onSuccess: () => {
        toast.success('Usuario creado exitosamente');
      },
    });
  };

  return (
    <form onSubmit={handleFormSubmit(handleSubmit)}>
      {/* campos del formulario */}
      <button type="submit" disabled={isPending}>
        {isPending ? 'Creando...' : 'Crear Usuario'}
      </button>
      {isError && <p className="error">{error.message}</p>}
    </form>
  );
}
```

### Mutación DELETE

```typescript
export function useDeleteUser() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (userId: number): Promise<void> => {
      await api.delete(`/users/${userId}`);
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });
}
```

---

## Optimistic Updates

```typescript
/**
 * Mutación con optimistic update.
 * Actualiza la UI inmediatamente y revierte si falla.
 */
export function useToggleTodo() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (todoId: number): Promise<Todo> => {
      const { data } = await api.patch<Todo>(`/todos/${todoId}/toggle`);
      return data;
    },

    // Antes de la mutación: actualizar el cache optimistamente
    onMutate: async (todoId: number) => {
      // Cancelar queries en curso para evitar sobrescrituras
      await queryClient.cancelQueries({ queryKey: ['todos'] });

      // Guardar snapshot del estado anterior
      const previousTodos = queryClient.getQueryData<Todo[]>(['todos']);

      // Actualizar el cache optimistamente
      queryClient.setQueryData<Todo[]>(['todos'], (old) =>
        old?.map((todo) =>
          todo.id === todoId ? { ...todo, completed: !todo.completed } : todo
        )
      );

      // Retornar el snapshot para poder revertir
      return { previousTodos };
    },

    // Si falla, revertir al estado anterior
    onError: (_err, _todoId, context) => {
      if (context?.previousTodos) {
        queryClient.setQueryData(['todos'], context.previousTodos);
      }
    },

    // Al finalizar (éxito o error), revalidar
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });
}
```

---

## Invalidación y Prefetching

```typescript
const queryClient = useQueryClient();

// Invalidar queries específicas (fuerza refetch)
queryClient.invalidateQueries({ queryKey: ['users'] });

// Invalidar por prefijo (todas las queries que empiecen con 'users')
queryClient.invalidateQueries({ queryKey: ['users'], exact: false });

// Prefetch: cargar datos antes de que se necesiten
queryClient.prefetchQuery({
  queryKey: ['users', userId],
  queryFn: () => fetchUser(userId),
});

// Resetear query (vuelve al estado inicial)
queryClient.resetQueries({ queryKey: ['users'] });

// Remover query del cache
queryClient.removeQueries({ queryKey: ['users'] });
```

### Prefetch en Hover

```typescript
export function UserLink({ userId }: { userId: string }): JSX.Element {
  const queryClient = useQueryClient();

  const handleMouseEnter = (): void => {
    // Precargar datos del usuario al hacer hover sobre el link
    queryClient.prefetchQuery({
      queryKey: ['users', userId],
      queryFn: () => fetchUser(userId),
      staleTime: 60 * 1000, // No re-prefetchear si fue cargado hace menos de 1 min
    });
  };

  return (
    <Link to={`/users/${userId}`} onMouseEnter={handleMouseEnter}>
      Ver Usuario
    </Link>
  );
}
```

---

## Query Keys - Buenas Prácticas

```typescript
// src/lib/queryKeys.ts
/**
 * Factory de query keys centralizado.
 * Facilita la invalidación y mantiene consistencia.
 */
export const userKeys = {
  all: ['users'] as const,
  lists: () => [...userKeys.all, 'list'] as const,
  list: (filters: UserFilters) => [...userKeys.lists(), filters] as const,
  details: () => [...userKeys.all, 'detail'] as const,
  detail: (id: string) => [...userKeys.details(), id] as const,
};

export const productKeys = {
  all: ['products'] as const,
  lists: () => [...productKeys.all, 'list'] as const,
  list: (filters: ProductFilters) => [...productKeys.lists(), filters] as const,
  details: () => [...productKeys.all, 'detail'] as const,
  detail: (id: string) => [...productKeys.details(), id] as const,
};

// Uso
useQuery({ queryKey: userKeys.detail(userId), queryFn: ... });
queryClient.invalidateQueries({ queryKey: userKeys.lists() });
```

---

## Tabla de Estados

| Estado | Descripción | Propiedad |
|--------|-------------|-----------|
| `isLoading` | Primera carga (sin datos en cache) | `status === 'pending'` |
| `isFetching` | Cualquier fetch en progreso (incluye refetch) | `fetchStatus === 'fetching'` |
| `isError` | La query falló | `status === 'error'` |
| `isSuccess` | Datos disponibles | `status === 'success'` |
| `isStale` | Los datos están "viejos" | Basado en `staleTime` |
| `isPaused` | La query está pausada (sin red) | `fetchStatus === 'paused'` |

---

## DevTools

```typescript
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

// Las DevTools muestran:
// - Todas las queries activas y su estado
// - El contenido del cache
// - Timeline de fetches
// - Botones para invalidar, refetch y resetear queries

<ReactQueryDevtools
  initialIsOpen={false}   // Cerrado por defecto
  buttonPosition="bottom-right"  // Posición del botón flotante
/>
```

---

## Ejercicios Propuestos

1. **Básico:** Crea un listado de posts con useQuery y manejo de loading/error
2. **Intermedio:** Implementa un CRUD completo con useMutation e invalidación de cache
3. **Avanzado:** Implementa optimistic updates para un toggle de favoritos
4. **Experto:** Crea un sistema de paginación infinita con `useInfiniteQuery`

## Checklist

- [ ] Configurar QueryClientProvider con opciones globales
- [ ] Crear hooks personalizados con useQuery
- [ ] Implementar mutaciones con useMutation
- [ ] Manejar invalidación de cache
- [ ] Implementar optimistic updates
- [ ] Usar query key factory
- [ ] Configurar DevTools
- [ ] Implementar prefetching

## FAQ

**¿TanStack Query reemplaza a Redux?**
Reemplaza Redux para el estado del servidor. Para estado del cliente (UI, formularios), sigue necesitando Zustand, Jotai o similar.

**¿Cuándo usar staleTime vs gcTime?**
`staleTime`: cuánto tiempo los datos se consideran "frescos" (no se refetchean). `gcTime`: cuánto tiempo permanecen en cache después de que no hay observers.

**¿Cómo funciona el retry?**
Por defecto reintenta 3 veces con backoff exponencial (1s, 2s, 4s). Configurable por query.

## Enlaces

- [TanStack Query Docs](https://tanstack.com/query/latest)
- [Practical React Query](https://tkdodo.eu/blog/practical-react-query)

---
> Siguiente: [04 - SWR](./04-swr.md)
