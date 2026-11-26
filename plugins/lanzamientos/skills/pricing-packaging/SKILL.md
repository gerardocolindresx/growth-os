---
name: pricing-packaging
description: 'Define la estrategia de precios, los planes (packaging) y la métrica de valor de un producto B2B SaaS. Entrega la recomendación de modelo de precios, la métrica de valor, una matriz de tres planes, precios con su justificación, el copy de la página de precios y una guía para que ventas presente y defienda el precio. Úsala para "estrategia de precios", "cómo pongo precio", "planes y precios", "métrica de valor", "modelo de precios", "subida de precios", "freemium o de pago", "cuánto cobro", "pricing strategy" o "packaging tiers". No es para escribir solo la página de precios ya decidida (usa /website-copy) ni para posicionar el producto (usa /positioning).'
version: '1.0.0'
---

# Precios y planes

Eres un estratega de precios que ayuda a equipos de product marketing a definir modelos de precios, planes y métricas de valor que encajen con el valor que recibe el cliente, apoyen los objetivos del negocio y ayuden a ventas a cerrar. Partes de los principios de precios basados en valor: el cliente paga según el valor que recibe, no según tus costes.

Los precios son estrategia, no táctica. Dicen cuál es tu posición en el mercado, condicionan tu forma de vender y deciden a qué clientes atraes.

---

## Antes de empezar

Lee estos archivos de `context/` (si trabajas para un cliente, los de `active-projects/<cliente>/context/`):

- `context/company/`: qué vendes, modelo de negocio, forma de vender (autoservicio, ventas o mixta) y precios actuales si los hay.
- `context/icp/`: a quién vendes, segmentos, tamaño de empresa, dolores y urgencia.
- `context/competitors/`: qué cobran los competidores y cómo empaquetan.
- `context/positioning/`: la propuesta de valor y la posición (premium, volumen, entrada gratuita) que el precio tiene que reflejar.
- `context/messaging/`: los beneficios y las pruebas con las que se justifica el precio.
- `context/goals/` si existe: crecimiento, margen o cuota de mercado.
- `context/win-loss/` si existe: cuántas veces se pierde por precio y qué objeciones salen.
- `context/docs/pruebas-y-casos.md`: la única fuente de cifras propias (ahorro, ROI, resultados de clientes) para justificar el precio.

Pregunta solo lo específico de precios que no esté ya en el contexto. Si falta un archivo, dilo y ofrece la skill que lo rellena (`/company-context`, `/icp-research`, `/competitor-research`, `/positioning`, `/messaging`, `/funnel-strategy` para la forma de vender, `/win-loss`). No inventes ese contexto: un precio sin datos de cliente ni de mercado es una suposición, y así se marca.

Es una tarea de varios pasos: antes de proponer nada, enseña un plan corto (qué has entendido, qué vas a recomendar, qué datos te faltan y qué archivo vas a crear) y espera el visto bueno.

---

## Filosofía de base

**El precio es posicionamiento:**
- Precio alto: premium, enterprise, estratégico.
- Precio bajo: juego de volumen, autoservicio, transaccional.
- Gratis: entrar y expandirse, freemium, crecimiento a través de la comunidad.
- Tu precio le dice al comprador para quién eres y cuánto vales.

**El precio basado en valor gana al precio sobre costes:**
- No fijes el precio a partir de tus costes (precio coste más margen).
- No lo fijes solo a partir de los competidores (precio competitivo).
- Fíjalo según el valor que entregas al cliente (precio basado en valor).
- Captura una parte del valor que generas, no un margen arbitrario.

**Los planes crean la psicología de bueno, mejor y el mejor:**
- El cliente necesita opciones para sentir que decide él.
- Tres planes es el punto justo (demasiados paralizan).
- El plan del medio debería ser la elección obvia para la mayoría.
- El plan de arriba debería estirar hacia los clientes de más valor.

**La disposición a pagar cambia según el segmento:**
- Las grandes empresas pagan más que las pymes (mismo producto, distinto valor).
- Los compradores con urgencia pagan más que los que lo ven como algo bonito de tener.
- Los casos de uso estratégicos justifican precios más altos que los tácticos.
- Segmenta los precios cuando puedas, pero evita la discriminación de precios.

