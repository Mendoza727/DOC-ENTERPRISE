# 03 - React Server Components (RSC)

[← Anterior: App Router](./02-app-router.md) | [Siguiente: Server Actions →](./04-server-actions.md)

---

## Explicacion Teorica

### Que son los React Server Components

Los **React Server Components (RSC)** son un nuevo paradigma de React que permite renderizar componentes exclusivamente en el servidor. A diferencia del SSR tradicional (que renderiza en servidor pero luego hidrata en cliente), los Server Components **nunca se envian al navegador como JavaScript**.

Esto significa que:

- El codigo del componente permanece en el servidor
- Pueden acceder directamente a bases de datos, sistema de archivos y APIs privadas
- No contribuyen al bundle de JavaScript del cliente
- No pueden usar hooks interactivos (`useState`, `useEffect`, `onClick`)

En Next.js 15 con App Router, **todos los componentes son Server Components por defecto**. Para convertir un componente en Client Component, se debe agregar la directiva `'use client'` al inicio del archivo.

### Modelo Mental: Server vs Client

```mermaid
graph TD
    subgraph "Servidor"
        A[Server Component] --> B[Acceso a DB]
        A --> C[Acceso a filesystem]
        A --> D[APIs privadas]
        A --> E[Variables de entorno secretas]
        A --> F[Renderiza HTML]
        A --> G[0 KB de JS al cliente]
    end

    subgraph "Cliente (Navegador)"
        H[Client Component] --> I[useState / useReducer]
        H --> J[useEffect]
        H --> K[Event handlers onClick/onChange]
        H --> L[Browser APIs]
        H --> M[Interactividad]
        H --> N[Contribuye al bundle JS]
    end

    style A fill:#16a085,color:#fff
    style H fill:#e67e22,color:#fff
```

### La Directiva 'use client'

La directiva `'use client'` marca la **frontera** entre codigo de servidor y codigo de cliente. Todo lo que se importe dentro de un archivo marcado con `'use client'` tambien se convierte en parte del bundle del cliente.

```mermaid
flowchart TD
    A[app/page.tsx - Server Component] --> B[components/Header.tsx - Server]
    A --> C["components/Counter.tsx - 'use client'"]
    C --> D[Toda dependencia de Counter = bundle cliente]
    B --> E[0 JS enviado al cliente]

    style A fill:#16a085,color:#fff
    style B fill:#16a085,color:#fff
    style C fill:#e67e22,color:#fff
    style D fill:#e67e22,color:#fff
    style E fill:#16a085,color:#fff
```

---

## Cuando Usar Cada Tipo

### Usar Server Component cuando

- Se necesita **acceder a datos** (fetch, base de datos, filesystem)
- Se trabaja con **informacion sensible** (tokens, API keys)
- Se quiere **reducir el JavaScript** enviado al cliente
- El componente **no necesita interactividad**
- Se usan **dependencias pesadas** que no necesitan estar en el cliente

### Usar Client Component cuando

- Se necesitan **hooks de React** (`useState`, `useEffect`, `useRef`)
- Se requieren **event listeners** (`onClick`, `onChange`, `onSubmit`)
- Se usan **Browser APIs** (`localStorage`, `window`, `navigator`)
- Se necesitan **efectos** o **suscripciones**
- Se usa una libreria que requiere contexto del navegador

---

## Ventajas y Desventajas

### Server Components

| Ventajas | Desventajas |
|----------|-------------|
| Zero JavaScript en el cliente | Sin interactividad directa |
| Acceso directo a datos del servidor | No pueden usar hooks de estado |
| Mejor rendimiento inicial | No pueden usar event handlers |
| Seguridad (secrets nunca llegan al cliente) | No pueden usar Browser APIs |
| Dependencias pesadas no afectan bundle | Requieren un servidor Node.js |

### Client Components

| Ventajas | Desventajas |
|----------|-------------|
| Interactividad completa | Aumentan el bundle de JS |
| Acceso a Browser APIs | No pueden acceder directamente a DB |
| Hooks de React disponibles | Secrets expuestos si no se tiene cuidado |
| Compatibilidad con librerias existentes | Rendimiento inicial inferior |

---

## Errores Comunes

### 1. Usar hooks en Server Components

