# 01 - CSS Modules

## Introducción

CSS Modules es un sistema de estilos con scope local automático. Cada archivo `.module.css` genera nombres de clase únicos en build time, evitando colisiones de estilos. Es la solución nativa de Vite y Next.js sin dependencias adicionales.

---

## Funcionamiento

```mermaid
graph LR
    A["Button.module.css"] --> B[Build Tool]
    B --> C["Clases únicas: _button_1a2b3"]
    D["Card.module.css"] --> B
    B --> E["Clases únicas: _card_4d5e6"]
    C --> F[Sin colisiones]
    E --> F
```

---

## Uso Básico

```css
/* src/components/Button/Button.module.css */

/* Estas clases serán transformadas a nombres únicos automáticamente */
.button {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  transition: background-color 0.2s ease;
}

.primary {
  background-color: #2563eb;
  color: white;
}

.primary:hover {
  background-color: #1d4ed8;
}

.secondary {
  background-color: #6b7280;
  color: white;
}

.secondary:hover {
  background-color: #4b5563;
}

.large {
  padding: 0.75rem 1.5rem;
  font-size: 1.125rem;
}

.small {
  padding: 0.25rem 0.75rem;
  font-size: 0.875rem;
}

.disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

```typescript
// src/components/Button/Button.tsx
import styles from './Button.module.css';

interface ButtonProps {
  children: React.ReactNode;
  variant?: 'primary' | 'secondary';
  size?: 'small' | 'large';
  disabled?: boolean;
  onClick?: () => void;
}

export function Button({
  children,
  variant = 'primary',
  size,
  disabled = false,
  onClick,
}: ButtonProps): JSX.Element {
  // styles.button se convierte en algo como "_button_1a2b3_1"
  const className = [
    styles.button,
    styles[variant],           // Acceso dinámico por nombre
    size ? styles[size] : '',
    disabled ? styles.disabled : '',
  ]
    .filter(Boolean)
    .join(' ');

  return (
    <button className={className} disabled={disabled} onClick={onClick}>
      {children}
    </button>
  );
}
```

---

## Utilidad clsx para Clases Condicionales

```bash
npm install clsx
```

```typescript
import clsx from 'clsx';
import styles from './Button.module.css';

export function Button({ variant, size, disabled, children }: ButtonProps) {
  return (
    <button
      className={clsx(
        styles.button,
        styles[variant],
        size && styles[size],
        disabled && styles.disabled
      )}
    >
      {children}
    </button>
  );
}
```

---

## Composición con composes

```css
/* src/styles/base.module.css */
.flexCenter {
  display: flex;
  align-items: center;
  justify-content: center;
}

.card {
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  padding: 1.5rem;
}
```

```css
/* src/components/Modal/Modal.module.css */

/* composes importa estilos de otro módulo */
.overlay {
  composes: flexCenter from '../../styles/base.module.css';
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 100;
}

.modal {
  composes: card from '../../styles/base.module.css';
  background: white;
  max-width: 500px;
  width: 90%;
  max-height: 80vh;
  overflow-y: auto;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #e5e7eb;
}

.title {
  font-size: 1.25rem;
  font-weight: 600;
  color: #111827;
}

.closeButton {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: #6b7280;
  padding: 0.25rem;
}

.closeButton:hover {
  color: #111827;
}

.body {
  color: #374151;
  line-height: 1.6;
}

.footer {
  display: flex;
  gap: 0.75rem;
  justify-content: flex-end;
  margin-top: 1.5rem;
  padding-top: 1rem;
  border-top: 1px solid #e5e7eb;
}
```

```typescript
// src/components/Modal/Modal.tsx
import styles from './Modal.module.css';

interface ModalProps {
  title: string;
  children: React.ReactNode;
  onClose: () => void;
  footer?: React.ReactNode;
}

export function Modal({ title, children, onClose, footer }: ModalProps): JSX.Element {
  return (
    <div className={styles.overlay} onClick={onClose}>
      <div className={styles.modal} onClick={(e) => e.stopPropagation()}>
        <div className={styles.header}>
          <h2 className={styles.title}>{title}</h2>
          <button className={styles.closeButton} onClick={onClose}>
            &times;
          </button>
        </div>
        <div className={styles.body}>{children}</div>
        {footer && <div className={styles.footer}>{footer}</div>}
      </div>
    </div>
  );
}
```

---

## Variables CSS con CSS Modules

```css
/* src/styles/variables.module.css */
:root {
  --color-primary: #2563eb;
  --color-secondary: #6b7280;
  --color-success: #10b981;
  --color-danger: #ef4444;
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 16px;
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
}

/* Dark mode con media query */
@media (prefers-color-scheme: dark) {
  :root {
    --color-primary: #60a5fa;
    --color-secondary: #9ca3af;
  }
}
```

```css
/* Button.module.css — usa las variables */
.button {
  background-color: var(--color-primary);
  border-radius: var(--radius-sm);
  box-shadow: var(--shadow-sm);
}
```

---

## Tabla de Convenciones

| Convención | Ejemplo | Descripción |
|-----------|---------|-------------|
| Archivo | `Component.module.css` | Siempre `.module.css` |
| Clase | `.container` | camelCase o kebab-case |
| Acceso JS | `styles.container` | camelCase en JS |
| Composición | `composes: base from './file'` | Reutilizar estilos |
| Global | `:global(.className)` | Escapar del scope local |

---

## Ejercicios Propuestos

1. **Básico:** Crea un componente Card con CSS Modules y variantes (elevated, outlined)
2. **Intermedio:** Implementa un sistema de botones con todas las variantes usando clsx
3. **Avanzado:** Crea un modal completo con overlay, animaciones CSS y composición
4. **Experto:** Implementa un theme system con CSS custom properties y CSS Modules

## Checklist

- [ ] Crear archivos `.module.css` correctamente
- [ ] Importar y usar clases en componentes
- [ ] Usar clsx para clases condicionales
- [ ] Aplicar composición con `composes`
- [ ] Usar CSS custom properties para theming
- [ ] Entender el scope local automático

## FAQ

**¿CSS Modules funciona con Vite y Next.js?**
Sí, ambos lo soportan nativamente sin configuración adicional.

**¿Puedo usar :global para estilos globales?**
Sí, pero úsalo con moderación. Para estilos globales es mejor un archivo CSS normal.

## Enlaces

- [CSS Modules Spec](https://github.com/css-modules/css-modules)
- [clsx](https://github.com/lukeed/clsx)

---
> Siguiente: [02 - SCSS](./02-scss.md)
