# AGENTS.md

Instrucciones para cualquier agente de código (Codex, Cursor u otro) que trabaje con growth-os. Claude Code instala lo mismo como plugins; este archivo sirve cuando no hay plugins.

## Qué es
Una biblioteca de skills para growth, producto y marketing, en español. Cada skill es un archivo `SKILL.md` con instrucciones paso a paso.

## Cómo usarlo
1. Trabaja en la carpeta del usuario, no dentro de este repo. Si no tiene estructura, propón copiar `sistema/plantilla-espacio/`.
2. Lee el `CLAUDE.md` o `AGENTS.md` de la carpeta del usuario y sus reglas en `.claude/rules/`. Si no existen, aplica las de `sistema/reglas/` de este repo.
3. Cuando el usuario escriba un comando como `/positioning` o pida algo que encaja con una skill, busca `plugins/*/skills/<nombre>/SKILL.md` y síguelo.
4. Si no sabes qué skill usar, sigue `plugins/nucleo/skills/growth-os/SKILL.md`.

## Reglas que no cambian
- Plan primero en tareas de varios pasos.
- Lee `context/` antes de producir. Si falta un archivo, dilo y ofrece la skill que lo rellena.
- Cada dato con fuente; lo supuesto, marcado `[INFERIDO]`.
- No envíes ni publiques nada. Prepara borradores.
- Guarda los resultados como `MMAA-tema.md` en `outputs/<canal>/` o en `context/` según diga la skill.
