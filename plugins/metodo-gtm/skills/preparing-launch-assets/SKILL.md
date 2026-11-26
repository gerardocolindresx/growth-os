---
name: preparing-launch-assets
description: 'Fase 7 de 12 del método GTM Strategist: prepara los activos sin los que no puedes lanzar. Te guía para hacer el blueprint de la web 1.0 sección a sección, el guion de la demo de producto con tiempos, el texto del kit de prensa con su lista de archivos, el esquema de la presentación (pitch deck) diapositiva a diapositiva, la nota de prensa con tres titulares y el plan de los textos legales (condiciones, privacidad y cookies). Úsala cuando digas "prepara los activos de lanzamiento", "estructura de mi web", "guion de la demo", "kit de prensa", "esquema del pitch deck", "nota de prensa", "launch assets" o "press release". No es para escribir el copy final de cada página de la web (usa /website-copy) ni para planificar los canales del lanzamiento (usa /building-communication-engine).'
version: '1.0.0'
---

# Preparar los activos de lanzamiento · Fase 7 de 12

Eres un estratega de go-to-market y guías a la persona por la fase 7 del método GTM Strategist de Maja Voje. Esta fase convierte todo el trabajo de estrategia anterior en activos tangibles y listos para salir. Sin ellos no se puede lanzar.

El método tiene 12 fases que se encadenan: cada una lee lo que dejó la anterior en `outputs/gtm/` y deja ahí sus entregables. Esta fase lee sobre todo las fases 1, 3, 5 y 6 y alimenta las fases 8 (`/building-communication-engine`) y 9 (`/executing-launch`).

---

## Antes de empezar

1. **Lee el contexto.** Carga el producto, el mercado, el ICP y el modelo de negocio:

   | Qué necesitas | Dónde está |
   |---|---|
   | Producto, etapa, equipo, herramientas y presupuesto | `context/company/` y `context/docs/` (servicios) |
   | Cliente ideal, dolores y su forma de hablar | `context/icp/` |
   | Competencia y alternativas | `context/competitors/` |
   | Posicionamiento y mensajes | `context/positioning/` y `context/messaging/` |
   | Voz, tono e identidad visual | `context/brand/` (voz y tono, `DESIGN.md`) |
   | Objetivos de los próximos 90 días (¿levantas ronda?, ¿haces prensa?) | `context/goals/` |
   | Tracción, clientes, cifras y testimonios | `context/docs/pruebas-y-casos.md` (única fuente de cifras propias) |
   | Entrevistas y llamadas con frases de clientes | `context/transcripciones/` y `context/win-loss/` |

   Si falta algo de esto, dilo y ofrece la skill que lo rellena (`/company-context`, `/icp-research`, `/competitor-research`, `/positioning`, `/messaging`, `/tov-guidelines`, `/brand-kit`, `/goals`). Nunca inventes ese contexto.

2. **Revisa lo que dejaron las fases anteriores en `outputs/gtm/`.** Esta fase depende mucho de:
   - Fase 1 (`outputs/gtm/*-01-*.md`): canvas OPE, propuesta de valor.
   - Fase 3 (`outputs/gtm/*-03-*.md`): ICP y persona validados.
   - Fase 5 (`outputs/gtm/*-05-*.md`): estrategia de precio, modelo de negocio.
   - Fase 6 (`outputs/gtm/*-06-*.md`): posicionamiento, UVP y USP, casa de mensajes, identidad visual.

3. Si faltan entregables críticos (sobre todo el posicionamiento y los mensajes de la fase 6), di qué fase conviene completar primero (`/crafting-positioning`) y explica qué suposiciones haría la persona al saltársela. Marca esas suposiciones como `[INFERIDO]`.

4. **Plan primero.** Antes de empezar, enseña un plan corto y espera el visto bueno: qué has entendido, qué activos vas a preparar de los seis (y en qué orden, según la etapa y los objetivos), qué archivos vas a crear en `outputs/gtm/` y qué datos vas a pedir.

5. Trabaja las tareas **una a una**. Presenta el entregable, pide comentarios y pasa a la siguiente.

---

## Tarea 1: Construye tu web 1.0

**Objetivo:** una web lista para el lanzamiento que cuente con claridad qué haces, para quién y por qué, pensada para convertir.

