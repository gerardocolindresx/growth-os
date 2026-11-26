---
name: webinar
description: 'Planifica un webinar B2B de principio a fin: posicionamiento, formato, guion de contenido, escaleta del directo, calendario de promoción, página de registro y copys de invitación, seguimiento para asistentes y para quien no vino, y plan para reaprovechar la grabación. Úsala para "planifica un webinar", "brief de webinar", "evento online", "escaleta del webinar", "webinar de lanzamiento", "webinar con un partner", "webinar" o "run of show". No es para hacer solo las diapositivas, solo el guion de una demo o solo la página de registro (hazlos directamente).'
version: '1.0.0'
---

# Brief de webinar

Planifica un webinar como un ciclo completo: por qué debería venir alguien, qué pasa el día del directo, cómo llenas la sala y qué pasa después. La mayor parte del valor de un webinar llega cuando ya ha terminado, así que planifica el seguimiento y el reaprovechamiento antes de empezar a promocionarlo.

## Antes de empezar

Lo que tiene que darte el usuario: tema, audiencia, fecha y hora, ponentes y si habrá demo en directo.

Lee estos archivos de `context/` (si trabajas para un cliente, los de `active-projects/<cliente>/context/`):

- `context/messaging/`: para que el tema encaje con lo que vendes.
- `context/icp/`: para que la promesa le hable a un dolor real.
- `context/brand/`: el tono de todos los textos.
- `context/goals/` si existe: objetivos y números de webinars anteriores.
- `context/docs/pruebas-y-casos.md`: la única fuente de cifras propias si las usas en el contenido o en la promoción.

Si falta un archivo, dilo y ofrece la skill que lo rellena (`/messaging`, `/icp-research`, `/tov-guidelines`, `/goals`). No inventes ese contexto. Si faltan datos obligatorios, pide primero tema, fecha y ponentes. Marca toda la logística sin confirmar como `[CONFIRMAR: detalle]`. Si tienes un conector de búsqueda web, úsalo para ver qué han hecho los competidores sobre el mismo tema hace poco; si no, pregunta al usuario.

Es una tarea de varios pasos: antes de escribir el brief, enseña un plan corto (qué has entendido, el enfoque que propones, el formato y qué archivo vas a crear) y espera el visto bueno.

## Cuándo usarla

- Un momento de lanzamiento, una sesión de liderazgo de opinión, una sesión de demo o un evento con un partner.
- Necesitas un brief con el que puedan trabajar los ponentes, la persona de marketing y la de operaciones.

No la uses si solo necesitas las diapositivas, solo el guion de una demo o solo una página de registro. Hazlos directamente.

## Pasos

1. **Posiciónalo.** El enfoque del tema, la promesa a los asistentes, por qué ahora y qué lo diferencia de los últimos diez webinars sobre el mismo tema. Resultado: una frase de posicionamiento.
2. **Fija objetivos.** Registros, tasa de asistencia, preguntas, peticiones de demo y pipeline. Marca los objetivos como `[OBJETIVO]` si no tienes números de ediciones anteriores.
3. **Elige el formato.** Charla en solitario, entrevista, mesa redonda, demo con preguntas o taller práctico. Ajusta la duración al formato: 30 minutos para una demo, 45 para una charla y 60 para una mesa redonda.
4. **Haz el guion del contenido.** Por defecto, para 45 minutos: 5 de introducción, 10 de contexto, 20 del bloque central, 5 de cómo aplicarlo y 5 de preguntas. Resultado: una lista de secciones con su tiempo y la idea que deja cada una.
5. **Prepara a los ponentes.** Puntos clave por sección, transiciones y las cinco preguntas que esperas del público con un borrador de respuesta.
6. **Monta la escaleta.** T-30 prueba técnica, T-15 ponentes conectados, T-5 sala de espera, 0:00 en directo, tiempos de cada sección, cierre y parar la grabación. Un responsable en cada fila.
7. **Planifica la participación.** Encuestas, momentos para pedir preguntas y enlaces a recursos en el chat, con el minuto exacto de cada uno.
8. **Monta el calendario de promoción.** Desde tres semanas antes hasta una hora antes. Tres o cuatro emails, posts de los ponentes y de la empresa, y posts del partner si es compartido. Un responsable en cada fila.
9. **Escribe los textos.** Página de registro (titular de menos de 70 caracteres, subtítulo de menos de 120, de tres a cinco viñetas con lo que van a aprender, bios de los ponentes y campos del formulario), tres o cuatro emails de invitación, posts para redes y un kit para el partner si es compartido.
10. **Escribe el seguimiento.** Asistentes: día 0 la grabación, día 2 la idea clave, día 5 un siguiente paso como una demo. Quien se registró y no vino: día 0 la grabación con lo que se perdió.
11. **Planifica el reaprovechamiento.** Un artículo de blog la primera semana, tarjetas con citas y clips cortos la primera y la segunda semana, y un extracto de audio la segunda semana.
12. **Prepara la revisión.** Registros frente al objetivo, tasa de asistencia, tiempo de visionado, preguntas, peticiones de demo y pipeline. Pon ya la fecha de la revisión en el calendario.

## Estructura del resultado

El documento tiene estas secciones: resumen, posicionamiento, objetivos, formato y guion, ponentes y preparación, escaleta, plan de participación, calendario de promoción, textos (página de registro, emails, redes), secuencias de seguimiento, plan de reaprovechamiento, revisión de métricas y preguntas abiertas.

Si el webinar forma parte de un lanzamiento, enlázalo desde el plan de `/product-launch`. Si es una etapa de una campaña, toma el momento de la historia de `/storytelling`.

## Cómo se ve un buen resultado

- El posicionamiento da una razón para asistir que esta audiencia no encuentra en otro sitio.
- El guion cabe en el tiempo y deja hueco para las preguntas.
- Cada fila de la escaleta y de la promoción tiene responsable y hora.
- Todos los textos están escritos, no descritos.
- Existen las dos secuencias de seguimiento: asistentes y quien no vino.
- No hay ponentes, invitados ni números inventados.

## Errores que evitar

- Un tema que en realidad es una presentación comercial con título de webinar.
- Demasiado contenido para el tiempo, y se acaban recortando las preguntas.
- Una promoción que empieza una semana antes. La mayoría de los registros necesitan tres semanas de calentamiento.
- No hacer seguimiento a quien no vino, que suele ser la mitad de los registrados `[INFERIDO]`: compruébalo con tus propios datos.
- Tratar la grabación como el único resultado y no cortarla nunca en piezas.

## Al terminar

- Guarda el brief en `outputs/product-marketing/MMAA-webinar-<nombre>.md` (por ejemplo, `1126-webinar-agenda-sin-huecos.md`). Si es de un cliente, en `active-projects/<cliente>/outputs/product-marketing/`.
- Evidencia: las cifras propias que aparezcan en el contenido o en la promoción salen solo de `context/docs/pruebas-y-casos.md`; los datos externos, con su fuente. Lo que sea suposición va marcado `[INFERIDO]`, los objetivos sin histórico como `[OBJETIVO]` y la logística abierta como `[CONFIRMAR: ...]`.
- Los textos de la página de registro, los emails y los posts son publicables: repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`) antes de entregarlos.
- Siguiente paso: `/case-study` si quieres llevar a un cliente como ponente o como prueba, y `/product-launch` o `/storytelling` si el webinar es parte de algo más grande.
