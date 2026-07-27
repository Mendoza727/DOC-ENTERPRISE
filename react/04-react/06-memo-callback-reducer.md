# 06 - React.memo, useMemo, useCallback y useReducer

## Tabla de contenidos

1. [Introducción](#introducción)
2. [¿Cuándo se re-renderiza un componente?](#cuándo-se-re-renderiza-un-componente)
3. [React.memo](#reactmemo)
4. [useMemo](#usememo)
5. [useCallback](#usecallback)
6. [useReducer](#usereducer)
7. [useState vs useReducer](#usestate-vs-usereducer)
8. [¿Cuándo optimizar?](#cuándo-optimizar)
9. [Ejercicios](#ejercicios)
10. [FAQ](#faq)
11. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

Este documento cubre las herramientas de React para **optimizar rendimiento** (React.memo, useMemo, useCallback) y para **gestionar estado complejo** (useReducer). Saber cuándo y cómo usarlas marca la diferencia entre un desarrollador junior y uno experimentado.

---

## ¿Cuándo se re-renderiza un componente?

Un componente se re-renderiza cuando:

1. Su **estado** cambia (`useState`, `useReducer`)
2. Su componente **padre** se re-renderiza (y le pasa nuevas props)
3. El **contexto** que consume cambia (`useContext`)

```mermaid
flowchart TD
    A["Padre se re-renderiza"] --> B["¿Hijo tiene React.memo?"]
    B -->|No| C["Hijo se re-renderiza<br/>(SIEMPRE)"]
    B -->|Sí| D["¿Props cambiaron?"]
    D -->|Sí| E["Hijo se re-renderiza"]
    D -->|No| F["Hijo NO se re-renderiza<br/>(optimizado)"]

    style C fill:#e74c3c,color:#fff
    style E fill:#f39c12,color:#fff
    style F fill:#2ecc71,color:#fff
```

---

## React.memo

`React.memo` es un HOC (Higher-Order Component) que **memoriza** un componente: solo se re-renderiza si sus props cambiaron.

```typescript
import { memo } from "react";

interface TarjetaProps {
  nombre: string;
  email: string;
}

// Sin memo: se re-renderiza cada vez que el padre se re-renderiza
const Tarjeta = ({ nombre, email }: TarjetaProps): JSX.Element => {
  console.log(`Renderizando Tarjeta: ${nombre}`);
  return (
    <div className="tarjeta">
      <h3>{nombre}</h3>
      <p>{email}</p>
    </div>
  );
};

// Con memo: solo se re-renderiza si nombre o email cambian
const TarjetaMemo = memo(({ nombre, email }: TarjetaProps): JSX.Element => {
  console.log(`Renderizando TarjetaMemo: ${nombre}`);
  return (
    <div className="tarjeta">
      <h3>{nombre}</h3>
      <p>{email}</p>
    </div>
  );
});

TarjetaMemo.displayName = "TarjetaMemo";
```

### memo con comparación personalizada

```typescript
interface DataGridRowProps {
  id: number;
  data: Record<string, unknown>;
  onSelect: (id: number) => void;
}

// Comparación personalizada: segundo argumento de memo
const DataGridRow = memo(
  ({ id, data, onSelect }: DataGridRowProps): JSX.Element => {
    return (
      <tr onClick={() => onSelect(id)}>
        {Object.values(data).map((val, i) => (
          <td key={i}>{String(val)}</td>
        ))}
      </tr>
    );
  },
  // arePropsEqual: retorna true si NO debe re-renderizarse
  (prevProps, nextProps) => {
    return (
      prevProps.id === nextProps.id &&
      JSON.stringify(prevProps.data) === JSON.stringify(nextProps.data)
      // Ignoramos onSelect intencionalmente
    );
  }
);
```

---

## useMemo

`useMemo` memoriza el **resultado de un cálculo** costoso. Solo se recalcula cuando sus dependencias cambian.

```typescript
import { useMemo, useState } from "react";

interface Producto {
  id: number;
  nombre: string;
  precio: number;
  categoria: string;
}

const ListaProductos = ({ productos }: { productos: Producto[] }): JSX.Element => {
  const [filtro, setFiltro] = useState("");
  const [ordenar, setOrdenar] = useState<"nombre" | "precio">("nombre");

  // useMemo: solo recalcula cuando productos, filtro u ordenar cambian
  const productosProcesados = useMemo(() => {
    console.log("Recalculando productos..."); // Solo cuando cambian las deps

    return productos
      .filter((p) => p.nombre.toLowerCase().includes(filtro.toLowerCase()))
      .toSorted((a, b) =>
        ordenar === "nombre"
          ? a.nombre.localeCompare(b.nombre)
          : a.precio - b.precio
      );
  }, [productos, filtro, ordenar]);

  // Calcular estadísticas (también memoizado)
  const estadisticas = useMemo(() => ({
    total: productosProcesados.length,
    precioPromedio: productosProcesados.reduce((acc, p) => acc + p.precio, 0) /
      (productosProcesados.length || 1),
    precioMax: Math.max(...productosProcesados.map((p) => p.precio), 0),
  }), [productosProcesados]);

  return (
    <div>
      <input value={filtro} onChange={(e) => setFiltro(e.target.value)} />
      <p>Total: {estadisticas.total} | Promedio: ${estadisticas.precioPromedio.toFixed(2)}</p>
      <ul>
        {productosProcesados.map((p) => (
          <li key={p.id}>{p.nombre} - ${p.precio}</li>
        ))}
      </ul>
    </div>
  );
};
```

---

## useCallback

`useCallback` memoriza una **función**. Útil cuando pasas callbacks a componentes hijos memorizados.

```typescript
import { useCallback, useState, memo } from "react";

// Componente hijo memoizado
interface ItemProps {
  id: number;
  texto: string;
  onEliminar: (id: number) => void;
}

const Item = memo(({ id, texto, onEliminar }: ItemProps): JSX.Element => {
  console.log(`Renderizando Item: ${texto}`);
  return (
    <li>
      {texto}
      <button onClick={() => onEliminar(id)}>Eliminar</button>
    </li>
  );
});

Item.displayName = "Item";

// Componente padre
const Lista = (): JSX.Element => {
  const [items, setItems] = useState([
    { id: 1, texto: "React" },
    { id: 2, texto: "TypeScript" },
    { id: 3, texto: "Next.js" },
  ]);
  const [input, setInput] = useState("");

  // Sin useCallback: esta función se recrea en cada render
  // lo que hace que todos los Item se re-rendericen (porque la prop cambió)
  // const handleEliminar = (id: number) => setItems(prev => prev.filter(i => i.id !== id));

  // Con useCallback: la función se memoriza y no cambia entre renders
  const handleEliminar = useCallback((id: number): void => {
    setItems((prev) => prev.filter((item) => item.id !== id));
  }, []); // [] porque no depende de ningún valor externo (usa forma funcional de setState)

  const handleAgregar = useCallback((): void => {
    if (!input.trim()) return;
    setItems((prev) => [...prev, { id: Date.now(), texto: input }]);
    setInput("");
  }, [input]); // Depende de 'input'

  return (
    <div>
      <input value={input} onChange={(e) => setInput(e.target.value)} />
      <button onClick={handleAgregar}>Agregar</button>
      <ul>
        {items.map((item) => (
          <Item key={item.id} id={item.id} texto={item.texto} onEliminar={handleEliminar} />
        ))}
      </ul>
    </div>
  );
};
```

### Relación entre memo, useMemo y useCallback

| Herramienta | Memoriza | Uso principal |
|---|---|---|
| `React.memo` | Un **componente** completo | Evitar re-renders de componentes hijos |
| `useMemo` | El **resultado** de un cálculo | Cálculos costosos, objetos estables |
| `useCallback` | Una **función** | Funciones estables para hijos memorizados |

```mermaid
flowchart TD
    A["¿Qué quieres memorizar?"] --> B{¿Un componente?}
    A --> C{¿Un valor calculado?}
    A --> D{¿Una función?}

    B -->|Sí| E["React.memo(Componente)"]
    C -->|Sí| F["useMemo(() => calcular(), [deps])"]
    D -->|Sí| G["useCallback((args) => {}, [deps])"]
```

---

## useReducer

`useReducer` es una alternativa a useState para **estado complejo** con múltiples acciones.

```typescript
import { useReducer } from "react";

// 1. Definir el tipo del estado
interface EstadoCarrito {
  items: Array<{ id: number; nombre: string; precio: number; cantidad: number }>;
  descuento: number;
}

// 2. Definir las acciones con discriminated union
type AccionCarrito =
  | { type: "AGREGAR"; payload: { id: number; nombre: string; precio: number } }
  | { type: "ELIMINAR"; payload: { id: number } }
  | { type: "CAMBIAR_CANTIDAD"; payload: { id: number; cantidad: number } }
  | { type: "APLICAR_DESCUENTO"; payload: { porcentaje: number } }
  | { type: "VACIAR" };

// 3. Crear el reducer (función pura)
const carritoReducer = (estado: EstadoCarrito, accion: AccionCarrito): EstadoCarrito => {
  switch (accion.type) {
    case "AGREGAR": {
      const existente = estado.items.find((i) => i.id === accion.payload.id);
      if (existente) {
        return {
          ...estado,
          items: estado.items.map((i) =>
            i.id === accion.payload.id ? { ...i, cantidad: i.cantidad + 1 } : i
          ),
        };
      }
      return {
        ...estado,
        items: [...estado.items, { ...accion.payload, cantidad: 1 }],
      };
    }
    case "ELIMINAR":
      return {
        ...estado,
        items: estado.items.filter((i) => i.id !== accion.payload.id),
      };
    case "CAMBIAR_CANTIDAD":
      return {
        ...estado,
        items: estado.items.map((i) =>
          i.id === accion.payload.id ? { ...i, cantidad: accion.payload.cantidad } : i
        ),
      };
    case "APLICAR_DESCUENTO":
      return { ...estado, descuento: accion.payload.porcentaje };
    case "VACIAR":
      return { items: [], descuento: 0 };
  }
};

// 4. Usar en el componente
const Carrito = (): JSX.Element => {
  const [estado, dispatch] = useReducer(carritoReducer, {
    items: [],
    descuento: 0,
  });

  const subtotal = estado.items.reduce((acc, i) => acc + i.precio * i.cantidad, 0);
  const total = subtotal * (1 - estado.descuento / 100);

  return (
    <div>
      <h2>Carrito ({estado.items.length} items)</h2>
      {estado.items.map((item) => (
        <div key={item.id}>
          <span>{item.nombre} x{item.cantidad} = ${(item.precio * item.cantidad).toFixed(2)}</span>
          <button onClick={() => dispatch({ type: "ELIMINAR", payload: { id: item.id } })}>
            Eliminar
          </button>
        </div>
      ))}
      <p>Subtotal: ${subtotal.toFixed(2)}</p>
      {estado.descuento > 0 && <p>Descuento: {estado.descuento}%</p>}
      <p>Total: ${total.toFixed(2)}</p>
      <button onClick={() => dispatch({ type: "VACIAR" })}>Vaciar carrito</button>
    </div>
  );
};
```

---

## useState vs useReducer

| Aspecto | `useState` | `useReducer` |
|---|---|---|
| **Complejidad del estado** | Simple (1-2 valores) | Complejo (múltiples acciones) |
| **Transiciones** | Directas | Basadas en acciones |
| **Lógica** | En los handlers | Centralizada en el reducer |
| **Testing** | Testear handlers | Testear reducer (función pura) |
| **Debugging** | Inspeccionar valor | Log de acciones despachadas |
| **Ejemplo** | Toggle, contador, input | Formulario complejo, carrito, CRUD |

```mermaid
flowchart TD
    A{¿Qué tipo de estado?} --> B["Simple: un boolean,<br/>un string, un número"]
    A --> C["Complejo: múltiples acciones,<br/>transiciones dependientes"]

    B --> D["useState"]
    C --> E["useReducer"]

    style D fill:#3498db,color:#fff
    style E fill:#2ecc71,color:#fff
```

---

## ¿Cuándo optimizar?

> **Regla de oro:** No optimices prematuramente. Mide primero.

```typescript
// NO necesitas memo/useMemo/useCallback si:
// 1. El componente es simple y rápido de renderizar
// 2. No hay problemas de rendimiento visibles
// 3. La lista tiene pocos elementos (<100)

// SÍ necesitas optimizar cuando:
// 1. Hay listas largas (>100 elementos) con re-renders frecuentes
// 2. Cálculos costosos que se ejecutan en cada render
// 3. Componentes pesados que se re-renderizan innecesariamente
// 4. El React Profiler muestra renders excesivos
```

### Herramientas para medir rendimiento

1. **React DevTools Profiler**: identifica componentes que se renderizan demasiado.
2. **`console.log` en render**: verificar cuántas veces se ejecuta.
3. **`React.memo` con log**: verificar si las props realmente cambian.
4. **Performance API**: `performance.now()` para medir cálculos.

---

## Ejercicios

### Ejercicio 1: React.memo

Crea una lista de 1000 items. Usa React.memo para que al filtrar, solo los items que cambian se re-rendericen.

### Ejercicio 2: useMemo

Crea un componente que calcule los números primos hasta N. Usa useMemo para que el cálculo costoso solo se re-ejecute cuando N cambie.

### Ejercicio 3: useReducer

Implementa un reducer para un formulario de registro con: campos (nombre, email, password), validación, estado de envío y errores.

### Ejercicio 4: Combinar todo

Crea una tabla de datos con: ordenación por columna, filtro por texto, paginación. Usa useReducer para el estado, useMemo para los datos procesados, y React.memo para las filas.

---

## FAQ

**¿React.memo es igual a useMemo?**
No. `React.memo` memoriza un **componente** completo (evita re-render). `useMemo` memoriza el **resultado** de un cálculo dentro de un componente.

**¿useCallback es necesario?**
Solo si pasas la función como prop a un componente hijo que usa `React.memo`. Si el hijo no está memoizado, useCallback no tiene efecto.

**¿Debo memoizar todo?**
No. La memoización tiene un costo (memoria, comparaciones). Solo memoiza cuando hay un beneficio medible. El React Compiler (futuro) automatizará esto.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "memo previene todos los re-renders" | Solo previene re-renders por cambio de **props del padre**. Estado interno y context siguen causando re-render |
| "useMemo y useCallback son iguales" | `useMemo` memoriza un **valor**; `useCallback` memoriza una **función** |
| "Siempre debo usar useCallback para handlers" | Solo es útil si el handler se pasa a un hijo con `React.memo` |
| "useReducer reemplaza a Redux" | `useReducer` es para estado **local**. Redux/Zustand son para estado **global** |
| "Debo optimizar desde el inicio" | **No**. Mide primero, optimiza después. La optimización prematura complica el código innecesariamente |

---

## Checklist de comprensión

- [ ] Entiendo cuándo y por qué un componente se re-renderiza
- [ ] Puedo usar React.memo para evitar re-renders innecesarios
- [ ] Sé usar useMemo para cálculos costosos
- [ ] Sé usar useCallback para estabilizar funciones pasadas como props
- [ ] Puedo implementar useReducer con estado y acciones tipadas
- [ ] Sé cuándo elegir useState vs useReducer
- [ ] No optimizo prematuramente: mido primero

---

> **Anterior:** [05 - Refs y Portals](./05-refs-portals.md) | **Siguiente:** [07 - Suspense, Lazy y Error Boundaries](./07-suspense-lazy-error.md)
