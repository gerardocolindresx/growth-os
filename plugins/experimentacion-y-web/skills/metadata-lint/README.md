# metadata-lint

Revisa las etiquetas invisibles de una página: título, descripción, canónica, Open Graph, favicons y JSON-LD. Te llevas una lista corta de fallos ordenada por gravedad, cada uno con el arreglo más pequeño posible.

## Cuándo usarla
- Compartes la landing nueva en LinkedIn y sale sin imagen y con el título de la home.
- Acabas de migrar la web a otro gestor y quieres comprobar que no se ha perdido nada antes de anunciarlo.
- Google muestra tu página de precios con un título que nadie escribió.

## Ejemplo
> "Revisa los metadatos de la página de precios de Lumo (empresa ficticia). Te paso la URL y el archivo de layout de Next.js."

La skill lee el HTML en bruto y el código que fija los metadatos, y apunta qué sistema los genera. Después pasa las siete reglas en orden, cruza título, descripción, canónica y `og:url`, y comprueba la tarjeta social en la URL real. Si tienes `context/brand/`, usa tu formato de título.

## Qué entrega
- Un informe en `outputs/website/MMAA-metadata-lint-<página>.md`.
- Fallos críticos, altos y medios, con la etiqueta y la línea exactas.
- El arreglo mínimo de cada fallo, siguiendo cómo está montado tu proyecto.
- Una lista de lo que está bien, para saber qué se ha comprobado.

## Lee y alimenta
- Lee: `context/brand/`.
- Antes: `/website-copy` si la página es nueva.
- Después: `/website-copy` si hay que cambiar títulos o descripciones.

## Cómo llamarla
`/metadata-lint` o con tus palabras: "¿por qué la previsualización en LinkedIn sale mal?".
