---
name: follow-up-emails
description: 'Redacta el email de seguimiento después de una llamada de ventas: recoge lo que se habló, confirma quién hace qué y para cuándo, y mantiene vivo el deal. Entrega asunto, email completo en el tono y la longitud que elijas, notas de personalización, adjuntos sugeridos y momento de envío. Úsala tras una llamada de descubrimiento, una demo o al mandar una propuesta. Disparadores: "escribe el follow-up de la llamada", "email de seguimiento", "resumen post-llamada para el cliente", "manda los próximos pasos", "email después de la demo", "seguimiento de la propuesta", "follow-up email", "post-call email", "recap email". No es para analizar la llamada (usa /call-analysis).'
version: '1.0.0'
---

# Emails de seguimiento

Esta skill crea emails de seguimiento claros y bien estructurados que recogen los puntos clave de la conversación, confirman las tareas pendientes y mantienen el ritmo del deal después de una llamada de ventas.

## Antes de empezar

Lee, por este orden:
1. La fuente de la llamada. Lo mejor es el análisis de `/call-analysis` guardado en `outputs/ventas/`. Si no lo hay, la transcripción en `context/transcripciones/` (o en la carpeta del proyecto si la llamada es de un cliente concreto). Si tampoco, las notas que te pase la persona usuaria. Sin ninguna de las tres, pide los puntos clave: nunca inventes lo que se habló.
2. `context/messaging/`: pitch, propuesta de valor y CTA, para que el email diga lo mismo que el resto de la marca.
3. `context/brand/`: voz y tono.
4. `context/positioning/`: en qué te diferencias, si el email tiene que tocar alternativas.
5. `context/docs/pruebas-y-casos.md`: solo si vas a citar un caso o una cifra propia.

Si falta `context/messaging/`, dilo y ofrece `/messaging`. Si falta la voz, ofrece `/tov-guidelines`. Puedes redactar igualmente, pero avisa de que el tono es provisional.

Antes de escribir confirma en una línea el escenario (descubrimiento, demo, propuesta u otro), el tono, la longitud y el énfasis. Si son varios emails (por ejemplo, uno por cada persona que estuvo en la llamada), enseña antes un plan corto con cada destinatario y el ángulo de cada email, y espera el visto bueno.

## Objetivo

Convertir lo que salió en la llamada en un email claro y convincente que refuerce el valor, confirme los próximos pasos y haga que el deal siga avanzando.

## Estructura del email

### 1. Apertura personalizada
Un saludo breve que reconozca la conversación.

Buenos ejemplos:
- "Gracias por sacar un rato hoy."
- "Me alegró hablar contigo esta tarde."
- "Te agradezco la franqueza de antes."

Evita:
- El genérico "Espero que estés bien".
- Agradecimientos exagerados.
- Repetir lo obvio ("Como hablamos...").

### 2. Próximos pasos
La parte más importante: las tareas claras.

Formato dentro del email (texto normal, sin negritas ni títulos con almohadilla, porque es un email):
```
Por tu parte:
- [Acción 1], para el [fecha]
- [Acción 2], para el [fecha]

Por la mía:
- [Acción 1], para el [fecha]
- [Acción 2], para el [fecha]
```

Pautas:
- Empieza por sus tareas (eso crea compromiso).
- Concreta qué y cuándo.
- Máximo 2 a 4 tareas en total.
- Fechas claras pero razonables.

### 3. Resumen de la conversación
Un repaso ordenado de lo que se habló.

Bloques que incluir:

Retos que salieron:
- Los dolores principales que mencionó.
- El impacto de esos retos.
- Lo que marca la urgencia o los plazos.

Objetivos que identificasteis:
- Los resultados que quiere conseguir.
- Los criterios de éxito que mencionó.
- Las áreas prioritarias.

Soluciones que se hablaron:
- Cómo responde tu solución a sus necesidades.
- Las funciones o capacidades más relevantes para su caso.
- En qué te diferencias de las alternativas.

Usa sus palabras y su terminología. Si citas algo que dijo, que sea textual y salga de la transcripción.

### 4. Cierre
Una despedida breve con una llamada a la acción clara.

Buenos cierres:
- "Nos vemos en la siguiente llamada del [fecha]."
- "Si cambia algo o te surge una duda, dímelo."
- "Si quieres hablar antes, escríbeme."

## Opciones de personalización

### Tono

Formal:
- Frases completas y bien construidas.
- Lenguaje profesional.
- Formato estructurado.
- Para perfiles de dirección o primeros contactos.

Cercano:
- Lenguaje de conversación.
- Más ligero.
- Para relaciones ya hechas.

Persuasivo:
- Pone el foco en el valor y la urgencia.
- Llamadas a la acción más fuertes.
- Más lenguaje de venta.
- Para cuando el deal necesita empuje.

### Longitud

Breve (150 a 200 palabras):
- Solo próximos pasos.
- Una línea de resumen de la conversación.
- Para perfiles de dirección muy ocupados o seguimientos rápidos.

Estándar (200 a 350 palabras):
- La estructura completa con todos los bloques.
- Detalle equilibrado.
- Para la mayoría de seguimientos.

Detallado (350 a 500 palabras):
- Resumen completo.
- Contexto y valor adicionales.
- Para deals complejos o con varias personas implicadas.

### Énfasis

