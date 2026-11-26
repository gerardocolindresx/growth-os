---
name: read-book
version: '1.0.0'
description: 'Lee un libro o un PDF largo y saca notas estructuradas y reutilizables: lo trocea por capítulos (índice) o en bloques de 50 páginas y extrae por capítulo un TL;DR, conceptos clave, citas textuales con página, tareas y frameworks con nombre. Escribe una nota con fecha. Cuatro modos: notas (por defecto, capítulo a capítulo), resumen (TL;DR del libro y conclusiones), citas (solo frases destacadas) y estudio (notas más tarjetas de pregunta y respuesta). Acepta PDF, markdown, .txt, texto pegado y URL; EPUB y MOBI se convierten antes. Disparadores: "lee este libro", "notas de este libro", "resume este PDF", "resume este ebook", "saca los frameworks de", "saca citas de", "qué cuenta este libro", "read book", "book notes", "summarize PDF". No es para vídeos (usa /watch-video).'
---

# Read book

Convierte un libro o un PDF largo en notas estructuradas y fáciles de buscar: leer, trocear, extraer y escribir una nota con fecha. La nota es el entregable, un activo de conocimiento del que `/content-strategy` y `/thought-leadership` sacan evidencia, ángulos y frameworks con nombre.

## Antes de empezar

- Lee, si existen:
  - `context/positioning/` y `context/expert-pov/`, para señalar dónde el libro apoya o choca con tu punto de vista y tus pilares.
  - `context/icp/`, para decidir qué partes del libro sirven a tu cliente ideal.
- Si faltan, sigue igualmente: la nota resume el libro. Solo el campo `why` y las secciones de «qué significa para ti» quedan como `[INFERIDO]`, y puedes ofrecer `/positioning` o `/expert-pov`.
- Plan primero: en libros de más de 200 páginas, enseña el plan de troceado y espera el visto bueno antes de las muchas pasadas de lectura.
- Esta skill informa de lo que dice el libro. No lo convierte en datos sobre tu empresa (esos viven en `context/docs/pruebas-y-casos.md`).
- Si las conclusiones del libro cambian una posición de tu marca (posicionamiento, pilares), no edites `context/` por tu cuenta: propón el cambio y espera la confirmación.

## Cuándo usarla

«lee este libro», «lee este libro / PDF», «notas del libro», «saca notas de este PDF», «resume este ebook», «qué cuenta este libro», «saca citas de esto», «saca los frameworks de [libro]».

## Qué acepta

| Entrada | Cómo se lee |
|---|---|
| PDF | La herramienta `Read` lee PDF directamente (unas 10 páginas por llamada; trocea los libros largos) |
| Markdown / .txt | `Read` directamente |
| Texto pegado | Usa lo pegado; un fragmento corto es un solo trozo |
| URL (texto de dominio público) | Primero la lectura de páginas que tengas. Un conector de scraping (Firecrawl o similar) solo si la página carga con JavaScript o bloquea. Los `.txt` de Gutenberg o archive.org son los más limpios |
| EPUB / MOBI | Conviértelo antes a PDF o markdown (`ebook-convert` de calibre, o `pandoc`). Si no están instalados, ver «Errores» |

Detecta el tipo por la extensión o la URL. Si hay duda, pregunta.

## Modos

| Invocación | Modo | Qué recibes |
|---|---|---|
| `read-book <entrada>` | notas (por defecto) | Capítulo a capítulo: TL;DR, conceptos clave, citas, tareas y frameworks |
| `read-book <entrada> summary` | resumen | TL;DR del libro entero (un párrafo), de 3 a 5 conclusiones y para quién es |
| `read-book <entrada> quotes` | citas | Solo frases destacadas, con capítulo y página |
| `read-book <entrada> study` | estudio | Notas más 10 a 20 tarjetas de pregunta y respuesta para repaso espaciado |

Un libro largo (más de 200 páginas) sin modo indicado va a notas; avisa de que hará falta leer muchas veces.

## Proceso

### Paso 1. Identifica la entrada y el modo
Detecta el formato y el modo (por defecto notas). Confirma el libro si hay ambigüedad.

