---
name: brand-kit
description: 'Saca la identidad visual de una empresa o marca personal a partir de capturas de pantalla (lo mejor) o de su web (alternativa) y escribe un archivo de marca DESIGN.md: tokens legibles por máquina para colores, tipografía, espaciado, radio de esquinas y uso del logo, con un texto breve que explica cómo y cuándo usar cada uno y una lista de qué hacer y qué no. Cualquier página, presentación, carrusel o anuncio posterior lee los tokens en lugar de adivinar. Úsala cuando digas "saca nuestra marca", "kit de marca", "guía de marca", "colores y tipografías de", "identidad visual", "tokens de diseño", "brand kit", "design tokens" o "DESIGN.md". No es para el tono de voz (usa /tov-guidelines) ni para los mensajes (usa /messaging).'
version: '1.0.0'
---

# Kit de marca

Convierte el aspecto de una marca en un archivo del que se pueda fiar el resto del trabajo. Los tokens de arriba son la fuente de verdad: cuando una página posterior necesita el color principal, lee aquí el valor hexadecimal en lugar de aproximarlo a partir de una descripción. El texto de debajo explica por qué existe cada decisión y cómo usarla.

## Antes de empezar

- Lee estos archivos si existen:
  - `context/company/`: nombre, qué vende y la URL de la web.
  - `context/brand/`: si ya hay un `DESIGN.md` o una guía de marca, decide con el usuario si esta ejecución lo actualiza o lo completa.
- Si falta `context/company/`, dilo y ofrece `/company-context`; para esta skill basta con el nombre y una fuente visual, así que puedes seguir si el usuario te los da. Nunca inventes ese contexto.
- Si trabajas para un cliente, todo lo que lees y escribes va en `active-projects/<cliente>/context/` en lugar de `context/`. Cada cliente tiene su propio `DESIGN.md`; no mezcles tokens entre marcas.
- Plan primero: antes de capturar nada, enseña un plan corto (qué fuente visual vas a usar, cuál es el trabajo según el punto «Decide primero el trabajo», qué archivo vas a crear) y espera el visto bueno.

## Cuándo usarla

- Al montar la carpeta `context/`, antes de cualquier pieza visual.
- Cuando el equipo no para de sacar páginas, presentaciones o anuncios que no parecen de la marca.
- Cuando la guía de marca existe como un PDF que nadie abre y la quieres en un formato que las herramientas de IA puedan leer.

No la uses para la voz (`/tov-guidelines`), para los mensajes (`/messaging`) ni para diseñar una identidad nueva desde cero, salvo que sea justo lo que te han pedido.

## Entradas

**Obligatorias:** una fuente visual y el nombre de la empresa o marca. La fuente visual es una de estas:
- de 3 a 5 capturas de pantalla: home, sobre nosotros, precios, una página de producto. Es lo que da más fidelidad.
- la URL de la web, de la que sacas tú las capturas si puedes.
- un PDF de marca.

**Opcionales:** la URL junto a las capturas (para leer del CSS los hexadecimales y los nombres de fuente exactos), un archivo de Figma, archivos del logo, una guía de marca existente.

**Decide primero el trabajo:** aplicar la marca tal como es (lo más habitual), rellenar solo las piezas que faltan, o crear una identidad nueva (solo si te lo piden).

**Rutas.** Escribe en `context/brand/MMAA-brand-kit.md`. Si la marca necesita un `DESIGN.md` fijo que lean otras skills, propón copiar el resultado a `context/brand/DESIGN.md` (ver «Al terminar»).

**Herramientas.** Tu propia visión sobre las capturas hace casi todo el trabajo. La lectura de páginas o un conector de rastreo web permiten leer el CSS para sacar valores exactos. Si tienes una herramienta de navegador, puedes sacar capturas a partir de una URL; si no, pídeselas al usuario.

## Pasos

