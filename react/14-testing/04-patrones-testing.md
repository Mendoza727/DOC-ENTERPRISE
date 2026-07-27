# 04 - Patrones Avanzados de Testing

## Introducción

Este documento cubre patrones avanzados de testing: Mock Service Worker (MSW) para interceptar APIs, testing de hooks personalizados, stores de estado global y componentes de Next.js.

---

## MSW (Mock Service Worker)

MSW intercepta requests a nivel de red, permitiendo mockear APIs de manera realista tanto en tests como en desarrollo.

### Instalación

```bash
pnpm add -D msw
```

### Definir handlers

```typescript
// src/test/mocks/handlers.ts
import { http, HttpResponse } from "msw";

interface User {
  id: number;
  name: string;
  email: string;
}

const users: User[] = [
  { id: 1, name: "Alice", email: "alice@ejemplo.com" },
  { id: 2, name: "Bob", email: "bob@ejemplo.com" },
];

export const handlers = [
  // GET /api/users
  http.get("/api/users", () => {
    return HttpResponse.json(users);
  }),

  // GET /api/users/:id
  http.get("/api/users/:id", ({ params }) => {
    const user = users.find((u) => u.id === Number(params.id));
    if (!user) {
      return HttpResponse.json(
        { message: "Usuario no encontrado" },
        { status: 404 }
      );
    }
    return HttpResponse.json(user);
  }),

  // POST /api/users
  http.post("/api/users", async ({ request }) => {
    const body = (await request.json()) as Omit<User, "id">;
    const newUser: User = { id: users.length + 1, ...body };
    return HttpResponse.json(newUser, { status: 201 });
  }),

  // DELETE /api/users/:id
  http.delete("/api/users/:id", ({ params }) => {
    return HttpResponse.json({ deleted: params.id });
  }),
];
```

### Configurar servidor de test

```typescript
// src/test/mocks/server.ts
import { setupServer } from "msw/node";
import { handlers } from "./handlers";

export const server = setupServer(...handlers);
```

### Integrar con Vitest

```typescript
// src/test/setup.ts
import "@testing-library/jest-dom/vitest";
import { cleanup } from "@testing-library/react";
import { afterAll, afterEach, beforeAll } from "vitest";
import { server } from "./mocks/server";

beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => {
  cleanup();
  server.resetHandlers();
});
afterAll(() => server.close());
```

### Usar en tests

```typescript
import { render, screen } from "@testing-library/react";
import { http, HttpResponse } from "msw";
import { server } from "../test/mocks/server";
import { UserList } from "./UserList";

it("debe mostrar la lista de usuarios", async () => {
  render(<UserList />);

  expect(await screen.findByText("Alice")).toBeInTheDocument();
  expect(screen.getByText("Bob")).toBeInTheDocument();
});

it("debe mostrar error cuando la API falla", async () => {
  // Override handler para este test específico
  server.use(
    http.get("/api/users", () => {
      return HttpResponse.json(
        { message: "Error interno" },
        { status: 500 }
      );
    })
  );

  render(<UserList />);

  expect(await screen.findByText("Error al cargar usuarios")).toBeInTheDocument();
});
```

### Diagrama de flujo MSW

```mermaid
sequenceDiagram
    participant Component as Componente React
    participant Fetch as fetch / axios
    participant MSW as MSW Interceptor
    participant Handler as Handler

    Component->>Fetch: fetch("/api/users")
    Fetch->>MSW: Request interceptado
    MSW->>Handler: Busca handler coincidente
    Handler->>MSW: HttpResponse.json(data)
    MSW->>Fetch: Response simulada
    Fetch->>Component: datos JSON
```

---

## Testing de Custom Hooks

### Usando `renderHook`

```typescript
import { renderHook, act } from "@testing-library/react";
import { useCounter } from "./useCounter";

describe("useCounter", () => {
  it("debe iniciar en 0 por defecto", () => {
    const { result } = renderHook(() => useCounter());
    expect(result.current.count).toBe(0);
  });

  it("debe aceptar valor inicial", () => {
    const { result } = renderHook(() => useCounter(10));
    expect(result.current.count).toBe(10);
  });

  it("debe incrementar", () => {
    const { result } = renderHook(() => useCounter());

    act(() => {
      result.current.increment();
    });

    expect(result.current.count).toBe(1);
  });

  it("debe decrementar", () => {
    const { result } = renderHook(() => useCounter(5));

    act(() => {
      result.current.decrement();
    });

    expect(result.current.count).toBe(4);
  });

  it("debe resetear al valor inicial", () => {
    const { result } = renderHook(() => useCounter(10));

    act(() => {
      result.current.increment();
      result.current.increment();
      result.current.reset();
    });

    expect(result.current.count).toBe(10);
  });
});
```

