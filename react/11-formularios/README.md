# Seccion 11: Formularios en React

[← Anterior: State Management](../10-state/README.md) | [Siguiente: Estilos →](../12-estilos/README.md)

---

## Descripcion General

Los formularios son una de las piezas mas criticas de cualquier aplicacion web moderna. En React, el manejo de formularios introduce conceptos unicos como los **componentes controlados** y **no controlados**, que determinan como fluyen los datos entre el DOM y el estado de la aplicacion. Esta seccion cubre desde los fundamentos basicos hasta patrones empresariales avanzados, incluyendo librerias especializadas como React Hook Form, validacion con Zod, formularios dinamicos y Server Actions de Next.js.

## Contenido de la Seccion

| # | Tema | Descripcion | Nivel |
|---|------|-------------|-------|
| 01 | [Formularios Basicos](./01-formularios-basicos.md) | Controlados vs no controlados, eventos, inputs | Fundamental |
| 02 | [React Hook Form](./02-react-hook-form.md) | useForm, register, handleSubmit, errors, watch, Controller | Fundamental |
| 03 | [Validacion con Zod](./03-validacion-zod.md) | Esquemas Zod, zodResolver, validaciones personalizadas | Intermedio |
| 04 | [Formularios Avanzados](./04-formularios-avanzados.md) | Formularios dinamicos, field arrays, multi-step, file upload | Avanzado |
| 05 | [Server Actions y Forms](./05-server-actions-forms.md) | Server Actions en Next.js, useFormState, useFormStatus | Avanzado |

## Mapa de Aprendizaje

```mermaid
graph TD
    A[Formularios en React] --> B[Basicos]
    A --> C[React Hook Form]
    A --> D[Validacion con Zod]
    A --> E[Avanzados]
    A --> F[Server Actions]

    B --> B1[Controlados - useState]
    B --> B2[No Controlados - useRef]
    B --> B3[Eventos de Formulario]

    C --> C1[useForm / register]
    C --> C2[handleSubmit / errors]
    C --> C3[Controller / watch]

    D --> D1[Esquemas Zod]
    D --> D2[zodResolver]
    D --> D3[Validaciones Custom]

    E --> E1[Formularios Dinamicos]
    E --> E2[Multi-step Forms]
    E --> E3[File Upload]

    F --> F1[useFormState]
    F --> F2[useFormStatus]
    F --> F3[Progresive Enhancement]

    style A fill:#61DAFB,color:#000
    style C fill:#4CAF50,color:#fff
    style D fill:#2196F3,color:#fff
    style F fill:#FF6B6B,color:#fff
```

## Comparativa Rapida

| Caracteristica | Controlado | No Controlado | React Hook Form | Formik |
|----------------|-----------|---------------|-----------------|--------|
| Re-renders | Cada keystroke | Ninguno | Minimos | Cada keystroke |
| Validacion | Manual | Manual | Integrada | Integrada |
| Rendimiento | Bajo en forms grandes | Alto | Alto | Bajo |
| Complejidad | Baja | Baja | Media | Media |
| TypeScript | Manual | Manual | Excelente | Bueno |
| Bundle size | 0 KB | 0 KB | ~9 KB | ~13 KB |

## Prerequisitos

- [x] useState y useRef
- [x] Eventos en React (onChange, onSubmit)
- [x] TypeScript (generics, interfaces)
- [x] Conceptos basicos de Next.js (para Server Actions)

## Checklist de Progreso

- [ ] Entender controlado vs no controlado
- [ ] Crear formularios con useState
- [ ] Usar React Hook Form con register y Controller
- [ ] Validar con Zod y zodResolver
- [ ] Implementar formularios multi-paso
- [ ] Manejar arrays de campos dinamicos
- [ ] Usar Server Actions con formularios

## Recursos Oficiales

- [React Forms Docs](https://react.dev/reference/react-dom/components/input)
- [React Hook Form](https://react-hook-form.com/)
- [Zod](https://zod.dev/)
- [Next.js Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)

---

[← Anterior: State Management](../10-state/README.md) | [Siguiente: Estilos →](../12-estilos/README.md)
