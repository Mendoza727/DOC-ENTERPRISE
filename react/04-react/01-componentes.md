# 01 - Componentes en React

## Tabla de contenidos

1. [Introducción](#introducción)
2. [¿Qué es un componente?](#qué-es-un-componente)
3. [Componentes funcionales](#componentes-funcionales)
4. [Props](#props)
5. [Children](#children)
6. [Keys](#keys)
7. [Fragmentos](#fragmentos)
8. [Composición de componentes](#composición-de-componentes)
9. [Convenciones y buenas prácticas](#convenciones-y-buenas-prácticas)
10. [Ejercicios](#ejercicios)
11. [FAQ](#faq)
12. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

Los **componentes** son la unidad fundamental de React. Toda interfaz de usuario en React se construye a partir de componentes reutilizables que se combinan como bloques de construcción. En React moderno, los componentes son siempre **funciones**.

---

## ¿Qué es un componente?

Un componente es una **función de JavaScript/TypeScript** que:
1. Recibe datos de entrada (**props**)
2. Retorna **JSX** (la descripción de lo que debe mostrarse en pantalla)

```mermaid
flowchart LR
    A["Props (datos)"] --> B["Componente (función)"]
    B --> C["JSX (UI)"]

    style A fill:#3498db,color:#fff
    style B fill:#2ecc71,color:#fff
    style C fill:#e74c3c,color:#fff
```

```typescript
// Un componente es simplemente una función que retorna JSX
const Saludo = (): JSX.Element => {
  return <h1>¡Hola, mundo!</h1>;
};

// Un componente con props
interface SaludoPersonalProps {
  nombre: string;
}

const SaludoPersonal = ({ nombre }: SaludoPersonalProps): JSX.Element => {
  return <h1>¡Hola, {nombre}!</h1>;
};

// Usar los componentes
const App = (): JSX.Element => {
  return (
    <main>
      <Saludo />
      <SaludoPersonal nombre="Ana" />
      <SaludoPersonal nombre="Luis" />
    </main>
  );
};
```

### Componentes funcionales vs Class components

| Aspecto | Funcional (moderno) | Class (legacy) |
|---|---|---|
| Sintaxis | Función | Clase ES6 |
| Estado | `useState` | `this.state` |
| Efectos | `useEffect` | lifecycle methods |
| Rendimiento | Mejor (menos overhead) | Más pesado |
| Legibilidad | Más simple | Más verboso |
| **Estado actual** | **Estándar** | **Legacy (no usar)** |

> En React moderno (2019+), **solo se usan componentes funcionales**. Los class components son código legacy.

---

## Componentes funcionales

```typescript
// Componente sin props
const Logo = (): JSX.Element => {
  return (
    <div className="logo">
      <img src="/logo.svg" alt="Logo" />
    </div>
  );
};

// Componente con props tipadas
interface TarjetaProductoProps {
  nombre: string;
  precio: number;
  imagen: string;
  enStock: boolean;
  descuento?: number; // Prop opcional
}

const TarjetaProducto = ({
  nombre,
  precio,
  imagen,
  enStock,
  descuento,
}: TarjetaProductoProps): JSX.Element => {
  // Lógica del componente (cálculos, transformaciones)
  const precioFinal = descuento
    ? precio * (1 - descuento / 100)
    : precio;

  // Retorna JSX
  return (
    <article className="tarjeta-producto">
      <img src={imagen} alt={nombre} />
      <h3>{nombre}</h3>
      <div className="precios">
        {descuento && (
          <span className="precio-original">${precio.toFixed(2)}</span>
        )}
        <span className="precio-final">${precioFinal.toFixed(2)}</span>
      </div>
      {!enStock && <span className="badge-agotado">Agotado</span>}
    </article>
  );
};
```

### Reglas de un componente

1. **Nombre en PascalCase**: `MiComponente`, no `miComponente`.
2. **Retorna JSX**: siempre retorna un único elemento raíz.
3. **Puro**: dado los mismos props, produce el mismo resultado.
4. **Sin efectos secundarios en el render**: no hacer fetch, no modificar variables externas directamente en el cuerpo.

---

## Props

Las **props** (propiedades) son los datos que un componente padre pasa a un componente hijo. Son **de solo lectura** (inmutables).

```typescript
// Definir las props con una interface
interface AvatarProps {
  src: string;
  alt: string;
  tamaño?: "sm" | "md" | "lg";  // Prop opcional con valores restringidos
  online?: boolean;
}

// Destructuring de props con valores por defecto
const Avatar = ({
  src,
  alt,
  tamaño = "md",      // Valor por defecto
  online = false,
}: AvatarProps): JSX.Element => {
  const tamaños = { sm: 32, md: 48, lg: 64 };

  return (
    <div className="avatar-wrapper">
      <img
        src={src}
        alt={alt}
        width={tamaños[tamaño]}
        height={tamaños[tamaño]}
        className={`avatar avatar-${tamaño}`}
      />
      {online && <span className="indicador-online" />}
    </div>
  );
};

// Usar el componente pasando props
const Perfil = (): JSX.Element => {
  return (
    <div>
      <Avatar src="/avatars/ana.jpg" alt="Ana" tamaño="lg" online />
      <Avatar src="/avatars/luis.jpg" alt="Luis" />
    </div>
  );
};
```

### Props como callbacks

```typescript
// Pasar funciones como props para comunicación hijo → padre
interface BotonProps {
  texto: string;
  onClick: () => void;
  onHover?: (esHover: boolean) => void;
}

const Boton = ({ texto, onClick, onHover }: BotonProps): JSX.Element => {
  return (
    <button
      onClick={onClick}
      onMouseEnter={() => onHover?.(true)}
      onMouseLeave={() => onHover?.(false)}
    >
      {texto}
    </button>
  );
};

// Padre: recibe la notificación del hijo
const Toolbar = (): JSX.Element => {
  const handleGuardar = (): void => {
    console.log("Guardando...");
  };

  return (
    <div>
      <Boton texto="Guardar" onClick={handleGuardar} />
      <Boton texto="Cancelar" onClick={() => console.log("Cancelado")} />
    </div>
  );
};
```

### Flujo de datos unidireccional

```mermaid
flowchart TD
    A["Componente Padre"] -->|"props (datos)"| B["Componente Hijo"]
    B -->|"callbacks (eventos)"| A
    A -->|"props"| C["Otro Hijo"]

    style A fill:#3498db,color:#fff
    style B fill:#2ecc71,color:#fff
    style C fill:#2ecc71,color:#fff
```

---

## Children

La prop especial `children` representa el contenido que se pasa **entre las etiquetas** de un componente.

```typescript
// Componente que usa children
interface CardProps {
  titulo: string;
  className?: string;
  children: React.ReactNode; // Acepta cualquier contenido renderizable
}

const Card = ({ titulo, className, children }: CardProps): JSX.Element => {
  return (
    <div className={`card ${className ?? ""}`}>
      <h2 className="card-titulo">{titulo}</h2>
      <div className="card-body">
        {children}  {/* Lo que se pase entre las etiquetas */}
      </div>
    </div>
  );
};

// Uso: el contenido entre <Card> y </Card> es children
const App = (): JSX.Element => {
  return (
    <Card titulo="Mi tarjeta">
      <p>Este párrafo es el children.</p>
      <button>Y este botón también.</button>
    </Card>
  );
};
```

### Patrones con children

```typescript
// Layout component: estructura general de la página
interface LayoutProps {
  children: React.ReactNode;
}

const Layout = ({ children }: LayoutProps): JSX.Element => {
  return (
    <div className="layout">
      <header><nav>Navegación</nav></header>
      <main>{children}</main>
      <footer>Footer</footer>
    </div>
  );
};

// Slots: múltiples áreas de contenido mediante props
interface PageLayoutProps {
  sidebar: React.ReactNode;
  children: React.ReactNode;
  footer?: React.ReactNode;
}

const PageLayout = ({ sidebar, children, footer }: PageLayoutProps): JSX.Element => {
  return (
    <div className="page-layout">
      <aside>{sidebar}</aside>
      <main>{children}</main>
      {footer && <footer>{footer}</footer>}
    </div>
  );
};

// Uso con slots
const Dashboard = (): JSX.Element => {
  return (
    <PageLayout
      sidebar={<nav>Menú lateral</nav>}
      footer={<p>Pie de página</p>}
    >
      <h1>Dashboard</h1>
      <p>Contenido principal</p>
    </PageLayout>
  );
};
```

---

## Keys

Las **keys** son identificadores únicos que React usa para rastrear elementos en listas. Son esenciales para que React pueda actualizar eficientemente la UI.

```typescript
interface Tarea {
  id: number;
  texto: string;
  completada: boolean;
}

const ListaTareas = ({ tareas }: { tareas: Tarea[] }): JSX.Element => {
  return (
    <ul>
      {tareas.map((tarea) => (
        // key debe ser única, estable y no el índice del array
        <li key={tarea.id} className={tarea.completada ? "completada" : ""}>
          {tarea.texto}
        </li>
      ))}
    </ul>
  );
};
```

### Reglas de las keys

| Regla | Correcto | Incorrecto |
|---|---|---|
| Usar ID único del dato | `key={usuario.id}` | `key={Math.random()}` |
| Estable entre renders | `key={producto.sku}` | `key={Date.now()}` |
| Única entre hermanos | ID de la BD | Índice del array (generalmente) |

### ¿Por qué no usar el índice como key?

```typescript
// PROBLEMA con índice como key:
// Si la lista se reordena, filtra o se inserta un elemento al inicio,
// React confunde qué elementos cambiaron y causa bugs visuales.

// INCORRECTO para listas dinámicas:
{tareas.map((tarea, index) => (
  <li key={index}>{tarea.texto}</li> // Bug si la lista cambia
))}

// CORRECTO:
{tareas.map((tarea) => (
  <li key={tarea.id}>{tarea.texto}</li> // Siempre correcto
))}

// EXCEPCIÓN: el índice es aceptable SOLO para listas estáticas que nunca cambian
const diasSemana = ["Lun", "Mar", "Mié", "Jue", "Vie", "Sáb", "Dom"];
{diasSemana.map((dia, i) => <span key={i}>{dia}</span>)}
```

---

## Fragmentos

Los **Fragments** permiten retornar múltiples elementos sin añadir nodos extras al DOM.

```typescript
import { Fragment } from "react";

// Sintaxis corta (más común, no acepta props)
const InfoUsuario = (): JSX.Element => {
  return (
    <>
      <h1>Ana García</h1>
      <p>Desarrolladora Frontend</p>
      <p>Madrid, España</p>
    </>
  );
};

// Sintaxis larga (necesaria cuando usas key)
interface Termino {
  id: number;
  palabra: string;
  definicion: string;
}

const Glosario = ({ terminos }: { terminos: Termino[] }): JSX.Element => {
  return (
    <dl>
      {terminos.map(({ id, palabra, definicion }) => (
        <Fragment key={id}>
          <dt>{palabra}</dt>
          <dd>{definicion}</dd>
        </Fragment>
      ))}
    </dl>
  );
};
```

---

## Composición de componentes

La **composición** es el patrón fundamental de React: construir componentes complejos a partir de componentes simples.

```typescript
// Componentes pequeños y reutilizables
const Badge = ({ texto, color }: { texto: string; color: string }): JSX.Element => (
  <span className={`badge badge-${color}`}>{texto}</span>
);

const Avatar = ({ src, nombre }: { src: string; nombre: string }): JSX.Element => (
  <img src={src} alt={nombre} className="avatar" />
);

const Timestamp = ({ fecha }: { fecha: Date }): JSX.Element => (
  <time dateTime={fecha.toISOString()}>
    {fecha.toLocaleDateString("es-ES")}
  </time>
);

// Composición: combinar componentes simples en uno complejo
interface ComentarioProps {
  autor: { nombre: string; avatar: string; rol: string };
  texto: string;
  fecha: Date;
}

const Comentario = ({ autor, texto, fecha }: ComentarioProps): JSX.Element => {
  return (
    <article className="comentario">
      <div className="comentario-header">
        <Avatar src={autor.avatar} nombre={autor.nombre} />
        <strong>{autor.nombre}</strong>
        <Badge texto={autor.rol} color="blue" />
        <Timestamp fecha={fecha} />
      </div>
      <p className="comentario-body">{texto}</p>
    </article>
  );
};
```

### Composición vs herencia

```mermaid
flowchart TD
    A{¿Cómo reutilizar lógica?} --> B["Composición (React)"]
    A --> C["Herencia (NO en React)"]

    B --> D["Combinar componentes<br/>como bloques"]
    B --> E["Props para personalizar"]
    B --> F["Children para contenido"]
    B --> G["Custom hooks para lógica"]

    C --> H["Evitar en React<br/>No usar class extends"]

    style B fill:#2ecc71,color:#fff
    style C fill:#e74c3c,color:#fff
```

> **En React, siempre usa composición, nunca herencia.** Esto es una decisión de diseño deliberada del equipo de React.

---

## Convenciones y buenas prácticas

### Estructura de un componente

```typescript
// 1. Imports
import { useState } from "react";
import { Button } from "@/components/ui";
import type { Usuario } from "@/types";
import styles from "./PerfilUsuario.module.css";

// 2. Tipos/Interfaces
interface PerfilUsuarioProps {
  usuario: Usuario;
  onEditar?: (id: number) => void;
}

// 3. Constantes y helpers (fuera del componente)
const ROLES_LABEL: Record<string, string> = {
  admin: "Administrador",
  user: "Usuario",
};

const formatearFecha = (fecha: Date): string => {
  return fecha.toLocaleDateString("es-ES");
};

// 4. El componente
const PerfilUsuario = ({ usuario, onEditar }: PerfilUsuarioProps): JSX.Element => {
  // 4a. Hooks (siempre al inicio)
  const [editando, setEditando] = useState(false);

  // 4b. Handlers
  const handleEditar = (): void => {
    setEditando(true);
    onEditar?.(usuario.id);
  };

  // 4c. Valores derivados / computados
  const rolLabel = ROLES_LABEL[usuario.rol] ?? usuario.rol;

  // 4d. Early returns
  if (!usuario) return <p>Usuario no encontrado</p>;

  // 4e. Return principal
  return (
    <div className={styles.perfil}>
      <h1>{usuario.nombre}</h1>
      <p>{rolLabel}</p>
      <Button onClick={handleEditar}>Editar</Button>
    </div>
  );
};

// 5. Export
export default PerfilUsuario;
// o: export { PerfilUsuario };
```

### Tabla de convenciones

| Convención | Ejemplo | Razón |
|---|---|---|
| PascalCase para componentes | `UserCard` | Diferencia componentes de HTML |
| Un componente por archivo | `UserCard.tsx` | Claridad y mantenibilidad |
| Props con interface | `interface UserCardProps` | Autocompletado y documentación |
| Handlers con `handle` | `handleClick` | Convención de nombres |
| Props callbacks con `on` | `onClick`, `onSubmit` | Convención de React |
| Exports nombrados | `export { UserCard }` | Mejor para refactoring |

---

## Ejercicios

### Ejercicio 1: Componente básico

Crea un componente `Badge` que acepte props `texto`, `variante` ("info" | "success" | "warning" | "error") y `tamaño` ("sm" | "md" | "lg").

### Ejercicio 2: Composición

Crea una jerarquía de componentes para una tarjeta de producto:
- `ProductCard` (contenedor)
- `ProductImage` (imagen con badge de descuento)
- `ProductInfo` (nombre, precio, rating)
- `AddToCartButton` (botón con estado de carga)

### Ejercicio 3: Lista con keys

Crea un componente `UserList` que reciba un array de usuarios y los renderice como una tabla HTML con columnas: Avatar, Nombre, Email, Rol, Acciones.

### Ejercicio 4: Layout con children y slots

Crea un componente `DashboardLayout` con header, sidebar, main (children) y footer como props separadas de tipo `React.ReactNode`.

---

## FAQ

**¿Cuándo debo crear un componente nuevo?**
Cuando un bloque de UI se repite, cuando un componente se vuelve demasiado largo (100+ líneas de JSX), o cuando un bloque tiene su propia lógica/estado independiente.

**¿Props o estado?**
Si el dato viene del padre, es una **prop**. Si el dato se origina y gestiona dentro del componente, es **estado**.

**¿Por qué los componentes deben ser puros?**
React puede renderizar componentes múltiples veces (StrictMode, Concurrent Mode). Si no son puros, pueden producir resultados inconsistentes.

**¿Qué pasa si no pongo key en una lista?**
React mostrará un warning en consola y usará el índice por defecto, lo que puede causar bugs difíciles de detectar al reordenar o filtrar la lista.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "Los componentes pueden ser funciones o clases" | En React moderno, **solo funciones**. Las clases son legacy |
| "Las props se pueden modificar" | Las props son **de solo lectura**. Para cambiar datos, usa estado |
| "El índice del array es una buena key" | Solo para listas **estáticas**. En listas dinámicas causa bugs |
| "Puedo mutar el estado directamente" | El estado es **inmutable**. Usa setState para crear nuevos valores |
| "Herencia es la forma de reutilizar en React" | **Composición** es el patrón de React. Nunca herencia de componentes |

---

## Checklist de comprensión

- [ ] Sé crear componentes funcionales con props tipadas
- [ ] Entiendo el flujo de datos unidireccional (props abajo, callbacks arriba)
- [ ] Puedo usar children y slots para composición flexible
- [ ] Aplico keys correctamente en listas dinámicas
- [ ] Uso Fragment cuando necesito múltiples elementos sin wrapper
- [ ] Sigo las convenciones de nombres y estructura de componentes
- [ ] Prefiero composición sobre herencia

---

> **Siguiente:** [02 - Estado y Eventos](./02-estado-eventos.md)
