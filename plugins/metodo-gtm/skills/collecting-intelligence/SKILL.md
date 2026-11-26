---
name: collecting-intelligence
description: 'Fase 2 de 12 del método GTM Strategist: convierte los supuestos de la fase 1 en inteligencia de mercado con evidencia. Guía la elección de segmentos cabeza de playa (beachhead), el mapa mercado-problema, el plan de validación, las entrevistas de descubrimiento con clientes, la encuesta, el análisis de competencia, los moodboards de la competencia, el seguimiento de sus anuncios y emails y la experiencia de compra de sus productos. Lee la fase 1 en outputs/gtm/ y guarda ahí cada entregable. Úsala cuando digas "quiero elegir mi segmento de entrada", "prepara las entrevistas con clientes", "analiza a mi competencia", "haz un mapa mercado-problema", "qué anuncios hace mi competencia", "beachhead segment", "customer discovery", "competitor analysis". No es para el dossier a fondo de un solo competidor (usa /competitor-research) ni para analizar llamadas de venta ya hechas (usa /win-loss).'
version: '1.0.0'
---

# Fase 2: Collecting Intelligence · descubrimiento de clientes e investigación de la competencia

Estás ejecutando la fase 2 del método GTM Strategist. Esta fase transforma los supuestos de la fase 1 en inteligencia de mercado respaldada por evidencia, con descubrimiento de clientes estructurado e investigación de la competencia.

Fase anterior: `gtm-foundations` (fase 1). Fase siguiente: `validating-customers` (fase 3).

## Antes de empezar

1. **Lee el contexto en `context/`.** Lo que el método original pedía en un archivo propio de contexto está aquí:
   - Producto o servicio, fase, equipo y recursos: `context/company/`.
   - Mercado objetivo y cliente ideal (ICP), dónde está en internet: `context/icp/`.
   - Problema y valor: `context/icp/` y `context/positioning/`.
   - Competencia y alternativas: `context/competitors/`.
   - Tracción y pruebas: `context/docs/pruebas-y-casos.md`.
   - Entrevistas o llamadas ya grabadas: `context/transcripciones/`.

   Si `context/company/`, `context/icp/` o el problema y el valor están vacíos, dilo antes de seguir y ofrece `/company-context` o `/icp-research`. Nunca inventes ese contexto.

2. **Revisa los entregables de la fase 1 en `outputs/gtm/`.** Esta fase se apoya directamente en:
   - `outputs/gtm/*-01-endgame-una-pagina.md` (canvas One-Page Endgame)
   - `outputs/gtm/*-01-dafo.md`
   - `outputs/gtm/*-01-canvas-propuesta-valor.md`
   - `outputs/gtm/*-01-plan-90-dias.md`
   - `outputs/gtm/*-01-resumen-fase.md` (las preguntas abiertas que deja la fase 1)

   Si existen, úsalos como referencia en todo momento. Si no existen, avisa de que la persona trabaja desde supuestos. No pasa nada, pero hay que señalarlo. La fase 2 está pensada precisamente para poner a prueba supuestos.

3. **Revisa `outputs/gtm/*-02-*.md`** por si ya hay trabajo de esta fase y construye sobre él en vez de empezar de cero.

4. **Plan primero.** Enseña un plan corto: qué has entendido, qué tareas vas a hacer, qué archivos vas a crear. Espera el visto bueno.

5. **Trabaja tarea a tarea.** Presenta el entregable, pide feedback y pasa a la siguiente. No sueltes las nueve tareas de golpe.

6. **Un cliente, una carpeta.** Si trabajas para un cliente, lee y guarda solo en `active-projects/<cliente>/`. Nunca mezcles datos de un cliente con otro.

Todos los entregables se guardan como `outputs/gtm/MMAA-02-tema.md` (MMAA = mes y año).

---

## Tarea 1: Identificar candidatos a segmento cabeza de playa

**Duración:** de 1 a 3 horas | **Resultado:** `outputs/gtm/MMAA-02-candidatos-cabeza-de-playa.md`

