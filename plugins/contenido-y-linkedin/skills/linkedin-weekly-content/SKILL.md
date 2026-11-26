---
name: linkedin-weekly-content
description: 'Planifica y redacta una semana de posts de LinkedIn en dos paradas: primero un plan (de 3 a 5 posts entre personales, de experto y carruseles, cada uno unido a un dolor del comprador y a tu punto de vista, con ganchos) y después los borradores completos con tu voz y un calendario de publicación. Lee tu ICP y tu punto de vista, usa las otras skills de LinkedIn para ganchos y borradores y nunca publica nada. Úsala cuando digas "planifica mi semana en LinkedIn", "posts de la semana", "plan de contenido de LinkedIn", "dame temas para esta semana", "escribe la semana", "calendario de LinkedIn", "plan my LinkedIn week" o "weekly LinkedIn". No es para un solo post (usa /linkedin-expert-posts, /linkedin-personal-posts o /linkedin-carousels) ni para la estrategia de contenido de varios meses (usa /content-strategy).'
version: '1.0.0'
---

# Contenido semanal de LinkedIn

Planifica los posts de LinkedIn de la semana que viene y después escríbelos. Prepararlo todo una vez por semana en lugar de crear cada día da mejores posts, y el hábito aguanta las semanas con mucho trabajo.

La skill se para dos veces para que decida el usuario: después del plan y después de los borradores. No se publica ni se envía nada.

## Antes de empezar

Lee estos archivos de `context/`:
- `context/icp/`: quién es el comprador, sus dolores y objetivos. Obligatorio.
- `context/expert-pov/`: el punto de vista del autor y sus pruebas. Obligatorio.
- `context/brand/`: el archivo de voz y tono. Obligatorio.
- `context/positioning/` y `context/messaging/`: posicionamiento, oferta y llamadas a la acción. Recomendado.
- `context/goals/`: objetivos (leads, llamadas, seguidores). Recomendado.
- `context/docs/pruebas-y-casos.md`: única fuente de cifras y resultados propios. Recomendado.
- `context/brand/DESIGN.md`: colores y fuentes, para los carruseles. Opcional.
- `outputs/social/linkedin/`: auditorías de `/linkedin-content-audit`, bibliotecas de ganchos y semanas anteriores, si existen, para no repetir temas ni creencias.

Si falta `context/icp/` o `context/expert-pov/`, pide al usuario el comprador en una línea y tres cosas que cree sobre su sector que sus colegas discutirían. Trabaja con eso, lista lo que faltaba al principio del plan y ofrece `/icp-research` y `/expert-pov` para dejarlo hecho. Si falta la voz, ofrece `/tov-guidelines`.

