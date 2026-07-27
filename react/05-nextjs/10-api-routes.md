# 08 - API Routes (Route Handlers)

## Objetivo

Crear API endpoints en Next.js 15 con Route Handlers: métodos HTTP, parámetros,
validación, streaming y patrones de uso.

---

## ¿Qué son los Route Handlers?

Los Route Handlers son archivos `route.ts` dentro de `app/` que definen endpoints HTTP.
Son el equivalente de API Routes del Pages Router, pero con la Web API estándar.

```
app/
├── api/
│   ├── usuarios/
│   │   ├── route.ts           → GET/POST /api/usuarios
│   │   └── [id]/
│   │       └── route.ts       → GET/PUT/DELETE /api/usuarios/123
│   ├── auth/
│   │   └── login/
│   │       └── route.ts       → POST /api/auth/login
│   └── health/
│       └── route.ts           → GET /api/health
```

---

## Métodos HTTP Básicos

```typescript
// app/api/usuarios/route.ts
import { NextRequest, NextResponse } from "next/server";

// GET — Obtener todos los usuarios
export async function GET(request: NextRequest) {
  try {
    const usuarios = await db.usuario.findMany({
      select: { id: true, nombre: true, email: true }
    });

    return NextResponse.json(usuarios);
  } catch (error) {
    return NextResponse.json(
      { error: "Error al obtener usuarios" },
      { status: 500 }
    );
  }
}

// POST — Crear un usuario
export async function POST(request: NextRequest) {
  try {
    const body = await request.json();

    // Validación
    if (!body.nombre || !body.email) {
      return NextResponse.json(
        { error: "Nombre y email son obligatorios" },
        { status: 400 }
      );
    }

    const usuario = await db.usuario.create({
      data: {
        nombre: body.nombre,
        email: body.email
      }
    });

    return NextResponse.json(usuario, { status: 201 });
  } catch (error) {
    return NextResponse.json(
      { error: "Error al crear usuario" },
      { status: 500 }
    );
  }
}
```

---

## Rutas Dinámicas con Parámetros

```typescript
// app/api/usuarios/[id]/route.ts
import { NextRequest, NextResponse } from "next/server";

interface RouteParams {
  params: Promise<{ id: string }>; // Next.js 15: params es async
}

// GET — Obtener un usuario por ID
export async function GET(request: NextRequest, { params }: RouteParams) {
  const { id } = await params;

  const usuario = await db.usuario.findUnique({
    where: { id: parseInt(id) }
  });

  if (!usuario) {
    return NextResponse.json(
      { error: "Usuario no encontrado" },
      { status: 404 }
    );
  }

  return NextResponse.json(usuario);
}

// PUT — Actualizar un usuario
export async function PUT(request: NextRequest, { params }: RouteParams) {
  const { id } = await params;
  const body = await request.json();

  try {
    const usuario = await db.usuario.update({
      where: { id: parseInt(id) },
      data: body
    });

    return NextResponse.json(usuario);
  } catch (error) {
    return NextResponse.json(
      { error: "Error al actualizar" },
      { status: 500 }
    );
  }
}

// DELETE — Eliminar un usuario
export async function DELETE(request: NextRequest, { params }: RouteParams) {
  const { id } = await params;

  try {
    await db.usuario.delete({
      where: { id: parseInt(id) }
    });

    return new NextResponse(null, { status: 204 }); // No content
  } catch (error) {
    return NextResponse.json(
      { error: "Error al eliminar" },
      { status: 500 }
    );
  }
}
```

---

## Query Parameters y Headers

