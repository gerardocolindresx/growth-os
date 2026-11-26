---
name: building-gtm-system
description: 'Fase 10 de 12 del método GTM Strategist: después del lanzamiento, convierte lo que funcionó en sistemas repetibles. Flujo guiado, tarea a tarea: retrospectiva del lanzamiento, montaje del CRM, (re)definición de motions GTM con puntuación y regla 80/20, roadmap GTM trimestral con matriz impacto/esfuerzo, growth sprints con backlog ICE, backlog de CRO con puntuación PIE, growth loops, SOPs y exploración de mercados nuevos. Úsala cuando digas "ya hemos lanzado, ¿y ahora qué?", "retrospectiva del lanzamiento", "montar el CRM", "growth sprints", "diseñar un growth loop", "escribir los SOPs", "roadmap GTM del trimestre", "post-launch GTM system" o "growth loops". No es para diseñar las etapas del funnel desde cero (usa /funnel-strategy) ni para fijar KPIs y metas (usa /goals).'
version: '1.0.0'
---

# Fase 10: construir un sistema GTM después del lanzamiento

Estás ejecutando la fase 10 del método GTM Strategist de Maja Voje (probado con más de 1.000 empresas). El lanzamiento ya ha pasado. Esta fase pasa de la ejecución puntual a construir sistemas repetibles y escalables. El objetivo: convertir lo que funcionó en una máquina que funcione sin heroicidades.

Habla en español de España, tuteando y sin relleno.

## Antes de empezar

1. **Lee el contexto.** Antes de nada, lee estos archivos de `context/`:
   - `context/company/` (producto o servicio, modelo de negocio, equipo y recursos)
   - `context/icp/` (mercado objetivo, ICP y personas validadas)
   - `context/positioning/` y `context/messaging/` (posicionamiento y mensajes)
   - `context/goals/` (objetivos de 90 días, KPIs y `measurement.md`)
   - `context/docs/pruebas-y-casos.md` (tracción y evidencia; única fuente de cifras propias)
   - `context/win-loss/` si existe (por qué se gana y se pierde; útil para el CRM y las motions)

   Si están vacíos los campos críticos (producto o servicio, mercado objetivo, modelo de negocio, tracción y evidencia), dilo y ofrece la skill que los rellena: `/company-context`, `/icp-research`, `/goals` o `/funnel-strategy`. Nunca inventes ese contexto: pregunta.

2. **Revisa lo que dejaron las fases anteriores en `outputs/gtm/`.** Esta fase se apoya directamente en:
   - `outputs/gtm/*-09-*` (plan de ejecución del lanzamiento y sus resultados)
   - `outputs/gtm/*-08-*` (motor de comunicación, canales y funnel)
   - `outputs/gtm/*-06-*` (posicionamiento y mensajes)
   - `outputs/gtm/*-05-*` (estrategia de precios y modelo de negocio)
   - `outputs/gtm/*-03-*` (ICP y personas validadas)
   - `outputs/gtm/*-01-*` (plan de 90 días con los objetivos originales, para comparar)

   Si existen los entregables de la fase 9, úsalos a fondo: esta fase es la continuación directa del lanzamiento. Si faltan entregables anteriores, pregunta qué fases ha completado el usuario y trabaja con lo que haya. La fase 10 vale más cuando hay datos reales del lanzamiento. Si el usuario quiere saltarse fases, déjale, pero avisa de qué suposiciones está haciendo y qué evidencia le falta.

3. **Plan primero.** Enseña un plan corto: qué has entendido, qué tareas de las nueve vas a hacer y en qué orden, y qué archivos vas a crear en `outputs/gtm/`. Espera el visto bueno antes de empezar.

4. **Trabaja una tarea cada vez.** Presenta el entregable, recoge feedback y pasa a la siguiente tarea. No sueltes las nueve tareas de golpe.

### Cómo trabajas en esta fase
- Concreto, nunca genérico: cada recomendación se ajusta al producto, al mercado y al ICP del usuario, con su contexto y sus entregables anteriores.
- Lo práctico gana a lo perfecto: recomienda la versión más simple que funcione para un equipo con pocos recursos.
- Cuando uses un marco (ICE, PIE, growth loop, K-factor, regla 80/20), explica en una línea qué es.

---

## Tarea 1: retrospectiva del lanzamiento

