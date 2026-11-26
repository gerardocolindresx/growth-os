---
name: validating-customers
description: 'Fase 3 de 12 del método GTM Strategist: encuentra a tu cliente con experimentos, y no con suposiciones. Guía el mapa de supuestos y el plan de experimentos, la idea mínima viable (MVI), la prueba alfa con más de 10 clientes potenciales y el test de Sean Ellis, el lanzamiento en 5 a 10 comunidades, el análisis y la creación del arquetipo de cliente (ECP, ICP y persona) y el mapa de la unidad de decisión de compra (DMU). Lee las fases 1 y 2 en outputs/gtm/ y guarda ahí cada entregable. Úsala cuando digas "quiero validar mi ICP", "qué supuestos pruebo primero", "diseña un experimento para validar la idea", "monta una prueba alfa", "quién decide la compra en mi cliente", "assumption mapping", "validate ICP", "decision making unit". No es para el perfil de cliente a partir de investigación de escritorio (usa /icp-research) ni para diseñar un test A/B (usa /ab-testing).'
version: '1.0.0'
---

# Fase 3: Validating Customers · validar a tus clientes

Estás ejecutando la fase 3 del método GTM Strategist. Esta fase consiste en **encontrar a tu persona de forma empírica**, sin inventarte nada. En este punto todo sigue siendo un supuesto hasta que se valida con experimentos reales con personas reales.

> **Filosofía:** a tu cliente no lo «defines», lo **descubres**. Las personas inventadas en una lluvia de ideas son ficción. Los arquetipos validados son estrategia.

Fase anterior: `collecting-intelligence` (fase 2). Fase siguiente: `building-product` (fase 4).

---

## Antes de empezar

1. **Lee el contexto en `context/`** para cargar el producto, el mercado, la hipótesis de ICP y la tracción. Lo que el método original pedía en un archivo propio de contexto está aquí:
   - Producto, fase, equipo y recursos: `context/company/`.
   - Hipótesis de cliente ideal (ICP), personas, dónde están: `context/icp/`.
   - Problema y valor: `context/icp/` y `context/positioning/`.
   - Tracción y evidencia previa: `context/docs/pruebas-y-casos.md`.
   - Entrevistas y llamadas: `context/transcripciones/`.

   Si el ICP o el problema y el valor están vacíos, pide a la persona que los rellene primero o que complete la fase 1. Ofrece `/icp-research` o `/gtm-foundations`. Nunca inventes ese contexto.

2. **Revisa los entregables de fases anteriores en `outputs/gtm/`:**
   - `outputs/gtm/*-01-*.md`: fase 1 (GTM Foundations): canvas OPE, propuesta de valor, plan de 90 días.
   - `outputs/gtm/*-02-*.md`: fase 2 (Collecting Intelligence): segmentos cabeza de playa, hallazgos de entrevistas, análisis de competencia.
   - Si hay entregables de la fase 2, apóyate mucho en los hallazgos de entrevistas y en los segmentos cabeza de playa: son la materia prima de la validación.
   - Si faltan los de la fase 2, avisa: *«La fase 3 funciona mejor con datos de entrevistas de la fase 2. Podemos seguir, pero tu mapa de supuestos se basará más en hipótesis que en evidencia. Plantéate completar antes `/collecting-intelligence`.»*

3. **Revisa `outputs/gtm/*-03-*.md`** por si ya hay trabajo de la fase 3 y construye sobre él en vez de volver a empezar.

4. **Plan primero.** Enseña un plan corto con lo que has entendido, qué tareas vas a hacer y qué archivos vas a crear. Espera el visto bueno.

5. **Un cliente, una carpeta.** Si trabajas para un cliente, lee y guarda solo en `active-projects/<cliente>/`.

Todos los entregables se guardan como `outputs/gtm/MMAA-03-tema.md` (MMAA = mes y año).

---

## Tareas

Trabájalas **de una en una**. Presenta cada entregable, pide feedback y pasa a la siguiente.

---

