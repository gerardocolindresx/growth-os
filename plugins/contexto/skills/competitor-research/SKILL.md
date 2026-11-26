---
name: competitor-research
description: 'Investiga un competidor de SaaS B2B en 13 dimensiones (empresa, producto, ICP, precios, reseñas, contenido, lanzamientos, visibilidad en buscadores y en IA, stack, contratación, go-to-market, redes sociales y anuncios) y escribe un dossier con fuentes: resumen ejecutivo, nivel de amenaza, fortalezas y debilidades y huecos de datos. Se pasa una vez por competidor y después se comparan. Úsala cuando digas "analiza a este competidor", "investiga a la competencia", "qué está haciendo [competidor]", "compáranos con", "mapa competitivo", "prepara un battlecard"; también "competitor analysis", "competitive landscape". Va después de /company-context y /icp-research. No es para investigar tu propia empresa (usa /company-context).'
version: '1.0.0'
---

# Investigación de competidores

Construye un dossier sobre un competidor con el que un marketer, un vendedor y un fundador puedan actuar cada uno por su lado. La regla que lo gobierna todo: **ningún dato sin fuente.** Cada afirmación lleva URL y fecha de acceso, o se marca como `[No disponible]`.

## Antes de empezar

- Lee `context/company/` y `context/icp/`: sin ellos no puedes juzgar la amenaza frente a tu propio comprador. Si faltan, dilo y ofrece `/company-context` y `/icp-research`; si decides seguir, la valoración de amenaza queda como `[INFERIDO]`.
- Lee `context/competitors/` por si ya existe un dossier de este competidor. En ese caso es una actualización: edita ese archivo y apunta qué ha cambiado, no crees otro.
- Si hay llamadas en `context/transcripciones/` o un análisis en `context/win-loss/` donde aparezca el competidor, úsalos para saber con qué frecuencia sale en las ventas.
- Si es un cliente, trabaja en `active-projects/<cliente>/context/competitors/`.
- Plan primero: enseña un plan corto (competidor confirmado, qué quieres saber, qué dimensiones vas a poder cubrir con las herramientas que tienes, qué archivos vas a crear) y espera el visto bueno.

## Cuándo usarla

- Al montar la carpeta `context/`, cuando ya sabes quién es tu cliente.
- Antes del posicionamiento, para saber con qué te comparan los compradores.
- Cuando un competidor aparece más a menudo en tus oportunidades o lanza algo.

No la uses para tu propia empresa (`/company-context`) ni para una pregunta suelta ("¿cuánto cobra X?") que puedes responder directamente.

## Entradas

**Obligatorias:** el nombre del competidor y su web. Si el nombre es ambiguo, confírmalo antes de empezar.

**Recomendadas:** `context/company/` y `context/icp/`, cualquier dossier anterior que haya que actualizar y las preguntas que más te importan (precios, outbound, una funcionalidad concreta).

**Herramientas.** La búsqueda web y la lectura de páginas cubren casi todo. Si tienes un conector de búsqueda web o de extracción de páginas, úsalo para encontrar empresas parecidas, sacar texto limpio y leer páginas de precios y de comparativas. Las herramientas de pago de SEO o de detección de stack son opcionales: si no tienes ninguna, dilo en esa dimensión en vez de adivinar. En una web grande, lista primero las páginas y lee solo las que importan (producto, precios, posicionamiento, clientes).

## Las 13 dimensiones

1. **Empresa:** fundación, financiación, plantilla, dirección.
2. **Producto:** oferta principal, funcionalidades clave, qué ha cambiado hace poco.
3. **ICP:** a quién venden, a juzgar por sus casos de éxito y sus logos.
4. **Precios:** modelo, planes, precio de entrada, qué queda detrás de "habla con ventas".
5. **Reseñas:** temas de elogios y quejas en G2, Capterra o Trustpilot, con recuentos.
6. **Contenido:** qué publican, cada cuánto y sobre qué temas.
7. **Lanzamientos:** qué han sacado en los últimos 12 meses.
8. **Visibilidad en buscadores y en IA:** los temas por los que posicionan o por los que los citan los asistentes de IA.
9. **Stack tecnológico:** herramientas que se ven en la web, si se pueden ver.
10. **Contratación:** vacantes abiertas por equipo, que indican dónde están invirtiendo.
11. **Go-to-market:** autoservicio, venta asistida o ambos; canales; alianzas.
12. **LinkedIn y redes:** actividad del fundador y de la empresa, temas recurrentes.
13. **Publicidad de pago:** anuncios visibles en las bibliotecas públicas de anuncios y los ángulos que prueban.