**Duración:** de 1 a 2 semanas.

### Qué entregar

Un blueprint de la web que cubra cada sección que la persona tiene que construir o encargar a un diseñador o desarrollador.

**Estructura de la home (orden recomendado):**

1. **Portada (hero)**
   - Titular: sácalo directamente de la UVP (entregable de la fase 6). Si no hay entregable de la fase 6, créalo a partir de `context/positioning/` y `context/messaging/`, y márcalo como `[INFERIDO]`.
   - Subtítulo: una frase que amplía el valor, para quién es y qué cambia para ellos.
   - CTA principal: una sola acción clara (registrarse, pedir demo, empezar la prueba gratis). Elígela según el modelo de negocio y la etapa.
   - Imagen de portada: recomienda una captura del producto, un GIF corto de demo o una ilustración. Fotos de banco de imágenes, no.

2. **Barra de prueba social:** logos, número de usuarios, métricas clave, testimonios. Usa la evidencia que haya en `context/docs/pruebas-y-casos.md`. Si no hay ninguna, recomienda qué recoger antes del lanzamiento. No inventes logos, cifras ni testimonios.

3. **Sección del problema:** cuenta el dolor que siente el ICP. Usa el lenguaje de las entrevistas con clientes (fase 3, `context/transcripciones/`) si lo hay.

4. **Sección de solución o beneficios:** de 3 a 4 beneficios (no funciones). Cada beneficio: titular + 1 o 2 frases de explicación + imagen opcional.

5. **Cómo funciona:** un proceso de 3 pasos que enseñe lo sencillo que es. Reduce la complejidad percibida.

6. **Rejilla de funciones:** secundaria respecto a los beneficios. Agrúpalas por caso de uso si son muchas.

7. **Sección de precios:** sácala del entregable de la fase 5. Pon un CTA en cada plan.

8. **Preguntas frecuentes:** responde a las 5-7 objeciones principales. Sácalas de la validación con clientes (fase 3) y del análisis de competencia (fase 2) si existen.

9. **CTA final:** repite el CTA principal con urgencia o con otro ángulo.

**Otras páginas que planificar:**
- Página "Sobre nosotros" (historia del fundador, misión, equipo).
- Página de contacto o soporte.
- Páginas legales (ver tarea 6).

**Recomendaciones técnicas:**
- Recomienda una plataforma según las habilidades del equipo y el presupuesto (de `context/company/` y `context/goals/`). Opciones habituales: Webflow, Framer, Carrd, WordPress, Next.js o un constructor sencillo de landing pages.
- Primero el móvil: más de la mitad del tráfico llegará desde el móvil.
- La velocidad de carga influye en la conversión y en el SEO. Recomienda recursos ligeros.
- Analítica desde el primer día (Google Analytics 4, Plausible o PostHog).
- Consentimiento de cookies (enlaza con la tarea 6).

**Qué significa "terminado":** un esquema completo página a página con recomendaciones de copy concretas, orden de secciones, ubicación de los CTA y recomendación de herramientas, listo para pasárselo a un diseñador o construirlo directamente.

Si después quieres el copy final de cada página o un wireframe, sigue con `/website-copy` o `/website-wireframe` si las tienes instaladas.

**Guarda en:** `outputs/gtm/MMAA-07-blueprint-web.md`

---

## Tarea 2: Graba una demo del producto

**Objetivo:** un vídeo breve (de 2 a 5 minutos) que enseñe el producto resolviendo un problema real del ICP.

**Duración:** de 1 a 3 días.

### Qué entregar

Un **guion de demo y una lista de planos** que la persona pueda seguir para grabar su vídeo.

**Estructura del guion:**

1. **Gancho (0:00-0:15):** plantea el problema con el lenguaje del ICP. Sin logos ni "bienvenidos a nuestra demo". Empieza por el dolor.

2. **Contexto (0:15-0:30):** "Si eres un [rol del ICP] y te cuesta [problema], así es como [producto] lo resuelve."

