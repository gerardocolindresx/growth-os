<h1 align="center">growth-os</h1>

<p align="center">Mi sistema de trabajo con Claude Code para growth, producto y marketing.<br>82 skills en 10 plugins, unas reglas que cumplen todas, una plantilla de espacio de trabajo y los flujos que uso cada semana. Todo en español.</p>

<p align="center">
  <a href="#instalar">Instalar</a> ·
  <a href="#qué-cambia-con-growth-os">Qué cambia</a> ·
  <a href="#los-plugins">Plugins</a> ·
  <a href="#los-flujos">Flujos</a> ·
  <a href="#preguntas">Preguntas</a>
</p>

<p align="center">
  <img src="assets/blueprint.png" alt="Cómo trabaja growth-os en un proyecto de outbound: fases, skills, reglas y herramientas" width="100%">
  <br>
  <sub><a href="assets/blueprint.png">Abrir el diagrama a tamaño completo</a></sub>
</p>

Lo uso para montar el contexto de un cliente, hacer outbound, diseñar experimentos de conversión, escribir contenido y preparar lanzamientos.

Una skill es una carpeta con instrucciones (`SKILL.md`) que Claude lee y aplica cuando la tarea lo pide. Un plugin es un grupo de skills que se instala de una vez. No hace falta saber programar para usarlos.

## Qué cambia con growth-os

| | Claude Code solo | Claude Code con growth-os |
|---|---|---|
| Empezar una tarea | Hace lo primero que le pides, con lo que pongas en el prompt. | `/growth-os` mira qué contexto tienes, propone el camino y te dice qué falta antes de empezar. |
| Escribir un mensaje | Cada texto sale de cero y suena distinto. | Lee tu ICP, tu posicionamiento y tu voz en `context/`, y repasa el texto contra una lista de frases de IA. |
| Datos y cifras | Escribe "mejora del 30 %" y no sabes de dónde sale. | Cada dato lleva fuente. Lo supuesto va marcado `[INFERIDO]` y tus cifras salen de un único archivo. |
| Experimentos | Un test se lanza y nadie recuerda cómo se iba a medir. | `/ab-testing` fija hipótesis, métrica, muestra y cuándo parar antes de lanzar. |
| Llamadas de venta | Se quedan en la grabación. | Se guardan como archivos, se analizan con citas y lo que se repite vuelve a tus mensajes. |
| Un cliente nuevo | Le explicas todo otra vez en cada sesión. | Tiene su carpeta con su contexto, y nunca se mezcla con otro. |

## Cómo funciona

Las skills no trabajan solas. Antes de producir nada, leen una carpeta `context/` con lo que hay que saber de la empresa o la marca: a quién se dirige, cómo se posiciona, qué dice y cómo lo dice. Si falta algo, la skill lo dice y te ofrece la que lo rellena. Así un post, una secuencia de outbound y una landing salen del mismo sitio y dicen lo mismo.

Encima de eso hay unas pocas reglas que se cumplen siempre:

- Plan primero: en tareas de varios pasos, Claude enseña lo que va a hacer y espera tu visto bueno.
- Cada dato lleva fuente. Lo que sea una suposición se marca `[INFERIDO]`, y las citas de llamadas van textuales y con quién lo dijo.
- Lo que se publica pasa por una lista de patrones que delatan un texto de IA.
- Los datos personales de clientes finales se enmascaran antes de guardarlos o compartirlos.
- Todo se guarda con fecha (`MMAA-tema.md`) en una carpeta fija, y un cliente nunca se mezcla con otro.

El detalle está en [`sistema/`](sistema/): [cómo trabajo](sistema/README.md), [las reglas](sistema/reglas/), [la plantilla](sistema/plantilla-espacio/) y [los flujos](sistema/flujos.md).

## Los plugins

| Plugin | Skills | Para qué |
|---|---|---|
| [nucleo](plugins/nucleo/) | 4 | Por dónde empezar, revisión anti-IA y herramientas para crear skills |
| [contexto](plugins/contexto/) | 13 | Los cimientos: empresa, ICP, competencia, posicionamiento, mensajes, voz, embudo, objetivos y win-loss |
| [investigacion](plugins/investigacion/) | 6 | Señales recientes, vídeos, libros, reuniones, referentes y el lenguaje del cliente |
| [outbound-y-ventas](plugins/outbound-y-ventas/) | 10 | De la lista de cuentas a la reunión y de la reunión al cierre |
| [experimentacion-y-web](plugins/experimentacion-y-web/) | 8 | Tests A/B, auditoría de webs, copy, landings y lead magnets |
| [contenido-y-linkedin](plugins/contenido-y-linkedin/) | 15 | LinkedIn, newsletter, estrategia y operación de contenido |
| [aeo-y-seo](plugins/aeo-y-seo/) | 5 | Que te encuentre Google y te citen ChatGPT y Perplexity |
| [lanzamientos](plugins/lanzamientos/) | 5 | Plan de lanzamiento, storytelling, casos de cliente, webinars y pricing |
| [calidad-del-mensaje](plugins/calidad-del-mensaje/) | 4 | Revisar claims, coherencia entre canales y posicionamiento frente a la competencia |
| [metodo-gtm](plugins/metodo-gtm/) | 12 | El go-to-market completo en 12 fases, siguiendo el método GTM Strategist |

