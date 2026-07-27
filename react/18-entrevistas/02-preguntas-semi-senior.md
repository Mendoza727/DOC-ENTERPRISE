# 02 - Preguntas de Entrevista: Nivel Semi-Senior

## Hooks avanzados

### 1. ¿Cuál es la diferencia entre `useMemo` y `useCallback`?
`useMemo` memoiza el **resultado** de una función. `useCallback` memoiza la **función misma**. `useCallback(fn, deps)` es equivalente a `useMemo(() => fn, deps)`.

### 2. ¿Cuándo debería usar `useMemo`?
Cuando un cálculo es costoso y sus dependencias no cambian frecuentemente. También para estabilizar la referencia de un objeto o array pasado como prop a un componente memorizado.

### 3. ¿Cuál es la diferencia entre `useEffect` y `useLayoutEffect`?
`useEffect` se ejecuta de forma asíncrona después del paint del navegador. `useLayoutEffect` se ejecuta sincrónicamente después del render pero antes del paint. Usar `useLayoutEffect` para mediciones del DOM que deben ocurrir antes de que el usuario vea el resultado.

### 4. ¿Cómo funciona `useReducer` y cuándo usarlo?
`useReducer` es una alternativa a `useState` para estado complejo. Recibe un reducer `(state, action) => newState` y un estado inicial. Usar cuando: el estado tiene múltiples sub-valores relacionados, la lógica de actualización es compleja, o el siguiente estado depende del anterior.

### 5. ¿Qué es `useImperativeHandle`?
Permite personalizar el valor de una ref expuesta por `forwardRef`. Se usa para exponer una API limitada del componente hijo al padre.

```typescript
useImperativeHandle(ref, () => ({
  focus: () => inputRef.current?.focus(),
  reset: () => { inputRef.current!.value = ""; },
}));
```

### 6. ¿Qué es `useId` y para qué sirve?
Genera IDs únicos estables entre servidor y cliente. Se usa para atributos de accesibilidad como `htmlFor` e `id` en formularios. No debe usarse como `key` de listas.

### 7. ¿Qué son `useTransition` y `useDeferredValue`?
Son hooks de concurrencia. `useTransition` marca una actualización de estado como no urgente (el UI no se bloquea). `useDeferredValue` retrasa la actualización de un valor. Ambos permiten que las actualizaciones urgentes (como typing) no se bloqueen.

---

## Estado global

### 8. ¿Cuándo necesitas estado global?
Cuando múltiples componentes no relacionados jerárquicamente necesitan acceder y modificar los mismos datos. Ejemplos: autenticación, tema, carrito de compras, notificaciones.

### 9. ¿Cuáles son las opciones de estado global en React?
Context API (built-in), Zustand (ligero), Redux Toolkit (complejo pero potente), Jotai (atómico), Recoil (atómico de Meta), Valtio (proxy-based). Para la mayoría de proyectos, Zustand o Context son suficientes.

### 10. ¿Cuáles son las limitaciones de Context API?
Todos los consumidores se re-renderizan cuando el valor del Provider cambia, incluso si solo usan una parte del valor. No tiene soporte nativo para selectors. Para mitigar: dividir contextos, memoizar el value, o usar librerías dedicadas.

### 11. ¿Cómo funciona Zustand?
Zustand crea un store fuera de React con `create()`. Los componentes se suscriben a porciones del store usando selectors, y solo se re-renderizan cuando esa porción cambia.

```typescript
const useStore = create<Store>((set) => ({
  count: 0,
  increment: () => set((s) => ({ count: s.count + 1 })),
}));

// Componente (solo re-renderiza si count cambia)
const count = useStore((s) => s.count);
```

### 12. ¿Qué es React Query / TanStack Query?
Una librería para gestionar estado del servidor (server state): fetching, caching, sincronización y actualización de datos remotos. Separa el concepto de "server state" del "client state".

### 13. ¿Cuál es la diferencia entre server state y client state?

| Server state | Client state |
|-------------|-------------|
| Datos de API/DB | Estado de la UI |
| Puede estar desactualizado | Siempre actualizado |
| Compartido entre usuarios | Local al usuario |
| Necesita cache e invalidación | No necesita cache |
| React Query, SWR | useState, Zustand |

---

## Patrones de diseño

### 14. ¿Qué es el patrón Compound Components?
Componentes que trabajan juntos compartiendo estado implícito. El padre provee contexto y los hijos lo consumen.

```typescript
<Select value={selected} onChange={setSelected}>
  <Select.Option value="a">Opción A</Select.Option>
  <Select.Option value="b">Opción B</Select.Option>
</Select>
```

### 15. ¿Qué es el patrón Render Props?
Pasar una función como prop (o children) que recibe datos y retorna JSX. Permite compartir lógica entre componentes.

