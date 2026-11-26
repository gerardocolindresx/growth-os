---
name: newsletter
description: 'Escribe un número de una newsletter B2B construido sobre una sola idea: elige la idea a partir de tu punto de vista y tu trabajo reciente, escoge uno de los 9 formatos (ensayo, historia, tutorial, caso, entre bastidores, preguntas, enlaces comentados, noticias comentadas, mixto), lo estructura como gancho, idea, prueba, una conclusión y una llamada a la acción, y añade asuntos, texto de previsualización y un post corto de LinkedIn para promocionarlo. Úsala cuando digas "escribe la newsletter", "siguiente número de la newsletter", "borrador de newsletter", "newsletter de esta semana", "asuntos para la newsletter", "qué formato uso en la newsletter", "write our newsletter" o "newsletter subject lines". No es para artículos largos (usa /thought-leadership) ni para enriquecer un borrador de Substack (usa /substack-research).'
version: '1.0.0'
---

# Newsletter

Escribe un número de newsletter que un comprador con poco tiempo lea hasta el final. Una idea por número, aterrizada con un ejemplo real, que termina con una conclusión y una petición. Después dale al número su mejor opción de que lo abran (asuntos) y de que lo vean (un post de LinkedIn).

## Antes de empezar

Lee estos archivos si existen. Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/` y su `context/`) y no mezcles nada con otro cliente ni con tu marca.

- `context/expert-pov/`: opiniones, historias y aprendizajes que merece la pena compartir. La fuente principal de ideas.
- `context/icp/`: quién la lee y dónde está atascado.
- `context/brand/`: reglas de voz.
- `context/messaging/`: llamadas a la acción y mensajes aprobados.
- `context/docs/pruebas-y-casos.md`: la única fuente de cifras, resultados y casos propios.
- `outputs/content/`: estrategia, artículos y auditorías recientes. El trabajo reciente suele ser la mejor materia prima.
- `outputs/content/*-estrategia-contenido.md`: los clústeres, para que el número encaje en el plan.
- `references/formatos.md` (en esta carpeta): los 9 formatos de newsletter, cómo elegir y cómo rotarlos.

Pide al usuario: en qué ha trabajado, qué ha aprendido o sobre qué ha discutido en las dos últimas semanas, la extensión habitual de su newsletter, con qué frecuencia la envía, qué formatos ha usado en los últimos números y adónde apunta la llamada a la acción (una respuesta, un recurso, una llamada, un evento).

Si falta `context/expert-pov/`, hazle tres preguntas: ¿qué te ha sorprendido últimamente?, ¿con qué no estás de acuerdo en tu sector?, ¿qué ves que un cliente o un colega hace mal a menudo? Ofrécele después `/expert-pov`. Si falta el ICP o la voz, ofrece `/icp-research` o `/tov-guidelines`. No inventes ese contexto.

Plan primero: antes de escribir el número, enseña la idea elegida, el formato, el ejemplo que vas a usar con su fuente y el archivo que vas a crear, y espera el visto bueno.

## Cuándo usarla

Úsala para una newsletter B2B semanal o quincenal, o para convertir un trabajo reciente en un número.

No la uses para ensayos largos (usa `/thought-leadership`), para anuncios de producto que necesitan un plan de lanzamiento ni para un resumen de enlaces sin punto de vista.

## Pasos

1. Elige una idea. Lista tres candidatas a partir de `context/expert-pov/`, el trabajo reciente y las respuestas del usuario. Elige la que sea concreta, útil para el ICP y basada en algo que pasó de verdad. Resultado: la idea en una frase y por qué le importa a este lector ahora.
2. Elige el formato. Con la tabla de selección de `references/formatos.md`, escoge uno de los 9 formatos según la idea, el tiempo del usuario y los formatos de los últimos números (rota para no cansar al suscriptor). Di cuál y por qué en una línea. Si el formato es de enlaces o noticias comentadas, el número sigue teniendo un hilo: cada elemento lleva tu opinión y todos apuntan a la misma idea.
3. Encuentra la prueba. Un ejemplo concreto: un proyecto, un antes y después, un error, una cifra de trabajo real. Las cifras propias solo salen de `context/docs/pruebas-y-casos.md`. Si aparece un cliente, generalízalo ("una fintech en Serie B") salvo que el usuario confirme que se puede nombrar. Resultado: el ejemplo con su fuente.
4. Escribe el número en este orden (adaptado a la estructura del formato elegido):
   - Gancho (2 o 3 frases): la tensión o la sorpresa, apuntando al problema del lector. Nada de "bienvenido de nuevo" ni "esta semana quiero hablar de". Mira la lista de aperturas que evitar en `references/formatos.md`.
   - La idea (una sección corta): dila con claridad y después explica por qué es verdad.
   - Prueba o ejemplo (la sección más larga): qué pasó, qué se hizo, qué cambió.
   - Una conclusión: qué puede hacer o pensar distinto el lector el lunes, en una o dos frases.
   - Una llamada a la acción: una sola petición que encaje con la conclusión.
5. Asuntos. Escribe cinco opciones de menos de 50 caracteres: una que diga la idea tal cual, una pregunta, una con un número, una que nombre el problema del lector y una de curiosidad que el número cumpla de verdad. Puedes apoyarte en las fórmulas de `references/formatos.md`. Recomienda una. Añade una línea de texto de previsualización.
6. Post de promoción en LinkedIn. De 150 a 300 palabras que se sostengan solas: el gancho reescrito para el feed, la idea en breve, una línea del ejemplo y una invitación a leer o suscribirse. Texto plano, sin emojis, sin hashtags.
7. Momento de envío (opcional). Si el usuario tiene datos de aperturas por día y hora, propón cuándo enviarlo según esos datos. Si no los tiene, dilo y marca cualquier sugerencia como `[INFERIDO]`.
8. Revisa. Pasa la lista de abajo y el repaso anti-IA, y arregla lo que falle.

Extensión: de 500 a 1.200 palabras para el número, salvo que la newsletter del usuario sea distinta. Adáptate a lo que ya envía.

## Cómo es un buen resultado

- Una idea. Un lector puede repetirla en una frase.
- El ejemplo es real y concreto. Nunca se usan cifras ni clientes inventados; un dato que falta se marca `[COMPROBAR]` para el usuario.
- El gancho habla del lector, no de quien escribe ni de la newsletter.
- Exactamente una conclusión y una llamada a la acción.
- Los asuntos son honestos: el número cumple lo que promete la línea.
- Suena a persona: frases cortas, palabras normales.

## Errores que evitar

- Tres ideas en un número. Guarda dos para otros números.
- Un resumen de enlaces sin opinión.
- Enterrar la idea bajo un preámbulo personal largo.
- Asuntos cebo que el número no cumple.
- Un post de promoción que solo dice "ya está el nuevo número".
- Varias llamadas a la acción que compiten entre sí.
- Repetir el mismo formato número tras número sin decidirlo.

## Estructura del resultado

1. Formato elegido y por qué.
2. Asunto recomendado, cuatro alternativas y texto de previsualización.
3. El número.
4. El post de promoción de LinkedIn.
5. Momento de envío sugerido, si aplica.
6. Fuentes y marcas `[COMPROBAR]` para el usuario.

Tu plataforma de email (Substack, beehiiv, Kit u otra) es donde pegas y envías; esta skill solo redacta.

## Al terminar

- Guarda el resultado como `outputs/content/MMAA-newsletter-<tema>.md` (MMAA = mes y año, por ejemplo `1126-newsletter-turnos-de-verano.md`), o en la carpeta del proyecto si es para un cliente.
- Evidencia: cada dato externo con su fuente; cifras propias solo de `context/docs/pruebas-y-casos.md`; si el ejemplo sale de una transcripción, la cita va textual y con hablante y los datos personales de clientes finales se enmascaran (`.claude/rules/pii-redaction.md`); suposiciones como `[INFERIDO]`.
- Texto publicable: el número, los asuntos y el post pasan el repaso de `.claude/rules/escritura-sin-ia.md` (o la skill `/anti-ai-slop`) antes de entregarse: sin negritas de adorno, sin emojis, sin rayas largas, sin «no es X, es Y» ni las demás estructuras de esa lista.
- Siguiente paso: si la idea merece más espacio, desarróllala con `/thought-leadership`. Para sacar más piezas del número, usa `/content-atomizer`.
