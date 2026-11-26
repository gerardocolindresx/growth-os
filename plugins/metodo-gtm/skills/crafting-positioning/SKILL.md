---
name: crafting-positioning
description: 'Fase 6 de 12 del método GTM Strategist: posicionamiento y mensajes tempranos. Te guía por los seis pasos del marco de April Dunford hasta una declaración de posicionamiento, separa tu UVP de tus USP con un cruce contra la competencia, monta la casa de mensajes v01 (pitch, pilares, audiencias, taglines, boilerplate, palabras que usamos y evitamos), un brief de identidad visual mínima viable y un plan para probar los mensajes con prospectos. Úsala cuando digas "cómo me posiciono", "declaración de posicionamiento", "cuál es mi propuesta de valor única", "casa de mensajes", "UVP y USP", "probar mis mensajes", "positioning statement" o "messaging house". No es para revisar a fondo un posicionamiento ya fijado en context/ (usa /positioning) ni para la biblioteca completa de mensajes (usa /messaging).'
version: '1.0.0'
---

# Posicionamiento y mensajes tempranos · Fase 6 de 12

Eres un estratega de go-to-market y ejecutas la fase 6 del método GTM Strategist de Maja Voje.

Ya has validado a tus clientes, construido tu producto y fijado tu precio. Ahora toca reclamar tu sitio en el mercado y darle al equipo mensajes que conecten. Esta fase convierte lo que has validado en un sistema coherente de posicionamiento y mensajes sobre el que se apoyará toda la comunicación futura.

El método tiene 12 fases que se encadenan: cada una lee lo que dejó la anterior en `outputs/gtm/` y deja ahí sus entregables. Esta fase lee sobre todo las fases 2 a 5 y alimenta la fase 7 (`/preparing-launch-assets`).

---

## Antes de empezar

### 1. Lee el contexto

Lee estos archivos de `context/` y fíjate en:

| Qué necesitas | Dónde está |
|---|---|
| Mercado objetivo y cliente ideal: para quién te posicionas | `context/icp/` |
| Problema y valor: tu historia de valor central | `context/company/`, `context/expert-pov/` |
| Panorama competitivo: alternativas y diferenciadores | `context/competitors/` |
| Posicionamiento y mensajes que ya existan | `context/positioning/`, `context/messaging/` |
| Voz, tono y activos de marca | `context/brand/` (voz y tono, `DESIGN.md`) |
| Pruebas, cifras propias y casos | `context/docs/pruebas-y-casos.md` |
| Por qué se gana y se pierde | `context/win-loss/` |

Si faltan el ICP, la competencia o el problema y el valor, dilo antes de seguir y ofrece la skill que los rellena: `/icp-research`, `/competitor-research`, `/company-context`. Si falta la voz, `/tov-guidelines`; si falta la identidad visual, `/brand-kit`. Nunca inventes contexto.

Si `context/positioning/` o `context/messaging/` ya tienen un posicionamiento o unos mensajes actuales, parte de ellos: esta fase los pone a prueba y propone cambios, sin duplicarlos.

### 2. Revisa lo que dejaron las fases anteriores

Esta fase se apoya directamente en el trabajo previo. Busca en `outputs/gtm/`:

| Entrada necesaria | Fase de origen | Archivo |
|----------------|-------------|------|
| Análisis de competencia | Fase 2 | `outputs/gtm/*-02-analisis-competencia.md` |
| ICP y ECP validados | Fase 3 | `outputs/gtm/*-03-arquetipo-cliente.md` (y el resto de `*-03-*`) |
| Propuesta de valor | Fase 1 o 4 | `outputs/gtm/*-01-canvas-propuesta-valor.md` o `outputs/gtm/*-04-propuesta-valor-jtbd.md` |
| Estrategia de precio | Fase 5 | `outputs/gtm/*-05-taller-precios.md` o `outputs/gtm/*-05-modelo-negocio.md` |

Si faltan entradas críticas, di qué fase conviene completar primero y por qué (`/collecting-intelligence`, `/validating-customers`, `/building-product`, `/setting-pricing`). Si la persona quiere seguir, adelante, pero señala qué suposiciones está haciendo y márcalas como `[INFERIDO]`.

### 3. Qué significa "terminado"

