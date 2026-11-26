# site-architecture

Planifica el esqueleto de tu web antes de diseñarla: qué páginas hay, cómo se anidan, cómo son las URLs y cómo se enlazan entre sí. Te llevas un árbol de páginas, un mapa de URLs y un plan de enlaces que un desarrollador puede montar sin preguntarte nada.

## Cuándo usarla
- Vas a publicar 40 artículos de blog y quieres agruparlos en pilares antes de escribirlos.
- Tu empresa tiene dos productos con dos webs y vais a juntarlas en una.
- El menú de tu web tiene diez elementos y nadie encuentra la página de precios.

## Ejemplo
> "Planifica la arquitectura de la web nueva de Lumo (empresa ficticia). Tenemos producto, precios, tres casos de uso por tipo de clínica y un blog que va a crecer."

La skill lee tu ICP, tu posicionamiento y tus competidores en `context/`. Si ya hay web, descarga su menú y su sitemap. Después elige la profundidad, agrupa el contenido en pilares y satélites, propone el menú con las palabras de tus compradores y fija un patrón de URL para cada tipo de página.

## Qué entrega
- Un plan en `outputs/website/MMAA-site-architecture.md`.
- El árbol de páginas en texto plano y en Mermaid.
- Un mapa de URLs con título, palabra clave y estado de cada página.
- Un plan de enlazado interno página a página, con el texto ancla.
- La lista de redirecciones 301 si cambian URLs que ya están en vivo.

## Lee y alimenta
- Lee: `context/icp/`, `context/positioning/`, `context/competitors/`.
- Antes: `/positioning`, y una estrategia de contenidos o de AEO si vas a publicar mucho contenido.
- Después: `/website-wireframe` para las páginas clave, `/website-copy` para los textos.

## Cómo llamarla
`/site-architecture` o con tus palabras: "¿cómo organizo las páginas de la web?".
