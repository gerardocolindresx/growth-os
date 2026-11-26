# anti-ai-slop

Limpia un texto de las frases, palabras y formatos que lo delatan como escrito por una IA. Te devuelve el texto listo para publicar, o una lista de lo que falla si solo quieres el diagnóstico.

## Cuándo usarla
- Tienes un post de LinkedIn casi listo y lo notas lleno de negritas y frases redondas.
- Revisas el copy de una landing antes de que salga.
- Quieres saber si un email de ventas suena a plantilla antes de mandarlo a 200 contactos.

## Ejemplo
> "Quita lo que suene a IA de este post sobre el nuevo módulo de Lumo para cubrir bajas de última hora."

Lumo (empresa ficticia) es un SaaS de gestión de turnos para clínicas en España. La skill lee la guía de voz de `context/brand/` si existe, repasa el post línea a línea contra la lista en español y reescribe cada frase que cae en ella sin cambiar los datos ni los nombres. Si al quitar una frase falta información, deja un `[AÑADIR DATO]` en su sitio.

## Qué entrega
- El texto limpio en el chat, o en el mismo archivo del borrador si se lo indicas.
- En modo auditoría: lo que está bien, cada frase que falla citada con su patrón y una propuesta de cambio.
- El recuento de negritas, emojis y rayas largas.
- Listas en español y en inglés dentro de `references/`.

## Lee y alimenta
- Lee: `context/brand/`.
- Antes: cualquier skill que escriba texto publicable (posts, emails, webs).
- Después: `/claim-check` si el texto promete resultados o da cifras.

## Cómo llamarla
`/anti-ai-slop` o con tus palabras: "repasa este texto para que no suene a IA".
