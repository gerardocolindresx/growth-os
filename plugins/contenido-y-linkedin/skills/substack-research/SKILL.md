---
name: substack-research
description: 'Enriquece el borrador de un artículo de Substack (o de cualquier newsletter o blog) antes de escribir la versión final. Empieza con una entrevista corta, pide el borrador o cualquier material y después cruza la idea con lo que ya has publicado, con tu carpeta context/ y con un research web ligero. Entrega un dossier por secciones con enlaces internos, pruebas propias, datos externos con fuente, revisión de tono, títulos, idea de regalo y un prompt para seguir en otro chat. No reescribe tu borrador. Úsala cuando digas "nuevo Substack", "research para mi artículo", "enriquece este borrador", "tengo un esqueleto de post", "dossier para mi artículo", "revisa mi borrador antes de escribir", "substack research" o "enrich my draft". No es para posts cortos (usa /linkedin-expert-posts) ni para escribir el artículo desde cero (usa /thought-leadership).'
version: '1.1.0'
---

# Substack research

Tú escribes tus artículos: haces un esqueleto con las ideas y una primera versión (a mano o con otro chat). Esta skill no escribe por ti. Le da a tu borrador lo que le falta: tu propio contexto, enlaces a lo que ya publicaste, pruebas y un research ligero, todo con su fuente.

Habla en español, tuteando y sin relleno.

## Antes de empezar

Lee estos archivos si existen (los usa el paso 2):

- `context/brand/`: tu guía de voz.
- `context/messaging/`: tus mensajes, pitch y llamadas a la acción.
- `context/positioning/`: tu posicionamiento y tus pilares de contenido.
- `context/expert-pov/`: tu punto de vista y tus frameworks.
- `context/icp/`: tu lector ideal y sus dolores.
- `context/docs/pruebas-y-casos.md`: la única fuente válida de tus cifras, resultados y casos.

Si falta alguno, dilo en una línea y ofrece la skill que lo rellena (`/tov-guidelines`, `/messaging`, `/positioning`, `/expert-pov`, `/icp-research`). Sigue igualmente con lo que haya; no inventes ese contexto.

Si escribes para un cliente, trabaja dentro de su carpeta (`active-projects/<cliente>/`) y no cruces con tus archivos ni con los de otro cliente.

Plan primero: el paso 0 termina con un resumen y no se avanza sin tu OK.

### Configuración (solo la primera vez)

Busca en la carpeta de trabajo un archivo `substack-research.config.md`. Si existe, léelo y salta este apartado.

Si no existe, pregunta en un solo mensaje (todo opcional):
1. Artículos ya publicados: dónde están. Lo recomendado es una biblioteca en `outputs/content/biblioteca/` con `indice.md` (una fila por artículo: título, fecha, serie, URL), `tono-observado.md` (frases y recursos tuyos que se repiten) y una ficha por artículo en `articulos/`. Si no la tienes, vale la URL de la publicación (para leerla de su web o su feed).
2. Otros contextos útiles fuera de `context/`: notas, transcripciones (solo versiones ya anonimizadas).
3. Si tienes un banco de ideas de artículos y dónde está.
4. Carpetas que no se deben leer (borradores privados, datos de clientes, carpetas de archivo o históricas como `_archivo/`).

Ofrece guardar las respuestas en `substack-research.config.md` para no volver a preguntar. Si no tienes nada de esto, sigue igual: trabajarás con el borrador, `context/` y la web, y al final dirás qué archivo te habría ayudado más (por ejemplo, el índice de lo publicado).

## Reglas que no se rompen

- No reescribas el borrador. Propón qué añadir y dónde; la escritura es del autor. Solo escribe una versión completa si te la pide expresamente.
- Tus cifras y resultados solo salen de `context/docs/pruebas-y-casos.md`. Si un dato tuyo sale de otro archivo, cita la ruta y márcalo `[CONFIRMAR]`. Si no existe, pregúntalo. Nunca lo inventes.
- Todo dato externo lleva fuente (URL). Si solo lo has visto en un resumen o la fuente no es fiable: `[VERIFICAR]`. Suposiciones: `[INFERIDO]`.
- Lo que marques como privado (pregunta 7) no se busca fuera ni aparece en el dossier. Nombres de clientes finales y otros datos personales se enmascaran (`[CLIENTE]`, `[EMAIL]`), según `.claude/rules/pii-redaction.md`.
- No leas las carpetas excluidas en la configuración ni las de archivo para crear la pieza.
- No avances sin el OK al final del paso 0.
- Citas cortas: como máximo una frase entre comillas por fuente.

## Modelo y esfuerzo por fase

Regla de fondo: el modelo más capaz donde se decide, el más barato donde se mueve volumen. En la escritura, el coste real es el tiempo que el autor pasa editando, no los tokens: un borrador cuesta céntimos en cualquier modelo.

