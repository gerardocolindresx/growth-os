---
name: claim-check
description: 'Saca cada afirmación de tu mensaje actual (web, deck, one-pagers, anuncios, emails) y comprueba si algo de tu base de pruebas la respalda: reseñas, casos, transcripciones de llamadas, datos. Devuelve cada afirmación con un veredicto (respaldada, floja o sin respaldo), la prueba concreta que la sostiene, una corrección para las débiles y las que podrían necesitar revisión legal. Úsala antes de un lanzamiento o de rehacer la web, al ajustar el mensaje o para saber qué promesas aguantan a un comprador escéptico. Disparadores: "¿podemos respaldar esto?", "revisa nuestras afirmaciones", "qué claims son arriesgados", "pruebas para nuestro mensaje", "¿está respaldado el copy?", "claim check", "can we back this claim", "substantiate our messaging". No es para revisar si el mensaje es coherente entre canales (usa /message-consistency-check).'
version: '1.0.0'
---

# Claim check

## Antes de empezar

Lee, en este orden:
- `context/messaging/` (el mensaje aprobado: pitch, propuesta de valor, mensajes por audiencia).
- `context/positioning/` (las afirmaciones de categoría y diferenciación).
- `context/docs/pruebas-y-casos.md`: la única fuente válida de cifras y resultados propios.
- `context/win-loss/` y `context/transcripciones/`: lo que dicen los clientes con sus palabras.
- `context/icp/`: la voz del cliente recogida en el ICP, si la tiene.

Si falta `context/docs/pruebas-y-casos.md`, dilo antes de seguir: sin base de pruebas casi todo saldrá «sin respaldo», y eso es un resultado válido, pero el usuario debe saberlo. Si falta `context/messaging/`, ofrece `/messaging`; si falta `context/win-loss/`, ofrece `/win-loss`. No inventes ese contexto.

Pide el material a revisar si no lo tienes (URLs, PDFs o texto pegado). Si tienes un conector de búsqueda web o de scraping, úsalo para leer las páginas; si no, pide el texto.

Es una tarea de varios pasos: enseña primero un plan corto (qué superficies vas a revisar, qué fuentes de prueba vas a usar y qué archivo vas a crear) y espera el visto bueno.

## Qué hace

Saca todas las afirmaciones de tu mensaje publicado y luego busca en tu base de pruebas algo que respalde cada una. Devuelve cada afirmación con un veredicto: respaldada (y por qué prueba), floja (algo la sostiene, pero no basta) o sin respaldo (nada en las pruebas la sostiene). Las flojas y las que no tienen respaldo son las que dan problemas: con compradores que preguntan, con ventas que no puede demostrarlas y con legal, que no puede aprobarlas.

Es la disciplina de «pruebas antes que intuiciones». Una afirmación que no puedes respaldar es un riesgo, por bien que suene.

## Por qué conviene hacerlo de una pasada

Comprobar una afirmación exige buscar apoyo en toda la base de pruebas, y hacerlo con todas las afirmaciones a la vez. Para eso hay que tener delante el mensaje y todo el material de prueba juntos, y cruzar cada afirmación con todo, en vez de buscar pruebas línea a línea.

Si el material no cabe de una vez: saca primero la lista de afirmaciones en una pasada y después compruébalas por lotes temáticos (por ejemplo, todas las de rendimiento contra las pruebas de rendimiento). Es más lento y puede perder apoyos que cruzan temas, pero el método se mantiene.

## Material que hay que reunir

Las afirmaciones salen de:
- Home, páginas de producto, página de precios.
- Deck de ventas, one-pagers, battlecards.
- Copy de anuncios y de emails.

Las pruebas salen de:
- Reseñas y testimonios de clientes (G2, Capterra, citas).
- Casos de éxito y referencias.
- Transcripciones de llamadas de venta donde los clientes describen resultados.
- Datos de producto, benchmarks, métricas internas (solo si están en `context/docs/pruebas-y-casos.md` o el usuario da la fuente).
- Menciones de analistas.

## Proceso

1. Saca todas las afirmaciones del material de mensaje. Una afirmación es cualquier cosa que un comprador podría discutir: una cifra, una frase de superioridad, una promesa de resultado, una afirmación de categoría.
2. Para cada afirmación, busca apoyo en la base de pruebas.
3. Asigna un veredicto (respaldada, floja o sin respaldo) y apunta la prueba concreta, o su ausencia.
4. Para las flojas y las que no tienen respaldo, indica qué prueba haría falta para sostenerlas, o propón una redacción más suave que la prueba existente sí aguante.
5. Marca lo que suene a afirmación regulada o comparativa que pueda necesitar revisión legal.
6. Redacta el informe.

## Formato de salida

- **Resumen**: afirmaciones revisadas, reparto por veredicto, las más arriesgadas arriba.
- **Tabla de afirmaciones**: afirmación (tal como está escrita) | superficie donde aparece | veredicto | prueba que la sostiene con su fuente, o «no encontrada» | corrección propuesta.
- **Lista de correcciones**: para cada afirmación floja o sin respaldo, una de tres salidas: conseguir la prueba, reescribirla o quitarla.
- **Avisos de revisión**: afirmaciones que pueden necesitar el visto bueno de legal o de cumplimiento normativo.

## El listón de evidencia

Una afirmación solo se marca «respaldada» cuando se cita una prueba concreta, con nombre: la reseña, el caso, la línea de la transcripción (textual y con hablante) o el conjunto de datos. «Probablemente es verdad» no es apoyo; si no aparece prueba, el veredicto es «sin respaldo» y punto. No suavices un veredicto para tranquilizar. Las redacciones que propongas tienen que poder sostenerse con la prueba que sí existe. Lo que deduzcas sin prueba directa se marca `[INFERIDO]`.

## Al terminar

- Guarda el informe como `outputs/product-marketing/MMAA-claim-check-<tema>.md` (ej. `1126-claim-check-web.md`), o en la carpeta del proyecto si trabajas para un cliente (`active-projects/<proyecto>/`). Un cliente, una carpeta: no mezcles pruebas de uno con el mensaje de otro.
- Si las correcciones tocan el mensaje aprobado, propón el cambio en `context/messaging/` en vez de crear una versión nueva; si aparecen pruebas que faltan en `context/docs/pruebas-y-casos.md`, propón añadirlas con su fuente.
- Si citas transcripciones con datos de clientes finales, enmascara nombres, emails, teléfonos y números de cuenta (regla `.claude/rules/pii-redaction.md`).
- Las redacciones nuevas que propongas son texto publicable: repásalas con `/anti-ai-slop` o contra `.claude/rules/escritura-sin-ia.md` antes de entregarlas.
- Siguiente paso: `/message-consistency-check` para ver si las afirmaciones corregidas dicen lo mismo en todas las superficies.