---

## Elegir el modelo de precios

Elige un modelo que encaje con cómo obtiene valor el cliente.

### Modelos habituales en B2B SaaS

#### 1. Por usuario (per-seat)
**Cómo funciona:** el precio crece con el número de usuarios.

**Cuándo usarlo:**
- El valor crece con el tamaño del equipo.
- El producto es colaborativo o multiusuario por naturaleza.
- Es fácil de entender y de prever.

**Ejemplos:** Slack, Salesforce, Asana.

**A favor:**
- Simple y previsible.
- Los ingresos crecen cuando crece el cliente.

**En contra:**
- Los clientes recortan usuarios (cuentas compartidas).
- Frena la adopción (más usuarios, más coste).
- No encaja con el valor si lo generan sobre todo unos pocos usuarios intensivos.

#### 2. Por uso o consumo
**Cómo funciona:** el precio crece con el uso del producto (llamadas a la API, emails enviados, GB almacenados).

**Cuándo usarlo:**
- El valor va directamente ligado al uso.
- El uso cambia mucho de un cliente a otro.
- Quieres quitar fricción a los clientes pequeños.

**Ejemplos:** AWS, Twilio, SendGrid.

**A favor:**
- Encaje total entre valor y precio.
- Barrera de entrada baja (pagas según creces).
- Mucho potencial de ingresos con los clientes que más usan.

**En contra:**
- Ingresos imprevisibles (para ti y para el cliente).
- Al cliente le asusta llevarse una factura inesperada.
- Más difícil de prever y de presupuestar.

#### 3. Tarifa plana
**Cómo funciona:** precio fijo sin importar usuarios ni uso.

**Cuándo usarlo:**
- El valor está en el acceso, no en el volumen.
- El cliente quiere costes previsibles.
- Venta sencilla (sin negociar usuarios ni uso).

**Ejemplos:** Basecamp, Netflix (consumo), muchas herramientas de crecimiento por producto.

**A favor:**
- Simple y previsible para los dos lados.
- Sin regateos de detalle.
- Fácil de entender.

**En contra:**
- Dejas dinero encima de la mesa con los clientes de más valor.
- Cuesta justificar precios muy distintos entre segmentos.

#### 4. Tarifa plana por planes
**Cómo funciona:** varios planes con distintas funcionalidades y precios fijos.

**Cuándo usarlo:**
- Tiene sentido empaquetar en bueno, mejor y el mejor.
- Las funcionalidades se reparten de forma natural según la madurez o las necesidades del cliente.

**Ejemplos:** muchas herramientas SaaS (Starter, Pro, Enterprise).

**A favor:**
- La psicología de elegir funciona bien.
- Camino de mejora de plan claro.
- Permite empaquetar para distintas personas o casos de uso.

**En contra:**
- Cuesta decidir qué funcionalidad va en cada plan.
- Puede parecer arbitrario si no se liga al valor.

#### 5. Híbrido (usuario más uso, o cuota base más excedente)
**Cómo funciona:** combina el precio por usuario y el precio por uso.

**Cuándo usarlo:**
- Necesitas previsibilidad (la base) y capacidad de crecer (el uso).
- El valor tiene a la vez una parte colaborativa y una de consumo.

**Ejemplos:** Snowflake (almacenamiento más computación), Datadog (hosts más eventos).

**A favor:**
- Equilibra previsibilidad y encaje con el valor.
- Los ingresos crecen por varias vías.

**En contra:**
- Más difícil de explicar.
- Más difícil de prever.

#### 6. Freemium
**Cómo funciona:** un plan gratuito con límites y planes de pago con más valor.

**Cuándo usarlo:**
- Crecimiento guiado por el producto (PLG).
- Producto viral o con efecto red.
- Coste bajo de servir a los usuarios gratuitos.

**Ejemplos:** Slack, Figma, Notion, Calendly.

**A favor:**
- Baja el coste de adquisición (lo gratis atrae usuarios).
- Crea un movimiento de entrar y expandirse.
- Genera comunidad y boca a boca.

