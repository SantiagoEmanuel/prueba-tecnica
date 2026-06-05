# Parte 0 — Fundamentos

**Tiempo estimado:** 90 minutos  
**Modalidad:** Escrita. Sin correr código. Sin buscar en Google.

---

## Reglas

Estas reglas no son opcionales. Violarlas descalifica la respuesta.

1. **Prohibido** copiar definiciones de MDN, Wikipedia o cualquier otra fuente.  
   Si la respuesta suena a documentación, no cuenta.

2. **Prohibido** responder con una sola oración a preguntas que piden explicación.  
   "Es cuando..." seguido de una línea no es una explicación.

3. **Obligatorio** usar tus propias palabras. Si no podés explicarlo con tus propias palabras, todavía no lo entendés.

4. **Obligatorio** justificar cuando se te pide elegir. "Depende" sin explicar de qué depende no es una respuesta válida.

5. **Prohibido** inventar. Si no sabés algo, decí "no sé" y explicá hasta dónde llegás. Eso cuenta positivo. Inventar cuenta negativo.

6. Cuando una pregunta dice **"sin mirar código"**, la respuesta tiene que salir de tu cabeza, no de un ejemplo que escribís para ver qué pasa.

---

## Secciones

- [A — JavaScript y TypeScript](#a--javascript-y-typescript) — 10 preguntas
- [B — React y Next.js](#b--react-y-nextjs) — 8 preguntas
- [C — HTTP y APIs REST](#c--http-y-apis-rest) — 7 preguntas
- [D — Bases de datos y Drizzle](#d--bases-de-datos-y-drizzle) — 5 preguntas
- [E — Razonamiento y criterio](#e--razonamiento-y-criterio) — 5 preguntas (las más importantes)

---

## A — JavaScript y TypeScript

### A1
Sin mirar código: ¿qué imprime esto y por qué?

```javascript
console.log(typeof null);
console.log(null instanceof Object);
```

Explicá la contradicción que hay entre los dos resultados.

---

### A2
¿Cuál es la diferencia entre `==` y `===`? Pero no me des la definición de manual.  
Dame un ejemplo donde usar `==` te quema y explicá exactamente por qué te quema.

---

### A3
Explicá con tus palabras qué es el Event Loop en JavaScript.  
¿Por qué importa que JavaScript sea single-threaded si podemos hacer cosas "en paralelo" con `fetch` o `setTimeout`?

---

### A4
¿Qué diferencia hay entre estas tres formas de declarar una variable y cuándo usarías cada una?

```javascript
var x = 1;
let y = 2;
const z = 3;
```

No me digas solo "var tiene function scope y let tiene block scope". Explicá qué problema concreto resuelve `let` que `var` no resolvía.

---

### A5
¿Qué es una Promesa? ¿Qué estados puede tener?  
¿Qué diferencia hay entre esto:

```javascript
async function fetchData() {
  const res = await fetch("/api/data");
  return res.json();
}
```

y esto:

```javascript
function fetchData() {
  return fetch("/api/data").then((res) => res.json());
}
```

¿Son equivalentes? ¿Cuándo dejarían de serlo?

---

### A6
¿Qué imprime esto? Justificá sin ejecutarlo.

```javascript
const obj = { a: 1, b: 2 };
const copy = obj;
copy.a = 99;
console.log(obj.a);
```

Ahora explicá cómo harías una copia que no tenga ese problema, y mencioná un caso donde tu solución todavía fallaría.

---

### A7
En TypeScript: ¿cuándo usarías `type` y cuándo usarías `interface`?  
¿Qué puede hacer uno que el otro no puede?  
¿Hay alguno que prefieras por defecto? Justificá.

---

### A8
¿Qué es el `optional chaining` (`?.`) y el `nullish coalescing` (`??`)?  
¿En qué se diferencia `??` de `||`? Dame un ejemplo donde `||` te daría un resultado incorrecto y `??` no.

---

### A9
Mirá este código:

```typescript
async function getUser(id: string) {
  const user = await db.find(id);
  return user.name.toUpperCase();
}
```

Identificá al menos dos cosas que pueden salir mal en runtime. ¿Cómo las corregirías?

---

### A10
¿Qué es el `closure`? Explicalo con un ejemplo que vos escribas (no el clásico de contador que copian todos).  
¿En qué situaciones reales de frontend lo usaste o lo usarías?

---

## B — React y Next.js

### B1
¿Qué es el Virtual DOM y para qué existe?  
¿Significa que React siempre es más rápido que manipular el DOM directamente? ¿Por qué sí o por qué no?

---

### B2
Explicá el ciclo de vida de un componente funcional de React usando solo hooks.  
¿Qué reemplaza a `componentDidMount`, `componentDidUpdate` y `componentWillUnmount`?

---

### B3
¿Cuándo usarías `useEffect` y cuándo NO lo usarías?  
La documentación de React dice que `useEffect` es "una escotilla de escape". ¿Qué quieren decir con eso?

---

### B4
Mirá este componente:

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setCount(count + 1);
    }, 1000);
    return () => clearInterval(interval);
  }, []);

  return <div>{count}</div>;
}
```

Hay un bug. ¿Cuál es? ¿Por qué ocurre? ¿Cómo lo arreglás?  
(No vale solo decir "falta el dependency array". Explicá por qué eso causa el bug.)

---

### B5
¿Qué es un Server Component en Next.js 14?  
¿Qué cosas NO podés hacer en un Server Component?  
¿Por qué existe esta distinción y qué problema resuelve?

---

### B6
¿Cuál es la diferencia entre `loading.tsx`, `error.tsx` y `not-found.tsx` en el App Router?  
¿Cómo sabe Next.js cuándo mostrar cada uno?

---

### B7
Si tenés un componente que hace un `fetch` en el servidor y ese fetch tarda 3 segundos, ¿qué le pasa al usuario mientras espera?  
¿Cómo mejorarías esa experiencia con las herramientas que da Next.js?

---

### B8
¿Cuándo usarías `useCallback` y `useMemo`?  
¿Es buena práctica usarlos en todos los componentes "por las dudas"? Justificá.

---

## C — HTTP y APIs REST

### C1
¿Cuál es la diferencia entre `GET`, `POST`, `PUT` y `PATCH`?  
¿Por qué existe `PATCH` si ya existe `PUT`? Dame un ejemplo concreto donde importa la diferencia.

---

### C2
¿Qué significa que HTTP es un protocolo sin estado (stateless)?  
¿Cómo manejan los servidores la "sesión" del usuario si HTTP no la guarda?

---

### C3
Explicá qué pasa exactamente cuando escribís `https://fintrak.app/expenses` en el navegador y presionás Enter.  
Describí el proceso desde que el navegador recibe el texto hasta que ves el HTML. No necesitás entrar en todos los detalles de TCP/IP, pero sí mencioná DNS, la request HTTP y la respuesta.

