# 04 - Preguntas de Entrevista: JavaScript Core

## Closures

### 1. ¿Qué es un closure?
Un closure es una función que recuerda las variables del scope donde fue creada, incluso después de que ese scope haya terminado de ejecutarse.

```typescript
function createCounter() {
  let count = 0; // Variable "cerrada" por el closure
  return {
    increment: () => ++count,
    getCount: () => count,
  };
}

const counter = createCounter();
counter.increment(); // 1
counter.increment(); // 2
counter.getCount();  // 2
// count no es accesible desde fuera
```

### 2. ¿Cuál es un error común con closures en loops?

```typescript
// BUG: todas las funciones capturan la misma variable i
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100); // 3, 3, 3
}

// FIX 1: usar let (block scope)
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100); // 0, 1, 2
}

// FIX 2: IIFE
for (var i = 0; i < 3; i++) {
  ((j) => setTimeout(() => console.log(j), 100))(i); // 0, 1, 2
}
```

### 3. ¿Cómo se usan closures en React?
Cada render crea un nuevo closure. Los event handlers y effects capturan los valores del render en que fueron creados. Esto es por diseño y es lo que hace `useState` predecible.

```typescript
function Counter() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    // Este closure captura el count del render actual
    setTimeout(() => alert(count), 3000);
  };

  return <button onClick={handleClick}>{count}</button>;
}
```

### 4. ¿Qué es una IIFE?
Immediately Invoked Function Expression. Una función que se ejecuta inmediatamente al definirse. Se usaba para crear scope privado antes de `let/const` y módulos ES.

```typescript
const module = (() => {
  const private = "secreto";
  return { getPrivate: () => private };
})();
```

### 5. ¿Cómo se implementa el patrón Module con closures?

```typescript
function createStore<T>(initialState: T) {
  let state = initialState;
  const listeners: Set<() => void> = new Set();

  return {
    getState: () => state,
    setState: (newState: Partial<T>) => {
      state = { ...state, ...newState };
      listeners.forEach((fn) => fn());
    },
    subscribe: (fn: () => void) => {
      listeners.add(fn);
      return () => listeners.delete(fn);
    },
  };
}
```

---

## Event Loop

### 6. ¿Qué es el Event Loop?
Es el mecanismo que permite a JavaScript (single-threaded) manejar operaciones asíncronas. Revisa la cola de tareas (macrotasks) y microtasks, ejecutándolas cuando el call stack está vacío.

```mermaid
graph LR
    CS[Call Stack] --> EL{Event Loop}
    EL --> MQ[Microtask Queue<br/>Promises, queueMicrotask]
    EL --> TQ[Task Queue<br/>setTimeout, setInterval]
    EL --> RAF[rAF Queue<br/>requestAnimationFrame]

    style CS fill:#e74c3c,color:#fff
    style MQ fill:#2ecc71,color:#fff
    style TQ fill:#f39c12,color:#fff
```

### 7. ¿Cuál es la diferencia entre macrotasks y microtasks?

| Macrotasks | Microtasks |
|-----------|------------|
| setTimeout, setInterval | Promise.then/catch/finally |
| setImmediate (Node.js) | queueMicrotask |
| I/O operations | MutationObserver |
| requestAnimationFrame | process.nextTick (Node.js) |

**Orden**: Después de cada macrotask, se ejecutan TODAS las microtasks pendientes antes de la siguiente macrotask.

### 8. ¿Qué imprime este código y por qué?

```typescript
console.log("1");

setTimeout(() => console.log("2"), 0);

Promise.resolve().then(() => console.log("3"));

console.log("4");

// Output: 1, 4, 3, 2
// 1 y 4: síncronos (call stack)
// 3: microtask (promise) - se ejecuta antes del setTimeout
// 2: macrotask (setTimeout) - se ejecuta al final
```

### 9. ¿Qué es el "starvation" del event loop?
Cuando microtasks generan más microtasks infinitamente, las macrotasks nunca se ejecutan. El event loop se queda procesando microtasks y la UI se congela.

### 10. ¿Cómo evitas bloquear el hilo principal?
- Web Workers para cálculos pesados.
- `requestAnimationFrame` para animaciones.
- Dividir trabajo pesado en chunks con `setTimeout` o `requestIdleCallback`.
- En React: `useTransition` para actualizaciones no urgentes.

---

## Prototypes y herencia

### 11. ¿Qué es la cadena de prototipos?
Cada objeto en JavaScript tiene un prototipo (`__proto__`). Cuando accedes a una propiedad que no existe en el objeto, JavaScript busca en su prototipo, luego en el prototipo del prototipo, hasta llegar a `null`.