**Duración:** menos de 1 día | **Entregable:** `outputs/gtm/MMAA-10-retrospectiva-lanzamiento.md`

Lo más importante que puedes hacer después de lanzar es una retrospectiva estructurada mientras la experiencia está fresca. La mayoría de equipos se la salta y luego repite los mismos errores en el siguiente lanzamiento. No seas como la mayoría.

**Qué hacer:**

1. **Reúne los datos.** Ayuda al usuario a recopilar las métricas clave del lanzamiento:
   - **Métricas de notoriedad:** alcance, impresiones, menciones en prensa, interacción en redes
   - **Métricas de captación:** tráfico web, registros, peticiones de demo, inicios de prueba
   - **Métricas de activación:** usuarios que completaron el onboarding y llegaron al primer momento de valor
   - **Métricas de ingresos:** acuerdos cerrados, ingresos generados, pipeline creado
   - **Cumplimiento del calendario:** ¿qué salió a tiempo y qué se retrasó?

2. **Aplica el marco de retrospectiva.** Estructura el análisis alrededor de cuatro preguntas:
   - **¿Qué funcionó?** Tácticas, canales y mensajes concretos que dieron resultados. Cuantifica siempre que puedas.
   - **¿Qué no funcionó?** Lo que rindió por debajo de lo esperado. Sé honesto: aquí está el aprendizaje.
   - **¿Qué te sorprendió?** Victorias inesperadas, fracasos inesperados, señales que no viste venir.
   - **¿Qué harías distinto?** Si lanzaras otra vez mañana, ¿qué cambiarías?

3. **Desglose canal a canal.** Para cada canal usado en el lanzamiento:
   - Tráfico o leads generados
   - Tasa de conversión
   - Coste (tiempo y dinero)
   - Calidad de los leads (¿convirtieron más adelante en el funnel?)

4. **Compara con los objetivos originales.** Saca los objetivos de 90 días de `context/goals/` o de `outputs/gtm/*-01-plan-90-dias*`. ¿Dónde llegaste, dónde te quedaste corto y dónde superaste los objetivos?

5. **Extrae los 5 aprendizajes principales.** Nada de observaciones vagas: aprendizajes concretos y accionables que guíen el próximo trimestre.

**El entregable debe incluir:** un resumen de datos, la retrospectiva de las cuatro preguntas, el desglose por canal, la comparación con los objetivos y los aprendizajes priorizados.

Cada cifra lleva su fuente (herramienta de analítica, CRM, captura del registro de la fase 9). Las que el usuario confirme como resultados propios se proponen para `context/docs/pruebas-y-casos.md`; no se añaden sin su visto bueno.

---

## Tarea 2: montaje del CRM

**Duración:** 1-3 horas | **Entregable:** `outputs/gtm/MMAA-10-crm.md`

No necesitas Salesforce. Necesitas un sistema que siga tu pipeline para que no se te escapen oportunidades. El mejor CRM es el que tu equipo usa de verdad.

**Qué hacer:**

1. **Evalúa la situación actual.** Pregunta al usuario:
   - ¿Qué usas ahora? (¿Hoja de cálculo, HubSpot gratis, Pipedrive, nada?)
   - ¿Cuántos acuerdos o leads activos tienes a la vez?
   - ¿Cuántas personas necesitan acceso?
   - ¿Qué presupuesto hay para herramientas?

2. **Recomienda la herramienta adecuada para la fase:**
   - **Menos de 20 acuerdos, fundador en solitario:** una hoja de cálculo o un tablero de Notion valen
   - **20-100 acuerdos, equipo pequeño:** HubSpot CRM gratis o Pipedrive Starter
   - **Más de 100 acuerdos, equipo en crecimiento:** HubSpot Starter o Pipedrive Professional
   - El criterio clave: ¿lo va a usar el equipo de verdad? La sofisticación no vale nada sin adopción.

3. **Define las etapas del pipeline.** Ajústalas al proceso de venta del usuario:
   - Relaciona las etapas con acciones reales del comprador (no con hitos internos)
   - Cada etapa tiene criterios claros de entrada y de salida
   - Ejemplo para SaaS B2B: Lead entrante > Cualificado > Demo agendada > Demo hecha > Propuesta enviada > Negociación > Ganado / Perdido
   - Menos de 7 etapas: más etapas significa más fricción

