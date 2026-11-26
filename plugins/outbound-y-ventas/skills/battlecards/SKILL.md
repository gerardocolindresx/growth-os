---
name: battlecards
description: 'Crea un battlecard de ventas contra un competidor, pensado para leerse en 30 segundos durante una llamada: datos rápidos, cuándo ganas y cuándo pierdes, su discurso, respuestas preparadas, comparativa honesta, preguntas trampa, objeciones, cuándo retirarse y fuentes con nivel de confianza. Puede hacer varios competidores de una vez. Úsala para preparar al equipo comercial o una llamada con un competidor delante. Disparadores: "haz un battlecard", "battlecard contra X", "cómo ganar a X", "cómo vender contra X", "ficha competitiva para ventas", "contraposicionamiento frente a X", "battlecard", "competitive battlecard", "how to win against X". No es para investigar a fondo un competidor (usa /competitor-research).'
version: '1.0.0'
---

# Battlecards

Battlecards de inteligencia competitiva para consultar en directo durante una conversación de venta. Están pensados para leerse en 30 segundos en mitad de una llamada. Se pueden generar en lote para varios competidores, con nivel de confianza en cada afirmación.

## Antes de empezar

Lee, por este orden:
1. `context/competitors/`: el dossier del competidor (si lo hiciste con `/competitor-research`, ahí está casi todo: empresa, producto, precios, reseñas, discurso).
2. `context/win-loss/`: cuándo ganas y cuándo pierdes contra ese competidor, con sus pruebas.
3. `context/positioning/`: tus anclas y diferenciadores, la base del contraposicionamiento.
4. `context/messaging/`: tu propuesta de valor y tus mensajes, para que las respuestas preparadas suenen a ti.
5. `context/docs/pruebas-y-casos.md`: los casos y cifras propias que puedes usar como prueba. Es la única fuente de cifras propias.
6. `context/transcripciones/`: llamadas donde salga el competidor, para sacar objeciones reales y su forma de venderse según tus clientes potenciales. Si hay un análisis de `/objection-library` en `outputs/ventas/`, léelo también.

Si falta el dossier del competidor, dilo y ofrece `/competitor-research` antes de seguir. Si falta `context/win-loss/`, ofrece `/win-loss`; mientras tanto, las secciones de cuándo ganas y cuándo pierdes quedan marcadas `[PENDIENTE]`. Si falta `context/positioning/`, ofrece `/positioning`.

### Entradas necesarias

| Entrada | Descripción | Fuente |
|-------|-------------|--------|
| Competidor o competidores | Contra quién se hace el battlecard | La persona usuaria |
| Contexto de tu producto | Qué vendes y capacidades clave | `context/positioning/`, `context/messaging/` o una URL |

### Entradas opcionales (mejoran la calidad)

| Entrada | Para qué sirve |
|-------|--------------|
| Dossier previo del competidor | Información ya investigada (financiación, funciones, posicionamiento) |
| Notas de win/loss | Patrones de cuándo ganas y pierdes, con pruebas |
| Messaging de producto | Contraposicionamiento basado en tus propuestas de valor |
| Posicionamiento | Anclas estratégicas para el encuadre competitivo |
| URL del competidor | Para investigar en directo si no hay dossier |
| Transcripciones de llamadas | Objeciones reales y menciones al competidor |

### Comprobación antes de empezar

- [ ] Competidor o competidores confirmados.
- [ ] Diferenciadores clave de tu producto conocidos.
- [ ] Al menos una fuente de información disponible (dossier, URL o documentos).

Si faltan entradas: pregunta contra qué competidor o competidores. Si no hay ninguna información, investiga primero su web, su página de precios y sus reseñas.

Plan primero: enseña la lista de competidores, las fuentes que tienes de cada uno y los huecos que ya ves (por ejemplo, precios no públicos), y espera el visto bueno antes de generar.

## Proceso

| Fase | Para qué | Resultado |
|-------|---------|--------|
| 1. Selección de competidores | Confirmar el alcance (uno o un lote) | Lista confirmada |
| 2. Recogida de información | Juntar tus notas, transcripciones e investigación web | Dossier de información por competidor |
| 3. Generación del battlecard | Rellenar la plantilla, añadir niveles de confianza, escribir respuestas y preguntas trampa | Borrador de battlecard(s) |
| 4. Validación y entrega | Verificar fuentes y dar formato | Battlecard(s) final(es) |

### Fase 1 · Selección
Confirma si es un competidor o varios. En lote, se hace un archivo por competidor con la misma estructura, para que el equipo pueda compararlos.

### Fase 2 · Recogida de información
- Empieza por lo que ya tienes en `context/competitors/` y `context/win-loss/`.
- Busca el competidor en las transcripciones: cómo lo describen tus clientes potenciales, qué les gusta, qué les preocupa.
- Revisa en el momento su web, su página de precios y sus reseñas, aunque tengas dossier: el discurso de un competidor cambia. Si tienes un conector de búsqueda web o de scraping, úsalo; si no, pide a la persona usuaria las páginas o los datos. Anota la fecha de acceso de cada fuente.

### Fase 3 · Generación
Rellena las diez secciones de abajo, en ese orden. Pon nivel de confianza a cada dato del competidor. Las respuestas preparadas y las preguntas trampa se apoyan en un diferenciador concreto o en una prueba de `context/docs/pruebas-y-casos.md`.

### Fase 4 · Validación
Repasa que cada afirmación tiene fuente y fecha, que no hay precios ni citas inventadas y que el resultado se puede leer en 30 segundos. Si una sección se alarga, recórtala.

## Estructura del battlecard

Cada battlecard tiene estas secciones, en este orden, sin excepciones:

