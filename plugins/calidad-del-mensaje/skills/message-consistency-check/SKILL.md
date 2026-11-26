---
name: message-consistency-check
description: 'Lee de una vez todas las superficies que ve el cliente (web, decks, one-pagers, emails, anuncios, copy de producto) y señala dónde tu mensaje central dice cosas distintas según el sitio: categoría, valor principal, audiencia, afirmaciones y pruebas. Ordena los desajustes por visibilidad y por lo que hay en juego, y propone la corrección exacta de los primeros. Úsala antes de un lanzamiento, después de reposicionar, al entrar en un puesto nuevo o cuando la historia suena incoherente y nadie lo ha leído todo junto. Disparadores: "¿es coherente nuestro mensaje?", "audita nuestro copy", "¿la web dice lo mismo que el deck?", "auditoría de mensaje", "hemos reposicionado, ¿qué sigue diciendo lo viejo?", "revisa la coherencia del mensaje", "message audit", "is our messaging consistent". No es para comprobar si las afirmaciones tienen pruebas (usa /claim-check).'
version: '1.0.0'
---

# Message consistency check

## Antes de empezar

Lee:
- `context/messaging/`: el mensaje aprobado. Si existe, es la referencia contra la que se compara todo.
- `context/positioning/`: la categoría, la audiencia y los diferenciadores que deberían repetirse en cada superficie.
- `context/icp/`: para saber qué audiencias aparecen y cuál es la principal.

Si falta `context/messaging/`, dilo y ofrece `/messaging`; mientras tanto, puedes usar la home actual como referencia de facto (y lo dices en el informe). Si falta `context/positioning/`, ofrece `/positioning`. No inventes ese contexto.

Pide las superficies que no tengas (URLs, PDFs, exportaciones de emails o texto pegado). Si tienes un conector de búsqueda web o de scraping, úsalo para leer las páginas; si no, pide el texto.

Es una tarea de varios pasos: enseña primero un plan corto (qué superficies vas a leer, qué referencia vas a usar y qué archivo vas a crear) y espera el visto bueno.

## Qué hace

Junta todo tu material de cara al cliente y encuentra los sitios donde el mensaje central cuenta otra historia. Señala dónde cambian de una superficie a otra la categoría que reclamas, el valor principal con el que abres, la audiencia a la que hablas y las pruebas que citas, y ordena esos desajustes para que arregles primero los que importan.

Casi nadie lee la web, el deck de ventas, la página de precios, los emails de nurturing y los anuncios del tirón. Por eso el mensaje se rompe sin que nadie lo note después de reposicionar o de un lanzamiento rápido. Esta skill hace esa lectura que nadie tiene tiempo de hacer.

## Por qué conviene hacerlo de una pasada

La coherencia solo se juzga comparando, así que todas las superficies tienen que estar a la vista a la vez. Con todo el copy delante puedes ponerlo superficie contra superficie, y ahí es donde aparecen los desajustes.

Si el material no cabe de una vez: elige una superficie como referencia (normalmente la home actual o el documento de mensaje aprobado) y compara cada una de las demás con ella, de una en una. Es más lento y puede perder desajustes entre dos superficies que no son la referencia, pero funciona.

## Material que hay que reunir

- Home y páginas clave de la web.
- Deck de ventas y deck para inversores.
- One-pagers, fichas de solución, battlecards.
- Página de precios.
- Secuencias de email y copy de nurturing.
- Copy de anuncios de pago y de redes.
- Copy de la interfaz y del onboarding, si aplica.

## Proceso

1. Fija la referencia: el mensaje aprobado de `context/messaging/` o, si no hay, la home actual como fuente de verdad de facto. Di cuál has usado.
2. Para cada superficie, apunta cómo traduce el mensaje central: categoría, valor principal, audiencia objetivo, sus tres afirmaciones principales y las pruebas que usa.
3. Compara todas las superficies. Registra cada punto donde una superficie se aparta de la referencia o de las demás.
4. Puntúa cada desajuste por visibilidad de la superficie (cuántos compradores la ven) y por lo que hay en juego (lo central que es el elemento que cambia).
5. Redacta el informe.

## Formato de salida

- **Resumen**: superficies analizadas, referencia usada, número de desajustes por gravedad.
- **Tabla de coherencia**: elemento del mensaje (categoría / valor / audiencia / afirmación / prueba) | qué dice la referencia | dónde y cómo se aparta | superficie | gravedad.
- **Arreglos prioritarios**: el puñado de desajustes que hay que arreglar primero, con la edición concreta para cada uno.
- **Lista de vigilancia**: diferencias menores que conviene limpiar con el tiempo.

## El listón de evidencia

Cada desajuste cita la redacción exacta de cada superficie implicada y nombra la superficie. No informes de un desajuste que no puedas enseñar con el copy real. Cuando dos superficies difieren, presenta las dos versiones en vez de decidir cuál es la «correcta», salvo que el mensaje de referencia lo resuelva. Cada nivel de gravedad se explica en una línea; no basta con asignarlo. Lo que deduzcas sin verlo escrito se marca `[INFERIDO]`.

## Al terminar

- Guarda el informe como `outputs/product-marketing/MMAA-consistencia-mensaje.md` (ej. `1126-consistencia-mensaje.md`), o en `active-projects/<proyecto>/` si es para un cliente. No mezcles el material de un cliente con el de otro.
- Si el análisis muestra que el mensaje aprobado se ha quedado viejo, propón el cambio en `context/messaging/` en vez de crear otro archivo de mensaje.
- Las ediciones propuestas son texto publicable: repásalas con `/anti-ai-slop` o contra `.claude/rules/escritura-sin-ia.md` antes de entregarlas.
- Siguiente paso: `/claim-check` para comprobar que las afirmaciones que se quedan tienen prueba detrás.
