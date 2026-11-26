---
name: positioning-map
description: 'Lee de una vez el mensaje público de todos tus competidores junto al tuyo y mapea cómo se presenta cada uno: la categoría que reclama, a quién se dirige, el valor con el que abre y las pruebas en las que se apoya. Enseña dónde se amontonan todos en las mismas afirmaciones y qué ángulos creíbles nadie ocupa, y si tú podrías sostenerlos. Úsala al preparar el posicionamiento o un lanzamiento, cuando un competidor se mueve o cuando necesitas ver todo el campo a la vez. Disparadores: "mapa competitivo", "¿cómo se posicionan los competidores?", "¿dónde podemos diferenciarnos?", "todos suenan igual", "mapa de posicionamiento", "posicionamiento frente a la competencia", "competitive positioning", "map the competitive landscape". No es para investigar a fondo un solo competidor (usa /competitor-research) ni para fijar tu posicionamiento (usa /positioning).'
version: '1.0.0'
---

# Positioning map

## Antes de empezar

Lee:
- `context/competitors/`: el set de competidores que importa y lo que ya sabes de cada uno.
- `context/positioning/`: tu posicionamiento actual, para situarte en el mapa.
- `context/icp/`: qué le importa a tu comprador, para juzgar qué ángulos son relevantes.
- `context/docs/pruebas-y-casos.md`: para decidir si puedes sostener un ángulo libre.

Si falta `context/competitors/`, pide la lista de competidores o ofrece `/competitor-research`. Si falta `context/positioning/`, ofrece `/positioning` (o haz el mapa sin ti y dilo en el informe). Si falta `context/docs/pruebas-y-casos.md`, avisa de que ningún ángulo libre podrá marcarse como oportunidad respaldada. No inventes ese contexto.

Para leer las páginas de los competidores, usa un conector de búsqueda web o de scraping si lo tienes; si no, pide las URLs y el texto.

Es una tarea de varios pasos: enseña primero un plan corto (qué competidores, qué páginas de cada uno y qué archivo vas a crear) y espera el visto bueno.

## Qué hace

Lee el posicionamiento público de tus competidores y el tuyo y pone todo el campo lado a lado. Para cada jugador recoge la categoría que reclama, la audiencia a la que apunta, el valor con el que abre y las pruebas en las que se apoya. Después enseña dos cosas: dónde está el campo saturado (afirmaciones que hacen muchos y donde no vas a destacar) y qué ángulos creíbles no está usando nadie.

Mirar a un competidor cada vez esconde el patrón. Verlos juntos es lo que te dice dónde hay hueco.

## Por qué conviene hacerlo de una pasada

Leer el campo con honestidad exige tener a la vista el mensaje completo de muchos competidores y comparar entre todos. Con la home, las páginas de producto y el lenguaje de categoría de cada rival, más las tuyas, en la misma pasada, aparecen tanto la saturación como los huecos.

Si el material no cabe de una vez: resume el posicionamiento de cada competidor en un perfil corto y estándar, de uno en uno, y luego carga los perfiles juntos para la pasada de comparación. Los perfiles ocupan mucho menos que las páginas completas.

## Material que hay que reunir

- Home, páginas de producto y páginas de categoría o de «por qué nosotros» de cada competidor.
- Sus páginas de precios, si son públicas.
- El copy de sus lanzamientos o anuncios recientes.
- El lenguaje de categoría de analistas o webs de reseñas (G2, resúmenes de Gartner).
- Tus páginas equivalentes.

## Proceso

1. Confirma el set de competidores y si quieres incluir tu posicionamiento (casi siempre sí: enseña dónde te solapas con el campo).
2. Para cada jugador, monta un perfil de posicionamiento: categoría que reclama, audiencia objetivo, valor principal, sus tres afirmaciones principales, pruebas que usa y tono.
3. Pon los perfiles lado a lado. Identifica las afirmaciones y ángulos que comparten varios (el terreno saturado).
4. Identifica los ángulos creíbles que no usa nadie y apunta, para cada uno, si tu producto y tus pruebas podrían sostenerlo. Un ángulo libre que no puedes respaldar no es una oportunidad.
5. Redacta el mapa.

## Formato de salida

- **Resumen**: jugadores analizados, las afirmaciones saturadas y los ángulos libres más prometedores.
- **Perfiles de posicionamiento**: un perfil compacto por competidor y uno tuyo.
- **Terreno saturado**: las afirmaciones y ángulos que comparten varios, con quién hace cada una.
- **Ángulos libres**: posiciones creíbles que no ocupa nadie, cada una con una nota sobre si tu producto y tus pruebas pueden sostenerla.
- **Qué significa para ti**: dónde estás ahora y las dos o tres direcciones que el mapa sugiere probar.

## El listón de evidencia

Cada perfil y cada afirmación sobre un competidor cita la página o la fuente de donde sale (URL y fecha de consulta) y reproduce su lenguaje literal donde importa. No describas el posicionamiento de un competidor de memoria ni por suposición, solo con lo que está en sus páginas; si deduces algo, márcalo `[INFERIDO]`. Marca un ángulo libre como oportunidad solo después de comprobar que puedes sostenerlo con `context/docs/pruebas-y-casos.md`; si no, etiquétalo «libre pero sin respaldo».

## Al terminar

- Guarda el mapa como `outputs/product-marketing/MMAA-mapa-posicionamiento.md` (ej. `1126-mapa-posicionamiento.md`), o en `active-projects/<proyecto>/` si es para un cliente. Un cliente, una carpeta.
- Si encuentras datos nuevos de un competidor que ya tiene ficha en `context/competitors/`, propón el cambio en esa ficha en vez de duplicarla.
- Siguiente paso: `/positioning` para decidir tu posicionamiento con el mapa delante, o `/positioning-angles` si lo que buscas son ángulos para una campaña.