```typescript
const animal = { speak() { return "..."; } };
const dog = Object.create(animal);
dog.bark = () => "Woof!";

dog.bark();  // "Woof!" (propio)
dog.speak(); // "..." (del prototipo)
```

### 12. ¿Cuál es la diferencia entre `__proto__` y `prototype`?
`prototype` es una propiedad de funciones constructoras que define el prototipo de las instancias. `__proto__` es la referencia al prototipo del objeto (el enlace en la cadena).

```typescript
function Person(name: string) { this.name = name; }
Person.prototype.greet = function() { return `Hola, ${this.name}`; };

const p = new Person("Alice");
p.__proto__ === Person.prototype; // true
```

### 13. ¿Cómo funciona `class` en JavaScript?
`class` es azúcar sintáctica sobre prototipos. Internamente usa la misma cadena de prototipos. `extends` configura la cadena prototípica. `super` llama al constructor padre.

### 14. ¿Qué es `Object.create()` vs `new`?
`Object.create(proto)` crea un objeto con `proto` como prototipo, sin ejecutar un constructor. `new Constructor()` crea un objeto, ejecuta el constructor y establece el prototipo.

### 15. ¿Por qué React no usa herencia?
React favorece composición sobre herencia. Los componentes se componen (children, hooks, render props) en vez de heredar comportamiento. La herencia crea acoplamiento rígido; la composición es más flexible.

---

## Promises y async/await

### 16. ¿Qué es una Promise?
Un objeto que representa el resultado futuro de una operación asíncrona. Puede estar en tres estados: pending, fulfilled (resolved) o rejected.

### 17. ¿Cuál es la diferencia entre `Promise.all`, `Promise.allSettled`, `Promise.race` y `Promise.any`?

| Método | Resuelve cuando | Rechaza cuando |
|--------|----------------|----------------|
| `Promise.all` | Todas resuelven | Cualquiera rechaza |
| `Promise.allSettled` | Todas terminan (resolve o reject) | Nunca |
| `Promise.race` | La primera termina (resolve o reject) | La primera rechaza |
| `Promise.any` | Cualquiera resuelve | Todas rechazan |

```typescript
// Cargar datos en paralelo (falla si alguno falla)
const [users, products] = await Promise.all([
  fetchUsers(),
  fetchProducts(),
]);

// Cargar datos en paralelo (no falla)
const results = await Promise.allSettled([
  fetchUsers(),
  fetchProducts(),
]);
// results[0].status === "fulfilled" | "rejected"
```

### 18. ¿Cómo manejas errores en async/await?

```typescript
// try/catch
async function loadData() {
  try {
    const data = await fetchData();
    return { data, error: null };
  } catch (error) {
    return { data: null, error: error instanceof Error ? error.message : "Unknown" };
  }
}

// Wrapper pattern
async function safeAsync<T>(promise: Promise<T>): Promise<[T, null] | [null, Error]> {
  try {
    const data = await promise;
    return [data, null];
  } catch (error) {
    return [null, error instanceof Error ? error : new Error(String(error))];
  }
}

const [data, error] = await safeAsync(fetchUsers());
if (error) { /* handle */ }
```

### 19. ¿Qué es un "unhandled promise rejection"?
Una Promise rechazada sin `.catch()` ni try/catch. En Node.js moderno causa la terminación del proceso. Siempre manejar rechazos.

### 20. ¿Cómo se cancela un fetch en JavaScript?

```typescript
const controller = new AbortController();

fetch(url, { signal: controller.signal })
  .then((res) => res.json())
  .catch((err) => {
    if (err.name === "AbortError") console.log("Cancelado");
  });

// Cancelar
controller.abort();
```

---

## Scope y hoisting

### 21. ¿Cuál es la diferencia entre `var`, `let` y `const`?

| Característica | var | let | const |
|---------------|-----|-----|-------|
| Scope | Función | Bloque | Bloque |
| Hoisting | Sí (undefined) | Sí (TDZ) | Sí (TDZ) |
| Re-declaración | Sí | No | No |
| Re-asignación | Sí | Sí | No |

### 22. ¿Qué es la Temporal Dead Zone (TDZ)?
El período entre el inicio del bloque y la declaración de una variable `let/const`. Acceder a la variable en la TDZ lanza un `ReferenceError`.

```typescript
console.log(x); // ReferenceError (TDZ)
let x = 5;
```