```typescript
// ERROR: useState en un Server Component
// app/dashboard/page.tsx (Server Component por defecto)
import { useState } from "react";

export default function DashboardPage() {
  const [count, setCount] = useState(0); // Error en runtime
  return <div>{count}</div>;
}

// CORRECTO: Extraer a un Client Component
// components/counter.tsx
"use client";
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <p>Contador: {count}</p>
      <button onClick={() => setCount(count + 1)}>Incrementar</button>
    </div>
  );
}

// app/dashboard/page.tsx (sigue siendo Server Component)
import { Counter } from "@/components/counter";

export default function DashboardPage() {
  return (
    <div>
      <h1>Dashboard</h1>
      <Counter /> {/* Client Component dentro de Server Component */}
    </div>
  );
}
```

### 2. Poner 'use client' en todas partes

```typescript
// ERROR: Marcar todo como 'use client' por defecto
"use client"; // NO HACER ESTO en componentes que no lo necesitan

export default function UserCard({ name, email }: { name: string; email: string }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{email}</p>
    </div>
  );
}
// Este componente no necesita 'use client' porque no usa hooks ni eventos

// CORRECTO: Dejarlo como Server Component
export default function UserCard({ name, email }: { name: string; email: string }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{email}</p>
    </div>
  );
}
```

### 3. Pasar funciones como props de Server a Client Component

```typescript
// ERROR: Pasar funciones no serializables
// app/page.tsx (Server Component)
import { ClientButton } from "@/components/client-button";

export default function Page() {
  const handleClick = () => {
    console.log("clicked"); // Esta funcion no es serializable
  };

  return <ClientButton onClick={handleClick} />; // Error
}

// CORRECTO: Definir la funcion dentro del Client Component
// o usar Server Actions con 'use server'
"use client";
export function ClientButton() {
  const handleClick = () => {
    console.log("clicked");
  };
  return <button onClick={handleClick}>Click</button>;
}
```

### 4. Importar un Server Component dentro de un Client Component

```typescript
// ERROR: Importar Server Component en Client Component
"use client";
import { ServerDataComponent } from "./server-data"; // Esto lo convierte en Client

export function Dashboard() {
  return <ServerDataComponent />; // Ya no es un Server Component
}

// CORRECTO: Pasar como children (composicion)
"use client";
export function Dashboard({ children }: { children: React.ReactNode }) {
  const [open, setOpen] = useState(true);
  return <div>{open && children}</div>;
}

// app/page.tsx (Server Component)
import { Dashboard } from "@/components/dashboard";
import { ServerDataComponent } from "@/components/server-data";

export default function Page() {
  return (
    <Dashboard>
      <ServerDataComponent /> {/* Sigue siendo Server Component */}
    </Dashboard>
  );
}
```

---

## Mejores Practicas

1. **Server Components por defecto** - Solo agregar `'use client'` cuando sea estrictamente necesario
2. **Mover `'use client'` lo mas abajo posible** en el arbol de componentes
3. **Usar composicion** (children/slots) para mezclar Server y Client Components
4. **No pasar objetos no serializables** como props entre Server y Client
5. **Separar data fetching (Server)** de interactividad (Client)
6. **Nombrar archivos claramente** - Prefijar Client Components si ayuda al equipo
7. **Usar `Suspense`** para envolver Client Components que cargan datos
8. **Mantener secrets en Server Components** - Nunca importar variables de entorno privadas en Client Components

---

## Ejemplo Simple: Composicion Server + Client

```typescript
// components/search-input.tsx - Client Component para interactividad
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";

export function SearchInput() {
  const [query, setQuery] = useState("");
  const router = useRouter();

  const handleSearch = (e: React.FormEvent) => {
    e.preventDefault();
    router.push(`/search?q=${encodeURIComponent(query)}`);
  };

  return (
    <form onSubmit={handleSearch}>
      <input
        type="text"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Buscar..."
      />
      <button type="submit">Buscar</button>
    </form>
  );
}
```

