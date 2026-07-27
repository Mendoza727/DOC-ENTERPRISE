# 01 - Arquitectura Feature-First

## Introducción

La arquitectura Feature-First organiza el código por funcionalidades de negocio en lugar de por tipo de archivo. Cada feature es un módulo autónomo con sus propios componentes, hooks, servicios y tests.

---

## Estructura Feature-First

```
src/
├── app/                    # Entry point, routing, providers
│   ├── App.tsx
│   ├── providers.tsx
│   └── router.tsx
├── features/               # Módulos de negocio
│   ├── auth/
│   │   ├── components/
│   │   │   ├── LoginForm.tsx
│   │   │   ├── RegisterForm.tsx
│   │   │   └── AuthGuard.tsx
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   └── useSession.ts
│   │   ├── services/
│   │   │   └── authService.ts
│   │   ├── stores/
│   │   │   └── authStore.ts
│   │   ├── types/
│   │   │   └── auth.types.ts
│   │   ├── utils/
│   │   │   └── tokenUtils.ts
│   │   ├── __tests__/
│   │   │   ├── LoginForm.test.tsx
│   │   │   └── useAuth.test.ts
│   │   └── index.ts          # Barrel export
│   ├── products/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── types/
│   │   └── index.ts
│   ├── cart/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── stores/
│   │   └── index.ts
│   └── checkout/
│       ├── components/
│       ├── hooks/
│       ├── services/
│       └── index.ts
├── shared/                 # Código compartido
│   ├── components/
│   │   ├── ui/             # Componentes base (Button, Input, Modal)
│   │   └── layout/         # Header, Footer, Sidebar
│   ├── hooks/
│   │   ├── useDebounce.ts
│   │   └── useLocalStorage.ts
│   ├── lib/
│   │   ├── api.ts          # Cliente HTTP
│   │   └── queryClient.ts
│   ├── types/
│   │   └── common.types.ts
│   └── utils/
│       ├── formatters.ts
│       └── validators.ts
├── config/
│   └── env.ts
└── test/
    ├── setup.ts
    └── mocks/
```

---

## Reglas de dependencia

```mermaid
graph TD
    APP[app/] --> FEATURES[features/]
    APP --> SHARED[shared/]
    FEATURES --> SHARED
    FEATURES -.->|PROHIBIDO| FEATURES2[otra feature/]
    SHARED -.->|PROHIBIDO| FEATURES3[features/]

    style APP fill:#e74c3c,color:#fff
    style FEATURES fill:#f39c12,color:#fff
    style SHARED fill:#2ecc71,color:#fff
    style FEATURES2 fill:#95a5a6,color:#fff
    style FEATURES3 fill:#95a5a6,color:#fff
```

| Desde | Hacia | Permitido |
|-------|-------|-----------|
| `app/` | `features/`, `shared/` | Si |
| `features/X` | `shared/` | Si |
| `features/X` | `features/Y` | No (usar shared o eventos) |
| `shared/` | `features/` | No |
| `shared/` | `shared/` | Si |

---

## Barrel Exports

### Definir la API pública del feature

```typescript
// features/auth/index.ts
// Solo exportar lo que otros módulos necesitan

// Componentes
export { LoginForm } from "./components/LoginForm";
export { RegisterForm } from "./components/RegisterForm";
export { AuthGuard } from "./components/AuthGuard";

// Hooks
export { useAuth } from "./hooks/useAuth";
export { useSession } from "./hooks/useSession";

// Tipos
export type { User, LoginCredentials, AuthState } from "./types/auth.types";

// NO exportar:
// - Componentes internos (FormField, PasswordStrength)
// - Servicios (authService) - solo el hook los usa
// - Stores (authStore) - solo hooks internos lo usan
// - Utils internos (tokenUtils)
```

### Usar el feature desde fuera

