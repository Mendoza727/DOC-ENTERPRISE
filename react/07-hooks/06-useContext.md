# 06 - useContext

## Introducción

`useContext` es el hook para consumir valores de un Context de React. Context permite pasar datos a través del árbol de componentes sin necesidad de prop drilling (pasar props manualmente en cada nivel).

```tsx
const value = useContext(MyContext);
```

---

## El Problema: Prop Drilling

```mermaid
graph TD
    A["App (theme='dark')"] --> B["Layout (theme)"]
    B --> C["Header (theme)"]
    C --> D["NavBar (theme)"]
    D --> E["ThemeToggle (theme) - Aquí se usa"]

    style A fill:#ef4444,color:white
    style B fill:#f97316,color:white
    style C fill:#eab308,color:white
    style D fill:#84cc16,color:white
    style E fill:#22c55e,color:white
```

Con prop drilling, `theme` pasa por Layout, Header y NavBar aunque esos componentes no lo necesitan. Context resuelve esto.

---

## Crear y Usar Context

### Paso 1: Crear el Context

```tsx
// src/context/AuthContext.tsx
import { createContext, useContext, useState, useMemo } from "react";

// Tipos
interface User {
  id: string;
  nombre: string;
  email: string;
  rol: "admin" | "user" | "editor";
}

interface AuthContextType {
  user: User | null;
  isAuthenticated: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
  loading: boolean;
}

// Crear context con valor por defecto null
const AuthContext = createContext<AuthContextType | null>(null);
```

### Paso 2: Crear el Provider

```tsx
// Continuación de AuthContext.tsx
export const AuthProvider = ({ children }: { children: React.ReactNode }) => {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(false);

  const login = async (email: string, password: string) => {
    setLoading(true);
    try {
      const response = await fetch("/api/auth/login", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ email, password }),
      });

      if (!response.ok) throw new Error("Credenciales inválidas");

      const userData: User = await response.json();
      setUser(userData);
    } catch (error) {
      throw error;
    } finally {
      setLoading(false);
    }
  };

  const logout = () => {
    setUser(null);
    localStorage.removeItem("token");
  };

  // Memoizar el value para evitar re-renders innecesarios
  const value = useMemo<AuthContextType>(
    () => ({
      user,
      isAuthenticated: !!user,
      login,
      logout,
      loading,
    }),
    [user, loading]
  );

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
};
```

### Paso 3: Custom Hook para Consumir

```tsx
// Custom hook con validación
export const useAuth = (): AuthContextType => {
  const context = useContext(AuthContext);

  if (!context) {
    throw new Error(
      "useAuth debe usarse dentro de un <AuthProvider>. " +
      "Verifica que el componente esté envuelto en el provider."
    );
  }

  return context;
};

// Hooks derivados para casos específicos
export const useUser = () => {
  const { user } = useAuth();
  return user;
};

export const useIsAdmin = () => {
  const { user } = useAuth();
  return user?.rol === "admin";
};
```

### Paso 4: Montar el Provider

```tsx
// src/App.tsx
const App = () => {
  return (
    <AuthProvider>
      <ThemeProvider>
        <Router>
          <AppContent />
        </Router>
      </ThemeProvider>
    </AuthProvider>
  );
};
```

### Paso 5: Consumir en Componentes

```tsx
const NavBar = () => {
  const { user, isAuthenticated, logout } = useAuth();

  return (
    <nav>
      <h1>Mi App</h1>
      {isAuthenticated ? (
        <div>
          <span>Hola, {user?.nombre}</span>
          <button onClick={logout}>Cerrar Sesión</button>
        </div>
      ) : (
        <Link to="/login">Iniciar Sesión</Link>
      )}
    </nav>
  );
};

const AdminPanel = () => {
  const isAdmin = useIsAdmin();

  if (!isAdmin) {
    return <p>No tienes permisos para acceder a esta sección.</p>;
  }

  return <div>Panel de Administración</div>;
};
```

---

## Ejemplo Completo: Theme Context

