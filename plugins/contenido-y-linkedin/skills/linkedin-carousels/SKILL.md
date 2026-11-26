---
name: linkedin-carousels
description: 'Planifica un carrusel de LinkedIn que la gente lee hasta el final: el arco de la historia, el texto diapositiva a diapositiva, un brief de maquetación por diapositiva con los colores y fuentes de tu marca y el texto del post, listo para montar en Figma, Canva o Google Slides. Cinco tipos: cómo lo hice, cómo hacerlo, caso de estudio, framework y lista. Úsala cuando digas "haz un carrusel", "carrusel de LinkedIn", "post en diapositivas", "convierte esto en un carrusel", "carrusel sobre", "documento para LinkedIn", "LinkedIn carousel" o "carousel". No es para posts de solo texto o con una imagen (usa /linkedin-expert-posts o /linkedin-personal-posts).'
version: '1.0.0'
---

# Carruseles de LinkedIn

Convierte una idea en un carrusel de 10 a 15 diapositivas con texto, brief de maquetación y texto del post. Un carrusel es un post de documento: el lector lo pasa con el dedo, y cada diapositiva tiene que darle un motivo para pasar a la siguiente.

## Antes de empezar

Lee estos archivos de `context/`:
- `context/icp/`: para quién es. Obligatorio.
- `context/brand/DESIGN.md`: colores, fuentes y estilo de la marca. Recomendado.
- `context/brand/`: el archivo de voz y tono. Recomendado.
- `context/docs/pruebas-y-casos.md`: única fuente de cifras, capturas y resultados propios para la diapositiva de prueba. Recomendado.
- `context/expert-pov/` y `context/win-loss/`: frameworks y pruebas de apoyo. Opcional.

