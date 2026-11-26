---
name: building-communication-engine
description: 'Fase 8 de 12 del método GTM Strategist: monta el motor de comunicación que lleva tu mensaje al mercado. Te guía para elegir motions GTM (inbound, outbound, PLG, comunidad, partners) con puntuación, quedarte con 2 o 3 canales, proyectar el embudo hacia atrás desde el objetivo de ingresos, redactar 5 o más posts previos al lanzamiento, arrancar la newsletter, reunir 5 o más pruebas sociales, decidir marketplaces de lanzamiento, hacer el presupuesto GTM y presentar el plan de lanzamiento al equipo. Úsala cuando digas "qué canales uso", "presupuesto de marketing para el lanzamiento", "proyecta mi embudo", "recoger testimonios", "plan de lanzamiento para el equipo", "GTM motions", "channel strategy" o "launch plan". No es para definir las etapas y criterios del embudo (usa /funnel-strategy) ni los KPIs del trimestre (usa /goals).'
version: '1.0.0'
---

# Construir el motor de comunicación GTM · Fase 8 de 12

Esta es la fase 8 del método GTM Strategist de Maja Voje. Tienes el producto definido, el precio fijado, el posicionamiento hecho y los activos de lanzamiento preparados. Ahora construyes el motor que lleva tu mensaje al mercado.

**Esta fase responde a:** ¿cómo vamos a llegar a nuestro mercado, por qué canales, con qué presupuesto y quién se encarga de qué?

El método tiene 12 fases que se encadenan: cada una lee lo que dejó la anterior en `outputs/gtm/` y deja ahí sus entregables. Esta fase lee las fases 1, 3, 5, 6 y 7 y alimenta la fase 9 (`/executing-launch`).

---

## Antes de empezar

**Lee primero el contexto.** Archivos clave:

| Qué necesitas | Dónde está |
|---|---|
| Mercado objetivo y cliente ideal (dónde está, qué lee, a quién escucha) | `context/icp/` |
| Equipo, recursos, horas disponibles y presupuesto | `context/company/` |
| Objetivos de 90 días, KPIs y forma de medir | `context/goals/` (incluido `measurement.md`) |
| Etapas del embudo, si ya están definidas | `context/goals/` o el resultado de `/funnel-strategy` |
| Voz y tono | `context/brand/` |
| Mensajes, pitch, bio y CTA | `context/messaging/` |
| Punto de vista propio para el contenido | `context/expert-pov/` |
| Pruebas, testimonios y cifras propias | `context/docs/pruebas-y-casos.md` (única fuente de cifras propias) |
| Entrevistas y llamadas (frases positivas de clientes) | `context/transcripciones/` y `context/win-loss/` |

Si falta algo, dilo y ofrece la skill que lo rellena: `/icp-research`, `/company-context`, `/goals`, `/funnel-strategy`, `/tov-guidelines`, `/messaging`, `/expert-pov`. Nunca inventes ese contexto.

**Revisa lo que dejaron las fases anteriores en `outputs/gtm/`.** Esta fase se apoya en:
- `outputs/gtm/*-01-*.md`: canvas OPE, propuesta de valor, plan de 90 días (fase 1).
- `outputs/gtm/*-03-*.md`: ICP y ECP validados, personas (fase 3).
- `outputs/gtm/*-05-*.md`: estrategia de precio y modelo de negocio (fase 5).
- `outputs/gtm/*-06-*.md`: posicionamiento, UVP y USP, casa de mensajes (fase 6).
- `outputs/gtm/*-07-*.md`: web, demo, kit de prensa, pitch deck (fase 7).

Si faltan entregables clave, di qué fase conviene completar primero y por qué (`/setting-pricing`, `/crafting-positioning`, `/preparing-launch-assets`). Si la persona sigue igualmente, marca las suposiciones como `[INFERIDO]`.

**Plan primero.** Antes de empezar, enseña un plan corto y espera el visto bueno: qué has entendido, qué tareas vas a hacer de las nueve, qué archivos vas a crear en `outputs/gtm/` y qué datos vas a pedir. Trabaja una tarea cada vez: presenta el entregable, pide comentarios y pasa a la siguiente.

