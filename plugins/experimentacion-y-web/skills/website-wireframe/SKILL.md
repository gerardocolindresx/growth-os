---
name: website-wireframe
description: 'Convierte el posicionamiento y los mensajes en el wireframe de una página: las secciones en orden, qué tiene que demostrar cada una, dónde va el copy, dónde están los CTA y cómo se apila en móvil. Entrega una especificación sección a sección y una maqueta sencilla en HTML o React a partir de la cual un diseñador o un desarrollador puede construir. Úsala cuando digas "hazme un wireframe", "estructura de la landing", "qué secciones lleva la home", "orden de bloques de la página", "maqueta de la página de demo", "monta una landing", "wireframe" o "landing page structure". No es para el texto final (usa /website-copy) ni para el mapa de páginas de toda la web (usa /site-architecture).'
version: '1.0.0'
---

# Website wireframe

Convierte lo que la empresa quiere decir en la estructura de una página: qué secciones, en qué orden, cada una respondiendo a la siguiente pregunta del visitante. El wireframe decide en qué espacio tiene que caber el copy, así que va antes que las palabras.

## Antes de empezar

Lee estos archivos de `context/`:

- Obligatorios: `context/icp/` (para quién es la página), `context/positioning/` y `context/messaging/` (qué decir).
- Si existen: `context/docs/pruebas-y-casos.md` (logos, citas, cifras y casos que puedes usar), `context/competitors/` (páginas de la competencia) y `context/brand/` (tus tokens de marca en `DESIGN.md`).

Si faltan el posicionamiento o los mensajes, dilo y ofrece `/positioning` o `/messaging`. Si el usuario quiere seguir, pídele una propuesta de valor en una línea y los tres beneficios principales, y avisa de que la estructura se apoya en un mensaje provisional. Si falta el ICP, ofrece `/icp-research`. Si no hay `DESIGN.md`, ofrece `/brand-kit`. No inventes ese contexto.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<proyecto>/`) y su contexto. Nunca mezcles datos de un cliente con otro.

Plan primero: enseña antes un plan corto (el objetivo de la página, la lista de preguntas del visitante, las secciones que propones y los archivos que vas a crear) y espera el visto bueno antes de construir la maqueta.

## Cuándo usarla

- Una home nueva, una página de producto, una landing de campaña, una página de precios o una de reservar demo.
- Un rediseño, después de que `/website-score` haya mostrado qué secciones flojean.

No la uses para las palabras finales (eso es `/website-copy`), para la lista de páginas de toda la web (eso es `/site-architecture`) ni para una identidad de marca.

## Lo que necesitas

- El propósito de la página: home, producto, campaña, precios o reservar demo, y la única acción que quieres que haga el visitante.
- Para quién es la página y qué decir, del contexto de arriba.

## Pasos

1. **Fija el objetivo.** Un CTA principal por página y, como mucho, uno secundario. *Produce: el CTA y la acción que cuenta como éxito.*
2. **Ordena las preguntas del visitante** tal como las va a hacer: qué es esto, es para mí, qué problema resuelve, cómo funciona, por qué creerte, cuánto cuesta o qué riesgo tiene, qué hago ahora. *Produce: una lista de preguntas.*
3. **Elige páginas de referencia.** Mira entre 4 y 8 páginas en vivo del mismo tipo y para la misma audiencia. Una galería de landings (por ejemplo a1.gallery) va bien si la tienes a mano; si no, busca en la web o usa las páginas de la competencia. Toma el orden de las secciones y la colocación de las pruebas como pistas; nunca copies el copy ni la maquetación entera. *Produce: una lista corta de referencias con lo que cada una hace bien.*
4. **Elige las secciones** que responden a esas preguntas. La secuencia habitual: hero, barra de logos, problema, cómo funciona, beneficios o funcionalidades, pruebas, objeciones o preguntas frecuentes, CTA final. Quita cualquier sección que no responda a una pregunta. *Produce: la secuencia de bloques.*
5. **Especifica cada sección:** su trabajo, las zonas de copy (titular, subtítulo, cuerpo, texto del CTA), el visual (pantalla del producto, diagrama, foto, ninguno) y la prueba que lleva. *Produce: un bloque de especificación por sección.*
6. **Planifica el móvil.** Di cómo se apila cada sección, qué se oculta o se acorta y dónde se repite el CTA. *Produce: notas para móvil.*
7. **Construye la maqueta** en HTML con Tailwind, en React o con cajas en markdown, lo que use el equipo del usuario. Cajas grises y etiquetas de hueco como `[Titular, menos de 100 caracteres]`. *Produce: un archivo que un diseñador o un desarrollador puede abrir.*

### Páginas de reservar demo

Comprueba primero que pedir una demo es lo correcto: si el producto se puede probar por cuenta propia, ofrece esa opción a los visitantes con poca intención. Si la demo es lo correcto, el formulario es el hero, la cabecera lleva solo el logo sin menú y nada en la página saca al visitante de la reserva.

## Cómo se ve un buen resultado

- Cada sección responde a una pregunta del visitante, y el orden sigue el orden en que las haría.
- Un CTA principal, repetido en los puntos que tienen sentido, sin competir nunca con una segunda petición.
- Las pruebas están cerca de las afirmaciones que respaldan y cerca del CTA.
- Las zonas de copy llevan límites de longitud: titulares de menos de 100 caracteres y subtítulos de menos de 150.
- Los valores visuales salen de tus tokens de marca en `context/brand/` si los tienes, sin colores ni tipografías inventados.

## Errores que evitar

- Empezar por una plantilla y rellenarla en vez de empezar por las preguntas del visitante.
- Tres rejillas de funcionalidades seguidas con iconos genéricos. Enseña el producto.
- Dejar las pruebas al final del todo, donde nadie llega.
- Lorem ipsum. Los huecos deben decir qué va ahí y cuánto puede ocupar.
- Copiar tal cual la estructura de una web de referencia. Tu mensaje decide el orden.

## Al terminar

Guarda la especificación en `outputs/website/MMAA-wireframe-<página>.md` (o en `active-projects/<proyecto>/outputs/website/` si es para un cliente), con la maqueta al lado como `.html` o `.jsx` si la has construido:

```
# Wireframe: <página>
Objetivo: <CTA principal>    Audiencia: <ICP>    Referencias: <lista>

## 1. Hero
Trabajo: ...    Zonas de copy: H1 [<100 caracteres], subtítulo [<150 caracteres], CTA "..."
Visual: ...    Prueba: ...    Móvil: ...
## 2. ...
```

Evidencia: cada prueba que coloques en una sección (logo, cita, cifra, caso) sale de `context/docs/pruebas-y-casos.md` o lleva su fuente; si todavía no existe, ponla como hueco `[prueba pendiente]`. Las referencias llevan su URL. Lo que sea una suposición se marca `[INFERIDO]`.

Si escribes algún texto de muestra en la maqueta que pueda acabar publicado, repásalo contra `.claude/rules/escritura-sin-ia.md` o con `/anti-ai-slop`.

Siguiente paso: escribe las palabras con `/website-copy` (o con `/direct-response-copy` si es una landing de campaña) y testea la sección con más riesgo con `/ab-testing`.