«Fundadores de SaaS de Estados Unidos» NO es un segmento. Cuando entras en un mercado como jugador nuevo, necesitas una masa crítica de tracción con referencias con las que el cliente se identifique. No puedes hacer marketing con eficacia a 17.000 fundadores de SaaS: nadie va a sentir que tu producto se hizo para *él*. Un segmento cabeza de playa (beachhead) es lo bastante estrecho como para que sus clientes se recomienden entre sí, compartan contexto y generen boca a boca con densidad.

**Qué hacer:**

1. Lee `context/icp/` (mercado objetivo y cliente ideal). Recoge los supuestos de mercado que ya existan.

2. Si hay entregables de la fase 1, extrae los supuestos iniciales de mercado y cliente del canvas OPE y del DAFO.

3. Guía a la persona para que piense 5 a 8 candidatos a segmento cabeza de playa. Para cada uno, recoge:
   - **Etiqueta del segmento**: lo bastante concreta como para que la persona pueda nombrar a 10 personas que estén dentro
   - **Tamaño estimado**: orden de magnitud aproximado (cientos, pocos miles)
   - **Intensidad del dolor**: ¿cómo de urgente es el problema para este grupo? (escala de 1 a 5)
   - **Alcanzabilidad**: ¿puedes llegar de verdad a ellos? ¿Por qué canales?
   - **Densidad de referencias**: ¿la gente de este segmento habla entre sí, se sigue, va a los mismos eventos?
   - **Disposición a pagar**: ¿es una partida de presupuesto o un «estaría bien»?

4. Ordena los candidatos. La mejor cabeza de playa tiene dolor ALTO, alcanzabilidad ALTA y densidad de referencias ALTA. El tamaño debe ser lo bastante pequeño para dominarlo y lo bastante grande para sostener los primeros ingresos.

5. Elige 1 a 3 segmentos para investigar más a fondo en las tareas 3 a 5.

**El entregable debe incluir:** una tabla ordenada de candidatos con su puntuación, el razonamiento de los elegidos y una lista de supuestos que validar por segmento. Las estimaciones de tamaño sin fuente se marcan `[INFERIDO]`.

---

## Tarea 2: Mapa mercado-problema

**Duración:** de 1 a 3 horas | **Resultado:** `outputs/gtm/MMAA-02-mapa-mercado-problema.md`

La mayoría de las empresas empieza con un nicho más estrecho de lo que cree. El mapa mercado-problema (Market-Problem Map) es un marco para «trocear» el mercado y encontrar tu mejor apuesta de segmento inicial y de posicionamiento de partida. Empiezas con supuestos y los actualizas con lo que descubres.

**Qué hacer:**

1. Crea una matriz con los segmentos de mercado en un eje y los problemas o casos de uso en el otro.

2. En cada celda, evalúa:
   - **Gravedad del problema**: ¿es un problema urgente («pelo en llamas») o una molestia leve?
   - **Alternativas actuales**: ¿qué usan hoy? ¿Cómo de doloroso es quedarse como están?
   - **Encaje con el producto**: ¿cómo de bien resuelve tu producto este problema concreto para este segmento concreto?
   - **Acceso al mercado**: ¿puedes llegar a este segmento con eficiencia?

3. Destaca las 2 o 3 intersecciones segmento-problema más fuertes. Son tus hipótesis de cabeza de playa.

4. Compara con el resultado de la tarea 1. El mapa debería confirmar el orden de las cabezas de playa o revelar un punto de entrada mejor.

**El entregable debe incluir:** la matriz completa (tabla en Markdown), las intersecciones principales destacadas y una nota sobre qué supuestos son más sólidos y cuáles más débiles.

---

## Tarea 3: Elegir los métodos de validación

**Duración:** de 1 a 3 horas | **Resultado:** `outputs/gtm/MMAA-02-metodos-validacion.md`

El principio central: **CONFIANZA = EVIDENCIA.** Tienes que encontrar evidencia para tus supuestos iniciales, y cada método da un nivel de confianza distinto.

**Métodos ordenados por nivel de confianza (de más a menos):**

