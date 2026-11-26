---
name: linkedin-comment
description: 'Escribe comentarios de LinkedIn en posts de otras personas que suenan humanos y crean relación con tus compradores y con la gente a la que siguen. Cada comentario cita algo concreto del post, añade tu experiencia y termina en una idea clara o una pregunta de verdad. Prohíbe los elogios genéricos, la venta y los cebos. También sirve para respuestas en comunidades y Slack. Úsala cuando digas "comenta este post", "escríbeme un comentario", "responde a este post", "qué le contesto", "mis comentarios de hoy", "comentario de LinkedIn", "LinkedIn comment" o "reply to this post". No es para escribir posts propios (usa /linkedin-expert-posts o /linkedin-personal-posts) ni mensajes directos.'
version: '1.0.0'
---

# Comentarios de LinkedIn

Escribe comentarios en posts de otras personas. Los comentarios ponen al autor delante de la audiencia de quien publica y abren relaciones. Un buen comentario es un post pequeño por sí mismo; uno genérico le dice a todo el mundo que lo ha escrito un bot.

## Antes de empezar

Lee estos archivos de `context/`:
- `context/brand/`: el archivo de voz y tono. Recomendado.
- `context/expert-pov/`: experiencia, opiniones e historias del autor. Recomendado.
- `context/icp/`: quién es el comprador, para decidir en qué posts merece la pena comentar. Recomendado.
- `context/docs/pruebas-y-casos.md`: única fuente de cifras y resultados propios, si el comentario usa alguno. Opcional.

Si el post está cortado, pide primero el texto completo. Si falta el archivo de voz, pide dos comentarios que haya escrito antes el autor y ajústate a ellos, y ofrece `/tov-guidelines`. Si falta `context/expert-pov/`, ofrece `/expert-pov`; si falta el ICP, `/icp-research`. Indica lo que faltaba.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/`, con su propio `context/` si lo tiene) y no mezcles su voz ni sus datos con los de otro.

Plan primero en lotes: si te pasan varios posts, enseña antes la lista con el punto de cada post, el tipo de comentario que propones y los que recomiendas saltarte, y espera el visto bueno. Para un solo comentario no hace falta.

## Cuándo usarla

- Comentar a diario: unos cuantos comentarios pensados en posts de compradores y de la gente a la que siguen.
- Responder a alguien que ha comentado en un post del autor.
- Respuestas en otros sitios (comunidades, Slack, feedback en un curso), donde se aplican las mismas reglas.

No sirve para escribir posts (`/linkedin-expert-posts`, `/linkedin-personal-posts`) ni para mensajes directos.

## Datos de entrada

| Dato | ¿Obligatorio? | De dónde sale |
|---|---|---|
| El texto completo del post | Obligatorio | El usuario (texto o captura) |
| Quién publica | Recomendado | Puesto y empresa, del usuario |
| Voz | Recomendado | El archivo de voz y tono en `context/brand/` |
| Experiencia e historias del autor | Recomendado | `context/expert-pov/` |
| Quién es el comprador | Recomendado | `context/icp/` |
| Historia de la relación | Opcional | El usuario |

## En qué posts

Comenta donde está el comprador: los propios compradores y la gente a la que siguen. Comentar sobre todo en hilos de colegas enseña al algoritmo la audiencia equivocada. Sáltate la política, las polémicas y los linchamientos. Si te piden un lote, marca cualquier post que no pase esta prueba antes de redactar.

## La forma en tres frases

1. Referencia. Cita o nombra una frase o una afirmación concreta de su post.
2. Aporta. La experiencia del autor, un dato, un contraejemplo o un paso siguiente. En primera persona: «Lo he visto...», «En el último proyecto...».
3. Cierre. Una afirmación clara, o una pregunta cuya respuesta el autor quiera saber de verdad.

En respuestas de hilo, empieza por lo útil: lo que haría el autor, en primera persona, con el reconocimiento al otro metido dentro de la frase y no delante.

## Tipos de comentario

| Tipo | Cuándo usarlo |
|---|---|
| Extender | Puedes llevar su idea un paso más allá |
| Historia | Tienes un momento real y corto que la confirma o la complica |
| Acuerdo con matiz | Estás de acuerdo, con una condición que se le ha escapado |
| A contracorriente | Lo ves de otra forma y puedes explicar por qué, con educación |
| Pregunta de verdad | Quieres saber cómo resuelve una parte concreta |
| Puente | Puedes conectar su idea con un problema cercano |

## Pasos

1. Lee el post. Escribe su idea en una frase y elige 2 o 3 frases citables. Resultado: la entrada al comentario.
2. Elige el tipo que encaja con el post y con la experiencia real del autor. Resultado: el enfoque.
3. Redacta con la forma de tres frases y la voz del autor. Resultado: el comentario.
4. Pasa las reglas anti-IA de abajo. Resultado: el comentario limpio.
5. Escribe una alternativa con otro tipo. Resultado: dos opciones para elegir.
6. Sugiere respuestas. Dos opciones cortas por si quien publicó contesta. Resultado: continuación del hilo.

## Reglas anti-IA (no se negocian)

- Referencia concreta. La primera frase nombra algo de este post. Prueba de los 100 posts: si el comentario podría ir debajo de otros 100 posts, reescríbelo.
- Sin elogios genéricos. Nunca «Gran post», «Me encanta», «Qué verdad», «Esto me resuena», «Totalmente de acuerdo», «Gracias por compartir».
- Sin cebos. Nunca «¿Ideas?», «¿De acuerdo?», «¿Tú qué opinas?», «Me encantaría saber tu opinión». Pregunta solo lo que necesites saber, o termina en la afirmación.
- Sin vender. Nada de «Escríbeme por privado», «Te puedo ayudar», «En mi empresa hacemos esto», «Reserva una llamada».
- Sin experiencia inventada. Cada historia, cifra y credencial es real (las cifras propias, de `context/docs/pruebas-y-casos.md`). Si no hay ninguna, escribe un comentario que no la necesite.
- Sin ritmo de IA. Ni «No es X, es Y», ni tres frases cortas paralelas, ni palabras de moda, ni ristras de emojis. La lista completa está en `.claude/rules/escritura-sin-ia.md`.
- Sin negritas, emojis ni hashtags, salvo que el usuario los pida.
- Longitud. De 50 a 150 palabras. Por debajo de 30 no aporta nada; por encima de 200 secuestra el hilo. Saltos de línea cortos para el móvil.
- Varía la forma. En un lote, no puede haber dos comentarios con la misma apertura o la misma estructura.

## Cómo se ve un buen resultado

- Quien publicó nota que el autor ha leído su post.
- El comentario añade algo que el post no tenía.
- Suena a alguien que hace este trabajo hablando con un colega.

## Al terminar

Devuelve en el chat: la idea del post en una línea, el comentario, el recuento de palabras, el tipo de comentario, la alternativa y dos opciones de respuesta. En un lote diario, numera cada comentario y marca los posts que recomiendas saltarte. Si el usuario quiere guardar el lote, guárdalo en `outputs/social/linkedin/MMAA-comentarios.md`.

Evidencia: las historias salen solo de lo que haya contado el usuario o de `context/expert-pov/`, y las cifras propias solo de `context/docs/pruebas-y-casos.md`. No inventes credenciales. No pongas nombres ni datos de clientes finales en un comentario público (regla `.claude/rules/pii-redaction.md`).

Los comentarios son texto publicable: antes de entregarlos, repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).

Siguiente paso: si un comentario genera conversación y da para más, conviértelo en post con `/linkedin-expert-posts`.