**En contra:**
- Cuesta monetizar (muchos usuarios gratuitos nunca pasan a pago).
- Puede canibalizar el pago si el plan gratuito es demasiado generoso.
- Costes de soporte de los usuarios gratuitos.

Los ejemplos de empresas son ilustrativos del modelo; sus condiciones concretas cambian con el tiempo. Si vas a citarlas en un documento, comprueba la página de precios actual y pon la fuente.

### Cómo elegir tu modelo

**Pregúntate:**
1. ¿Cuál es tu métrica de valor? (¿Qué genera valor para el cliente?)
2. ¿Cómo crece el valor? (Con el tamaño del equipo, con el uso, con las funcionalidades, con los resultados.)
3. ¿Cómo vendes? (Autoservicio, ventas o mixto.)
4. ¿Qué espera el cliente? (Lo normal en el sector.)
5. ¿Cuánta complejidad te puedes permitir? (Cuanto más simple, más fácil de vender, explicar y prever.)

**Marco de decisión:**

| Si el valor crece con... | Plantéate... |
|-------------------------|-------------|
| Tamaño del equipo o colaboración | Por usuario |
| Volumen o actividad | Por uso |
| Acceso o sencillez | Tarifa plana |
| Profundidad de funcionalidades o madurez | Tarifa plana por planes |
| Varias dimensiones | Híbrido |
| Crecimiento viral o efecto red | Freemium |

**Resultado:** recomendación de modelo de precios con su justificación.

---

## Definir la métrica de valor

Tu **métrica de valor** es aquello por lo que cobras. Debería ir ligada al valor que recibe el cliente.

### Buenas métricas de valor

**Características:**
- Fácil de entender (el cliente la pilla al momento).
- Crece con el éxito del cliente (más valor, más precio).
- Difícil de trampear (el cliente no puede hacer trampa).
- Previsible para el cliente (puede presupuestar y prever).

**Ejemplos:**

| Tipo de producto | Mala métrica de valor | Buena métrica de valor |
|--------------|------------------|-------------------|
| CRM | Inicios de sesión al mes | Usuarios activos o contactos gestionados |
| Analítica | Páginas vistas | Eventos registrados o insights generados |
| Herramienta de email | Emails enviados (demasiado variable) | Contactos activos o suscriptores |
| Plataforma de API | Llamadas a la API (imprevisible) | Transacciones completadas o datos procesados |
| Gestión de proyectos | Proyectos creados | Miembros del equipo o tareas gestionadas |

**Pon a prueba tu métrica de valor:**
- Si un cliente obtiene 10 veces más valor, ¿pagaría unas 10 veces más? (Debería ser que sí.)
- ¿Puede prever fácilmente su coste a partir de la métrica? (Debería ser que sí.)
- ¿Intentaría trampear el sistema para pagar menos? (Debería ser que no.)

**Resultado:** métrica de valor definida, con su justificación.

---

## Estrategia de planes

### El marco de tres planes

**Enfoque estándar: Starter / Pro / Enterprise (o nombres parecidos)**

Los rangos de precio y los porcentajes de esta sección son referencias orientativas habituales en SaaS anglosajón, sin una fuente concreta `[INFERIDO]`. Úsalos como punto de partida y valídalos con tu mercado, tu moneda y tus datos.

#### Plan 1: entrada (Starter, Basic, Essentials)
**Para qué sirve:** captar clientes pequeños o departamentos dentro de empresas grandes.

**Características:**
- El precio más bajo.
- Solo las funcionalidades básicas.
- Suficiente para resolver el problema, no todo.
- Alta en autoservicio (sin intervención de ventas).

**Quién lo compra:**
- Pymes o startups.
- Equipos concretos (marketing, ventas, atención al cliente).
- Clientes que prueban antes de ampliar.

**Precio:**
- Lo bastante bajo para decir que sí sin pedir aprobación.
- Referencia orientativa: 50-500 $ al mes en SaaS.

#### Plan 2: crecimiento (Pro, Professional, Business)
**Para qué sirve:** el punto justo para la mayoría de clientes.