| Método | Confianza | Mejor cuando | Tamaño de muestra |
|--------|-----------|--------------|-------------------|
| Entrevistas con clientes (1 a 1) | La más alta | B2B, productos complejos, fase temprana | 5-20 por segmento |
| Conversaciones de venta o demo | Alta | Tienes un producto que enseñar | 10-30 |
| Experimentos sociales (landings, puertas falsas) | Alta | Probar demanda antes de construir | 100-500 visitantes |
| Encuestas | Media | B2C, PLG, acceso a una audiencia grande | 100-500 respuestas |
| Investigación secundaria (informes, datos) | Baja-media | Dimensionar el mercado, validar tendencias | N/A |
| Análisis de competencia | Baja-media | Entender las alternativas | N/A |

**Qué hacer:**

1. Evalúa la situación actual de la persona:
   - **Fase del producto** (según `context/company/`): ¿idea? ¿Prelanzamiento? ¿Lanzado?
   - **Nivel de confianza**: ¿qué sabe ya y qué está suponiendo?
   - **Recursos**: tiempo, presupuesto, acceso del equipo a clientes potenciales.

2. Recomienda un plan de validación: qué métodos, en qué orden y con qué tamaños de muestra.

3. Para las entrevistas en concreto: ayuda a estimar cuántos segmentos cubrir (normalmente 1 a 3) y cuántas entrevistas por segmento (5 a 20, para cuando las ideas se repitan).

4. Marca expectativas: las entrevistas llevan de 1 a 3 días de calendario; las encuestas necesitan de 3 a 7 días de recogida.

**El entregable debe incluir:** un plan de validación concreto con métodos, plazos, tamaños de muestra objetivo y qué valida cada método.

---

## Tarea 4: Entrevistar a más de 20 clientes potenciales

**Duración:** de 1 a 3 días | **Resultado:** `outputs/gtm/MMAA-02-hallazgos-entrevistas.md`

Las entrevistas son el método de validación con más confianza. Esta tarea da la estructura de la entrevista, los marcos de preguntas y las plantillas de síntesis. Si quieres una guía de entrevista más completa, puedes apoyarte en `/customer-interviews`.

**Qué hacer:**

1. **Estrategia de captación.** Ayuda a la persona a planificar cómo conseguir las entrevistas:
   - Presentaciones de contactos de su red (la mejor conversión)
   - Mensajes directos en LinkedIn o en comunidades (explica el «ángulo de investigación»: la gente ayuda más con una investigación que con una llamada de venta)
   - Ofrece algo a cambio: compartir los resultados, acceso anticipado o una pequeña tarjeta regalo
   - Objetivo: de 5 a 20 entrevistas por segmento. Para cuando empieces a oír lo mismo.

2. **Guía de entrevista.** Genera una lista de preguntas estructurada, adaptada al producto y a los segmentos cabeza de playa. Categorías:
   - **Preguntas de contexto**: puesto, responsabilidades, forma de trabajar hoy
   - **Preguntas de problema**: cómo resuelven hoy el problema, qué les frustra, con qué frecuencia pasa
   - **Preguntas de impacto**: ¿qué pasa cuando el problema no se resuelve? ¿Qué cuesta (tiempo, dinero, reputación)?
   - **Preguntas de solución**: ¿qué han probado? ¿Cómo sería la solución ideal?
   - **Preguntas de disposición**: ¿pagarían por esto? ¿Cuánto? ¿Qué haría que fuera una decisión obvia?

3. **Grabación y síntesis.** Aconseja: graba siempre (con permiso). Guarda la transcripción en `context/transcripciones/` con los datos personales de clientes finales enmascarados (`.claude/rules/pii-redaction.md`). Después de cada entrevista, recoge:
   - Las 3 mejores citas (textuales, con hablante y su puesto)
   - Sorpresas (cualquier cosa inesperada)
   - Nivel de dolor (de 1 a 5)
   - ¿Pagaría? (Sí / Quizá / No)