### Tarea 1: Mapear supuestos y planificar experimentos

**Duración:** de 1 a 3 horas | **Resultado:** `outputs/gtm/MMAA-03-mapa-supuestos.md`

Todo lo que crees sobre tu cliente, el problema y la solución es un supuesto hasta que se pone a prueba. Esta tarea hace explícitos esos supuestos y prioriza cuáles probar primero.

**Marco de mapa de supuestos (Assumption Mapping):**

Guía a la persona por estos pasos:

1. **Lista todos los supuestos** en cuatro categorías:
   - **Cliente:** quiénes son, dónde están, qué les importa
   - **Problema:** gravedad, frecuencia, soluciones actuales, disposición a cambiar
   - **Solución:** si tu enfoque lo resuelve, facilidad de uso, prioridad de funcionalidades
   - **Negocio:** disposición a pagar, sensibilidad al precio, canales de captación

2. **Puntúa cada supuesto** en dos ejes:
   - **Certeza** (1-5): ¿cuánta evidencia tienes? (1 = pura intuición, 5 = confirmado con datos)
   - **Impacto** (1-5): si este supuesto es falso, ¿cuánto daño le hace a tu GTM? (1 = poco, 5 = mortal)

3. **Identifica los supuestos «salto de fe» (Leap of Faith):** impacto alto + certeza baja. Son los supuestos que podrían matar tu GTM si son falsos, y para los que tienes menos evidencia. Se prueban primero.

4. **Diseña experimentos para los 3 a 5 principales supuestos salto de fe.** Para cada experimento, especifica:
   - **Hipótesis:** «Creemos que [supuesto] porque [motivo].»
   - **Prueba:** qué vas a hacer para validarlo (entrevista, landing, prueba de anuncios, prototipo, etc.)
   - **Métrica de éxito:** ¿qué resultado confirmaría o desmentiría el supuesto?
   - **Duración:** cuánto dura la prueba.
   - **Coste y esfuerzo:** recursos necesarios.

**Estructura del resultado:**
```
# Mapa de supuestos

## Todos los supuestos
| # | Categoría | Supuesto | Certeza (1-5) | Impacto (1-5) | Prioridad |
|---|-----------|----------|---------------|---------------|-----------|

## Supuestos salto de fe
[Supuestos principales con impacto alto + certeza baja]

## Plan de experimentos
### Experimento 1: [Nombre]
- Hipótesis:
- Método de prueba:
- Métrica de éxito:
- Duración:
- Coste y esfuerzo:
[Repetir para cada experimento]

## Registro de decisiones
[En blanco: la persona lo rellena a medida que terminan los experimentos]
```

Usa los hallazgos de entrevistas de la fase 2 para rellenar de antemano las puntuaciones de certeza donde haya evidencia. Los supuestos confirmados por 5 o más entrevistas puntúan más alto en certeza. Indica en cada puntuación de qué entrevistas sale.

---

### Tarea 2: Crear y lanzar la MVI (idea mínima viable)

**Duración:** de 1 a 3 días | **Resultado:** `outputs/gtm/MMAA-03-plan-mvi.md`

Una MVI NO es un MVP. Es la forma más sencilla posible de dar vida a tu propuesta de valor y comprobar si la gente real responde. El objetivo es probar la **idea**, y todavía no el **producto**.

**Guía a la persona para que elija un formato de MVI:**

| Tipo de MVI | Mejor para | Ejemplo |
|-------------|------------|---------|
| **Landing + registro** | Probar la demanda de un concepto | «Apúntate al acceso anticipado» con la propuesta de valor |
| **Vídeo explicativo o demo** | Productos complejos que hay que enseñar | Un Loom de 2 minutos que recorre el concepto |
| **Servicio conserje o manual** | Negocios de servicios, B2B | Entregar el resultado a mano a 5 personas |
| **Prueba de contenido** | Validar la audiencia | Un artículo o publicación que explica el problema y la solución |
| **Puerta falsa (fake door)** | Demanda de una funcionalidad dentro de un producto existente | Un botón o enlace que mide clics antes de construir |
| **Preventa o crowdfunding** | Disposición a pagar | «Compra ya» al precio objetivo, midiendo la conversión |
| **Mago de Oz (Wizard of Oz)** | Productos tecnológicos | La interfaz funciona y una persona hace a mano lo de detrás |

