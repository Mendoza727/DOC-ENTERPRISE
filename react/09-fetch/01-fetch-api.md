# 01 - Fetch API

## Introducción

La Fetch API es la interfaz nativa del navegador para realizar peticiones HTTP. No requiere dependencias externas y es la base sobre la que se construyen librerías como Axios. Comprender Fetch es fundamental para cualquier desarrollador React.

---

## Petición GET Básica

```typescript
// Interfaz que define la forma de los datos esperados
interface User {
  id: number;
  name: string;
  email: string;
  role: 'admin' | 'user';
}

/**
 * Función genérica para hacer fetch con tipado.
 * Lanza un error si la respuesta no es exitosa.
 */
async function fetchData<T>(url: string, options?: RequestInit): Promise<T> {
  const response = await fetch(url, options);

  // fetch NO lanza error en respuestas 4xx/5xx — hay que verificar manualmente
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${response.statusText}`);
  }

  return response.json() as Promise<T>;
}

// Uso
const users = await fetchData<User[]>('https://api.example.com/users');
```

## Petición GET en un Componente

```typescript
// src/components/UserList.tsx
import { useState, useEffect } from 'react';

interface User {
  id: number;
  name: string;
  email: string;
}

// Estado típico de una petición async
interface FetchState<T> {
  data: T | null;
  loading: boolean;
  error: string | null;
}

export function UserList(): JSX.Element {
  const [state, setState] = useState<FetchState<User[]>>({
    data: null,
    loading: true,
    error: null,
  });

  useEffect(() => {
    // Función async dentro de useEffect (useEffect no puede ser async directamente)
    const fetchUsers = async (): Promise<void> => {
      try {
        setState((prev) => ({ ...prev, loading: true, error: null }));

        const response = await fetch('https://api.example.com/users');

        if (!response.ok) {
          throw new Error(`Error ${response.status}`);
        }

        const data: User[] = await response.json();
        setState({ data, loading: false, error: null });
      } catch (err) {
        const message = err instanceof Error ? err.message : 'Error desconocido';
        setState({ data: null, loading: false, error: message });
      }
    };

    fetchUsers();
  }, []); // Array vacío = ejecutar solo al montar

  // Renderizado condicional según el estado
  if (state.loading) return <p>Cargando usuarios...</p>;
  if (state.error) return <p>Error: {state.error}</p>;
  if (!state.data) return <p>No hay datos</p>;

  return (
    <ul>
      {state.data.map((user) => (
        <li key={user.id}>{user.name} - {user.email}</li>
      ))}
    </ul>
  );
}
```

## Petición POST

```typescript
interface CreateUserDTO {
  name: string;
  email: string;
  role: 'admin' | 'user';
}

/**
 * Envía datos al servidor mediante POST.
 * Content-Type se establece como JSON.
 */
async function createUser(userData: CreateUserDTO): Promise<User> {
  const response = await fetch('https://api.example.com/users', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      // Token de autenticación si es necesario
      'Authorization': `Bearer ${getToken()}`,
    },
    // body debe ser un string — JSON.stringify convierte el objeto
    body: JSON.stringify(userData),
  });

  if (!response.ok) {
    // Intentar extraer mensaje de error del servidor
    const errorBody = await response.json().catch(() => null);
    throw new Error(errorBody?.message ?? `Error ${response.status}`);
  }

  return response.json();
}
```

## PUT, PATCH y DELETE

```typescript
// PUT - Reemplaza el recurso completo
async function updateUser(id: number, data: CreateUserDTO): Promise<User> {
  const response = await fetch(`https://api.example.com/users/${id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data),
  });

  if (!response.ok) throw new Error(`Error ${response.status}`);
  return response.json();
}

// PATCH - Actualización parcial
async function patchUser(
  id: number,
  data: Partial<CreateUserDTO>
): Promise<User> {
  const response = await fetch(`https://api.example.com/users/${id}`, {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data),
  });

  if (!response.ok) throw new Error(`Error ${response.status}`);
  return response.json();
}

// DELETE - Eliminar recurso
async function deleteUser(id: number): Promise<void> {
  const response = await fetch(`https://api.example.com/users/${id}`, {
    method: 'DELETE',
  });

  if (!response.ok) throw new Error(`Error ${response.status}`);
  // DELETE típicamente retorna 204 No Content
}
```

## AbortController - Cancelación de Peticiones

```mermaid
sequenceDiagram
    participant C as Componente
    participant A as AbortController
    participant F as Fetch API
    participant S as Servidor

    C->>A: new AbortController()
    C->>F: fetch(url, { signal })
    F->>S: Request HTTP
    Note over C: Usuario desmonta componente
    C->>A: controller.abort()
    A->>F: AbortSignal fired
    F->>F: AbortError thrown
    Note over C: Error ignorado (cleanup)
```

```typescript
// src/hooks/useFetch.ts
import { useState, useEffect, useRef } from 'react';

interface UseFetchResult<T> {
  data: T | null;
  loading: boolean;
  error: string | null;
  refetch: () => void;
}

/**
 * Hook genérico para fetch con cancelación automática.
 * Evita actualizaciones de estado en componentes desmontados.
 */
