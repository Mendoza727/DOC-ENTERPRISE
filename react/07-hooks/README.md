# 07 - Hooks en React

## Descripción General

Los Hooks son funciones especiales de React que permiten "enganchar" funcionalidades del framework (estado, ciclo de vida, contexto, etc.) dentro de componentes funcionales. Introducidos en React 16.8, eliminaron la necesidad de componentes de clase y transformaron la forma de escribir React.

---

## Contenido del Módulo

| # | Archivo | Hook(s) | Nivel |
|---|---------|---------|-------|
| 1 | `01-useState.md` | useState | Fundamental |
| 2 | `02-useEffect.md` | useEffect | Fundamental |
| 3 | `03-useRef-useImperativeHandle.md` | useRef, useImperativeHandle | Intermedio |
| 4 | `04-useMemo-useCallback.md` | useMemo, useCallback | Intermedio |
| 5 | `05-useReducer.md` | useReducer | Intermedio |
| 6 | `06-useContext.md` | useContext | Intermedio |
| 7 | `07-hooks-react19.md` | useTransition, useDeferredValue, use(), useFormStatus, useActionState | Avanzado |

---

## Mapa de Hooks

```mermaid
graph TD
    A[React Hooks] --> B[Estado]
    A --> C[Efectos]
    A --> D[Refs]
    A --> E[Performance]
    A --> F[Contexto]
    A --> G[React 19]

    B --> B1[useState]
    B --> B2[useReducer]

    C --> C1[useEffect]

    D --> D1[useRef]
    D --> D2[useImperativeHandle]

    E --> E1[useMemo]
    E --> E2[useCallback]

    F --> F1[useContext]

    G --> G1[useTransition]
    G --> G2[useDeferredValue]
    G --> G3["use()"]
    G --> G4[useFormStatus]
    G --> G5[useActionState]
```

---

## Reglas de los Hooks

Estas reglas son **inquebrantables** y el linter las detecta automáticamente con `eslint-plugin-react-hooks`.

### 1. Solo Llamar Hooks en el Nivel Superior

```tsx
// BIEN
const Component = () => {
  const [count, setCount] = useState(0);
  const [name, setName] = useState("");
  // ...
};

// MAL - dentro de condicional
const Component = ({ show }: { show: boolean }) => {
  if (show) {
    const [count, setCount] = useState(0); // ERROR
  }
};

// MAL - dentro de loop
const Component = ({ items }: { items: string[] }) => {
  for (const item of items) {
    const [value, setValue] = useState(item); // ERROR
  }
};

// MAL - después de un return temprano
const Component = ({ data }: { data: Data | null }) => {
  if (!data) return null;
  const [count, setCount] = useState(0); // ERROR
};
```

### 2. Solo Llamar Hooks en Funciones de React

```tsx
// BIEN - en componente funcional
const MyComponent = () => {
  const [state, setState] = useState(0);
  return <div>{state}</div>;
};

// BIEN - en custom hook
const useCounter = () => {
  const [count, setCount] = useState(0);
  return { count, setCount };
};

// MAL - en función regular
function calcularTotal(items: Item[]) {
  const [total, setTotal] = useState(0); // ERROR
}
```

### Configuración del Linter

```json
{
  "plugins": ["react-hooks"],
  "rules": {
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn"
  }
}
```

---

## Custom Hooks

Los Custom Hooks son funciones que empiezan con `use` y pueden usar otros hooks internamente. Son la forma moderna de reutilizar lógica entre componentes.

```tsx
// useLocalStorage - ejemplo de custom hook
function useLocalStorage<T>(key: string, initialValue: T) {
  const [storedValue, setStoredValue] = useState<T>(() => {
    try {
      const item = localStorage.getItem(key);
      return item ? (JSON.parse(item) as T) : initialValue;
    } catch {
      return initialValue;
    }
  });

  const setValue = (value: T | ((val: T) => T)) => {
    const valueToStore = value instanceof Function ? value(storedValue) : value;
    setStoredValue(valueToStore);
    localStorage.setItem(key, JSON.stringify(valueToStore));
  };

  return [storedValue, setValue] as const;
}

// Uso
const [theme, setTheme] = useLocalStorage<"light" | "dark">("theme", "light");
```

---

## Tabla de Referencia Rápida

| Hook | Propósito | Causa Re-render |
|------|-----------|-----------------|
| `useState` | Estado local | Sí |
| `useReducer` | Estado complejo | Sí |
| `useEffect` | Side effects | No (pero puede actualizar estado) |
| `useRef` | Referencia mutable | No |
| `useMemo` | Cachear cálculos | No |
| `useCallback` | Cachear funciones | No |
| `useContext` | Acceder a contexto | Sí (cuando el contexto cambia) |
| `useTransition` | Transiciones no-urgentes | Sí (isPending) |
| `useDeferredValue` | Diferir un valor | Sí (cuando el valor cambia) |

---

## Prerrequisitos

- [x] Componentes funcionales (módulo 06)
- [x] TypeScript básico (genéricos, unions)
- [x] Closures y scope en JavaScript
- [x] Concepto de inmutabilidad

---

## Checklist de Progreso

- [ ] useState con tipos primitivos y objetos
- [ ] useState con lazy initialization
- [ ] useEffect con dependencias correctas
- [ ] useEffect cleanup
- [ ] useRef para DOM y valores mutables
- [ ] useMemo para cálculos costosos
- [ ] useCallback para callbacks estables
- [ ] useReducer para estado complejo
- [ ] useContext con Provider pattern
- [ ] Custom hooks
- [ ] useTransition y useDeferredValue
- [ ] use() para promesas y contexto
- [ ] useFormStatus y useActionState

---

## Recursos

- [React Docs - Hooks](https://react.dev/reference/react/hooks)
- [React Hooks FAQ](https://react.dev/learn/hooks-faq)
- [usehooks-ts](https://usehooks-ts.com/)
- [ahooks](https://ahooks.js.org/)

---

> **Anterior:** [06 - Componentes](../06-componentes/README.md) | **Siguiente:** [08 - Routing](../08-routing/README.md)
