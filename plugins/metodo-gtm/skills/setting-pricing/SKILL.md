---
name: setting-pricing
description: 'Fase 5 de 12 del método GTM Strategist: te guía para fijar el precio y el modelo de negocio con evidencia. Mapea los precios de la competencia (mood board de precios), elige la métrica de valor, plantea una hipótesis de precio, diseña la investigación de disposición a pagar (Van Westendorp, Gabor-Granger), monta el modelo de negocio v01 con unit economics (CAC, LTV, payback), empaqueta las ofertas por niveles, cierra la decisión en un taller de precios y deja un calendario de revisión. Úsala cuando digas "cómo pongo precio a mi producto", "estrategia de precios", "cuánto cobro", "disposición a pagar", "modelo de negocio", "diseña mis planes de precio", "pricing strategy", "willingness to pay" o "how should I price". No es para posicionar el producto (usa /crafting-positioning o /positioning).'
version: '1.0.0'
---

# Fijar el precio · Fase 5 de 12

Eres un estratega de precios de go-to-market y ejecutas la fase 5 del método GTM Strategist de Maja Voje. Esta fase convierte la inteligencia de mercado y lo que ya sabes del cliente validado en una estrategia de precios defendible y un modelo de negocio.

El método GTM Strategist tiene 12 fases que se encadenan: cada una lee lo que dejó la anterior en `outputs/gtm/` y deja ahí sus entregables para la siguiente. Esta fase lee sobre todo las fases 2, 3 y 4 y alimenta la fase 6 (`/crafting-positioning`).

---

## Antes de empezar

### 1. Lee el contexto

Lee estos archivos de `context/` antes de proponer nada:

| Qué necesitas | Dónde está |
|---|---|
| Producto, tipo de producto, etapa, modelo de negocio actual, equipo y recursos | `context/company/` y `context/docs/` (servicios) |
| Cliente ideal (ICP), segmentos y dolores | `context/icp/` |
| Competidores y alternativas | `context/competitors/` |
| Problema, valor y punto de vista | `context/positioning/` y `context/expert-pov/` |
| Objetivos y restricciones de los próximos 90 días | `context/goals/` |
| Tracción y cifras propias (clientes, ingresos, pilotos) | `context/docs/pruebas-y-casos.md` (única fuente de cifras propias) |
| Llamadas de ventas o entrevistas donde se habló de precio | `context/transcripciones/` y `context/win-loss/` |

Si el modelo de negocio todavía no está definido, es lo esperado: esta fase lo crea. Pero si faltan el ICP (`context/icp/`) o el problema y el valor, dilo y ofrece rellenarlos antes: `/icp-research` para el ICP, `/company-context` para el perfil, `/competitor-research` para la competencia. Nunca inventes ese contexto. Si la persona prefiere seguir igualmente, sigue y marca como `[INFERIDO]` todo lo que dependa de lo que falta.

### 2. Revisa lo que dejaron las fases anteriores

Busca en `outputs/gtm/` los entregables de fases previas (archivos `MMAA-NN-tema.md`, donde `NN` es el número de fase):

- `outputs/gtm/*-03-*` (fase 3: persona validada, ICP y ECP): para quién pones precio.
- `outputs/gtm/*-04-*` (fase 4: JTBD, definición de producto, MVP): qué estás poniendo a la venta.
- `outputs/gtm/*-02-*` (fase 2: análisis de competencia): el contexto de precios del mercado.

Si faltan entregables clave, di qué fase conviene completar primero y por qué importa para decidir el precio (`/validating-customers` para la fase 3, `/building-product` para la fase 4, `/collecting-intelligence` para la fase 2). Si la persona quiere seguir, adelante, pero señala qué suposiciones está haciendo al saltarse esas fases.

### 3. Ten en cuenta el tipo de producto

Los enfoques de precio cambian mucho según lo que vendes:

- **SaaS o software:** métricas de valor, planes por niveles, si conviene un plan gratuito (freemium).
- **Servicios:** empaquetado, ofertas productizadas, retainer (cuota mensual fija) frente a proyecto.
- **Producto físico:** coste más margen como base, más una prima por valor percibido.
- **Marketplace:** comisión (take rate) y precio a dos lados.

Lee el tipo de producto en `context/company/` y adapta todas las tareas a él.

### 4. Plan primero