### 16. ¿Qué es el patrón HOC (Higher Order Component)?
Una función que recibe un componente y retorna un nuevo componente con funcionalidad adicional. Menos usado hoy en favor de hooks personalizados.

```typescript
function withAuth<P>(Component: React.ComponentType<P>) {
  return function AuthenticatedComponent(props: P) {
    const { user } = useAuth();
    if (!user) return <Navigate to="/login" />;
    return <Component {...props} />;
  };
}
```

### 17. ¿Qué es el patrón Container/Presentational?
Separar componentes en: Container (lógica, data fetching, estado) y Presentational (solo UI, recibe todo por props). Los hooks reemplazaron parcialmente este patrón.

### 18. ¿Qué es el patrón de composición (children)?
Pasar componentes como children en vez de configurar todo con props. Favorece la flexibilidad y reutilización.

```typescript
// En vez de:
<Card title="Hola" icon="star" body="Contenido" />

// Mejor:
<Card>
  <Card.Header><Icon name="star" /> Hola</Card.Header>
  <Card.Body>Contenido</Card.Body>
</Card>
```

### 19. ¿Cómo se implementa un custom hook que comparte lógica?

```typescript
function useFetch<T>(url: string) {
  const [data, setData] = useState<T | null>(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();
    setIsLoading(true);
    fetch(url, { signal: controller.signal })
      .then((res) => res.json())
      .then(setData)
      .catch((err) => {
        if (err.name !== "AbortError") setError(err.message);
      })
      .finally(() => setIsLoading(false));
    return () => controller.abort();
  }, [url]);

  return { data, isLoading, error };
}
```

### 20. ¿Qué es el patrón de Provider?
Envolver la aplicación (o una sección) con componentes Provider que proveen contexto y funcionalidad a todos los descendientes.

---

## Performance

### 21. ¿Cuándo usar `React.memo`?
Cuando un componente se re-renderiza frecuentemente con las mismas props (porque su padre se re-renderiza) y el renderizado es costoso. No memoizar todo; tiene costo de comparación.

### 22. ¿Qué causa re-renders innecesarios?
- Crear objetos/arrays/funciones inline en el render.
- No usar selectors en Context.
- Props que son siempre nuevas referencias (aunque con el mismo contenido).
- Estado colocado demasiado arriba en el árbol.

### 23. ¿Cómo se diagnostican problemas de rendimiento?
Con React DevTools Profiler (identifica componentes lentos), Chrome DevTools Performance tab, y la librería `why-did-you-render`.

### 24. ¿Qué es code splitting?
Dividir el bundle en chunks que se cargan bajo demanda. En React se implementa con `React.lazy` y `Suspense` para cargar componentes solo cuando se necesitan.

### 25. ¿Qué es la virtualización de listas?
Renderizar solo los elementos visibles en el viewport. Librerías como `react-window` o `@tanstack/react-virtual` implementan esto para listas de miles de elementos.

---

## Testing

### 26. ¿Cuáles son los tipos de testing?
- **Unit**: Funciones individuales, hooks.
- **Integration**: Componentes con sus dependencias.
- **E2E**: Flujos completos desde el navegador.

### 27. ¿Qué es React Testing Library?
Una librería que promueve testear componentes por su comportamiento (como el usuario interactúa) en vez de su implementación interna.

### 28. ¿Cuál es la prioridad de queries en RTL?
1. `getByRole` (accesibilidad)
2. `getByLabelText` (formularios)
3. `getByText` (texto visible)
4. `getByTestId` (último recurso)

### 29. ¿Cuál es la diferencia entre `getBy`, `queryBy` y `findBy`?
- `getBy`: lanza error si no encuentra. Para elementos que deben existir.
- `queryBy`: retorna null si no encuentra. Para verificar que algo NO existe.
- `findBy`: espera asincrónicamente. Para elementos que aparecerán.

### 30. ¿Qué es MSW?
Mock Service Worker. Intercepta requests HTTP a nivel de red para mockear APIs en tests y desarrollo. Funciona con cualquier cliente HTTP.

---

## TypeScript avanzado

### 31. ¿Cuál es la diferencia entre `interface` y `type`?
Ambos definen formas de objetos. `interface` es extensible (`extends`), `type` permite unions, intersections y mapped types. Convención: `interface` para props, `type` para unions y tipos complejos.

### 32. ¿Qué son los genéricos en TypeScript?
Permiten crear componentes y funciones que trabajan con múltiples tipos manteniendo type safety.

```typescript
function identity<T>(value: T): T { return value; }
identity<string>("hola"); // T es string
identity(42);              // T se infiere como number
```

### 33. ¿Qué es una Discriminated Union?
Un tipo union donde cada variante tiene un campo literal que permite a TypeScript distinguirlas.

