---
name: programmatic-seo
description: 'Planifica un conjunto de páginas de búsqueda generadas a partir de datos estructurados (directorio de integraciones, comparativas con competidores, páginas de alternativas, de casos de uso y de perfiles, plantillas, glosarios, páginas por ciudad). Elige el playbook que encaja con los datos que tienes, encuentra el patrón de keyword que trae compradores y define el esquema de datos, las URL, la plantilla de página, el enlazado interno, el schema y las reglas de calidad, con un control contra páginas pobres y páginas puerta. Úsala cuando digas "SEO programático", "páginas a escala", "páginas de integraciones", "comparativas a escala", "directorio de plantillas", "una página por cada competidor", "programmatic SEO" o "pSEO". No es para escribir un artículo (usa /aeo-content) ni para el plan general de contenidos (usa /aeo-strategy).'
version: '1.0.0'
---

# SEO programático

Planifica un conjunto de páginas construidas con una plantilla y una fuente de datos, para que una empresa B2B SaaS cubra decenas de búsquedas de compradores que comparten la misma forma. El resultado es un documento de estrategia y una plantilla de la primera página, no cientos de páginas terminadas.

## Antes de empezar

Lee estos archivos de `context/`. Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/`) y no mezcles datos de otros clientes.

| Qué necesitas | Dónde está | Si falta |
|---|---|---|
| Qué vende la empresa y a quién | `context/company/`, `context/positioning/`, `context/icp/` | Pregunta. Obligatorio. Ofrece `/company-context`, `/positioning` o `/icp-research`. |
| El activo de datos (lista de integraciones, de competidores, casos de uso, un dataset) | El usuario | Pregunta. Obligatorio: sin datos no hay playbook. |
| Competidores | `context/competitors/` | Investiga sus páginas públicas. Ofrece `/competitor-research`. |
| Demanda de búsqueda | Herramienta de keywords o exportación de Search Console | Marca cada volumen `[ESTIMADO]` y recomienda validarlo. |
| Objetivo (tráfico, registros, demos) | `context/goals/` | Pregunta. Ofrece `/goals`. |

Plan primero: antes de ejecutar, enseña un plan corto (qué has entendido, qué activo de datos vas a usar, el playbook candidato y el archivo que vas a crear) y espera el visto bueno.

## Cuándo usarla

- La empresa tiene datos estructurados que corresponden a búsquedas reales de compradores: integraciones, competidores, casos de uso, sectores, puestos, plantillas.
- La misma forma de búsqueda se repite cambiando una palabra: «integración con [herramienta]», «alternativa a [competidor]», «[herramienta A] vs [herramienta B]».

**No es para:** un solo artículo (`/aeo-content`), decidir el plan de contenidos general (`/aeo-strategy`) ni una empresa sin datos reales detrás de cada página. Si cada página solo cambiaría un nombre, no la construyas.

## Pasos

1. **Audita los datos.** Lista los datos estructurados que existen o que se podrían construir, cuántas filas tienen y cada cuánto cambian.
   *Produce:* un inventario de activos.

2. **Empareja los datos con un playbook.** Encajes habituales en B2B SaaS: integraciones, comparativas («X vs Y»), alternativas («alternativa a X»), casos de uso, perfiles o puestos, sectores, plantillas, glosario, directorios, ubicaciones. Elige uno, dos como mucho. Empieza por uno.
   *Produce:* el playbook elegido con un párrafo que lo justifique (datos listos, demanda real, competidores flojos).

3. **Encuentra el patrón de keyword que trae compradores.** Busca búsquedas con la misma intención donde el buscador devuelve el mismo tipo de página y cambia una palabra. Un buen patrón da decenas de páginas. Poco volumen por página está bien si todo el que busca está cerca de comprar. Comprueba la intención leyendo lo que posiciona de verdad para 3-5 filas, sin adivinarla por la keyword.
   *Produce:* el patrón, filas de ejemplo y una estimación de demanda.

4. **Diseña el esquema de datos.** Escribe en YAML los campos que necesita cada página: el nombre de la entidad, los datos que cambian en cada página, la fuente de cada campo y cada cuánto se actualiza.
   *Produce:* un esquema YAML.

5. **Fija la estructura de URL.** Corta, con guiones, predecible y con la keyword: `/integraciones/hubspot`, `/comparar/acme-vs-rival`. Un patrón por playbook.
   *Produce:* el patrón de URL con tres ejemplos.

6. **Construye la primera página a mano.** Escribe la primera página completa: respuesta directa al principio, el bloque de datos que cambia en cada página, orientación por caso de uso, FAQ y llamada a la acción. Guárdala como plantilla y escribe un archivo de proceso corto que el equipo lea antes de cada página nueva. Cada fallo de la primera página se repite en todo el conjunto.
   *Produce:* la plantilla de la primera página y el archivo de proceso.

7. **Aplica el listón por página y el control de páginas puerta.** Cada página tiene que aportar algo que los tres primeros resultados actuales no tienen (datos reales o una tabla, una calculadora, un cuestionario que oriente, capturas o ejemplos reales). Cada variante tiene que decir algo que solo ella puede decir: el flujo real de esa integración, las diferencias reales de ese competidor, los ejemplos propios de ese sector. Las políticas de spam de Google tratan muchas páginas hechas sobre todo para posicionar como abuso de contenido a escala, y las páginas que solo empujan a los visitantes a un mismo destino (por ejemplo, páginas por ciudad que solo cambian el nombre de la ciudad) como páginas puerta. Una página que se diferencia de sus hermanas solo por la palabra cambiada suspende las dos pruebas, así que no se publica.
   *Produce:* una regla de singularidad por página para la plantilla.

8. **Mapea los enlaces internos.** Hub y radios: cada página enlaza a su hub de categoría y las páginas relacionadas se enlazan entre sí. Fija un mínimo de cinco enlaces en el cuerpo hacia cada página nueva desde páginas de tema cercano, con anclas que coincidan con su consulta objetivo. Los enlaces del menú y del pie no cuentan.
   *Produce:* un mapa de enlazado.

9. **Nombra el schema.** Por ejemplo `SoftwareApplication` para páginas de integración, `Article` para comparativas, `FAQPage` para el bloque de FAQ y `BreadcrumbList` en todas. Pasa la plantilla a `/schema-markup`.
   *Produce:* los tipos de schema por tipo de página.

10. **Planifica el despliegue.** Piloto de 10 páginas, mide indexación y clics durante 4-6 semanas, arregla la plantilla y luego añade páginas en tandas pequeñas. Nombra el disparador de mantenimiento de cada campo (un competidor cambia de precios, una integración saca una funcionalidad nueva).
    *Produce:* un plan de despliegue y mantenimiento.

## Cómo se ve un buen resultado

- Cada playbook va ligado a un patrón de keyword con nombre, comprobado contra lo que posiciona.
- La demanda tiene fuente o va marcada como estimación; no se garantizan posiciones.
- Cada página tiene una razón para existir que no comparten sus hermanas.
- El piloto es pequeño y tiene una fecha de decisión.

## Errores que evitar

- Lanzar cientos de páginas de golpe.
- Páginas que solo se diferencian por el nombre o la ciudad cambiados.
- Datos de competidores sin fuente ni fecha.
- Páginas pobres rellenas de texto genérico para llegar a un número de palabras.
- Nadie a cargo de mantener los datos al día.

## Al terminar

Guarda en `outputs/seo-aeo/MMAA-pseo-strategy.md` (ej. `1126-pseo-strategy.md`) con: resumen, inventario de activos, playbook y justificación, patrón de keyword, esquema YAML, patrón de URL, plantilla de la primera página, regla de singularidad, mapa de enlazado, plan de schema, piloto y plan de mantenimiento. Si ya existe una estrategia actual sin fecha para este playbook, propón los cambios en ese archivo en vez de duplicarlo.

Evidencia:
- Cada volumen lleva su fuente o `[ESTIMADO]`; cualquier otra suposición, `[INFERIDO]`.
- Cada dato de competidor lleva fuente y fecha de comprobación.
- Las cifras propias de la empresa salen solo de `context/docs/pruebas-y-casos.md`.

Texto publicable: la plantilla de la primera página es copy que se publica; antes de entregarla, repásala contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).

Siguiente paso: escribe la primera página con `/aeo-content` y añade el schema con `/schema-markup`.
