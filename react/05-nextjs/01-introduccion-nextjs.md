# 01 - Introduccion a Next.js 15

[← Volver al indice](./README.md) | [Siguiente: App Router →](./02-app-router.md)

---

## Explicacion Teorica

### Que es Next.js 15

Next.js es un **framework full-stack de React** creado y mantenido por **Vercel**. Proporciona una capa de abstraccion sobre React que resuelve los problemas mas comunes del desarrollo web moderno: enrutamiento, renderizado en servidor, optimizacion de rendimiento, SEO y despliegue.

Next.js 15 introduce cambios significativos respecto a versiones anteriores:

- **Fetch sin cache por defecto**: A diferencia de Next.js 14, las peticiones fetch ya no se cachean automaticamente
- **Turbopack estable**: El bundler escrito en Rust esta listo para produccion en modo desarrollo
- **APIs asincronas**: `cookies()`, `headers()` y `params` ahora son async
- **Server Actions estables**: Mutaciones de datos desde el servidor completamente estables
- **React 19**: Soporte completo para la ultima version de React
- **Partial Prerendering (experimental)**: Combina contenido estatico y dinamico en una sola ruta

### Por que Next.js

React por si solo es una biblioteca de UI. No incluye enrutamiento, rendering en servidor, ni optimizacion de assets. Next.js completa estas carencias con un enfoque de convenciones sobre configuracion.

```mermaid
graph TD
    A[React Puro] --> B[Solo biblioteca de UI]
    B --> C[Sin routing integrado]
    B --> D[Sin SSR/SSG]
    B --> E[Sin optimizacion de assets]
    B --> F[Configuracion manual]

    G[Next.js 15] --> H[Framework completo]
    H --> I[File-based routing]
    H --> J[SSR + SSG + ISR + Streaming]
    H --> K[Optimizacion automatica]
    H --> L[Zero-config]
    H --> M[Server Actions]
    H --> N[Middleware Edge]

    style A fill:#e74c3c,color:#fff
    style G fill:#0070f3,color:#fff
```

### App Router vs Pages Router

Next.js tiene dos sistemas de enrutamiento. El **App Router** (introducido en Next.js 13) es el estandar moderno, mientras que el **Pages Router** es el sistema legacy.

```mermaid
graph LR
    subgraph "App Router (Moderno)"
        A1[app/page.tsx] --> A2[Server Components por defecto]
        A2 --> A3[Layouts anidados]
        A3 --> A4[Loading/Error UI]
        A4 --> A5[Server Actions]
    end

    subgraph "Pages Router (Legacy)"
        B1[pages/index.tsx] --> B2[Client Components por defecto]
        B2 --> B3[getServerSideProps]
        B3 --> B4[getStaticProps]
        B4 --> B5[API Routes separadas]
    end
```

---

## Cuando Usar / Cuando NO Usar

### Cuando usar Next.js

- Aplicaciones que necesitan **SEO** (e-commerce, blogs, landing pages)
- Proyectos **full-stack** donde el frontend y el backend estan integrados
- Aplicaciones con **rendering hibrido** (partes estaticas + partes dinamicas)
- Equipos que quieren **productividad** con convenciones establecidas
- Cuando necesitas **Server Components** para reducir JavaScript enviado al cliente

### Cuando NO usar Next.js

- **Aplicaciones puramente SPA** sin necesidad de SEO (dashboards internos simples)
- **Micro-frontends** donde se necesita independencia total del framework
- **Aplicaciones moviles** (usar React Native en su lugar)
- Proyectos muy pequenos donde React con Vite es suficiente
- Cuando el equipo no tiene experiencia con Node.js en servidor

---

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| SEO excelente gracias a SSR/SSG | Curva de aprendizaje mas pronunciada que React puro |
| Rendimiento optimizado automaticamente | Dependencia del ecosistema de Vercel |
| File-based routing intuitivo | Complejidad en el modelo de caching |
| Server Components reducen bundle del cliente | Debugging mas complejo (servidor + cliente) |
| Server Actions simplifican mutaciones | Hosting requiere servidor Node.js (excepto export estatico) |
| Turbopack acelera el desarrollo | Cambios frecuentes entre versiones |
| Ecosistema rico y comunidad activa | Overhead innecesario para apps muy simples |
| Despliegue sencillo en Vercel | Vendor lock-in parcial con algunas funcionalidades |

---

## Errores Comunes

### 1. Confundir React con Next.js

```typescript
// ERROR: Pensar que Next.js ES React
// Next.js es un FRAMEWORK construido SOBRE React

// React = Biblioteca para construir interfaces
// Next.js = Framework que agrega routing, SSR, optimizacion, etc.
```

### 2. Usar Pages Router en proyectos nuevos

