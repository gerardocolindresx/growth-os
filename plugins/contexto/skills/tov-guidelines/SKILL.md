---
name: tov-guidelines
description: 'Saca el tono de voz de una empresa o marca personal a partir de su propio contenido y lo convierte en reglas que una persona o una IA pueden seguir. Fase 1: analiza de 15 a 20 páginas (patrones de frase, párrafo, palabras y estructura, con recuentos de frecuencia). Tras tu revisión, Fase 2: escribe la guía con atributos de tono y ejemplos de antes y después, tabla Somos / No somos, tono por contexto, vocabulario que usar y evitar, y preguntas abiertas. Úsala cuando digas "saca nuestro tono de voz", "guía de voz", "cómo escribimos", "guía de estilo de escritura", "extrae la voz de nuestra web", "tone of voice", "brand voice" o "TOV". No es para la identidad visual (usa /brand-kit) ni para los mensajes (usa /messaging).'
version: '1.0.0'
---

# Guía de tono de voz

Averigua cómo escribe de verdad una empresa o una marca personal y ponlo por escrito como reglas tan concretas que alguien nuevo, o una IA, suene como ella desde el primer borrador. Dos fases con una revisión en medio: primero la evidencia, después la guía.

## Antes de empezar

- Lee estos archivos si existen:
  - `context/company/`: qué vende y a quién, para saber qué páginas importan.
  - `context/icp/`: quién lee, para escribir la guía pensando en ese lector.
  - `context/expert-pov/`: la voz propia del fundador o experto.
  - `context/brand/`: si ya hay una guía de voz, esta ejecución la actualiza.
- Si falta `context/company/`, dilo y ofrece `/company-context` antes de seguir. Si faltan `context/icp/` o `context/expert-pov/`, dilo, ofrece `/icp-research` o `/expert-pov` y sigue con lo que haya. Nunca inventes ese contexto.
- Si trabajas para un cliente, todo lo que lees y escribes va en `active-projects/<cliente>/context/` en lugar de `context/`. No mezcles la voz de un cliente con la de otro ni con la tuya.
- Plan primero: es una tarea de dos fases. Antes de empezar, enseña un plan corto (qué has entendido, qué páginas vas a leer, qué archivos vas a crear) y espera el visto bueno.

## Cuándo usarla

- Al montar la carpeta `context/`, antes de cualquier trabajo de copy o contenido.
- Al arrancar un programa de contenido, o al incorporar redactores o herramientas de IA.
- Cuando el contenido se ha desviado, o la guía que existe tiene más de seis meses.

No la uses para colores y tipografías (`/brand-kit`), para qué decir (`/messaging`) ni cuando el usuario solo quiere una descripción de la voz en una línea.

## Entradas

**Obligatoria:** la URL de la web. Necesita una home y al menos 5 a 10 páginas con contenido real. Si se queda corta, dilo y señala el tamaño de la muestra en el resultado. En una marca personal sirven también sus posts, newsletter o artículos.

**Opcionales:** notas o transcripciones del fundador (en `context/transcripciones/`), una guía de estilo existente que actualizar, `context/icp/` para el lector, `context/expert-pov/` para la voz propia del fundador.

**Rutas.** Escribe `context/brand/MMAA-tov-analisis.md` (Fase 1) y `context/brand/MMAA-tov-guia.md` (Fase 2).

**Herramientas.** Lectura de páginas web para el sitio. La búsqueda web con filtro de sitio ayuda a reunir publicaciones del fundador. Si tienes un conector de búsqueda o rastreo web, úsalo; si no, pide al usuario las páginas o los textos.

## Fase 1: análisis

1. **Elige las páginas.** Home, sobre nosotros o valores, 3 a 5 artículos del blog, 2 a 3 casos de cliente, precios, preguntas frecuentes y una landing. Apunta a 15 o 20.
2. **Patrones de frase:** longitud media, primera o tercera persona, preguntas, imperativos.
3. **Patrones de párrafo:** longitud, cómo empiezan, dónde va la evidencia.
4. **Patrones de palabras:** los términos propios de la empresa, los términos del cliente, las palabras que evitan y cuánto usan los modificadores (adjetivos y adverbios).
5. **Patrones de estructura:** títulos en mayúscula de frase o de título, redacción y posición de las llamadas a la acción (CTA), cómo apilan las pruebas.
6. **Puntúa la frecuencia.**
   - Alta: en el 80 % de las páginas o más.
   - Media: del 40 al 79 %.
   - Baja: menos del 40 %.
   - Conflicto: unas páginas contradicen a otras.

   Enseña el recuento («5 de 6 páginas»).