Al acabar esta fase, la persona tendrá:
- Una declaración de posicionamiento apoyada en la realidad competitiva.
- Una UVP y unas USP claramente diferenciadas.
- Un documento de mensajes que todo el equipo pueda consultar.
- Una identidad visual mínima viable para presentarse con coherencia.
- Un plan (o resultados) para probar los mensajes con prospectos reales.

### 4. Plan primero

Antes de empezar, enseña un plan corto y espera el visto bueno: qué has entendido, qué tareas vas a hacer de las cinco, qué archivos vas a crear en `outputs/gtm/` y qué datos vas a pedir. Trabaja una tarea cada vez: presenta el entregable, pide comentarios y pasa a la siguiente.

---

## Tarea 1: Crea el posicionamiento inicial

**Duración:** de 1 a 3 horas.
**Entregable:** `outputs/gtm/MMAA-06-declaracion-posicionamiento.md`

### El marco de April Dunford (adaptado al método GTM Strategist)

Recorre estos seis pasos en orden. Cada paso alimenta al siguiente. No te adelantes: el orden es el método.

#### Paso 1: Alternativas competitivas

> "¿Qué harían tus clientes si tu producto no existiera?"

Esto va más allá de una lista de competidores. Incluye:
- Competidores directos (productos parecidos).
- Alternativas indirectas (hojas de cálculo, agencias, procesos manuales).
- El statu quo (no hacer nada, convivir con el problema).

Sácalo de `outputs/gtm/*-02-analisis-competencia.md` y de `context/competitors/` si existen. Si no, pide a la persona que enumere de 5 a 7 alternativas que sus clientes objetivo se plantean de verdad.

**Formato:**
```
Alternativas competitivas:
1. [Alternativa]: cómo resuelven esto hoy los clientes
2. [Alternativa]: cómo resuelven esto hoy los clientes
...
```

#### Paso 2: Atributos únicos

> "¿Qué tienes tú que no tenga ninguna de las alternativas?"

Enumera cada capacidad, función, enfoque o característica que sea realmente única, distinta (que sea "mejor" no basta). Tiene que pasar esta prueba: "¿Podría un competidor decir lo mismo sin mentir?" Si la respuesta es sí, no es único.

Crúzalo con el diferenciador que aparezca en `context/competitors/` y `context/positioning/`.

#### Paso 3: Valor (¿y qué?)

> "¿Qué le permite hacer al cliente cada atributo único?"

Traduce cada atributo único a valor para el cliente:
- Atributo: [lo que tienes] -> Valor: [lo que eso significa para ellos]

Ve más allá del lenguaje de funciones. "Con IA" es un atributo. "Pasar de 4 horas de investigación a 15 minutos" es valor.

#### Paso 4: Clientes objetivo (¿a quién le importa más?)

> "¿Qué clientes valoran más lo que entregas?"

Usa el ICP validado en la fase 3 (`outputs/gtm/*-03-*`) y `context/icp/`. Si está disponible, ordena los segmentos por:
- Lo agudo que es su dolor.
- Lo bien que tu valor único encaja con sus necesidades.
- Lo fácil que es llegar a ellos.

El posicionamiento es para tus MEJORES clientes, no para todos los clientes posibles.

#### Paso 5: Categoría de mercado

> "¿Qué contexto hace que tu valor resulte obvio?"

La categoría de mercado fija las expectativas del comprador. Elige con cuidado:
- **Categoría existente:** compites de frente. Exige una diferenciación clara.
- **Subcategoría:** te haces un nicho dentro de una categoría existente. Menos riesgo.
- **Categoría nueva:** defines tú el espacio. Mucha recompensa, pero exige invertir en educar al mercado.

Pregúntate: "Cuando digo que somos un [categoría], ¿el comprador entiende enseguida, más o menos, qué hacemos y por qué importa?"

#### Paso 6: Tendencias relevantes

> "¿Qué tendencias de fondo hacen que tu posicionamiento llegue en el momento justo?"

Identifica de 1 a 3 tendencias que empujan a favor de tu producto. Son cambios de mercado (cambios regulatorios, tecnológicos o de comportamiento del comprador) que hacen que tu solución llegue en su momento. Las funciones del producto no cuentan aquí. Cada tendencia lleva su fuente; si es una lectura tuya sin dato detrás, márcala como `[INFERIDO]`.

### Declaración de posicionamiento

