---
name: icp-behavioural
description: 'Crea personas de comprador basadas en comportamiento (cómo deciden) a partir de evidencia: context/icp, entrevistas, llamadas y reseñas. Después simula cómo evalúa cada persona una página, un perfil, un post o un mensaje, con puntuación por criterios y fricciones ordenadas, y genera un banco de prompts para seguir tu visibilidad en buscadores y asistentes de IA. Dos modos: Construir (personas) y Simular (probar una URL o un texto contra las personas guardadas). Úsala cuando digas "personas comportamentales", "simula esta página con mis personas", "prueba este mensaje con mis compradores", "personas sintéticas", "cómo reaccionaría mi cliente a", "banco de prompts AEO"; también "behavioural personas", "buyer simulation". Lee context/icp primero. No es para el perfil estático de ICP (usa /icp-research) ni para preparar entrevistas (usa /customer-interviews).'
version: '1.0.0'
---

# ICP comportamental

Construye personas comportamentales (cómo deciden los compradores) a partir de evidencia y después simula su reacción ante una URL, un perfil, un post o un mensaje. Son **hipótesis predictivas**, no hechos. Todo lo que no tenga fuente detrás va como `[INFERIDO]`.

## Antes de empezar

- Lee `context/icp/`, `context/positioning/`, `context/messaging/` y `context/company/`. Si hay llamadas o entrevistas en `context/transcripciones/` o un análisis en `context/win-loss/`, son la mejor evidencia que vas a tener.
- Si `context/icp/` está vacío, sugiere `/icp-research` primero: sin evidencia, las personas serían inventadas. Si un archivo está vacío o marcado como pendiente, no inventes su contenido: pregunta o propón un borrador.
- Pregunta qué grupo de compradores toca. En una empresa, el segmento concreto. Si trabajas con tu marca personal, los compradores pueden ser quien te contrata, quien compra tus servicios o quien sigue tu contenido: son grupos distintos y no se mezclan.
- Si es un cliente, trabaja en `active-projects/<cliente>/context/icp/`. Nunca mezcles personas de un cliente con las de otro.
- Plan primero: antes de ejecutar, di qué modo vas a usar, qué archivos de `context/` vas a leer, el nivel de enriquecimiento que esperas y qué vas a producir. Espera el visto bueno.

## Modos

- **Modo 1, Construir:** la primera vez. Fases 1, 2, 3, 5 y 6 y la revisión final.
- **Modo 2, Simular:** se repite contra cualquier URL, perfil, post o mensaje con las fichas ya guardadas. Solo la fase 4.

No la uses solo para investigar competidores (`/competitor-research`), para extraer la marca visual (`/brand-kit`) ni para escribir mensajes sin investigación (`/messaging`).

## Entradas

**Obligatorias:** Modo 1: la URL de la web o del perfil de LinkedIn de la marca y el grupo de compradores. Modo 2: la URL o el texto que quieres probar y las fichas de persona guardadas.

| Entrada opcional | Efecto en el enriquecimiento |
|---|---|
| Transcripciones de llamadas o entrevistas (de `context/transcripciones/`, `/win-loss` o tu herramienta de notas de reuniones) | Del nivel 1 al 3, el mayor salto |
| Notas de propuestas, emails, comentarios | Del nivel 3 al 4 |
| Reseñas, publicaciones en foros y comunidades, comentarios en LinkedIn | Del nivel 3 al 4 |
| Archivos existentes en `context/icp/` | Valida y amplía |
| Casos de éxito, testimonios | Mejora el nivel 1 |

Declara el nivel de enriquecimiento (1 = solo la web, 4 = llamadas + entrevistas + notas + reseñas) y el techo de confianza que permite. Sugiere la siguiente entrada que más subiría la fidelidad.

Transcripciones: saca citas, objeciones, vocabulario y criterios de decisión con hablante y marca de tiempo. Antes, enmascara nombres, emails y teléfonos según `.claude/rules/pii-redaction.md` (`[CLIENTE]`, `[EMAIL]`, `[TELÉFONO]`). Mantén cargo, empresa y fase.

## Pasos