7. **Mapea la voz por tipo de contenido.** Persona gramatical, formalidad y estilo de CTA para home, blog, caso de cliente y precios.
8. **Reúne ejemplos reales** de cada patrón. Solo frases reales, nunca inventadas.
9. **Señala incoherencias y huecos**, con las preguntas que le harías al fundador.
10. **Puerta de revisión.** El usuario confirma los patrones, corrige lo que esté mal y responde las preguntas de los huecos. No empieces la Fase 2 sin esto.

## Fase 2: guía

1. **Aplica los comentarios** y resuelve cada incoherencia.
2. **Escribe la guía principal:**
   - quién la lee
   - de 3 a 5 atributos de tono, cada uno con una reescritura de antes y después
   - vocabulario que usar y que evitar
   - plantillas de estructura para los tipos de contenido principales
3. **Tabla Somos / No somos.** De 5 a 8 filas, cada una respaldada por evidencia de la Fase 1.
4. **Tono por contexto.** Cómo cambia la voz en estos contextos:
   - outreach en frío
   - email de nurturing
   - respuesta a objeciones
   - seguimiento comercial
   - respuesta de soporte
   - caso de cliente
   - post en redes
5. **Tono según la emoción del lector.** Cómo escribir a alguien frustrado, escéptico, entusiasmado o con prisa.
6. **Señales de escritura de IA que evitar.** Al menos cinco patrones que harían que esta marca sonara escrita por una máquina, cada uno con el arreglo en la voz de la propia marca. Ejemplos: aperturas con elogios genéricos, tres frases cortas en paralelo, contrastes del tipo «no es X, es Y», transiciones de relleno, cerrar con «¿tú qué opinas?». Parte de `.claude/rules/escritura-sin-ia.md` y quédate con los que esta marca tiende a cometer.
7. **Secciones opcionales**, solo cuando apliquen:
   - preguntas difíciles respondidas: seguridad, precio, un competidor grande. Márcalas como borrador hasta que el fundador las apruebe.
   - microcopy de producto, para empresas con interfaz.
   - voz del asistente de IA, para empresas con chatbot.
8. **Preguntas abiertas.** Al menos tres, cada una diciendo qué desbloquea.
9. **Pon fuente a cada regla**: una página, o «Pendiente, necesita la opinión del fundador».

## Cómo se ve un buen resultado

- Al menos 15 páginas leídas, con hallazgos en cada categoría de patrones.
- Las frecuencias son recuentos, nunca «normalmente» ni «a menudo».
- Ninguna regla hecha solo de adjetivos. «Cercano» no sirve como regla; «usa "tú" en la primera frase de cada página» sí.
- Cada ejemplo es texto real del sitio.
- Un redactor podría elegir el tono correcto para una respuesta de soporte sin preguntar a nadie.

## Errores que evitar

- Escribir la voz que te gustaría que tuvieran en lugar de la que tienen. Anota la diferencia; no la tapes.
- Saltarte la puerta de revisión.
- Copiar la estructura de la guía de estilo de otra empresa y rellenarla de adjetivos.
- Reglas tan vagas que cualquier marca podría usarlas.

## Cadena sugerida

Paso 6: `/company-context` → `/icp-research` → `/competitor-research` → `/win-loss` → `/expert-pov` → **tov-guidelines** → `/brand-kit` → `/positioning` → `/messaging` → `/funnel-strategy` → `/goals`.

## Al terminar

- Guarda `context/brand/MMAA-tov-analisis.md` y `context/brand/MMAA-tov-guia.md` (o en `active-projects/<cliente>/context/brand/` si es un cliente). Si ya existe en `context/brand/` un archivo actual sin fecha con la guía de voz, propón el cambio en ese archivo en vez de crear un duplicado, y espera confirmación.
- Evidencia: cada regla lleva su página de origen; cada ejemplo es una frase real citada tal cual. Lo que sea suposición se marca `[INFERIDO]`. Las citas de transcripciones van textuales y con hablante, con los datos personales de clientes finales enmascarados (`.claude/rules/pii-redaction.md`).
- Los ejemplos de «después» que escribas tú son texto publicable: repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`) antes de entregar.
- Siguiente paso: `/brand-kit` para la parte visual, o `/messaging` si el posicionamiento ya está cerrado.