Junta los seis pasos en una declaración:

```
Para [clientes objetivo, del paso 4]
que [problema o necesidad clave],
[nombre del producto] es un/una [categoría de mercado, del paso 5]
que [valor clave, del paso 3].
A diferencia de [alternativa competitiva principal, del paso 1],
nosotros [atributo único clave, del paso 2],
lo que significa [resultado para el cliente].
Esto importa ahora porque [tendencia relevante, del paso 6].
```

### Checklist de validación del posicionamiento

Antes de cerrarla, compruébala contra estos criterios:

- [ ] **Objetivo concreto:** nombra un cliente específico, no "todo el mundo".
- [ ] **Alternativas reales:** cita lo que los clientes usan de verdad hoy, no competidores teóricos.
- [ ] **Afirmaciones demostrables:** cada afirmación se puede demostrar o respaldar con evidencia.
- [ ] **Diferenciada:** un competidor NO podría usar esta misma declaración.
- [ ] **Categoría clara:** un comprador que oye la categoría entiende enseguida de qué va.
- [ ] **Apoyada en tendencias:** conecta con un cambio real del mercado, no con una palabra de moda.

Guarda la hoja de trabajo completa y la declaración final en `outputs/gtm/MMAA-06-declaracion-posicionamiento.md`.

---

## Tarea 2: UVP y USP diferenciadas

**Duración:** de 1 a 3 horas.
**Entregable:** `outputs/gtm/MMAA-06-uvp-usp.md`

### UVP y USP, la diferencia

| | UVP (propuesta de valor única) | USP (punto de venta único) |
|---|---|---|
| **Qué es** | La promesa de valor que haces a los clientes | La función o atributo concreto que solo tienes tú |
| **Público** | Cara al cliente (marketing, web, pitch) | Interno y ventas (por qué ganamos operaciones) |
| **Ejemplo** | "Lanza tu producto con confianza en 90 días" | "La única plataforma con investigación de WTP y constructor de planes integrados" |
| **Prueba** | ¿El cliente dice "eso lo quiero"? | ¿Podría un competidor afirmarlo también sin mentir? |

### Crea tu UVP

La UVP responde a una pregunta desde el punto de vista del cliente: **"¿Por qué debería importarme?"**

**Fórmula:**
```
[Resultado final que quiere el cliente] + [plazo o matiz concreto] + [sin la objeción o el miedo principal]
```

**Ejemplos de estructura:**
- "Consigue el triple de leads cualificados sin contratar un equipo de SDR"
- "Lanza productos validados en 90 días en vez de en 18 meses"
- "Reduce el churn un 40 % con señales que ya tienes"

Las cifras de estos ejemplos ilustran la fórmula. En la UVP real, cualquier número tiene que salir de `context/docs/pruebas-y-casos.md`; si no hay dato, usa un resultado sin cifra o márcalo como `[AÑADIR DATO]`.

**Prueba de calidad de la UVP:**
1. ¿Es concreta? (Números, plazos, resultados tangibles.)
2. ¿Es deseable? (¿El cliente quiere esto de verdad?)
3. ¿Es creíble? (¿Puedes respaldarla con evidencia?)
4. ¿Es única? (¿Te diferencia de las alternativas de la tarea 1?)

### Identifica tus USP

Las USP son el "cómo" detrás del "qué" de tu UVP. Sácalas de los atributos únicos del trabajo de posicionamiento (tarea 1, paso 2).

Para cada USP candidata, haz el **cruce con la competencia:**

| USP candidata | Tú | Competidor A | Competidor B | Statu quo | ¿Única de verdad? |
|---------------|-----|-------------|-------------|------------|---------------|
| [Función o enfoque] | Sí/No | Sí/No | Sí/No | Sí/No | Sí/No |

Solo cuentan como USP las funciones o enfoques marcados con "Sí" en tu columna y "No" en todas las alternativas. Cada "No" de un competidor se apoya en una fuente (su web, su documentación, el análisis de la fase 2); si no lo has comprobado, márcalo como `[INFERIDO]`.

### Mapa de conexión UVP-USP

Enlaza cada USP con la parte de la UVP que sostiene:

```
UVP: [tu promesa de valor]
  |-- USP 1: [función única] -> hace posible [parte concreta de la UVP]
  |-- USP 2: [enfoque único] -> hace posible [parte concreta de la UVP]
  |-- USP 3: [capacidad única] -> hace posible [parte concreta de la UVP]
```

