# watch-video

Le pasas un vídeo y te devuelve la transcripción con minutos, los momentos clave y un resumen con tareas, decisiones y frases que merece la pena guardar. Cada idea va con su cita y su minuto, así puedes volver al punto exacto.

## Cuándo usarla
- Un competidor ha subido una demo de 40 minutos y quieres lo importante sin verla entera.
- Viste un webinar sobre retención y quieres las ideas para un post.
- Te mandan un Loom con feedback y necesitas la lista de cambios.

## Ejemplo
> "Mira este webinar de un competidor de Lumo y dime qué prometen sobre la gestión de turnos: [enlace de YouTube]."

Primero intenta sacar los subtítulos de la plataforma, que es lo más rápido. Si no hay, te pregunta antes de pasar el audio por Whisper en tu ordenador. Lo relaciona con lo que ya tienes de la competencia de Lumo (empresa ficticia) y te enseña el borrador antes de guardar.

## Qué entrega
- Una nota en `context/competitors/MMAA-video-<tema>.md` o en `outputs/content/research/`, según para qué sea el vídeo.
- La transcripción limpia con minutos y hablantes cuando se distinguen.
- Los momentos clave con su minuto.
- Tareas, decisiones y frases citables, cada una con su cita.
- Preguntas que el vídeo deja abiertas.

## Lee y alimenta
- Lee: `context/competitors/`, `context/positioning/`, `context/expert-pov/`.
- Antes: ninguna obligatoria.
- Después: `/content-strategy`, `/thought-leadership`, `/competitor-research`.

## Cómo llamarla
`/watch-video` o con tus palabras: "resúmeme este vídeo con los momentos clave".