**Para la MVI elegida, define:**

1. **Propuesta de valor central** que se prueba (una frase)
2. **Formato** y qué tiene que construir la persona
3. **Audiencia objetivo**: ¿quién la va a ver exactamente? (Sácalo de los segmentos cabeza de playa de la fase 2)
4. **Plan de difusión**: ¿cómo la vas a poner delante de 50 a 100 personas relevantes?
5. **Métricas de éxito:**
   - Principal: tasa de registro, tasa de respuesta o % de conversión
   - Secundarias: calidad de las respuestas, preguntas que hacen, objeciones que salen
6. **Calendario:** plan día a día de creación y lanzamiento
7. **Qué vas a aprender**: ¿qué supuestos de la tarea 1 pone a prueba?

Insiste en esto: la MVI tiene que atraer de forma estratégica a los clientes potenciales **adecuados**, y no a cualquiera. Volumen sin relevancia es vanidad.

El texto de la MVI (landing, publicación, guion del vídeo) es publicable: repásalo contra `.claude/rules/escritura-sin-ia.md` antes de entregarlo.

---

### Tarea 3: Prueba alfa con más de 10 clientes potenciales

**Duración:** de 1 a 2 semanas | **Resultado:** `outputs/gtm/MMAA-03-resultados-alfa.md`

Hacer una prueba alfa significa poner tu MVI (o un prototipo temprano) delante de clientes potenciales reales y recoger feedback estructurado. Deberían ser personas de las entrevistas de la fase 2 que mostraron interés.

**Guía a la persona por:**

1. **Captar testers alfa:**
   - Vuelve a los entrevistados de la fase 2: ¿quién mostró más entusiasmo?
   - Apunta a 10 testers como mínimo (cuenta con que responda más o menos la mitad de los invitados)
   - Manda una invitación personal, y no un email masivo. Haz referencia a la conversación anterior.

2. **Preparar la prueba alfa:**
   - Graba una demo o un recorrido si el producto todavía no funciona en autoservicio
   - Crea un formulario de feedback estructurado (no un simple «¿qué te parece?»)
   - Preguntas clave que incluir:
     - «¿Qué problema te resuelve esto?» (prueba la comprensión)
     - «¿Cómo lo resuelves hoy?» (prueba el conocimiento de alternativas)
     - «¿Lo usarías en tu forma de trabajar actual? ¿Dónde?» (prueba el encaje)
     - «¿Qué falta para que pagaras por esto?» (prueba la distancia hasta la disposición a pagar)
     - «¿Quién más de tu equipo lo necesitaría?» (prueba la DMU: alimenta la tarea 7)
     - Valoración: «¿Cómo te sentirías si esto dejara de existir?» (test de Sean Ellis)

3. **Hacer la prueba alfa:**
   - Comparte la MVI o el prototipo con cada tester
   - Haz seguimiento en menos de 48 horas para recoger el feedback
   - Cuéntales a los testers los cambios que haces gracias a lo que aportan (efecto IKEA: han ayudado a construirlo, así que es más probable que se conviertan en tus primeros clientes)

4. **Sintetizar los resultados:**
   - Puntuación de Sean Ellis: % que dice «muy decepcionado» (objetivo: más del 40 %)
   - Patrones comunes en el feedback
   - Segmentos dentro de los testers: ¿a quién le encantó y quién se quedó tibio?
   - Peticiones de funcionalidades o huecos mencionados 3 o más veces
   - Mapa de supuestos actualizado (¿qué experimentos de la tarea 1 tienen ya datos?)

