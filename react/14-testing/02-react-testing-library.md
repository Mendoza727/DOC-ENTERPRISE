# 02 - React Testing Library

## Introducción

React Testing Library (RTL) promueve el testing basado en **comportamiento del usuario**, no en detalles de implementación. Su filosofía: "Cuanto más se parezcan los tests al uso real de la aplicación, más confianza proporcionan".

---

## Instalación

```bash
pnpm add -D @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

---

## Funciones principales

### `render`

```typescript
import { render, screen } from "@testing-library/react";
import { Button } from "./Button";

it("debe renderizar el botón", () => {
  render(<Button label="Enviar" />);
  expect(screen.getByText("Enviar")).toBeInTheDocument();
});
```

### `render` con providers

```typescript
import { render, type RenderOptions } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { BrowserRouter } from "react-router-dom";
import type { ReactElement } from "react";

function createTestQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: { retry: false },
      mutations: { retry: false },
    },
  });
}

function AllProviders({ children }: { children: React.ReactNode }) {
  const queryClient = createTestQueryClient();
  return (
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>
        {children}
      </BrowserRouter>
    </QueryClientProvider>
  );
}

function renderWithProviders(
  ui: ReactElement,
  options?: Omit<RenderOptions, "wrapper">
) {
  return render(ui, { wrapper: AllProviders, ...options });
}

export { renderWithProviders, screen };
```

---

## Queries: la herramienta central

### Tipos de queries

| Tipo | Sin match → | Match múltiple → | Uso |
|------|-------------|-------------------|-----|
| `getBy` | Error | Error | El elemento debe existir |
| `queryBy` | `null` | Error | El elemento puede no existir |
| `findBy` | Error (async) | Error | El elemento aparecerá (async) |
| `getAllBy` | Error | Array | Varios elementos deben existir |
| `queryAllBy` | `[]` | Array | Varios elementos pueden no existir |
| `findAllBy` | Error (async) | Array | Varios elementos aparecerán |

### Prioridad de queries (de mayor a menor accesibilidad)

```mermaid
graph TD
    A["1. getByRole - Roles ARIA"] --> B["2. getByLabelText - Labels de form"]
    B --> C["3. getByPlaceholderText - Placeholders"]
    C --> D["4. getByText - Texto visible"]
    D --> E["5. getByDisplayValue - Valores de inputs"]
    E --> F["6. getByAltText - Alt de imágenes"]
    F --> G["7. getByTitle - Atributo title"]
    G --> H["8. getByTestId - data-testid (último recurso)"]

    style A fill:#2ecc71,color:#fff
    style B fill:#2ecc71,color:#fff
    style C fill:#f39c12,color:#fff
    style D fill:#f39c12,color:#fff
    style E fill:#f39c12,color:#fff
    style F fill:#e67e22,color:#fff
    style G fill:#e67e22,color:#fff
    style H fill:#e74c3c,color:#fff
```

### Ejemplos de queries

```typescript
import { render, screen } from "@testing-library/react";

render(<LoginForm />);

// Por rol (RECOMENDADO)
screen.getByRole("button", { name: "Iniciar sesión" });
screen.getByRole("textbox", { name: "Email" });
screen.getByRole("heading", { level: 1 });
screen.getByRole("checkbox", { checked: true });
screen.getByRole("link", { name: /registrar/i });

// Por label (formularios)
screen.getByLabelText("Contraseña");
screen.getByLabelText(/email/i);

// Por texto
screen.getByText("Bienvenido");
screen.getByText(/bienvenido/i);  // regex case-insensitive

// Por placeholder
screen.getByPlaceholderText("Ingresa tu email");

// Por alt text (imágenes)
screen.getByAltText("Logo de la empresa");

// Por test-id (último recurso)
screen.getByTestId("custom-dropdown");

// Verificar que NO existe
expect(screen.queryByText("Error")).not.toBeInTheDocument();

// Esperar elemento async
const mensaje = await screen.findByText("Datos cargados");
expect(mensaje).toBeInTheDocument();
```

---

## Eventos: `fireEvent` vs `userEvent`

### `fireEvent` (básico)

```typescript
import { render, screen, fireEvent } from "@testing-library/react";
import { Counter } from "./Counter";

it("debe incrementar el contador", () => {
  render(<Counter />);
  const boton = screen.getByRole("button", { name: "Incrementar" });

  fireEvent.click(boton);

  expect(screen.getByText("Contador: 1")).toBeInTheDocument();
});
```

### `userEvent` (recomendado)

`userEvent` simula interacciones reales del usuario (foco, teclado, secuencias de eventos).

```typescript
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { LoginForm } from "./LoginForm";

