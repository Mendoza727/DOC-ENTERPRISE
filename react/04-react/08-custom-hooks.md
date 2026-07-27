# 08 - Custom Hooks

## Objetivo

Crear custom hooks reutilizables en React: reglas de hooks, patrones,
y hooks prácticos como `useLocalStorage`, `useFetch`, `useDebounce` y más.

---

## ¿Qué es un Custom Hook?

Un custom hook es una **función que empieza con `use`** y que utiliza otros hooks.
Permite extraer y reutilizar lógica con estado entre componentes.

```typescript
// Custom hook: extrae lógica reutilizable
function useContador(inicial: number = 0) {
  const [valor, setValor] = useState(inicial);

  const incrementar = useCallback(() => setValor(v => v + 1), []);
  const decrementar = useCallback(() => setValor(v => v - 1), []);
  const resetear = useCallback(() => setValor(inicial), [inicial]);

  return { valor, incrementar, decrementar, resetear };
}

// Uso en cualquier componente
function ComponenteA() {
  const { valor, incrementar } = useContador(10);
  return <button onClick={incrementar}>A: {valor}</button>;
}

function ComponenteB() {
  const { valor, decrementar, resetear } = useContador(100);
  return (
    <div>
      <p>B: {valor}</p>
      <button onClick={decrementar}>-1</button>
      <button onClick={resetear}>Reset</button>
    </div>
  );
}
```

---

## Reglas de los Hooks

```mermaid
flowchart TD
    A[Reglas de Hooks] --> B["1. Solo llamar en el nivel<br/>superior de la función"]
    A --> C["2. Solo llamar desde<br/>componentes o custom hooks"]
    A --> D["3. El nombre debe empezar<br/>con 'use'"]

    B --> B1["No dentro de if,<br/>for, while, try/catch"]
    C --> C1["No en funciones<br/>regulares"]
    D --> D1["useAlgo, no getAlgo"]
```

```typescript
// MAL: hook dentro de condicional
function Componente({ mostrar }: { mostrar: boolean }) {
  if (mostrar) {
    const [valor, setValor] = useState(0); // ERROR: dentro de if
  }
}

// BIEN: siempre llamar, condicionar el render
function Componente({ mostrar }: { mostrar: boolean }) {
  const [valor, setValor] = useState(0); // Siempre se llama
  if (!mostrar) return null;
  return <p>{valor}</p>;
}
```

---

## useLocalStorage

```typescript
import { useState, useEffect, useCallback } from "react";

function useLocalStorage<T>(
  key: string,
  valorInicial: T
): [T, (valor: T | ((prev: T) => T)) => void, () => void] {
  // Inicializar desde localStorage o usar valor por defecto
  const [valor, setValor] = useState<T>(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? (JSON.parse(item) as T) : valorInicial;
    } catch {
      return valorInicial;
    }
  });

  // Sincronizar con localStorage
  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(valor));
    } catch (error) {
      console.error(`Error guardando en localStorage [${key}]:`, error);
    }
  }, [key, valor]);

  // Función para eliminar del storage
  const eliminar = useCallback(() => {
    window.localStorage.removeItem(key);
    setValor(valorInicial);
  }, [key, valorInicial]);

  return [valor, setValor, eliminar];
}

// Uso
function Configuracion() {
  const [tema, setTema] = useLocalStorage<"claro" | "oscuro">("tema", "claro");
  const [idioma, setIdioma] = useLocalStorage<string>("idioma", "es");

  return (
    <div>
      <select value={tema} onChange={e => setTema(e.target.value as "claro" | "oscuro")}>
        <option value="claro">Claro</option>
        <option value="oscuro">Oscuro</option>
      </select>
    </div>
  );
}
```

---

## useFetch

