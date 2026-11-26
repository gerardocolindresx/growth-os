# [Tu nombre o tu empresa] · espacio de trabajo

Qué es este espacio en una o dos frases: a qué te dedicas, para quién trabajas y cuál es la prioridad ahora.

## Cómo trabajar conmigo
- Idioma: español. Tono directo, sin relleno.
- Plan primero. Antes de una tarea que no sea trivial, enséñame: qué has entendido y qué archivos vas a usar, los pasos, qué archivos vas a crear y dónde, y qué significa terminado. No ejecutes hasta que lo apruebe.
- Una sesión, una tarea. Si te pido algo que no tiene que ver, sugiéreme abrir otra.
- No modifiques nada de `context/` sin enseñarme antes el cambio.
- Si un archivo dice `Estado: pendiente de rellenar`, no inventes su contenido: pregúntame o propón un borrador.
- Todo dato, cifra o cita lleva fuente. Lo que sea una suposición va marcado `[INFERIDO]`. Mis cifras salen solo de `context/docs/pruebas-y-casos.md`.
- Antes de un texto público, lee `context/messaging/` y `context/brand/`, y repásalo contra `.claude/rules/escritura-sin-ia.md` antes de entregarlo.
- Si hay contradicciones entre archivos, avísame antes de seguir.
- Cuando la conversación vaya por el 75% del contexto, avísame y prepara un prompt de traspaso: qué se hizo, qué falta, qué archivos importan y qué se decidió.
- Si tengo que repetirte algo dos veces, propón añadirlo aquí.

## Las 4 capas
| Capa | Dónde | Regla |
|---|---|---|
| 1 · Cimientos: quién soy y qué digo | `context/` | Manda sobre todo lo demás |
| 2 · Investigación: lo que entra de fuera (reuniones, web, documentos) | Conectores y skills de investigación | Solo cuando la tarea lo pide; se guarda con fecha |
| 3 · Ejecución: cómo produzco | Skills de growth-os | Nunca definen la marca, solo leen la capa 1 |
| 4 · Feedback: lo que mejora el sistema | "Decisiones tomadas" (abajo), commits | Lo que funciona pasa a referencia; una regla repetida, aquí |

## Mapa
| Carpeta | Qué hay | Se rellena con |
|---|---|---|
| `context/company/` | Perfil, objetivo, límites | `/company-context` |
| `context/icp/` | Cliente ideal y dolores | `/icp-research`, `/icp-behavioural` |
| `context/competitors/` | Competencia y referentes | `/competitor-research`, `/marketing-team-tracker` |
| `context/positioning/` | Posicionamiento | `/positioning` |
| `context/expert-pov/` | Punto de vista y frameworks | `/expert-pov` |
| `context/messaging/` | Pitch, bio, CTA, mensajes | `/messaging` |
| `context/brand/` | Voz, tono y DESIGN.md | `/tov-guidelines`, `/brand-kit` |
| `context/goals/` | Objetivos y KPIs | `/funnel-strategy`, `/goals` |
| `context/win-loss/` | Por qué se gana y se pierde | `/win-loss` |
| `context/docs/` | Pruebas y casos (única fuente de cifras), servicios | a mano |
| `context/transcripciones/` | Llamadas y reuniones en .md | `/reuniones-a-estrategia` |
| `outputs/<canal>/` | Lo que se produce | las skills de cada canal |
| `active-projects/` | Un proyecto o cliente por carpeta, con su README | copiar `_plantilla/` |
| `_archivo/` | Proyectos terminados | no se lee para crear piezas |

Las rutas de `context/` son fijas: las skills las leen tal cual. No las renombres.

## Archivos
- La investigación se guarda con fecha: `MMAA-tema.md` (mes y año, por ejemplo `1126-icp.md`).
- Por cada tema hay un archivo actual sin fecha (por ejemplo `context/icp/icp.md`). Propón el cambio en ese archivo; no lo dupliques.
- Cada proyecto tiene un README con "Dónde estamos" y un "Registro". Tras un trabajo importante, se actualizan los dos.

## Jerarquía si hay conflicto
`positioning` manda sobre `messaging`, y ambos sobre el contenido. Lo de "Decisiones tomadas" prevalece hasta que lo revise.

## Decisiones tomadas
Una línea por decisión: fecha · decisión · por qué.