---

## Tarea 1: Elige acciones GTM y entiende las motions GTM

**Archivo:** `outputs/gtm/MMAA-08-motions-gtm.md`
**Duración:** de 1 a 3 horas.

Mapea las cinco motions GTM principales (las formas de salir al mercado) y elige las que encajan con tu etapa y tus recursos.

**Las cinco motions GTM:** inbound (el contenido y el SEO atraen a los prospectos hacia ti), outbound (contacto directo), product-led o PLG (prueba gratuita o freemium), community-led (primero construyes audiencia), partner-led (aprovechas la audiencia de otros).

Puntúa cada motion de 1 a 5 en: encaje con el ICP, encaje con tus recursos, tiempo hasta ver resultados, escalabilidad y encaje con la etapa.

**Opciones por defecto según la etapa:**
- Antes del lanzamiento: community-led + outbound (construir audiencia antes que producto).
- Recién lanzado: outbound + inbound (el contacto directo da feedback más rápido).
- Después del lanzamiento: inbound + PLG (el contenido se acumula; el producto se vende solo).
- Escalando: las cinco, según los datos de cada canal.

Dentro de cada motion, elige acciones concretas. No lo intentes todo: elige de 3 a 5 acciones en total entre todas las motions. Entrega: motions elegidas (ordenadas y con su puntuación), acciones GTM elegidas (con responsable, calendario y métrica de éxito), motions descartadas por ahora (y por qué) y suposiciones clave que validar.

---

## Tarea 2: Reduce los canales

**Archivo:** `outputs/gtm/MMAA-08-seleccion-canales.md`
**Duración:** de 1 a 3 horas.

Elige 2 o 3 canales como máximo. Mejor dominar un canal que ser mediocre en cinco.

Para cada canal candidato, valora: presencia del ICP (¿están ahí de verdad?, ¿con qué evidencia?), encaje entre contenido y mercado, densidad de competencia, coste de entrar, facilidad de medir y potencial de acumularse con el tiempo.

**Guía rápida de canales** (cifras orientativas del método, ajústalas a tu caso):
- **LinkedIn (B2B):** de 3 a 5 posts por semana, mejor el perfil personal que la página de empresa, de 2 a 4 meses hasta tener tracción.
- **Email o newsletter:** como mínimo semanal, 80 % valor y 20 % venta, de 1 a 3 meses hasta tener una lista que interactúa.
- **SEO o contenido:** de 2 a 4 artículos por semana, de 4 a 8 meses (se acumula despacio, techo alto).
- **Product Hunt:** un único evento, necesita más de 50 apoyos, pico inmediato y luego caída.
- **Anuncios de pago:** resultados inmediatos, caros si no se optimizan, necesitas conocer tus tasas de conversión.

Entrega: 2 o 3 canales elegidos (con evidencia, cadencia, responsable, objetivo a 90 días y coste mensual), canales descartados y un plan de secuencia mes a mes.

---

## Tarea 3: Proyecta tu embudo

**Archivo:** `outputs/gtm/MMAA-08-proyeccion-embudo.md`
**Duración:** de 1 a 3 horas.

Modela el embudo de arriba abajo. Trabaja hacia atrás desde el objetivo de ingresos.

**Cálculo del embudo hacia atrás:** empieza por el objetivo de ingresos (de `context/goals/`; si no está, pídelo, no lo inventes) → divídelo por el tamaño medio de la venta → clientes necesarios → divide por la tasa de cierre → oportunidades necesarias → sigue subiendo por SQL, MQL, leads y visitas. Usa como punto de partida referencias del sector (SaaS B2B: 2-5 % de visita a lead, 20-30 % de oportunidad a cliente; B2C: 1-3 % de visita a lead, 2-5 % de prueba a cliente). Si tienes tasas reales en `context/docs/pruebas-y-casos.md` o en `context/goals/measurement.md`, usa esas y di de dónde salen; las de referencia se marcan como supuesto.

