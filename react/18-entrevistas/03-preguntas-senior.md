# 03 - Preguntas de Entrevista: Nivel Senior

## Arquitectura y diseño de sistemas

### 1. ¿Cómo diseñarías la arquitectura frontend de una aplicación enterprise?
Usaría Feature-First con capas claras: presentación (React/Next.js), lógica de negocio (hooks/services), y datos (API clients/repositories). Monorepo con Turborepo si hay múltiples apps. Server Components para reducir JS al cliente. Estado global mínimo (Zustand), server state con TanStack Query. CI/CD con tests automatizados, linting y type checking.

### 2. ¿Cuándo elegirías SSR vs SPA vs SSG?
- **SPA**: Dashboards internos, apps detrás de login (no necesitan SEO).
- **SSG**: Blogs, docs, landing pages (contenido estático, máximo rendimiento).
- **SSR**: E-commerce, contenido dinámico que necesita SEO, datos personalizados.
- **ISR**: Compromiso entre SSG y SSR (estático con revalidación).

La elección depende del trade-off entre performance inicial, SEO, frecuencia de cambio de datos y experiencia del desarrollador.

### 3. ¿Cómo estructurarías un monorepo para múltiples apps React?
Con Turborepo o Nx. Estructura: `apps/` (web, mobile, admin), `packages/` (ui, config, utils, types). Shared UI library con Storybook. Configuración compartida (ESLint, TypeScript, Tailwind). Deploys independientes por app. CI paralelo con caching.

### 4. ¿Cómo manejas la comunicación entre micro-frontends?
Opciones por orden de preferencia: Custom Events del DOM, shared state via Module Federation, URL/query params, o message bus. Evitar acoplamiento directo. Cada micro-frontend debe poder desplegarse independientemente.

### 5. ¿Cómo diseñarías un Design System?
Basado en tokens de diseño (colores, spacing, tipografía). Componentes con variantes (CVA o Stitches). Documentación en Storybook. Publicado como paquete npm interno. Versionado semántico. Accesibilidad WCAG 2.1 AA mínimo. Tests visuales con Chromatic o Percy.

---

## Performance avanzada

### 6. ¿Cómo diagnosticarías y resolverías un problema de rendimiento en producción?
1. Medir con Lighthouse y Core Web Vitals (LCP, INP, CLS).
2. Identificar el cuello de botella (rendering, bundle, network).
3. Si es rendering: React Profiler para encontrar re-renders costosos.
4. Si es bundle: Bundle analyzer para identificar dependencias pesadas.
5. Si es network: Optimizar imágenes, caching, CDN.
6. Implementar la solución y medir de nuevo.

### 7. ¿Qué es el React Fiber reconciler?
Fiber es la reimplementación del algoritmo de reconciliación de React (desde v16). Permite interrumpir el rendering para priorizar actualizaciones urgentes. Es la base de Concurrent Mode: time-slicing, Suspense, y transitions.

### 8. ¿Cómo funciona el batching en React 18?
React 18 agrupa automáticamente múltiples actualizaciones de estado en un solo re-render, incluso dentro de promesas, timeouts y event listeners nativos. En React 17, solo se agrupaban dentro de event handlers de React.

### 9. ¿Cuáles son las estrategias para optimizar el Time to Interactive (TTI)?
- Code splitting por rutas.
- Server Components (zero JS al cliente).
- Streaming SSR con Suspense.
- Lazy load de componentes no críticos.
- Prefetch de rutas probables.
- Web Workers para cálculos pesados.
- Service Worker para cache offline.

### 10. ¿Cómo implementarías rendering progresivo?
Usando Streaming SSR con Suspense en Next.js. Las partes rápidas se envían primero, las lentas se rellenan con streaming. Cada Suspense boundary define un punto de streaming independiente.

---

## Server Components y Next.js avanzado

### 11. ¿Cuál es la diferencia entre Server Components y SSR?
SSR renderiza en el servidor y envía HTML + JS (hydration). Server Components renderiza en el servidor y envía solo el resultado (sin JS). Los Server Components nunca se hidratan, reduciendo significativamente el JavaScript enviado al cliente.

### 12. ¿Cuáles son los trade-offs de Server Components?
**Ventajas**: Menos JS al cliente, acceso directo a DB/filesystem, mejor SEO, streaming.
**Desventajas**: No pueden usar hooks de estado ni eventos, la frontera client/server requiere planificación, debugging más complejo, herramientas del ecosistema aún adaptándose.