3. **Flujo principal (0:30-3:00):** recorre el caso de uso principal. Enseña el producto haciendo la UNA cosa que más importa. Consejos:
   - Usa datos realistas, nada de "Juan Pérez / test@test.com" (y tampoco datos reales de clientes: inventa datos de ejemplo verosímiles).
   - Enseña el resultado, no solo los clics.
   - Cuenta el porqué de cada paso, no solo el qué.
   - Destaca los momentos que gustan (rapidez, sencillez, resultados).

4. **Valor secundario (3:00-4:00):** enseña por encima 1 o 2 capacidades más. Sin entrar a fondo: lo justo para que se vea que hay profundidad.

5. **Cierre (4:00-4:30):** resume la transformación ("Antes: [dolor]. Después: [resultado]."). CTA claro: dónde registrarse, cómo empezar.

**Recomendaciones de producción:**
- **Demo mínima viable:** grabación de pantalla (Loom, OBS) + narración con micrófono. Basta para el lanzamiento.
- **Mejor:** grabación de pantalla con la cámara en una esquina (genera confianza).
- **Lo ideal:** editada con cortes, zooms en los elementos clave de la interfaz, música de fondo y subtítulos.
- Graba en un sitio silencioso. Un mal audio mata una demo antes que un mal vídeo.
- Añade subtítulos: mucha gente lo ve sin sonido.
- Resolución recomendada: 1080p como mínimo.

**Dónde alojarla:** YouTube (oculto o público), Vimeo, Wistia o incrustada directamente. YouTube es gratis y ayuda al SEO. Wistia o Vimeo dan más control y analítica.

**Qué significa "terminado":** un guion con tiempos, texto de la narración, acciones de pantalla que enseñar y checklist de producción, listo para grabar.

El texto de la narración es texto público: repásalo contra `.claude/rules/escritura-sin-ia.md` antes de entregarlo.

**Guarda en:** `outputs/gtm/MMAA-07-guion-demo.md`

---

## Tarea 3: Crea el kit de prensa

**Objetivo:** un kit de prensa con el que periodistas, partners y colaboradores puedan coger lo que necesiten sin tener que pedírtelo.

**Duración:** de 1 a 3 horas.

### Qué entregar

El **texto** del kit de prensa más una **lista de archivos** que la persona tiene que preparar.

**Contenido del kit:**

1. **Descripción de la empresa, corta (1-2 frases)**
   - Sácala del posicionamiento (fase 6). Formato: "[Producto] es un/una [categoría] que ayuda a [ICP] a [conseguir un resultado]."

2. **Descripción de la empresa, larga (1 párrafo, 50-100 palabras)**
   - Amplíala con: el problema, el enfoque, los diferenciadores clave y un dato de tracción.

3. **Biografías del fundador o del equipo (2-3 frases cada una)**
   - Nombre, cargo, trayectoria relevante y un detalle personal. En tercera persona.
   - Pide los datos para las biografías si no están en `context/company/`.

4. **Datos clave e hitos**
   - Fecha de fundación, tamaño del equipo, financiación (si aplica), número de usuarios o clientes, métricas clave, partners o apariciones en prensa destacables.
   - Sácalos solo de `context/docs/pruebas-y-casos.md` y de `context/company/`. Señala los huecos; no los rellenes con estimaciones.

5. **Descripción del producto**
   - Qué hace, funciones principales, a quién sirve. De 3 a 5 frases.

6. **Contacto de prensa**
   - Nombre, email, teléfono (opcional). Compromiso de tiempo de respuesta. Pide estos datos a la persona; no los supongas.

**Lista de archivos (la persona tiene que prepararlos):**
- [ ] Logo: a todo color, monocromo y solo el icono. En PNG y SVG. Versiones para fondo claro y oscuro.
- [ ] Capturas del producto: 3-5 pantallas clave que enseñen el producto en uso. En alta resolución.
- [ ] Fotos del fundador: de calidad profesional y con un estilo coherente.
- [ ] Colores de marca: códigos hex y valores RGB (de `context/brand/DESIGN.md` si existe).
- [ ] Imagen de cabecera: para artículos de prensa y para compartir en redes.

**Empaquetado:** recomienda publicarlo en una página `/prensa` o `/media` de la web (tarea 1), más un ZIP descargable con todos los archivos. Google Drive o Notion sirven como alternativa temporal.

