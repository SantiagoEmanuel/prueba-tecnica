# Prueba Técnica — Take-Home Challenge

**Stack:** Next.js · NestJS · Drizzle ORM · Turso (SQLite)  
**Nivel:** Junior  
**Tiempo estimado total:** 8–12 horas  
**Modalidad:** Take-home, entrega por Pull Request

---

## Contexto

Vas a construir **Fintrak**, una app de seguimiento de gastos personales.
El producto tiene tres partes independientes que se pueden resolver por separado o como un sistema completo. Cada parte tiene sus propios criterios de evaluación.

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

## Las tres pruebas

| Parte | Carpeta | Tiempo est. | Tecnología |
|-------|---------|-------------|------------|
| [0 — Fundamentos](./fundamentos/README.md) | `fundamentos/` | 90 min | JS, TS, React, HTTP, DB — escrito |
| [1 — Frontend](./frontend/README.md) | `frontend/` | 3–4 h | Next.js 14, React, TailwindCSS |
| [2 — Backend](./backend/README.md) | `backend/` | 3–4 h | NestJS, TypeScript |
| [3 — Base de datos](./database/README.md) | `database/` | 2–3 h | Drizzle ORM, Turso, SQLite |

Podés resolver las cuatro, o elegir las que correspondan a lo que querés mostrar.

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