```typescript
import { useState, useEffect, useCallback } from "react";

interface UseFetchResult<T> {
  data: T | null;
  loading: boolean;
  error: string | null;
  refetch: () => void;
}

function useFetch<T>(url: string, opciones?: RequestInit): UseFetchResult<T> {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const fetchData = useCallback(async (controller: AbortController) => {
    try {
      setLoading(true);
      setError(null);

      const response = await fetch(url, {
        ...opciones,
        signal: controller.signal
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }

      const json: T = await response.json();
      setData(json);
    } catch (err) {
      if (err instanceof DOMException && err.name === "AbortError") {
        return; // Fetch cancelado, no es error
      }
      setError(err instanceof Error ? err.message : "Error desconocido");
    } finally {
      setLoading(false);
    }
  }, [url, opciones]);

  useEffect(() => {
    const controller = new AbortController();
    fetchData(controller);
    return () => controller.abort();
  }, [fetchData]);

  const refetch = useCallback(() => {
    const controller = new AbortController();
    fetchData(controller);
  }, [fetchData]);

  return { data, loading, error, refetch };
}

// Uso
interface Usuario {
  id: number;
  nombre: string;
  email: string;
}

function ListaUsuarios() {
  const { data: usuarios, loading, error, refetch } = useFetch<Usuario[]>("/api/usuarios");

  if (loading) return <p>Cargando...</p>;
  if (error) return <p>Error: {error} <button onClick={refetch}>Reintentar</button></p>;
  if (!usuarios) return null;

  return (
    <ul>
      {usuarios.map(u => <li key={u.id}>{u.nombre}</li>)}
    </ul>
  );
}
```

---

## useDebounce

```typescript
import { useState, useEffect } from "react";

function useDebounce<T>(valor: T, delay: number): T {
  const [valorDebounced, setValorDebounced] = useState(valor);

  useEffect(() => {
    const timer = setTimeout(() => {
      setValorDebounced(valor);
    }, delay);

    // Cleanup: cancelar el timer si el valor cambia antes del delay
    return () => clearTimeout(timer);
  }, [valor, delay]);

  return valorDebounced;
}

// Uso: búsqueda que espera a que el usuario deje de escribir
function Buscador() {
  const [query, setQuery] = useState("");
  const queryDebounced = useDebounce(query, 300); // Espera 300ms

  const { data: resultados } = useFetch<string[]>(
    `/api/buscar?q=${queryDebounced}`
  );

  return (
    <div>
      <input
        value={query}
        onChange={e => setQuery(e.target.value)}
        placeholder="Buscar..."
      />
      <ul>
        {resultados?.map((r, i) => <li key={i}>{r}</li>)}
      </ul>
    </div>
  );
}
```

---

## useToggle

```typescript
import { useState, useCallback } from "react";

function useToggle(inicial: boolean = false): [boolean, () => void, (v: boolean) => void] {
  const [valor, setValor] = useState(inicial);

  const toggle = useCallback(() => setValor(v => !v), []);
  const establecer = useCallback((v: boolean) => setValor(v), []);

  return [valor, toggle, establecer];
}

// Uso
function Sidebar() {
  const [abierto, toggleAbierto] = useToggle(false);

  return (
    <div>
      <button onClick={toggleAbierto}>
        {abierto ? "Cerrar" : "Abrir"} menú
      </button>
      {abierto && <nav>Contenido del sidebar</nav>}
    </div>
  );
}
```

---

## useClickOutside

```typescript
import { useEffect, useRef, RefObject } from "react";

function useClickOutside<T extends HTMLElement>(
  callback: () => void
): RefObject<T | null> {
  const ref = useRef<T | null>(null);

  useEffect(() => {
    const handleClick = (event: MouseEvent) => {
      if (ref.current && !ref.current.contains(event.target as Node)) {
        callback();
      }
    };

    document.addEventListener("mousedown", handleClick);
    return () => document.removeEventListener("mousedown", handleClick);
  }, [callback]);

  return ref;
}

// Uso: cerrar dropdown al hacer click fuera
function Dropdown() {
  const [abierto, setAbierto] = useState(false);
  const dropdownRef = useClickOutside<HTMLDivElement>(() => setAbierto(false));

  return (
    <div ref={dropdownRef}>
      <button onClick={() => setAbierto(!abierto)}>Menú</button>
      {abierto && (
        <ul className="dropdown-menu">
          <li>Opción 1</li>
          <li>Opción 2</li>
          <li>Opción 3</li>
        </ul>
      )}
    </div>
  );
}
```

