# 02 - Funciones en JavaScript moderno

## Tabla de contenidos

1. [Introducción](#introducción)
2. [Declaración de funciones vs expresiones](#declaración-de-funciones-vs-expresiones)
3. [Arrow functions](#arrow-functions)
4. [Parámetros por defecto](#parámetros-por-defecto)
5. [Closures](#closures)
6. [Hoisting](#hoisting)
7. [Funciones de orden superior (Higher-Order Functions)](#funciones-de-orden-superior)
8. [Callbacks](#callbacks)
9. [IIFE (Immediately Invoked Function Expressions)](#iife)
10. [El contexto `this`](#el-contexto-this)
11. [Ejercicios](#ejercicios)
12. [FAQ](#faq)
13. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

Las funciones son el pilar de JavaScript y, por extensión, de React. En React moderno, los **componentes son funciones**, los **hooks son funciones**, los **event handlers son funciones** y las **utilidades son funciones**. Dominar las funciones de JavaScript moderno es absolutamente imprescindible.

---

## Declaración de funciones vs expresiones

### Function declaration

```typescript
// Declaración de función: se eleva (hoisted) al inicio del scope
function sumar(a: number, b: number): number {
  return a + b;
}

// Puedes llamarla ANTES de declararla gracias al hoisting
console.log(sumar(2, 3)); // 5
```

### Function expression

```typescript
// Expresión de función: asignada a una variable, NO se eleva
const restar = function (a: number, b: number): number {
  return a - b;
};

// NO puedes llamarla antes de la declaración
// restar(5, 3); // Error si está antes de esta línea
```

### Named function expression

```typescript
// Expresión de función con nombre (útil para debugging y recursión)
const factorial = function calcularFactorial(n: number): number {
  if (n <= 1) return 1;
  return n * calcularFactorial(n - 1); // Puede llamarse a sí misma por su nombre
};

console.log(factorial(5)); // 120
// calcularFactorial(5); // Error: el nombre solo es accesible dentro de la función
```

---

## Arrow functions

Las **arrow functions** (funciones flecha) son la sintaxis preferida en React moderno. Son más concisas y tienen un comportamiento diferente con `this`.

### Sintaxis

```typescript
// Sintaxis completa
const sumar = (a: number, b: number): number => {
  return a + b;
};

// Retorno implícito (sin llaves ni return)
// Solo cuando el cuerpo es UNA sola expresión
const multiplicar = (a: number, b: number): number => a * b;

// Un solo parámetro: los paréntesis son opcionales (pero en TS se requieren por el tipo)
const doble = (n: number): number => n * 2;

// Sin parámetros: paréntesis vacíos obligatorios
const saludar = (): string => "Hola";

// Retornar un objeto literal: envolver en paréntesis
const crearUsuario = (nombre: string): { nombre: string; activo: boolean } =>
  ({ nombre, activo: true });
// Sin los paréntesis, las llaves se interpretan como bloque de código
```

### Comparación de sintaxis

| Tipo | Sintaxis | Hoisting | `this` |
|---|---|---|---|
| Declaration | `function nombre() {}` | Sí | Dinámico |
| Expression | `const nombre = function() {}` | No | Dinámico |
| Arrow | `const nombre = () => {}` | No | Léxico (hereda del padre) |

### Arrow functions en React

```typescript
import { useState } from "react";

// 1. Componentes (siempre arrow functions en estilo moderno)
const Contador = (): JSX.Element => {
  const [count, setCount] = useState(0);

  // 2. Event handlers
  const handleClick = (): void => {
    setCount((prev) => prev + 1);
  };

  // 3. Callbacks inline (en .map, .filter, etc.)
  const numeros = [1, 2, 3, 4, 5];
  const dobles = numeros.map((n) => n * 2);

  // 4. Funciones auxiliares
  const formatearNumero = (n: number): string => {
    return n.toLocaleString("es-ES");
  };

  return (
    <div>
      <p>Contador: {formatearNumero(count)}</p>
      <button onClick={handleClick}>Incrementar</button>
      {/* 5. Arrow function inline como handler (evitar si es costoso) */}
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
};
```

### Cuándo NO usar arrow functions inline en JSX

```typescript
// PROBLEMA: cada render crea una nueva función → posible re-render innecesario de hijos
const ListaItems = ({ items }: { items: string[] }): JSX.Element => {
  // EVITAR: arrow function inline en .map con lógica compleja
  return (
    <ul>
      {items.map((item) => (
        <li key={item}>
          {/* Esta función se recrea en CADA render */}
          <button onClick={() => handleEliminar(item)}>Eliminar</button>
        </li>
      ))}
    </ul>
  );
};

// MEJOR: definir el handler fuera del JSX
const ListaItemsMejor = ({ items }: { items: string[] }): JSX.Element => {
  const handleEliminar = (item: string): void => {
    console.log(`Eliminando ${item}`);
  };

  return (
    <ul>
      {items.map((item) => (
        <li key={item}>
          <button onClick={() => handleEliminar(item)}>Eliminar</button>
        </li>
      ))}
    </ul>
  );
};
```

---

## Parámetros por defecto

```typescript
// Parámetros con valores por defecto
const crearConfig = (
  tema: string = "claro",
  idioma: string = "es",
  notificaciones: boolean = true
): { tema: string; idioma: string; notificaciones: boolean } => {
  return { tema, idioma, notificaciones };
};

crearConfig();                    // { tema: "claro", idioma: "es", notificaciones: true }
crearConfig("oscuro");            // { tema: "oscuro", idioma: "es", notificaciones: true }
crearConfig("oscuro", "en", false); // { tema: "oscuro", idioma: "en", notificaciones: false }

// En React: props con valores por defecto via destructuring
interface CardProps {
  titulo: string;
  variante?: "primaria" | "secundaria";
  elevacion?: number;
}

const Card = ({
  titulo,
  variante = "primaria",     // Valor por defecto en destructuring
  elevacion = 1,
}: CardProps): JSX.Element => {
  return (
    <div className={`card card-${variante} elevacion-${elevacion}`}>
      <h2>{titulo}</h2>
    </div>
  );
};
```

---

## Closures

Un **closure** (cierre) es una función que "recuerda" las variables del scope en el que fue creada, incluso después de que ese scope haya terminado su ejecución.

### Concepto fundamental

```typescript
// La función interna "recuerda" la variable del scope externo
const crearContador = (): (() => number) => {
  let cuenta = 0; // Variable del scope externo

  // Esta función "cierra sobre" la variable 'cuenta'
  return (): number => {
    cuenta++;
    return cuenta;
  };
};

const contador = crearContador();
console.log(contador()); // 1
console.log(contador()); // 2
console.log(contador()); // 3
// La variable 'cuenta' persiste entre llamadas gracias al closure
```

### Diagrama de closures

```mermaid
flowchart TD
    A["crearContador()"] --> B["Scope externo<br/>let cuenta = 0"]
    B --> C["Retorna función interna"]
    C --> D["La función interna<br/>'cierra sobre' cuenta"]
    D --> E["Cada llamada accede<br/>al MISMO 'cuenta'"]

    style B fill:#3498db,color:#fff
    style D fill:#2ecc71,color:#fff
```

### Closures en React

Los closures son la base de cómo funcionan los **hooks** en React.

```typescript
import { useState, useEffect } from "react";

const EjemploClosure = (): JSX.Element => {
  const [count, setCount] = useState(0);

  // Este efecto "cierra sobre" el valor de count
  useEffect(() => {
    // CUIDADO: este interval siempre ve el valor de count
    // del render en que se creó
    const interval = setInterval(() => {
      console.log(`Count es: ${count}`); // Closure sobre count
    }, 1000);

    return () => clearInterval(interval);
  }, [count]); // Se re-crea cuando count cambia

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
    </div>
  );
};
```

### Stale closure (closure obsoleto) — Error común

```typescript
const ContadorConBug = (): JSX.Element => {
  const [count, setCount] = useState(0);

  // BUG: stale closure
  // El handler "cierra sobre" el count del primer render (0)
  const handleClickMal = (): void => {
    // Si se hace click rápido 3 veces, count pasa de 0 a 1 (no a 3)
    setCount(count + 1); // count siempre es 0 aquí
    setCount(count + 1); // count sigue siendo 0
    setCount(count + 1); // count sigue siendo 0
  };

  // CORRECTO: usar la forma funcional de setState
  const handleClickBien = (): void => {
    // prev siempre es el valor más reciente del estado
    setCount((prev) => prev + 1); // 0 → 1
    setCount((prev) => prev + 1); // 1 → 2
    setCount((prev) => prev + 1); // 2 → 3
  };

  return (
    <div>
      <p>{count}</p>
      <button onClick={handleClickBien}>+3</button>
    </div>
  );
};
```

### Factory functions con closures

```typescript
// Patrón: función que crea funciones especializadas
const crearMultiplicador = (factor: number) => {
  return (numero: number): number => numero * factor;
};

const doble = crearMultiplicador(2);
const triple = crearMultiplicador(3);

console.log(doble(5));  // 10
console.log(triple(5)); // 15

// Uso práctico: crear event handlers parametrizados
const crearHandler = (seccion: string) => {
  return (): void => {
    console.log(`Navegando a ${seccion}`);
    // logAnalytics("navegacion", seccion);
  };
};

const irAInicio = crearHandler("inicio");
const irAPerfil = crearHandler("perfil");
```

---

## Hoisting

El **hoisting** (elevación) es el mecanismo de JavaScript por el cual las declaraciones de funciones y variables se "mueven" al inicio de su scope durante la compilación.

```mermaid
flowchart TD
    A[Código escrito] --> B{¿Qué tipo de declaración?}
    B -->|function declaration| C["Se eleva completa<br/>(nombre + cuerpo)"]
    B -->|var| D["Se eleva solo el nombre<br/>(valor = undefined)"]
    B -->|let / const| E["Se eleva pero en TDZ<br/>(no accesible)"]
    B -->|arrow / expression| F["NO se eleva<br/>(sigue las reglas de let/const)"]

    style C fill:#2ecc71,color:#fff
    style D fill:#f39c12,color:#fff
    style E fill:#e74c3c,color:#fff
    style F fill:#e74c3c,color:#fff
```

```typescript
// Function declarations: hoisting completo
console.log(sumar(2, 3)); // 5 — funciona porque se eleva
function sumar(a: number, b: number): number {
  return a + b;
}

// Function expressions y arrow functions: NO hay hoisting
// console.log(restar(5, 3)); // ReferenceError
const restar = (a: number, b: number): number => a - b;

// var: se eleva pero con valor undefined
console.log(x); // undefined (no error, pero tampoco el valor esperado)
var x = 10;

// let/const: TDZ (Temporal Dead Zone) — error si accedes antes
// console.log(y); // ReferenceError: Cannot access 'y' before initialization
let y = 10;
```

---

## Funciones de orden superior

Una **función de orden superior** (Higher-Order Function, HOF) es una función que:
1. Recibe otra función como argumento, o
2. Retorna una función.

```typescript
// 1. Recibe una función como argumento
const ejecutarOperacion = (
  a: number,
  b: number,
  operacion: (x: number, y: number) => number
): number => {
  return operacion(a, b);
};

const resultado1 = ejecutarOperacion(10, 5, (a, b) => a + b); // 15
const resultado2 = ejecutarOperacion(10, 5, (a, b) => a * b); // 50

// 2. Retorna una función (factory pattern)
const crearSaludo = (saludo: string) => {
  return (nombre: string): string => `${saludo}, ${nombre}!`;
};

const saludarES = crearSaludo("Hola");
const saludarEN = crearSaludo("Hello");

console.log(saludarES("Ana"));  // "Hola, Ana!"
console.log(saludarEN("John")); // "Hello, John!"
```

### HOF en React

```typescript
// Los hooks personalizados son esencialmente HOFs
// useEffect recibe una función
// .map() recibe una función
// event handlers son funciones pasadas como props

// Ejemplo: componente wrapper (patrón HOF)
const conLogger = <P extends object>(
  Componente: React.ComponentType<P>,
  nombre: string
) => {
  return (props: P): JSX.Element => {
    console.log(`[${nombre}] renderizado con props:`, props);
    return <Componente {...props} />;
  };
};

// Uso:
// const BotonConLog = conLogger(Boton, "Boton");
```

---

## Callbacks

Un **callback** es una función pasada como argumento a otra función para ser ejecutada más tarde.

```typescript
// Callback síncrono
const procesarArray = (
  numeros: number[],
  callback: (n: number) => number
): number[] => {
  return numeros.map(callback);
};

const dobles = procesarArray([1, 2, 3], (n) => n * 2);
console.log(dobles); // [2, 4, 6]

// Callback asíncrono
const fetchConCallback = (
  url: string,
  onExito: (datos: unknown) => void,
  onError: (error: Error) => void
): void => {
  fetch(url)
    .then((res) => res.json())
    .then(onExito)
    .catch(onError);
};

// En React: los event handlers son callbacks
const Formulario = (): JSX.Element => {
  // handleSubmit es un callback que React ejecutará cuando ocurra el evento
  const handleSubmit = (e: React.FormEvent<HTMLFormElement>): void => {
    e.preventDefault();
    console.log("Formulario enviado");
  };

  return <form onSubmit={handleSubmit}>{/* ... */}</form>;
};
```

---

## IIFE

Las **IIFE** (Immediately Invoked Function Expressions) son funciones que se ejecutan inmediatamente al definirse. Aunque menos comunes con ES Modules, siguen siendo útiles.

```typescript
// Sintaxis de IIFE
const resultado = (() => {
  const valor = 42;
  return valor * 2;
})();
console.log(resultado); // 84

// IIFE en JSX para lógica compleja inline
const Componente = ({ estado }: { estado: string }): JSX.Element => {
  return (
    <div>
      {/* IIFE para lógica tipo switch dentro de JSX */}
      {(() => {
        switch (estado) {
          case "cargando":
            return <p>Cargando...</p>;
          case "error":
            return <p>Error al cargar</p>;
          case "exito":
            return <p>Datos cargados</p>;
          default:
            return <p>Estado desconocido</p>;
        }
      })()}
    </div>
  );
};
```

---

## El contexto `this`

### `this` en funciones regulares vs arrow functions

```mermaid
flowchart TD
    A["¿Qué tipo de función?"] --> B{Arrow function}
    A --> C{Función regular}

    B --> D["this = this del scope padre<br/>(léxico, no cambia)"]
    C --> E["this = depende de CÓMO se llama<br/>(dinámico)"]

    E --> F["Llamada directa: this = undefined (strict) o window"]
    E --> G["Método de objeto: this = el objeto"]
    E --> H["Con new: this = nueva instancia"]
    E --> I["Con bind/call/apply: this = lo que pases"]

    style D fill:#2ecc71,color:#fff
    style E fill:#e74c3c,color:#fff
```

```typescript
// Arrow function: this léxico (hereda del padre)
const objeto = {
  nombre: "Mi objeto",
  metodoArrow: () => {
    // this NO es 'objeto', es el this del scope que contiene a 'objeto'
    console.log(this); // undefined o window
  },
  metodoRegular() {
    // this ES 'objeto'
    console.log(this.nombre); // "Mi objeto"

    // Arrow function dentro de método regular: hereda this del método
    const inner = () => {
      console.log(this.nombre); // "Mi objeto" — hereda this
    };
    inner();
  },
};
```

### ¿Por qué esto importa en React?

```typescript
// En React moderno (componentes funcionales + hooks),
// NO necesitas preocuparte por `this`
// Los class components antiguos tenían problemas con this:

// ANTIGUO (class component) — necesitaba bind
class ContadorAntiguo extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
    // Necesitabas bindear el método para que this funcione
    this.handleClick = this.handleClick.bind(this);
  }
  handleClick() {
    this.setState({ count: this.state.count + 1 });
  }
  render() {
    return <button onClick={this.handleClick}>{this.state.count}</button>;
  }
}

// MODERNO (componente funcional) — sin problemas con this
const ContadorModerno = (): JSX.Element => {
  const [count, setCount] = useState(0);
  // No hay this, no hay bind, no hay confusión
  const handleClick = (): void => setCount((prev) => prev + 1);
  return <button onClick={handleClick}>{count}</button>;
};
```

---

## Ejercicios

### Ejercicio 1: Arrow functions

Reescribe estas funciones como arrow functions con la sintaxis más concisa posible:

```typescript
function cuadrado(n) { return n * n; }
function esPar(n) { return n % 2 === 0; }
function crearObjeto(nombre, edad) { return { nombre: nombre, edad: edad }; }
function saludar() { return "Hola mundo"; }
```

### Ejercicio 2: Closures

Crea una función `crearAcumulador()` que retorne una función. Cada vez que llames a la función retornada con un número, debe sumarlo al total acumulado y retornar el total.

```typescript
const acumulador = crearAcumulador();
acumulador(10); // 10
acumulador(20); // 30
acumulador(5);  // 35
```

### Ejercicio 3: Higher-Order Functions

Crea una función `pipe` que reciba un array de funciones y retorne una nueva función que aplique todas en secuencia:

```typescript
const pipe = (...funciones) => (valor) => // implementar

const procesar = pipe(
  (n: number) => n * 2,
  (n: number) => n + 10,
  (n: number) => `Resultado: ${n}`
);
procesar(5); // "Resultado: 20"
```

### Ejercicio 4: Stale Closure

Explica por qué el siguiente código tiene un bug y cómo solucionarlo:

```typescript
const Timer = () => {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(seconds + 1);
    }, 1000);
    return () => clearInterval(interval);
  }, []);

  return <p>{seconds}</p>;
};
```

---

## FAQ

**¿Debo usar function declarations o arrow functions en React?**
Para componentes y handlers, usa **arrow functions** (`const MiComponente = () => {}`). Las function declarations son válidas pero las arrow functions son el estándar moderno.

**¿Las arrow functions son siempre mejores?**
No siempre. Las arrow functions no tienen `this` propio, `arguments` ni se pueden usar como constructores. Para métodos de objetos, las funciones regulares pueden ser más apropiadas.

**¿Qué es un stale closure en React?**
Es cuando una función (típicamente en `useEffect` o un event handler) "recuerda" un valor antiguo del estado porque se creó en un render anterior. Se soluciona con la forma funcional de `setState`: `setCount(prev => prev + 1)`.

**¿Por qué React usa tanto las funciones?**
La programación funcional es el paradigma base de React. Los componentes son funciones puras (props in, JSX out), los hooks son funciones, y la composición de funciones es el patrón principal.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "Las arrow functions se elevan (hoist)" | Las arrow functions **no se elevan**. Solo las function declarations se elevan. |
| "Arrow functions y funciones regulares son iguales" | Las arrow functions no tienen `this` propio, no tienen `arguments`, y no se pueden usar con `new` |
| "No necesito entender closures para React" | Los closures son la **base** de cómo funcionan los hooks, los event handlers y los efectos |
| "bind() ya no se usa" | Correcto para React moderno (componentes funcionales), pero `bind` sigue existiendo en JS |
| "Closures causan memory leaks" | Los closures no causan memory leaks per se; el garbage collector los maneja correctamente |

---

## Checklist de comprensión

- [ ] Sé la diferencia entre function declaration, expression y arrow function
- [ ] Puedo escribir arrow functions con retorno implícito
- [ ] Entiendo cómo funcionan los closures y puedo dar un ejemplo
- [ ] Puedo identificar y solucionar un stale closure en React
- [ ] Sé qué es el hoisting y qué se eleva
- [ ] Entiendo las Higher-Order Functions y puedo crear una
- [ ] Sé por qué los class components tenían problemas con `this`

---

> **Anterior:** [01 - ES6 Fundamentos](./01-es6-fundamentos.md) | **Siguiente:** [03 - Arrays y Objetos](./03-arrays-objetos.md)