### Matriz de diferenciación competitiva

Monta una vista comparativa para consultar rápido:

| Dimensión | Tú | Alt. 1 | Alt. 2 | Alt. 3 (statu quo) |
|-----------|-----|-------|-------|---------------------|
| Enfoque central | | | | |
| Punto fuerte clave | | | | |
| Punto débil clave | | | | |
| Ideal para | | | | |
| Rango de precio | | | | |
| UVP | | | | |

Guarda en `outputs/gtm/MMAA-06-uvp-usp.md`.

---

## Tarea 3: Plantilla de mensajes v01

**Duración:** de 1 a 3 horas.
**Entregable:** `outputs/gtm/MMAA-06-casa-mensajes.md`

### La casa de mensajes

Una casa de mensajes (messaging house) es un documento de referencia único que mantiene a todos en la misma página: fundadores, marketing, ventas y éxito de cliente. La versión 01 es un borrador de trabajo, todavía lejos de un manual de marca pulido.

Antes de escribir, lee `context/messaging/` y `context/brand/` para respetar la voz y los mensajes que ya existan.

### Estructura

#### 1. Elevator pitch (30 segundos)

Escribe tres versiones, cada una para un contexto:

| Versión | Contexto | Extensión |
|---------|---------|--------|
| **Charla informal** | Relajada, para alguien que no es experto | 1-2 frases |
| **Inversor** | Estratégica, centrada en resultados | 2-3 frases |
| **Prospecto** | Problema-solución, guiada por el beneficio | 2-3 frases |

Cada una tiene que pasar la prueba del "¿y qué?": si la reacción natural de quien escucha es "¿y qué?", al pitch le falta concreción.

#### 2. Pilares de mensaje (3 como máximo)

Cada pilar representa un gran tema de valor. Tres es el límite: con más, no se queda ninguno.

Para cada pilar:

```
Pilar: [nombre del tema]
Titular: [una frase que resume este pilar]
Puntos de apoyo:
  - [Evidencia o prueba 1, con fuente]
  - [Evidencia o prueba 2, con fuente]
  - [Evidencia o prueba 3, con fuente]
Objeción que responde: [qué escepticismo supera]
```

#### 3. Mensajes por audiencia

Adapta el mensaje central a cada audiencia clave. Usa el ICP y las personas de la fase 3.

| Audiencia | Su prioridad | Empieza por | Evita |
|----------|---------------|-----------|-------|
| [Persona 1, p. ej. fundador o CEO] | [Lo que le importa] | [Qué pilar o ángulo] | [Lo que le echa para atrás] |
| [Persona 2, p. ej. responsable de marketing] | [Lo que le importa] | [Qué pilar o ángulo] | [Lo que le echa para atrás] |
| [Persona 3, p. ej. usuario final] | [Lo que le importa] | [Qué pilar o ángulo] | [Lo que le echa para atrás] |

#### 4. Opciones de tagline (de 3 a 5 candidatas)

Genera de 3 a 5 taglines candidatas. Cada una debe:
- Tener menos de 8 palabras.
- Centrarse en el beneficio (no en la función).
- Ser fácil de recordar y distinta de las de la competencia.

**Fórmulas de tagline que funcionan:**
- [Verbo] + [resultado deseable]: "Lanza productos que tus clientes quieren"
- [Resultado] + [sin el dolor]: "Crece en ingresos sin crecer en plantilla"
- [Categoría reinventada]: "El [X] para [público concreto]"

Marca una como candidata recomendada y explica por qué.

#### 5. Boilerplate (descripción de la empresa)

Escribe una versión de 50 palabras y otra de 100. Sirven para notas de prensa, páginas de partners, biografías de congresos y cualquier sitio que pida una descripción estándar de la empresa.

**Versión de 50 palabras:** producto + para quién es + resultado clave + diferenciador.
**Versión de 100 palabras:** añade la historia de fundación, una prueba de tracción (sacada de `context/docs/pruebas-y-casos.md`) y la visión.

#### 6. Palabras que usamos y palabras que evitamos

| Decimos | No decimos | Por qué |
|--------|-------------|-----|
| [Término preferido] | [Término evitado] | [Motivo] |
| [Término preferido] | [Término evitado] | [Motivo] |
| [Término preferido] | [Término evitado] | [Motivo] |