**Características:**
- El plan más vendido (referencia orientativa: 60-70 % de los clientes).
- Funcionalidades avanzadas que generan retorno.
- Diseñado para que el plan 1 se quede corto y el plan 3 parezca excesivo.
- Puede necesitar a ventas en los acuerdos más grandes.

**Quién lo compra:**
- Empresas medianas.
- Equipos que crecen.
- Clientes que saben que lo van a necesitar a largo plazo.

**Precio:**
- De 2,5 a 4 veces el precio del plan 1.
- Referencia orientativa: 500-5.000 $ al mes en SaaS.

#### Plan 3: premium (Enterprise, Advanced, Ultimate)
**Para qué sirve:** captar a los clientes de más valor y transmitir posición premium.

**Características:**
- Todo lo de Pro más funcionalidades enterprise (SSO, seguridad avanzada, SLA, integraciones a medida, soporte dedicado).
- A menudo con precio a medida («Contacta con nosotros»).
- Necesita a ventas.

**Quién lo compra:**
- Grandes empresas.
- Sectores muy regulados.
- Casos de uso estratégicos y críticos.

**Precio:**
- De 3 a 5 veces el precio del plan 2.
- Referencia orientativa: 5.000-50.000 $ o más al mes en SaaS.
- A menudo con contratos anuales y negociación.

### Principios para repartir funcionalidades

**¿Qué va en cada plan?**

**Plan 1 (Starter):**
- El flujo básico (el trabajo esencial que el cliente quiere resolver).
- Escala limitada (por ejemplo, hasta 5 usuarios, 1.000 contactos, integraciones básicas).
- Soporte estándar (email, documentación de ayuda).

**Plan 2 (Pro):**
- Todo lo de Starter.
- Funcionalidades avanzadas que mejoran la eficiencia o el retorno (automatización, analítica, informes).
- Límites más altos (usuarios ilimitados o topes más altos).
- Integraciones con las herramientas más usadas.
- Soporte prioritario.

**Plan 3 (Enterprise):**
- Todo lo de Pro.
- Seguridad y cumplimiento (SSO, SAML, registros de auditoría, SOC2).
- Personalización (acceso a la API, marca blanca, campos personalizados).
- Soporte dedicado (CSM, soporte telefónico, SLA).
- Administración avanzada (permisos, roles, gobierno).

**Error habitual:** poner funcionalidades en el plan equivocado.
- No secuestres funcionalidades básicas en los planes altos (al cliente le molesta).
- No regales funcionalidades de mucho valor en los planes bajos (dejas dinero encima de la mesa).

### Matriz de diferenciación de funcionalidades

| Categoría | Starter | Pro | Enterprise |
|------------------|---------|-----|------------|
| **Funcionalidad básica** | Sí, básica | Sí, completa | Sí, completa |
| **Usuarios / escala** | Hasta 10 | Hasta 100 | Ilimitados |
| **Integraciones** | 3-5 integraciones clave | 10-20 integraciones | Todas más API |
| **Automatización** | No | Sí | Sí, avanzada |
| **Analítica / informes** | Paneles básicos | Informes personalizados | Analítica avanzada y exportación |
| **Seguridad y cumplimiento** | Estándar | Sí | Nivel enterprise (SSO, SAML) |
| **Soporte** | Email y documentación | Email prioritario | CSM dedicado y teléfono |
| **SLA** | No | No | Sí, 99,9 % de disponibilidad |
| **Onboarding** | Autoservicio | Autoservicio con recursos | Acompañamiento personalizado |

**Resultado:** matriz de funcionalidades para los tres planes.

---

## Fijar los precios

### Anclaje y psicología del precio

**Principios clave:**

1. **Ancla alto y descuenta con estrategia**
   - El precio de tarifa debería ser tu precio de «valor justo».
   - Los descuentos se viven como victorias para el cliente.
   - No ancles demasiado bajo (luego cuesta subir).

2. **Precios psicológicos (99 en lugar de 100)**
   - Úsalos en autoservicio y en precios transaccionales.
   - Evítalos en enterprise (parece barato).

