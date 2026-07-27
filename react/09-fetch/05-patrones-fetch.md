# 05 - Patrones de Fetch en Producción

## Introducción

Este documento cubre los patrones profesionales para comunicación con APIs en aplicaciones React: manejo de estados de carga y error, retry con backoff exponencial, service layer pattern, optimistic updates y abstracción de la lógica de datos.

---

## Diagrama de Arquitectura

```mermaid
graph TD
    A[Componente React] --> B[Custom Hook]
    B --> C[Service Layer]
    C --> D[API Client - Axios]
    D --> E[Interceptors]
    E --> F[Backend API]

    B --> G[TanStack Query / SWR]
    G --> C

    style A fill:#61dafb,color:#000
    style B fill:#764abc,color:#fff
    style C fill:#ff6b6b,color:#fff
    style D fill:#5a29e4,color:#fff
```

---

## 1. Service Layer Pattern

```typescript
// src/services/user.service.ts
import api from '../lib/api';

/**
 * Service Layer: encapsula toda la lógica de comunicación con la API.
 * Los componentes/hooks nunca llaman a Axios directamente.
 * Beneficios: reutilizable, testeable, desacoplado del framework HTTP.
 */

interface User {
  id: number;
  name: string;
  email: string;
  role: 'admin' | 'user';
  avatar?: string;
}

interface CreateUserDTO {
  name: string;
  email: string;
  role: 'admin' | 'user';
}

interface UpdateUserDTO extends Partial<CreateUserDTO> {}

interface UserFilters {
  role?: string;
  search?: string;
  page?: number;
  limit?: number;
}

interface PaginatedResponse<T> {
  items: T[];
  total: number;
  page: number;
  totalPages: number;
}

export const userService = {
  /** Obtener lista paginada de usuarios */
  async getAll(filters?: UserFilters): Promise<PaginatedResponse<User>> {
    const { data } = await api.get<PaginatedResponse<User>>('/users', {
      params: filters,
    });
    return data;
  },

  /** Obtener un usuario por ID */
  async getById(id: number): Promise<User> {
    const { data } = await api.get<User>(`/users/${id}`);
    return data;
  },

  /** Crear un nuevo usuario */
  async create(dto: CreateUserDTO): Promise<User> {
    const { data } = await api.post<User>('/users', dto);
    return data;
  },

  /** Actualizar un usuario */
  async update(id: number, dto: UpdateUserDTO): Promise<User> {
    const { data } = await api.patch<User>(`/users/${id}`, dto);
    return data;
  },

  /** Eliminar un usuario */
  async delete(id: number): Promise<void> {
    await api.delete(`/users/${id}`);
  },

  /** Subir avatar del usuario */
  async uploadAvatar(id: number, file: File): Promise<{ url: string }> {
    const formData = new FormData();
    formData.append('avatar', file);
    const { data } = await api.post(`/users/${id}/avatar`, formData, {
      headers: { 'Content-Type': 'multipart/form-data' },
    });
    return data;
  },
};
```

### Uso del Service en Hooks

```typescript
// src/hooks/useUsers.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { userService } from '../services/user.service';
import { userKeys } from '../lib/queryKeys';

export function useUsers(filters?: UserFilters) {
  return useQuery({
    queryKey: userKeys.list(filters),
    queryFn: () => userService.getAll(filters),
  });
}

export function useUser(id: number) {
  return useQuery({
    queryKey: userKeys.detail(id),
    queryFn: () => userService.getById(id),
    enabled: id > 0,
  });
}

export function useCreateUser() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: userService.create,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: userKeys.lists() });
    },
  });
}
```

---

## 2. Loading y Error States

### Componentes Reutilizables

```typescript
// src/components/AsyncContent.tsx

interface AsyncContentProps<T> {
  /** Datos obtenidos de la query */
  data: T | undefined;
  /** Indica si está cargando */
  isLoading: boolean;
  /** Error si ocurrió alguno */
  error: Error | null;
  /** Función para reintentar */
  onRetry?: () => void;
  /** Componente de carga personalizado */
  loadingFallback?: React.ReactNode;
  /** Componente de estado vacío */
  emptyFallback?: React.ReactNode;
  /** Función que recibe los datos y renderiza el contenido */
  children: (data: T) => React.ReactNode;
  /** Función para determinar si los datos están "vacíos" */
  isEmpty?: (data: T) => boolean;
}

export function AsyncContent<T>({
  data,
  isLoading,
  error,
  onRetry,
  loadingFallback,
  emptyFallback,
  children,
  isEmpty = (d) => Array.isArray(d) && d.length === 0,
}: AsyncContentProps<T>): JSX.Element {
  // Estado de carga
  if (isLoading) {
    return <>{loadingFallback ?? <LoadingSkeleton />}</>;
  }

  // Estado de error
  if (error) {
    return (
      <div className="error-container" role="alert">
        <h3>Error al cargar los datos</h3>
        <p>{error.message}</p>
        {onRetry && (
          <button onClick={onRetry} className="btn-retry">
            Intentar de nuevo
          </button>
        )}
      </div>
    );
  }

  // Estado vacío
  if (!data || isEmpty(data)) {
    return <>{emptyFallback ?? <EmptyState />}</>;
  }

  // Estado con datos
  return <>{children(data)}</>;
}
```

