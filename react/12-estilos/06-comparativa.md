# 06 - Comparativa de Soluciones de Estilos

## Introducción

Este documento compara todas las estrategias de estilado cubiertas en este módulo para facilitar la elección según el contexto del proyecto.

---

## Tabla Comparativa Principal

| Característica | CSS Modules | SCSS | styled-components | Tailwind CSS | Material UI | shadcn/ui |
|----------------|-------------|------|-------------------|-------------|-------------|-----------|
| **Tipo** | Scoped CSS | Preprocesador | CSS-in-JS | Utility-first | Componentes | Copiable |
| **Bundle size** | 0 KB (runtime) | 0 KB (runtime) | ~12 KB | ~0 KB (purged) | ~80 KB | 0 KB |
| **Scope** | Automático | Manual/Module | Automático | Global (utility) | Automático | Automático |
| **Props dinámicas** | clsx | Variables SCSS | Template literals | Clases condicionales | sx prop | cn() |
| **Theming** | CSS variables | Variables SCSS | ThemeProvider | Config + CSS vars | createTheme | CSS variables |
| **Server Components** | Compatible | Compatible | No compatible | Compatible | Parcial | Compatible |
| **TypeScript** | Limitado | Limitado | Bueno | N/A | Excelente | Excelente |
| **Learning curve** | Baja | Baja | Media | Media | Media-Alta | Media |
| **Rendimiento** | Excelente | Excelente | Bueno | Excelente | Bueno | Excelente |
| **Mantenimiento** | Fácil | Fácil | Medio | Fácil | Dependiente | Tú controlas |
| **Popularidad 2026** | Estable | Decreciendo | Decreciendo | Dominante | Estable | En alza |

---

## Diagrama de Decisión

```mermaid
flowchart TD
    A[Necesito estilar mi app React] --> B{Tipo de proyecto?}

    B -->|SPA / Dashboard| C{Necesito componentes pre-hechos?}
    B -->|Landing / Marketing| D[Tailwind CSS]
    B -->|Enterprise legacy| E{Equipo conoce CSS-in-JS?}

    C -->|Sí, rápido| F{Qué diseño?}
    C -->|No, custom| G{Preferencia?}

    F -->|Material Design| H[Material UI]
    F -->|Diseño propio| I[shadcn/ui + Tailwind]

    G -->|Utility classes| D
    G -->|CSS tradicional| J[CSS Modules + SCSS]

    E -->|Sí| K[styled-components / Emotion]
    E -->|No| I

    style D fill:#38bdf8,color:#000
    style I fill:#4CAF50,color:#fff
    style H fill:#1976d2,color:#fff
    style J fill:#FF9800,color:#fff
    style K fill:#db7093,color:#fff
```

---

## Comparativa de Código: Mismo Componente

### CSS Modules

```typescript
// Button.module.css + Button.tsx
import styles from './Button.module.css';
import clsx from 'clsx';

function Button({ variant = 'primary', children }: Props) {
  return (
    <button className={clsx(styles.button, styles[variant])}>
      {children}
    </button>
  );
}
```

### Tailwind CSS

```typescript
function Button({ variant = 'primary', children }: Props) {
  return (
    <button className={cn(
      'px-4 py-2 rounded font-medium transition-colors',
      variant === 'primary' && 'bg-blue-600 text-white hover:bg-blue-700',
      variant === 'danger' && 'bg-red-600 text-white hover:bg-red-700'
    )}>
      {children}
    </button>
  );
}
```

### styled-components

```typescript
const StyledButton = styled.button<{ $variant: string }>`
  padding: 0.5rem 1rem;
  border-radius: 4px;
  font-weight: 500;
  background: ${({ $variant }) => $variant === 'primary' ? '#2563eb' : '#ef4444'};
  color: white;
`;

function Button({ variant, children }: Props) {
  return <StyledButton $variant={variant}>{children}</StyledButton>;
}
```

### shadcn/ui

```typescript
import { Button } from '@/components/ui/button';

function Actions() {
  return (
    <>
      <Button variant="default">Primary</Button>
      <Button variant="destructive">Danger</Button>
    </>
  );
}
```

