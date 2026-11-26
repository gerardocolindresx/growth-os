# brand-kit

Mira tu web o unas capturas y apunta los colores, tipografías, espaciados y reglas del logo en un archivo DESIGN.md. Las piezas que hagas después leen los valores exactos de ahí y dejan de inventarse el azul.

## Cuándo usarla
- Cada landing o presentación que sale del equipo tiene un tono de azul distinto.
- Vas a pedir carruseles de LinkedIn a una IA y quieres que use tus colores reales.
- La guía de marca vive en un PDF de 40 páginas que nadie abre.

## Ejemplo
> "Saca el kit de marca de Lumo. Te paso capturas de la home, precios y la página de producto, y la URL para que leas el CSS."

Con Lumo (empresa ficticia), la skill te propone primero un plan y confirma si quieres aplicar la marca tal como está. Luego analiza las capturas, contrasta los valores con el CSS y da a cada token una nota de confianza de 0 a 5. Lo que no puede confirmar lo marca como pendiente de verificar en lugar de rellenarlo a ojo.

## Qué entrega
- `context/brand/MMAA-brand-kit.md`, con la opción de pasarlo a `context/brand/DESIGN.md`.
- Un bloque YAML con colores, tipografía, espaciado, radios y logo.
- Un texto corto por apartado que explica para qué sirve cada valor.
- Una lista de qué hacer y qué no con límites medibles (acento en un 10 % de la pantalla, dos pesos de fuente como mucho).
- Comprobación de contraste WCAG AA y huecos marcados.

## Lee y alimenta
- Lee: `context/company/`, `context/brand/`.
- Antes: `/company-context`, `/tov-guidelines`.
- Después: `/positioning` y cualquier skill que produzca piezas visuales.

## Cómo llamarla
`/brand-kit` o con tus palabras: "saca los colores y tipografías de nuestra web".