```typescript
// app/pages/LoginPage.tsx
import { LoginForm, useAuth } from "@/features/auth";
import type { LoginCredentials } from "@/features/auth";

export function LoginPage() {
  const { login, isLoading } = useAuth();

  const handleLogin = async (credentials: LoginCredentials) => {
    await login(credentials);
  };

  return (
    <div className="flex items-center justify-center min-h-screen">
      <LoginForm onSubmit={handleLogin} isLoading={isLoading} />
    </div>
  );
}
```

### Configurar ESLint para importaciones

```typescript
// .eslintrc.cjs
module.exports = {
  plugins: ["boundaries"],
  settings: {
    "boundaries/elements": [
      { type: "app", pattern: "src/app/*" },
      { type: "features", pattern: "src/features/*" },
      { type: "shared", pattern: "src/shared/*" },
    ],
  },
  rules: {
    "boundaries/element-types": [
      "error",
      {
        default: "disallow",
        rules: [
          { from: "app", allow: ["features", "shared"] },
          { from: "features", allow: ["shared"] },
          { from: "shared", allow: ["shared"] },
        ],
      },
    ],
    // Forzar barrel imports para features
    "no-restricted-imports": [
      "error",
      {
        patterns: [
          {
            group: ["@/features/*/*"],
            message: "Importa desde @/features/nombre, no desde subcarpetas internas.",
          },
        ],
      },
    ],
  },
};
```

---

## Ejemplo completo: Feature de productos

### Tipos

```typescript
// features/products/types/product.types.ts
export interface Product {
  id: string;
  name: string;
  description: string;
  price: number;
  category: string;
  imageUrl: string;
  stock: number;
  createdAt: string;
}

export interface ProductFilters {
  search?: string;
  category?: string;
  minPrice?: number;
  maxPrice?: number;
  sortBy?: "name" | "price" | "date";
  sortOrder?: "asc" | "desc";
}

export interface CreateProductDTO {
  name: string;
  description: string;
  price: number;
  category: string;
  imageUrl: string;
  stock: number;
}
```

### Servicio

```typescript
// features/products/services/productService.ts
import { api } from "@/shared/lib/api";
import type { Product, ProductFilters, CreateProductDTO } from "../types/product.types";

export const productService = {
  async getAll(filters?: ProductFilters): Promise<Product[]> {
    const params = new URLSearchParams();
    if (filters?.search) params.set("search", filters.search);
    if (filters?.category) params.set("category", filters.category);
    return api.get<Product[]>(`/products?${params}`);
  },

  async getById(id: string): Promise<Product> {
    return api.get<Product>(`/products/${id}`);
  },

  async create(data: CreateProductDTO): Promise<Product> {
    return api.post<Product>("/products", data);
  },

  async update(id: string, data: Partial<CreateProductDTO>): Promise<Product> {
    return api.patch<Product>(`/products/${id}`, data);
  },

  async delete(id: string): Promise<void> {
    return api.delete(`/products/${id}`);
  },
};
```

### Hook

```typescript
// features/products/hooks/useProducts.ts
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { productService } from "../services/productService";
import type { ProductFilters, CreateProductDTO } from "../types/product.types";

const PRODUCTS_KEY = ["products"] as const;

export function useProducts(filters?: ProductFilters) {
  return useQuery({
    queryKey: [...PRODUCTS_KEY, filters],
    queryFn: () => productService.getAll(filters),
  });
}

export function useProduct(id: string) {
  return useQuery({
    queryKey: [...PRODUCTS_KEY, id],
    queryFn: () => productService.getById(id),
    enabled: !!id,
  });
}

export function useCreateProduct() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (data: CreateProductDTO) => productService.create(data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: PRODUCTS_KEY });
    },
  });
}
```

### Componente

