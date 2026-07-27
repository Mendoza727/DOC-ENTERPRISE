# 03 - Clean Architecture en Frontend

## Introducción

Clean Architecture aplica los principios de Robert C. Martin al frontend: separación de responsabilidades, inversión de dependencias y una capa de dominio independiente del framework. El objetivo es que la lógica de negocio no dependa de React, Next.js, ni ninguna librería específica.

---

## Capas de Clean Architecture

```mermaid
graph TD
    subgraph "Capa de Presentación (React)"
        UI[Componentes UI]
        VM[ViewModels / Hooks]
    end

    subgraph "Capa de Aplicación"
        UC[Use Cases / Services]
    end

    subgraph "Capa de Dominio"
        ENT[Entities]
        REPO_INT[Repository Interfaces]
        VO[Value Objects]
    end

    subgraph "Capa de Infraestructura"
        REPO[Repository Implementations]
        API[API Client]
        STORAGE[Local Storage]
        MAPPER[Mappers / DTOs]
    end

    UI --> VM
    VM --> UC
    UC --> ENT
    UC --> REPO_INT
    REPO --> REPO_INT
    REPO --> API
    REPO --> MAPPER

    style UI fill:#3498db,color:#fff
    style VM fill:#3498db,color:#fff
    style UC fill:#2ecc71,color:#fff
    style ENT fill:#f39c12,color:#fff
    style REPO_INT fill:#f39c12,color:#fff
    style VO fill:#f39c12,color:#fff
    style REPO fill:#e74c3c,color:#fff
    style API fill:#e74c3c,color:#fff
    style STORAGE fill:#e74c3c,color:#fff
    style MAPPER fill:#e74c3c,color:#fff
```

### Regla de dependencia

Las dependencias siempre apuntan hacia adentro: la infraestructura depende del dominio, nunca al revés.

| Capa | Conoce | No conoce |
|------|--------|-----------|
| Dominio | Nada externo | React, fetch, APIs |
| Aplicación | Dominio | React, implementaciones concretas |
| Presentación | Aplicación, Dominio | Infraestructura directa |
| Infraestructura | Dominio (interfaces) | Presentación |

---

## Estructura de carpetas

```
src/
├── domain/                      # Capa de dominio (pura)
│   ├── entities/
│   │   ├── User.ts
│   │   ├── Product.ts
│   │   └── Order.ts
│   ├── value-objects/
│   │   ├── Email.ts
│   │   ├── Money.ts
│   │   └── DateRange.ts
│   ├── repositories/            # Interfaces (contratos)
│   │   ├── IUserRepository.ts
│   │   ├── IProductRepository.ts
│   │   └── IOrderRepository.ts
│   └── errors/
│       ├── DomainError.ts
│       └── ValidationError.ts
├── application/                 # Capa de aplicación
│   ├── use-cases/
│   │   ├── user/
│   │   │   ├── LoginUseCase.ts
│   │   │   ├── RegisterUseCase.ts
│   │   │   └── GetProfileUseCase.ts
│   │   ├── product/
│   │   │   ├── ListProductsUseCase.ts
│   │   │   └── SearchProductsUseCase.ts
│   │   └── order/
│   │       ├── CreateOrderUseCase.ts
│   │       └── GetOrderHistoryUseCase.ts
│   └── services/
│       └── NotificationService.ts
├── infrastructure/              # Capa de infraestructura
│   ├── repositories/
│   │   ├── ApiUserRepository.ts
│   │   ├── ApiProductRepository.ts
│   │   └── LocalStorageCartRepository.ts
│   ├── api/
│   │   ├── httpClient.ts
│   │   └── endpoints.ts
│   ├── mappers/
│   │   ├── UserMapper.ts
│   │   └── ProductMapper.ts
│   └── dtos/
│       ├── UserDTO.ts
│       └── ProductDTO.ts
├── presentation/                # Capa de presentación (React)
│   ├── hooks/
│   │   ├── useLogin.ts
│   │   ├── useProducts.ts
│   │   └── useCart.ts
│   ├── components/
│   │   ├── LoginForm.tsx
│   │   ├── ProductList.tsx
│   │   └── CartSummary.tsx
│   ├── pages/
│   │   └── ...
│   └── providers/
│       └── DependencyProvider.tsx
└── di/                          # Inyección de dependencias
    └── container.ts
```

