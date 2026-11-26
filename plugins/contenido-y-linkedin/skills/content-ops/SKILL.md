---
name: content-ops
description: 'Convierte una estrategia de contenido en un sistema que un equipo puede ejecutar: series recurrentes, calendario entre canales, briefs de cada pieza, flujo de producción con responsables y una lista de revisión antes de publicar. Úsala cuando digas "calendario de contenido", "operativa de contenido", "flujo de producción de contenido", "briefs de contenido", "proceso editorial", "aterriza la estrategia", "convierte esto en un calendario", "content calendar" o "content operations". Lee el resultado de /content-strategy. No es para escribir las piezas (usa /thought-leadership o /newsletter) ni para auditar lo que ya existe (usa /content-audit).'
version: '1.0.0'
---

# Operativa de contenido

Una estrategia dice qué publicar. Esta skill decide quién lo hace, cuándo, a partir de qué brief y quién lo revisa antes de que salga. El resultado es un calendario, una plantilla de brief, un flujo de producción y una lista de revisión, a la medida del equipo que tienes de verdad.

## Antes de empezar

Lee estos archivos si existen. Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/` y su `context/`) y no mezcles nada con otro cliente ni con tu marca.

- `outputs/content/*-estrategia-contenido.md` (o la estrategia vigente sin fecha, si la hay): clústeres, mezcla del embudo, canales, objetivos de volumen. Imprescindible.
- `context/brand/`: reglas de voz, que se convierten en criterios de revisión.
- `context/messaging/`: afirmaciones aprobadas y pruebas, contra las que revisa quien revisa.
- `context/docs/pruebas-y-casos.md`: la única fuente de cifras y casos propios que pueden aparecer en las piezas.

Pide al usuario:

- Equipo: quién participa y cuántas horas a la semana tiene cada persona.
- Herramientas: dónde van a vivir el calendario y el flujo (Notion, Airtable, una hoja de cálculo, una herramienta de proyectos).
- Quién da el visto bueno final y si algo necesita revisión legal o de cumplimiento.

Si no hay archivo de estrategia, para y propón `/content-strategy`. Si solo tienes clústeres y canales, sigue y señala lo que falta. Si faltan las reglas de voz o los mensajes, ofrece `/tov-guidelines` o `/messaging`; no inventes ese contexto.

Plan primero: enseña un plan corto (qué has entendido de la estrategia y del equipo, qué pasos vas a seguir y qué archivo vas a crear) y espera el visto bueno antes de montar el calendario.

## Cuándo usarla

Úsala cuando ya hay estrategia y el equipo está listo para producir, cuando la producción es irregular o cuando las piezas se atascan una y otra vez en revisión.

No la uses para construir la estrategia (pasa antes `/content-strategy`), para escribir las piezas ni para auditar lo que ya existe (`/content-audit`).

## Pasos

1. Diseña las series. Da a cada clúster de una a tres series recurrentes con un arco claro: una serie de problemas, una de cómo funciona, una de casos, una de opinión. Cada entrega se apoya en la anterior. Resultado: lista de series con clúster, etapa del embudo, cadencia y los cuatro primeros títulos.
2. Planifica la cascada. Para el formato ancla, mapea qué piezas más pequeñas salen de él, en qué canal y en qué orden. Un patrón típico: pieza ancla el día 1, dos posts de LinkedIn esa semana, una mención en la newsletter la siguiente. Resultado: mapa de cascada.
3. Monta el calendario. Reparte de 8 a 12 semanas entre canales. Mantén un colchón de dos semanas de piezas terminadas y un hueco libre a la semana para temas de actualidad. Resultado: tabla de calendario con fecha, canal, serie, título, etapa del embudo, responsable y estado.
4. Escribe la plantilla de brief. Cada pieza parte de un brief: el problema del ICP al que responde, la única idea que el lector debe llevarse, la etapa del embudo, la prueba o ejemplo que se va a usar (con su fuente), la llamada a la acción, el formato y la extensión, el responsable y la fecha de entrega. Resultado: una plantilla y los briefs rellenos de las dos primeras semanas.
5. Define el flujo. Etapas: idea, con brief, en redacción, en revisión, aprobada, programada, publicada, resultados revisados. Cada etapa tiene responsable y una regla de salida clara (por ejemplo, "revisión" termina cuando quien revisa da el visto bueno contra la lista). Resultado: tabla de etapas.
6. Ajusta los roles al equipo. Una sola persona: escribe y revisa ella misma, con un tiempo de espera antes de publicar y el diseño resuelto con plantillas o ayuda de IA. Equipo pequeño: separa quien escribe de quien revisa. Equipo más grande: añade una persona de edición y otra de diseño. Resultado: tabla de roles con horas a la semana.
7. Escribe la lista de revisión. Lo que se comprueba en cada pieza antes de que salga (ver abajo). Resultado: una lista que quien revisa pasa por cada pieza.
8. Fija la revisión de resultados. Una mirada mensual a qué ha funcionado por serie y por formato, con reglas: una serie que supera claramente la media del canal gana huecos; una que se queda por debajo dos meses seguidos se corta o se cambia. Resultado: el orden del día de la revisión y esas reglas.

## La lista de revisión

- Responde al problema del ICP que nombra el brief.
- Defiende una sola idea, dicha pronto.
- Cada afirmación, cifra y referencia a un cliente tiene fuente. Las que faltan se marcan `[FALTA FUENTE]` y la pieza no sale hasta que se completan. Las cifras propias solo salen de `context/docs/pruebas-y-casos.md`.
- Encaja con las reglas de voz de `context/brand/` y con las afirmaciones aprobadas de `context/messaging/`.
- Tiene una sola llamada a la acción que encaja con la etapa del embudo.
- Suena a persona: palabras normales, frases cortas, sin aperturas de relleno ni jerga. Pasa el repaso de `.claude/rules/escritura-sin-ia.md` (o la skill `/anti-ai-slop`): sin negritas de adorno, sin emojis, sin rayas largas, sin «no es X, es Y» ni las demás estructuras de esa lista.
- Los nombres, emails o datos personales de clientes finales están enmascarados (`.claude/rules/pii-redaction.md`), salvo permiso explícito para nombrarlos.
- Tiene la revisión legal o de cumplimiento donde haga falta.

## Cómo es un buen resultado

- El calendario es realista para las horas que se han dicho y tiene colchón.
- Cada entrada del calendario se puede rastrear hasta una serie y un clúster de la estrategia.
- Los briefs son tan cortos que se rellenan en cinco minutos y tan concretos que dos personas escribirían piezas parecidas.
- Nada sale sin pasar la lista.

## Errores que evitar

- Calendarios sin colchón. Una semana de baja y todo se retrasa.
- Revisar a ojo. Usa la lista para que el feedback sea coherente.
- Demasiadas etapas para una sola persona. Júntalas.
- Tratar el calendario como algo fijo. La revisión mensual existe para cambiarlo.

## Estructura del resultado

Plan de series, mapa de cascada, calendario, plantilla de brief con los primeros briefs rellenos, etapas del flujo, roles, lista de revisión y reglas de revisión de resultados.

## Al terminar

- Guarda el resultado como `outputs/content/MMAA-operativa-contenido.md` (MMAA = mes y año, por ejemplo `1126-operativa-contenido.md`), o en la carpeta del proyecto si es para un cliente. Si ya existe un calendario vigente sin fecha, propón los cambios sobre ese archivo en vez de duplicarlo.
- Evidencia: los briefs citan la fuente de cada prueba o ejemplo; lo que sea suposición va marcado `[INFERIDO]`.
- Los títulos y textos de ejemplo del calendario que vayan a publicarse tal cual pasan el repaso anti-IA antes de entregarse.
- Siguiente paso: escribe las piezas con `/thought-leadership` para lo largo, `/newsletter` para la newsletter y `/content-atomizer` para sacar las piezas pequeñas de la cascada.
