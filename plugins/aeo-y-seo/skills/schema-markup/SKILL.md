---
name: schema-markup
description: 'Genera schema en JSON-LD listo para pegar en una página o en un lote de páginas (Organization, Article, Product, FAQPage, HowTo, SoftwareApplication, Review, Person, Event, LocalBusiness, BreadcrumbList), combina varios tipos en un solo @graph, señala los valores obligatorios que faltan y da una lista de validación. Úsala cuando digas "schema de esta página", "datos estructurados", "añade schema", "JSON-LD", "resultados enriquecidos", "audita el schema", "schema markup" o "structured data". No es para una auditoría SEO técnica completa ni para páginas cuyo texto aún no está escrito (usa /aeo-content antes).'
version: '1.0.0'
---

# Schema markup

Escribe el JSON-LD que les dice a los buscadores y a los asistentes de IA qué es una página: quién la publica, qué producto describe, qué preguntas responde. El resultado es un bloque de código listo para pegar, una lista de huecos y una lista de validación.

Se usa cuando el contenido de la página ya existe. Decide qué escribir con `/aeo-strategy`, escríbelo con `/aeo-content` y luego dale estructura aquí.

## Antes de empezar

Lee estos archivos de `context/`. Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/`): el `@id` de la Organization y los perfiles sociales son de ese cliente y de nadie más.

| Qué necesitas | Dónde está | Si falta |
|---|---|---|
| La página (URL, HTML o texto final) | El usuario | Obligatoria. |
| Nombre de la empresa, URL, logo, perfiles sociales | `context/company/` y `context/brand/` (DESIGN.md para el logo) | Pregunta; nunca te inventes URL de perfiles. Ofrece `/company-context` o `/brand-kit`. |
| Nombres y bios de autores | `context/brand/`, `context/messaging/` (bio) o la propia página | Usa la Organization como autor y dilo. |
| Nombres de producto, precios, planes | `context/positioning/` o la página de precios | Deja el precio fuera y señálalo. |

Plan primero: si es un lote de páginas o una auditoría, enseña antes la lista de páginas con los tipos detectados y espera el visto bueno. Para una sola página puedes ir directo.

## Cuándo usarla

- Una página está a punto de publicarse (nueva o actualizada) y necesita datos estructurados.
- Una auditoría ha encontrado páginas sin schema o con errores.
- Un lote de páginas con plantilla de `/programmatic-seo` necesita un mismo patrón de schema.

**No es para:** páginas cuyo texto aún no está escrito, ni para una auditoría de rastreo, velocidad e indexación.

## Pasos

1. **Clasifica la página.** Empareja la página con un tipo de schema:

   | Página | Tipo de schema |
   |---|---|
   | Home, «sobre nosotros» | `Organization` (+ `WebSite`) |
   | Post del blog, guía | `Article` o `BlogPosting` (+ `HowTo` si son pasos reales) |
   | Página de FAQ o sección de FAQ | `FAQPage` |
   | Página de producto o de precios | `SoftwareApplication` o `Product` con `Offer` |
   | Página comparativa | `Article`, más un `SoftwareApplication` por cada producto comparado |
   | Bio de autor | `Person` |
   | Webinar, evento | `Event` |
   | Oficina local o zona de servicio | `LocalBusiness` |
   | Todas las páginas | `BreadcrumbList` |

   *Produce:* la lista de tipos de la página.

2. **Comprueba los valores obligatorios.** Saca cada valor de la página visible. Requisitos clave:
   - `Organization`: `name`, `url`; añade `logo`, `sameAs`.
   - `Article`: `headline`, `image`, `datePublished`, `author`; añade `dateModified`.
   - `Product` / `SoftwareApplication`: `name`, `offers` con `price` y `priceCurrency`.
   - `FAQPage`: `mainEntity`, una lista de elementos `Question`, cada uno con su `acceptedAnswer`.
   - `HowTo`: `name` y `step`, cada paso con `name` y `text`.
   - `Event`: `name`, `startDate`, `location`.

   Si un valor obligatorio no está en la página, no lo inventes. Señálalo como hueco de contenido para quien lleve la página.
   *Produce:* una lista de valores rellenos y huecos.

3. **Combina con `@graph`.** Cuando una página tiene varios tipos, ponlos en un solo `@graph` con referencias `@id` entre ellos, en lugar de varios bloques de script separados:

   ```json
   {
     "@context": "https://schema.org",
     "@graph": [
       { "@type": "Organization", "@id": "https://example.com/#org", "name": "Example", "url": "https://example.com" },
       { "@type": "Person", "@id": "https://example.com/#author", "name": "Jane Doe" },
       { "@type": "Article", "headline": "...", "author": { "@id": "https://example.com/#author" }, "publisher": { "@id": "https://example.com/#org" } },
       { "@type": "BreadcrumbList", "itemListElement": [] }
     ]
   }
   ```

   *Produce:* el borrador del marcado.

4. **Entrega el bloque.** Un solo `<script type="application/ld+json">` para el `<head>` de la página. Siempre JSON-LD, nunca microdatos ni RDFa.
   *Produce:* código listo para pegar.

5. **Valida.** Dale al usuario esta lista:
   - Pasa la URL por la prueba de resultados enriquecidos de Google (Rich Results Test) y por el validador de Schema.org; cero errores.
   - Revisa a ojo cada valor contra la página visible. Todo lo que esté en el schema tiene que estar en la página.
   - Si el schema se inyecta con JavaScript, prueba la URL en vivo, porque muchas herramientas de lectura no lo ven.
   - Mira los informes de mejoras de Search Console una o dos semanas después de publicar.

   *Produce:* la lista de validación.

## Cómo se ve un buen resultado

- Un `@graph` por página, con `@id` coherentes en todo el sitio (el mismo id de Organization en todas partes).
- Cada valor coincide con lo que ve un visitante.
- Los huecos se señalan, no se rellenan con suposiciones.
- `dateModified` se actualiza cuando se actualiza la página, lo que ayuda a que los motores de IA la traten como vigente.

## Errores que evitar

- Reseñas, valoraciones o precios en el schema que no se muestran en la página. Es el disparador clásico de una acción manual.
- Un `aggregateRating` construido sobre una o dos reseñas.
- Enlaces `sameAs` a perfiles sociales que no existen.
- Esperar un resultado enriquecido de cada tipo. Google ha recortado los resultados enriquecidos de FAQ y HowTo, así que trata esos tipos como claridad para las máquinas, sin dar por hecho un resultado visual.
- Varios bloques de script separados que describen la misma Organization de forma distinta.

## Al terminar

Guarda en `outputs/seo-aeo/MMAA-schema-<slug-de-la-pagina>.md` (ej. `1126-schema-precios.md`):
1. Página y tipos detectados.
2. Valores obligatorios: rellenos, o hueco con quién tiene que arreglarlo.
3. El bloque JSON-LD.
4. Lista de validación.

Evidencia: cada valor del schema sale de la página visible o de `context/`; lo que no esté se marca como hueco, nunca se inventa. Si algún valor es una suposición (por ejemplo, el autor), márcalo `[INFERIDO]` en la lista de huecos. Las cifras propias (valoraciones, número de clientes) salen solo de `context/docs/pruebas-y-casos.md` y además tienen que verse en la página.

El JSON-LD copia el texto que ya está en la página; no reescribas ese texto aquí. Si detectas que el texto de la página necesita cambios, señálalo y sugiere `/aeo-content`.

Siguiente paso: valida con la lista y, si es un lote de `/programmatic-seo`, aplica el mismo patrón a las páginas del piloto.
