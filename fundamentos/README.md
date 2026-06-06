# Parte 0 — Fundamentos de programación

**Tiempo estimado:** 90 minutos  
**Modalidad:** Escrito. Respondé en `RESPUESTAS.md`.

---

## Reglas

- Respondé con **tus propias palabras**. No copies documentación ni respuestas de internet.
- Si no sabés algo, decilo. Escribir "no lo sé con certeza, pero creo que..." es mejor que inventar.
- Podés usar código para ilustrar una respuesta, pero **no es obligatorio**. Lo que se evalúa es el razonamiento.
- **Prohibido:** usar ChatGPT, Copilot u otra IA para generar las respuestas. Esta parte existe para entender cómo pensás vos, no cómo piensa un modelo.
- No hay trampa en ninguna pregunta. Si te parece que la respuesta es "obvia", probablemente lo es — escribila igual.

---

## Sección A — JavaScript y TypeScript

**A1.** ¿Qué diferencia hay entre `var`, `let` y `const`? ¿Cuándo usarías cada uno hoy en día?

**A2.** Explicá qué es el *event loop* en JavaScript. ¿Por qué JS puede hacer cosas "asíncronas" si es single-threaded?

**A3.** ¿Qué es una Promesa? ¿Qué diferencia hay entre `.then()/.catch()` y `async/await`? ¿Son intercambiables?

**A4.** Mirá este código:

```javascript
const obj = { a: 1 };
const copia = obj;
copia.a = 99;
console.log(obj.a); // ¿Qué imprime? ¿Por qué?
```

¿Cómo harías una copia real del objeto para que `obj.a` no cambie?

**A5.** ¿Qué hace `Array.prototype.map`? ¿En qué se diferencia de `forEach`? ¿Cuándo usarías uno y cuándo el otro?

**A6.** En TypeScript, ¿qué diferencia hay entre `type` e `interface`? ¿Cuándo usarías cada uno?

**A7.** ¿Qué es `unknown` en TypeScript y en qué se diferencia de `any`? ¿Por qué `unknown` es más seguro?

---

## Sección B — React y Next.js

**B1.** ¿Qué es un componente controlado en React? Poné un ejemplo concreto (puede ser en palabras, no necesitás código).

**B2.** Explicá el hook `useEffect`. ¿Qué hace el array de dependencias? ¿Qué pasa si lo dejás vacío `[]`? ¿Qué pasa si no lo ponés?

**B3.** ¿Cuándo usarías `useState` y cuándo `useReducer`? ¿Qué problema resuelve `useReducer` que `useState` no resuelve bien?

**B4.** En Next.js con App Router, ¿qué diferencia hay entre un Server Component y un Client Component? ¿Cómo decidís cuál usar?

**B5.** ¿Qué es el "re-render" en React? ¿Qué cosas lo causan? ¿Siempre es malo que un componente re-renderice?

**B6.** Mirá este componente:

```tsx
function Lista() {
  const items = ["a", "b", "c"];
  return (
    <ul>
      {items.map((item) => (
        <li>{item}</li>
      ))}
    </ul>
  );
}
```

React te va a advertir algo. ¿Qué es? ¿Por qué React necesita eso? ¿Qué pondrías como `key` en un caso real donde los ítems vienen de una base de datos?

---

## Sección C — HTTP y APIs

**C1.** ¿Qué diferencia hay entre `GET` y `POST`? ¿Y entre `PUT` y `PATCH`?

**C2.** ¿Qué significa que una API sea REST? Mencioná al menos 3 características.

**C3.** ¿Qué son los HTTP status codes? Explicá qué significan estos: `200`, `201`, `400`, `401`, `403`, `404`, `500`.

**C4.** ¿Qué es CORS? ¿Por qué existe? ¿Qué pasa si no está configurado correctamente?

**C5.** Tenés que consumir una API que tarda 3 segundos en responder. El usuario hace click en un botón para disparar la llamada. ¿Qué consideraciones de UX/código tendrías en cuenta?

---

## Sección D — Bases de datos

**D1.** ¿Qué diferencia hay entre una base de datos SQL y una NoSQL? ¿Cuándo elegirías una sobre la otra?

**D2.** ¿Qué es una clave foránea (foreign key)? ¿Para qué sirve?

**D3.** ¿Qué es un ORM? ¿Qué ventajas tiene usar Drizzle (o cualquier ORM) frente a escribir SQL crudo?

**D4.** Tenés una tabla `expenses` con millones de filas. Las queries que filtran por `user_id` y `date` son lentas. ¿Qué harías?

---

## Sección E — Criterio profesional

**E1.** Te asignan una tarea y, a mitad de implementación, te das cuenta de que la solución que pensabas usar no va a funcionar bien. ¿Qué hacés?

**E2.** ¿Qué es "código limpio" para vos? ¿Qué es lo primero que mirás cuando revisás código de otra persona?

**E3.** ¿Para qué sirven los tests? ¿Qué testeás primero si solo tenés tiempo para escribir 2 o 3 tests en un proyecto?

**E4.** Describí el proceso que seguís cuando algo no funciona y no sabés por qué. ¿Cómo debugueás?

**E5.** ¿Qué aprendiste en el último mes que no sabías antes?
