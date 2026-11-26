---
name: customer-language-bank
version: '1.0.0'
description: 'Lee de una vez cientos de reseñas, tickets de soporte y fragmentos de llamadas y devuelve las palabras y temas exactos que usan tus compradores, ordenados por frecuencia. Después compara ese lenguaje con tu mensaje actual para enseñarte dónde le estás hablando a otra persona. Entrega una tabla de lenguaje, una lista de cambios de palabras para tu copy y señales por persona. Úsala al revisar el mensaje, al escribir copy que suene a mercado y no a sala de reuniones o al construir personas con voz de cliente real. Disparadores: "voz del cliente", "cómo nos describen los clientes", "analiza nuestras reseñas", "qué palabras usan los compradores", "que el copy suene a nuestros clientes", "banco de lenguaje del cliente", "voice of customer", "mine our reviews". No es para analizar por qué se gana o se pierde una venta (usa /win-loss).'
---

# Customer language bank

## Qué hace

Lee en bloque tu material de voz del cliente y devuelve el lenguaje que usan de verdad los compradores: las palabras para su problema, las frases para el resultado que quieren, los términos con los que te describen a ti y a las alternativas. Lo agrupa en temas ordenados por cuántas veces aparece cada uno y lo pone al lado de tu mensaje actual para enseñarte dónde tus palabras y las suyas se han separado.

Un copy escrito con el lenguaje interno del equipo pierde, sin hacer ruido, a los compradores que describen su mundo de otra forma. Esta skill te da su vocabulario, con su peso por frecuencia, para que el mensaje los encuentre donde están.

## Por qué hace falta volumen

La señal está en la cantidad: una frase importa porque la usan muchos clientes, y eso solo se ve leyendo muchos a la vez. Una muestra de una docena no lo enseña. Lee todo el material en una sola pasada si cabe.

Si el volumen no cabe en una pasada: trabaja en lotes de unos pocos cientos de elementos, saca una lista de frases por temas en cada lote y, al final, fusiona y vuelve a ordenar las listas en una pasada de cierre.

## Antes de empezar

- Lee, si existen:
  - `context/messaging/` (pitch, mensajes por audiencia): es el lenguaje con el que vas a comparar.
  - `context/positioning/`: para comprobar el lenguaje contra tu posicionamiento.
  - `context/icp/`: personas y segmentos, para separar señales por rol.
  - `context/win-loss/` y `context/transcripciones/`: fragmentos de llamadas donde el cliente habla de su problema o sus resultados.
- Si falta `context/messaging/`, dilo y ofrece `/messaging`. Puedes construir el banco igualmente, pero la columna «palabra que usa tu mensaje» y la lista de cambios quedarán vacías o como `[INFERIDO]` a partir de tu web actual.
- Si falta `context/icp/`, ofrece `/icp-research`; sin él, las señales por persona solo salen si el propio material lo permite.
- Datos personales: reseñas, tickets y llamadas traen nombres, emails y teléfonos de clientes finales. Enmascáralos antes de procesar y antes de guardar según `.claude/rules/pii-redaction.md`. Mantén rol, empresa (en B2B) y las palabras textuales, que son la señal.
- Plan primero: enseña qué fuentes vas a usar, cuántos elementos aproximados tiene cada una, si vas a trabajar en lotes y dónde guardarás el resultado. Espera el visto bueno.

## Material que conviene reunir

- Reseñas de producto (G2, Capterra, tiendas de apps, Trustpilot).
- Tickets de soporte y registros de chat.
- Fragmentos de llamadas de venta y de onboarding donde el cliente describe su problema o sus resultados.
- Publicaciones en comunidades, respuestas abiertas de encuestas, motivos de baja y de cancelación.
- Menciones en redes, si las hay.

Si tienes un conector de CRM, de soporte o de búsqueda web, úsalo para traer el material; si no, pide que te lo exporten o te lo peguen.

## Proceso

1. Confirma las fuentes y cuántos elementos aproximados entran. El informe dirá el volumen.
2. Léelo todo. Saca el lenguaje que se repite sobre: el problema, el detonante que les hizo buscar una solución, el resultado que quieren, cómo describen tu producto y cómo describen las alternativas.
3. Agrupa en temas y cuenta la frecuencia. Guarda las frases originales como ejemplos.
4. Compara los temas principales con tu mensaje actual. Apunta dónde usas una palabra distinta a la del mercado para lo mismo.
5. Construye el banco de lenguaje.

## Formato de salida

- Resumen: elementos analizados, fuentes y temas dominantes.
- Tabla de lenguaje: tema | lo que dicen los compradores (frases reales con su fuente) | cuántas veces aparece | la palabra que usa tu mensaje ahora | hueco.
- Lista de cambios: sitios concretos de tu copy donde podrías adoptar la palabra del comprador.
- Señales por persona: diferencias de lenguaje por segmento o rol, si el material da para separarlas.

## El estándar de evidencia

Cada frase del banco tiene que ser una cita real con su fuente anotada (reseña, ticket, llamada), nunca una paráfrasis ni una línea inventada del tipo «los clientes dicen». Las frecuencias salen del material; si solo puedes estimarlas, márcalas como estimación. No limpies el lenguaje del comprador para convertirlo en lenguaje de marketing: la redacción sin pulir es justo lo que buscas.

## Al terminar

- Guarda como `outputs/product-marketing/MMAA-banco-lenguaje-cliente.md` (o en `active-projects/<proyecto>/` si es de un cliente). Si existe un archivo actual sin fecha con el lenguaje del cliente (por ejemplo la sección de voz del cliente de `context/icp/`), propón el cambio ahí en vez de duplicar. No toques `context/` sin enseñar antes el cambio y recibir el visto bueno.
- Evidencia: cada frase con su fuente y, si sale de una llamada, con hablante y marca de tiempo; frecuencias reales o marcadas como estimación; suposiciones como `[INFERIDO]`. Datos personales enmascarados.
- El banco es investigación. Las citas de clientes no se repasan contra la regla anti-IA (se dejan tal cual). Si de la lista de cambios sale copy nuevo para publicar, ese texto se repasa contra `.claude/rules/escritura-sin-ia.md` (o `/anti-ai-slop`) antes de entregarlo.
- Siguiente paso: `/messaging` para llevar las palabras del comprador a tu mensaje; `/website-copy` para reescribir páginas con ese lenguaje; `/icp-research` para reforzar las personas con voz real.
