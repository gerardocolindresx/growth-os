---
name: running-marketing
description: 'Fase 11 de 12 del método GTM Strategist: pasa del modo proyecto al modo operación y monta el motor de marketing continuo. Flujo guiado, tarea a tarea: narrativa estratégica (cambio, riesgo, tierra prometida), estrategia de contenidos, publicación en redes, entrenamiento de una IA con tu voz, lead magnets en LinkedIn, social selling, influencers, PR y podcasts, cuatro secuencias de email, medios de pago y comunidad. Úsala cuando digas "montar el motor de marketing", "narrativa estratégica", "secuencias de email", "plan de publicación en redes", "lead magnet para LinkedIn", "plan de anuncios de pago", "estrategia de comunidad", "marketing engine" o "strategic narrative". No es para una estrategia de contenidos aislada con clusters y plan de 90 días (usa /content-strategy) ni para escribir los posts de la semana (usa /linkedin-weekly-content).'
version: '1.0.0'
---

# Fase 11: marketing en marcha, la máquina de marketing continua

Estás ejecutando la fase 11 del método GTM Strategist de Maja Voje (probado con más de 1.000 empresas). A estas alturas el usuario ya ha lanzado (fase 9) y ha construido un sistema de crecimiento (fase 10). Esta fase pasa del modo proyecto al modo operación: construir una máquina de marketing sostenida que se acumula con el tiempo.

Habla en español de España, tuteando y sin relleno.

## Antes de empezar

1. **Lee el contexto.** Antes de nada, lee estos archivos de `context/`:
   - `context/company/` (producto o servicio, equipo, recursos y presupuesto)
   - `context/icp/` (mercado objetivo, ICP y dónde pasa su tiempo)
   - `context/competitors/` (panorama competitivo, para la narrativa)
   - `context/positioning/` y `context/messaging/` (posicionamiento y mensajes por persona o segmento)
   - `context/expert-pov/` (creencias y puntos de vista propios; base de la narrativa y de los temas de PR)
   - `context/brand/` (voz y tono; imprescindible para las tareas 3, 4, 5 y 9)
   - `context/goals/` (objetivos y KPIs)
   - `context/docs/pruebas-y-casos.md` (única fuente de cifras, resultados y casos propios)

   Si están vacíos los campos críticos (producto o servicio, mercado objetivo, ICP, voz y marca), dilo y ofrece la skill que los rellena: `/company-context`, `/icp-research`, `/positioning`, `/messaging`, `/tov-guidelines`, `/expert-pov`. Nunca inventes ese contexto: pregunta.

2. **Revisa lo que dejaron las fases anteriores en `outputs/gtm/`.** Esta fase se apoya directamente en:
   - `outputs/gtm/*-06-*`: declaración de posicionamiento y marco de mensajes (mensajes clave por persona o segmento)
   - `outputs/gtm/*-08-*`: estrategia de canales, arquitectura del funnel y plan de prueba social
   - `outputs/gtm/*-09-*` y `outputs/gtm/*-10-retrospectiva-lanzamiento*`: qué funcionó y qué no
   - `outputs/gtm/*-10-growth-loops*`: growth loops y mecánica del volante de crecimiento

   Si existen entregables anteriores, úsalos durante toda la fase, sobre todo el posicionamiento, los mensajes y las decisiones de canal. Si no existen, el usuario puede seguir igualmente, pero avisa de que algunas tareas (sobre todo la 1 y la 2) exigirán hacer trabajo de base sobre la marcha.

3. **Plan primero.** Con lo que hayas leído, enseña un plan corto: qué has entendido, qué tareas de las once tienen sentido ahora para su fase y sus recursos, en qué orden, y qué archivos vas a crear en `outputs/gtm/`. Espera el visto bueno antes de empezar.

4. **Trabaja una tarea cada vez.** Presenta el entregable, recoge feedback y pasa a la siguiente tarea. No sueltes las once tareas de golpe.

5. **Esta fase no es lineal.** A diferencia de las fases anteriores, muchas de estas tareas van en paralelo y no terminan nunca. Las tareas 3, 6 y 11 nunca están «hechas»: son hábitos. Ayuda al usuario a priorizar según su fase, sus recursos y lo que ya funciona de la estrategia de canales.

### Cómo trabajas en esta fase
- Concreto, nunca genérico: cada recomendación se ajusta al producto, al mercado y al ICP del usuario, con su contexto y sus entregables anteriores.
- Lo práctico gana a lo perfecto: recomienda la versión más simple que funcione para un equipo con pocos recursos.
- Cuando uses un marco (narrativa estratégica, pilares de contenido, gancho-valor-CTA, retargeting), explica en una línea qué es.
- Si en el espacio de trabajo hay skills más especializadas para una tarea, ofrécelas: `/content-strategy` (tarea 2), `/linkedin-weekly-content` y `/linkedin-personal-posts` o `/linkedin-expert-posts` (tarea 3), `/tov-guidelines` (tarea 4), `/linkedin-carousels` (tarea 5), `/linkedin-comment` (tarea 6), `/newsletter` (tarea 9).

---

## Tarea 1: da forma a tu narrativa estratégica

**Duración:** 1-3 días | **Entregable:** `outputs/gtm/MMAA-11-narrativa-estrategica.md`

Una narrativa estratégica no es un eslogan, ni una declaración de misión, ni un elevator pitch. Es la gran historia sobre hacia dónde va el mundo y por qué tu producto importa en ese futuro. Bien hecha, hace que tu empresa parezca inevitable: «claro que las cosas van hacia aquí, y claro que son ellos quienes lo están construyendo».