1. **Captura.** Consigue las capturas, incluidas páginas donde se vean iconos, ilustraciones y fotos en su contexto, no solo el logo.
2. **Analiza.** Colores (principal, secundario, acento, fondo, texto), tipografías y tamaños, ritmo de espaciado, radio de esquinas, botones y tarjetas, estilo de imágenes.
3. **Contrasta** con el CSS si tienes la URL. Cuando el CSS y la captura no coinciden, manda la captura.
4. **Puntúa la confianza** de 0 a 5 en cada token y anota de dónde sale.
5. **Escribe los tokens.** Un bloque YAML al principio del archivo:
   - `colors`: como mínimo un `primary`, y además secondary, accent, background, surface, text, muted. Valores hexadecimales.
   - `typography`: familias de fuente para títulos y cuerpo, pesos y una escala de tamaños.
   - `spacing`: una unidad base y una escala.
   - `rounded`: valores de radio de esquinas.
   - `logo`: qué archivo usar sobre fondo claro y sobre fondo oscuro, tamaño mínimo y espacio de respeto.
   - Haz referencia a otros tokens como `{colors.primary}` en lugar de repetir el hexadecimal.
6. **Escribe las secciones de texto,** en este orden:
   - visión general y sensación
   - uso del logo
   - colores, con para qué sirve cada uno
   - tipografía
   - maquetación y espaciado
   - formas
   - imágenes
   - qué hacer y qué no
7. **Haz cuantitativo el «qué hacer y qué no».** Color de acento en no más de un 10 % de la pantalla, aproximadamente. No más de dos pesos de fuente por pantalla. Una sola acción principal por pantalla. Nombra el elemento distintivo de la marca y limítalo a un uso por superficie.
8. **Revisa el archivo.**
   - cada referencia `{token}` se resuelve
   - existe un color principal
   - los pares de texto y fondo cumplen el contraste WCAG AA
   - cada token de color se usa en algún sitio
9. **Marca los huecos** como `[NECESITA VERIFICACIÓN]` con tu mejor estimación.

## Cómo se ve un buen resultado

- Cada hexadecimal se ha visto en una captura o en el CSS. Nada está adivinado.
- Los nombres de fuente están confirmados, o descritos por su forma con los candidatos probables señalados.
- Las reglas del logo solo describen archivos que existen.
- Un diseñador, o una IA que monta una landing, podría hacer una página fiel a la marca solo con este archivo.
- El «qué hacer y qué no» es específico de esta marca, no consejos genéricos de diseño.

## Errores que evitar

- Inventar un set de iconos o un estilo de ilustración que la marca no tiene. «No hay set de iconos» es un hallazgo válido.
- Aproximar colores a partir de una descripción («un rojo cálido») en lugar de extraer el valor.
- Describir la marca con adjetivos y sin tokens.
- Dejar que el elemento distintivo se cuele en todas las secciones.

## Cadena sugerida

Paso 7: `/company-context` → `/icp-research` → `/competitor-research` → `/win-loss` → `/expert-pov` → `/tov-guidelines` → **brand-kit** → `/positioning` → `/messaging` → `/funnel-strategy` → `/goals`.

## Al terminar

- Guarda `context/brand/MMAA-brand-kit.md` (o en `active-projects/<cliente>/context/brand/` si es un cliente). Si ya existe `context/brand/DESIGN.md` u otro archivo actual sin fecha de marca, propón el cambio en ese archivo en lugar de crear un duplicado y espera confirmación. Si no existe, ofrece crear `context/brand/DESIGN.md` a partir de este resultado.
- Evidencia: cada token lleva su origen (captura, CSS, PDF) y su confianza de 0 a 5. Lo estimado se marca `[NECESITA VERIFICACIÓN]` o `[INFERIDO]`; nada se da por visto sin haberlo visto.
- Si el archivo incluye ejemplos de texto (titulares de muestra, pies de foto), repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).
- Siguiente paso: `/positioning`, o directamente cualquier skill de piezas visuales, que ya puede leer los tokens.