| Fase | Modelo · esfuerzo | Cómo |
|---|---|---|
| 0 · Configuración, entrevista y resumen | El más capaz (familia Opus) · medium | Sesión principal |
| 1-2 · Buscar en lo publicado y en tus archivos | El más rápido (familia Haiku) · low | Subagente que devuelve rutas y extractos, no archivos enteros |
| 3 · Research web | Intermedio (familia Sonnet) · medium | 1 a 3 subagentes en paralelo, uno por frente |
| 3b · Verificar datos dudosos o clave | El más capaz · high | Sesión principal, solo esos datos |
| 4 · Revisión de tono | El más capaz · medium | Sesión principal |
| 5 · Dossier (y borrador si lo pide) | El más capaz · medium | Sesión principal |
| 6 · Verificación final | Intermedio · medium | Subagente |
| Tareas mecánicas (erratas, fichas, formato) | El más rápido · low | Subagente |

No le pases contextos grandes al modelo más rápido: dale búsquedas acotadas y pídele rutas y extractos. Si no puedes lanzar subagentes con otro modelo, hazlo todo en la sesión principal.

### Cuándo preguntar por el modelo

Al empezar y al pasar de fase, comprueba con qué modelo y esfuerzo trabaja la sesión principal. Si no tienes claro que sea la mejor opción para lo que viene, para y pregunta antes de seguir. Por ejemplo:
- La sesión usa un modelo rápido y toca escribir, revisar el tono o verificar un dato clave.
- La sesión usa el modelo más capaz con esfuerzo alto para una fase mecánica larga.
- No puedes usar subagentes y la fase siguiente mueve mucho texto.
- La tarea se sale de lo previsto (un análisis de datos, un prototipo).

Pregunta en tres líneas (con la herramienta de preguntas si existe):
1. Qué estás usando y para qué fase.
2. Por qué crees que no es la mejor herramienta: qué se arriesga (calidad, tiempo de edición) o qué se desperdicia (tokens, dinero), con el orden de magnitud si lo sabes.
3. Opciones: seguir así o cambiar (a qué modelo y esfuerzo, con `/model` y `/effort`), con tu recomendación marcada.

Para los subagentes decide tú según la tabla, sin preguntar. Pregunta solo por la sesión principal o cuando la decisión cambie de forma notable el coste o la calidad.

## Paso 0 · Sentar las bases

0.1 Pide el material. Primer mensaje, siempre (después de la configuración, si tocaba):
> Pásame lo que tengas para esta pieza: tu borrador o esqueleto (pegado o la ruta del archivo), la versión que hayas trabajado en otro chat, notas, enlaces, capturas, una transcripción o la conversación que te la inspiró. Con una sola cosa me vale.

Espera a recibir al menos una. Si es una ruta, léela; si es una URL, léela con la herramienta web disponible.

0.2 Entrevista en dos tandas. Usa la herramienta de preguntas si existe; si no, pregunta en texto. Sáltate las preguntas que el material ya responde y di cuáles has dado por respondidas y con qué.

Tanda 1 · la idea
1. ¿Qué quieres que el lector piense o haga distinto al terminar? (la tesis en una frase)
2. ¿Para quién es exactamente? (rol y situación)
3. ¿De dónde sale: algo que te pasó, un proyecto, un error, una conversación?
4. ¿Qué parte te parece todavía débil o sin prueba?

Tanda 2 · la forma
5. Formato: método por pasos, caso, opinión o tutorial.
6. ¿Habrá regalo o plantilla?
7. ¿Hay algo que no quieres contar (cliente, cifras, empresa)?
8. ¿Fecha prevista de publicación?

0.3 Resumen y OK. Devuelve 5 líneas: tesis · lector · origen · huecos · formato (y lo privado, si hay). Pregunta si arrancas. No sigas sin el OK.

## Paso 1 · Lo ya publicado

Con lo que indicó la configuración (biblioteca, índice o URL de la publicación). Si hay biblioteca, lee `indice.md`, `tono-observado.md` y las fichas de `articulos/` relacionadas con la tesis.
- Qué artículos enlazar y en qué sección exacta del borrador (con la frase donde iría el enlace).
- En qué serie o tema recurrente encaja, o si abre uno nuevo. Si tienes banco de ideas, qué idea cubre.
- Si repite algo ya contado: dilo y propón cómo evitarlo o aprovecharlo ("como conté en…").
- Si existe un post corto sobre la misma idea (busca también en `outputs/social/`), dilo primero: el artículo puede ser su versión larga.

Si no hay nada publicado todavía, dilo en una línea y sigue.

## Paso 2 · Cruce con tus archivos

Lee primero los archivos de "Antes de empezar". Después busca por los términos clave de la tesis en `outputs/` (incluido `outputs/social/`), en tus propios proyectos de `active-projects/` (solo los tuyos, nunca datos de clientes sin anonimizar ni permiso), en `context/transcripciones/` (solo versiones redactadas) y en las carpetas extra de la configuración. Nunca en las excluidas.

Para cada sección del borrador: casos, cifras, frases propias o aprendizajes que la refuercen, con su ruta. Si un archivo dice `Estado: pendiente de rellenar` o está vacío, no lo uses como fuente. Las citas de transcripciones van textuales y con hablante.

