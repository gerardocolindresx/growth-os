# Cómo trabajo

Trabajo con Claude Code en growth, producto y marketing. Las skills de este repo son la parte que se ve. Debajo hay un sistema con cuatro piezas: dónde vive el contexto, unas reglas que se aplican a todo, una forma fija de guardar las cosas y unos flujos que encadenan skills. Sin eso, cada skill empieza de cero y se inventa lo que no sabe.

## Las 4 capas

| Capa | Dónde | Qué regla sigue |
|---|---|---|
| 1 · Cimientos | `context/` | Quién soy o quién es el cliente, a quién se dirige, qué dice y cómo lo dice. Manda sobre todo lo demás. |
| 2 · Investigación | Reuniones, web, documentos, conectores | Entra solo cuando la tarea lo pide y se guarda con fecha. |
| 3 · Ejecución | Las skills de `plugins/` | Producen a partir de la capa 1. Nunca deciden la marca ni el mensaje. |
| 4 · Feedback | Decisiones tomadas, commits, auditorías | Lo que funciona pasa a referencia. Una regla que repito dos veces se escribe. |

La capa 1 es la que más cuesta y la que más rinde. Un post, una secuencia de outbound o una landing salen mejor cuando Claude lee antes el ICP, el posicionamiento y la voz que cuando se los explico en el prompt cada vez.

## Reglas de sesión

1. Plan primero. Antes de una tarea que no sea trivial, Claude me enseña qué ha entendido, qué pasos va a seguir, qué archivos va a crear y qué significa terminado. Hasta que lo apruebo, no ejecuta.
2. Una sesión, una tarea. Si a mitad pido otra cosa, abro otra sesión. Las sesiones se llaman `MM-AA · Tarea`.
3. Contexto controlado. Cuando la conversación va por el 75% de la ventana, Claude prepara un prompt de traspaso con lo hecho, lo pendiente, los archivos que importan y lo decidido.
4. Modelo según la tarea. Búsquedas y extracción con modelos pequeños; estrategia, escritura y análisis con el grande.
5. Cerrar guardando. Al terminar, todo queda en la carpeta del proyecto y se decide si se hace commit.

## Reglas de contenido

Están en [`reglas/`](reglas/) y las aplican todas las skills:

- [`escritura-sin-ia.md`](reglas/escritura-sin-ia.md): la lista de estructuras, expresiones, palabras y formatos que delatan un texto de IA. Todo lo publicable pasa por ella antes de entregarse.
- [`evidence-bound-outputs.md`](reglas/evidence-bound-outputs.md): lo que sale de una transcripción lleva cita textual con hablante o se marca `[INFERIDO]`.
- [`pii-redaction.md`](reglas/pii-redaction.md): los datos personales de clientes finales se enmascaran antes de pasarlos al modelo, guardarlos o compartirlos.

Y tres más que van en el `CLAUDE.md`:

- Cada cifra propia sale de un único archivo, `context/docs/pruebas-y-casos.md`. Si no está ahí, no se publica.
- Si un archivo de contexto está vacío, la skill lo dice y ofrece la skill que lo rellena. No se inventa.
- Un cliente, una carpeta. Los datos, la voz y la estrategia de un cliente no se cruzan con los de otro.

## Cómo se guardan las cosas

- Lo que trae una skill de investigación se guarda con fecha: `MMAA-tema.md`, por ejemplo `1126-icp.md`.
- Por cada tema hay un archivo actual sin fecha (`context/icp/icp.md`). La skill propone el cambio en ese archivo y yo decido si entra.
- Cada proyecto o cliente vive en `active-projects/<nombre>/` con un README que dice dónde estamos y un registro de cambios. Al terminar pasa a `_archivo/`.

## Empezar con la plantilla

[`plantilla-espacio/`](plantilla-espacio/) es esta misma estructura vacía: un `CLAUDE.md` para rellenar, las carpetas de `context/` con un archivo por tema marcado `Estado: pendiente de rellenar`, las reglas en `.claude/rules/` y las carpetas de `outputs/`.

```bash
cp -R sistema/plantilla-espacio ~/mi-espacio
```

Después abre Claude Code en `~/mi-espacio`, rellena el `CLAUDE.md` y pasa por orden `/company-context`, `/icp-research`, `/competitor-research`, `/positioning`, `/messaging` y `/tov-guidelines`. Con eso, el resto de skills ya tienen de dónde leer.

Los flujos que uso a diario están en [`flujos.md`](flujos.md).
