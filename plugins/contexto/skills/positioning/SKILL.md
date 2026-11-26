---
name: positioning
description: 'Desarrolla el posicionamiento de un SaaS B2B a partir de la evidencia de ICP, competidores y win-loss. Mapea con qué te comparan los compradores, elige entre liderar con una categoría o con un problema, fija un ancla principal y una secundaria y hasta tres diferenciadores defendibles, presenta de 2 a 4 opciones trabajadas con un lienzo comparativo para que decidas, y después cierra la elegida y la pone a prueba (escalera de claridad, test de garantía). Úsala cuando digas "posicionamiento", "cómo nos posicionamos", "en qué categoría estamos", "cómo nos diferenciamos de", "la home no se entiende", "opciones de posicionamiento"; también "positioning", "how do we position". Va antes de /messaging. No es para eslóganes ni para una biblioteca de mensajes (usa /messaging).'
version: '1.0.0'
---

# Posicionamiento

Decide qué eres, para quién, qué usarían en tu lugar y por qué eres la mejor opción, con palabras que un comprador entiende en cinco segundos. El método sigue la escuela pública de April Dunford: empieza por las alternativas que los compradores consideran de verdad y construye a partir de ahí.

## Antes de empezar

- Lee `context/icp/`, `context/competitors/`, `context/win-loss/` y `context/expert-pov/`. Mira también `context/company/` y lo que haya en `context/positioning/`.
- Un posicionamiento sin evidencia de ICP y de competidores es una opinión. Si faltan esos archivos, dilo, haz lo que puedas y ofrece antes `/icp-research` y `/competitor-research` (y `/win-loss` o `/expert-pov` si son los que faltan). Lo que salga sin esa base va marcado como `[INFERIDO]`.
- Si es un cliente, trabaja en `active-projects/<cliente>/context/positioning/`. Si es tu marca personal, el "producto" es lo que ofreces tú y las alternativas son lo que haría quien te contrata si no existieras.
- Plan primero: enseña un plan corto (qué has leído, qué falta, cuántas opciones vas a desarrollar, qué archivo vas a crear) y espera el visto bueno. La decisión final entre opciones la toma el usuario, nunca la skill.

## Cuándo usarla

- La home no explica qué haces, o las demos empiezan con "a ver, ¿qué es esto exactamente?".
- Estás eligiendo entre ir a lo amplio o especializarte en un nicho.
- Hay un producto nuevo, un segmento nuevo o un competidor que se ha movido.

No la uses para eslóganes, propuestas de valor o una biblioteca de mensajes completa (`/messaging`, que va después), ni para investigación que todavía no has hecho.

## Entradas

**Obligatorias:** nombre de la empresa, una descripción corta y la URL de la web.

**Recomendadas:** `context/icp/`, `context/competitors/`, `context/win-loss/` y `context/expert-pov/`.

## Pasos

1. **Lee el estado actual.** Abre la home, los precios y la página "quiénes somos". Haz el test de los cinco segundos: ¿el titular y el subtitular dicen qué es y para quién? Apunta la categoría, la diferenciación y el ICP que la web declara hoy.
2. **Mapea las alternativas.** ¿Qué haría un comprador si no existieras?
   - hacerlo a mano
   - seguir con una herramienta antigua
   - comprar a un competidor directo
   - estirar una herramienta vecina
   - no hacer nada
   - montárselo con un asistente de IA generalista

   Ordénalas por la frecuencia con la que aparecen en las ventas.
3. **Mapea las anclas.** ¿De qué podría colgar el posicionamiento?
   - una actividad
   - una categoría de producto
   - un caso de uso
   - un problema
   - una persona
   - una alternativa competitiva ("la alternativa a X para Y")

   Puntúa las combinaciones prometedoras en claridad, diferenciación y relevancia para el ICP.
4. **Toma la decisión binaria.** Liderar con la categoría (los compradores ya conocen la categoría y tú ganas dentro de ella) o liderar con el problema (la categoría es nueva, está saturada o es la equivocada, así que abres con el dolor). Usa un ancla de actividad solo cuando ninguna categoría de software encaje.
5. **Presenta las opciones.** Toma las 2 a 4 mejores combinaciones (3 por defecto) y desarrolla cada una:
   - ancla principal y secundaria
   - un titular principal y un subtitular
   - el valor en tres partes: categoría, problema, diferenciación
   - para quién es
   - la apuesta que hace
   - los riesgos

   Cada opción tiene que cambiar el ancla o la decisión binaria. Nada de reescribir la misma apuesta con otras palabras.
