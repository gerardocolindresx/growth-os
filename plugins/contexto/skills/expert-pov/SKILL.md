---
name: expert-pov
description: 'Saca el punto de vista de un fundador o experto: lo que cree de su mercado que otros no creen, las opiniones polémicas que defendería, las historias que hay detrás y su criterio. Genera las preguntas de la entrevista, trabaja con respuestas escritas, una llamada en directo o contenido ya publicado, y termina con candidatas a One Big Idea puntuadas y ordenadas para liderazgo de opinión y posicionamiento. Úsala cuando digas "saca mi punto de vista", "cuál es mi idea grande", "qué me diferencia como experto", "mis opiniones a contracorriente", "preguntas para entrevistar al fundador", "base para thought leadership", "expert POV", "one big idea" o "founder POV". Alimenta /positioning y /tov-guidelines. No es para escribir posts o artículos, ni para las reglas de voz (usa /tov-guidelines).'
version: '1.0.0'
---

# Punto de vista del experto

La autoridad sale de tener un punto de vista propio, y la experiencia sola no basta para eso. Esta skill saca a la luz lo que el fundador (u otro experto) cree de verdad, incluidas las ideas que van contra lo que dice el mercado, y las convierte en un conjunto pequeño de ideas que puede hacer suyas durante años.

## Antes de empezar

- Lee estos archivos si existen:
  - `context/company/`: el sector o la categoría, y quién es el fundador o experto.
  - `context/competitors/`: para saber lo que el mercado ya dice y descartar lo repetido.
  - `context/icp/`: para puntuar si cada idea le importa al cliente ideal.
  - `context/transcripciones/`: entrevistas, podcasts o llamadas donde el experto ya habla de sus ideas.
  - `context/expert-pov/`: si ya hay un punto de vista escrito, esta ejecución lo revisa.
- Si faltan `context/company/` o `context/competitors/`, dilo y ofrece `/company-context` o `/competitor-research`. Puedes seguir con el nombre del experto y su sector, pero avisa de que la prueba de «distinto de la competencia» quedará débil. Nunca inventes ese contexto.
- Si trabajas para un cliente, todo lo que lees y escribes va en `active-projects/<cliente>/context/` en lugar de `context/`.
- Plan primero: antes de generar preguntas, enseña un plan corto (qué has entendido, el método de recogida que propones, qué archivo vas a crear) y espera el visto bueno.

## Cuándo usarla

- Al montar la carpeta `context/`, antes del posicionamiento, cuando la voz del fundador forma parte de cómo vende la empresa.
- Antes de arrancar un programa de liderazgo de opinión en LinkedIn, una newsletter o un podcast.
- Cuando el contenido suena igual que el de todos los demás en la categoría.

No la uses para escribir el contenido en sí, ni para fijar las reglas de voz de la marca (`/tov-guidelines`).

## Entradas

**Obligatorias:** el nombre del fundador o experto, y el sector o categoría de la empresa. En una marca personal, el experto eres tú.

**Recomendadas:** `context/company/` y `context/competitors/` (para saber lo que el mercado ya dice), y contenido existente: posts de LinkedIn, transcripciones de podcasts o entrevistas, charlas, ensayos.

**Método de recogida.** Acordad uno al principio: asíncrono (el fundador responde preguntas por escrito), en directo (una entrevista que transcribes) o minería de contenido (trabajas con lo que ya ha publicado). Se pueden mezclar.

**Rutas.** Escribe en `context/expert-pov/MMAA-expert-pov.md`.

**Herramientas.** Para la minería de contenido funciona la búsqueda web con filtro de sitio sobre su LinkedIn o su blog. Si tienes un conector de búsqueda web, úsalo; si no, pide al usuario los enlaces o textos.

## Pasos

1. **Genera las preguntas.** De 25 a 30 preguntas repartidas en seis áreas:
   - creencias de mercado (hacia dónde va la categoría)
   - opiniones a contracorriente (qué hace mal la mayoría)
   - oficio (cómo hace el trabajo y por qué de esa forma)
   - origen (por qué empezó, el momento en que lo vio claro)
   - verdades del cliente (qué entienden mal los compradores)
   - criterio (qué admira, qué se niega a hacer)

   Adáptalas al sector. *Produce:* un juego de preguntas que el fundador puede responder en unos 45 minutos.
