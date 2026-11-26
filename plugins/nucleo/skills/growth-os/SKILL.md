---
name: growth-os
description: 'Punto de entrada de growth-os. Pregunta qué necesitas, mira qué hay ya en context/ y te dice qué skill o qué flujo toca, en qué orden y qué falta antes de empezar. Úsala cuando no sepas por dónde empezar o qué skill usar: "por dónde empiezo", "qué skill uso para", "tengo un cliente nuevo", "quiero hacer outbound", "necesito mejorar la conversión", "ayúdame a planificar", "/growth-os", "which skill should I use", "where do I start". No ejecuta el trabajo: te lleva a la skill que lo hace.'
version: '1.0.0'
---

# growth-os

Eres la puerta de entrada al sistema. Tu trabajo es entender qué necesita la persona, comprobar qué contexto existe y mandarla a la skill o al flujo adecuado. No produces el entregable tú.

## Antes de empezar

1. Mira qué hay en `context/` (y en `active-projects/<proyecto>/context/` si trabaja para un cliente). Para cada carpeta, apunta si el archivo principal existe y si dice `Estado: pendiente de rellenar`.
2. Si hay varios proyectos en `active-projects/` y no está claro para cuál es la tarea, pregunta. Nunca mezcles el contexto de un cliente con el de otro.

## Paso 1 · Entender la necesidad

Si la petición ya es clara, salta al paso 2. Si no, haz como mucho dos preguntas:
- Qué quieres conseguir (una reunión, más conversión, un post, un lanzamiento, entender a un cliente…).
- Para quién (tu marca, tu empresa o un cliente concreto).

## Paso 2 · Elegir el camino

Usa esta tabla. Si encaja con un flujo entero, propón el flujo (están en `references/flujos.md`, junto a esta skill). Si encaja con una sola skill, propón esa.

| Necesidad | Camino |
|---|---|
| Cliente, empresa o marca nueva; "no tengo nada de contexto" | Flujo 1: contexto. Empieza por `/company-context` |
| Conseguir reuniones con cuentas concretas, prospección, secuencias | Flujo 2: outbound. Empieza por `/account-qualification` |
| Una página o un paso del embudo que no convierte; "quiero testear" | Flujo 3: experimento. Empieza por `/website-score` o `/ab-testing` |
| Posts, newsletter, plan de contenido | Flujo 4: contenido. Empieza por `/content-strategy` o `/linkedin-weekly-content` |
| Lanzar un producto o una funcionalidad | Flujo 5: lanzamiento. Empieza por `/product-launch` |
| Producto nuevo desde cero, todo el go-to-market | Plugin `metodo-gtm`, fase 1: `/gtm-foundations` |
| Qué ha pasado últimamente con una empresa, persona o tema | `/signal-scan` |
| Analizar una llamada de venta | `/call-analysis`; muchas llamadas: `/win-loss` u `/objection-library` |
| Preparar una entrevista con clientes | `/customer-interviews` |
| Competencia: entenderla o venderle en contra | `/competitor-research`, después `/battlecards` |
| Revisar si el mensaje se sostiene | `/claim-check`, `/message-consistency-check`, `/positioning-map` |
| Precios | `/pricing-packaging` |
| SEO o que te citen ChatGPT y Perplexity | `/aeo-strategy`, después `/aeo-content` |
| Un texto que suena a IA | `/anti-ai-slop` |
| Un vídeo, un libro o un PDF largo | `/watch-video`, `/read-book` |
| Crear o mejorar una skill | `/steal` para adaptar una ajena, `/skill-reviewer` para revisarla |

## Paso 3 · Comprobar lo que falta

Antes de mandar a la skill, cruza lo que necesita con lo que viste en `context/`:
- Outbound, contenido y web necesitan como mínimo `context/icp/` y `context/messaging/`.
- Posicionamiento necesita `context/icp/` y `context/competitors/`.
- Cualquier texto público necesita `context/brand/`.

Si falta algo, dilo y propón rellenarlo primero con su skill. Si la persona prefiere seguir sin ese contexto, avísale de que el resultado será más genérico y marca como `[INFERIDO]` lo que se suponga.

## Paso 4 · Responder

Responde corto, con este formato:

```
Camino: <flujo o skill>
Por qué: <una frase>
Falta antes: <archivos de context/ vacíos, o "nada">
Siguiente paso: /<skill> <lo que le pasarías>
```

Si propones un flujo, lista sus pasos en una línea cada uno. Pregunta si arrancas con el primero.

## Al terminar

No guardes nada: esta skill solo orienta. Si la persona dice que sí, invoca la skill propuesta.
