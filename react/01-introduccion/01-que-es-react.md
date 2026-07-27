# 01 - ¿Qué es React?

## Tabla de contenidos

1. [Introducción](#introducción)
2. [Definición de React](#definición-de-react)
3. [Historia y evolución](#historia-y-evolución)
4. [Filosofía declarativa vs imperativa](#filosofía-declarativa-vs-imperativa)
5. [El Virtual DOM](#el-virtual-dom)
6. [Proceso de reconciliación](#proceso-de-reconciliación)
7. [Componentes: la unidad fundamental](#componentes-la-unidad-fundamental)
8. [Ecosistema de React](#ecosistema-de-react)
9. [React vs otros frameworks](#react-vs-otros-frameworks)
10. [Cuándo usar React](#cuándo-usar-react)
11. [Ejercicios](#ejercicios)
12. [FAQ](#faq)
13. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

React nació en Facebook (ahora Meta) en 2013 y se ha convertido en la tecnología dominante para construir interfaces de usuario en la web. Según la encuesta State of JS 2024, React sigue siendo la biblioteca de UI más utilizada del mundo, con un ecosistema maduro y una comunidad enorme.

Este documento explica **qué es React**, **cómo funciona internamente** y **por qué la industria lo adoptó masivamente**.

---

## Definición de React

React es una **biblioteca de JavaScript de código abierto** para construir interfaces de usuario basadas en componentes. Sus características fundamentales son:

| Característica | Descripción |
|---|---|
| **Declarativo** | Describes *qué* quieres mostrar, no *cómo* manipular el DOM |
| **Basado en componentes** | La UI se divide en piezas reutilizables e independientes |
| **Unidireccional** | Los datos fluyen de componentes padre a hijo (top-down) |
| **Universal** | Funciona en web (ReactDOM), móvil (React Native), y más |

```typescript
// Un componente React mínimo en TypeScript
// Define una función que retorna JSX (la descripción de la UI)
const Saludo = (): JSX.Element => {
  return <h1>¡Hola, mundo!</h1>;
};
```

React **no es** un framework completo como Angular. No incluye enrutamiento, manejo de estado global ni herramientas de build por defecto. Para eso existen soluciones complementarias como Next.js, React Router, Zustand, etc.

---

## Historia y evolución

```mermaid
timeline
    title Evolución de React
    2011 : Jordan Walke crea FaxJS (precursor de React) en Facebook
    2013 : React se libera como open source (v0.3)
    2015 : React Native para apps móviles
    2016 : React v15 - Mejoras de rendimiento
    2017 : React v16 - Fiber (nuevo motor de reconciliación)
    2018 : React v16.8 - Hooks (revolución en la API)
    2020 : React v17 - Sin nuevas features, mejoras internas
    2022 : React v18 - Concurrent Mode, Suspense, useTransition
    2024 : React v19 - Server Components estable, use() hook
    2025 : React continúa evolucionando con React Compiler
```

### Hitos clave

| Versión | Año | Innovación principal |
|---|---|---|
| v0.3 | 2013 | Lanzamiento open source |
| v16.0 | 2017 | **Fiber**: nuevo algoritmo de reconciliación |
| v16.8 | 2019 | **Hooks**: `useState`, `useEffect` — fin de los class components |
| v18.0 | 2022 | **Concurrent rendering**: renderizado interrumpible |
| v19.0 | 2024 | **Server Components** estables, hook `use()` |

---

## Filosofía declarativa vs imperativa

### Enfoque imperativo (vanilla JS)

```typescript
// Imperativo: describes CÓMO manipular el DOM paso a paso
const container = document.getElementById("app")!;

// Crear el elemento manualmente
const titulo = document.createElement("h1");
titulo.textContent = "Contador: 0";
container.appendChild(titulo);

// Crear el botón y adjuntar el evento
const boton = document.createElement("button");
boton.textContent = "Incrementar";
let contador = 0;
boton.addEventListener("click", () => {
  contador++;
  titulo.textContent = `Contador: ${contador}`; // Actualizar manualmente
});
container.appendChild(boton);
```

### Enfoque declarativo (React)

```typescript
import { useState } from "react";

// Declarativo: describes QUÉ quieres ver en pantalla
// React se encarga del CÓMO (manipulación del DOM)
const Contador = (): JSX.Element => {
  const [contador, setContador] = useState<number>(0);

  return (
    <div>
      <h1>Contador: {contador}</h1>
      <button onClick={() => setContador(contador + 1)}>
        Incrementar
      </button>
    </div>
  );
};
```

### Comparación

| Aspecto | Imperativo | Declarativo (React) |
|---|---|---|
| Enfoque | Describes los pasos para manipular el DOM | Describes el resultado deseado |
| Mantenimiento | Difícil de escalar | Modular y predecible |
| Estado | Manual, propenso a errores | Gestionado por React |
| Reutilización | Baja | Alta (componentes) |

---

## El Virtual DOM

El **Virtual DOM** (VDOM) es una representación ligera en memoria del DOM real. Es un árbol de objetos JavaScript que React utiliza internamente para calcular los cambios mínimos necesarios antes de tocar el DOM del navegador.

### ¿Por qué existe?

Manipular el DOM real es **costoso** en términos de rendimiento. Cada cambio en el DOM puede disparar:

1. **Recálculo de estilos** (Style recalculation)
2. **Reflow** (recalcular posiciones y tamaños)
3. **Repaint** (redibujar píxeles en pantalla)

El Virtual DOM permite a React **agrupar** (batch) múltiples cambios y aplicarlos de golpe.

### Diagrama del flujo

```mermaid
flowchart TD
    A[Estado cambia] --> B[React crea nuevo Virtual DOM]
    B --> C[Diffing: compara VDOM anterior vs nuevo]
    C --> D[Calcula los cambios mínimos]
    D --> E[Aplica cambios al DOM real - Commit Phase]
    E --> F[El navegador repinta la pantalla]

    style A fill:#e74c3c,color:#fff
    style B fill:#3498db,color:#fff
    style C fill:#f39c12,color:#fff
    style D fill:#f39c12,color:#fff
    style E fill:#2ecc71,color:#fff
    style F fill:#9b59b6,color:#fff
```

### Estructura interna del Virtual DOM

```typescript
// Lo que escribes en JSX:
const elemento = <h1 className="titulo">Hola</h1>;

// Lo que React crea internamente (simplificado):
const elementoVDOM = {
  type: "h1",                    // Tipo de elemento
  props: {                       // Propiedades del elemento
    className: "titulo",
    children: "Hola",            // Contenido hijo
  },
  key: null,                     // Clave para reconciliación
  ref: null,                     // Referencia al DOM
};
```

### Aclaraciones importantes

> **Mito:** "El Virtual DOM es más rápido que el DOM real."
>
> **Realidad:** El Virtual DOM añade una capa de abstracción (overhead). Su ventaja no es la velocidad bruta, sino que permite **calcular actualizaciones eficientes** automáticamente, evitando que el desarrollador tenga que optimizar manualmente cada cambio en el DOM.

---

## Proceso de reconciliación

La **reconciliación** (reconciliation) es el algoritmo que React usa para comparar dos árboles del Virtual DOM y determinar qué cambió. Desde React 16, este algoritmo se llama **Fiber**.

### Reglas del algoritmo de diffing

1. **Elementos de diferente tipo** generan árboles completamente nuevos.
2. **Elementos del mismo tipo** se actualizan in-place (solo se modifican los atributos que cambiaron).
3. Las **keys** permiten a React identificar qué elementos de una lista cambiaron, se agregaron o se eliminaron.

```mermaid
flowchart LR
    subgraph "VDOM Anterior"
        A1["div"] --> B1["h1: Hola"]
        A1 --> C1["p: Texto antiguo"]
    end

    subgraph "VDOM Nuevo"
        A2["div"] --> B2["h1: Hola"]
        A2 --> C2["p: Texto nuevo"]
    end

    C1 -.->|"Diffing: solo 'p' cambió"| C2

    style C1 fill:#e74c3c,color:#fff
    style C2 fill:#2ecc71,color:#fff
```

### Fiber: el motor de reconciliación

**Fiber** (React 16+) mejoró la reconciliación al hacerla **interrumpible**:

| Característica | Reconciliación antigua (Stack) | Fiber |
|---|---|---|
| Ejecución | Síncrona, bloqueante | Asíncrona, interrumpible |
| Prioridad | Sin prioridades | Asigna prioridades a actualizaciones |
| Animaciones | Podían bloquearse | Fluidas gracias a la priorización |
| Concurrent Mode | No soportado | Base del renderizado concurrente |

```typescript
// Ejemplo: useTransition permite marcar actualizaciones como de baja prioridad
import { useState, useTransition } from "react";

const BusquedaConTransicion = (): JSX.Element => {
  const [query, setQuery] = useState<string>("");
  const [resultados, setResultados] = useState<string[]>([]);
  const [isPending, startTransition] = useTransition();

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>): void => {
    // Actualización urgente: actualizar el input inmediatamente
    setQuery(e.target.value);

    // Actualización de baja prioridad: puede interrumpirse
    startTransition(() => {
      const nuevosResultados = filtrarResultados(e.target.value);
      setResultados(nuevosResultados);
    });
  };

  return (
    <div>
      <input value={query} onChange={handleChange} />
      {isPending && <p>Cargando...</p>}
      <ul>
        {resultados.map((r) => (
          <li key={r}>{r}</li>
        ))}
      </ul>
    </div>
  );
};

// Función auxiliar de ejemplo
function filtrarResultados(query: string): string[] {
  // Simulación de filtro costoso
  return ["resultado1", "resultado2"].filter((r) => r.includes(query));
}
```

---

## Componentes: la unidad fundamental

Todo en React es un **componente**. Un componente es una función (o clase, en desuso) que recibe datos (props) y retorna una descripción de lo que debe mostrarse en pantalla (JSX).

### Anatomía de un componente

```typescript
// Definición de las props que acepta el componente
interface TarjetaUsuarioProps {
  nombre: string;
  email: string;
  avatar?: string; // Prop opcional
}

// Componente funcional tipado
const TarjetaUsuario = ({ nombre, email, avatar }: TarjetaUsuarioProps): JSX.Element => {
  return (
    <article className="tarjeta">
      {/* Renderizado condicional del avatar */}
      {avatar && <img src={avatar} alt={`Avatar de ${nombre}`} />}
      <h2>{nombre}</h2>
      <p>{email}</p>
    </article>
  );
};

// Uso del componente
const App = (): JSX.Element => {
  return (
    <main>
      <TarjetaUsuario
        nombre="Ana García"
        email="ana@ejemplo.com"
        avatar="/avatars/ana.jpg"
      />
      <TarjetaUsuario nombre="Luis Pérez" email="luis@ejemplo.com" />
    </main>
  );
};
```

### Jerarquía de componentes

```mermaid
graph TD
    App --> Header
    App --> Main
    App --> Footer

    Header --> Logo
    Header --> Navegacion

    Main --> ListaProductos
    ListaProductos --> TarjetaProducto1[TarjetaProducto]
    ListaProductos --> TarjetaProducto2[TarjetaProducto]
    ListaProductos --> TarjetaProducto3[TarjetaProducto]

    TarjetaProducto1 --> Boton1[Boton]
    TarjetaProducto2 --> Boton2[Boton]
    TarjetaProducto3 --> Boton3[Boton]

    Footer --> LinksRedes
```

---

## Ecosistema de React

React por sí solo es solo la capa de vista. El ecosistema complementa lo que React no incluye:

### Herramientas esenciales

| Categoría | Herramienta | Descripción |
|---|---|---|
| **Meta-framework** | Next.js 15 | SSR, SSG, App Router, Server Components |
| **Bundler** | Vite | Build tool ultrarrápido basado en ESBuild y Rollup |
| **Estado global** | Zustand, Jotai | Manejo de estado simple y escalable |
| **Estado servidor** | TanStack Query | Caché, sincronización y fetching de datos del servidor |
| **Formularios** | React Hook Form + Zod | Formularios performantes con validación por esquema |
| **Estilos** | Tailwind CSS, CSS Modules | Estilado moderno sin conflictos de nombres |
| **Routing** | React Router, TanStack Router | Enrutamiento para SPAs (sin Next.js) |
| **Testing** | Vitest, Testing Library | Tests unitarios y de integración |
| **Animaciones** | Framer Motion | Animaciones declarativas |

### Diagrama del ecosistema

```mermaid
graph TD
    React["React (Core)"] --> ReactDOM["ReactDOM (Web)"]
    React --> ReactNative["React Native (Móvil)"]

    ReactDOM --> Vite["Vite (SPA)"]
    ReactDOM --> NextJS["Next.js (Full-stack)"]
    ReactDOM --> Remix["Remix"]

    NextJS --> ServerComponents["Server Components"]
    NextJS --> ServerActions["Server Actions"]
    NextJS --> AppRouter["App Router"]

    React --> Estado["Estado"]
    Estado --> Zustand
    Estado --> Jotai
    Estado --> TanStackQuery["TanStack Query"]

    React --> UI["UI / Estilos"]
    UI --> Tailwind["Tailwind CSS"]
    UI --> ShadcnUI["shadcn/ui"]

    React --> Testing["Testing"]
    Testing --> Vitest
    Testing --> Playwright
```

---

## React vs otros frameworks

| Característica | React | Angular | Vue | Svelte |
|---|---|---|---|---|
| **Tipo** | Biblioteca | Framework completo | Framework progresivo | Compilador |
| **Lenguaje** | JSX/TSX | TypeScript (obligatorio) | SFC (.vue) | Svelte syntax |
| **Virtual DOM** | Sí | No (Incremental DOM) | Sí | No (compilación) |
| **Curva de aprendizaje** | Media | Alta | Baja-Media | Baja |
| **Ecosistema** | Enorme, fragmentado | Integrado | Mediano | Creciendo |
| **Mercado laboral** | Dominante | Fuerte (enterprise) | Creciente | Nicho |
| **Empresa detrás** | Meta | Google | Comunidad (Evan You) | Comunidad (Rich Harris) |
| **SSR nativo** | Next.js, Remix | Angular Universal | Nuxt | SvelteKit |

### ¿Por qué React domina el mercado?

1. **Madurez**: más de 10 años de evolución.
2. **Comunidad**: la más grande del ecosistema frontend.
3. **Mercado laboral**: la mayor demanda de empleo en frontend.
4. **Flexibilidad**: se adapta a cualquier arquitectura.
5. **Meta-frameworks**: Next.js es el framework full-stack más popular.
6. **React Native**: reutilización de conocimiento para apps móviles.

---

## Cuándo usar React

### Ideal para

- Aplicaciones web complejas con mucha interactividad (dashboards, e-commerce, SaaS).
- Proyectos que necesitan SSR/SSG (con Next.js).
- Equipos grandes que necesitan componentización estricta.
- Empresas que buscan talento fácilmente disponible.

### Quizás no ideal para

- Landing pages estáticas simples (HTML + CSS puro es suficiente).
- Prototipos muy rápidos donde un generador estático basta.
- Proyectos donde el bundle size mínimo es crítico (considerar Svelte o Preact).

---

## Ejercicios

### Ejercicio 1: Investigación

Investiga y responde por escrito:
1. ¿Qué empresa creó React y en qué año?
2. ¿Cuál es la diferencia entre una biblioteca y un framework?
3. Nombra tres beneficios del Virtual DOM.
4. ¿Qué versión de React introdujo los Hooks?

### Ejercicio 2: Análisis de componentes

Dado este diseño de una página de e-commerce, identifica al menos 8 componentes que crearías:

```
┌──────────────────────────────────────┐
│ Header (Logo + Navegación + Carrito) │
├──────────────────────────────────────┤
│ Banner principal                     │
├──────────────────────────────────────┤
│ Filtros     │  Lista de productos    │
│             │  ┌─────┐ ┌─────┐      │
│             │  │Prod1│ │Prod2│      │
│             │  └─────┘ └─────┘      │
│             │  ┌─────┐ ┌─────┐      │
│             │  │Prod3│ │Prod4│      │
│             │  └─────┘ └─────┘      │
├──────────────────────────────────────┤
│ Footer                               │
└──────────────────────────────────────┘
```

### Ejercicio 3: Imperativo vs Declarativo

Reescribe este código imperativo en pseudocódigo declarativo (estilo React):

```typescript
// Código imperativo
const lista = document.createElement("ul");
const datos = ["React", "Vue", "Angular"];
datos.forEach((item) => {
  const li = document.createElement("li");
  li.textContent = item;
  lista.appendChild(li);
});
document.body.appendChild(lista);
```

---

## FAQ

**¿React sigue siendo relevante en 2025-2026?**
Absolutamente. React domina el mercado laboral frontend y su ecosistema (especialmente Next.js) continúa creciendo. La inversión de Meta y la comunidad garantizan su relevancia a largo plazo.

**¿Necesito aprender class components?**
No es prioritario. Desde React 16.8 (2019), los **hooks** reemplazaron a los class components. Sin embargo, podrías encontrar class components en proyectos legacy.

**¿Qué es React Server Components?**
Los Server Components (RSC) son componentes que se ejecutan **solo en el servidor**. No envían JavaScript al navegador, lo que reduce el bundle size. Son la base de la arquitectura de Next.js 13+.

**¿React es difícil de aprender?**
La curva inicial es moderada. Lo más desafiante no es React en sí, sino dominar JavaScript/TypeScript modernos y entender conceptos como el estado, la inmutabilidad y el flujo de datos unidireccional.

**¿Puedo usar React sin TypeScript?**
Sí, pero no es recomendable para proyectos profesionales. TypeScript previene errores en tiempo de compilación y mejora drásticamente la experiencia de desarrollo con autocompletado.

---

## Errores comunes en entrevistas

| Pregunta | Respuesta incorrecta | Respuesta correcta |
|---|---|---|
| ¿Qué es React? | "Es un framework para hacer páginas web" | "Es una **biblioteca** de JavaScript para construir interfaces de usuario basadas en componentes" |
| ¿Cómo funciona el Virtual DOM? | "Reemplaza el DOM real" | "Es una representación en memoria del DOM. React compara versiones (diffing) y aplica solo los cambios mínimos al DOM real" |
| ¿Por qué usar React? | "Porque es el más popular" | "Por su modelo declarativo, composición de componentes, flujo de datos unidireccional y ecosistema maduro" |
| ¿Qué es la reconciliación? | "Es cuando React renderiza" | "Es el algoritmo (Fiber) que compara dos árboles del Virtual DOM para determinar los cambios mínimos necesarios" |
| ¿React es reactivo? | "Sí, por eso se llama React" | "React usa un modelo **pull-based**: se re-renderiza cuando el estado cambia, no es reactivo fino como Solid.js o Svelte" |
| ¿Qué son los Hooks? | "Son funciones para usar estado" | "Son funciones que permiten usar estado, efectos y otras características de React en componentes funcionales, eliminando la necesidad de clases" |

---

## Checklist de comprensión

- [ ] Puedo explicar qué es React sin usar la palabra "framework"
- [ ] Entiendo la diferencia entre programación declarativa e imperativa
- [ ] Puedo dibujar el flujo del Virtual DOM (estado -> VDOM -> diffing -> DOM real)
- [ ] Conozco las versiones clave de React y sus innovaciones
- [ ] Puedo nombrar al menos 5 herramientas del ecosistema React
- [ ] Entiendo qué es Fiber y por qué se creó
- [ ] Sé cuándo React es (y no es) la mejor opción

---

## Enlaces útiles

- [React - Documentación oficial](https://react.dev/)
- [React - Blog oficial](https://react.dev/blog)
- [Overreacted (blog de Dan Abramov)](https://overreacted.io/)
- [State of JS 2024](https://stateofjs.com/)
- [React Fiber Architecture](https://github.com/acdlite/react-fiber-architecture)

---

> **Siguiente:** [02 - Entorno de desarrollo](./02-entorno-desarrollo.md)