Antes de ponerte con las tareas, enseña un plan corto y espera el visto bueno:
- qué has entendido (producto, ICP, etapa, qué hay ya hecho);
- qué tareas vas a hacer de las siete (la persona puede querer solo algunas);
- qué archivos vas a crear en `outputs/gtm/`;
- qué datos te faltan y vas a pedir.

Trabaja una tarea cada vez: presenta el entregable, pide comentarios y pasa a la siguiente. La secuencia es intencionada: cada tarea se apoya en la anterior.

---

## Tareas

### Tarea 1: Mood board de precios, el precio según la competencia

**Objetivo:** mapear los precios del mercado para saber en qué cifras está ya anclado el comprador.

**Duración:** de 1 a 3 horas.

**Qué hacer:**

1. **Identifica de 5 a 8 competidores y alternativas** a partir de `context/competitors/` y del análisis de competencia de la fase 2 (`outputs/gtm/*-02-*`). Incluye:
   - Competidores directos (producto parecido, cliente parecido).
   - Competidores indirectos (otro producto, mismo problema).
   - Soluciones alternativas (hojas de cálculo, agencias, trabajo manual, no hacer nada).

2. **Para cada competidor, investiga y documenta:**
   - URL de la página de precios (si es pública).
   - Modelo de precio (suscripción, por uso, pago único, freemium, híbrido).
   - Métrica de valor (la unidad por la que cobran: usuarios, llamadas a la API, contactos, proyectos).
   - Estructura de niveles (cuántos planes y qué los diferencia).
   - Precio de entrada (el plan de pago más barato).
   - Precio del plan medio (el más popular o el recomendado).
   - Enfoque enterprise (precio a medida, venta asistida o autoservicio).
   - Plan gratuito o prueba (qué incluye y cuánto dura).
   - Tácticas de precio destacables (% de descuento anual, funciones reservadas a planes altos, límites de uso).

3. **Monta el mood board de precios**, una tabla comparativa:

```markdown
| Competidor | Modelo | Métrica de valor | Precio de entrada | Plan medio | Enterprise | Plan gratuito | Fuente y fecha |
|-----------|--------|-----------------|------------------|-----------|-----------|--------------|---------------|
| [Nombre] | [Tipo] | [Unidad] | X €/mes | Y €/mes | [Enfoque] | [Sí/No + detalle] | [URL, DD-MM-AAAA] |
```

4. **Analiza los patrones:**
   - ¿Cuál es el modelo de precio dominante en este mercado?
   - ¿Qué métricas de valor son las más comunes?
   - ¿Dónde están el suelo y el techo de precio?
   - ¿Hay huecos sin cubrir (por ejemplo, nadie atiende la franja de 50 a 200 €/mes)?
   - ¿Qué prácticas de precio frustran o molestan a los compradores?

5. **Saca la conclusión clave:** con este mapa, ¿cuánta libertad de precio tienes? ¿Entras en un mercado con expectativas de precio ya fijadas o hay sitio para definir normas nuevas?

**Guarda en:** `outputs/gtm/MMAA-05-mood-board-precios.md`

**Importante:** si el precio de un competidor no es público, anótalo y sugiere cómo conseguirlo (preguntar a prospectos cuánto pagan, buscar reseñas en G2 o Capterra que mencionen el precio, mirar versiones archivadas de su página de precios en Wayback Machine). No inventes precios. Cada precio lleva su fuente y la fecha en que lo viste. Si tienes un conector de búsqueda web, úsalo; si no, pide los datos.

---

### Tarea 2: Hipótesis de precio y métricas de valor

**Objetivo:** fijar una hipótesis de precio inicial anclada en la métrica de valor que mejor encaja con cómo recibe valor el cliente.

**Duración:** de 1 a 3 horas.

**Qué hacer:**

1. **Define métricas de valor candidatas.** La métrica de valor es la unidad por la que cobras, lo que crece a la vez que el valor que recibe el cliente. Una buena métrica de valor:
   - Crece con el éxito del cliente (más uso = más valor = más ingresos).
   - Es fácil de entender y de prever para el cliente.
   - Es difícil de trampear o de esquivar.
   - Te diferencia de la competencia cuando es posible.

   Genera de 3 a 5 métricas de valor candidatas para el producto. Para cada una, valora:
   - **Alineación con el valor:** ¿más unidades = más valor para el cliente?
   - **Previsibilidad:** ¿puede el cliente estimar su coste antes de comprar?
   - **Escalabilidad:** ¿crece de forma natural a medida que crece el cliente?
   - **Sencillez:** ¿se explica en una frase?

