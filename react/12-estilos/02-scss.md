# 02 - SCSS / Sass

## Introducción

SCSS (Sassy CSS) es un preprocesador que extiende CSS con variables, nesting, mixins, funciones y módulos. Es compatible con CSS Modules (`*.module.scss`) y ampliamente usado en proyectos React, especialmente cuando se necesitan diseños complejos y reutilizables.

---

## Instalación

```bash
# Vite
npm install -D sass

# Next.js
npm install -D sass
# Next.js soporta SCSS nativamente, solo instalar sass
```

---

## Variables

```scss
// src/styles/_variables.scss
// Variables SCSS se definen con $
$color-primary: #2563eb;
$color-primary-dark: #1d4ed8;
$color-secondary: #6b7280;
$color-success: #10b981;
$color-danger: #ef4444;
$color-warning: #f59e0b;

$font-family-base: 'Inter', system-ui, sans-serif;
$font-family-mono: 'Fira Code', monospace;

$font-size-xs: 0.75rem;
$font-size-sm: 0.875rem;
$font-size-base: 1rem;
$font-size-lg: 1.125rem;
$font-size-xl: 1.25rem;

$spacing-1: 0.25rem;
$spacing-2: 0.5rem;
$spacing-3: 0.75rem;
$spacing-4: 1rem;
$spacing-6: 1.5rem;
$spacing-8: 2rem;

$radius-sm: 4px;
$radius-md: 8px;
$radius-lg: 16px;
$radius-full: 9999px;

$breakpoint-sm: 640px;
$breakpoint-md: 768px;
$breakpoint-lg: 1024px;
$breakpoint-xl: 1280px;

$shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
$shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
$shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
```

---

## Nesting

```scss
// src/components/Navbar/Navbar.module.scss
@use '../../styles/variables' as v;

.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: v.$spacing-4 v.$spacing-6;
  background-color: white;
  box-shadow: v.$shadow-sm;

  // Nesting: .navbar .logo
  .logo {
    font-size: v.$font-size-xl;
    font-weight: 700;
    color: v.$color-primary;
    text-decoration: none;
  }

  // & referencia al selector padre
  &__nav {
    display: flex;
    gap: v.$spacing-4;
    list-style: none;
  }

  &__link {
    color: v.$color-secondary;
    text-decoration: none;
    font-size: v.$font-size-sm;
    transition: color 0.2s;

    &:hover {
      color: v.$color-primary;
    }

    // Modificador activo
    &--active {
      color: v.$color-primary;
      font-weight: 600;
    }
  }

  // Media query anidada
  @media (max-width: v.$breakpoint-md) {
    flex-direction: column;
    gap: v.$spacing-4;

    &__nav {
      flex-direction: column;
      width: 100%;
    }
  }
}
```

---

## Mixins

```scss
// src/styles/_mixins.scss

// Mixin para media queries responsive
@mixin responsive($breakpoint) {
  @if $breakpoint == sm {
    @media (min-width: 640px) { @content; }
  } @else if $breakpoint == md {
    @media (min-width: 768px) { @content; }
  } @else if $breakpoint == lg {
    @media (min-width: 1024px) { @content; }
  } @else if $breakpoint == xl {
    @media (min-width: 1280px) { @content; }
  }
}

// Mixin para flexbox
@mixin flex($direction: row, $justify: flex-start, $align: stretch, $gap: 0) {
  display: flex;
  flex-direction: $direction;
  justify-content: $justify;
  align-items: $align;
  @if $gap != 0 {
    gap: $gap;
  }
}

// Mixin para truncar texto
@mixin truncate($lines: 1) {
  @if $lines == 1 {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  } @else {
    display: -webkit-box;
    -webkit-line-clamp: $lines;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
}

// Mixin para hover con soporte táctil
@mixin hover {
  @media (hover: hover) {
    &:hover {
      @content;
    }
  }
}

// Mixin para focus visible accesible
@mixin focus-ring($color: $color-primary) {
  &:focus-visible {
    outline: 2px solid $color;
    outline-offset: 2px;
  }
}
```

### Uso de Mixins

```scss
// src/components/Card/Card.module.scss
@use '../../styles/variables' as v;
@use '../../styles/mixins' as m;

.card {
  background: white;
  border-radius: v.$radius-md;
  box-shadow: v.$shadow-md;
  padding: v.$spacing-6;

  @include m.hover {
    box-shadow: v.$shadow-lg;
    transform: translateY(-2px);
  }

  transition: box-shadow 0.2s, transform 0.2s;
}

.cardTitle {
  font-size: v.$font-size-lg;
  font-weight: 600;
  @include m.truncate(2); // Truncar a 2 líneas
  margin-bottom: v.$spacing-2;
}

.cardGrid {
  display: grid;
  gap: v.$spacing-4;
  grid-template-columns: 1fr;

  @include m.responsive(md) {
    grid-template-columns: repeat(2, 1fr);
  }

  @include m.responsive(lg) {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

---

## Funciones y Operaciones

```scss
// src/styles/_functions.scss

