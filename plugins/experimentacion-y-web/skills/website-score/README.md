# website-score

Puntúa una web B2B sobre 100 con nueve preguntas de product marketing. Cada nota lleva al lado una frase copiada de la página, y al final tienes una lista de arreglos ordenada por urgencia.

## Cuándo usarla
- Vas a rehacer la home y quieres saber qué secciones fallan antes de escribir nada.
- Preparas una reunión con un cliente potencial y quieres revisar su web en media hora.
- Acabas de relanzar la web y quieres comprobar si el copy nuevo se entiende.

## Ejemplo
> "Puntúa la web de Lumo (empresa ficticia) y compárala con dos competidores. Te paso las tres URLs."

La skill descarga la home, la página de precios y la de demo de cada web. Hace el test de los 5 segundos con el hero y puntúa las nueve categorías citando el texto real. Si tienes posicionamiento y mensajes en `context/`, comprueba si la web dice lo que decidiste decir.

## Qué entrega
- Un informe en `outputs/website/MMAA-website-score-<empresa>.md`.
- La nota sobre 100 con su banda y el resultado del test de 5 segundos.
- Una tabla con las nueve categorías y la cita que justifica cada nota.
- Arreglos para esta semana, este mes y este trimestre.
- Reescrituras del hero y de las dos secciones más flojas, con el antes y el después.

## Lee y alimenta
- Lee: `context/positioning/`, `context/messaging/`, `context/icp/`, `context/competitors/`.
- Antes: `/positioning` y `/messaging` si la web es tuya.
- Después: `/website-copy` para reescribir, `/ab-testing` si un arreglo es una apuesta.

## Cómo llamarla
`/website-score` o con tus palabras: "¿qué falla en nuestra home?".