Cada skill tiene una ficha con cuándo usarla, un ejemplo, qué entrega y con qué otras se encadena. Si no sabes cuál usar, `/growth-os` te lo dice.

## Los flujos

| Flujo | Recorrido |
|---|---|
| Contexto de un cliente nuevo | `/company-context` → `/icp-research` → `/competitor-research` → `/positioning` → `/messaging` → `/tov-guidelines` |
| Outbound a una cuenta | `/account-qualification` → `/signal-scan` → `/prospect-research` → `/multithread-outreach` → `/email-sequences` → `/call-analysis` → `/follow-up-emails` |
| Experimento de conversión | `/website-score` → `/claim-check` → `/ab-testing` → `/website-copy` |
| Post o newsletter | `/content-strategy` → `/linkedin-weekly-content` → posts → `/content-atomizer` → `/anti-ai-slop` |
| Lanzamiento | `/product-launch` → `/pricing-packaging` → `/message-consistency-check` → `/case-study` |

Paso a paso, con lo que deja cada skill, en [`sistema/flujos.md`](sistema/flujos.md).

## Instalar

1. Añade el marketplace y elige los plugins que quieras.

   En la app de escritorio: pulsa + junto al cuadro de texto, entra en Plugins, elige Add marketplace y escribe `gerardocolindresx/growth-os`.

   En una sesión de Claude Code, un plugin por línea:
   ```
   /plugin install nucleo --marketplace gerardocolindresx/growth-os
   /plugin install contexto --marketplace gerardocolindresx/growth-os
   ```
   Cambia el nombre por el plugin que quieras (`outbound-y-ventas`, `contenido-y-linkedin`, etc.). En versiones antiguas de Claude Code, añade antes el marketplace con `/plugin marketplace add gerardocolindresx/growth-os` y después `/plugin install contexto@growth-os`.

2. Copia la plantilla del espacio de trabajo donde vayas a trabajar:
   ```bash
   git clone https://github.com/gerardocolindresx/growth-os.git
   cp -R growth-os/sistema/plantilla-espacio ~/mi-espacio
   ```

3. Abre Claude Code en esa carpeta, rellena el `CLAUDE.md` y pasa `/company-context`. A partir de ahí, `/growth-os` te guía.

Si prefieres una skill suelta sin instalar plugins, copia su carpeta en `~/.claude/skills/`.

## Qué necesitas

- [Claude Code](https://claude.com/product/claude-code).
- Para las skills de investigación, una búsqueda web conectada (la de Claude Code vale). Si tienes conectores de CRM o de reuniones, las skills los usan; si no, te piden los datos.

Las herramientas que uso alrededor (mis otros repos y los conectores) están en [`herramientas.md`](herramientas.md).

## Preguntas

- ¿Hace falta programar? No. Son archivos de texto y comandos que se escriben en el chat.
- ¿Envía algo por mí? No. Las skills preparan borradores; los emails, posts y mensajes los envías tú.
- ¿Solo funciona en Claude Code? Está pensado para Claude Code. Con otros agentes, como Codex, abre el repo y dile que lea [`AGENTS.md`](AGENTS.md).
- ¿Depende de la memoria del agente? No. Todo vive en archivos de tu carpeta, así que una sesión nueva empieza desde el mismo sitio.
- ¿Tengo que instalar los 10 plugins? No. Empieza por `nucleo` y `contexto`, y añade los que necesites.
- ¿Puedo usarlo con mis clientes? Sí. Lo que no se puede es redistribuirlo ni venderlo. Las condiciones están en [LICENSE](LICENSE).

## Qué hay en el repo

| Carpeta | Qué tiene |
|---|---|
| `plugins/` | Los 10 plugins. Cada skill lleva su `SKILL.md` y una ficha `README.md` con un ejemplo. |
| `sistema/` | Cómo trabajo, las reglas, la plantilla del espacio de trabajo y los flujos. |
| `assets/` | El diagrama de arriba y su HTML. |
| `herramientas.md` | Mis otros repos y los conectores que uso. |
| `AGENTS.md` | Instrucciones para usar el repo con otros agentes. |

## Autor

Gerardo Colindres, Growth Product Manager. Escribo sobre producto, growth e IA en [Archivo.md](https://gerardocolindres.substack.com) y en [LinkedIn](https://www.linkedin.com/in/gerardocolindres).

Puedes usar estas skills en tu trabajo y con tus clientes. Las condiciones están en [LICENSE](LICENSE).

---

## English

growth-os is my Claude Code operating system for growth, product and marketing: 82 skills in 10 plugins, the rules every skill follows, a workspace template and the workflows I run every week. Everything is written in Spanish.

The skills read a `context/` folder (ICP, positioning, messaging, voice) before producing anything, ask for a plan before multi-step work, cite a source for every claim, mask personal data and check public copy against a list of AI-writing patterns.

Install a plugin with `/plugin install <plugin> --marketplace gerardocolindresx/growth-os`. Start with `/growth-os`, which tells you which skill or workflow fits your task. Terms of use are in [LICENSE](LICENSE).
