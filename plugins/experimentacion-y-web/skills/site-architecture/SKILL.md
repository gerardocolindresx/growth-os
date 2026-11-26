---
name: site-architecture
description: 'Planifica la jerarquía de páginas de una web, la navegación, los patrones de URL y el enlazado interno antes de diseñar o escribir nada. Usa reglas sencillas (toda página importante a 3 clics o menos, de 4 a 7 elementos en el menú principal, ninguna página huérfana, contenido en pilares y clusters) y entrega un diagrama de jerarquía, un mapa de URLs y un plan de enlazado interno con el que un desarrollador puede construir. Úsala cuando digas "arquitectura de la web", "planifica el sitemap", "estructura de URLs", "cómo organizo el menú", "enlazado interno", "pilares y clusters", "cómo organizamos la web", "site architecture" o "URL structure". No es para evaluar cómo vende una web (usa /website-score) ni para maquetar una sola página (usa /website-wireframe).'
version: '1.0.0'
---

# Site architecture

Planifica el esqueleto de una web: qué páginas existen, cómo se anidan, cómo son las URLs, qué va en el menú y cómo se enlazan las páginas entre sí. Los buscadores y los visitantes dependen de que esto esté bien, y arreglarlo en papel es mucho más barato que después del lanzamiento.

## Antes de empezar

Lee estos archivos de `context/` si existen:

- `context/icp/`: para que las etiquetas del menú usen las palabras del comprador y dejen fuera los nombres internos.
- `context/positioning/`: los productos, casos de uso y segmentos que la web tiene que cubrir.
- `context/competitors/`: te dice si necesitas páginas de comparación y de alternativas.
- Cualquier plan de contenidos o lista de palabras clave que ya tengas (por ejemplo en `outputs/seo-aeo/` o `outputs/content/`): decide los clusters de contenido.