export function useFetch<T>(url: string): UseFetchResult<T> {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const controllerRef = useRef<AbortController | null>(null);

  const fetchData = async (): Promise<void> => {
    // Cancelar petición anterior si existe
    controllerRef.current?.abort();

    // Crear nuevo AbortController para esta petición
    const controller = new AbortController();
    controllerRef.current = controller;

    try {
      setLoading(true);
      setError(null);

      const response = await fetch(url, {
        // signal conecta el fetch con el AbortController
        signal: controller.signal,
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
      }

      const result: T = await response.json();
      setData(result);
    } catch (err) {
      // No actualizar estado si fue una cancelación intencional
      if (err instanceof DOMException && err.name === 'AbortError') {
        console.log('Petición cancelada');
        return;
      }
      const message = err instanceof Error ? err.message : 'Error desconocido';
      setError(message);
    } finally {
      // Solo actualizar loading si no fue una cancelación
      if (!controller.signal.aborted) {
        setLoading(false);
      }
    }
  };

  useEffect(() => {
    fetchData();

    // Cleanup: cancelar al desmontar o cuando cambie la URL
    return () => {
      controllerRef.current?.abort();
    };
  }, [url]);

  return { data, loading, error, refetch: fetchData };
}
```

### Uso del Hook useFetch

```typescript
export function ProductList(): JSX.Element {
  const { data, loading, error, refetch } = useFetch<Product[]>(
    'https://api.example.com/products'
  );

  if (loading) return <Spinner />;
  if (error) return <ErrorMessage message={error} onRetry={refetch} />;

  return (
    <div>
      <button onClick={refetch}>Actualizar</button>
      <ul>
        {data?.map((product) => (
          <li key={product.id}>{product.name}</li>
        ))}
      </ul>
    </div>
  );
}
```

## Timeout con AbortController

```typescript
/**
 * Fetch con timeout configurable.
 * Si la petición tarda más del timeout, se cancela automáticamente.
 */
async function fetchWithTimeout<T>(
  url: string,
  options: RequestInit = {},
  timeoutMs: number = 10000
): Promise<T> {
  const controller = new AbortController();

  // AbortSignal.timeout() es una alternativa moderna
  const timeoutId = setTimeout(() => controller.abort(), timeoutMs);

  try {
    const response = await fetch(url, {
      ...options,
      signal: controller.signal,
    });

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }

    return await response.json();
  } catch (err) {
    if (err instanceof DOMException && err.name === 'AbortError') {
      throw new Error(`La petición excedió el timeout de ${timeoutMs}ms`);
    }
    throw err;
  } finally {
    clearTimeout(timeoutId);
  }
}
```

## Envío de FormData y Archivos

```typescript
/**
 * Sube un archivo al servidor usando FormData.
 * No se debe establecer Content-Type — el navegador lo hace automáticamente.
 */
async function uploadFile(file: File, metadata: { title: string }): Promise<{ url: string }> {
  const formData = new FormData();
  formData.append('file', file);
  formData.append('title', metadata.title);

  const response = await fetch('https://api.example.com/upload', {
    method: 'POST',
    // NO poner Content-Type — FormData establece el boundary automáticamente
    headers: {
      'Authorization': `Bearer ${getToken()}`,
    },
    body: formData,
  });

  if (!response.ok) throw new Error(`Error ${response.status}`);
  return response.json();
}
```

## Tabla de Métodos HTTP

| Método | Propósito | Body | Idempotente |
|--------|-----------|------|-------------|
| `GET` | Obtener recurso(s) | No | Sí |
| `POST` | Crear recurso | Sí | No |
| `PUT` | Reemplazar recurso | Sí | Sí |
| `PATCH` | Actualización parcial | Sí | No |
| `DELETE` | Eliminar recurso | Opcional | Sí |

## Ejercicios Propuestos

1. **Básico:** Crea un componente que liste posts de JSONPlaceholder con fetch
2. **Intermedio:** Implementa un hook `useFetch` con AbortController y refetch
3. **Avanzado:** Crea un formulario que suba archivos con seguimiento de progreso
4. **Experto:** Implementa un wrapper de fetch con retry exponencial y timeout

## Checklist

- [ ] Hacer peticiones GET con manejo de errores
- [ ] Enviar datos con POST y headers apropiados
- [ ] Implementar AbortController para cancelación
- [ ] Crear un hook useFetch reutilizable
- [ ] Manejar timeout de peticiones
- [ ] Subir archivos con FormData

## FAQ

**¿Por qué fetch no lanza error en respuestas 4xx/5xx?**
Por diseño, fetch solo lanza error en fallos de red. Las respuestas HTTP (incluso errores) se consideran "exitosas" a nivel de red.

**¿Cuándo usar AbortController?**
Siempre que hagas fetch en useEffect. Sin él, puedes tener memory leaks y actualizaciones de estado en componentes desmontados.

## Enlaces

- [MDN Fetch API](https://developer.mozilla.org/es/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN AbortController](https://developer.mozilla.org/es/docs/Web/API/AbortController)

---
> Siguiente: [02 - Axios](./02-axios.md)