```typescript
// app/api/productos/route.ts
export async function GET(request: NextRequest) {
  // Leer query parameters
  const searchParams = request.nextUrl.searchParams;
  const pagina = parseInt(searchParams.get("pagina") ?? "1");
  const limite = parseInt(searchParams.get("limite") ?? "10");
  const busqueda = searchParams.get("q") ?? "";
  const categoria = searchParams.get("categoria");

  // Leer headers
  const authHeader = request.headers.get("Authorization");
  const contentType = request.headers.get("Content-Type");

  // Construir query
  const where: Record<string, unknown> = {};
  if (busqueda) {
    where.nombre = { contains: busqueda, mode: "insensitive" };
  }
  if (categoria) {
    where.categoria = categoria;
  }

  const [productos, total] = await Promise.all([
    db.producto.findMany({
      where,
      skip: (pagina - 1) * limite,
      take: limite,
      orderBy: { nombre: "asc" }
    }),
    db.producto.count({ where })
  ]);

  // Respuesta paginada
  return NextResponse.json({
    datos: productos,
    paginacion: {
      pagina,
      limite,
      total,
      totalPaginas: Math.ceil(total / limite)
    }
  });
}
```

---

## Validación con Zod

```typescript
// app/api/usuarios/route.ts
import { NextRequest, NextResponse } from "next/server";
import { z } from "zod";

const esquemaCrearUsuario = z.object({
  nombre: z.string().min(2, "Nombre: mínimo 2 caracteres").max(100),
  email: z.string().email("Email inválido"),
  edad: z.number().int().min(18, "Debe ser mayor de edad").optional(),
  rol: z.enum(["admin", "editor", "viewer"]).default("viewer")
});

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();

    // Validar con Zod
    const validacion = esquemaCrearUsuario.safeParse(body);

    if (!validacion.success) {
      return NextResponse.json(
        {
          error: "Datos inválidos",
          detalles: validacion.error.flatten().fieldErrors
        },
        { status: 400 }
      );
    }

    // Los datos están validados y tipados
    const usuario = await db.usuario.create({
      data: validacion.data
    });

    return NextResponse.json(usuario, { status: 201 });
  } catch (error) {
    if (error instanceof SyntaxError) {
      return NextResponse.json(
        { error: "JSON malformado" },
        { status: 400 }
      );
    }
    return NextResponse.json(
      { error: "Error interno del servidor" },
      { status: 500 }
    );
  }
}
```

---

## Autenticación en Route Handlers

```typescript
// lib/auth.ts — Helper de autenticación
import { NextRequest } from "next/server";
import { jwtVerify } from "jose";

interface UsuarioAuth {
  id: number;
  email: string;
  rol: string;
}

export async function verificarAuth(request: NextRequest): Promise<UsuarioAuth | null> {
  const token = request.headers.get("Authorization")?.replace("Bearer ", "");

  if (!token) return null;

  try {
    const secret = new TextEncoder().encode(process.env.JWT_SECRET!);
    const { payload } = await jwtVerify(token, secret);
    return payload as unknown as UsuarioAuth;
  } catch {
    return null;
  }
}

// app/api/perfil/route.ts — Ruta protegida
import { verificarAuth } from "@/lib/auth";

export async function GET(request: NextRequest) {
  const usuario = await verificarAuth(request);

  if (!usuario) {
    return NextResponse.json(
      { error: "No autorizado" },
      { status: 401 }
    );
  }

  const perfil = await db.usuario.findUnique({
    where: { id: usuario.id }
  });

  return NextResponse.json(perfil);
}
```

---

## Streaming Response

```typescript
// app/api/stream/route.ts — Respuesta por streaming
export async function GET() {
  const encoder = new TextEncoder();

  const stream = new ReadableStream({
    async start(controller) {
      for (let i = 0; i < 10; i++) {
        const data = JSON.stringify({ chunk: i, timestamp: Date.now() });
        controller.enqueue(encoder.encode(`data: ${data}\n\n`));
        await new Promise(resolve => setTimeout(resolve, 1000)); // 1 segundo entre chunks
      }
      controller.close();
    },
  });

  return new Response(stream, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache",
      "Connection": "keep-alive",
    },
  });
}

// Cliente que consume el stream
// const eventSource = new EventSource("/api/stream");
// eventSource.onmessage = (event) => {
//   const data = JSON.parse(event.data);
//   console.log(data);
// };
```