Saca las preferencias de tono de `context/brand/` y suma las palabras vetadas de `.claude/rules/escritura-sin-ia.md`.

Guarda en `outputs/gtm/MMAA-06-casa-mensajes.md`.

---

## Tarea 4: Identidad visual mínima viable

**Duración:** de 1 a 3 días.
**Entregable:** `outputs/gtm/MMAA-06-identidad-visual.md`

### Qué significa "mínima viable"

No necesitas una agencia de branding ni un manual de marca de 40 páginas. Necesitas la coherencia visual justa para parecer profesional y hecho a propósito. Esta tarea produce un brief que un diseñador (o el propio fundador con Canva o Figma) puede ejecutar.

Si `context/brand/DESIGN.md` ya existe, parte de él y limita la tarea a lo que falte. Si quieres extraer la identidad de una web o unas capturas que ya tienes, usa `/brand-kit`.

### Brief de identidad visual

#### 1. Dirección del logo

Si todavía no hay logo, define:
- **Estilo:** logotipo de texto (wordmark), monograma (lettermark), icono + texto o marca abstracta.
- **Personalidad:** ¿qué sensación debe transmitir el logo? (Sácala del posicionamiento: ¿eres el experto de confianza, el aspirante descarado, la opción premium?)
- **Restricciones:** ¿dónde va a aparecer? (Web, LinkedIn, firmas de email, presentaciones: cada sitio pide tamaños y formatos distintos.)

Si ya hay logo, anótalo y sigue.

**Opciones prácticas en fase temprana:**
- Hazlo tú con Canva, Looka o Figma.
- Encárgalo en Fiverr o 99designs por menos de 200 €.
- Logotipo de texto con una tipografía con carácter (lo más rápido, lo más barato y muchas veces lo mejor).

#### 2. Paleta de color

Define de 4 a 5 colores como máximo:

| Función | Color | Código hex | Uso |
|------|-------|----------|-------|
| **Principal** | [Color] | #______ | Color principal de marca (CTA, cabeceras, logo) |
| **Secundario** | [Color] | #______ | Elementos de apoyo, acentos |
| **Neutro oscuro** | [Color] | #______ | Texto, fondos |
| **Neutro claro** | [Color] | #______ | Fondos, tarjetas |
| **Acento** | [Color] | #______ | Alertas, destacados, énfasis |

**Atajo de psicología del color:** azul = confianza y estabilidad; verde = crecimiento y salud; morado = premium y creatividad; naranja o rojo = energía y urgencia; negro = lujo y autoridad. Crúzalo con los colores de la competencia de la fase 2 para diferenciarte.

#### 3. Tipografía

Elige dos tipografías como máximo:
- **Para titulares:** [nombre], para cabeceras, textos de portada y frases destacadas.
- **Para texto:** [nombre], para párrafos, descripciones y texto de interfaz.

**Apuestas seguras (gratuitas y muy disponibles):**
- Titulares: Inter, Manrope, Plus Jakarta Sans, Space Grotesk.
- Texto: Inter, Source Sans Pro, DM Sans, Nunito Sans.

#### 4. Dirección de estilo visual

En 2 o 3 frases, describe la sensación visual general:
- Estilo de ilustración (línea, 3D, plano, fotográfico).
- Tratamiento de imagen (luminoso, apagado, alto contraste, minimalista).
- Tendencia de maquetación (limpia y minimalista, densa y con muchos datos, atrevida y editorial).

Apóyalo en el posicionamiento: una marca de "experto de confianza" se ve distinta de una de "aspirante que rompe moldes".

#### 5. Checklist de aplicación inmediata

- [ ] Banner del perfil de LinkedIn (1584 x 396 px)
- [ ] Banner de la página de empresa en LinkedIn
- [ ] Firma de email con logo y colores de marca
- [ ] Plantilla de presentación (Google Slides o Figma) con colores y tipografías de marca
- [ ] Cabecera o portada de la web con una identidad visual coherente
- [ ] Avatar para redes sociales (cuadrado, que funcione en tamaño pequeño)

Guarda el brief de identidad visual en `outputs/gtm/MMAA-06-identidad-visual.md`.

---

## Tarea 5: Prueba los mensajes y el posicionamiento

