---
name: linkedin-profile
description: 'Audita tu perfil de LinkedIn y reescribe el texto para que hable a un solo comprador y consiga el clic: auditoría puntuada de 8 secciones, revisión de cifras, tres titulares, el Acerca de en versión larga y corta, cada entrada de Experiencia, un plan de Destacados y un brief para el banner. Solo texto; no genera imágenes. Úsala cuando digas "audita mi perfil de LinkedIn", "optimiza mi perfil", "reescribe mi titular", "arregla mi Acerca de", "texto para el banner", "mi perfil no convierte", "LinkedIn profile" o "profile audit". No es para posts (usa /linkedin-expert-posts o /linkedin-personal-posts), comentarios (/linkedin-comment) ni carruseles (/linkedin-carousels).'
version: '1.0.0'
---

# Perfil de LinkedIn

Audita un perfil de LinkedIn y reescribe cada parte escrita para que un comprador que llega ahí entienda en pocos segundos para quién es, qué le arregla y qué tiene que hacer después.

El perfil es adonde mandan a la gente tus posts y tus comentarios. Si habla de ti en vez de hablar del lector, el clic se pierde por bueno que fuera el contenido.

## Antes de empezar

Lee estos archivos de `context/`:
- `context/icp/`: quién es el comprador, sus dolores y sus palabras. Obligatorio.
- `context/positioning/`: posicionamiento y categoría. Recomendado.
- `context/messaging/`: pitch, bio y CTA ya aprobados. Recomendado; si existe, el perfil usa ese mismo pitch y esa misma llamada a la acción.
- `context/brand/`: el archivo de voz y tono. Recomendado.
- `context/docs/pruebas-y-casos.md`: única fuente válida para cifras, resultados y clientes propios. Recomendado.
- `context/docs/` (servicios) o `context/company/`: la oferta.
- `context/expert-pov/` y `context/win-loss/`: pruebas y argumentos de apoyo.