**Estructura del resultado:**
```
# Resultados de la prueba alfa

## Montaje de la prueba
- MVI probada: [qué enseñaste]
- Testers invitados: [N]
- Testers que completaron: [N]
- Periodo de la prueba: [fechas]

## Puntuación de Sean Ellis
- Muy decepcionado: X %
- Algo decepcionado: X %
- Nada decepcionado: X %

## Hallazgos clave
[Patrones, sorpresas, segmentos]

## Temas del feedback
| Tema | Frecuencia | Cita representativa (textual, con hablante) |
|------|------------|---------------------------------------------|

## Supuestos actualizados
[¿Qué supuestos de MMAA-03-mapa-supuestos.md quedan confirmados o desmentidos?]

## Siguientes pasos
[Qué cambiar, a quién probar después]
```

Los porcentajes se calculan solo con las respuestas reales y se indica siempre el número de respuestas (por ejemplo, «4 de 9»). Los nombres de los testers se enmascaran (`[CLIENTE]`, `[CLIENTE-2]`); se mantienen su puesto y su empresa.

---

### Tarea 4: Lanzamiento en comunidades (5 a 10 comunidades)

**Duración:** de 1 a 2 semanas | **Resultado:** `outputs/gtm/MMAA-03-lanzamiento-comunidades.md`

Los lanzamientos en comunidades ponen a prueba tu idea con desconocidos: gente que no tiene relación contigo ni motivo para ser educada. Ahí está la señal de mercado real.

**Guía a la persona por:**

1. **Identificar 5 a 10 comunidades relevantes:**
   - ¿Dónde está ya tu persona objetivo?
   - Tipos: subreddits de Reddit, grupos de Slack o Discord, grupos de Facebook, grupos de LinkedIn, comunidades de indie hackers, foros del sector, comunidades de Skool, Hacker News (si es técnico)
   - Tira de la investigación de la fase 2: «dónde está en internet», según los datos de las entrevistas

2. **Calentar la comunidad (NO TE LO SALTES):**
   - Únete a cada comunidad 1 o 2 semanas antes de publicar sobre tu producto
   - Observa: ¿qué temas generan interacción? ¿Qué tono funciona? ¿Qué se borra?
   - Comenta aportando valor: responde preguntas, comparte ideas, ayuda de verdad
   - Gánate el «karma social»: gánate el derecho a compartir lo tuyo
   - Esto NO es opcional. Publicar tu producto en frío en una comunidad es spam y acaba borrado.

3. **Escribir la publicación para cada comunidad:**
   - Adapta el tono y el formato a las normas de cada comunidad
   - Abre con el PROBLEMA, y no con tu producto
   - Plantéalo así: «He construido esto por [problema]. Me encantaría el feedback de gente que sufre [dolor].»
   - Incluye una llamada a la acción clara y de poca fricción (pruébalo gratis, apúntate a la beta, mira la demo)
   - Nunca uses lenguaje de marketing en comunidades. Sé una persona, y no una marca.
   - Repasa cada publicación contra `.claude/rules/escritura-sin-ia.md` antes de entregarla: en una comunidad, una frase que suena a IA hunde la publicación.

4. **Medir los resultados por comunidad:**

| Comunidad | Miembros | Fecha de publicación | Visitas | Clics | Registros | Comentarios | Sentimiento |
|-----------|----------|----------------------|---------|-------|-----------|-------------|-------------|

5. **Analiza qué comunidades respondieron mejor**: te dice dónde están tus futuros clientes y cómo hablan del problema.

Las publicaciones las hace la persona, o tú solo cuando te dé el visto bueno explícito a cada una.

---

### Tarea 5: Desmontar el arquetipo de cliente

**Duración:** de 1 a 3 horas | **Resultado:** `outputs/gtm/MMAA-03-analisis-arquetipo.md`

Ahora tienes datos reales: feedback de la prueba alfa, respuestas de las comunidades, hallazgos de entrevistas, resultados de la MVI. Es el momento de encontrar el patrón.

**Guía a la persona por:**

