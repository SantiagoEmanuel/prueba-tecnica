# Parte 2 — Backend (NestJS)

**Tiempo estimado:** 3–4 horas  
**Tecnología:** NestJS, TypeScript, class-validator, class-transformer

---

## El desafío

Construí la API REST de **Fintrak**. La API maneja gastos personales y sus categorías.

No necesitás base de datos real para esta parte. Usá un array en memoria como store (el mismo patrón que el mock-api del frontend). Si también resolvés la Parte 3 podés conectarlas.

---

## Setup

```bash
cd backend
npm install -g @nestjs/cli
nest new . --strict
npm install class-validator class-transformer
# Habilitá validación global en main.ts (ver abajo)
npm run start:dev
```

Habilitá el `ValidationPipe` global en `main.ts`:

```typescript
import { ValidationPipe } from "@nestjs/common";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    })
  );
  await app.listen(3001);
}
```

---

## Lo que tenés que construir

### Recurso: Expenses

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/expenses` | Listar todos los gastos |
| `GET` | `/expenses/:id` | Obtener un gasto por ID |
| `POST` | `/expenses` | Crear un nuevo gasto |
| `PATCH` | `/expenses/:id` | Actualizar parcialmente un gasto |
| `DELETE` | `/expenses/:id` | Eliminar un gasto |

### Comportamientos esperados

**`GET /expenses`**
- Responde con array de gastos
- Acepta query params opcionales:
  - `?category=Comida` — filtra por categoría
  - `?month=2025-03` — filtra por mes (formato `YYYY-MM`)
- Siempre ordenado por `date` descendente

**`POST /expenses`**
- Si falta un campo requerido → `400 Bad Request` con mensaje descriptivo
- Si `amount` es negativo o cero → `400 Bad Request`
- Si `category` no es una de las válidas → `400 Bad Request`
- Éxito → `201 Created` con el recurso creado

**`GET /expenses/:id`**
- Si no existe → `404 Not Found` con `{ message: "Expense not found" }`

**`PATCH /expenses/:id`**
- Solo permite actualizar: `description`, `amount`, `category`, `date`
- No permite actualizar `id` ni `createdAt`
- Si no existe → `404 Not Found`

**`DELETE /expenses/:id`**
- Si no existe → `404 Not Found`
- Éxito → `204 No Content`

---

## Modelos

```typescript
// Entidad que devuelve la API
export class Expense {
  id: string;
  description: string;
  amount: number;
  category: Category;
  date: string;        // "YYYY-MM-DD"
  createdAt: string;   // ISO 8601
}

// Categorías válidas
export enum Category {
  Comida = "Comida",
  Transporte = "Transporte",
  Entretenimiento = "Entretenimiento",
  Salud = "Salud",
  Otro = "Otro",
}
```

---

## DTOs requeridos

Tenés que crear los siguientes DTOs con sus decoradores de validación:

### `CreateExpenseDto`

```
description  string   requerido, mínimo 3 caracteres, máximo 200
amount       number   requerido, entero positivo mayor a 0
category     Category requerido, debe ser uno de los valores del enum
date         string   requerido, formato "YYYY-MM-DD"
```

### `UpdateExpenseDto`

- Todos los campos de `CreateExpenseDto` pero **opcionales** (usá `PartialType`)

### `GetExpensesQueryDto`

```
category     Category   opcional
month        string     opcional, regex /^\d{4}-\d{2}$/
```

---

## Requisitos técnicos

### Obligatorios

- [ ] Un módulo `ExpensesModule` con su controller y service
- [ ] El service maneja la lógica y el store en memoria
- [ ] El controller solo delega al service, sin lógica de negocio
- [ ] DTOs con `class-validator` correctamente configurados
- [ ] Respuestas con los HTTP status codes correctos en todos los casos
- [ ] Si un recurso no existe → `NotFoundException` de NestJS (no un throw genérico)
- [ ] El `ValidationPipe` global rechaza campos no declarados en el DTO

### Opcionales (bonus)

- [ ] **Paginación** en `GET /expenses`: `?page=1&limit=10`, respuesta con `{ data, total, page, limit }`
- [ ] **Summary endpoint**: `GET /expenses/summary` → `{ total: number, byCategory: Record<Category, number> }`
- [ ] **Tests unitarios** del service con Jest (al menos `create` y `findOne`)
- [ ] Swagger (`@nestjs/swagger`) con todos los endpoints documentados

---

## Estructura esperada del proyecto

```
src/
├── expenses/
│   ├── dto/
│   │   ├── create-expense.dto.ts
│   │   ├── update-expense.dto.ts
│   │   └── get-expenses-query.dto.ts
│   ├── entities/
│   │   └── expense.entity.ts
│   ├── expenses.controller.ts
│   ├── expenses.service.ts
│   └── expenses.module.ts
├── app.module.ts
└── main.ts
```

---

## Lo que se evalúa

| Criterio | Peso |
|----------|------|
| Endpoints funcionan correctamente | 35% |
| DTOs con validaciones correctas | 20% |
| HTTP status codes correctos en todos los casos | 15% |
| Separación controller / service | 15% |
| Manejo de errores con excepciones de NestJS | 15% |
| Bonus (paginación, tests, Swagger) | +5% cada uno |

---

## Preguntas guía para el PR

1. ¿Por qué el `ValidationPipe` con `whitelist: true` es una buena práctica de seguridad?
2. ¿Qué diferencia hay entre `@Param()` y `@Query()` en NestJS?
3. Si tuvieras que agregar autenticación, ¿dónde la pondrías y cómo?
