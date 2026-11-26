---
name: linkedin-expert-posts
description: 'Escribe posts de autoridad para LinkedIn con tu voz: opiniones a contracorriente, frameworks, análisis del sector, explicaciones de experto y predicciones. Cada post pone una prueba en las primeras líneas, defiende una sola idea y termina en una creencia que quieres que el comprador se lleve, para ganar la confianza que acaba en mensajes y llamadas. Úsala cuando digas "post de experto", "post de opinión", "post de autoridad", "explica mi framework en un post", "post sobre el sector", "lo que casi todos hacen mal con", "thought leadership post" o "expert post". No es para historias personales (usa /linkedin-personal-posts) ni para carruseles (usa /linkedin-carousels).'
version: '1.0.0'
---

# Posts de experto en LinkedIn

Escribe los posts que hacen pensar a un comprador «esta persona sabe lo que hace»: una opinión respaldada por experiencia, un framework, una lectura de lo que está cambiando en el mercado. Están entre las historias personales (que generan cercanía) y las ofertas (que piden algo).

## Antes de empezar

Lee estos archivos de `context/`:
- `context/expert-pov/`: el punto de vista del autor, sus creencias y sus frameworks. Obligatorio, o que el usuario te dé el tema y su postura.
- `context/icp/`: quién es el comprador. Obligatorio.
- `context/brand/`: el archivo de voz y tono. Obligatorio.
- `context/docs/pruebas-y-casos.md`: única fuente de cifras, resultados y clientes propios. Recomendado.
- `context/positioning/`: posicionamiento. Recomendado.
- `context/win-loss/`: lo que dicen los clientes sobre por qué compran o no. Opcional.

Comprueba antes de escribir: ¿hay una postura real, o solo un resumen de lo obvio? ¿Tiene el autor autoridad para decirlo? Si se usa un dato externo, ¿la fuente es real y la tienes?