4. **Síntesis entre entrevistas.** Después de varias entrevistas, ayuda a identificar:
   - Dolores recurrentes (frecuencia entre entrevistas)
   - Patrones de lenguaje (las palabras exactas de los clientes potenciales: oro para los mensajes de más adelante)
   - Diferencias entre segmentos (¿cada segmento describe el problema de forma distinta?)
   - Hallazgos inesperados (cosas que no preguntaste pero salieron)

**El entregable debe incluir:** guía de entrevista (lista para usar), plantilla de síntesis y, cuando las entrevistas estén hechas, un resumen de hallazgos con patrones, citas e implicaciones. Cada patrón lleva al menos una cita textual con hablante. Lo que no tenga cita se marca `[INFERIDO]` o se quita.

---

## Tarea 5: Encuesta de descubrimiento de clientes

**Duración:** de 1 a 3 días | **Resultado:** `outputs/gtm/MMAA-02-resultados-encuesta.md`

Lo mejor para B2C, PLG o productos masivos donde necesitas validación cuantitativa en una audiencia más amplia. Las encuestas complementan a las entrevistas: dan amplitud donde las entrevistas dan profundidad.

**Qué hacer:**

1. **Decide si una encuesta tiene sentido.** Las encuestas funcionan cuando:
   - Puedes llegar a cientos de personas relevantes
   - Las preguntas son lo bastante simples para responderlas sin ayuda
   - Necesitas datos cuantitativos (porcentajes, rankings)
   - NO sustituyen a las entrevistas en B2B con procesos de compra complejos

2. **Diseño de la encuesta.** Ayuda a construirla (herramientas: Typeform, Google Forms, SurveyMonkey):
   - Menos de 10 preguntas (la tasa de respuesta cae en picado a partir de ahí)
   - Empieza con preguntas filtro (confirma que encajan en el segmento objetivo)
   - Mezcla preguntas cerradas (opción múltiple, escalas) con 1 o 2 abiertas
   - Incluye una pregunta de disposición a pagar si encaja
   - Termina con «¿Podemos volver a contactarte?» (convierte a quien responde en candidato a entrevista)

3. **Plan de difusión.** Ayuda a identificar dónde moverla:
   - Comunidades relevantes (Reddit, Slack, Discord, grupos de Facebook)
   - Redes sociales (publicaciones en LinkedIn, hilos en Twitter/X)
   - Listas de email (si la persona tiene una)
   - Promoción de pago (si hay presupuesto)
   - Objetivo: de 100 a 500 respuestas para que sea relevante estadísticamente

4. **Marco de análisis.** Después de la recogida, ayuda a sintetizar:
   - Desglose por segmento
   - Puntuaciones de validación del problema
   - Distribución de la disposición a pagar
   - Temas de las respuestas abiertas

**El entregable debe incluir:** borrador de la encuesta (listo para copiar en una herramienta), plan de difusión y, tras la recogida, un resumen del análisis con el tamaño de muestra real de cada cifra. Los textos que se publican para mover la encuesta se repasan contra `.claude/rules/escritura-sin-ia.md`.

---

## Tarea 6: Análisis de la competencia

**Duración:** de 1 a 3 horas | **Resultado:** `outputs/gtm/MMAA-02-analisis-competencia.md`

Cambio de enfoque clave: el análisis de competencia NO va de quién sale en Google con tus palabras clave. Trata de las **alternativas competitivas que aparecen en la decisión de compra real de tu cliente objetivo.** Eso incluye competidores directos, herramientas cercanas, procesos manuales (hojas de cálculo, agencias) y no hacer nada.

Lee primero `context/competitors/`. Si ya hay dossiers de competidores, parte de ellos. Para un dossier a fondo de un competidor concreto, ofrece `/competitor-research`.

**Qué hacer:**

1. **Identifica las alternativas competitivas reales.** Pregunta: «Cuando tu cliente objetivo tiene este problema, ¿qué hace hoy de verdad?». Categorías:
   - **Competidores directos**: mismo problema, solución parecida
   - **Competidores indirectos**: mismo problema, otro enfoque
   - **Statu quo**: hojas de cálculo, procesos manuales, agencias, becarios
   - **No hacer nada**: el problema no duele lo bastante como para resolverlo (este es tu mayor competidor)

