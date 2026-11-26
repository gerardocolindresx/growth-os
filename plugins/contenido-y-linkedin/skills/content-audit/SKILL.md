---
name: content-audit
description: 'Audita el contenido que ya publica una empresa o marca B2B (blog, newsletter, LinkedIn, YouTube, eventos) para tener una línea base antes de planificar. Entrega inventario por canal, cadencia y temas, mezcla por etapa del embudo, puntuación de 1 a 5 por dimensión, huecos y una lista priorizada de arreglos. Úsala cuando digas "audita nuestro contenido", "auditoría de contenido", "qué contenido tenemos", "huecos de contenido", "revisa nuestro blog y LinkedIn", "¿funciona lo que publicamos?", "content audit" o "content gaps". Solo diagnostica: no escribe contenido nuevo. No es para hacer el plan (usa /content-strategy, que lee esta auditoría).'
version: '1.0.0'
---

# Auditoría de contenido

Haz inventario de lo que una empresa o marca ya publica, canal por canal, para que el siguiente plan se apoye en números reales y no en suposiciones. El resultado es un diagnóstico: qué existe, con qué frecuencia, sobre qué temas, en qué etapa del embudo, qué funciona y qué falta.

## Antes de empezar

Lee estos archivos si existen. Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/` y su `context/`) y no mezcles nada con otro cliente ni con tu marca.

- `context/company/`: nombre, web y qué vende la empresa.
- `context/icp/`: para quién es el contenido y qué problemas tiene. Hace falta para juzgar la relevancia.
- `context/positioning/` y `context/messaging/`: por qué quiere ser conocida la empresa.
- `context/goals/`: qué tiene que conseguir el contenido (pipeline, notoriedad, contratación).
- `context/competitors/`: opcional, para una comparación ligera.

Pide al usuario:

- Nombre de la empresa y URL de la web (obligatorio, salvo que ya esté en `context/company/`).
- Al menos una URL de un canal de contenido: blog o newsletter, página de empresa en LinkedIn o perfil del fundador. Opcional: YouTube, página de eventos.
- Periodo. Por defecto, los últimos 6 meses.

Si falta un archivo de contexto, haz la auditoría igualmente y di en el resultado qué juicios son más débiles por esa razón (por ejemplo, "relevancia puntuada sin archivo de ICP"). Ofrece la skill que lo rellena: `/icp-research` para el ICP, `/positioning` para el posicionamiento, `/messaging` para los mensajes, `/goals` para los objetivos, `/company-context` para el perfil de la empresa. No inventes ese contexto.

Plan primero: antes de leer páginas, enseña un plan corto (qué has entendido, qué canales y periodo vas a auditar, cuántas piezas vas a muestrear y qué archivo vas a crear) y espera el visto bueno.

## Cuándo usarla

Úsala antes de escribir una estrategia de contenido, cuando heredas un programa de contenido o cuando alguien pregunta "¿qué estamos publicando de verdad y está funcionando?".

No la uses para escribir posts o artículos, para construir la estrategia en sí (eso es `/content-strategy`, que lee esta auditoría) ni para un vistazo rápido a un solo canal que se responde en un párrafo.

## Herramientas

Si tienes un conector de búsqueda o rastreo web, úsalo para listar y leer páginas. Si no, usa la búsqueda web con consultas `site:` o pide al usuario que pegue URLs o exportaciones. Primero lista las páginas, quédate solo con las del alcance y después lee esas. No rastrees un dominio entero para contar entradas del blog.

## Pasos

1. Encuentra los canales. Revisa el pie y la navegación de la web, después busca `site:dominio.com blog OR newsletter OR recursos` y el nombre de la empresa en LinkedIn, YouTube y plataformas de eventos. Resultado: lista de canales con URL, si está activo o inactivo y fecha de la última publicación.
2. Audita el blog o la newsletter. Muestrea las 10 a 15 piezas más recientes. Apunta cadencia (piezas al mes), tema, formato, etapa del embudo y señales de calidad: titular concreto, profundidad, una llamada a la acción clara, si hay lead magnet. Resultado: tabla por pieza y una cifra de cadencia.
3. Audita LinkedIn. Saca los últimos 20 a 30 posts. Apunta cadencia, formato (texto, carrusel, vídeo, imagen, encuesta), tema y la interacción visible. Lee de 5 a 10 para ver la voz y los patrones de gancho. Resultado: la misma tabla para LinkedIn y notas de voz.
4. Audita YouTube y eventos, si existen. Cadencia, tipos de contenido, visualizaciones recientes, calidad de producción; en eventos, el tipo, si son virtuales o presenciales y las señales de comunidad. Resultado: una sección corta para cada uno.
5. Cruza los temas con el ICP. Agrupa todo en clústeres de temas y compara cada uno con los problemas de `context/icp/`. Resultado: tabla de clústeres que muestra qué problemas del ICP están cubiertos, flojos o ausentes.
6. Revisa la mezcla del embudo. Etiqueta cada pieza como parte alta (conciencia del problema), media (cómo resolverlo) o baja (por qué este producto). Resultado: la mezcla en porcentajes por canal y en total.
7. Puntúa. Da de 1 a 5 en volumen, constancia, calidad, relevancia para el ICP, equilibrio del embudo y coherencia entre canales, y después una puntuación global de salud. Cada puntuación lleva una línea de evidencia.
8. Encuentra lo que funciona. Nombra las 3 a 5 piezas o formatos que rinden claramente mejor que el resto y di qué tienen en común.
9. Escribe las recomendaciones. Divídelas en victorias rápidas (esta semana), arreglos estratégicos (próximos 30 días) y apuestas a más largo plazo (próximo trimestre). Cada una nombra el hueco que cierra.

## Cómo es un buen resultado

- Cada canal aparece con su URL, su estado y la fecha de última actividad.
- Números en lugar de adjetivos: "3,2 posts al mes, casi siempre los martes", en vez de "publica con regularidad".
- Cada hallazgo importante enlaza al post o página concreta de la que sale.
- Ninguna cifra de interacción inventada ni intención supuesta. Donde el dato no se ve, escribe "no disponible" y di cómo conseguirlo.
- Los huecos se expresan en términos del ICP: "nada sobre [problema que nombra el ICP]", en vez de "falta contenido educativo".
- Las recomendaciones son lo bastante concretas como para que alguien empiece una mañana.

## Errores que evitar

- Juzgar la calidad por gusto. Ata cada puntuación a una evidencia o a los problemas del ICP.
- Contar solo el blog. LinkedIn y el perfil del fundador suelen ser donde está la producción real.
- Leer los "me gusta" como resultados. La interacción muestra alcance, no pipeline; di cuál de las dos cosas estás mirando.
- Inflar las recomendaciones. Cinco que importan valen más que quince que no.

## Estructura del resultado

1. Cabecera: empresa, web, periodo auditado, canales auditados, fecha.
2. Resumen: de tres a cinco frases sobre la salud general y el hueco más grande.
3. Tabla de puntuación: las seis dimensiones más la global, de 1 a 5, con una línea de evidencia cada una.
4. Secciones por canal: tabla de inventario, cadencia, temas, formatos, notas.
5. Análisis de temas y embudo: tabla de clústeres frente a problemas del ICP, mezcla del embudo.
6. Lo que funciona: las piezas que destacan y el patrón que hay detrás.
7. Recomendaciones: victorias rápidas, estratégicas, apuestas a más largo plazo.
8. Entrada para la estrategia: línea base actual, huecos que cerrar, patrones de voz que merece la pena conservar.
9. Huecos de datos: lo que no pudiste ver y cómo conseguirlo.

## Al terminar

- Guarda el resultado como `outputs/content/MMAA-auditoria-contenido.md` (MMAA = mes y año, por ejemplo `1126-auditoria-contenido.md`), o en la carpeta del proyecto si es para un cliente.
- Evidencia: cada dato lleva su fuente (URL de la pieza o del canal). Lo que sea una suposición se marca `[INFERIDO]`. Las cifras propias de la empresa (resultados, clientes) solo salen de `context/docs/pruebas-y-casos.md`.
- Si citas comentarios o mensajes de personas que no son de la empresa, enmascara nombres y datos personales según `.claude/rules/pii-redaction.md`.
- Siguiente paso: `/content-strategy`, que lee este archivo como línea base.
