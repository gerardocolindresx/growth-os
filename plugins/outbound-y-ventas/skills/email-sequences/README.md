# email-sequences

Diseña y escribe una secuencia de emails automática de principio a fin. Tú eliges el tipo (bienvenida, nurturing, conversión, lanzamiento, onboarding o reactivación) y te llevas el mapa, el texto de cada email y cuándo sale.

## Cuándo usarla
- La gente pide la prueba gratis y nadie le escribe después.
- Vas a lanzar una funcionalidad y quieres una semana de envíos preparada.
- Tienes cientos de suscriptores que llevan meses sin abrir nada.

## Ejemplo
> "Escribe la secuencia para quien empieza la prueba gratis de Lumo y todavía no ha creado su primer cuadrante de turnos."

En Lumo (empresa ficticia) esto sería una secuencia de onboarding. La skill hace siete preguntas de entrada (punto de entrada, resultado, objeciones, plazo), lee tu voz, tus mensajes y las objeciones de `context/win-loss/` y te enseña el plan. Cuando lo apruebas, escribe cada email con asunto, previsualización y una sola llamada a la acción, y lo repasa contra la lista anti-IA.

## Qué entrega
- `outputs/ventas/MMAA-secuencia-<tipo>-<tema>.md`
- Mapa de la secuencia con disparadores.
- Brief y texto completo de cada email.
- Calendario de envíos.
- Métricas a seguir y cómo segmentar.

## Lee y alimenta
- Lee: `context/icp/`, `context/messaging/`, `context/positioning/`, `context/brand/`, `context/docs/pruebas-y-casos.md`, `context/win-loss/`, `context/goals/`.
- Antes: `/messaging`, `/tov-guidelines`.
- Después: `/ab-testing`, `/newsletter`, `/goals`.

## Cómo llamarla
`/email-sequences` o con tus palabras: "monta los emails para quien se registra y no vuelve".