### 23. ¿Qué es hoisting?
JavaScript mueve las declaraciones al inicio de su scope durante la compilación. Las funciones se hoistean completas; las variables `var` se hoistean como `undefined`; `let/const` se hoistean pero en TDZ.

---

## `this`

### 24. ¿Cómo funciona `this` en JavaScript?
`this` depende de cómo se llama la función:
- **Método de objeto**: `this` = el objeto.
- **Función regular**: `this` = `window` (o `undefined` en strict mode).
- **Arrow function**: `this` = heredado del scope padre (lexical this).
- **`new`**: `this` = el nuevo objeto.
- **`call/apply/bind`**: `this` = el primer argumento.

### 25. ¿Por qué las arrow functions no tienen su propio `this`?
Por diseño. Las arrow functions capturan el `this` del scope que las contiene (lexical this). Esto las hace ideales para callbacks y event handlers donde quieres mantener el contexto.

```typescript
class Timer {
  seconds = 0;
  start() {
    // Arrow function: this = la instancia de Timer
    setInterval(() => {
      this.seconds++;
    }, 1000);
  }
}
```

### 26. ¿Cuál es la diferencia entre `call`, `apply` y `bind`?
- `call(thisArg, arg1, arg2)`: invoca con argumentos individuales.
- `apply(thisArg, [args])`: invoca con array de argumentos.
- `bind(thisArg, arg1)`: retorna nueva función con `this` fijado (no invoca).

---

## Tipos y coerción

### 27. ¿Cuáles son los tipos primitivos en JavaScript?
`string`, `number`, `bigint`, `boolean`, `undefined`, `null`, `symbol`. Todo lo demás es un objeto.

### 28. ¿Qué es la coerción de tipos?
La conversión automática de un tipo a otro. Puede ser explícita (`Number("5")`) o implícita (`"5" + 1`). Las reglas de coerción implícita son una fuente común de bugs.

```typescript
"5" + 1    // "51" (string concatenation)
"5" - 1    // 4 (number subtraction)
true + 1   // 2
null + 1   // 1
[] + []    // "" (empty string)
{} + []    // 0
```

### 29. ¿Qué es `NaN`?
"Not a Number". Resultado de operaciones numéricas inválidas. Es el único valor que no es igual a sí mismo (`NaN !== NaN`). Usar `Number.isNaN()` para verificar (no `isNaN()` global que tiene coerción).

### 30. ¿Cuál es la diferencia entre `null` y `undefined`?
`undefined`: variable declarada pero no asignada. `null`: ausencia intencional de valor. `typeof undefined === "undefined"`, `typeof null === "object"` (bug histórico).

---

## ES6+ Features

### 31. ¿Qué es destructuring?
Extraer valores de arrays/objetos en variables.

```typescript
const { name, age = 25 } = user;           // Objetos
const [first, ...rest] = items;             // Arrays
const { data: { users } } = response;      // Anidado
```

### 32. ¿Qué es optional chaining y nullish coalescing?

```typescript
// Optional chaining (?.)
const city = user?.address?.city;  // undefined si alguno es null/undefined

// Nullish coalescing (??)
const name = user.name ?? "Anónimo";  // Solo si es null o undefined
// vs OR (||) que también aplica para "", 0, false
const name2 = user.name || "Anónimo";  // También para "", 0, false
```

### 33. ¿Qué son los módulos ES (ESM)?
El sistema de módulos estándar de JavaScript. Usa `import/export` (estático, analizable en build time). A diferencia de CommonJS (`require/module.exports`), permite tree shaking.

### 34. ¿Qué es un Proxy?
Un objeto que envuelve otro y permite interceptar operaciones fundamentales (get, set, delete, etc.). Es la base de reactividad en Vue 3 y Valtio.

```typescript
const handler: ProxyHandler<Record<string, unknown>> = {
  get(target, prop) {
    console.log(`Accediendo a ${String(prop)}`);
    return Reflect.get(target, prop);
  },
  set(target, prop, value) {
    console.log(`Modificando ${String(prop)} = ${value}`);
    return Reflect.set(target, prop, value);
  },
};

const obj = new Proxy({}, handler);
obj.name = "Alice"; // "Modificando name = Alice"
```

### 35. ¿Qué es un Generator?
Una función que puede pausar y reanudar su ejecución. Usa `function*` y `yield`. Retorna un iterator. Se usa en Redux-Saga y para crear iteradores personalizados.

```typescript
function* range(start: number, end: number) {
  for (let i = start; i <= end; i++) {
    yield i;
  }
}

for (const num of range(1, 5)) {
  console.log(num); // 1, 2, 3, 4, 5
}
```

