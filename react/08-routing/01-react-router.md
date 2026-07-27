# 01 - React Router v6

## Introduccion

React Router es la libreria estandar de routing para aplicaciones React SPA. La version 6 introduce una API simplificada con soporte nativo para rutas anidadas, layouts compartidos, data loading (loaders) y acciones de formulario (actions), inspirados en Remix.

---

## Instalacion

```bash
pnpm add react-router-dom
# Los tipos estan incluidos desde v6, no se necesita @types
```

---

## Configuracion con createBrowserRouter (Recomendada)

```tsx
// src/router.tsx
import { createBrowserRouter, RouterProvider } from "react-router-dom";
import { RootLayout } from "./layouts/RootLayout";
import { Home } from "./pages/Home";
import { About } from "./pages/About";
import { NotFound } from "./pages/NotFound";

const router = createBrowserRouter([
  {
    path: "/",
    element: <RootLayout />,
    errorElement: <NotFound />,
    children: [
      { index: true, element: <Home /> },
      { path: "about", element: <About /> },
      { path: "users/:userId", element: <UserDetail /> },
    ],
  },
]);

// src/main.tsx
export function App() {
  return <RouterProvider router={router} />;
}
```

### Configuracion con BrowserRouter (Clasica)

```tsx
// src/App.tsx
import { BrowserRouter, Routes, Route } from "react-router-dom";

export function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/users/:userId" element={<UserDetail />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

---

## Hooks Principales

### useParams - Parametros de Ruta

```tsx
import { useParams } from "react-router-dom";

interface UserParams {
  userId: string;
}

const UserDetail = () => {
  const { userId } = useParams<keyof UserParams>() as UserParams;

  return <h1>Usuario: {userId}</h1>;
};
```

### useNavigate - Navegacion Programatica

```tsx
import { useNavigate } from "react-router-dom";

const LoginForm = () => {
  const navigate = useNavigate();

  const handleLogin = async (data: LoginData) => {
    await authService.login(data);
    navigate("/dashboard", { replace: true }); // replace: no permite volver al login
  };

  const handleGoBack = () => {
    navigate(-1); // Equivalente al boton "atras"
  };

  return (
    <form onSubmit={handleSubmit(handleLogin)}>
      <button type="button" onClick={handleGoBack}>Volver</button>
      <button type="submit">Iniciar Sesion</button>
    </form>
  );
};
```

### useLocation y useSearchParams

```tsx
import { useLocation, useSearchParams } from "react-router-dom";

const ProductList = () => {
  const location = useLocation();
  const [searchParams, setSearchParams] = useSearchParams();

  const category = searchParams.get("category") ?? "all";
  const page = Number(searchParams.get("page") ?? "1");

  const handleFilterChange = (newCategory: string) => {
    setSearchParams({ category: newCategory, page: "1" });
  };

  return (
    <div>
      <p>Ruta actual: {location.pathname}</p>
      <p>Categoria: {category} | Pagina: {page}</p>
    </div>
  );
};
```

### Tabla Resumen de Hooks

| Hook | Proposito | Retorna |
|------|-----------|---------|
| `useParams` | Acceder a parametros de ruta | `Record<string, string>` |
| `useNavigate` | Navegacion programatica | `NavigateFunction` |
| `useLocation` | Informacion de la URL actual | `Location` |
| `useSearchParams` | Gestionar query params | `[URLSearchParams, SetFn]` |
| `useMatch` | Verificar si la ruta coincide | `PathMatch | null` |
| `useOutletContext` | Compartir datos padre-hijo via Outlet | `T` (generico) |
| `useLoaderData` | Acceder a datos del loader | `T` |
| `useActionData` | Acceder al resultado de un action | `T` |

---

## Navegacion con Link y NavLink

```tsx
import { Link, NavLink } from "react-router-dom";