## Pasos

1. **Confirma el alcance.** Nombre, URL y qué quieres aprender. *Produce:* un encargo de una línea.
2. **Investiga cada dimensión** en el orden de arriba. Apunta la fuente y la fecha de cada hallazgo. Si una dimensión necesita una herramienta que no tienes, escribe `[No disponible: hace falta X]` y sigue.
3. **Etiqueta la confianza.** `[VERIFICADO]`, `[INFERIDO]`, `[ESTIMADO]`, `[NO DISPONIBLE]`. Apunta a que al menos la mitad esté verificada.
4. **Valora fortalezas y debilidades** frente a tu ICP, no en abstracto.
5. **Fija el nivel de amenaza:** principal (mismo comprador, mismo problema, aparece a menudo en las ventas), gama enterprise (mismo problema, comprador más grande), ICP directo (mismo comprador, problema vecino), vigilar (en fase temprana o en sigilo), baja o desaparecido. Explica la decisión en dos frases.
6. **Escribe el resumen ejecutivo** al final, en 2 o 3 párrafos cortos.
7. **Lista los huecos de datos** con la acción que rellenaría cada uno.
8. **Si tienes 2 o más dossiers,** escribe un archivo de panorama: tabla de amenazas, comparativa de funcionalidades, dónde flojea cada competidor y de 3 a 5 recomendaciones. Cita los dossiers en vez de repetirlos.
9. **Pasa el testigo** a `/positioning`, que usa este conjunto de competidores como su lista de alternativas.

## Forma del resultado

Titula el archivo `# Investigación de competidor: [Nombre]`. Después: una línea de cambios recientes (si es una actualización), resumen ejecutivo, nivel de amenaza, una sección por dimensión con notas `(Fuente: X)` en línea, fortalezas y debilidades, huecos de datos y, al final, una tabla de fuentes con URL, fecha de acceso y confianza por dimensión.

## Cómo es un buen resultado

- Están las 13 dimensiones, cada una rellena o marcada con el motivo de que esté vacía.
- Los datos importantes (financiación, tamaño, precios) tienen más de una fuente.
- Los temas de las reseñas llevan recuentos, no adjetivos.
- El nivel de amenaza tendría sentido para tu equipo de ventas.
- Una actualización edita el archivo que ya existe y apunta qué ha cambiado, en lugar de crear un duplicado.

## Errores que evitar

- Copiar sus afirmaciones de marketing como hechos. Apunta lo que dicen y después la evidencia.
- Adivinar precios que están detrás de "habla con ventas".
- Dar como actual una noticia antigua. Pon fecha a cada hallazgo.
- Una lista de debilidades que en realidad es una lista de deseos ("su UX es mala") sin evidencia.
- Repetir cada dossier dentro del archivo de panorama.

## Cadena

Paso 3 de la cadena sugerida: `/company-context` → `/icp-research` → **competitor-research** → `/win-loss` → `/expert-pov` → `/tov-guidelines` → `/brand-kit` → `/positioning` → `/messaging` → `/funnel-strategy` → `/goals`.

## Al terminar

- Guarda cada dossier como `context/competitors/MMAA-<competidor>.md` (ej. `1126-acme.md`). Con dos o más dossiers, añade `context/competitors/MMAA-panorama.md`. Si es un cliente, en `active-projects/<cliente>/context/competitors/`.
- Si ya existe un dossier o un archivo actual sin fecha de ese competidor, propón el cambio ahí y espera confirmación.
- Evidencia: cada dato con URL y fecha de acceso, o marcado como `[No disponible]`. Lo que sea suposición va como `[INFERIDO]` o `[ESTIMADO]`. Si citas llamadas donde aparece el competidor, las citas van textuales y con hablante, y los datos personales de clientes finales se enmascaran (`.claude/rules/pii-redaction.md`).
- Si quieres convertirlo en un battlecard para ventas, guarda esa pieza aparte en `outputs/ventas/MMAA-battlecard-<competidor>.md`.
- Siguiente paso sugerido: `/win-loss` si tienes llamadas, o `/positioning` si ya tienes el resto del contexto.
