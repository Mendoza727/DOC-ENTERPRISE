# 03 - Playwright y Cypress: Testing E2E

## Introducción

Los tests End-to-End (E2E) validan flujos completos de la aplicación tal como los experimenta el usuario final, incluyendo navegación, formularios, interacciones con el backend y renderizado real del navegador.

---

## Comparación Playwright vs Cypress

| Característica | Playwright | Cypress |
|----------------|------------|---------|
| Navegadores | Chromium, Firefox, WebKit | Chrome, Firefox, Edge, Electron |
| Ejecución | Fuera del navegador | Dentro del navegador |
| Multi-tab/multi-origen | Sí | Limitado |
| Velocidad | Muy rápida | Rápida |
| Auto-wait | Sí (nativo) | Sí (nativo) |
| API Network Mocking | Sí (`route`) | Sí (`intercept`) |
| Debugging | Trace Viewer, VS Code | Time Travel UI |
| Lenguaje | TS/JS, Python, Java, C# | TS/JS |
| Paralelismo | Nativo | Con Cypress Cloud |
| Mobile testing | Emulación | Limitado |
| iframes | Soporte completo | Limitado |
| Modelo de pricing | 100% Open Source | Open Source + Cloud (pago) |

---

## Playwright

### Instalación

```bash
pnpm add -D @playwright/test
npx playwright install
```

### Configuración (`playwright.config.ts`)

```typescript
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "./e2e",
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [
    ["html"],
    ["json", { outputFile: "test-results/results.json" }],
  ],
  use: {
    baseURL: "http://localhost:3000",
    trace: "on-first-retry",
    screenshot: "only-on-failure",
    video: "retain-on-failure",
  },
  projects: [
    {
      name: "chromium",
      use: { ...devices["Desktop Chrome"] },
    },
    {
      name: "firefox",
      use: { ...devices["Desktop Firefox"] },
    },
    {
      name: "webkit",
      use: { ...devices["Desktop Safari"] },
    },
    {
      name: "mobile-chrome",
      use: { ...devices["Pixel 5"] },
    },
  ],
  webServer: {
    command: "pnpm dev",
    url: "http://localhost:3000",
    reuseExistingServer: !process.env.CI,
  },
});
```

### Test básico

```typescript
import { test, expect } from "@playwright/test";

test.describe("Página de inicio", () => {
  test("debe mostrar el título principal", async ({ page }) => {
    await page.goto("/");
    await expect(page).toHaveTitle(/Mi Aplicación/);
    await expect(page.getByRole("heading", { level: 1 })).toHaveText("Bienvenido");
  });

  test("debe navegar a la página de contacto", async ({ page }) => {
    await page.goto("/");
    await page.getByRole("link", { name: "Contacto" }).click();
    await expect(page).toHaveURL("/contacto");
    await expect(page.getByRole("heading")).toHaveText("Contáctanos");
  });
});
```

### Flujo de login completo

```typescript
import { test, expect } from "@playwright/test";

test.describe("Autenticación", () => {
  test("login exitoso redirige al dashboard", async ({ page }) => {
    await page.goto("/login");

    await page.getByLabel("Email").fill("admin@ejemplo.com");
    await page.getByLabel("Contraseña").fill("password123");
    await page.getByRole("button", { name: "Iniciar sesión" }).click();

    // Esperar redirección
    await expect(page).toHaveURL("/dashboard");
    await expect(page.getByText("Bienvenido, Admin")).toBeVisible();
  });

  test("login fallido muestra error", async ({ page }) => {
    await page.goto("/login");

    await page.getByLabel("Email").fill("wrong@ejemplo.com");
    await page.getByLabel("Contraseña").fill("wrongpass");
    await page.getByRole("button", { name: "Iniciar sesión" }).click();

    await expect(page.getByRole("alert")).toHaveText("Credenciales inválidas");
    await expect(page).toHaveURL("/login");
  });
});
```

### Interceptar requests de red

```typescript
import { test, expect } from "@playwright/test";

test("debe mostrar datos mockeados de la API", async ({ page }) => {
  // Interceptar la llamada a la API
  await page.route("**/api/users", async (route) => {
    await route.fulfill({
      status: 200,
      contentType: "application/json",
      body: JSON.stringify([
        { id: 1, name: "Alice Mock" },
        { id: 2, name: "Bob Mock" },
      ]),
    });
  });

  await page.goto("/users");

  await expect(page.getByText("Alice Mock")).toBeVisible();
  await expect(page.getByText("Bob Mock")).toBeVisible();
});

test("debe manejar error de API", async ({ page }) => {
  await page.route("**/api/users", async (route) => {
    await route.fulfill({ status: 500 });
  });

  await page.goto("/users");
  await expect(page.getByText("Error al cargar usuarios")).toBeVisible();
});
```

### Page Object Model (POM)