4. **Define los campos esenciales.** Solo lo que hace falta ahora:
   - Contacto: nombre, email, empresa, fuente o canal
   - Acuerdo: valor, etapa, fecha prevista de cierre, siguiente acción, responsable
   - Personalizados: 2-3 campos propios del negocio del usuario (por ejemplo, caso de uso, tamaño de empresa, puntuación de encaje con el ICP)
   - Regla: si un campo no se va a usar para tomar una decisión, no lo crees

5. **Fija reglas de higiene.** Reglas sencillas para mantener los datos limpios:
   - Los acuerdos sin actividad durante X días se marcan
   - La etapa se actualiza después de cada interacción con el cliente
   - Un acuerdo perdido exige un motivo (lista desplegable, no texto libre)
   - Ritual semanal de 15 minutos de revisión del pipeline

**El entregable debe incluir:** la herramienta recomendada con su porqué, las etapas del pipeline con criterios de entrada y salida, la definición de campos y las reglas de higiene.

Si ya existen en `outputs/` o en `context/` unas etapas de funnel o criterios MQL/SQL (por ejemplo, de `/funnel-strategy`), parte de ellas y señala las diferencias en lugar de crear otras.

---

## Tarea 3: (re)define tus motions GTM

**Duración:** 1-3 horas | **Entregable:** `outputs/gtm/MMAA-10-motions-gtm.md`

Una motion GTM es la forma en la que consigues clientes de manera repetible. La mayoría de empresas en fase temprana lo prueban todo; después del lanzamiento tienes datos para decidir qué funciona de verdad. Esta tarea te obliga a tomar esa decisión.

**Qué hacer:**

1. **Haz un catálogo de todas las motions que has probado.** Sácalas de los datos del lanzamiento y de los entregables anteriores:
   - **Inbound:** contenido, SEO, redes sociales, comunidad, referidos
   - **Outbound:** email en frío, contacto por LinkedIn, llamadas en frío, eventos
   - **Product-led:** prueba gratis, freemium, autoservicio, funcionalidades virales
   - **Partners o canal:** distribuidores, integraciones, co-marketing, afiliados
   - **Pago:** anuncios, patrocinios, colocaciones pagadas

2. **Puntúa cada motion con datos.** Para cada motion que hayas probado:
   - **Volumen:** ¿cuántos leads o usuarios generó?
   - **Conversión:** ¿qué porcentaje se convirtió en clientes de pago?
   - **CAC:** coste de captar un cliente con esta motion (incluye el tiempo)
   - **Tiempo hasta ingresos:** ¿cuánto pasa desde el primer contacto hasta el cierre?
   - **Escalabilidad:** ¿puedes multiplicarla por 10 o tiene techo?
   - **Encaje con el equipo:** ¿tienes las habilidades y los recursos para hacerla bien?

3. **Aplica la regla 80/20.** Identifica:
   - **Apostar fuerte (1-2 motions):** el mayor retorno, el mejor encaje con el equipo, las más escalables. Se llevan el 80 % de los recursos.
   - **Experimentar (1-2 motions):** señales prometedoras, pero hacen falta más datos. Reciben el 20 % de los recursos.
   - **Cortar (todo lo demás):** o no funcionó o no encaja. Elimínalas sin medias tintas.

4. **Define la motion principal.** Para la motion número 1:
   - ¿Cómo es el funnel completo?
   - ¿Cuáles son las métricas clave en cada etapa?
   - ¿Qué recursos hacen falta para hacerla de forma constante?
   - ¿Cuál es el coste por adquisición objetivo?

**El entregable debe incluir:** un catálogo de motions puntuado, la clasificación en apostar fuerte, experimentar y cortar, y la definición detallada del funnel de la motion principal.

Si una puntuación no tiene datos detrás, márcala `[INFERIDO]` y explica en qué te basas.

---

## Tarea 4: roadmap GTM

**Duración:** 1-3 días | **Entregable:** `outputs/gtm/MMAA-10-roadmap-gtm.md`

El roadmap GTM traduce tu estrategia en un plan trimestral ordenado. Alinea las iniciativas de GTM con el roadmap de producto y con los recursos que tienes de verdad.

**Qué hacer:**

1. **Define el horizonte de planificación.** Normalmente un trimestre (90 días). Divídelo en tres temas o hitos mensuales.

