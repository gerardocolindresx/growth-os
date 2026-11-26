# direct-response-copy

Escribe el copy de una landing de campaña o de una página de venta: una oferta concreta, un público que llega de un anuncio o un email y una sola acción que pedir. Te llevas la página entera, de 5 a 10 titulares, variantes de CTA y la lista de pruebas que te faltan.

Para la home, la página de producto o la de precios usa `/website-copy`. Esta skill trabaja con páginas que viven lo que dura una campaña y empujan a actuar en esa visita.

## Cuándo usarla
- Lanzas un webinar y necesitas la página de inscripción para la semana que viene.
- Vas a meter dinero en anuncios y quieres una landing pensada para ese tráfico.
- Tienes una oferta con plazas limitadas y quieres la página de venta con sus objeciones resueltas.

## Ejemplo
> "Escribe la landing de Lumo (empresa ficticia) para la campaña de prueba gratis de 30 días. El tráfico viene de anuncios en LinkedIn dirigidos a gerentes de clínicas dentales."

La skill lee tu ICP, tus mensajes, tu voz y tus casos en `context/` y te pregunta solo lo que falte: objeciones, garantías, precio. Te enseña primero el brief con el ángulo principal y, cuando lo apruebas, escribe la página sección a sección, del hero al CTA final. Las cifras que no estén en tu archivo de pruebas quedan como hueco `[X]`.

## Qué entrega
- Un archivo en `outputs/website/MMAA-landing-<campaña>.md`.
- El brief de estrategia: audiencia, oferta, ángulo y objeciones.
- Entre 5 y 10 opciones de titular y de 3 a 5 textos de botón.
- El copy completo en ocho secciones, con notas para móvil.
- La lista de testimonios y datos que tienes que conseguir.

## Lee y alimenta
- Lee: `context/icp/`, `context/positioning/`, `context/messaging/`, `context/brand/`, `context/docs/pruebas-y-casos.md`, `context/win-loss/`, `context/competitors/`.
- Antes: `/messaging`, `/tov-guidelines`, `/positioning-angles` para elegir el ángulo.
- Después: `/ab-testing` para el titular, `/metadata-lint` antes de publicar.

## Cómo llamarla
`/direct-response-copy` o con tus palabras: "escríbeme la landing de esta campaña".
