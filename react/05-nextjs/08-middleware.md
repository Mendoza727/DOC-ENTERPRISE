# 06 - Middleware

[← Anterior: Data Fetching](./05-data-fetching.md) | [Siguiente: Rendering →](./07-rendering.md)

---

## Explicacion Teorica

### Que es Middleware en Next.js

El **Middleware** en Next.js es codigo que se ejecuta **antes** de que una request sea completada. Se ejecuta en el **Edge Runtime** (un entorno ligero de JavaScript) y permite interceptar, modificar o redirigir requests antes de que lleguen a las paginas o API routes.

El middleware se define en un unico archivo `middleware.ts` (o `.js`) ubicado en la raiz del proyecto (o dentro de `src/` si se usa esa estructura).

### Flujo de Ejecucion

```mermaid
sequenceDiagram
    participant C as Cliente
    participant M as Middleware (Edge)
    participant S as Servidor Next.js
    participant P as Pagina/API

    C->>M: Request HTTP
    M->>M: Evaluar request
    alt Redireccion
        M-->>C: 302 Redirect
    else Reescritura
        M->>S: Request modificada
        S->>P: Renderizar pagina
        P-->>S: HTML
        S-->>C: Response
    else Continuar
        M->>S: Request original
        S->>P: Renderizar pagina
        P-->>S: HTML
        S-->>C: Response
    else Responder directamente
        M-->>C: Response (ej: 401)
    end
```

### Capacidades del Middleware

El middleware puede:

- **Redirigir** a otra URL (`NextResponse.redirect`)
- **Reescribir** la URL internamente (`NextResponse.rewrite`)
- **Modificar headers** de request y response
- **Leer y establecer cookies**
- **Responder directamente** sin continuar al servidor
- **Ejecutar logica condicional** basada en la URL, headers, cookies

### Limitaciones del Edge Runtime

El middleware se ejecuta en el Edge Runtime, que tiene limitaciones:

- No puede acceder a Node.js APIs (fs, path, etc.)
- No puede usar modulos npm que dependan de Node.js
- Tamano del bundle limitado
- No puede hacer operaciones de larga duracion
- No puede acceder directamente a bases de datos (excepto edge-compatible)

```mermaid
graph TD
    A[Edge Runtime] --> B[Limitaciones]
    B --> C[Sin Node.js APIs]
    B --> D[Sin fs/path/child_process]
    B --> E[Bundle size limitado]
    B --> F[Sin DB directa]

    A --> G[Capacidades]
    G --> H[fetch API]
    G --> I[Web Crypto API]
    G --> J[TextEncoder/Decoder]
    G --> K[Headers/Response/Request]
    G --> L[Cookies]

    style A fill:#0070f3,color:#fff
    style B fill:#e74c3c,color:#fff
    style G fill:#27ae60,color:#fff
```

---

## Cuando Usar / Cuando NO Usar

### Cuando usar Middleware

- **Autenticacion y autorizacion**: Verificar tokens/sesiones antes de servir paginas
- **Redirecciones**: URLs antiguas, geolocation, A/B testing
- **Internacionalizacion (i18n)**: Detectar idioma y redirigir a locale correcto
- **Rate limiting basico**: Limitar requests por IP
- **Bot detection**: Bloquear bots no deseados
- **Feature flags**: Servir diferentes versiones de una pagina

### Cuando NO usar Middleware

- **Logica de negocio compleja** (usar Server Components o API routes)
- **Acceso a base de datos** (usar Server Components)
- **Operaciones CPU-intensivas** (usar API routes con Node.js runtime)
- **Autenticacion compleja** con muchas queries (usar middleware solo para verificacion rapida)
- **Procesamiento de archivos** (usar API routes)

---

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Se ejecuta antes de todo (muy rapido) | Edge Runtime tiene limitaciones |
| Ideal para auth/redirects globales | Solo un archivo middleware.ts por proyecto |
| Baja latencia (Edge) | No puede acceder a Node.js APIs |
| Modifica headers y cookies facilmente | Debugging mas dificil que codigo regular |
| Matcher para filtrar rutas | Logica compleja se vuelve dificil de mantener |
| No afecta el bundle del cliente | No puede hacer queries a DB directamente |

---

## Errores Comunes

### 1. Colocar middleware.ts en la carpeta incorrecta

