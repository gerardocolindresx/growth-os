---
name: call-analysis
description: 'Analiza la transcripción de una llamada de ventas con el framework POWERFUL y saca próximos pasos con responsable y fecha, hallazgos por dimensión con citas textuales y hablante, valoración de la oportunidad, riesgos, recomendaciones y huecos de información. Úsala al revisar una grabación, preparar coaching o cualificar un deal tras una llamada. Disparadores: "analiza esta llamada", "revisa la transcripción de ventas", "qué salió de la llamada con X", "próximos pasos de la llamada", "cualifica este deal con la llamada", "coaching de la llamada", "call analysis", "analyze this sales call", "call review". No es para puntuar el deal con todo lo que sabes (usa /powerful-framework) ni para patrones entre muchas llamadas (usa /objection-library o /win-loss).'
version: '1.0.0'
---

# Análisis de llamadas

Esta skill analiza transcripciones de llamadas de ventas para sacar ideas estratégicas, recoger los próximos pasos y valorar la salud de la oportunidad con el framework de cualificación POWERFUL.

## Antes de empezar

Lee, por este orden:
1. La transcripción. Búscala en `context/transcripciones/` (o en la carpeta de transcripciones del proyecto, si la llamada es de un cliente concreto en `active-projects/<proyecto>/`). Si la persona usuaria la pega en el chat, sirve igual. Comprueba quién habla en cada turno y la fecha: los resúmenes automáticos a veces confunden hablantes o fechas.
2. `context/icp/`: para ver si la cuenta encaja con el cliente ideal.
3. `context/competitors/`: para reconocer menciones a competidores.
4. `context/positioning/` y `context/messaging/`: para valorar si el discurso de la llamada encaja con el posicionamiento.
5. Si ya hay análisis anteriores de esa cuenta en `outputs/ventas/`, léelos para ver cómo ha evolucionado el deal.

Si falta `context/icp/`, avisa y ofrece `/icp-research`; el análisis se puede hacer, pero sin comparar con el cliente ideal. Si no hay transcripción, pídela: no analices a partir de recuerdos ni de un resumen sin hablantes.

Datos personales, antes de procesar nada: aplica `.claude/rules/pii-redaction.md`. Pasa una búsqueda de emails, teléfonos y números de cuenta o tarjeta, y enmascara nombres de clientes finales (pacientes, consumidores) como `[CLIENTE]`, `[CLIENTE-2]`. Conserva lo que el análisis necesita: nombre y rol de quien vende, empresa del cliente potencial, cargos, fase del deal, productos, competidores, las palabras dichas y las marcas de tiempo.

Plan primero: en una línea, confirma qué transcripción vas a analizar, de qué cuenta y en qué fase está, y dónde vas a guardar el análisis. Espera el visto bueno si hay más de una transcripción posible.

## Objetivo

Convertir transcripciones en bruto en resúmenes estructurados y accionables que recojan los puntos clave, identifiquen los próximos pasos y den una valoración objetiva de la oportunidad.

## Estructura del análisis

### 1. Próximos pasos
Las tareas claras que salen de la conversación.

Formato:
- Acción: qué tiene que pasar.
- Responsable: quién se encarga (nosotros o ellos).
- Plazo: cuándo.
- Prioridad: alta, media o baja.

Ejemplo:
```
1. [Nosotros] Mandar propuesta con opciones de precio · el viernes · Alta
2. [Ellos] Conseguir la aprobación de presupuesto de finanzas · la semana que viene · Alta
3. [Nosotros] Organizar demo con el equipo técnico · en 2 semanas · Media
```

### 2. Análisis POWERFUL

Saca hallazgos para cada dimensión:

#### Pain (dolor)
- ¿Qué retos o frustraciones mencionaron?
- Incluye citas textuales cuando las haya.
- Anota la gravedad y el impacto.

#### Opportunity Cost (coste de oportunidad)
- ¿Qué pasa si no lo resuelven?
- ¿Mencionaron plazos o fechas límite?
- ¿Impacto económico o de negocio de no hacer nada?

#### Wants, Needs, Desires (deseos y necesidades)
- ¿Qué resultados buscan?
- ¿Qué es el éxito para ellos?
- ¿Requisitos o criterios concretos?

#### Executive Level Influence (influencia de dirección)
- ¿Quién más participa en la decisión?
- ¿Cómo es el proceso de aprobación?
- ¿Salió alguna dinámica entre personas implicadas?

#### Resources/Budget (recursos y presupuesto)
- ¿Se habló de presupuesto?
- ¿Qué rango de inversión esperan?
- ¿Hay otras prioridades compitiendo por ese dinero?

#### Fear of Failure (miedo a fallar)
- ¿Qué preocupaciones u objeciones salieron?
- ¿Mencionaron malas experiencias anteriores?
- ¿Qué riesgos les preocupan?

#### Unequivocal Trust (confianza)
- ¿Cómo nos conocieron?
- ¿Fueron transparentes y abiertos?
- ¿Hubo momentos que generaron confianza?

#### Little Things (detalles)
- ¿Preferencias de comunicación?
- ¿Limitaciones de agenda?
- ¿Detalles personales o puntos para conectar?

Cada hallazgo lleva su cita textual con hablante y, si la transcripción las tiene, marca de tiempo:

> El cliente potencial nombró un coste concreto: "perdemos unas 15 horas a la semana con esto" (directora de operaciones, [08:12]).

