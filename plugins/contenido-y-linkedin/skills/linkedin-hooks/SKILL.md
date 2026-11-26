---
name: linkedin-hooks
description: 'Escribe ganchos para posts de LinkedIn (la primera o las dos primeras líneas) pensados para un comprador y una oferta concretos. Dos modos: una biblioteca de ganchos por tipo para tu ICP, o 10 ganchos para un post que vas a publicar y la versión final del elegido. Usa las palabras reales del comprador si hay notas de llamadas. Úsala cuando digas "escríbeme ganchos", "biblioteca de ganchos", "primera línea para este post", "cómo empiezo este post", "ideas de gancho", "ganchos para LinkedIn", "LinkedIn hooks" o "hook ideas". No escribe el post entero (usa /linkedin-expert-posts, /linkedin-personal-posts o /linkedin-carousels).'
version: '1.0.0'
---

# Ganchos de LinkedIn

Escribe las primeras líneas de los posts de LinkedIn. En LinkedIn el gancho decide el post: el lector elige en las dos líneas antes de «ver más» si sigue leyendo. Un gancho que nombra el problema del lector con sus propias palabras gana a uno ingenioso.

## Antes de empezar

Lee estos archivos de `context/`:
- `context/icp/`: quién es el comprador, sus dolores, sus objetivos y su vocabulario. Obligatorio.
- `context/positioning/` y `context/messaging/`: la oferta y cómo se cuenta. Obligatorio uno de los dos, o que el usuario te diga la oferta.
- `context/brand/`: el archivo de voz y tono. Recomendado.
- `context/docs/pruebas-y-casos.md`: única fuente de cifras y resultados propios. Recomendado.
- `context/expert-pov/` y `context/win-loss/`: puntos de vista y pruebas de apoyo. Recomendado.
- `context/transcripciones/`: llamadas con clientes. Opcional, pero las frases reales del comprador valen más que cualquier cosa que escribas.
- Resultados de `/linkedin-content-audit` en `outputs/social/linkedin/`, si existen: dicen qué tipos de gancho funcionan con esta audiencia.