Si falta un archivo de contexto, dilo y ofrece la skill que lo rellena (`/icp-research`, `/positioning` o `/competitor-research`). Si el usuario quiere seguir, pídele la lista de productos y de audiencias y marca las etiquetas que hayas tenido que suponer. No inventes ese contexto.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<proyecto>/`) y su contexto. Nunca mezcles datos de un cliente con otro.

Plan primero: enseña antes un plan corto (qué páginas has encontrado o te han pedido, qué profundidad propones, qué archivo vas a crear) y espera el visto bueno.

## Cuándo usarla

- Al construir una web o un microsite nuevo.
- Al añadir un lote grande de contenido (pongamos 30 artículos o más) que necesita estructura.
- Al fusionar dos productos o dos webs en una.
- Antes de cualquier lanzamiento en el que la lista de páginas no esté por escrito.

No la uses para juzgar lo bien que vende una web que ya existe (eso es `/website-score`) ni para maquetar una sola página (eso es `/website-wireframe`).

## Lo que necesitas

- La lista de páginas que tienes o que quieres. Si hay una web en vivo, descarga su menú y su `sitemap.xml`.

## Pasos

1. **Elige la profundidad.** Plana (2 niveles) va bien para un solo producto y menos de 30 páginas. La mayoría de webs SaaS tienen entre 2 y 4 niveles. Ve a 5 o más solo si hay muchos productos o sectores. Regla: toda página importante se alcanza desde la home en 3 clics o menos. *Produce: una profundidad elegida y el motivo.*
2. **Agrupa el contenido en hubs.** Cada tema tiene una página pilar (la visión completa) y páginas satélite (los detalles). Cada satélite enlaza a su pilar y a entre 3 y 5 satélites relacionadas. *Produce: una lista de clusters.*
3. **Diseña las zonas de navegación.** Cabecera: de 4 a 7 elementos. Pie: hasta 4 columnas (producto, recursos, empresa, legal). Barras laterales de sección: de 5 a 10 elementos. Migas de pan en todas las páginas interiores. *Produce: la navegación, elemento por elemento.*
4. **Fija los patrones de URL.** Mira la tabla de abajo. Reglas: slugs legibles, sin fechas, una profundidad de URL que siga la jerarquía y un único criterio de barra final usado en todas partes. *Produce: un patrón por tipo de página.*
5. **Planifica los enlaces internos.** De 5 a 10 enlaces internos por cada 1.000 palabras. Cada página tiene al menos un enlace que apunta a ella. Varía el texto ancla. *Produce: enlaces de entrada y de salida por página.*
6. **Ponlo por escrito** en los cuatro formatos de abajo. *Produce: el entregable.*

### Patrones de URL

| Tipo de página | Patrón | Ejemplo |
|---|---|---|
| Producto | `/product/{nombre}` | `/product/analytics` |
| Precios | `/pricing` | `/pricing` |
| Caso de uso | `/use-cases/{slug}` | `/use-cases/equipos-de-finanzas` |
| Comparación | `/compare/{nosotros}-vs-{ellos}` | `/compare/acme-vs-rival` |
| Alternativa | `/alternatives/{herramienta}` | `/alternatives/rival` |
| Blog | `/blog/{slug}` | `/blog/plantillas-cold-email` |
| Recursos | `/resources/{tipo}/{slug}` | `/resources/guias/checklist-onboarding` |
| Sobre nosotros | `/about` | `/about` |

Si la web está en español, puedes traducir los segmentos (`/producto/`, `/precios`, `/casos-de-uso/`, `/comparativa/`, `/alternativas/`, `/recursos/`, `/sobre-nosotros`). Elige un idioma para las URLs y mantenlo en toda la web; si la web es multidioma, decide el patrón por idioma (por ejemplo `/es/` y `/en/`) antes de empezar.

## Cómo se ve un buen resultado

- Cualquiera encuentra los precios, la página principal de producto y una forma de hablar con ventas en un clic.
- Las etiquetas del menú son palabras que usa el comprador, contrastadas con el archivo del ICP.
- Ninguna página sin un enlace que llegue a ella, y ningún cluster sin pilar.
- Un desarrollador podría construir el mapa de URLs sin hacerte ninguna pregunta.

## Errores que evitar

- Páginas a 4 clics o más. Los visitantes y los rastreadores rara vez llegan.
- Más de 7 elementos en la cabecera. Satura al lector y rompe el menú en móvil.
- URLs con fecha como `/blog/2026/05/post`. Envejecen el contenido y se rompen cuando lo actualizas.
- Un blog plano sin pilares, que reparte la autoridad entre artículos sin relación.
- El mismo texto ancla exacto en todos los enlaces. Parece manipulación.
- Cambiar URLs en vivo sin un plan de redirecciones. Apunta cada URL antigua que necesite una 301.

## Al terminar

Guarda el plan en `outputs/website/MMAA-site-architecture.md` (o en `active-projects/<proyecto>/outputs/website/` si es para un cliente) con cuatro partes:

1. **Diagrama de jerarquía** en texto plano:

```
/
├── /product/
│   ├── /product/analytics
│   └── /product/reporting
├── /pricing
├── /use-cases/{slug}
├── /compare/acme-vs-{competidor}
├── /resources/guias/{slug}
├── /blog/{slug}
└── /about
```

2. **El mismo árbol como diagrama Mermaid**, para documentos que lo rendericen.
3. **Mapa de URLs:** una fila por página con URL, título de la página, palabra clave objetivo y estado (en vivo, nueva, redirección).
4. **Plan de enlazado interno:** para cada página, las páginas a las que enlaza y desde las que recibe enlaces, con el texto ancla.

Si ya existe un archivo actual sin fecha con la arquitectura de la web (por ejemplo `outputs/website/arquitectura.md`), propón los cambios en ese archivo en vez de crear otro.

Evidencia: las páginas en vivo y las URLs antiguas salen del menú y del `sitemap.xml` que hayas descargado, con la fecha de la descarga. Las palabras clave llevan la fuente de donde salen (tu plan de contenidos, una herramienta SEO). Las etiquetas del menú que no estén contrastadas con el ICP se marcan `[INFERIDO]`.

Las etiquetas del menú y los títulos de página son texto publicable: repásalos contra `.claude/rules/escritura-sin-ia.md` o con `/anti-ai-slop`.

Siguiente paso: maqueta las páginas clave con `/website-wireframe` y escríbelas después con `/website-copy`.