2. **Reúne los insumos.** Sácalos de los entregables ya hechos:
   - Aprendizajes de la retrospectiva del lanzamiento (tarea 1)
   - Motions GTM elegidas (tarea 3)
   - Roadmap de producto (funcionalidades que vienen y que afectan al GTM; ver `outputs/gtm/*-04-roadmap-producto*`)
   - Restricciones de recursos (de `context/company/`)
   - Objetivos de 90 días (de `context/goals/`)

3. **Haz la lista de iniciativas candidatas.** Lluvia de ideas de 10-20 cosas que podrías hacer. Ejemplos:
   - Poner en marcha un motor de marketing de contenidos
   - Construir una secuencia de outbound para un segmento nuevo
   - Montar un programa de referidos
   - Optimizar el funnel de registro a activación
   - Expandirse a una geografía o un vertical nuevos
   - Contratar al primer comercial o a la primera persona de marketing

4. **Prioriza con una matriz impacto/esfuerzo.** Para cada iniciativa:
   - **Impacto** (1-5): impacto esperado en ingresos o crecimiento
   - **Esfuerzo** (1-5): tiempo, dinero y complejidad que exige
   - **Dependencias:** ¿qué tiene que pasar antes?
   - **Riesgo:** ¿qué puede salir mal?

5. **Ordénalas en el roadmap.** Crea un calendario mensual o quincenal:
   - Mes 1: cimientos (lo de más impacto y menos esfuerzo, más los requisitos previos)
   - Mes 2: construir (las iniciativas centrales que necesitan los cimientos del mes 1)
   - Mes 3: escalar (amplificar lo que funciona y lanzar apuestas más grandes)

6. **Alinéalo con producto.** Cruza los hitos GTM con los lanzamientos de producto. La preparación GTM debería empezar 2-4 semanas antes de cada lanzamiento de funcionalidad.

7. **Define métricas de éxito.** Cada mes tiene 2-3 objetivos medibles ligados a las motions GTM elegidas.

**El entregable debe incluir:** la lista priorizada de iniciativas, la matriz impacto/esfuerzo, un roadmap mensual con hitos, notas de alineación con producto y las métricas de éxito.

Si los objetivos del trimestre cambian respecto a `context/goals/`, propón el cambio en ese archivo en vez de duplicarlo (o sugiere pasar por `/goals`).

---

## Tarea 5: growth sprints o sprints GTM

**Duración:** continua | **Entregable:** `outputs/gtm/MMAA-10-growth-sprints.md`

Los ciclos de sprint estructurados llevan la disciplina ágil a la ejecución GTM. En vez de apagar fuegos, haces experimentos deliberados de dos semanas con hipótesis y resultados claros.

**Qué hacer:**

1. **Explica el marco de sprint.** Un sprint GTM tiene cinco partes:
   - **Planificación del sprint** (1 hora): elige 2-3 experimentos del backlog. Define la hipótesis, la métrica de éxito y el responsable de cada uno.
   - **Ejecución** (2 semanas): lanza los experimentos. Sigue el avance a diario o cada dos días.
   - **Medición** (al final del sprint): ¿funcionó? Recoge los datos frente a las métricas de éxito.
   - **Retrospectiva** (30 min): ¿qué hemos aprendido? ¿Qué cambia en el siguiente sprint?
   - **Limpieza del backlog** (30 min): vuelve a priorizar el backlog de experimentos según lo aprendido.

2. **Monta el tablero del sprint.** Ayuda al usuario a crear un sistema de seguimiento sencillo:
   - **Backlog:** todas las ideas de experimentos, más o menos priorizadas
   - **Este sprint:** 2-3 experimentos en marcha (nunca más de 3)
   - **Hecho:** experimentos terminados con sus resultados
   - Herramientas: tablero de Notion, Trello, Linear o una hoja de cálculo

3. **Crea la plantilla de experimento.** Cada experimento necesita:
   - **Hipótesis:** «Si [hacemos X], entonces [la métrica Y] [cambiará en Z]»
   - **Métrica de éxito:** concreta, medible y con un número objetivo
   - **Plazo:** ¿cuándo sabremos si ha funcionado?
   - **Recursos necesarios:** ¿quién, qué y cuánto?
   - **Resultado:** lo que pasó de verdad (se rellena después)
   - **Aprendizaje:** ¿qué hemos aprendido, haya salido como haya salido?