```
// ERROR: Dentro de app/
app/
  middleware.ts   <-- NO funciona aqui

// CORRECTO: En la raiz del proyecto
middleware.ts     <-- Raiz del proyecto
app/
  page.tsx

// CORRECTO: Si usas src/
src/
  middleware.ts   <-- Dentro de src/
  app/
    page.tsx
```

### 2. No usar matcher y procesar todas las requests

```typescript
// ERROR: Sin matcher, se ejecuta para TODAS las requests (imagenes, CSS, etc.)
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  // Esto se ejecuta incluso para /_next/static/*, favicon.ico, etc.
  console.log("Request:", request.url);
  return NextResponse.next();
}

// CORRECTO: Usar matcher para filtrar
export function middleware(request: NextRequest) {
  console.log("Request:", request.url);
  return NextResponse.next();
}

export const config = {
  matcher: [
    // Excluir archivos estaticos y assets
    "/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)",
  ],
};
```

### 3. Intentar usar Node.js APIs en middleware

```typescript
// ERROR: Usar modulos de Node.js
import fs from "fs"; // No disponible en Edge Runtime
import { PrismaClient } from "@prisma/client"; // No compatible con Edge

export function middleware(request: NextRequest) {
  const config = fs.readFileSync("config.json"); // Error
  const db = new PrismaClient(); // Error
}

// CORRECTO: Usar solo APIs compatibles con Edge
export function middleware(request: NextRequest) {
  // Usar fetch para APIs externas
  const response = await fetch("https://auth.api.com/verify", {
    headers: { Authorization: request.headers.get("authorization") || "" },
  });

  // Usar cookies
  const token = request.cookies.get("session")?.value;
}
```

### 4. No manejar correctamente las redirecciones

```typescript
// ERROR: Redireccion infinita
export function middleware(request: NextRequest) {
  const isAuthenticated = checkAuth(request);
  if (!isAuthenticated) {
    return NextResponse.redirect(new URL("/login", request.url));
    // Si /login tambien pasa por middleware, crea loop infinito
  }
}

// CORRECTO: Excluir rutas publicas
export function middleware(request: NextRequest) {
  const publicPaths = ["/login", "/register", "/api/auth"];
  const isPublic = publicPaths.some((path) =>
    request.nextUrl.pathname.startsWith(path)
  );

  if (isPublic) return NextResponse.next();

  const token = request.cookies.get("session")?.value;
  if (!token) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  return NextResponse.next();
}
```

---

## Mejores Practicas

1. **Siempre usar `matcher`** para evitar procesamiento innecesario
2. **Mantener el middleware ligero** - Solo logica rapida y simple
3. **Excluir rutas publicas** para evitar redirecciones infinitas
4. **No duplicar logica de auth** - Middleware para verificacion rapida, Server Components para autorizacion detallada
5. **Usar `NextResponse.next()` con headers** para pasar informacion a las paginas
6. **Loggear con cuidado** - El middleware se ejecuta en CADA request que matchea
7. **Testear el matcher** exhaustivamente para asegurar cobertura correcta
8. **No hacer operaciones pesadas** - El Edge Runtime tiene limites de ejecucion

---

## Ejemplo Simple: Autenticacion Basica

```typescript
// middleware.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const token = request.cookies.get("auth-token")?.value;
  const { pathname } = request.nextUrl;

  // Rutas publicas que no requieren autenticacion
  const publicPaths = ["/", "/login", "/register", "/about"];
  const isPublicPath = publicPaths.includes(pathname);

  // Si es ruta publica, continuar
  if (isPublicPath) {
    // Si ya esta autenticado y va a login, redirigir a dashboard
    if (token && (pathname === "/login" || pathname === "/register")) {
      return NextResponse.redirect(new URL("/dashboard", request.url));
    }
    return NextResponse.next();
  }

  // Si no tiene token, redirigir a login
  if (!token) {
    const loginUrl = new URL("/login", request.url);
    loginUrl.searchParams.set("callbackUrl", pathname);
    return NextResponse.redirect(loginUrl);
  }

  // Continuar con la request
  return NextResponse.next();
}

export const config = {
  matcher: [
    "/((?!_next/static|_next/image|favicon.ico|api/webhooks|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)",
  ],
};
```

---

## Ejemplo Empresarial: Middleware Multi-Funcional