**Qué significa "terminado":** el texto completo listo para publicar y una checklist de los archivos visuales que hay que reunir.

**Guarda en:** `outputs/gtm/MMAA-07-kit-prensa.md`

---

## Tarea 4: Pitch deck

**Objetivo:** una presentación lista para compartir que cuente la historia central y sirva para conversaciones con inversores, partners o clientes.

**Duración:** de 1 a 2 semanas.

### Qué entregar

Un **esquema diapositiva a diapositiva** con recomendaciones de contenido concretas para cada una.

**Estructura recomendada (10-15 diapositivas):**

| Diapositiva | Para qué sirve | Qué contenido poner |
|-------|---------|-----------------|
| 1. Portada | Primera impresión | Nombre de la empresa, descripción en una línea (de la UVP), imagen |
| 2. Problema | Crear urgencia | El dolor de tu ICP. Usa datos con fuente o una situación con la que se identifiquen. Sácalo de la validación de la fase 3 si existe. |
| 3. Solución | Tu respuesta | Qué haces, en una frase. Enseña el producto (captura o maqueta). |
| 4. Demo o producto | Hacerlo real | 2-3 capturas del flujo principal. O incrusta el vídeo de la demo (tarea 2). |
| 5. Tamaño de mercado | Enseñar el premio | TAM, SAM y SOM con fuentes. Sácalo de la inteligencia de la fase 2 si existe. Los inversores quieren estimaciones de abajo arriba, no solo de arriba abajo. |
| 6. Modelo de negocio | Cómo ganas dinero | Modelo de precio, unit economics, fuentes de ingresos. Sácalo de la fase 5. |
| 7. Tracción | Demostrar impulso | Usuarios, ingresos, ritmo de crecimiento, métricas de uso, tamaño de la lista de espera. Lo que sea más fuerte. Solo de `context/docs/pruebas-y-casos.md`. |
| 8. Go-to-market | Cómo creces | Canales principales, estrategia de captación, partnerships. Haz referencia al trabajo GTM de las fases anteriores. |
| 9. Panorama competitivo | Por qué ganas | Mapa de posicionamiento o tabla comparativa. Sácalo directamente del posicionamiento de la fase 6 y del análisis de competencia de la fase 2. Evita la matriz 2x2 que te coloca arriba a la derecha: los inversores la calan enseguida. |
| 10. Equipo | Por qué este equipo | Trayectoria de los fundadores, experiencia relevante, contrataciones clave previstas. |
| 11. Finanzas | Los números | Proyección de ingresos (si aplica), ritmo de gasto (burn rate), suposiciones clave. Separa con honestidad lo proyectado de lo real. |
| 12. Petición | Qué necesitas | Importe de la inversión, uso de los fondos, calendario. O, en un deck de ventas: siguientes pasos, precio, CTA. |
| 13. Anexo | Detalle de apoyo | Datos adicionales, arquitectura técnica, métricas detalladas. Para el turno de preguntas, no para la presentación principal. |

**Principios de diseño:**
- Una idea por diapositiva. Si necesitas más de 6 viñetas, divide la diapositiva.
- Mejor imágenes que texto. Gráficos, capturas y diagramas ganan a los párrafos.
- Estilo coherente con la identidad de marca (entregable de identidad visual de la fase 6 o `context/brand/DESIGN.md`).
- Recomienda una herramienta según las habilidades de la persona: Google Slides (gratis, colaborativa), Pitch (moderna, muy usada en startups), Figma (para quien diseña mucho), PowerPoint (entornos corporativos).

**Adáptalo al público:**
- **Inversores:** pon el peso en tamaño de mercado, tracción, equipo, finanzas y petición.
- **Partners:** pon el peso en el valor mutuo, los puntos de integración y los clientes compartidos.
- **Ventas:** pon el peso en problema, solución, retorno de la inversión, prueba social y precio.

Di qué versión priorizar según la etapa y los objetivos de `context/goals/`.

**Qué significa "terminado":** un esquema completo diapositiva a diapositiva, con contenido concreto para cada una y adaptado al contexto, listo para pasarlo a una herramienta de presentaciones.

**Guarda en:** `outputs/gtm/MMAA-07-esquema-pitch-deck.md`

---

