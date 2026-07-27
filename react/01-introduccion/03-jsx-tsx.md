# 03 - JSX y TSX

## Tabla de contenidos

1. [Introducción](#introducción)
2. [¿Qué es JSX?](#qué-es-jsx)
3. [JSX vs TSX](#jsx-vs-tsx)
4. [Cómo funciona JSX internamente](#cómo-funciona-jsx-internamente)
5. [Reglas fundamentales de JSX](#reglas-fundamentales-de-jsx)
6. [Expresiones en JSX](#expresiones-en-jsx)
7. [Renderizado condicional](#renderizado-condicional)
8. [Renderizado de listas](#renderizado-de-listas)
9. [Atributos y diferencias con HTML](#atributos-y-diferencias-con-html)
10. [Estilos en JSX](#estilos-en-jsx)
11. [Fragmentos](#fragmentos)
12. [Patrones avanzados de JSX](#patrones-avanzados-de-jsx)
13. [Ejercicios](#ejercicios)
14. [FAQ](#faq)
15. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

JSX es la **sintaxis especial** que React utiliza para describir interfaces de usuario. A primera vista parece HTML dentro de JavaScript, pero en realidad es una extensión de sintaxis que se transpila a llamadas de funciones JavaScript. Dominar JSX es fundamental antes de escribir cualquier componente React.

---

## ¿Qué es JSX?

**JSX** (JavaScript XML) es una extensión de sintaxis para JavaScript que permite escribir estructuras similares a HTML dentro de archivos JavaScript/TypeScript. No es ni HTML ni un lenguaje de plantillas; es azúcar sintáctico para `React.createElement()`.

```typescript
// Esto es JSX:
const elemento = <h1 className="titulo">Hola, mundo</h1>;

// Que se transpila a esto (por el compilador):
const elemento = React.createElement(
  "h1",                          // Tipo de elemento
  { className: "titulo" },       // Props (atributos)
  "Hola, mundo"                  // Children (contenido)
);
```

### Características clave

| Característica | Descripción |
|---|---|
| **No es HTML** | Se parece a HTML pero sigue reglas de JavaScript |
| **Se transpila** | Vite/Babel/SWC lo convierten a JavaScript válido |
| **Expresiones JS** | Puedes insertar cualquier expresión JS con `{}` |
| **Tipado** | Con TypeScript (TSX), se verifican props y tipos |
| **Componentes** | Puedes usar componentes como si fueran tags HTML |

---

## JSX vs TSX

| Aspecto | JSX (.jsx) | TSX (.tsx) |
|---|---|---|
| **Lenguaje base** | JavaScript | TypeScript |
| **Extensión** | `.jsx` | `.tsx` |
| **Tipado** | Sin tipado estático | Tipado completo |
| **Verificación de props** | En runtime (PropTypes) | En compilación |
| **Autocompletado** | Limitado | Completo |
| **Uso profesional** | Legacy | **Estándar actual** |

```typescript
// archivo.tsx - TSX con tipado completo
interface BotonProps {
  texto: string;
  onClick: () => void;
  variante?: "primario" | "secundario"; // Union type literal
  deshabilitado?: boolean;
}

// TypeScript verifica que las props sean correctas en compilación
const Boton = ({ texto, onClick, variante = "primario", deshabilitado = false }: BotonProps): JSX.Element => {
  return (
    <button
      className={`btn btn-${variante}`}
      onClick={onClick}
      disabled={deshabilitado}
    >
      {texto}
    </button>
  );
};

// Esto daría error en TypeScript (prop 'texto' es requerida):
// <Boton onClick={() => {}} />  // Error: Property 'texto' is missing
```

---

## Cómo funciona JSX internamente

### Flujo de transformación

```mermaid
flowchart LR
    A["JSX/TSX<br/>(lo que escribes)"] --> B["Compilador<br/>(Vite/SWC/Babel)"]
    B --> C["React.createElement()<br/>o jsx()"]
    C --> D["Objeto VDOM<br/>(React Element)"]
    D --> E["React renderiza<br/>al DOM real"]
```

### Transformación moderna (React 17+)

Desde React 17, no necesitas importar React explícitamente para usar JSX gracias a la **nueva transformación de JSX**:

```typescript
// ANTES de React 17: necesitabas importar React
import React from "react"; // Obligatorio
const elemento = <h1>Hola</h1>;

// DESPUÉS de React 17: el compilador lo maneja automáticamente
// No necesitas importar React para JSX
const elemento = <h1>Hola</h1>;

// El compilador genera esto internamente:
import { jsx as _jsx } from "react/jsx-runtime";
const elemento = _jsx("h1", { children: "Hola" });
```

### Estructura del React Element (objeto VDOM)

```typescript
// Lo que React crea internamente al procesar JSX
const elementoVDOM = {
  $$typeof: Symbol.for("react.element"),  // Marcador de seguridad
  type: "h1",                             // Tipo de elemento HTML o componente
  props: {
    className: "titulo",
    children: "Hola, mundo",
  },
  key: null,                               // Para listas
  ref: null,                               // Para referencias al DOM
};
```

---

## Reglas fundamentales de JSX

### Regla 1: Un solo elemento raíz

Cada expresión JSX debe retornar **un único elemento raíz**.

```typescript
// INCORRECTO: dos elementos raíz
const Componente = (): JSX.Element => {
  return (
    <h1>Título</h1>
    <p>Párrafo</p>    // Error: JSX expressions must have one parent element
  );
};

// CORRECTO: envuelto en un div
const Componente = (): JSX.Element => {
  return (
    <div>
      <h1>Título</h1>
      <p>Párrafo</p>
    </div>
  );
};

// CORRECTO: envuelto en un Fragment (sin nodo extra en el DOM)
const Componente = (): JSX.Element => {
  return (
    <>
      <h1>Título</h1>
      <p>Párrafo</p>
    </>
  );
};
```

### Regla 2: Cerrar todas las etiquetas

En JSX, **todas** las etiquetas deben cerrarse, incluso las que en HTML son auto-cerradas.

```typescript
// INCORRECTO (válido en HTML pero no en JSX)
<img src="foto.jpg">
<br>
<input type="text">
<hr>

// CORRECTO (JSX requiere cierre explícito)
<img src="foto.jpg" />
<br />
<input type="text" />
<hr />
```

### Regla 3: camelCase para atributos

JSX usa **camelCase** para los nombres de atributos porque son propiedades de objetos JavaScript.

```typescript
// Diferencias entre HTML y JSX
// HTML                      →  JSX
// class="titulo"            →  className="titulo"
// for="email"               →  htmlFor="email"
// onclick="handler()"       →  onClick={handler}
// tabindex="1"              →  tabIndex={1}
// maxlength="10"            →  maxLength={10}
// readonly                  →  readOnly
// autofocus                 →  autoFocus

const Formulario = (): JSX.Element => {
  return (
    <form>
      <label htmlFor="email">Email:</label>
      <input
        id="email"
        type="email"
        className="input-email"
        autoFocus
        readOnly={false}
        tabIndex={1}
        maxLength={100}
      />
    </form>
  );
};
```

### Regla 4: JavaScript se escribe entre llaves `{}`

```typescript
const nombre = "React";
const version = 19;

const Info = (): JSX.Element => {
  return (
    <div>
      {/* Las llaves permiten insertar expresiones JavaScript */}
      <h1>{nombre} v{version}</h1>
      <p>{'Hola'.toUpperCase()}</p>
      <p>{2 + 2}</p>
      <p>{new Date().getFullYear()}</p>
      <p>{Math.random() > 0.5 ? "Cara" : "Cruz"}</p>
    </div>
  );
};
```

### Regla 5: Comentarios en JSX

```typescript
const Componente = (): JSX.Element => {
  return (
    <div>
      {/* Esto es un comentario en JSX */}
      {/* Los comentarios HTML <!-- --> NO funcionan en JSX */}
      <h1>Contenido</h1>
      {/*
        Los comentarios multilínea
        también van entre llaves
      */}
    </div>
  );
};
```

---

## Expresiones en JSX

### ¿Qué puedes poner dentro de `{}`?

Cualquier **expresión** JavaScript válida. Una expresión es algo que produce un valor.

```typescript
const usuario = {
  nombre: "Ana",
  edad: 28,
  activo: true,
  hobbies: ["React", "TypeScript", "Node.js"],
};

const PerfilUsuario = (): JSX.Element => {
  return (
    <div>
      {/* Variables */}
      <h1>{usuario.nombre}</h1>

      {/* Operaciones aritméticas */}
      <p>Nació en {new Date().getFullYear() - usuario.edad}</p>

      {/* Llamadas a funciones */}
      <p>{usuario.nombre.toUpperCase()}</p>

      {/* Template literals */}
      <p>{`${usuario.nombre} tiene ${usuario.edad} años`}</p>

      {/* Operador ternario */}
      <p>{usuario.activo ? "En línea" : "Desconectado"}</p>

      {/* Array.map */}
      <ul>
        {usuario.hobbies.map((hobby) => (
          <li key={hobby}>{hobby}</li>
        ))}
      </ul>
    </div>
  );
};
```

### ¿Qué NO puedes poner en `{}`?

```typescript
// INCORRECTO: sentencias (statements) NO son expresiones
{if (condicion) { ... }}          // Error: usar ternario en su lugar
{for (let i = 0; i < 5; i++) {}} // Error: usar .map() en su lugar
{switch (valor) { ... }}          // Error: usar ternario o función auxiliar

// Objetos sueltos tampoco se pueden renderizar
{/* {usuario}  // Error: Objects are not valid as a React child */}
```

### Valores que JSX ignora (no renderiza)

```typescript
const Demo = (): JSX.Element => {
  return (
    <div>
      {/* Estos valores no se muestran en pantalla */}
      {true}       {/* No se renderiza */}
      {false}      {/* No se renderiza */}
      {null}       {/* No se renderiza */}
      {undefined}  {/* No se renderiza */}

      {/* CUIDADO: el número 0 SÍ se renderiza */}
      {0}          {/* Se muestra "0" */}
    </div>
  );
};
```

---

## Renderizado condicional

### Operador ternario

El patrón más común para renderizar una cosa u otra según una condición.

```typescript
interface AlertaProps {
  tipo: "exito" | "error";
  mensaje: string;
}

const Alerta = ({ tipo, mensaje }: AlertaProps): JSX.Element => {
  return (
    <div className={tipo === "exito" ? "alerta-exito" : "alerta-error"}>
      {tipo === "exito" ? "✓" : "✗"} {mensaje}
    </div>
  );
};
```

### Operador lógico AND (`&&`)

Para mostrar algo solo si una condición es verdadera.

```typescript
interface UsuarioProps {
  nombre: string;
  admin: boolean;
  notificaciones: number;
}

const BarraUsuario = ({ nombre, admin, notificaciones }: UsuarioProps): JSX.Element => {
  return (
    <div>
      <span>{nombre}</span>

      {/* Solo se muestra si admin es true */}
      {admin && <span className="badge">Admin</span>}

      {/* PELIGRO con números: 0 && "algo" renderiza "0" */}
      {/* INCORRECTO: */}
      {notificaciones && <span>{notificaciones} nuevas</span>}
      {/* Si notificaciones es 0, se muestra "0" en pantalla */}

      {/* CORRECTO: convertir a booleano explícitamente */}
      {notificaciones > 0 && <span>{notificaciones} nuevas</span>}
    </div>
  );
};
```

> **Trampa clásica de entrevista:** `{0 && <Componente />}` renderiza el número `0` en pantalla porque `0` es falsy en JS pero React sí lo renderiza como texto.

### Retorno temprano (Early return)

Para lógica más compleja, usar retorno temprano es más legible.

```typescript
interface EstadoCargaProps {
  cargando: boolean;
  error: string | null;
  datos: string[] | null;
}

const ListaDatos = ({ cargando, error, datos }: EstadoCargaProps): JSX.Element => {
  // Retorno temprano: caso de carga
  if (cargando) {
    return <div className="spinner">Cargando...</div>;
  }

  // Retorno temprano: caso de error
  if (error) {
    return <div className="error">Error: {error}</div>;
  }

  // Retorno temprano: sin datos
  if (!datos || datos.length === 0) {
    return <p>No hay datos disponibles.</p>;
  }

  // Caso principal: datos disponibles
  return (
    <ul>
      {datos.map((item) => (
        <li key={item}>{item}</li>
      ))}
    </ul>
  );
};
```

### Patrón con objeto de mapeo

Para múltiples condiciones (alternativa al switch).

```typescript
type EstadoPedido = "pendiente" | "enviado" | "entregado" | "cancelado";

interface BadgeEstadoProps {
  estado: EstadoPedido;
}

// Mapeo de estado a configuración visual
const ESTILOS_ESTADO: Record<EstadoPedido, { clase: string; texto: string }> = {
  pendiente: { clase: "bg-yellow", texto: "Pendiente" },
  enviado:   { clase: "bg-blue",   texto: "Enviado" },
  entregado: { clase: "bg-green",  texto: "Entregado" },
  cancelado: { clase: "bg-red",    texto: "Cancelado" },
};

const BadgeEstado = ({ estado }: BadgeEstadoProps): JSX.Element => {
  const { clase, texto } = ESTILOS_ESTADO[estado];

  return <span className={`badge ${clase}`}>{texto}</span>;
};
```

---

## Renderizado de listas

### Uso de `.map()` con `key`

```typescript
interface Producto {
  id: number;
  nombre: string;
  precio: number;
}

const productos: Producto[] = [
  { id: 1, nombre: "React Pro", precio: 49.99 },
  { id: 2, nombre: "TypeScript Master", precio: 39.99 },
  { id: 3, nombre: "Next.js Avanzado", precio: 59.99 },
];

const ListaProductos = (): JSX.Element => {
  return (
    <ul>
      {productos.map((producto) => (
        // key es OBLIGATORIO y debe ser único y estable
        <li key={producto.id}>
          <strong>{producto.nombre}</strong> — ${producto.precio}
        </li>
      ))}
    </ul>
  );
};
```

### Reglas de la prop `key`

| Regla | Ejemplo correcto | Ejemplo incorrecto |
|---|---|---|
| Usar ID único del dato | `key={producto.id}` | `key={Math.random()}` |
| Estable entre renders | `key={usuario.email}` | `key={Date.now()}` |
| Único entre hermanos | IDs de la base de datos | Índice del array (generalmente) |

```typescript
// ¿Cuándo está bien usar el índice como key?
// SOLO cuando la lista es estática (no se reordena, filtra ni modifica)
const colores = ["Rojo", "Verde", "Azul"];

const ListaEstatica = (): JSX.Element => {
  return (
    <ul>
      {/* Aceptable porque la lista nunca cambia */}
      {colores.map((color, index) => (
        <li key={index}>{color}</li>
      ))}
    </ul>
  );
};

// NUNCA usar índice como key cuando la lista puede cambiar
// Causa bugs de renderizado: React confunde qué elementos cambiaron
```

### ¿Por qué las keys son importantes?

```mermaid
flowchart TD
    A["Lista: [A, B, C]"] --> B["Se agrega D al inicio: [D, A, B, C]"]
    B --> C{¿Tiene keys?}
    C -->|Con keys| D["React sabe que A, B, C no cambiaron<br/>Solo inserta D"]
    C -->|Sin keys / index| E["React piensa que TODO cambió<br/>Re-renderiza los 4 elementos"]

    style D fill:#2ecc71,color:#fff
    style E fill:#e74c3c,color:#fff
```

---

## Atributos y diferencias con HTML

### Tabla completa de diferencias HTML vs JSX

| HTML | JSX | Razón |
|---|---|---|
| `class` | `className` | `class` es palabra reservada en JS |
| `for` | `htmlFor` | `for` es palabra reservada en JS |
| `onclick` | `onClick` | camelCase en JSX |
| `onchange` | `onChange` | camelCase en JSX |
| `onsubmit` | `onSubmit` | camelCase en JSX |
| `tabindex` | `tabIndex` | camelCase en JSX |
| `maxlength` | `maxLength` | camelCase en JSX |
| `readonly` | `readOnly` | camelCase en JSX |
| `autofocus` | `autoFocus` | camelCase en JSX |
| `autocomplete` | `autoComplete` | camelCase en JSX |
| `colspan` | `colSpan` | camelCase en JSX |
| `rowspan` | `rowSpan` | camelCase en JSX |
| `enctype` | `encType` | camelCase en JSX |
| `crossorigin` | `crossOrigin` | camelCase en JSX |
| `style="color: red"` | `style={{ color: "red" }}` | Objeto JS, no string |
| `checked` (sin valor) | `checked={true}` | Explícito en JSX |
| `value` | `value` (controlado) | React controla el valor |

---

## Estilos en JSX

### Inline styles (objeto JavaScript)

```typescript
// Los estilos inline en JSX son objetos JavaScript
// Las propiedades CSS van en camelCase
const EstilosInline = (): JSX.Element => {
  // Se puede definir el objeto de estilos fuera del JSX
  const estilosTarjeta: React.CSSProperties = {
    backgroundColor: "#f0f0f0",    // background-color → backgroundColor
    borderRadius: "8px",           // border-radius → borderRadius
    padding: "16px",
    boxShadow: "0 2px 4px rgba(0,0,0,0.1)",
    maxWidth: "400px",
    marginBlock: "16px",           // propiedades lógicas CSS
  };

  return (
    <div style={estilosTarjeta}>
      {/* También puedes escribir estilos directamente */}
      <h2 style={{ color: "#333", fontSize: "1.5rem" }}>
        Título con estilo
      </h2>
      <p style={{ lineHeight: 1.6 }}>
        {/* Los números sin unidad se asumen como px (excepto propiedades unitless) */}
        Contenido de la tarjeta.
      </p>
    </div>
  );
};
```

### CSS Modules (recomendado para componentes)

```typescript
// Archivo: Tarjeta.module.css
// .tarjeta { background: white; padding: 16px; }
// .titulo { color: #333; }

// Archivo: Tarjeta.tsx
import styles from "./Tarjeta.module.css";

const Tarjeta = (): JSX.Element => {
  return (
    // Los nombres de clase se convierten en identificadores únicos automáticamente
    <div className={styles.tarjeta}>
      <h2 className={styles.titulo}>Título</h2>
    </div>
  );
};
```

### Clases condicionales

```typescript
// Patrón para aplicar clases condicionalmente
interface BotonProps {
  activo: boolean;
  grande: boolean;
}

const Boton = ({ activo, grande }: BotonProps): JSX.Element => {
  // Template literal para combinar clases
  const clases = `btn ${activo ? "btn-activo" : "btn-inactivo"} ${grande ? "btn-grande" : ""}`.trim();

  return <button className={clases}>Click</button>;
};

// Para proyectos reales, usa la utilidad clsx o cn (de shadcn/ui)
// import { clsx } from "clsx";
// const clases = clsx("btn", { "btn-activo": activo, "btn-grande": grande });
```

---

## Fragmentos

Los **Fragments** permiten agrupar elementos sin añadir nodos extra al DOM.

```typescript
import { Fragment } from "react";

// Sintaxis corta (más común)
const ComponenteA = (): JSX.Element => {
  return (
    <>
      <h1>Título</h1>
      <p>Párrafo</p>
    </>
  );
};

// Sintaxis larga (necesaria cuando usas key en listas)
interface TerminoProps {
  terminos: Array<{ id: number; termino: string; definicion: string }>;
}

const Glosario = ({ terminos }: TerminoProps): JSX.Element => {
  return (
    <dl>
      {terminos.map(({ id, termino, definicion }) => (
        // Fragment con key: necesario para listas de pares de elementos
        <Fragment key={id}>
          <dt>{termino}</dt>
          <dd>{definicion}</dd>
        </Fragment>
      ))}
    </dl>
  );
};
```

---

## Patrones avanzados de JSX

### Spread de props

```typescript
interface InputProps {
  label: string;
  error?: string;
  // Acepta cualquier prop válida de un input HTML
  [key: string]: unknown;
}

const Input = ({ label, error, ...inputProps }: InputProps): JSX.Element => {
  return (
    <div>
      <label>{label}</label>
      {/* Spread operator: pasa todas las props restantes al input */}
      <input {...inputProps} />
      {error && <span className="error">{error}</span>}
    </div>
  );
};

// Uso: las props extra se pasan directamente al <input>
// <Input label="Email" type="email" placeholder="tu@email.com" required />
```

### Componentes como props (Render props / Slots)

```typescript
interface CardProps {
  header: React.ReactNode;  // Acepta cualquier JSX como prop
  children: React.ReactNode;
  footer?: React.ReactNode;
}

const Card = ({ header, children, footer }: CardProps): JSX.Element => {
  return (
    <div className="card">
      <div className="card-header">{header}</div>
      <div className="card-body">{children}</div>
      {footer && <div className="card-footer">{footer}</div>}
    </div>
  );
};

// Uso: pasando JSX como props
const App = (): JSX.Element => {
  return (
    <Card
      header={<h2>Mi Tarjeta</h2>}
      footer={<button>Acción</button>}
    >
      <p>Contenido de la tarjeta.</p>
    </Card>
  );
};
```

---

## Ejercicios

### Ejercicio 1: Conversión HTML a JSX

Convierte este HTML a JSX válido:

```html
<div class="perfil">
  <img src="avatar.png" alt="Avatar">
  <label for="nombre">Nombre:</label>
  <input type="text" id="nombre" maxlength="50" autofocus readonly>
  <p style="color: red; font-size: 14px;">Campo obligatorio</p>
  <br>
  <hr>
</div>
```

### Ejercicio 2: Renderizado condicional

Crea un componente `EstadoPedido` que reciba un prop `estado` con valores posibles: `"pendiente"`, `"procesando"`, `"enviado"`, `"entregado"`. Muestra un mensaje y estilo diferente para cada estado.

### Ejercicio 3: Lista con keys

Dado este array, renderiza una tabla HTML con los datos:

```typescript
const empleados = [
  { id: 1, nombre: "Ana García", departamento: "Ingeniería", salario: 55000 },
  { id: 2, nombre: "Luis Pérez", departamento: "Diseño", salario: 48000 },
  { id: 3, nombre: "María López", departamento: "Producto", salario: 52000 },
];
```

### Ejercicio 4: Componente de Card genérico

Crea un componente `Card` que acepte `header`, `children` y `footer` como `React.ReactNode`. Utiliza fragmentos donde sea apropiado.

---

## FAQ

**¿JSX es obligatorio en React?**
No técnicamente. Puedes usar `React.createElement()` directamente, pero nadie lo hace en la práctica. JSX es el estándar universal.

**¿Por qué `className` y no `class`?**
Porque `class` es una palabra reservada en JavaScript. JSX se transpila a objetos JavaScript donde `class` causaría conflictos.

**¿Puedo usar `if/else` dentro de JSX?**
No directamente. Las sentencias (`if`, `for`, `switch`) no son expresiones. Usa operador ternario, `&&`, o funciones auxiliares.

**¿Qué es `React.ReactNode`?**
Es el tipo que representa cualquier cosa que React puede renderizar: string, number, boolean, null, undefined, JSX, o un array de estos.

**¿Cuándo uso `<Fragment>` con key vs `<>`?**
Usa `<Fragment key={...}>` cuando necesitas pasar una key (en listas). La sintaxis corta `<>` no acepta props.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "JSX es HTML dentro de JavaScript" | JSX es una **extensión de sintaxis** de JavaScript que se **parece** a HTML pero se transpila a llamadas `jsx()` |
| "Necesitas importar React para usar JSX" | Desde React 17 con la nueva transformación de JSX, **no es necesario** |
| "El índice del array es una buena key" | El índice solo es aceptable para listas **estáticas** que nunca cambian de orden |
| "Los estilos inline en JSX se escriben como strings" | Se escriben como **objetos JavaScript** con propiedades en **camelCase** |
| "Puedes usar `class` en JSX" | Debes usar **`className`** porque `class` es palabra reservada en JS |
| "`{0 && <X />}` no renderiza nada" | **Sí renderiza** el número `0`. Hay que usar `{count > 0 && <X />}` |

---

## Checklist de comprensión

- [ ] Puedo explicar qué es JSX y cómo se transpila
- [ ] Conozco las diferencias entre atributos HTML y JSX
- [ ] Sé aplicar renderizado condicional con ternario, `&&` y early return
- [ ] Entiendo la importancia de las keys en listas y cuándo no usar el índice
- [ ] Puedo escribir estilos inline como objetos JavaScript
- [ ] Sé cuándo usar Fragment largo (`<Fragment key={}>`) vs corto (`<>`)
- [ ] Conozco la trampa del `{0 && <Componente />}`
- [ ] Entiendo la diferencia entre expresiones y sentencias en JSX

---

> **Anterior:** [02 - Entorno de desarrollo](./02-entorno-desarrollo.md) | **Siguiente módulo:** [02 - JavaScript para React](../02-javascript/README.md)
