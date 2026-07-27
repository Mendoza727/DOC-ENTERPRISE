# 06 - Comparativa de Soluciones de Estado

## Introducción

Este documento presenta una comparación exhaustiva de las principales soluciones de gestión de estado en React para facilitar la toma de decisiones arquitectónicas.

---

## Tabla Comparativa General

| Característica | useState / useReducer | Context API | Zustand | Redux Toolkit | Jotai |
|----------------|----------------------|-------------|---------|---------------|-------|
| **Tipo** | Local | Global nativo | Global externo | Global externo | Atómico |
| **Bundle size** | 0 KB | 0 KB | ~1.5 KB | ~11 KB | ~3 KB |
| **Boilerplate** | Mínimo | Bajo | Mínimo | Moderado | Mínimo |
| **Provider** | No | Sí | No | Sí | Opcional |
| **DevTools** | React DevTools | React DevTools | Redux DevTools | Redux DevTools | jotai-devtools |
| **Middleware** | No | No | Sí (persist, devtools, immer) | Sí (extenso) | Sí (utils) |
| **Persistencia** | Manual | Manual | persist middleware | redux-persist | atomWithStorage |
| **TypeScript** | Excelente | Bueno | Excelente | Excelente | Excelente |
| **Async** | Manual | Manual | En acciones | createAsyncThunk | Async atoms |
| **Selectores** | N/A | No | Sí (shallow) | createSelector | useAtomValue |
| **Re-renders** | Controlado | Todos los consumers | Solo con selectores | Solo con selectores | Solo atoms usados |
| **Learning curve** | Muy baja | Baja | Baja | Media | Baja |
| **Testing** | Fácil | Medio | Fácil | Fácil | Fácil |
| **SSR** | Nativo | Nativo | Manual | Manual | Con Provider |
| **Data fetching** | Manual | Manual | Manual | RTK Query | Async atoms |
| **Uso fuera React** | No | No | Sí (getState) | Sí (store.getState) | No |

---

## Diagrama de Decisión

```mermaid
flowchart TD
    START[Necesito gestionar estado] --> Q1{Alcance?}

    Q1 -->|1-2 componentes| LOCAL[useState / useReducer]
    Q1 -->|Rama del árbol| Q2{Frecuencia de cambios?}
    Q1 -->|Toda la app| Q3{Qué tipo de estado?}

    Q2 -->|Poco frecuente| CONTEXT[Context API]
    Q2 -->|Frecuente| Q4{Estructura del estado?}

    Q3 -->|Datos del servidor| SERVER[TanStack Query / SWR]
    Q3 -->|Estado del cliente| Q5{Tamaño del equipo?}

    Q4 -->|Muchos valores independientes| JOTAI[Jotai]
    Q4 -->|Estado agrupado por dominio| ZUSTAND[Zustand]

    Q5 -->|Pequeño/mediano| Q6{Complejidad?}
    Q5 -->|Grande/enterprise| REDUX[Redux Toolkit]

    Q6 -->|Simple| ZUSTAND
    Q6 -->|Atómico/granular| JOTAI
    Q6 -->|Con data fetching integrado| REDUX

    style LOCAL fill:#4CAF50,color:#fff
    style CONTEXT fill:#2196F3,color:#fff
    style ZUSTAND fill:#FF9800,color:#fff
    style REDUX fill:#764abc,color:#fff
    style JOTAI fill:#9C27B0,color:#fff
    style SERVER fill:#f44336,color:#fff
```

---

## Comparativa de Rendimiento (Re-renders)

```mermaid
graph TD
    subgraph "Context API"
        CA[Estado cambia] --> CB[TODOS los consumers re-renderizan]
        CB --> CC[Componente A - re-render]
        CB --> CD[Componente B - re-render]
        CB --> CE[Componente C - re-render]
    end

    subgraph "Zustand / Redux"
        ZA[Estado cambia] --> ZB{Selector cambió?}
        ZB -->|Sí| ZC[Componente A - re-render]
        ZB -->|No| ZD[Componente B - NO re-render]
        ZB -->|No| ZE[Componente C - NO re-render]
    end

    subgraph "Jotai"
        JA[Atom cambia] --> JB[Solo consumers de ese atom]
        JB --> JC[Componente A - re-render]
        JB -.->|No suscrito| JD[Componente B - NO re-render]
    end
```

---

## Código Equivalente: Contador

### useState

```typescript
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

### Context API

```typescript
const CountContext = createContext<{ count: number; inc: () => void } | null>(null);

function CountProvider({ children }: { children: React.ReactNode }) {
  const [count, setCount] = useState(0);
  return (
    <CountContext.Provider value={{ count, inc: () => setCount(c => c + 1) }}>
      {children}
    </CountContext.Provider>
  );
}

function Counter() {
  const { count, inc } = useContext(CountContext)!;
  return <button onClick={inc}>{count}</button>;
}
```

### Zustand

```typescript
const useStore = create<{ count: number; inc: () => void }>((set) => ({
  count: 0,
  inc: () => set((s) => ({ count: s.count + 1 })),
}));

function Counter() {
  const count = useStore((s) => s.count);
  const inc = useStore((s) => s.inc);
  return <button onClick={inc}>{count}</button>;
}
```

### Redux Toolkit

```typescript
const counterSlice = createSlice({
  name: 'counter',
  initialState: { count: 0 },
  reducers: {
    inc: (state) => { state.count += 1; },
  },
});