Si falta `context/icp/` o no está clara la oferta y la acción que quieres que haga quien visita el perfil, pídelas antes de escribir nada: sin eso cada línea es una suposición. Ofrece `/icp-research` para el ICP y `/messaging` para el pitch y la CTA. Si faltan otros archivos, trabaja con lo que haya y lista lo que faltaba al principio del resultado (`/positioning`, `/tov-guidelines`, `/expert-pov`).

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/`, con su propio `context/` si lo tiene) y no mezcles su voz ni sus datos con los de otro.

Plan primero: antes del paso 3, enseña un plan corto (qué has entendido del perfil y de la oferta, los dolores con los que vas a escribir y el archivo que vas a crear) y espera el visto bueno.

## Cuándo usarla

- Antes de empezar una rutina de publicación, para que el tráfico llegue a un sitio que convierte.
- Cuando has cambiado de oferta, de puesto o de audiencia.
- Cuando el perfil recibe visitas pero no llegan mensajes ni llamadas.

No sirve para escribir posts (`/linkedin-expert-posts`, `/linkedin-personal-posts`), comentarios (`/linkedin-comment`) ni carruseles (`/linkedin-carousels`). Esta skill escribe texto y un brief del banner; un diseñador o una herramienta de diseño convierte el brief en imagen.

## Datos de entrada

| Dato | ¿Obligatorio? | De dónde sale |
|---|---|---|
| El perfil actual | Obligatorio | Exportación en PDF (Más, luego Guardar en PDF) o texto pegado |
| Quién es el comprador | Obligatorio | `context/icp/` |
| La oferta y la única acción que quieres | Obligatorio | `context/messaging/`, `context/docs/` o pregúntalo |
| Posicionamiento | Recomendado | `context/positioning/` |
| Voz | Recomendado | El archivo de voz y tono en `context/brand/` |
| Pruebas (resultados, clientes, cifras) | Recomendado | `context/docs/pruebas-y-casos.md`; apoyo en `context/win-loss/` y `context/expert-pov/` |
| Web o página de la oferta | Recomendado | Pide la URL; léela si tienes un conector de búsqueda o lectura web, si no pide el texto |

## Pasos

1. Reúne. Lee el perfil, el ICP, el posicionamiento, la voz y las pruebas. Resultado: una ficha corta con a quién ayudas, la oferta y cada cifra que el perfil afirma.
2. Revisa las cifras. Lista todas las cifras del perfil (años, clientes, facturación, seguidores, resultados). Marca cada una como comprobada en `context/docs/pruebas-y-casos.md`, confirmada por el usuario o sin verificar. Resultado: una tabla de cifras. Las cifras sin verificar no entran en el texto nuevo.
3. Puntúa la auditoría. Puntúa cada sección con la tabla de abajo y apunta el mayor problema de cada una. Resultado: una nota sobre 100 y una lista de arreglos ordenada por prioridad.
4. Elige de 3 a 5 dolores del comprador. Sácalos de `context/icp/`, con las palabras del comprador. Cada línea que escribas debe servir a uno de ellos. Resultado: la lista de dolores contra la que escribes.
5. Escribe el titular. Tres opciones, una frase cada una: a quién ayudas y qué consigue. Pon las palabras clave en los primeros 100 caracteres, porque LinkedIn corta el resto en casi todas las vistas. Resultado: tres titulares con uno recomendado.
6. Escribe el Acerca de. Abre con el dolor del lector, en sus palabras, antes del corte de «ver más». Después, lo que has visto salir mal, cómo ayudas, pruebas, y cierra con una sola petición de bajo esfuerzo (una palabra clave por mensaje directo, un enlace a un recurso, una llamada corta). Escribe una versión larga y otra corta de cinco líneas. Resultado: Acerca de, larga y corta.
7. Reescribe cada entrada de Experiencia. El puesto actual, a fondo: a quién sirve, qué cambia para esa persona, resultados. Los puestos anteriores, en pasado y cortos. Cuenta las entradas de la exportación y las reescritas; los números tienen que coincidir. Resultado: todas las entradas reescritas.
8. Planifica la sección Destacados. Hasta tres elementos, cada uno un enlace con una frase y una llamada a la acción, ordenados de menor a mayor compromiso. Resultado: un plan de Destacados.
9. Escribe el brief del banner. Una línea de texto que nombre la categoría y el comprador, una prueba corta opcional y una nota para dejar libre el tercio izquierdo (la foto de perfil lo tapa en ordenador y en móvil). Resultado: texto del banner y notas de maquetación para quien lo diseñe.
10. Entrega. Resultado: el documento de renovación de abajo, más un mensaje para pedir recomendaciones que el usuario pueda mandar a dos o tres clientes anteriores.

### Tabla de auditoría

| Sección | Máx. | Qué suma puntos |
|---|---|---|
| Foto de perfil | 10 | Cara clara en tamaño pequeño, mirada a cámara, buen contraste |
| Banner | 15 | Un mensaje, nombra al comprador, nada debajo de la foto |
| Titular | 15 | Nombra al comprador y el resultado con sus palabras |
| Acerca de | 20 | Abre con un dolor, concreto, con pruebas, termina en una sola petición |
| Destacados | 10 | Enlaces y no posts, llamadas a la acción claras, tres como mucho |
| Experiencia | 15 | El puesto actual explica la oferta, resultados, tiempos verbales correctos |
| Recomendaciones | 10 | Recientes, relevantes, describen un problema y un resultado |
| Enlace de contacto | 5 | Existe y apunta a la única acción |

## Cómo se ve un buen resultado

- Un desconocido puede decir para quién es el perfil y qué arregla leyendo solo el titular.
- El Acerca de empieza por el comprador y deja la trayectoria para después.
- Cada cifra de la página está comprobada en `context/docs/pruebas-y-casos.md` o confirmada por el usuario.
- Hay una sola llamada a la acción, repetida igual en el Acerca de, en Destacados y en el enlace de contacto.
- El texto suena a la persona, siguiendo el archivo de voz y tono.

## Errores que evitar

- Un titular que enumera cinco cargos o habilidades.
- Un Acerca de que empieza con «Soy un apasionado de...» o con un resumen de la carrera.
- Inventar resultados, nombres de clientes o testimonios. Usa `[falta cifra real]`.
- Mantener texto que vende un negocio que la persona ya no tiene. Revisa las fechas de Experiencia.
- Promesas de rapidez («en 30 días») que nada en la página respalda.
- Varias peticiones compitiendo entre sí. Elige una.
- Negritas de adorno, emojis o hashtags en el texto del perfil, salvo que el usuario los pida.

## Al terminar

Guarda en `outputs/social/linkedin/MMAA-renovacion-perfil.md`:

1. Nota de la auditoría sobre 100, con la tabla por secciones y los arreglos ordenados.
2. Tabla de cifras (comprobada, confirmada, sin verificar), con la fuente de cada una.
3. Tres titulares, con el elegido.
4. Acerca de: versión larga y corta.
5. Todas las entradas de Experiencia.
6. Plan de Destacados.
7. Brief del banner.
8. Mensaje para pedir recomendaciones.
9. Contexto que faltaba, si lo hubo.

Evidencia: las cifras propias salen solo de `context/docs/pruebas-y-casos.md` o de lo que confirme el usuario en la conversación, y en la tabla se indica de dónde sale cada una. Lo que sea una suposición se marca `[INFERIDO]`. Si el perfil incluye datos de clientes finales, enmascáralos según `.claude/rules/pii-redaction.md`.

Todo el texto del perfil es publicable: antes de entregarlo, repásalo contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`). Sin negritas, sin emojis, sin hashtags, sin rayas largas y sin «no es X, es Y» ni las demás estructuras de esa lista.

Si el pitch o la bio que salen aquí mejoran lo que hay en `context/messaging/`, propón el cambio en ese archivo en vez de duplicarlo.

Siguiente paso: con el perfil listo, planifica los posts con `/linkedin-weekly-content`.
