# Modo 2 · Síntesis de muchas llamadas

Lee todo el material de operaciones de una vez y reporta los motivos reales por los que ganas y pierdes, ordenados por cuántas veces aparece cada motivo. El orden lo marca la frecuencia, nunca lo ruidosa que fue la última operación que alguien recuerda.

El resultado separa dos cosas que suelen mezclarse:

- **Lo que dijo el comprador:** el motivo que nombró el comprador o el comercial para la operación («demasiado caro», «se fue con un competidor»).
- **Lo que muestra el patrón:** lo que revelan muchas operaciones leídas juntas sobre lo que pasó de verdad (por ejemplo, se nombró el precio, pero las transcripciones muestran que la pérdida va asociada a una integración que faltaba y que salió en la segunda llamada).

La mayoría de equipos se para en lo que dijo el comprador. El trabajo útil está en lo que muestra el patrón, y este modo está pensado para llegar ahí.

## Por qué hace falta leerlo todo junto

El win-loss real está repartido entre decenas de transcripciones largas. El valor solo aparece cuando puedes tenerlas todas delante y comparar entre ellas: un motivo que aparece en una operación es una anécdota; el mismo motivo en nueve operaciones es un hallazgo.

**Si el material no cabe en una sola pasada:** trabaja por lotes. Mete de 8 a 10 transcripciones por lote, saca una tabla parcial de motivos por lote con el formato de abajo, y después junta las tablas parciales y pide una tabla final fusionada y sin duplicados. Pierdes algo de matiz entre operaciones, pero conservas el método. Di en el informe que se ha hecho por lotes.

## Evidencia que reunir primero

Cuanto más material, más fiable es el orden.

- Transcripciones de llamadas de venta y demos (de cualquier grabador, o notas), en `context/transcripciones/` o las que pase el usuario.
- Operaciones ganadas y perdidas con el motivo que se registró.
- Notas de oportunidad del CRM e historial de etapas.
- Notas de forecast o de comité de operaciones.
- Cualquier post mortem escrito.

Lee antes `context/icp/`, `context/competitors/` y `context/positioning/` para enmarcar los hallazgos en tu mercado real. Aplica las definiciones de `context/win-loss/win-loss-strategy.md` si existe. Enmascara los datos personales de clientes finales antes de analizar (`.claude/rules/pii-redaction.md`).

## Proceso

1. Confirma el conjunto de evidencia y la ventana de tiempo (por ejemplo, los dos últimos trimestres). Apunta cuántas operaciones y transcripciones entran: el informe lo dirá.
2. Lee todas las fuentes. Para cada operación apunta: resultado (ganada, perdida, sin decisión), el motivo con el que se registró como ganada o perdida, y los momentos de la transcripción que muestran qué movió de verdad la operación, con hablante y marca de tiempo.
3. Agrupa los motivos de todas las operaciones. Fusiona los duplicados que usan palabras distintas para lo mismo. Puedes usar las seis dimensiones del Modo 1 (producto, mensaje, proceso de venta, precio, competencia, contexto del cliente) como lente para agrupar.
4. Para cada motivo, separa lo que dijo el comprador de lo que muestra el patrón, y cuenta en cuántas operaciones aparece.
5. Señala las pérdidas por competidor y agrúpalas por competidor.
6. Escribe el informe.

## Forma del resultado

Un solo documento (`context/win-loss/MMAA-win-loss-sintesis.md`) con:

- **Resumen:** operaciones analizadas, ventana de tiempo, principales motivos de victoria y de pérdida. Si hay menos de 5 ganadas y 5 perdidas, dilo: los hallazgos son orientativos.
- **Tabla de motivos de pérdida:** motivo | dicho o mostrado por el patrón | número de operaciones | cita representativa con fuente y hablante | qué implica para marketing de producto.
- **Tabla de motivos de victoria:** las mismas columnas.
- **Desglose por competidor:** para cada competidor contra el que se perdió, el patrón, el punto de la operación en que se torció y el argumento que parece funcionar en contra.
- **Qué cambia esto:** los dos o tres movimientos de posicionamiento, mensaje o capacitación comercial que la evidencia sostiene.
- **Pendiente de comprobar:** lo que suena plausible y no se puede rastrear hasta el material.

## El estándar de evidencia

Cada motivo de las tablas cita al menos una fuente concreta: la operación (con su nombre en clave), la fecha de la llamada o la línea de la transcripción de la que sale, con el hablante. Si una afirmación no se puede rastrear hasta el material, no entra en el informe: va a la lista «Pendiente de comprobar». No deduzcas motivos que la evidencia no sostiene, márcalos `[INFERIDO]` si los mencionas, y no alises un hallazgo desordenado para que quede limpio. Describe los patrones como «asociado a», nunca como «causado por».
