# 05 - Jotai

## Introducción

Jotai es una librería de gestión de estado atómico para React. Inspirada en Recoil, utiliza el concepto de "atoms" como unidades mínimas de estado. Cada atom es independiente y los componentes solo se re-renderizan cuando cambian los atoms que consumen. Ideal para estado granular y de alta frecuencia de actualización.

---

## Instalación

```bash
npm install jotai
```

---

## Concepto de Atoms

```mermaid
graph TD
    A1["Atom: count (3)"] --> C1[ComponenteA]
    A1 --> C2[ComponenteB]
    A2["Atom: theme ('dark')"] --> C3[ComponenteC]
    A3["Derived Atom: doubleCount (6)"] --> C4[ComponenteD]
    A1 --> A3

    style A1 fill:#9C27B0,color:#fff
    style A2 fill:#9C27B0,color:#fff
    style A3 fill:#FF9800,color:#fff
```

---

## Atoms Primitivos

```typescript
// src/atoms/counterAtoms.ts
import { atom } from 'jotai';

/**
 * atom() crea una unidad mínima de estado.
 * Similar a useState pero global y compartible.
 */
export const countAtom = atom<number>(0);

// Atom con tipo string
export const nameAtom = atom<string>('');

// Atom con tipo complejo
interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user';
}

export const userAtom = atom<User | null>(null);

// Atom con valor inicial
export const themeAtom = atom<'light' | 'dark'>('light');

// Atom con array
export const todosAtom = atom<Todo[]>([]);
```

### Uso en Componentes

```typescript
import { useAtom, useAtomValue, useSetAtom } from 'jotai';
import { countAtom, themeAtom } from '../atoms/counterAtoms';

export function Counter(): JSX.Element {
  // useAtom: lee y escribe (como useState)
  const [count, setCount] = useAtom(countAtom);

  return (
    <div>
      <p>Contador: {count}</p>
      <button onClick={() => setCount((prev) => prev + 1)}>+1</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}

export function CounterDisplay(): JSX.Element {
  // useAtomValue: solo lectura (no causa re-render si solo escribe)
  const count = useAtomValue(countAtom);
  return <p>Valor actual: {count}</p>;
}

export function CounterControls(): JSX.Element {
  // useSetAtom: solo escritura (no causa re-render por lectura)
  const setCount = useSetAtom(countAtom);
  return <button onClick={() => setCount((c) => c + 1)}>Incrementar</button>;
}
```

---

## Derived Atoms (Atoms Derivados)

```typescript
// src/atoms/derivedAtoms.ts
import { atom } from 'jotai';
import { todosAtom } from './todoAtoms';

/**
 * Atom de solo lectura derivado de otro atom.
 * Se recalcula automáticamente cuando el atom fuente cambia.
 */
export const completedTodosAtom = atom((get) => {
  const todos = get(todosAtom); // get() lee el valor de otro atom
  return todos.filter((todo) => todo.completed);
});

export const activeTodosAtom = atom((get) => {
  const todos = get(todosAtom);
  return todos.filter((todo) => !todo.completed);
});

export const todoStatsAtom = atom((get) => {
  const todos = get(todosAtom);
  const completed = get(completedTodosAtom);
  return {
    total: todos.length,
    completed: completed.length,
    active: todos.length - completed.length,
    percentage: todos.length > 0
      ? Math.round((completed.length / todos.length) * 100)
      : 0,
  };
});

// Atom derivado de múltiples fuentes
export const cartTotalAtom = atom((get) => {
  const items = get(cartItemsAtom);
  const discount = get(discountAtom);
  const subtotal = items.reduce((sum, i) => sum + i.price * i.quantity, 0);
  return subtotal * (1 - discount / 100);
});
```

---

## Write-Only y Read-Write Atoms