1. **Reúne todas las fuentes de evidencia:**
   - Hallazgos de entrevistas de la fase 2 (`outputs/gtm/*-02-*.md`)
   - Resultados del mapa de supuestos (tarea 1)
   - Resultados de la MVI (tarea 2)
   - Resultados de la prueba alfa (tarea 3)
   - Resultados del lanzamiento en comunidades (tarea 4)

2. **Segmenta a quienes respondieron.** Busca grupos naturales:
   - ¿Quién tuvo la reacción más fuerte? (El grupo «muy decepcionado» de Sean Ellis)
   - ¿Qué tienen en común? (Puesto, tamaño de empresa, sector, nivel de dolor, solución actual)
   - ¿Quién se quedó tibio? ¿Qué le diferencia?
   - ¿Hay segmentos sorprendentes que no esperabas?

3. **Puntúa cada segmento** en:
   - **Intensidad del dolor:** ¿cuánto lo necesitan?
   - **Disposición a pagar:** ¿preguntaron por el precio? ¿Se ofrecieron a reservarlo?
   - **Accesibilidad:** ¿puedes llegar a más gente como ellos?
   - **Encaje:** ¿tu producto o solución encaja con lo que necesitan?

4. **Prueba de validación con tu red:**
   - Identifica a más de 50 personas relevantes de la red de la persona (contactos de LinkedIn, contactos del sector, antiguos compañeros)
   - Comparte con ellas el producto temprano o el prototipo para un feedback rápido
   - Objetivo: comprobar que el arquetipo se sostiene más allá del pequeño grupo alfa
   - Mide: ¿el mismo segmento sigue dando la respuesta más fuerte a mayor escala?

5. **Toma la decisión de persona:**
   - Con toda la evidencia, identifica los 1 o 2 segmentos con la mejor combinación de dolor + disposición a pagar + accesibilidad + encaje
   - Explica POR QUÉ este segmento (cita evidencia concreta)
   - Nota: es una decisión basada en evidencia, y no un ejercicio de lluvia de ideas. Si la evidencia no es concluyente, dilo y recomienda más pruebas.

---

### Tarea 6: Crear el arquetipo de cliente (ECP / ICP / persona)

**Duración:** de 1 a 3 horas | **Resultado:** `outputs/gtm/MMAA-03-arquetipo-cliente.md`

Es la culminación de la fase 3: un arquetipo de cliente construido sobre evidencia, y no sobre conjeturas. El nivel de confianza aquí debería ser bastante más alto que el de cualquier cosa creada sin validación.

**Explica la terminología:**
- **ECP (Early Customer Profile, perfil de cliente temprano):** tus primeros adoptantes. El dolor es agudo y toleran imperfecciones. Lo más relevante en prelanzamiento o en fase temprana.
- **ICP (Ideal Customer Profile, perfil de cliente ideal):** el segmento más amplio al que vas a escalar. A nivel de empresa en B2B.
- **Persona:** el ser humano concreto dentro del ICP que sufre el dolor y toma (o influye en) la decisión de compra.

**Crea el arquetipo con esta estructura:**

```
# Arquetipo de cliente: [Nombre]

## Nivel de confianza
- Base de evidencia: [N] entrevistas, [N] testers alfa, [N] respuestas en comunidades
- Puntuación de Sean Ellis: [X] %
- Confianza: [BAJA / MEDIA / ALTA], según el tamaño de muestra y la coherencia

## Perfil
- **Puesto / cargo:** [En B2B]
- **Tipo de empresa:** [Tamaño, sector, fase]
- **Datos demográficos:** [Rango de edad, ubicación, seniority; solo lo validado]
- **Rasgos psicográficos:** [Actitudes, valores y creencias que mueven su comportamiento]

## Trabajos por hacer (Jobs to Be Done)
[Céntrate aquí: es la parte más accionable del arquetipo]
- **Trabajos funcionales:** ¿qué tareas intenta completar?
- **Trabajos emocionales:** ¿cómo quiere sentirse?
- **Trabajos sociales:** ¿cómo quiere que le vean?

## Dolores (validados)
[Solo dolores confirmados por evidencia. Cita la fuente.]
| Dolor | Evidencia | Gravedad (1-5) |
|-------|-----------|----------------|

## Soluciones actuales y apaños
[Qué hace hoy en lugar de usar tu producto]

## Beneficios que busca
[Sobre todo en B2B: ¿qué resultado justifica la compra?]

## Detonantes de compra
[¿Qué suceso o momento le hace buscar una solución de forma activa?]

## Dónde está
[Validado con el lanzamiento en comunidades: ¿qué comunidades respondieron con más fuerza?]

## Lenguaje y expresiones
[Las palabras exactas con las que describe su problema, sacadas de entrevistas y publicaciones en comunidades, con su fuente]

## Señales de antipersona
[¿Quién NO es tu cliente? ¿Qué señales descartan a un cliente potencial?]
```