```typescript
// app/page.tsx - Server Component que usa el Client Component
import { SearchInput } from "@/components/search-input";

interface Product {
  id: number;
  name: string;
  price: number;
}

async function getProducts(): Promise<Product[]> {
  // Acceso directo a datos desde el servidor
  const res = await fetch("https://api.ejemplo.com/products");
  return res.json();
}

export default async function HomePage() {
  const products = await getProducts(); // Se ejecuta en el servidor

  return (
    <div>
      <h1>Tienda</h1>
      <SearchInput /> {/* Interactividad en el cliente */}

      {/* Renderizado en el servidor - 0 JS */}
      <ul>
        {products.map((product) => (
          <li key={product.id}>
            {product.name} - ${product.price}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Ejemplo Empresarial: Patron de Composicion Avanzado

```typescript
// types/index.ts
export interface User {
  id: string;
  name: string;
  email: string;
  role: "admin" | "user";
  avatar: string;
}

export interface Notification {
  id: string;
  message: string;
  read: boolean;
  createdAt: string;
}
```

```typescript
// lib/data.ts - Funciones de datos (solo servidor)
import "server-only"; // Paquete que previene importacion en cliente

import { User, Notification } from "@/types";

export async function getCurrentUser(): Promise<User> {
  const res = await fetch(`${process.env.API_URL}/me`, {
    headers: {
      Authorization: `Bearer ${process.env.AUTH_SECRET}`,
    },
    next: { revalidate: 300 },
  });
  return res.json();
}

export async function getNotifications(userId: string): Promise<Notification[]> {
  const res = await fetch(`${process.env.API_URL}/users/${userId}/notifications`, {
    headers: {
      Authorization: `Bearer ${process.env.AUTH_SECRET}`,
    },
    cache: "no-store",
  });
  return res.json();
}
```

```typescript
// components/layout/user-menu.tsx - Client Component (interactividad)
"use client";

import { useState, useRef, useEffect } from "react";
import type { User } from "@/types";

interface UserMenuProps {
  user: User;
  children?: React.ReactNode; // Slot para Server Components
}

export function UserMenu({ user, children }: UserMenuProps) {
  const [open, setOpen] = useState(false);
  const menuRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const handleClickOutside = (e: MouseEvent) => {
      if (menuRef.current && !menuRef.current.contains(e.target as Node)) {
        setOpen(false);
      }
    };
    document.addEventListener("mousedown", handleClickOutside);
    return () => document.removeEventListener("mousedown", handleClickOutside);
  }, []);

  return (
    <div ref={menuRef} className="relative">
      <button onClick={() => setOpen(!open)} className="flex items-center gap-2">
        <img src={user.avatar} alt={user.name} className="w-8 h-8 rounded-full" />
        <span>{user.name}</span>
      </button>

      {open && (
        <div className="absolute right-0 mt-2 w-64 bg-white shadow-lg rounded-lg p-4">
          <p className="text-sm text-gray-600">{user.email}</p>
          <p className="text-xs text-gray-400">Rol: {user.role}</p>
          <hr className="my-2" />
          {children} {/* Server Components inyectados via composicion */}
          <button
            onClick={() => {/* logout logic */}}
            className="w-full text-left text-red-600 mt-2"
          >
            Cerrar sesion
          </button>
        </div>
      )}
    </div>
  );
}
```

```typescript
// components/layout/notification-badge.tsx - Server Component
import { getNotifications } from "@/lib/data";

export async function NotificationBadge({ userId }: { userId: string }) {
  const notifications = await getNotifications(userId);
  const unread = notifications.filter((n) => !n.read).length;

  return (
    <div className="flex items-center gap-2">
      <span>Notificaciones</span>
      {unread > 0 && (
        <span className="bg-red-500 text-white text-xs rounded-full px-2 py-0.5">
          {unread}
        </span>
      )}
    </div>
  );
}
```

```typescript
// app/(dashboard)/layout.tsx - Composicion en el layout
import { getCurrentUser } from "@/lib/data";
import { UserMenu } from "@/components/layout/user-menu";
import { NotificationBadge } from "@/components/layout/notification-badge";
import { Suspense } from "react";