Si encuentras contradicciones entre el borrador y `context/`, señálalas.

Si no hay ningún archivo útil, salta este paso y apunta en "Pendiente de confirmar" las pruebas propias que le faltan al borrador.

## Paso 3 · Research externo ligero

Entre 5 y 8 fuentes como máximo, con la herramienta de búsqueda web disponible. Busca solo lo que el borrador necesita:
- Datos o benchmarks para las afirmaciones que lo piden (empieza por la respuesta a la pregunta 4).
- Verificación de las afirmaciones del borrador que citan a terceros (fechas, cifras, quién lo dijo). Si una no se sostiene, dilo y propón la versión correcta.
- El mejor argumento en contra de la tesis y cómo responderlo.
- Uno o dos ejemplos de empresas o personas reales.
- Qué se ha publicado ya sobre el tema, para diferenciarse (no para copiar).

Cada hallazgo: dato · fuente (URL) · fecha si la tiene · sección donde encaja.

Si no tienes ninguna herramienta de búsqueda web, dilo antes de empezar este paso: lista qué buscarías y por qué, y marca como `[VERIFICAR]` todas las afirmaciones externas del borrador. No completes datos de memoria.

## Paso 4 · Revisión de tono

Compara el borrador con tu guía de voz (`context/brand/`), con `tono-observado.md` si existe, con tus artículos publicados y con `.claude/rules/escritura-sin-ia.md` (esta última manda si chocan):
- Qué rasgos tuyos faltan: cómo abres, si cuentas algo propio, si admites un error, si hay un ejemplo con nombre propio, si el lector se lleva una acción para esta semana, cómo cierras, si hay regalo.
- Cada frase que cae en las listas de `escritura-sin-ia.md` (o de la skill `/anti-ai-slop`): cítala, di qué patrón es y propón cómo decirlo con palabras normales, sin reescribir el párrafo.
- Formato que delata a la IA: negrita por todas partes, emojis, rayas largas, comienzos de frase repetidos.
- Frases que suenan genéricas o a texto de IA aunque no estén en la lista.
- Erratas evidentes.

Si no hay guía ni artículos publicados, limítate a la regla anti-IA, lo genérico y las erratas.

## Paso 5 · Dossier

Guárdalo con la estructura de abajo (ruta en "Al terminar"). Enseña la ruta y un resumen de 5 líneas en el chat.

```
# Research · <tema>
> Fecha · borrador base: <ruta o "pegado"> · Estado: research

## Bases (paso 0)
Tesis · Lector · Origen · Huecos · Formato · Privado

## Lo más importante antes de seguir escribiendo
(3 puntos como máximo: duplicados, afirmaciones que corregir, la mejor prueba propia)

## Por sección del borrador
### <Sección tal como la llamó el autor>
- Enlazar a: …
- De tus archivos: … (ruta)
- Dato externo: … (fuente)
- Tono: …

## El argumento en contra y cómo responderlo
## Enlaces internos y serie
## Títulos alternativos (3) y subtítulo
## Idea de regalo o plantilla
## Pendiente de confirmar ([CONFIRMAR] / [VERIFICAR])
## Fuentes
## Prompt para seguir en otro chat
(un bloque listo para pegar: tesis, lector, voz resumida y lista de añadidos por sección)
```

## Paso 6 · Cierre

- Pregunta qué partes quiere incorporar o investigar más.
- Si quiere que escribas la versión final, hazlo con el modelo más capaz, mantén su estructura, deja marcado con `[CONFIRMAR]` todo lo que solo él puede aportar (historias, cifras propias) y pásala por el repaso anti-IA antes de entregarla.
- Si termina la versión final en otra herramienta (Notion, Google Docs) y tienes su conector, ofrece subirla allí con el dossier como subpágina. Deja el enlace en la cabecera del `.md` y avisa de cuál es la versión viva desde ese momento. Solo si lo pide.

## Al terminar

- Guarda el dossier como `outputs/content/MMAA-<tema>-research.md` (MMAA = mes y año, `<tema>` corto y con guiones; por ejemplo `1126-turnos-de-verano-research.md`), o donde indique la configuración, o en la carpeta del proyecto si es para un cliente.
- Evidencia: cifras propias solo de `context/docs/pruebas-y-casos.md`; datos externos con URL; citas de transcripciones textuales y con hablante; dudas como `[CONFIRMAR]`, `[VERIFICAR]` o `[INFERIDO]`.
- Texto publicable: el dossier es de trabajo y no necesita el repaso anti-IA, pero los títulos, el subtítulo y cualquier versión final que escribas sí.
- Al publicar el artículo, recuérdale que actualice la biblioteca: ficha en `articulos/`, fila en `indice.md` con enlaces en ambas direcciones (del nuevo a los antiguos y de los antiguos al nuevo) y las frases nuevas en `tono-observado.md`, para que la próxima vez se pueda enlazar.
- Si la carpeta es un repositorio Git, pregunta si hace commit.
- Siguiente paso: `/newsletter` para el envío que acompaña al artículo y `/content-atomizer` para sacarle posts y piezas por canal.
