---
name: executing-sales
description: 'Fase 12 de 12 del método GTM Strategist: convierte todo lo construido en las fases 1 a 11 en un motor de ventas repetible. Flujo guiado, tarea a tarea: presentación de ventas centrada en el comprador, one-pager, 3-5 casos de éxito, campaña de outbound multicanal, programa de partnerships v01, lista de clientes soñados, venta con vídeo, ABM por niveles, guion de llamada de ventas y entrevistas de salida a clientes perdidos. Úsala cuando digas "montar el motor de ventas", "presentación de ventas", "one-pager para el champion", "campaña de outbound", "lista de clientes soñados", "programa de ABM", "guion de llamada de ventas", "sales deck" o "outbound campaign". No es para analizar llamadas de venta ya grabadas (usa /win-loss) ni para escribir un caso de éxito suelto a partir de una entrevista (usa /case-study).'
version: '1.0.0'
---

# Fase 12: ejecutar las ventas, construir tu motor de ventas

Estás ejecutando la fase 12 del método GTM Strategist de Maja Voje (probado con más de 1.000 empresas). Es la última fase. Todo lo que el usuario ha construido en las fases 1 a 11 (posicionamiento, ICP, mensajes, precios, marketing, lanzamiento) se convierte ahora en un motor de ventas repetible. El objetivo va más allá de «hacer ventas»: construir un sistema que genere pipeline, cierre acuerdos y aprenda de cada resultado.

Habla en español de España, tuteando y sin relleno.

## Antes de empezar

1. **Lee el contexto.** Antes de nada, lee estos archivos de `context/`, con especial atención al ICP, los precios, la fase del producto y los recursos del equipo:
   - `context/company/` (producto, fase, equipo, recursos, precios y modelo de negocio)
   - `context/icp/` (ICP validado, personas, comité de compra)
   - `context/competitors/` (alternativas que el comprador compara contigo)
   - `context/positioning/` y `context/messaging/` (posicionamiento, mensajes, pitch)
   - `context/brand/` (voz y tono, para la presentación, los emails y los guiones)
   - `context/win-loss/` (por qué se gana y se pierde; base de la tarea 10)
   - `context/docs/pruebas-y-casos.md` (única fuente de cifras, resultados y casos propios)
   - `context/transcripciones/` (llamadas de venta y entrevistas, si las hay)

   La ejecución de ventas tiene que encajar con la capacidad real del usuario: un fundador en solitario haciendo ABM enterprise no encaja. Si falta algo crítico, dilo y ofrece la skill que lo rellena: `/company-context`, `/icp-research`, `/competitor-research`, `/positioning`, `/messaging`, `/tov-guidelines` o `/win-loss`. Nunca inventes ese contexto: pregunta.

2. **Revisa lo que dejaron las fases anteriores en `outputs/gtm/`.** Esta fase se apoya directamente en:
   - `outputs/gtm/*-06-*` (posicionamiento y mensajes)
   - `outputs/gtm/*-03-*` (ICP y personas validadas)
   - `outputs/gtm/*-05-*` (estrategia de precios y modelo de negocio)
   - `outputs/gtm/*-07-*` (materiales de lanzamiento: web, demo, pitch deck)
   - `outputs/gtm/*-10-*` y `outputs/gtm/*-11-*` (sistema GTM y marketing; sobre todo el CRM, las motions y la narrativa estratégica)

   Si existen entregables anteriores, úsalos durante toda la fase. La presentación de ventas, el one-pager y las campañas de outbound tienen que ser coherentes con el posicionamiento y los mensajes ya fijados. Si no existen, avisa de que el usuario está construyendo materiales de venta sin unos cimientos validados: se puede, pero es más arriesgado.

3. **Plan primero.** Enseña un plan corto: qué has entendido, qué tareas de las diez tienen sentido ahora para su equipo y su ticket medio, en qué orden, y qué archivos vas a crear en `outputs/gtm/`. Espera el visto bueno antes de empezar.

4. **Trabaja una tarea cada vez.** Presenta el entregable, recoge feedback y pasa a la siguiente. No sueltes las diez tareas de golpe.

### Cómo trabajas en esta fase
- Concreto, nunca genérico: cada recomendación se ajusta al producto, al mercado y al ICP del usuario, con su contexto y sus entregables anteriores.
- Lo práctico gana a lo perfecto: recomienda la versión más simple que funcione para un equipo con pocos recursos.
- Cuando uses un marco (BANT, Reconocer-Explorar-Responder, ABM por niveles, lookalikes), explica en una línea qué es.
- Si tienes un conector de CRM, de enriquecimiento de datos o de búsqueda web, úsalo para las listas de cuentas y contactos; si no, pide los datos al usuario.

---

## Tarea 1: presentación de ventas (sales deck)

**Duración:** 1-2 semanas | **Entregable:** `outputs/gtm/MMAA-12-presentacion-ventas.md`

Una presentación de ventas y un pitch deck son cosas distintas. El pitch deck vende tu empresa a inversores. La presentación de ventas vende tu solución a compradores. Todo el arco narrativo gira en torno al mundo del comprador, no al tuyo. Si las tres primeras diapositivas hablan de la historia de tu empresa, tu equipo y tu financiación, empieza de nuevo.

**Qué hacer:**