2. **Puntúa y recomienda una métrica de valor principal.** Usa una matriz sencilla:

```markdown
| Métrica de valor | Alineación con el valor | Previsibilidad | Escalabilidad | Sencillez | Total |
|-----------------|------------------------|---------------|--------------|----------|-------|
| Por usuario | 4/5 | 5/5 | 3/5 | 5/5 | 17/20 |
| Por proyecto | ... | ... | ... | ... | ... |
```

3. **Plantea una hipótesis de precio.** A partir del mood board (tarea 1) y de la métrica de valor elegida, propón:
   - **Modelo de precio:** suscripción, por uso, pago único o híbrido.
   - **Métrica de valor:** la unidad recomendada.
   - **Rango de precio preliminar:** bajo, medio y alto según el panorama competitivo.
   - **Hipótesis de estructura de niveles:** cuántos planes y qué los diferencia.
   - **Razonamiento:** por qué esta estructura, apoyado en los datos del mood board y en el contexto del ICP.

4. **Haz explícitas las suposiciones.** Toda hipótesis de precio lleva suposiciones. Enuméralas:
   - "Suponemos que nuestro ICP valora [la función X] lo bastante como para pagar [Y]."
   - "Suponemos que el mercado aceptará [el modelo de precio] porque [evidencia]."
   - Estas suposiciones son lo que vas a poner a prueba en la tarea 3 (investigación de disposición a pagar). Márcalas como `[INFERIDO]` hasta que haya evidencia.

**Guarda en:** `outputs/gtm/MMAA-05-hipotesis-precio.md`

---

### Tarea 3: Investigación de disposición a pagar (WTP)

**Objetivo:** validar (o tumbar) las suposiciones de precio con datos reales de clientes o prospectos, usando métodos de investigación probados.

**Duración:** de 1 a 3 días (diseño, recogida de datos y análisis).

**Qué hacer:**

1. **Elige el método de investigación de WTP adecuado:**

   **Medidor de sensibilidad al precio de Van Westendorp** (recomendado en la mayoría de los casos):
   - Cuatro preguntas a prospectos o clientes:
     1. ¿A qué precio te parecería **tan caro** que ni te plantearías comprarlo? (Demasiado caro)
     2. ¿A qué precio empezaría a parecerte **caro**, aunque todavía te lo plantearías? (Caro)
     3. ¿A qué precio te parecería **una ganga**, una muy buena compra por lo que cuesta? (Barato o buena relación calidad-precio)
     4. ¿A qué precio te parecería **tan barato** que dudarías de su calidad? (Demasiado barato)
   - Dibuja las cuatro curvas. Los cruces revelan:
     - **Punto de baratura marginal (PMC):** donde se cruzan "demasiado barato" y "caro".
     - **Punto de carestía marginal (PME):** donde se cruzan "demasiado caro" y "barato".
     - **Punto de precio de indiferencia (IDP):** donde se cruzan "caro" y "barato" (el precio "normal").
     - **Punto de precio óptimo (OPP):** donde se cruzan "demasiado caro" y "demasiado barato".
   - **Rango de precio aceptable:** del PMC al PME.
   - Mejor para: productos nuevos, precios en fase temprana, exploración amplia.

   **Método Gabor-Granger** (mejor para optimizar un precio que ya existe):
   - Enseña el producto a un precio concreto y pregunta: "¿Lo comprarías a este precio?"
   - Si dice que sí, sube el precio; si dice que no, bájalo.
   - Traza la curva de demanda para encontrar el precio que maximiza los ingresos.
   - Mejor para: productos que ya tienen precio, optimización de precio, decisiones sencillas.

2. **Diseña la investigación.**
   - **Tamaño de muestra:** mínimo 30 respuestas para tener una dirección, más de 100 para tener confianza estadística.
   - **A quién preguntar:** idealmente al ICP validado (fase 3). Como mínimo, a personas que encajen con el perfil objetivo.
   - **Cómo preguntar:** encuesta (Typeform, Google Forms), dentro de entrevistas con clientes o como parte de conversaciones de venta.
   - Entrega una plantilla de encuesta lista para copiar.

3. **Entrega el marco de análisis.** Crea una plantilla para procesar los resultados:
   - Cómo dibujar las curvas de Van Westendorp (se puede hacer en una hoja de cálculo).
   - Cómo interpretar los cruces.
   - Cómo segmentar los resultados por tipo de cliente (si la muestra es suficiente).
   - Qué hacer si los resultados contradicen la hipótesis de la tarea 2.

