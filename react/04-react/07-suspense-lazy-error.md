# 07 - Suspense, React.lazy y Error Boundaries

## Tabla de contenidos

1. [Introducción](#introducción)
2. [React.lazy y code splitting](#reactlazy-y-code-splitting)
3. [Suspense](#suspense)
4. [Error Boundaries](#error-boundaries)
5. [useTransition](#usetransition)
6. [useDeferredValue](#usedeferredvalue)
7. [Patrones combinados](#patrones-combinados)
8. [Ejercicios](#ejercicios)
9. [FAQ](#faq)
10. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

Este documento cubre las herramientas de React para mejorar la **experiencia del usuario** durante cargas y errores: **code splitting** (dividir el código en chunks), **Suspense** (mostrar fallbacks durante cargas), **Error Boundaries** (capturar errores de render) y **Concurrent Features** (useTransition, useDeferredValue).

---

## React.lazy y code splitting

`React.lazy` permite cargar componentes **bajo demanda** (lazy loading), reduciendo el tamaño del bundle inicial.

```typescript
import { lazy, Suspense } from "react";

// En lugar de importar estáticamente:
// import Dashboard from "./pages/Dashboard";

// Se importa dinámicamente (se carga solo cuando se necesita):
const Dashboard = lazy(() => import("./pages/Dashboard"));
const Perfil = lazy(() => import("./pages/Perfil"));
const Ajustes = lazy(() => import("./pages/Ajustes"));

const App = (): JSX.Element => {
  const [pagina, setPagina] = useState<"dashboard" | "perfil" | "ajustes">("dashboard");

  return (
    <div>
      <nav>
        <button onClick={() => setPagina("dashboard")}>Dashboard</button>
        <button onClick={() => setPagina("perfil")}>Perfil</button>
        <button onClick={() => setPagina("ajustes")}>Ajustes</button>
      </nav>

      {/* Suspense muestra el fallback mientras el componente se carga */}
      <Suspense fallback={<div className="spinner">Cargando...</div>}>
        {pagina === "dashboard" && <Dashboard />}
        {pagina === "perfil" && <Perfil />}
        {pagina === "ajustes" && <Ajustes />}
      </Suspense>
    </div>
  );
};
```

### Cómo funciona el code splitting

```mermaid
flowchart TD
    A["Bundle SIN code splitting<br/>main.js: 500KB"] --> B["El usuario descarga TODO<br/>aunque solo vea la home"]

    C["Bundle CON code splitting"] --> D["main.js: 100KB (código base)"]
    C --> E["dashboard.js: 150KB (bajo demanda)"]
    C --> F["perfil.js: 100KB (bajo demanda)"]
    C --> G["ajustes.js: 150KB (bajo demanda)"]
    D --> H["El usuario descarga<br/>solo lo que necesita"]

    style A fill:#e74c3c,color:#fff
    style H fill:#2ecc71,color:#fff
```

### Reglas de React.lazy

| Regla | Detalle |
|---|---|
| Solo funciona con **default exports** | El componente lazy debe ser el default export del módulo |
| Requiere **Suspense** como padre | Sin Suspense, React lanza error |
| **No funciona** en Server Components | Solo para Client Components |
| Se ejecuta en el **primer render** | El chunk se descarga la primera vez que el componente se renderiza |

---

## Suspense

`Suspense` permite mostrar un **fallback** (indicador de carga) mientras un componente hijo está "suspendido" (cargando código o datos).

```typescript
// Suspense básico con fallback
<Suspense fallback={<Skeleton />}>
  <ComponenteCargandose />
</Suspense>

// Suspense anidado: diferentes fallbacks para diferentes secciones
<Suspense fallback={<SkeletonPagina />}>
  <Layout>
    <Suspense fallback={<SkeletonSidebar />}>
      <Sidebar />
    </Suspense>
    <Suspense fallback={<SkeletonContenido />}>
      <Contenido />
    </Suspense>
  </Layout>
</Suspense>
```

### Suspense con data fetching (React 19 + use())

```typescript
// React 19: hook use() para consumir Promises dentro de componentes
import { use, Suspense } from "react";

// Función que retorna una Promise (NO un hook)
const fetchUsuarios = async (): Promise<Usuario[]> => {
  const res = await fetch("/api/usuarios");
  return res.json();
};

// Componente que consume la Promise con use()
const ListaUsuarios = ({ promesa }: { promesa: Promise<Usuario[]> }): JSX.Element => {
  const usuarios = use(promesa); // Suspende hasta que la Promise se resuelve

  return (
    <ul>
      {usuarios.map((u) => (
        <li key={u.id}>{u.nombre}</li>
      ))}
    </ul>
  );
};

// Padre: crea la Promise y la pasa al hijo
const App = (): JSX.Element => {
  const [promesa] = useState(() => fetchUsuarios());

  return (
    <Suspense fallback={<p>Cargando usuarios...</p>}>
      <ListaUsuarios promesa={promesa} />
    </Suspense>
  );
};
```

---

## Error Boundaries

Los **Error Boundaries** capturan errores de JavaScript durante el render de componentes hijos, evitando que toda la aplicación se rompa.

```typescript
import { Component, type ErrorInfo, type ReactNode } from "react";

interface ErrorBoundaryProps {
  children: ReactNode;
  fallback?: ReactNode;
  onError?: (error: Error, info: ErrorInfo) => void;
}

interface ErrorBoundaryState {
  hasError: boolean;
  error: Error | null;
}

// Error Boundaries DEBEN ser class components (no hay hook equivalente)
class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  constructor(props: ErrorBoundaryProps) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: ErrorInfo): void {
    // Reportar a servicio de monitoreo (Sentry, etc.)
    console.error("Error capturado:", error, info);
    this.props.onError?.(error, info);
  }

  render(): ReactNode {
    if (this.state.hasError) {
      return this.props.fallback ?? (
        <div className="error-boundary">
          <h2>Algo salió mal</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={() => this.setState({ hasError: false, error: null })}>
            Reintentar
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}

// Uso
const App = (): JSX.Element => {
  return (
    <ErrorBoundary fallback={<p>Error en la aplicación</p>}>
      <Suspense fallback={<p>Cargando...</p>}>
        <MiComponente />
      </Suspense>
    </ErrorBoundary>
  );
};
```

### ¿Qué capturan y qué NO capturan los Error Boundaries?

| Captura | No captura |
|---|---|
| Errores en render | Event handlers (usar try/catch) |
| Errores en lifecycle methods | Código asíncrono (promises) |
| Errores en constructores de hijos | Errores del propio Error Boundary |
| Errores en Server Components (Next.js) | Errores fuera del árbol de React |

### Librería recomendada: react-error-boundary

```typescript
import { ErrorBoundary } from "react-error-boundary";

const App = (): JSX.Element => {
  return (
    <ErrorBoundary
      fallbackRender={({ error, resetErrorBoundary }) => (
        <div>
          <p>Error: {error.message}</p>
          <button onClick={resetErrorBoundary}>Reintentar</button>
        </div>
      )}
      onError={(error) => console.error("Error:", error)}
      onReset={() => console.log("Reseteado")}
    >
      <MiApp />
    </ErrorBoundary>
  );
};
```

---

## useTransition

`useTransition` permite marcar actualizaciones de estado como **no urgentes**, evitando que bloqueen la UI.

```typescript
import { useState, useTransition } from "react";

const BuscadorPesado = (): JSX.Element => {
  const [query, setQuery] = useState("");
  const [resultados, setResultados] = useState<string[]>([]);
  const [isPending, startTransition] = useTransition();

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>): void => {
    // Actualización URGENTE: el input responde inmediatamente
    setQuery(e.target.value);

    // Actualización NO URGENTE: puede interrumpirse
    startTransition(() => {
      // Simular un cálculo pesado (filtrar 10,000 items)
      const filtrados = generarResultados(e.target.value);
      setResultados(filtrados);
    });
  };

  return (
    <div>
      <input value={query} onChange={handleChange} placeholder="Buscar..." />
      {isPending && <p>Buscando...</p>}
      <ul>
        {resultados.map((r, i) => (
          <li key={i}>{r}</li>
        ))}
      </ul>
    </div>
  );
};

function generarResultados(query: string): string[] {
  // Simular cálculo costoso
  return Array.from({ length: 10000 }, (_, i) => `Item ${i}`)
    .filter((item) => item.includes(query));
}
```

---

## useDeferredValue

`useDeferredValue` es similar a useTransition pero para **valores** en lugar de actualizaciones de estado.

```typescript
import { useDeferredValue, useMemo, useState } from "react";

const ListaGrande = ({ query }: { query: string }): JSX.Element => {
  // Diferir el valor: React puede usar el valor anterior mientras calcula
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery; // Datos desactualizados

  const items = useMemo(() => {
    return Array.from({ length: 5000 }, (_, i) => `Item ${i}`)
      .filter((item) => item.includes(deferredQuery));
  }, [deferredQuery]);

  return (
    <div style={{ opacity: isStale ? 0.5 : 1 }}>
      {items.map((item, i) => (
        <p key={i}>{item}</p>
      ))}
    </div>
  );
};
```

### useTransition vs useDeferredValue

| Aspecto | useTransition | useDeferredValue |
|---|---|---|
| Controla | **Actualizaciones de estado** | **Valores derivados** |
| Dónde se usa | En el componente que actualiza | En el componente que consume |
| API | `startTransition(() => setState(...))` | `useDeferredValue(value)` |
| isPending | Sí | No (comparar old vs new) |

---

## Patrones combinados

### ErrorBoundary + Suspense + Lazy

```typescript
const Dashboard = lazy(() => import("./pages/Dashboard"));

const App = (): JSX.Element => {
  return (
    <ErrorBoundary fallback={<p>Error al cargar la aplicación</p>}>
      <Suspense fallback={<SkeletonDashboard />}>
        <Dashboard />
      </Suspense>
    </ErrorBoundary>
  );
};
```

---

## Ejercicios

### Ejercicio 1: Code splitting

Divide una aplicación con 3 páginas (Home, About, Contact) usando React.lazy y Suspense con un loading skeleton personalizado.

### Ejercicio 2: Error Boundary

Crea un ErrorBoundary reutilizable con: mensaje de error, botón de reintentar, y logging automático.

### Ejercicio 3: useTransition

Crea un buscador que filtre una lista de 10,000 elementos. Usa useTransition para que el input responda inmediatamente mientras la lista se filtra.

### Ejercicio 4: Combinar todo

Crea una app con tabs (lazy loaded), Error Boundary por tab, y Suspense con skeletons.

---

## FAQ

**¿Suspense funciona con cualquier fetching?**
Solo con librerías que "suspendan" (TanStack Query, Next.js, Relay). Un fetch manual con useEffect no suspende.

**¿Error Boundaries pueden ser componentes funcionales?**
No nativamente. `getDerivedStateFromError` y `componentDidCatch` solo existen en class components. Usa la librería `react-error-boundary`.

**¿useTransition hace el código más rápido?**
No. Permite que React **priorice** actualizaciones. Las urgentes se aplican primero; las no urgentes pueden interrumpirse.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "Suspense solo funciona con React.lazy" | Suspense funciona con cualquier fuente de datos que "suspenda" (lazy, use(), data fetching compatible) |
| "Error Boundaries capturan errores en event handlers" | **No**. Solo capturan errores de **render**. Usa try/catch para event handlers |
| "useTransition hace las cosas más rápidas" | useTransition **prioriza** actualizaciones, no las acelera |
| "React.lazy funciona con named exports" | React.lazy solo funciona con **default exports** |

---

## Checklist de comprensión

- [ ] Puedo usar React.lazy para code splitting
- [ ] Sé envolver componentes lazy con Suspense y fallbacks
- [ ] Puedo crear un Error Boundary (class component) o usar react-error-boundary
- [ ] Entiendo qué errores captura un Error Boundary y cuáles no
- [ ] Puedo usar useTransition para priorizar actualizaciones de UI
- [ ] Sé la diferencia entre useTransition y useDeferredValue

---

> **Anterior:** [06 - Memo, Callback y Reducer](./06-memo-callback-reducer.md) | **Siguiente:** [08 - Custom Hooks](./08-custom-hooks.md)
