# 03 - styled-components (CSS-in-JS)

## Introducción

styled-components es una librería CSS-in-JS que permite escribir CSS dentro de componentes JavaScript/TypeScript usando tagged template literals. Los estilos son scoped por defecto, soportan theming, props dinámicas y generación de nombres de clase únicos.

---

## Instalación

```bash
npm install styled-components
npm install -D @types/styled-components
```

---

## Uso Básico

```typescript
// src/components/Button.tsx
import styled from 'styled-components';

// styled.button crea un componente <button> con estilos encapsulados
const StyledButton = styled.button`
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  cursor: pointer;
  background-color: #2563eb;
  color: white;
  transition: background-color 0.2s;

  &:hover {
    background-color: #1d4ed8;
  }

  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
`;

// Uso como componente React normal
export function App(): JSX.Element {
  return <StyledButton onClick={() => alert('click')}>Click me</StyledButton>;
}
```

---

## Props Dinámicas

```typescript
interface ButtonProps {
  $variant?: 'primary' | 'secondary' | 'danger';
  $size?: 'sm' | 'md' | 'lg';
  $fullWidth?: boolean;
}

// Las props que empiezan con $ son "transient props": no se pasan al DOM
const StyledButton = styled.button<ButtonProps>`
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.2s;

  /* Tamaño basado en props */
  padding: ${({ $size }) =>
    $size === 'sm' ? '0.25rem 0.75rem' :
    $size === 'lg' ? '0.75rem 1.5rem' :
    '0.5rem 1rem'};

  font-size: ${({ $size }) =>
    $size === 'sm' ? '0.875rem' :
    $size === 'lg' ? '1.125rem' :
    '1rem'};

  /* Variante de color */
  background-color: ${({ $variant }) => {
    switch ($variant) {
      case 'secondary': return '#6b7280';
      case 'danger': return '#ef4444';
      default: return '#2563eb';
    }
  }};

  color: white;

  /* Full width */
  width: ${({ $fullWidth }) => ($fullWidth ? '100%' : 'auto')};

  &:hover:not(:disabled) {
    filter: brightness(0.9);
  }

  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
`;

// Uso
<StyledButton $variant="danger" $size="lg" $fullWidth>
  Eliminar
</StyledButton>
```

---

## Extender Componentes

```typescript
// Componente base
const BaseCard = styled.div`
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
`;

// Extender con styled()
const ElevatedCard = styled(BaseCard)`
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
  transition: transform 0.2s;

  &:hover {
    transform: translateY(-4px);
  }
`;

const OutlinedCard = styled(BaseCard)`
  box-shadow: none;
  border: 1px solid #e5e7eb;
`;
```

---

## Theming

```typescript
// src/styles/theme.ts
export const lightTheme = {
  colors: {
    primary: '#2563eb',
    primaryDark: '#1d4ed8',
    secondary: '#6b7280',
    success: '#10b981',
    danger: '#ef4444',
    background: '#ffffff',
    surface: '#f9fafb',
    text: '#111827',
    textSecondary: '#6b7280',
    border: '#e5e7eb',
  },
  spacing: {
    xs: '0.25rem',
    sm: '0.5rem',
    md: '1rem',
    lg: '1.5rem',
    xl: '2rem',
  },
  radius: {
    sm: '4px',
    md: '8px',
    lg: '16px',
    full: '9999px',
  },
  shadows: {
    sm: '0 1px 2px rgba(0, 0, 0, 0.05)',
    md: '0 4px 6px rgba(0, 0, 0, 0.1)',
    lg: '0 10px 15px rgba(0, 0, 0, 0.1)',
  },
} as const;

export const darkTheme = {
  ...lightTheme,
  colors: {
    ...lightTheme.colors,
    primary: '#60a5fa',
    background: '#111827',
    surface: '#1f2937',
    text: '#f9fafb',
    textSecondary: '#9ca3af',
    border: '#374151',
  },
} as const;

export type Theme = typeof lightTheme;
```

```typescript
// src/styles/styled.d.ts — Tipar el theme
import 'styled-components';
import type { Theme } from './theme';

declare module 'styled-components' {
  export interface DefaultTheme extends Theme {}
}
```