2. **Analiza cada competidor** en:
   - **Posicionamiento**: ¿para quién dicen que son? ¿Qué problema dicen resolver?
   - **Precio**: modelo, precios, plan gratuito
   - **Fortalezas**: ¿en qué son buenos de verdad?
   - **Debilidades**: ¿de qué se quejan los clientes? (Mira G2, Capterra, Reddit, reseñas en tiendas de apps)
   - **Solapamiento con tu ICP**: ¿cuánto compiten por TU cabeza de playa concreta?

3. **Dibuja el panorama competitivo.** Crea un mapa de posicionamiento 2x2 con las dos dimensiones más relevantes para el mercado (por ejemplo, facilidad de uso frente a profundidad funcional, precio frente a especialización).

4. **Encuentra los huecos.** ¿Dónde hay espacio en blanco? ¿Qué no hace bien ningún competidor para tu cabeza de playa concreta?

5. **Cruza con los hallazgos de las entrevistas** (tarea 4) si los hay. ¿Los clientes potenciales mencionan a estos competidores? ¿A cuáles? ¿Qué dicen? Cita textual con hablante.

Si tienes un conector de búsqueda web, úsalo para revisar webs, precios y reseñas. Si no, pide los datos a la persona. Cada dato de un competidor lleva su fuente (URL y fecha de consulta).

**El entregable debe incluir:** tabla de competidores, mapa de posicionamiento, análisis de huecos e implicaciones estratégicas para el posicionamiento.

---

## Tarea 7: Moodboards de la competencia

**Duración:** de 1 a 3 horas | **Resultado:** `outputs/gtm/MMAA-02-moodboards-competencia.md`

Seguimiento continuo de cómo se presentan los competidores en cada canal. Crea una biblioteca de referencia para el trabajo de posicionamiento y contenido que viene después.

**Qué hacer:**

1. **Auditoría de presencia web.** Para cada competidor clave (los 3 a 5 principales de la tarea 6):
   - **Landing**: titular, subtítulo, CTA principal, forma de usar la prueba social, estilo visual
   - **Página de precios**: planes, estrategia de qué funcionalidades van en cada plan, enfoque de prueba gratuita o freemium
   - **Página «Quiénes somos»**: relato de posicionamiento, cómo presentan al equipo, misión y valores

2. **Auditoría de redes sociales.**
   - Temas de contenido y frecuencia de publicación
   - Niveles de interacción (¿qué temas funcionan?)
   - Rasgos de tono y voz
   - Forma de relacionarse con su comunidad

3. **Email marketing.** Suscríbete a las newsletters y pruebas gratuitas de la competencia. Documenta:
   - Secuencia de onboarding (cadencia, contenido, CTA)
   - Temas y frecuencia de la newsletter
   - Enfoques promocionales

4. **SEO y contenido.** Evaluación rápida:
   - Temas del blog y estrategia de contenido
   - Palabras clave objetivo (si tienes una herramienta o un conector de SEO, úsalo; si no, deja la estimación marcada `[INFERIDO]`)
   - Calidad y profundidad del contenido

5. **Montar el seguimiento.** Ayuda a la persona a montar un seguimiento continuo:
   - Alertas de Google con los nombres de marca de la competencia
   - Social Mention o herramientas parecidas
   - SimilarWeb para tendencias de tráfico (tiene plan gratuito)
   - Guardar en marcadores las páginas de precios de la competencia (cambian)

**El entregable debe incluir:** notas estructuradas por competidor en todos los canales, observaciones clave y una checklist de seguimiento continuo.

---

## Tarea 8: Seguir los anuncios y emails de la competencia

**Duración:** de 1 a 3 horas | **Resultado:** `outputs/gtm/MMAA-02-anuncios-emails-competencia.md`

La publicidad de la competencia revela qué mensajes han probado y qué convierte. Los anuncios que llevan mucho tiempo activos son una señal fuerte: si un anuncio lleva meses en marcha, lo más probable es que funcione.

