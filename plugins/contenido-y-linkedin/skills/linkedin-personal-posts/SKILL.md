---
name: linkedin-personal-posts
description: 'Escribe posts personales de LinkedIn con tu propia voz: posts de historia completos a partir de experiencias reales y formatos cortos (entre bastidores, una idea rápida, la vida fuera del trabajo). Cada historia se une a un dolor del comprador para ganar su confianza. Nunca inventa historias ni cifras: las historias salen de lo que cuentes y las cifras de tu archivo de pruebas. Úsala cuando digas "post personal", "post de historia", "cuenta esta historia en LinkedIn", "post de fundador", "serie de posts personales", "post entre bastidores", "personal post" o "story post". No es para posts educativos, de opinión o de frameworks (usa /linkedin-expert-posts).'
version: '1.0.0'
---

# Posts personales de LinkedIn

Escribe posts personales a partir de experiencias reales del autor. Las historias personales son las que más se leen y las que más confianza generan en LinkedIn porque son difíciles de fingir. Por eso mismo cada detalle tiene que ser verdad.

## Antes de empezar

Lee estos archivos de `context/`:
- `context/icp/`: dolores y objetivos del comprador. Obligatorio.
- `context/brand/`: el archivo de voz y tono. Obligatorio.
- `context/positioning/` y `context/messaging/`: la oferta. Recomendado.
- `context/docs/pruebas-y-casos.md`: única fuente de cifras y resultados propios. Recomendado.
- `context/win-loss/`: resultados y momentos con clientes que ya están documentados. Opcional.

Las historias solo salen del usuario. Si no te ha dado ninguna, pídeselas con preguntas como: «¿Cuándo fue la última vez que cambiaste de opinión sobre cómo hacer tu trabajo?», «¿Qué te dijo un cliente que se te quedó grabado?», «¿Qué hacías mal al principio?». No te inventes historias.

