# skill-reviewer

Puntúa un SKILL.md en diez puntos y revisa su ficha con las mismas reglas que siguen todas las skills de growth-os. Te llevas una nota sobre 20, la línea exacta que falla en cada punto y los arreglos listos para pegar.

## Cuándo usarla
- Acabas de escribir una skill para preparar battlecards y quieres saber si otra persona podría usarla sin preguntarte nada.
- Has adaptado una skill que encontraste en GitHub y sospechas que sigue guardando en carpetas que tu sistema no tiene.
- Una skill de emails de outbound da resultados distintos cada vez y quieres ver qué le falta.

## Ejemplo
> "Revisa la skill de informes semanales que he escrito para el equipo de marketing de Lumo y dime si está lista para compartirla."

Lumo (empresa ficticia) es un SaaS de gestión de turnos para clínicas en España. La skill lee el SKILL.md, cuenta los caracteres de la descripción y sus disparadores, y comprueba que lee de `context/` y guarda en `outputs/` con el nombre correcto. Después revisa la ficha contra la plantilla y contra la lista de frases que suenan a IA.

## Qué entrega
- La revisión en el chat, o en `outputs/skills/MMAA-revision-<nombre-skill>.md` si quieres guardarla.
- Una tabla con la nota de cada dimensión y la frase del archivo que la justifica.
- El repaso de la ficha README.md punto por punto.
- Los arreglos ordenados de más a menos impacto.
- Una línea final que dice si la skill está sobredimensionada y qué cortarías.

## Lee y alimenta
- Lee: `references/convenciones-growth-os.md`, dentro de la propia skill. No necesita archivos de `context/`.
- Antes: `/steal` si la skill viene de fuera.
- Después: vuelve a pasarla hasta llegar a 18 sobre 20.

## Cómo llamarla
`/skill-reviewer` o con tus palabras: "puntúa esta skill y dime qué le falta".
