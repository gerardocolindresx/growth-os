---
name: goals
description: 'Convierte un objetivo con el que alguien ya se ha comprometido (un plan del consejo, un plan anual, un contrato) en un plan que el equipo puede medir: KPIs en tres niveles con un guardarraíl para cada uno, una línea base con datos reales, un ritmo mensual que tiene en cuenta el retraso y la estacionalidad, y dos o tres canales elegidos según cómo busca y compra tu ICP. Escribe context/goals/MMAA-scope.md y context/goals/measurement.md. Nunca se inventa el objetivo. Úsala cuando digas "fija nuestros objetivos", "cuáles son nuestros KPIs", "objetivo de ingresos y ritmo", "qué canales y con qué objetivos", "escribe el archivo de alcance", "vamos bien para llegar", "set our goals" o "what are our KPIs". Va después de /funnel-strategy. No es para diseñar las etapas del embudo (usa /funnel-strategy).'
version: '1.0.0'
---

# Objetivos

Todo el trabajo de marketing posterior debería partir de `context/goals/`. Esta skill lo rellena. Toma una cifra con la que alguien ya se ha comprometido y saca qué medir, dónde estás hoy, a qué ritmo tienes que ir cada mes y qué canales van a tirar del carro, para que cualquiera sepa el día 10 de cada mes si vais bien.

**Nunca se inventa el objetivo.** Sin una cifra comprometida, no hay ejecución: pídela.

## Antes de empezar

- Lee estos archivos si existen:
  - `context/goals/MMAA-funnel.md` (de `/funnel-strategy`): etapas y tasas de conversión.
  - `context/icp/`: dónde buscan, comparan y deciden los compradores. Los canales salen de aquí.
  - `context/goals/`: un archivo de alcance o `measurement.md` anterior que esta ejecución actualiza.
  - `context/docs/pruebas-y-casos.md`: única fuente de cifras propias para las líneas base cuando no hay CRM.
  - `context/company/`: contexto del negocio, equipo y presupuesto.
- Si falta el embudo, dilo y ofrece `/funnel-strategy`. Si falta `context/icp/`, dilo y ofrece `/icp-research`: sin él no se pueden justificar los canales. Puedes seguir y marcar los huecos, pero nunca inventes ese contexto.
- Si trabajas para un cliente, todo lo que lees y escribes va en `active-projects/<cliente>/context/` en lugar de `context/`.
- Plan primero: antes de calcular nada, enseña un plan corto (el objetivo tal como lo has entendido y su fuente, el modo, qué datos tienes y cuáles faltan, qué archivos vas a crear) y espera el visto bueno.

## Cuándo usarla

- El último paso de la carpeta `context/`, después de `/funnel-strategy`.
- Un año fiscal nuevo, un plan nuevo o un contrato nuevo.
- Cuando alguien pregunta «¿a qué cifra vamos de verdad, y por qué canales?».

No la uses para diseñar las etapas del embudo (`/funnel-strategy`), ni para objetivos de tracción antes de que el producto tenga una forma repetible de ganar clientes.

## Dos modos

Pregunta una vez y sigue.

| | Modo empresa | Modo encargo |
|---|---|---|
| Quién | Marketing interno, fundador, responsable de marketing | Consultor o agencia, por cliente |
| El objetivo sale de | Plan del consejo, plan anual, objetivo de ingresos | Contrato, propuesta firmada, alcance del encargo |
| La línea base sale de | Tu CRM, últimos 12 meses | El CRM, la analítica y los informes del cliente |

En modo encargo todo va en la carpeta del cliente (`active-projects/<cliente>/context/goals/`).

## Entradas

**Obligatoria:** el objetivo, con fecha y fuente.

**Recomendadas:**
- una exportación del CRM de los últimos 12 meses (quita antes nombres y emails; quédate solo con agregados)
- `context/goals/MMAA-funnel.md` de `/funnel-strategy`, para las etapas y las tasas de conversión
- `context/icp/`, para saber dónde buscan, comparan y deciden los compradores
- informes de analítica o de anuncios, para los números de tráfico y de canal

Si faltan entradas, la ejecución sigue. Marca cada hueco como `[PENDIENTE: conseguir X]` y di qué lo rellenaría.

**Rutas.** Escribe `context/goals/MMAA-scope.md` y `context/goals/measurement.md`.

## Pasos

1. **Fija el objetivo.** Cítalo con su fuente: «450.000 € de ingresos nuevos antes del 31 de agosto de 2027 (plan anual, diapositiva 4)». Mantén los rangos y escenarios tal como vengan. Pregunta cuánto riesgo acepta el negocio y con qué rapidez necesita resultados. Eso pone techo a lo agresivo que puede ser el ritmo.
2. **Elige un solo foco** para este periodo: pipeline, clientes nuevos, activación, retención, expansión o un lanzamiento. Un equipo que empuja todos los números a la vez no mueve ninguno.
3. **Fija los KPIs en tres niveles,** tres por nivel como mucho:
   - **Resultado:** el objetivo en sí.
   - **Palancas:** los dos o tres números del foco que llevan al resultado, sacados del embudo (oportunidades cualificadas y tasa de cierre para pipeline; tasa de activación para activación).
   - **Actividad:** lo que el equipo controla semana a semana, uno por canal.