```typescript
// Atom de escritura personalizada (write-only)
export const addTodoAtom = atom(
  null, // read: null significa que no tiene valor leíble
  (get, set, text: string) => {
    const todos = get(todosAtom);
    set(todosAtom, [
      ...todos,
      { id: Date.now(), text, completed: false },
    ]);
  }
);

// Atom read-write con lógica personalizada
export const toggleTodoAtom = atom(
  null,
  (get, set, id: number) => {
    const todos = get(todosAtom);
    set(
      todosAtom,
      todos.map((t) =>
        t.id === id ? { ...t, completed: !t.completed } : t
      )
    );
  }
);

// Uso
export function TodoApp(): JSX.Element {
  const todos = useAtomValue(todosAtom);
  const addTodo = useSetAtom(addTodoAtom);
  const toggleTodo = useSetAtom(toggleTodoAtom);

  return (
    <div>
      <button onClick={() => addTodo('Nuevo todo')}>Agregar</button>
      {todos.map((todo) => (
        <div key={todo.id} onClick={() => toggleTodo(todo.id)}>
          {todo.completed ? '[x]' : '[ ]'} {todo.text}
        </div>
      ))}
    </div>
  );
}
```

---

## Async Atoms

```typescript
// Atom asíncrono: la función read retorna una Promise
export const userDataAtom = atom(async () => {
  const response = await fetch('/api/user');
  const data: User = await response.json();
  return data;
});

// Atom asíncrono dependiente de otro atom
export const userPostsAtom = atom(async (get) => {
  const user = await get(userDataAtom);
  const response = await fetch(`/api/users/${user.id}/posts`);
  return response.json();
});

// Uso con Suspense
export function UserProfile(): JSX.Element {
  // Los async atoms requieren Suspense
  const user = useAtomValue(userDataAtom);
  return <p>{user.name}</p>;
}

// En el padre
<Suspense fallback={<Spinner />}>
  <UserProfile />
</Suspense>
```

---

## Atom con Persistencia

```typescript
import { atomWithStorage } from 'jotai/utils';

// atomWithStorage persiste automáticamente en localStorage
export const themeAtom = atomWithStorage<'light' | 'dark'>(
  'app-theme', // key en localStorage
  'light'      // valor por defecto
);

export const languageAtom = atomWithStorage<string>(
  'app-language',
  'es'
);

// Con sessionStorage
import { createJSONStorage } from 'jotai/utils';

export const sessionDataAtom = atomWithStorage(
  'session-data',
  {},
  createJSONStorage(() => sessionStorage)
);
```

---

## atomFamily - Atoms Parametrizados

```typescript
import { atomFamily } from 'jotai/utils';

// atomFamily crea una "familia" de atoms indexados por un parámetro
export const todoAtomFamily = atomFamily((id: number) =>
  atom<Todo>({
    id,
    text: '',
    completed: false,
  })
);

// Cada ID tiene su propio atom independiente
export function TodoItem({ id }: { id: number }): JSX.Element {
  const [todo, setTodo] = useAtom(todoAtomFamily(id));

  const toggle = () => {
    setTodo((prev) => ({ ...prev, completed: !prev.completed }));
  };

  return (
    <div onClick={toggle}>
      {todo.completed ? '[x]' : '[ ]'} {todo.text}
    </div>
  );
}
```

---

## Store Complejo: Ejemplo E-commerce

