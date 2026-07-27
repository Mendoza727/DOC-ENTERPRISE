# 01 - Vitest y Jest: Unit Testing en React

## Introducción

Vitest y Jest son los dos frameworks de testing unitario más usados en el ecosistema React. Vitest, nativo de Vite, es la opción recomendada para proyectos nuevos por su velocidad y compatibilidad con la API de Jest.

---

## Comparación Vitest vs Jest

| Característica | Vitest | Jest |
|----------------|--------|------|
| Velocidad | Muy rápida (ESBuild/Vite) | Rápida (Babel) |
| Configuración | Mínima con Vite | Requiere más setup |
| HMR en tests | Sí | No |
| ESM nativo | Sí | Parcial |
| Compatibilidad API Jest | 99% | 100% |
| UI mode | Sí (`--ui`) | No nativo |
| Comunidad | Creciendo rápido | Muy grande |
| Next.js soporte | Via config | Nativo |

---

## Instalación y configuración de Vitest

### Instalación

```bash
pnpm add -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

### Configuración en `vite.config.ts`

```typescript
/// <reference types="vitest/config" />
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: "jsdom",
    setupFiles: ["./src/test/setup.ts"],
    include: ["src/**/*.{test,spec}.{ts,tsx}"],
    coverage: {
      provider: "v8",
      reporter: ["text", "json", "html"],
      exclude: [
        "node_modules/",
        "src/test/",
        "**/*.d.ts",
        "**/*.config.*",
      ],
      thresholds: {
        branches: 80,
        functions: 80,
        lines: 80,
        statements: 80,
      },
    },
  },
});
```

### Archivo de setup (`src/test/setup.ts`)

```typescript
import "@testing-library/jest-dom/vitest";
import { cleanup } from "@testing-library/react";
import { afterEach } from "vitest";

// Limpieza automática después de cada test
afterEach(() => {
  cleanup();
});
```

### Scripts en `package.json`

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage",
    "test:ui": "vitest --ui"
  }
}
```

---

## Estructura de un test

### `describe`, `it`, `expect`

```typescript
import { describe, it, expect } from "vitest";
import { sumar, dividir } from "./math";

describe("math utils", () => {
  describe("sumar", () => {
    it("debe sumar dos números positivos", () => {
      expect(sumar(2, 3)).toBe(5);
    });

    it("debe manejar números negativos", () => {
      expect(sumar(-1, -2)).toBe(-3);
    });

    it("debe retornar el mismo número al sumar 0", () => {
      expect(sumar(5, 0)).toBe(5);
    });
  });

  describe("dividir", () => {
    it("debe dividir correctamente", () => {
      expect(dividir(10, 2)).toBe(5);
    });

    it("debe lanzar error al dividir por cero", () => {
      expect(() => dividir(10, 0)).toThrow("División por cero");
    });
  });
});
```

### Matchers principales

```typescript
// Igualdad
expect(valor).toBe(5);                    // igualdad estricta (===)
expect(objeto).toEqual({ a: 1 });         // igualdad profunda
expect(valor).not.toBe(3);                // negación

// Truthiness
expect(valor).toBeTruthy();
expect(valor).toBeFalsy();
expect(valor).toBeNull();
expect(valor).toBeUndefined();
expect(valor).toBeDefined();

// Números
expect(valor).toBeGreaterThan(3);
expect(valor).toBeLessThanOrEqual(10);
expect(0.1 + 0.2).toBeCloseTo(0.3);

// Strings
expect(texto).toMatch(/patrón/);
expect(texto).toContain("subcadena");

// Arrays y objetos
expect(array).toContain("elemento");
expect(array).toHaveLength(3);
expect(objeto).toHaveProperty("clave", "valor");

// Excepciones
expect(() => fn()).toThrow();
expect(() => fn()).toThrow("mensaje");
expect(() => fn()).toThrowError(CustomError);
```

---

## Mocking

### Mock de funciones

```typescript
import { describe, it, expect, vi } from "vitest";

describe("mocking de funciones", () => {
  it("debe crear un mock básico", () => {
    const mockFn = vi.fn();
    mockFn("arg1", "arg2");

    expect(mockFn).toHaveBeenCalled();
    expect(mockFn).toHaveBeenCalledWith("arg1", "arg2");
    expect(mockFn).toHaveBeenCalledTimes(1);
  });

  it("debe retornar un valor mockeado", () => {
    const mockFn = vi.fn().mockReturnValue(42);
    expect(mockFn()).toBe(42);
  });

  it("debe mockear implementación", () => {
    const mockFn = vi.fn().mockImplementation((a: number, b: number) => a + b);
    expect(mockFn(2, 3)).toBe(5);
  });

  it("debe mockear valores resueltos (async)", async () => {
    const mockFn = vi.fn().mockResolvedValue({ id: 1, name: "Test" });
    const result = await mockFn();
    expect(result).toEqual({ id: 1, name: "Test" });
  });
});
```

### Mock de módulos