4. **Dale a cada KPI de palanca y de actividad un guardarraíl:** el número que no debe empeorar mientras empujas el otro. Volumen de leads frente a calidad de leads. Volumen de envíos frente a bajas. Descuentos frente a tasa de cierre.
5. **Fija las líneas base.** El número de hoy para cada KPI, de su fuente real, con el recuento en el que se apoya. Con menos de 20 operaciones, o menos de seis meses de historia, el número da una dirección y no un hecho: dilo junto al número. Un canal nuevo no tiene línea base. Dale un presupuesto de prueba en lugar de un objetivo.
6. **Calcula la brecha y reparte el ritmo.** La brecha es el objetivo menos el punto al que llega el ritmo actual. Llévala hacia atrás por las tasas de conversión del embudo hasta el volumen que hace falta cada mes. Reparte el ritmo con:
   - el retraso del ciclo de venta (el pipeline va un ciclo típico por delante de los ingresos)
   - la estacionalidad según la historia de la propia empresa
   - una rampa para los canales nuevos
   - escenarios bajo, medio y alto

   No metas el trabajo para cerrar la brecha en el último mes, donde ya no da tiempo a que aterrice.
7. **Elige canales según el comportamiento del ICP.** A partir de `context/icp/`, lista dónde buscan, comparan y deciden los compradores. Quédate con dos o tres canales. Dale a cada uno una tarea, una métrica y el KPI de actividad que le toca, y nombra la restricción que probablemente le pondrá techo (presupuesto, personas, contenido, capacidad comercial). Cada canal debe poder rastrearse hasta una línea del archivo del ICP, nunca a la costumbre.
8. **Escribe `measurement.md`.** Una entrada por KPI y guardarraíl: la fuente, la regla exacta de recuento, la cadencia y el responsable. Un KPI sin fuente posible pasa a preguntas abiertas.
9. **Pasa el testigo** en tres líneas: el objetivo y la brecha, el foco y sus palancas, los canales.

## Forma del resultado

`MMAA-scope.md`:
1. Objetivo con su fuente, y la brecha.
2. Foco.
3. Tabla de KPIs: nivel, KPI, guardarraíl, línea base (con recuento), objetivo.
4. Tabla de ritmo mensual con escenarios bajo, medio y alto.
5. Canales: tarea, métrica, restricción, evidencia del ICP.
6. Preguntas abiertas.

`measurement.md`: KPI, fuente, regla de recuento, cadencia, responsable.

## Cómo se ve un buen resultado

- El objetivo está citado, nunca estimado.
- Cada KPI tiene guardarraíl, línea base y fuente.
- Las muestras pequeñas se señalan una vez.
- El ritmo respeta el retraso y la estacionalidad en lugar de ir en línea recta hasta el objetivo.
- Nadie tiene que preguntar cómo se cuenta un número.

## Errores que evitar

- Inventar o «sugerir» el objetivo.
- Usar tasas como resultado. El resultado es un total, como ingresos o clientes.
- KPIs sin guardarraíl, que acaban manipulados.
- Canales elegidos porque el equipo ya los usa y sin mirar si los usan los compradores.
- Datos personales en los archivos guardados.

## Cadena sugerida

El último paso: `/company-context` → `/icp-research` → `/competitor-research` → `/win-loss` → `/expert-pov` → `/tov-guidelines` → `/brand-kit` → `/positioning` → `/messaging` → `/funnel-strategy` → **goals**.

## Al terminar

- Guarda `context/goals/MMAA-scope.md` y `context/goals/measurement.md` (o en `active-projects/<cliente>/context/goals/` si es un cliente). `measurement.md` es el archivo actual sin fecha: si ya existe, propón los cambios en él en lugar de crear otro y espera confirmación.
- Evidencia: el objetivo va citado con su fuente; cada línea base, con su fuente y su recuento. Las cifras propias salen solo de los datos que dé el usuario o de `context/docs/pruebas-y-casos.md`. Lo estimado se marca `[INFERIDO]` y lo que falta, `[PENDIENTE: conseguir X]`. Ningún nombre, email ni teléfono de clientes en los archivos guardados (`.claude/rules/pii-redaction.md`).
- Siguiente paso: con los cimientos completos, pasa a las skills de ejecución del canal elegido (por ejemplo `/content-strategy` o `/aeo-strategy`) y vuelve a esta skill cada mes para comprobar si vais bien.
