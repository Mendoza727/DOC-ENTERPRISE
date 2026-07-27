# 05 - Módulos en JavaScript

## Tabla de contenidos

1. [Introducción](#introducción)
2. [Historia de los módulos en JavaScript](#historia-de-los-módulos-en-javascript)
3. [ES Modules (ESM)](#es-modules-esm)
4. [Named exports vs Default exports](#named-exports-vs-default-exports)
5. [Re-exports y Barrel files](#re-exports-y-barrel-files)
6. [Dynamic imports](#dynamic-imports)
7. [CommonJS (CJS)](#commonjs-cjs)
8. [ESM vs CommonJS](#esm-vs-commonjs)
9. [Módulos en React](#módulos-en-react)
10. [Organización de imports](#organización-de-imports)
11. [Path aliases](#path-aliases)
12. [Ejercicios](#ejercicios)
13. [FAQ](#faq)
14. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

Los módulos permiten dividir el código en archivos independientes con responsabilidades claras. En React, cada componente, hook, utilidad y tipo suele vivir en su propio módulo. Entender cómo funcionan `import`/`export` es fundamental para cualquier proyecto React.

---

## Historia de los módulos en JavaScript

```mermaid
timeline
    title Evolución de los sistemas de módulos en JS
    2009 : CommonJS (Node.js) - require/module.exports
    2011 : AMD (RequireJS) - define/require asíncrono
    2012 : UMD - Universal Module Definition
    2015 : ES Modules (ES6) - import/export nativo
    2020 : Node.js soporta ESM nativamente
    2024 : ESM es el estándar universal
```

| Sistema | Entorno | Sintaxis | Estado actual |
|---|---|---|---|
| **ES Modules** | Navegador + Node.js | `import/export` | **Estándar actual** |
| **CommonJS** | Node.js | `require/module.exports` | Legacy, aún presente |
| **AMD** | Navegador | `define/require` | Obsoleto |
| **UMD** | Universal | Wrapper compatible | Obsoleto |

---

## ES Modules (ESM)

### Named exports (exportaciones con nombre)

```typescript
// math.ts - Exportar múltiples valores con nombre
export const PI = 3.14159;

export const sumar = (a: number, b: number): number => a + b;

export const restar = (a: number, b: number): number => a - b;

export interface Punto {
  x: number;
  y: number;
}

// También se puede exportar al final del archivo
const multiplicar = (a: number, b: number): number => a * b;
const dividir = (a: number, b: number): number => {
  if (b === 0) throw new Error("División por cero");
  return a / b;
};

export { multiplicar, dividir };
```

### Named imports

```typescript
// app.ts - Importar named exports
import { sumar, restar, PI } from "./math";
// Importar tipos
import type { Punto } from "./math";

console.log(sumar(2, 3));  // 5
console.log(PI);            // 3.14159

const punto: Punto = { x: 10, y: 20 };
```

### Renombrar al importar

```typescript
// Renombrar para evitar conflictos de nombres
import { sumar as add, restar as subtract } from "./math";

console.log(add(2, 3));      // 5
console.log(subtract(5, 3)); // 2
```

### Importar todo el módulo (namespace import)

```typescript
// Importar todo bajo un namespace
import * as MathUtils from "./math";

console.log(MathUtils.sumar(2, 3)); // 5
console.log(MathUtils.PI);          // 3.14159
```

---

## Named exports vs Default exports

### Default export

Cada módulo puede tener **un solo** default export.

```typescript
// Button.tsx - Default export (un componente por archivo)
interface ButtonProps {
  texto: string;
  onClick: () => void;
}

const Button = ({ texto, onClick }: ButtonProps): JSX.Element => {
  return <button onClick={onClick}>{texto}</button>;
};

export default Button;
```

```typescript
// Importar default export - puedes usar cualquier nombre
import Button from "./Button";
import MiBoton from "./Button"; // Mismo componente, diferente nombre local
```

### Combinar default y named exports

```typescript
// api.ts - Default export + named exports
const apiClient = {
  baseUrl: "https://api.ejemplo.com",
  get: async (path: string) => fetch(`https://api.ejemplo.com${path}`),
  post: async (path: string, data: unknown) =>
    fetch(`https://api.ejemplo.com${path}`, {
      method: "POST",
      body: JSON.stringify(data),
    }),
};

// Named exports para tipos y utilidades específicas
export interface ApiResponse<T> {
  data: T;
  status: number;
}

export const API_ENDPOINTS = {
  USUARIOS: "/usuarios",
  PRODUCTOS: "/productos",
} as const;

// Default export para el cliente principal
export default apiClient;
```

```typescript
// Importar default + named del mismo módulo
import api, { ApiResponse, API_ENDPOINTS } from "./api";

const response: ApiResponse<Usuario[]> = await api.get(API_ENDPOINTS.USUARIOS);
```

### Comparación: ¿Cuándo usar cada uno?

| Aspecto | Named Export | Default Export |
|---|---|---|
| **Cantidad por archivo** | Ilimitados | Máximo 1 |
| **Nombre al importar** | Debe coincidir (o renombrar con `as`) | Libre (cualquier nombre) |
| **Autocompletado IDE** | Excelente | Limitado |
| **Refactoring** | Seguro (nombre vinculado) | Riesgo (nombre libre) |
| **Uso recomendado** | Utilidades, tipos, constantes, hooks | Componentes React (uno por archivo) |
| **Convención en React** | Hooks, utilidades, tipos | Componentes de página |

> **Recomendación moderna:** Muchos equipos prefieren usar **solo named exports** para consistencia y mejor autocompletado. Ambos estilos son válidos.

---

## Re-exports y Barrel files

### Re-export

Permite re-exportar desde otro módulo sin importar primero.

```typescript
// components/Button.tsx
export const Button = ({ texto }: { texto: string }): JSX.Element => {
  return <button>{texto}</button>;
};

// components/Input.tsx
export const Input = ({ label }: { label: string }): JSX.Element => {
  return <input placeholder={label} />;
};

// components/Modal.tsx
export const Modal = ({ children }: { children: React.ReactNode }): JSX.Element => {
  return <div className="modal">{children}</div>;
};
```

### Barrel file (index.ts)

Un **barrel file** centraliza las exportaciones de una carpeta en un solo punto de entrada.

```typescript
// components/index.ts - Barrel file
export { Button } from "./Button";
export { Input } from "./Input";
export { Modal } from "./Modal";

// También puedes re-exportar tipos
export type { ButtonProps } from "./Button";
export type { InputProps } from "./Input";
```

```typescript
// Uso: importar desde el barrel file (más limpio)
// ANTES (sin barrel file):
import { Button } from "@/components/Button";
import { Input } from "@/components/Input";
import { Modal } from "@/components/Modal";

// DESPUÉS (con barrel file):
import { Button, Input, Modal } from "@/components";
```

### Estructura de barrel files en un proyecto

```
src/
├── components/
│   ├── ui/
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── Modal.tsx
│   │   └── index.ts       ← barrel file de UI
│   ├── layout/
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   └── index.ts       ← barrel file de layout
│   └── index.ts            ← barrel file principal
├── hooks/
│   ├── useDebounce.ts
│   ├── useLocalStorage.ts
│   └── index.ts            ← barrel file de hooks
├── types/
│   ├── usuario.ts
│   ├── producto.ts
│   └── index.ts            ← barrel file de tipos
└── lib/
    ├── utils.ts
    ├── api.ts
    └── index.ts             ← barrel file de lib
```

### Precaución con barrel files

```typescript
// PROBLEMA: los barrel files pueden causar que se importe TODO el módulo
// incluso si solo necesitas un componente (tree-shaking puede fallar)

// Si tienes 50 componentes en components/index.ts y solo necesitas Button:
import { Button } from "@/components"; // Puede importar los 50 si el bundler no optimiza

// SOLUCIÓN: importar directamente cuando el rendimiento sea crítico
import { Button } from "@/components/ui/Button";
```

---

## Dynamic imports

Los **imports dinámicos** permiten cargar módulos bajo demanda (lazy loading), reduciendo el tamaño del bundle inicial.

```typescript
// Import dinámico: retorna una Promise
const cargarModulo = async (): Promise<void> => {
  // El módulo se carga solo cuando se ejecuta esta línea
  const { sumar } = await import("./math");
  console.log(sumar(2, 3));
};

// Condicional: cargar solo si se necesita
const procesarDatos = async (formato: string): Promise<void> => {
  if (formato === "csv") {
    const { parseCSV } = await import("./parsers/csv");
    parseCSV(datos);
  } else if (formato === "json") {
    const { parseJSON } = await import("./parsers/json");
    parseJSON(datos);
  }
};
```

### Dynamic imports en React (React.lazy)

```typescript
import { lazy, Suspense } from "react";

// Lazy loading de componentes: se cargan solo cuando se renderizan
const Dashboard = lazy(() => import("./pages/Dashboard"));
const Perfil = lazy(() => import("./pages/Perfil"));
const Ajustes = lazy(() => import("./pages/Ajustes"));

const App = (): JSX.Element => {
  return (
    <Suspense fallback={<p>Cargando página...</p>}>
      {/* El componente se descarga solo cuando la ruta coincide */}
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/perfil" element={<Perfil />} />
        <Route path="/ajustes" element={<Ajustes />} />
      </Routes>
    </Suspense>
  );
};
```

---

## CommonJS (CJS)

CommonJS es el sistema de módulos original de Node.js. Aunque está siendo reemplazado por ESM, aún se encuentra en muchas configuraciones y archivos de Node.js.

```typescript
// CommonJS: exportar
// archivo: utils.cjs
const sumar = (a, b) => a + b;
const PI = 3.14159;

module.exports = { sumar, PI };
// o: module.exports.sumar = sumar;
// o: exports.sumar = sumar;

// CommonJS: importar
const { sumar, PI } = require("./utils.cjs");
// o: const utils = require("./utils.cjs");
```

---

## ESM vs CommonJS

| Aspecto | ES Modules (ESM) | CommonJS (CJS) |
|---|---|---|
| **Sintaxis** | `import/export` | `require/module.exports` |
| **Carga** | Estática (compilación) | Dinámica (runtime) |
| **Top-level await** | Sí | No |
| **Tree-shaking** | Sí (análisis estático) | No (carga completa) |
| **Navegador** | Sí (nativo) | No |
| **Node.js** | Sí (desde v12+) | Sí (nativo) |
| **Extensión** | `.mjs` o `"type": "module"` | `.cjs` o default en Node |
| **React/Vite/Next.js** | **Estándar** | Legacy |

```mermaid
flowchart TD
    A{¿Qué proyecto?} --> B[React / Vite / Next.js]
    A --> C[Node.js puro]
    A --> D[Librería npm]

    B --> E["Siempre ESM<br/>import/export"]
    C --> F{¿Versión de Node?}
    F -->|"v12+"| G["ESM recomendado"]
    F -->|"Legacy"| H["CJS necesario"]
    D --> I["ESM + CJS<br/>(dual package)"]

    style E fill:#2ecc71,color:#fff
    style G fill:#2ecc71,color:#fff
    style H fill:#f39c12,color:#fff
```

---

## Módulos en React

### Un componente por archivo (convención)

```typescript
// UserCard.tsx - Un componente principal por archivo
import type { User } from "@/types";
import { Avatar } from "@/components/ui";
import { formatDate } from "@/lib/utils";
import styles from "./UserCard.module.css";

interface UserCardProps {
  user: User;
  onSelect?: (id: number) => void;
}

export const UserCard = ({ user, onSelect }: UserCardProps): JSX.Element => {
  return (
    <article className={styles.card} onClick={() => onSelect?.(user.id)}>
      <Avatar src={user.avatar} alt={user.nombre} />
      <h3>{user.nombre}</h3>
      <time>{formatDate(user.fechaRegistro)}</time>
    </article>
  );
};
```

### Importar solo tipos (import type)

```typescript
// import type: se elimina en compilación, no genera código JavaScript
import type { Usuario, Producto } from "@/types";
import type { ChangeEvent, FormEvent } from "react";

// import inline type (TypeScript 5+)
import { useState, type Dispatch, type SetStateAction } from "react";
```

---

## Organización de imports

### Orden recomendado

```typescript
// 1. Módulos de Node.js / runtime (raro en React)
import path from "node:path";

// 2. Bibliotecas externas (node_modules)
import { useState, useEffect } from "react";
import { useRouter } from "next/navigation";
import { z } from "zod";

// 3. Alias internos (@/)
import { Button } from "@/components/ui";
import { useAuth } from "@/hooks";
import type { Usuario } from "@/types";

// 4. Imports relativos
import { validarEmail } from "../utils";
import { FormularioLogin } from "./FormularioLogin";

// 5. Estilos
import styles from "./Page.module.css";
import "./globals.css";
```

### Automatizar el orden con ESLint

```json
// eslint.config.js - Regla para ordenar imports
{
  "rules": {
    "import/order": [
      "error",
      {
        "groups": [
          "builtin",
          "external",
          "internal",
          "parent",
          "sibling",
          "index"
        ],
        "newlines-between": "always",
        "alphabetize": { "order": "asc" }
      }
    ]
  }
}
```

---

## Path aliases

Los **path aliases** evitan imports relativos largos y frágiles.

```typescript
// SIN alias (frágil, difícil de leer)
import { Button } from "../../../components/ui/Button";
import { useAuth } from "../../../hooks/useAuth";

// CON alias (limpio, mantenible)
import { Button } from "@/components/ui/Button";
import { useAuth } from "@/hooks/useAuth";
```

### Configurar alias en tsconfig.json

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@/components/*": ["./src/components/*"],
      "@/hooks/*": ["./src/hooks/*"],
      "@/lib/*": ["./src/lib/*"],
      "@/types/*": ["./src/types/*"]
    }
  }
}
```

### Configurar alias en vite.config.ts

```typescript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import path from "node:path";

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
});
```

---

## Ejercicios

### Ejercicio 1: Organizar módulos

Dada la siguiente estructura, crea los barrel files (index.ts) para que los imports funcionen:

```typescript
// Objetivo: poder importar así
import { Button, Input, Modal } from "@/components/ui";
import { useDebounce, useFetch } from "@/hooks";
import type { Usuario, Producto } from "@/types";
```

### Ejercicio 2: Refactorizar imports

Refactoriza este archivo para que los imports estén correctamente organizados:

```typescript
import "./styles.css";
import { z } from "zod";
import { useState } from "react";
import { Button } from "../../components/ui/Button";
import type { User } from "../../types/user";
import { useRouter } from "next/navigation";
import { formatDate } from "../../lib/utils";
```

### Ejercicio 3: Dynamic imports

Crea un componente que cargue dinámicamente tres pestañas (General, Seguridad, Notificaciones) usando `React.lazy` y `Suspense`.

### Ejercicio 4: ESM vs CJS

Convierte este módulo CommonJS a ES Modules:

```javascript
const axios = require("axios");
const { API_URL } = require("./config");

async function getUsers() {
  const { data } = await axios.get(`${API_URL}/users`);
  return data;
}

module.exports = { getUsers };
```

---

## FAQ

**¿Puedo mezclar ESM y CommonJS?**
En Node.js, sí con ciertas restricciones. En React (Vite/Next.js), usa siempre ESM. El bundler se encarga de compatibilidad.

**¿Los barrel files afectan el rendimiento?**
Pueden afectar si el bundler no hace tree-shaking correctamente. En Vite y Next.js modernos, generalmente es seguro usarlos.

**¿Debo usar default o named exports?**
Depende del equipo. Named exports son más seguras para refactoring. Default exports son la convención para componentes de página. Lo importante es ser consistente.

**¿`import type` es necesario?**
No es obligatorio, pero es una buena práctica. Indica que el import es solo para TypeScript y se elimina en compilación, evitando efectos secundarios.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "require() y import son iguales" | `import` es estático (analizable), `require` es dinámico (runtime). ESM permite tree-shaking |
| "default export es mejor que named" | Depende del contexto. Named exports ofrecen mejor autocompletado y refactoring |
| "Los barrel files siempre son buenos" | Pueden causar problemas de rendimiento si el tree-shaking falla |
| "import() y import son lo mismo" | `import` estático se resuelve en compilación; `import()` dinámico retorna una Promise en runtime |
| "No importa el orden de los imports" | El orden afecta legibilidad y mantenibilidad. Los equipos profesionales imponen un orden con ESLint |

---

## Checklist de comprensión

- [ ] Sé la diferencia entre named exports y default exports
- [ ] Puedo crear barrel files para organizar exports
- [ ] Entiendo la diferencia entre import estático e import dinámico
- [ ] Sé usar React.lazy con imports dinámicos
- [ ] Conozco la diferencia entre ESM y CommonJS
- [ ] Puedo configurar path aliases en tsconfig y Vite
- [ ] Uso import type para importaciones de solo tipos
- [ ] Sigo un orden consistente de imports

---

> **Anterior:** [04 - Async](./04-async.md) | **Siguiente módulo:** [03 - TypeScript](../03-typescript/README.md)