6. **Construye el lienzo comparativo.** Una columna por opción y filas para claridad, diferenciación, relevancia para el ICP, pruebas disponibles, exposición competitiva y riesgo. Marca la confianza de cada celda: verificado, inferido, estimado o desconocido. Recomienda una y nombra la renuncia que obliga cada opción. Decide el usuario.
7. **Cierra la opción elegida.** Hasta tres diferenciadores, cada uno algo que garantizarías poniendo dinero en juego (pasa, parcial o no pasa). Nombra la alternativa competitiva principal y el foco de mercado, con unas cuentas sencillas de TAM (ticket medio × clientes necesarios).
8. **Haz la escalera de claridad.** Comprime la posición a una palabra, una frase corta, una oración y un párrafo. Si un nivel falla, vuelve a las anclas.
9. **Escribe la declaración de posicionamiento** con la forma que encaje con el ancla:
   - Caso de uso: "Ayudamos a [persona] a [hacer el trabajo] sin [fricción], mediante [enfoque]."
   - Categoría: "Somos un [categoría] que [diferenciador], a diferencia de [alternativa], que [debilidad]."
   - Alternativa: "Somos la alternativa a [líder] que [mejora], para [persona] que [necesidad no cubierta]."
   - Actividad: "Ayudamos a [persona] a [hacer la actividad], sustituyendo [proceso manual] por [mecanismo]."
10. **Mapea las implicaciones.** Qué cambia en los mensajes, en el ICP y qué canal abre con qué faceta (home: ancla principal; páginas de comparativa: la alternativa; casos de éxito: pruebas que encajan con el ancla).
11. **Pasa el testigo** a `/messaging`.

## Forma del resultado

Empieza con un resumen (la posición en una frase) y un bloque de decisiones abiertas. Después: estado actual, alternativas, las opciones con el lienzo, la posición cerrada (anclas, diferenciadores con su veredicto de garantía, declaración, escalera de claridad), implicaciones y fuentes. Cada advertencia se dice una vez.

## Cómo es un buen resultado

- Un desconocido lee el titular y sabe qué es y para quién en cinco segundos.
- Tres diferenciadores como máximo, todos demostrables.
- El conjunto de comparación encaja con el comprador. Compara con otros proveedores solo cuando los compradores ya usan esa categoría.
- Las opciones son elecciones reales, no tres maneras de decir la misma idea.
- Las cuentas del TAM son realistas, no optimistas.

## Errores que evitar

- "La plataforma para X" y nada más.
- "Con IA" como diferenciador principal.
- Inventarse una categoría que nadie busca.
- Elegir la posición antes de mapear las alternativas.
- Diferenciadores que no podrías demostrar ante un comprador escéptico.

## Cadena

Paso 8 de la cadena sugerida: `/company-context` → `/icp-research` → `/competitor-research` → `/win-loss` → `/expert-pov` → `/tov-guidelines` → `/brand-kit` → **positioning** → `/messaging` → `/funnel-strategy` → `/goals`.

## Al terminar

- Guarda el trabajo como `context/positioning/MMAA-positioning.md` (ej. `1126-positioning.md`). Si es un cliente, en `active-projects/<cliente>/context/positioning/`.
- Si existe un archivo actual sin fecha en `context/positioning/`, enseña el cambio que propones en él y espera confirmación antes de tocarlo. El posicionamiento manda sobre los mensajes, el contenido y el diseño: si contradice algo de `context/messaging/`, avísalo.
- Evidencia: cada alternativa, diferenciador y prueba con su fuente. Lo que no tenga evidencia va como `[INFERIDO]` o `[ESTIMADO]`. Las cifras propias que uses como prueba salen solo de `context/docs/pruebas-y-casos.md`. Las citas de llamadas van textuales y con hablante.
- Los titulares, subtitulares y la declaración son texto que acabará publicado: antes de entregarlos, repásalos contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`).
- Siguiente paso sugerido: `/messaging`.