4. **Siembra el backlog del primer sprint.** Con el roadmap GTM (tarea 4) y los aprendizajes de la retrospectiva (tarea 1), genera 8-12 ideas de experimentos. Priorízalas con la puntuación ICE:
   - **Impact (impacto)** (1-10): si funciona, ¿cuánto efecto tiene?
   - **Confidence (confianza)** (1-10): ¿cuánta seguridad tienes de que funcionará?
   - **Ease (facilidad)** (1-10): ¿qué fácil es de hacer?

5. **Fija la cadencia.** Recomienda un ritmo sostenible:
   - Sprints de 2 semanas para la mayoría de equipos
   - Planificación del sprint: lunes por la mañana de la semana 1
   - Revisión a mitad de sprint: viernes de la semana 1
   - Revisión del sprint y retrospectiva: viernes de la semana 2
   - Reuniones cortas: 30-60 minutos como máximo

**El entregable debe incluir:** el marco de sprint, una plantilla de tablero, una plantilla de experimento, el backlog inicial con puntuación ICE y la cadencia recomendada.

Para diseñar un experimento concreto con tamaño de muestra y duración, sugiere `/ab-testing`.

---

## Tarea 6: backlog de experimentos de CRO

**Duración:** continua | **Entregable:** `outputs/gtm/MMAA-10-backlog-cro.md`

La optimización de la tasa de conversión (CRO) convierte en clientes una parte mayor del tráfico que ya tienes. Es la actividad GTM con más palanca porque mejoras resultados sin gastar más. Esta tarea crea un sistema estructurado para hacer experimentos de CRO.

**Qué hacer:**

1. **Dibuja el funnel actual con sus tasas de conversión.** Documenta con el usuario cada paso desde la primera visita hasta el cliente de pago:
   - Visitante > Registro o lead > Activado > Cliente de pago > Retenido
   - Apunta la tasa de conversión de cada paso
   - Identifica la mayor caída: ahí es donde el CRO tiene más impacto

2. **Audita el punto de mayor caída.** Para la etapa más débil:
   - ¿Qué vive el usuario en este paso?
   - ¿Cuáles son los puntos de fricción probables?
   - ¿Qué datos tienes (mapas de calor, grabaciones de sesiones, feedback de usuarios)?
   - ¿Qué has probado ya?

3. **Genera ideas de experimentos.** Para cada etapa del funnel, 5-10 experimentos:
   - **Notoriedad > Visita:** titulares, textos de anuncios, segmentación por canal
   - **Visita > Registro:** textos de la landing, colocación del CTA, prueba social, longitud del formulario
   - **Registro > Activación:** flujo de onboarding, tiempo hasta el valor, emails de bienvenida
   - **Activación > Pago:** página de precios, duración de la prueba, avisos de upgrade, funcionalidades bloqueadas por plan
   - **Pago > Retención:** bucles de uso, emails de seguimiento, adopción de funcionalidades

4. **Prioriza el backlog.** Usa el marco PIE para cada experimento:
   - **Potential (potencial)** (1-10): ¿cuánta mejora es posible?
   - **Importance (importancia)** (1-10): ¿cuánto vale el tráfico de esta página o paso?
   - **Ease (facilidad)** (1-10): ¿qué fácil es de implementar y medir?
   - Haz la media de las tres puntuaciones para ordenar los experimentos

5. **Monta el seguimiento.** Recomienda herramientas según la fase y el presupuesto:
   - **Gratis:** Google Analytics, Hotjar en su plan gratuito (Google Optimize ya no existe: usa alternativas)
   - **Con poco presupuesto:** PostHog, Mixpanel en su plan gratuito, VWO Starter
   - **Regla clave:** nunca hagas un experimento que no puedas medir. Define la métrica antes de lanzar el test.

6. **Fija la cadencia de experimentación.** Los experimentos de CRO pueden ir dentro de los growth sprints o en paralelo:
   - 1-2 experimentos de CRO en marcha en todo momento
   - Mínimo 2 semanas por experimento (hace falta significación estadística)
   - Documenta cada resultado: hasta los fracasos enseñan algo

**El entregable debe incluir:** el mapa del funnel actual con tasas de conversión, el backlog priorizado con puntuación PIE, las herramientas recomendadas y la cadencia de experimentación.

Las tasas de conversión salen de la analítica del usuario. Si son estimaciones, se marcan `[INFERIDO]`.

---

## Tarea 7: growth loops

**Duración:** 1-2 semanas | **Entregable:** `outputs/gtm/MMAA-10-growth-loops.md`