```tsx
// src/context/ThemeContext.tsx
type Theme = "light" | "dark" | "system";
type ResolvedTheme = "light" | "dark";

interface ThemeContextType {
  theme: Theme;
  resolvedTheme: ResolvedTheme;
  setTheme: (theme: Theme) => void;
  toggleTheme: () => void;
  colors: ThemeColors;
}

interface ThemeColors {
  background: string;
  foreground: string;
  primary: string;
  secondary: string;
  border: string;
}

const lightColors: ThemeColors = {
  background: "#ffffff",
  foreground: "#1a1a1a",
  primary: "#3b82f6",
  secondary: "#6b7280",
  border: "#e5e7eb",
};

const darkColors: ThemeColors = {
  background: "#1a1a1a",
  foreground: "#f5f5f5",
  primary: "#60a5fa",
  secondary: "#9ca3af",
  border: "#374151",
};

const ThemeContext = createContext<ThemeContextType | null>(null);

export const useTheme = () => {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error("useTheme debe usarse dentro de <ThemeProvider>");
  return ctx;
};

export const ThemeProvider = ({ children }: { children: React.ReactNode }) => {
  const [theme, setTheme] = useState<Theme>(() => {
    return (localStorage.getItem("theme") as Theme) ?? "system";
  });

  const resolvedTheme: ResolvedTheme = useMemo(() => {
    if (theme !== "system") return theme;
    return window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light";
  }, [theme]);

  const colors = resolvedTheme === "dark" ? darkColors : lightColors;

  useEffect(() => {
    localStorage.setItem("theme", theme);
    document.documentElement.setAttribute("data-theme", resolvedTheme);
  }, [theme, resolvedTheme]);

  const toggleTheme = useCallback(() => {
    setTheme((prev) => (prev === "dark" || (prev === "system" && resolvedTheme === "dark") ? "light" : "dark"));
  }, [resolvedTheme]);

  const value = useMemo<ThemeContextType>(
    () => ({ theme, resolvedTheme, setTheme, toggleTheme, colors }),
    [theme, resolvedTheme, toggleTheme, colors]
  );

  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
};
```

---

## Múltiples Contexts: Composición

```tsx
// Componer múltiples providers
const AppProviders = ({ children }: { children: React.ReactNode }) => {
  return (
    <AuthProvider>
      <ThemeProvider>
        <ToastProvider>
          <CartProvider>
            {children}
          </CartProvider>
        </ToastProvider>
      </ThemeProvider>
    </AuthProvider>
  );
};

// Helper para evitar el "Provider Hell"
const composeProviders = (...providers: React.FC<{ children: React.ReactNode }>[]) => {
  return ({ children }: { children: React.ReactNode }) =>
    providers.reduceRight(
      (child, Provider) => <Provider>{child}</Provider>,
      children
    );
};

const AppProviders = composeProviders(
  AuthProvider,
  ThemeProvider,
  ToastProvider,
  CartProvider
);

// Uso
const App = () => (
  <AppProviders>
    <Router>
      <Routes />
    </Router>
  </AppProviders>
);
```

---

## Problema de Re-renders y Soluciones

### El Problema

Cuando el value del Provider cambia, **todos** los componentes que consumen ese context se re-renderizan, incluso si solo usan una parte del valor.

```tsx
// PROBLEMA: cambiar `theme` re-renderiza componentes que solo usan `user`
const AppContext = createContext({
  user: null,
  theme: "light",
  language: "es",
});
```

### Solución 1: Separar Contexts

```tsx
// Cada contexto tiene su propio ciclo de actualización
const AuthContext = createContext<AuthContextType | null>(null);
const ThemeContext = createContext<ThemeContextType | null>(null);
const LanguageContext = createContext<LanguageContextType | null>(null);

// Ahora cambiar theme NO re-renderiza componentes que solo usan auth
```

### Solución 2: Memoizar el Value