```typescript
// src/atoms/cartAtoms.ts
import { atom } from 'jotai';

interface CartItem {
  id: number;
  name: string;
  price: number;
  quantity: number;
}

// Estado base
export const cartItemsAtom = atom<CartItem[]>([]);
export const discountCodeAtom = atom<string>('');
export const discountPercentAtom = atom<number>(0);

// Derivados
export const cartSubtotalAtom = atom((get) => {
  const items = get(cartItemsAtom);
  return items.reduce((sum, i) => sum + i.price * i.quantity, 0);
});

export const cartTotalAtom = atom((get) => {
  const subtotal = get(cartSubtotalAtom);
  const discount = get(discountPercentAtom);
  return subtotal * (1 - discount / 100);
});

export const cartCountAtom = atom((get) => {
  const items = get(cartItemsAtom);
  return items.reduce((sum, i) => sum + i.quantity, 0);
});

// Acciones
export const addToCartAtom = atom(
  null,
  (get, set, product: Omit<CartItem, 'quantity'>) => {
    const items = get(cartItemsAtom);
    const existing = items.find((i) => i.id === product.id);

    if (existing) {
      set(
        cartItemsAtom,
        items.map((i) =>
          i.id === product.id ? { ...i, quantity: i.quantity + 1 } : i
        )
      );
    } else {
      set(cartItemsAtom, [...items, { ...product, quantity: 1 }]);
    }
  }
);

export const removeFromCartAtom = atom(
  null,
  (get, set, productId: number) => {
    const items = get(cartItemsAtom);
    set(cartItemsAtom, items.filter((i) => i.id !== productId));
  }
);

export const clearCartAtom = atom(null, (_get, set) => {
  set(cartItemsAtom, []);
  set(discountCodeAtom, '');
  set(discountPercentAtom, 0);
});
```

---

## Provider (Opcional)

```typescript
import { Provider } from 'jotai';

// Provider es OPCIONAL en Jotai. Sin él, usa un store global por defecto.
// Útil para:
// - Aislar estado en tests
// - Tener múltiples stores independientes
// - Server-side rendering

export function App(): JSX.Element {
  return (
    <Provider>
      <Router />
    </Provider>
  );
}
```

---

## DevTools

```typescript
import { DevTools } from 'jotai-devtools';
import 'jotai-devtools/styles.css';

export function App(): JSX.Element {
  return (
    <Provider>
      <Router />
      {import.meta.env.DEV && <DevTools />}
    </Provider>
  );
}
```

---

## Tabla de API

| API | Tipo | Propósito |
|-----|------|-----------|
| `atom(value)` | Primitivo | Crear atom con valor inicial |
| `atom(read)` | Derivado | Atom de solo lectura computado |
| `atom(read, write)` | Read-Write | Atom con lógica personalizada |
| `atom(null, write)` | Write-Only | Acción sin valor leíble |
| `useAtom(atom)` | Hook | Leer y escribir |
| `useAtomValue(atom)` | Hook | Solo leer (sin re-render por escritura) |
| `useSetAtom(atom)` | Hook | Solo escribir (sin re-render por lectura) |
| `atomWithStorage` | Util | Persistencia automática |
| `atomFamily` | Util | Atoms parametrizados |

---

## Ejercicios Propuestos

1. **Básico:** Crea atoms para un toggle de tema con persistencia en localStorage
2. **Intermedio:** Implementa un carrito con atoms derivados para subtotal y total
3. **Avanzado:** Crea un sistema de filtros con atomFamily para filtros dinámicos
4. **Experto:** Implementa async atoms con Suspense para un dashboard de datos

## Checklist

- [ ] Crear atoms primitivos tipados
- [ ] Implementar derived atoms para valores computados
- [ ] Usar useAtomValue y useSetAtom para optimizar renders
- [ ] Crear write atoms para acciones
- [ ] Implementar atomWithStorage para persistencia
- [ ] Usar atomFamily para atoms dinámicos
- [ ] Configurar DevTools

## FAQ

**¿Jotai vs Zustand?**
Jotai: estado atómico granular, ideal para muchos valores independientes. Zustand: stores centralizados, ideal para estado agrupado por dominio.

**¿Jotai necesita Provider?**
No obligatoriamente. Sin Provider usa un store global. Provider es útil para tests y SSR.

**¿Cuándo usar derived atoms?**
Siempre que un valor se pueda calcular a partir de otro atom. Evita duplicar estado.

## Enlaces

- [Jotai Docs](https://jotai.org/)
- [Jotai GitHub](https://github.com/pmndrs/jotai)

---
> Siguiente: [06 - Comparativa](./06-comparativa.md)