Insiste en esto: cada sección debería citar evidencia. Marca lo que no esté validado como `[HIPÓTESIS · falta validar]`.

Este arquetipo es la versión validada de lo que vive en `context/icp/`. Al terminar, propón los cambios concretos en el archivo actual de `context/icp/` (sin duplicarlo) y espera confirmación antes de tocarlo.

---

### Tarea 7: Unidad de decisión de compra (DMU)

**Duración:** de 1 a 3 horas | **Resultado:** `outputs/gtm/MMAA-03-mapa-dmu.md`

Sobre todo relevante en ventas **B2B complejas o enterprise**, donde en la decisión de compra participan varias personas. Si el producto es B2C o B2B sencillo de autoservicio, esta tarea se puede abreviar.

**Guía a la persona por:**

1. **Determina el movimiento de compra:**
   - **De arriba abajo (top-down):** la decisión empieza en la dirección (CEO, VP). Habitual en enterprise y en compras estratégicas.
   - **De abajo arriba (bottom-up):** la decisión empieza en el usuario final. Habitual en PLG, herramientas para desarrolladores y pymes.
   - **Por consenso:** varias partes tienen que ponerse de acuerdo. Habitual en mid-market.
   - Usa el feedback de la prueba alfa: cuando los testers decían «tendría que convencer a...», ¿a quién nombraban?

2. **Mapea los roles de la DMU:**

| Rol | Quién | Nivel de influencia | Qué le importa | Cómo llegar a él |
|-----|-------|---------------------|----------------|------------------|
| **Champion** | El defensor interno que quiere tu producto | ALTO | Resolver su dolor, quedar bien internamente | Directo: te encontró él |
| **Decisor** | Firma o aprueba el presupuesto | ALTO | Retorno, riesgo, encaje estratégico | A través del champion, contenido para dirección |
| **Influenciador** | Da forma a la decisión sin ser dueño de ella | MEDIO | Encaje técnico, integración, facilidad de uso | Contenido de producto, demos |
| **Usuario final** | Usará el producto a diario | MEDIO | Facilidad de uso, encaje con su forma de trabajar, ahorro de tiempo | Prueba gratuita, onboarding |
| **Bloqueador** | Puede vetar o frenar la compra | ALTO (en contra) | Seguridad, cumplimiento normativo, presupuesto, statu quo | Respuesta a objeciones, casos de éxito |
| **Guardián (gatekeeper)** | Controla el acceso al decisor | BAJO-MEDIO | Procesos, requisitos de proveedores | Documentación de compras, cumplimiento |

3. **Rellena la DMU para el contexto concreto de la persona:**
   - Usa la evidencia de entrevistas y de la prueba alfa
   - Para cada rol: puesto concreto, qué le importa, objeciones típicas
   - Indica de qué roles hay evidencia y cuáles se suponen (`[INFERIDO]`)

4. **Mapea el proceso de compra:**
   - ¿Qué dispara la búsqueda?
   - ¿Quién hace la investigación inicial?
   - ¿Quién evalúa las opciones?
   - ¿Quién toma la decisión final?
   - ¿Cuál es el plazo típico?
   - ¿Dónde se atasca más a menudo el proceso?

