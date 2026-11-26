---
name: powerful-framework
description: 'Aplica el framework de cualificación POWERFUL a un deal: puntúa de 1 a 5 cada una de sus ocho dimensiones (dolor, coste de oportunidad, deseos, influencia de dirección, presupuesto, miedo a fallar, confianza y detalles), calcula la salud de la oportunidad sobre 40, detecta los huecos de información y arma un plan de acción con responsable y fecha. Úsala al cualificar un deal, revisar el pipeline o preparar coaching. Disparadores: "cualifica este deal", "puntúa la oportunidad", "qué nos falta saber de esta cuenta", "scorecard POWERFUL", "está sano este deal", "revisión del pipeline", "deal qualification", "POWERFUL scorecard", "qualify this deal". No es para analizar una sola llamada (usa /call-analysis).'
version: '1.0.0'
---

# Framework POWERFUL

Esta skill aplica el framework de cualificación POWERFUL para analizar y cualificar oportunidades de venta de forma sistemática, y asegurarte de que tienes la información que hace falta para cerrar.

## Antes de empezar

Lee, por este orden:
1. Todo lo que haya de esa cuenta: análisis de `/call-analysis` en `outputs/ventas/`, transcripciones en `context/transcripciones/` (o en la carpeta del proyecto si es un cliente concreto) y las notas que te pase la persona usuaria.
2. `context/icp/`: para ver si la cuenta se parece al cliente ideal o cae en el perfil que conviene evitar.
3. `context/win-loss/`: para comparar el deal con los patrones de por qué se gana y se pierde.
4. `context/competitors/`: si hay un competidor en juego.
5. Si existe un perfil de la empresa hecho con `/company-context`, léelo.

Si falta `context/icp/`, avisa y ofrece `/icp-research`. Si falta `context/win-loss/`, ofrece `/win-loss`. Puedes puntuar igualmente, pero dilo en el resumen.

Si no hay ninguna fuente de la cuenta, pregunta lo básico (empresa, fase, con quién habéis hablado, qué sabéis) antes de puntuar. No rellenes dimensiones con suposiciones.

Plan primero: si vas a revisar varios deals a la vez, enseña antes la lista de cuentas y las fuentes que tienes de cada una, y espera el visto bueno. Para un solo deal basta con confirmar la cuenta y las fuentes en una línea.

## Objetivo

Usar el framework POWERFUL para valorar la salud del deal, identificar huecos de información y crear planes de acción que hagan avanzar la oportunidad en el pipeline.

## El framework POWERFUL

Cada letra es una dimensión de la información que necesitas del deal:

### P · Pain (dolor)
Dolores, retos y frustraciones del cliente.

Preguntas clave:
- ¿Qué problemas concretos intentan resolver?
- ¿Desde cuándo los tienen?
- ¿Qué les ha hecho buscar una solución ahora?
- ¿Quién más en la organización sufre ese dolor?

Qué recoger:
- Citas textuales del cliente describiendo sus retos.
- Gravedad de cada dolor (de 1 a 10).
- Impacto en su día a día y en los resultados de negocio.

### O · Opportunity Cost (coste de oportunidad)
Lo que cuesta no hacer nada; impacto económico y de negocio.

Preguntas clave:
- ¿Qué pasa si no resuelven el problema?
- ¿Cuál es el impacto económico de seguir como están?
- ¿Hay riesgos regulatorios, competitivos u operativos?
- ¿Qué oportunidades están perdiendo por no actuar?

Qué recoger:
- Coste de no actuar cuantificado (euros, tiempo, riesgo), siempre con la frase del cliente que lo sostiene.
- Presión de plazos o fechas límite.
- Amenazas competitivas si retrasan la decisión.

### W · Wants, Needs, Desires (deseos y necesidades)
Los objetivos y aspiraciones que el cliente dice tener.

Preguntas clave:
- ¿Qué es el éxito para ellos?
- ¿Qué es imprescindible y qué es deseable?
- ¿Qué haría por ellos la solución ideal?
- ¿Cómo miden el éxito?

Qué recoger:
- Requisitos y criterios explícitos.
- Resultados a los que aspiran.
- Métricas de éxito con las que van a evaluar.

### E · Executive Level Influence (influencia de dirección)
Quién decide, qué papel tiene cada uno y qué opina.

Preguntas clave:
- ¿Quién toma la decisión final?
- ¿Quién influye en la decisión?
- ¿Quién puede bloquear el deal o defenderlo?
- ¿Qué le importa a cada persona?

Qué recoger:
- Mapa de las personas implicadas (por cargo).
- El papel de cada una en la compra.
- Motivaciones y preocupaciones individuales.
- Dinámicas políticas y alianzas.

### R · Resources/Budget (recursos y presupuesto)
Presupuesto, consideraciones económicas y reparto de recursos.

Preguntas clave:
- ¿Tienen presupuesto asignado?
- ¿Qué rango de inversión esperan?
- ¿Quién controla el presupuesto?
- ¿Han comprado soluciones parecidas antes?

