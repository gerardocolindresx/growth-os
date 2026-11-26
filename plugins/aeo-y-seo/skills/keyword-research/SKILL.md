---
name: keyword-research
description: 'Encuentra temas de contenido con valor sin herramientas SEO de pago, con el método de los 6 círculos: tu experiencia, los intereses de tu audiencia, tus objetivos de negocio, la demanda de búsqueda, los huecos de la competencia y la viabilidad. Puntúa cada tema con una matriz ponderada, lo coloca en el funnel y entrega una lista priorizada, un calendario para el próximo trimestre y temas que se pueden publicar en una semana. Úsala cuando digas "investigación de keywords", "sobre qué escribo", "ideas de temas", "plan de contenidos del trimestre", "huecos de contenido", "temas sin herramientas de pago", "keyword research" o "content gaps". No es para el plan de visibilidad en IA con consultas y citas (usa /aeo-strategy) ni para escribir el artículo (usa /aeo-content).'
version: '1.0.0'
---

# Investigación de keywords

Identifica oportunidades de contenido con valor buscando dónde se cruzan el interés de la audiencia, el valor para el negocio y la oportunidad de mercado, sin necesidad de herramientas SEO caras.

## Antes de empezar

Lee estos archivos de `context/`. Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/`) y no mezcles datos de otros clientes.

| Qué necesitas | Dónde está | Si falta |
|---|---|---|
| Qué haces y en qué tienes autoridad (círculo 1) | `context/company/`, `context/expert-pov/` | Haz las preguntas del círculo 1. Ofrece `/company-context` o `/expert-pov`. |
| Cliente ideal, dolores y su lenguaje (círculo 2) | `context/icp/` | Pregunta por los dolores principales. Ofrece `/icp-research`. |
| Qué problema resuelve el producto y qué temas llevan a venta (círculo 3) | `context/positioning/`, `context/messaging/`, `context/goals/` | Pregunta. Ofrece `/positioning` o `/goals`. |
| Competidores y sus blogs (círculo 5) | `context/competitors/` | Pide 5 competidores o búscalos en la web. Ofrece `/competitor-research`. |
| Casos, datos o experiencias propias | `context/docs/pruebas-y-casos.md` | Puntúa la experiencia solo con lo que el usuario confirme. |
| Capacidad de producción (círculo 6) | `context/goals/` o pregunta | Pregunta cuántas piezas al mes puede sacar el equipo. |

No inventes intereses de la audiencia ni volúmenes de búsqueda. Si no has podido comprobar la demanda de un tema, puntúala con `[ESTIMADO]`.

Plan primero: antes de investigar, enseña un plan corto (qué has entendido, palabras semilla, mercado e idioma, qué métodos gratuitos vas a usar y el archivo que vas a crear) y espera el visto bueno.

## Objetivo

Descubrir temas de contenido que estén en la intersección de seis factores: sobre qué puedes escribir con credibilidad, qué quiere tu audiencia, qué mueve el negocio, qué busca la gente, dónde flojea la competencia y qué es viable crear.

## El método de los 6 círculos

El mejor contenido está donde se solapan estos seis factores:

```
        ┌─────────────────────────────────────────┐
        │           TU EXPERIENCIA                │
        │   (temas en los que tienes autoridad)   │
        └─────────────────┬───────────────────────┘
                          │
    ┌─────────────────────┼─────────────────────┐
    │                     │                     │
    ▼                     ▼                     ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ INTERESES DE│    │ OBJETIVOS DE│    │ DEMANDA DE  │
│ LA AUDIENCIA│    │   NEGOCIO   │    │  BÚSQUEDA   │
└──────┬──────┘    └──────┬──────┘    └──────┬──────┘
       │                  │                  │
       └────────────┬─────┴─────┬────────────┘
                    │           │
              ┌─────▼─────┐ ┌───▼───────┐
              │ HUECOS DE │ │VIABILIDAD │
              │COMPETENCIA│ │DEL CONTEN.│
              └───────────┘ └───────────┘