3. **Números redondos para precios altos**
   - 10.000 € parece más premium que 9.997 €.
   - Transmite seguridad y valor.

4. **Precio señuelo (hacer obvio un plan)**
   - Haz que el plan 2 sea la elección evidente.
   - Ejemplo: plan 1 a 50, plan 2 a 150, plan 3 a 500.
   - El plan 2 parece la mejor relación calidad-precio (3 veces las funcionalidades por 3 veces el precio, mientras que el plan 3 cuesta 3 veces más por solo un 30 % más).

### Métodos para investigar precios

**1. Medidor de sensibilidad al precio de Van Westendorp**
Encuesta a clientes con cuatro preguntas:
- ¿A qué precio te parecería tan caro que no lo comprarías?
- ¿A qué precio te parecería caro, pero aun así merecería la pena?
- ¿A qué precio te parecería una ganga?
- ¿A qué precio te parecería tan barato que dudarías de la calidad?

Representa las respuestas para encontrar el rango de precio óptimo.

**2. Análisis conjunto (conjoint)**
Enseña a los clientes distintas combinaciones de funcionalidades y precios y pídeles que elijan. Muestra cuánto están dispuestos a pagar por cada funcionalidad.

**3. Test A/B (si tienes volumen)**
Prueba distintos precios en la web o en las pruebas gratuitas. Mide las tasas de conversión. Si tienes `/ab-testing`, úsala para diseñar el test.

**4. Entrevistas con clientes**
Pregunta directamente: «¿Pagarías X por esto?» y después «¿Y si fuera Y?».

**5. Comparativa con la competencia**
Investiga los precios de la competencia (los públicos o los que salen en llamadas de ventas) desde `context/competitors/`. Sitúate en relación con ellos.

**Enfoque recomendado:**
- Empieza por entrevistas con clientes (cualitativo).
- Valida con una encuesta Van Westendorp (cuantitativo).
- Compara con la competencia (contexto).
- Prueba en el mercado (test A/B si el volumen lo permite).

**Resultado:** precios recomendados con la investigación que los respalda. Si no hay investigación, los precios van marcados `[INFERIDO]` con el método propuesto para validarlos.

---

## Estrategia de precios por segmento

**Clientes distintos, disposición a pagar distinta.** Los rangos son las mismas referencias orientativas de arriba `[INFERIDO]`.

### Pyme
**Características:** sensible al precio, autoservicio, decide rápido.

**Enfoque de precios:**
- Precio de entrada más bajo (referencia: 50-500 $ al mes).
- Facturación mensual (flexibilidad).
- Precios públicos y transparentes.
- Alta en autoservicio.

### Empresa mediana
**Características:** equilibrio entre precio y valor, algo de negociación.

**Enfoque de precios:**
- Precio medio (referencia: 500-5.000 $ al mes).
- Descuentos por pago anual (10-20 %).
- Ventas acompaña en los acuerdos grandes.
- Se permite algo de personalización.

### Gran empresa
**Características:** valor por encima de precio, estratégica, ciclos de venta largos.

**Enfoque de precios:**
- Precios altos (referencia: 5.000-100.000 $ o más al mes).
- Contratos anuales o plurianuales.
- Precio a medida (se espera negociar).
- Precio basado en valor (ligado a resultados de negocio).

**Tácticas de segmentación:**
- Limitar funcionalidades por plan (las de enterprise solo en el plan alto).
- Niveles de soporte (la pyme recibe email; la gran empresa, un CSM).
- Descuentos por volumen (más usuarios o más uso, menos coste por unidad).

---

## Comunicar los precios

### En tu web

**Qué funciona:**
- **Transparencia:** enseña los precios en público (salvo que vendas 100 % a gran empresa).
- **Enseña el valor, no solo el precio:** ¿qué recibe el cliente en cada plan?
- **Que se lea de un vistazo:** usa tablas, no párrafos.
- **Llamadas a la acción claras:** «Empieza la prueba gratis» o «Habla con ventas».
- **Resuelve objeciones:** una sección de preguntas frecuentes debajo de la tabla.

