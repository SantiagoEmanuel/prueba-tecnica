# Prueba Técnica — Take-Home Challenge

**Stack:** Next.js · NestJS · Drizzle ORM · Turso (SQLite)  
**Nivel:** Junior  
**Tiempo estimado total:** 10–13 horas  
**Plazo máximo:** 7 días desde que empezás  
**Modalidad:** Take-home, entrega por Pull Request

---

## Contexto

Vas a construir **Fintrak**, una app de seguimiento de gastos personales.
El producto tiene cuatro partes independientes que se pueden resolver por separado o como un sistema completo. Cada parte tiene sus propios criterios de evaluación.

```
┌─────────────────────────────────────────┐
│              FINTRAK                    │
│                                         │
│  [Next.js Frontend]                     │
│        │                                │
│        ▼                                │
│  [NestJS API]  ──▶  [Turso / SQLite]    │
│                      Drizzle ORM        │
└─────────────────────────────────────────┘
```

---

## Las cuatro pruebas

| Parte | Carpeta | Tiempo est. | Tecnología |
|-------|---------|-------------|------------|
| [0 — Fundamentos](./fundamentos/README.md) | `fundamentos/` | 90 min | JS, TS, React, HTTP, DB — escrito |
| [1 — Frontend](./frontend/README.md) | `frontend/` | 3–4 h | Next.js 14, React, TailwindCSS |
| [2 — Backend](./backend/README.md) | `backend/` | 3–4 h | NestJS, TypeScript |
| [3 — Base de datos](./database/README.md) | `database/` | 2–3 h | Drizzle ORM, Turso, SQLite |

Podés resolver las cuatro, o elegir las que correspondan a lo que querés mostrar.

---

## Plazo

**Tenés 7 días de calendario desde que empezás.** El trabajo efectivo es de ~10–13 horas, así que no hace falta que lo hagas todo de una. La idea del plazo es que lo distribuyas, no que lo sufras.

Plan sugerido (ajustalo a tu ritmo):

| Día | Parte | Foco |
|-----|-------|------|
| 1 | 0 — Fundamentos | Responder por escrito, sin apuro |
| 2–3 | 1 — Frontend | Montar el proyecto + las 3 pantallas |
| 4–5 | 2 — Backend | API + DTOs + validaciones |
| 6 | 3 — Base de datos | Schema + queries + seed |
| 7 | Cierre | Revisar, escribir el PR, responder las preguntas guía |

> No se evalúa la velocidad. Se evalúa lo que entregás. Si una parte te lleva más, contalo en el PR: la consciencia del tiempo también es una señal.

---

## Entrega

1. Hacé fork de este repositorio (o trabajá en una rama nueva si ya tenés acceso)
2. Resolvé cada parte en su carpeta correspondiente
3. Abrí un Pull Request con:
   - Descripción de las decisiones que tomaste
   - Lo que no pudiste terminar y por qué
   - Cualquier trade-off consciente que hayas hecho

No se espera perfección. Se evalúa razonamiento, calidad de código y comunicación.

---

## Criterios generales de evaluación

- **Funciona** — el código corre sin errores
- **Legible** — nombres claros, sin código muerto
- **Tipado** — TypeScript usado con intención, no solo para callar al linter
- **Manejo de errores** — los caminos tristes están contemplados
- **Git** — commits descriptivos, historia limpia