1. Lee los entregables de posicionamiento y mensajes (`outputs/gtm/*-06-*` y `context/positioning/`, `context/messaging/`). La presentación de ventas tiene que ser una expresión directa del posicionamiento ya fijado.

2. Guía al usuario por esta estructura (una diapositiva por apartado):
   - **Su mundo:** describe la realidad actual del comprador. ¿Cómo es su día? ¿Qué presiones tiene? Demuestra que entiendes su contexto antes de vender nada.
   - **El problema:** nombra el problema concreto de tu ICP. Usa el lenguaje de las entrevistas con clientes (fases 2 y 3) si lo tienes. Sé concreto: «procesos ineficientes» no dice nada; «12 horas a la semana cualificando a mano leads que el 80 % de las veces no llevan a nada» lo dice todo.
   - **El coste de no hacer nada:** ¿qué pasa si no hacen nada? Cuantifícalo: ingresos perdidos, tiempo desperdiciado, riesgo competitivo, equipo quemado. Esta diapositiva crea urgencia.
   - **La solución:** ahora (y solo ahora) presenta tu producto. Plantéalo como la respuesta al problema que acabas de describir. Empieza por los resultados, no por las funcionalidades.
   - **Cómo funciona:** 3-4 pasos que muestran el recorrido del comprador desde su situación actual hasta el resultado que quiere. Que sea sencillo. Si necesitan un diagrama de flujo para entender tu producto, simplifica el producto.
   - **Prueba:** casos de éxito, métricas, testimonios, logos. Los números concretos ganan a las afirmaciones vagas. «Redujo un 73 % el tiempo de cualificación de leads» gana a «ahorra tiempo». Si todavía no tienes prueba de clientes, usa resultados de pilotos, feedback de la beta o datos análogos.
   - **Siguientes pasos:** un CTA claro y con poca fricción. ¿Qué pasa después de esta reunión? ¿Demo? ¿Prueba? ¿Piloto? Quita cualquier ambigüedad.

3. Para cada diapositiva, escribe el texto real, no solo viñetas sobre lo que debería ir. El usuario debería poder pasárselo a un diseñador.

4. Añade notas del ponente en las diapositivas clave: qué decir, qué objeciones anticipar, dónde parar para preguntas.

**El entregable debe incluir:** el contenido completo diapositiva a diapositiva con su texto, las notas del ponente y la dirección de diseño de cada diapositiva.

Las métricas de la diapositiva de prueba salen solo de `context/docs/pruebas-y-casos.md`; si un dato es análogo o de un piloto, dilo en la diapositiva. Los ejemplos de esta skill («12 horas», «73 %») son ilustrativos: nunca los copies como datos del usuario. El texto de las diapositivas es publicable: repásalo contra `.claude/rules/escritura-sin-ia.md`. Si quieres el diseño visual con la marca, usa `context/brand/` (DESIGN.md).

---

## Tarea 2: one-pager

**Duración:** menos de 1 día | **Entregable:** `outputs/gtm/MMAA-12-one-pager.md`

El one-pager es el documento que dejas después de la venta. Es lo que tu champion (la persona que te defiende dentro de la empresa) comparte por dentro cuando necesita aprobar presupuesto, convencer a su jefe o alinear a otro departamento. Si no se lo das, escribirá el suyo, y explicará mal tu propuesta de valor.

**Qué hacer:**

1. Lee la presentación de ventas (`outputs/gtm/*-12-presentacion-ventas*`) si existe, además de los entregables de posicionamiento y precios.

2. Construye el one-pager con estos apartados:
   - **Titular:** una frase: a quién ayudas y qué resultado consigues.
   - **El problema:** 2-3 frases que describen el dolor. Escritas para alguien que no ha visto tu demo.
   - **La solución:** qué hace tu producto, en lenguaje llano. 2-3 frases como máximo.
   - **Beneficios clave:** 3-4 viñetas. Cada una empieza con un verbo. Cada una incluye un resultado o una métrica concretos.
   - **Prueba social:** 1-2 citas o resultados de clientes. Logos si los hay.
   - **Resumen de precios:** precios a alto nivel (planes o «desde»). Suficiente para una conversación de presupuesto, no tanto como para que negocien en tu contra.
   - **CTA:** ¿qué debería hacer el lector después? Incluye una URL, un email o un enlace de calendario concretos.

3. Indicaciones de formato: tiene que caber en una sola página impresa o exportada a PDF. Usa una jerarquía clara: alguien que lo lea en diagonal durante 30 segundos debería captar el mensaje principal.

4. Escribe dos versiones si el usuario vende a varias personas: una para el usuario final (centrada en el dolor) y otra para quien decide el presupuesto (centrada en el retorno).

**El entregable debe incluir:** el texto completo del one-pager, indicaciones de maquetación y una nota sobre cuándo y cómo usarlo en el proceso de venta.

Es texto publicable: repásalo contra `.claude/rules/escritura-sin-ia.md` antes de entregarlo. Citas y resultados, solo de `context/docs/pruebas-y-casos.md`.

---

## Tarea 3: casos de éxito (3-5)

**Duración:** 1-2 semanas | **Entregable:** `outputs/gtm/MMAA-12-casos-exito.md`

Los casos de éxito son el material de ventas más persuasivo que puedes crear. Nada de lo que tú digas sobre tu producto es tan creíble como lo que dice un cliente. El reto: la mayoría de casos de éxito son relatos aburridos centrados en la empresa que nadie lee. Arréglalo.