Pide también el material de la semana: notas de llamadas, logros, cosas que ha construido, preguntas que le han hecho los clientes. Las historias y los momentos solo salen de ahí.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/`, con su propio `context/` si lo tiene) y no mezcles su voz ni sus datos con los de otro.

Plan primero: esta skill ya funciona así. La etapa 1 termina en un plan y no se pasa a la etapa 2 sin el visto bueno del usuario.

## Cuándo usarla

- Una vez por semana, mejor unos días antes de que empiece la semana de publicación.
- Cuando quieres una mezcla de tipos de post y no cinco versiones del mismo post.

No sirve para un solo post (ve directo a `/linkedin-expert-posts`, `/linkedin-personal-posts` o `/linkedin-carousels`).

## Datos de entrada

| Dato | ¿Obligatorio? | De dónde sale |
|---|---|---|
| Quién es el comprador, sus dolores y objetivos | Obligatorio | `context/icp/` |
| Punto de vista del autor y pruebas | Obligatorio | `context/expert-pov/` y `context/docs/pruebas-y-casos.md` |
| Voz | Obligatorio | El archivo de voz y tono en `context/brand/` |
| Posicionamiento y oferta | Recomendado | `context/positioning/`, `context/messaging/` |
| Objetivos (leads, llamadas, seguidores) | Recomendado | `context/goals/` |
| Material de esta semana | Recomendado | El usuario: notas de llamadas, logros, cosas que ha construido, preguntas de clientes |
| Lo que funcionó antes | Opcional | Hallazgos de `/linkedin-content-audit` |
| Colores y fuentes de la marca | Opcional | `context/brand/DESIGN.md`, para carruseles |

## Etapa 1: el plan

1. Lee el contexto. ICP, punto de vista, voz, objetivos y el material de la semana. Resultado: de 3 a 5 dolores del comprador y de 3 a 5 creencias del autor.
2. Decide cuántos posts. De 3 a 5. Pocos y buenos ganan a un hábito diario que se rompe. Resultado: el número de posts y los días.
3. Elige la mezcla. En la semana, al menos un post personal y uno de experto. Añade un carrusel cuando una idea tenga pasos o pruebas que valga la pena enseñar. Ejemplo para 4 posts: experto, personal, carrusel, experto. Resultado: tipos de post por día.
4. Elige los temas. Para cada post: el tema, el dolor del comprador al que responde, el material del que sale y, en los posts de experto, la creencia en la que termina. Descarta cualquier tema que al comprador no le importe. Resultado: la lista de temas.
5. Consigue ganchos. Usa `/linkedin-hooks` en modo post único para cada post de experto y cada carrusel: 10 ganchos por post. Para los posts personales, sugiere 3 ganchos sacados de la propia historia. Resultado: ganchos para elegir.
6. Marca una sola llamada a la acción. Como mucho un post de la semana pide algo (una palabra clave por mensaje directo, una llamada, un recurso). Los demás terminan en su idea. Resultado: el post marcado.
7. Escribe el plan y para. El usuario elige ganchos y edita temas.

## Etapa 2: la semana

Empieza solo cuando el usuario apruebe el plan.

1. Redacta cada post con la skill que corresponde:
   - Posts de experto: `/linkedin-expert-posts` (gancho, después final, después cuerpo).
   - Posts personales: `/linkedin-personal-posts`. Empieza por «yo». Solo historias que haya dado el usuario.
   - Carruseles: `/linkedin-carousels` (diapositivas, brief de maquetación y texto del post).
2. Revisa el lote. Ninguna creencia ni prueba repetida en la semana. Una llamada a la acción como mucho. Nunca dos posts seguidos con el mismo tipo de gancho.
3. Pasa las comprobaciones de calidad de abajo a cada post.
4. Monta el calendario y para. El usuario edita y publica a mano.

## Comprobaciones de calidad

- Voz. Cada post suena al archivo de voz y tono, y no a una plantilla.
- Nada inventado. Historias, cifras y detalles de clientes salen del usuario o de los archivos de contexto (las cifras propias, de `context/docs/pruebas-y-casos.md`). Si no, `[rellenar]`.
- Prueba del experto. En los posts de experto, la prueba va en las dos primeras líneas.
- Prueba del comprador. ¿Confiaría más el comprador en el autor después de leerlo? Si un post solo habla a colegas, quítalo o reescríbelo.
- Rasgos de IA. Nada de «Esto es lo importante:», nada de «No es X, es Y», nada de moralejas redondas al final ni de «¿Ideas?» como cierre. La lista completa está en `.claude/rules/escritura-sin-ia.md`.
- Formato. Sin negritas, sin emojis, sin hashtags y sin rayas largas, salvo que el usuario los pida.
- Enlaces. Cualquier enlace va en el propio post, nunca «enlace en comentarios».
- Palabras de sobra. Recorta entre un 15 y un 20 % de los primeros borradores.

## Cómo se ve un buen resultado

- Cada post se une a un dolor real del comprador y a material real.
- La semana varía en tipo y en gancho, y tiene como mucho una petición clara.
- El usuario puede publicar cada borrador con pequeños retoques.

## Errores que evitar

- Cinco posts sobre el mismo tema y con el mismo formato.
- Una llamada a la acción en cada post.
- Temas elegidos porque están de moda y no porque le importen al comprador.
- Rellenar una semana floja con historias inventadas. Mejor publicar menos.
- Saltarse la parada del plan y escribirlo todo de una vez.

## Al terminar

Guarda en `outputs/social/linkedin/MMAA-semana-<n>/` (n es el número de la semana):

- `plan.md`: línea de estado (borrador o aprobado), la mezcla y, por post: día, tipo, tema, dolor del comprador, creencia, material de origen, ganchos y si lleva llamada a la acción.
- `semana.md`: cada post final en orden de publicación, con su gancho, la imagen o el archivo del carrusel si lo hay y los huecos que hay que rellenar.
- Una tabla de calendario al principio de `semana.md`:

| Día | Tipo | Tema | Gancho | Llamada a la acción |
|---|---|---|---|---|
| Lun | Experto | ... | ... | ninguna |

Evidencia: las historias salen solo del material que dio el usuario y las cifras propias solo de `context/docs/pruebas-y-casos.md`. Los datos externos llevan enlace. Lo que sea una suposición se marca `[INFERIDO]`. Si usas notas o transcripciones de llamadas, las citas van textuales y con hablante, y los datos de clientes finales se enmascaran según `.claude/rules/pii-redaction.md`.

Todos los posts son texto publicable: antes de entregar `semana.md`, repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).

Siguiente paso: publica a mano y, cada trimestre, mide qué ha funcionado con `/linkedin-content-audit` para ajustar la mezcla de las próximas semanas.