### 13. ¿Cómo funciona el caching en Next.js App Router?
Cuatro niveles: Request Memoization (deduplicación de fetch en un request), Data Cache (respuestas de fetch persistentes), Full Route Cache (HTML/RSC payload), Router Cache (RSC payload en cliente). Se controla con `cache`, `revalidate`, tags, y `dynamic`.

### 14. ¿Cómo implementarías autenticación en Next.js App Router?
Middleware para protección de rutas. Server-side session con cookies HttpOnly. Auth provider (NextAuth/Lucia). Verificación en Server Components via `cookies()`. Refresh token rotation. CSRF protection.

### 15. ¿Cuándo usar Server Actions vs Route Handlers?
Server Actions para mutaciones desde formularios (progressive enhancement, funciona sin JS). Route Handlers para APIs consumidas por terceros, webhooks, y endpoints que necesitan control HTTP fino (headers, status codes específicos).

---

## Estado y datos

### 16. ¿Cómo manejarías el estado en una app con 50+ desarrolladores?
Separar concerns: server state (TanStack Query), client state global (Zustand con slices), estado de formularios (React Hook Form), estado local (useState). Cada feature encapsula su estado. Convenciones documentadas. Code review enfocado en boundaries de estado.

### 17. ¿Cómo implementarías optimistic updates con rollback?
Con TanStack Query: mutar el cache optimistamente en `onMutate`, guardar el snapshot anterior, en `onError` revertir al snapshot, en `onSettled` invalidar queries para sincronizar.

```typescript
useMutation({
  mutationFn: updateTodo,
  onMutate: async (newTodo) => {
    await queryClient.cancelQueries({ queryKey: ["todos"] });
    const previous = queryClient.getQueryData(["todos"]);
    queryClient.setQueryData(["todos"], (old) => /* update */);
    return { previous };
  },
  onError: (err, newTodo, context) => {
    queryClient.setQueryData(["todos"], context?.previous);
  },
  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: ["todos"] });
  },
});
```

### 18. ¿Cómo manejas la sincronización de datos en tiempo real?
WebSockets o Server-Sent Events (SSE). Con TanStack Query: invalidar queries cuando llega un mensaje WebSocket. Considerar: reconexión automática, estado de conexión en la UI, conflictos de datos, y backpressure.

### 19. ¿Qué es stale-while-revalidate?
Una estrategia de cache donde se sirven datos "stale" (potencialmente desactualizados) inmediatamente mientras se revalidan en background. TanStack Query y SWR implementan este patrón. Ofrece la mejor UX: respuesta instantánea con datos frescos eventualmente.

### 20. ¿Cómo manejas la paginación con estado del servidor?
Con TanStack Query: `useInfiniteQuery` para scroll infinito, `useQuery` con page como key para paginación tradicional. Prefetch de la siguiente página. Placeholder data para transiciones suaves.

---

## Testing avanzado

### 21. ¿Cómo definirías la estrategia de testing de un equipo?
Testing Trophy: base sólida de static analysis (TypeScript + ESLint), mayoría de tests de integración (RTL), pocos unit tests para lógica pura, y E2E mínimos para flujos críticos. CI/CD que bloquea merge si los tests fallan. Coverage mínimo como gate (no como objetivo).

### 22. ¿Cómo testeas componentes que dependen de Context y routing?
Creando un `renderWithProviders` helper que envuelve el componente en todos los providers necesarios (QueryClient, Router, Theme, Auth). Los providers de test tienen configuración simplificada (retry: false, etc.).

### 23. ¿Cómo testeas Server Components?
La lógica extraída se testea con unit tests normales. El componente completo se testea con E2E (Playwright). Los Server Actions se testean unitariamente su validación (schemas Zod) y con E2E el flujo completo.

### 24. ¿Cómo implementarías visual regression testing?
Con Playwright screenshot comparison o Chromatic (Storybook). Captura screenshots de componentes en diferentes estados y viewports. Compara con la versión base. Requiere CI para ser efectivo.

### 25. ¿Cuál es el costo de no testear vs sobre-testear?
No testear: bugs en producción, miedo a refactorizar, regresiones. Sobre-testear: tests frágiles que se rompen con cada cambio, velocidad de desarrollo reducida, falsa sensación de seguridad. El balance: testear comportamiento del usuario, no implementación.

---

## Seguridad