2. **Recoge el material** con el método acordado. Para la minería de contenido, reúne al menos 10 piezas.
3. **Extrae el punto de vista.** De las respuestas o el contenido, saca:
   - **creencias**, dichas sin rodeos
   - **opiniones polémicas**, con las que una persona razonable podría no estar de acuerdo
   - **historias de origen**, con el momento concreto
   - **señales de criterio**

   Cita las palabras del propio fundador para cada una.
4. **Clasifica el arquetipo del fundador** a partir de su historia de origen, citando sus palabras:
   - **problema**: vivió el dolor
   - **insight**: vio algo que otros no veían
   - **visión**: no está de acuerdo con hacia dónde va el mercado

   El arquetipo decide qué ideas sonarán auténticas en su boca.
5. **Agrupa en temas.** Junta las creencias relacionadas. Descarta lo que cualquier competidor diría también.
6. **Redacta candidatas a One Big Idea.** De 3 a 5 ideas de una frase sobre las que el fundador podría construir un cuerpo de trabajo. Cada una nombra una creencia, la tensión que resuelve y para quién es.
7. **Puntúa cada candidata** con cuatro preguntas:
   - ¿Es distinta de la competencia?
   - ¿Es fiel al fundador?
   - ¿Le importa al ICP?
   - ¿Podría escribir 100 posts sobre ella?
8. **Desarrolla la mejor candidata** con sus creencias de apoyo, tres pruebas o historias y cinco ángulos de contenido.
9. **Revisa con el usuario.** Aprobar, iterar sobre la idea o volver a buscar más temas.

## Forma del resultado

1. Resumen: la One Big Idea recomendada en una frase, y el arquetipo.
2. Creencias, opiniones polémicas e historias de origen, cada una con su cita y su fuente.
3. Temas.
4. Tabla de candidatas con puntuaciones y una línea de razonamiento por cada una.
5. La idea ganadora desarrollada.
6. Huecos y preguntas de seguimiento.
7. El juego de preguntas, para poder reutilizarlo.

## Cómo se ve un buen resultado

- Cada creencia sale de las propias palabras del fundador, nunca de tu resumen sobre su sector.
- Al menos una opinión polémica incomodaría a un competidor.
- La idea ganadora pasa la prueba de los 100 posts sin forzarla.
- Las ideas encajan con el arquetipo. Un fundador de problema que abre con una gran visión suena falso.
- Nada de esto podría aparecer sin cambios en el blog de un competidor.

## Errores que evitar

- Escribir creencias que el fundador nunca dijo.
- Ir a contracorriente por ir. Una opinión polémica tiene que ser algo que defendería en una llamada.
- Diez ideas en lugar de una. La gracia está en centrarse.
- Temas genéricos del tipo «obsesión por el cliente» o «la IA lo está cambiando todo».

## Cadena sugerida

Paso 5: `/company-context` → `/icp-research` → `/competitor-research` → `/win-loss` → **expert-pov** → `/tov-guidelines` → `/brand-kit` → `/positioning` → `/messaging` → `/funnel-strategy` → `/goals`.

## Al terminar

- Guarda `context/expert-pov/MMAA-expert-pov.md` (o en `active-projects/<cliente>/context/expert-pov/` si es un cliente). Si ya existe en `context/expert-pov/` un archivo actual sin fecha con el punto de vista, propón el cambio en ese archivo en lugar de duplicarlo y espera confirmación.
- Evidencia: cada creencia, opinión e historia lleva una cita textual del experto con su fuente (respuesta escrita, transcripción con hablante y minuto si lo hay, o enlace a la publicación). Lo que deduzcas sin cita se marca `[INFERIDO]`. Si alguna historia incluye cifras propias, salen solo de `context/docs/pruebas-y-casos.md`; si no están ahí, pregunta. Si citas transcripciones con clientes finales, enmascara sus datos personales (`.claude/rules/pii-redaction.md`).
- Los ángulos de contenido y la frase de la One Big Idea pueden acabar publicados: repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).
- Siguiente paso: `/tov-guidelines` para la voz y `/positioning` para llevar la idea al posicionamiento.