1. **Fase 1, entrada y nivel.** Valida la URL. Lee las páginas fuente (home, quiénes somos, servicios, casos de éxito, testimonios, precios, LinkedIn). Declara el nivel. Extrae los datos en bruto y normalízalos.
2. **Fase 2, base de ICP.** Caso de uso principal; firmografía (sector, tamaño, fase, geografía); tecnografía si aplica; segmentos; **ICP negativo** con evidencia; señales de intención (los detonantes que hacen que un comprador empiece a buscar). Reutiliza `context/icp/` en vez de rehacerlo.
3. **Fase 3, fichas de persona.** De 3 a 5 personas (champion y comprador económico por segmento) con la ficha de 14 campos:
   - *Identidad:* 1 alias (sintético), 2 cargo y seniority, 3 tipo y tamaño de empresa, 4 papel en la decisión (champion / comprador / bloqueador).
   - *Comportamiento:* 5 objetivos y KPIs, 6 detonante que inicia la búsqueda, 7 dónde se informa, 8 cómo evalúa (pasos, a quién consulta), 9 vocabulario (términos concretos que usa).
   - *Fricción:* 10 objeciones (concretas, no "precio, competencia"), 11 escepticismo de 1 a 5, 12 motivos de descarte inmediato, 13 barreras para cambiar o actuar.
   - *Evidencia:* 14 fuentes y confianza por campo (`[VERIFICADO: fuente, fecha]` / `[INFERIDO]`).
   Incluye al menos una cita textual por persona o márcala como "no disponible".
   Control de sesgo: no hagas personas complacientes; añade al menos una persona escéptica con tu posicionamiento.
4. **Fase 5, banco de prompts (AEO).** De 15 a 30 prompts por persona repartidos entre descubrimiento, consideración y decisión, con el vocabulario de la persona. Quita duplicados, prioriza y asigna los 10 primeros a piezas de contenido.
5. **Fase 6, autoevaluación.** Revisa completitud, calidad de la evidencia y concreción del comportamiento; pregúntate "¿qué hay inventado en esta persona?" y señálalo antes de entregar.
6. **Revisión.** Enseña: resumen, nivel, personas y principales huecos. Opciones: aprobar / pedir cambios / simular ahora. Espera el visto bueno antes de guardar.
7. **Fase 4, simulación (Modo 2).** Cada persona evalúa el objetivo con 7 lentes, puntuadas de 1 a 5 con una observación concreta de la página (ninguna puntuación sin observación): claridad, relevancia, pruebas, manejo de objeciones, coincidencia de lenguaje, claridad del siguiente paso y señales de confianza. Después pasa al **modo escéptico**: la persona dice la objeción exacta que la frenaría. Resultado por persona: probabilidad de conversión (baja / media / alta, justificada), lista de fricciones ordenada y recomendaciones concretas.
8. **Monta y guarda** tras la confirmación (Modo 1 = informe completo; Modo 2 = solo la sección de simulación).

## Herramientas de investigación

Usa búsqueda web y lectura de páginas. Si tienes un conector de búsqueda web o de extracción de páginas, úsalo. Para muestras de voz, busca en Reddit, G2, comentarios de LinkedIn y comunidades del sector. Cada afirmación importante necesita al menos 3 fuentes; cítalas como `[VERIFICADO: url, consultado AAAA-MM-DD]`. Filtra por fecha todo lo que se presente como "reciente".

## Evidencia y controles de calidad

Antes de entregar:

- [ ] Todas las fichas tienen los 14 campos con procedencia y confianza
- [ ] Hay puntuación de escepticismo; el vocabulario tiene términos concretos
- [ ] Las objeciones son concretas; al menos una cita textual por persona (o "no disponible")
- [ ] El ICP negativo está documentado con evidencia
- [ ] De 15 a 30 prompts por persona en los 3 niveles de intención; los 10 primeros asignados a contenido
- [ ] (Modo 2) 7 lentes por persona con observaciones de la página; modo escéptico hecho
- [ ] Anexo de fuentes con URL y fecha de acceso; nivel declarado; campos inferidos etiquetados; huecos de datos con cómo rellenarlos
- [ ] Al menos un 50 % de afirmaciones verificadas y como máximo un 20 % `[INFERIDO]`. Si no se llega, baja la etiqueta de confianza en vez de rellenar

## Al terminar

- Guarda en `context/icp/` (o en `active-projects/<cliente>/context/icp/` si es un cliente):
  - Fichas de persona: `MMAA-personas-comportamentales.md`
  - Resultados de simulación: `MMAA-simulacion-<pieza>.md`
  - Banco de prompts: `MMAA-prompts-aeo.md`
- Si ya hay un archivo actual sin fecha para alguno de estos temas, propón el cambio ahí en vez de duplicarlo, y espera confirmación antes de tocar `context/`.
- Evidencia: las citas de transcripciones van textuales, con hablante y, si se puede, marca de tiempo. Lo que no tenga cita baja de confianza o se marca `[INFERIDO]`; nunca se inventa una cita. Las cifras propias salen solo de `context/docs/pruebas-y-casos.md`. Los datos personales de clientes finales van enmascarados.
- Siguiente paso sugerido: `/positioning` o `/messaging` con las fricciones encontradas; `/aeo-strategy` con el banco de prompts; `/website-copy` si la simulación fue sobre una página.