Si falta `context/icp/`, ofrece `/icp-research`. Si falta el archivo de voz, ofrece `/tov-guidelines` o pide 3 posts o mensajes que haya escrito el autor y ajústate a ellos. Indica en el resultado lo que faltaba.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/`, con su propio `context/` si lo tiene) y no mezcles su voz, sus historias ni sus datos con los de otro.

Plan primero si es una serie de varios posts: enseña la tabla de historias y dolores (paso 2) y espera el visto bueno antes de redactar. Para un solo post, basta con confirmar la historia y el dolor en una línea.

## Cuándo usarla

- Una serie de 3 a 5 posts de historia que construyen credibilidad ante el comprador.
- Un solo post de historia para el plan de la semana.
- Posts cortos: algo que estás construyendo, una idea rápida después de una llamada, un post sobre la vida fuera del trabajo.

No sirve para frameworks, guías o artículos de opinión (`/linkedin-expert-posts`) ni para comentarios (`/linkedin-comment`).

## Datos de entrada

| Dato | ¿Obligatorio? | De dónde sale |
|---|---|---|
| Semillas de historias reales | Obligatorio | El usuario: puntos de giro, fracasos, un momento con un cliente, una lección |
| Dolores y objetivos del comprador | Obligatorio | `context/icp/` |
| Voz | Obligatorio | El archivo de voz y tono en `context/brand/` |
| La oferta | Recomendado | `context/positioning/` o `context/messaging/` |
| Pruebas (cifras y resultados reales) | Recomendado | `context/docs/pruebas-y-casos.md` o el usuario |
| Un gancho | Opcional | De `/linkedin-hooks` |

## La estructura de la historia

1. El dolor compartido. Abre con un problema que el lector también tiene, con sus palabras y con un detalle real.
2. Una pausa. De una a tres líneas cortas que cambian el ritmo o preparan el giro.
3. Lo que pasó. Lo que costaba dejar el problema como estaba, lo que fue difícil y lo que hizo el autor. De aquí sale la credibilidad.
4. El sitio mejor. Qué cambió, contado como el resultado que quiere el lector.
5. El final. Por qué el autor hace este trabajo, o qué significa para el lector. Cierra con una idea, sin moraleja redonda.

## Formatos cortos

| Formato | Qué es | Reglas |
|---|---|---|
| Entre bastidores | Una captura o foto de un trabajo en curso con 1 o 2 líneas de contexto | No necesita un gran gancho. Quita nombres de clientes salvo que hayan dado permiso |
| Idea rápida | De 2 a 6 líneas después de una llamada o de algo visto esta semana | Se queda en los temas del autor. Sin política, sin polémicas y sin opinar en caliente sobre noticias |
| La vida fuera del trabajo | Una foto y de 1 a 5 líneas que añaden una observación | Elige temas que hagan que el comprador adecuado tenga más ganas de trabajar con el autor |

Los formatos cortos no llevan llamada a la acción.

## Pasos

1. Reúne las semillas. Lee las historias, el ICP y la voz. Resultado: una lista de historias, cada una con los detalles reales que dio el usuario.
2. Une cada historia a un dolor del comprador. Resultado: una tabla con historia, dolor y el resultado que quiere el lector.
3. Escribe el gancho. Usa uno de `/linkedin-hooks` o escribe uno que abra con el dolor compartido. Resultado: las dos primeras líneas.
4. Redacta el post con la estructura de arriba y la voz del autor. Empieza por «yo» cuando suene natural. Resultado: el borrador.
5. Busca rasgos de IA (tabla de abajo y `.claude/rules/escritura-sin-ia.md`) y reescribe lo que salte. Resultado: el borrador limpio.
6. Recorta entre un 15 y un 20 %. Resultado: el post final, con una nota sobre cada hueco `[falta detalle]`.

## Rasgos de IA que quitar

| Patrón | Arreglo |
|---|---|
| «No es X. Es Y.» | Di la idea directamente |
| Una moraleja redonda al final | Termina a mitad de una idea o con una pregunta que te haces a ti mismo |
| «Esto es lo importante:» | Quítalo |
| Párrafos todos del mismo largo | Mezcla líneas sueltas con pasajes más largos |
| «Echando la vista atrás, me doy cuenta de que...» | Quédate en el momento |
| «Fracasé... y luego lo peté» | Quédate más tiempo en el fracaso |
| «Empieza ya. Da el salto.» | Di exactamente lo que hiciste |
| Negritas, emojis, hashtags o rayas largas | Quítalos, salvo que el usuario los pida |

## Cómo se ve un buen resultado

- Cada detalle ocurrió y lo contó el usuario.
- Un comprador del ICP ve su propia situación en las primeras líneas.
- Suena al autor hablando, y no a una newsletter.
- Una historia por post y una idea por historia.

## Errores que evitar

- Inventar historias o mezclar varias en una sola.
- Añadir detalles emocionales (familia, salud, dinero) que el autor no ha contado.
- Inventar cifras para que la historia funcione. Usa `[tu cifra aquí]` o una cifra de `context/docs/pruebas-y-casos.md`.
- Terminar cada post con una lección en negrita.
- «Enlace en comentarios». Si hace falta un enlace, va en el post.

## Al terminar

Guarda en `outputs/social/linkedin/MMAA-posts-personales.md`: cada post listo para pegar, con el dolor al que se une, el tipo de gancho, una imagen sugerida si la hay y la lista de huecos que el usuario tiene que rellenar antes de publicar.

Evidencia: las historias salen solo de lo que contó el usuario, y las cifras propias solo de `context/docs/pruebas-y-casos.md` o de lo que confirme en la conversación. Si falta un dato, se deja el hueco marcado; nunca se rellena con algo plausible. Nombres de clientes, emails o datos de pacientes y clientes finales se enmascaran según `.claude/rules/pii-redaction.md` salvo permiso expreso.

Los posts son texto publicable: antes de entregarlos, repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`). Sin negritas, sin emojis, sin hashtags, sin rayas largas y sin «no es X, es Y» ni las demás estructuras de esa lista, salvo que el usuario pida alguna de esas cosas.

Siguiente paso: si el post necesita imagen, pásalo a la skill de diseño que uses con tu `context/brand/DESIGN.md`; si estás planificando la semana, vuelve a `/linkedin-weekly-content`.
