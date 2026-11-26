---
name: watch-video
version: '1.0.0'
description: 'Transcribe y analiza cualquier vídeo (YouTube, Loom, Vimeo, Riverside, grabaciones de Zoom, webinars, vídeos y anuncios de competidores) a la profundidad que elijas. Entrega una transcripción limpia con marcas de tiempo, los momentos clave con su minuto y un resumen con tareas, decisiones y frases citables. Usa primero los subtítulos de la plataforma y, si no hay, Whisper en local. Cada afirmación cita el vídeo. Disparadores: "mira este vídeo", "transcribe este Loom", "analiza este vídeo", "resume esta grabación", "momentos clave de este vídeo", "notas de este webinar", "watch this video", "transcribe video", "video notes". No es para analizar llamadas de venta ganadas o perdidas (usa /win-loss).'
---

# Watch video: transcribe y analiza cualquier vídeo, a la profundidad que elijas

Pásale un enlace de YouTube, un Loom, un Vimeo, una exportación de Riverside, una grabación de Zoom, un webinar o el anuncio de un competidor. Saca la transcripción, marca los momentos clave con su minuto y escribe un resumen que señala tareas, decisiones y frases que merece la pena guardar.

## Antes de empezar

- Lee, si existen:
  - `context/competitors/` cuando el vídeo es de un competidor o referente (para relacionar lo que dice con lo que ya sabes).
  - `context/positioning/` y `context/expert-pov/` cuando el vídeo va a alimentar contenido (para señalar dónde coincide o choca con tu punto de vista).
- Si faltan, sigue igualmente: la transcripción y el resumen no dependen de ellos. Solo el apartado «qué significa para ti» queda marcado `[INFERIDO]`, y puedes ofrecer `/competitor-research`, `/positioning` o `/expert-pov`.
- Si el vídeo es una llamada o reunión con otras personas, aplica la regla de datos personales (`.claude/rules/pii-redaction.md`) antes de guardar.
- Plan primero: antes de algo largo (descargar audio, pasar Whisper por un vídeo de más de 20 minutos), di qué vas a hacer y espera el visto bueno.
- Esta skill solo informa de lo que dice el vídeo. Las cifras o resultados de tu empresa salen únicamente de `context/docs/pruebas-y-casos.md`.

## Cuándo usarla

«mira este vídeo», «transcribe este Loom», «analiza este vídeo», «resume esta grabación», «momentos clave de esto», «notas del vídeo de [url]».

No la uses para el análisis de llamadas de venta ganadas o perdidas (`/win-loss`) ni para una respuesta de dos o tres frases que se puede dar sin crear archivos.

## Entradas

Obligatorio: la URL de un vídeo o un archivo local, o una transcripción pegada o enlazada.
Opcional: para qué es el vídeo (competidor, charla, llamada). Afina el enfoque y decide la carpeta de guardado.

## Proceso

### 1. Identifica la fuente
Detéctala por la URL: YouTube (`youtube.com`, `youtu.be`, `/shorts/`), Loom, Vimeo, Riverside, Zoom o archivo local. Si hay duda, pregunta.

### 2. Saca la transcripción, empezando por el método más barato

| Situación | Método |
|---|---|
| YouTube y la mayoría de plataformas con subtítulos | `yt-dlp --skip-download --write-auto-subs --write-subs --sub-langs "es,en" --convert-subs vtt -o "<tmp>/%(id)s" <url>` (solo subtítulos, sin descargar el vídeo). No uses comodines como `en.*`: piden también pistas traducidas automáticamente y YouTube responde con HTTP 429. Guarda en una carpeta temporal, no en tu espacio de trabajo. Si ves un 429, espera y reintenta con un solo idioma |
| Página para compartir de Loom, Vimeo o Riverside | Lee la página con tu conector de scraping web (Firecrawl o similar) o con la lectura de páginas que tengas, para sacar la transcripción de la plataforma |
| Sin subtítulos, o archivo local | Whisper en local: `yt-dlp -x --audio-format mp3 -o "<tmp>/%(id)s.%(ext)s" <url>` (sáltalo si ya es un archivo), después `whisper <audio> --model base --output_format json --output_dir <tmp>`. El modelo `base` es ligero; `small` es más preciso pero descarga unos 460 MB la primera vez, así que pregunta antes. Añade `--language es` si el audio está en español. Confirma antes si el vídeo dura más de 20 minutos (tarda) |
| Nada funciona | Pide que te peguen la transcripción |