### Hook con efectos async

```typescript
import { renderHook, waitFor } from "@testing-library/react";
import { useUsers } from "./useUsers";
// MSW ya está configurado en setup.ts

describe("useUsers", () => {
  it("debe cargar usuarios", async () => {
    const { result } = renderHook(() => useUsers());

    // Estado inicial: cargando
    expect(result.current.isLoading).toBe(true);
    expect(result.current.users).toEqual([]);

    // Esperar a que carguen
    await waitFor(() => {
      expect(result.current.isLoading).toBe(false);
    });

    expect(result.current.users).toHaveLength(2);
    expect(result.current.error).toBeNull();
  });
});
```

### Hook con providers (React Query)

```typescript
import { renderHook, waitFor } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import type { ReactNode } from "react";
import { useUserQuery } from "./useUserQuery";

function createWrapper() {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: { retry: false },
    },
  });

  return function Wrapper({ children }: { children: ReactNode }) {
    return (
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    );
  };
}

describe("useUserQuery", () => {
  it("debe obtener un usuario por ID", async () => {
    const { result } = renderHook(() => useUserQuery(1), {
      wrapper: createWrapper(),
    });

    await waitFor(() => {
      expect(result.current.isSuccess).toBe(true);
    });

    expect(result.current.data).toEqual({
      id: 1,
      name: "Alice",
      email: "alice@ejemplo.com",
    });
  });
});
```

---

## Testing de Stores (Zustand)

### Store simple

```typescript
// src/stores/counterStore.ts
import { create } from "zustand";

interface CounterState {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
}

export const useCounterStore = create<CounterState>((set) => ({
  count: 0,
  increment: () => set((s) => ({ count: s.count + 1 })),
  decrement: () => set((s) => ({ count: s.count - 1 })),
  reset: () => set({ count: 0 }),
}));
```

### Test del store

```typescript
import { useCounterStore } from "./counterStore";
import { act } from "@testing-library/react";

describe("counterStore", () => {
  beforeEach(() => {
    // Resetear store entre tests
    act(() => {
      useCounterStore.setState({ count: 0 });
    });
  });

  it("debe incrementar el contador", () => {
    const { increment } = useCounterStore.getState();

    act(() => {
      increment();
    });

    expect(useCounterStore.getState().count).toBe(1);
  });

  it("debe resetear el contador", () => {
    act(() => {
      useCounterStore.setState({ count: 42 });
      useCounterStore.getState().reset();
    });

    expect(useCounterStore.getState().count).toBe(0);
  });
});
```

### Test de componente que usa store

```typescript
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { useCounterStore } from "../stores/counterStore";
import { CounterDisplay } from "./CounterDisplay";

describe("CounterDisplay", () => {
  beforeEach(() => {
    useCounterStore.setState({ count: 0 });
  });

  it("debe mostrar y actualizar el contador", async () => {
    const user = userEvent.setup();
    render(<CounterDisplay />);

    expect(screen.getByText("Contador: 0")).toBeInTheDocument();

    await user.click(screen.getByRole("button", { name: "+" }));
    expect(screen.getByText("Contador: 1")).toBeInTheDocument();

    await user.click(screen.getByRole("button", { name: "-" }));
    expect(screen.getByText("Contador: 0")).toBeInTheDocument();
  });
});
```

---

## Testing en Next.js

### Configuración para App Router

```typescript
// vitest.config.ts (para Next.js)
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";
import path from "path";

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",
    setupFiles: ["./src/test/setup.ts"],
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
});
```

### Mock de `next/navigation`