```typescript
// ERROR: Crear archivos en pages/ para un proyecto nuevo
// pages/index.tsx  <-- NO usar para proyectos nuevos

// CORRECTO: Usar App Router
// app/page.tsx     <-- Estandar moderno
```

### 3. No entender el cambio de caching en Next.js 15

```typescript
// En Next.js 14: fetch cacheaba por defecto
const data = await fetch("https://api.ejemplo.com/datos");
// ^ En Next 14: cacheado automaticamente
// ^ En Next 15: NO cacheado por defecto

// En Next.js 15: debes especificar explicitamente
const dataCacheada = await fetch("https://api.ejemplo.com/datos", {
  cache: "force-cache", // Ahora debes ser explicito
});
```

### 4. Olvidar que cookies/headers son async en Next.js 15

```typescript
// ERROR en Next.js 15
import { cookies } from "next/headers";
const cookieStore = cookies(); // Error: cookies() retorna Promise

// CORRECTO en Next.js 15
const cookieStore = await cookies();
const tema = cookieStore.get("tema");
```

---

## Mejores Practicas

1. **Siempre usar App Router** para proyectos nuevos
2. **Usar TypeScript** - Next.js tiene soporte de primera clase
3. **Usar `src/` directory** para separar codigo fuente de configuracion
4. **Configurar path aliases** con `@/` para imports limpios
5. **Server Components por defecto** - Solo agregar `'use client'` cuando sea necesario
6. **Colocar componentes cerca de donde se usan** siguiendo el principio de colocacion
7. **Usar `loading.tsx` y `error.tsx`** en cada segmento de ruta importante
8. **Variables de entorno**: Prefijo `NEXT_PUBLIC_` solo para variables del cliente

---

## Ejemplo Simple: Primer Proyecto

```typescript
// app/layout.tsx - Layout raiz (obligatorio)
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Mi App Next.js 15",
  description: "Aplicacion creada con Next.js 15 y App Router",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="es">
      <body>{children}</body>
    </html>
  );
}
```

```typescript
// app/page.tsx - Pagina principal (Server Component por defecto)
export default function HomePage() {
  return (
    <main>
      <h1>Bienvenido a Next.js 15</h1>
      <p>Esta pagina se renderiza en el servidor.</p>
    </main>
  );
}
```

```typescript
// app/about/page.tsx - Ruta /about
export default function AboutPage() {
  return (
    <main>
      <h1>Acerca de</h1>
      <p>Pagina creada automaticamente por file-based routing.</p>
    </main>
  );
}
```

---

## Ejemplo Empresarial: Estructura de Proyecto

```typescript
// Estructura empresarial recomendada
// src/
// ├── app/
// │   ├── (auth)/
// │   │   ├── login/page.tsx
// │   │   └── register/page.tsx
// │   ├── (dashboard)/
// │   │   ├── layout.tsx
// │   │   ├── overview/page.tsx
// │   │   └── settings/page.tsx
// │   ├── api/
// │   │   └── health/route.ts
// │   ├── layout.tsx
// │   ├── page.tsx
// │   └── not-found.tsx
// ├── components/
// │   ├── ui/           # Componentes de UI genericos
// │   ├── forms/        # Componentes de formularios
// │   └── layout/       # Header, Footer, Sidebar
// ├── lib/
// │   ├── api.ts        # Cliente HTTP configurado
// │   ├── auth.ts       # Logica de autenticacion
// │   └── utils.ts      # Utilidades generales
// ├── types/
// │   └── index.ts      # Tipos TypeScript compartidos
// └── middleware.ts      # Middleware global

// next.config.ts - Configuracion empresarial
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  reactStrictMode: true,
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "cdn.empresa.com",
      },
      {
        protocol: "https",
        hostname: "api.empresa.com",
      },
    ],
  },
  logging: {
    fetches: {
      fullUrl: true, // Ver URLs completas en logs de desarrollo
    },
  },
  experimental: {
    typedRoutes: true, // Rutas tipadas con TypeScript
  },
};

export default nextConfig;
```

```typescript
// src/lib/api.ts - Cliente HTTP empresarial
const API_BASE = process.env.API_URL || "http://localhost:8080";

interface ApiOptions extends RequestInit {
  timeout?: number;
}

export async function apiFetch<T>(
  endpoint: string,
  options: ApiOptions = {}
): Promise<T> {
  const { timeout = 10000, ...fetchOptions } = options;

  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), timeout);

  try {
    const response = await fetch(`${API_BASE}${endpoint}`, {
      ...fetchOptions,
      signal: controller.signal,
      headers: {
        "Content-Type": "application/json",
        ...fetchOptions.headers,
      },
    });

    if (!response.ok) {
      throw new Error(`API Error: ${response.status} ${response.statusText}`);
    }

    return response.json() as Promise<T>;
  } finally {
    clearTimeout(timeoutId);
  }
}
```

