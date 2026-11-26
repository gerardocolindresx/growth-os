---
name: win-loss
description: 'Analiza transcripciones de llamadas de venta (y de bajas o renovaciones) para saber por qué se ganan, se pierden, se mantienen o se van los clientes. Dos modos: llamada a llamada, en seis dimensiones (producto, mensaje, proceso de venta, precio, competencia, contexto del cliente) con citas textuales y hablante; y síntesis de muchas llamadas, que lee todo el material a la vez, separa lo que dijo el comprador de lo que muestra el patrón y ata cada hallazgo a sus llamadas. Úsala cuando digas "por qué perdemos", "por qué ganamos", "analiza estas llamadas de venta", "operaciones perdidas", "análisis de bajas", "patrones de objeciones", "lee todas estas transcripciones", "win/loss analysis" o "why are we losing deals". Alimenta /positioning y /messaging. No es para resúmenes de reuniones ni para investigar competidores desde fuera (usa /competitor-research).'
version: '1.0.0'
---

# Win-loss

Convierte las llamadas de venta en evidencia sobre por qué la gente compra y por qué no. Las citas son el producto principal; el resumen va después. Cada patrón que reportes tiene que poder rastrearse hasta algo que una persona dijo en una llamada.

## Antes de empezar

- Lee estos archivos si existen:
  - `context/win-loss/win-loss-strategy.md`: decisiones tomadas, definiciones acordadas y cosas que dejar de hacer. Léelo primero en cada ejecución y aplica sus definiciones.
  - `context/transcripciones/`: las llamadas en `.md`, si el usuario no te las pasa de otra forma.
  - `context/icp/` y `context/competitors/`: para cruzar hallazgos con segmentos y competidores conocidos.
  - `context/positioning/` y `context/messaging/`: para saber contra qué mensaje se están midiendo las llamadas.
  - `context/win-loss/`: análisis anteriores, para comparar.
- Si faltan `context/icp/` o `context/competitors/`, dilo y ofrece `/icp-research` o `/competitor-research`; puedes seguir, pero los cruces por segmento y competidor serán más pobres. Nunca inventes ese contexto ni el resultado de una operación.
- Si trabajas para un cliente, todo lo que lees y escribes va en `active-projects/<cliente>/context/` en lugar de `context/`. Nunca mezcles llamadas de un cliente con las de otro.
- Plan primero: antes de procesar, enseña un plan corto (qué modo vas a usar y por qué, cuántas llamadas y fuentes hay, la ventana de tiempo, qué archivos vas a crear) y espera el visto bueno.

## Dos modos

Elige uno con el usuario antes de empezar. Si no está claro, pregunta en una línea.

| | Modo 1 · Llamada a llamada | Modo 2 · Síntesis de muchas llamadas |
|---|---|---|
| Cuándo | Un lote de llamadas cerradas (5 o más) que quieres leer en detalle, o la revisión mensual | Un montón de material que nadie ha tenido tiempo de leer entero, una pérdida que se repite contra el mismo competidor, o hallazgos que vas a defender ante dirección |
| Material | Transcripciones con resultado | Transcripciones, notas de oportunidades del CRM, motivos de cierre registrados, notas de forecast, post mortems |
| Qué hace | Lee cada llamada en seis dimensiones y luego agrega | Lee todo a la vez, agrupa motivos entre operaciones y separa lo dicho de lo que muestra el patrón |
| Dónde está el método | En este archivo, «Modo 1» | En `references/sintesis.md` |
| Guarda | `context/win-loss/MMAA-win-loss.md` | `context/win-loss/MMAA-win-loss-sintesis.md` |

Los dos se pueden combinar: las tablas de evidencia por llamada del Modo 1 sirven de entrada al Modo 2.

## Cuándo usarla

- Después de 5 o más operaciones cerradas con grabación o notas.
- Antes del trabajo de posicionamiento o de mensajes, para cambiar opiniones sobre las objeciones por evidencia.
- Cuando cae la tasa de cierre, o un competidor empieza a aparecer en las pérdidas.
- Cada mes, como revisión fija en un equipo con flujo constante de operaciones.

