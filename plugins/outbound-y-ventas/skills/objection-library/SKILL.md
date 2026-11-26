---
name: objection-library
description: 'Saca todas las objeciones que plantean los clientes potenciales en tu conjunto de llamadas de ventas, las ordena por frecuencia, las recoge con las palabras del cliente y las etiqueta según la fase del funnel. También registra cómo responde hoy el equipo y si funciona, y propone respuestas basadas en lo que ya funciona en las llamadas ganadas. Úsala para montar o actualizar el manejo de objeciones o cuando tienes muchas grabaciones y nadie las ha escuchado. Disparadores: "qué objeciones nos ponen", "biblioteca de objeciones", "manejo de objeciones", "haz un documento de respuestas", "qué está frenando los deals", "formación de ventas a partir de llamadas", "objection handling", "objection library", "rebuttal doc". No es para analizar una llamada (usa /call-analysis) ni para por qué se gana o pierde (usa /win-loss).'
version: '1.0.0'
---

# Biblioteca de objeciones

## Qué hace

Lee todas tus conversaciones de venta y devuelve una biblioteca ordenada de las objeciones que los clientes potenciales plantean de verdad: cada una en el lenguaje del cliente, contada por frecuencia y etiquetada con la fase del funnel en la que aparece. También registra cómo responde hoy el equipo y si esa respuesta suele hacer avanzar el deal.

La clave es la cobertura. Los equipos suelen montar el manejo de objeciones con las tres o cuatro que más dolieron últimamente. Esta skill te da el conjunto completo, ponderado por lo frecuente que es cada objeción en realidad.

## Antes de empezar

Lee:
1. Las transcripciones de llamadas en `context/transcripciones/` (o en la carpeta del proyecto si son de un cliente concreto). Lo ideal es cubrir todo el funnel, del descubrimiento a la negociación.
2. Análisis previos de `/call-analysis` en `outputs/ventas/`, si los hay.
3. `context/win-loss/`: notas de deals perdidos y ganados, para saber qué llamadas acabaron bien.
4. `context/positioning/` y `context/competitors/`: para cruzar cada objeción con tu posicionamiento y con los competidores que aparecen.
5. `context/messaging/`: para que las respuestas propuestas digan lo mismo que el resto de la marca.

Otras fuentes útiles si la persona usuaria las tiene: notas de objeciones del equipo comercial, llamadas de soporte u onboarding donde salgan dudas de antes de la compra, y notas de deals perdidos.

Si no hay transcripciones, dilo: esta skill necesita llamadas reales. Si falta `context/positioning/`, ofrece `/positioning`; si falta `context/win-loss/`, ofrece `/win-loss` (sin él no podrás saber qué respuestas funcionan en las llamadas ganadas).

Datos personales, antes de procesar: aplica `.claude/rules/pii-redaction.md` a todas las transcripciones. Enmascara nombres de clientes finales, emails, teléfonos y números de cuenta. Conserva cargos, empresa, fase, productos, competidores y las palabras exactas.

Plan primero: enseña cuántas llamadas vas a incluir, de qué periodo, qué fases del funnel cubren y si vas a trabajar por lotes. Espera el visto bueno.

### Si son muchas llamadas

Para ordenar las objeciones con honestidad hay que oírlas todas y contarlas sobre el conjunto entero. Si todas las transcripciones caben en una sola pasada, hazlo así. Si no caben, trabaja por lotes: de 8 a 10 llamadas cada vez, saca una lista parcial de objeciones por lote y, en una pasada final, junta las listas parciales y vuelve a ordenarlas.

## Proceso

1. Confirma el conjunto de llamadas y el periodo. Indica cuántas llamadas entran.
2. Lee todas las llamadas. Saca cada momento en que un cliente potencial plantea una preocupación, una duda o un bloqueo, ya sea como pregunta, como inquietud o como un no rotundo.
3. Une duplicados: la misma objeción de fondo dicha de tres formas es una sola entrada, y las variantes se guardan como ejemplos.
4. Cuenta en cuántas llamadas aparece cada objeción y etiqueta la fase del funnel.
5. Recoge cómo responde hoy el equipo a cada una y anota dónde la respuesta parece funcionar y dónde se queda corta.
6. Monta la biblioteca.

## Formato de salida

- Resumen: llamadas analizadas, periodo, principales objeciones por frecuencia y por fase del funnel.
- Tabla de objeciones: objeción (en palabras del cliente) | fase del funnel | número de llamadas | cita representativa con fuente | respuesta actual | qué tal parece funcionar.
- Huecos: objeciones sin una respuesta consistente o con una respuesta floja.
- Respuestas recomendadas: una respuesta propuesta para las objeciones principales, construida a partir de lo que ya funciona en las llamadas ganadas.

Plantilla de la tabla:

```
| Objeción (palabras del cliente) | Fase | Llamadas | Cita representativa | Respuesta actual | Cómo funciona |
|---|---|---|---|---|---|
| "[objeción]" | Descubrimiento | 7 de 23 | "[cita textual]" ([cargo], [transcripción], [mm:ss]) | [lo que responde el equipo] | Avanza / Se atasca / No se sabe |
```

## El estándar de evidencia

Cada objeción cita al menos un momento real de un cliente potencial, con su fuente (nombre de la llamada, fecha o línea) y el hablante. Usa las palabras del cliente, nunca una paráfrasis arreglada. Si la frecuencia no se puede contar con fiabilidad a partir del material, dilo en vez de inventar un número. Las respuestas recomendadas se construyen primero con respuestas que parecen funcionar en tus propias llamadas, antes que con otras sacadas de la práctica general; y cualquier respuesta sacada de la práctica general va marcada como tal (`[PRÁCTICA GENERAL]`).

## Al terminar

- Guarda la biblioteca en `outputs/ventas/MMAA-biblioteca-objeciones.md` (ej. `1126-biblioteca-objeciones.md`). Si es de un cliente o proyecto concreto, en la carpeta de ese proyecto. Si ya existe un archivo actual sin fecha de objeciones (por ejemplo en `context/win-loss/`), propón los cambios en ese archivo en vez de duplicarlo.
- Evidencia: citas textuales con hablante y fuente; lo que no se pueda contar o sostener va marcado `[INFERIDO]` o se quita. Las cifras propias que uses en las respuestas salen solo de `context/docs/pruebas-y-casos.md`.
- Datos personales: el archivo guardado lleva las citas ya enmascaradas.
- Las respuestas recomendadas son texto que el equipo va a decir: repásalas contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).
- Siguiente paso: `/battlecards` para llevar las objeciones ligadas a un competidor a su battlecard, y `/win-loss` si quieres entender qué objeciones acaban costando deals.