---

## useMediaQuery

```typescript
import { useState, useEffect } from "react";

function useMediaQuery(query: string): boolean {
  const [matches, setMatches] = useState(false);

  useEffect(() => {
    const mediaQuery = window.matchMedia(query);
    setMatches(mediaQuery.matches);

    const handler = (e: MediaQueryListEvent) => setMatches(e.matches);
    mediaQuery.addEventListener("change", handler);

    return () => mediaQuery.removeEventListener("change", handler);
  }, [query]);

  return matches;
}

// Uso
function Layout() {
  const esMobile = useMediaQuery("(max-width: 768px)");
  const esTablet = useMediaQuery("(min-width: 769px) and (max-width: 1024px)");
  const esDesktop = useMediaQuery("(min-width: 1025px)");

  if (esMobile) return <LayoutMobile />;
  if (esTablet) return <LayoutTablet />;
  return <LayoutDesktop />;
}
```

---

## Patrón: Composición de Hooks

```typescript
// Los custom hooks pueden usar OTROS custom hooks
function useFormularioContacto() {
  const [nombre, setNombre] = useLocalStorage("contacto-nombre", "");
  const [email, setEmail] = useLocalStorage("contacto-email", "");
  const [enviando, toggleEnviando] = useToggle(false);
  const esMobile = useMediaQuery("(max-width: 768px)");

  const enviar = async () => {
    toggleEnviando();
    try {
      await fetch("/api/contacto", {
        method: "POST",
        body: JSON.stringify({ nombre, email })
      });
    } finally {
      toggleEnviando();
    }
  };

  return { nombre, setNombre, email, setEmail, enviando, enviar, esMobile };
}
```

---

## Diagrama: Anatomía de un Custom Hook

```mermaid
graph TD
    A[Custom Hook] --> B[Recibe parámetros]
    A --> C[Usa hooks internos]
    A --> D[Retorna valores y funciones]

    C --> C1[useState]
    C --> C2[useEffect]
    C --> C3[useRef]
    C --> C4[useCallback]
    C --> C5[Otros custom hooks]

    D --> D1[Estado actual]
    D --> D2[Funciones de acción]
    D --> D3[Flags: loading, error]
```

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Nombre sin prefijo `use` | Obligatorio: `useAlgo`, no `getAlgo` |
| Hook dentro de condicional | Siempre en el nivel superior |
| No memoizar funciones retornadas | Usar `useCallback` para estabilidad |
| Hook que hace demasiado | Single Responsibility — dividir en hooks más pequeños |
| No limpiar efectos | Incluir cleanup en useEffect dentro del hook |
| Hook que retorna demasiados valores | Retornar un objeto en vez de un array si son más de 3 |

---

## Ejercicios

1. Crea `useWindowSize` que retorne `{ width, height }` y se actualice en resize.
2. Crea `useAsync<T>` genérico que maneje execute, loading, error y data para cualquier función async.
3. Crea `useForm<T>` genérico con handleChange, handleSubmit, resetear y validación.
4. Crea `useIntersectionObserver` para detectar cuando un elemento es visible en el viewport.

---

## FAQ

**P: ¿Un custom hook crea estado compartido entre componentes?**
R: No. Cada componente que usa un hook tiene su propia instancia de estado.

**P: ¿Puedo llamar hooks condicionalmente dentro de un custom hook?**
R: No. Las reglas de hooks aplican igual dentro de custom hooks.

**P: ¿Cuándo extraer lógica a un custom hook?**
R: Cuando la misma lógica con estado se repite en 2+ componentes, o cuando un componente tiene demasiada lógica.

---

## Checklist

- [ ] Creo custom hooks con el prefijo `use`
- [ ] Sigo las reglas de hooks (nivel superior, solo en componentes/hooks)
- [ ] Implemento useLocalStorage con persistencia
- [ ] Implemento useFetch con loading, error y refetch
- [ ] Implemento useDebounce para inputs de búsqueda
- [ ] Compongo hooks complejos a partir de hooks simples
- [ ] Memoizo funciones retornadas con useCallback