```typescript
type Result = { ok: true; data: User } | { ok: false; error: string };
```

### 34. ¿Cómo se tipan componentes con forwardRef?

```typescript
const Input = forwardRef<HTMLInputElement, InputProps>((props, ref) => {
  return <input ref={ref} {...props} />;
});
```

### 35. ¿Qué utility types son más usados en React?
`Partial<T>`, `Pick<T,K>`, `Omit<T,K>`, `Record<K,V>`, `ComponentPropsWithoutRef<"tag">`.

---

## Routing

### 36. ¿Cómo funciona el routing en React?
React no tiene routing nativo. Se usa React Router (SPA) o Next.js (file-based routing). En SPA, el routing se maneja en el cliente sin recargar la página.

### 37. ¿Qué es la diferencia entre `<Link>` y `<a>`?
`<Link>` navega sin recargar la página (client-side navigation). `<a>` causa una recarga completa de la página.

### 38. ¿Qué son las rutas protegidas?
Rutas que requieren autenticación. Se implementan con un componente wrapper que verifica el estado de auth y redirige a login si no está autenticado.

### 39. ¿Qué son los layouts en Next.js?
Componentes que envuelven las páginas y persisten entre navegaciones. Se definen en `layout.tsx` y se anidan automáticamente.

### 40. ¿Qué son las rutas dinámicas?
Rutas con parámetros variables. En Next.js: `[id]` captura un segmento. En React Router: `:id`.

---

## Formularios y validación

### 41. ¿Qué es React Hook Form?
Una librería para formularios que minimiza re-renders usando refs internamente. Se integra bien con validación (Zod, Yup).

### 42. ¿Qué es Zod?
Una librería de validación y parsing de schemas para TypeScript. Define schemas que validan datos en runtime y generan tipos TypeScript automáticamente.

```typescript
const schema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
  age: z.number().min(18),
});

type FormData = z.infer<typeof schema>; // Tipo generado automáticamente
```

### 43. ¿Cómo manejas errores de formulario?
Con estado local de errores, validación del schema (Zod), y mostrando mensajes junto a cada campo. React Hook Form tiene soporte integrado para errores.

---

## API y datos

### 44. ¿Cómo manejas errores de API?
Con try/catch en funciones async, Error Boundaries para errores de render, y estados de error en la UI. React Query maneja errores automáticamente.

### 45. ¿Qué es un Error Boundary?
Un componente que captura errores de JavaScript en su árbol de descendientes y muestra una UI de fallback. En React, se implementa como componente de clase o con `error.tsx` en Next.js.

### 46. ¿Qué es debounce y cómo se implementa en React?
Debounce retrasa la ejecución de una función hasta que pase un tiempo sin llamarla. Útil para búsquedas mientras el usuario escribe.

```typescript
function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debouncedValue;
}
```

### 47. ¿Qué es optimistic update?
Actualizar la UI inmediatamente antes de que la API confirme el cambio. Si la API falla, se revierte. Mejora la percepción de velocidad.

---

## Accesibilidad y buenas prácticas

### 48. ¿Qué es a11y en React?
Accesibilidad web. Incluye: HTML semántico, roles ARIA, navegación por teclado, labels en formularios, contraste de colores, alt en imágenes.

### 49. ¿Cuál es la diferencia entre `key` y `ref`?
`key` identifica elementos en listas para el algoritmo de reconciliación. `ref` proporciona acceso directo a un elemento del DOM o a un componente.

### 50. ¿Qué es el lifting state up?
Mover el estado al ancestro común más cercano cuando dos componentes hermanos necesitan compartir datos. El padre pasa el estado y funciones de actualización como props.

### 51. ¿Cómo evitas memory leaks en React?
Limpiando efectos (return del useEffect), cancelando requests con AbortController, limpiando timers y event listeners en cleanup, y verificando que el componente sigue montado antes de actualizar estado.

### 52. ¿Qué es el patrón de "Early Return"?
Retornar temprano del componente para manejar estados de carga, error o datos vacíos antes del render principal.

```typescript
if (isLoading) return <Spinner />;
if (error) return <Error message={error} />;
if (!data) return <Empty />;
return <Content data={data} />;
```

---

## Ejercicios prácticos Semi-Senior

1. **Custom hook**: Implementa `useLocalStorage<T>(key, defaultValue)` con sincronización entre tabs.
2. **Infinite scroll**: Implementa una lista con carga infinita usando Intersection Observer.
3. **Form builder**: Crea un formulario dinámico basado en un schema JSON.
4. **Data table**: Implementa una tabla con sorting, filtering y paginación.
5. **Auth flow**: Implementa login/logout con Context, protección de rutas y persistencia del token.

---

> Siguiente: [03-preguntas-senior.md](./03-preguntas-senior.md)