---

## Estructuras de datos

### 36. ¿Cuál es la diferencia entre Map y Object?
`Map` permite cualquier tipo como key (objetos, funciones), mantiene orden de inserción, tiene `.size`, y es iterable. `Object` solo permite strings/symbols como keys.

### 37. ¿Cuándo usar Set?
Cuando necesitas una colección de valores únicos. `Set.has()` es O(1) vs `Array.includes()` que es O(n).

```typescript
const unique = [...new Set([1, 2, 2, 3, 3])]; // [1, 2, 3]
```

### 38. ¿Qué es WeakMap y WeakRef?
`WeakMap` tiene keys que son referencias débiles (el garbage collector puede recolectarlas). No previene la recolección de basura de sus keys. Útil para cachés y metadata asociada a objetos sin causar memory leaks.

---

## Funcional

### 39. ¿Qué son las funciones puras?
Funciones que dado el mismo input siempre retornan el mismo output y no tienen side effects. Los componentes de React deberían ser funciones puras del estado a la UI.

### 40. ¿Qué es inmutabilidad y por qué importa en React?
No modificar datos existentes, sino crear copias nuevas. React depende de la comparación de referencias para detectar cambios. Si mutas un objeto, React no detecta el cambio.

```typescript
// MAL: mutación
state.items.push(newItem);

// BIEN: inmutable
const newItems = [...state.items, newItem];
```

### 41. ¿Qué son `map`, `filter` y `reduce`?

```typescript
// map: transforma cada elemento
const doubled = [1, 2, 3].map((n) => n * 2); // [2, 4, 6]

// filter: selecciona elementos
const evens = [1, 2, 3, 4].filter((n) => n % 2 === 0); // [2, 4]

// reduce: acumula a un solo valor
const sum = [1, 2, 3].reduce((acc, n) => acc + n, 0); // 6
```

### 42. ¿Qué es currying?
Transformar una función de múltiples argumentos en una secuencia de funciones de un argumento.

```typescript
const multiply = (a: number) => (b: number) => a * b;
const double = multiply(2);
double(5); // 10
```

### 43. ¿Qué es composición de funciones?

```typescript
const compose = <T>(...fns: Array<(arg: T) => T>) =>
  (value: T) => fns.reduceRight((acc, fn) => fn(acc), value);

const processName = compose(
  (s: string) => s.trim(),
  (s: string) => s.toLowerCase(),
  (s: string) => s.replace(/\s+/g, "-")
);

processName("  Hello World  "); // "hello-world"
```

### 44. ¿Qué es memoización en JavaScript puro?

```typescript
function memoize<Args extends unknown[], R>(fn: (...args: Args) => R) {
  const cache = new Map<string, R>();
  return (...args: Args): R => {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key)!;
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}

const expensiveCalc = memoize((n: number) => {
  console.log("Calculando...");
  return n * n;
});

expensiveCalc(5); // "Calculando..." → 25
expensiveCalc(5); // 25 (desde cache)
```

---

## Ejercicios de código frecuentes

1. **Debounce**: Implementa una función `debounce(fn, delay)`.
2. **Throttle**: Implementa `throttle(fn, limit)`.
3. **Deep clone**: Implementa `deepClone(obj)` (sin `structuredClone`).
4. **Flatten**: Implementa `flatten([1, [2, [3, [4]]]])` → `[1, 2, 3, 4]`.
5. **Promise.all**: Reimplementa `Promise.all` desde cero.
6. **Event Emitter**: Implementa un EventEmitter con `on`, `off`, y `emit`.
7. **Curry**: Implementa una función `curry` genérica.
8. **Memoize**: Implementa `memoize` con soporte para TTL (expiración).

---

## FAQ

**¿Necesito saber prototipos si uso TypeScript y clases?**
Sí. Las clases son azúcar sintáctica sobre prototipos. Entenderlos ayuda a debuggear herencia, `instanceof`, y problemas con `this`.

**¿Closures causan memory leaks?**
Pueden, si mantienen referencias a objetos grandes innecesariamente. Pero en la mayoría de los casos el garbage collector maneja esto bien. En React, los cleanup de useEffect previenen la mayoría de leaks.

**¿Qué debo priorizar estudiar para una entrevista JS?**
Closures, event loop, promises/async-await, y `this`. Son los temas que más separan candidatos. Prototipos y coerción se preguntan menos pero demuestran profundidad.

---

> Volver al [README.md](./README.md)
