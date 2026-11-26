---
name: skill-reviewer
description: 'Puntúa un SKILL.md de growth-os en diez dimensiones (descripción y disparadores, cuándo no usarla, Antes de empezar, entradas, pasos con salida, listón de calidad y evidencia, errores a evitar, Al terminar, autónoma y limpia, idioma y extensión) y revisa su ficha README.md contra la plantilla. Da de 0 a 2 por dimensión, cita la línea que lo justifica y ordena los arreglos por impacto. Úsala después de escribir o cambiar una skill, después de adaptar una con /steal o antes de publicarla. Disparadores: "revisa esta skill", "puntúa mi SKILL.md", "¿está lista esta skill?", "audita esta skill", "revisa la ficha de la skill", "¿cumple las convenciones?", "review this skill", "grade my SKILL.md". No es para revisar lo que una skill ha producido, como un post o una landing (revísalo por sí mismo o con /anti-ai-slop).'
version: '1.0.0'
---

# Skill reviewer

Puntúa la definición de una skill, no lo que la skill produce. Una buena skill funciona igual para un desconocido que para quien la escribió, y encaja en el sistema de growth-os sin que nadie tenga que adivinar dónde lee y dónde guarda. Esta revisión encuentra los huecos que la obligan a adivinar.

## Antes de empezar

- Lee `references/convenciones-growth-os.md`: es el estándar contra el que se puntúa (estructura de `context/`, reglas del sistema, forma del SKILL.md y plantilla de la ficha).
- Esta skill no necesita archivos de `context/`. Si la skill revisada dice que lee rutas de `context/`, compruébalas contra la estructura de las convenciones, no contra el espacio de trabajo del usuario.
- Es una tarea de un paso por skill: no hace falta plan previo. Si te piden revisar varias, di en una línea en qué orden y si quieres un informe por skill o uno conjunto.

## Cuándo usarla

- Acabas de escribir una skill nueva.
- Has cambiado una skill y quieres saber si ha mejorado o empeorado.
- Has adaptado la skill de otra persona con `/steal` y quieres revisarla antes de usarla.
- Una skill da resultados desiguales de una ejecución a otra y quieres saber por qué.

## Cuándo no

- Para juzgar un contenido que ha escrito la skill. Eso es una revisión de contenido.
- Para diseñar una skill nueva desde cero. Parte de las convenciones, escríbela y vuelve aquí.

## Entradas

**Obligatoria:** la ruta de un SKILL.md, o su texto pegado. Si la ruta no existe, dilo y pide la correcta.

**Opcionales:** la carpeta donde vive la skill, para comprobar que cada archivo que menciona (`references/`, scripts) existe de verdad y que hay ficha `README.md`. La lista de skills del plugin o del repo, para comprobar que las skills que cita existen.

## Pasos

1. **Lee el archivo.** Analiza el frontmatter (campos, longitud de `description`, comillas, número de disparadores en español y en inglés). Lista todos los encabezados. Produce: un inventario de secciones.
2. **Puntúa las diez dimensiones** de abajo, de 0 a 2 cada una. Para cada nota, cita la línea o nombra la sección que falta. Produce: la tabla de puntuación.
3. **Revisa la ficha README.md** si existe, contra la plantilla de las convenciones: secciones en orden, Lumo con «(empresa ficticia)» la primera vez, sin resultados inventados, sin licencias ni procedencia, y sin patrones de `.claude/rules/escritura-sin-ia.md` (busca `—`, `**`, emojis, «no es», «sino», preguntas que se responden solas y comienzos de frase repetidos). Produce: una lista de cumple / no cumple por punto. Si no hay ficha, es un arreglo obligatorio.
4. **Escribe los arreglos.** Uno por punto perdido, tan concreto que se pueda pegar. Ordénalos por cuánto cambian el comportamiento de la skill, no por número de dimensión. Produce: la lista de arreglos.
5. **Haz la prueba de sencillez.** Pregúntate: ¿un lector atento diría que esta skill está sobredimensionada para lo que hace? Si sí, di qué secciones cortarías. Produce: una línea, cortar o mantener.

## Las diez dimensiones

2 = está y es concreto. 1 = está pero vago o incompleto. 0 = falta.

