# aeo-content

Escribe un artículo con la forma que citan los asistentes de IA: la respuesta en las primeras líneas, datos con fuente y un FAQ al final. Sirve para páginas nuevas y para arreglar una página que ChatGPT describe mal.

## Cuándo usarla
- Tienes el primer elemento de tu cola de `/aeo-strategy` y toca escribirlo.
- Necesitas una página de alternativas a tu competidor principal que reconozca lo que ese competidor hace bien.
- Perplexity coloca tu producto en una categoría equivocada y quieres corregir la página de la que tira.

## Ejemplo
> "Escribe para Lumo (empresa ficticia), un software de turnos para clínicas, el artículo «Cómo organizar los turnos de enfermería en una clínica pequeña». Consultas: cuántas enfermeras hacen falta por turno, cómo cubrir una baja, qué dice el convenio."

Lee tu posicionamiento, tu voz y tus casos en `context/` y comprueba si ya tienes una página que posicione por esa consulta. Te enseña antes el esquema de apartados y la respuesta de apertura. Luego redacta las secciones con sus fuentes, añade el FAQ, deja marcado lo que falta verificar y pasa el texto por la lista anti-IA.

## Qué entrega
- `outputs/seo-aeo/MMAA-<slug>.md`, por ejemplo `1126-turnos-enfermeria-clinica.md`.
- Una respuesta directa de entre 40 y 80 palabras al principio y una caja de datos clave con fuente.
- Secciones que responden a las preguntas que vienen después, con tabla comparativa si encaja.
- Un FAQ de entre 5 y 10 preguntas, fecha de actualización y fecha de revisión.
- Plan de schema, enlaces internos y lista de puntos por verificar.

## Lee y alimenta
- Lee: `context/positioning/`, `context/messaging/`, `context/icp/`, `context/brand/`, `context/competitors/`, `context/docs/pruebas-y-casos.md`.
- Antes: `/aeo-strategy` o `/keyword-research`.
- Después: `/schema-markup`.

## Cómo llamarla
`/aeo-content` o con tus palabras: "escríbeme la página de alternativas a [competidor] para que la cite la IA".
