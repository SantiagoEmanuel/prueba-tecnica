# Parte 1 — Frontend (Next.js)

**Tiempo estimado:** 3–4 horas  
**Tecnología:** Next.js 14 (App Router), React, TypeScript, TailwindCSS

---

## El desafío

Construí la interfaz de usuario de **Fintrak**, una app de seguimiento de gastos personales.

No necesitás el backend corriendo. La carpeta incluye un archivo `mock-api.ts` con funciones que simulan las respuestas. Podés usarlas directamente o reemplazarlas con llamadas reales si también resolviste la Parte 2.

---

## Setup

```bash
cd frontend
npx create-next-app@latest . --typescript --tailwind --app --src-dir --import-alias "@/*"
# Luego copiá los archivos de esta carpeta al proyecto
npm run dev
```

---

## Lo que tenés que construir

### Pantalla 1 — Dashboard (`/`)

Mostrá un resumen de gastos del mes actual:

- **Total gastado** en el mes (número grande y visible)
- **Lista de gastos** del mes, ordenada por fecha descendente
- Cada ítem muestra: descripción, categoría, monto, fecha
- Un botón **"Nuevo gasto"** que abre el formulario

### Pantalla 2 — Formulario de nuevo gasto

Puede ser un modal o una ruta `/new`. Tiene que tener:

- Campo: descripción (texto, requerido, mínimo 3 caracteres)
- Campo: monto (número, requerido, mayor a 0)
- Campo: categoría (select con opciones fijas: `Comida`, `Transporte`, `Entretenimiento`, `Salud`, `Otro`)
- Campo: fecha (date picker, por defecto hoy)
- Botón guardar con **estado de carga** mientras "guarda"
- Validación de formulario **antes** de enviar (no depender solo del backend)
- Mensaje de éxito después de guardar, y redirección/cierre del modal

### Pantalla 3 — Detalle de gasto (`/expenses/[id]`)

- Mostrá todos los campos del gasto
- Botón **"Eliminar"** con confirmación (`¿Estás seguro?`)
- Botón **"Volver"** al dashboard

---

## Requisitos técnicos

### Obligatorios

- [ ] Usá el **App Router** de Next.js 14 (no Pages Router)
- [ ] Separar **Server Components** de **Client Components** con criterio  
      (Hint: el listado puede ser Server Component, el formulario necesita ser Client)
- [ ] TypeScript: tipá las entidades `Expense` y `Category` en un archivo `types.ts`
- [ ] Manejo de **loading state**: mostrá un esqueleto o spinner mientras carga
- [ ] Manejo de **error state**: si la carga falla, mostrá un mensaje útil con opción de reintentar
- [ ] El formulario tiene que ser **accesible**: labels asociados a inputs, focus visible

### Opcionales (bonus)

- [ ] Filtro por categoría en el dashboard
- [ ] **Optimistic update**: el nuevo gasto aparece en la lista inmediatamente, antes de que confirme el servidor
- [ ] Diseño **responsive** (mobile-first)
- [ ] Animación de entrada de los ítems de la lista (CSS o Framer Motion)

---

## Tipos de datos

Usá estas interfaces como contrato. No las cambies (el "backend" las devuelve así):

```typescript
// types.ts
export type Category =
  | "Comida"
  | "Transporte"
  | "Entretenimiento"
  | "Salud"
  | "Otro";

export interface Expense {
  id: string;
  description: string;
  amount: number;      // en pesos, número entero
  category: Category;
  date: string;        // ISO 8601: "2025-03-15"
  createdAt: string;   // ISO 8601 con hora
}

export interface CreateExpenseDto {
  description: string;
  amount: number;
  category: Category;
  date: string;
}
```

---

## Mock API

Creá el archivo `src/lib/mock-api.ts` con este contenido para simular el backend:

```typescript
import { Expense, CreateExpenseDto } from "@/types";

const delay = (ms: number) => new Promise((r) => setTimeout(r, ms));

const store: Expense[] = [
  {
    id: "1",
    description: "Almuerzo con cliente",
    amount: 4500,
    category: "Comida",
    date: "2025-03-10",
    createdAt: "2025-03-10T13:00:00Z",
  },
  {
    id: "2",
    description: "SUBE",
    amount: 1200,
    category: "Transporte",
    date: "2025-03-11",
    createdAt: "2025-03-11T08:30:00Z",
  },
  {
    id: "3",
    description: "Netflix",
    amount: 2800,
    category: "Entretenimiento",
    date: "2025-03-12",
    createdAt: "2025-03-12T20:00:00Z",
  },
];

export async function getExpenses(): Promise<Expense[]> {
  await delay(600);
  return [...store].sort(
    (a, b) => new Date(b.date).getTime() - new Date(a.date).getTime()
  );
}

export async function getExpenseById(id: string): Promise<Expense | null> {
  await delay(300);
  return store.find((e) => e.id === id) ?? null;
}

export async function createExpense(dto: CreateExpenseDto): Promise<Expense> {
  await delay(800);
  const expense: Expense = {
    id: Math.random().toString(36).slice(2),
    ...dto,
    createdAt: new Date().toISOString(),
  };
  store.push(expense);
  return expense;
}

export async function deleteExpense(id: string): Promise<void> {
  await delay(500);
  const idx = store.findIndex((e) => e.id === id);
  if (idx === -1) throw new Error("Expense not found");
  store.splice(idx, 1);
}
```

---

## Lo que se evalúa

| Criterio | Peso |
|----------|------|
| Corrección funcional (flujos sin romper) | 35% |
| Uso correcto de Server vs Client Components | 20% |
| Calidad del TypeScript (tipos reales, sin `any`) | 15% |
| Manejo de loading / error | 15% |
| Accesibilidad básica | 10% |
| Bonus (optimistic, responsive, etc.) | +5% cada uno |

---

## Preguntas guía para el PR

Al entregar, respondé brevemente:

1. ¿Qué componentes elegiste hacer Server Components y por qué?
2. ¿Cómo manejaste el estado del formulario? ¿Usaste algún helper de forms?
3. ¿Qué harías diferente si tuvieras más tiempo?
