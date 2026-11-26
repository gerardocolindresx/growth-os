---
name: company-context
description: 'Investiga una empresa a partir de su web y de fuentes públicas y escribe su perfil: qué vende, quién lo compra, tracción, financiación, equipo, contratación, stack, personas clave, señales de alarma y los huecos que quedan por rellenar, con fuente y nivel de confianza en cada dato. Es el primer archivo de `context/` y también sirve para preparar una llamada de descubrimiento o cualificar un prospecto. Úsala cuando digas "investiga esta empresa", "contexto de empresa para", "perfil de la empresa", "cualifica este prospecto", "prepara la llamada con", "ficha de cuenta", o cuando pases la URL de una empresa para investigarla; también "company research", "company context", "account brief". No es para competidores (usa /competitor-research) ni para perfiles de cliente (usa /icp-research).'
version: '1.0.0'
---

# Contexto de empresa

Construye un perfil con fuentes de una empresa: qué hace, cuánto mide, cómo crece, quién la dirige y qué falta por saber. Es el archivo raíz de `context/`. Todas las demás skills del sistema lo leen primero, así que un número equivocado aquí se propaga a todo lo demás. La exactitud manda sobre la exhaustividad.

## Antes de empezar

- Lee lo que ya exista en `context/company/` (perfil anterior, notas, presentaciones). Si hay un archivo actual sin fecha, esta investigación sirve para proponer cambios en él, no para duplicarlo.
- Si la empresa es un cliente o un proyecto, trabaja dentro de su carpeta: `active-projects/<cliente>/context/company/`. Nunca mezcles datos de un cliente con los de otro ni con tu propia marca.
- Si es tu marca personal, la "empresa" eres tú: lo que ofreces, a quién y con qué pruebas. Las cifras propias salen solo de `context/docs/pruebas-y-casos.md`.
- Plan primero: antes de investigar, enseña un plan corto (qué empresa has confirmado, qué fuentes vas a mirar, si vas a puntuar el encaje y qué archivo vas a crear) y espera el visto bueno.

## Cuándo usarla

- Al empezar la carpeta `context/` de tu empresa o de un cliente.
- Para preparar una llamada de descubrimiento o de ventas con un prospecto.
- Para comprobar si merece la pena perseguir a un prospecto antes de dedicarle tiempo.

No la uses para analizar competidores a fondo (`/competitor-research`), para personas de cliente (`/icp-research`) ni para una pregunta rápida de "a qué se dedica esta empresa" que se responde en una línea.

## Entradas

**Obligatoria:** la URL de la web, la página de empresa en LinkedIn o el nombre de la empresa. Si el nombre es ambiguo (dos empresas que se llaman "Atlas"), pide la URL antes de empezar.

**Opcionales:** las preguntas que más te importa responder, la fecha de una llamada próxima, notas internas o presentaciones.

**Herramientas.** Basta con búsqueda web y lectura de páginas. Si tienes un conector de búsqueda web o de extracción de páginas, úsalo para sacar el texto más limpio. No hace falta ninguna clave de API.

## Pasos

1. **Confirma la empresa.** Nombre, URL y descripción en una línea. Para y pregunta si no estás seguro de que sea la correcta.
   *Produce:* una línea de identidad confirmada.
2. **Lee la web.** Home (qué dicen y para quién), páginas de producto y precios, página "quiénes somos" (historia, fundadores), clientes o casos de éxito, página de empleo.
   *Produce:* notas en bruto con la URL de cada dato.
3. **Busca financiación y tamaño.** Rondas, inversores, plantilla, estimaciones de facturación. Mira prensa, los anuncios de la propia empresa y bases de datos públicas de financiación. Las estimaciones de facturación de webs agregadoras son de confianza baja.
   *Produce:* una tabla de financiación y tamaño.
4. **Recoge señales de tracción.** Muros de logos, casos de éxito con nombre, número de reseñas en G2 o Capterra, lanzamientos recientes, volumen de contratación por equipo.
   *Produce:* una lista de tracción, cada señal con su fecha.
5. **Mapea a las personas que importan.** Fundadores, responsables de marketing y ventas, fichajes y salidas recientes de perfiles senior, solo de fuentes públicas.
   *Produce:* una tabla corta de personas con cargo y fuente.