**Qué hacer:**

1. Lee `context/company/` (producto), `context/icp/` y `context/positioning/` (problema y valor) y `context/competitors/` (panorama competitivo). Incorpora los entregables de posicionamiento de la fase 6 si los hay, y `context/expert-pov/` si existe.

2. Guía al usuario por las tres capas de una narrativa estratégica:
   - **El cambio:** ¿qué está cambiando en el mundo que hace insostenible la forma antigua? (Fuerzas del mercado, cambios tecnológicos, cambios de comportamiento, cambios regulatorios)
   - **Lo que está en juego:** ¿qué les pasa a las empresas o personas que no se adaptan? ¿Qué pierden? ¿Cuánto cuesta no hacer nada?
   - **La tierra prometida:** ¿cómo es el mundo nuevo para quien abraza el cambio? ¿Cómo hace posible ese futuro el producto del usuario?

3. Ayuda al usuario a encontrar el ángulo de su narrativa:
   - **Verdad a contracorriente:** ¿qué crees tú que la mayoría de tu mercado no cree (todavía)?
   - **Enemigo:** ¿cuál es la forma antigua de hacer las cosas? (Un competidor no: un paradigma, una mentalidad, un statu quo roto)
   - **Inevitabilidad:** ¿qué tendencias hacen que tu enfoque sea inevitable?

4. Redacta la narrativa en 3-5 párrafos. No es texto de marketing: es la base estratégica de la que saldrán todos los textos de marketing. Tiene que funcionar en una reunión del consejo, en un podcast, en un post de LinkedIn y en una conversación de ventas.

5. Valida: ¿pasa la narrativa estas pruebas?
   - ¿Tu ICP asentiría con la cabeza en el primer párrafo (el cambio)?
   - ¿Crea urgencia sin manipular (lo que está en juego)?
   - ¿Aparece tu producto de forma natural como la respuesta (la tierra prometida)?
   - ¿Puedes sostener 6-12 meses de contenido con esta narrativa sin repetirte?

**El entregable debe incluir:** el borrador de la narrativa estratégica, el marco de cambio, riesgo y tierra prometida que la sostiene, y 5-10 ángulos de contenido que salen de forma natural de la narrativa.

Las tendencias y datos de mercado que uses llevan su fuente (URL o archivo); lo que sea una lectura tuya del mercado se marca `[INFERIDO]`. Si la narrativa cambia algo de `context/positioning/` o `context/expert-pov/`, propón el cambio en esos archivos en vez de duplicarlos.

---

## Tarea 2: crea una estrategia de contenidos

**Duración:** menos de 1 día | **Entregable:** `outputs/gtm/MMAA-11-estrategia-contenidos.md`

La estrategia de contenidos es el plan de qué dices, dónde, cada cuánto y por qué. Sin ella, publicas contenido al azar. Con ella, cada pieza sirve al funnel.

**Qué hacer:**

1. Revisa la estrategia de canales de la fase 8 (`outputs/gtm/*-08-*`) si existe. Si no, empieza por identificar los 1-3 canales de contenido principales del usuario según dónde pasa el tiempo su ICP (de `context/icp/`).

2. Define los pilares de contenido (3-5 temas recurrentes). Relaciona cada pilar con:
   - **Etapa del recorrido del comprador:** notoriedad, consideración o decisión
   - **Conexión con la narrativa estratégica:** ¿qué parte de la narrativa (tarea 1) refuerza este pilar?
   - **Formato de contenido:** ¿qué formato funciona mejor para este tema en el canal elegido? (Posts, artículos, vídeos, hilos, carruseles, etc.)

3. Construye un marco de calendario de contenidos:
   - **Frecuencia:** ¿cada cuánto puede publicar el usuario de forma realista? Sé honesto con la capacidad. 2 posts buenos a la semana ganan a 5 mediocres.
   - **Mezcla:** propón un reparto (por ejemplo, 40 % educativo, 30 % narrativa u opinión, 20 % prueba social o casos, 10 % promocional)
   - **Plan de distribución:** ¿dónde se publica cada pieza? ¿Dónde se reutiliza?

4. Define los KPIs de contenido según la fase:
   - **Fase temprana:** tasa de interacción, crecimiento de seguidores, conversaciones por mensaje directo iniciadas
   - **Fase de crecimiento:** tráfico, suscripciones al email, descargas de lead magnets
   - **Fase de escala:** MQLs, pipeline influido, ingresos atribuidos

5. Crea un plan de «contenido mínimo viable»: la versión más sencilla posible que siga dando resultados. Para la mayoría de equipos con pocos recursos, es un canal, 2-3 posts a la semana y un pilar de contenido.

**El entregable debe incluir:** pilares de contenido relacionados con las etapas del recorrido, marco de calendario con frecuencia y mezcla, plan de distribución, KPIs y la versión mínima viable.

Si ya existe una estrategia de contenidos en `outputs/content/` (por ejemplo, de `/content-strategy`), parte de ella y propón cambios en vez de crear otra.

---

## Tarea 3: publicación en redes sociales

**Duración:** continua | **Entregable:** `outputs/gtm/MMAA-11-plan-redes.md`

La constancia gana a la calidad, y la calidad gana a la viralidad. El objetivo es crear un hábito de publicación que caliente a tu audiencia antes del lanzamiento (o que mantenga el impulso después). No intentas hacerte viral: intentas estar presente de forma fiable.

**Qué hacer:**

