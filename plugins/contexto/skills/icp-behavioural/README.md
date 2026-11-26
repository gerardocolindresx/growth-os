# icp-behavioural

Convierte la evidencia que tienes de tus compradores en personas que deciden, y luego las pone a leer tu página, tu post o tu email. Te llevas fichas de persona, una lista de fricciones ordenada y un banco de prompts para seguir tu visibilidad en asistentes de IA.

## Cuándo usarla
- Vas a publicar una landing nueva y quieres saber qué objeción frenaría a cada comprador antes de lanzarla.
- Tienes transcripciones de llamadas y quieres pasar de un ICP estático a cómo evalúa y compra cada perfil.
- Necesitas la lista de preguntas que tu comprador haría a ChatGPT o a Perplexity para medir si apareces.

## Ejemplo
> "Simula la página de precios de Lumo con las personas que guardamos el mes pasado."

Con Lumo (empresa ficticia), la skill carga las fichas de `context/icp/` y la página que le pasas. Cada persona puntúa siete lentes de 1 a 5 (claridad, relevancia, pruebas, objeciones, lenguaje, siguiente paso y confianza), siempre con una observación concreta de la página. Después pasa al modo escéptico, donde cada persona dice la frase exacta que la haría cerrar la pestaña.

## Qué entrega
- `context/icp/MMAA-personas-comportamentales.md`, `MMAA-simulacion-<pieza>.md` y `MMAA-prompts-aeo.md`.
- De 3 a 5 fichas de 14 campos con fuente y confianza en cada uno, incluida al menos una persona escéptica.
- Nivel de enriquecimiento declarado y la siguiente fuente que más subiría la fidelidad.
- En la simulación: probabilidad de conversión por persona, fricciones ordenadas y recomendaciones.
- De 15 a 30 prompts por persona, con los diez primeros asignados a piezas de contenido.

## Lee y alimenta
- Lee: `context/icp/`, `context/positioning/`, `context/messaging/`, `context/company/`, `context/transcripciones/`, `context/win-loss/`.
- Antes: `/icp-research`, `/customer-interviews`, `/win-loss`.
- Después: `/positioning`, `/messaging`, `/aeo-strategy`, `/website-copy`.

## Cómo llamarla
`/icp-behavioural` o con tus palabras: "prueba este mensaje con mis compradores".
