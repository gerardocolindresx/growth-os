# aeo-strategy

Te dice qué publicar para que ChatGPT, Perplexity y Google nombren tu empresa cuando un comprador pregunta por tu categoría. Sales con una cola de artículos para 90 días y una forma de revisar cada mes si te citan.

## Cuándo usarla
- Tu blog tiene posts sueltos y nadie sabe qué pregunta de compra responde cada uno.
- Preguntas a ChatGPT por tu categoría, salen tres competidores y tu empresa no aparece.
- Tienes que presentar el plan de contenidos del trimestre a dirección y defender cada pieza.

## Ejemplo
> "Haz la estrategia AEO de Lumo (empresa ficticia), un software de turnos para clínicas. Queremos salir cuando un gerente de clínica pregunta a ChatGPT cómo organizar los turnos del personal. Podemos publicar dos artículos a la semana."

La skill lee tu ICP, tu posicionamiento y tus competidores en `context/` y te enseña un plan antes de empezar. Agrupa los dolores de los gerentes en clústeres de preguntas, elige entre 30 y 50 consultas para seguir y las lanza en ChatGPT, Perplexity y Google para ver a quién citan hoy. Con los huecos que encuentra monta la cola y la reparte en tres meses.

## Qué entrega
- `outputs/seo-aeo/MMAA-aeo-strategy.md`, por ejemplo `1126-aeo-strategy.md`.
- Clústeres de consultas ligados a dolores reales del comprador.
- Un set de consultas con la foto de quién sale citado hoy en cada motor, con la respuesta copiada y la fecha.
- La cola de artículos con título, consulta principal y la marca crear o actualizar.
- Calendario de 90 días y plantilla para el control mensual.

## Lee y alimenta
- Lee: `context/icp/`, `context/positioning/`, `context/competitors/`, `context/win-loss/`, `context/goals/`.
- Antes: `/icp-research`, `/positioning`, `/competitor-research`.
- Después: `/aeo-content`, `/schema-markup`.

## Cómo llamarla
`/aeo-strategy` o con tus palabras: "quiero que ChatGPT nos cite, ¿qué publicamos?".