Si falta `context/icp/`, pide una descripción del comprador en una línea y sus 3 a 5 dolores principales antes de escribir, y ofrece `/icp-research` para dejarlo hecho. Si falta la oferta, ofrece `/positioning` o `/messaging`. Indica en el resultado lo que faltaba.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/`, con su propio `context/` si lo tiene) y no mezcles su voz ni sus datos con los de otro.

Plan primero en modo biblioteca: antes de escribir los ganchos, enseña la tabla de tipos puntuados y los dolores que vas a usar, y espera el visto bueno. En modo post único no hace falta.

## Cuándo usarla

- Modo biblioteca: quieres una reserva de ganchos para tu ICP de la que tirar durante semanas.
- Modo post único: sabes lo que dice el post y te falta la apertura.

No escribe el post entero. Pasa el gancho elegido a `/linkedin-expert-posts`, `/linkedin-personal-posts` o `/linkedin-carousels`.

## Datos de entrada

| Dato | ¿Obligatorio? | De dónde sale |
|---|---|---|
| Quién es el comprador, sus dolores y objetivos | Obligatorio | `context/icp/` |
| La oferta | Obligatorio | `context/positioning/`, `context/messaging/` o el usuario |
| Quién publica | Obligatorio | El usuario |
| Voz | Recomendado | El archivo de voz y tono en `context/brand/` |
| Pruebas | Recomendado | `context/docs/pruebas-y-casos.md`, `context/expert-pov/`, `context/win-loss/` o el usuario |
| Notas o transcripciones de llamadas | Opcional | `context/transcripciones/` |
| Hallazgos de una auditoría | Opcional | `/linkedin-content-audit` |

## Tipos de gancho

Úsalos como formas de partida, no como plantillas para rellenar.

| Tipo | Qué hace |
|---|---|
| Espejo del dolor | Dice el problema como el comprador se lo dice a sí mismo |
| Afirmación fuerte | Plantea una postura con la que el lector puede no estar de acuerdo |
| Contracorriente | Cuestiona algo que la audiencia da por hecho |
| Cifra o resultado | Empieza con una cifra concreta y real |
| Error | Nombra un error frecuente y lo que cuesta |
| Inicio de historia | Mete al lector en un momento («El martes pasado una fundadora me dijo...») |
| Pregunta | Hace la pregunta que el lector ya se está haciendo, cuando la respuesta no es obvia |
| Promesa de lista | Promete un conjunto corto y concreto («3 cosas que reviso antes de...») |
| Antes y después | Enseña la distancia entre dónde está el lector y dónde quiere estar |
| Entre bastidores | Enseña cómo se hizo algo de verdad |

## Pasos: modo biblioteca

1. Reúne el contexto. Lee el ICP, la oferta, la voz y las notas de llamadas que haya. Resultado: 3 a 5 dolores del comprador con sus palabras, más las pruebas disponibles.
2. Puntúa los tipos de gancho. Valora cada tipo como alto, medio o bajo para este comprador y esta oferta. Resultado: una tabla corta de puntuación.
3. Escribe ganchos. Dos o tres por cada tipo alto, uno por cada tipo medio, ninguno para los bajos. Resultado: entre 20 y 40 ganchos agrupados por tipo.
4. Ordena. Elige los 5 mejores y explica en una línea por qué funciona cada uno. Resultado: la lista de los 5 mejores.

## Pasos: modo post único

1. Nombra lo único que importa. ¿Qué se lleva el lector de este post, en una línea? Resultado: la idea del post.
2. Fija la prueba y el lector. Una prueba real y el lector concreto (puesto, etapa, situación). Resultado: los dos anclajes que lleva cada gancho.
3. Escribe 10 ganchos de al menos cinco tipos distintos, de dos líneas como mucho, con el recuento de caracteres. Resultado: 10 ganchos numerados.
4. El usuario elige uno. Después escribe 3 variaciones: más corta, con más energía y con otro detalle. Resultado: el gancho final.

## Reglas de escritura

- Usa cifras concretas cuando las tengas reales (de `context/docs/pruebas-y-casos.md` o del usuario). Nunca las inventes.
- Primera frase corta: de 5 a 12 palabras.
- Apunta a una sola emoción: curiosidad, preocupación, deseo o sorpresa.
- Usa el vocabulario del comprador de `context/icp/` o de las llamadas, no la jerga del sector.
- Si el gancho es una pregunta, la respuesta no puede ser obvia.
- Nada de «enlace en comentarios» ni «enlace abajo».
- Sin emojis, sin negritas y sin hashtags, salvo que el usuario los pida.

## Cómo se ve un buen resultado

- Cada gancho solo podría haberse escrito para este comprador.
- Un lector del ICP reconocería su propio problema en la primera línea.
- La prueba del gancho es real y se puede rastrear hasta su fuente.
- El conjunto cubre varios tipos de gancho, y no diez versiones del mismo.

## Errores que evitar

- Aperturas genéricas que valen para cualquier post de cualquier sector.
- «La mayoría piensa X, pero en realidad Y» sin nada concreto dentro.
- Falsos contrastes del tipo «No va de X. Va de Y.» o «No es X, es Y».
- Tres frases cortas y paralelas seguidas.
- Cebos para comentar («¿Estás de acuerdo?», «¿Qué opinas?») o decoración con emojis.
- Historias inventadas. Si no te han dado ninguna, marca `[falta historia real]`.

## Al terminar

Modo biblioteca: guarda en `outputs/social/linkedin/MMAA-biblioteca-ganchos.md` la tabla de puntuación, los ganchos por tipo y los 5 mejores con sus razones. Si ya existe una biblioteca actual sin fecha, propón el cambio en ese archivo en vez de duplicarla.

Modo post único: devuelve en el chat los 10 ganchos, el elegido y sus 3 variaciones, listos para pasar a la skill del post.

Evidencia: cada cifra de un gancho sale de `context/docs/pruebas-y-casos.md` o la confirma el usuario; indica la fuente al lado. Si usas frases de una transcripción, van textuales y con hablante, y con los datos de clientes finales enmascarados según `.claude/rules/pii-redaction.md`. Lo que sea una suposición se marca `[INFERIDO]`.

Los ganchos son texto publicable: antes de entregarlos, repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).

Siguiente paso: lleva el gancho elegido a `/linkedin-expert-posts`, `/linkedin-personal-posts` o `/linkedin-carousels`, o usa la biblioteca dentro de `/linkedin-weekly-content`.