---

## CORS y Headers

```typescript
// app/api/publico/route.ts — Endpoint con CORS
const corsHeaders = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type, Authorization",
};

// OPTIONS — Preflight request
export async function OPTIONS() {
  return new NextResponse(null, {
    status: 204,
    headers: corsHeaders,
  });
}

export async function GET() {
  const data = { message: "API pública" };

  return NextResponse.json(data, { headers: corsHeaders });
}
```

---

## Diagrama: Route Handlers vs Server Actions

```mermaid
flowchart TD
    A{¿Qué necesitas?}
    A --> B{¿Endpoint para clientes<br/>externos/webhooks?}
    B -->|Sí| C[Route Handler]
    B -->|No| D{¿Mutación desde<br/>un formulario React?}
    D -->|Sí| E[Server Action]
    D -->|No| F{¿API para frontend<br/>propio con fetch?}
    F -->|Sí| G[Route Handler o<br/>Server Component fetch directo]
    F -->|No| H[Server Action]
```

| Caso de uso | Solución |
|-------------|---------|
| Webhook de Stripe/GitHub | Route Handler |
| Formulario de contacto | Server Action |
| API para app móvil | Route Handler |
| CRUD desde UI React | Server Action (o Route Handler) |
| SSE / Streaming | Route Handler |
| Proxy a API externa | Route Handler |

---

## Tabla de Status Codes Comunes

| Código | Significado | Cuándo usar |
|--------|-----------|-------------|
| 200 | OK | GET exitoso, PUT exitoso |
| 201 | Created | POST exitoso (recurso creado) |
| 204 | No Content | DELETE exitoso |
| 400 | Bad Request | Validación fallida, JSON malformado |
| 401 | Unauthorized | No autenticado |
| 403 | Forbidden | Autenticado pero sin permisos |
| 404 | Not Found | Recurso no existe |
| 409 | Conflict | Email duplicado, constraint violation |
| 500 | Internal Server Error | Error no manejado |

---

## Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Confundir `route.ts` con `page.tsx` | `route.ts` = API, `page.tsx` = UI. No pueden coexistir en la misma carpeta |
| No manejar errores | Siempre try/catch y status codes apropiados |
| No validar input | SIEMPRE validar con Zod o similar |
| Olvidar CORS para APIs públicas | Sin CORS headers, el navegador bloquea la request |
| Usar Route Handlers para todo | Server Actions son mejores para mutaciones desde la UI |
| No saber que params es async en Next 15 | `const { id } = await params;` |

---

## Ejercicios

1. Crea un CRUD completo de "Productos" con Route Handlers (GET, POST, PUT, DELETE).
2. Implementa paginación, búsqueda y filtrado en un endpoint GET.
3. Agrega autenticación JWT a rutas protegidas.
4. Crea un endpoint de streaming que envíe datos cada segundo.

---

## FAQ

**P: ¿Route Handlers reemplazan a Express/Fastify?**
R: Para APIs simples sí. Para backends complejos con websockets, GraphQL, etc., usa un backend separado.

**P: ¿Puedo usar Route Handlers y page.tsx en la misma carpeta?**
R: No. Si necesitas ambos, pon el route.ts en una subcarpeta.

**P: ¿Los Route Handlers se ejecutan en Edge o Node.js?**
R: Node.js por defecto. Puedes forzar Edge con `export const runtime = "edge"`.

---

## Checklist

- [ ] Creo Route Handlers con GET, POST, PUT, DELETE
- [ ] Manejo parámetros de ruta y query parameters
- [ ] Valido input con Zod
- [ ] Implemento autenticación con JWT
- [ ] Manejo errores con status codes apropiados
- [ ] Sé cuándo usar Route Handlers vs Server Actions
- [ ] Puedo implementar streaming con Route Handlers