| # | Dimensión | Cómo es un 2 |
|---|-----------|--------------|
| 1 | Descripción y disparadores | `description` en español, una línea entre comillas simples, 900 caracteres o menos; dice qué hace, qué entrega y cuándo; 4 a 8 disparadores en español y 2 o 3 en inglés. Sin `license`, `author` ni metadatos de autoría. `name` igual a la carpeta |
| 2 | Cuándo no usarla | Nombra al menos una petición cercana que no debe atender y adónde va («No es para X (usa /otra)») |
| 3 | Antes de empezar | Sección `## Antes de empezar` con rutas exactas de `context/`, qué hacer si falta cada una (ofrece la skill que la rellena, no inventa) y si pide plan primero |
| 4 | Entradas | Queda claro qué es obligatorio y qué opcional, de dónde sale cada cosa y qué hacer si falta |
| 5 | Pasos con salida | Pasos numerados, y cada uno dice qué produce |
| 6 | Listón de calidad y evidencia | Criterios comprobables, no adjetivos. Aplica las reglas de evidencia: fuente en cada dato, `[INFERIDO]`, citas textuales con hablante, cifras propias solo de `context/docs/pruebas-y-casos.md`, enmascarado de datos personales si toca transcripciones |
| 7 | Errores a evitar | Al menos 2 errores propios de esta tarea, cada uno con qué hacer en su lugar |
| 8 | Al terminar | Sección `## Al terminar` con ruta y nombre `MMAA-tema.md` en `outputs/<canal>/` o en la carpeta del proyecto, propuesta de cambio al archivo actual sin fecha si existe, repaso anti-IA si produce texto publicable y siguiente skill |
| 9 | Autónoma y limpia | No menciona skills, archivos, herramientas, reglas o claves de API que no vengan con growth-os o estén marcados como opcionales. Sin datos personales (nombres reales, rutas `/Users/...`, clientes reales), sin nada comercial del autor original, conectores de pago generalizados |
| 10 | Idioma y extensión | Español de España, tuteando, sin restos sin traducir. Dice cada cosa una vez; sin relleno ni ejemplos largos que deberían ir en `references/`. La mayoría caben en 60 a 200 líneas |

Total sobre 20. **18 a 20:** lista para usar. **13 a 17:** usable, arregla primero los 0. **Menos de 13:** rehazla antes de fiarte de ella. Un 0 en la dimensión 9 o la falta de ficha bloquean la publicación, sea cual sea el total.

## Salida

Responde en el chat con esta forma:

- **Skill:** nombre y ruta.
- **Puntuación:** X / 20, y la frase de veredicto de arriba.
- **Tabla:** dimensión, nota, hallazgo en una línea con la evidencia citada.
- **Ficha:** cumple / no cumple por punto, con la frase que falla citada.
- **Arreglos:** numerados, de más a menos impacto. Cada uno dice dónde va en el archivo y qué escribir.
- **Cortar o mantener:** la línea del paso 5.

## Qué es hacerlo bien

- Cada nota apunta a una línea del archivo o a una sección que no está.
- Cada arreglo se puede aplicar sin hacer otra pregunta.
- El veredicto cuadra con los números.
- Los recuentos son reales. Si dices «5 disparadores en español», los listas.
- La longitud de `description` se ha contado, no estimado.

## Errores a evitar

- **Puntuar por el aspecto.** Una skill con todos los encabezados y contenido vago dentro saca 1, no 2. Lee lo que hay debajo del encabezado.
- **Pasar por alto dependencias ocultas.** Busca nombres de otras skills, scripts, carpetas, conectores y reglas guardadas. Cada una que el usuario puede no tener resta en la dimensión 9 salvo que esté marcada como opcional.
- **Dar por buenas las rutas.** Una skill que guarda en `.agents/` o lee `product-marketing-context.md` choca con el sistema aunque esté bien escrita. Compara cada ruta con las convenciones.
- **Arreglos que alargan.** Prefiere cortar o apretar. Una skill más larga no es mejor.
- **Reescribir la skill entera sin que te lo pidan.** Da los arreglos y ofrece la reescritura en una línea.
- **Inventar un estándar.** Puntúa contra las diez dimensiones y `references/convenciones-growth-os.md`, no contra tu gusto.

## Al terminar

- Por defecto la revisión va en el chat. Si el usuario quiere guardarla, usa `outputs/skills/MMAA-revision-<nombre-skill>.md`. No la guardes dentro de la carpeta de la skill: se publicaría con ella.
- Evidencia: cada nota cita la línea del archivo que la justifica; lo que no se pueda comprobar (por ejemplo, si una skill citada existe en el repo) se marca `[INFERIDO]`.
- Si aplicas arreglos a la ficha README.md, repásala contra `.claude/rules/escritura-sin-ia.md` o con `/anti-ai-slop` antes de darla por buena.
- Siguiente paso: aplica los arreglos y vuelve a pasar `/skill-reviewer` hasta llegar a 18 o más.