Si falta `context/expert-pov/`, pregunta al usuario qué cree él que la mayoría de sus colegas no cree, y ofrece `/expert-pov` para dejarlo documentado. Si falta el ICP, ofrece `/icp-research`; si falta la voz, `/tov-guidelines`. Indica en el resultado lo que faltaba.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/`, con su propio `context/` si lo tiene) y no mezcles su voz ni sus datos con los de otro.

Plan primero en lotes de varios posts: enseña para cada uno el tipo, la idea en 10 palabras, la prueba y la creencia final, y espera el visto bueno antes de redactar. Para un solo post, basta con confirmar esas cuatro cosas en el chat.

## Cuándo usarla

- El autor tiene un punto de vista real sobre un tema que le importa al comprador.
- Quieres posts que la gente guarde y reenvíe a su equipo.

No sirve para historias personales (`/linkedin-personal-posts`), carruseles (`/linkedin-carousels`) ni comentarios (`/linkedin-comment`).

## Datos de entrada

| Dato | ¿Obligatorio? | De dónde sale |
|---|---|---|
| Tema y postura del autor | Obligatorio | El usuario o `context/expert-pov/` |
| Quién es el comprador | Obligatorio | `context/icp/` |
| Voz | Obligatorio | El archivo de voz y tono en `context/brand/` |
| Pruebas (resultados, clientes, datos, años de experiencia) | Recomendado | `context/docs/pruebas-y-casos.md`; apoyo en `context/expert-pov/` y `context/win-loss/` |
| Posicionamiento | Recomendado | `context/positioning/` |
| Un gancho | Opcional | `/linkedin-hooks` |

## Tipos de post

| Tipo | Cuándo usarlo | Forma |
|---|---|---|
| Opinión a contracorriente | Cuestionas algo que se da por hecho | Presenta la idea aceptada y cuenta, con un caso, lo que has visto tú |
| Framework | Explicas un sistema que usas | «Las 3 comprobaciones que hago antes de...» |
| Análisis del sector | Lees un dato o un cambio de mercado | Qué ha cambiado y qué significa para el lector |
| Explicación de experto | Haces sencillo algo difícil | Paso a paso, una idea por paso |
| Predicción | Opinión sobre lo que viene | Qué va a dejar de funcionar, qué lo sustituye y por qué lo crees |

## Estructura

```
Gancho (1-2 líneas)        prueba + el lector nombrado
Postura (1-3 líneas)       la opinión real del autor, dicha sin rodeos
Cuerpo (2-3 puntos)        problemas concretos y lo que cuestan, desde la experiencia
Final (2-3 líneas)         deja una creencia que el lector debería tener ahora
Llamada a la acción        solo si es el post de oferta de la semana; si no, termina en la creencia
```

Escribe en este orden: gancho, después final, después cuerpo. Decide dónde aterriza el post antes de escribir el medio, para que el cuerpo sea el puente hacia esa creencia. Se sigue leyendo de arriba abajo.

## Pasos

1. Elige el tipo de la tabla. Resultado: el tipo de post y la idea en 10 palabras o menos.
2. Elige la línea de prueba. La prueba más relevante, que no tiene por qué ser la más impresionante, sacada de `context/docs/pruebas-y-casos.md` o del usuario. Resultado: la línea que va en el gancho.
3. Nombra la creencia. Una creencia que el lector debería tener después de leer (por ejemplo: «un problema de posicionamiento parece un problema de pipeline»). Resultado: el objetivo del final.
4. Escribe el gancho con la prueba y el lector dentro. Resultado: las dos primeras líneas.
5. Escribe el final que deja la creencia. Resultado: de 2 a 3 líneas de cierre.
6. Escribe el cuerpo desde la experiencia del autor («en los tres últimos proyectos...»), nombrando lo que sale mal y lo que cuesta. Que se entienda la idea sin convertirlo en un manual. Resultado: el borrador completo.
7. Pasa las comprobaciones de abajo y recorta entre un 15 y un 20 %. Resultado: el post final.

## Comprobaciones

- Prueba del experto. ¿Alguien que nunca ha oído hablar del autor concluiría que es experto solo con este post? La prueba está en las dos primeras líneas.
- Una sola cosa. Céntrate en una idea. Si hay 4 o más pasos numerados, cada uno podría ser su propio post.
- Idea antes que manual. El lector debería pensar «tiene sentido», sin sentir que ya puede hacerlo solo.
- Bastante amplio. Habla a todo el ICP y no al caso raro de un cliente.
- Sin falsos contrastes. Revisa cada línea buscando «No es X, es Y», «Deja de X. Empieza a Y.» y parejas de frases donde la segunda le da la vuelta a la primera. Reescríbelas como una afirmación directa. La lista completa está en `.claude/rules/escritura-sin-ia.md`.
- Sin cebos. Nada de «¿Tú qué opinas?», «¿De acuerdo?» o «¿Ideas?» al final.
- Enlaces. Si el post necesita un enlace, va en el post. Nunca «enlace en comentarios».
- Formato. Sin negritas, sin emojis, sin hashtags y sin rayas largas, salvo que el usuario los pida.

## Errores que evitar

- Estadísticas o estudios inventados. Usa `[falta dato]`.
- Decir «un cliente con el que trabajé» cuando el usuario no ha dado ese ejemplo.
- Un framework que es todo estructura y ninguna opinión.
- Mencionar el producto en un post pensado para ganar autoridad.
- Matizar la postura hasta que no dice nada.

## Al terminar

Devuelve el post listo para pegar, con: tipo de post, la creencia en la que termina, la prueba usada y su fuente, una idea visual (1080 x 1350 en vertical si una imagen ayuda) y los huecos que hay que rellenar. Si es un lote, guárdalo en `outputs/social/linkedin/MMAA-posts-experto.md`.

Evidencia: las cifras y resultados propios salen solo de `context/docs/pruebas-y-casos.md` o de lo que confirme el usuario. Todo dato externo lleva su fuente (enlace); si no la tienes, `[falta dato]`. Lo que sea una suposición se marca `[INFERIDO]`. Si citas a un cliente desde una transcripción, la cita va textual, con hablante y con los datos personales enmascarados según `.claude/rules/pii-redaction.md`.

Los posts son texto publicable: antes de entregarlos, repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).

Siguiente paso: si la idea tiene pasos o pruebas que se ven mejor en diapositivas, conviértela con `/linkedin-carousels`; si estás planificando la semana, vuelve a `/linkedin-weekly-content`.
