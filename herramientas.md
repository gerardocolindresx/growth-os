# Herramientas

Lo que uso alrededor de las skills: repos míos que se instalan aparte y los conectores que Claude usa para leer y escribir fuera del ordenador.

## Repos míos

| Repo | Qué hace | Cuándo lo uso |
|---|---|---|
| [reuniones-a-estrategia](https://github.com/gerardocolindresx/reuniones-a-estrategia) | Guarda cada reunión de Wispr Flow como un .md en la carpeta del proyecto, sin cargar la transcripción entera en la conversación. Trae la skill (también incluida aquí, en `plugins/investigacion/`) y el hook que escribe los archivos. Se adapta a Granola. | Después de entrevistas con clientes, llamadas de venta o reuniones de proyecto, para cruzarlas y citarlas |
| [claude-mods](https://github.com/gerardocolindresx/claude-mods) | Mods de Claude Code. El primero, Brief, convierte un mensaje largo y desordenado en un brief ordenado (objetivo, contexto, lo que necesitas, límites y preguntas) antes de que Claude lo lea. | Cuando dicto mensajes largos con la voz |
| [reciclar-youtube-videos](https://github.com/gerardocolindresx/reciclar-youtube-videos) | Plantilla de n8n: por cada vídeo de YouTube prepara un artículo pensado para Google y los LLMs, tres o cuatro posts de LinkedIn y una newsletter, todo como borrador. | Para sacar contenido de un archivo de vídeos que ya existe |
| [editor-video-ia](https://github.com/gerardocolindresx/editor-video-ia) | Editor de Reels, TikTok y Shorts dentro de Claude Code. Corta silencios, subtitula palabra por palabra y aplica tu estilo, en local. | Vídeo corto para LinkedIn y redes |

## Conectores

Claude Code se conecta a herramientas externas con servidores MCP. Estos son los que tengo activos y para qué:

| Conector | Para qué |
|---|---|
| Wispr Flow y Granola | Transcripciones de reuniones (con `/reuniones-a-estrategia`, `/call-analysis`, `/win-loss`) |
| Attio | CRM: cuentas, deals, notas y tareas que salen de las llamadas |
| Notion | Donde termino de editar los artículos largos y guardo documentación de proyectos |
| Gmail y Google Calendar | Preparar reuniones y redactar borradores de seguimiento |
| Firecrawl | Búsqueda web y lectura de páginas para las skills de investigación |
| n8n | Automatizaciones que corren sin mí, como la de reciclar vídeos |
| HyperFrames | Vídeos y animaciones a partir de HTML |

Ninguna skill de growth-os exige un conector. Si tienes uno de búsqueda web o de CRM, las skills lo usan; si no, te piden los datos.