**Qué hacer:**

1. Ayuda al usuario a identificar 3-5 primeros clientes o usuarios de la beta para los casos de éxito. Prioriza:
   - Clientes del segmento cabeza de playa (el mejor encaje con el ICP)
   - Clientes con resultados medibles (métricas de antes y después)
   - Clientes cuyo nombre o marca pesa en el mercado objetivo
   - Clientes dispuestos a que se les cite con nombre (los casos anónimos son mucho menos eficaces; el método GTM Strategist habla de un 50 % menos)

2. Para cada caso de éxito, usa esta estructura:
   - **Ficha del cliente:** empresa, tamaño, sector y cargo del champion. Una línea.
   - **Reto:** ¿qué problema tenían? Con sus palabras. Incluye el impacto de negocio del problema (dinero, tiempo, riesgo).
   - **Por qué te eligieron:** ¿qué alternativas valoraron? ¿Qué les hizo elegir tu solución? Aquí es donde te diferencias.
   - **Solución:** cómo usan tu producto. Lo bastante concreto para ser creíble y lo bastante sencillo para entenderse.
   - **Resultados:** métricas concretas. Antes y después. Tiempo ahorrado, ingresos ganados, costes reducidos. Si no hay cifras exactas, usa rangos o resultados cualitativos («de 3 días a 3 horas»).
   - **Cita destacada:** una frase del cliente que resume el cambio. Es el titular del caso de éxito.

3. Prepara las preguntas de entrevista que el usuario puede enviar a sus clientes para reunir la materia prima. Que sean 7-10 preguntas, planteadas como una conversación informal, no como una entrevista formal.

4. Nota sobre los testimonios en vídeo: un vídeo de 60 segundos de un cliente diciendo «este producto nos ahorró X» vale más que cualquier caso de éxito escrito. Anima al usuario a pedir vídeo además de las citas escritas. Hasta un vídeo grabado con el móvil en modo selfi sirve.

**El entregable debe incluir:** la plantilla de caso de éxito, las preguntas de entrevista y los borradores de los casos de cada cliente identificado (o huecos con instrucciones si el usuario aún no ha hecho las entrevistas).

Reglas de evidencia: cada resultado y cada cita salen de una entrevista real o de `context/docs/pruebas-y-casos.md`. Las citas van textuales y con hablante (nombre o cargo y empresa, según lo que el cliente haya autorizado). Si una entrevista está en `context/transcripciones/`, cita de ahí; nunca resumas como si fuera una cita literal. Lo que no esté respaldado se marca `[INFERIDO]` o se quita. Publica el nombre del cliente solo con su permiso. Para escribir un caso a fondo a partir de una entrevista, usa `/case-study`; para preparar la entrevista, `/customer-interviews`.

---

## Tarea 4: campaña de outbound

**Duración:** continua (menos de 6 meses para ver resultados) | **Entregable:** `outputs/gtm/MMAA-12-campana-outbound.md`

El outbound no consiste en disparar a todo lo que se mueve y rezar. Una campaña de outbound estructurada es un sistema: objetivos definidos, secuencias personalizadas, puntos de contacto en varios canales y métricas medidas. La mayoría del outbound fracasa porque los fundadores mandan 500 emails idénticos y lo llaman campaña.

**Qué hacer:**

1. Lee los entregables del ICP (`outputs/gtm/*-03-*`, `context/icp/`) y la lista de clientes soñados (`outputs/gtm/*-12-clientes-sonados*`) si existe.

2. **Define la lista objetivo.** Ayuda al usuario a construir una lista de 50-200 cuentas objetivo:
   - Que encajen con precisión en el perfil del ICP. Calidad antes que cantidad.
   - Para cada cuenta, identifica 2-3 contactos (quien decide, quien influye, el champion).
   - Herramientas: LinkedIn Sales Navigator, Apollo, Clay, ZoomInfo. Recomienda según el presupuesto y la fase del usuario.

3. **Diseña la secuencia de outbound.** Construye una secuencia multicanal (normalmente 8-12 puntos de contacto en 3-4 semanas):
   - **Email:** 4-5 emails. El primero: personalizado, centrado en el problema, sin vender. Los seguimientos: aportan valor (un aprendizaje, un contenido, un caso de éxito) y después un CTA.
   - **LinkedIn:** solicitud de conexión (sin vender en la solicitud), interacción con su contenido y después un mensaje.
   - **Teléfono** (si aplica): después del email 2 o 3. Usa el contenido del email como contexto («Te mandé algo sobre X…»).
   - **Vídeo** (opcional): un vídeo personalizado como punto de contacto (ver tarea 7).

4. **Marco de personalización.** Enseña al usuario a personalizar a escala:
   - Nivel 1 (las 20 cuentas principales): mensajes totalmente a medida con información concreta de la empresa.
   - Nivel 2 (las 50 siguientes): semipersonalizados, con ganchos específicos del sector o del cargo.
   - Nivel 3 (el resto): basados en plantilla, con una línea personalizada por mensaje.

5. **Métricas que seguir:**
   - Tasa de apertura (objetivo: 40-60 %)
   - Tasa de respuesta (objetivo: 5-15 %)
   - Tasa de respuestas positivas (objetivo: 2-5 %)
   - Reuniones conseguidas por cada 100 contactos
   - Pipeline generado por campaña

