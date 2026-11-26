# substack-research

Prepara tu borrador de Substack antes de escribir la versión final. Te devuelve un dossier por secciones con enlaces a lo que ya publicaste, tus pruebas, datos con fuente y una revisión de tono, y tu texto queda tal como lo escribiste.

## Cuándo usarla
- Tienes el esqueleto de un artículo y te faltan datos para la parte central.
- Sospechas que ya contaste algo parecido hace meses y quieres enlazarlo.
- Has escrito la primera versión con otro chat y suena genérica.

## Ejemplo
> "Nuevo Substack. Te paso el esqueleto de un artículo sobre lo que he aprendido viendo cómo planifican los turnos las clínicas clientes de Lumo (empresa ficticia)."

Lee el borrador, te hace unas pocas preguntas sobre la tesis, el lector y lo que no quieres contar, y para hasta que confirmes el resumen. Después busca en lo que ya publicaste y en tu carpeta `context/`, hace un research web con ocho fuentes como mucho y revisa el tono contra la regla anti-IA.

## Qué entrega
- `outputs/content/MMAA-<tema>-research.md`.
- Lo más importante antes de seguir escribiendo, en tres puntos.
- Por cada sección: qué enlazar, qué prueba tuya usar y qué dato externo añadir.
- El mejor argumento en contra y cómo responderlo.
- Tres títulos, una idea de regalo y un prompt para seguir en otro chat.

## Lee y alimenta
- Lee: `context/brand/`, `context/messaging/`, `context/positioning/`, `context/expert-pov/`, `context/icp/`, `context/docs/pruebas-y-casos.md` y `context/transcripciones/` (solo versiones redactadas).
- Antes: `/tov-guidelines` y `/expert-pov`.
- Después: `/newsletter` y `/content-atomizer`.

## Cómo llamarla
`/substack-research` o con tus palabras: "enriquece este borrador antes de escribir la versión final".
