# ab-testing

Diseña un test A/B antes de lanzarlo: hipótesis, muestra, duración y métrica de éxito decididas por adelantado. Te llevas un plan fechado y una entrada para tu registro de experimentos.

## Cuándo usarla
- Tienes tres ideas para la página de precios y quieres saber cuál probar primero.
- Vas a cambiar el titular de la home y necesitas saber cuántas visitas hacen falta para fiarte del resultado.
- Un test lleva una semana y alguien quiere pararlo porque "ya va ganando".

## Ejemplo
> "En Lumo (empresa ficticia) queremos quitar el campo de teléfono del formulario de demo. Te paso la conversión y las visitas del último mes. Diseña el test."

La skill lee tus objetivos y tu marca en `context/` y escribe la hipótesis con la forma fija. Con la conversión y el tráfico calcula cuántas visitas necesita cada variante y cuántos días dura el test. Si salen más de dos meses, te avisa de que con ese tráfico el test no sale a cuenta.

## Qué entrega
- Un plan en `outputs/experimentos/MMAA-ab-test-<nombre>.md`.
- La hipótesis y la puntuación ICE de cada idea.
- Tamaño de muestra por variante, duración y fecha de fin.
- Métrica principal, secundarias y de control.
- Una plantilla para apuntar el resultado y lo aprendido.

## Lee y alimenta
- Lee: `context/goals/`, `context/brand/`, `context/icp/`.
- Antes: `/website-score` para encontrar qué merece un test, `/goals` para fijar la métrica.
- Después: `/website-copy` si el ganador cambia la página.

## Cómo llamarla
`/ab-testing` o con tus palabras: "quiero testear este titular, ¿cuánta muestra necesito?".
