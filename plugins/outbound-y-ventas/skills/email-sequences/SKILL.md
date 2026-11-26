---
name: email-sequences
description: 'Diseña y escribe secuencias de email automáticas para cada fase del recorrido del cliente: bienvenida, nurturing, conversión, lanzamiento, onboarding y reactivación. Hace primero unas preguntas de entrada y entrega el mapa de la secuencia, un brief por email, el texto completo de cada uno, el calendario de envíos, las métricas a seguir y cómo segmentar. Úsala para montar flujos automáticos, apoyar un lanzamiento, mejorar la conversión por email o dar la bienvenida a clientes nuevos. Disparadores: "secuencia de emails", "flujo de bienvenida", "emails de onboarding", "secuencia de nurturing", "emails para el lanzamiento", "recuperar suscriptores inactivos", "email sequence", "drip campaign", "nurture sequence". No es para emails puntuales a varias personas de una cuenta (usa /multithread-outreach) ni para la newsletter periódica (usa /newsletter).'
version: '1.0.0'
---

# Secuencias de email

Esta skill crea secuencias de email automáticas que llevan a los suscriptores por el recorrido del cliente: de desconocido a suscriptor, de suscriptor a cliente y de cliente a prescriptor.

## Antes de empezar

Lee estos archivos antes de escribir:

- `context/icp/`: a quién va la secuencia, sus dolores y su nivel de conocimiento del problema.
- `context/messaging/`: pitch, CTA y mensajes por audiencia.
- `context/positioning/`: para que todos los emails digan lo mismo sobre qué eres y para quién.
- `context/brand/`: voz y tono, para que la secuencia entera suene igual. Si falta, ofrece `/tov-guidelines`.
- `context/docs/pruebas-y-casos.md`: la única fuente de cifras, casos y testimonios que puedes usar como prueba social.
- `context/win-loss/`: objeciones reales que frenan la compra (alimentan los emails de objeciones).
- `context/goals/`: objetivos y KPIs, para fijar las métricas de éxito de la secuencia.
- `outputs/ventas/` y `outputs/content/`: secuencias o contenidos ya hechos que puedes enlazar o reaprovechar.

Si falta `context/icp/`, dilo y ofrece `/icp-research`; si falta `context/messaging/`, ofrece `/messaging`. Si falta `context/docs/pruebas-y-casos.md`, escribe los emails de prueba social con el hueco marcado: no te inventes casos, cifras ni testimonios. Si falta `context/win-loss/`, pregunta al usuario por las objeciones en vez de suponerlas.

Plan primero: haz las preguntas de entrada de abajo, enseña un plan corto (tipo de secuencia, número de emails, calendario, archivo que vas a crear) y espera el visto bueno antes de escribir el texto completo.

## Objetivo

Construir secuencias de email que lleguen con el mensaje adecuado en el momento adecuado, cuiden la relación y conviertan sin trabajo manual.

## Preguntas de entrada

Antes de crear la secuencia, recoge el contexto:

1. **Punto de entrada**: ¿cómo entra la gente en esta secuencia? (lead magnet, compra, registro)
2. **Resultado buscado**: ¿qué deben hacer al terminar la secuencia? (comprar, reservar, participar)
3. **Producto u oferta**: ¿qué vas a vender o promocionar al final?
4. **Plazo**: ¿durante cuánto tiempo debe durar la secuencia?
5. **Conocimiento del público**: ¿cuánto te conocen a ti o a tu solución?
6. **Objeciones**: ¿qué impide que la gente dé el paso?
7. **Secuencias existentes**: ¿qué automatizaciones tienes ya?

## Los 6 tipos de secuencia

### 1. Secuencia de bienvenida
**Disparador**: nuevo suscriptor (lead magnet, alta en la newsletter)
**Objetivo**: crear relación, fijar expectativas y presentar la marca
**Duración**: de 3 a 7 emails en 1 o 2 semanas

**Estructura de los emails:**
1. **Email 1 (inmediato)**: entrega el contenido prometido y fija expectativas
2. **Email 2 (día 1-2)**: cuenta tu historia o tu origen
3. **Email 3 (día 3-4)**: da un valor que no esperaban (contenido extra)
4. **Email 4 (día 5-7)**: prueba social y tu mejor contenido
5. **Email 5 (día 7-10)**: presentación suave de la oferta de pago (opcional)

