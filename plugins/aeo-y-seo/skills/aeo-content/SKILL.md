---
name: aeo-content
description: 'Escribe artículos B2B SaaS pensados para que los citen ChatGPT, Claude, Perplexity y Google AI Overviews. Abre con una respuesta directa, respalda cada afirmación con una fuente, cubre las preguntas que vienen después, añade un FAQ y planifica el schema. Sirve para definiciones, comparativas, alternativas, guías prácticas, listados y para actualizar páginas que un motor de IA describe mal. Úsala cuando digas "contenido AEO", "escribe un artículo que nos citen", "página comparativa", "página de alternativas a X", "actualiza esta página para la IA", "artículo para salir en ChatGPT", "AEO content", "answer engine optimization" o "comparison page". No es para decidir qué escribir (usa /aeo-strategy) ni para páginas con plantilla a escala (usa /programmatic-seo).'
version: '1.0.0'
---

# Contenido AEO

Escribe un artículo con la forma que citan los motores de IA: la respuesta al principio, datos con fuente, las preguntas siguientes cubiertas, un FAQ y un schema que encaja con la página. Funciona sola o a partir de un elemento de la cola de `/aeo-strategy`.

## Antes de empezar

Lee estos archivos de `context/`. Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/`) y no mezcles voz ni datos de otros clientes.

| Qué necesitas | Dónde está | Si falta |
|---|---|---|
| Tema y 3 o más consultas del comprador | El usuario, o la cola de `/aeo-strategy` en `outputs/seo-aeo/` | Pregunta. Obligatorio. |
| Qué hace el producto, diferenciales | `context/positioning/`, `context/messaging/` | Pregunta; no adivines funcionalidades. Ofrece `/positioning` o `/messaging`. |
| Dolores y lenguaje del comprador | `context/icp/` | Escribe solo a partir de las consultas y dilo. Ofrece `/icp-research`. |
| Voz | `context/brand/` | Usa un español claro de quien conoce el oficio. Ofrece `/tov-guidelines`. |
| Competidores (para comparativas) | `context/competitors/` | Investiga sus páginas públicas y cítalas. Ofrece `/competitor-research`. |
| Cifras y casos propios | `context/docs/pruebas-y-casos.md` | No pongas cifras propias; marca el hueco `[POR VERIFICAR]`. |
| Página existente (para una actualización) | URL o archivo | Obligatoria para una actualización. |

Plan primero: antes de redactar, enseña la decisión CREAR o ACTUALIZAR, el modo, la respuesta directa en una frase y el esquema de H2, y espera el visto bueno.

## Cuándo usarla

- Tienes un elemento de la cola de `/aeo-strategy` (título, consulta principal, clúster, etapa).
- Tienes un tema suelto y al menos tres consultas que haría un comprador sobre él.
- Un motor de IA describe mal a la empresa (categoría equivocada, grupo de comparación equivocado, «para quién no es» equivocado) y hay que arreglar una página.

**No es para:** decidir qué escribir (`/aeo-strategy`), páginas con plantilla a escala (`/programmatic-seo`) ni una landing de ventas.

## Elige el modo

| Modo | Longitud | Para qué |
|---|---|---|
| Bloque corto | 800-1.500 palabras | Definiciones, páginas de FAQ, comparativas cortas |
| Formato largo | 2.000-4.000 palabras | Comparativas cara a cara, listas de alternativas, guías prácticas, guías por sector |

La forma de la consulta decide el tipo de página: «X vs Y» es una comparativa, «qué es X» una definición, «cómo hacer X» una guía, «alternativas a X» una lista.

## Pasos

1. **Comprueba que no posiciona ya.** Si Search Console muestra que la empresa ya recibe clics o impresiones por la consulta principal, mejora esa página en vez de escribir una nueva.
   *Produce:* una decisión CREAR o ACTUALIZAR.

2. **Mapea las preguntas siguientes.** Lista 5-7 preguntas que el comprador hace después (qué, cómo, por qué, vs, mejor, ejemplos, coste). Se convierten en los H2.
   *Produce:* el esquema.

3. **Escribe primero la respuesta directa.** Las primeras 40-80 palabras responden a la consulta principal con claridad, sin rodeos. Un lector (o un modelo) que se pare ahí ya tiene la respuesta.
   *Produce:* el párrafo de apertura.

4. **Añade una caja de datos clave.** 3-5 datos debajo de la apertura, cada uno con su `[Fuente, año]` en línea.
   *Produce:* la caja de datos.

5. **Escribe las secciones.** 200-400 palabras por H2. Cada sección abre con su propia respuesta de una frase y lleva uno o dos datos citables con su cita en línea. Usa al menos tres fuentes de terceros en todo el artículo, además de la web de la empresa. Añade una tabla comparativa (menos de 10 filas) y una lista numerada donde encajen con el contenido.
   *Produce:* el cuerpo.

6. **Añade el FAQ.** 5-10 preguntas. Cada respuesta se sostiene sola: una respuesta directa de 40-60 palabras y luego el detalle si hace falta.
   *Produce:* la sección de FAQ.

7. **Pon la fecha.** Escribe un «Última actualización: AAAA-MM-DD» visible arriba y di cuándo toca revisarla (comparativas y precios cada trimestre, definiciones cada año).
   *Produce:* la línea de fecha y la nota de revisión.

8. **Planifica el schema y los enlaces.** Nombra los tipos de schema (Article, FAQPage, HowTo) y lista 3-5 enlaces internos hacia y desde páginas relacionadas. Pasa la página terminada a `/schema-markup` para el JSON-LD.
   *Produce:* el plan de schema y la lista de enlaces.

9. **Revisa antes de entregar.** Cada dato con fuente, cada URL real, nada de estadísticas, citas ni valoraciones de reseñas inventadas. Lo que no puedas verificar lleva `[POR VERIFICAR]`, nunca una suposición.
   *Produce:* un borrador limpio con los puntos abiertos marcados.

## Páginas comparativas y de alternativas

- Nombra los puntos fuertes de los competidores y tus propios límites. Las páginas que suenan a árbitro generan confianza y se citan; las que suenan a anuncio, no.
- En las listas de «alternativas a X», incluye 4-7 opciones reales, cada una con un resumen de una línea y un bloque de «para quién es».
- Afirma solo datos de competidores que puedas citar de sus páginas públicas, con la fecha en que lo comprobaste.

## Arreglar una respuesta de IA equivocada

Cita la respuesta equivocada, nombra el motor y la fecha, y busca la fuente de la que tira. Luego elige la vía: arregla tu propia página si la fuente es ella; publica una página más clara si nada tuyo responde a la pregunta; entra en la página de terceros en la que confía el motor si la fuente es esa; o pide una corrección al dueño de esa página si simplemente está mal. Vuelve a comprobarlo en el siguiente control mensual de visibilidad de `/aeo-strategy`.

## Cómo se ve un buen resultado

- La apertura responde a la consulta principal en menos de 80 palabras.
- Cada sección se podría citar sola y seguiría teniendo sentido.
- Las afirmaciones llevan su cita en línea; nada es inventado.
- La página cubre las preguntas siguientes, además de la del titular.
- Se lee como alguien que conoce el tema, con la voz de la empresa.

## Errores que evitar

- Una introducción larga antes de la respuesta.
- Una lista de «Fuentes» al final en lugar de citas junto a cada afirmación.
- Estadísticas sin fuente, o redondeadas para que suenen mejor.
- Un schema que describe cosas que no se ven en la página.
- Atacar a los competidores. Cuesta confianza y citas.

## Al terminar

Guarda en `outputs/seo-aeo/MMAA-<slug>.md` (ej. `1126-alternativas-a-x.md`) con: título, línea de última actualización, respuesta directa, caja de datos clave, secciones H2, tabla comparativa si aplica, FAQ, plan de schema, enlaces internos, fecha de revisión y una lista corta de los puntos `[POR VERIFICAR]`. Si es una actualización y existe el archivo actual de esa página, propón los cambios sobre él en vez de duplicarlo.

Evidencia:
- Cada dato externo con su fuente y año en línea. Lo que sea una suposición, `[INFERIDO]`; lo que falte comprobar, `[POR VERIFICAR]`.
- Las cifras y casos propios salen solo de `context/docs/pruebas-y-casos.md`.
- Las citas de clientes o de llamadas van textuales, con hablante, y con los datos personales de clientes finales enmascarados (regla `.claude/rules/pii-redaction.md`).

Texto publicable: antes de entregarlo, repasa el artículo contra `.claude/rules/escritura-sin-ia.md` (o pásalo por `/anti-ai-slop`): sin negritas de adorno, sin emojis, sin rayas largas, sin «no es X, es Y» ni las demás estructuras de la lista.

Siguiente paso: `/schema-markup` con la página terminada para el JSON-LD.