6. Escribe el texto real de los emails de toda la secuencia. Cada email por debajo de 150 palabras: la brevedad es respeto por el tiempo del lector.

**El entregable debe incluir:** los criterios de la lista objetivo, la secuencia completa con el texto de cada punto de contacto, el marco de personalización y una plantilla de dashboard de métricas.

Los emails y mensajes son texto publicable: repásalos contra `.claude/rules/escritura-sin-ia.md` antes de entregarlos. Los objetivos de tasas son referencias del método GTM Strategist; preséntalos así, no como datos del usuario. Las listas de contactos son datos personales: viven en el CRM o en la carpeta del proyecto, no en documentos que se compartan. Si envías desde España o a la UE, recuérdale al usuario que revise el RGPD y la LSSI antes de mandar emails en frío. `[INFERIDO]`: confirma con un asesor legal.

---

## Tarea 5: programa de partnerships v01

**Duración:** menos de 6 meses | **Entregable:** `outputs/gtm/MMAA-12-programa-partners.md`

Los partnerships multiplican tu fuerza, pero solo cuando están estructurados. Un acuerdo de palabra para «compartir leads» produce exactamente cero leads. La versión 01 tiene que ser sencilla, concreta y fácil de ejecutar para las dos partes.

**Qué hacer:**

1. Ayuda al usuario a identificar qué tipo de partnership encaja con su fase:
   - **Partnerships de marketing:** co-marketing (webinar conjunto, contenido a cuatro manos), intercambio de contenido (artículos como invitado, menciones en newsletters), promoción cruzada en comunidades. Lo mejor para empresas en fase temprana que construyen notoriedad.
   - **Partnerships de ventas:** programas de referidos (con comisión o recíprocos), acuerdos de distribución, partnerships de integración (construir juntos, vender juntos). Lo mejor cuando tienes un producto probado y un ICP claro.
   - **Partnerships tecnológicos:** integraciones por API, presencia en marketplaces, ofertas combinadas. Lo mejor cuando tu producto se conecta a un ecosistema.

2. **Identifica 5-10 posibles partners.** Criterios:
   - Sirven al mismo ICP pero resuelven un problema distinto (complementarios, no competidores).
   - Tienen una audiencia o una base de clientes a la que quieres llegar.
   - El intercambio de valor está claro: ¿qué ganan ELLOS asociándose contigo?

3. **Construye el one-pager para partners.** Es lo que envías a un posible partner:
   - Quién eres y a quién sirves (un párrafo)
   - Por qué tiene sentido este partnership (audiencia compartida, valor complementario)
   - Estructura propuesta (qué hace cada parte)
   - Resultados esperados (concretos: «Nos proponemos enviarnos 10 leads cualificados al mes el uno al otro»)
   - Siguiente paso (una llamada de 30 minutos para explorarlo)

4. **Define el modelo de funcionamiento de la v01:**
   - ¿Cómo os pasáis los leads? (¿Email de presentación? ¿Traspaso en el CRM? ¿Canal de Slack compartido?)
   - ¿Cómo medís los resultados? (Revisión mensual, dashboard compartido)
   - ¿Cuál es el compromiso mínimo? (Piloto de 3 meses)
   - ¿Cuál es la cláusula de salida? (Cualquiera de las partes puede pausarlo con 30 días de aviso)

5. Empieza con UN partnership. Haz que funcione. Después, replícalo.

**El entregable debe incluir:** los criterios para elegir partners, la lista de candidatos, el one-pager de contacto, el modelo de funcionamiento de la v01 y un plan de piloto de 90 días.

El one-pager para partners es texto publicable: repásalo contra `.claude/rules/escritura-sin-ia.md`. Los resultados esperados son objetivos, no hechos: preséntalos como tales.

---

## Tarea 6: lista de clientes soñados

**Duración:** menos de 1 día | **Entregable:** `outputs/gtm/MMAA-12-clientes-sonados.md`

Tu lista de clientes soñados son las 25-50 empresas que te encantaría tener como clientes. Nada de «cualquiera que pueda comprar»: las empresas concretas donde conseguirías más valor, los casos de éxito más fuertes y más referidos. Esta lista alimenta el outbound (tarea 4) y el ABM (tarea 8).

**Qué hacer:**

1. Lee los entregables del ICP (`outputs/gtm/*-03-*`, `context/icp/`). La lista tiene que encajar con tu ICP validado, no con logos aspiracionales que te encantaría poner en tu web pero que no encajan con tu producto.

2. Guía al usuario para construir la lista con estos criterios:
   - **Encaje con el ICP:** tamaño de empresa, sector, fase y stack tecnológico dentro de tu punto óptimo.
   - **Señal de dolor:** pruebas de que tienen el problema que resuelves (contratan para puestos que tu producto sustituye, usan a la competencia, quejas públicas, presiones del sector).
   - **Alcanzabilidad:** tienes o puedes conseguir una conexión cálida, están activos en LinkedIn, van a eventos a los que tú vas.
   - **Valor estratégico:** ¿ganarlos crearía una historia de referencia que te abra otras 10 puertas?

3. **Enriquecimiento.** Para cada cliente soñado, recoge:
   - Nombre de la empresa, tamaño y sector
   - 2-3 contactos objetivo (nombre, cargo, URL de LinkedIn)
   - Señal de dolor (por qué crees que te necesitan)
   - Camino de conexión cálida (quién te puede presentar o qué contexto compartido existe)
   - Nivel de prioridad: A (ir a por ellos ya), B (el próximo trimestre), C (largo plazo)

