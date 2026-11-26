---
name: marketing-team-tracker
version: '1.0.0'
description: 'Mantiene una lista curada de equipos de marketing de referencia (referentes) y, cuando se lo pides, saca sus jugadas más fáciles de copiar, cada una clasificada en cinco patrones (producto como marketing, personajes y series, comunidad como distribución, creatividad rara, buscar pelea). Escanea las jugadas publicadas desde el último escaneo, las ordena por interacción y entrega un brief con fecha, un swipe file por equipo que solo crece y un roster vivo. Disparadores: "sigue a mis referentes de marketing", "busca inspiración de marketing", "actualiza el swipe file", "qué está haciendo X en marketing", "añade X a mis referentes", "referentes de marketing", "track marketing teams", "marketing swipe file". No es para analizar la amenaza de un competidor (usa /competitor-research) ni las noticias de un solo tema (usa /signal-scan).'
---

# Marketing team tracker

Mantén una lista viva de los equipos de marketing de los que merece la pena copiar y saca sus mejores jugadas cuando lo necesites. Cada jugada se clasifica en uno de cinco patrones, recibe una línea de «cópialo así» y se archiva en un swipe file que solo crece y del que tiran tus skills de contenido.

Prima de `/signal-scan`: esa responde «qué ha pasado con un tema en N días»; esta mantiene un roster fijo, clasifica según una taxonomía de jugadas y acumula un swipe file entre ejecuciones. Es una fuente de inspiración, no un dossier de amenazas (`/competitor-research`).

## Antes de empezar

- Lee siempre, antes de cualquier llamada externa:
  - `context/competitors/referentes/roster.md` (equipos, fuentes, `last_scanned`).
  - `context/competitors/referentes/swipe-file/<equipo>.md` de cada equipo que vayas a escanear.
  - `context/competitors/referentes/notas-de-ciclo.md` (decisiones, cosas que dejar de mirar, preguntas abiertas).
- Lee también, si existen, `context/positioning/` y `context/icp/`, para que el «cópialo así» encaje con tu marca y con tu cliente ideal.
- Si no existe el roster, la carpeta está vacía: ofrece crearla con el formato de abajo y pide los primeros equipos con `--add`. El roster empieza vacío; nunca lo rellenes con equipos inventados ni sugeridos por tu cuenta sin que la persona los acepte.
- Si falta `context/positioning/`, dilo y ofrece `/positioning`; puedes escanear igualmente, pero las líneas de «cópialo así» quedan marcadas `[INFERIDO]` en cuanto a encaje con tu marca.
- Plan primero: di qué equipos del roster vas a escanear, el `--days` y qué archivos vas a crear o actualizar. Espera el visto bueno.
- Una jugada es inspiración. Nunca la presentes como resultado tuyo; tus cifras salen solo de `context/docs/pruebas-y-casos.md`.

## Dónde viven los archivos

| Archivo | Ruta |
|---|---|
| Roster (equipos, fuentes, `last_scanned`) | `context/competitors/referentes/roster.md` |
| Swipe file, uno por equipo | `context/competitors/referentes/swipe-file/<equipo>.md` |
| Notas entre ciclos (decisiones, cosas que dejar, preguntas abiertas) | `context/competitors/referentes/notas-de-ciclo.md` |
| Brief con fecha | `outputs/content/research/MMAA-jugadas-marketing.md` |

Las carpetas y archivos se crean solo después del visto bueno. Si un referente es un creador de LinkedIn y no una empresa, también se puede añadir; pregunta antes.

### Formato del roster

```markdown
# Roster de referentes de marketing

| Equipo | Por qué está aquí | Persona que lo lleva (LinkedIn) | Página de empresa | Blog / changelog | Otras fuentes | Patrón dominante | last_scanned |
|---|---|---|---|---|---|---|---|
| <empresa o creador> | <una línea> | <url o «no encontrado»> | <url> | <url> | <newsletter, YouTube, comunidad> | <uno de los cinco> | AAAA-MM-DD |

## Retirados
| Equipo | Fecha | Motivo |
|---|---|---|
```

### Formato del swipe file de cada equipo

```markdown
# Swipe file · <equipo>

## Cambios recientes
- AAAA-MM-DD · <qué se añadió o cambió>

## Jugadas
### AAAA-MM-DD · <nombre de la jugada>
- Patrón: <uno, a veces dos>
- Qué hicieron: <dos o tres líneas>
- Cópialo así: <una línea>
- Interacción: <cifra con fuente o [no disponible]>
- Confianza: alta / media / baja
- Fuente: <URL> (accedido AAAA-MM-DD)
```

## Cuándo usarla

«sigue a mis referentes de marketing», «busca inspiración de marketing», «qué está haciendo {empresa} en marketing», inspiración para el calendario de contenidos, «añade {empresa} a mis referentes».

No la uses para un dossier de amenaza de un competidor (`/competitor-research`) ni para las noticias de un solo tema (`/signal-scan`).

Búsqueda local primero (obligatoria): lee el roster, el swipe file del equipo y las notas de ciclo antes de cualquier llamada externa. Una jugada que apuntaste el ciclo pasado puede responder ya la pregunta. Si sales fuera tras no encontrar nada, anótalo en el brief.

## Modos y opciones

| Modo | Qué hace |
|------|--------------|
| por defecto | Escanea los equipos del roster buscando jugadas desde cada `last_scanned`; entrega un brief y añade a los swipe files |
| `--team {nombre}` | Escaneo profundo de un solo equipo, sin tener en cuenta `last_scanned` |
| `--add {empresa}` / `--remove {empresa}` | Gestión del roster: resuelve las fuentes de un equipo nuevo o retira uno |
| `--days N` | Ventana hacia atrás por equipo (por defecto 30; usa 90 para un barrido trimestral) |