5. **Implicaciones para el GTM:**
   - ¿A qué rol debería dirigirse primero tu marketing?
   - ¿Qué contenido necesita cada rol?
   - ¿Cómo debería ventas relacionarse con la DMU?
   - ¿Qué materiales necesita el champion para vender dentro de su empresa?

---

## Resumen y siguientes pasos

Al completar las 7 tareas, presenta un resumen:

```
## Fase 3 completada: validación de clientes

### Qué has construido
- Mapa de supuestos con [N] supuestos probados
- MVI probada con [N] personas
- Resultados alfa de [N] testers (Sean Ellis: X %)
- Respuesta de [N] comunidades
- Arquetipo de cliente basado en evidencia: [Nombre]
- Mapa de la DMU (si es B2B): [tipo de movimiento de compra]

### Evaluación de confianza
[Según el volumen y la coherencia de la evidencia, ¿cuánta confianza hay en el arquetipo?
BAJA = menos de 20 datos, señales contradictorias
MEDIA = de 20 a 50 datos, bastante coherentes
ALTA = más de 50 datos, patrón claro]

### Decisiones clave tomadas
[¿Qué ha decidido la persona sobre su cliente objetivo a partir de la evidencia?]

### Qué viene ahora
La fase 4 (`building-product`) usará tu arquetipo validado para definir:
- Trabajos por hacer (en detalle)
- Prioridades del roadmap de producto
- Alcance del MVP
- Métricas de éxito

Tu arquetipo de cliente de esta fase se convierte en la base de todo lo que viene después.
```

Guarda este resumen en `outputs/gtm/MMAA-03-resumen-fase.md`.

---

## Al terminar

- Cada entregable queda en `outputs/gtm/MMAA-03-tema.md` (o en `active-projects/<cliente>/outputs/gtm/`). La fase 4 los busca con el patrón `outputs/gtm/*-03-*.md`; el más importante para ella es `*-03-arquetipo-cliente.md`.
- El arquetipo validado y la DMU actualizan lo que ya vive en `context/icp/`. Propón el cambio en el archivo actual sin fecha y espera confirmación. No dupliques.
- Evidencia: cada dolor, patrón o puntuación lleva su fuente; las citas de entrevistas, testers o comunidades van textuales y con hablante (y marca de tiempo si la hay). Nada de paráfrasis presentadas como textuales. Lo que no tenga respaldo se marca `[INFERIDO]` o `[HIPÓTESIS · falta validar]`. Las cifras propias salen solo de `context/docs/pruebas-y-casos.md`.
- Datos personales: nombres, emails y teléfonos de testers y clientes finales se enmascaran antes de guardar o compartir (`.claude/rules/pii-redaction.md`).
- Texto publicable (landing o guion de la MVI, invitaciones a la alfa, publicaciones en comunidades): repásalo contra `.claude/rules/escritura-sin-ia.md` o con `/anti-ai-slop`.
- Siguiente paso: la fase 4, `/building-product`, para convertir el arquetipo en una propuesta de valor JTBD, un roadmap, un MVP y un plan de métricas.

## Para profundizar

- «The Mom Test», de Rob Fitzpatrick: la referencia para hacer entrevistas sin caer en falsas validaciones.
- «El método Lean Startup», de Eric Ries: más sobre MVP y aprendizaje validado (esta fase usa la MVI, una versión más ligera).
- «Testing Business Ideas», de Strategyzer: 44 fichas de experimentos para validar supuestos.
- «Obviously Awesome», de April Dunford: cómo conectan los segmentos de clientes con el posicionamiento (fase 6).
- Encuesta de product-market fit de Sean Ellis: el marco «¿cómo te sentirías si esto dejara de existir?» que se usa en la prueba alfa.
- Teoría de los trabajos por hacer (Jobs to Be Done) de Clayton Christensen: base de la sección JTBD del arquetipo.
- «Crossing the Chasm», de Geoffrey Moore: por qué tu ECP (primeros adoptantes) y tu ICP (mercado mayoritario) pueden no coincidir.