const Navigation = () => {
  return (
    <nav>
      {/* Link basico */}
      <Link to="/">Inicio</Link>

      {/* NavLink aplica clases segun la ruta activa */}
      <NavLink
        to="/dashboard"
        className={({ isActive, isPending }) =>
          isActive ? "nav-link active" : isPending ? "nav-link pending" : "nav-link"
        }
      >
        Dashboard
      </NavLink>

      {/* Link con state (datos ocultos) */}
      <Link to="/checkout" state={{ fromCart: true }}>
        Pagar
      </Link>
    </nav>
  );
};
```

---

## Rutas Anidadas (Nested Routes)

```mermaid
graph TD
    A["/dashboard"] --> B["DashboardLayout"]
    B --> C["Outlet"]
    C --> D["/dashboard - DashboardHome"]
    C --> E["/dashboard/profile - Profile"]
    C --> F["/dashboard/settings - Settings"]
    F --> G["Outlet anidado"]
    G --> H["/dashboard/settings - General"]
    G --> I["/dashboard/settings/notifications"]
    G --> J["/dashboard/settings/security"]
```

```tsx
// Definicion de rutas anidadas
export function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />

      {/* Ruta padre con layout compartido */}
      <Route path="/dashboard" element={<DashboardLayout />}>
        <Route index element={<DashboardHome />} />
        <Route path="profile" element={<Profile />} />

        {/* Anidamiento multiple */}
        <Route path="settings" element={<SettingsLayout />}>
          <Route index element={<SettingsGeneral />} />
          <Route path="notifications" element={<Notifications />} />
          <Route path="security" element={<Security />} />
        </Route>
      </Route>
    </Routes>
  );
}
```

```tsx
// DashboardLayout.tsx - usa Outlet para renderizar hijos
import { Outlet, NavLink } from "react-router-dom";

const DashboardLayout = () => {
  return (
    <div className="dashboard">
      <aside className="sidebar">
        <NavLink to="/dashboard" end>Inicio</NavLink>
        <NavLink to="/dashboard/profile">Perfil</NavLink>
        <NavLink to="/dashboard/settings">Configuracion</NavLink>
      </aside>
      <main className="content">
        <Outlet />
      </main>
    </div>
  );
};
```

### Compartir Datos entre Layout e Hijos

```tsx
// Layout pasa datos via Outlet context
const DashboardLayout = () => {
  const [user, setUser] = useState<User | null>(null);

  return (
    <div>
      <Outlet context={{ user, setUser }} />
    </div>
  );
};

// Hijo accede a los datos
const Profile = () => {
  const { user } = useOutletContext<{ user: User | null }>();
  return <p>{user?.nombre}</p>;
};
```

---

## Rutas Protegidas (Protected Routes)

```tsx
import { Navigate, Outlet, useLocation } from "react-router-dom";
import { useAuth } from "../hooks/useAuth";

interface ProtectedRouteProps {
  allowedRoles?: string[];
  redirectTo?: string;
}

const ProtectedRoute = ({
  allowedRoles,
  redirectTo = "/login",
}: ProtectedRouteProps) => {
  const { user, isAuthenticated, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) {
    return <LoadingSpinner />;
  }

  if (!isAuthenticated) {
    return <Navigate to={redirectTo} state={{ from: location }} replace />;
  }

  if (allowedRoles && !allowedRoles.includes(user!.role)) {
    return <Navigate to="/unauthorized" replace />;
  }

  return <Outlet />;
};

// Uso en el router
<Routes>
  {/* Rutas publicas */}
  <Route path="/" element={<Home />} />
  <Route path="/login" element={<Login />} />

  {/* Rutas autenticadas */}
  <Route element={<ProtectedRoute />}>
    <Route path="/dashboard" element={<Dashboard />} />
    <Route path="/profile" element={<Profile />} />
  </Route>

  {/* Rutas solo admin */}
  <Route element={<ProtectedRoute allowedRoles={["admin"]} />}>
    <Route path="/admin" element={<AdminPanel />} />
    <Route path="/admin/users" element={<UserManagement />} />
  </Route>

  <Route path="/unauthorized" element={<Unauthorized />} />
  <Route path="*" element={<NotFound />} />
