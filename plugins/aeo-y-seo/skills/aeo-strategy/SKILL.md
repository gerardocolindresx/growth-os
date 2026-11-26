---
name: aeo-strategy
description: 'Construye un plan de visibilidad en buscadores y asistentes de IA para una empresa B2B SaaS. Convierte los dolores del ICP en clústeres de consultas, elige un set de consultas tier 1, comprueba qué competidores citan hoy ChatGPT, Perplexity y Google AI Overviews, encuentra huecos de contenido y entrega una cola de artículos priorizada con calendario de 90 días y un control mensual de visibilidad. Úsala cuando digas "estrategia AEO", "que nos cite la IA", "plan de contenidos SEO", "qué publicamos", "análisis de huecos de keywords", "aparecer en ChatGPT", "AEO strategy", "get cited by AI" o "SEO content plan". No es para escribir un artículo (usa /aeo-content) ni para una lista de temas puntuada sin herramientas (usa /keyword-research).'
version: '1.0.0'
---

# Estrategia AEO

Decide qué publicar para que la empresa aparezca cuando los compradores preguntan a buscadores y asistentes de IA por su categoría. Esta skill produce el plan: clústeres de consultas, un set de consultas que se sigue cada mes, los huecos, la cola de artículos y el calendario. `/aeo-content` escribe los artículos a partir de él.

## Antes de empezar