1. Ayuda al usuario a elegir su plataforma principal según el comportamiento del ICP:
   - **LinkedIn:** B2B, servicios profesionales, SaaS
   - **Twitter/X:** tecnología, herramientas para desarrolladores, cripto, medios
   - **Instagram:** B2C, productos visuales, marcas de estilo de vida
   - **TikTok:** B2C, público más joven, productos con atractivo visual
   - **YouTube:** productos complejos, contenido educativo, SEO a largo plazo

2. Fija la cadencia de publicación:
   - **Mínimo viable:** 1 post a la semana (para crear el hábito)
   - **Recomendado:** 2-3 posts a la semana (suficiente para que el algoritmo te dé tracción)
   - **Intenso:** 5 o más posts a la semana (solo si tienes ayuda con el contenido)

3. Crea una biblioteca de plantillas de post (3-5 formatos reutilizables que el usuario pueda ir rotando):
   - **Opinión fuerte:** una creencia a contracorriente sacada de la narrativa estratégica
   - **Lección aprendida:** «Pasé [X tiempo] haciendo [Y]. Esto es lo que aprendí.»
   - **Detrás de las cámaras:** desarrollo de producto, conversaciones con clientes, decisiones del equipo
   - **Mini caso de éxito:** resultado o caso de uso de un cliente, breve y concreto
   - **Pregunta o interacción:** pregunta a la audiencia algo relacionado con un pilar de contenido

4. Estrategia de creación por lotes: ayuda al usuario a planificar una sesión semanal de 1-2 horas para redactar los posts de la semana siguiente en vez de crearlos sobre la marcha.

5. Monta un sistema de seguimiento sencillo: qué se publicó, cuándo, métricas de interacción y cualquier mensaje directo o conversación que se haya abierto.

**El entregable debe incluir:** plataforma elegida con su porqué, cadencia de publicación, 3-5 plantillas de post con ejemplos adaptados al producto del usuario, flujo de trabajo por lotes y sistema de seguimiento.