```tsx
const AuthProvider = ({ children }: { children: React.ReactNode }) => {
  const [user, setUser] = useState<User | null>(null);

  // Sin useMemo: nuevo objeto en cada render = todos los consumidores re-renderizan
  // Con useMemo: mismo objeto si user no cambió = no re-renderizan
  const value = useMemo(
    () => ({ user, isAuthenticated: !!user }),
    [user]
  );

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
};
```

### Solución 3: Selectores con useSyncExternalStore

```tsx
// Para seleccionar partes específicas del context sin re-renders
// Ver Zustand o Jotai como alternativas que resuelven esto nativamente
```

---

## Context vs Estado Global

| Aspecto | Context API | Zustand | Redux Toolkit |
|---------|------------|---------|---------------|
| Complejidad | Baja | Baja | Media-Alta |
| Re-renders | Todos los consumidores | Solo los afectados | Solo los afectados |
| DevTools | No nativo | Sí | Sí |
| Middleware | No | Sí | Sí |
| Ideal para | Tema, auth, i18n | Estado de app | Apps enterprise |
| Bundle size | 0 KB | ~1 KB | ~11 KB |

---

## Cuándo Usar Context

| Usar Context | No Usar Context |
|-------------|-----------------|
| Theme/Dark mode | Estado que cambia frecuentemente |
| Datos de autenticación | Listas grandes que se filtran/ordenan |
| Configuración de idioma | Estado de formularios |
| Feature flags | Cache de datos del servidor |
| Toast/Notification system | Estado de UI altamente dinámico |

---

## Errores Comunes

### 1. No memoizar el value del Provider

```tsx
// MAL - nuevo objeto en cada render
<MyContext.Provider value={{ user, login, logout }}>

// BIEN
const value = useMemo(() => ({ user, login, logout }), [user]);
<MyContext.Provider value={value}>
```

### 2. Context gigante con todo

```tsx
// MAL - un solo context para todo
const AppContext = createContext({ user, theme, cart, notifications, settings });

// BIEN - contexts separados por dominio
const AuthContext = createContext(/* auth */);
const ThemeContext = createContext(/* theme */);
const CartContext = createContext(/* cart */);
```

### 3. No validar que el provider existe

```tsx
// MAL - undefined si no hay provider
const value = useContext(MyContext); // Puede ser null/undefined

// BIEN - custom hook con validación
const useMyContext = () => {
  const ctx = useContext(MyContext);
  if (!ctx) throw new Error("Falta el Provider");
  return ctx;
};
```

---

## Ejercicios Prácticos

### Ejercicio 1: Toast System
Crea un `ToastProvider` con `useToast()` que permita mostrar notificaciones con `toast.success("Guardado")`, `toast.error("Error")`, auto-dismiss y posición configurable.

### Ejercicio 2: I18n Context
Crea un context de internacionalización con: idioma actual, función `t(key)` para traducciones, y cambio de idioma dinámico.

### Ejercicio 3: Feature Flags
Crea un `FeatureFlagProvider` que cargue flags desde una API y exponga `useFeature("feature_name")` que retorne `boolean`.

### Ejercicio 4: Context + useReducer
Combina `useContext` con `useReducer` para crear un sistema de carrito de compras con Provider, hook personalizado y tipos completos.

---

## FAQ

**¿Context reemplaza a Redux?**
Para estado simple y poco frecuente (theme, auth), sí. Para estado complejo con actualizaciones frecuentes, no. Context no tiene selectores ni previene re-renders granulares.

**¿Puedo anidar el mismo Provider?**
Sí. El Provider más cercano al componente gana. Es útil para sobrescribir valores en sub-árboles.

**¿Context funciona con Server Components (Next.js)?**
No directamente. Context es client-side. Los providers deben marcarse como `"use client"` en Next.js App Router.

---

## Recursos

- [React Docs - useContext](https://react.dev/reference/react/useContext)
- [React Docs - Passing Data with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [Kent C. Dodds - How to use React Context](https://kentcdodds.com/blog/how-to-use-react-context-effectively)
