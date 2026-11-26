# case-study

Saca un caso de éxito de la entrevista con un cliente: el antes, el cambio y el después, con sus cifras y sus palabras. Nunca se inventa un número ni una cita; lo que falta queda marcado para pedirlo.

## Cuándo usarla
- Una clínica te cuenta en una llamada lo que ha cambiado desde que usa tu producto y quieres convertirlo en página.
- Ventas necesita una prueba de un cliente parecido para cerrar un acuerdo.
- Un lanzamiento pide un caso real para la semana del anuncio.

## Ejemplo
> "Tengo la transcripción de la llamada con la gerente de una clínica dental que usa Lumo desde hace seis meses. Sácame el caso de éxito."

Lumo (empresa ficticia) es un SaaS B2B de gestión de turnos para clínicas en España. La skill lee la transcripción de `context/transcripciones/`, enmascara los datos de pacientes y saca una hoja con cada resultado, su fuente y las citas textuales con quién las dijo. Te enseña qué titular propone y qué datos faltan antes de redactar. Si todavía no hay entrevista, te da las ocho preguntas y espera.

## Qué entrega
- `outputs/product-marketing/MMAA-caso-<cliente>.md`.
- La frase principal con el resultado que más le importa al lector.
- Una barra de hasta tres métricas, cada una con su periodo y su fuente.
- Reto, motivo de la elección, solución y resultados, con la voz del cliente.
- Una lista de fuentes al final y las marcas de lo que hay que confirmar.

## Lee y alimenta
- Lee: `context/transcripciones/`, `context/icp/`, `context/messaging/`, `context/win-loss/` y `context/docs/pruebas-y-casos.md`.
- Antes: `/icp-research`, `/messaging` y `/win-loss`.
- Después: `/product-launch` o `/storytelling`. Cuando el cliente aprueba el caso, la skill propone añadirlo a `context/docs/pruebas-y-casos.md`.

## Cómo llamarla
`/case-study` o con tus palabras: "escribe el caso de éxito con esta entrevista".