No la uses para notas sueltas de una reunión, para investigar competidores desde fuera (`/competitor-research`) ni para elegir un ICP por sí sola (lleva los hallazgos a `/icp-research`).

## Entradas

**Obligatorias:** transcripciones, cada una con el cliente (o un nombre en clave) y el resultado: ganada, perdida, retención o baja. Si no te dan el resultado, pregúntalo. Solo lo deduces cuando la propia llamada lo dice.

**Opcionales:** tamaño y etapa de la operación, nombres de competidores a vigilar, `context/icp/` y `context/competitors/` para cruzar, y en el Modo 2 los motivos de cierre del CRM y las notas de oportunidad.

**Rutas.** Ver la tabla de modos. Mantén un `context/win-loss/win-loss-strategy.md` corto entre ejecuciones: decisiones tomadas, definiciones acordadas, cosas que dejar de hacer.

**Herramientas.** No hace falta nada más que las transcripciones. Si tienes conectado un grabador de llamadas o un CRM, saca el material de ahí; si no, el usuario pega o sube los archivos.

## Antes de analizar (los dos modos)

- **Normaliza el formato.** Exportaciones de grabadores, archivos de subtítulos, JSON y texto pegado pasan todos a una misma forma: turnos con hablante, con marcas de tiempo cuando existan.
- **Enmascara los datos personales.** Oculta nombres de clientes finales, emails, teléfonos y números de cuenta antes de analizar y antes de guardar (`.claude/rules/pii-redaction.md`). Mantén roles, tipo de empresa y contexto de la operación.
- **Ata cada afirmación a una cita.** Un hallazgo sin cita y sin el rol de quien habla no sale.

## Modo 1 · Llamada a llamada

### Las seis dimensiones

| Dimensión | Señales de victoria | Señales de pérdida |
|---|---|---|
| Producto | «Es justo lo que necesitamos» | «No hace X» |
| Mensaje | «Ahora entiendo por qué importa» | «¿Pero qué hace exactamente?» |
| Proceso de venta | «Habéis entendido nuestro problema» | «La demo no tocó nuestro caso» |
| Precio | «Justo para lo que nos da» | «Se sale del presupuesto», «demasiado caro» |
| Competencia | «Os elegimos a vosotros frente a Y» | «Nos vamos con Y» |
| Contexto del cliente | «Lo necesitamos para el segundo trimestre» | «Sin prisa, quizá el año que viene» |

### Pasos

1. **Lee el archivo de estrategia** si existe y aplica sus definiciones cerradas.
2. **Procesa cada llamada.** Clasifica el resultado, etiqueta a los hablantes (comprador, champion, comercial) y saca citas para cada una de las seis dimensiones. *Produce:* una tabla de evidencia por llamada.
3. **Agrega por resultado.** Agrupa ganadas, perdidas, retenciones y bajas. Cuenta cuántas llamadas apoyan cada patrón («4 de 7 pérdidas»).
4. **Ordena los patrones.** Tres menciones o más es un patrón. Dos es emergente. Una es una mención suelta, etiquetada como no confirmada.
5. **Cruza** por segmento, tamaño de operación o competidor cuando los datos lo permitan. Mira al menos tres cortes, no solo el de competidor.
6. **Separa los huecos de producto de los fallos de ejecución comercial.** Van a equipos distintos.
7. **Escribe los insights.** Para cada uno: el patrón, la evidencia con frecuencia y citas, la confianza y qué hacer al respecto.
8. **Actualiza el archivo de estrategia** con las decisiones y definiciones nuevas.
9. **Pasa el testigo** a `/positioning` y `/messaging`.

### Forma del resultado