function Counter() {
  const count = useAppSelector((s) => s.counter.count);
  const dispatch = useAppDispatch();
  return <button onClick={() => dispatch(counterSlice.actions.inc())}>{count}</button>;
}
```

### Jotai

```typescript
const countAtom = atom(0);

function Counter() {
  const [count, setCount] = useAtom(countAtom);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

---

## Tabla de Casos de Uso Recomendados

| Caso de Uso | Solución Recomendada | Razón |
|-------------|---------------------|-------|
| Formulario local | `useState` / `useReducer` | No necesita ser global |
| Tema dark/light | Context API o Zustand | Cambia poco, usado en muchos sitios |
| Autenticación | Zustand (persist) | Necesita persistencia y acceso global |
| Carrito de compras | Zustand o Redux | Estado complejo con muchas acciones |
| Filtros de búsqueda | Jotai | Muchos filtros independientes |
| Dashboard con widgets | Jotai | Cada widget es independiente |
| Datos del servidor | TanStack Query | Cache, retry, invalidación |
| App enterprise grande | Redux Toolkit + RTK Query | Estructura, convenciones, middleware |
| Estado de modales | `useState` local | No necesita ser global |
| Preferencias de usuario | Zustand (persist) | Persistencia + acceso global |
| Notificaciones/toast | Zustand o Context | Estado efímero global |
| Formularios complejos | React Hook Form | Librería especializada |

---

## Tabla de Ecosistema

| Librería | Stars GitHub | npm Downloads/sem | Mantenimiento | Empresa |
|----------|-------------|-------------------|---------------|---------|
| React (useState) | 230k+ | N/A | Activo | Meta |
| Redux Toolkit | 10k+ | ~3M | Activo | Comunidad (Mark Erikson) |
| Zustand | 48k+ | ~4M | Activo | Poimandres (pmndrs) |
| Jotai | 18k+ | ~1M | Activo | Poimandres (pmndrs) |
| Recoil | 19k+ | ~300K | Bajo | Meta (sin mantenimiento activo) |
| MobX | 27k+ | ~1M | Activo | Comunidad |
| Valtio | 9k+ | ~400K | Activo | Poimandres (pmndrs) |

---

## Combinaciones Recomendadas

### Stack Minimalista
```
Estado local:    useState / useReducer
Estado global:   Zustand
Server state:    TanStack Query
Formularios:     React Hook Form + Zod
```

### Stack Enterprise
```
Estado local:    useState / useReducer
Estado global:   Redux Toolkit
Server state:    RTK Query
Formularios:     React Hook Form + Zod
```

### Stack Atómico
```
Estado local:    useState
Estado global:   Jotai
Server state:    TanStack Query
Formularios:     React Hook Form + Zod
```

---

## Criterios de Selección

| Criterio | Peso | Descripción |
|----------|------|-------------|
| Complejidad del proyecto | Alto | Proyectos simples no necesitan Redux |
| Tamaño del equipo | Alto | Equipos grandes se benefician de convenciones estrictas |
| Frecuencia de cambios | Medio | Context no escala bien con cambios frecuentes |
| Bundle size | Bajo | Las diferencias son mínimas en apps modernas |
| TypeScript support | Medio | Todas las opciones modernas tienen buen soporte |
| DevTools | Medio | Importante para debugging en producción |
| Persistencia | Medio | Algunas soluciones lo integran mejor |
| SSR/RSC compatibility | Medio | Relevante si usas Next.js |

---

## Ejercicios Propuestos

1. **Básico:** Implementa el mismo contador con useState, Context, Zustand y Jotai. Compara líneas de código.
2. **Intermedio:** Implementa un carrito de compras con Zustand y con Redux Toolkit. Mide las diferencias en boilerplate.
3. **Avanzado:** Crea un dashboard con 10 widgets independientes usando Jotai y luego Context. Compara re-renders con React DevTools Profiler.
4. **Experto:** Migra una app de Context a Zustand midiendo el impacto en rendimiento.

## Checklist

- [ ] Entender las diferencias fundamentales entre cada solución
- [ ] Saber cuándo usar estado local vs global
- [ ] Distinguir estado del cliente vs estado del servidor
- [ ] Elegir la solución correcta según el contexto del proyecto
- [ ] Combinar múltiples soluciones de forma coherente
- [ ] Evaluar el impacto de re-renders con React Profiler

## FAQ

**¿Puedo combinar varias soluciones?**
Sí, y es lo recomendado. Usa TanStack Query para server state, Zustand/Jotai para client state, y useState para estado local.

**¿Debo migrar de Redux a Zustand?**
No necesariamente. Si Redux Toolkit funciona bien en tu proyecto y el equipo lo conoce, migrar solo por "moda" no aporta valor. Evalúa caso por caso.

**¿MobX sigue siendo una opción?**
Sí, pero ha perdido tracción frente a Zustand y Jotai. Si el equipo ya lo usa, es válido mantenerlo.

## Enlaces

- [React State Management Overview](https://react.dev/learn/managing-state)
- [Zustand](https://zustand-demo.pmnd.rs/)
- [Redux Toolkit](https://redux-toolkit.js.org/)
- [Jotai](https://jotai.org/)

---
> Volver al [README del módulo](./README.md)
