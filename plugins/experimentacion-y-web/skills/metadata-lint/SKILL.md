---
name: metadata-lint
description: 'Revisa las etiquetas del head de una página leyendo su HTML o su código: título, meta descripción, URL canónica, robots, Open Graph y tarjetas de Twitter, favicons y JSON-LD. Después enumera lo que falla por orden de gravedad con el arreglo más pequeño para cada cosa. Úsala antes de publicar una página nueva o cuando digas "revisa las meta etiquetas", "arregla las etiquetas OG", "la previsualización en LinkedIn sale mal", "revisa la canónica", "comprueba el JSON-LD", "auditoría de metadatos", "check our meta tags" o "lint my page metadata". No es para decidir qué dice el copy (usa /website-copy) ni para una revisión de marketing de la página (usa /website-score).'
version: '1.0.0'
---

# Metadata lint

Lee las etiquetas del head de una página e informa de lo que está mal, primero lo más grave, con el arreglo mínimo para cada cosa. No hacen falta scripts ni herramientas de pago: compruebas el HTML o el código directamente. El resultado es un informe corto; nunca una reescritura de la web.

## Antes de empezar

Necesitas una URL en vivo, un archivo HTML o el código de la página (un export `metadata` de Next.js, un archivo de layout, el frontmatter de Astro, un `<head>` escrito a mano). Una página por ejecución; repite para más.

Lee `context/brand/` si existe: el nombre de la marca y el formato de título que debería usar la web. Si no está definido, dilo y ofrece `/brand-kit`; mientras tanto, propón un formato y márcalo `[INFERIDO]`.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<proyecto>/`) y su contexto. Nunca mezcles datos de un cliente con otro.

Si solo tienes una URL, descarga el HTML en bruto (el código fuente, sin renderizar) para ver las etiquetas reales.

Plan primero: si vas a revisar varias páginas o una web entera, enseña antes la lista de páginas y el archivo que vas a crear, y espera el visto bueno.

## Cuándo usarla

- Antes de publicar una página nueva o después de una migración de la web.
- Cuando un enlace compartido en LinkedIn o Slack sale con el título equivocado o sin imagen.
- Cuando las páginas salen en los buscadores con títulos raros, o no salen.

No la uses para decidir qué debería decir el copy (eso es `/website-copy`) ni para una revisión completa de marketing de la página (eso es `/website-score`).

## Pasos

1. **Consigue el head.** Descarga el HTML o abre los archivos que fijan los metadatos. Apunta qué sistema los genera, para que los arreglos sigan el patrón del proyecto. *Produce: la lista completa de etiquetas del head.*
2. **Revisa cada grupo de reglas de abajo, en orden.** Apunta cada fallo con la línea o la etiqueta donde aparece. *Produce: una lista de hallazgos.*
3. **Cruza las cuatro que tienen que coincidir:** título, descripción, canónica y `og:url`. Compara exactamente el protocolo, el subdominio y la barra final. *Produce: coincidencia o discrepancia.*
4. **Comprueba la previsualización en la URL real**, nunca en localhost, con el Post Inspector de LinkedIn o un validador de tarjetas parecido si puedes. *Produce: aprobado o suspenso con una captura o una nota.*
5. **Escribe el arreglo mínimo** para cada hallazgo, limitado a los metadatos. *Produce: el informe.*

### Las reglas, de más a menos grave

1. **Duplicados y corrección (crítico).** Una sola fuente de metadatos por página. Sin etiquetas `title`, `description`, `canonical` o `robots` duplicadas. Valores estables, nunca aleatorios. El texto dinámico va escapado. Cada página tiene un título y una descripción por defecto.
2. **Título y descripción (alto).** Cada página tiene título, con un formato coherente como `{Página} | {Marca}`, de unos 50 a 60 caracteres. Las páginas que se comparten tienen una descripción en texto plano de unos 150 a 160 caracteres.
3. **Canónica e indexación (alto).** La canónica apunta a la URL preferida. `noindex` solo en páginas privadas, duplicadas o de staging, y staging debería tenerlo. Robots coincide con lo que de verdad quieres que se indexe.
4. **Tarjetas sociales (alto).** Título, descripción e imagen de Open Graph en cada página que se comparte. Las imágenes usan URLs absolutas, idealmente de 1200 por 630. `og:url` coincide con la canónica. `og:type` es `website` o `article`. `twitter:card` es `summary_large_image` por defecto.
5. **Iconos (medio).** Un favicon que funciona, un `apple-touch-icon`, un manifest válido si se referencia y un `theme-color` elegido a propósito.
6. **Datos estructurados (medio).** JSON-LD solo donde coincide con lo que muestra la página, válido y nunca con valoraciones, reseñas o precios inventados. El JSON-LD inyectado por JavaScript no aparece en el HTML en bruto; revisa esas páginas con la prueba de resultados enriquecidos de Google.
7. **Idioma y alternativas (bajo).** `<html lang>` está puesto (en una web en español, `lang="es"` o `lang="es-ES"`). `hreflang` solo para páginas que existen, y cada idioma enlaza de vuelta a los demás.

## Cómo se ve un buen resultado

- Cada hallazgo crítico o alto nombra la etiqueta exacta y el arreglo exacto.
- El arreglo sigue la configuración que ya tiene el proyecto y no toca nada más.
- También se enumeran las comprobaciones que están bien, para que quien lo lea sepa qué se ha verificado.

## Errores que evitar

- Probar la tarjeta social en localhost, donde ninguna plataforma puede llegar.
- Pasar por alto una discrepancia por una barra final o por `www`.
- Añadir schema para cosas que la página no muestra.
- Rehacer la maquetación o cambiar de librería SEO mientras arreglas una etiqueta.
- Leer el texto renderizado de la página en vez del HTML en bruto y no ver las etiquetas.

## Arreglos habituales

```html
<!-- Imagen relativa: hazla absoluta -->
<meta property="og:image" content="https://ejemplo.com/og.png" />

<!-- La canónica y og:url no coinciden en la barra final: déjalas idénticas -->
<link rel="canonical" href="https://ejemplo.com/precios" />
<meta property="og:url" content="https://ejemplo.com/precios" />

<!-- Página de staging sin etiqueta robots -->
<meta name="robots" content="noindex,nofollow" />
```

## Al terminar

Guarda el informe en `outputs/website/MMAA-metadata-lint-<página>.md` (o en `active-projects/<proyecto>/outputs/website/` si es para un cliente):

```
# Metadata lint: <página o URL>

## Crítico (arreglar antes de publicar)
- [Duplicados] <title> se fija en layout.tsx:12 y en page.tsx:8. Arreglo: deja uno.
## Alto (arreglar en este ciclo)
- [Social] og:image es relativa, "/og.png". Arreglo: usa la URL absoluta.
## Medio (backlog)
- ...
## Revisado y correcto
- Formato de título coherente. La canónica coincide con og:url.
```

Evidencia: cada hallazgo cita la etiqueta tal como aparece y el archivo y la línea, o la URL, de donde sale. Lo que no hayas podido comprobar (por ejemplo, una tarjeta social que no has validado en la URL real) se marca como no verificado.

Si propones títulos o descripciones nuevos, son texto publicable: repásalos contra `.claude/rules/escritura-sin-ia.md` o con `/anti-ai-slop`.

Siguiente paso: si el título o la descripción necesitan otras palabras, pásalos a `/website-copy`; si la página tiene datos estructurados que faltan, genera o revisa el JSON-LD con `/schema-markup` (plugin aeo-y-seo).
