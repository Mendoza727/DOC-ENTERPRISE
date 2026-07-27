# 04 - Context API

## Tabla de contenidos

1. [Introducción](#introducción)
2. [El problema del prop drilling](#el-problema-del-prop-drilling)
3. [createContext](#createcontext)
4. [Provider](#provider)
5. [useContext](#usecontext)
6. [Context tipado con hook personalizado](#context-tipado-con-hook-personalizado)
7. [Patrones de Context](#patrones-de-context)
8. [Rendimiento y Context](#rendimiento-y-context)
9. [Context vs estado global (Zustand, Redux)](#context-vs-estado-global)
10. [Ejercicios](#ejercicios)
11. [FAQ](#faq)
12. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

La **Context API** permite compartir datos entre componentes sin necesidad de pasar props manualmente a través de cada nivel del árbol. Es la solución nativa de React para el problema del **prop drilling**.

---

## El problema del prop drilling

```mermaid
flowchart TD
    A["App (tiene el tema)"] -->|"tema='oscuro'"| B["Layout"]
    B -->|"tema='oscuro'"| C["Sidebar"]
    C -->|"tema='oscuro'"| D["MenuItem"]
    D -->|"tema='oscuro'"| E["IconoMenu (necesita el tema)"]

    style A fill:#e74c3c,color:#fff
    style B fill:#95a5a6,color:#fff
    style C fill:#95a5a6,color:#fff
    style D fill:#95a5a6,color:#fff
    style E fill:#2ecc71,color:#fff
```

En este ejemplo, Layout, Sidebar y MenuItem no usan `tema`, solo lo pasan hacia abajo. Esto es **prop drilling** y Context lo resuelve:

```mermaid
flowchart TD
    A["App"] -->|"Provider"| B["ThemeContext"]
    B --> C["Layout"]
    C --> D["Sidebar"]
    D --> E["MenuItem"]
    E --> F["IconoMenu"]
    F -.->|"useContext"| B

    style A fill:#e74c3c,color:#fff
    style B fill:#3498db,color:#fff
    style F fill:#2ecc71,color:#fff
```

---

## createContext

```typescript
import { createContext, useContext, useState } from "react";

// 1. Definir el tipo del contexto
interface ThemeContextType {
  theme: "light" | "dark";
  toggleTheme: () => void;
}

// 2. Crear el contexto con un valor inicial (o null)
const ThemeContext = createContext<ThemeContextType | null>(null);
```

---

## Provider

```typescript
// 3. Crear el componente Provider
const ThemeProvider = ({ children }: { children: React.ReactNode }): JSX.Element => {
  const [theme, setTheme] = useState<"light" | "dark">("light");

  const toggleTheme = (): void => {
    setTheme((prev) => (prev === "light" ? "dark" : "light"));
  };

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};

// 4. Envolver la app con el Provider
const App = (): JSX.Element => {
  return (
    <ThemeProvider>
      <Layout />
    </ThemeProvider>
  );
};
```

---

## useContext

```typescript
// 5. Consumir el contexto en cualquier componente hijo
const BotonTema = (): JSX.Element => {
  const context = useContext(ThemeContext);

  if (!context) {
    throw new Error("BotonTema debe usarse dentro de ThemeProvider");
  }

  return (
    <button onClick={context.toggleTheme}>
      Tema actual: {context.theme}
    </button>
  );
};
```

---

## Context tipado con hook personalizado

El patrón más robusto y recomendado: encapsular la verificación de null en un hook.

```typescript
// Hook personalizado: encapsula useContext + verificación
const useTheme = (): ThemeContextType => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error("useTheme debe usarse dentro de un ThemeProvider");
  }
  return context;
};

// Uso limpio en cualquier componente
const Navbar = (): JSX.Element => {
  const { theme, toggleTheme } = useTheme();

  return (
    <nav className={`navbar navbar-${theme}`}>
      <h1>Mi App</h1>
      <button onClick={toggleTheme}>
        {theme === "light" ? "Modo oscuro" : "Modo claro"}
      </button>
    </nav>
  );
};
```

### Ejemplo completo: AuthContext

```typescript
// types
interface Usuario {
  id: number;
  nombre: string;
  email: string;
  rol: "admin" | "user";
}

interface AuthContextType {
  usuario: Usuario | null;
  cargando: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
  esAdmin: boolean;
}

// Context
const AuthContext = createContext<AuthContextType | null>(null);

// Hook personalizado
const useAuth = (): AuthContextType => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error("useAuth debe usarse dentro de un AuthProvider");
  }
  return context;
};

// Provider
const AuthProvider = ({ children }: { children: React.ReactNode }): JSX.Element => {
  const [usuario, setUsuario] = useState<Usuario | null>(null);
  const [cargando, setCargando] = useState(true);

  useEffect(() => {
    // Verificar sesión al montar
    const verificarSesion = async (): Promise<void> => {
      try {
        const res = await fetch("/api/auth/me");
        if (res.ok) {
          const data: Usuario = await res.json();
          setUsuario(data);
        }
      } finally {
        setCargando(false);
      }
    };
    verificarSesion();
  }, []);

  const login = async (email: string, password: string): Promise<void> => {
    const res = await fetch("/api/auth/login", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ email, password }),
    });
    if (!res.ok) throw new Error("Credenciales inválidas");
    const data: Usuario = await res.json();
    setUsuario(data);
  };

  const logout = (): void => {
    setUsuario(null);
    fetch("/api/auth/logout", { method: "POST" });
  };

  const esAdmin = usuario?.rol === "admin";

  return (
    <AuthContext.Provider value={{ usuario, cargando, login, logout, esAdmin }}>
      {children}
    </AuthContext.Provider>
  );
};

// Uso
const PanelAdmin = (): JSX.Element => {
  const { usuario, esAdmin, logout } = useAuth();

  if (!esAdmin) return <p>Acceso denegado</p>;

  return (
    <div>
      <h1>Panel de Administración</h1>
      <p>Bienvenido, {usuario?.nombre}</p>
      <button onClick={logout}>Cerrar sesión</button>
    </div>
  );
};
```

---

## Patrones de Context

### Separar estado y dispatch

```typescript
// Para contextos grandes, separar lectura de escritura mejora el rendimiento
const TodoStateContext = createContext<Todo[] | null>(null);
const TodoDispatchContext = createContext<React.Dispatch<TodoAction> | null>(null);

const TodoProvider = ({ children }: { children: React.ReactNode }): JSX.Element => {
  const [todos, dispatch] = useReducer(todoReducer, []);

  return (
    <TodoStateContext.Provider value={todos}>
      <TodoDispatchContext.Provider value={dispatch}>
        {children}
      </TodoDispatchContext.Provider>
    </TodoStateContext.Provider>
  );
};

// Hooks separados
const useTodoState = (): Todo[] => {
  const context = useContext(TodoStateContext);
  if (context === null) throw new Error("useTodoState requires TodoProvider");
  return context;
};

const useTodoDispatch = (): React.Dispatch<TodoAction> => {
  const context = useContext(TodoDispatchContext);
  if (!context) throw new Error("useTodoDispatch requires TodoProvider");
  return context;
};

// Componentes que solo leen no se re-renderizan cuando dispatch cambia
// Componentes que solo modifican no se re-renderizan cuando el estado cambia
```

### Componer múltiples Providers

```typescript
// Evitar el "Provider hell" con un componente wrapper
const AppProviders = ({ children }: { children: React.ReactNode }): JSX.Element => {
  return (
    <ThemeProvider>
      <AuthProvider>
        <NotificationProvider>
          {children}
        </NotificationProvider>
      </AuthProvider>
    </ThemeProvider>
  );
};

const App = (): JSX.Element => {
  return (
    <AppProviders>
      <Router />
    </AppProviders>
  );
};
```

---

## Rendimiento y Context

### Problema: re-renders innecesarios

Cuando el valor del Context cambia, **todos** los componentes que usan `useContext` se re-renderizan, incluso si solo usan una parte del valor.

```typescript
// PROBLEMA: todos los consumidores se re-renderizan cuando CUALQUIER valor cambia
const AppContext = createContext<{
  usuario: Usuario | null;
  tema: string;
  notificaciones: number;
  // ...20 propiedades más
} | null>(null);

// SOLUCIÓN 1: dividir en múltiples contextos pequeños
// Un contexto por dominio: AuthContext, ThemeContext, NotificationContext

// SOLUCIÓN 2: useMemo para estabilizar el valor
const AuthProvider = ({ children }: { children: React.ReactNode }): JSX.Element => {
  const [usuario, setUsuario] = useState<Usuario | null>(null);
  const [cargando, setCargando] = useState(true);

  // Memoizar el valor para evitar re-renders innecesarios
  const value = useMemo(
    () => ({ usuario, cargando, login, logout }),
    [usuario, cargando] // Solo cambia cuando estos valores cambian
  );

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
};
```

---

## Context vs estado global

| Aspecto | Context API | Zustand | Redux Toolkit |
|---|---|---|---|
| **Incluido en React** | Sí | No (librería externa) | No |
| **Complejidad** | Baja | Baja | Alta |
| **Rendimiento** | Re-renders en todos los consumidores | Selectores eficientes | Selectores eficientes |
| **DevTools** | No nativos | Sí | Sí |
| **Ideal para** | Temas, auth, config (cambia poco) | Estado global frecuente | Apps muy grandes y complejas |
| **Boilerplate** | Medio | Mínimo | Alto |

### ¿Cuándo usar Context?

- Datos que cambian **poco** (tema, auth, idioma, configuración)
- **Pocos** consumidores
- No necesitas selectores granulares

### ¿Cuándo usar Zustand/Redux?

- Estado que cambia **frecuentemente**
- Necesitas **selectores** para evitar re-renders
- **Muchos** componentes consumen diferentes partes del estado
- Necesitas **devtools** para depuración

---

## Ejercicios

### Ejercicio 1: ThemeContext

Crea un ThemeContext con "light" y "dark", un Provider, un hook `useTheme()`, y un componente `ThemeToggle` que cambie el tema.

### Ejercicio 2: CartContext

Crea un contexto para un carrito de compras con: items, agregar, eliminar, actualizar cantidad, total calculado.

### Ejercicio 3: NotificationContext

Crea un sistema de notificaciones con Context: agregar notificación (tipo, mensaje, duración), eliminar, auto-dismiss.

### Ejercicio 4: Componer Providers

Combina ThemeContext, AuthContext y CartContext en un solo `AppProviders` wrapper y úsalos en una mini app.

---

## FAQ

**¿Context reemplaza a Redux?**
Para apps simples/medianas, sí. Para apps complejas con mucho estado global que cambia frecuentemente, Zustand o Redux siguen siendo mejores opciones.

**¿Puedo anidar múltiples Providers del mismo contexto?**
Sí. El componente consumidor usará el valor del Provider más cercano en el árbol.

**¿Context funciona con Server Components en Next.js?**
Los Providers deben ser Client Components (`"use client"`). Los Server Components no pueden usar useContext.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "Context es un gestor de estado" | Context es un mecanismo de **inyección de dependencias**, no de gestión de estado |
| "Context reemplaza a Redux siempre" | Para estados que cambian frecuentemente con muchos consumidores, Redux/Zustand son más eficientes |
| "Context no tiene problemas de rendimiento" | Todos los consumidores se re-renderizan cuando el valor cambia |
| "Puedo usar Context en Server Components" | Los Providers requieren `"use client"` en Next.js |

---

## Checklist de comprensión

- [ ] Entiendo el problema del prop drilling y cómo Context lo resuelve
- [ ] Puedo crear un contexto tipado con createContext, Provider y hook personalizado
- [ ] Sé dividir contextos grandes en contextos pequeños por dominio
- [ ] Entiendo los problemas de rendimiento de Context y cómo mitigarlos
- [ ] Sé cuándo usar Context vs Zustand/Redux

---

> **Anterior:** [03 - Efectos](./03-efectos.md) | **Siguiente:** [05 - Refs y Portals](./05-refs-portals.md)