// Función para convertir px a rem
@function rem($px) {
  @return #{$px / 16}rem;
}

// Función para generar escala de colores
@function lighten-safe($color, $amount) {
  @return mix(white, $color, $amount);
}

@function darken-safe($color, $amount) {
  @return mix(black, $color, $amount);
}

// Uso
.title {
  font-size: rem(24); // 1.5rem
  margin-bottom: rem(16); // 1rem
}
```

---

## Extend / Herencia

```scss
// Base de botón (placeholder selector — no genera CSS por sí solo)
%button-base {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: v.$spacing-2;
  padding: v.$spacing-2 v.$spacing-4;
  border: none;
  border-radius: v.$radius-sm;
  font-size: v.$font-size-base;
  cursor: pointer;
  transition: all 0.2s;

  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
}

.btnPrimary {
  @extend %button-base;
  background-color: v.$color-primary;
  color: white;

  &:hover:not(:disabled) {
    background-color: v.$color-primary-dark;
  }
}

.btnSecondary {
  @extend %button-base;
  background-color: transparent;
  color: v.$color-primary;
  border: 1px solid v.$color-primary;

  &:hover:not(:disabled) {
    background-color: rgba(v.$color-primary, 0.1);
  }
}

.btnDanger {
  @extend %button-base;
  background-color: v.$color-danger;
  color: white;

  &:hover:not(:disabled) {
    background-color: darken(v.$color-danger, 10%);
  }
}
```

---

## @use vs @import

```scss
// MODERNO: @use (recomendado, scope controlado)
@use '../../styles/variables' as v;
@use '../../styles/mixins' as m;

.title {
  color: v.$color-primary; // Requiere namespace
  @include m.responsive(md) { ... }
}

// LEGACY: @import (deprecated, scope global)
@import '../../styles/variables'; // No usar en proyectos nuevos
```

---

## SCSS con CSS Modules

```scss
// Button.module.scss — Combina el poder de SCSS con scope local
@use '../../styles/variables' as v;
@use '../../styles/mixins' as m;

.button {
  @include m.flex(row, center, center, v.$spacing-2);
  padding: v.$spacing-2 v.$spacing-4;
  border: none;
  border-radius: v.$radius-sm;
  cursor: pointer;
  @include m.focus-ring;
}

.primary {
  background: v.$color-primary;
  color: white;
  @include m.hover {
    background: v.$color-primary-dark;
  }
}
```

```typescript
import styles from './Button.module.scss';
import clsx from 'clsx';

export function Button({ variant = 'primary', children }: ButtonProps) {
  return (
    <button className={clsx(styles.button, styles[variant])}>
      {children}
    </button>
  );
}
```

---

## Tabla Resumen

| Feature | CSS | SCSS |
|---------|-----|------|
| Variables | `var(--name)` (runtime) | `$name` (compiladas) |
| Nesting | Nativo en CSS moderno | Sí |
| Mixins | No | `@mixin` / `@include` |
| Funciones | `calc()` solo | Personalizadas |
| Extend | No | `@extend` |
| Módulos | No | `@use` / `@forward` |
| Loops | No | `@for`, `@each`, `@while` |

---

## Ejercicios Propuestos

1. **Básico:** Crea un archivo de variables y un componente Card estilizado con SCSS
2. **Intermedio:** Implementa un sistema de botones con mixins y variantes
3. **Avanzado:** Crea un grid system responsive con mixins y funciones
4. **Experto:** Implementa un theme system con maps SCSS y generación automática de utility classes

## Checklist

- [ ] Configurar SCSS en el proyecto
- [ ] Crear archivo de variables centralizado
- [ ] Implementar mixins reutilizables
- [ ] Usar nesting correctamente (máximo 3 niveles)
- [ ] Migrar de @import a @use
- [ ] Combinar SCSS con CSS Modules

## FAQ

**¿SCSS o CSS Modules?**
No son excluyentes. Usa `.module.scss` para tener ambos: scope local y features de SCSS.

**¿SCSS o Tailwind?**
Tailwind es más productivo para la mayoría de proyectos. SCSS brilla cuando necesitas abstracciones CSS complejas o un design system custom.

## Enlaces

- [Sass Documentation](https://sass-lang.com/documentation/)
- [Sass Guidelines](https://sass-guidelin.es/)

---
> Siguiente: [03 - styled-components](./03-styled-components.md)