---

### C4
¿Cuándo usarías cada uno de estos códigos de respuesta HTTP?

- `200`
- `201`
- `400`
- `401`
- `403`
- `404`
- `409`
- `500`

¿Cuál es la diferencia entre `401` y `403`?

---

### C5
¿Qué es CORS? ¿Por qué existe?  
Si tu frontend en `localhost:3000` hace un fetch a tu backend en `localhost:3001` y recibís un error de CORS, ¿qué está pasando exactamente y cómo lo resolvés?

---

### C6
¿Qué es un JWT? ¿Qué información contiene?  
¿Es seguro guardar información sensible (como la contraseña del usuario) dentro del JWT? ¿Por qué?

---

### C7
¿Qué diferencia hay entre autenticación y autorización?  
Dame un ejemplo concreto de Fintrak donde distinguirías entre las dos.

---

## D — Bases de datos y Drizzle

### D1
¿Qué es una foreign key y para qué sirve?  
Si borro un usuario de la tabla `users` y tiene gastos en la tabla `expenses`, ¿qué pasa? ¿Cómo lo manejarías?

---

### D2
¿Qué es un índice en una base de datos?  
¿Tiene algún costo agregarlo? ¿Indexarías todas las columnas "por las dudas"? Justificá.

---

### D3
¿Cuál es la diferencia entre `WHERE` y `HAVING` en SQL?  
¿Cuándo necesitás `HAVING` sí o sí?

---

### D4
¿Qué es una transacción en una base de datos?  
Dame un ejemplo de Fintrak donde necesitarías usar una transacción y qué pasa si no la usás.

---

### D5
¿Qué diferencia hay entre `drizzle-kit push` y `drizzle-kit migrate`?  
¿Por qué en producción nunca deberías usar `push`?

---

## E — Razonamiento y criterio

Estas preguntas no tienen una respuesta única correcta. Se evalúa que tu razonamiento sea coherente y que justifiques tus decisiones. Respuestas de una línea no se aceptan.

---

### E1 — El dilema del `any`

Un compañero te dice: "TypeScript me está dando un error que no entiendo, voy a poner `as any` para que compile y después lo arreglo."

¿Qué le respondés? ¿Hay algún caso donde `as any` sea aceptable? ¿Cómo lo convencés (o no) de no hacerlo?

---

### E2 — El código que funciona pero está mal

Encontrás este código en producción. Funciona. No hay bugs reportados.

```typescript
async function getExpenses() {
  try {
    const res = await fetch("/api/expenses");
    const data = await res.json();
    return data;
  } catch (e) {
    return [];
  }
}
```

¿Tiene problemas? ¿Los reportarías? ¿Los arreglarías sin que te lo pidan?  
Justificá tu razonamiento.

---

### E3 — Prioridades bajo presión

Son las 5 PM del viernes. Hay que entregar una feature mañana a las 10 AM. Tenés dos opciones:

**Opción A:** Hacerlo "bien": tipado correcto, manejo de errores, componentes separados. Llegás justo o te pasás.

**Opción B:** Hacerlo rápido: un componente grande, un par de `any`, sin manejo de errores. Llegás cómodo.

¿Qué elegís? ¿Hay información que te falta para decidir? ¿Qué le preguntarías al tech lead antes de elegir?

---

### E4 — El bug en producción

Desplegaste un cambio. Diez minutos después te avisan que una funcionalidad que vos no tocaste dejó de funcionar.

Describí paso a paso qué hacés. ¿Cuándo revertís? ¿Cuándo intentás arreglarlo en el momento? ¿Qué información reunís antes de actuar?

---

### E5 — Diseñá esto

Te piden construir esta feature: *"El usuario puede marcar un gasto como 'recurrente'. Cada mes, ese gasto se crea automáticamente."*

No escribas código. Pensá en voz alta:

- ¿Qué preguntas le harías al producto antes de empezar?
- ¿Cómo modelarías esto en la base de datos?
- ¿Dónde viviría la lógica de "crear el gasto cada mes"?
- ¿Qué puede salir mal?

---

## Cómo entregar esta parte

Creá un archivo `fundamentos/RESPUESTAS.md` con todas tus respuestas. Seguí el formato:

```markdown
## A1
[Tu respuesta]

## A2
[Tu respuesta]
```

No hay límite de longitud, pero la calidad vale más que la cantidad.  
Una respuesta corta y precisa vale más que tres párrafos vagos.