```typescript
import { describe, it, expect, vi } from "vitest";

// Mock completo del módulo
vi.mock("./api/users", () => ({
  fetchUsers: vi.fn().mockResolvedValue([
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" },
  ]),
  createUser: vi.fn().mockResolvedValue({ id: 3, name: "Charlie" }),
}));

// Mock parcial (mantiene el resto del módulo)
vi.mock("./utils", async (importOriginal) => {
  const mod = await importOriginal<typeof import("./utils")>();
  return {
    ...mod,
    formatDate: vi.fn().mockReturnValue("2026-01-01"),
  };
});

import { fetchUsers } from "./api/users";

describe("con módulos mockeados", () => {
  it("debe usar el mock de fetchUsers", async () => {
    const users = await fetchUsers();
    expect(users).toHaveLength(2);
    expect(fetchUsers).toHaveBeenCalled();
  });
});
```

### Mock de timers

```typescript
import { describe, it, expect, vi, beforeEach, afterEach } from "vitest";

describe("timers", () => {
  beforeEach(() => {
    vi.useFakeTimers();
  });

  afterEach(() => {
    vi.useRealTimers();
  });

  it("debe avanzar timers", () => {
    const callback = vi.fn();
    setTimeout(callback, 1000);

    vi.advanceTimersByTime(999);
    expect(callback).not.toHaveBeenCalled();

    vi.advanceTimersByTime(1);
    expect(callback).toHaveBeenCalledOnce();
  });

  it("debe ejecutar todos los timers pendientes", () => {
    const callback = vi.fn();
    setTimeout(callback, 5000);
    setInterval(callback, 1000);

    vi.runAllTimers();
    expect(callback).toHaveBeenCalled();
  });
});
```

### Spy en métodos existentes

```typescript
import { describe, it, expect, vi } from "vitest";

describe("spies", () => {
  it("debe espiar console.log", () => {
    const spy = vi.spyOn(console, "log").mockImplementation(() => {});

    console.log("test");

    expect(spy).toHaveBeenCalledWith("test");
    spy.mockRestore();
  });

  it("debe espiar un método de objeto", () => {
    const servicio = {
      obtenerDatos: () => [1, 2, 3],
    };

    const spy = vi.spyOn(servicio, "obtenerDatos");
    servicio.obtenerDatos();

    expect(spy).toHaveBeenCalled();
    expect(spy).toHaveReturnedWith([1, 2, 3]);
  });
});
```

---

## Coverage

### Ejecutar coverage

```bash
pnpm test:coverage
```

### Interpretar el reporte

```
--------------------|---------|----------|---------|---------|
File                | % Stmts | % Branch | % Funcs | % Lines |
--------------------|---------|----------|---------|---------|
All files           |   87.5  |    82.3  |   90.1  |   87.5  |
 src/utils/math.ts  |   100   |    100   |   100   |   100   |
 src/hooks/useAuth  |   75.0  |    66.7  |   80.0  |   75.0  |
--------------------|---------|----------|---------|---------|
```

| Métrica | Descripción |
|---------|-------------|
| Statements | Porcentaje de sentencias ejecutadas |
| Branches | Porcentaje de ramas condicionales cubiertas |
| Functions | Porcentaje de funciones invocadas |
| Lines | Porcentaje de líneas ejecutadas |

---

## Flujo de ejecución de tests

```mermaid
sequenceDiagram
    participant Dev as Desarrollador
    participant CLI as Vitest CLI
    participant Runner as Test Runner
    participant Report as Reporter

    Dev->>CLI: pnpm test
    CLI->>Runner: Descubre archivos *.test.ts
    Runner->>Runner: Ejecuta beforeAll/beforeEach
    Runner->>Runner: Ejecuta cada it/test
    Runner->>Runner: Ejecuta afterEach/afterAll
    Runner->>Report: Recopila resultados
    Report->>Dev: Muestra pass/fail + coverage
```

---

## Hooks de ciclo de vida

```typescript
import { describe, it, beforeAll, afterAll, beforeEach, afterEach } from "vitest";

describe("ciclo de vida", () => {
  beforeAll(() => {
    // Se ejecuta UNA vez antes de todos los tests del describe
    console.log("Setup global");
  });

  afterAll(() => {
    // Se ejecuta UNA vez después de todos los tests
    console.log("Teardown global");
  });

  beforeEach(() => {
    // Se ejecuta antes de CADA test
    console.log("Setup individual");
  });

  afterEach(() => {
    // Se ejecuta después de CADA test
    console.log("Cleanup individual");
  });

  it("test 1", () => { /* ... */ });
  it("test 2", () => { /* ... */ });
});
```

---

## Ejercicios propuestos

1. **Básico**: Crea una función `capitalize(str: string): string` y escribe 5 tests para ella.
2. **Mocking**: Mockea `fetch` para testear una función `getUser(id: number)` que llama a una API.
3. **Timers**: Testea un `debounce` personalizado usando fake timers.
4. **Coverage**: Consigue 100% de coverage en un módulo de validación de formularios.

---

## FAQ

**¿Cuándo usar `vi.fn()` vs `vi.spyOn()`?**
Usa `vi.fn()` para crear funciones mock desde cero. Usa `vi.spyOn()` cuando necesitas observar (y opcionalmente modificar) una función que ya existe.

**¿Los mocks se limpian automáticamente?**
Con `globals: true` y `restoreMocks: true` en la config de Vitest, sí. De lo contrario, usa `vi.restoreAllMocks()` en `afterEach`.

**¿Puedo migrar de Jest a Vitest fácilmente?**
Sí. Reemplaza `jest.fn()` por `vi.fn()`, `jest.mock()` por `vi.mock()`, y ajusta la configuración. La API es casi idéntica.

---

> Siguiente: [02-react-testing-library.md](./02-react-testing-library.md)
