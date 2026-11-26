# follow-up-emails

Escribe el email que mandas después de una llamada de ventas. Te llevas un borrador con lo que se habló, quién hace qué y para cuándo, listo para revisar y enviar.

## Cuándo usarla
- Acabas una llamada de descubrimiento y quieres dejar por escrito los próximos pasos esa misma tarde.
- Has hecho una demo a tres personas de la misma empresa y necesitas un resumen con los materiales.
- Mandas una propuesta y quieres que el email recoja precio, plazos y lo que esperas del cliente.

## Ejemplo
> "Escribe el follow-up de la llamada de ayer con la directora de operaciones de una cadena de clínicas dentales. Somos Lumo (empresa ficticia), un SaaS de gestión de turnos para clínicas. Tono cercano, longitud estándar."

La skill busca el análisis de la llamada en `outputs/ventas/` o la transcripción en `context/transcripciones/`, y lee tu messaging y tu voz. Te confirma escenario, tono y longitud, y redacta el email con apertura, tareas de cada parte, resumen y cierre. Antes de entregarlo lo repasa contra la regla de escritura sin IA.

## Qué entrega
- Un archivo en `outputs/ventas/MMAA-follow-up-<empresa>.md`.
- Asunto y email completo, sin negritas ni títulos dentro.
- Notas de personalización con la frase de la llamada en la que se basa cada cosa.
- Adjuntos sugeridos y el mejor momento para enviarlo.

## Lee y alimenta
- Lee: `context/messaging/`, `context/brand/`, `context/positioning/`, `context/docs/pruebas-y-casos.md` y la transcripción en `context/transcripciones/`.
- Antes: `/call-analysis`.
- Después: `/powerful-framework` y `/multithread-outreach`.

## Cómo llamarla
`/follow-up-emails` o con tus palabras: "escríbeme el email de seguimiento de la llamada de hoy".
