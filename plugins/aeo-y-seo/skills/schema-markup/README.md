# schema-markup

Genera el código JSON-LD que explica a Google y a los asistentes de IA qué es tu página: quién la publica, qué producto describe y qué preguntas responde. Te lo da listo para pegar, con los huecos señalados y una lista para validarlo.

## Cuándo usarla
- Vas a publicar un artículo nuevo y quieres que salga con sus datos estructurados.
- Una auditoría dice que tus páginas de precios no tienen schema.
- Acabas de lanzar un piloto de páginas por integración y todas necesitan el mismo patrón.

## Ejemplo
> "Añade el schema a la página de precios de Lumo (empresa ficticia), un software de turnos para clínicas. Te paso la URL."

Clasifica la página y elige los tipos que le tocan, en este caso SoftwareApplication con sus planes, FAQPage y BreadcrumbList. Saca cada valor de lo que se ve en la página y de `context/company/`; si falta un precio o un logo, lo señala sin inventarlo. Junta todo en un solo bloque y te da los pasos para validarlo.

## Qué entrega
- `outputs/seo-aeo/MMAA-schema-<pagina>.md`, por ejemplo `1126-schema-precios.md`.
- Los tipos de schema detectados para la página.
- Los valores obligatorios rellenos y los que faltan, con quién tiene que añadirlos.
- Un bloque JSON-LD con `@graph`, listo para el `<head>`.
- La lista de validación con la prueba de resultados enriquecidos de Google y el validador de Schema.org.

## Lee y alimenta
- Lee: `context/company/`, `context/brand/`, `context/messaging/`, `context/positioning/`.
- Antes: `/aeo-content` o `/programmatic-seo`.
- Después: valida y revisa el resultado en el control mensual de `/aeo-strategy`.

## Cómo llamarla
`/schema-markup` o con tus palabras: "ponle datos estructurados a esta página".