Si una dimensión no tiene ninguna frase que la respalde, escribe "Sin información en esta llamada". No la rellenes con suposiciones.

### 3. Otros puntos clave
Temas importantes que no encajan en el framework:
- Requisitos técnicos.
- Menciones a competidores (cruza con `context/competitors/`).
- Lo que marca los plazos.
- Política interna.
- Necesidades de integración.

### 4. Valoración de la oportunidad
Una valoración objetiva de la salud del deal.

Escala:
- 0-40 %: fase temprana, muchas incógnitas.
- 40-60 %: en desarrollo, algo de validación.
- 60-80 %: prometedora, señales fuertes.
- 80-100 %: confianza alta, camino claro.

Valoración cualitativa: un párrafo que explique la puntuación con las frases de la llamada que la sostienen. La cifra es un juicio tuyo, así que va marcada `[INFERIDO]`.

### 5. Posibles riesgos
Señales de alarma o problemas que pueden frenar el deal:
- Objeciones sin resolver.
- Personas clave que faltan.
- Amenazas de la competencia.
- Plazos que no cuadran.
- Limitaciones de presupuesto.
- Huecos técnicos.

### 6. Recomendaciones
De 3 a 5 recomendaciones accionables a partir del análisis:
- Qué hacer ahora.
- Qué aclarar.
- A quién más implicar.
- Cómo responder a las preocupaciones.
- Cómo acelerar el deal.

## Requisitos de calidad de la transcripción

### Mínimos
- Al menos 5 minutos de conversación con contenido.
- Hablantes identificables (no solo notas de una parte).
- Formato legible.
- Conversación de venta de verdad (no solo charla administrativa).

Si la transcripción no llega a estos mínimos, dilo antes de analizar y pregunta si seguir.

### Qué señalar
- Cuando algo no está claro o es ambiguo.
- Cuando parece que falta contexto importante.
- Cuando cuesta distinguir a los hablantes.
- Cuando la calidad del audio ha estropeado la transcripción.

## Pautas de análisis

### Objetividad
- Cuenta lo que se dijo, no lo que te gustaría que se hubiera dicho.
- Incluye señales positivas y negativas.
- No sobreinterpretes frases vagas.
- Señala la incertidumbre cuando la haya.

### Concreción
- Usa citas textuales siempre que puedas, con hablante.
- Incluye números, fechas y cargos concretos.
- Remite a momentos concretos de la conversación.
- Evita resúmenes genéricos.

### Que sea accionable
- Cada hallazgo se conecta con una acción posible.
- Prioriza lo que hace avanzar el deal.
- Céntrate en lo que se puede verificar o resolver.
- Destaca lo que tiene fecha.

### Honestidad con los huecos
- Anota lo que no se habló y debería haberse hablado.
- Identifica las preguntas que no se hicieron.
- Señala las dimensiones POWERFUL sin información.
- Propón qué cubrir en la siguiente conversación.

## Formato de salida

### Cabecera
```
Llamada: [cargo de la persona] · [empresa]
Fecha: [fecha de la llamada]
Duración: [aproximada]
Participantes: [por rol; nombres solo de tu lado o si la persona usuaria lo decide]
Fase: [fase del pipeline]
Fuente: [ruta de la transcripción]
```

### Análisis estructurado
1. Próximos pasos: tareas con responsable y plazo.
2. Análisis POWERFUL: hallazgos por dimensión, con citas.
3. Otros puntos clave: lo importante fuera del framework.
4. Valoración de la oportunidad: porcentaje `[INFERIDO]` y explicación.
5. Posibles riesgos: señales de alarma.
6. Recomendaciones: de 3 a 5 acciones.

### Huecos de información
- Dimensiones POWERFUL sin información suficiente.
- Preguntas para la próxima llamada.
- Personas implicadas a las que aún no habéis llegado.

## Relación con otras skills

- Los datos POWERFUL que saques alimentan el scorecard de `/powerful-framework`.
- Lo que salga aquí es la base del email de `/follow-up-emails`.
- Si aparecen otras personas implicadas, úsalo para guiar `/multithread-outreach`.
- Si aprendes algo nuevo de la persona o la empresa, propón el cambio en su ficha de `/prospect-research` o en su perfil de `/company-context`.
- Si cambia lo que sabes de la cuenta, revisa su nivel con `/account-qualification`.
- Las objeciones que salgan sirven de materia prima para `/objection-library`, y las razones de ganar o perder, para `/win-loss`.

## Al terminar

- Guarda el análisis en `outputs/ventas/MMAA-analisis-llamada-<empresa>.md` (ej. `1126-analisis-llamada-acme.md`). Si es de un proyecto o cliente concreto, en la carpeta de ese proyecto, sin mezclar con otros.
- Evidencia: cada hallazgo, puntuación o recomendación lleva su cita textual con hablante (y marca de tiempo si existe). Puedes limpiar una palabra mal transcrita marcándolo `(limpiada)`; está prohibido parafrasear como si fuera textual, juntar varias frases en una "cita" o inventar el sentido. Lo que la transcripción no sostiene va como `[INFERIDO]` o se quita. No supongas datos de negocio (tamaño del deal, competidor, resultado) que no se dijeron.
- Datos personales: el archivo guardado lleva la versión enmascarada, nunca la transcripción en bruto con datos de clientes finales.
- Siguiente paso: `/follow-up-emails` para mandar el resumen al cliente y `/powerful-framework` para actualizar la puntuación del deal.