```typescript
import { vi } from "vitest";

vi.mock("next/navigation", () => ({
  useRouter: () => ({
    push: vi.fn(),
    replace: vi.fn(),
    back: vi.fn(),
    prefetch: vi.fn(),
  }),
  usePathname: () => "/current-path",
  useSearchParams: () => new URLSearchParams("q=test"),
  useParams: () => ({ id: "1" }),
  redirect: vi.fn(),
  notFound: vi.fn(),
}));
```

### Mock de `next/image`

```typescript
vi.mock("next/image", () => ({
  default: (props: React.ImgHTMLAttributes<HTMLImageElement>) => {
    // eslint-disable-next-line @next/next/no-img-element
    return <img {...props} />;
  },
}));
```

### Testing de Server Components (limitado)

```typescript
// Los Server Components se testean mejor con E2E.
// Para unit tests, se puede testear la lógica extraída:

// src/lib/users.ts
export async function getUsers() {
  const res = await fetch(`${process.env.API_URL}/users`);
  if (!res.ok) throw new Error("Error al obtener usuarios");
  return res.json();
}

// src/lib/users.test.ts
import { getUsers } from "./users";

describe("getUsers", () => {
  it("debe retornar usuarios", async () => {
    // MSW intercepta el fetch
    const users = await getUsers();
    expect(users).toHaveLength(2);
  });
});
```

### Testing de Server Actions

```typescript
// src/actions/createUser.ts
"use server";

import { revalidatePath } from "next/cache";
import { z } from "zod";

const schema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
});

export async function createUser(formData: FormData) {
  const parsed = schema.safeParse({
    name: formData.get("name"),
    email: formData.get("email"),
  });

  if (!parsed.success) {
    return { error: parsed.error.flatten().fieldErrors };
  }

  // ... crear usuario
  revalidatePath("/users");
  return { success: true };
}

// Test de la validación (sin el "use server")
import { z } from "zod";

const schema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
});

describe("createUser validation", () => {
  it("debe rechazar email inválido", () => {
    const result = schema.safeParse({ name: "Alice", email: "not-email" });
    expect(result.success).toBe(false);
  });

  it("debe aceptar datos válidos", () => {
    const result = schema.safeParse({ name: "Alice", email: "alice@test.com" });
    expect(result.success).toBe(true);
  });
});
```

---

## Tabla resumen de patrones

| Patrón | Herramienta | Cuándo usar |
|--------|-------------|-------------|
| MSW handlers | `msw` | Mockear cualquier API REST/GraphQL |
| `renderHook` | `@testing-library/react` | Testear hooks aislados |
| Store reset | `store.setState()` | Aislar tests de stores |
| Mock `next/navigation` | `vi.mock` | Componentes con routing Next.js |
| Server Component logic | Vitest + MSW | Lógica extraída de Server Components |
| Server Actions validation | Vitest + Zod | Validación de formularios server |
| E2E para SSR | Playwright | Validar flujo completo Next.js |

---

## Checklist de testing avanzado

- [ ] Configurar MSW con handlers para todas las APIs
- [ ] Testear hooks custom con `renderHook`
- [ ] Resetear stores entre tests
- [ ] Mockear `next/navigation` y `next/image`
- [ ] Extraer lógica de Server Components para testing
- [ ] Validar schemas de Server Actions con unit tests
- [ ] E2E para flujos críticos de Next.js

---

## Ejercicios propuestos

1. **MSW CRUD**: Implementa handlers MSW para un CRUD completo y testea un componente que los consume.
2. **Hook async**: Crea un hook `useFetch<T>(url)` y testéalo con `renderHook` + MSW.
3. **Store complejo**: Testea un store de carrito de compras (agregar, eliminar, calcular total).
4. **Next.js navigation**: Testea un componente de breadcrumbs que usa `usePathname`.

---

## FAQ

**¿MSW reemplaza a mocks manuales de `fetch`?**
Sí. MSW intercepta a nivel de red, lo que significa que funciona con cualquier cliente HTTP (fetch, axios, ky) sin cambiar la implementación.

**¿Puedo testear Server Components con RTL?**
No directamente, ya que son async y se ejecutan en el servidor. Extrae la lógica a funciones testables y usa E2E para el componente completo.

**¿Debo testear el store o el componente que lo usa?**
Ambos. Tests unitarios del store verifican la lógica de estado. Tests de integración del componente verifican que la UI refleja el estado correctamente.

---

> Volver al [README.md](./README.md)