---

## Capa de Dominio

### Entities

```typescript
// domain/entities/User.ts
import { Email } from "../value-objects/Email";

export interface UserProps {
  id: string;
  name: string;
  email: Email;
  role: "admin" | "user";
  createdAt: Date;
}

export class User {
  readonly id: string;
  readonly name: string;
  readonly email: Email;
  readonly role: "admin" | "user";
  readonly createdAt: Date;

  constructor(props: UserProps) {
    this.id = props.id;
    this.name = props.name;
    this.email = props.email;
    this.role = props.role;
    this.createdAt = props.createdAt;
  }

  get isAdmin(): boolean {
    return this.role === "admin";
  }

  get displayName(): string {
    return this.name || this.email.value;
  }
}
```

### Value Objects

```typescript
// domain/value-objects/Email.ts
import { ValidationError } from "../errors/ValidationError";

export class Email {
  readonly value: string;

  constructor(value: string) {
    const normalized = value.trim().toLowerCase();
    if (!Email.isValid(normalized)) {
      throw new ValidationError(`Email inválido: ${value}`);
    }
    this.value = normalized;
  }

  static isValid(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }

  equals(other: Email): boolean {
    return this.value === other.value;
  }

  toString(): string {
    return this.value;
  }
}
```

```typescript
// domain/value-objects/Money.ts
export class Money {
  constructor(
    readonly amount: number,
    readonly currency: string = "USD"
  ) {
    if (amount < 0) throw new Error("El monto no puede ser negativo");
  }

  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error("No se pueden sumar monedas diferentes");
    }
    return new Money(this.amount + other.amount, this.currency);
  }

  multiply(factor: number): Money {
    return new Money(this.amount * factor, this.currency);
  }

  format(): string {
    return new Intl.NumberFormat("es-ES", {
      style: "currency",
      currency: this.currency,
    }).format(this.amount);
  }

  equals(other: Money): boolean {
    return this.amount === other.amount && this.currency === other.currency;
  }
}
```

### Repository Interfaces

```typescript
// domain/repositories/IUserRepository.ts
import { User } from "../entities/User";

export interface IUserRepository {
  getById(id: string): Promise<User>;
  getAll(): Promise<User[]>;
  create(user: Omit<User, "id" | "createdAt">): Promise<User>;
  update(id: string, data: Partial<User>): Promise<User>;
  delete(id: string): Promise<void>;
}

// domain/repositories/IProductRepository.ts
import { Product } from "../entities/Product";

export interface ProductFilters {
  search?: string;
  category?: string;
  minPrice?: number;
  maxPrice?: number;
}

export interface IProductRepository {
  getAll(filters?: ProductFilters): Promise<Product[]>;
  getById(id: string): Promise<Product>;
  search(query: string): Promise<Product[]>;
}
```

---

## Capa de Aplicación

### Use Cases

```typescript
// application/use-cases/user/LoginUseCase.ts
import type { IUserRepository } from "@/domain/repositories/IUserRepository";
import type { IAuthService } from "@/domain/services/IAuthService";
import { Email } from "@/domain/value-objects/Email";

interface LoginInput {
  email: string;
  password: string;
}

interface LoginOutput {
  token: string;
  userId: string;
  name: string;
}

export class LoginUseCase {
  constructor(
    private readonly authService: IAuthService,
    private readonly userRepository: IUserRepository
  ) {}

  async execute(input: LoginInput): Promise<LoginOutput> {
    // Validación de dominio
    const email = new Email(input.email);

    // Autenticación
    const authResult = await this.authService.authenticate(
      email.value,
      input.password
    );

    // Obtener datos del usuario
    const user = await this.userRepository.getById(authResult.userId);

    return {
      token: authResult.token,
      userId: user.id,
      name: user.displayName,
    };
  }
}
```