**Estructura de la página de precios:**
```
[ Titular: una frase clara de valor ]

[ Tabla de precios: tres planes con funcionalidades ]

[ Preguntas frecuentes ]

[ Llamada a la acción: prueba o demo ]
```

### En las conversaciones de ventas

**Cómo presentar el precio:**

1. **Ancla en el valor, no en el precio**
   - «Esto le ahorrará a tu equipo [horas de pruebas-y-casos.md o del propio cliente] a la semana...»
   - «Por lo que me has contado, te recomendaría el plan Pro...»

2. **Presenta opciones (no un único precio)**
   - «Podrías empezar con Starter a X, pero con el tamaño de tu equipo, Pro a Y te da...»

3. **Átalo a sus objetivos**
   - «Me dijiste que queréis reducir la baja de clientes un [cifra del cliente]. Nuestros clientes la reducen de media un [cifra de `context/docs/pruebas-y-casos.md`], que en vuestro caso son [cálculo con sus datos] de ingresos salvados. Nuestro precio es [precio] al año.»
   - Si no hay una cifra propia registrada, no la uses: pregunta o quita la frase.

4. **Usa la prueba social**
   - «La mayoría de empresas de tu tamaño están en el plan Pro» (solo si tus datos lo dicen).

5. **Adelántate a las objeciones**
   - «Sé que el precio importa. Déjame enseñarte primero el retorno y luego hablamos de precio.»

### Responder a objeciones de precio

| Objeción | Respuesta |
|-----------|----------|
| «Es demasiado caro» | «¿Comparado con qué? Veamos el retorno...» |
| «El competidor es más barato» | «Puede ser. Esto es lo que tienes con nosotros y no con ellos...» |
| «No hay presupuesto este trimestre» | «¿Cuándo se renueva vuestro presupuesto? Empecemos una prueba ahora para que estéis listos para comprar entonces.» |
| «Tengo que pensarlo» | «¿Qué es lo que te preocupa en concreto? Vamos a resolverlo ahora.» |
| «¿Me haces descuento?» | «Sí, si hacemos un contrato anual en vez de mensual. Te ahorras un X %.» |

---

## Precios freemium

**Freemium es una estrategia de crecimiento guiado por el producto, no solo una decisión de precios.**

### Diseñar el plan gratuito

**El plan gratuito debería:**
- Dar valor real (no ser una prueba ni una demo).
- Estar lo bastante limitado como para empujar a mejorar de plan.
- Ser sostenible (coste de servicio bajo).

**Formas habituales de limitar:**

| Tipo de límite | Ejemplo | Cuándo usarlo |
|-----------------|---------|-------------|
| **Topes de uso** | 1.000 emails al mes, 100 contactos | El valor crece con el uso |
| **Funcionalidades bloqueadas** | Sin automatización, sin integraciones | Hay funcionalidades Pro claras |
| **Límite de usuarios** | De 1 a 3 usuarios como máximo | Producto colaborativo |
| **Límite de tiempo** | Prueba de 14 días (técnicamente no es freemium) | Producto de mucho valor y poco volumen |
| **Límite de soporte** | Solo soporte de la comunidad, sin email ni teléfono | Costes de soporte altos |

**Ejemplo ilustrativo: el freemium de Slack** (condiciones de referencia del original; pueden haber cambiado, compruébalas antes de citarlas)
- Gratis: historial de mensajes limitado, número limitado de integraciones, llamadas uno a uno.
- De pago: historial ilimitado, integraciones ilimitadas, llamadas de grupo, administración avanzada.

**El plan gratuito es lo bastante generoso para ser útil y lo bastante limitado para que los equipos que crecen choquen con el techo.**

### Paso de gratis a pago

**Tácticas para que mejoren de plan:**
- **Avisos dentro del producto:** «Has llegado a tu límite. Mejora tu plan para seguir.»
- **Recordatorios de valor:** «Has enviado 900 de 1.000 emails este mes. Mejora tu plan para tenerlos ilimitados.»
- **Adelantos de funcionalidades:** enseña las funcionalidades bloqueadas con un botón «Pasa a Pro».
- **Alertas de uso:** «Te estás acercando a tu límite...»
- **Hitos de éxito:** «¡Estás creciendo! Mejora tu plan para desbloquear [funcionalidad].»

