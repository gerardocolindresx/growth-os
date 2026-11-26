---
name: messaging
description: 'Construye la biblioteca de mensajes de un producto a partir del posicionamiento, la web y la evidencia de clientes: descripción, statu quo y alternativas, dolores con sus consecuencias en cadena, capacidades, beneficios funcionales, emocionales y sociales, funcionalidades con su nombre, coste de no hacer nada, objeciones con respuesta y bloques de mensaje (eslogan, elevator pitch, propuestas de valor, prueba principal y una línea por audiencia). Todo con fuente. Úsala cuando digas "mensajes del producto", "biblioteca de mensajes", "marco de mensajes", "propuestas de valor", "capacidades y beneficios", "cómo contamos lo que nos diferencia"; también "messaging framework", "value props". Va después de /positioning. No es para elegir la posición (usa /positioning).'
version: '1.0.0'
---

# Mensajes

Convierte la posición en las palabras que la gente va a usar de verdad: en la web, en las llamadas de venta, en los emails y en los anuncios. La biblioteca une cada dolor con una capacidad, cada capacidad con un beneficio y cada beneficio con una prueba, para que cualquiera que escriba pueda coger una frase y saber que se sostiene.

## Antes de empezar

Lee estos archivos si existen:
- `context/positioning/`, la entrada principal, que enmarca todo lo demás.
- `context/icp/` para dolores y voz del cliente.
- `context/competitors/` para el statu quo y los contrastes.
- `context/win-loss/` para las objeciones reales.
- `context/brand/` para la voz y el tono.
- `context/docs/pruebas-y-casos.md` para las cifras y casos propios.

Si falta el posicionamiento, dilo y ofrece `/positioning` primero: sin él, la biblioteca se escribe sobre una posición que nadie ha decidido. Si falta la voz, ofrece `/tov-guidelines`; si faltan dolores o citas, `/icp-research`. Si es un cliente, trabaja en `active-projects/<cliente>/context/messaging/`.

Plan primero: enseña un plan corto (nombre exacto del producto, qué has leído, qué falta, qué páginas vas a revisar, qué archivo vas a crear) y espera el visto bueno.

## Cuándo usarla

- Justo después de cerrar `/positioning`.
- Antes de reescribir la web, una presentación de ventas o un lanzamiento.
- Cuando ventas, marketing y producto describen el producto de tres maneras distintas.

No la uses para elegir la posición (`/positioning`) ni para una pregunta sobre una sola funcionalidad que puedes responder directamente.

## Entradas

**Obligatorias:** la URL de la web y el nombre exacto del producto. Confírmalo si es ambiguo.

**Recomendadas:** los archivos de contexto de arriba. También sirven documentos internos y citas de clientes.

**Herramientas.** Lectura de páginas para la web; búsqueda web para reseñas, testimonios y páginas de comparativa. Si tienes un conector de búsqueda web o de extracción de páginas, úsalo.

## Pasos

1. **Valida las entradas** y carga el contexto previo.
2. **Investiga.** Lee al menos cinco páginas principales (home, funcionalidades, precios, clientes, quiénes somos) con URL y fecha. Busca reseñas y testimonios. Apunta los nombres de las funcionalidades tal y como los escribe la empresa.
3. **Extrae los diez componentes, en orden:**
   1. **Descripción.** Qué es, en una o dos frases, usando el posicionamiento.
   2. **Statu quo y alternativas.** Hacerlo a mano, más al menos una alternativa con nombre.
   3. **Dolores.** Cada uno con su cadena de consecuencias: el problema de primer orden, lo que provoca y lo que le cuesta al negocio.
   4. **Capacidades.** Qué hace el producto con cada dolor.
   5. **Beneficios funcionales.** El resultado, cada uno respaldado por una cita textual de un cliente o marcado como "no disponible".
   6. **Beneficios emocionales y sociales.** Dos de cada: cómo se siente el comprador y cómo le ven su jefe y su equipo.
   7. **Funcionalidades.** Los nombres propios que entregan cada capacidad.
   8. **Coste de no hacer nada.** Lo que cuesta no actuar por semana o por mes, con números cuando se pueda.
   9. **Objeciones.** De 3 a 5, cada una con su causa de fondo y una respuesta que reconoce, reencuadra y aporta evidencia.
   10. **Bloques de mensaje.** Un eslogan de 7 palabras o menos, un elevator pitch de una frase, una propuesta de valor en 3 viñetas, una prueba principal y una línea por segmento de audiencia.
4. **Únelo todo.** Cada dolor apunta a una capacidad; cada capacidad, a una funcionalidad y a un beneficio.
5. **Verifica.** Comprueba cada afirmación contra su fuente. Las citas son textuales. Etiqueta la confianza: `[VERIFICADO]`, `[INFERIDO]`, `[ESTIMADO]` o `[NO DISPONIBLE]`. Para una biblioteca que va a ver un cliente, apunta a un 60 % verificado como mínimo y un 10 % estimado como máximo.
6. **Escribe los huecos de datos** y cómo rellenar cada uno.
7. **Pasa el testigo** a `/funnel-strategy` y a cualquier trabajo de copy.

## Forma del resultado

Titúlalo `# Biblioteca de mensajes: [Producto]`. Empieza con un resumen y un bloque de preguntas abiertas. Después, los diez componentes en orden, una sección de huecos de datos y una lista de fuentes con URL y fecha de acceso.

## Cómo es un buen resultado

- Están los diez componentes, o marcados como "no disponible" con el motivo.
- Ningún dolor se queda en el problema de primer orden.
- El coste de no hacer nada tiene un número, no un adjetivo.
- El eslogan y el pitch encajan con la posición acordada. Si no encajan, avísalo en vez de desviarte.
- Un vendedor podría responder las tres objeciones principales usando solo este archivo.

## Errores que evitar

- Listas de funcionalidades disfrazadas de beneficios.
- Citas de clientes inventadas o métricas sacadas de la manga.
- Mensajes que contradicen el posicionamiento porque una frase sonaba mejor.
- Palabras de moda donde bastaría un verbo normal.
- Repetir la misma advertencia en cada componente. Dila una vez.

## Cadena

Paso 9 de la cadena sugerida: `/company-context` → `/icp-research` → `/competitor-research` → `/win-loss` → `/expert-pov` → `/tov-guidelines` → `/brand-kit` → `/positioning` → **messaging** → `/funnel-strategy` → `/goals`.

## Al terminar

- Guarda la biblioteca como `context/messaging/MMAA-messaging.md` (ej. `1126-messaging.md`). Si es un cliente, en `active-projects/<cliente>/context/messaging/`.
- Si existe un archivo actual sin fecha en `context/messaging/` (ej. `messaging.md`), enseña el cambio que propones en él y espera confirmación en vez de duplicarlo.
- Evidencia: cada afirmación con su fuente y su etiqueta de confianza. Las citas de clientes son textuales y con el cargo de quien habla; las de transcripciones, con hablante. Las cifras propias salen solo de `context/docs/pruebas-y-casos.md`; si una no está ahí, pregunta. Si citas llamadas, enmascara los datos personales de clientes finales (`.claude/rules/pii-redaction.md`).
- Los bloques de mensaje (eslogan, pitch, propuestas de valor, líneas por audiencia) y las respuestas a objeciones son texto publicable: antes de entregarlos, repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).
- Siguiente paso sugerido: `/funnel-strategy`. Para llevar los mensajes a la web, `/website-copy`; para probarlos contra tus compradores, `/icp-behavioural`.
