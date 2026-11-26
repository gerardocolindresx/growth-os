---
name: icp-research
description: 'Construye el perfil de cliente ideal a partir de evidencia: casos de éxito, testimonios, logos de clientes, páginas de soluciones, reseñas y las notas de ventas que tengas. Entrega capas de tamaño de mercado, segmentos firmográficos, una persona champion y una de comprador económico, un ICP negativo, señales de intención, pruebas de clientes y una sección de voz del cliente con sus propias palabras, todo con fuente. Úsala cuando digas "investiga nuestro ICP", "cliente ideal", "quiénes son nuestros clientes", "segmentos de clientes", "buyer personas", "a quién deberíamos dirigirnos"; también "ICP research", "ideal customer profile". Va después de /company-context. No es para competidores (usa /competitor-research), ni para patrones de llamadas (usa /win-loss), ni para personas que simulan decisiones (usa /icp-behavioural).'
version: '1.0.0'
---

# Investigación de ICP

Averigua quién compra de verdad, quién firma, quién lo usa y quién no encaja, a partir de lo que los clientes han dicho y hecho en público y en tus propios registros. El resultado es el archivo de ICP que todas las skills posteriores leen antes de escribir una sola palabra.

## Antes de empezar

- Lee `context/company/` (el perfil de `/company-context`). Si no existe, dilo y ofrece `/company-context` primero; si decides seguir, apunta la falta en los huecos de datos.
- Lee lo que ya haya en `context/icp/` para comprobarlo y ampliarlo en vez de rehacerlo. Si hay transcripciones de llamadas en `context/transcripciones/` o un análisis en `context/win-loss/`, úsalos como evidencia.
- Si es un cliente, trabaja en `active-projects/<cliente>/context/icp/`. Si es tu marca personal, el "cliente" es quien te contrata, quien compra tus servicios o quien te sigue: pregunta qué grupo antes de empezar y no los mezcles.
- Plan primero: enseña un plan corto (qué fuentes vas a leer, qué datos tuyos vas a usar, qué archivo vas a crear) y espera el visto bueno.

## Cuándo usarla

- Al montar la carpeta `context/`, justo después de `/company-context`.
- Antes de trabajar posicionamiento o mensajes, cuando nadie sabe decir en una frase quiénes son los mejores clientes.
- Cuando ventas persigue oportunidades que no cierran y sospechas que el objetivo es demasiado amplio.

No la uses para analizar llamadas de ventas (`/win-loss`) ni competidores (`/competitor-research`).

## Entradas

**Obligatoria:** la URL de la web de la empresa. Si falta, pídela.

**Recomendadas:** `context/company/` de `/company-context`; enlaces a casos de éxito y testimonios; una lista de clientes o una exportación del CRM (quita antes nombres y emails); notas de ventas sobre victorias y objeciones; cualquier documento de ICP que ya exista para contrastarlo.

Si falta alguna recomendada, trabaja con lo que tengas y lista lo que falta en la sección de huecos de datos.

**Herramientas.** Basta con búsqueda web y lectura de páginas. Si tienes un conector de búsqueda web o de extracción de páginas, úsalo. Las webs de reseñas (G2, Capterra) y la página de LinkedIn de la empresa son fuentes públicas útiles. Si tienes un conector de CRM, úsalo para la lista de clientes; si no, pide la exportación.

## Pasos

1. **Encuentra las páginas de evidencia.** Clientes, casos de éxito, testimonios, páginas de soluciones o de sector, precios, integraciones, webs de reseñas.
   *Produce:* una lista de fuentes con URL y fecha de acceso.
2. **Extrae los datos en bruto de cada cliente.** Nombre de la empresa, sector, tamaño, región, cargo de la persona citada, el problema que describió, el resultado que contó, las herramientas que menciona.
   *Produce:* una tabla de evidencia por cliente.
3. **Normaliza los atributos.** Pon tamaño, sector y región en rangos coherentes para poder contarlos.
4. **Encuentra los segmentos.** Cuenta qué sectores, tamaños y regiones se repiten. Un segmento necesita varios clientes detrás; un solo logo no basta.
   *Produce:* de 2 a 4 segmentos candidatos con sus recuentos.
