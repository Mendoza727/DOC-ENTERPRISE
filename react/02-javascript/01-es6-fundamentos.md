# 01 - ES6+ Fundamentos

## Tabla de contenidos

1. [Introducción](#introducción)
2. [let y const](#let-y-const)
3. [Template literals](#template-literals)
4. [Destructuring](#destructuring)
5. [Spread operator](#spread-operator)
6. [Rest parameters](#rest-parameters)
7. [Optional chaining](#optional-chaining)
8. [Nullish coalescing](#nullish-coalescing)
9. [Short-circuit evaluation](#short-circuit-evaluation)
10. [Operador de asignación lógica](#operador-de-asignación-lógica)
11. [Ejercicios](#ejercicios)
12. [FAQ](#faq)
13. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

ECMAScript 2015 (ES6) fue una revolución para JavaScript. Desde entonces, cada año se añaden nuevas características. Este documento cubre las que necesitas dominar para React, con énfasis en cómo se usan en componentes reales.

---

## let y const

### Diferencias entre var, let y const

| Característica | `var` | `let` | `const` |
|---|---|---|---|
| **Scope** | Función | Bloque `{}` | Bloque `{}` |
| **Hoisting** | Sí (valor `undefined`) | Sí (TDZ, no accesible) | Sí (TDZ, no accesible) |
| **Re-declaración** | Sí | No | No |
| **Re-asignación** | Sí | Sí | No |
| **Uso en React** | Nunca | Poco frecuente | Todo el tiempo |

### Temporal Dead Zone (TDZ)

```typescript
// var: hoisting con valor undefined
console.log(a); // undefined (no da error)
var a = 5;

// let: hoisting pero en TDZ (no accesible antes de la declaración)
// console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 5;

// const: igual que let, pero no se puede reasignar
const c = 5;
// c = 10; // TypeError: Assignment to constant variable
```

### const no significa inmutable

```typescript
// const impide la REASIGNACIÓN, no la MUTACIÓN
const usuario = { nombre: "Ana", edad: 28 };

// Esto SÍ funciona (mutación del objeto)
usuario.nombre = "María"; // Válido: el objeto se modifica
usuario.email = "maria@test.com"; // Válido: se añade propiedad

// Esto NO funciona (reasignación)
// usuario = { nombre: "Otro" }; // TypeError

// Para arrays es igual
const numeros = [1, 2, 3];
numeros.push(4); // Válido: muta el array
// numeros = [5, 6]; // TypeError: reasignación no permitida
```

### Uso en React

```typescript
// En React, casi todo se declara con const
const MiComponente = (): JSX.Element => {
  // El estado usa const porque useState retorna un nuevo array cada vez
  const [contador, setContador] = useState<number>(0);

  // Handlers con const
  const handleClick = (): void => {
    setContador((prev) => prev + 1);
  };

  // let solo cuando NECESITAS reasignar (raro en React)
  let mensaje: string;
  if (contador > 10) {
    mensaje = "Mucho";
  } else {
    mensaje = "Poco";
  }

  return (
    <div>
      <p>{mensaje}: {contador}</p>
      <button onClick={handleClick}>+1</button>
    </div>
  );
};
```

---

## Template literals

Las template literals (backticks) permiten interpolación de expresiones y strings multilínea.

```typescript
const nombre = "React";
const version = 19;

// Interpolación con ${}
const mensaje = `Bienvenido a ${nombre} v${version}`;
// "Bienvenido a React v19"

// Expresiones dentro de la interpolación
const precio = 49.99;
const iva = `Precio con IVA: $${(precio * 1.21).toFixed(2)}`;
// "Precio con IVA: $60.49"

// Strings multilínea (mantiene saltos de línea)
const html = `
  <div>
    <h1>${nombre}</h1>
    <p>Versión ${version}</p>
  </div>
`;

// Uso muy común en React: clases CSS dinámicas
const activo = true;
const className = `btn ${activo ? "btn-activo" : "btn-inactivo"}`;
// "btn btn-activo"
```

### Tagged template literals

```typescript
// Función de tagged template (uso avanzado)
// Se usa en bibliotecas como styled-components
function css(strings: TemplateStringsArray, ...values: unknown[]): string {
  return strings.reduce((resultado, str, i) => {
    return resultado + str + (values[i] ?? "");
  }, "");
}

const color = "blue";
const estilo = css`
  color: ${color};
  font-size: 16px;
`;
```

---

## Destructuring

La **desestructuración** permite extraer valores de objetos y arrays en variables individuales. Es la sintaxis más usada en React para props, estado y hooks.

### Destructuring de objetos

```typescript
// Básico: extraer propiedades en variables
const usuario = { nombre: "Ana", edad: 28, email: "ana@test.com" };
const { nombre, edad, email } = usuario;
console.log(nombre); // "Ana"

// Renombrar variables
const { nombre: nombreUsuario, edad: edadUsuario } = usuario;
console.log(nombreUsuario); // "Ana"

// Valores por defecto
const config = { tema: "oscuro" };
const { tema, idioma = "es" } = config;
console.log(idioma); // "es" (valor por defecto)

// Destructuring anidado
const respuesta = {
  data: {
    usuario: {
      nombre: "Ana",
      direccion: { ciudad: "Madrid", pais: "España" },
    },
  },
};
const {
  data: {
    usuario: {
      nombre: nombreUser,
      direccion: { ciudad },
    },
  },
} = respuesta;
console.log(ciudad); // "Madrid"
```

### Destructuring de arrays

```typescript
// Básico: por posición
const colores = ["rojo", "verde", "azul"];
const [primero, segundo, tercero] = colores;
console.log(primero); // "rojo"

// Omitir elementos
const [, , ultimo] = colores;
console.log(ultimo); // "azul"

// Con valores por defecto
const [a = 0, b = 0, c = 0, d = 0] = [1, 2];
console.log(d); // 0 (valor por defecto)

// Intercambiar variables (swap)
let x = 1;
let y = 2;
[x, y] = [y, x];
console.log(x, y); // 2, 1
```

### Destructuring en React

```typescript
// 1. Props de componentes (el uso más común)
interface CardProps {
  titulo: string;
  descripcion: string;
  imagen?: string;
}

const Card = ({ titulo, descripcion, imagen }: CardProps): JSX.Element => {
  return (
    <div>
      {imagen && <img src={imagen} alt={titulo} />}
      <h2>{titulo}</h2>
      <p>{descripcion}</p>
    </div>
  );
};

// 2. useState retorna un array → destructuring de array
const [contador, setContador] = useState(0);
const [nombre, setNombre] = useState("");

// 3. Destructuring de eventos
const handleSubmit = (e: React.FormEvent<HTMLFormElement>): void => {
  e.preventDefault();
  const { value } = e.currentTarget.elements.namedItem("email") as HTMLInputElement;
  console.log(value);
};

// 4. Destructuring de respuestas de API
const fetchUsuario = async (id: number) => {
  const response = await fetch(`/api/usuarios/${id}`);
  const { data, error } = await response.json();
  return { data, error };
};
```

---

## Spread operator

El operador spread (`...`) "expande" los elementos de un iterable (array, objeto, string).

### Spread en arrays

```typescript
// Copiar un array (copia superficial)
const original = [1, 2, 3];
const copia = [...original];

// Concatenar arrays
const a = [1, 2];
const b = [3, 4];
const combinado = [...a, ...b]; // [1, 2, 3, 4]

// Insertar elementos en posiciones específicas
const numeros = [1, 2, 5, 6];
const conInserciones = [numeros[0], numeros[1], 3, 4, ...numeros.slice(2)];
// [1, 2, 3, 4, 5, 6]
```

### Spread en objetos

```typescript
// Copiar un objeto (copia superficial)
const usuario = { nombre: "Ana", edad: 28 };
const copiaUsuario = { ...usuario };

// Combinar objetos (el último gana en caso de conflicto)
const defaults = { tema: "claro", idioma: "es", notificaciones: true };
const preferencias = { tema: "oscuro" };
const config = { ...defaults, ...preferencias };
// { tema: "oscuro", idioma: "es", notificaciones: true }

// Añadir o modificar propiedades
const usuarioActualizado = { ...usuario, edad: 29, email: "ana@test.com" };
// { nombre: "Ana", edad: 29, email: "ana@test.com" }
```

### Spread en React (inmutabilidad del estado)

```typescript
import { useState } from "react";

interface Formulario {
  nombre: string;
  email: string;
  ciudad: string;
}

const FormularioUsuario = (): JSX.Element => {
  const [form, setForm] = useState<Formulario>({
    nombre: "",
    email: "",
    ciudad: "",
  });

  // Actualizar UNA propiedad sin mutar el estado original
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>): void => {
    const { name, value } = e.target;
    // Spread: crea un nuevo objeto con todos los campos anteriores
    // y sobrescribe solo el campo que cambió
    setForm((prev) => ({ ...prev, [name]: value }));
  };

  // Actualizar arrays en el estado
  const [tags, setTags] = useState<string[]>(["react"]);

  const agregarTag = (nuevoTag: string): void => {
    // Spread: crea un nuevo array con los elementos anteriores + el nuevo
    setTags((prev) => [...prev, nuevoTag]);
  };

  const eliminarTag = (tagAEliminar: string): void => {
    // filter: crea un nuevo array sin el elemento eliminado
    setTags((prev) => prev.filter((tag) => tag !== tagAEliminar));
  };

  return (
    <form>
      <input name="nombre" value={form.nombre} onChange={handleChange} />
      <input name="email" value={form.email} onChange={handleChange} />
      <input name="ciudad" value={form.ciudad} onChange={handleChange} />
    </form>
  );
};
```

---

## Rest parameters

El operador rest (`...`) recoge los elementos restantes en un array u objeto. Es lo opuesto al spread.

```typescript
// Rest en funciones: recoge argumentos restantes
function sumar(...numeros: number[]): number {
  return numeros.reduce((acc, n) => acc + n, 0);
}
sumar(1, 2, 3, 4); // 10

// Rest en destructuring de objetos: recoge propiedades restantes
const usuario = { nombre: "Ana", edad: 28, email: "ana@test.com", rol: "admin" };
const { nombre, ...resto } = usuario;
// nombre = "Ana"
// resto = { edad: 28, email: "ana@test.com", rol: "admin" }

// Rest en destructuring de arrays
const [primero, ...demas] = [1, 2, 3, 4, 5];
// primero = 1
// demas = [2, 3, 4, 5]
```

### Rest en React: separar props propias de props HTML

```typescript
interface InputCustomProps {
  label: string;
  error?: string;
}

// Se recoge el rest de las props para pasarlas al input nativo
type InputProps = InputCustomProps & React.InputHTMLAttributes<HTMLInputElement>;

const Input = ({ label, error, ...inputProps }: InputProps): JSX.Element => {
  return (
    <div>
      <label>{label}</label>
      {/* Todas las props HTML estándar se pasan al input */}
      <input {...inputProps} />
      {error && <span className="error">{error}</span>}
    </div>
  );
};

// Uso: type, placeholder, required se pasan automáticamente al <input>
// <Input label="Email" type="email" placeholder="tu@email.com" required />
```

---

## Optional chaining

El operador de encadenamiento opcional (`?.`) permite acceder a propiedades de objetos que podrían ser `null` o `undefined` sin causar errores.

```typescript
// Sin optional chaining (verboso y propenso a errores)
const ciudad =
  usuario && usuario.direccion && usuario.direccion.ciudad
    ? usuario.direccion.ciudad
    : "Desconocida";

// Con optional chaining (limpio y seguro)
const ciudad = usuario?.direccion?.ciudad ?? "Desconocida";

// Funciona con métodos
const longitud = usuario?.nombre?.toUpperCase(); // undefined si nombre es null

// Funciona con arrays
const primerHobby = usuario?.hobbies?.[0]; // undefined si hobbies no existe

// Funciona con llamadas a funciones
const resultado = usuario?.calcularEdad?.(); // undefined si la función no existe
```

### Uso en React

```typescript
interface Usuario {
  id: number;
  nombre: string;
  perfil?: {
    bio?: string;
    avatar?: string;
    redes?: {
      twitter?: string;
      github?: string;
    };
  };
}

const PerfilUsuario = ({ usuario }: { usuario: Usuario }): JSX.Element => {
  return (
    <div>
      <h1>{usuario.nombre}</h1>
      {/* Optional chaining para acceso seguro a datos anidados */}
      <p>{usuario.perfil?.bio ?? "Sin biografía"}</p>
      {usuario.perfil?.avatar && (
        <img src={usuario.perfil.avatar} alt={usuario.nombre} />
      )}
      {usuario.perfil?.redes?.github && (
        <a href={`https://github.com/${usuario.perfil.redes.github}`}>
          GitHub
        </a>
      )}
    </div>
  );
};
```

---

## Nullish coalescing

El operador `??` retorna el operando derecho cuando el izquierdo es `null` o `undefined` (y solo esos dos valores).

```typescript
// Diferencia entre || y ??
const valorA = 0 || "default";    // "default" (0 es falsy)
const valorB = 0 ?? "default";    // 0 (0 no es null ni undefined)

const valorC = "" || "default";   // "default" ("" es falsy)
const valorD = "" ?? "default";   // "" ("" no es null ni undefined)

const valorE = false || "default"; // "default" (false es falsy)
const valorF = false ?? "default"; // false (false no es null ni undefined)

const valorG = null ?? "default";      // "default"
const valorH = undefined ?? "default"; // "default"
```

### Tabla de comparación: `||` vs `??`

| Valor | `valor \|\| "default"` | `valor ?? "default"` |
|---|---|---|
| `null` | `"default"` | `"default"` |
| `undefined` | `"default"` | `"default"` |
| `0` | `"default"` | `0` |
| `""` | `"default"` | `""` |
| `false` | `"default"` | `false` |
| `NaN` | `"default"` | `NaN` |

### Uso en React

```typescript
interface ProductoProps {
  nombre: string;
  precio?: number;      // Podría ser undefined
  stock?: number;        // Podría ser 0 (válido)
  descripcion?: string;  // Podría ser "" (válido)
}

const Producto = ({ nombre, precio, stock, descripcion }: ProductoProps): JSX.Element => {
  return (
    <div>
      <h2>{nombre}</h2>
      {/* ?? es correcto: muestra 0 si stock es 0, "Sin stock" si es undefined */}
      <p>Stock: {stock ?? "Sin información"}</p>
      {/* || sería un BUG aquí: si stock es 0, mostraría "Sin información" */}
      <p>Precio: ${precio ?? "Consultar"}</p>
      <p>{descripcion ?? "Sin descripción"}</p>
    </div>
  );
};
```

---

## Short-circuit evaluation

La evaluación de cortocircuito es un patrón fundamental que React usa para el renderizado condicional.

```typescript
// AND (&&): si el izquierdo es falsy, retorna el izquierdo; si no, el derecho
true && "Hola";   // "Hola"
false && "Hola";  // false
0 && "Hola";      // 0 (cuidado en React: renderiza "0")
"" && "Hola";     // ""
null && "Hola";   // null

// OR (||): si el izquierdo es truthy, retorna el izquierdo; si no, el derecho
"Valor" || "default"; // "Valor"
"" || "default";      // "default"
0 || 42;              // 42
null || "fallback";   // "fallback"
```

---

## Operador de asignación lógica

Operadores introducidos en ES2021 que combinan asignación con lógica.

```typescript
// ??= (Nullish coalescing assignment)
let config: { tema?: string } = {};
config.tema ??= "claro"; // Asigna solo si es null/undefined
// Equivale a: config.tema = config.tema ?? "claro";

// ||= (Logical OR assignment)
let nombre = "";
nombre ||= "Anónimo"; // Asigna si es falsy
// nombre = "Anónimo"

// &&= (Logical AND assignment)
let datos: string | null = "algo";
datos &&= datos.toUpperCase(); // Solo ejecuta si es truthy
// datos = "ALGO"
```

---

## Ejercicios

### Ejercicio 1: Destructuring

Dado el siguiente objeto, extrae las variables indicadas usando destructuring:

```typescript
const respuesta = {
  status: 200,
  data: {
    usuarios: [
      { id: 1, nombre: "Ana", perfil: { ciudad: "Madrid" } },
      { id: 2, nombre: "Luis", perfil: { ciudad: "Barcelona" } },
    ],
    total: 2,
  },
  headers: { "content-type": "application/json" },
};

// Extrae: status, usuarios (el array), total, y el content-type renombrado a contentType
```

### Ejercicio 2: Spread e inmutabilidad

Dado este estado, escribe las funciones para actualizarlo **sin mutarlo**:

```typescript
interface Estado {
  usuario: { nombre: string; edad: number };
  productos: Array<{ id: number; nombre: string; precio: number }>;
  filtros: { categoria: string; precioMax: number };
}

// 1. Cambiar el nombre del usuario a "Carlos"
// 2. Agregar un nuevo producto { id: 4, nombre: "Nuevo", precio: 100 }
// 3. Eliminar el producto con id 2
// 4. Actualizar el precio del producto con id 1 a 59.99
// 5. Cambiar el filtro de categoría a "electrónica"
```

### Ejercicio 3: Optional chaining y nullish coalescing

Escribe una función que reciba un objeto usuario posiblemente incompleto y retorne un string de presentación seguro:

```typescript
// Si tiene nombre: "Hola, {nombre}"
// Si tiene nombre y ciudad: "Hola, {nombre} de {ciudad}"
// Si no tiene nombre: "Hola, visitante"
// Si tiene edad: agregar " ({edad} años)"
```

### Ejercicio 4: Comparar || y ??

¿Cuál es el resultado de cada expresión? Justifica por qué.

```typescript
const a = 0 || 10;
const b = 0 ?? 10;
const c = "" || "hola";
const d = "" ?? "hola";
const e = false || true;
const f = false ?? true;
const g = null || "default";
const h = null ?? "default";
```

---

## FAQ

**¿Cuándo uso `let` vs `const`?**
Usa `const` siempre por defecto. Solo usa `let` cuando necesites reasignar la variable (raro en React).

**¿Spread crea una copia profunda (deep copy)?**
No. Spread crea una **copia superficial** (shallow copy). Los objetos anidados siguen siendo referencias al original. Para copias profundas usa `structuredClone()`.

**¿Cuándo uso `||` y cuándo `??`?**
Usa `??` cuando `0`, `""` o `false` sean valores válidos. Usa `||` cuando quieras un fallback para cualquier valor falsy.

**¿Optional chaining funciona para asignar valores?**
No. `usuario?.nombre = "Ana"` es un error de sintaxis. Optional chaining es solo para **lectura**.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "const hace que el valor sea inmutable" | `const` impide la **reasignación**, no la **mutación** de objetos/arrays |
| "Spread hace deep copy" | Spread hace **shallow copy**; los objetos anidados son referencias |
| "|| y ?? son iguales" | `??` solo actúa con `null`/`undefined`; `||` actúa con cualquier valor **falsy** |
| "var y let son iguales" | `var` tiene scope de función y hoisting completo; `let` tiene scope de bloque y TDZ |
| "Optional chaining lanza error si el valor es null" | Optional chaining **retorna `undefined`** sin lanzar error |

---

## Checklist de comprensión

- [ ] Sé la diferencia entre `var`, `let` y `const` (scope, hoisting, TDZ)
- [ ] Domino destructuring de objetos y arrays (incluyendo anidado)
- [ ] Entiendo la diferencia entre spread y rest
- [ ] Puedo actualizar estado en React sin mutar usando spread
- [ ] Sé cuándo usar `??` vs `||`
- [ ] Uso optional chaining para acceso seguro a datos anidados

---

> **Siguiente:** [02 - Funciones](./02-funciones.md)