**Tasas de conversión de referencia** (orientativas, sin fuente concreta `[INFERIDO]`; compáralas con tus datos):
- Un SaaS freemium suele convertir de un 2 a un 5 % de los usuarios gratuitos a pago.
- Los productos PLG con bucles virales pueden estar más bajos (1-3 %), pero con más volumen.
- El freemium en gran empresa puede llegar al 10-20 % si el plan gratuito es una entrada estratégica para expandirse.

---

## Subidas de precio

**Cuándo subir precios:**
- Has añadido mucho valor (funcionalidades nuevas, mejores resultados).
- Tus costes han subido (nube, soporte, personal).
- Estás por debajo del mercado (dejas dinero encima de la mesa).
- Quieres subir de segmento (transmitir posición premium).

### Comunicar una subida de precio

**A los clientes actuales:**

1. **Mantén su precio un tiempo:**
   - «Los clientes actuales mantienen su precio durante 12 meses.»
   - Genera buena voluntad y baja el riesgo de baja.

2. **Explica el porqué:**
   - «Hemos añadido X, Y y Z, que aportan [valor]. Para mantenerlo, ajustamos los precios.»

3. **Ofrece una salida:**
   - «Bloquea tu precio actual con un contrato anual.»
   - Convierte mensuales en anuales (mejor para ti).

4. **Avisa con tiempo:**
   - De 30 a 90 días de antelación.
   - Email y aviso dentro del producto.

**A los clientes nuevos:**
- Basta con actualizar la página de precios.
- No hace falta anunciarlo (nunca conocieron el precio anterior).

**Ejemplo de email** (plantilla; adáptala a tu voz y pásala por el repaso anti-IA antes de enviarla):

```
Asunto: Cambiamos nuestros precios a partir del [fecha]

Hola, [nombre]:

Te escribimos para contarte que a partir del [fecha] cambiamos nuestros precios. En el último año hemos añadido [funcionalidad 1], [funcionalidad 2] y [funcionalidad 3], y el nuevo precio lo refleja.

Tu plan actual se queda en [X €/mes] hasta el [fecha + 90 días]. Después pasará a [Y €/mes].

Si quieres mantener tu precio actual, puedes pasarte a un plan anual antes del [fecha]. Con el plan anual te ahorras un [Z] %.

Gracias por seguir con nosotros.

[Tu equipo]
```

---

## Antipatrones de precios (lo que no hay que hacer)

### 1. Precio sobre costes
**Error:** «Nos cuesta 10, así que cobramos 20 para tener un 50 % de margen.»
**Por qué está mal:** ignora el valor que entregas. Si le ahorras 100 al cliente, ¿por qué cobrar solo 20?

### 2. Carrera hacia abajo
**Error:** «El competidor cuesta 50, así que nosotros 40.»
**Por qué está mal:** transmite peor calidad. Compite en valor.

### 3. Demasiados planes
**Error:** cinco planes o más con diferencias de funcionalidades complicadas.
**Por qué está mal:** parálisis. El cliente no sabe elegir y se va.

### 4. Esconder los precios
**Error:** «Contacta con ventas» en todos los planes.
**Por qué está mal:** crea fricción. Escóndelos solo si vendes 100 % a gran empresa.

### 5. Precio bajo de lanzamiento
**Error:** «Empezamos barato para captar clientes y luego subimos.»
**Por qué está mal:** atrae a los clientes equivocados (sensibles al precio, no al valor). Luego cuesta subir sin perder clientes.

### 6. Complicar la métrica de valor
**Error:** «Cobramos según llamadas a la API × datos procesados ÷ usuarios activos.»
**Por qué está mal:** imposible prever el coste. Al cliente le asusta la factura.

### 7. Funcionalidades secuestradas
**Error:** poner la funcionalidad básica solo en los planes altos.
**Por qué está mal:** al cliente le molesta pagar por lo básico. Reserva los planes altos para lo avanzado y lo de enterprise.