```typescript
// features/products/components/ProductCard.tsx
import type { Product } from "../types/product.types";

interface ProductCardProps {
  product: Product;
  onAddToCart?: (product: Product) => void;
}

export function ProductCard({ product, onAddToCart }: ProductCardProps) {
  return (
    <div className="border rounded-lg p-4 hover:shadow-lg transition-shadow">
      <img
        src={product.imageUrl}
        alt={product.name}
        className="w-full h-48 object-cover rounded"
      />
      <h3 className="mt-2 font-semibold text-lg">{product.name}</h3>
      <p className="text-gray-600 text-sm line-clamp-2">{product.description}</p>
      <div className="mt-2 flex justify-between items-center">
        <span className="text-xl font-bold">${product.price}</span>
        <button
          onClick={() => onAddToCart?.(product)}
          disabled={product.stock === 0}
          className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700 disabled:opacity-50"
        >
          {product.stock > 0 ? "Agregar" : "Agotado"}
        </button>
      </div>
    </div>
  );
}
```

### Barrel export

```typescript
// features/products/index.ts
export { ProductCard } from "./components/ProductCard";
export { ProductList } from "./components/ProductList";
export { ProductFiltersBar } from "./components/ProductFiltersBar";
export { useProducts, useProduct, useCreateProduct } from "./hooks/useProducts";
export type { Product, ProductFilters, CreateProductDTO } from "./types/product.types";
```

---

## Comunicación entre features

Cuando dos features necesitan comunicarse, las opciones son:

```mermaid
graph TD
    A[Feature A necesita datos de Feature B]
    A --> B{¿Qué tipo de comunicación?}
    B --> C[Shared store]
    B --> D[Event bus]
    B --> E[Props desde app/]
    B --> F[URL/Query params]

    C --> C1["Zustand store en shared/"]
    D --> D1["EventEmitter o custom events"]
    E --> E1["La página conecta ambos features"]
    F --> F1["Comunicación via URL"]

    style E fill:#2ecc71,color:#fff
```

```typescript
// app/pages/ProductDetailPage.tsx
// La página (app/) importa de ambos features y los conecta
import { useProduct } from "@/features/products";
import { useAddToCart } from "@/features/cart";

export function ProductDetailPage({ id }: { id: string }) {
  const { data: product } = useProduct(id);
  const { mutate: addToCart } = useAddToCart();

  if (!product) return null;

  return (
    <ProductDetail
      product={product}
      onAddToCart={() => addToCart({ productId: product.id, quantity: 1 })}
    />
  );
}
```

---

## Checklist Feature-First

- [ ] Organizar código por features, no por tipo de archivo
- [ ] Crear barrel exports (`index.ts`) para cada feature
- [ ] Configurar reglas de importación con ESLint
- [ ] Mantener shared/ para código verdaderamente compartido
- [ ] No importar entre features directamente
- [ ] Documentar la estructura para nuevos miembros del equipo
- [ ] Revisar periódicamente que shared/ no crezca demasiado

---

## Ejercicios propuestos

1. **Migración**: Toma un proyecto organizado por tipo (`components/`, `hooks/`, `services/`) y reorganízalo por features.
2. **Feature completa**: Crea una feature de "notificaciones" con componentes, hooks, servicio y types.
3. **Barrel exports**: Configura `no-restricted-imports` para prohibir importaciones internas de features.
4. **Comunicación**: Implementa comunicación entre feature "products" y feature "wishlist" sin acoplamiento directo.

---

## FAQ

**¿Cuántos archivos justifican crear un feature?**
Si un conjunto de archivos (componentes, hooks, servicios) está cohesionado y crece junto, ya es un feature. Incluso 3-4 archivos pueden ser un feature.

**¿Qué pasa cuando shared/ crece demasiado?**
Revisa si algo en shared/ realmente pertenece a un feature específico. shared/ debe contener solo código verdaderamente genérico y reutilizable.

**¿Puedo anidar features?**
Sí, pero con cuidado. `features/orders/sub-features/returns/` es válido si "returns" solo tiene sentido dentro de "orders". Si no, es mejor como feature independiente.

---

> Siguiente: [02-atomic-design.md](./02-atomic-design.md)