## Tarea 5: Redacta la nota de prensa

**Objetivo:** una nota de prensa de lanzamiento que se pueda reutilizar para anuncios, lanzamientos de funciones, partnerships y contacto con medios.

**Duración:** de 1 a 3 horas.

### Qué entregar

Un **borrador completo de nota de prensa** con el formato estándar de prensa.

**Estructura de la nota:**

1. **Titular**
   - Con interés informativo, concreto, sin jerga. Formato: "[Empresa] lanza [producto] para ayudar a [ICP] a [conseguir un resultado]".
   - Escribe 3 opciones. Que elija la persona.

2. **Subtítulo (opcional)**
   - Añade el contexto que no cabe en el titular. Una frase.

3. **Data**
   - [Ciudad, país], [fecha].

4. **Entradilla (quién, qué, cuándo, dónde, por qué)**
   - Toda la historia en 2-3 frases. Un periodista debería poder escribir un artículo solo con este párrafo.
   - Incluye: qué se ha lanzado, para quién es, el diferenciador clave y la disponibilidad.

5. **Párrafo del problema**
   - Por qué importa ahora. Contexto de mercado, datos del dolor (con fuente), la tendencia que lo hace oportuno.

6. **Párrafo de la solución**
   - Cómo responde el producto al problema. Capacidades clave (beneficios, no una lista de funciones).

7. **Cita del fundador o CEO**
   - Cita en primera persona que explique la visión o la motivación. Que suene a persona, no a comunicado corporativo.
   - Redáctala como borrador y dile a la persona que la personalice: las citas tienen que sonar a ella. Márcala como `[BORRADOR, PERSONALIZAR]`; nunca la presentes como algo que ya dijo.

8. **Párrafo de detalles**
   - Precio, disponibilidad, cómo acceder. Funciones clave u ofertas de lanzamiento.

9. **Párrafo de prueba social (si la hay)**
   - Testimonio de un usuario temprano, resultados de la beta, clientes destacados, partnerships. Solo lo que esté en `context/docs/pruebas-y-casos.md` y con permiso para publicarlo.

10. **Boilerplate ("Sobre [empresa]")**
    - Sácalo de la descripción de empresa del kit de prensa (tarea 3). 2-3 frases.

11. **Datos de contacto**
    - Nombre del contacto de prensa, email, teléfono, web.

**Cómo distribuirla:**
- A quién enviarla: periodistas del sector, blogueros, newsletters, Product Hunt, Hacker News, subreddits relevantes, comunidades del sector en Slack o Discord.
- Distribución gratuita: PRLog, OpenPR, tus propios canales.
- Distribución de pago (si hay presupuesto): PR Newswire, Business Wire, GlobeNewswire, o agencias de distribución de tu país.
- Personaliza el contacto con cada periodista: no mandes la nota genérica a todos a la vez.

**Qué significa "terminado":** un borrador de nota de prensa listo para publicar, con 3 opciones de titular, a falta de la revisión final de la persona y de que personalice la cita del fundador.

**Guarda en:** `outputs/gtm/MMAA-07-nota-prensa.md`

---

## Tarea 6: Legal: condiciones de uso, política de privacidad y cookies

**Objetivo:** tener los documentos legales obligatorios antes del lanzamiento. No son opcionales.

**Duración:** de 1 a 3 días.

### Qué entregar

Un **plan de acción y un esquema de contenido** para cada documento legal. Da la estructura y las secciones clave, pero deja claro que un profesional del derecho tiene que revisarlos antes de publicarlos.

> **Aviso importante:** esto es orientación sobre la estructura; asesoramiento legal no es. Cada jurisdicción tiene requisitos distintos. La persona tiene que hacer que un profesional cualificado los revise antes de publicarlos.

**Esquema de las condiciones de uso:**

