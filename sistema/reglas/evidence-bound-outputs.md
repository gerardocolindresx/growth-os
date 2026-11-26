# Regla · resultados con evidencia (cita textual o menos confianza)

Cuando un resultado sale de una transcripción o de la grabación de una llamada (por ejemplo, con `/win-loss` o `/call-analysis`), cada afirmación, puntuación o recomendación lleva una cita textual (o casi textual) con el hablante. Si no la hay, baja la confianza. Nunca se inventa evidencia.

Si el resultado no sale de una transcripción, esta regla no aplica.

## La regla

1. Cada afirmación lleva su cita. Un motivo de ganar o perder, un tema extraído o una puntuación se apoyan en una cita de la transcripción con el hablante.
2. Se dice quién habla. "El comprador dijo…", "El comercial respondió…". Una cita sin hablante vale la mitad: las mismas palabras significan cosas opuestas en boca de quien compra y de quien vende.
3. Se añade la marca de tiempo si existe (`[12:34]`) o el número de turno.
4. Sin cita, menos confianza. Si la transcripción no respalda algo, se marca `[INFERIDO]` o `[ESTIMADO]`, o se quita. Nunca se fabrica una cita creíble, se presenta una paráfrasis como si fuera textual ni se da por hecho un dato de negocio (tamaño del deal, competidor, resultado) que la transcripción no dice.

## Formato de la cita

```
> "cita textual de la transcripción"
— Hablante (rol) [marca de tiempo si la hay]
```

En formato corto, dentro del texto:

> Dolor claro: el comprador le pone coste, "perdemos unas 15 horas a la semana con esto" (comprador, [08:12]).

## Casi textual sí, inventado no

Las transcripciones automáticas se comen palabras. Se puede limpiar una cita por una palabra perdida; si el cambio es más que mínimo, se marca `(limpiada)`. Lo que no se puede: poner una paráfrasis en boca del comprador, juntar tres frases en una sola "cita" o inventar una cita que "capte la idea". Siempre es mejor bajar la confianza que inventar.

## Cómo comprobarlo

Antes de entregar un resultado que sale de una transcripción: cada afirmación tiene su cita con hablante, ninguna paráfrasis va como textual, y lo que la transcripción no respalda está marcado `[INFERIDO]` o `[ESTIMADO]`, o se ha quitado.