Un growth loop (bucle de crecimiento) es un ciclo que se refuerza solo: lo que sale de un paso se convierte en la entrada del siguiente. Los funnels son lineales y pierden por el camino; los loops se acumulan. Las mejores empresas tienen al menos un loop fuerte que empuja su crecimiento.

**Qué hacer:**

1. **Explica los tres tipos de loop principales:**

   - **Loop viral:** los usuarios traen más usuarios. Ejemplo: un usuario se registra > invita a su equipo > sus compañeros invitan a sus equipos. Mecanismos: programas de referidos, acceso solo por invitación, efectos de red, resultados que se pueden compartir.

   - **Loop de contenido:** el contenido atrae usuarios que crean más contenido. Ejemplo: escribes contenido SEO > posicionas en Google > atraes registros > los usuarios crean datos o contenido > se generan más páginas SEO. Mecanismos: contenido generado por usuarios, aportaciones de la comunidad, plantillas pensadas para SEO.

   - **Loop de pago:** los ingresos financian una captación que genera más ingresos. Ejemplo: el cliente paga > los ingresos pagan anuncios > los anuncios captan un cliente nuevo > se repite. La métrica clave: el periodo de recuperación (payback). Si recuperas el CAC en 1-3 meses, el loop se sostiene solo.

2. **Evalúa qué loops encajan.** Según el producto, el modelo de negocio y las motions GTM del usuario:
   - ¿El producto tiene momentos naturales para compartir? (Viral)
   - ¿La actividad de los usuarios puede generar contenido indexable? (Contenido)
   - ¿Se recupera el CAC lo bastante rápido como para reinvertir? (Pago)
   - Valora cada loop: encaje fuerte / posible / no aplica

3. **Diseña el growth loop principal.** Para el loop que mejor encaja:
   - Dibuja cada paso del ciclo
   - Identifica la tasa de conversión de cada paso
   - Calcula el factor de multiplicación del loop (por ejemplo, cada usuario invita a 1,3 usuarios más)
   - Identifica el cuello de botella: ¿qué paso tiene la conversión más baja?

4. **Diseña amplificadores.** Para cada loop, piensa formas de aumentar el factor de multiplicación:
   - **Viral:** mejores incentivos, compartir más fácil, más momentos que merezca la pena compartir
   - **Contenido:** optimización SEO, bibliotecas de plantillas, funcionalidades de comunidad
   - **Pago:** mejor segmentación, LTV más alto, recuperación más rápida

5. **Fija las métricas del loop.** Define cómo vas a seguir su salud:
   - Viral: K-factor (invitaciones enviadas x tasa de aceptación), tiempo del ciclo viral
   - Contenido: ritmo de crecimiento del tráfico orgánico, conversión de contenido a registro
   - Pago: periodo de recuperación del CAC, ROAS, tasa de reinversión

**El entregable debe incluir:** la evaluación de encaje de los loops, el mapa detallado del loop principal con tasas de conversión, ideas de amplificadores y métricas del loop.

---

## Tarea 8: SOPs (procedimientos operativos estándar)

**Duración:** 1-3 días | **Entregable:** `outputs/gtm/MMAA-10-sops.md`

Si solo funciona cuando lo haces tú en persona, no escala. Los SOPs documentan tus procesos repetibles para que cualquiera del equipo (o una futura contratación) pueda ejecutar tu playbook.

**Qué hacer:**

1. **Identifica qué procesos necesitan SOP.** Prioriza por frecuencia e impacto:
   - **SOPs de marketing:** publicación de contenido, publicación en redes, campañas de email, gestión de anuncios, flujo de SEO
   - **SOPs de ventas:** cualificación de leads, proceso de demo, creación de propuestas, cadencia de seguimiento, traspaso de acuerdos
   - **SOPs de onboarding:** secuencia de bienvenida al cliente, ayuda con la configuración, guía hasta el primer valor, calendario de seguimiento
   - **SOPs de operaciones:** ritmo de reporting, administración de herramientas, higiene de datos, gestión de proveedores

2. **Usa el enfoque de «documenta los 3 primeros».** No intentes convertirlo todo en SOP de una vez. Pregunta:
   - ¿Qué 3 procesos repites más a menudo?
   - ¿Qué 3 procesos se romperían si te fueras de vacaciones?
   - ¿Qué 3 procesos tiene que aprender otra persona a continuación?
   - La unión de esas respuestas es tu lista de prioridades de SOPs.