### Uso del Componente AsyncContent

```typescript
export function UserListPage(): JSX.Element {
  const { data, isLoading, error, refetch } = useUsers();

  return (
    <AsyncContent
      data={data?.items}
      isLoading={isLoading}
      error={error}
      onRetry={refetch}
      loadingFallback={<UserListSkeleton />}
      emptyFallback={<p>No hay usuarios registrados</p>}
    >
      {(users) => (
        <ul>
          {users.map((user) => (
            <li key={user.id}>{user.name}</li>
          ))}
        </ul>
      )}
    </AsyncContent>
  );
}
```

---

## 3. Retry con Backoff Exponencial

```typescript
// src/lib/retry.ts

interface RetryConfig {
  /** Número máximo de intentos */
  maxRetries: number;
  /** Delay base en ms */
  baseDelay: number;
  /** Multiplicador para backoff exponencial */
  backoffMultiplier: number;
  /** Delay máximo en ms */
  maxDelay: number;
  /** Función para determinar si un error es retriable */
  shouldRetry?: (error: unknown, attempt: number) => boolean;
}

const defaultConfig: RetryConfig = {
  maxRetries: 3,
  baseDelay: 1000,
  backoffMultiplier: 2,
  maxDelay: 30000,
  shouldRetry: (error) => {
    // Solo reintentar en errores de red o 5xx
    if (error instanceof Error && error.message.includes('Network')) return true;
    if (axios.isAxiosError(error)) {
      const status = error.response?.status;
      return !status || status >= 500;
    }
    return false;
  },
};

/**
 * Ejecuta una función con retry y backoff exponencial.
 * Útil para peticiones críticas que no deben fallar fácilmente.
 */
export async function withRetry<T>(
  fn: () => Promise<T>,
  config: Partial<RetryConfig> = {}
): Promise<T> {
  const cfg = { ...defaultConfig, ...config };
  let lastError: unknown;

  for (let attempt = 0; attempt <= cfg.maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error;

      // Si no es retriable o es el último intento, lanzar error
      if (
        attempt === cfg.maxRetries ||
        (cfg.shouldRetry && !cfg.shouldRetry(error, attempt))
      ) {
        throw error;
      }

      // Calcular delay con jitter para evitar thundering herd
      const delay = Math.min(
        cfg.baseDelay * Math.pow(cfg.backoffMultiplier, attempt) +
          Math.random() * 1000,
        cfg.maxDelay
      );

      console.warn(
        `[Retry] Intento ${attempt + 1}/${cfg.maxRetries} fallido. ` +
        `Reintentando en ${Math.round(delay)}ms...`
      );

      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }

  throw lastError;
}
```

```typescript
// Uso
const user = await withRetry(
  () => userService.getById(123),
  { maxRetries: 3, baseDelay: 500 }
);
```

---

## 4. Error Handling Centralizado

```typescript
// src/lib/errorHandler.ts
import { AxiosError } from 'axios';
import { toast } from 'sonner';

interface ApiErrorResponse {
  message: string;
  code: string;
  details?: Record<string, string[]>;
}

/**
 * Mapa de códigos de error a mensajes legibles.
 */
const ERROR_MESSAGES: Record<number, string> = {
  400: 'Datos inválidos. Revisa los campos del formulario.',
  401: 'Sesión expirada. Inicia sesión nuevamente.',
  403: 'No tienes permisos para realizar esta acción.',
  404: 'El recurso solicitado no existe.',
  409: 'Conflicto con el estado actual del recurso.',
  422: 'Los datos proporcionados no son válidos.',
  429: 'Demasiadas peticiones. Espera un momento.',
  500: 'Error interno del servidor. Intenta más tarde.',
  502: 'Servicio temporalmente no disponible.',
  503: 'Servicio en mantenimiento. Intenta más tarde.',
};

/**
 * Maneja errores de API de forma centralizada.
 * Muestra toast notifications y loguea en desarrollo.
 */
export function handleApiError(error: unknown): string {
  // Error de Axios con respuesta del servidor
  if (axios.isAxiosError<ApiErrorResponse>(error)) {
    const status = error.response?.status;
    const serverMessage = error.response?.data?.message;

    // Mensaje del servidor o mensaje por código HTTP
    const message =
      serverMessage ??
      (status ? ERROR_MESSAGES[status] : 'Error de conexión');

    // Mostrar toast (excepto 401 que se maneja en interceptor)
    if (status !== 401) {
      toast.error(message);
    }

    if (import.meta.env.DEV) {
      console.error('[API Error]', {
        status,
        message,
        url: error.config?.url,
        data: error.response?.data,
      });
    }

    return message;
  }

  // Error genérico
  const message = error instanceof Error ? error.message : 'Error desconocido';
  toast.error(message);
  return message;
}
```