6. **Etiqueta la confianza de cada dato.** `[VERIFICADO]` para una fuente oficial o primaria, `[INFERIDO]` cuando dos o más fuentes apuntan en la misma dirección, `[ESTIMADO]` para tu propio razonamiento, `[NO DISPONIBLE]` cuando has buscado y no has encontrado nada. Di dónde has buscado.
   *Produce:* notas etiquetadas.
7. **Señala conflictos y alarmas.** Fuentes que no coinciden, despidos, mucho tiempo sin financiación, rotación de directivos, un cambio de rumbo reciente, precios ocultos, un muro de logos sin casos de éxito.
   *Produce:* una lista de señales de alarma con su evidencia.
8. **Puntúa el encaje, si estás cualificando un prospecto.** Cinco criterios de 0 a 5: fase, tamaño, sector, si hay un responsable de marketing o growth en el puesto y señales que coinciden con tu ICP (`context/icp/`). Enseña el razonamiento de cada criterio, no solo el total.
   *Produce:* una puntuación de encaje sobre 25.
9. **Escribe de 3 a 5 observaciones.** Lo que alguien debería saber antes de una llamada o antes de escribir el posicionamiento. Cada una atada a su evidencia.
10. **Lista los huecos.** Lo que no has encontrado y la pregunta que le harías a la empresa para rellenar cada uno.
11. **Pasa el testigo.** Sugiere el siguiente paso de la cadena: `/icp-research` y después `/competitor-research`.

## Forma del resultado

Un único archivo markdown, en este orden:

1. Cabecera: empresa, URL, fecha de la investigación, confianza global (de 1 a 5).
2. Resumen en 3 frases.
3. Tabla resumen: categoría, año de fundación, sede, plantilla, financiación, rango de facturación, modelo de precios, cada uno con su confianza.
4. Producto y para quién es, con sus propias palabras y con URL.
5. Señales de tracción, con fecha.
6. Equipo y personas clave.
7. Señales de alarma.
8. Puntuación de encaje (solo si estás cualificando).
9. Observaciones clave.
10. Huecos de datos y preguntas que hacer.
11. Fuentes con URL y fecha de acceso.

## Cómo es un buen resultado

- Facturación, clientes, financiación y tamaño del equipo están respondidos o marcados como `[NO DISPONIBLE: buscado en X, Y]`.
- Al menos la mitad de los datos son `[VERIFICADO]`. Los datos importantes tienen más de una fuente.
- Ningún número inventado. Mejor un hueco con una nota que una cifra que suena bien.
- Las observaciones son de esta empresa. Si cambias el nombre por el de otra, deberían dejar de ser verdad.
- Alguien podría entrar en una llamada solo con este archivo y hacer mejores preguntas.

## Errores que evitar

- Tomar como un hecho la estimación de facturación de un agregador.
- Copiar el eslogan de la home como si fuera el posicionamiento. Apunta lo que dicen y después lo que muestra la evidencia.
- Confundir dos empresas con nombres parecidos.
- Dar por actuales señales de hace más de 12 meses. Pon fecha a todo.
- Rellenar las observaciones con consejos genéricos ("deberían invertir en contenido").

## Cadena

Es el paso 1 de la cadena de contexto sugerida: **company-context** → `/icp-research` → `/competitor-research` → `/win-loss` → `/expert-pov` → `/tov-guidelines` → `/brand-kit` → `/positioning` → `/messaging` → `/funnel-strategy` → `/goals`.

## Al terminar

- Guarda el perfil como `context/company/MMAA-company-context.md` (ej. `1126-company-context.md`). Si es un cliente, en `active-projects/<cliente>/context/company/`. Si es un prospecto que solo estás cualificando, guárdalo en `outputs/ventas/MMAA-cuenta-<empresa>.md`.
- Si existe un archivo actual sin fecha en `context/company/`, enseña el cambio que propones en él en vez de crear un duplicado, y espera confirmación antes de tocarlo.
- Evidencia: cada dato con su fuente y su etiqueta de confianza. Lo que sea suposición va como `[INFERIDO]` o `[ESTIMADO]`. Si el perfil es de tu propia marca, las cifras propias salen solo de `context/docs/pruebas-y-casos.md`; si una no está ahí, pregunta.
- Si usaste notas de llamadas con datos de personas, enmascara nombres, emails y teléfonos antes de guardar (`.claude/rules/pii-redaction.md`).
- Siguiente paso sugerido: `/icp-research`.