```typescript
// e2e/pages/LoginPage.ts
import { type Page, type Locator } from "@playwright/test";

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;
  readonly errorAlert: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByLabel("Email");
    this.passwordInput = page.getByLabel("Contraseña");
    this.submitButton = page.getByRole("button", { name: "Iniciar sesión" });
    this.errorAlert = page.getByRole("alert");
  }

  async goto() {
    await this.page.goto("/login");
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
}

// e2e/tests/login.spec.ts
import { test, expect } from "@playwright/test";
import { LoginPage } from "../pages/LoginPage";

test("login exitoso", async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login("admin@ejemplo.com", "password123");
  await expect(page).toHaveURL("/dashboard");
});
```

### Fixtures personalizados

```typescript
// e2e/fixtures.ts
import { test as base } from "@playwright/test";
import { LoginPage } from "./pages/LoginPage";
import { DashboardPage } from "./pages/DashboardPage";

type MyFixtures = {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
  authenticatedPage: DashboardPage;
};

export const test = base.extend<MyFixtures>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
  dashboardPage: async ({ page }, use) => {
    await use(new DashboardPage(page));
  },
  authenticatedPage: async ({ page }, use) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login("admin@ejemplo.com", "password123");
    const dashboard = new DashboardPage(page);
    await use(dashboard);
  },
});

export { expect } from "@playwright/test";
```

---

## Cypress

### Instalación

```bash
pnpm add -D cypress
npx cypress open
```

### Configuración (`cypress.config.ts`)

```typescript
import { defineConfig } from "cypress";

export default defineConfig({
  e2e: {
    baseUrl: "http://localhost:3000",
    viewportWidth: 1280,
    viewportHeight: 720,
    video: false,
    screenshotOnRunFailure: true,
    defaultCommandTimeout: 10000,
    setupNodeEvents(on, config) {
      // plugins aquí
    },
  },
});
```

### Test básico en Cypress

```typescript
// cypress/e2e/home.cy.ts
describe("Página de inicio", () => {
  beforeEach(() => {
    cy.visit("/");
  });

  it("debe mostrar el título", () => {
    cy.get("h1").should("contain.text", "Bienvenido");
  });

  it("debe navegar a contacto", () => {
    cy.contains("a", "Contacto").click();
    cy.url().should("include", "/contacto");
  });
});
```

### Intercept en Cypress

```typescript
describe("Usuarios", () => {
  it("debe mostrar datos mockeados", () => {
    cy.intercept("GET", "/api/users", {
      statusCode: 200,
      body: [
        { id: 1, name: "Alice Mock" },
        { id: 2, name: "Bob Mock" },
      ],
    }).as("getUsers");

    cy.visit("/users");
    cy.wait("@getUsers");

    cy.contains("Alice Mock").should("be.visible");
    cy.contains("Bob Mock").should("be.visible");
  });
});
```

---

## Flujo E2E en CI/CD

```mermaid
graph LR
    A[Push / PR] --> B[Install deps]
    B --> C[Build app]
    C --> D[Start server]
    D --> E[Run E2E tests]
    E --> F{Pass?}
    F -->|Sí| G[Deploy]
    F -->|No| H[Report + Screenshots]

    style G fill:#2ecc71,color:#fff
    style H fill:#e74c3c,color:#fff
```

### GitHub Actions para Playwright

```yaml
# .github/workflows/e2e.yml
name: E2E Tests
on: [push, pull_request]

jobs:
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: pnpm
      - run: pnpm install
      - run: npx playwright install --with-deps
      - run: pnpm build
      - run: pnpm exec playwright test
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

---

## Cuándo usar cada herramienta

| Escenario | Recomendación |
|-----------|---------------|
| Proyecto nuevo | Playwright |
| Equipo ya usa Cypress | Mantener Cypress |
| Multi-navegador estricto | Playwright |
| Debugging visual interactivo | Cypress |
| Testing de APIs | Playwright |
| Mobile responsive testing | Playwright |
| Component testing aislado | Cypress Component Testing |

---

## Ejercicios propuestos

1. **Login flow**: Escribe un test E2E completo de registro, login y logout.
2. **CRUD**: Testea la creación, lectura, edición y eliminación de un recurso.
3. **POM**: Implementa Page Object Model para 3 páginas diferentes.
4. **Visual regression**: Configura screenshot comparison en Playwright.

---

## FAQ

**¿Playwright o Cypress para un proyecto nuevo?**
Playwright es la recomendación actual: es más rápido, soporta más navegadores, es 100% open source y tiene mejor soporte para escenarios complejos.

**¿Cuántos tests E2E debo tener?**
Pocos pero significativos. Cubre los flujos críticos de negocio (login, checkout, formularios principales). No intentes testear cada detalle con E2E.

**¿Puedo correr E2E en paralelo?**
Playwright lo soporta nativamente. Cypress requiere Cypress Cloud para paralelismo real entre máquinas.

---

> Siguiente: [04-patrones-testing.md](./04-patrones-testing.md)
