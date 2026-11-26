# call-analysis

Lee la transcripción de una llamada de ventas y la ordena con el framework POWERFUL. Te llevas los próximos pasos, lo que sabes y lo que te falta de ese deal, con cada punto respaldado por una frase textual de la llamada.

## Cuándo usarla
- Sales de una llamada de descubrimiento y quieres saber si el deal tiene recorrido antes de mandar una propuesta.
- Revisas la grabación de alguien del equipo para preparar una sesión de coaching.
- Tienes una segunda llamada mañana y quieres saber qué preguntas se quedaron sin hacer.

## Ejemplo
> "Analiza la llamada del martes con el gerente de un grupo de fisioterapia de Valencia. Vendemos Lumo (empresa ficticia), software de turnos para clínicas. La transcripción está en context/transcripciones/."

La skill comprueba quién habla en cada turno, enmascara los datos de pacientes y contactos, y lee tu ICP y tus competidores. Te confirma qué llamada va a analizar y saca las ocho dimensiones de POWERFUL con su cita y su hablante. Si una dimensión no tiene ninguna frase que la sostenga, la deja vacía y la apunta como pregunta para la próxima llamada.

## Qué entrega
- Un archivo en `outputs/ventas/MMAA-analisis-llamada-<empresa>.md`.
- Próximos pasos con responsable, plazo y prioridad.
- Hallazgos por dimensión con citas textuales.
- Valoración de la oportunidad, riesgos y de 3 a 5 recomendaciones.
- Lista de huecos y preguntas para la siguiente conversación.

## Lee y alimenta
- Lee: `context/transcripciones/`, `context/icp/`, `context/competitors/`, `context/positioning/` y `context/messaging/`.
- Antes: `/icp-research` y `/competitor-research`, si aún no tienes esos archivos.
- Después: `/follow-up-emails`, `/powerful-framework` y `/objection-library`.

## Cómo llamarla
`/call-analysis` o con tus palabras: "analiza la llamada de ayer y dime qué nos falta saber".
