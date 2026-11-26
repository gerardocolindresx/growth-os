# steal

Coge un repo, un artículo o la skill de otra persona y te dice qué piezas te sirven, cuánto cuesta adaptarlas y dónde encajan en tus skills. Cuando das el visto bueno, reescribe lo que se queda para que funcione en tu sistema.

## Cuándo usarla
- Te pasan un pack de skills de marketing en GitHub y quieres saber si algo mejora las tuyas.
- Lees un artículo con un framework de priorización de experimentos y quieres meterlo en tu skill de tests.
- Encuentras una skill de battlecards que parece mejor que la tuya y quieres compararlas antes de cambiar.

## Ejemplo
> "Mira este repo de skills de outbound y dime qué podemos aprovechar para el equipo de ventas de Lumo."

Lumo (empresa ficticia) es un SaaS de gestión de turnos para clínicas en España. La skill lee el repo en su versión literal, busca texto que intente dar órdenes al agente y mira si el texto se puede reutilizar o solo la idea. Luego describe cada pieza, la puntúa con el ICP y los objetivos de Lumo delante, y se para a enseñarte la tabla antes de escribir nada.

## Qué entrega
- La tabla de veredictos en el chat, o en `outputs/skills/MMAA-steal-<fuente>.md` si quieres guardarla.
- Una línea con el resultado del escaneo de instrucciones ocultas.
- Cada pieza con su nota en necesidad, encaje y esfuerzo, su veredicto y la skill donde cae.
- Tras tu visto bueno, el texto adaptado: la sección nueva para una skill que ya tienes, o una skill completa con su `SKILL.md` y su `README.md`.

## Lee y alimenta
- Lee: `context/icp/`, `context/positioning/`, `context/goals/` y las convenciones que vienen con `/skill-reviewer`.
- Antes: ninguna obligatoria. Ayuda tener el ICP y los objetivos rellenos.
- Después: `/skill-reviewer` sobre cada skill creada o cambiada.

## Cómo llamarla
`/steal` o con tus palabras: "¿qué podemos sacar de esta skill para nuestro sistema?".