Si no hay `context/brand/DESIGN.md`, pide dos colores y una fuente, o deja el brief neutro y dilo; ofrece `/brand-kit` para crearlo. No te inventes una paleta. Si falta el ICP, ofrece `/icp-research`; si falta la voz, `/tov-guidelines`. Indica en el resultado lo que faltaba.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/`, con su propio `context/` si lo tiene) y su propia marca. No mezcles su voz, sus colores ni sus datos con los de otro.

Plan primero: enseña la promesa del carrusel, el tipo y el esquema de diapositivas (pasos 1 y 2) y espera el visto bueno antes de escribir el texto completo.

## Cuándo usarla

- La idea tiene pasos, partes o un antes y después que se lee mejor en diapositivas que en texto.
- Tienes pruebas (capturas, cifras, un resultado) que vale la pena enseñar y no solo contar.

No sirve para posts de una sola imagen ni de solo texto (`/linkedin-expert-posts`, `/linkedin-personal-posts`).

## Datos de entrada

| Dato | ¿Obligatorio? | De dónde sale |
|---|---|---|
| Tema y enfoque | Obligatorio | El usuario |
| Tipo de contenido | Obligatorio | Cómo lo hice, cómo hacerlo, caso de estudio, framework o lista |
| Para quién es | Obligatorio | `context/icp/` |
| Colores y fuentes de la marca | Recomendado | `context/brand/DESIGN.md` |
| Voz | Recomendado | El archivo de voz y tono en `context/brand/` |
| Pruebas (métricas, capturas, citas) | Recomendado | `context/docs/pruebas-y-casos.md` o el usuario |
| Un gancho | Opcional | `/linkedin-hooks` |

## El arco

| # | Sección | Diapositivas | Función |
|---|---|---|---|
| 1 | Portada | 1 | Titular gancho (de 5 a 10 palabras), una línea de apoyo, el nombre del autor |
| 2 | Planteamiento | 1 a 3 | Por qué importa y qué se va a llevar el lector |
| 3 | La enseñanza | 4 a 6 | Una idea por diapositiva. Listas cortas, nada de párrafos |
| 4 | Prueba | 1 a 2 | Métricas reales, capturas, antes y después |
| 5 | Resumen o extra | 1 | Un resumen numerado, o un consejo más |
| 6 | Llamada a la acción | 1 a 2 | La petición de la oferta y, en la última diapositiva, la petición de seguir |

Objetivo: de 10 a 15 diapositivas. Una lista puede llegar a 18 si cada elemento se gana su diapositiva.

## Reglas de las diapositivas

- Una audiencia, un problema y una solución por carrusel.
- Que el lector avance. Flechas, marcadores tipo «3 de 6» y una línea de transición abajo en cada diapositiva («Así funciona →»). La navegación es lo que hace que la gente llegue al final.
- Marca las secciones con color. Por ejemplo: claro para portada y planteamiento, oscuro para la enseñanza, color de acento para la prueba y la llamada a la acción.
- Primero el móvil. 1080 x 1350 en vertical. Texto lo bastante grande para leerse en un teléfono. Cuatro o cinco viñetas, o dos o tres frases cortas por diapositiva como máximo.
- Tres tamaños de texto como mucho: título, cuerpo y etiqueta.
- Lenguaje sencillo. Frases cortas que entendería un chaval de quince años.
- Sin emojis, sin hashtags y sin negritas de adorno, salvo que el usuario los pida o la marca los use en `DESIGN.md`.

## Pasos

1. Revisa la idea. Una audiencia, un problema, una solución. Si el tema son tres temas, divídelo. Resultado: la promesa del carrusel en una línea.
2. Elige el tipo y planifica el arco. Reparte el contenido en las seis secciones. Resultado: un esquema con una línea por diapositiva.
3. Escribe la portada. Toma el gancho de `/linkedin-hooks` o escribe uno que nombre el resultado. Resultado: titular y línea de apoyo de la portada.
4. Escribe cada diapositiva. Titular, cuerpo y la señal de navegación. Resultado: el texto diapositiva a diapositiva.
5. Escribe el brief de maquetación. Por diapositiva: fondo, estilo del titular, estilo del cuerpo, acento, imagen o captura que se usa. Usa los códigos de color y las fuentes exactos de `context/brand/DESIGN.md`. Resultado: una tabla que un diseñador pueda seguir.
6. Escribe el texto del post. De dos a cuatro líneas que repiten el gancho y dicen qué hay dentro. Si hay un enlace, va en el texto del post. Resultado: el texto que acompaña al carrusel.
7. Revisa. Lee las diapositivas solas y en orden, como lo haría un comprador. Quita cualquier diapositiva que no haga avanzar al lector. Resultado: el plano final.

## Cómo se ve un buen resultado

- La portada funciona sola como gancho.
- Cada diapositiva dice una cosa y lleva a la siguiente.
- La diapositiva de prueba enseña evidencia real o está marcada claramente como pendiente.
- Los colores y fuentes se citan exactos (códigos y nombres), sin descripciones del tipo «el naranja de la marca».
- Todo el carrusel se lee bien en un móvil.

## Errores que evitar

- Muros de texto en una diapositiva.
- Métricas, testimonios o capturas inventados. Usa `[falta captura real de X]`.
- Una llamada a la acción que dice «enlace en comentarios».
- Más de un color principal peleando por la atención en una diapositiva.
- Una sección de enseñanza que intenta abarcarlo todo.

## Al terminar

Guarda en `outputs/social/linkedin/MMAA-carrusel-<tema>.md`:

1. La promesa y el tipo de contenido.
2. El texto diapositiva a diapositiva (titular, cuerpo, señal de navegación).
3. La tabla del brief de maquetación (una fila por diapositiva).
4. El texto del post.
5. Los huecos que el usuario tiene que rellenar con pruebas reales.

Evidencia: las cifras, capturas y resultados propios salen solo de `context/docs/pruebas-y-casos.md` o de lo que aporte el usuario; cada uno lleva su fuente en el brief. Los datos externos llevan enlace. Lo que sea una suposición se marca `[INFERIDO]`. En las capturas, tapa nombres, emails y datos de clientes finales según `.claude/rules/pii-redaction.md`.

El texto de las diapositivas y del post es publicable: antes de entregarlo, repásalo contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).

Siguiente paso: monta las diapositivas con tu herramienta de diseño o con la skill de diseño que use tu `context/brand/DESIGN.md`. Si el carrusel forma parte de un plan semanal, vuelve a `/linkedin-weekly-content`.