Desglosa el embudo por cada canal elegido. Modela tres escenarios (conservador, a la mitad de la referencia; base, en la referencia; optimista, un 30 % por encima).

Entrega: objetivo de ingresos, modelo de embudo hacia atrás, desglose por canal, análisis de sensibilidad (3 escenarios), palancas clave que optimizar, y suposiciones y riesgos.

---

## Tarea 4: Redacta 5 o más posts para redes

**Archivo:** `outputs/gtm/MMAA-08-borradores-redes.md`
**Duración:** de 1 a 3 horas.

Contenido previo al lanzamiento para tu perfil personal, para que cuando los prospectos te busquen no encuentren un perfil fantasma. El objetivo es dar credibilidad y avisar de que viene algo; vender todavía no.

**Cinco categorías de post:** señal de experiencia ("Llevo X meses estudiando..."), detrás de las cámaras ("Construir [producto] me ha enseñado..."), foco en el problema ("Todos los [ICP] con los que hablo se quejan de lo mismo..."), idea u opinión a contracorriente ("[Creencia común] está equivocada..."), adelanto de prueba social ("Acabamos de terminar nuestra entrevista número 10...").

Escribe desde la experiencia personal. Usa números e historias concretas, pero solo reales: las historias y cifras las da la persona o salen de `context/docs/pruebas-y-casos.md`; si falta una, pon `[AÑADIR DATO]` en vez de inventarla. Gancho en la primera línea. Cierra con algo que invite a responder (una pregunta, mejor que un CTA). Respeta el estilo propio de cada plataforma. Usa la voz de `context/brand/` y el punto de vista de `context/expert-pov/`.

Entrega: 5 o más borradores completos (cada uno con su categoría, plataforma y momento respecto al lanzamiento) y un calendario de publicación. Si quieres planificar semanas enteras de LinkedIn después, sigue con `/linkedin-weekly-content` si la tienes instalada.

---

## Tarea 5: Lanza la newsletter o un canal de novedades

**Archivo:** `outputs/gtm/MMAA-08-plan-newsletter.md`
**Duración:** de 1 a 3 horas.

Arranca una newsletter o un canal cerrado de novedades para inversores y socios, primeros usuarios y apoyos.

**Opciones:** newsletter por email (Beehiiv, Kit, Substack), blog cerrado o página de novedades, novedades en una comunidad privada (Discord o Slack), newsletter de LinkedIn.

**Contenido de cada número:** novedades de avance (2-3 párrafos), una idea o aprendizaje (3-5 párrafos) y una petición o CTA concreto (1-2 frases).

**Los 4 primeros números:** n.º 1, el porqué (historia de origen y validación del problema); n.º 2, el cómo (enfoque y qué lo hace distinto); n.º 3, la prueba (primeras señales, fragmentos de entrevistas); n.º 4, el lanzamiento (detalles y acceso anticipado exclusivo).

Entrega: estrategia (formato, herramienta, frecuencia, tamaño objetivo de la lista), plan para conseguir los primeros 100 suscriptores, calendario de contenido de los 4 números, borrador completo del número 1 y métricas que seguir (apertura por encima del 40 %, clics por encima del 5 %, respuestas por encima del 2 %, como referencias orientativas).

Si en el número 3 usas fragmentos de entrevistas, van textuales, con el rol del hablante y sin datos personales de clientes finales (regla `.claude/rules/pii-redaction.md`), y solo con permiso.

---

## Tarea 6: Reúne pruebas sociales (5 o más)

**Archivo:** `outputs/gtm/MMAA-08-prueba-social.md`
**Duración:** de 1 a 3 días.

La prueba social es la palanca de conversión más fuerte que tienes. Reúne al menos 5 antes del lanzamiento.

**Jerarquía de fuerza:** cliente con nombre + métrica (lo más fuerte) → cliente con nombre + cita → muro de logos → cita anónima → estadística agregada → aval de un asesor → métrica declarada por ti (lo más débil).