Si faltan `yt-dlp`, `whisper` o `ffmpeg`, dilo y ofrece el comando de instalación (por ejemplo `brew install yt-dlp ffmpeg` y `pip install openai-whisper`). No instales nada sin permiso.

Limpia el texto: quita las etiquetas de subtítulos, elimina las líneas repetidas de los subtítulos que se van desplazando y separa en párrafos en las pausas largas. Mantén las marcas de tiempo: sostienen la capa de momentos clave. Los archivos temporales de audio y subtítulos se quedan en la carpeta temporal y no se guardan en tu espacio de trabajo.

### 3. Produce tres piezas (a partir de la transcripción con marcas de tiempo)

1. Transcripción: limpia, con marcas de tiempo y con hablante cuando la fuente los distingue.
2. Momentos clave: lista con minuto de los cambios de tema, el momento en que aterriza una afirmación, las decisiones y las acciones. Cada entrada cita la transcripción.
3. Resumen: TL;DR, momentos clave, tareas, decisiones, frases que merece la pena guardar y preguntas abiertas.

### 4. Guarda
Enseña el borrador, espera el visto bueno y escribe el archivo en la carpeta que toque (ver «Al terminar»). Cabecera con: URL de origen, título, canal o autor, fecha de acceso, método usado (subtítulos o Whisper `base`) e idioma.

## Disciplina de evidencia

Cada afirmación (momento clave, tarea, decisión, cita, tema) lleva una cita textual (o casi textual) con su marca de tiempo y el hablante cuando se sabe. Sin cita, márcala `[INFERIDO]` o quítala. Nunca inventes una cita, un hablante ni un dato. Si limpias ligeramente una cita, márcala `(limpiada)`.

Formato de cita:

> "frase textual de la transcripción"
> — Hablante (si se sabe) [00:12:34]

Las citas se quedan en su idioma original; si no están en español, añade la traducción entre corchetes.

## Modo visual (opcional, solo si te lo piden)

Para demos y presentaciones donde la pantalla dice algo: `ffmpeg -i <video> -vf fps=1/30 <tmp>/frame_%04d.jpg` extrae un fotograma cada 30 segundos; léelos con visión y emparéjalos con el tramo de transcripción correspondiente. Pregunta antes de procesar vídeos de más de 20 minutos.

## Barreras contra las alucinaciones

1. Nunca inventes una cita, un hablante, un nombre o un número que la transcripción no contenga.
2. Cita textual; marca cualquier limpieza ligera `(limpiada)`.
3. Mantén la marca de tiempo en cada momento y en cada cita.
4. Marca `[INFERIDO]` cuando una afirmación no esté apoyada directamente.
5. Di «no disponible» cuando la transcripción se quede corta; no rellenes el hueco.

## Al terminar

- Nombre: `MMAA-video-<slug>.md` (por ejemplo `1126-video-webinar-retencion.md`). Si existe un archivo actual sin fecha para ese tema, propón el cambio en él en vez de duplicar. No toques `context/` sin enseñar antes el cambio y recibir el visto bueno.

| Tipo de vídeo | Carpeta |
|---|---|
| Competidor, referente, anuncio, lanzamiento de un rival | `context/competitors/` |
| Charla, webinar, podcast, referencia de marketing (alimenta posts o newsletter) | `outputs/content/research/` |
| Llamada o reunión grabada con otras personas (lleva datos personales) | La carpeta del proyecto o cliente (`active-projects/<proyecto>/`, o `context/transcripciones/` si es de tu propia empresa), nunca carpetas compartidas. Enmascara antes nombres de clientes finales, emails, teléfonos y números de cuenta según `.claude/rules/pii-redaction.md` |
| No está claro | Pregunta |

- Evidencia: citas textuales con hablante y minuto; lo no apoyado, `[INFERIDO]`; nada inventado.
- La nota es investigación, no texto publicable. Si de ella sale un post, una newsletter o un email, ese texto se repasa contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`) antes de entregarlo.
- Siguiente paso: `/content-strategy` o `/thought-leadership` si el vídeo da ideas de contenido; `/competitor-research` si es de un competidor; `/customer-language-bank` si el vídeo recoge cómo hablan tus clientes.