</Routes>
```

### Redirigir despues del Login

```tsx
const Login = () => {
  const navigate = useNavigate();
  const location = useLocation();

  const from = (location.state as { from?: Location })?.from?.pathname || "/dashboard";

  const handleLogin = async (credentials: Credentials) => {
    await authService.login(credentials);
    navigate(from, { replace: true }); // Volver a donde queria ir
  };

  return <LoginForm onSubmit={handleLogin} />;
};
```

---

## Loaders y Actions (Data API)

React Router v6.4+ introdujo loaders y actions inspirados en Remix.

```tsx
// Loader: cargar datos ANTES de renderizar la ruta
const userLoader = async ({ params }: LoaderFunctionArgs) => {
  const response = await fetch(`/api/users/${params.userId}`);
  if (!response.ok) throw new Response("Not Found", { status: 404 });
  return response.json();
};

// Action: manejar mutaciones (POST, PUT, DELETE)
const userAction = async ({ request, params }: ActionFunctionArgs) => {
  const formData = await request.formData();
  const intent = formData.get("intent");

  if (intent === "delete") {
    await fetch(`/api/users/${params.userId}`, { method: "DELETE" });
    return redirect("/users");
  }

  return null;
};

// Configuracion en el router
const router = createBrowserRouter([
  {
    path: "/users/:userId",
    element: <UserDetail />,
    loader: userLoader,
    action: userAction,
    errorElement: <ErrorPage />,
  },
]);

// Componente que consume el loader
const UserDetail = () => {
  const user = useLoaderData() as User;

  return (
    <div>
      <h1>{user.nombre}</h1>
      <Form method="post">
        <input type="hidden" name="intent" value="delete" />
        <button type="submit">Eliminar</button>
      </Form>
    </div>
  );
};
```

---

## Lazy Loading de Rutas

```tsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./pages/Dashboard"));
const Settings = lazy(() => import("./pages/Settings"));
const AdminPanel = lazy(() => import("./pages/AdminPanel"));

export function App() {
  return (
    <Suspense fallback={<LoadingPage />}>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings" element={<Settings />} />
        <Route path="/admin" element={<AdminPanel />} />
      </Routes>
    </Suspense>
  );
}
```

### Lazy con createBrowserRouter

```tsx
const router = createBrowserRouter([
  {
    path: "/dashboard",
    lazy: async () => {
      const { Dashboard } = await import("./pages/Dashboard");
      return { Component: Dashboard };
    },
  },
]);
```

---

## Ejercicios Propuestos

### Ejercicio 1: SPA Multi-Pagina
Crea una SPA con 5 paginas, navegacion con NavLink activo, y una pagina 404 personalizada.

### Ejercicio 2: Dashboard con Rutas Anidadas
Implementa un dashboard con sidebar, 3 secciones anidadas, y breadcrumbs automaticos usando `useMatches()`.

### Ejercicio 3: Sistema de Autenticacion
Crea rutas protegidas por roles (admin, editor, viewer) con redirect al login y restauracion de la ruta original.

### Ejercicio 4: Loaders y Actions
Implementa un CRUD completo usando loaders para cargar datos y actions para crear/editar/eliminar, con `Form` de React Router.

---

## Errores Comunes

1. **Olvidar `end` en NavLink del index** - Sin `end`, el link del index siempre esta activo.
2. **No usar `replace` en redirect post-login** - El usuario puede volver al login con "atras".
3. **Rutas catch-all antes de rutas especificas** - `*` debe ser la ultima ruta.
4. **No manejar loading en rutas protegidas** - Mientras se verifica auth, mostrar spinner.

---

## FAQ

**createBrowserRouter o BrowserRouter?**
`createBrowserRouter` es la API recomendada. Soporta loaders, actions y manejo de errores a nivel de ruta. `BrowserRouter` sigue siendo valido para apps simples.

**Puedo usar loaders con TanStack Query?**
Si. Puedes combinar loaders de React Router con `queryClient.ensureQueryData()` para pre-cargar datos con cache.

---

## Recursos

- [React Router v6 Docs](https://reactrouter.com/en/main)
- [React Router Tutorial](https://reactrouter.com/en/main/start/tutorial)
- [Remix Data Loading](https://remix.run/docs/en/main/guides/data-loading)

---

> **Siguiente:** [02 - Next.js Routing](./02-nextjs-routing.md)