it("debe completar y enviar el formulario", async () => {
  const user = userEvent.setup();
  const onSubmit = vi.fn();

  render(<LoginForm onSubmit={onSubmit} />);

  // Escribir en inputs
  await user.type(screen.getByLabelText("Email"), "test@ejemplo.com");
  await user.type(screen.getByLabelText("Contraseña"), "miPassword123");

  // Click
  await user.click(screen.getByRole("button", { name: "Iniciar sesión" }));

  expect(onSubmit).toHaveBeenCalledWith({
    email: "test@ejemplo.com",
    password: "miPassword123",
  });
});
```

### Comparación `fireEvent` vs `userEvent`

| Acción | fireEvent | userEvent |
|--------|-----------|-----------|
| Click | `fireEvent.click(el)` | `await user.click(el)` |
| Escribir | `fireEvent.change(el, { target: { value: 'x' } })` | `await user.type(el, 'x')` |
| Limpiar y escribir | Manual | `await user.clear(el); await user.type(el, 'x')` |
| Seleccionar | `fireEvent.change(select, ...)` | `await user.selectOptions(select, 'valor')` |
| Hover | `fireEvent.mouseOver(el)` | `await user.hover(el)` |
| Tab | Manual | `await user.tab()` |
| Teclado | `fireEvent.keyDown(el, ...)` | `await user.keyboard('{Enter}')` |
| Upload | Manual | `await user.upload(input, file)` |

---

## Matchers de jest-dom

```typescript
// Presencia
expect(elemento).toBeInTheDocument();
expect(elemento).toBeVisible();
expect(elemento).toBeEmptyDOMElement();

// Formularios
expect(input).toBeEnabled();
expect(input).toBeDisabled();
expect(input).toBeRequired();
expect(input).toHaveValue("texto");
expect(checkbox).toBeChecked();
expect(input).toBeValid();
expect(input).toBeInvalid();

// Contenido
expect(elemento).toHaveTextContent("Hola");
expect(elemento).toHaveTextContent(/hola/i);

// Clases y estilos
expect(elemento).toHaveClass("activo");
expect(elemento).toHaveStyle({ color: "red" });

// Atributos
expect(elemento).toHaveAttribute("href", "/home");
expect(elemento).toHaveAttribute("aria-label", "Cerrar");

// Foco
expect(input).toHaveFocus();
```

---

## Patrones comunes

### Testing de listas

```typescript
it("debe mostrar la lista de usuarios", () => {
  const users = [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" },
    { id: 3, name: "Charlie" },
  ];

  render(<UserList users={users} />);

  const items = screen.getAllByRole("listitem");
  expect(items).toHaveLength(3);

  expect(screen.getByText("Alice")).toBeInTheDocument();
  expect(screen.getByText("Bob")).toBeInTheDocument();
  expect(screen.getByText("Charlie")).toBeInTheDocument();
});
```

### Testing de estados de carga

```typescript
it("debe mostrar loading y luego los datos", async () => {
  render(<UserProfile userId={1} />);

  // Estado de carga
  expect(screen.getByText("Cargando...")).toBeInTheDocument();

  // Esperar datos
  const nombre = await screen.findByText("Alice");
  expect(nombre).toBeInTheDocument();

  // Loading ya no está
  expect(screen.queryByText("Cargando...")).not.toBeInTheDocument();
});
```

### Testing de modales

```typescript
it("debe abrir y cerrar el modal", async () => {
  const user = userEvent.setup();
  render(<ModalExample />);

  // Modal no existe inicialmente
  expect(screen.queryByRole("dialog")).not.toBeInTheDocument();

  // Abrir modal
  await user.click(screen.getByRole("button", { name: "Abrir" }));
  expect(screen.getByRole("dialog")).toBeInTheDocument();
  expect(screen.getByText("Contenido del modal")).toBeVisible();

  // Cerrar modal
  await user.click(screen.getByRole("button", { name: "Cerrar" }));
  expect(screen.queryByRole("dialog")).not.toBeInTheDocument();
});
```

### Testing con `waitFor`

```typescript
import { render, screen, waitFor } from "@testing-library/react";

it("debe mostrar mensaje de éxito tras enviar", async () => {
  const user = userEvent.setup();
  render(<ContactForm />);

  await user.type(screen.getByLabelText("Mensaje"), "Hola mundo");
  await user.click(screen.getByRole("button", { name: "Enviar" }));

  await waitFor(() => {
    expect(screen.getByText("Mensaje enviado")).toBeInTheDocument();
  });
});
```

### Testing con `within`

```typescript
import { render, screen, within } from "@testing-library/react";

it("debe buscar dentro de una sección específica", () => {
  render(<Dashboard />);

  const sidebar = screen.getByRole("navigation");
  const enlace = within(sidebar).getByText("Perfil");
  expect(enlace).toBeInTheDocument();
});
```

---

## Ejercicios propuestos

1. **Formulario**: Testea un formulario de registro con validación (campos requeridos, email válido, contraseña mínima).
2. **Lista filtrable**: Testea un componente que filtra una lista al escribir en un input de búsqueda.
3. **Toggle**: Testea un switch que alterna entre modo claro y oscuro.
4. **Accesibilidad**: Asegura que un componente de navegación sea navegable con Tab y Enter.

---

## FAQ

**¿Por qué `getByRole` es preferido sobre `getByTestId`?**
Porque `getByRole` refleja cómo los usuarios (y tecnologías asistivas) perciben la interfaz. Si no puedes encontrar un elemento por rol, probablemente hay un problema de accesibilidad.

**¿Cuándo usar `findBy` vs `waitFor` + `getBy`?**
`findBy` es un atajo para `waitFor(() => getBy(...))`. Usa `findBy` para esperar un solo elemento; usa `waitFor` para aserciones más complejas.

**¿Necesito `act()` manualmente?**
Casi nunca. RTL envuelve `render`, `fireEvent` y `userEvent` en `act` automáticamente. Si ves warnings de `act`, probablemente hay una actualización de estado async no esperada.

---

> Siguiente: [03-playwright-cypress.md](./03-playwright-cypress.md)