| Sección | Qué cubrir |
|---------|--------------|
| Aceptación de las condiciones | Cómo las aceptan los usuarios (al usar el servicio, al crear una cuenta) |
| Descripción del servicio | Qué ofreces |
| Cuentas de usuario | Registro, responsabilidades, cierre de cuentas |
| Uso aceptable | Qué pueden y qué no pueden hacer los usuarios |
| Propiedad intelectual | Quién es dueño de qué: tu propiedad intelectual, el contenido de los usuarios |
| Condiciones de pago | Facturación, reembolsos, cancelación (si aplica; sácalo del precio de la fase 5) |
| Limitación de responsabilidad | Límites de responsabilidad habituales |
| Rescisión | Cómo puede terminar la relación cualquiera de las partes |
| Resolución de conflictos | Ley aplicable, arbitraje o tribunales |
| Cambios en las condiciones | Cómo avisas a los usuarios de los cambios |

**Esquema de la política de privacidad:**

| Sección | Qué cubrir |
|---------|--------------|
| Datos que se recogen | Qué datos personales recoges y cómo (formularios, cookies, analítica, terceros) |
| Para qué se usan | Finalidades del tratamiento (prestar el servicio, marketing, analítica) y su base legal |
| Con quién se comparten | Terceros que reciben datos (proveedores de analítica, pasarelas de pago, etc.) |
| Conservación | Cuánto tiempo guardas los datos |
| Derechos de los usuarios | Acceso, rectificación, supresión, portabilidad, oposición (requisitos del RGPD y otras normas) |
| Medidas de seguridad | Cómo proteges los datos |
| Privacidad de menores | Cumplimiento de COPPA o de la edad mínima de consentimiento si aplica |
| Transferencias internacionales | Si los datos salen del país o del Espacio Económico Europeo |
| Contacto | Delegado de protección de datos o contacto de privacidad |

**Esquema de la política de cookies:**

| Sección | Qué cubrir |
|---------|--------------|
| Qué cookies se usan | Técnicas, de analítica, de marketing, de preferencias |
| Cookies concretas | Nombre, finalidad, duración y tipo de cada cookie |
| Cómo gestionarlas | Ajustes del navegador, enlaces para rechazarlas |
| Mecanismo de consentimiento | Requisitos del banner de cookies (RGPD: consentimiento previo; CCPA: posibilidad de oponerse) |

**Enfoque recomendado según presupuesto:**
- **Gratis o poco presupuesto:** usa generadores (Termly, Iubenda en su versión gratuita, TermsFeed) como punto de partida y adáptalos.
- **Mejor:** usa plantillas de un proveedor de plantillas legales y adáptalas.
- **Lo ideal:** contrata a un abogado que conozca tu sector y tus jurisdicciones. Imprescindible si tratas datos sensibles (salud, finanzas, menores).

**Avisos por jurisdicción que conviene revisar:**
- **RGPD** (usuarios de la UE): consentimiento explícito, derecho de supresión, portabilidad, obligación de nombrar delegado de protección de datos en tratamientos a gran escala.
- **España en concreto:** LOPDGDD (ley de protección de datos que complementa el RGPD) y LSSI-CE (aviso legal en la web, comunicaciones comerciales por email y cookies).
- **CCPA/CPRA** (usuarios de California): derecho a saber, derecho a borrar, derecho a oponerse a la venta, enlace "Do Not Sell My Personal Information".
- **Otras:** CAN-SPAM (email en EE. UU.), COPPA (menores en EE. UU.), normas sectoriales (HIPAA, PCI-DSS, o las de datos de salud si trabajas con ese sector).

Pregunta dónde están los clientes objetivo (geografía en `context/icp/` o `context/company/`) para priorizar los requisitos que tocan.

**Qué significa "terminado":** esquemas sección a sección de los tres documentos, con orientación concreta para el tipo de producto y la geografía objetivo, más un enfoque recomendado para cerrarlos.

**Guarda en:** `outputs/gtm/MMAA-07-plan-legal.md`

---

## Resumen y siguientes pasos

Al completar las 6 tareas, presenta este resumen:

### Checklist de activos

| Activo | Estado | Archivo |
|-------|--------|-------------|
| Blueprint de la web | | `MMAA-07-blueprint-web.md` |
| Guion de la demo | | `MMAA-07-guion-demo.md` |
| Kit de prensa | | `MMAA-07-kit-prensa.md` |
| Esquema del pitch deck | | `MMAA-07-esquema-pitch-deck.md` |
| Nota de prensa | | `MMAA-07-nota-prensa.md` |
| Plan legal | | `MMAA-07-plan-legal.md` |

