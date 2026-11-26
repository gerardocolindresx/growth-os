---
name: direct-response-copy
description: 'Escribe el copy de una landing o página de venta de campaña, pensada para que el visitante actúe ya (comprar, darse de alta, reservar una llamada o una plaza) ante una oferta concreta. Usa una arquitectura de página probada (hero, problema, solución, beneficios, pruebas, objeciones, reversión del riesgo, CTA final) y los seis principios de persuasión de Cialdini, y entrega brief, titulares, página completa, variantes de CTA y lista de pruebas que faltan. Úsala cuando digas "landing para esta campaña", "página de venta", "copy que convierta", "landing del webinar", "página de inscripción", "página para el anuncio", "sales page" o "landing page copy". No es para las páginas permanentes de tu web como la home o la de producto (usa /website-copy).'
version: '1.0.0'
---

# Direct response copy

Esta skill escribe copy que convierte visitantes en clientes combinando una arquitectura de página estratégica con principios de persuasión que llevan décadas funcionando, lejos de plantillas o trucos.

Su terreno es la página de campaña: una landing con una oferta concreta, un público que llega desde una fuente concreta (un anuncio, un email, un post) y una sola acción que pedir. Para las páginas permanentes de la web (home, producto, precios, "sobre nosotros") usa `/website-copy`.

## Antes de empezar

Lee estos archivos de `context/`:

- `context/icp/`: quién es el visitante, su situación y las frases exactas que usa.
- `context/positioning/` y `context/messaging/`: el ángulo principal, los diferenciadores y las pruebas.
- `context/brand/`: la voz y el tono.
- `context/docs/pruebas-y-casos.md`: la única fuente de cifras, resultados y testimonios propios. También `context/docs/` para los servicios o la oferta.
- `context/win-loss/` y `context/competitors/` si existen: objeciones reales y alternativas que el visitante está comparando.