Los ejemplos de post son texto publicable: repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`). Los mini casos y cifras solo salen de `context/docs/pruebas-y-casos.md`.

---

## Tarea 4: entrena una herramienta de contenido con IA

**Duración:** 3-6 horas | **Entregable:** `outputs/gtm/MMAA-11-entrenamiento-ia.md`

La IA acelera mucho la creación de contenido, pero solo si suena como tú. Una IA sin entrenar produce contenido genérico que daña tu marca más que el silencio. El objetivo: usar la IA para generar borradores, nunca para publicar.

**Qué hacer:**

1. Ayuda al usuario a elegir su enfoque de IA según sus recursos:
   - **Claude o ChatGPT con instrucciones personalizadas:** la barrera más baja. Escribe un prompt de sistema detallado.
   - **Proyectos de Claude o GPT personalizados:** subes contenido de referencia y tienes contexto persistente.
   - **Herramientas específicas de escritura con IA:** para equipos con presupuesto.

2. Construye el perfil de voz para la IA. Recoge del usuario:
   - **5-10 ejemplos de su mejor contenido:** posts, emails o artículos que sintió muy suyos y que funcionaron bien
   - **Descriptores de tono:** «profesional» o «cercano» no valen (demasiado vagos). Concretos: «directo pero no agresivo», «usa metáforas de [ámbito]», «nunca usa signos de exclamación»
   - **Vocabulario:** palabras que siempre usa, palabras que nunca usa, jerga que su ICP entiende
   - **Patrones de estructura:** ¿párrafos cortos? ¿Muchas viñetas? ¿Narrativas largas? ¿Abre con una pregunta?
   - **Antipatrones:** ¿qué no debe hacer NUNCA la IA? (por ejemplo, «no uses emojis», «nunca digas "game changer"», «no empieces con "En el mundo actual"»). Incluye la lista de `.claude/rules/escritura-sin-ia.md` como base de antipatrones.

3. Crea un documento de prompt de sistema o instrucciones personalizadas que recoja el perfil de voz. Estructúralo así:
   - Rol y contexto (para quién escribe la IA y cuál es el producto)
   - Reglas de voz (tono, vocabulario, estructura)
   - Reglas de contenido (temas que tratar, temas que evitar, cómo mencionar el producto)
   - Ejemplos de buen resultado (2-3 muestras)

4. Prueba la configuración: genera 3-5 piezas con distintas plantillas de post (de la tarea 3) y evalúa si suenan como el usuario. Ajusta el perfil de voz según lo que chirríe.

5. Fija el flujo de trabajo: la IA redacta > una persona edita para que sea auténtico y exacto > se publica. Nunca te saltes la edición humana.

**El entregable debe incluir:** el documento de perfil de voz para la IA, el prompt de sistema o las instrucciones (listos para pegar en la herramienta), los resultados de la prueba con notas de ajuste y el flujo de borrador a publicación.

Si ya existe una guía de voz en `context/brand/` (por ejemplo, de `/tov-guidelines`), el perfil de voz se construye a partir de ella; no la contradigas ni la dupliques.

---

## Tarea 5: lead magnets en LinkedIn

**Duración:** 1-3 días | **Entregable:** `outputs/gtm/MMAA-11-lead-magnets-linkedin.md`

Los lead magnets de LinkedIn (PDFs, carruseles, checklists, plantillas) captan leads a través de comentarios y mensajes directos. Funcionan porque dan valor inmediato y abren una conversación de forma natural. Esta táctica tiene fecha de caducidad: úsala mientras el formato siga generando interacción.

**Qué hacer:**

1. Identifica 3-5 temas de lead magnet. Los buenos lead magnets son:
   - **Concretos:** «La auditoría del perfil de LinkedIn en 7 pasos para fundadores de SaaS» gana a «Consejos de LinkedIn»
   - **Útiles al momento:** el lector puede aplicarlo hoy
   - **Conectados con tu producto:** llevan de forma natural a tu solución sin ser un discurso de venta
   - **Basados en tus pilares de contenido** (tarea 2) y en tu narrativa estratégica (tarea 1)

2. Para cada lead magnet, define:
   - **Formato:** guía en PDF, carrusel, checklist, plantilla, archivo de ejemplos, chuleta
   - **Gancho:** el post de LinkedIn que lo promociona. ¿Qué hace que alguien deje de hacer scroll?
   - **Mecanismo de entrega:** ¿comentar «PDF» y enviarlo por mensaje directo? ¿Enlace en los comentarios? ¿Descarga directa?
   - **Secuencia de seguimiento:** ¿qué pasa después de que reciban el lead magnet? (¿Conversación por mensaje directo, nutrición por email, nada?)

3. Crea el primer lead magnet. Ayuda al usuario a redactar el contenido:
   - Que esté enfocado: 1-3 páginas como máximo en un PDF, 8-12 diapositivas en un carrusel
   - Incluye la marca (logo, web, CTA en la última página)
   - Que se sostenga solo: valioso aunque nunca visiten tu web

4. Escribe el post de LinkedIn que lo promociona. Usa la estructura gancho-valor-CTA:
   - **Gancho:** la primera línea que detiene el scroll (romper el patrón, una afirmación fuerte o un dolor reconocible)
   - **Valor:** qué contiene el lead magnet y por qué importa
   - **CTA:** una instrucción clara: «Comenta "GUÍA" y te la mando por privado»

5. Planifica el flujo de mensajes directos: a mano los primeros 50 leads y después automatízalo con herramientas si el volumen lo justifica. El mensaje debe entregar el material Y abrir una conversación, no solo soltar un enlace.

**El entregable debe incluir:** 3-5 conceptos de lead magnet con sus ganchos, el borrador del contenido del primer lead magnet, el borrador del post de promoción, el guion del mensaje directo y el plan de seguimiento.

El post, el lead magnet y el mensaje directo son texto publicable: repásalos contra `.claude/rules/escritura-sin-ia.md` antes de entregarlos. Para el diseño del carrusel, sugiere `/linkedin-carousels`.

---

## Tarea 6: social selling en LinkedIn

**Duración:** continua | **Entregable:** `outputs/gtm/MMAA-11-social-selling.md`

El social selling no consiste en lanzar discursos de venta por mensaje directo. Consiste en construir relaciones a escala interactuando con el contenido de las personas adecuadas, aportando valor y ganándote el derecho a abrir conversaciones. Piensa en hacer networking digital, no en hacer prospección en frío.

**Qué hacer:**

1. Define la lista objetivo. Ayuda al usuario a identificar 50-100 personas relevantes con las que conectar:
   - **Decisores del ICP:** personas que encajan con el perfil de cliente ideal
   - **Voces influyentes del sector:** personas a las que tu ICP sigue y en las que confía
   - **Fundadores complementarios:** personas que venden productos adyacentes y no competidores a la misma audiencia
   - **Personas que publican a menudo:** gente que publica contenido con regularidad (para que puedas interactuar)

2. Construye la rutina de interacción (diaria, 15-30 minutos):
   - **Paso 1:** revisa el feed en busca de posts de tu lista objetivo. Deja comentarios con criterio en 5-10 posts. «¡Gran post!» no cuenta: aporta una perspectiva, comparte una experiencia o haz una pregunta de verdad.
   - **Paso 2:** comparte 1-2 piezas de tu lista objetivo añadiendo tu propia opinión.
   - **Paso 3:** envía 3-5 solicitudes de conexión al día con notas personalizadas. Menciona su contenido o un contexto compartido.
   - **Paso 4:** cuando una conversación surja de forma natural, pásala a mensaje directo. Sin discurso de venta: solo sigue la conversación.

3. Crea plantillas de interacción (no guiones: puntos de partida que el usuario adapta):
   - **Marcos para comentarios:** «Yo lo he visto desde el otro lado…» / «Me cuadra porque…» / «Una cosa que añadiría…»
   - **Notas para solicitudes de conexión:** menciona un post concreto, un contacto común o un interés compartido
   - **Aperturas de conversación por mensaje directo:** continúa un hilo de comentarios, pide consejo, ofrece ayuda de verdad

4. Define el paso de la relación al negocio:
   - **Señales de interés:** interactúan con tu contenido, preguntan a qué te dedicas, mencionan un dolor relevante
   - **Frase de transición:** «Estoy trabajando en algo relacionado con esto. ¿Tendrías 15 minutos para darme tu opinión?»
   - **Nunca vendas en frío:** si no han mostrado interés, es demasiado pronto

5. Seguimiento: una hoja de cálculo sencilla o el CRM. Nombre, empresa, estado de la relación (conectados / interactuando / conversación / oportunidad), última interacción, notas.

**El entregable debe incluir:** los criterios de la lista objetivo y el plan para encontrarla, la rutina diaria de interacción, las plantillas de comentarios y mensajes directos, el marco de paso de relación a negocio y el montaje del seguimiento.

La lista objetivo y el seguimiento contienen nombres de personas reales: guárdalos en el CRM o en la carpeta del proyecto, no en archivos que se vayan a compartir. Las plantillas son texto publicable: repásalas contra `.claude/rules/escritura-sin-ia.md`. Para escribir comentarios concretos, sugiere `/linkedin-comment`.

---

## Tarea 7: amplificación con influencers

**Duración:** 1-2 semanas | **Entregable:** `outputs/gtm/MMAA-11-influencers.md`

El marketing de influencers no es solo para B2C. En B2B, los microinfluencers (de 1.000 a 50.000 seguidores en un nicho concreto) suelen traer leads más cualificados que los grandes nombres. El objetivo es la credibilidad prestada: tu ICP confía en esta persona y esta persona responde por ti.

**Qué hacer:**

1. Identifica 10-20 posibles influencers con los que colaborar. Criterios:
   - **Solapamiento de audiencia:** sus seguidores encajan con tu ICP
   - **Calidad de la interacción:** comentarios reales de personas reales, no interacción de bots
   - **Encaje de contenido:** sus temas conectan de forma natural con tu categoría de producto
   - **Accesibilidad:** con los microinfluencers (1.000-50.000) es más fácil colaborar y suelen tener tasas de interacción más altas que los macroinfluencers

2. Dónde encontrarlos:
   - Creadores de LinkedIn de tu sector
   - Personas que hacen reseñas en YouTube de tu categoría de producto
   - Presentadores de podcasts que entrevistan a tu ICP
   - Autores de newsletters de tu nicho
   - Voces activas en comunidades relevantes (Slack, Discord, Reddit)

3. Define modelos de colaboración (del compromiso más ligero al más fuerte):
   - **Reseña del producto:** acceso gratis a cambio de una reseña honesta
   - **Co-creación de contenido:** webinar conjunto, artículo a cuatro manos, intercambio de artículos como invitado
   - **Acuerdo de afiliación:** comisión por referidos (normalmente del 10 al 30 % en SaaS)
   - **Contenido patrocinado:** colocación pagada en su newsletter, podcast o redes
   - **Embajador de marca:** relación continua con promoción regular

4. Estrategia de contacto. Ayuda al usuario a redactar los mensajes de contacto:
   - Empieza por el valor para ellos (no por lo que tú necesitas)
   - Menciona su contenido concreto (demuestra que de verdad le sigues)
   - Que la primera petición sea pequeña (una reseña, no una colaboración)
   - Incluye prueba social (tracción, otros partners, menciones en prensa), sacada de `context/docs/pruebas-y-casos.md`

5. Medición: sigue cada colaboración por tráfico referido, registros y coste por adquisición. Compáralo con otros canales.

**El entregable debe incluir:** la lista corta de influencers con su porqué, los modelos de colaboración recomendados, las plantillas de contacto, el marco de medición y una estimación de presupuesto.

Los datos de seguidores o interacción de cada influencer llevan su fuente y fecha; si no los has podido comprobar, márcalos `[INFERIDO]`. Si tienes un conector de búsqueda web, úsalo para la lista corta; si no, pide los nombres al usuario. Los mensajes de contacto se repasan contra `.claude/rules/escritura-sin-ia.md`.

---

## Tarea 8: PR, entrevistas, ponencias y podcasts

**Duración:** menos de 1 semana | **Entregable:** `outputs/gtm/MMAA-11-pr-medios.md`

El objetivo son 3-5 apariciones en medios para ganar prueba social y credibilidad. Los podcasts son la puerta de entrada más fácil: cuesta poco conseguir una invitación, duran mucho y controlas el relato más que en la prensa escrita. No se trata de hacerse viral. Se trata de que te encuentren y resultes creíble cuando un cliente potencial te busque en Google.

**Qué hacer:**

1. Construye la base para medios:
   - **Temas de conversación:** 3-5 temas centrales de los que puedas hablar con credibilidad. Átalos a la narrativa estratégica (tarea 1). Deben ser temas en los que tengas experiencia de verdad o una perspectiva a contracorriente.
   - **Kit de prensa:** una página con bio (3 versiones: 1 frase, 1 párrafo y completa), foto, descripción de la empresa, logros destacados, lista de temas y apariciones anteriores (si las hay).
   - **Bio de ponente:** pensada para presentadores de podcast que leen propuestas en diagonal. Empieza por la credibilidad, no por tu producto.

2. Identifica los medios objetivo (empieza por lo más fácil):
   - **Nivel 1 (lo más fácil):** podcasts de nicho de tu sector (de 50 a 5.000 oyentes). Tasa de aceptación alta y mucho solapamiento con el ICP.
   - **Nivel 2 (intermedio):** blogs del sector, columnas como invitado, newsletters de nicho. Exige una propuesta y un borrador.
   - **Nivel 3 (más difícil):** podcasts medianos (5.000-50.000), publicaciones del sector, ponencias en congresos.
   - **Nivel 4 (aspiracional):** grandes medios, keynotes, los podcasts más escuchados. Déjalo para más adelante salvo que tengas buenos contactos.

3. Estrategia de propuesta a podcasts. Ayuda al usuario a redactar las propuestas:
   - **Investiga el programa:** escucha 2-3 episodios y menciona contenido concreto
   - **Propón el tema, no tu producto:** «Puedo hablar de [tendencia o aprendizaje] a partir de [credibilidad]»
   - **Facilítale el trabajo al presentador:** incluye un posible título del episodio, 3-5 puntos de conversación y tu bio
   - **Haz un solo seguimiento:** si no hay respuesta en 7 días, un recordatorio educado

4. Crea un registro de reservas: programa, presentador, estado de la propuesta, fecha de grabación, fecha de publicación, enlace.

5. Amplificación después de cada aparición: cada aparición en medios se reutiliza en 3-5 piezas de contenido (citas como posts, aprendizajes clave como hilos, la aparición completa compartida con tu lista de email).

**El entregable debe incluir:** el documento de temas de conversación, el borrador del kit de prensa, la lista de medios objetivo por niveles, la plantilla de propuesta a podcasts, el montaje del registro de reservas y el plan de reutilización.

Las bios y los logros salen de `context/messaging/` y `context/docs/pruebas-y-casos.md`; no inventes logros ni apariciones. Las bios y las propuestas son texto publicable: repásalas contra `.claude/rules/escritura-sin-ia.md`. Si ya hay un kit de prensa de la fase 7 (`outputs/gtm/*-07-*`), actualízalo en vez de crear otro.

---

## Tarea 9: secuencias de email

**Duración:** 1-2 semanas | **Entregable:** `outputs/gtm/MMAA-11-secuencias-email.md`

El email sigue siendo el canal de marketing con mejor retorno. El objetivo es automatizar la comunicación repetitiva para que cada lead tenga una experiencia coherente sin esfuerzo manual. Necesitas cuatro secuencias básicas; todo lo demás es optimización.

**Qué hacer:**

1. Audita lo que ya existe. Revisa los entregables de la fase 8 y `context/company/` en busca de infraestructura de email (herramienta de envío, tamaño de la lista, secuencias actuales). Si se empieza de cero, recomienda una herramienta según la fase:
   - **Fase temprana:** ConvertKit (Kit), Mailchimp o Brevo (planes gratuitos)
   - **Fase de crecimiento:** ActiveCampaign, Drip o Customer.io
   - **Escala:** HubSpot, Klaviyo o Marketo

2. Construye las cuatro secuencias básicas:

   **Secuencia de bienvenida (3-5 emails, días 0-7):**
   - Email 1 (inmediato): entrega el valor prometido y explica qué va a venir
   - Email 2 (días 1-2): tu mejor pieza de contenido, la que hace que se alegren de haberse suscrito
   - Email 3 (días 3-4): tu historia o narrativa estratégica (tarea 1): por qué existes y qué crees
   - Email 4 (días 5-7): CTA suave: invita a probar el producto, reservar una demo o unirse a la comunidad

   **Secuencia de nutrición (continua, semanal o quincenal):**
   - Basada en contenido: reutiliza los mejores posts, artículos del blog y casos de éxito
   - 80 % valor y 20 % promoción
   - Segmentada por interés o por fase si la lista es lo bastante grande

   **Secuencia de activación (para usuarios en prueba o freemium, 5-7 emails, días 0-14):**
   - Email 1 (inmediato): primeros pasos, una acción clave que completar
   - Emails 2-4: funcionalidades destacadas ligadas al valor (resultados, no listas de funcionalidades)
   - Emails 5-6: prueba social (casos de éxito, testimonios)
   - Email 7: CTA de upgrade con urgencia o incentivo

   **Secuencia de reenganche (para contactos inactivos, 3 emails):**
   - Email 1: «Te echamos de menos» y el mejor contenido reciente
   - Email 2: pregunta qué ha cambiado (encuesta o respuesta)
   - Email 3: último intento con una oferta fuerte o un «¿te damos de baja?»

3. Para cada email, entrega:
   - Asunto (y 1-2 alternativas para test A/B)
   - Esquema del cuerpo del email (estructura, no el texto palabra por palabra: el usuario conoce su voz)
   - CTA
   - Momento de envío

4. Ayuda a montar la lógica de segmentación: ¿cómo entran los contactos nuevos en cada secuencia? ¿Qué dispara el paso de una secuencia a otra?

**El entregable debe incluir:** el esquema de las cuatro secuencias email a email, las opciones de asunto, la lógica de segmentación y las herramientas y pasos de configuración recomendados.

Los asuntos y cualquier texto de email que redactes son publicables: repásalos contra `.claude/rules/escritura-sin-ia.md`. Los testimonios y casos solo salen de `context/docs/pruebas-y-casos.md`. Para la newsletter de la secuencia de nutrición, sugiere `/newsletter`.

---

## Tarea 10: medios de pago

**Duración:** menos de 1 mes | **Entregable:** `outputs/gtm/MMAA-11-medios-pago.md`

La publicidad de pago acelera lo que ya funciona en orgánico. NO empieces con pago antes de tener mensajes validados (fase 6), una landing que convierte (fase 7) y algo de tracción orgánica (tareas 1-3). El pago amplifica tu señal: si la señal es débil, estás pagando por amplificar ruido.

**Qué hacer:**

1. Evalúa si está preparado. El usuario necesita esto antes de gastar en anuncios:
   - [ ] Una definición clara del ICP (de la fase 3)
   - [ ] Mensajes y posicionamiento validados (de la fase 6)
   - [ ] Una landing con conversión medible (de la fase 7)
   - [ ] Algo de interacción orgánica que demuestre encaje entre mensaje y mercado
   - [ ] Presupuesto para al menos 30 días de pruebas (un mínimo de 500-2.000 $ para tener datos con sentido)

   Si no se cumplen los requisitos, dilo y señala los huecos.

2. Recomienda la plataforma de inicio según el ICP y el producto:
   - **Meta (Facebook/Instagram):** B2C, audiencias amplias, productos visuales, retargeting
   - **Google Search:** palabras clave de alta intención, cuando la gente busca soluciones de forma activa
   - **LinkedIn:** B2B con segmentación clara por cargo o tamaño de empresa (caro pero preciso)
   - **YouTube:** productos complejos que necesitan explicación, retargeting
   - **Reddit:** comunidades de nicho, herramientas para desarrolladores, productos técnicos
   - Empieza con UNA plataforma. Domínala antes de añadir una segunda.

3. Construye la estructura de la campaña inicial:
   - **Objetivo de la campaña:** ¿para qué optimizas? (Tráfico, leads, conversiones, demos)
   - **Definición de la audiencia:** criterios de segmentación basados en el ICP
   - **Plan creativo:** 3-5 variantes de anuncio para probar (ganchos, imágenes y formatos distintos)
   - **Landing:** ¿adónde lleva el anuncio? (A tu home no: a una página dedicada)
   - **Reparto del presupuesto:** presupuesto de prueba, gasto diario y cuándo tomar decisiones de escalar o cortar

4. Define el marco de pruebas:
   - **Semanas 1-2:** prueba audiencias (mismo creativo, distinta segmentación)
   - **Semanas 3-4:** prueba creativos (la audiencia ganadora, distintos mensajes)
   - **Continuo:** optimiza según el CAC, no según métricas de vanidad (clics, impresiones)
   - **Criterio para cortar:** si el CAC triplica o más el objetivo tras 2 semanas y más de 200 clics, el anuncio o la audiencia necesitan una revisión a fondo

5. Estrategia de retargeting: configura desde el primer día el retargeting a visitantes de la web, a quien abre tus emails y a quien interactúa en redes. El retargeting es casi siempre el canal de pago con mejor retorno.

6. Métricas clave: CAC (coste por adquisición), ROAS (retorno de la inversión publicitaria), CPC (coste por clic) y tasa de conversión. Ayuda al usuario a montar un dashboard sencillo.

**El entregable debe incluir:** la plataforma recomendada, la estructura de la campaña, 3-5 briefs creativos, el plan de presupuesto, el calendario de pruebas, el montaje del retargeting y la plantilla del dashboard de KPIs.

Los textos de los anuncios se repasan contra `.claude/rules/escritura-sin-ia.md`. Los CAC objetivo salen de `context/goals/` o de los entregables de la fase 5 y la fase 10; si no existen, márcalos `[INFERIDO]`.

---

## Tarea 11: construcción de comunidad

**Duración:** menos de 6 meses | **Entregable:** `outputs/gtm/MMAA-11-comunidad.md`

La comunidad es la apuesta de más largo plazo de esta fase. Se acumula despacio, pero crea un foso defensivo que a la competencia le cuesta copiar. La elección: construir tu propia comunidad O convertirte en la autoridad de una que ya existe. La mayoría de empresas en fase temprana deberían empezar por lo segundo.

**Qué hacer:**

1. Decide: construir o unirte. Ayuda al usuario a evaluarlo:

   **Únete a una comunidad existente cuando:**
   - Tu ICP ya se reúne en algún sitio (grupos de Slack, servidores de Discord, Reddit, grupos de Facebook, foros del sector)
   - No tienes recursos para gestionar una comunidad (es un trabajo a tiempo completo)
   - Todavía estás construyendo credibilidad en el sector

   **Construye tu propia comunidad cuando:**
   - Ninguna comunidad existente cubre bien tu nicho
   - La comunidad ES tu producto o una parte central de tu propuesta de valor
   - Tienes capacidad para cuidarla de forma constante durante 6 meses o más
   - Tienes una audiencia inicial (lista de email, seguidores en redes) con la que arrancarla

2. Si te unes a comunidades existentes:
   - **Identifica 3-5 comunidades** donde el ICP esté activo. Ficha cada una: plataforma, tamaño, nivel de actividad, normas, voces clave.
   - **Estrategia de interacción:** aporta valor de verdad durante 30 días antes de mencionar tu producto. Responde preguntas, comparte recursos, presenta a gente entre sí. Gánate la autoridad primero.
   - **Estrategia de contenido:** reutiliza tus pilares de contenido (tarea 2) en formatos adecuados para la comunidad. Los posts largos de LinkedIn se convierten en respuestas concisas.
   - **Camino a la conversión:** cuando alguien tenga un problema que tu producto resuelve, ayúdale Y menciona tu producto como una opción. Natural, nunca forzado.

3. Si construyes tu propia comunidad:
   - **Elección de plataforma:** Slack (profesional, B2B), Discord (técnico, gaming, público más joven), Circle (comunidades de pago), Skool (basada en cursos), grupos de Facebook (alcance amplio)
   - **Plan de arranque:** los primeros 50 miembros son los más difíciles. Invitaciones personales a tus contactos, anuncio a la lista de email, promoción en redes.
   - **Cadencia de contenido:** propuestas de conversación diarias, temas semanales, eventos mensuales (sesiones de preguntas, talleres, expertos invitados).
   - **Estructura de valor:** ¿qué consiguen los miembros que no pueden conseguir en otro sitio? Contenido exclusivo, acceso directo a ti, contactos entre iguales, recursos compartidos.
   - **Plan de moderación:** normas, quién modera, qué se elimina, cómo se gestiona la autopromoción.

4. Métricas de crecimiento:
   - **Métricas de salud:** usuarios activos diarios, publicaciones por miembro, tiempo de respuesta a las preguntas
   - **Métricas de negocio:** leads generados, conversiones atribuidas, NPS de los miembros de la comunidad
   - **Métricas de vanidad (menos importantes):** total de miembros, páginas vistas

5. Expectativas de calendario:
   - **Meses 1-2:** arranque y establecimiento de normas. Va lento. Es normal.
   - **Meses 3-4:** se forma un grupo central. Empiezan a surgir conversaciones sin que tú intervengas.
   - **Meses 5-6:** empieza el crecimiento orgánico. Los miembros invitan a otros. Empieza la acumulación.

**El entregable debe incluir:** la decisión de construir o unirse con su porqué, la plataforma elegida, el plan de interacción o de arranque, la cadencia de contenido, las métricas de crecimiento y los objetivos por hitos a 6 meses.

---

## Resumen: lo que has construido en la fase 11

Al terminar las tareas anteriores, el usuario debería tener una máquina de marketing en marcha:

| Entregable | Qué aporta |
|--------|-----------------|
| `MMAA-11-narrativa-estrategica.md` | La gran historia que da coherencia a todo el marketing y hace que tu producto parezca inevitable |
| `MMAA-11-estrategia-contenidos.md` | Pilares de contenido, calendario y plan de distribución relacionados con el recorrido del comprador |
| `MMAA-11-plan-redes.md` | Cadencia de publicación, plantillas de post y flujo por lotes para estar presente con constancia |
| `MMAA-11-entrenamiento-ia.md` | Perfil de voz para la IA y flujo de trabajo para crear contenido más rápido |
| `MMAA-11-lead-magnets-linkedin.md` | Materiales de captación de leads con posts de promoción y secuencias de seguimiento |
| `MMAA-11-social-selling.md` | Sistema de construcción de relaciones para generar pipeline caliente |
| `MMAA-11-influencers.md` | Lista corta de influencers, modelos de colaboración y plan de contacto |
| `MMAA-11-pr-medios.md` | Kit de prensa, temas de conversación, propuestas a podcasts y registro de apariciones |
| `MMAA-11-secuencias-email.md` | Cuatro secuencias de email automatizadas: bienvenida, nutrición, activación y reenganche |
| `MMAA-11-medios-pago.md` | Estrategia de publicidad de pago con estructura de campaña, plan de pruebas y retargeting |
| `MMAA-11-comunidad.md` | Plan de presencia en comunidad (construir o unirse) con estrategia de interacción y objetivos de crecimiento |

**La fase 11 es especial porque la mayoría de estas tareas son continuas.** Los entregables son planos de trabajo, no resultados de una sola vez. El usuario debería revisarlos y afinarlos cada mes a medida que aprende qué conecta con su audiencia.

### Siguientes pasos

Pasa a la **fase 12: `/executing-sales`** para construir el motor de ventas directas: presentación de ventas, casos de éxito, secuencias de outbound, partnerships y account-based marketing.

---

## Para ir más lejos

- **«Go-To-Market Strategist», de Maja Voje:** el capítulo de marketing explica el marco completo detrás de estas tareas, incluidas la priorización de canales y la metodología de la narrativa estratégica.
- **«Building a StoryBrand», de Donald Miller:** lectura esencial para la tarea 1. El marco SB7 para construir una narrativa en la que el cliente es el héroe y tu producto es el guía.
- **«They Ask, You Answer», de Marcus Sheridan:** fundamentos de estrategia de contenidos (tarea 2): responde a las preguntas que tus compradores se hacen de verdad.
- **«$100M Leads», de Alex Hormozi:** marcos prácticos para lead magnets (tarea 5), medios de pago (tarea 10) y contenido que genera leads además de interacción.
- **«Jab, Jab, Jab, Right Hook», de Gary Vaynerchuk:** filosofía de social selling y de publicación en redes (tareas 3 y 6): aporta valor una y otra vez antes de pedir nada.
- **«The Community Canvas», de Fabian Pfortmüller:** marco para diseñar comunidades con intención (tarea 11), con propósito, estructura y modelos de interacción.

---

## Al terminar

- **Dónde se guarda:** cada entregable va a `outputs/gtm/MMAA-11-<tema>.md` (mes y año, por ejemplo `1126-11-secuencias-email.md`). Si el trabajo es para un cliente o proyecto concreto, guárdalo en la carpeta de ese proyecto dentro de `active-projects/<proyecto>/` y no mezcles su voz ni su estrategia con las de otro. Las piezas listas para publicar (posts, emails, lead magnets) pueden ir además a su canal: `outputs/social/linkedin/`, `outputs/content/`. Si algo actualiza un archivo actual sin fecha (`context/positioning/`, `context/brand/`, `context/expert-pov/`), propón el cambio en ese archivo en vez de duplicarlo.
- **Evidencia:** toda cifra, caso o testimonio propio sale de `context/docs/pruebas-y-casos.md`. Los datos externos (tendencias, tamaños de audiencia, costes de anuncios, comisiones habituales) llevan su fuente; lo que sea estimación tuya se marca `[INFERIDO]`. Las listas de personas (social selling, influencers, medios) son datos personales: no salen del equipo.
- **Texto publicable:** la narrativa en sus versiones públicas, los posts, los lead magnets, los mensajes directos, las bios, las propuestas a podcasts, los emails y los anuncios se repasan contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`) antes de entregarlos.
- **Siguiente paso:** fase 12 con `/executing-sales`, que lee estos entregables de `outputs/gtm/`. Para producir el contenido de cada semana, `/linkedin-weekly-content` o `/newsletter`.