```

### Círculo 1: tu experiencia
Temas en los que tú (o tu marca) tienes autoridad, experiencia o una perspectiva propia de verdad.

**Preguntas que hacer:**
- ¿A qué te has dedicado profesionalmente durante años?
- ¿Sobre qué te piden consejo?
- ¿Qué datos, casos o experiencias propias tienes? (solo los de `context/docs/pruebas-y-casos.md`)
- ¿Qué opiniones a contracorriente tienes y puedes defender? (mira `context/expert-pov/`)

### Círculo 2: intereses de la audiencia
Temas que tu audiencia objetivo busca activamente y con los que se implica.

**Preguntas que hacer:**
- ¿Qué preguntan en foros, comunidades y tickets de soporte?
- ¿Qué contenido comparten y comentan?
- ¿Qué problemas les quitan el sueño?
- ¿Qué aspiraciones persiguen?

### Círculo 3: objetivos de negocio
Temas alineados con lo que genera ingresos.

**Preguntas que hacer:**
- ¿Qué temas llevan a tu producto como solución?
- ¿Qué problemas resuelve tu producto?
- ¿Qué contenido atrae a compradores (y no solo a curiosos)?
- ¿Qué temas te colocan en posición para una conversación de venta?

### Círculo 4: demanda de búsqueda
Temas que la gente busca de verdad en Google.

**Preguntas que hacer:**
- ¿La gente teclea esto en Google?
- ¿Qué volumen de búsqueda hay (usa las herramientas gratuitas de abajo)?
- ¿La intención de búsqueda está clara?
- ¿Los resultados mejoran o empeoran con el tiempo?

### Círculo 5: huecos de la competencia
Temas que el contenido actual cubre mal.

**Preguntas que hacer:**
- ¿Qué les falta a los artículos que posicionan arriba?
- ¿Dónde está desactualizado o es pobre el contenido de la competencia?
- ¿Qué enfoques no se han tratado?
- ¿Qué preguntas siguen sin respuesta?

### Círculo 6: viabilidad del contenido
Temas sobre los que puedes crear contenido de calidad de forma realista.

**Preguntas que hacer:**
- ¿Tienes la experiencia o el acceso para crearlo?
- ¿Qué recursos hacen falta (tiempo, entrevistas, datos)?
- ¿Puedes hacerlo mejor que lo que ya existe?
- ¿Se puede mantener y actualizar?

## Métodos de investigación gratuitos

Configura el idioma y la región de tu mercado (por ejemplo, google.es y español) antes de empezar; los resultados cambian mucho de un país a otro.

### Autocompletado de Google
1. Escribe tu palabra semilla en Google.
2. Apunta todas las sugerencias del autocompletado.
3. Añade letras de la a a la z detrás de tu palabra para sacar más variantes.
4. Usa el guion bajo (_) para encontrar las palabras que la gente pone delante de tu palabra.

### Otras preguntas de los usuarios (People Also Ask)
1. Busca tu tema en Google.
2. Abre las cajas de «Otras preguntas de los usuarios».
3. Cada clic despliega más preguntas.
4. Convierte las preguntas en ideas de contenido.

### Minería en Reddit, Quora y comunidades
1. Busca «[tema] site:reddit.com» o «site:quora.com», y también los foros y comunidades de tu sector en tu idioma.
2. Busca las preguntas que más se repiten.
3. Apunta el lenguaje que usa la gente (no la jerga del sector).
4. Usuarios frustrados = oportunidades de contenido.

### Huecos de contenido de la competencia
1. Lista los 5 blogs principales de la competencia.
2. Repasa sus posts más populares.
3. Identifica los temas que no han cubierto.
4. Encuentra los posts desactualizados o pobres.

Si tienes un conector de búsqueda web o de rastreo de páginas, úsalo para listar sus posts; si no, la búsqueda con `site:` sirve.

### Google Search Console (si lo tienes)
1. Abre el informe de «Resultados de búsqueda».
2. Busca las consultas por las que posicionas entre los puestos 5 y 20.
3. Son oportunidades de optimización con poco esfuerzo.
4. También te dicen qué temas asocia la audiencia contigo.

### AnswerThePublic (versión gratuita)
1. Mete tu palabra semilla.
2. Obtén las preguntas ordenadas (quién, qué, cuándo, dónde, por qué, cómo).
3. Exporta y filtra por relevancia.

## Matriz de priorización

Puntúa cada idea de tema (de 1 a 5) en:

| Factor | Peso | Puntuación |
|--------|------|------------|
| Experiencia | 2x | __ |
| Interés de la audiencia | 2x | __ |
| Alineación con el negocio | 2x | __ |
| Demanda de búsqueda | 1x | __ |
| Hueco de la competencia | 1x | __ |
| Viabilidad | 1x | __ |

**Total** = (Experiencia × 2) + (Audiencia × 2) + (Negocio × 2) + Búsqueda + Competencia + Viabilidad

**Clasifica tus temas por niveles:**
- **Nivel 1** (40 o más): prioridad inmediata.
- **Nivel 2** (30-39): candidatos fuertes.
- **Nivel 3** (20-29): merece la pena considerarlos.
- **Menos de 20**: se aparcan.

Junto a cada puntuación de demanda, indica de dónde sale (autocompletado, People Also Ask, Search Console, AnswerThePublic) o márcala `[ESTIMADO]`.

## Del contenido al funnel

Coloca los temas en el recorrido del comprador:

| Etapa del funnel | Para qué sirve el contenido | Tipos de tema |
|--------------|-----------------|-------------|
| **Descubrimiento** | Atraer audiencia nueva | Cómo hacer, qué es, tendencias, problemas |
| **Consideración** | Explicar las soluciones | Comparativas, buenas prácticas, guías |
| **Decisión** | Convertir en clientes | Casos de éxito, demos, comparativas con competidores |
| **Retención** | Que los clientes tengan éxito | Trucos avanzados, novedades, comunidad |

## Al terminar

Guarda en `outputs/seo-aeo/MMAA-keyword-research.md` (ej. `1126-keyword-research.md`). Si ya existe un archivo actual sin fecha con los temas priorizados (por ejemplo, en `outputs/content/strategy/`), propón los cambios en ese archivo en vez de duplicarlo.

Entrega:
1. **Resumen de la investigación**: métodos usados, mercado e idioma, alcance del análisis.
2. **Temas candidatos**: 20-50 ideas de tema con su puntuación en los 6 círculos.
3. **Lista priorizada**: los 10-15 mejores temas ordenados por puntuación total.
4. **Reparto por el funnel**: los temas colocados en las etapas del recorrido del comprador.
5. **Recomendación de calendario**: temas sugeridos para el próximo trimestre.
6. **Temas rápidos**: los que se podrían publicar en una semana.

Evidencia:
- Cada dato de demanda lleva su fuente o `[ESTIMADO]`; cualquier otra suposición, `[INFERIDO]`.
- Las preguntas y frases de la audiencia que saques de foros o comunidades van textuales, con el enlace de donde salen.
- La puntuación de experiencia solo cuenta casos y cifras de `context/docs/pruebas-y-casos.md`.

Siguientes pasos:
- Pasa los temas priorizados a `/aeo-content` para escribir los artículos.
- Si quieres seguir esos temas como consultas en ChatGPT, Perplexity y AI Overviews, usa `/aeo-strategy`.
- Usa el lenguaje de la audiencia que hayas encontrado para proponer cambios en `context/icp/` o `context/messaging/`.
