---
name: thought-leadership
description: 'Escribe piezas largas de thought leadership (artículos, ensayos, whitepapers, artículos invitados) construidas sobre una sola idea rectora, concreta y discutible, con cada afirmación con su fuente. Trabaja en tres etapas que apruebas: esquema del argumento, borrador en prosa y pulido. Úsala cuando digas "escribe un artículo sobre", "pieza larga", "escribe un whitepaper", "convierte esta idea en un ensayo", "artículo invitado", "artículo de opinión", "thought leadership article" o "long-form piece". No es para posts cortos (usa /linkedin-expert-posts), newsletter (usa /newsletter) ni para enriquecer un borrador que ya tienes (usa /substack-research).'
version: '1.0.0'
---

# Thought leadership

Escribe una pieza larga que cambie lo que el lector cree. El método: encuentra una idea rectora que el lector todavía no tiene, construye el argumento que la sostiene y después escribe y pule, con el visto bueno del usuario en cada etapa. Cada afirmación lleva su fuente o queda señalada.

## Antes de empezar

Lee estos archivos si existen. Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/` y su `context/`) y no mezcles nada con otro cliente ni con tu marca.

- `context/expert-pov/`: las opiniones, historias y argumentos del fundador o de los expertos. La mejor fuente de ángulos.
- `context/icp/`: quién lee, qué cree ahora y dónde está atascado.
- `context/positioning/` y `context/messaging/`: por qué quiere ser conocida la empresa y sus pruebas.
- `context/competitors/`: lo que ya dicen los rivales, para no repetirlo.
- `context/brand/`: reglas de voz.
- `context/docs/pruebas-y-casos.md`: la única fuente de cifras, resultados y casos propios.
- `outputs/content/*-estrategia-contenido.md`: a qué clúster pertenece la pieza.

Pide al usuario: el tema, el público, el argumento central si ya lo tiene, cualquier material de partida (entrevistas, datos, notas, transcripciones), dónde se publica y la extensión objetivo (artículo de LinkedIn de 800 a 1.500 palabras, blog de 1.500 a 2.500, artículo invitado de 2.000 a 3.500).

Si falta `context/expert-pov/`, entrevista al usuario cinco minutos: ¿qué crees tú que la mayoría de tu sector no cree, y qué te pasó para creerlo? Ofrécele después `/expert-pov` para dejarlo guardado. Si falta el ICP o la voz, ofrece `/icp-research` o `/tov-guidelines`. No inventes ese contexto.

Si el material de partida incluye transcripciones, las citas van textuales y con hablante, y los nombres o datos personales de clientes finales se enmascaran (`.claude/rules/pii-redaction.md`).

Plan primero: esta skill ya trabaja por etapas con paradas. No pases de una etapa a la siguiente sin el visto bueno del usuario.

## Cuándo usarla

Úsala para artículos, ensayos, whitepapers y artículos invitados donde hay un punto de vista real que defender.

No la uses para posts de redes sociales, para la newsletter (usa `/newsletter`), para textos de web ni para un tema sobre el que el usuario todavía no tiene opinión. Si no hay ángulo, ayuda primero a encontrarlo o para.

## Etapa 1: el argumento (y para)

1. Encuentra la idea rectora. Pregunta: "¿Qué es lo único que quieres que el lector crea al terminar y que no creía antes?". Tiene que ser discutible (un lector listo podría estar en desacuerdo) y concreta (nombra quién, qué y por qué). "La IA cambiará el marketing" no sirve. "La mayoría de equipos B2B deberían publicar la mitad en el blog y dedicar ese tiempo a llamadas de venta" sí sirve.
2. Encuentra el punto de partida del lector. Qué cree ahora, la distancia hasta la idea rectora y las tres objeciones que va a poner.
3. Construye la pirámide. La idea rectora arriba, de dos a cuatro argumentos clave debajo y la evidencia bajo cada argumento. Es el Principio de la Pirámide (Barbara Minto).
4. Ponla a prueba. Los argumentos clave no se solapan y, juntos, sostienen del todo la idea rectora. Pregunta "¿y qué?" en cada nivel.
5. Revisa las fuentes. Lista cada afirmación y su fuente. Lo que no tenga fuente se marca `[FALTA FUENTE]` o se quita. Las cifras propias solo valen si están en `context/docs/pruebas-y-casos.md`.

Enseña el esquema, las objeciones y la lista de fuentes. Espera a que el usuario lo apruebe antes de escribir prosa.

## Etapa 2: el borrador (y para)

1. Apertura: un gancho que nombra una tensión que el lector siente, un contexto corto y después la idea rectora dicha con claridad. Sin rodeos lentos al empezar.
2. Secciones: una por argumento clave. Cada una abre con su afirmación, da la evidencia, responde a la objeción que toca y pasa a la siguiente.
3. Cierre: repite la idea rectora con otras palabras, di qué debería hacer distinto el lector y termina con una sola llamada a la acción.
4. Títulos: ofrece tres opciones.

Enseña el borrador completo. Espera el visto bueno antes de pulir.

## Etapa 3: el pulido (y para)

1. Voz: aplica `context/brand/`. Palabras normales, títulos de sección con mayúscula solo en la primera palabra, lo concreto antes que el superlativo.
2. Repaso anti-IA: pasa el texto por `.claude/rules/escritura-sin-ia.md` (o la skill `/anti-ai-slop`). Sin negritas de adorno, sin emojis, sin rayas largas, sin hashtags, sin «no es X, es Y» ni las demás estructuras y expresiones de esa lista, sin empezar dos frases seguidas igual.
3. Comprobación del lector: ¿le importaría al ICP, está al nivel del lector, se lo reenviaría a un compañero?
4. Comprobación de evidencia: nada de clientes, cifras o citas inventadas. Los ejemplos sin verificar se marcan `[ejemplo, verificar antes de publicar]`. Los datos externos llevan enlace y fecha de consulta. Lo que sea suposición va como `[INFERIDO]`.
5. Léelo en voz alta. Quita todo lo que no le dirías a un colega.

Entrega la pieza final con un informe corto: fuentes usadas, marcas que siguen abiertas y lo que necesita la aprobación del usuario.

## Cómo es un buen resultado

- La idea rectora cabe en una frase y alguien podría argumentar en contra.
- Los argumentos clave son distintos entre sí y cada uno se apoya en evidencia que el lector puede comprobar.
- Cada afirmación tiene fuente o está señalada a la vista. Nada inventado.
- Uno o dos recursos de persuasión que sean ciertos para este lector (un ejemplo concreto, un resultado con nombre, una fuente creíble), sin amontonarlos.
- Detalles concretos en lugar de abstracciones: una situación real, un número, un paso con nombre.

## Errores que evitar

- Una tesis segura. Si nadie estaría en desacuerdo, no es thought leadership.
- Saltarse las paradas. Escribir prosa sobre un argumento débil hace perder el tiempo de revisión del usuario.
- "Los estudios demuestran" sin el estudio.
- Palabras de moda y relleno: "disruptivo", "de vanguardia", "en el mundo actual", "en un entorno cada vez más cambiante" y todo lo que recoge la lista anti-IA.
- Terminar con un resumen en vez de con lo que el lector debería hacer después.

## Al terminar

- Guarda el resultado como `outputs/content/MMAA-<tema>.md` (MMAA = mes y año, `<tema>` en minúsculas y con guiones; por ejemplo `1126-recortar-el-blog.md`), o en la carpeta del proyecto si es para un cliente. Incluye la pieza final, las tres opciones de título, la lista de fuentes y las marcas abiertas.
- Evidencia: cada dato externo con enlace y fecha de consulta; cifras propias solo de `context/docs/pruebas-y-casos.md`; citas de transcripciones textuales y con hablante; suposiciones como `[INFERIDO]`.
- Texto publicable: no lo entregues sin el repaso de `.claude/rules/escritura-sin-ia.md`.
- Siguiente paso: convierte la pieza en un número de la newsletter con `/newsletter`, sácale piezas para cada canal con `/content-atomizer` o colócala en el calendario de `/content-ops`.