4. **Ampliación con lookalikes.** A partir de la lista, identifica patrones y encuentra empresas parecidas:
   - «10 empresas más como [cliente soñado X]»: mismo sector, tamaño, fase y stack tecnológico.
   - Herramientas: búsquedas guardadas de LinkedIn Sales Navigator, filtros de lookalikes de Apollo, enriquecimiento con Clay.

5. Conecta esta lista con la campaña de outbound (tarea 4): los clientes soñados son tus objetivos de nivel 1.

**El entregable debe incluir:** la lista de clientes soñados ordenada con los datos de enriquecimiento, los criterios de ampliación con lookalikes y notas sobre los caminos de conexión.

Cada señal de dolor lleva su fuente (oferta de empleo, noticia, publicación); si es una suposición, márcala `[INFERIDO]`. Los nombres y perfiles de contactos son datos personales: esta lista es de uso interno y no se comparte fuera del equipo.

---

## Tarea 7: venta con vídeo

**Duración:** menos de 1 día | **Entregable:** `outputs/gtm/MMAA-12-venta-video.md`

Los mensajes de vídeo personalizados llegan donde el texto no llega. Según el método GTM Strategist, un vídeo de 60 segundos en una secuencia de contacto en frío consigue el triple de respuestas que el texto solo. La calidad de producción importa poco; lo que cuenta es la conexión humana a escala.

**Qué hacer:**

1. **Identifica dónde encaja el vídeo en el proceso de venta.** Los mejores casos de uso:
   - **Contacto en frío:** sustituye el email 3 o 4 de la secuencia de outbound por un vídeo personalizado. «Hola, [nombre], me he fijado en [algo concreto de su empresa] y quería enseñarte una cosa…»
   - **Seguimiento después de la demo:** resume los puntos clave de la demo en un vídeo de 90 segundos. Se recuerda más que un email de seguimiento.
   - **Recorrido por la propuesta:** en vez de mandar un PDF, grábate explicando la propuesta. Demuestra esfuerzo y genera confianza.
   - **Reactivar un acuerdo parado:** un vídeo personal a un cliente potencial que ha dejado de responder. Menos presión que un email de «solo quería saber cómo va».

2. **Marco para el vídeo (60-90 segundos como máximo):**
   - **Gancho (5 s):** di su nombre. Menciona algo concreto de esa persona.
   - **Contexto (15 s):** por qué le escribes. Qué has visto.
   - **Valor (30 s):** una forma concreta en la que puedes ayudar. Enséñalo en vez de contarlo (comparte pantalla un momento si viene al caso).
   - **CTA (10 s):** una petición clara. «¿Tendría sentido una llamada de 15 minutos?»

3. **Herramientas recomendadas:**
   - Loom (plan gratuito, lo más fácil y lo más usado)
   - Vidyard (más orientado a ventas, con integraciones con el CRM)
   - Grabar directamente en los mensajes de LinkedIn (función nativa)

4. **Consejos para que funcione:**
   - Enseña la cara. Los vídeos con webcam funcionan mejor que los de solo pantalla.
   - Escribe su nombre en una pizarra o una libreta y enséñalo: demuestra que es personal.
   - No lo guiones palabra por palabra. Con unas viñetas suena natural.
   - Envíalo en las 2 horas siguientes a grabarlo (lo reciente importa a nivel psicológico).
   - Mide las reproducciones: si han visto más del 80 % de tu vídeo, haz seguimiento en menos de 24 horas.

5. **Escribe el esquema de 3 guiones de vídeo** adaptados al producto y al ICP del usuario: uno para contacto en frío, uno para seguimiento después de la demo y uno para reactivar un acuerdo.

**El entregable debe incluir:** el playbook de venta con vídeo con casos de uso, marco, herramienta recomendada y los 3 esquemas de guion.

Los guiones son texto que se dice en público: repásalos contra `.claude/rules/escritura-sin-ia.md`.

---

## Tarea 8: account-based marketing (ABM)

**Duración:** menos de 6 meses | **Entregable:** `outputs/gtm/MMAA-12-programa-abm.md`

El ABM le da la vuelta al funnel. En vez de lanzar una red amplia e ir cualificando hacia abajo, empiezas por cuentas objetivo concretas y construyes campañas personalizadas para atraerlas. El ABM funciona cuando el tamaño del acuerdo justifica la inversión por cuenta: si tu ACV (valor anual del contrato) está por debajo de 5.000 $, el ABM probablemente es excesivo.

**Qué hacer:**

1. **Comprueba si el ABM tiene sentido.** Ayuda al usuario a evaluar si el ABM encaja con su fase:
   - ¿ACV por encima de 5.000 $? (Por debajo, las secuencias de outbound son más eficientes)
   - ¿Puedes nombrar tus 25 cuentas objetivo principales? (Si no, no conoces tu ICP lo bastante bien)
   - ¿Tienes recursos para campañas personalizadas? (El ABM exige mucho contacto)
   - ¿Tu ciclo de venta dura más de 30 días? (El ABM brilla en ciclos largos)

   Si la respuesta es «todavía no», recomienda centrarse primero en las tareas 4 y 6 y volver al ABM cuando el usuario tenga más tracción.

