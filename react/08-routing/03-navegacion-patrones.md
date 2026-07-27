# 03 - Patrones de Navegacion

## Introduccion

Este documento cubre patrones avanzados de navegacion en React: guards de autenticacion y autorizacion, breadcrumbs dinamicos, scroll restoration, lazy loading de paginas, confirmacion de salida y transiciones entre rutas. Estos patrones son fundamentales en aplicaciones de produccion.

---

## 1. Auth Guards Avanzados

### Guard con Permisos Granulares

```tsx
type Permission = "read:users" | "write:users" | "read:reports" | "admin:all";

interface PermissionGuardProps {
  required: Permission[];
  mode?: "all" | "any";
  fallback?: React.ReactNode;
  children: React.ReactNode;
}

const PermissionGuard = ({
  required,
  mode = "all",
  fallback = <AccessDenied />,
  children,
}: PermissionGuardProps) => {
  const { user } = useAuth();
  const userPermissions = user?.permissions ?? [];

  const hasAccess =
    mode === "all"
      ? required.every((p) => userPermissions.includes(p))
      : required.some((p) => userPermissions.includes(p));

  if (!hasAccess) return <>{fallback}</>;
  return <>{children}</>;
};

// Uso
<PermissionGuard required={["read:reports", "admin:all"]} mode="any">
  <ReportsSection />
</PermissionGuard>
```

### Factory de Route Guards

```tsx
interface RouteGuardConfig {
  requireAuth?: boolean;
  requireRoles?: string[];
  requirePermissions?: Permission[];
  redirectTo?: string;
  loadingComponent?: React.ReactNode;
}

const createRouteGuard = (config: RouteGuardConfig) => {
  return function RouteGuard() {
    const { user, isAuthenticated, isLoading } = useAuth();
    const location = useLocation();

    if (isLoading) {
      return <>{config.loadingComponent ?? <FullPageSpinner />}</>;
    }

    if (config.requireAuth && !isAuthenticated) {
      return <Navigate to={config.redirectTo ?? "/login"} state={{ from: location }} replace />;
    }

    if (config.requireRoles && user) {
      if (!config.requireRoles.includes(user.role)) {
        return <Navigate to="/403" replace />;
      }
    }

    return <Outlet />;
  };
};

// Guards reutilizables
const AuthGuard = createRouteGuard({ requireAuth: true });
const AdminGuard = createRouteGuard({ requireAuth: true, requireRoles: ["admin"] });
const EditorGuard = createRouteGuard({ requireAuth: true, requireRoles: ["admin", "editor"] });
```

---

## 2. Navegacion Programatica Centralizada

```tsx
// src/hooks/useAppNavigation.ts
import { useNavigate, useLocation } from "react-router-dom";
import { useCallback } from "react";

export function useAppNavigation() {
  const navigate = useNavigate();
  const location = useLocation();

  const goToDashboard = useCallback(
    (opts?: { replace?: boolean }) => navigate("/dashboard", opts),
    [navigate]
  );

  const goToUser = useCallback(
    (userId: string) => navigate(`/users/${userId}`),
    [navigate]
  );

  const goToIntendedRoute = useCallback(() => {
    const from = (location.state as { from?: Location })?.from?.pathname;
    navigate(from ?? "/dashboard", { replace: true });
  }, [navigate, location.state]);

  const goBack = useCallback(
    (fallback = "/") => {
      if (window.history.length > 1) {
        navigate(-1);
      } else {
        navigate(fallback);
      }
    },
    [navigate]
  );

  return { goToDashboard, goToUser, goToIntendedRoute, goBack };
}
```

---

## 3. Confirmacion Antes de Salir

```tsx
// src/hooks/useUnsavedChanges.ts
import { useBlocker } from "react-router-dom";

export function useUnsavedChanges(hasChanges: boolean) {
  // Bloquear navegacion interna (React Router)
  const blocker = useBlocker(
    ({ currentLocation, nextLocation }) =>
      hasChanges && currentLocation.pathname !== nextLocation.pathname
  );

  useEffect(() => {
    if (blocker.state === "blocked") {
      const confirmed = window.confirm(
        "Tienes cambios sin guardar. Deseas salir?"
      );
      if (confirmed) {
        blocker.proceed();
      } else {
        blocker.reset();
      }
    }
  }, [blocker]);

  // Bloquear cierre de pestana/recarga (navegador)
  useEffect(() => {
    const handleBeforeUnload = (e: BeforeUnloadEvent) => {
      if (hasChanges) {
        e.preventDefault();
        e.returnValue = "";
      }
    };

    window.addEventListener("beforeunload", handleBeforeUnload);
    return () => window.removeEventListener("beforeunload", handleBeforeUnload);
  }, [hasChanges]);
}

// Uso
const EditForm = () => {
  const [isDirty, setIsDirty] = useState(false);
  useUnsavedChanges(isDirty);

  return (
    <form onChange={() => setIsDirty(true)}>
      <input name="title" />
      <button type="submit">Guardar</button>
    </form>
  );
};
```