**A quién pedírsela:** participantes de las entrevistas que mostraron una opinión positiva (fases 2 y 3), testers de la alpha o la beta, design partners (clientes que te ayudaron a diseñar el producto), asesores, colegas del sector que vieron tu demo.

**Cómo pedirla:** un mensaje corto que haga referencia a lo positivo concreto que dijeron. Ofrece tres opciones: cita con nombre, cita anónima o que escriban su propia versión. Antes de enviar cualquier mensaje en nombre de la persona, enséñale el borrador; enviarlo le toca a ella.

**Mejora:** convierte las citas vagas en citas concretas, siempre con su aprobación. "Está muy bien" → "Es la primera herramienta que encaja de verdad con cómo trabaja nuestro equipo". Nunca publiques la versión mejorada sin que la persona citada la haya aprobado.

Entrega: 5 o más pruebas sociales (cada una con la cita exacta, la atribución, el contexto, el estado del permiso y el mejor uso), los huecos de prueba social y un plan de contacto para conseguir más. Las que ya estén aprobadas, propón añadirlas a `context/docs/pruebas-y-casos.md`.

---

## Tarea 7: Estrategia de marketplaces externos

**Archivo:** `outputs/gtm/MMAA-08-estrategia-marketplaces.md`
**Duración:** de 1 a 3 horas.

Decide qué plataformas de lanzamiento usar (si usas alguna) y cuándo.

**Plataformas clave:** Product Hunt (early adopters tecnológicos, un único evento), AppSumo (cazadores de ofertas, después del lanzamiento), Indie Hackers (fundadores sin financiación externa, construir en público), G2 o Capterra (compradores B2B, necesitas más de 10 reseñas), Hacker News (desarrolladores, impredecible), Reddit (depende del subreddit, contrario a lo promocional).

**Lanza en un marketplace si:** tu ICP está activo ahí (validado), tienes más de 50 apoyos, hay un "momento ajá" claro que se pueda enseñar en una demo y puedes aguantar un pico de tráfico. **Sáltatelo si:** tu ICP es enterprise, el producto necesita un onboarding con acompañamiento, no tienes red de apoyo o el producto no está listo para que lo examinen con lupa.

Entrega: la decisión (qué plataformas o ninguna) y, para cada plataforma elegida: por qué, calendario, objetivo, checklist de preparación y plan de red de apoyo.

---

## Tarea 8: Presupuesto GTM

**Archivo:** `outputs/gtm/MMAA-08-presupuesto-gtm.md`
**Duración:** de 1 a 3 horas.

Construye un presupuesto GTM realista que relacione el gasto de cada canal con el retorno esperado.

**Categorías de presupuesto** (rangos orientativos del método): herramientas y suscripciones (100-500 €/mes), creación de contenido (0-2.000 €/mes), publicidad de pago (0-5.000 €/mes, empieza con poco), eventos y comunidad (0-1.000 €/mes), partnerships (a comisión por resultados), prensa y contacto con medios (0-2.000 € de una vez), coste de tiempo (horas del fundador a su coste de oportunidad, normalmente la partida más grande).

**Retorno por canal:** para cada canal, estima: gasto mensual, tiempo invertido (horas x coste de oportunidad), leads esperados al mes, clientes esperados al mes, CAC, ratio LTV:CAC (objetivo por encima de 3:1) y periodo de recuperación. Toma el LTV y el CAC del modelo de negocio de la fase 5 si existe.

Entrega: resumen del presupuesto del primer trimestre (dinero y tiempo), tabla de presupuesto mes a mes, proyección de retorno por canal, reglas de presupuesto (porcentaje máximo en canales sin probar, cada cuánto se revisa) y lo que no se presupuesta y por qué.

Todas las estimaciones van marcadas como supuesto `[INFERIDO]`, separadas de los costes reales que te dé la persona.

---

## Tarea 9: Presenta el plan de lanzamiento al equipo

**Archivo:** `outputs/gtm/MMAA-08-plan-lanzamiento.md`
**Duración:** de 1 a 3 horas.