**Principios clave:**
- Cumple lo que prometía el lead magnet desde el primer momento
- Di con qué frecuencia vas a escribir
- Enseña personalidad y crea conexión
- No vendas fuerte demasiado pronto

### 2. Secuencia de nurturing
**Disparador**: cuando termina la secuencia de bienvenida
**Objetivo**: seguir presente y seguir aportando valor
**Duración**: continua, de 1 a 4 emails por semana

**Rotación de contenidos:**
- Contenido educativo
- Casos y ejemplos
- Detrás de las cámaras
- Recursos seleccionados
- Contenido promocional de vez en cuando (20 % como máximo)

**Principios clave:**
- Mantén un calendario constante
- Regla 80/20: 80 % valor, 20 % promoción
- Segmenta según la interacción
- Reactiva a los suscriptores inactivos

### 3. Secuencia de conversión
**Disparador**: señal de interés (visita a una página, clic en un enlace, registro en un webinar)
**Objetivo**: convertir el interés en compra
**Duración**: de 4 a 7 emails en 5 a 10 días

**Estructura de los emails:**
1. **Email 1**: reconoce el interés y amplía los beneficios
2. **Email 2**: responde a la objeción principal número 1
3. **Email 3**: caso de éxito
4. **Email 4**: responde a la objeción principal número 2
5. **Email 5**: recopilación de preguntas frecuentes
6. **Email 6**: urgencia o escasez (solo si es real)
7. **Email 7**: última oportunidad y empujón final

**Principios clave:**
- Un email, un foco
- Responde a las objeciones de frente
- Usa la prueba social con cabeza
- Crea urgencia sin trucos baratos

### 4. Secuencia de lanzamiento
**Disparador**: lanzamiento de producto o periodo de promoción
**Objetivo**: vender lo máximo durante una ventana limitada
**Duración**: de 7 a 14 emails durante el lanzamiento

**Tres fases:**

**Antes del lanzamiento (3-5 emails):**
- Crea expectación
- Prepara el terreno para la oferta
- Comparte contenido relevante
- Deja caer lo que viene

**Semana de lanzamiento (4-7 emails):**
1. Apertura y todos los detalles
2. A fondo con un beneficio concreto
3. Caso o prueba
4. Preguntas frecuentes y objeciones
5. Extras (si los hay)
6. Urgencia: tiempo o plazas limitadas
7. Últimas horas y cierre

**Después del lanzamiento (2-3 emails):**
- Da las gracias a quien ha comprado y empieza su onboarding
- Lista de espera para quien no ha comprado
- Vuelve a fijar expectativas

### 5. Secuencia de onboarding
**Disparador**: nueva compra o nuevo registro
**Objetivo**: ayudar al cliente a tener éxito y reducir las bajas
**Duración**: de 5 a 10 emails en los primeros 30 días

**Estructura de los emails:**
1. **Email 1 (inmediato)**: bienvenida y guía de inicio rápido
2. **Email 2 (día 1)**: primer hito que completar
3. **Email 3 (día 3)**: error habitual que conviene evitar
4. **Email 4 (día 5)**: historia de éxito que inspire
5. **Email 5 (día 7)**: cómo va y oferta de ayuda
6. **Emails 6-10**: presentación progresiva de funcionalidades

**Principios clave:**
- Una acción por email
- Celebra los primeros logros
- Anticípate a los puntos de confusión
- Pon fácil pedir ayuda

### 6. Secuencia de reactivación
**Disparador**: suscriptor inactivo (de 30 a 90 días sin abrir)
**Objetivo**: recuperarlo o limpiar la lista
**Duración**: de 3 a 5 emails en 1 o 2 semanas

**Estructura de los emails:**
1. **Email 1**: "te echamos de menos" y tu mejor contenido
2. **Email 2**: "qué ha cambiado" y lo nuevo que aportas
3. **Email 3**: incentivo u oferta exclusiva
4. **Email 4**: "última oportunidad antes de despedirnos"
5. **Email 5**: despedida y baja

**Principios clave:**
- Reconoce el silencio con honestidad
- Empieza por el valor, no por la culpa
- Da un motivo real para volver
- Limpia la lista si no hay respuesta

## Plantilla de estructura del email

Cada email sigue esta estructura:

### Asunto
- Corto, concreto y en el idioma de tu público
- Prueba curiosidad frente a claridad

### Texto de previsualización
- Los primeros 40 a 90 caracteres
- Complementa el asunto, no lo repite

### Gancho de apertura (primeras 1-3 líneas)
- Ruptura de patrón
- Arranque con una historia
- Una afirmación que sorprenda
- Una pregunta directa

### Cuerpo
- Una idea principal
- Tono de conversación
- Párrafos cortos (de 1 a 3 frases)
- Más "tú" que "yo"

### Llamada a la acción
- Una sola CTA, clara
- Texto del botón centrado en el beneficio
- Enlázala varias veces si hace falta

### P. D.
- Segunda CTA o gancho de curiosidad
- Es una zona que se lee mucho: aprovéchala

## Calendario y espaciado

| Tipo de secuencia | Espaciado | Mejores horas de envío |
|-------------------|-----------|------------------------|
| Bienvenida | Días 0, 1, 3, 5, 7 | Inmediato y por la mañana |
| Nurturing | 2-3 veces por semana | Martes, miércoles o jueves por la mañana |
| Conversión | A diario durante el empujón | 10:00 o 19:00 |
| Lanzamiento | A diario, con envíos extra de urgencia | 10:00, y 17:00 el día del cierre |
| Onboarding | Días 0, 1, 3, 5, 7, 14, 21, 30 | Según el uso del producto |
| Reactivación | Días 0, 3, 7, 10, 14 | Por la mañana, a mitad de semana |

Son puntos de partida. Si `context/goals/measurement.md` o tus datos de envío dicen otra cosa, mandan tus datos.

## Disparadores de personalización

Automatización avanzada según el comportamiento:

| Disparador | Acción |
|------------|--------|
| Ha abierto 5 o más emails | Pasar al segmento de comprometidos |
| Ha hecho clic en la página de precios | Iniciar la secuencia de conversión |
| Ha abandonado el carrito | Secuencia de recuperación de carrito |
| Ha comprado | Secuencia de onboarding |
| Sin aperturas en 30 días | Secuencia de reactivación |
| Ha hecho clic en un tema concreto | Contenido de ese tema |

## Formato de salida

Cuando crees secuencias de email, entrega:

1. **Mapa de la secuencia**: flujo visual con disparadores y emails
2. **Briefs de cada email**: objetivo, opciones de asunto y puntos clave
3. **Texto completo**: el texto entero de cada email de la secuencia
4. **Calendario de envíos**: cuándo sale cada email
5. **Métricas de éxito**: qué medir (aperturas, clics, conversiones), conectadas con `context/goals/` si existe
6. **Recomendaciones de segmentación**: cómo dividir al público

## Al terminar

- Guarda la secuencia en `outputs/ventas/MMAA-secuencia-<tipo>-<tema>.md` (ej. `1126-secuencia-conversion-prueba-gratis.md`). Si trabajas para un cliente, guárdala en `active-projects/<cliente>/outputs/ventas/` y usa solo su voz y sus casos.
- Evidencia: cada cifra, caso o testimonio sale de `context/docs/pruebas-y-casos.md` y lo indicas en el brief del email. Las objeciones salen de `context/win-loss/`, de una transcripción (cita textual con hablante) o de lo que te dice el usuario; si las supones, márcalas `[INFERIDO]` en el brief. La urgencia y la escasez solo se usan si son reales: pide la fecha o el límite al usuario.
- Datos personales: si usas listas, registros o transcripciones con datos de clientes finales, enmascáralos antes de guardar según `.claude/rules/pii-redaction.md`.
- Repaso anti-IA: los emails son texto publicable. Antes de entregarlos, repasa cada uno contra `.claude/rules/escritura-sin-ia.md` (o pásalos por `/anti-ai-slop`): sin negritas de adorno, sin emojis en asunto ni cuerpo, sin rayas largas, sin «no es X, es Y», sin «¿El resultado? X» ni las demás estructuras de la lista, y sin repetir la misma plantilla de cierre en todos los emails.
- Siguiente paso: `/ab-testing` para probar asuntos o la CTA principal de la secuencia, `/newsletter` para el envío periódico que sigue a la secuencia de bienvenida y `/goals` si aún no tienes los KPIs con los que medirla.