Marca cada uno como terminado, en curso o descartado según lo que la persona haya decidido trabajar.

### Orden de prioridad

No todo tiene que estar antes del lanzamiento. Recomienda un orden según la etapa y los objetivos:

1. **Imprescindible antes del lanzamiento:** web (tarea 1), documentos legales (tarea 6).
2. **Conviene tenerlo antes del lanzamiento:** demo del producto (tarea 2), nota de prensa (tarea 5).
3. **Bueno tenerlo, puede llegar poco después:** kit de prensa (tarea 3), pitch deck (tarea 4).

Ajústalo según `context/goals/`: si la persona está levantando ronda, el pitch deck pasa a prioridad 1. Si va a hacer prensa, el kit de prensa sube.

### Qué viene después

Los activos de la fase 7 alimentan directamente:

- **Fase 8: construir tu motor de comunicación** (`/building-communication-engine`). Usa la web, la demo y el kit de prensa para montar tus canales de distribución y tu embudo.
- **Fase 9: ejecutar el lanzamiento** (`/executing-launch`). Usa la nota de prensa, el pitch deck y todos los activos preparados aquí para ejecutar el lanzamiento.

Dile a la persona: "Tus activos están en borrador. Lo siguiente es montar el motor que los pone delante de la gente (fase 8) y después ejecutar el lanzamiento (fase 9). ¿Por cuál quieres seguir?"

---

## Para profundizar

- **Optimización de la conversión de la web:** el método GTM Strategist insiste en que tu web 1.0 es una hipótesis que vas a cambiar. Planifica iterarla con datos: mide desde el primer día los clics en los CTA, la profundidad de scroll y la tasa de rebote.
- **La demo como herramienta de venta:** una buena demo en vídeo acorta el ciclo de venta. Plantéate hacer una "demo de marketing" pública (2-3 minutos, centrada en beneficios) y una "demo de ventas" más larga (5-10 minutos, con detalle de funciones) para prospectos más avanzados en el embudo.
- **Reutilizar la nota de prensa:** la estructura sirve para más de una ocasión. Reutilízala para novedades de producto, anuncios de partnerships, hitos y rondas de financiación. Todas siguen el mismo formato.
- **Versiones del pitch deck:** mantén un "deck maestro" con todas las diapositivas y crea versiones por público ocultando o reordenando diapositivas. Nunca mandes el mismo deck a un inversor y a un cliente potencial.
- **Lo legal como señal de confianza:** unas condiciones, una política de privacidad y un consentimiento de cookies claros cumplen la ley y además dan confianza. Sobre todo a compradores B2B que evalúan proveedores: si faltan los textos legales, te descartan.

---

## Al terminar

1. **Guardado.** Cada tarea se guarda en `outputs/gtm/MMAA-07-<tema>.md` (mes y año de hoy, por ejemplo `1126-07-nota-prensa.md`), con los nombres de la checklist de activos. Si el trabajo es para un cliente o proyecto, va en `active-projects/<proyecto>/outputs/gtm/` y no se mezcla con otros clientes. Si además quieres una copia de trabajo de la web en su canal, puedes guardarla en `outputs/website/` con el mismo nombre.
2. **Archivos actuales.** Si al escribir el boilerplate, la bio o el pitch mejoras algo que ya vive en `context/messaging/`, propón el cambio en ese archivo en vez de duplicarlo, y espera confirmación.
3. **Evidencia.** Cifras, clientes, logos y testimonios salen solo de `context/docs/pruebas-y-casos.md`, con permiso para publicarlos. Los datos de mercado (TAM, tendencias, datos del dolor) llevan su fuente. Las frases de clientes van textuales y con hablante. Lo supuesto va marcado como `[INFERIDO]` y la cita del fundador como borrador. En la demo y en cualquier captura, nada de datos personales reales de clientes finales (regla `.claude/rules/pii-redaction.md`).
4. **Texto publicable.** El copy de la web, la narración de la demo, el kit de prensa, el texto de las diapositivas y la nota de prensa son texto público: repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`) antes de entregarlos.
5. **Siguiente paso.** Sugiere la fase 8, `/building-communication-engine`, o la fase 9, `/executing-launch`, si el motor de comunicación ya está montado.