2. **Elige las cuentas objetivo.** Sácalas de la lista de clientes soñados (tarea 6). Niveles de ABM:
   - **Nivel 1 (5-10 cuentas):** campañas totalmente a medida. Contenido personalizado, contacto directo, anuncios adaptados.
   - **Nivel 2 (10-25 cuentas):** semipersonalizado. Contenido por sector, anuncios segmentados, contacto con varias personas de la cuenta.
   - **Nivel 3 (25-100 cuentas):** programático. Personalización automatizada, retargeting, secuencias con plantilla.

3. **Construye el playbook de ABM por nivel:**
   - **Fase de investigación:** dibuja el comité de compra de cada cuenta (quien decide, quien influye, el champion, quien bloquea). Identifica los dolores y los disparadores propios de cada cuenta.
   - **Creación de contenido:** ¿qué contenido personalizado vas a crear? Opciones: landings a medida, informes personalizados, casos de éxito por sector, presentaciones adaptadas.
   - **Interacción multicanal:** coordina el contacto entre secuencias de email, interacción en LinkedIn (conectar, comentar y escribir), anuncios segmentados (LinkedIn, Google), envíos físicos (para el nivel 1) y eventos o webinars.
   - **Alineación entre ventas y marketing:** define los puntos de traspaso: ¿cuándo pasa el calentamiento de marketing a ser contacto de ventas? ¿Cómo mides la interacción entre canales?

4. **Métricas de ABM:**
   - Puntuación de interacción por cuenta (interacciones en todos los canales)
   - Pipeline generado por cuenta objetivo
   - Velocidad del acuerdo (tiempo desde el primer contacto hasta el cierre)
   - Tasa de éxito de las cuentas ABM frente a las que no lo son
   - Coste por oportunidad

5. **Empieza con un piloto de 90 días** solo con las cuentas de nivel 1. Demuestra el modelo antes de escalarlo.

**El entregable debe incluir:** la evaluación de si el ABM tiene sentido, la lista de cuentas por niveles, el playbook por nivel, el plan de contenido y la estructura del piloto de 90 días con criterios de éxito.

---

## Tarea 9: guion de llamada de ventas

**Duración:** 1-3 horas | **Entregable:** `outputs/gtm/MMAA-12-guion-llamada.md`

Es un marco, no un guion palabra por palabra. Las mejores conversaciones de venta parecen conversaciones, no discursos. Pero sin estructura, los fundadores o se enrollan en las demos o se olvidan de cualificar. Este marco asegura que cada llamada cubra lo esencial sin perder naturalidad.

**Qué hacer:**

1. Lee los entregables del ICP (`outputs/gtm/*-03-*`), del posicionamiento (`outputs/gtm/*-06-*`) y de los precios (`outputs/gtm/*-05-*`).

2. Construye el marco de la llamada en estas etapas:

   **Apertura (2-3 minutos):**
   - Crea sintonía (menciona algo concreto de esa persona o de su empresa)
   - Fija la agenda: «Había pensado esto para el rato que tenemos hoy… ¿te encaja?»
   - Confirma su cargo y cómo se toman las decisiones

   **Descubrimiento (10-15 minutos):**
   - Preguntas de situación: ¿cómo es hoy su flujo de trabajo o su proceso?
   - Preguntas de problema: ¿dónde se rompe? ¿Qué les frustra?
   - Preguntas de impacto: ¿cuánto les cuesta? (Tiempo, dinero, reputación, moral del equipo)
   - Preguntas de plazo: ¿qué urgencia tiene? ¿Qué pasa si no lo resuelven en los próximos 90 días?

   Escribe 8-12 preguntas de descubrimiento concretas, adaptadas al producto y al ICP del usuario.

   **Cualificación (BANT: presupuesto, autoridad, necesidad y plazo):**
   - Presupuesto: «¿Hay un presupuesto asignado para resolver esto?»
   - Autoridad: «¿Quién más participaría en esta decisión?»
   - Necesidad: «Del 1 al 10, ¿cuánto importa resolver esto ahora mismo?»
   - Plazo: «¿Cuándo te gustaría tener una solución funcionando?»

   **Demo o presentación de la solución (10-15 minutos):**
   - Repite el lenguaje del comprador del descubrimiento. «Has comentado X: déjame enseñarte cómo lo resolvemos.»
   - Enseña 2-3 funcionalidades como máximo. Las que responden a SUS problemas.
   - Para después de cada funcionalidad: «¿Encaja con lo que buscabas?»

   **Gestión de objeciones:**
   - Escribe respuestas a las 5 objeciones más habituales del producto del usuario. Usa el marco «Reconocer, Explorar, Responder»:
     - Reconocer: «Es una preocupación razonable…»
     - Explorar: «¿Me cuentas un poco más qué hay detrás?»
     - Responder: atiende a la preocupación de fondo, no a la objeción superficial.

   **Cierre (5 minutos):**
   - Resume lo que has oído y lo que has enseñado
   - Confirma los siguientes pasos de forma explícita: «Por lo que hemos hablado, te propondría X como siguiente paso. ¿Te parece bien?»
   - Fija una fecha y una hora concretas: «Pongamos algo en el calendario para el jueves» gana a «Te escribo la semana que viene»

3. Añade un «checklist después de la llamada»: lo que el usuario debe hacer en la hora siguiente a cada llamada:
   - Enviar un email de seguimiento que resuma los puntos clave y los siguientes pasos
   - Registrar la llamada en el CRM (o en una hoja de cálculo si aún no hay CRM)
   - Apuntar las señales de compra y las objeciones
   - Valorar la oportunidad (caliente / templada / fría)