---

## 5. Hook Genérico de CRUD

```typescript
// src/hooks/useCrud.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

interface CrudService<T, CreateDTO, UpdateDTO> {
  getAll: (filters?: any) => Promise<PaginatedResponse<T>>;
  getById: (id: number) => Promise<T>;
  create: (dto: CreateDTO) => Promise<T>;
  update: (id: number, dto: UpdateDTO) => Promise<T>;
  delete: (id: number) => Promise<void>;
}

/**
 * Hook genérico que genera todas las queries y mutaciones CRUD.
 * Reduce boilerplate al crear hooks para cada entidad.
 */
export function useCrud<T, CreateDTO, UpdateDTO>(
  entityKey: string,
  service: CrudService<T, CreateDTO, UpdateDTO>
) {
  const queryClient = useQueryClient();
  const keys = {
    all: [entityKey] as const,
    lists: () => [...keys.all, 'list'] as const,
    detail: (id: number) => [...keys.all, 'detail', id] as const,
  };

  const useList = (filters?: any) =>
    useQuery({
      queryKey: [...keys.lists(), filters],
      queryFn: () => service.getAll(filters),
    });

  const useDetail = (id: number) =>
    useQuery({
      queryKey: keys.detail(id),
      queryFn: () => service.getById(id),
      enabled: id > 0,
    });

  const useCreate = () =>
    useMutation({
      mutationFn: service.create,
      onSuccess: () => queryClient.invalidateQueries({ queryKey: keys.lists() }),
    });

  const useUpdate = () =>
    useMutation({
      mutationFn: ({ id, dto }: { id: number; dto: UpdateDTO }) =>
        service.update(id, dto),
      onSuccess: (_, { id }) => {
        queryClient.invalidateQueries({ queryKey: keys.lists() });
        queryClient.invalidateQueries({ queryKey: keys.detail(id) });
      },
    });

  const useRemove = () =>
    useMutation({
      mutationFn: service.delete,
      onSuccess: () => queryClient.invalidateQueries({ queryKey: keys.lists() }),
    });

  return { useList, useDetail, useCreate, useUpdate, useRemove };
}
```

```typescript
// Uso — generar CRUD para usuarios en una línea
const userCrud = useCrud('users', userService);

// En componentes
const { data, isLoading } = userCrud.useList({ page: 1 });
const { mutate: createUser } = userCrud.useCreate();
const { mutate: deleteUser } = userCrud.useRemove();
```

---

## 6. Tabla de Patrones

| Patrón | Problema | Complejidad | Impacto |
|--------|----------|-------------|---------|
| Service Layer | Acoplamiento componente-API | Baja | Alto |
| AsyncContent | Repetición de loading/error | Baja | Alto |
| Retry + Backoff | Fallos transitorios de red | Media | Alto |
| Error Centralizado | Manejo inconsistente de errores | Baja | Alto |
| CRUD Genérico | Boilerplate repetitivo | Media | Alto |
| Query Key Factory | Keys inconsistentes | Baja | Medio |
| Optimistic Updates | Latencia percibida | Alta | Alto |
| Prefetching | Navegación lenta | Baja | Medio |

---

## Ejercicios Propuestos

1. **Básico:** Crea un service layer para una entidad "Product" con CRUD completo
2. **Intermedio:** Implementa el componente AsyncContent y úsalo en 3 vistas diferentes
3. **Avanzado:** Crea un hook useCrud genérico y aplícalo a 2 entidades
4. **Experto:** Implementa retry con backoff exponencial + circuit breaker pattern

## Checklist

- [ ] Crear service layer para cada entidad
- [ ] Implementar componente AsyncContent reutilizable
- [ ] Configurar manejo de errores centralizado
- [ ] Implementar retry con backoff exponencial
- [ ] Crear query key factory consistente
- [ ] Abstraer CRUD genérico con hooks
- [ ] Manejar estados vacíos correctamente
- [ ] Implementar skeleton loaders

## FAQ

**¿Service layer o llamadas directas en hooks?**
Siempre service layer. Facilita testing (mock del servicio), reutilización y cambios en la API sin tocar hooks/componentes.

**¿Cuándo usar retry manual vs el de TanStack Query?**
TanStack Query ya tiene retry built-in. Usa retry manual solo para operaciones fuera de queries (ej: uploads, procesos batch).

**¿Optimistic updates siempre?**
No. Solo para operaciones frecuentes donde la latencia impacta la UX (toggles, likes, reorder). Para operaciones complejas, esperar la respuesta del servidor.

## Enlaces

- [TanStack Query - Mutations](https://tanstack.com/query/latest/docs/framework/react/guides/mutations)
- [Patterns.dev - Data Fetching](https://www.patterns.dev/)

---
> Volver al [README del módulo](./README.md)