```typescript
// src/App.tsx
import { ThemeProvider } from 'styled-components';
import { lightTheme, darkTheme } from './styles/theme';

export function App(): JSX.Element {
  const [isDark, setIsDark] = useState(false);

  return (
    <ThemeProvider theme={isDark ? darkTheme : lightTheme}>
      <GlobalStyles />
      <button onClick={() => setIsDark(!isDark)}>Toggle Theme</button>
      <Router />
    </ThemeProvider>
  );
}
```

```typescript
// Usar el theme en componentes
const Card = styled.div`
  background: ${({ theme }) => theme.colors.surface};
  color: ${({ theme }) => theme.colors.text};
  border: 1px solid ${({ theme }) => theme.colors.border};
  border-radius: ${({ theme }) => theme.radius.md};
  padding: ${({ theme }) => theme.spacing.lg};
  box-shadow: ${({ theme }) => theme.shadows.md};
`;

const Title = styled.h2`
  color: ${({ theme }) => theme.colors.text};
  font-size: 1.25rem;
  margin-bottom: ${({ theme }) => theme.spacing.sm};
`;
```

---

## Global Styles

```typescript
import { createGlobalStyle } from 'styled-components';

const GlobalStyles = createGlobalStyle`
  *,
  *::before,
  *::after {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  body {
    font-family: 'Inter', system-ui, sans-serif;
    background-color: ${({ theme }) => theme.colors.background};
    color: ${({ theme }) => theme.colors.text};
    line-height: 1.6;
  }

  a {
    color: ${({ theme }) => theme.colors.primary};
    text-decoration: none;
  }
`;
```

---

## Animaciones

```typescript
import styled, { keyframes } from 'styled-components';

const fadeIn = keyframes`
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
`;

const spin = keyframes`
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
`;

const AnimatedCard = styled.div`
  animation: ${fadeIn} 0.3s ease-out;
`;

const Spinner = styled.div`
  width: 40px;
  height: 40px;
  border: 3px solid ${({ theme }) => theme.colors.border};
  border-top-color: ${({ theme }) => theme.colors.primary};
  border-radius: 50%;
  animation: ${spin} 0.8s linear infinite;
`;
```

---

## Consideraciones sobre Server Components

```mermaid
graph TD
    A[styled-components] --> B{Server Component?}
    B -->|Sí| C[NO compatible]
    B -->|No - Client Component| D[Funciona normalmente]
    C --> E[Usar CSS Modules o Tailwind]
    D --> F[Requiere 'use client']

    style C fill:#f44336,color:#fff
    style D fill:#4CAF50,color:#fff
```

styled-components requiere un runtime de JavaScript y no es compatible con React Server Components. En proyectos Next.js con App Router, cada componente que use styled-components debe ser un Client Component (`'use client'`).

---

## Tabla Resumen

| Característica | styled-components |
|----------------|-------------------|
| Scope | Automático |
| Props dinámicas | Sí (template literals) |
| Theming | ThemeProvider |
| SSR | Sí (con config) |
| Server Components | No compatible |
| TypeScript | Buen soporte |
| Bundle impact | Runtime CSS-in-JS |
| Rendimiento | Inferior a CSS estático |

---

## Ejercicios Propuestos

1. **Básico:** Crea un componente Button con variantes usando props dinámicas
2. **Intermedio:** Implementa un theme system con light/dark mode y ThemeProvider
3. **Avanzado:** Crea un design system completo con Card, Modal, Alert y animaciones
4. **Experto:** Evalúa el impacto en rendimiento de styled-components vs CSS Modules en un formulario de 50 campos

## Checklist

- [ ] Crear componentes styled con template literals
- [ ] Usar props dinámicas con transient props ($)
- [ ] Implementar theming con ThemeProvider
- [ ] Tipar el theme en styled.d.ts
- [ ] Crear GlobalStyles
- [ ] Implementar animaciones con keyframes
- [ ] Entender las limitaciones con Server Components

## FAQ

**¿styled-components sigue siendo recomendable?**
Para nuevos proyectos en 2026, Tailwind CSS o CSS Modules son preferibles. styled-components sigue siendo válido en proyectos existentes.

**¿Por qué usar transient props ($)?**
Para evitar que props de estilo se pasen al DOM, lo que causa warnings de HTML.

## Enlaces

- [styled-components Docs](https://styled-components.com/)
- [styled-components Best Practices](https://styled-components.com/docs/basics#getting-started)

---
> Siguiente: [04 - Material UI](./04-material-ui.md)
