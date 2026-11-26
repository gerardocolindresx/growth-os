# growth-os para cualquier agente de código

Este archivo es para agentes que no son Claude Code: Codex, Cursor o cualquiera que pueda leer archivos y ejecutar comandos. En Claude Code todo esto llega al instalar los plugins.

## Dos carpetas distintas

- El repo es esta carpeta, donde se haya clonado. Todo lo que hay aquí es documentación: skills, reglas, plantilla y flujos.
- La carpeta de trabajo es donde vive lo del usuario: su `CLAUDE.md` o `AGENTS.md`, `context/`, `outputs/` y `active-projects/`. Por ejemplo `~/mi-espacio`.

Nunca escribas archivos del usuario dentro de este repo: es público y se perderían al actualizarlo. Si el usuario ha abierto el repo como carpeta de trabajo, díselo una vez y ofrece crear una aparte antes de hacer nada:

```
cp -R <ruta a este repo>/sistema/plantilla-espacio <carpeta de trabajo>
```

## Al empezar cada sesión

1. Lee el `CLAUDE.md` o `AGENTS.md` de la carpeta de trabajo. Ahí está quién es el usuario, qué encargo tiene y el mapa de carpetas.
2. Lee las reglas de `.claude/rules/` de la carpeta de trabajo. Si no existen, usa las de `sistema/reglas/` de este repo.
3. Mira qué archivos de `context/` existen y cuáles dicen `Estado: pendiente de rellenar`. Así sabes qué puedes usar y qué falta.

En Claude Code esto pasa solo. Aquí te toca hacerlo a ti en cada sesión.

## Los comandos son archivos de skill

En Claude Code el usuario escribe `/positioning` o `/account-qualification`. Cuando te pida uno de esos, o algo que encaje con una skill, lee el archivo y síguelo en la carpeta de trabajo:

| El usuario dice | Lee y sigue |
|---|---|
| `/growth-os`, "por dónde empiezo", "qué skill uso" | `plugins/nucleo/skills/growth-os/SKILL.md` |
| `/company-context`, "investiga esta empresa" | `plugins/contexto/skills/company-context/SKILL.md` |
| `/icp-research`, "quién es nuestro cliente ideal" | `plugins/contexto/skills/icp-research/SKILL.md` |
| `/account-qualification`, "qué cuentas atacamos primero" | `plugins/outbound-y-ventas/skills/account-qualification/SKILL.md` |
| `/ab-testing`, "diseña un test" | `plugins/experimentacion-y-web/skills/ab-testing/SKILL.md` |
| `/anti-ai-slop`, "que no suene a IA" | `plugins/nucleo/skills/anti-ai-slop/SKILL.md` |
| cualquier otro `/<nombre>` | `plugins/*/skills/<nombre>/SKILL.md` |

Si una skill cita un archivo de `references/`, está en la misma carpeta que su `SKILL.md`. La lista completa de skills, con qué hace cada una, está en el `README.md` de cada plugin.

## Traducir lo que es propio de Claude Code

- Donde una skill pida preguntar con opciones, pregunta en el chat y pon las opciones como lista numerada.
- Donde una skill pida usar subagentes, haz los pasos uno detrás de otro si no puedes lanzarlos en paralelo.
- Donde una skill hable de un conector (búsqueda web, CRM, reuniones), usa la herramienta equivalente que tengas. Si no tienes ninguna, pide los datos al usuario.
- Donde una skill diga `.claude/rules/`, se refiere a la carpeta de trabajo.

## Qué carpeta es cada ruta

| Ruta | Dónde está |
|---|---|
| `plugins/`, `sistema/`, `herramientas.md` | En este repo. Solo se leen. |
| `context/`, `outputs/`, `active-projects/`, `.claude/rules/`, `CLAUDE.md` | En la carpeta de trabajo. Aquí se lee y se escribe. |

## Reglas

Se aplican igual que en Claude Code:

- Plan primero en tareas de varios pasos. Enseña el plan y espera el visto bueno.
- Lee `context/` antes de producir. Si falta un archivo, dilo y ofrece la skill que lo rellena. No lo inventes.
- Cada dato con su fuente. Lo supuesto va marcado `[INFERIDO]`. Las citas de llamadas, textuales y con quién lo dijo.
- No envíes ni publiques nada. Prepara borradores y el usuario los envía.
- Enmascara los datos personales de clientes finales antes de guardarlos.
- Guarda los resultados como `MMAA-tema.md` donde diga la skill, normalmente en `context/<tema>/` o en `outputs/<canal>/`.
- Un cliente, una carpeta. No mezcles el contexto de uno con el de otro.

## Relacionado

- [README.md](README.md): qué es y cómo instalarlo
- [sistema/README.md](sistema/README.md): cómo trabajo
- [sistema/flujos.md](sistema/flujos.md): los recorridos que encadenan skills
- [plugins/nucleo/skills/growth-os/SKILL.md](plugins/nucleo/skills/growth-os/SKILL.md): lo primero que conviene ejecutar
