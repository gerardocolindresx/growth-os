# message-consistency-check

Lee tu web, tus decks, tus emails y tus anuncios juntos y te dice dónde cada uno cuenta una historia distinta. Sales con una lista de desajustes ordenada por lo que más se ve y la edición exacta para los primeros.

## Cuándo usarla
- Has cambiado el posicionamiento hace dos meses y sospechas que media web sigue con el discurso anterior.
- Entras en un equipo nuevo y quieres ver qué hay publicado antes de tocar nada.
- Ventas abre con un dolor y la home con otro, y nadie lo ha puesto en la misma mesa.

## Ejemplo
> "Compara la home, la página de precios, el deck de ventas y la secuencia de bienvenida de Lumo y dime dónde no decimos lo mismo."

Lumo (empresa ficticia) es un SaaS de gestión de turnos para clínicas en España. La skill toma el mensaje aprobado de `context/messaging/` como referencia y apunta, para cada pieza, la categoría, el valor principal, la audiencia y las pruebas que usa. Luego compara pieza contra pieza y te enseña primero el plan con las superficies que va a leer.

## Qué entrega
- Un informe en `outputs/product-marketing/MMAA-consistencia-mensaje.md`.
- Un resumen con la referencia usada y el número de desajustes por gravedad.
- Una tabla que cita la frase exacta de cada superficie cuando no coinciden.
- Los arreglos prioritarios, con la frase nueva propuesta.
- Una lista de diferencias menores para limpiar más adelante.

## Lee y alimenta
- Lee: `context/messaging/`, `context/positioning/`, `context/icp/`.
- Antes: `/positioning` y `/messaging`.
- Después: `/claim-check`.

## Cómo llamarla
`/message-consistency-check` o con tus palabras: "¿la web y el deck cuentan lo mismo?".
