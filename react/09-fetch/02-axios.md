# 02 - Axios

## Introducción

Axios es un cliente HTTP basado en promesas que funciona en el navegador y Node.js. Ofrece una API más amigable que fetch, con interceptors, transformaciones automáticas, cancelación de peticiones y mejor manejo de errores.

---

## Instalación

```bash
npm install axios
```

---

## Peticiones Básicas

```typescript
import axios from 'axios';

interface User {
  id: number;
  name: string;
  email: string;
  role: 'admin' | 'user';
}

// GET - Obtener datos
// Axios parsea JSON automáticamente y lanza error en respuestas 4xx/5xx
const getUsers = async (): Promise<User[]> => {
  const { data } = await axios.get<User[]>('https://api.example.com/users');
  return data;
};

// POST - Crear recurso
// No necesitas JSON.stringify ni Content-Type — Axios lo hace automáticamente
const createUser = async (userData: Omit<User, 'id'>): Promise<User> => {
  const { data } = await axios.post<User>(
    'https://api.example.com/users',
    userData
  );
  return data;
};

// PUT - Reemplazar recurso
const updateUser = async (id: number, userData: Omit<User, 'id'>): Promise<User> => {
  const { data } = await axios.put<User>(
    `https://api.example.com/users/${id}`,
    userData
  );
  return data;
};

// DELETE - Eliminar recurso
const deleteUser = async (id: number): Promise<void> => {
  await axios.delete(`https://api.example.com/users/${id}`);
};
```

## Comparativa: Fetch vs Axios

| Característica | Fetch | Axios |
|----------------|-------|-------|
| JSON automático | No (`.json()`) | Sí |
| Error en 4xx/5xx | No | Sí (throw) |
| Interceptors | No | Sí |
| Timeout | Manual (AbortController) | Config nativa |
| Progress | No | `onUploadProgress` |
| XSRF protection | No | Sí |
| Transformaciones | No | `transformRequest/Response` |
| Cancelación | AbortController | AbortController + CancelToken |

---

## Instancias de Axios

```typescript
// src/lib/api.ts
import axios, { type AxiosInstance, type AxiosError } from 'axios';

/**
 * Instancia personalizada de Axios.
 * Centraliza la configuración base (URL, headers, timeout).
 */
const api: AxiosInstance = axios.create({
  baseURL: import.meta.env.VITE_API_URL ?? 'https://api.example.com',
  timeout: 15000, // 15 segundos
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
  },
});

export default api;
```

```typescript
// Uso de la instancia — las rutas son relativas al baseURL
import api from './lib/api';

const getUsers = async (): Promise<User[]> => {
  const { data } = await api.get<User[]>('/users');
  return data;
};

const createUser = async (user: CreateUserDTO): Promise<User> => {
  const { data } = await api.post<User>('/users', user);
  return data;
};
```

### Múltiples Instancias

```typescript
// src/lib/apis.ts

// API principal del backend
export const mainApi = axios.create({
  baseURL: 'https://api.myapp.com/v1',
  timeout: 10000,
});

// API de un servicio externo (ej: pagos)
export const paymentApi = axios.create({
  baseURL: 'https://api.stripe.com',
  timeout: 30000,
  headers: {
    'Authorization': `Bearer ${import.meta.env.VITE_STRIPE_KEY}`,
  },
});

// API de uploads con timeout extendido
export const uploadApi = axios.create({
  baseURL: 'https://api.myapp.com/v1',
  timeout: 120000, // 2 minutos para uploads
  headers: {
    'Content-Type': 'multipart/form-data',
  },
});
```

---

## Interceptors

```mermaid
sequenceDiagram
    participant C as Componente
    participant RI as Request Interceptor
    participant S as Servidor
    participant RsI as Response Interceptor

    C->>RI: axios.get('/users')
    RI->>RI: Adjuntar token Auth
    RI->>S: GET /users + Bearer token
    S->>RsI: Response 200 / 401
    alt 200 OK
        RsI->>C: data
    else 401 Unauthorized
        RsI->>RsI: Intentar refresh token
        RsI->>S: POST /auth/refresh
        alt Refresh exitoso
            RsI->>S: Reintentar petición original
            S->>C: data
        else Refresh fallido
            RsI->>C: Redirect a login
        end
    end
```

### Request Interceptor

```typescript
// src/lib/api.ts
import api from './api';
import { authStorage } from './authStorage';

/**
 * Request Interceptor: se ejecuta ANTES de cada petición.
 * Adjunta automáticamente el token de autenticación.
 */
api.interceptors.request.use(
  (config) => {
    const token = authStorage.getAccessToken();

    if (token) {
      // Agregar el header Authorization a todas las peticiones
      config.headers.Authorization = `Bearer ${token}`;
    }

    // Log en desarrollo
    if (import.meta.env.DEV) {
      console.log(`[API] ${config.method?.toUpperCase()} ${config.url}`);
    }

    return config;
  },
  (error) => {
    // Error antes de que la petición se envíe
    return Promise.reject(error);
  }
);
```

### Response Interceptor con Refresh Token

```typescript
/**
 * Response Interceptor: se ejecuta DESPUÉS de cada respuesta.
 * Maneja errores globales y refresh de token automático.
 */