---

## 4. Breadcrumbs Dinamicos

### Con React Router v6 useMatches

```tsx
interface RouteHandle {
  breadcrumb: string | ((params: Record<string, string>) => string);
}

// Definir breadcrumbs en las rutas
const router = createBrowserRouter([
  {
    path: "/",
    element: <RootLayout />,
    handle: { breadcrumb: "Inicio" } satisfies RouteHandle,
    children: [
      {
        path: "products",
        element: <ProductList />,
        handle: { breadcrumb: "Productos" },
        children: [
          {
            path: ":productId",
            element: <ProductDetail />,
            handle: {
              breadcrumb: (params) => `Producto ${params.productId}`,
            },
          },
        ],
      },
    ],
  },
]);
```

```tsx
// Componente Breadcrumbs usando useMatches
import { useMatches, Link } from "react-router-dom";

const Breadcrumbs = () => {
  const matches = useMatches();

  const breadcrumbs = matches
    .filter((match) => (match.handle as RouteHandle)?.breadcrumb)
    .map((match) => {
      const handle = match.handle as RouteHandle;
      const label =
        typeof handle.breadcrumb === "function"
          ? handle.breadcrumb(match.params as Record<string, string>)
          : handle.breadcrumb;
      return { path: match.pathname, label };
    });

  return (
    <nav aria-label="Breadcrumb">
      <ol className="flex items-center gap-2 text-sm">
        {breadcrumbs.map((crumb, index) => (
          <li key={crumb.path} className="flex items-center gap-2">
            {index > 0 && <span className="text-gray-400">/</span>}
            {index === breadcrumbs.length - 1 ? (
              <span className="text-gray-600 font-medium" aria-current="page">
                {crumb.label}
              </span>
            ) : (
              <Link to={crumb.path} className="text-blue-500 hover:underline">
                {crumb.label}
              </Link>
            )}
          </li>
        ))}
      </ol>
    </nav>
  );
};
```

### Breadcrumbs en Next.js

```tsx
"use client";
import { usePathname } from "next/navigation";
import Link from "next/link";

const routeLabels: Record<string, string> = {
  dashboard: "Dashboard",
  settings: "Configuracion",
  profile: "Perfil",
  users: "Usuarios",
};

const Breadcrumbs = () => {
  const pathname = usePathname();
  const segments = pathname.split("/").filter(Boolean);

  const breadcrumbs = segments.map((segment, index) => ({
    path: "/" + segments.slice(0, index + 1).join("/"),
    label: routeLabels[segment] ?? segment.charAt(0).toUpperCase() + segment.slice(1),
  }));

  return (
    <nav aria-label="Breadcrumb">
      <ol className="flex gap-2 text-sm">
        <li><Link href="/">Inicio</Link></li>
        {breadcrumbs.map((crumb, i) => (
          <li key={crumb.path} className="flex items-center gap-2">
            <span>/</span>
            {i === breadcrumbs.length - 1 ? (
              <span className="font-medium">{crumb.label}</span>
            ) : (
              <Link href={crumb.path}>{crumb.label}</Link>
            )}
          </li>
        ))}
      </ol>
    </nav>
  );
};
```

---

## 5. Scroll Restoration

### Scroll to Top Basico

```tsx
import { useLocation } from "react-router-dom";

const ScrollToTop = () => {
  const { pathname } = useLocation();

  useEffect(() => {
    window.scrollTo({ top: 0, behavior: "instant" });
  }, [pathname]);

  return null;
};

// Uso en App
<BrowserRouter>
  <ScrollToTop />
  <Routes>...</Routes>
</BrowserRouter>
```

### Scroll Restoration Avanzado (Back/Forward)