Si falta el ICP, ofrece `/icp-research`; si faltan los mensajes, `/messaging`; si falta la voz, `/tov-guidelines`. Para elegir el ángulo principal de la oferta, ofrece `/positioning-angles`. No inventes ese contexto: lo que falte se pregunta en las preguntas iniciales de abajo.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<proyecto>/`) y su contexto. Nunca mezcles voz, oferta ni datos de un cliente con otro.

Plan primero: después de las preguntas iniciales, enseña el brief de estrategia (audiencia, oferta, ángulo principal, objeciones clave) y espera el visto bueno antes de escribir la página entera.

## El marco de conversión: AMA

En cada pieza de marketing, la prioridad es: Audiencia > Mensaje > Acción.

1. **Audiencia**: identifica exactamente a quién le hablas. Piensa en una persona real (un buyer persona) e imagina que le hablas directamente a ella.
2. **Mensaje**: ¿cuál es el único mensaje clave que necesita oír para avanzar?
3. **Acción**: ¿qué acción concreta quieres que haga ahora mismo?

## Objetivo

Escribir landings y copy de venta que empujen a actuar ya, respondiendo a las objeciones, construyendo deseo y haciendo que el siguiente paso sea fácil de dar.

## Preguntas iniciales

Antes de escribir, reúne este contexto (primero de `context/`, y pregunta solo lo que no esté):

1. **La oferta**: ¿qué vendes exactamente? Funcionalidades, precio, condiciones.
2. **Audiencia objetivo**: ¿para quién es? ¿Cuál es su situación actual y a qué futuro quiere llegar?
3. **Objeciones principales**: ¿cuáles son las 3 a 5 razones por las que la gente no compra?
4. **Pruebas**: ¿qué resultados, testimonios, credenciales o datos tienes? (Solo los de `context/docs/pruebas-y-casos.md` o los que el usuario aporte con fuente.)
5. **Alternativas**: ¿qué otra cosa podrían hacer en su lugar? ¿Por qué esto es mejor?
6. **Acción deseada**: ¿qué tienen que hacer exactamente? (Comprar, darse de alta, reservar una llamada, etc.)
7. **Fuente de tráfico**: ¿de dónde vienen los visitantes? ¿Qué saben ya?
8. **Precio y riesgo**: ¿cuánto cuesta? ¿Qué garantías hay?

## Arquitectura de la página

Estructura la landing en esta secuencia:

### 1. Hero
La primera pantalla, el momento en que se gana o se pierde al visitante.

Elementos:
- **Titular**: la gran promesa o transformación (mira las fórmulas de titular más abajo).
- **Subtítulo**: aclara para quién es y cuál es el mecanismo principal.
- **CTA principal**: el botón de la acción principal.
- **Imagen o vídeo del hero**: enseña el producto, el resultado o la transformación.
- **Señales de confianza**: logos, valoraciones o una prueba rápida.

### 2. Agitación del problema
Haz que sientan el coste de su situación actual.

Elementos:
- Describe su situación frustrante actual.
- Demuestra que entiendes sus problemas concretos.
- Señala qué pasa si no lo resuelven.
- Usa su lenguaje exacto (repite sus palabras, sacadas del ICP o de transcripciones).

### 3. Presentación de la solución
Presenta tu enfoque como la respuesta.

Elementos:
- Presenta tu mecanismo o método propio.
- Explica por qué funciona este enfoque.
- Diferéncialo de las alternativas que ya han probado sin éxito.
- Lleva al lector de su problema a tu solución.

### 4. Funcionalidades y beneficios
Lo que reciben y por qué les importa.

Estructura de cada funcionalidad:
- Funcionalidad: qué es.
- Beneficio: qué hace por ellos.
- Prueba: por qué deberían creerlo.

Ejemplo (las cifras tienen que ser reales y con fuente):
- Funcionalidad: "Soporte por chat 24/7"
- Beneficio: "Nunca esperas más de 2 minutos para que te ayuden"
- Prueba: "Nuestro tiempo medio de respuesta es de 47 segundos"

### 5. Prueba social
Deja que otros convenzan por ti.

Tipos (usa varios):
- Testimonios de clientes (con resultados concretos, sin elogios genéricos).
- Casos de éxito con números.
- Logos de empresas o de medios.
- Número de usuarios ("Únete a más de 50.000 marketers").
- Respaldo de expertos.
- Reseñas y valoraciones.

Fórmula de testimonio: "Antes [situación]. Después [resultado concreto]. Gracias a [lo que marcó la diferencia]." Úsala para pedir o editar un testimonio real con permiso del cliente; nunca para escribir uno inventado.

### 6. Respuesta a objeciones (preguntas frecuentes)
Responde a cada razón por la que podrían decir que no.

Objeciones habituales:
- "¿Esto es para mí?"
- "¿Y si no funciona?"
- "¿Por qué debería fiarme de ti?"
- "¿Es el momento?"
- "¿Merece lo que cuesta?"

### 7. Reversión del riesgo
Quita el miedo a equivocarse.

Elementos:
- Garantía de devolución (con condiciones concretas).
- Periodo de prueba gratis.
- "Quédate con todo aunque pidas la devolución".
- Cancelación cuando quieras.

Solo las garantías que la oferta tenga de verdad.

### 8. Sección del CTA final
Haz la petición con urgencia.

Elementos:
- Recuerda la transformación.
- Resume los beneficios clave.
- Añade urgencia (escasez real, nunca inventada).
- Un botón de CTA claro.
- Una última frase que tranquilice.

## Los 6 principios de persuasión de Cialdini

Repártelos por toda la página:

### 1. Reciprocidad
Da valor primero: guías gratis, herramientas, ideas.
*"Aquí tienes una formación gratis sobre X antes de decidir..."*

### 2. Compromiso y coherencia
Consigue pequeños síes que lleven a un sí grande.
*"Si has leído hasta aquí, te tomas en serio..."*

### 3. Prueba social
La gente sigue a gente como ella.
*"Más de 10.000 marketers lo usan cada día..."*

### 4. Autoridad
La experiencia y las credenciales generan confianza.
*"Hemos salido en [medio], lo usan [empresas conocidas]..."*

### 5. Simpatía
La gente compra a quien le cae bien y con quien se identifica.
*Enseña personalidad, cuenta los problemas que tuviste, sé humano.*

### 6. Escasez
La disponibilidad limitada aumenta el valor.
*"Solo 50 plazas" (si es verdad)*

Las cifras de estos ejemplos son ilustrativas. En la página, cada número sale de `context/docs/pruebas-y-casos.md` o lleva su fuente; si no lo tienes, deja el hueco `[X]`.

## Fórmulas de titular

Usa estas estructuras:

### Titulares de resultado
- "Cómo [conseguir el resultado] en [plazo]"
- "El sistema de [número] pasos para [resultado deseado]"
- "Consigue [resultado concreto] sin [lo que duele]"

### Titulares de pregunta
- "¿Y si pudieras [resultado deseable]?"
- "¿Estás cometiendo estos [número] errores de [tema]?"

### Titulares de curiosidad
- "El [elemento inesperado] que [consigue el resultado]"
- "Por qué [afirmación contraintuitiva]"
- "Lo que hay detrás de [resultado deseado]"

### Titulares directos
- "Por fin, [solución a un problema frustrante]"
- "[Número] [clientes] ya [lo que consiguieron]" (solo con un número real)

De la lista original se han quitado fórmulas como "¿Quieres saber el secreto de [resultado]?" o "[Resultado]. Garantizado." porque chocan con `.claude/rules/escritura-sin-ia.md`. Ante la duda, manda esa regla.

## Texto del botón de CTA

Orientado a la acción y al beneficio:

Flojo: Enviar, Registrarse, Comprar ahora.
Mejor:
- "Empezar mi prueba gratis"
- "Quiero acceso ahora"
- "Envíame la guía"
- "Reservar mi plaza"
- "Sí, quiero [beneficio concreto]"

## Reglas de especificidad

El copy concreto gana al genérico. Elige siempre la versión concreta, con datos reales:

| Genérico (flojo) | Concreto (fuerte) |
|---|---|
| "Ahorra tiempo" | "Ahorra 3 horas cada semana" |
| "Aumenta tus ingresos" | "Suma 10.000 € al mes en ingresos" |
| "Muchos clientes" | "12.847 clientes" |
| "Resultados rápidos" | "Resultados en 14 días" |
| "Equipo experto" | "23 años de experiencia sumada" |
| "Asequible" | "49 € al mes (menos de 2 € al día)" |

Las cifras de la columna de la derecha son ejemplos de forma. Si no tienes el número real con fuente, usa un hueco `[X horas]` y apúntalo en la lista de pruebas que faltan. Nunca inventes una cifra para que el copy suene concreto.

## Reglas de puntuación y estilo

- Sin rayas largas (—) ni semirrayas en el copy. Usa punto, coma, dos puntos o paréntesis.
- El resto de reglas de formato y de estructuras prohibidas están en `.claude/rules/escritura-sin-ia.md` y se aplican a toda la página.

## Formato de entrega

Cuando escribas copy de respuesta directa, entrega:

1. **Brief de estrategia**: audiencia, oferta, ángulo principal, objeciones clave.
2. **Opciones de titular**: de 5 a 10 variantes.
3. **Copy completo de la página**: siguiendo la arquitectura de arriba.
4. **Variantes de CTA**: de 3 a 5 textos de botón.
5. **Lista de pruebas que faltan**: los testimonios y datos concretos que hay que conseguir.
6. **Notas para móvil**: cómo se adapta el copy en móvil.

## Al terminar

Guarda la entrega en `outputs/website/MMAA-landing-<campaña>.md` (o en `active-projects/<proyecto>/outputs/website/` si es para un cliente).

Evidencia: cada cifra, resultado, testimonio o logo de la página sale de `context/docs/pruebas-y-casos.md` o lleva su fuente. Los testimonios van textuales y con nombre y permiso del cliente; si vienen de una transcripción, cita textual con hablante y enmascara los datos personales que no vayan a publicarse (regla `.claude/rules/pii-redaction.md`). La urgencia y la escasez tienen que ser reales. Lo que sea una suposición se marca `[INFERIDO]` y lo que falte, `[X]`.

Es texto publicable: antes de entregarlo, repasa cada línea contra `.claude/rules/escritura-sin-ia.md` o con `/anti-ai-slop`.

Siguiente paso, según el caso:
- `/ab-testing` para testear el titular o la oferta con más riesgo.
- `/website-wireframe` si la landing todavía no tiene estructura visual.
- `/metadata-lint` antes de publicarla, para que se vea bien al compartirla.
- `/lead-magnet` si la acción de la landing es descargar un recurso gratis: allí se aplican estos mismos principios.
- Los emails de venta usan versiones cortas de esta misma arquitectura: escríbelos con `/email-sequences`. Para repartir la landing en piezas para otros canales, `/content-atomizer`.
