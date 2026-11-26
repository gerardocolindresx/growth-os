---
name: ab-testing
description: 'Diseña tests A/B cuyos resultados te puedes creer. Escribe la hipótesis con una forma fija, puntúa el backlog por impacto, confianza y facilidad (ICE), calcula el tamaño de muestra por variante, fija la duración y la métrica de éxito antes del lanzamiento y limita cada variante a un solo cambio. Entrega un plan de test fechado y una entrada para el registro de experimentos. Úsala cuando digas "diseña un test A/B", "quiero testear este titular", "qué test hago primero", "cuánta muestra necesito", "cuánto tiempo dejo el test", "¿este resultado es significativo?", "A/B test", "split test" o "sample size". No es para decidir qué arreglar en la web (usa /website-score).'
version: '1.0.0'
---

# A/B testing

Diseña tests que den ganadores que aguanten después del lanzamiento. La disciplina es sencilla y casi siempre se salta: un solo cambio, un tamaño de muestra decidido de antemano, una duración fija y nada de mirar resultados antes de tiempo.

## Antes de empezar

Lee estos archivos de `context/` si existen:

- `context/goals/` (sobre todo `measurement.md`): para que la métrica de éxito sea una que el negocio ya sigue.
- `context/brand/` (y `DESIGN.md` si lo hay): tus tokens de marca, para que la variante cambie solo lo que se testea.
- `context/icp/`: para que la hipótesis se apoye en dolores reales del cliente.