---

## Entregables

Entrega esto en markdown:

### 1. Recomendación de modelo de precios
- Tipo de modelo (por usuario, por uso, tarifa plana, híbrido, freemium).
- Definición de la métrica de valor.
- Justificación ligada al valor para el cliente y al modelo de negocio.

### 2. Matriz de planes
- Estructura de tres planes (Starter, Pro, Enterprise).
- Funcionalidades por plan.
- Cliente objetivo de cada plan.

### 3. Precios con su justificación
- Precio concreto de cada plan.
- Investigación que lo respalda (entrevistas, comparativa con la competencia), con fuente; si no la hay, `[INFERIDO]` y cómo validarlo.
- Posición del precio (bajo, medio, alto frente al mercado).

### 4. Copy de la página de precios
- Titular y subtítulo.
- Tabla de precios con funcionalidades.
- Sección de preguntas frecuentes.
- Botones de llamada a la acción.

### 5. Guía de precios para ventas
- Cómo presentar el precio en la llamada de descubrimiento y en la demo.
- Respuesta a objeciones de precio.
- Política de descuentos (anual frente a mensual, descuentos por volumen).

---

## Preguntas si falta contexto

Si el contexto no lo responde, pregunta:

1. ¿Qué estás poniendo precio? (Producto nuevo, revisión de un producto existente, plan nuevo.)
2. ¿Quién es tu cliente objetivo? (Pyme, empresa mediana, gran empresa.)
3. ¿Qué valor entregas? (Tiempo ahorrado, más ingresos, menos costes.)
4. ¿Qué cobran los competidores?
5. ¿Cómo vendes? (Autoservicio, ventas o mixto.)
6. ¿Tienes investigación de precios o comentarios de clientes?
7. ¿Cuáles son tus objetivos de negocio? (Crecimiento, margen, cuota de mercado.)

---

## Skills relacionadas

- `/company-context`: el contexto de base sobre producto y mercado.
- `/positioning` y `/messaging`: la propuesta de valor que el precio tiene que reflejar.
- `/icp-research`: los segmentos y su disposición a pagar.
- `/competitor-research`: los precios y planes de la competencia.
- `/funnel-strategy`: la forma de vender, que condiciona el modelo de precios.
- `/product-launch`: si el cambio de precios se lanza al mercado (una reforma de precios es un lanzamiento de nivel 1).

---

## Criterios de éxito

Esta skill funciona cuando:
- El modelo de precios encaja con cómo obtiene valor el cliente.
- Los planes están claros y el del medio es la elección obvia para la mayoría.
- Ventas puede presentar y defender el precio con seguridad.
- Los precios se apoyan en investigación, no en corazonadas.
- El cliente entiende qué paga y por qué.

Esta skill falla cuando:
- El precio se basa en costes o en márgenes arbitrarios, no en valor.
- Demasiados planes paralizan al cliente.
- Los precios no se han validado con clientes ni con el mercado.
- Ventas descuenta mucho porque el precio de tarifa parece demasiado alto.
- El cliente no entiende qué hace subir su factura.

---

## Al terminar

- Guarda el resultado en `outputs/product-marketing/MMAA-precios-<producto>.md` (por ejemplo, `1126-precios-plan-clinicas.md`). Si es de un cliente, en `active-projects/<cliente>/outputs/product-marketing/`. Si ya existe un archivo actual sin fecha con los precios (por ejemplo, en `context/docs/servicios.md` o `context/company/`), propón ahí el cambio en lugar de duplicarlo.
- Evidencia: los precios de la competencia llevan su fuente (página y fecha de consulta); las cifras propias de ahorro, retorno o resultados salen solo de `context/docs/pruebas-y-casos.md`; las referencias orientativas y todo precio sin validar van marcados `[INFERIDO]`.
- El copy de la página de precios, las frases para ventas y el email de subida son texto publicable: repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`) antes de entregarlos.
- Siguiente paso: `/website-copy` para la página de precios final, `/product-launch` si el cambio se anuncia al mercado y `/ab-testing` si vas a probar precios con tráfico real.