```typescript
// application/use-cases/product/ListProductsUseCase.ts
import type { IProductRepository, ProductFilters } from "@/domain/repositories/IProductRepository";
import type { Product } from "@/domain/entities/Product";

export class ListProductsUseCase {
  constructor(private readonly productRepository: IProductRepository) {}

  async execute(filters?: ProductFilters): Promise<Product[]> {
    return this.productRepository.getAll(filters);
  }
}
```

---

## Capa de Infraestructura

### Repository Implementation

```typescript
// infrastructure/repositories/ApiUserRepository.ts
import type { IUserRepository } from "@/domain/repositories/IUserRepository";
import { User } from "@/domain/entities/User";
import { httpClient } from "../api/httpClient";
import { UserMapper } from "../mappers/UserMapper";
import type { UserDTO } from "../dtos/UserDTO";

export class ApiUserRepository implements IUserRepository {
  async getById(id: string): Promise<User> {
    const dto = await httpClient.get<UserDTO>(`/users/${id}`);
    return UserMapper.toDomain(dto);
  }

  async getAll(): Promise<User[]> {
    const dtos = await httpClient.get<UserDTO[]>("/users");
    return dtos.map(UserMapper.toDomain);
  }

  async create(data: Omit<User, "id" | "createdAt">): Promise<User> {
    const dto = await httpClient.post<UserDTO>("/users", UserMapper.toDTO(data));
    return UserMapper.toDomain(dto);
  }

  async update(id: string, data: Partial<User>): Promise<User> {
    const dto = await httpClient.patch<UserDTO>(`/users/${id}`, data);
    return UserMapper.toDomain(dto);
  }

  async delete(id: string): Promise<void> {
    await httpClient.delete(`/users/${id}`);
  }
}
```

### Mapper

```typescript
// infrastructure/mappers/UserMapper.ts
import { User } from "@/domain/entities/User";
import { Email } from "@/domain/value-objects/Email";
import type { UserDTO } from "../dtos/UserDTO";

export class UserMapper {
  static toDomain(dto: UserDTO): User {
    return new User({
      id: dto.id,
      name: dto.name,
      email: new Email(dto.email),
      role: dto.role,
      createdAt: new Date(dto.created_at),
    });
  }

  static toDTO(entity: Partial<User>): Partial<UserDTO> {
    return {
      name: entity.name,
      email: entity.email?.value,
      role: entity.role,
    };
  }
}
```

### DTO

```typescript
// infrastructure/dtos/UserDTO.ts
export interface UserDTO {
  id: string;
  name: string;
  email: string;
  role: "admin" | "user";
  created_at: string;  // snake_case desde API
  updated_at: string;
}
```

---

## Capa de Presentación

### Inyección de dependencias

```typescript
// di/container.ts
import { ApiUserRepository } from "@/infrastructure/repositories/ApiUserRepository";
import { ApiProductRepository } from "@/infrastructure/repositories/ApiProductRepository";
import { ApiAuthService } from "@/infrastructure/services/ApiAuthService";
import { LoginUseCase } from "@/application/use-cases/user/LoginUseCase";
import { ListProductsUseCase } from "@/application/use-cases/product/ListProductsUseCase";

// Repositories
const userRepository = new ApiUserRepository();
const productRepository = new ApiProductRepository();
const authService = new ApiAuthService();

// Use Cases
export const loginUseCase = new LoginUseCase(authService, userRepository);
export const listProductsUseCase = new ListProductsUseCase(productRepository);
```

### Hooks (ViewModels)

```typescript
// presentation/hooks/useLogin.ts
import { useState } from "react";
import { loginUseCase } from "@/di/container";

export function useLogin() {
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  async function login(email: string, password: string) {
    setIsLoading(true);
    setError(null);

    try {
      const result = await loginUseCase.execute({ email, password });
      // Guardar token, redirigir, etc.
      return result;
    } catch (err) {
      const message = err instanceof Error ? err.message : "Error desconocido";
      setError(message);
      throw err;
    } finally {
      setIsLoading(false);
    }
  }

  return { login, isLoading, error };
}
```

