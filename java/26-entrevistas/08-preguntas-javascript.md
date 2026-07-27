# 08 - Preguntas de JavaScript para Fullstack Java Developers

## 1. Explica closures con un ejemplo practico

Un **closure** es una funcion que recuerda el scope en el que fue creada, incluso despues de que ese scope haya terminado.

```javascript
// Closure basico
function createCounter(initial = 0) {
  let count = initial; // Variable "encerrada" en el closure
  return {
    increment: () => ++count,
    decrement: () => --count,
    getCount: () => count,
  };
}

const counter = createCounter(10);
counter.increment(); // 11
counter.increment(); // 12
counter.getCount();  // 12
// `count` no es accesible desde fuera (encapsulamiento)

// Uso real: factory de funciones
function createApiClient(baseUrl) {
  return {
    get: (path) => fetch(`${baseUrl}${path}`),
    post: (path, data) => fetch(`${baseUrl}${path}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data),
    }),
  };
}

const api = createApiClient('https://api.example.com');
api.get('/users'); // Recuerda baseUrl
```

## 2. ¿Como funciona el Event Loop?

```
┌───────────────────────────────────────┐
│           Call Stack                    │
│  (ejecuta codigo sincronicamente)      │
└───────────────┬───────────────────────┘
                │
┌───────────────▼───────────────────────┐
│         Microtask Queue                │
│  (Promises, queueMicrotask)            │
│  Se vacía COMPLETAMENTE antes de       │
│  procesar la siguiente macro task      │
└───────────────┬───────────────────────┘
                │
┌───────────────▼───────────────────────┐
│         Macrotask Queue                │
│  (setTimeout, setInterval, I/O)        │
│  Se procesa UNA por ciclo del loop     │
└───────────────────────────────────────┘
```

```javascript
console.log('1'); // Sincrono

setTimeout(() => console.log('2'), 0); // Macrotask

Promise.resolve().then(() => console.log('3')); // Microtask

console.log('4'); // Sincrono

// Output: 1, 4, 3, 2
// Sincrono primero, luego microtasks, luego macrotasks
```

## 3. Explica Promises y async/await

```javascript
// Promise basica
function fetchUser(id) {
  return new Promise((resolve, reject) => {
    fetch(`/api/users/${id}`)
      .then(res => {
        if (!res.ok) reject(new Error(`HTTP ${res.status}`));
        return res.json();
      })
      .then(resolve)
      .catch(reject);
  });
}