5. **Dimensiona el mercado por capas.** Mercado total, la parte que puedes servir, la parte que puedes ganar de forma realista y el ICP como el mejor trozo de esa parte. Enseña las cuentas y marca las estimaciones. Cada capa tiene que ser más pequeña que la de encima.
6. **Construye dos personas.** El champion (quien siente el dolor y empuja la compra) y el comprador económico (quien firma). Cubre objetivos, dolores, detonantes, objeciones y cómo mide cada uno el éxito. Tienen que leerse distintos.
7. **Escribe el ICP negativo.** Quién parece encajar y no encaja, y las señales que lo descartan.
8. **Lista señales de intención y detonantes de compra.** Hechos observables que muestran que una empresa está lista: un fichaje, una ronda, un cambio de herramienta, una normativa, un hito de crecimiento.
9. **Recoge pruebas.** Clientes con nombre, con sus resultados y su URL. Solo clientes citados en público o en datos que te haya dado el usuario.
10. **Sintetiza la voz del cliente.** Las frases exactas que usan los clientes para su problema y para su resultado. Cita; no parafrasees.
11. **Recomienda el segmento prioritario.** Ordena los segmentos y explica por qué gana el primero.
12. **Lista los huecos de datos** y qué los rellenaría (entrevistas con `/customer-interviews`, campos del CRM, `/win-loss`).

## Forma del resultado

Empieza con un resumen de 3 líneas y un bloque corto de preguntas abiertas. Después:

1. Cabecera: fecha, web, puntuación de confianza de 1 a 5.
2. Capas de tamaño de mercado con las cuentas.
3. Firmografía: sector, tamaño, región, patrones de stack tecnológico.
4. Personas: champion, comprador económico y, si aplica, usuarios o influenciadores.
5. ICP negativo.
6. Pruebas de clientes.
7. Voz del cliente.
8. Definición de segmentos, ordenados, con sus señales de intención.
9. Recomendaciones.
10. Huecos de datos.
11. Fuentes con URL, fecha y confianza.

Ordena los roles así: champion, comprador económico, usuario, influenciador. Ordena los tamaños de mayor a menor.

## Cómo es un buen resultado

- Cada cliente con nombre es público o sale de los datos del propio usuario.
- Las citas son textuales y van atribuidas a un cargo.
- El champion y el comprador económico tienen dolores distintos y formas distintas de medir el éxito.
- El ICP negativo excluye empresas reales que alguien podría perseguir.
- Las afirmaciones sobre segmentos enseñan su recuento ("6 de 14 casos de éxito"). Las muestras pequeñas se señalan una vez, no en cada sección.
- La puntuación de confianza cuadra con la evidencia: si casi todo sale de fuentes de confianza alta, 4 o 5; si casi todo son estimaciones, 1 o 2.

## Errores que evitar

- Inventar nombres de clientes o citas compuestas.
- Personas sacadas de la imaginación ("Marta Marketing, 34 años, le encantan los podcasts").
- Un tamaño de mercado que crece a medida que se estrecha, o una cifra de arriba abajo sin cuentas.
- Llamar segmento a un solo logo grande.
- Repetir la misma advertencia en cada sección. Dila una vez y remite a ella.

## Cadena

Paso 2 de la cadena sugerida: `/company-context` → **icp-research** → `/competitor-research` → `/win-loss` → `/expert-pov` → `/tov-guidelines` → `/brand-kit` → `/positioning` → `/messaging` → `/funnel-strategy` → `/goals`.

## Al terminar

- Guarda la investigación como `context/icp/MMAA-icp.md` (ej. `1126-icp.md`). Si es un cliente, en `active-projects/<cliente>/context/icp/`.
- Si existe un archivo actual sin fecha (ej. `context/icp/icp.md`), enseña el cambio que propones en él en vez de duplicarlo, y espera confirmación.
- Evidencia: cada dato con su fuente; lo que sea suposición va como `[INFERIDO]` o `[ESTIMADO]`. Las citas de transcripciones van textuales y con el cargo de quien habla. Las cifras propias salen solo de `context/docs/pruebas-y-casos.md`.
- Datos personales: si usaste exportaciones del CRM o transcripciones, enmascara nombres de clientes finales, emails, teléfonos y números de cuenta antes de guardar (`.claude/rules/pii-redaction.md`). Mantén cargo, empresa y contexto.
- Siguiente paso sugerido: `/competitor-research`. Si quieres probar páginas o mensajes contra estos compradores, `/icp-behavioural`; si faltan voces reales, `/customer-interviews`.
