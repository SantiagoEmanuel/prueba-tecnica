# Parte 3 — Base de datos (Drizzle ORM + Turso)

**Tiempo estimado:** 2–3 horas  
**Tecnología:** Drizzle ORM, Turso, SQLite, TypeScript

---

## El desafío

Diseñá e implementá la capa de persistencia de **Fintrak** usando Drizzle ORM con Turso como base de datos.

Esta parte se puede resolver de forma aislada (con SQLite local) o conectada al backend de la Parte 2.

---

## Setup

### Opción A — SQLite local (más rápido para empezar)

```bash
cd database
npm init -y
npm install drizzle-orm better-sqlite3
npm install -D drizzle-kit @types/better-sqlite3 typescript tsx
```

### Opción B — Turso (más realista)

```bash
cd database
npm init -y
npm install drizzle-orm @libsql/client
npm install -D drizzle-kit typescript tsx

# Instalar Turso CLI
curl -sSfL https://get.turso.tech/install.sh | bash

# Crear base de datos
turso db create fintrak
turso db tokens create fintrak

# Guardar en .env
# TURSO_DATABASE_URL=libsql://fintrak-<tu-usuario>.turso.io
# TURSO_AUTH_TOKEN=<tu-token>
```

> Si usás Turso, no subas el `.env` al repositorio. Creá un `.env.example` con las variables sin valores.

---

## Lo que tenés que construir

### 1. Schema (`src/schema.ts`)

Definí las siguientes tablas usando Drizzle:

#### Tabla `expenses`

| Columna | Tipo | Restricciones |
|---------|------|---------------|
| `id` | text | PK, no null |
| `description` | text | no null |
| `amount` | integer | no null, > 0 |
| `category` | text | no null |
| `date` | text | no null, formato `YYYY-MM-DD` |
| `created_at` | text | no null, default `CURRENT_TIMESTAMP` |
| `user_id` | text | FK → `users.id`, no null |

#### Tabla `users`

| Columna | Tipo | Restricciones |
|---------|------|---------------|
| `id` | text | PK, no null |
| `email` | text | no null, unique |
| `name` | text | no null |
| `created_at` | text | no null, default `CURRENT_TIMESTAMP` |

> No hace falta implementar autenticación. La tabla `users` existe para que practiques relaciones y foreign keys.

---

### 2. Migración (`drizzle.config.ts` + `drizzle/`)

Configurá Drizzle Kit y generá la migración inicial:

```bash
npx drizzle-kit generate
npx drizzle-kit migrate   # o push para desarrollo
```

El directorio `drizzle/` con los archivos de migración generados **sí tiene que estar commiteado**.

---

### 3. Queries (`src/queries.ts`)

Implementá las siguientes funciones tipadas. Todas reciben `db` como primer parámetro.

```typescript
// Insertar un nuevo gasto
export async function insertExpense(
  db: DrizzleClient,
  data: NewExpense
): Promise<Expense>

// Listar gastos de un usuario, ordenados por date DESC
export async function getExpensesByUser(
  db: DrizzleClient,
  userId: string
): Promise<Expense[]>

// Obtener un gasto por id (null si no existe)
export async function getExpenseById(
  db: DrizzleClient,
  id: string
): Promise<Expense | null>

// Actualizar campos de un gasto (solo description, amount, category, date)
export async function updateExpense(
  db: DrizzleClient,
  id: string,
  data: Partial<Pick<Expense, "description" | "amount" | "category" | "date">>
): Promise<Expense | null>

// Eliminar un gasto
export async function deleteExpense(
  db: DrizzleClient,
  id: string
): Promise<void>

// Sumar el total de gastos de un usuario en un mes dado ("YYYY-MM")
export async function getMonthlyTotal(
  db: DrizzleClient,
  userId: string,
  month: string
): Promise<number>
```

---

### 4. Script de seed (`src/seed.ts`)

Creá un script que:

1. Cree un usuario de prueba
2. Inserte al menos 10 gastos variados (distintas categorías, distintas fechas)
3. Sea idempotente (si se corre dos veces no rompe)

```bash
npx tsx src/seed.ts
```

---

## Requisitos técnicos

### Obligatorios

- [ ] Schema definido con los tipos correctos de Drizzle (no tipos genéricos de SQL)
- [ ] Foreign key de `expenses.user_id` → `users.id` declarada en el schema
- [ ] Al menos una migración generada y commiteada en `drizzle/`
- [ ] Todas las queries tipadas: el tipo de retorno coincide con lo inferido por Drizzle
- [ ] No usar `as any` para silenciar errores de tipos
- [ ] El seed corre sin errores con `npx tsx src/seed.ts`

### Opcionales (bonus)

- [ ] **Query con join**: una función `getExpensesWithUser` que retorna el gasto junto con el nombre del usuario (`expense & { userName: string }`)
- [ ] **Transacción**: si el `amount` del gasto nuevo supera un límite configurable, insertar también un registro en una tabla `alerts` dentro de la misma transacción
- [ ] **Índice**: agregá un índice en `(user_id, date)` y justificá por qué en un comentario del schema
- [ ] Conectar esta capa con el backend de la Parte 2 (reemplazar el store en memoria)

---

## Estructura esperada

```
database/
├── drizzle/
│   └── 0000_initial.sql   ← generado por drizzle-kit, no editar a mano
├── src/
│   ├── db.ts              ← instancia del cliente (SQLite o Turso)
│   ├── schema.ts          ← definición de tablas
│   ├── queries.ts         ← funciones de acceso a datos
│   └── seed.ts            ← datos de prueba
├── drizzle.config.ts
├── package.json
├── tsconfig.json
└── .env.example
```

---

## Lo que se evalúa

| Criterio | Peso |
|----------|------|
| Schema correcto con tipos Drizzle y FK | 30% |
| Queries tipadas sin `any` | 30% |
| Migración generada y commiteada | 15% |
| Seed funcional e idempotente | 15% |
| Bonus (join, transacción, índice) | +7% cada uno |

---

## Preguntas guía para el PR

1. ¿Qué diferencia hay entre `drizzle-kit push` y `drizzle-kit migrate`? ¿Cuándo usarías cada uno?
2. ¿Por qué conviene inferir los tipos del schema con `typeof table.$inferSelect` en vez de definir interfaces a mano?
3. ¿Qué ventaja tiene usar Turso frente a una base de datos PostgreSQL tradicional para este tipo de app?