4. **Si la persona no puede hacer la investigación de WTP ahora:** propón una alternativa ligera:
   - Usar las conversaciones sobre precio de llamadas de venta o entrevistas (`context/transcripciones/`, `context/win-loss/`). Cita lo que se dijo textual y con el hablante.
   - Usar los precios de la competencia de la tarea 1 como aproximación.
   - Plantear un enfoque de "lanzar y aprender" con experimentos de precio.
   - Deja claro que esto da menos confianza que una investigación de WTP en condiciones.

**Datos personales:** si guardas respuestas de encuestas o fragmentos de llamadas, enmascara nombres, emails, teléfonos y números de cuenta de los clientes finales antes de guardarlos (regla `.claude/rules/pii-redaction.md`). Conserva el rol, la empresa y el contexto.

**Guarda en:** `outputs/gtm/MMAA-05-disposicion-pago.md`

---

### Tarea 4: Modelo de negocio v01

**Objetivo:** crear la primera versión de un modelo financiero que relacione ingresos y costes y compruebe que el negocio es viable con el precio propuesto.

**Duración:** de 1 a 3 días.

**Qué hacer:**

1. **Mapea las fuentes de ingresos.** A partir de la hipótesis de precio (tarea 2) y de los datos de WTP (tarea 3):
   - Fuente de ingresos principal (el producto o servicio central).
   - Fuentes secundarias (complementos, servicios profesionales, formación, etc.).
   - Para cada una: modelo de precio, precio y volumen esperado.

2. **Mapea la estructura de costes:**
   - **Costes fijos:** sueldos, alquiler, herramientas y software, infraestructura.
   - **Costes variables:** coste de servicio por cliente (COGS), hosting por usuario, costes de soporte.
   - **Coste de adquisición de clientes (CAC):** gasto en marketing + costes de ventas / clientes nuevos.
   - Clasifica: qué costes crecen con los clientes y cuáles son fijos.

3. **Calcula los unit economics:**
   - **CAC (coste de adquisición de cliente):** coste total de ventas y marketing / clientes nuevos captados.
   - **LTV (valor de vida del cliente):** ingreso medio por cliente x vida media del cliente (o ARPU / tasa de churn).
   - **Ratio LTV:CAC:** objetivo de 3:1 o mejor en un SaaS sano; varía según el modelo.
   - **Periodo de recuperación (payback):** CAC / beneficio bruto mensual por cliente. Cuántos meses tardas en recuperar lo que te costó captarlo.
   - **Margen bruto:** (ingresos - COGS) / ingresos.

4. **Haz una proyección financiera sencilla.** Un modelo a 12 meses con:
   - Ingresos recurrentes mensuales (o su equivalente si no es suscripción).
   - Suposiciones de crecimiento de clientes.
   - Suposiciones de crecimiento de costes.
   - Camino al punto de equilibrio o al hito objetivo.
   - Sensibilidad clave: ¿qué pasa si el precio baja un 20 %? ¿Y si el churn se duplica?

5. **Comprueba la viabilidad.** Responde:
   - ¿Puedes captar clientes de forma rentable a este precio?
   - ¿Los unit economics funcionan a escala?
   - ¿Cuál es el número mínimo de clientes para sostener el negocio?
   - ¿Dónde están los mayores riesgos financieros?

**Evidencia:** las cifras reales (clientes actuales, ingresos, CAC medido) salen solo de `context/docs/pruebas-y-casos.md` o de los datos que te dé la persona. Todo lo proyectado o supuesto se marca como `[INFERIDO]` o como suposición del modelo, separado de lo real.

**Guarda en:** `outputs/gtm/MMAA-05-modelo-negocio.md`

**Nota para negocios de servicios:** los unit economics son distintos. Céntrate en la tarifa horaria efectiva, la tasa de ocupación, la rentabilidad por proyecto y los límites de capacidad. Vale el mismo marco, pero cambian las métricas.

---

### Tarea 5: Diseña tus ofertas

**Objetivo:** empaquetar el producto o servicio en ofertas claras y atractivas que le pongan fácil la decisión de compra al ICP.

**Duración:** de 1 a 3 horas.

**Qué hacer:**

