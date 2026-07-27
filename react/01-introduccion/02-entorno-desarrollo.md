# 02 - Entorno de desarrollo

## Tabla de contenidos

1. [Introducción](#introducción)
2. [Node.js](#nodejs)
3. [Gestores de paquetes: npm, pnpm, yarn](#gestores-de-paquetes-npm-pnpm-yarn)
4. [Crear un proyecto con Vite](#crear-un-proyecto-con-vite)
5. [Crear un proyecto con Next.js 15](#crear-un-proyecto-con-nextjs-15)
6. [Estructura de un proyecto React](#estructura-de-un-proyecto-react)
7. [Editor de código y extensiones](#editor-de-código-y-extensiones)
8. [DevTools de React](#devtools-de-react)
9. [Configuración de TypeScript](#configuración-de-typescript)
10. [Linting y formateo](#linting-y-formateo)
11. [Ejercicios](#ejercicios)
12. [FAQ](#faq)
13. [Errores comunes en entrevistas](#errores-comunes-en-entrevistas)

---

## Introducción

Antes de escribir una sola línea de código React, necesitas un entorno de desarrollo bien configurado. Este documento cubre desde la instalación de Node.js hasta la creación de proyectos con las herramientas más modernas del ecosistema.

---

## Node.js

### ¿Qué es Node.js?

Node.js es un **entorno de ejecución de JavaScript** fuera del navegador, construido sobre el motor V8 de Chrome. React no se ejecuta directamente en Node.js, pero lo necesitas para:

- Ejecutar herramientas de build (Vite, Webpack, etc.)
- Gestionar paquetes (npm, pnpm)
- Ejecutar Next.js (que usa Node.js en el servidor)
- Ejecutar tests, linters, formateadores

### Instalación recomendada

La forma más profesional de instalar Node.js es usando un **gestor de versiones**:

| Plataforma | Herramienta | Comando de instalación |
|---|---|---|
| macOS / Linux | nvm | `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh \| bash` |
| Windows | nvm-windows | Descargar desde [github.com/coreybutler/nvm-windows](https://github.com/coreybutler/nvm-windows) |
| Multiplataforma | fnm | `cargo install fnm` o `winget install Schniz.fnm` |

```bash
# Instalar la versión LTS de Node.js con nvm
nvm install --lts
nvm use --lts

# Verificar la instalación
node --version   # Debería mostrar v20.x o superior
npm --version    # Incluido con Node.js
```

### Versiones de Node.js

```mermaid
gantt
    title Versiones de Node.js - Soporte
    dateFormat YYYY-MM
    section LTS
        Node 18 LTS     :done,    2022-10, 2025-04
        Node 20 LTS     :active,  2023-10, 2026-04
        Node 22 LTS     :         2024-10, 2027-04
    section Current
        Node 21          :done,    2023-10, 2024-06
        Node 23          :         2024-10, 2025-06
```

> **Recomendación**: Usa siempre la versión **LTS** (Long Term Support) más reciente. En 2025-2026, Node.js 20 o 22 LTS.

---

## Gestores de paquetes: npm, pnpm, yarn

### Comparativa

| Característica | npm | pnpm | yarn |
|---|---|---|---|
| **Incluido con Node.js** | Sí | No | No |
| **Velocidad** | Normal | Muy rápida | Rápida |
| **Espacio en disco** | Alto (duplica dependencias) | Bajo (links simbólicos) | Alto |
| **Lockfile** | `package-lock.json` | `pnpm-lock.yaml` | `yarn.lock` |
| **Workspaces** | Sí | Sí (nativo) | Sí |
| **Uso en la industria** | Dominante | Creciente (recomendado) | Decreciente |

### Instalación de pnpm (recomendado)

```bash
# Instalar pnpm globalmente
npm install -g pnpm

# Verificar instalación
pnpm --version

# Alternativa: usar corepack (incluido en Node.js 16+)
corepack enable
corepack prepare pnpm@latest --activate
```

### Comandos equivalentes

| Acción | npm | pnpm |
|---|---|---|
| Instalar dependencias | `npm install` | `pnpm install` |
| Añadir paquete | `npm install react` | `pnpm add react` |
| Añadir dev dependency | `npm install -D vitest` | `pnpm add -D vitest` |
| Ejecutar script | `npm run dev` | `pnpm dev` |
| Eliminar paquete | `npm uninstall axios` | `pnpm remove axios` |
| Actualizar todo | `npm update` | `pnpm update` |

---

## Crear un proyecto con Vite

### ¿Qué es Vite?

**Vite** (pronunciado "vit", del francés "rápido") es una herramienta de build moderna creada por Evan You (creador de Vue). Es el estándar actual para crear SPAs con React.

| Característica | Vite | Create React App (obsoleto) |
|---|---|---|
| **Velocidad de inicio** | Milisegundos | Segundos |
| **Hot Module Replacement** | Instantáneo | Lento |
| **Tecnología** | ESBuild + Rollup | Webpack |
| **Configuración** | Mínima | Oculta (eject necesario) |
| **Estado** | Activo, recomendado | **Obsoleto, no usar** |

### Crear el proyecto

```bash
# Con pnpm (recomendado)
pnpm create vite@latest mi-app-react -- --template react-ts

# Con npm
npm create vite@latest mi-app-react -- --template react-ts

# Entrar al directorio e instalar dependencias
cd mi-app-react
pnpm install

# Iniciar el servidor de desarrollo
pnpm dev
```

### Templates disponibles en Vite

| Template | Comando |
|---|---|
| React + TypeScript | `--template react-ts` |
| React + JavaScript | `--template react` |
| React + TypeScript + SWC | `--template react-swc-ts` |
| Vue + TypeScript | `--template vue-ts` |
| Vanilla TypeScript | `--template vanilla-ts` |

> **Recomendación**: Usa siempre `react-ts` o `react-swc-ts`. SWC es un compilador más rápido que Babel.

### Estructura del proyecto Vite + React

```
mi-app-react/
├── node_modules/           # Dependencias instaladas (no tocar)
├── public/                 # Archivos estáticos (favicon, robots.txt)
│   └── vite.svg
├── src/                    # Código fuente
│   ├── assets/             # Imágenes, fuentes, etc.
│   │   └── react.svg
│   ├── App.css             # Estilos del componente App
│   ├── App.tsx             # Componente principal
│   ├── index.css           # Estilos globales
│   ├── main.tsx            # Punto de entrada de la aplicación
│   └── vite-env.d.ts       # Tipos de Vite para TypeScript
├── .gitignore              # Archivos ignorados por Git
├── index.html              # HTML principal (punto de entrada de Vite)
├── package.json            # Dependencias y scripts
├── tsconfig.json           # Configuración de TypeScript
├── tsconfig.node.json      # TypeScript para archivos de configuración
└── vite.config.ts          # Configuración de Vite
```

### Archivo principal: main.tsx

```typescript
// main.tsx - Punto de entrada de la aplicación React
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App.tsx";
import "./index.css";

// createRoot es la API moderna de React 18+
// Reemplaza a ReactDOM.render()
createRoot(document.getElementById("root")!).render(
  // StrictMode activa verificaciones adicionales en desarrollo
  // No afecta la producción
  <StrictMode>
    <App />
  </StrictMode>
);
```

### Configuración de Vite: vite.config.ts

```typescript
// vite.config.ts - Configuración del bundler
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],  // Plugin de React para JSX transform y Fast Refresh
  server: {
    port: 3000,        // Puerto del servidor de desarrollo
    open: true,        // Abrir navegador automáticamente
  },
  resolve: {
    alias: {
      "@": "/src",     // Alias para importaciones: import X from "@/components/X"
    },
  },
});
```

---

## Crear un proyecto con Next.js 15

### ¿Qué es Next.js?

**Next.js** es un **meta-framework** de React creado por Vercel. Añade funcionalidades que React por sí solo no ofrece:

- Server-Side Rendering (SSR)
- Static Site Generation (SSG)
- App Router con file-based routing
- Server Components y Server Actions
- Optimización automática de imágenes, fuentes, etc.

### Crear el proyecto

```bash
# Con pnpm
pnpm create next-app@latest mi-app-next

# El CLI te preguntará:
# ✔ Would you like to use TypeScript?                → Yes
# ✔ Would you like to use ESLint?                    → Yes
# ✔ Would you like to use Tailwind CSS?              → Yes (recomendado)
# ✔ Would you like your code inside a `src/` dir?    → Yes
# ✔ Would you like to use App Router?                → Yes (obligatorio en Next.js 15)
# ✔ Would you like to use Turbopack for `next dev`?  → Yes
# ✔ Would you like to customize import alias?        → Yes (@/*)

cd mi-app-next
pnpm dev
```

### Estructura del proyecto Next.js 15

```
mi-app-next/
├── node_modules/
├── public/                     # Archivos estáticos
│   ├── file.svg
│   ├── globe.svg
│   ├── next.svg
│   ├── vercel.svg
│   └── window.svg
├── src/
│   └── app/                    # App Router (file-based routing)
│       ├── favicon.ico
│       ├── globals.css         # Estilos globales
│       ├── layout.tsx          # Layout raíz (envuelve todas las páginas)
│       ├── page.tsx            # Página principal (ruta /)
│       └── page.module.css     # CSS Modules para la página
├── .eslintrc.json              # Configuración de ESLint
├── .gitignore
├── next.config.ts              # Configuración de Next.js
├── next-env.d.ts               # Tipos de Next.js
├── package.json
├── postcss.config.mjs          # PostCSS (para Tailwind)
├── tailwind.config.ts          # Configuración de Tailwind CSS
└── tsconfig.json               # Configuración de TypeScript
```

### Archivos clave de Next.js

```typescript
// src/app/layout.tsx - Layout raíz
// Este archivo envuelve TODAS las páginas de la aplicación
import type { Metadata } from "next";
import "./globals.css";

// Metadata API: define el <head> de la página
export const metadata: Metadata = {
  title: "Mi App Next.js",
  description: "Aplicación creada con Next.js 15",
};

// El layout recibe {children} que son las páginas anidadas
export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}): JSX.Element {
  return (
    <html lang="es">
      <body>{children}</body>
    </html>
  );
}
```

```typescript
// src/app/page.tsx - Página principal (ruta /)
// Por defecto es un Server Component (no necesita "use client")
export default function HomePage(): JSX.Element {
  return (
    <main>
      <h1>Bienvenido a Next.js 15</h1>
      <p>Esta página se renderiza en el servidor.</p>
    </main>
  );
}
```

---

## Estructura de un proyecto React

### Estructura recomendada para proyectos medianos/grandes

```
src/
├── app/                    # Configuración global (providers, router)
│   ├── providers.tsx       # Context providers envueltos
│   └── router.tsx          # Configuración de rutas (si no usas Next.js)
├── components/             # Componentes reutilizables
│   ├── ui/                 # Componentes de UI genéricos (Button, Modal, etc.)
│   │   ├── Button.tsx
│   │   ├── Modal.tsx
│   │   └── index.ts        # Re-exports
│   └── layout/             # Componentes de layout (Header, Footer, etc.)
│       ├── Header.tsx
│       └── Footer.tsx
├── features/               # Módulos de funcionalidad (feature-based)
│   ├── auth/               # Todo lo relacionado con autenticación
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── types.ts
│   └── products/           # Todo lo relacionado con productos
│       ├── components/
│       ├── hooks/
│       ├── services/
│       └── types.ts
├── hooks/                  # Custom hooks globales
│   ├── useDebounce.ts
│   └── useLocalStorage.ts
├── lib/                    # Utilidades y configuraciones
│   ├── api.ts              # Cliente HTTP configurado
│   └── utils.ts            # Funciones utilitarias
├── types/                  # Tipos globales de TypeScript
│   └── index.ts
└── styles/                 # Estilos globales
    └── globals.css
```

### Convenciones de nomenclatura

| Elemento | Convención | Ejemplo |
|---|---|---|
| Componentes | PascalCase | `UserCard.tsx` |
| Hooks | camelCase con `use` | `useLocalStorage.ts` |
| Utilidades | camelCase | `formatDate.ts` |
| Tipos/Interfaces | PascalCase | `User`, `ProductProps` |
| Constantes | UPPER_SNAKE_CASE | `API_BASE_URL` |
| Carpetas | kebab-case o camelCase | `user-profile/` o `userProfile/` |

---

## Editor de código y extensiones

### VS Code (recomendado)

| Extensión | Propósito |
|---|---|
| **ES7+ React/Redux snippets** | Snippets para componentes React |
| **TypeScript Importer** | Auto-imports para TypeScript |
| **Tailwind CSS IntelliSense** | Autocompletado de clases Tailwind |
| **Prettier** | Formateo automático de código |
| **ESLint** | Detección de errores y problemas |
| **Error Lens** | Muestra errores inline en el editor |
| **Auto Rename Tag** | Renombra tags JSX automáticamente |
| **GitLens** | Información de Git integrada |

### Configuración de VS Code recomendada

```json
// .vscode/settings.json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit",
    "source.organizeImports": "explicit"
  },
  "typescript.preferences.importModuleSpecifier": "non-relative",
  "emmet.includeLanguages": {
    "typescriptreact": "html"
  }
}
```

---

## DevTools de React

### React Developer Tools

Es una extensión del navegador (Chrome / Firefox) que permite:

- Inspeccionar el **árbol de componentes**
- Ver y editar **props** y **estado** en tiempo real
- Analizar **renders** y detectar renders innecesarios
- Perfilar el **rendimiento** de la aplicación

```mermaid
flowchart LR
    A[Instalar extensión] --> B[Abrir DevTools del navegador]
    B --> C[Pestaña 'Components']
    B --> D[Pestaña 'Profiler']
    C --> E[Inspeccionar props y estado]
    D --> F[Analizar rendimiento de renders]
```

### Instalación

1. Chrome: Buscar "React Developer Tools" en Chrome Web Store
2. Firefox: Buscar "React Developer Tools" en Firefox Add-ons

---

## Configuración de TypeScript

### tsconfig.json para React con Vite

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,

    /* Bundler mode */
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "isolatedModules": true,
    "moduleDetection": "force",
    "noEmit": true,
    "jsx": "react-jsx",

    /* Linting */
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,

    /* Path aliases */
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src"]
}
```

### Opciones importantes explicadas

| Opción | Valor | Propósito |
|---|---|---|
| `strict` | `true` | Habilita todas las verificaciones estrictas de TypeScript |
| `jsx` | `"react-jsx"` | Usa la nueva transformación de JSX (no necesita `import React`) |
| `moduleResolution` | `"bundler"` | Resolución de módulos compatible con Vite |
| `noUnusedLocals` | `true` | Error si hay variables sin usar |
| `paths` | `@/*` | Alias para evitar imports relativos largos (`../../..`) |

---

## Linting y formateo

### ESLint para React + TypeScript

```bash
# Instalar ESLint y plugins necesarios
pnpm add -D eslint @eslint/js typescript-eslint eslint-plugin-react-hooks eslint-plugin-react-refresh
```

```typescript
// eslint.config.js (formato plano, ESLint 9+)
import js from "@eslint/js";
import tseslint from "typescript-eslint";
import reactHooks from "eslint-plugin-react-hooks";
import reactRefresh from "eslint-plugin-react-refresh";

export default tseslint.config(
  // Configuración base de JavaScript
  js.configs.recommended,
  // Configuración de TypeScript
  ...tseslint.configs.recommended,
  {
    plugins: {
      "react-hooks": reactHooks,        // Reglas de hooks
      "react-refresh": reactRefresh,    // Fast Refresh
    },
    rules: {
      // Reglas de hooks (obligatorias)
      ...reactHooks.configs.recommended.rules,
      // Permitir export de componentes
      "react-refresh/only-export-components": [
        "warn",
        { allowConstantExport: true },
      ],
    },
  }
);
```

### Prettier

```bash
# Instalar Prettier
pnpm add -D prettier
```

```json
// .prettierrc
{
  "semi": true,
  "singleQuote": false,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 100,
  "bracketSpacing": true,
  "jsxSingleQuote": false
}
```

---

## Ejercicios

### Ejercicio 1: Configuración básica

1. Instala Node.js LTS usando nvm o nvm-windows.
2. Instala pnpm globalmente.
3. Verifica que `node --version`, `pnpm --version` funcionan correctamente.

### Ejercicio 2: Crear proyecto Vite

1. Crea un proyecto con `pnpm create vite@latest practica-react -- --template react-ts`.
2. Instala las dependencias y arranca el servidor de desarrollo.
3. Modifica `App.tsx` para que muestre tu nombre y una lista de tus tecnologías favoritas.
4. Añade un alias `@/` en `vite.config.ts` y `tsconfig.json`.

### Ejercicio 3: Crear proyecto Next.js

1. Crea un proyecto con `pnpm create next-app@latest practica-next`.
2. Activa TypeScript, Tailwind CSS, App Router y Turbopack.
3. Modifica `src/app/page.tsx` para que muestre una tarjeta de presentación personal.
4. Crea una nueva ruta `/about` creando `src/app/about/page.tsx`.

### Ejercicio 4: Configurar herramientas

1. Instala y configura Prettier en tu proyecto Vite.
2. Configura ESLint con las reglas de React Hooks.
3. Configura VS Code para formatear al guardar.

---

## FAQ

**¿Debo usar Vite o Next.js?**
Depende del proyecto. Si necesitas SSR, SEO, o una aplicación full-stack, usa **Next.js**. Si necesitas una SPA simple (dashboard interno, herramienta admin), usa **Vite**.

**¿Create React App (CRA) sigue siendo válido?**
No. CRA está oficialmente **obsoleto** y ya no recibe mantenimiento. La documentación de React ya no lo recomienda. Usa Vite o Next.js.

**¿Necesito instalar React y ReactDOM manualmente?**
No. Tanto Vite como Next.js los incluyen automáticamente al crear el proyecto.

**¿Qué es Turbopack?**
Turbopack es el sucesor de Webpack, creado por Vercel en Rust. En Next.js 15, se usa para el servidor de desarrollo (`next dev --turbopack`), siendo significativamente más rápido.

**¿pnpm o npm?**
Para proyectos nuevos, **pnpm** es la mejor opción: más rápido, menor uso de disco y mejor manejo de dependencias. npm es perfectamente válido si prefieres simplicidad.

---

## Errores comunes en entrevistas

| Error | Corrección |
|---|---|
| "Uso Create React App para mis proyectos" | CRA está obsoleto. Menciona **Vite** o **Next.js** |
| "Webpack es el bundler estándar para React" | Vite (con ESBuild + Rollup) ha reemplazado a Webpack como estándar para proyectos nuevos |
| "No necesito TypeScript para proyectos pequeños" | TypeScript es el estándar en la industria; usarlo desde el inicio es una buena práctica |
| "Node.js es para ejecutar React" | Node.js ejecuta las herramientas de build y el servidor de desarrollo, no React en sí (React corre en el navegador, excepto Server Components) |

---

## Checklist de comprensión

- [ ] Tengo Node.js LTS instalado y funcionando
- [ ] Tengo pnpm instalado y sé usar sus comandos básicos
- [ ] Puedo crear un proyecto con Vite + React + TypeScript
- [ ] Puedo crear un proyecto con Next.js 15 + App Router
- [ ] Entiendo la estructura de archivos de ambos tipos de proyecto
- [ ] Tengo VS Code configurado con las extensiones recomendadas
- [ ] Tengo React DevTools instalado en mi navegador
- [ ] Entiendo la configuración básica de `tsconfig.json`
- [ ] Tengo ESLint y Prettier configurados

---

> **Anterior:** [01 - ¿Qué es React?](./01-que-es-react.md) | **Siguiente:** [03 - JSX / TSX](./03-jsx-tsx.md)