Si falta `context/goals/`, dilo y ofrece `/goals` (o `/funnel-strategy` si tampoco están definidas las etapas del embudo). Puedes seguir si el usuario te da la métrica, pero no inventes cuál es la que importa.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<proyecto>/`) y su contexto. Nunca mezcles datos de un cliente con otro.

Plan primero: si te piden diseñar varios tests o priorizar un backlog, enseña antes un plan corto (qué has entendido, qué ideas vas a puntuar, qué archivos vas a crear) y espera el visto bueno.

## Cuándo usarla

- Para testear un titular, un CTA, la maquetación de la página de precios, un campo del formulario de alta o el asunto de un email.
- Para elegir cuál de varias ideas testear primero.

No hagas un test cuando el tráfico es demasiado bajo para llegar al tamaño de muestra en unos dos meses, cuando la idea no tiene ninguna observación detrás, cuando el cambio es barato de deshacer (lánzalo y observa) o cuando estarías cambiando varias cosas a la vez.

## Lo que necesitas

- La página o el flujo, y su tasa de conversión actual (la línea base).
- El tráfico mensual de esa página o flujo.
- La observación que hay detrás de la idea: analítica, un hallazgo de `/website-score`, comentarios de usuarios, objeciones de ventas.
- La métrica de negocio de `context/goals/`.

Si no tienes la línea base o el tráfico, pídelos. Sin los dos no se puede dimensionar el test, así que dilo en vez de suponer.

## Pasos

1. **Escribe la hipótesis** con esta forma: "Como hemos observado **{observación}**, creemos que **{un solo cambio}** provocará **{resultado, con dirección y tamaño}**, medido por **{métrica}**, en **{plazo}**." Todas las partes son obligatorias. *Produce: una hipótesis por idea.*
2. **Puntúa el backlog.** Da a cada idea una nota del 1 al 10 en impacto (cuánto mueve la métrica si es cierta), confianza (cuánto de seguro estás) y facilidad (lo rápido que se lanza y se mide). Multiplica las tres. Testea primero la más alta y no tengas más de uno o dos tests a la vez por fuente de tráfico. *Produce: una lista ordenada.*
3. **Dimensiona el test** con la tabla de abajo o con cualquier calculadora de tamaño de muestra online al 80 % de potencia y 95 % de confianza. Divide por el tráfico diario por variante para sacar la duración. Si salen más de dos meses, no se testea. *Produce: un tamaño de muestra y una duración.*
4. **Comprométete antes.** Deja por escrito el tamaño de muestra, la fecha de fin, la métrica principal, dos o tres métricas secundarias y una o dos métricas de control (guardrails) que no pueden empeorar (tasa de rebote, activación, ingreso por visitante). *Produce: un plan de test, fechado, antes del lanzamiento.*
5. **Diseña la variante.** El control se queda como está. La variante B cambia un solo elemento, con todo lo demás idéntico, incluidos colores, tipografías y espaciado. *Produce: una especificación o maqueta por variante.*
6. **Déjalo correr sin mirar.** Comprueba solo que los datos llegan y que los eventos se disparan. No leas resultados hasta llegar al tamaño de muestra. *Produce: una ejecución limpia.*
7. **Da el resultado.** Una p por debajo de 0,05 es un resultado; por encima es no concluyente, que no equivale a perdedor. Después pregúntate si la mejora compensa en términos reales y revisa las métricas de control. Un ganador que rompe una métrica de control es una pérdida. *Produce: ganador, perdedor o no concluyente, con el motivo.*
8. **Registra el aprendizaje**, se gane o se pierda: hipótesis, tamaño de muestra y fechas previstos y reales, resultado, mejora absoluta y relativa y qué testear después. Guárdalo todo en un único registro que se va ampliando. *Produce: una entrada del registro.*

### Tamaño de muestra por variante (80 % de potencia, 95 % de confianza, reparto 50/50)

| Conversión de base | Mejora que quieres detectar | Visitantes por variante |
|---|---|---|
| 10 % | 50 % | unos 550 |
| 10 % | 25 % | unos 2.200 |
| 5 % | 25 % | unos 4.700 |
| 3 % | 25 % | unos 8.400 |
| 1 % | 25 % | unos 26.000 |
| 1 % | 10 % | unos 150.000 |

## Cómo se ve un buen resultado

- La hipótesis nombra una observación real y un tamaño de efecto previsto.
- El plan se escribió y se fechó antes de que el test saliera en vivo.
- Con muchos tests, entre el 20 y el 30 % dan un ganador. Si salen muchos más, tus ideas son demasiado conservadoras; si salen muchos menos, no se apoyan en evidencia.

## Errores que evitar

- Parar el test en cuanto parece significativo. Así nacen los falsos ganadores.
- Cambiar titular, imagen y CTA a la vez y luego no saber cuál funcionó.
- Elegir la métrica de éxito después de ver los resultados.
- Ignorar las métricas de control: más clics con menos altas es una pérdida.
- Llamar fracaso a un test no concluyente y abandonar la idea sin dejar nota.

## Al terminar

Guarda el plan en `outputs/experimentos/MMAA-ab-test-<nombre>.md` (o en `active-projects/<proyecto>/outputs/experimentos/` si es para un cliente):

```
# Test A/B: <nombre>
Hipótesis: Como hemos observado ..., creemos que ... provocará ..., medido por ..., en ...
ICE: I _ x C _ x F _ = _
Línea base: _ %   Mejora a detectar: _ %   Muestra por variante: _   Duración: _ días (termina el <fecha>)
Métrica principal: ...   Secundarias: ...   De control: ...
Control: ...   Variante B (un cambio): ...
Resultado (tras la fecha de fin): ganador / perdedor / no concluyente, mejora, aprendizaje, siguiente test
```

Cuando haya resultado, añade la entrada al registro de experimentos. Si ya existe un archivo actual sin fecha (por ejemplo `outputs/experimentos/registro-experimentos.md`), propón la línea nueva en ese archivo en vez de crear otro.

Evidencia: la línea base, el tráfico y los resultados llevan su fuente (herramienta de analítica, fecha del dato). Cualquier cifra propia que se cite fuera del test sale de `context/docs/pruebas-y-casos.md`. Lo que sea una suposición, como el tamaño de efecto esperado, se marca `[INFERIDO]`.

Si el test incluye copy nuevo para publicar (un titular, un CTA), repásalo antes contra `.claude/rules/escritura-sin-ia.md` o con `/anti-ai-slop`.

Siguiente paso: si el ganador cambia la página, reescríbela con `/website-copy`; si el test sale no concluyente, vuelve a `/website-score` para buscar la siguiente hipótesis.