Lee estos archivos de `context/`. Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/`) y no mezcles datos de otros clientes.

| Qué necesitas | Dónde está | Si falta |
|---|---|---|
| ICP y dolores del comprador | `context/icp/` | Pide los 3-5 dolores principales con las palabras del comprador. Obligatorio. Ofrece `/icp-research`. |
| Posicionamiento (categoría, «para quién no es») | `context/positioning/` | Pregunta en qué categoría quiere que la nombren. Ofrece `/positioning`. |
| 3-5 competidores con URL | `context/competitors/` | Pregunta; ofrece buscarlos en la web o pasar `/competitor-research`. |
| Notas de llamadas de venta, motivos de deals perdidos | `context/win-loss/` y `context/transcripciones/` | Sáltate la parte de llamadas del paso 3 y dilo. Ofrece `/win-loss`. |
| Exportación de Search Console (consultas, páginas) | Te la sube el usuario | Sigue igualmente; marca cada volumen `[ESTIMADO]` y di que el plan tiene menos confianza. |
| Capacidad de publicación mensual | `context/goals/` o pregunta | Usa 8 piezas al mes por defecto y dilo. Ofrece `/goals`. |

Si falta un archivo de contexto, di cuál y qué le cuesta al plan. Nunca inventes dolores, volúmenes ni páginas de competidores.

Plan primero: antes de ejecutar, enseña un plan corto (qué has entendido, categoría, competidores, región, los pasos y el archivo que vas a crear) y espera el visto bueno.

## Cuándo usarla

- Una empresa quiere que la citen ChatGPT, Perplexity, Claude o Google AI Overviews y no sabe por dónde empezar.
- Hay un blog, pero nadie sabe decir por qué existe cada post ni qué pregunta del comprador responde.
- Necesitas una cola de contenidos de 90 días que puedas defender ante un fundador o un head of marketing.

**No es para:** un solo artículo (`/aeo-content`), el schema de una página (`/schema-markup`), cientos de páginas con plantilla (`/programmatic-seo`) o una lista de temas puntuada con métodos gratuitos (`/keyword-research`).

## Pasos

1. **Fija el marco.** Confirma la categoría, 3-5 competidores, la región y un número de publicaciones semanal que el equipo pueda sostener de verdad. Un ritmo constante rinde más que un arreón.
   *Produce:* un bloque de parámetros al principio del plan.

2. **Construye clústeres de consultas anclados al ICP.** Toma cada dolor del comprador y conviértelo en un clúster: un grupo de preguntas que el comprador hace sobre un problema, en vez de una sola palabra clave. Apunta a 5-8 clústeres. Cada clúster tiene que corresponder a un dolor de `context/icp/` y a algo que el producto hace de verdad. Descarta los que no correspondan a ninguno de los dos.
   *Produce:* una tabla de clústeres (clúster, dolor del comprador, capacidad del producto con la que encaja, etapa del funnel).

3. **Escribe las consultas del comprador.** Para cada clúster, escribe las preguntas como un comprador las teclea en ChatGPT, no como las lista una herramienta de keywords: «mejor portal de partners para un equipo de 10 personas con HubSpot», en vez de «software de gestión de relaciones con partners». Saca las consultas de cinco fuentes y etiqueta cada una: llamadas de venta, cajas de «Otras preguntas de los usuarios» (People Also Ask), Reddit y comunidades, tickets de soporte y búsquedas comparativas («X vs Y», «alternativas a X»).
   *Produce:* una lista de consultas etiquetada por clúster y fuente.

4. **Elige el set tier 1.** Escoge unas 30-50 consultas, las más cercanas a una decisión de compra, que vas a seguir cada mes. Respeta el tope: con 50 puedes leer cada respuesta a mano; con 500 los números se mueven y nadie sabe explicar por qué. El resto se queda en la lista como investigación, sin seguimiento.
   *Produce:* el set tier 1, marcado dentro de la lista de consultas.

5. **Haz la comprobación de citas de la competencia.** Lanza cada consulta tier 1 en ChatGPT, Perplexity y Google (mira el AI Overview). En cada respuesta, apunta: si nombra a la empresa, qué competidores nombra y qué fuentes cita (la web de la empresa, la de un competidor o un tercero como una web de reseñas o un listado). Cita el texto de la respuesta; la cita es la prueba.
   *Produce:* una tabla de base de citas y una lista de páginas de terceros que salen citadas una y otra vez sin mencionar a la empresa.

6. **Encuentra los huecos.** Si tienes un conector de búsqueda web o de rastreo de páginas, úsalo para listar las páginas de cada competidor y etiquetarlas por clúster y etapa del funnel; si no, la búsqueda web normal con consultas `site:` sirve. Marca los clústeres donde citan a los competidores y la empresa no tiene nada, y los que nadie cubre bien.
   *Produce:* una tabla de cobertura clúster por competidor y una lista de huecos ordenada.

7. **Monta la cola de artículos.** Para cada consulta objetivo, comprueba primero si la empresa ya posiciona por ella (Search Console, consulta exacta). Si posiciona, el trabajo es ACTUALIZAR esa página en vez de CREAR una nueva. Dale a cada elemento un título concreto, una consulta principal, su clúster, la etapa del funnel y el tipo de página. Empieza por la parte baja del funnel: páginas de alternativas y comparativas, luego integraciones, luego guías prácticas y definiciones.
   *Produce:* la tabla de la cola.

8. **Reparte 90 días.** Asigna la cola a meses según el número de publicaciones del paso 1. El mes 1 empieza con comparativas y los huecos más grandes. Añade como línea propia las colocaciones en terceros del paso 5: entrar en un listado que los motores ya citan puede rendir más que una página nueva.
   *Produce:* un calendario mensual y una tabla de totales.

9. **Define el control mensual de visibilidad.** Una vez al mes, vuelve a lanzar el set tier 1 en los mismos motores y apunta tres cosas por clúster: tasa de mención (porcentaje de respuestas que nombran a la empresa), cuota de citas por propietario (web propia, competidor, tercero) y la lectura del relato. Para la lectura del relato, mira unas 10 respuestas por clúster y marca cada una en rojo, ámbar o verde según tres preguntas: categoría correcta, grupo de comparación correcto, «para quién no es» correcto. Da una banda por clúster, nunca una puntuación; 10 respuestas son muy pocas para un número. Cada rojo se convierte en un brief de actualización para `/aeo-content`.
   *Produce:* una plantilla de una página para el control mensual.

## Cómo se ve un buen resultado

- Cada clúster se remonta a un dolor del comprador con nombre y a una capacidad real del producto.
- Las consultas se leen como una persona que escribe una pregunta, no como trozos de keywords.
- El set tier 1 es lo bastante pequeño para leerlo a mano.
- La base de citas recoge respuestas reales y nombra el motor y la fecha.
- Cada volumen está marcado `[VERIFICADO: fuente]` o `[ESTIMADO]`.
- La cola tiene títulos concretos y la marca ACTUALIZAR o CREAR, no categorías de temas.
- Las cuentas mensuales cuadran y coinciden con el número de publicaciones.

## Errores que evitar

- Empezar por una herramienta de keywords en vez de por los dolores del comprador. Consigues tráfico que nunca compra.
- Seguir cientos de consultas. El control mensual deja de poder leerse.
- Planificar trabajo técnico específico para IA (archivos llms.txt, marcado «preparado para IA») en lugar de páginas y colocaciones. Google dice que los AI Overviews no tienen requisitos extra más allá de la búsqueda normal.
- Escribir una página nueva para una consulta por la que el sitio ya posiciona.
- Dar la lectura del relato como porcentaje.

## Al terminar

Guarda en `outputs/seo-aeo/MMAA-aeo-strategy.md` (ej. `1126-aeo-strategy.md`). Si ya existe un plan actual sin fecha para este tema, propón los cambios en ese archivo en vez de duplicarlo.

Estructura del archivo:
1. Resumen: 2-3 frases y una tabla de tipos de página con su número.
2. Clústeres: clúster, dolor, capacidad, etapa.
3. Set tier 1 y base de citas.
4. Huecos: tabla de cobertura y lista ordenada.
5. Cola de artículos: título, consulta principal, clúster, etapa, tipo de página, ACTUALIZAR o CREAR.
6. Calendario de 90 días, con los objetivos de colocación en terceros.
7. Plantilla del control mensual de visibilidad.

Evidencia:
- Cada respuesta de un motor va citada textual, con motor y fecha.
- Cada volumen lleva `[VERIFICADO: fuente]` o `[ESTIMADO]`; cualquier otra suposición, `[INFERIDO]`.
- Las citas de llamadas o transcripciones van textuales y con hablante; enmascara nombres, emails y teléfonos de clientes finales antes de guardar (regla `.claude/rules/pii-redaction.md`).
- Las cifras propias de la empresa salen solo de `context/docs/pruebas-y-casos.md`.

Siguiente paso: lanza `/aeo-content` con el primer elemento de la cola y `/schema-markup` en cada página según salga.