// async/await (syntactic sugar sobre Promises)
async function fetchUser(id) {
  const res = await fetch(`/api/users/${id}`);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

// Paralelo vs Secuencial
async function loadDashboard() {
  // MALO - secuencial (lento)
  const user = await fetchUser(1);
  const orders = await fetchOrders(1);
  const stats = await fetchStats(1);

  // BIEN - paralelo
  const [user, orders, stats] = await Promise.all([
    fetchUser(1),
    fetchOrders(1),
    fetchStats(1),
  ]);

  // Promise.allSettled - no falla si una falla
  const results = await Promise.allSettled([
    fetchUser(1),
    fetchOrders(1), // Si falla, las demas siguen
  ]);
  // results[0].status === 'fulfilled' | 'rejected'
}

// Error handling
async function safeFetch(url) {
  try {
    const res = await fetch(url);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return { data: await res.json(), error: null };
  } catch (error) {
    return { data: null, error: error.message };
  }
}
```

## 4. ¿Que es `this` en JavaScript?

```javascript
// `this` depende de COMO se llama la funcion, no donde se define

// 1. Metodo de objeto: this = el objeto
const obj = {
  name: 'Juan',
  greet() { return this.name; } // 'Juan'
};

// 2. Funcion normal: this = undefined (strict) o window (non-strict)
function standalone() { return this; } // undefined en strict mode

// 3. Arrow function: this = del scope padre (lexical this)
const obj2 = {
  name: 'Juan',
  greet: () => this.name, // undefined! Arrow no tiene su propio `this`
  greetCorrect() {
    const inner = () => this.name; // 'Juan' - hereda del metodo
    return inner();
  }
};

// 4. Constructor/Class: this = la nueva instancia
class User {
  constructor(name) {
    this.name = name; // this = nueva instancia
  }
}

// 5. bind/call/apply: this = lo que especifiques
function greet() { return `Hello ${this.name}`; }
greet.call({ name: 'Juan' }); // 'Hello Juan'
```

## 5. Diferencia entre == y ===

```javascript
// == (loose equality) - hace type coercion
1 == '1'      // true (convierte string a number)
0 == false    // true
null == undefined // true
'' == 0       // true

// === (strict equality) - NO hace coercion
1 === '1'     // false
0 === false   // false
null === undefined // false

// REGLA: SIEMPRE usar === (excepto para null checks)
if (value == null) {} // Verifica null Y undefined (unico uso aceptable de ==)
```

## 6. Explica Prototypal Inheritance

```javascript
// Todo objeto tiene un [[Prototype]] (cadena prototipica)
const animal = {
  speak() { return `${this.name} makes a sound`; }
};

const dog = Object.create(animal);
dog.name = 'Rex';
dog.speak(); // 'Rex makes a sound' - busca en la cadena prototipica

// Con clases (syntactic sugar sobre prototipos)
class Animal {
  constructor(name) { this.name = name; }
  speak() { return `${this.name} makes a sound`; }
}

class Dog extends Animal {
  speak() { return `${this.name} barks`; }
}

// Internamente Dog.prototype.__proto__ === Animal.prototype
```

## 7. ¿Que es hoisting?

```javascript
// Las declaraciones se "suben" al inicio del scope

// var se hoistea con valor undefined
console.log(x); // undefined (no error!)
var x = 5;

// let/const se hoistean pero en "Temporal Dead Zone"
console.log(y); // ReferenceError: Cannot access before initialization
let y = 5;

// function declarations se hoistean completamente
greet(); // Funciona!
function greet() { return 'hello'; }

// function expressions NO se hoistean
greet2(); // TypeError: greet2 is not a function
var greet2 = function() { return 'hello'; };
```

## 8. Destructuring, Spread y Rest

```javascript
// Destructuring de objetos
const { name, age, address: { city } = {} } = user;

// Destructuring de arrays
const [first, second, ...rest] = [1, 2, 3, 4, 5];
// first=1, second=2, rest=[3,4,5]

// Spread (expandir)
const newUser = { ...user, name: 'Nuevo' }; // Copia + override
const merged = [...array1, ...array2];       // Concatenar arrays

// Rest (recoger)
function sum(...numbers) { // Recoge todos los argumentos
  return numbers.reduce((acc, n) => acc + n, 0);
}

// Uso real en React
function Button({ children, variant = 'primary', ...props }) {
  return <button className={variant} {...props}>{children}</button>;
}
```

## 9. Map, Filter, Reduce

```javascript
const orders = [
  { id: 1, total: 100, status: 'completed' },
  { id: 2, total: 50, status: 'pending' },
  { id: 3, total: 200, status: 'completed' },
];

// map: transformar cada elemento
const totals = orders.map(o => o.total); // [100, 50, 200]

// filter: filtrar elementos
const completed = orders.filter(o => o.status === 'completed');

// reduce: acumular en un solo valor
const sum = orders.reduce((acc, o) => acc + o.total, 0); // 350

// Encadenados (como Streams en Java)
const completedTotal = orders
  .filter(o => o.status === 'completed')
  .map(o => o.total)
  .reduce((acc, t) => acc + t, 0); // 300

// Equivalente en Java:
// orders.stream()
//   .filter(o -> o.getStatus().equals("completed"))
//   .mapToDouble(Order::getTotal)
//   .sum();
```

## 10. Modules (ESM vs CommonJS)

```javascript
// ESM (ES Modules) - Estandar moderno (React, Next.js)
export const API_URL = 'https://api.example.com';
export function fetchUsers() { /* ... */ }
export default class UserService { /* ... */ }

import UserService, { API_URL, fetchUsers } from './user-service.js';

// CommonJS - Node.js legacy
const express = require('express');
module.exports = { fetchUsers };

// Diferencias clave:
// ESM: import/export, estatico (tree-shaking), async
// CJS: require/module.exports, dinamico, sincrono
```

## 11. ¿Que es Optional Chaining y Nullish Coalescing?

```javascript
// Optional Chaining (?.) - equivalente a Java Optional
const city = user?.address?.city; // undefined si algo es null/undefined
const first = users?.[0]?.name;   // Arrays
const result = obj?.method?.();   // Metodos

// Nullish Coalescing (??) - solo null/undefined (no 0, no '')
const port = config.port ?? 3000;  // 3000 solo si port es null/undefined
const name = user.name ?? 'Anonymous';

// vs || que trata 0, '', false como falsy
const count = response.count || 10; // 10 si count es 0! (bug)
const count = response.count ?? 10; // 10 solo si count es null/undefined
```

## 12. TypeScript basico para Java devs

```typescript
// Tipos basicos (similar a Java)
let name: string = 'Juan';
let age: number = 30;
let active: boolean = true;
let items: string[] = ['a', 'b'];
let tuple: [string, number] = ['age', 30];

// Interfaces (similar a Java pero sin implementacion)
interface User {
  id: number;
  name: string;
  email?: string; // Opcional
  readonly createdAt: Date; // Inmutable
}

// Types (no existe en Java)
type Status = 'active' | 'inactive' | 'banned'; // Union type
type Response<T> = { data: T; error: null } | { data: null; error: string };

// Generics (muy similar a Java)
function find<T>(items: T[], predicate: (item: T) => boolean): T | undefined {
  return items.find(predicate);
}

// Utility Types
type Partial<T>   // Todas las props opcionales
type Required<T>  // Todas requeridas
type Pick<T, K>   // Solo las keys K
type Omit<T, K>   // Todo excepto keys K
type Record<K, V> // Mapa de K a V
```

## 13. ¿Diferencia entre var, let y const?

| Aspecto | var | let | const |
|---------|-----|-----|-------|
| Scope | Function | Block | Block |
| Hoisting | Si (undefined) | Si (TDZ) | Si (TDZ) |
| Re-declaracion | Si | No | No |
| Re-asignacion | Si | Si | No |
| **Uso moderno** | Nunca | Cuando necesitas reasignar | Default (siempre) |

## 14. ¿Que es el DOM y como interactuas con el en React?

En React **no** manipulas el DOM directamente. React usa un Virtual DOM:

1. State cambia
2. React crea nuevo Virtual DOM tree
3. Compara con el anterior (diffing/reconciliation)
4. Aplica solo los cambios minimos al DOM real

**Excepciones (useRef):**
```javascript
function VideoPlayer() {
  const videoRef = useRef(null);

  const play = () => videoRef.current?.play(); // Acceso directo al DOM

  return <video ref={videoRef} src="..." />;
}
```

## 15. Event Delegation y Event Bubbling

```javascript
// Bubbling: el evento sube del hijo al padre
// Delegation: poner un solo listener en el padre

// En vanilla JS
document.getElementById('list').addEventListener('click', (e) => {
  if (e.target.matches('li')) {
    console.log('Clicked:', e.target.textContent);
  }
});

// En React es automatico - React usa event delegation en el root
function TodoList({ items }) {
  const handleClick = (id) => { /* ... */ };
  return (
    <ul>
      {items.map(item => (
        <li key={item.id} onClick={() => handleClick(item.id)}>
          {item.text}
        </li>
      ))}
    </ul>
  );
}
```

## Comparacion Java vs JavaScript

| Concepto | Java | JavaScript |
|----------|------|-----------|
| Tipado | Estatico fuerte | Dinamico debil (TS = estatico) |
| Herencia | Clases (single) | Prototipos (multiple via mixins) |
| Concurrencia | Threads | Event Loop (single-threaded) |
| Null safety | Optional | Optional chaining (?.) |
| Inmutabilidad | record, final | const, Object.freeze, spread |
| Streams | Stream API | Array methods (map/filter/reduce) |
| Lambdas | `(x) -> x * 2` | `(x) => x * 2` |
| Async | CompletableFuture | Promise / async-await |
| Modulos | packages + modules (Java 9) | ESM import/export |