### 26. ¿Cuáles son los riesgos de seguridad en React?
- **XSS**: React escapa JSX por defecto, pero `dangerouslySetInnerHTML` es un riesgo.
- **CSRF**: Mitigar con tokens CSRF o SameSite cookies.
- **Exposición de secrets**: Variables de entorno sin prefijo `NEXT_PUBLIC_` no llegan al cliente.
- **Inyección SQL/NoSQL**: Validar inputs en el servidor.
- **Dependencias vulnerables**: `npm audit` y Dependabot.

### 27. ¿Cómo implementas autenticación segura?
Tokens JWT en cookies HttpOnly (no localStorage). Refresh token rotation. HTTPS obligatorio. Rate limiting en endpoints de auth. MFA opcional. Sessiones cortas con refresh silencioso.

### 28. ¿Cómo proteges una API en Next.js?
Middleware para verificar tokens. Rate limiting. Validación de inputs con Zod. CORS configurado. Sanitización de datos. Headers de seguridad (CSP, HSTS). Logging de intentos fallidos.

---

## Liderazgo técnico

### 29. ¿Cómo evaluarías qué tecnología adoptar para un nuevo proyecto?
Criterios: madurez y estabilidad, tamaño de la comunidad, soporte a largo plazo, fit con el equipo (experiencia existente), rendimiento para el caso de uso, integración con el stack actual, costo de migración futura. Hacer un spike/POC antes de decidir.

### 30. ¿Cómo manejas deuda técnica?
Documentar y clasificar (crítica, alta, baja). Dedicar 15-20% del sprint a reducirla. Priorizar deuda que bloquea features o causa bugs. Comunicar el costo de la deuda al product owner en términos de velocidad.

### 31. ¿Cómo harías code review efectivo?
Enfocarse en: correctitud lógica, seguridad, rendimiento, mantenibilidad, consistencia con convenciones. No en: estilo (automatizar con ESLint/Prettier), preferencias personales. Ser constructivo: sugerir alternativas, explicar el "por qué". Reviews pequeños (< 400 líneas).

### 32. ¿Cómo onboardeas a un desarrollador nuevo?
Documentación de arquitectura actualizada. README con setup paso a paso. Pair programming la primera semana. Tareas iniciales bien definidas y acotadas. Asignar un buddy. Explicar las convenciones y decisiones históricas.

### 33. ¿Cómo defines estándares de código para un equipo?
ESLint + Prettier automatizados. TypeScript strict mode. Convenciones de nombres documentadas. ADRs (Architecture Decision Records) para decisiones importantes. Template de PR. CI que valida todo automáticamente.

---

## Patrones avanzados

### 34. ¿Cómo implementarías feature flags en React?
Con un servicio como LaunchDarkly o Unleash, o custom. Provider que carga flags al inicio. Hook `useFeatureFlag("flag-name")`. Componente wrapper `<FeatureFlag name="nueva-ui">`. Eliminar flags después de rollout completo.

### 35. ¿Cómo implementarías internacionalización (i18n)?
Con `next-intl` o `react-intl`. Archivos de traducción JSON por idioma. Hook `useTranslations("namespace")`. Middleware para detectar idioma del usuario. URLs con locale (`/es/products`, `/en/products`). Formateo de fechas, números y plurales.

### 36. ¿Cómo manejas la migración de una app legacy?
Incrementalmente. Strangler Fig Pattern: nuevas features con la nueva tecnología, migrar las existentes gradualmente. Coexistencia de viejo y nuevo. Tests como safety net. No reescribir todo de una vez.

### 37. ¿Qué es el patrón "Island Architecture"?
Renderizar la mayoría de la página como HTML estático con "islas" de interactividad (JavaScript). Cada isla se hidrata independientemente. Frameworks como Astro implementan esto. Ideal para sitios con contenido mayormente estático.

### 38. ¿Cómo implementarías un sistema de permisos en React?
RBAC (Role-Based Access Control) o ABAC (Attribute-Based). Hook `usePermission("resource:action")`. Componente `<Can do="edit" on="post">`. Verificación tanto en cliente (UX) como en servidor (seguridad). Permisos cargados al login y cacheados.

### 39. ¿Cómo diseñarías la capa de API?
Cliente HTTP centralizado con interceptors (auth, error handling, logging). Separar por dominio. Tipado end-to-end (tRPC o generación de tipos desde OpenAPI). Retry automático para errores transitorios. Request deduplication. Cancelación de requests con AbortController.