```typescript
// middleware.ts - Middleware empresarial completo
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

// Configuracion centralizada
const PUBLIC_PATHS = ["/", "/login", "/register", "/forgot-password"];
const API_AUTH_PATHS = ["/api/auth"];
const ADMIN_PATHS = ["/admin"];
const SUPPORTED_LOCALES = ["es", "en", "pt"];
const DEFAULT_LOCALE = "es";

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  const response = NextResponse.next();

  // --- 1. LOGGING ---
  const requestId = crypto.randomUUID();
  response.headers.set("x-request-id", requestId);
  response.headers.set("x-middleware-timestamp", Date.now().toString());

  // --- 2. CORS para APIs ---
  if (pathname.startsWith("/api/")) {
    response.headers.set("Access-Control-Allow-Origin", process.env.ALLOWED_ORIGIN || "*");
    response.headers.set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS");
    response.headers.set("Access-Control-Allow-Headers", "Content-Type, Authorization");

    if (request.method === "OPTIONS") {
      return new NextResponse(null, { status: 204, headers: response.headers });
    }
  }

  // --- 3. INTERNACIONALIZACION ---
  if (!pathname.startsWith("/api/") && !pathname.startsWith("/_next/")) {
    const locale = detectLocale(request);
    response.headers.set("x-locale", locale);
    response.cookies.set("locale", locale, { path: "/" });
  }

  // --- 4. AUTENTICACION ---
  const isPublic = PUBLIC_PATHS.includes(pathname) ||
    API_AUTH_PATHS.some((p) => pathname.startsWith(p));

  if (!isPublic) {
    const token = request.cookies.get("session-token")?.value;

    if (!token) {
      if (pathname.startsWith("/api/")) {
        return NextResponse.json(
          { error: "No autorizado" },
          { status: 401 }
        );
      }
      const loginUrl = new URL("/login", request.url);
      loginUrl.searchParams.set("callbackUrl", pathname);
      return NextResponse.redirect(loginUrl);
    }

    // Verificar token con servicio de auth (ligero)
    try {
      const authResponse = await fetch(
        `${process.env.AUTH_SERVICE_URL}/verify`,
        {
          headers: { Authorization: `Bearer ${token}` },
        }
      );

      if (!authResponse.ok) {
        const loginUrl = new URL("/login", request.url);
        return NextResponse.redirect(loginUrl);
      }

      const user = await authResponse.json();

      // --- 5. AUTORIZACION por rol ---
      if (ADMIN_PATHS.some((p) => pathname.startsWith(p))) {
        if (user.role !== "admin") {
          return NextResponse.redirect(new URL("/unauthorized", request.url));
        }
      }

      // Pasar datos del usuario a los Server Components via headers
      response.headers.set("x-user-id", user.id);
      response.headers.set("x-user-role", user.role);
    } catch (error) {
      // Si el servicio de auth no responde, permitir acceso
      // (la pagina puede hacer su propia verificacion)
      console.error("Auth service error:", error);
    }
  }

  // --- 6. SECURITY HEADERS ---
  response.headers.set("X-Frame-Options", "DENY");
  response.headers.set("X-Content-Type-Options", "nosniff");
  response.headers.set("Referrer-Policy", "strict-origin-when-cross-origin");
  response.headers.set(
    "Content-Security-Policy",
    "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline';"
  );

  return response;
}

// Funcion auxiliar para detectar locale
function detectLocale(request: NextRequest): string {
  // 1. Cookie existente
  const cookieLocale = request.cookies.get("locale")?.value;
  if (cookieLocale && SUPPORTED_LOCALES.includes(cookieLocale)) {
    return cookieLocale;
  }

  // 2. Accept-Language header
  const acceptLanguage = request.headers.get("accept-language");
  if (acceptLanguage) {
    const preferred = acceptLanguage.split(",")[0].split("-")[0].toLowerCase();
    if (SUPPORTED_LOCALES.includes(preferred)) {
      return preferred;
    }
  }

  // 3. Default
  return DEFAULT_LOCALE;
}

export const config = {
  matcher: [
    "/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp|ico)$).*)",
  ],
};
```