Abre con un resumen de tres líneas y el tamaño de la muestra, dicho una vez. Después: resumen ejecutivo, principales motivos de victoria, principales motivos de pérdida, temas de objeción con respuestas sugeridas, menciones de competidores, desglose por dimensión, recomendaciones separadas en producto, mensaje y ventas, y un anexo de citas por llamada.

Confianza: alta son 3 o más llamadas coherentes; media son 2, o señales indirectas fuertes; baja es una sola mención.

## Modo 2 · Síntesis de muchas llamadas

Sigue el método completo de `references/sintesis.md`. En corto:

1. Confirma el conjunto de evidencia y la ventana de tiempo, y apunta cuántas operaciones y transcripciones entran.
2. Lee todas las fuentes. Por operación: resultado (ganada, perdida, sin decisión), el motivo con el que se registró y los momentos de la transcripción que muestran qué movió de verdad la operación.
3. Agrupa motivos entre todas las operaciones y fusiona los que dicen lo mismo con otras palabras.
4. Para cada motivo, separa **lo que dijo el comprador** (el motivo nombrado) de **lo que muestra el patrón** (lo que revelan muchas operaciones leídas juntas), y cuenta en cuántas operaciones aparece.
5. Señala las pérdidas por competidor y agrúpalas por competidor.
6. Escribe el informe con la forma y el estándar de evidencia de `references/sintesis.md`: cada motivo cita al menos una fuente concreta (operación, fecha de la llamada o línea de la transcripción), y lo que no se pueda rastrear va a una lista de «Pendiente de comprobar».

Si el material no cabe en una sola pasada, trabaja por lotes como explica la referencia.

## Cómo se ve un buen resultado

- Cada hallazgo tiene una frecuencia y al menos una cita textual con el rol de quien habla.
- Los patrones se describen como «asociado a», nunca como «causado por».
- Las muestras pequeñas se señalan claramente. Con menos de 5 ganadas y 5 perdidas, los hallazgos son orientativos.
- Las dimensiones sin datos dicen «no se habla de esto en las transcripciones».
- Un comercial podría usar la sección de objeciones en su próxima llamada.
- En el Modo 2, lo dicho y lo que muestra el patrón aparecen separados en cada motivo.

## Errores que evitar

- Resumir lo que dijeron los compradores en lugar de citarlos.
- Tratar una llamada memorable como si fuera un patrón.
- Confundir lo que dijo el comercial con lo que dijo el comprador.
- Leer causa donde solo hay correlación («los ciclos largos hacen perder operaciones»).
- Dejar nombres o emails de clientes en el archivo guardado.
- En el Modo 2, quedarse en el motivo registrado sin mirar qué muestra el conjunto, o alisar un hallazgo desordenado para que quede limpio.

## Cadena sugerida

Paso 4: `/company-context` → `/icp-research` → `/competitor-research` → **win-loss** → `/expert-pov` → `/tov-guidelines` → `/brand-kit` → `/positioning` → `/messaging` → `/funnel-strategy` → `/goals`.

## Al terminar

- Guarda el resultado según el modo: `context/win-loss/MMAA-win-loss.md` o `context/win-loss/MMAA-win-loss-sintesis.md` (o en `active-projects/<cliente>/context/win-loss/` si es un cliente). Actualiza `context/win-loss/win-loss-strategy.md`, que es el archivo actual sin fecha: enseña antes los cambios y espera confirmación.
- Evidencia: cada hallazgo lleva su cita textual (o casi textual, marcada «(limpiada)» si el cambio no es trivial), con hablante y marca de tiempo cuando la haya. Lo que la transcripción no sostiene se marca `[INFERIDO]` o se quita. Nunca inventes una cita, el tamaño de una operación, un competidor ni un resultado.
- Datos personales: el archivo guardado lleva la versión enmascarada, nunca la original (`.claude/rules/pii-redaction.md`).
- Si sacas respuestas a objeciones para que las use el equipo comercial en emails o llamadas, repásalas contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).
- Siguiente paso: `/positioning` y `/messaging`. Si aparecen segmentos nuevos, `/icp-research`.