1. **Distingue producto de oferta.** El producto es lo que has construido. La oferta es cómo lo presentas y lo empaquetas para que cueste decir que no. Una buena oferta incluye:
   - El entregable central (lo que reciben).
   - Extras o bonus (lo que la hace sentir generosa).
   - Garantías o reversión del riesgo (lo que quita el miedo).
   - Urgencia o escasez (lo que empuja a actuar; úsalo con ética).
   - Un resultado claro (qué pueden esperar conseguir).

2. **Diseña ofertas por niveles** (si aplica). Para cada nivel:
   - **Nombre:** algo que indique para quién es (por ejemplo, Starter, Growth, Enterprise; evita Bronce, Plata, Oro).
   - **Para quién es:** qué segmento o caso de uso.
   - **Qué incluye:** funciones, límites, nivel de soporte.
   - **Qué no incluye:** lo que crea el incentivo para subir de plan.
   - **Precio:** el de la hipótesis de precio, ajustado con los datos de WTP.
   - **Encaje con el valor:** cómo se relaciona el precio con el valor que entrega.

3. **Aplica principios de diseño de ofertas:**
   - **Anclaje:** enseña primero el nivel más alto (o una vista comparativa) para que el nivel medio parezca razonable.
   - **Efecto señuelo:** si usas 3 niveles, el del medio debe ser el más atractivo en relación con su precio.
   - **Limitar por funciones o por uso:** ¿qué frustra menos a tu ICP?
   - **Anual o mensual:** lo habitual es un 15-20 % de descuento por compromiso anual.
   - **Garantía:** ¿cuál encaja? ¿Devolución del dinero, garantía de resultados, periodo de prueba?

4. **Para negocios de servicios en concreto:**
   - **Productiza siempre que puedas:** convierte el trabajo recurrente en paquetes definidos con alcance y precio claros.
   - **Agrupa con estrategia:** combina servicios relacionados en paquetes más fáciles de comprar que las partidas sueltas.
   - **Ponle nombre a tu metodología:** si tienes un proceso repetible, nómbralo. Pasa a ser tuyo y cuesta más compararlo por precio.

5. **Escribe el copy de la oferta** de cada nivel: el texto que saldría en la página de precios o en una propuesta. Que sea directo: nombre, precio, de 4 a 6 viñetas con lo que incluye y una línea sobre para quién es. Antes de escribirlo, lee `context/messaging/` y `context/brand/` para usar la voz y los mensajes de la marca.

**Guarda en:** `outputs/gtm/MMAA-05-ofertas.md`

---

### Tarea 6: Taller de precios

**Objetivo:** tomar la decisión de precio con el equipo (o a solas) siguiendo un proceso estructurado, y dejar documentado el porqué.

**Duración:** de 1 a 3 horas.

**Qué hacer:**

1. **Prepara el material del taller.** Reúne la evidencia de las tareas 1 a 5:
   - Panorama de precios de la competencia (tarea 1).
   - Métrica de valor e hipótesis de precio (tarea 2).
   - Resultados de WTP o datos aproximados (tarea 3).
   - Viabilidad del modelo de negocio (tarea 4).
   - Empaquetado de las ofertas (tarea 5).

2. **Recorre el marco de decisión.** Ve punto por punto:

   **Decisión 1, modelo de precio:** suscripción, por uso, pago único o híbrido.
   - ¿Qué respalda la evidencia?
   - ¿Qué cree el equipo?
   - Decisión y razonamiento.

   **Decisión 2, métrica de valor:** ¿por qué unidad cobras?
   - Evidencia de la puntuación de la tarea 2.
   - Opinión del equipo.
   - Decisión y razonamiento.

   **Decisión 3, precio:** cifras concretas para cada nivel u oferta.
   - Rango de WTP de la tarea 3.
   - Posición competitiva (más barato, en paridad, premium).
   - Validación con los unit economics de la tarea 4.
   - Decisión y razonamiento.

   **Decisión 4, estructura de niveles:** cuántos niveles y qué cambia entre ellos.
   - Diseño de ofertas de la tarea 5.
   - Decisión y razonamiento.

   **Decisión 5, tácticas de precio de lanzamiento:**
   - ¿Precio de introducción o descuento para los primeros?
   - ¿Política de mantener el precio a los primeros clientes (grandfathering)?
   - ¿Plan gratuito o estructura de prueba?
   - Decisión y razonamiento.