---

## Flujo completo

```mermaid
sequenceDiagram
    participant UI as LoginForm (React)
    participant Hook as useLogin (Hook)
    participant UC as LoginUseCase
    participant Auth as IAuthService
    participant Repo as IUserRepository
    participant API as ApiUserRepository
    participant HTTP as httpClient
    participant Server as API Server

    UI->>Hook: login(email, password)
    Hook->>UC: execute({ email, password })
    UC->>UC: new Email(email) - validación
    UC->>Auth: authenticate(email, password)
    Auth->>HTTP: POST /auth/login
    HTTP->>Server: HTTP Request
    Server->>HTTP: { token, userId }
    HTTP->>Auth: Response
    Auth->>UC: { token, userId }
    UC->>Repo: getById(userId)
    Repo->>API: getById(userId)
    API->>HTTP: GET /users/{id}
    HTTP->>Server: HTTP Request
    Server->>HTTP: UserDTO
    HTTP->>API: UserDTO
    API->>Repo: User (entity)
    Repo->>UC: User
    UC->>Hook: { token, userId, name }
    Hook->>UI: Actualizar estado
```

---

## Testing por capas

| Capa | Qué testear | Herramienta | Mocks |
|------|-------------|-------------|-------|
| Dominio | Entities, Value Objects | Vitest | Ninguno |
| Aplicación | Use Cases | Vitest | Repository interfaces |
| Infraestructura | Repositories, Mappers | Vitest + MSW | HTTP client |
| Presentación | Hooks, Componentes | RTL | Use cases |

```typescript
// Test de Use Case (sin framework, sin HTTP)
import { LoginUseCase } from "./LoginUseCase";

const mockAuthService = {
  authenticate: vi.fn().mockResolvedValue({ token: "abc", userId: "1" }),
};

const mockUserRepo = {
  getById: vi.fn().mockResolvedValue(new User({ /* ... */ })),
};

describe("LoginUseCase", () => {
  it("debe autenticar y retornar datos del usuario", async () => {
    const useCase = new LoginUseCase(mockAuthService, mockUserRepo);
    const result = await useCase.execute({
      email: "test@test.com",
      password: "password",
    });
    expect(result.token).toBe("abc");
    expect(mockAuthService.authenticate).toHaveBeenCalled();
  });
});
```

---

## Checklist de Clean Architecture

- [ ] Dominio libre de dependencias externas
- [ ] Interfaces definidas en dominio, implementadas en infraestructura
- [ ] Use Cases como punto de entrada a la lógica de negocio
- [ ] Mappers entre DTOs e Entities
- [ ] Inyección de dependencias configurada
- [ ] Tests unitarios del dominio sin mocks
- [ ] Tests de use cases con repos mockeados

---

## Ejercicios propuestos

1. **Entity**: Crea una entidad `Order` con Value Objects `Money` y `OrderStatus`.
2. **Use Case**: Implementa `CreateOrderUseCase` que valide stock y calcule total.
3. **Repository**: Implementa `ApiOrderRepository` con mapper y DTO.
4. **Test**: Testea el Use Case con repositorios mockeados.

---

## FAQ

**¿No es overkill para una app React?**
Para apps pequeñas, sí. Clean Architecture brilla en apps enterprise con lógica de negocio compleja que necesita ser independiente del framework.

**¿Puedo simplificar las capas?**
Sí. Muchos equipos usan solo 3 capas: domain (types + entities), services (lógica + API), y presentation (React). Es un buen punto medio.

**¿Cómo manejo estado global con Clean Architecture?**
El store (Zustand, Redux) vive en la capa de presentación. Los use cases no conocen el store; los hooks actúan como puente.

---

> Siguiente: [04-estructura-nextjs.md](./04-estructura-nextjs.md)