---

## Tabla Comparativa: Next.js vs Alternativas

| Caracteristica | Next.js 15 | Remix | Astro | Vite + React |
|----------------|-----------|-------|-------|--------------|
| Server Components | Si | No | Si (Astro Islands) | No |
| File-based Routing | Si | Si | Si | No (manual) |
| SSR | Si | Si | Si | Plugin necesario |
| SSG | Si | No nativo | Si (default) | Plugin necesario |
| ISR | Si | No | No | No |
| Streaming | Si | Si | Si | No |
| Server Actions | Si | Actions | No | No |
| Edge Runtime | Si | Si | Si | No |
| Optimizacion imagenes | Integrada | Manual | Integrada | Manual |
| Empresa detras | Vercel | Shopify | Astro | Comunidad |

---

## Tabla Comparativa: Next.js vs Spring Boot

| Aspecto | Next.js 15 | Spring Boot |
|---------|-----------|-------------|
| Lenguaje | TypeScript/JavaScript | Java/Kotlin |
| Tipo | Full-stack (frontend-first) | Backend (con templates opcionales) |
| Routing | File-based (convencion) | Anotaciones (@GetMapping) |
| Rendering | SSR, SSG, CSR, Streaming | Templates (Thymeleaf) o API REST |
| ORM | Prisma, Drizzle | JPA/Hibernate |
| Despliegue | Vercel, Docker, Node.js | Tomcat, Docker, JAR |
| Build | Turbopack/Webpack | Maven/Gradle |
| API Routes | Route Handlers (app/api/) | @RestController |
| Middleware | middleware.ts (Edge) | Filtros/Interceptores |

### Arquitectura complementaria

```mermaid
sequenceDiagram
    participant U as Usuario
    participant N as Next.js 15
    participant S as Spring Boot API
    participant DB as Base de Datos

    U->>N: Solicita pagina
    N->>S: Fetch datos (Server Component)
    S->>DB: Query
    DB-->>S: Resultados
    S-->>N: JSON Response
    N-->>U: HTML renderizado + datos
```

---

## Diagrama: Flujo de una Request en Next.js

```mermaid
flowchart TD
    A[Request del navegador] --> B{Middleware}
    B -->|Redireccion| C[Otra ruta]
    B -->|Continua| D{Tipo de ruta}
    D -->|Pagina| E[Buscar page.tsx]
    D -->|API| F[Route Handler]
    E --> G{Server o Client Component?}
    G -->|Server Component| H[Renderizar en servidor]
    G -->|Client Component| I[Enviar JS al cliente]
    H --> J[Generar HTML]
    I --> J
    J --> K[Respuesta al navegador]
    K --> L[Hidratacion de Client Components]
    L --> M[App interactiva]

    style A fill:#3498db,color:#fff
    style M fill:#2ecc71,color:#fff
```

---

## Checklist

- [ ] Entiendo que es Next.js y su relacion con React
- [ ] Conozco las novedades de Next.js 15 respecto a versiones anteriores
- [ ] Comprendo la diferencia entre App Router y Pages Router
- [ ] Se cuando usar y cuando no usar Next.js
- [ ] Puedo crear un proyecto Next.js 15 desde cero
- [ ] Entiendo la arquitectura request flow de Next.js
- [ ] Conozco las diferencias entre Next.js y frameworks alternativos
- [ ] Se como integrar Next.js con un backend como Spring Boot

---

## Errores Comunes en Entrevistas

| Error | Correccion |
|-------|-----------|
| "Next.js es un backend" | Es un framework full-stack centrado en el frontend |
| "App Router y Pages Router son lo mismo" | App Router usa Server Components; Pages Router es legacy |
| "Next.js solo sirve para SSR" | Soporta SSR, SSG, ISR, CSR y Streaming |
| Confundir Next.js con Nuxt.js | Next.js = React, Nuxt.js = Vue |
| "Server Components son lo mismo que SSR" | SSR es una tecnica de rendering; RSC es un modelo de componentes |
| No saber que fetch no cachea por defecto en Next 15 | En Next 14 cacheaba por defecto; en 15 cambio a no-cache |
| "Necesitas Vercel para usar Next.js" | Se puede desplegar en cualquier hosting con Node.js |

---

## Enlaces Oficiales

- [Documentacion de Next.js](https://nextjs.org/docs)
- [Blog de Next.js 15](https://nextjs.org/blog/next-15)
- [Next.js Learn (tutorial interactivo)](https://nextjs.org/learn)
- [GitHub de Next.js](https://github.com/vercel/next.js)
- [Turbopack](https://turbo.build/pack)

---

[← Volver al indice](./README.md) | [Siguiente: App Router →](./02-app-router.md)