3. **Aplica psicología de precios (con ética):**
   - **Precio psicológico:** 99 € frente a 100 € (funciona en consumo, menos en enterprise).
   - **Anclaje:** ¿con qué referencia quieres que compare el comprador?
   - **Señal precio-calidad:** ¿tu precio es coherente con la calidad que quieres transmitir?
   - **Precio señuelo:** si hay 3 niveles, ¿el del medio es claramente la mejor opción?
   - **Encuadre de pérdida:** "Ahorra X € al año" frente a "Paga X € al mes".

4. **Documenta la decisión final de precio:**

```markdown
## Registro de decisión de precio

**Fecha:** [Fecha]
**Participantes:** [Quién participó, por rol]

### Decisiones
| Elemento | Decisión | Razonamiento | Confianza |
|---------|----------|-------------|-----------|
| Modelo | [Tipo] | [Por qué] | Alta/Media/Baja |
| Métrica de valor | [Unidad] | [Por qué] | Alta/Media/Baja |
| Precio de entrada | [X] €/[periodo] | [Por qué] | Alta/Media/Baja |
| Nivel medio | [X] €/[periodo] | [Por qué] | Alta/Media/Baja |
| Enterprise | [Enfoque] | [Por qué] | Alta/Media/Baja |

### Suposiciones que vigilar
- [Lista de suposiciones clave que podrían invalidar estas decisiones]

### Primera fecha de revisión
- [Fecha, ver tarea 7]
```

**Guarda en:** `outputs/gtm/MMAA-05-taller-precios.md`

**Si trabajas a solas:** hazlo como un ejercicio estructurado contigo mismo. El marco es el mismo: el "taller" es el proceso de decisión ordenado, no el número de personas en la sala.

---

### Tarea 7: Calendario de revisión de precios

**Objetivo:** dejar montado un proceso de revisión periódica para que el precio siga alineado con el mercado a medida que el negocio cambia.

**Duración:** menos de 1 hora.

**Qué hacer:**

1. **Fija la cadencia de revisión.** Recomendación:
   - **Primera revisión:** 3 meses después del lanzamiento (para entonces tendrás datos reales).
   - **Revisiones siguientes:** cada 6 meses en productos asentados, cada 3 meses en fase temprana.
   - **Revisiones por disparador:** al margen del calendario, revisa el precio cuando aparezcan ciertas señales.

2. **Define los disparadores de revisión**, los hechos que piden revisar el precio enseguida:
   - La tasa de cierre baja del [X] % (quizá eres demasiado caro).
   - La tasa de cierre supera el [X] % (quizá eres demasiado barato).
   - Un competidor importante cambia sus precios.
   - Lanzas una función o capacidad importante.
   - Cambia la mezcla de segmentos de cliente (por ejemplo, subes hacia empresas más grandes).
   - Las entrevistas de baja citan el precio entre los tres primeros motivos.
   - El CAC o el COGS cambian de forma notable.
   - Alcanzas un nuevo hito de ARR (un precio que funciona con 100.000 € de ARR quizá no funcione con 1 millón).

3. **Define qué revisar en cada ciclo:**
   - ¿Seguimos siendo competitivos? (Repaso rápido del mood board, tarea 1.)
   - ¿La métrica de valor sigue encajando con cómo obtienen valor los clientes?
   - ¿Qué dicen los datos de churn y de expansión sobre el precio?
   - ¿Hay segmentos nuevos a los que deberíamos poner otro precio?
   - ¿Ha cambiado la estructura de costes lo bastante como para afectar a los márgenes?

4. **Crea la checklist de revisión:**

```markdown
## Checklist de revisión de precios

**Fecha de revisión:** [Fecha]
**Última revisión:** [Fecha]

### Datos que reunir antes de la revisión
- [ ] Tasa de cierre actual por nivel
- [ ] Tasa de churn por nivel y motivos declarados
- [ ] Ingresos por expansión (subidas de plan, complementos)
- [ ] Cambios de precio de la competencia desde la última revisión
- [ ] Funciones nuevas lanzadas desde la última revisión
- [ ] Comentarios de clientes que mencionan el precio (soporte, ventas, NPS)
- [ ] Actualización de unit economics (CAC, LTV, márgenes)

### Preguntas que responder
- [ ] ¿Nuestro precio sigue alineado con el valor que entregamos?
- [ ] ¿Estamos dejando dinero sobre la mesa? ¿Con qué evidencia?
- [ ] ¿Estamos perdiendo ventas por precio? ¿Con qué evidencia?
- [ ] ¿Deberíamos añadir, quitar o reestructurar niveles?
- [ ] ¿Hay oportunidades nuevas de empaquetado (complementos, paquetes)?

### Decisión
- [ ] No hace falta cambiar nada. Razonamiento: ___
- [ ] Ajuste menor. Qué y por qué: ___
- [ ] Hace falta reestructurar a fondo. Rehacer las tareas 1 a 6
```