Qué recoger:
- Importe o rango de presupuesto.
- Quién lo controla y cómo se aprueba.
- Otras prioridades que compiten por el mismo dinero.
- Expectativas o límites de precio.

### F · Fear of Failure (miedo a fallar)
Preocupaciones, riesgos que perciben y lo que dispara objeciones.

Preguntas clave:
- ¿Qué podría salir mal en este proyecto?
- ¿Han probado soluciones parecidas? ¿Qué pasó?
- ¿Qué les haría dudar?
- ¿Qué es un fracaso para ellos?

Qué recoger:
- Preocupaciones y objeciones concretas.
- Malas experiencias anteriores con proveedores.
- Tolerancia al riesgo y ganas de cambio.
- Miedos de las personas implicadas (carrera, reputación, trastorno del día a día).

### U · Unequivocal Trust (confianza)
Señales de confianza, estado de la relación, quién os recomendó y franqueza.

Preguntas clave:
- ¿Cómo nos encontraron?
- ¿Tenemos contactos en común o referencias?
- ¿Cuánta información nos están dando?
- ¿Les hemos aportado valor ya?

Qué recoger:
- Fuente de la recomendación o camino de contacto.
- Nivel de transparencia en las conversaciones.
- Momentos o logros que generaron confianza.
- Valoración de la fuerza de la relación.

### L · Little Things (detalles)
Detalles y preferencias que importan.

Preguntas clave:
- ¿Cómo prefieren comunicarse?
- ¿Limitaciones de agenda o de zona horaria?
- ¿Qué terminología usan?
- ¿Intereses personales o puntos para conectar?

Qué recoger:
- Preferencias de comunicación (email, teléfono, videollamada).
- Fechas clave (cierre del año fiscal, temporadas fuertes).
- Detalles personales que ayudan a conectar.
- Normas culturales u organizativas.

## Puntuación del deal

Puntúa cada dimensión de 1 a 5:

| Puntuación | Significado |
|-------|---------|
| 1 | Sin información |
| 2 | Información básica, huecos importantes |
| 3 | Información suficiente, algunas incógnitas |
| 4 | Información sólida, huecos menores |
| 5 | Información completa y verificada |

La puntuación mide cuánto sabes y cómo de verificado está, y cada nota lleva la fuente que la justifica. Si una dimensión se apoya en una suposición, no pasa de 2 y va marcada `[INFERIDO]`.

Salud de la oportunidad (suma de las ocho, sobre 40):
- 35-40: oportunidad fuerte, probabilidad de cierre alta.
- 25-34: oportunidad sólida, necesita atención en las áreas flojas.
- 15-24: oportunidad en riesgo, huecos importantes que cubrir.
- Menos de 15: oportunidad sin cualificar; replantéala o descártala.

## Plantilla de análisis de huecos

Para cada dimensión con menos de 4:

1. Situación actual: ¿qué sabemos?
2. Hueco: ¿qué falta?
3. Riesgo: ¿cómo amenaza este hueco al deal?
4. Acción: ¿qué vamos a hacer para cubrirlo?
5. Responsable: ¿quién se encarga?
6. Plazo: ¿para cuándo?

## Formato de salida

Cuando analices un deal, entrega:

1. Resumen del deal: un párrafo con la visión general de la oportunidad.
2. Scorecard POWERFUL: puntuación de cada dimensión con una justificación breve y su fuente.
3. Salud general: puntuación total y valoración según los tramos de arriba.
4. Los 3 huecos principales: los que más ponen en riesgo el deal.
5. Plan de acción: próximos pasos concretos para reforzar el deal, con responsable y fecha.
6. Señales de alarma: avisos o preocupaciones.

## Relación con otras skills

- Usa `/call-analysis` para sacar los datos POWERFUL de cada transcripción.
- Lleva lo que salga a `/follow-up-emails` para afinar el mensaje (por ejemplo, reforzar el coste de no hacer nada si esa dimensión está floja).
- El mapa de personas implicadas (E) orienta la estrategia de `/multithread-outreach`.
- Los huecos te dan las preguntas de cualificación para la próxima llamada y para `/cold-call-scripts`.

## Al terminar

- Guarda el scorecard en `outputs/ventas/MMAA-powerful-<empresa>.md` (ej. `1126-powerful-acme.md`). Si es un cliente o proyecto concreto, en la carpeta de ese proyecto. Si ya existe un archivo actual sin fecha para ese deal, propón el cambio en ese archivo en vez de crear otro.
- Evidencia: cada puntuación cita su fuente (análisis, transcripción con hablante o nota de la persona usuaria). Las citas de llamadas van textuales y con hablante. Lo que sea suposición va marcado `[INFERIDO]`. No supongas presupuesto, competidor ni plazos que nadie dijo.
- Datos personales: el mapa de personas va por cargo; enmascara emails, teléfonos y cualquier dato de clientes finales (regla `.claude/rules/pii-redaction.md`).
- Siguiente paso: `/follow-up-emails` para mover el siguiente paso del plan, o `/battlecards` si el deal tiene un competidor delante.