3. **Escribe cada SOP con una plantilla estándar:**
   - **Propósito:** ¿por qué existe este proceso? ¿Qué resultado produce?
   - **Disparador:** ¿cuándo empieza este proceso? (Por tiempo, por evento, por petición)
   - **Pasos:** numerados, concretos, con los nombres exactos de las herramientas y las acciones. Escríbelos para alguien que no lo ha hecho nunca.
   - **Herramientas necesarias:** enlaces a herramientas, plantillas y recursos
   - **Control de calidad:** ¿cómo sabes que se ha hecho bien?
   - **Responsable:** ¿quién se encarga de este proceso?
   - **Frecuencia:** ¿cada cuánto se hace?

4. **Redacta los 3 SOPs prioritarios.** Ayuda al usuario a escribir sus tres SOPs de mayor prioridad. Cada uno debe ser lo bastante concreto como para que una persona nueva del equipo lo pueda seguir el primer día.

5. **Fija el ritmo de mantenimiento de los SOPs:**
   - Revisa los SOPs cada trimestre: los procesos evolucionan y los documentos también
   - Cuando cambies un proceso, actualiza el SOP en el momento (no «luego»)
   - Guarda todos los SOPs en un solo sitio (Notion, una carpeta de Google Docs o incluso una carpeta del repositorio)

**El entregable debe incluir:** la lista de prioridades de SOPs, 3 SOPs redactados completos con la plantilla y el ritmo de mantenimiento.

---

## Tarea 9: explora mercados nuevos

**Duración:** menos de 1 mes | **Entregable:** `outputs/gtm/MMAA-10-mercados-nuevos.md`

Explorar mercados nuevos es el premio por tener un sistema GTM que funciona. Cuando tu motion principal es repetible y rentable, puedes experimentar con la expansión. Antes no. Esta tarea da un marco para evaluar y entrar en mercados adyacentes.

**Qué hacer:**

1. **Confirma que estás preparado.** Antes de explorar mercados nuevos, comprueba:
   - La motion GTM principal es repetible (no depende de heroicidades)
   - La economía unitaria está sana (CAC menor que LTV con un periodo de recuperación aceptable)
   - El equipo tiene capacidad (la expansión no deja sin recursos al negocio principal)
   - Si algo de esto flojea, recomienda reforzar primero el negocio principal

2. **Dibuja los vectores de expansión.** Hay cuatro direcciones para crecer:
   - **Segmentos nuevos:** mismo producto, otro tipo de cliente (por ejemplo, de pymes a mid-market)
   - **Geografías nuevas:** mismo producto y segmento, otra región
   - **Casos de uso nuevos:** mismos clientes, otro problema que tu producto puede resolver
   - **Canales nuevos:** mismo producto y segmento, otra forma de distribución

3. **Evalúa cada oportunidad.** Para cada vector de expansión:
   - **Tamaño del mercado:** ¿es lo bastante grande para justificar la inversión?
   - **Adyacencia:** ¿cuánto puedes reutilizar de tu GTM actual? (Mensajes, canales, producto)
   - **Competencia:** ¿quién domina hoy este mercado? ¿Qué fuerza tiene?
   - **Evidencia:** ¿tienes ya señales? (Inbound de este segmento, peticiones para este caso de uso)
   - **Coste en recursos:** ¿qué exige entrar? (Localización, contrataciones, cambios de producto, contenido nuevo)

4. **Diseña una prueba de mercado ligera.** Para el vector más prometedor:
   - Define un experimento de 30 días para probar la demanda
   - Entrada mínima viable: ¿cuál es la forma más barata de obtener señal?
   - Criterios de éxito: ¿qué te convencería de invertir más?
   - Criterios de abandono: ¿qué te diría que pares?

5. **Planifica el playbook de expansión.** Si la prueba sale bien:
   - ¿Qué cambia en los mensajes y el posicionamiento?
   - ¿Qué contenido o materiales nuevos hacen falta?
   - ¿Cambia el proceso de venta?
   - ¿Necesitas presencia local, partners o cumplir alguna normativa?
   - Calendario: plan de 30-60-90 días para entrar en el mercado

**El entregable debe incluir:** la evaluación de preparación, la evaluación de los vectores de expansión, el diseño de la prueba ligera y un playbook de expansión condicionado al resultado.