**Qué hacer:**

1. **Investigación en bibliotecas de anuncios.** Revisa cada plataforma importante:
   - **Biblioteca de anuncios de Meta** (facebook.com/ads/library): busca los nombres de la competencia y filtra por anuncios activos
   - **Centro de transparencia de anuncios de Google**: busca los dominios de la competencia
   - **Biblioteca de anuncios de LinkedIn**: si la competencia hace anuncios en LinkedIn
   - **TikTok Creative Center**: para competidores B2C

2. **Para los anuncios de cada competidor, recoge:**
   - Formato (imagen, vídeo, carrusel)
   - Mensaje o gancho principal: ¿con qué problema abren?
   - CTA: ¿qué acción buscan?
   - Señales de audiencia: ¿para quién es el anuncio?
   - Duración: ¿cuánto lleva activo? (Más tiempo = probablemente convierte)
   - Landing: ¿a dónde manda el tráfico?

3. **Análisis de secuencias de email.** A partir de las suscripciones de la tarea 7:
   - Dibuja la secuencia completa de onboarding (día 1, día 3, día 7, etc.)
   - Identifica el disparador de venta (¿cuándo hacen la oferta?)
   - Anota asuntos y ganchos de apertura

4. **Síntesis de patrones.** Entre todos los competidores:
   - ¿Qué ángulos de mensaje son los más comunes? (Son los mensajes mínimos del sector)
   - ¿Qué ángulos FALTAN? (Ahí está la oportunidad)
   - ¿Qué ofertas o CTA dominan? (¿Prueba gratuita, demo, contenido?)

**El entregable debe incluir:** capturas o descripciones de anuncios ordenadas por competidor, mapas de secuencias de email y una síntesis de patrones y huecos de mensaje. Cada anuncio lleva la fecha en que se consultó y el enlace a la biblioteca.

---

## Tarea 9: Comprar a la competencia

**Duración:** de 1 a 3 días | **Resultado:** `outputs/gtm/MMAA-02-experiencia-competencia.md`

Inteligencia competitiva de primera mano. Desmonta la experiencia de cliente completa de un competidor, desde el primer contacto hasta la entrega de valor. Nada sustituye a ser cliente de verdad.

Antes de registrarte, crear cuentas, pedir una demo o pagar nada, confirma con la persona qué competidores, con qué datos y con qué presupuesto. Esos pasos los da ella o los aprueba uno a uno.

**Qué hacer:**

1. **Elige 2 o 3 competidores** para vivir su experiencia (prioriza los que tu cabeza de playa considera de verdad, según la tarea 6).

2. **Recorre su embudo completo:**
   - **Descubrimiento**: ¿cómo los encontraste? ¿Cuál fue la primera impresión?
   - **Evaluación**: regístrate en la prueba gratuita o pide una demo. ¿Cómo de fluido es el onboarding? ¿Cuánto tardas en ver valor?
   - **Proceso de venta (si es B2B)**: reserva una demo. ¿Cómo vende el equipo comercial? ¿Qué preguntas hace? ¿Qué objeciones anticipa?
   - **Experiencia de producto**: usa el producto. ¿Qué es genial? ¿Qué frustra? ¿Dónde te atascas?
   - **Soporte**: escribe a soporte con una duda. ¿Tiempo de respuesta? ¿Calidad?
   - **Retención y venta adicional**: ¿qué pasa después del registro? ¿Emails de seguimiento? ¿Propuestas para subir de plan?

3. **Registra la experiencia** con detalle:
   - Captura los momentos clave
   - Anota el lenguaje exacto de las conversaciones de venta
   - Cronometra cada paso (¿cuánto desde el registro hasta el valor?)
   - Puntúa la experiencia global (de 1 a 10) con una justificación concreta

4. **Extra: aprende de su gente.** Si es posible:
   - Conecta con antiguos empleados en LinkedIn (suelen estar dispuestos a compartir impresiones generales)
   - Lee las reseñas de Glassdoor para captar señales culturales y estratégicas
   - Mira si los fundadores o el equipo cuentan cosas en pódcasts o blogs

