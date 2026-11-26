---
name: website-copy
description: 'Escribe el copy de una página o de una web entera en tres pasadas: primero un borrador a partir de los mensajes, después una edición que recorta y aclara, y al final una pasada de voz con el tono de la marca. Mantiene los titulares por debajo de 100 caracteres y los subtítulos por debajo de 150, enlaza cada afirmación con los mensajes y no inventa cifras. Úsala cuando digas "escribe la home", "copy para la web", "reescribe nuestra web", "copy para estas páginas", "renueva los textos de la web", "texto de la página de producto", "website copy" o "rewrite our site". Es para las páginas permanentes de tu web; no es para una landing o página de venta de campaña con una oferta concreta (usa /direct-response-copy).'
version: '1.0.0'
---

# Website copy

Escribe el copy de una página para que diga lo que la empresa decidió decir, con las palabras del comprador y con una longitud que la gente de verdad lee. Tres pasadas, cada una con un solo trabajo: sacarlo todo, recortarlo a fondo y hacer que suene a la marca.

## Antes de empezar

Lee estos archivos de `context/`:

- Obligatorios: `context/messaging/` (propuesta de valor, capacidades, diferenciadores, pruebas) y `context/icp/` (dolores, resultados y las frases exactas que usan los compradores).
- Si existen: `context/positioning/`, `context/brand/` (tono de voz, palabras que usar y evitar, `DESIGN.md` con tus tokens de marca), `context/competitors/` y `context/win-loss/` (objeciones reales para las preguntas frecuentes y una diferenciación más afilada), y `context/docs/pruebas-y-casos.md` para cualquier cifra o caso.

Si faltan los mensajes o el ICP, dilo y ofrece `/messaging` o `/icp-research`. Si el usuario quiere seguir igual, pídele la propuesta de valor, tres beneficios y tres dolores del comprador antes de escribir, y marca el borrador como apoyado en mensajes sin confirmar. Si falta el tono, ofrece `/tov-guidelines`. No inventes ese contexto.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<proyecto>/`) y su contexto. Nunca mezcles voz ni datos de un cliente con otro.

Plan primero: enseña antes un plan corto (qué páginas vas a escribir, qué acción principal tiene cada una, qué archivos vas a crear) y espera el visto bueno.

## Cuándo usarla

- Para escribir o reescribir una página o un conjunto de páginas permanentes de la web: home, producto, precios, "sobre nosotros".
- Después de que `/website-score` haya encontrado secciones flojas o de que `/website-wireframe` haya fijado las secciones.

No la uses para decidir el posicionamiento o los mensajes (resuélvelos antes), ni para artículos de blog, emails o anuncios. Para una landing de campaña o una página de venta con una oferta concreta, usa `/direct-response-copy`.

## Lo que necesitas

- La página o las páginas, y la acción principal que debe conseguir cada una.
- Si lo tienes, un wireframe por página (de `/website-wireframe`). Sin él, usa el orden estándar: hero, problema, cómo funciona, beneficios, pruebas, preguntas frecuentes, CTA final.

## Pasos

1. **Asigna el mensaje a cada sección.** Para cada sección de cada página, apunta qué punto de los mensajes y qué dolor del comprador lleva. Una sección sin fuente se quita o se marca. *Produce: un mapa de sección a mensaje.*
2. **Pasada 1, el borrador.** Escribe cada sección entera sin editar. Cada titular debe poder rastrearse hasta un punto de los mensajes. Nada de afirmaciones, cifras o clientes inventados. *Produce: un borrador completo por página.*
3. **Pasada 2, la edición.** Quita relleno, pasa la voz pasiva a activa, elimina las repeticiones entre secciones y cumple los límites de abajo. *Produce: un borrador editado con recuento de palabras.*
4. **Pasada 3, la voz.** Reescribe con el tono de la marca de `context/brand/`. Usa las frases del propio comprador que están en el archivo del ICP. Ofrece dos titulares alternativos para cada hero. *Produce: el copy final más alternativas.*
5. **Revisa la persuasión.** Elige la palanca o las dos palancas que responden a lo que de verdad frena a este lector (pruebas de empresas parecidas, una credencial concreta, un plazo real, un primer paso gratis) y asegúrate de que cada una es cierta. Comprueba después que el hero es lo bastante sencillo y concreto para repetirlo tras una sola lectura. *Produce: notas sobre qué palancas usaste y por qué.*
6. **Revísalo con el usuario** página a página y devuelve a la pasada 3, con sus notas, cualquier página que no funcione. *Produce: copy aprobado.*

Con varias páginas, haz la pasada 1 de todas antes de empezar la pasada 2, para que la edición vea la web entera y detecte repeticiones entre páginas.

### Límites de longitud

| Elemento | Límite |
|---|---|
| Titular | menos de 100 caracteres (lo ideal, de 8 a 12 palabras) |
| Subtítulo | menos de 150 caracteres (de 15 a 25 palabras) |
| Bloque de problema o beneficio | de 20 a 50 palabras cada uno |
| Texto del CTA | de 2 a 5 palabras, que digan qué pasa después |

## Cómo se ve un buen resultado

- El hero dice qué es, para quién es y por qué importa, sin que el lector tenga que bajar.
- Lo concreto gana a lo general: "sincroniza tu CRM cada 30 segundos" funciona mejor que "facilita la sincronización de datos".
- El CTA nombra el resultado: "Ve tu pipeline en 10 minutos" funciona mejor que "Empezar".
- Cada afirmación y cada cifra se puede rastrear hasta los mensajes o una fuente. Los huecos se marcan `[falta fuente]`.
- Titulares en mayúscula solo al principio, como una frase normal. Frases cortas. Tuteo, salvo que la guía de tono diga otra cosa.

## Errores que evitar

- Palabras de moda que valen para cualquier producto: potente, plataforma, solución, todo en uno, de nueva generación.
- "Nosotros" y "nuestro" en cada línea. La página habla del problema del lector.
- El mismo beneficio repetido en tres secciones.
- Series de tres frases cortas y contundentes seguidas, y frases del tipo «no es X, es Y». Las dos suenan a texto de máquina.
- Inventarse estadísticas, nombres de clientes o citas para rellenar una sección de pruebas.
- Escribir para un hueco del wireframe que no tiene ningún mensaje detrás.

## Al terminar

Guarda en `outputs/website/MMAA-copy/` (o en `active-projects/<proyecto>/outputs/website/` si es para un cliente) un archivo por página más un `final.md` que las junte:

```
# Copy: <página>
Objetivo: <CTA>    Audiencia: <ICP>

## Hero
H1: ... (87 caracteres)    Alternativas: ... / ...
Subtítulo: ... (132 caracteres)
CTA: ...
## Problema
...
## Notas
Palancas usadas: ...    Pendientes: [falta fuente] ...
```

Evidencia: cada afirmación se apoya en `context/messaging/` o en una fuente citada. Las cifras, clientes y resultados propios salen solo de `context/docs/pruebas-y-casos.md`; si no están, el hueco queda como `[falta fuente]`. Las frases del comprador vienen del ICP o de transcripciones, con su origen anotado en las notas. Lo que sea una suposición se marca `[INFERIDO]`.

Es texto publicable: antes de entregarlo, repásalo línea a línea contra `.claude/rules/escritura-sin-ia.md` o con `/anti-ai-slop` (sin negritas de adorno, sin emojis, sin rayas largas, sin «no es X, es Y» ni el resto de estructuras de esa lista).

Siguiente paso: testea el titular más arriesgado con `/ab-testing` y revisa las etiquetas del head de cada página con `/metadata-lint` antes del lanzamiento.