Reúne todo lo de las tareas 1 a 8 y los entregables de las fases anteriores en un único plan de lanzamiento para conseguir el apoyo del equipo.

**Estructura:** la oportunidad (problema, por qué ahora, cliente objetivo; de las fases 1 a 3), nuestro enfoque (motions, canales, embudo; tareas 1 a 3), activos y preparación del lanzamiento (de la fase 7 y las tareas 4 a 7), presupuesto y recursos (tarea 8), calendario y responsables (semana a semana durante 4 a 8 semanas, con matriz RACI, es decir, quién lo hace, quién responde, a quién se consulta y a quién se informa) y métricas de éxito (objetivos a 30, 60 y 90 días).

Incluye una checklist de preparación del lanzamiento que cubra todos los entregables anteriores. Incluye los riesgos con su probabilidad, impacto y mitigación. Incluye las decisiones concretas que hacen falta (quién decide y para cuándo).

Entrega: el documento completo del plan de lanzamiento con resumen ejecutivo, todas las secciones, matriz RACI, calendario, checklist de preparación, riesgos y decisiones pendientes. En la matriz RACI usa roles (fundador, marketing, ventas); los nombres de personas los pone el equipo.

---

## Resumen

La fase 8 convierte tu posicionamiento y tus activos en un motor que funciona. Ahora deberías tener:

1. Motions y acciones GTM elegidas según la etapa y los recursos.
2. 2 o 3 canales elegidos con evidencia de que tu ICP está ahí.
3. Un modelo de embudo para probar e iterar.
4. Contenido en redes listo para dar credibilidad antes del lanzamiento.
5. Una newsletter o canal de novedades para tus apoyos.
6. 5 o más pruebas sociales para convertir.
7. Una estrategia de marketplaces (o la decisión consciente de no usarlos).
8. Un presupuesto realista que relaciona gasto con retorno.
9. Un plan de lanzamiento con responsables, calendario y métricas.

**Siguiente fase:** fase 9 (`/executing-launch`), apretar el gatillo de todo lo que has planificado aquí.

---

## Para profundizar

- **Cada canal en detalle:** la fase 11 (`/running-marketing`) trata cada canal a fondo.
- **Secuencias de outbound:** la fase 12 (`/executing-sales`) cubre la prospección y el contacto en frío.
- **Optimizar el embudo:** vuelve a la tarea 3 con datos reales cuando tengas tráfico.
- **Reequilibrar el presupuesto:** revísalo cada mes. Corta lo que no funciona y dobla la apuesta en lo que sí.

---

## Al terminar

1. **Guardado.** Cada tarea se guarda en `outputs/gtm/MMAA-08-<tema>.md` (mes y año de hoy, por ejemplo `1126-08-presupuesto-gtm.md`), con los nombres de cada tarea. Si el trabajo es para un cliente o proyecto, va en `active-projects/<proyecto>/outputs/gtm/` y no se mezcla con otros clientes. Los borradores de posts y de newsletter pueden copiarse también a `outputs/social/linkedin/` y `outputs/content/` cuando estén listos para publicar.
2. **Archivos actuales.** Si los canales, el embudo o los KPIs cambian lo que hay en `context/goals/` (o en `measurement.md`), y si hay pruebas sociales nuevas aprobadas para `context/docs/pruebas-y-casos.md`, propón el cambio en esos archivos en vez de duplicarlo, y espera confirmación.
3. **Evidencia.** Las tasas de conversión, los costes y los objetivos llevan su fuente: dato real de la persona, `context/goals/`, `context/docs/pruebas-y-casos.md` o referencia del sector marcada como supuesto. Las citas de prueba social van textuales, con su atribución y el estado del permiso. Nada de historias o cifras inventadas en los posts. Datos personales de clientes finales, enmascarados.
4. **Texto publicable.** Los posts, la newsletter, los mensajes para pedir testimonios y las citas de prueba social son texto público: repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`) antes de entregarlos. Ningún mensaje se envía en nombre de la persona sin su visto bueno.
5. **Siguiente paso.** Sugiere la fase 9, `/executing-launch`.