```tsx
const useScrollRestoration = () => {
  const { pathname, key } = useLocation();
  const scrollPositions = useRef<Map<string, number>>(new Map());
  const isPopState = useRef(false);

  // Detectar navegacion con boton "atras"
  useEffect(() => {
    const handlePopState = () => { isPopState.current = true; };
    window.addEventListener("popstate", handlePopState);
    return () => window.removeEventListener("popstate", handlePopState);
  }, []);

  // Guardar posicion al salir
  useEffect(() => {
    return () => {
      scrollPositions.current.set(key, window.scrollY);
    };
  }, [key]);

  // Restaurar o scrollear al tope
  useEffect(() => {
    if (isPopState.current) {
      const saved = scrollPositions.current.get(key);
      if (saved !== undefined) {
        requestAnimationFrame(() => window.scrollTo(0, saved));
      }
      isPopState.current = false;
    } else {
      window.scrollTo(0, 0);
    }
  }, [pathname, key]);
};
```

### Scroll a Hash (Anclas)

```tsx
const useHashScroll = () => {
  const { hash } = useLocation();

  useEffect(() => {
    if (hash) {
      requestAnimationFrame(() => {
        const element = document.querySelector(hash);
        element?.scrollIntoView({ behavior: "smooth", block: "start" });
      });
    }
  }, [hash]);
};
```

---

## 6. Lazy Loading de Paginas

### Loading por Ruta con Suspense

```tsx
import { lazy, Suspense } from "react";

const DashboardPage = lazy(() => import("./pages/Dashboard"));
const SettingsPage = lazy(() => import("./pages/Settings"));
const AnalyticsPage = lazy(() => import("./pages/Analytics"));

const DashboardSkeleton = () => (
  <div className="animate-pulse">
    <div className="h-8 bg-gray-200 rounded w-64 mb-4" />
    <div className="grid grid-cols-3 gap-4">
      {[1, 2, 3].map((i) => (
        <div key={i} className="h-32 bg-gray-200 rounded" />
      ))}
    </div>
  </div>
);

const routes = [
  {
    path: "/dashboard",
    element: (
      <Suspense fallback={<DashboardSkeleton />}>
        <DashboardPage />
      </Suspense>
    ),
  },
];
```

### Preloading en Hover

```tsx
const PreloadLink = ({
  to,
  preload,
  children,
  ...props
}: LinkProps & { preload: () => Promise<unknown> }) => {
  return (
    <Link to={to} onMouseEnter={() => preload()} {...props}>
      {children}
    </Link>
  );
};

// Uso
const preloadDashboard = () => import("./pages/Dashboard");
<PreloadLink to="/dashboard" preload={preloadDashboard}>
  Dashboard
</PreloadLink>
```

---

## 7. Transiciones de Ruta

### Con View Transitions API

```tsx
"use client";
import { useRouter } from "next/navigation";

const TransitionLink = ({ href, children }: { href: string; children: React.ReactNode }) => {
  const router = useRouter();

  const handleClick = (e: React.MouseEvent) => {
    e.preventDefault();
    if (document.startViewTransition) {
      document.startViewTransition(() => router.push(href));
    } else {
      router.push(href);
    }
  };

  return <a href={href} onClick={handleClick}>{children}</a>;
};
```

### Con Framer Motion

```tsx
import { AnimatePresence, motion } from "framer-motion";
import { useLocation, Outlet } from "react-router-dom";

const AnimatedRoutes = () => {
  const location = useLocation();

  return (
    <AnimatePresence mode="wait">
      <motion.div
        key={location.pathname}
        initial={{ opacity: 0, y: 20 }}
        animate={{ opacity: 1, y: 0 }}
        exit={{ opacity: 0, y: -20 }}
        transition={{ duration: 0.2 }}
      >
        <Outlet />
      </motion.div>
    </AnimatePresence>
  );
};
```

---

## 8. Paginas de Error

### Error Boundary para Rutas

