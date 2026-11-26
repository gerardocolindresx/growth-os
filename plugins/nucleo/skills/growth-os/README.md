# growth-os

La puerta de entrada. Le cuentas qué necesitas, mira qué contexto tienes ya y te dice qué skill o qué flujo usar, en qué orden y qué falta antes de empezar.

## Cuándo usarla
- Acabas de instalar growth-os y no sabes por cuál de las 82 skills empezar.
- Entra un cliente nuevo y quieres saber qué pasos seguir antes de producir nada.
- Tienes un objetivo ("más reuniones con clínicas grandes") y no sabes qué skill lo resuelve.

## Ejemplo
> "Quiero conseguir reuniones con directores de clínicas privadas para Lumo. ¿Por dónde empiezo?"

Con Lumo (empresa ficticia), la skill mira `context/` y ve que hay ICP pero falta `context/messaging/`. Te propone el flujo de outbound y te avisa de que antes conviene pasar `/messaging`, para que los mensajes por rol salgan de un sitio fijo.

## Qué entrega
- Una respuesta corta en la conversación, sin archivos.
- El camino propuesto: flujo completo o una sola skill.
- Lo que falta en `context/` antes de empezar.
- El primer comando que lanzarías.

## Lee y alimenta
- Lee: todo `context/`, solo para ver qué existe.
- Antes: nada. Es lo primero.
- Después: la skill que proponga.

## Cómo llamarla
`/growth-os` o con tus palabras: "qué skill uso para preparar una llamada de venta".