### Paso 2. Consigue el texto y planifica los trozos
Trocea por este orden de prioridad: (1) por capítulo cuando hay índice; (2) en bloques de 50 páginas para PDF sin índice; (3) en bloques de unos 30.000 caracteres para markdown o texto. Guarda el plan de troceado (fuente, título, autor, tipo, páginas totales, estrategia, lista de trozos) en una carpeta temporal, no en tu espacio de trabajo.

### Paso 3. Lee cada trozo y extrae
Bucle: lee el trozo N, extrae según el modo y añade el parcial a la carpeta temporal. En PDF lee cada trozo por separado (el límite de `Read` ronda las 10 páginas). Si un trozo es portada, créditos o diagramas, anota que lo saltas y sigue.

### Paso 4. Junta todo
Combina los parciales con la forma completa del modo: TL;DR, conclusiones clave (de 3 a 7, las que sobreviven al olvido), para quién es, veredicto, notas por capítulo y referencias cruzadas.

### Paso 5. Enseña el borrador y guarda
Enseña el borrador (TL;DR, conclusiones y estructura). Con el visto bueno, escribe en la ruta de «Al terminar». Frontmatter: `titulo`, `autor`, `fuente`, `fecha_lectura`, `modo`, `tags` y un `why` de verdad (por qué este libro importa para tu marca o tu trabajo). Una nota sin `why` es solo un marcador.

### Paso 6. Informa
En el chat: una línea de cabecera (`<título> · <autor> · <páginas> · <modo> · <trozos>`), la ruta del archivo, el TL;DR y las 3 conclusiones principales (las 3 citas principales en modo citas).

## Disciplina de evidencia

Las citas son lo más valioso y lo más fácil de estropear:

- Cita textual. Nunca pongas entre comillas una paráfrasis.
- Indica la ubicación: `p. 84`; en libros convertidos desde EPUB, `Cap. 3, ¶12`.
- Atribuye. Cuando el autor cita a otra persona, nómbrala después de la cita.
- Nunca inventes. Si el libro no lo dice, no entra. Marca los huecos `[INFERIDO]` o déjalos fuera.
- Derechos de autor: las citas se quedan cortas; la nota es para estudio personal, no para republicar el libro.

## Notas de calidad

- No aplanes. Un capítulo de 30 páginas merece de 8 a 15 líneas, no 3.
- Conserva lo concreto: nombres, números, fechas, ejemplos.
- Las tareas van explícitas. Señala cada momento de «debería hacer X».
- Nombra los frameworks que el autor nombra.
- Lleva la contraria. En modo notas y estudio, saca los desacuerdos. Lee con espíritu crítico.

## Errores

| Fallo | Respuesta |
|---|---|
| EPUB/MOBI sin conversor | Indica cómo instalarlo: `brew install calibre` (trae `ebook-convert`) o `brew install pandoc`. No instales sin permiso |
| PDF escaneado (sin capa de texto) | Primero OCR: `brew install ocrmypdf && ocrmypdf <entrada.pdf> <salida.pdf>`. Pregunta antes |
| PDF sin índice | Pasa a bloques de 50 páginas y anótalo en el archivo |
| Libro de más de 500 páginas | Avisa del tiempo y de las pasadas; ofrece el modo resumen |
| Un trozo no da nada | Sáltalo, anótalo y sigue |

## Se combina con

- `/content-strategy`: las conclusiones y frameworks alimentan temas y ángulos.
- `/thought-leadership`: las citas, frameworks y desacuerdos se vuelven evidencia en piezas largas.
- `/storytelling`: las historias y datos del libro se convierten en material narrativo.

## Al terminar

- Guarda en `outputs/content/research/MMAA-libro-<autor>-<titulo-corto>.md` (por ejemplo `1126-libro-hormozi-100m-offers.md`). Si la carpeta no existe, créala después del visto bueno. Si ya hay una nota del mismo libro, propón el cambio en ella en vez de duplicar.
- Evidencia: citas textuales con página y autor; lo no apoyado por el libro, `[INFERIDO]`; nada inventado.
- La nota es investigación, no texto publicable. Lo que salga de ella para publicar (post, newsletter, artículo) se repasa contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`) antes de entregarlo.
- Siguiente paso: `/content-strategy` para convertir las conclusiones en temas, `/thought-leadership` para una pieza larga o `/expert-pov` si el libro te hace revisar tu punto de vista.