### 40. ¿Cómo manejas el error handling globalmente?
Error Boundaries para errores de render. Interceptor HTTP para errores de API. Toast/notification para errores de usuario. Logging a servicio externo (Sentry). Páginas de error personalizadas (`error.tsx`). Retry automático para errores transitorios.

---

## System design frontend

### 41. Diseña un sistema de notificaciones en tiempo real.
WebSocket para recibir notificaciones. Store global (Zustand) para el estado. Queue de notificaciones con prioridades. Toast para notificaciones inmediatas, badge para no leídas. Persistencia en API con paginación. Service Worker para push notifications. Reconexión automática.

### 42. Diseña un editor de texto colaborativo.
CRDT o OT para resolución de conflictos. WebSocket para sincronización. Cursor awareness (mostrar otros usuarios). Undo/redo local. Persistencia periódica. Offline support con sync al reconectar. Considerar: latencia, conflictos, memory management.

### 43. Diseña un dashboard de analytics con gráficos.
Server Components para datos iniciales. Streaming con Suspense para gráficos. Virtualización para tablas grandes. Web Workers para cálculos pesados. Date range picker con ISR por período. Export a CSV/PDF en background. Responsive con breakpoints.

### 44. Diseña un sistema de checkout e-commerce.
Multi-step form con estado persistido. Validación por paso. Payment intent creado en Server Action. Optimistic UI para agregar al carrito. Stock validation en el servidor. Manejo de errores de pago. Email de confirmación. Race conditions en stock.

### 45. ¿Cómo manejarías una app que necesita funcionar offline?
Service Worker para cache de assets. IndexedDB para datos. Sync queue para operaciones pendientes. Conflict resolution al reconectar. UI indicator de estado de conexión. Progressive enhancement: funcionalidad básica sin JS.

---

## React internals

### 46. ¿Cómo funciona la reconciliación de React?
React compara el árbol anterior con el nuevo. Si el tipo del elemento cambió, destruye el subárbol y crea uno nuevo. Si es el mismo tipo, actualiza solo las props cambiadas. Las keys optimizan la reconciliación en listas.

### 47. ¿Qué es la hydration?
El proceso donde React "adjunta" event listeners y estado a HTML generado en el servidor. React verifica que el HTML del servidor coincida con lo que renderizaría en el cliente. Mismatches causan warnings y pueden producir bugs.

### 48. ¿Qué es Selective Hydration?
React 18 puede hidratar partes de la página independientemente, priorizando las que el usuario está interactuando. Funciona con Suspense y streaming SSR.

### 49. ¿Cómo funciona el Concurrent Mode?
Permite a React interrumpir el rendering para atender actualizaciones más urgentes. Time-slicing divide el trabajo en unidades pequeñas. Las transiciones (`useTransition`) marcan actualizaciones como no urgentes. El resultado: UI más responsiva.

### 50. ¿Qué es el React Compiler y cómo cambiará el desarrollo?
El React Compiler (anteriormente React Forget) es un compilador que automatiza la memoización. Analiza el código en build time y agrega `useMemo` y `useCallback` automáticamente donde sea necesario. Cuando esté estable, eliminará la necesidad de memoización manual en la mayoría de los casos.

### 51. ¿Qué son los RSC Payloads?
El formato serializado que el servidor envía al cliente para Server Components. Es más eficiente que HTML porque incluye la estructura del componente sin el markup completo. El cliente lo interpreta para actualizar el DOM.

### 52. ¿Cuál es el futuro de React?
Server Components como default, React Compiler para memoización automática, mejor integración con frameworks (Next.js, Remix), Actions para mutaciones, Activity (anteriormente Offscreen) para pre-renderizar contenido oculto, y mejor soporte para animaciones con View Transitions.

---

## Ejercicios prácticos Senior

1. **System Design**: Diseña la arquitectura completa de un SaaS multi-tenant con dashboard, billing, y admin panel.
2. **Performance Audit**: Recibe una app lenta y documenta tu proceso de diagnóstico y las optimizaciones aplicadas.
3. **Migration Plan**: Crea un plan de migración de CRA + Redux a Next.js + Zustand para una app de 200+ componentes.
4. **Code Review**: Revisa un PR complejo y proporciona feedback constructivo con alternativas.
5. **ADR**: Escribe un Architecture Decision Record para la elección de stack en un proyecto nuevo.

---

> Siguiente: [04-preguntas-javascript.md](./04-preguntas-javascript.md)