### Material UI

```typescript
import { Button } from '@mui/material';

function Actions() {
  return (
    <>
      <Button variant="contained">Primary</Button>
      <Button variant="contained" color="error">Danger</Button>
    </>
  );
}
```

---

## Stacks Recomendados

### Stack Moderno (Recomendado 2026)

```
Tailwind CSS + shadcn/ui + cn()
- Rendimiento óptimo
- Compatible con Server Components
- Componentes accesibles (Radix)
- Personalización total
```

### Stack Minimalista

```
CSS Modules + CSS Custom Properties
- Sin dependencias externas
- Rendimiento excelente
- Fácil de entender
- Compatible con todo
```

### Stack Enterprise

```
Material UI + Emotion
- Componentes ricos y probados
- Sistema de theming completo
- Iconos integrados
- Ideal para dashboards internos
```

### Stack Legacy (Mantenimiento)

```
styled-components + SCSS
- Proyectos existentes
- No migrar sin razón
- Funcional y estable
```

---

## Criterios de Selección

| Criterio | Peso | Mejor Opción |
|----------|------|-------------|
| Rendimiento | Alto | Tailwind / CSS Modules |
| Server Components | Alto | Tailwind / CSS Modules |
| Velocidad de desarrollo | Alto | shadcn/ui / MUI |
| Personalización | Medio | shadcn/ui / CSS Modules |
| Accesibilidad built-in | Alto | shadcn/ui / MUI |
| Bundle size | Medio | Tailwind (purged) |
| Curva de aprendizaje | Bajo | CSS Modules |
| Ecosistema de componentes | Medio | MUI / shadcn/ui |
| TypeScript support | Medio | shadcn/ui / MUI |
| Mantenimiento a largo plazo | Alto | shadcn/ui (tu código) |

---

## Tendencias 2026

```mermaid
graph LR
    A[2020] --> B[styled-components domina]
    B --> C[2022: Tailwind crece]
    C --> D[2023: shadcn/ui aparece]
    D --> E[2024: shadcn/ui + Tailwind dominan]
    E --> F[2025-2026: CSS-in-JS declina]
    F --> G[Futuro: CSS nativo + Tailwind]

    style B fill:#db7093,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#38bdf8,color:#000
    style G fill:#FF9800,color:#fff
```

---

## Ejercicios Propuestos

1. **Básico:** Implementa el mismo componente Card con CSS Modules, Tailwind y styled-components. Compara líneas de código.
2. **Intermedio:** Crea un theme system con dark mode usando CSS Modules y luego con Tailwind. Evalúa la experiencia.
3. **Avanzado:** Construye un mini design system con Button, Card, Input y Modal usando shadcn/ui. Personaliza las variantes.
4. **Experto:** Mide el bundle size y rendimiento (Lighthouse) de una misma app con MUI vs Tailwind + shadcn/ui.

## Checklist

- [ ] Conocer las diferencias entre cada enfoque
- [ ] Entender las implicaciones con Server Components
- [ ] Saber elegir según el contexto del proyecto
- [ ] Evaluar rendimiento y bundle size
- [ ] Conocer las tendencias actuales
- [ ] Poder argumentar la decisión en una revisión técnica

## FAQ

**¿Por qué Tailwind está ganando?**
Productividad (no salir del JSX), rendimiento (CSS estático), compatibilidad con Server Components, y el ecosistema shadcn/ui.

**¿Debo migrar de styled-components?**
Si usas Server Components, sí. Si tu app es una SPA sin RSC, no es urgente.

**¿CSS Modules está muerto?**
No. Es la opción más segura y portable. Muchos proyectos grandes lo usan exitosamente.

## Enlaces

- [Tailwind CSS](https://tailwindcss.com/)
- [shadcn/ui](https://ui.shadcn.com/)
- [CSS Modules](https://github.com/css-modules/css-modules)
- [Material UI](https://mui.com/)

---
> Volver al [README del módulo](./README.md)