1. Datos rápidos: año de fundación, financiación, empleados, mercado objetivo, modelo de precios y precio de entrada (tabla tuya frente a la suya).
2. Cuándo ganamos: 3 escenarios concretos y una prueba con cita textual de cliente.
3. Cuándo perdemos: 2 o más escenarios honestos y qué hacer en cada uno.
4. Su discurso: el lenguaje textual del competidor y sus afirmaciones clave.
5. Contraposicionamiento: respuestas preparadas del tipo "cuando dicen X, respondemos Y".
6. Comparativa de funciones: tabla honesta con quién gana en cada fila.
7. Preguntas trampa: 3 o más preguntas de descubrimiento que dejan ver los puntos débiles del competidor.
8. Manejo de objeciones: objeciones habituales con respuestas apoyadas en pruebas.
9. Señales para retirarse: cuándo no merece la pena seguir (criterios para descualificar).
10. Fuentes: cada afirmación con URL o ruta, fecha de acceso y nivel de confianza.

### Plantilla

```
# Battlecard · [Competidor]
Actualizado: [fecha] · Dueño: [quién lo mantiene]

## 1. Datos rápidos
| | Nosotros | [Competidor] |
|---|---|---|
| Fundación | | |
| Financiación | | |
| Empleados | | |
| Mercado objetivo | | |
| Modelo de precios | | |
| Precio de entrada | | [CONFIRMAR: precio] si no es público |

## 2. Cuándo ganamos
1. [Escenario concreto] · [prueba] · Confianza: [Alta/Media/Baja]
2. ...
3. ...
Prueba de cliente: "[cita textual]" ([cargo], [fuente]) o [PENDIENTE: cita de cliente]

## 3. Cuándo perdemos
1. [Escenario] · Qué hacer: [acción]
2. ...

## 4. Su discurso
- "[frase textual de su web o materiales]" ([fuente], [fecha])
- Afirmaciones clave: ...

## 5. Contraposicionamiento
| Cuando dicen | Respondemos | Prueba |
|---|---|---|

## 6. Comparativa de funciones
| Función | Nosotros | [Competidor] | Gana |
|---|---|---|---|

## 7. Preguntas trampa
1. "[pregunta]" · Qué deja ver: [debilidad]
2. ...
3. ...

## 8. Objeciones
| Objeción | Respuesta | Prueba |
|---|---|---|

## 9. Señales para retirarse
- ...

## 10. Fuentes
| Afirmación | Fuente | Fecha de acceso | Confianza |
|---|---|---|---|
```

## Barreras contra la invención

Son la base de la credibilidad ante el equipo comercial:

1. Nunca inventes afirmaciones del competidor. Solo datos verificados y con fuente.
2. Nunca inventes citas de clientes. Solo textuales, o márcalas `[PENDIENTE: cita de cliente]`.
3. Nunca adivines los precios del competidor. Usa datos verificados o marca `[CONFIRMAR: precio]`.
4. Marca el nivel de confianza de toda la información competitiva (Alta, Media, Baja o SIN VERIFICAR).
5. Cita las fuentes de toda afirmación de hecho, con fecha de acceso.
6. Reconoce los huecos en vez de rellenarlos con algo que suene creíble.
7. Sé honesto con las debilidades. La sección de cuándo perdemos es la que da credibilidad ante el equipo comercial.

## Errores típicos

- Precios inventados: inventar tramos de precio cuando la página está cerrada o no aparece. Márcalo `[NO DISPONIBLE]` y apunta dónde conseguirlo (en una llamada de ventas, pidiendo una demo). Nunca lo adivines.
- Respuestas genéricas a objeciones: escribir "somos más fiables" en lugar de un argumento concreto. Cada respuesta tiene que apoyarse en un diferenciador concreto o en una prueba.
- Faltan preguntas trampa: cubrir solo tus puntos fuertes y olvidar las preguntas que dejan ver las debilidades del competidor. Es la sección que más usa el equipo comercial: de 3 a 5 preguntas por competidor como mínimo.
- Datos caducados: usar un posicionamiento antiguo del competidor sin revisar su web actual. Revisa siempre su web al crear el battlecard y anota la fecha de acceso.

## Datos en directo

Qué se revisa en el momento: la web del competidor, su página de precios y las webs de reseñas, al crear el battlecard. Usa el conector de búsqueda o de scraping que tengas.

Sin investigación en directo: usa las notas de competencia y de win/loss que te pase la persona usuaria y marca los huecos como `[NO DISPONIBLE]`.

## Al terminar

- Guarda cada battlecard en `outputs/ventas/MMAA-battlecard-<competidor>.md` (ej. `1126-battlecard-acme.md`), un archivo por competidor. Si ya existe un battlecard actual sin fecha de ese competidor, propón los cambios en ese archivo en vez de duplicarlo. Si lo que has investigado cambia el dossier de `context/competitors/`, propón también ese cambio.
- Evidencia: cada dato con fuente, fecha de acceso y nivel de confianza. Las citas de clientes salen textuales de transcripciones, con hablante. Las cifras propias, solo de `context/docs/pruebas-y-casos.md`. Lo que sea deducción tuya va marcado `[INFERIDO]`.
- Datos personales: si usas citas de llamadas, enmascara nombres de clientes finales, emails y teléfonos (regla `.claude/rules/pii-redaction.md`).
- Las respuestas preparadas y las preguntas trampa son texto que el equipo va a decir en voz alta: repásalas contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`) para que suenen a persona.
- Siguiente paso: `/objection-library` para completar la sección de objeciones con lo que de verdad se oye en las llamadas, o `/win-loss` si cuándo ganas y cuándo pierdes ha quedado en `[PENDIENTE]`.