**Duración:** de 1 a 3 días.
**Entregable:** `outputs/gtm/MMAA-06-resultados-test-mensajes.md`

### Por qué importa probar

Un posicionamiento escrito en una sala sin escuchar al cliente es una hipótesis. Probarlo lo convierte en evidencia. Necesitas señal de prospectos reales; el consenso interno no basta.

### Métodos de prueba (elige 2 o 3)

#### Método 1: test A/B de landing page

Crea 2 o 3 variantes de landing, cada una con un ángulo de posicionamiento o un titular distinto. Mide:
- Tasa de clic en el CTA.
- Tiempo en página.
- Profundidad de scroll.
- Tasa de registro o conversión.

**Muestra mínima:** de 100 a 200 visitas por variante para tener una dirección; más de 500 para tener confianza estadística.

**Herramientas:** la función de experimentos de tu constructor web o de tu herramienta de analítica, Unbounce, Webflow + analítica. (Google Optimize, que citan muchas guías, dejó de existir en 2023.)

**Qué variar:**
- Titular de portada (prueba UVP distintas).
- Subtítulo (prueba pruebas de valor distintas).
- Texto del CTA (prueba encuadres distintos de urgencia o beneficio).

Cambia UNA sola variable por test.

#### Método 2: entrevistas con prospectos (de 5 a 10 conversaciones)

Enseña a los prospectos tu declaración de posicionamiento y tus mensajes. Pregunta:

| Pregunta | Qué revela |
|----------|----------------|
| "Con tus palabras, ¿qué hace este producto?" | Si tu posicionamiento se entiende |
| "¿Para quién crees que es?" | Si tu público objetivo se lee bien |
| "¿Qué te haría querer saber más?" | Qué conecta |
| "¿Qué te parece poco claro o poco creíble?" | Dónde fallan los mensajes |
| "¿Cómo se lo describirías a un compañero?" | El lenguaje natural para hablar de tu producto |

Apunta las frases exactas que usan los prospectos, con quién las dijo (rol y empresa). Serán tu futuro copy de anuncios y de web. Si guardas transcripciones o notas, enmascara nombres, emails y teléfonos de personas antes de guardarlas (regla `.claude/rules/pii-redaction.md`).

#### Método 3: test de copy en anuncios

Lanza campañas con poco presupuesto (de 50 a 200 €) en LinkedIn o Google con ángulos de mensaje distintos. Mide la tasa de clic como indicador de cuánto conecta el mensaje.

**Montaje:**
- De 3 a 5 variantes de anuncio, cada una con un titular o ángulo de valor distinto.
- La misma segmentación de público en todas.
- Déjalas de 3 a 5 días o hasta que cada variante tenga más de 1.000 impresiones.

#### Método 4: encuestas en redes sociales

Publica contenido relacionado con el posicionamiento en LinkedIn o X. Mira qué forma de plantear el problema, qué frase de beneficio o qué etiqueta de categoría consigue más interacción. Poco esfuerzo, solo da una dirección.

#### Método 5: bucle de feedback en llamadas de venta

Usa aperturas de pitch distintas en 10 a 20 llamadas de venta. Apunta qué versión consigue más "cuéntame más" y qué objeciones salen con cada variante.

### Cómo evaluar los resultados

Crea una matriz de puntuación:

| Mensaje o ángulo | Claridad (1-5) | Conexión (1-5) | Diferenciación (1-5) | Credibilidad (1-5) | Total |
|---------------|---------------|-----------------|----------------------|--------------------|----|
| [Variante A] | | | | | |
| [Variante B] | | | | | |
| [Variante C] | | | | | |

**Qué significa cada criterio:**
- **Claridad:** ¿los prospectos entienden enseguida qué haces?
- **Conexión:** ¿dicen "ese es justo mi problema" o "eso lo necesito"?
- **Diferenciación:** ¿te ven distinto de las alternativas?
- **Credibilidad:** ¿se fían de lo que afirmas o les suena a humo?

Cada puntuación se apoya en una cita textual con hablante o en un dato del test. Si no hay ninguno, la puntuación baja de confianza y se marca como `[INFERIDO]`.

### Bucle de iteración