Los tamaños de mercado y los datos de competencia llevan su fuente (URL o archivo). Para analizar a fondo un competidor del mercado nuevo, sugiere `/competitor-research`.

---

## Resumen: lo que has construido en la fase 10

Al terminar las tareas anteriores, el usuario debería tener:

| Entregable | Qué demuestra |
|--------|---------------|
| `MMAA-10-retrospectiva-lanzamiento.md` | Aprendizajes recogidos en caliente: no se repiten errores |
| `MMAA-10-crm.md` | Pipeline controlado: no se escapan oportunidades |
| `MMAA-10-motions-gtm.md` | Decisión basada en datos sobre qué motions reforzar y cuáles cortar |
| `MMAA-10-roadmap-gtm.md` | Plan trimestral ordenado y alineado con producto y recursos |
| `MMAA-10-growth-sprints.md` | Disciplina ágil aplicada al GTM con ciclos de experimentos claros |
| `MMAA-10-backlog-cro.md` | Enfoque sistemático para mejorar la conversión en cada etapa del funnel |
| `MMAA-10-growth-loops.md` | Mecanismos de crecimiento que se refuerzan solos, diseñados y medidos |
| `MMAA-10-sops.md` | Procesos repetibles documentados para que el equipo pueda escalar |
| `MMAA-10-mercados-nuevos.md` | Enfoque estructurado para expandirse cuando el negocio principal funciona |

**Esta fase convierte un lanzamiento en un sistema.** El usuario entró en la fase 10 con los resultados del lanzamiento y procesos improvisados. Sale con sistemas repetibles, experimentación estructurada y un roadmap para el próximo trimestre. Pasar de «hemos lanzado» a «tenemos una máquina GTM» es lo que separa los lanzamientos puntuales del crecimiento sostenible.

### Siguientes pasos

Pasa a la **fase 11: `/running-marketing`** para construir el motor de marketing completo: narrativa de marca, marketing de contenidos, redes sociales, email marketing, captación de pago y comunidad.

---

## Para ir más lejos

- **«Go-To-Market Strategist», de Maja Voje:** los capítulos sobre sistemas después del lanzamiento y crecimiento explican los marcos detrás de los ciclos de sprint, los growth loops y la elección de motions GTM.
- **«Hacking Growth», de Sean Ellis y Morgan Brown:** la guía de referencia sobre growth sprints, backlogs de experimentación y el marco de priorización ICE de la tarea 5.
- **«Traction», de Gabriel Weinberg y Justin Mares:** el marco Bullseye para probar y elegir canales GTM de forma sistemática, muy relacionado con la tarea 3.
- **«El método Lean Startup», de Eric Ries:** los bucles construir-medir-aprender en los que se apoyan los sprints y la experimentación de las tareas 5 y 6.
- **«Scaling Lean», de Ash Maurya:** marcos prácticos para pasar de la tracción a la escala, incluido el diseño de modelos de crecimiento de la tarea 7.

---

## Al terminar

- **Dónde se guarda:** cada entregable va a `outputs/gtm/MMAA-10-<tema>.md` (mes y año, por ejemplo `1126-10-motions-gtm.md`). Si el trabajo es para un cliente o proyecto concreto, guárdalo en la carpeta de ese proyecto dentro de `active-projects/<proyecto>/` y no mezcles su contexto con el de otro. Si un entregable actualiza algo que ya tiene archivo actual sin fecha (objetivos en `context/goals/`, aprendizajes en `context/win-loss/`, cifras en `context/docs/pruebas-y-casos.md`), propón el cambio en ese archivo en vez de duplicarlo.
- **Evidencia:** cada métrica lleva su fuente (herramienta, informe, entregable anterior). Las cifras propias salen solo de `context/docs/pruebas-y-casos.md` o de datos que el usuario aporte en la sesión. Las puntuaciones, estimaciones y tasas sin dato detrás se marcan `[INFERIDO]`. En el CRM y en los SOPs no se copian datos personales de clientes finales; si hace falta un ejemplo, se enmascara (regla `.claude/rules/pii-redaction.md`).
- **Texto publicable:** esta fase produce sobre todo documentos internos. Si algún entregable incluye textos para fuera (emails de onboarding, textos de una landing para un test de CRO), repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).
- **Siguiente paso:** fase 11 con `/running-marketing`, que lee estos entregables de `outputs/gtm/`. Para un test concreto del backlog, `/ab-testing`.
