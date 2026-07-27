# 09 - Fetch y Comunicación con APIs

## Descripción General

Este módulo cubre todas las estrategias para comunicar una aplicación React con servicios backend: desde la Fetch API nativa hasta librerías especializadas como TanStack Query y SWR, incluyendo patrones de producción para manejo de estados de carga y error.

---

## Contenido del Módulo

| # | Archivo | Tema | Nivel |
|---|---------|------|-------|
| 1 | [01-fetch-api.md](./01-fetch-api.md) | Fetch API nativa, GET, POST, AbortController | Fundamental |
| 2 | [02-axios.md](./02-axios.md) | Axios: interceptors, instancias, tipado | Fundamental |
| 3 | [03-tanstack-query.md](./03-tanstack-query.md) | TanStack Query: useQuery, useMutation, caching | Intermedio |
| 4 | [04-swr.md](./04-swr.md) | SWR: useSWR, mutate, revalidación | Intermedio |
| 5 | [05-patrones-fetch.md](./05-patrones-fetch.md) | Patrones: loading/error, retry, service layer | Avanzado |

---

## Mapa Conceptual

```mermaid
graph TD
    A[Comunicación con APIs] --> B[Fetch API]
    A --> C[Axios]
    A --> D[TanStack Query]
    A --> E[SWR]
    A --> F[Patrones]

    B --> B1[GET / POST / PUT / DELETE]
    B --> B2[AbortController]
    B --> B3[Headers & Auth]

    C --> C1[Instancias]
    C --> C2[Interceptors]
    C --> C3[Transformers]

    D --> D1[useQuery]
    D --> D2[useMutation]
    D --> D3[Cache & Invalidation]
    D --> D4[DevTools]

    E --> E1[useSWR]
    E --> E2[mutate]
    E --> E3[Revalidation]

    F --> F1[Loading / Error States]
    F --> F2[Retry & Timeout]
    F --> F3[Service Layer Pattern]
    F --> F4[Optimistic Updates]
```

---

## Comparativa de Soluciones

| Característica | Fetch API | Axios | TanStack Query | SWR |
|----------------|-----------|-------|----------------|-----|
| Nativo | Sí | No | No | No |
| Bundle size | 0 KB | ~13 KB | ~39 KB | ~12 KB |
| Cache automático | No | No | Sí | Sí |
| Retry automático | No | No | Sí | Sí |
| Devtools | No | No | Sí | Sí |
| SSR support | Manual | Manual | Sí | Sí |
| Optimistic updates | Manual | Manual | Integrado | Integrado |
| Cancelación | AbortController | CancelToken | Automática | Manual |
| Interceptors | No | Sí | Sí (via queryFn) | No |

---

## Prerrequisitos

- [x] Hooks básicos (useState, useEffect)
- [x] Promesas y async/await
- [x] TypeScript (generics, interfaces)
- [x] Conceptos HTTP (métodos, status codes, headers)

---

## Objetivos de Aprendizaje

1. **Realizar peticiones HTTP** con Fetch API y Axios
2. **Implementar caching inteligente** con TanStack Query
3. **Manejar estados de carga, error y éxito** de forma robusta
4. **Aplicar patrones de service layer** para desacoplar la lógica de API
5. **Implementar retry, timeout y cancelación** de peticiones
6. **Optimizar la experiencia** con optimistic updates

---

## Instalación

```bash
# Axios
npm install axios

# TanStack Query
npm install @tanstack/react-query @tanstack/react-query-devtools

# SWR
npm install swr
```

---

## Checklist de Progreso

- [ ] Hacer peticiones GET y POST con fetch
- [ ] Usar AbortController para cancelar peticiones
- [ ] Configurar Axios con interceptors y tokens
- [ ] Implementar useQuery para datos del servidor
- [ ] Implementar useMutation para operaciones de escritura
- [ ] Manejar loading, error y success states
- [ ] Aplicar caching e invalidación
- [ ] Crear una capa de servicios reutilizable
- [ ] Implementar retry y timeout

---

## FAQ

**¿Fetch o Axios?**
Fetch es nativo y suficiente para proyectos simples. Axios ofrece interceptors, transformaciones y mejor DX para proyectos medianos/grandes.

**¿TanStack Query o SWR?**
TanStack Query es más completo (mutaciones, invalidación, devtools robustos). SWR es más ligero y simple. Para proyectos complejos, TanStack Query.

**¿Necesito TanStack Query si ya tengo Axios?**
Sí. Axios solo hace la petición HTTP. TanStack Query gestiona cache, estados, revalidación, retry y mucho más.

---

## Recursos Externos

- [MDN Fetch API](https://developer.mozilla.org/es/docs/Web/API/Fetch_API)
- [Axios Docs](https://axios-http.com/)
- [TanStack Query Docs](https://tanstack.com/query/latest)
- [SWR Docs](https://swr.vercel.app/es)

---

> **Anterior:** [08 - Routing](../08-routing/README.md) | **Siguiente:** [10 - State](../10-state/README.md)