export default async function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const user = await getCurrentUser();

  return (
    <div className="min-h-screen">
      <header className="flex justify-between items-center p-4 border-b">
        <h1>Dashboard</h1>
        <UserMenu user={user}>
          {/* Server Component dentro de Client Component via children */}
          <Suspense fallback={<span>Cargando notificaciones...</span>}>
            <NotificationBadge userId={user.id} />
          </Suspense>
        </UserMenu>
      </header>
      <main className="p-6">{children}</main>
    </div>
  );
}
```

---

## Tabla Comparativa: Server vs Client Components

| Caracteristica | Server Component | Client Component |
|----------------|-----------------|------------------|
| Directiva | Ninguna (default) | `'use client'` |
| useState / useReducer | No | Si |
| useEffect | No | Si |
| Event handlers (onClick) | No | Si |
| Browser APIs | No | Si |
| Fetch de datos (async/await) | Si (directo) | Si (useEffect/SWR/React Query) |
| Acceso a DB / filesystem | Si | No |
| Variables de entorno privadas | Si | No (solo NEXT_PUBLIC_) |
| Bundle de JS | 0 KB | Contribuye al bundle |
| Renderizado | Solo servidor | Servidor (SSR) + Cliente (hidratacion) |
| Puede importar Client Components | Si | Si |
| Puede importar Server Components | Si | No (usar composicion) |

---

## Diagrama: Arbol de Componentes Mixto

```mermaid
graph TD
    A["RootLayout (Server)"] --> B["Header (Server)"]
    A --> C["Main Content (Server)"]
    A --> D["Footer (Server)"]

    B --> E["Logo (Server)"]
    B --> F["Navigation (Server)"]
    B --> G["UserMenu (Client) 'use client'"]

    C --> H["ProductList (Server)"]
    C --> I["SearchBar (Client) 'use client'"]

    H --> J["ProductCard (Server)"]
    J --> K["AddToCartButton (Client) 'use client'"]

    G --> L["NotificationBadge (Server via children)"]

    style A fill:#16a085,color:#fff
    style B fill:#16a085,color:#fff
    style C fill:#16a085,color:#fff
    style D fill:#16a085,color:#fff
    style E fill:#16a085,color:#fff
    style F fill:#16a085,color:#fff
    style H fill:#16a085,color:#fff
    style J fill:#16a085,color:#fff
    style L fill:#16a085,color:#fff
    style G fill:#e67e22,color:#fff
    style I fill:#e67e22,color:#fff
    style K fill:#e67e22,color:#fff
```

---

## Checklist

- [ ] Entiendo que son los React Server Components y su diferencia con SSR
- [ ] Se cuando usar Server Components vs Client Components
- [ ] Domino la directiva 'use client' y donde colocarla
- [ ] Comprendo el patron de composicion para mezclar Server y Client
- [ ] Se que props entre Server y Client deben ser serializables
- [ ] Conozco el paquete 'server-only' para prevenir imports accidentales
- [ ] Entiendo que Server Components no envian JS al cliente
- [ ] Puedo identificar cuando un componente necesita ser Client Component

---

## Errores Comunes en Entrevistas

| Error | Correccion |
|-------|-----------|
| "Server Components son lo mismo que SSR" | SSR renderiza en servidor y luego hidrata; RSC nunca envian JS |
| "Todos los componentes deben ser Client Components" | Solo los que necesitan interactividad |
| "No se pueden mezclar Server y Client" | Se pueden mezclar mediante composicion (children) |
| "'use client' hace que el componente solo corra en el cliente" | Tambien se pre-renderiza en servidor (SSR), pero luego hidrata |
| "Server Components no pueden tener Client Components hijos" | Si pueden, es el patron recomendado |
| "No se pueden hacer fetch de datos en Client Components" | Si se puede (useEffect, SWR), pero Server Components son preferibles |

---

## Enlaces Oficiales

- [Server Components - Documentacion](https://nextjs.org/docs/app/building-your-application/rendering/server-components)
- [Client Components - Documentacion](https://nextjs.org/docs/app/building-your-application/rendering/client-components)
- [Composition Patterns](https://nextjs.org/docs/app/building-your-application/rendering/composition-patterns)
- [React Server Components RFC](https://github.com/reactjs/rfcs/blob/main/text/0188-server-components.md)
- [Paquete server-only](https://www.npmjs.com/package/server-only)

---

[← Anterior: App Router](./02-app-router.md) | [Siguiente: Server Actions →](./04-server-actions.md)
