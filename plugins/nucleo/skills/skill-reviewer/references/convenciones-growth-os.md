# Convenciones de growth-os para skills

Referencia para `/skill-reviewer` y `/steal`. Una skill de growth-os funciona dentro de un espacio de trabajo con esta estructura y respeta estas reglas.

## Estructura del espacio de trabajo

```
CLAUDE.md
context/            capa 1, los cimientos: manda sobre todo
  company/          perfil de la empresa o de la marca personal
  icp/              cliente ideal, dolores, personas
  competitors/      competidores y referentes
  positioning/      posicionamiento
  expert-pov/       punto de vista y frameworks
  messaging/        pitch, bio, CTA, mensajes por audiencia
  brand/            voz y tono, DESIGN.md
  goals/            objetivos, KPIs, measurement.md
  win-loss/         por qué se gana y se pierde
  docs/             pruebas-y-casos.md (única fuente de cifras propias), servicios
  transcripciones/  llamadas y reuniones en .md
outputs/<canal>/    content/, social/linkedin/, website/, seo-aeo/,
                    product-marketing/, ventas/, experimentos/
active-projects/<proyecto>/   un proyecto o cliente por carpeta, con README (estado y registro)
```

## Reglas del sistema

Las skills las aplican; no hace falta que las copien enteras.

1. Contexto antes de producir: la skill lee primero los archivos de `context/` que necesita. Si falta uno, lo dice y ofrece la skill que lo rellena (`/company-context`, `/icp-research`, `/competitor-research`, `/positioning`, `/messaging`, `/tov-guidelines`, `/brand-kit`, `/expert-pov`, `/goals`, `/funnel-strategy`, `/win-loss`). Nunca inventa ese contexto.
2. Plan primero: en tareas de varios pasos, enseña antes un plan corto (qué ha entendido, pasos, qué archivos va a crear) y espera el visto bueno.
3. Evidencia: todo dato, cifra o cita lleva su fuente. Las suposiciones se marcan `[INFERIDO]`. Las citas de transcripciones van textuales y con hablante. Las cifras propias salen solo de `context/docs/pruebas-y-casos.md`.
4. Datos personales: en transcripciones y registros con datos de clientes finales se enmascaran nombres, emails, teléfonos y números de cuenta antes de guardar o compartir (`.claude/rules/pii-redaction.md`).
5. Texto publicable: antes de entregarlo se repasa contra `.claude/rules/escritura-sin-ia.md` o con `/anti-ai-slop`.
6. Guardado: `MMAA-tema.md` (mes y año, ej. `1126-battlecard-acme.md`) en `outputs/<canal>/` o en la carpeta del proyecto. Si existe un archivo actual sin fecha para ese tema (ej. `context/icp/icp.md`), la skill propone el cambio en ese archivo en vez de duplicarlo.
7. Un cliente, una carpeta: nunca mezcla datos, voz ni estrategia de un cliente con otro.

## Forma del SKILL.md

Frontmatter:
- `name`: kebab-case, igual que el nombre de la carpeta.
- `description`: en español, una sola línea entre comillas simples, 900 caracteres como máximo. Dice qué hace, qué entrega y cuándo usarla, con 4 a 8 disparadores entre comillas en español y 2 o 3 en inglés. Si hay una skill hermana con la que se confunde, termina con «No es para X (usa /otra)».
- Sin `license`, `author` ni metadatos de autoría. Se admite `version: '1.0.0'`.

Cuerpo:
- Empieza con `## Antes de empezar`: qué archivos de `context/` lee (rutas exactas), qué hace si faltan y si la tarea pide plan primero.
- Conserva el método completo: pasos, criterios, tablas de puntuación, plantillas de salida.
- Termina con `## Al terminar`: dónde y con qué nombre guarda, qué reglas de evidencia aplican, el repaso anti-IA si produce texto publicable y qué skill sugiere después.
- Español de España, tuteando. Los nombres de frameworks conocidos se quedan en su idioma (JTBD, MEDDIC, ICE…).
- Sin nada comercial del autor original: ni su empresa o producto, ni enlaces a su web, ni llamadas a contratar. Los conectores o MCP de pago se generalizan («si tienes un conector de búsqueda web o de CRM, úsalo; si no, pide los datos»).
- Sin datos personales de nadie real: nombres propios, rutas `/Users/...`, clientes o empresas reales, personas de reuniones. La skill habla de «tú» y de «tu empresa o marca».
- Los archivos de texto de `references/` siguen el mismo criterio. Scripts y binarios se copian tal cual.

## Ficha README.md

Va en la misma carpeta que el SKILL.md. Es texto público, así que sigue `.claude/rules/escritura-sin-ia.md`: palabras de diario, frases cortas, sin negritas, sin emojis, sin rayas largas, sin hashtags, sin «no es X, es Y» ni el resto de estructuras de esa lista, sin empezar dos frases seguidas igual. No menciona licencias ni de dónde viene la skill.

Plantilla:

```markdown
# nombre-de-la-skill

Una o dos frases: qué hace y qué te llevas.

## Cuándo usarla
- Caso real de growth 1 (una línea, concreto).
- Caso 2.
- Caso 3 (opcional).

## Ejemplo
> El prompt que escribirías, entre comillas de cita, con datos de Lumo.

Qué hace la skill con ese prompt, en 2 o 3 frases: qué lee, qué pregunta, qué pasos sigue.

## Qué entrega
- El archivo que crea y dónde (`outputs/.../MMAA-....md`).
- Las partes principales del resultado (3 a 5 viñetas).

## Lee y alimenta
- Lee: rutas de `context/` que usa.
- Antes: skills que conviene haber pasado.
- Después: skills que siguen.

## Cómo llamarla
`/nombre-de-la-skill` o con tus palabras: "frase natural que la dispara".
```

Empresa del ejemplo, la misma en todas las fichas: Lumo, un SaaS B2B de gestión de turnos para clínicas en España. Lleva «(empresa ficticia)» la primera vez que aparece en cada ficha. El ejemplo describe lo que la skill haría; nunca inventa resultados ni cifras de Lumo.