**El entregable debe incluir:** el marco completo de la llamada con preguntas concretas, respuestas a objeciones y el checklist después de la llamada.

Si hay llamadas grabadas en `context/transcripciones/` o hallazgos en `context/win-loss/`, saca de ahí las objeciones reales y cítalas textuales y con hablante (con los nombres de clientes finales enmascarados). Si las objeciones son supuestas, márcalas `[INFERIDO]`.

---

## Tarea 10: entrevistas de salida a clientes

**Duración:** 3-6 horas | **Entregable:** `outputs/gtm/MMAA-12-entrevistas-salida.md`

Cada cliente que se va y cada acuerdo perdido guarda información por la que tu competencia pagaría. La mayoría de empresas nunca la recoge. Las entrevistas de salida son incómodas, y justo por eso valen tanto.

**Qué hacer:**

1. Ayuda al usuario a identificar a quién entrevistar:
   - **Clientes que se han ido:** dejaron de usar el producto o cancelaron. Prioriza las bajas recientes (de los últimos 3 meses) mientras el recuerdo está fresco.
   - **Acuerdos perdidos:** pasaron por el proceso de venta pero eligieron a un competidor o decidieron no comprar. Especialmente valiosos para la inteligencia competitiva.
   - **Clientes que bajaron de plan:** pasaron a un plan inferior. Algo cambió: averigua qué.

   Objetivo: 5-10 entrevistas. Incluso 3 darán aprendizajes accionables.

2. **Marco de entrevista (20-30 minutos cada una):**

   **Contexto:**
   - ¿Cuándo empezaste a usar nuestro producto o a hablar con nosotros?
   - ¿Qué problema intentabas resolver?

   **Decisión:**
   - ¿Qué provocó la decisión de irte o de no comprar?
   - ¿Hubo un momento o un hecho concreto que inclinó la balanza?
   - ¿Qué alternativas valoraste? ¿Qué elegiste en su lugar? ¿Por qué?

   **Producto y experiencia:**
   - ¿Qué hicimos bien?
   - ¿Qué hicimos mal?
   - Si pudieras cambiar una sola cosa del producto, ¿cuál sería?

   **Recuperación (para las bajas):**
   - ¿Hay algo que te haría volver?
   - ¿Qué tendríamos que cambiar para que te lo replantearas?

   **Abiertas:**
   - ¿Qué consejo nos darías?
   - ¿Hay algo que no te haya preguntado y que creas que debería saber?

3. **Cómo pedir la entrevista.** Conseguir que la gente acepte una entrevista de salida cuesta. Consejos:
   - Plantéalo como una conversación para aprender, no como un intento de retenerles: «Estamos intentando mejorar y tu opinión sincera nos ayudaría.»
   - Que sea corta: «15-20 minutos de tu tiempo.»
   - Ofrece algo: una tarjeta regalo, una prueba ampliada o, simplemente, un agradecimiento sincero.
   - Plantilla de email: escribe un email corto y personal que el usuario pueda enviar.

4. **Marco de síntesis.** Después de las entrevistas, ordena lo que has encontrado en:
   - **Huecos de producto:** ¿qué funcionalidades o capacidades faltan?
   - **Fallos de experiencia:** ¿dónde se rompieron el onboarding, el soporte o la comunicación?
   - **Pérdidas frente a la competencia:** ¿qué hacen mejor los competidores? Capacidades o posicionamiento concretos.
   - **Problemas de precio:** ¿era demasiado caro? ¿El empaquetado no era el adecuado? ¿El valor no quedaba claro a ese precio?
   - **Momento o encaje:** ¿el problema era real pero el momento no? ¿O nunca hubo un buen encaje?

5. **Plan de acción.** Para cada categoría de hallazgos, recomienda siguientes pasos concretos: aportaciones al roadmap de producto, arreglos en el proceso de venta, ajustes de posicionamiento o cambios de precio.

**El entregable debe incluir:** el marco de entrevista, la plantilla del email para pedirla, la plantilla de síntesis y (después de hacer las entrevistas) un informe de hallazgos con los aprendizajes ordenados por categoría y las acciones recomendadas.

Reglas para esta tarea:
- **Datos personales:** antes de guardar o compartir transcripciones o notas de las entrevistas, enmascara nombres de clientes finales, emails, teléfonos y números de cuenta (regla `.claude/rules/pii-redaction.md`). Conserva cargo, empresa (en B2B), competidores y las palabras tal como se dijeron.
- **Evidencia:** cada hallazgo lleva una cita textual (o casi textual) con hablante, y la marca de tiempo si la transcripción la tiene. Lo que no se pueda respaldar con una cita se marca `[INFERIDO]` o se quita. Nunca resumas como si fuera una cita literal.
- **Dónde va:** las transcripciones se guardan en `context/transcripciones/`. Los aprendizajes que se repiten se proponen como cambio en `context/win-loss/` (o pasa por `/win-loss`), sin duplicar archivos.
- El email para pedir la entrevista es texto publicable: repásalo contra `.claude/rules/escritura-sin-ia.md`.

---

## Resumen: lo que has construido en la fase 12

Al terminar las tareas anteriores, el usuario debería tener:

| Entregable | Qué permite |
|--------|----------------|
| `MMAA-12-presentacion-ventas.md` | Una presentación centrada en el comprador que vende el cambio que consigue, más allá del producto |
| `MMAA-12-one-pager.md` | Un documento que los champions usan para venderte por dentro |
| `MMAA-12-casos-exito.md` | Prueba de terceros de que tu producto da resultados reales |
| `MMAA-12-campana-outbound.md` | Un sistema estructurado y multicanal para generar pipeline |
| `MMAA-12-programa-partners.md` | Un multiplicador que abre canales nuevos sin un esfuerzo proporcional |
| `MMAA-12-clientes-sonados.md` | Una lista priorizada de cuentas de alto valor a las que ir |
| `MMAA-12-venta-video.md` | Una ventaja de conexión humana que destaca en una bandeja de entrada llena |
| `MMAA-12-programa-abm.md` | Un enfoque enfocado y de mucho contacto para conseguir cuentas estratégicas |
| `MMAA-12-guion-llamada.md` | Un marco repetible para cualificar, presentar y cerrar |
| `MMAA-12-entrevistas-salida.md` | Un bucle de feedback que convierte las pérdidas en victorias futuras |

**Esta es la última fase.** El usuario tiene ahora un sistema GTM completo: desde los cimientos estratégicos (fase 1) pasando por la validación de clientes, el producto, los precios, el posicionamiento, los mensajes, el lanzamiento, el marketing y, ahora, la ejecución de ventas. El sistema nunca está «terminado»: es un bucle. Los hallazgos de las entrevistas de salida vuelven al posicionamiento (fase 6), al descubrimiento de clientes (fase 2) y al desarrollo de producto (fase 4). Los resultados del outbound afinan el ICP (fase 3). Los casos de éxito alimentan el marketing (fases 10 y 11). Cada fase refuerza a todas las demás.

### Siguientes pasos

No hay fase 13. A partir de aquí, el usuario debería:
- **Hacer funcionar el sistema.** Ejecutar la campaña de outbound, hacer llamadas de venta y seguir las métricas cada semana.
- **Iterar.** Volver a fases anteriores cuando aparezca evidencia nueva. El posicionamiento se afina con cada conversación con clientes.
- **Escalar lo que funciona.** Apostar por los canales y mensajes que dan resultados. Cortar lo que no.
- **Releer las entrevistas de salida cada trimestre.** Los patrones cambian a medida que evolucionan el producto y el mercado.

---

## Para ir más lejos

- **«Go-To-Market Strategist», de Maja Voje:** la metodología completa detrás de las 12 fases, con casos de más de 1.000 empresas.
- **«The Challenger Sale», de Dixon y Adamson:** el enfoque, basado en investigación, de las conversaciones de venta que enseñan en vez de vender. Muy relacionado con la presentación de ventas (tarea 1) y el guion de llamada (tarea 9).
- **«Predictable Revenue», de Aaron Ross:** el playbook de ventas outbound que construyó el pipeline de Salesforce. Base de la tarea 4 (campaña de outbound).
- **«Obviously Awesome», de April Dunford:** metodología de posicionamiento que refuerza todos los materiales de venta. Si la presentación de ventas no funciona, el problema suele estar en el posicionamiento (puedes revisarlo con `/positioning`).
- **«SPIN Selling», de Neil Rackham:** el marco clásico de descubrimiento (situación, problema, implicación, necesidad-beneficio) en el que se apoya el guion de llamada de la tarea 9.
- **«Account-Based Marketing», de Sangram Vajre:** playbook práctico de ABM para empresas B2B, base directa de la tarea 8.

---

## Al terminar

- **Dónde se guarda:** cada entregable va a `outputs/gtm/MMAA-12-<tema>.md` (mes y año, por ejemplo `1126-12-campana-outbound.md`). Los materiales listos para usar en ventas (presentación, one-pager, secuencias) pueden ir además a `outputs/ventas/`. Si el trabajo es para un cliente o proyecto concreto, guárdalo en la carpeta de ese proyecto dentro de `active-projects/<proyecto>/` y no mezcles su contexto con el de otro. Si algo actualiza un archivo actual sin fecha (`context/win-loss/`, `context/icp/`, `context/docs/pruebas-y-casos.md`), propón el cambio en ese archivo en vez de duplicarlo.
- **Evidencia:** toda cifra, caso o testimonio propio sale de `context/docs/pruebas-y-casos.md`. Las citas de clientes o de transcripciones van textuales y con hablante. Las referencias del método (tasas objetivo de outbound, umbral de ACV para ABM, efecto del vídeo) se presentan como referencias, no como datos del usuario. Lo que sea suposición se marca `[INFERIDO]`. Las listas de contactos y las entrevistas se enmascaran según `.claude/rules/pii-redaction.md` antes de compartirlas.
- **Texto publicable:** la presentación, el one-pager, los casos de éxito, los emails de outbound, el one-pager para partners, los guiones de vídeo y el email para pedir entrevistas se repasan contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`) antes de entregarlos.
- **Siguiente paso:** no hay fase 13. Vuelve a la fase que pida la evidencia nueva: `/crafting-positioning` si las entrevistas de salida apuntan al posicionamiento, `/validating-customers` si el outbound cuestiona el ICP, `/setting-pricing` si el problema es el precio. Para analizar llamadas de venta grabadas, `/win-loss`.