```tsx
import { useRouteError, isRouteErrorResponse, Link } from "react-router-dom";

const RouteErrorPage = () => {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    const messages: Record<number, string> = {
      404: "La pagina que buscas no existe o fue movida.",
      403: "No tienes permisos para acceder a esta pagina.",
      500: "Error interno del servidor.",
    };

    return (
      <div className="min-h-screen flex items-center justify-center">
        <div className="text-center">
          <h1 className="text-9xl font-bold text-gray-200">{error.status}</h1>
          <h2 className="text-2xl font-semibold mt-4">{error.statusText}</h2>
          <p className="text-gray-500 mt-2">{messages[error.status]}</p>
          <Link to="/" className="mt-6 inline-block btn btn-primary">
            Volver al inicio
          </Link>
        </div>
      </div>
    );
  }

  return (
    <div className="text-center py-20">
      <h1 className="text-2xl font-bold">Error inesperado</h1>
      <p>{error instanceof Error ? error.message : "Error desconocido"}</p>
      <Link to="/">Volver al inicio</Link>
    </div>
  );
};
```

---

## Diagrama de Flujo de Navegacion

```mermaid
flowchart TD
    A[Usuario clickea link] --> B{Cambios sin guardar?}
    B -->|Si| C[Dialogo de confirmacion]
    C -->|Confirmar| D[Navegar]
    C -->|Cancelar| E[Permanecer]
    B -->|No| D
    D --> F{Auth Guard?}
    F -->|No autenticado| G[Redirect a /login]
    F -->|Sin permisos| H[Redirect a /403]
    F -->|OK| I[Cargar componente]
    I --> J{Lazy loaded?}
    J -->|Si| K[Mostrar Suspense fallback]
    K --> L[Cargar chunk]
    L --> M[Renderizar pagina]
    J -->|No| M
    M --> N[Scroll Restoration]
    N --> O{Navegacion back/forward?}
    O -->|Si| P[Restaurar posicion]
    O -->|No| Q[Scroll al tope]
    P --> R[Actualizar breadcrumbs]
    Q --> R
    R --> S[Pagina lista]
```

---

## Tabla Resumen

| Patron | Problema que Resuelve | Complejidad | Impacto |
|--------|----------------------|-------------|---------|
| Auth Guards | Acceso no autorizado | Baja-Media | Alto (seguridad) |
| Navegacion centralizada | Rutas hardcodeadas dispersas | Baja | Medio (mantenibilidad) |
| Confirmacion de salida | Perdida de datos no guardados | Media | Alto (UX) |
| Breadcrumbs | Desorientacion del usuario | Media | Medio (UX/SEO) |
| Scroll to top | Scroll incorrecto entre paginas | Baja | Alto (UX) |
| Scroll restoration | Perdida de posicion al volver | Media | Alto (UX) |
| Lazy loading | Bundle inicial grande | Baja | Alto (performance) |
| Route transitions | Transiciones abruptas | Media | Medio (UX) |
| Error pages | Errores sin contexto | Baja | Alto (UX) |

---

## Ejercicios Practicos

### Ejercicio 1: Sistema de Permisos
Crea guards con permisos granulares (RBAC). Incluye paginas 403 y 404 personalizadas y un componente `<Can>` para ocultar elementos en el UI.

### Ejercicio 2: Breadcrumbs con Datos Async
Implementa breadcrumbs que resuelvan nombres de recursos desde la API. Ejemplo: `/users/123` muestra "Juan Garcia" en vez de "123".

### Ejercicio 3: Scroll Restoration con sessionStorage
Implementa scroll restoration que persista las posiciones en `sessionStorage` para que sobrevivan a recargas de pagina.

### Ejercicio 4: Modal de Confirmacion Custom
Reemplaza `window.confirm` por un modal personalizado con `useBlocker`, animaciones y opciones de "Guardar y salir", "Descartar" y "Cancelar".

---

## FAQ

**useBlocker funciona con React Router v6?**
Si, desde v6.4 con el Data Router (createBrowserRouter). No funciona con BrowserRouter clasico.

**Las transiciones afectan el rendimiento?**
Minimamente con Framer Motion. La View Transitions API es nativa y muy eficiente. Evita transiciones en paginas con mucho contenido dinamico.

**Breadcrumbs afectan al SEO?**
Si. Usa `<script type="application/ld+json">` con BreadcrumbList schema para que Google los muestre en los resultados.

---

## Recursos

- [React Router - useBlocker](https://reactrouter.com/en/main/hooks/use-blocker)
- [React Router - useMatches](https://reactrouter.com/en/main/hooks/use-matches)
- [View Transitions API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API)
- [Framer Motion](https://www.framer.com/motion/)

---

> Volver al [README del modulo](./README.md)