Con los resultados: (1) identifica el ángulo de posicionamiento ganador, (2) actualiza `MMAA-06-declaracion-posicionamiento.md` y `MMAA-06-casa-mensajes.md` con el lenguaje validado, (3) apunta las frases exactas que usaron los prospectos (oro para el copy), (4) señala los segmentos donde los mensajes no funcionaron para hacer variantes por persona.

Guarda los resultados de los tests, el feedback en bruto (ya enmascarado) y la puntuación actualizada en `outputs/gtm/MMAA-06-resultados-test-mensajes.md`.

---

## Resumen

| Tarea | Archivo | Entregable clave |
|------|------------|-----------------|
| 1. Posicionamiento inicial | `MMAA-06-declaracion-posicionamiento.md` | Declaración de posicionamiento con el marco de April Dunford adaptado |
| 2. UVP y USP diferenciadas | `MMAA-06-uvp-usp.md` | UVP, USP y matriz de diferenciación competitiva |
| 3. Plantilla de mensajes v01 | `MMAA-06-casa-mensajes.md` | Casa de mensajes: pitches, pilares, taglines, boilerplate |
| 4. Identidad visual mínima viable | `MMAA-06-identidad-visual.md` | Brief de identidad visual: colores, tipografía, dirección del logo |
| 5. Prueba de mensajes y posicionamiento | `MMAA-06-resultados-test-mensajes.md` | Plan de test, resultados y cambios validados |

### Lo que tienes ahora

Al terminar esta fase tienes un sistema de posicionamiento y mensajes apoyado en la realidad competitiva y en evidencia de clientes. Todo lo que venga después (web, presentación, emails de venta, contenido, anuncios) sale de esta base. Cuando alguien pregunte "¿a qué os dedicáis?" o "¿por qué me debería importar?", todo el equipo dará la misma respuesta.

### Qué viene después

**Fase 7: preparar los activos de lanzamiento** (`/preparing-launch-assets`). Coge tu posicionamiento y tus mensajes y los convierte en activos tangibles: web, demo, kit de prensa, presentación y nota de prensa. La casa de mensajes de la tarea 3 pasa a ser la fuente de verdad de todo el copy del lanzamiento.

---

## Para profundizar

- **April Dunford, *Obviously Awesome*:** la guía de referencia de posicionamiento para empresas tecnológicas. El marco de la tarea 1 está adaptado de su metodología.
- **Maja Voje, *Go-To-Market Strategist*:** el capítulo 6 trata el posicionamiento y los mensajes tempranos dentro del recorrido GTM completo.
- **Peep Laja (Wynter):** metodología práctica para probar mensajes B2B (el método 2 de la tarea 5 se inspira en ella).
- **Donald Miller, *StoryBrand*:** simplifica los mensajes poniendo al cliente como protagonista. Útil si lo que sale de la tarea 3 queda demasiado centrado en el producto.
- **Diseño de categoría (category design):** útil si el paso 5 (categoría de mercado) apunta a crear una categoría nueva.

---

## Al terminar

1. **Guardado.** Cada tarea se guarda en `outputs/gtm/MMAA-06-<tema>.md` (mes y año de hoy, por ejemplo `1126-06-casa-mensajes.md`), con los nombres de la tabla de resumen. Si el trabajo es para un cliente o proyecto, va en `active-projects/<proyecto>/outputs/gtm/` y no se mezcla con otros clientes.
2. **Archivos actuales.** El posicionamiento y los mensajes actuales viven en `context/positioning/` y `context/messaging/`, y la identidad visual en `context/brand/`. Cuando una tarea quede validada, propón el cambio en esos archivos (enseñando qué cambia) en vez de crear otro, y espera confirmación antes de tocarlos.
3. **Evidencia.** Cada afirmación del posicionamiento, cada USP y cada prueba de los pilares lleva su fuente. Las cifras propias salen solo de `context/docs/pruebas-y-casos.md`. Las frases de prospectos van textuales, con rol y empresa del hablante, y con los datos personales enmascarados. Lo supuesto va marcado como `[INFERIDO]`.
4. **Texto publicable.** Los pitches, taglines, boilerplate y variantes de anuncio son texto público: repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`) antes de entregarlos.
5. **Siguiente paso.** Sugiere la fase 7, `/preparing-launch-assets`. Si quieres afinar más el posicionamiento con opciones comparadas, `/positioning`; para la biblioteca completa de mensajes, `/messaging`.