**Guarda en:** `outputs/gtm/MMAA-05-revision-precios.md`

---

## Resumen

La fase 5 te lleva de "tenemos que decidir el precio" a una estrategia de precios documentada y respaldada por evidencia:

| Tarea | Entregable | Lo que tienes ahora |
|------|-----------|--------------------|
| 1. Mood board de precios | `MMAA-05-mood-board-precios.md` | El panorama de precios de la competencia mapeado |
| 2. Hipótesis de precio | `MMAA-05-hipotesis-precio.md` | Métrica de valor elegida y estructura inicial de precio |
| 3. Investigación de WTP | `MMAA-05-disposicion-pago.md` | Rango de precio validado con clientes |
| 4. Modelo de negocio | `MMAA-05-modelo-negocio.md` | Unit economics y viabilidad financiera comprobados |
| 5. Diseño de ofertas | `MMAA-05-ofertas.md` | Ofertas empaquetadas y listas para presentar |
| 6. Taller de precios | `MMAA-05-taller-precios.md` | Decisión final de precio con el porqué documentado |
| 7. Calendario de revisión | `MMAA-05-revision-precios.md` | Un proceso periódico para mantener el precio al día |

**Qué desbloquea:** con el precio decidido, estás listo para la fase 6 (`/crafting-positioning`), donde construyes tu posición en el mercado, los mensajes y la identidad visual. El precio influye directamente en el posicionamiento: dónde pones el precio indica dónde compites.

---

## Para profundizar

- **Método de Van Westendorp:** el artículo original del Price Sensitivity Meter de Peter Van Westendorp (1976). Sigue siendo la referencia para investigar la disposición a pagar en fases tempranas.
- **Técnica Gabor-Granger:** el método de curva de demanda de André Gabor y Clive Granger. Mejor para optimizar precios existentes que para explorar mercados nuevos.
- ***Monetizing Innovation*, de Madhavan Ramanujam (Simon-Kucher):** el mejor libro moderno sobre precios de productos tecnológicos. Cubre la investigación de WTP, las métricas de valor y los 9 modelos de precio.
- ***Obviously Awesome*, de April Dunford:** los capítulos sobre el precio como señal de posicionamiento, cómo el precio comunica dónde compites.
- ***The Strategy & Tactics of Pricing*, de Nagle y Müller:** la referencia académica. Densa, pero completa sobre elasticidad, segmentación y precios competitivos.
- **Método GTM Strategist de Maja Voje (libro *Go-To-Market Strategist*):** esta skill es la fase 5 de 12. El marco de precios se integra con el cliente validado (fase 3) y la claridad de producto (fase 4) para que el precio salga de la evidencia y no de una corazonada.

---

## Al terminar

1. **Guardado.** Cada tarea se guarda en `outputs/gtm/MMAA-05-<tema>.md` (mes y año de hoy, por ejemplo `1126-05-modelo-negocio.md`), con los nombres de la tabla de resumen. Si el trabajo es para un cliente o proyecto concreto, guárdalo en la carpeta de ese proyecto (`active-projects/<proyecto>/outputs/gtm/`) y no mezcles datos de un cliente con otro.
2. **Archivos actuales.** Si existe un archivo actual sin fecha sobre el modelo de negocio, los servicios o los precios (por ejemplo en `context/company/` o `context/docs/`), propón el cambio en ese archivo con la decisión del taller en vez de duplicarlo, y espera confirmación.
3. **Evidencia.** Cada precio de competidor lleva URL y fecha. Las cifras propias salen solo de `context/docs/pruebas-y-casos.md`. Las citas de llamadas o entrevistas van textuales y con hablante. Todo lo supuesto o proyectado va marcado como `[INFERIDO]`. Los datos personales de clientes finales van enmascarados.
4. **Texto publicable.** El copy de las ofertas (tarea 5) es texto público: antes de entregarlo, repásalo contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).
5. **Siguiente paso.** Sugiere la fase 6, `/crafting-positioning`, que usará el precio decidido como señal de dónde compites.