```typescript
// lib/middleware-helpers.ts - Leer headers del middleware en Server Components
import { headers } from "next/headers";

export async function getMiddlewareUser() {
  const headersList = await headers();
  const userId = headersList.get("x-user-id");
  const userRole = headersList.get("x-user-role");
  const locale = headersList.get("x-locale");

  return { userId, userRole, locale };
}

// Uso en un Server Component
// app/(dashboard)/page.tsx
import { getMiddlewareUser } from "@/lib/middleware-helpers";

export default async function DashboardPage() {
  const { userId, userRole, locale } = await getMiddlewareUser();

  return (
    <div>
      <p>Usuario: {userId}</p>
      <p>Rol: {userRole}</p>
      <p>Idioma: {locale}</p>
    </div>
  );
}
```

---

## Tabla Comparativa: Middleware vs Server Component Auth

| Aspecto | Middleware | Server Component |
|---------|-----------|-----------------|
| Cuando se ejecuta | Antes de todo | Durante renderizado |
| Runtime | Edge | Node.js |
| Acceso a DB | No (directo) | Si |
| Velocidad | Muy rapido | Depende de la logica |
| Uso ideal | Verificacion rapida de token | Autorizacion detallada con queries |
| Redireccion | Antes de renderizar | Despues de iniciar render |
| Headers/Cookies | Si (modificar) | Si (leer) |

---

## Tabla: Metodos de NextResponse

| Metodo | Proposito | Ejemplo |
|--------|-----------|---------|
| `NextResponse.next()` | Continuar al destino | `return NextResponse.next()` |
| `NextResponse.redirect(url)` | Redirigir (302/307) | `return NextResponse.redirect(new URL('/login', req.url))` |
| `NextResponse.rewrite(url)` | Reescribir URL internamente | `return NextResponse.rewrite(new URL('/es/home', req.url))` |
| `NextResponse.json(data)` | Responder con JSON | `return NextResponse.json({ error: 'No auth' }, { status: 401 })` |

---

## Diagrama: Matcher y Filtrado de Rutas

```mermaid
flowchart TD
    A[Todas las Requests] --> B{Matcher Config}
    B -->|"Excluidas: /_next/*, favicon, imagenes"| C[No pasan por middleware]
    B -->|"Incluidas: /*, /dashboard/*, /api/*"| D[Middleware se ejecuta]

    D --> E{Ruta publica?}
    E -->|Si| F[NextResponse.next]
    E -->|No| G{Tiene token?}
    G -->|No| H[Redirect a /login]
    G -->|Si| I{Token valido?}
    I -->|No| H
    I -->|Si| J{Tiene permiso?}
    J -->|No| K[Redirect a /unauthorized]
    J -->|Si| L[NextResponse.next + headers]

    style A fill:#3498db,color:#fff
    style D fill:#f39c12,color:#fff
    style H fill:#e74c3c,color:#fff
    style L fill:#27ae60,color:#fff
```

---

## Checklist

- [ ] Entiendo que es el middleware y donde se coloca el archivo
- [ ] Se la diferencia entre redirect, rewrite y next
- [ ] Comprendo las limitaciones del Edge Runtime
- [ ] Se usar matcher para filtrar rutas
- [ ] Puedo implementar autenticacion basica con middleware
- [ ] Entiendo como pasar datos del middleware a Server Components via headers
- [ ] Se implementar CORS y security headers
- [ ] Comprendo cuando usar middleware vs autenticacion en Server Components

---

## Errores Comunes en Entrevistas

| Error | Correccion |
|-------|-----------|
| "Puedo tener multiples archivos middleware" | Solo un middleware.ts por proyecto |
| "Middleware usa Node.js runtime" | Usa Edge Runtime con limitaciones |
| "Puedo acceder a la DB desde middleware" | No directamente; usar fetch a una API |
| No conocer el matcher | Sin matcher, middleware se ejecuta para todo (incluso assets) |
| "Middleware reemplaza la autenticacion en Server Components" | Middleware para verificacion rapida; Server Components para autorizacion detallada |
| Crear redirecciones infinitas | Siempre excluir rutas publicas del flujo de auth |

---

## Enlaces Oficiales

- [Middleware - Documentacion](https://nextjs.org/docs/app/building-your-application/routing/middleware)
- [NextResponse API](https://nextjs.org/docs/app/api-reference/functions/next-response)
- [NextRequest API](https://nextjs.org/docs/app/api-reference/functions/next-request)
- [Edge Runtime](https://nextjs.org/docs/app/api-reference/edge)
- [Middleware Examples](https://github.com/vercel/next.js/tree/canary/examples)

---

[← Anterior: Data Fetching](./05-data-fetching.md) | [Siguiente: Rendering →](./07-rendering.md)