api.interceptors.response.use(
  // Respuestas exitosas (2xx) pasan sin modificación
  (response) => response,

  // Interceptar errores
  async (error: AxiosError) => {
    const originalRequest = error.config;

    // Si es 401 y no es un retry, intentar refrescar el token
    if (
      error.response?.status === 401 &&
      originalRequest &&
      !(originalRequest as any)._retry
    ) {
      (originalRequest as any)._retry = true;

      try {
        const refreshToken = authStorage.getRefreshToken();
        // Petición directa con axios (no con la instancia) para evitar loops
        const { data } = await axios.post('/auth/refresh', { refreshToken });

        // Guardar nuevo token
        authStorage.setAccessToken(data.accessToken);

        // Reintentar la petición original con el nuevo token
        originalRequest!.headers.Authorization = `Bearer ${data.accessToken}`;
        return api(originalRequest!);
      } catch (refreshError) {
        // Si el refresh falla, limpiar sesión y redirigir al login
        authStorage.clear();
        window.location.href = '/login';
        return Promise.reject(refreshError);
      }
    }

    // Manejo global de otros errores
    if (error.response?.status === 403) {
      console.error('Sin permisos para esta acción');
    }

    if (error.response?.status === 500) {
      console.error('Error interno del servidor');
    }

    return Promise.reject(error);
  }
);
```

---

## Manejo de Errores Tipado

```typescript
import { AxiosError } from 'axios';

// Estructura del error que devuelve nuestro backend
interface ApiError {
  message: string;
  code: string;
  details?: Record<string, string[]>;
}

/**
 * Helper para extraer un mensaje de error legible de una petición Axios.
 */
function getErrorMessage(error: unknown): string {
  if (axios.isAxiosError<ApiError>(error)) {
    // Error del servidor con body
    if (error.response?.data?.message) {
      return error.response.data.message;
    }

    // Error HTTP genérico
    if (error.response) {
      return `Error ${error.response.status}: ${error.response.statusText}`;
    }

    // Error de red (sin respuesta)
    if (error.request) {
      return 'Error de red. Verifica tu conexión.';
    }
  }

  // Error genérico de JavaScript
  if (error instanceof Error) {
    return error.message;
  }

  return 'Error desconocido';
}
```

---

## Upload con Progreso

```typescript
import api from './api';

interface UploadProgress {
  loaded: number;
  total: number;
  percentage: number;
}

/**
 * Sube un archivo con seguimiento de progreso.
 */
async function uploadFile(
  file: File,
  onProgress?: (progress: UploadProgress) => void
): Promise<{ url: string }> {
  const formData = new FormData();
  formData.append('file', file);

  const { data } = await api.post('/upload', formData, {
    headers: {
      'Content-Type': 'multipart/form-data',
    },
    // Callback que se ejecuta durante el upload
    onUploadProgress: (progressEvent) => {
      if (progressEvent.total && onProgress) {
        onProgress({
          loaded: progressEvent.loaded,
          total: progressEvent.total,
          percentage: Math.round(
            (progressEvent.loaded * 100) / progressEvent.total
          ),
        });
      }
    },
  });

  return data;
}
```

```typescript
// Uso en componente
export function FileUploader(): JSX.Element {
  const [progress, setProgress] = useState(0);

  const handleUpload = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;

    const result = await uploadFile(file, ({ percentage }) => {
      setProgress(percentage);
    });

    console.log('Archivo subido:', result.url);
  };

  return (
    <div>
      <input type="file" onChange={handleUpload} />
      {progress > 0 && <progress value={progress} max={100} />}
    </div>
  );
}
```

---

## Cancelación de Peticiones

```typescript
import { useEffect, useRef } from 'react';
import api from '../lib/api';

export function SearchResults({ query }: { query: string }): JSX.Element {
  const [results, setResults] = useState<Product[]>([]);
  const controllerRef = useRef<AbortController>();

  useEffect(() => {
    // Cancelar la petición anterior
    controllerRef.current?.abort();

    const controller = new AbortController();
    controllerRef.current = controller;

    const search = async () => {
      try {
        const { data } = await api.get<Product[]>('/search', {
          params: { q: query },
          signal: controller.signal, // Vincular con AbortController
        });
        setResults(data);
      } catch (err) {
        if (!axios.isCancel(err)) {
          console.error('Error en búsqueda:', err);
        }
      }
    };

    search();

    return () => controller.abort();
  }, [query]);

  return (
    <ul>
      {results.map((r) => (
        <li key={r.id}>{r.name}</li>
      ))}
    </ul>
  );
}
```

---

## Ejercicios Propuestos

1. **Básico:** Crea una instancia de Axios y haz un CRUD completo de usuarios
2. **Intermedio:** Implementa un request interceptor que adjunte token + un response interceptor que maneje errores 401
3. **Avanzado:** Crea un componente de upload con barra de progreso usando `onUploadProgress`
4. **Experto:** Implementa refresh token automático con retry de la petición original

## Checklist

- [ ] Crear instancia personalizada con baseURL y timeout
- [ ] Configurar request interceptor para token
- [ ] Configurar response interceptor para errores
- [ ] Implementar refresh token automático
- [ ] Manejar errores tipados con isAxiosError
- [ ] Implementar upload con progreso
- [ ] Usar AbortController para cancelación

## FAQ

**¿Axios o fetch?**
Para proyectos con autenticación, múltiples APIs y necesidad de interceptors, Axios. Para proyectos simples o cuando el bundle size importa mucho, fetch.

**¿Axios funciona con Server Components?**
Sí, pero en Next.js es preferible usar el `fetch` extendido que tiene cache integrado.

## Enlaces

- [Axios Documentation](https://axios-http.com/docs/intro)
- [Axios GitHub](https://github.com/axios/axios)

---
> Siguiente: [03 - TanStack Query](./03-tanstack-query.md)