Herramientas: si tienes un conector de búsqueda y scraping web (Firecrawl o similar), úsalo; si no, la búsqueda web y la lectura de páginas que tengas. X/Twitter suele necesitar un conector de pago; si no lo tienes, dilo en el pie de cobertura.

## El ciclo de escaneo

1. Lee el estado. Carga roster, swipe files y notas de ciclo. Aplica las decisiones cerradas; suprime lo que las notas dicen que ya no se mira. Escanea solo el hueco desde `last_scanned`.
2. Resuelve las fuentes de cada equipo. El LinkedIn de la persona que lo lleva, la página de empresa y el blog o changelog. Resuélvelas antes de buscar; apunta las fuentes nuevas en el roster (después del visto bueno).
3. Escanea desde `last_scanned` con búsqueda y lectura de páginas: campañas, lanzamientos, golpes de efecto, cambios de posicionamiento, series de contenido y jugadas de comunidad dentro de la ventana. Ordenadas por interacción y con penalización por antigüedad. Prueba con un equipo antes de desplegar en todos.
4. Extrae, clasifica y escribe el «cópialo así». Para cada jugada nueva: ponle nombre, clasifícala en uno de los cinco patrones, escribe una línea de «cópialo así» y apunta confianza, URL de la fuente y fecha de acceso. Si no puedes citar una cita o una cifra, `[no disponible]`; nunca la inventes.
5. Agrupa entre equipos. Señala dónde dos o más equipos coinciden en el mismo patrón en este ciclo.
6. Enseña el borrador y guarda. Escribe el brief con fecha, añade las jugadas nuevas a cada swipe file, actualiza `last_scanned` y las notas de ciclo. Aplica la barrera de ciclo flojo antes de entregar.

Disciplina de actualización: lee primero el swipe file existente, compara en vez de añadir a ciegas y apunta una línea con fecha en «Cambios recientes»; si no hay cambios, no hay entrada.

## Los cinco patrones

Cada jugada cae en uno (a veces en dos).

| Patrón | La jugada |
|---------|----------|
| Producto como marketing | El producto es la campaña: una demo jugable, una herramienta gratuita, una función que se vende sola (por ejemplo, un conjunto de herramientas SEO gratuitas que traen tráfico cada mes) |
| Personajes y series | Personajes y series recurrentes en vez de anuncios sueltos (por ejemplo, un personaje ficticio que protagoniza todos los vídeos de la marca) |
| Comunidad como distribución | La comunidad se convierte en el canal de distribución (por ejemplo, certificaciones para usuarios y un Slack donde se ayudan entre ellos) |
| Creatividad rara | Creatividad tan extraña que la gente la comparte por ti (por ejemplo, una valla publicitaria casi vacía que obliga a buscar quién está detrás) |
| Buscar pelea | Pelearse a propósito con una categoría, un competidor o una norma (por ejemplo, una campaña que declara muerta la categoría en la que compite) |

## Barrera de ciclo flojo

Si un escaneo encuentra menos de 3 jugadas nuevas que merezca la pena copiar en todo el roster, dilo: entrega una nota corta de «ciclo flojo» que diga qué se revisó. No rellenes con jugadas débiles.

## Control de calidad

Antes de dar el trabajo por terminado:

- [ ] Búsqueda local hecha; brief anotado si saliste fuera tras no encontrar nada
- [ ] Fuentes de cada equipo resueltas (persona, página de empresa y blog nombrados, o «no encontrado»)
- [ ] Cada jugada tiene patrón, «cópialo así», URL de la fuente y fecha de acceso; ninguna cifra inventada
- [ ] Nada más antiguo que `--days N` como jugada nueva (lo anterior es contexto de fondo)
- [ ] Barrera de ciclo flojo aplicada
- [ ] Apartado de patrones compartidos cuando dos o más equipos coinciden
- [ ] `last_scanned` del roster y notas de ciclo actualizados (después del visto bueno)
- [ ] Afirmaciones inferidas marcadas `[INFERIDO]`

## Estructura del brief

- Cabecera: fecha, equipos escaneados, ventana y fuentes que no se pudieron revisar.
- Jugadas del ciclo, ordenadas por interacción: equipo, nombre, patrón, qué hicieron, cópialo así, fuente.
- Patrones compartidos entre equipos.
- Ideas para tu calendario: dos o tres jugadas que encajan con tu posicionamiento y tu ICP, marcadas `[INFERIDO]` si falta ese contexto.
- Pie de cobertura.

## Al terminar

- Guarda el brief en `outputs/content/research/MMAA-jugadas-marketing.md`, añade las jugadas a `context/competitors/referentes/swipe-file/<equipo>.md` y actualiza `roster.md` y `notas-de-ciclo.md`. Los cambios en `context/` se enseñan antes y se hacen con el visto bueno.
- Evidencia: cada jugada lleva URL y fecha de acceso; las cifras de interacción se citan o van como `[no disponible]`; las suposiciones, `[INFERIDO]`; las citas, textuales en su idioma original.
- El brief y el swipe file son investigación, no texto publicable. Lo que adaptes para publicar pasa por `.claude/rules/escritura-sin-ia.md` (o `/anti-ai-slop`) antes de entregarse.
- Siguiente paso: `/content-strategy` o `/linkedin-weekly-content` para convertir las jugadas en piezas; `/thought-leadership` si un patrón da para una pieza larga; `/signal-scan` si un equipo merece un escaneo de actualidad más amplio.