Centra el email en un área concreta:
- Retos: los dolores que salieron.
- Soluciones: cómo respondes a sus necesidades.
- Próximos pasos: acción y ritmo.
- Valor: retorno e impacto en el negocio (solo con cifras de `context/docs/pruebas-y-casos.md` o del propio cliente; si no hay, se dice en cualitativo).

## Plantillas por escenario

### Después de una llamada de descubrimiento
```
Asunto: [Empresa] · resumen de la llamada y próximos pasos

Hola [Nombre]:

Gracias por la conversación de hoy. Me quedo con lo que contaste de [reto principal] y de cómo afecta a [resultado de negocio].

Por tu parte:
- [Su acción], para el [fecha]

Por la mía:
- [Tu acción], para el [fecha]

Lo que me llevo de la llamada:
- [Reto 1 y su impacto]
- [Reto 2 y su impacto]
- [Objetivo que mencionó]

Por lo que me contaste, creo que [tu solución] te puede ayudar con [beneficio concreto]. Para la próxima llamada te llevo [entregable].

Hablamos pronto,
[Tu nombre]
```

### Después de una demo
```
Asunto: [Empresa] · demo y materiales

Hola [Nombre]:

Me gustó enseñaros [producto] a ti y a [otras personas] hoy.

Lo que vimos:
- [Función 1] y cómo responde a [su necesidad]
- [Función 2] y su efecto en [su objetivo]
- [Función 3] para [caso de uso concreto]

Por tu parte:
- [Su acción], para el [fecha]

Por la mía:
- [Tu acción], para el [fecha]

Materiales:
- [Enlace a la grabación, la presentación o los materiales]
- [Enlace a un caso relevante]

Si te surgen dudas mientras lo piensas, aquí estoy.

Un saludo,
[Tu nombre]
```

### Seguimiento de una propuesta
```
Asunto: [Empresa] · propuesta y próximos pasos

Hola [Nombre]:

Te adjunto la propuesta que comentamos. En resumen:

Inversión:
- [Resumen del precio]
- [Condiciones de pago, si aplica]

Calendario:
- [Plazo de implantación]
- [Hitos principales]

Por tu parte:
- Revisarla y mandarme tus comentarios antes del [fecha]

Por la mía:
- [El seguimiento que vayas a hacer]

Si quieres que la repasemos juntos, dímelo.

Un saludo,
[Tu nombre]
```

## Pautas de calidad

### Que se lea de un vistazo
- Frases de entrada cortas y viñetas.
- Párrafos cortos.
- Lo importante, arriba.
- Sin negritas de adorno ni títulos con almohadilla: es un email y pasa la regla anti-IA.

### Que sea preciso
- Recoge lo que se habló de verdad.
- Usa su lenguaje y su terminología.
- Revisa nombres y detalles.
- No adornes ni vendas de más.

### Que cree compromiso
- Deja claro quién hace qué.
- Pon fechas concretas.
- Próximos pasos claros.
- Expectativas realistas.

### Que aporte valor
- Incluye recursos relevantes (casos reales de `context/docs/pruebas-y-casos.md`, nunca inventados).
- Adelántate a sus preguntas.
- Da el contexto útil.
- Ponle el trabajo fácil.

## Formato de salida

Cuando redactes un email de seguimiento, entrega:

1. Asunto: claro y específico.
2. Email completo: con todos los bloques y el formato de arriba.
3. Notas de personalización: qué has adaptado y por qué (con la frase de la llamada en la que te basas).
4. Adjuntos sugeridos: qué mandar con el email.
5. Momento de envío: cuándo mandarlo para que lo lea (en general, el mismo día de la llamada).

## Relación con otras skills

- Usa la salida de `/call-analysis` como materia prima del email.
- Aplica lo que salga de `/powerful-framework` para afinar el mensaje (por ejemplo, reforzar el coste de no hacer nada si esa dimensión está floja).
- Si escribes a varias personas de la misma cuenta, pasa a `/multithread-outreach` para las variantes por persona.
- Para personalizar con datos de la persona y la empresa, tira de `/prospect-research` o del perfil de `/company-context` si existen.

## Al terminar

- Guarda el borrador en `outputs/ventas/MMAA-follow-up-<empresa>.md` (ej. `1126-follow-up-acme.md`). Si la llamada es de un proyecto o cliente concreto, guárdalo en la carpeta de ese proyecto y no mezcles su contexto con el de otros.
- Evidencia: todo lo que el email dice que se habló tiene que estar en la transcripción o en las notas. Las cifras propias salen solo de `context/docs/pruebas-y-casos.md`. Lo que sea suposición tuya va en las notas de personalización marcado `[INFERIDO]`, nunca dentro del email como si se hubiera dicho.
- Datos personales: en el archivo guardado, deja los datos de contacto como `[NOMBRE]`, `[EMAIL]` o `[TELÉFONO]` si la persona usuaria no quiere guardarlos, y enmascara siempre cualquier dato de clientes finales que saliera en la llamada (regla `.claude/rules/pii-redaction.md`).
- Antes de entregarlo, repasa el email contra `.claude/rules/escritura-sin-ia.md` (o pásale `/anti-ai-slop`): sin negritas de adorno, sin emojis, sin rayas largas, sin «no es X, es Y» ni el resto de estructuras de esa lista.
- La skill solo redacta. El envío lo hace la persona usuaria.
- Siguiente paso: `/powerful-framework` para actualizar la cualificación del deal con lo nuevo, o `/call-analysis` si todavía no has analizado la llamada.