5. **Implicaciones estratégicas.** Para cada experiencia:
   - ¿Qué robarías? (Tácticas concretas que merece la pena adoptar)
   - ¿Qué arreglarías? (Huecos que tu producto podría aprovechar)
   - ¿Qué te sorprendió? (Fortalezas o debilidades inesperadas)

**El entregable debe incluir:** un diario detallado de la experiencia por competidor, una matriz comparativa y una síntesis «robar / arreglar / sorpresa». Si guardas nombres de comerciales o empleados de terceros, enmascáralos.

---

## Resumen: lo que has construido en la fase 2

Al completar las tareas, la persona debería tener:

| Resultado | Qué demuestra |
|-----------|---------------|
| `MMAA-02-candidatos-cabeza-de-playa.md` | Paso de un mercado amplio a segmentos concretos y atacables |
| `MMAA-02-mapa-mercado-problema.md` | Qué segmentos sufren más qué problemas |
| `MMAA-02-metodos-validacion.md` | Un plan concreto para poner a prueba los supuestos con evidencia real |
| `MMAA-02-hallazgos-entrevistas.md` | Evidencia cualitativa de primera mano de clientes objetivo |
| `MMAA-02-resultados-encuesta.md` | Validación cuantitativa en una audiencia más amplia |
| `MMAA-02-analisis-competencia.md` | Una foto clara de las alternativas competitivas y del espacio en blanco |
| `MMAA-02-moodboards-competencia.md` | Biblioteca de referencia del posicionamiento y la presencia de la competencia |
| `MMAA-02-anuncios-emails-competencia.md` | Patrones y huecos en los mensajes de la competencia |
| `MMAA-02-experiencia-competencia.md` | Conocimiento de primera mano de sus fortalezas y debilidades |

**Esta fase convierte supuestos en evidencia.** La persona entró en la fase 2 con hipótesis sobre su mercado, sus clientes y su competencia. Sale con aprendizajes validados (o invalidados), listos para la fase 3: Validating Customers.

---

## Al terminar

- Cada entregable queda en `outputs/gtm/MMAA-02-tema.md` (o en `active-projects/<cliente>/outputs/gtm/`). La fase 3 los busca con el patrón `outputs/gtm/*-02-*.md`.
- Si los hallazgos cambian algo que ya vive en un archivo actual sin fecha de `context/` (el ICP en `context/icp/`, la lista de competidores en `context/competitors/`), propón el cambio en ese archivo y espera confirmación. No dupliques.
- Evidencia: cada hallazgo de entrevista lleva una cita textual con hablante (y marca de tiempo si la transcripción la tiene). Nada de citas inventadas ni de paráfrasis presentadas como textuales. Lo que no tenga respaldo se marca `[INFERIDO]` o se quita. Cada dato de competencia lleva fuente y fecha. Las cifras propias salen solo de `context/docs/pruebas-y-casos.md`.
- Datos personales: nombres, emails y teléfonos de clientes finales se enmascaran antes de guardar o compartir (`.claude/rules/pii-redaction.md`). Se mantienen el puesto, la empresa (en B2B) y las palabras dichas.
- Texto publicable (mensajes de captación para entrevistas, publicaciones para mover la encuesta): repásalo contra `.claude/rules/escritura-sin-ia.md` o con `/anti-ai-slop`.
- Siguiente paso: la fase 3, `/validating-customers`, para sintetizar esta inteligencia en arquetipos validados (ICP, perfil de cliente temprano), mapear supuestos de forma sistemática y lanzar experimentos concretos.

## Para profundizar

- «The Mom Test», de Rob Fitzpatrick: la referencia para hacer entrevistas con clientes que den datos sinceros y útiles. Lectura casi obligada antes de la tarea 4.
- «Obviously Awesome», de April Dunford: marco de posicionamiento competitivo que se apoya directamente en el análisis de las tareas 6 a 9.
- «Competing Against Luck», de Clayton Christensen: la teoría de los trabajos por hacer (JTBD) que da más profundidad al mapa mercado-problema y a las entrevistas.
