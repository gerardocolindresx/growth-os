---
name: signal-scan
version: '1.0.0'
description: 'Responde «qué ha pasado con X en los últimos N días» para una persona, empresa, producto, tecnología o término de mercado y entrega un brief con fecha, citado y ordenado por interacción real (votos, likes, vistas, estrellas), no por SEO. Resuelve las entidades antes de buscar, amplía a comunidades vecinas, agrupa la misma historia vista en varias fuentes y recorre Reddit, Hacker News, noticias y rondas, GitHub, G2, Trustpilot, Product Hunt, LinkedIn y YouTube. Disparadores: "qué ha pasado con X en los últimos 30 días", "novedades de", "qué hay de nuevo con", "actividad reciente de", "escaneo de señales de", "últimos 30 días", "what happened with X", "signal scan on", "last 30 days". No es para un dossier completo de un competidor (usa /competitor-research).'
---

# Signal scan

Responde a «¿qué ha pasado con {tema} en los últimos N días?» para cualquier persona, empresa, producto, tecnología o término de mercado. El brief se ordena por lo que la gente de verdad ha movido (interacción), no por lo que posiciona en buscadores. Cada ejecución es nueva y acotada en el tiempo; el brief no es un archivo permanente.

## Antes de empezar

- Lee, si existen:
  - `context/company/` para saber desde qué empresa o marca miras el tema.
  - `context/competitors/` para ver si el tema ya es un competidor o referente con ficha.
  - `context/icp/` si el escaneo va a alimentar contenido o prospección (qué le importa a tu cliente ideal).
- Si falta `context/company/`, dilo y ofrece `/company-context`. Puedes seguir con el escaneo, porque el brief describe el tema y no tu marca, pero avisa de que las conclusiones de «qué significa para ti» quedarán marcadas `[INFERIDO]`.
- Plan primero: antes de buscar, enseña un plan corto con el tema (y su desambiguador), `--days`, las fuentes que vas a recorrer y dónde guardarás el brief. Espera el visto bueno.
- Un cliente, una carpeta: si el tema pertenece a un proyecto o cliente concreto, trabaja solo con su carpeta. Si no está claro de cuál se trata, pregunta.

## Cuándo usarla

«qué ha pasado con {tema} en los últimos 30 días», «actividad reciente de {empresa}», «qué hay de nuevo con {tecnología}», preparación de una llamada con un prospecto, buscar material para la newsletter, comprobar la actualidad de un competidor.

No la uses para un dossier estático y profundo de un competidor (`/competitor-research`; esta skill alimenta su apartado de «cambios recientes») ni para datos que ya están en `context/`.

Búsqueda local primero (obligatoria): antes de cualquier búsqueda externa, busca el tema en `context/`, `outputs/` y `active-projects/`. Un archivo que ya tienes puede contener lo que el escaneo iba a redescubrir. Si sales fuera después de no encontrar nada en local, anótalo en el brief.

## Entradas y opciones

Obligatorio: `tema`. Si es ambiguo (por ejemplo «Pivot», «Base», «Bolt»), confirma el desambiguador antes de ejecutar.

| Opción | Por defecto | Efecto |
|------|---------|--------|
| `--days N` | 30 | Ventana hacia atrás. 14 para temas muy rápidos, 90 para mercados lentos |
| `--compare "A vs B"` | desactivado | Un recorrido por entidad y luego se fusionan en un brief cara a cara |

Herramientas: si tienes un conector de búsqueda y scraping web (Firecrawl o similar), úsalo; si no, usa la búsqueda web y la lectura de páginas que tengas disponibles. Para GitHub, la CLI `gh`. Para YouTube, subtítulos con `yt-dlp` o la skill `/watch-video`.

X/Twitter, TikTok, Instagram y los mercados de predicción suelen necesitar conectores de pago. Si no los tienes y el tema los necesita, dilo en el pie de cobertura en vez de suponer lo que hay ahí.

## Proceso

1. Búsqueda local (ver arriba).
2. Resuelve las entidades antes de buscar. Encuentra la página de LinkedIn del tema, su usuario de X (solo como referencia), el usuario, organización o repositorio de GitHub, los subreddits donde se habla de su categoría y su dominio, todo antes de cualquier búsqueda por palabra clave. Así evitas colisiones («Pivot» acaba en gimnasia).
3. Amplía a comunidades vecinas. Si el tema es un producto de una categoría conocida, añade las comunidades donde los profesionales comparan herramientas. Nombra el conjunto de comunidades que has usado.
4. Escribe un plan de búsqueda: intención, frescura, de 1 a 4 subconsultas y qué fuentes pesan más.
5. Despliega por fuentes con filtro de fecha. Recorre las fuentes en paralelo, cada una limitada a la ventana `--days`, usando filtros de fecha en la búsqueda (por ejemplo el parámetro `tbs`) y lectura de páginas: Reddit, Hacker News, noticias y rondas de financiación, G2, Trustpilot, Product Hunt, blog o changelog de la empresa, páginas públicas de LinkedIn. GitHub: `gh api` o `gh search`. YouTube: resultados de búsqueda más subtítulos con `yt-dlp --skip-download --write-auto-subs` o `/watch-video`. Prueba primero una fuente antes de desplegar en todas. Primero el descubrimiento gratuito, después la extracción que consume créditos.
6. Agrupa y ordena. Une en un solo elemento la misma historia vista en varias fuentes. Ordena por interacción (votos, likes, vistas, estrellas) con penalización por antigüedad.
7. Escribe el brief. Prosa narrativa, citas en línea con el formato `[fuente, URL, accedido AAAA-MM-DD]`. Enseña el borrador y espera el visto bueno antes de guardar.

## Estructura del brief

- Cabecera: tema, desambiguador, ventana (`--days`), fecha del escaneo, entidades resueltas y conjunto de comunidades vecinas.
- Lanzamientos y cambios de producto.
- Noticias y financiación.
- Sentimiento de la comunidad (qué se dice, con qué interacción).
- Señales destacadas (lo que no encaja en lo anterior pero importa).
- Qué significa para ti (solo si hay contexto de tu empresa; si no, `[INFERIDO]`).
- Pie de cobertura: fuentes que se ejecutaron, cuáles dieron poco y cuáles se saltaron, y por qué.

## Control de calidad

Antes de dar el trabajo por terminado:

- [ ] Búsqueda local hecha; brief anotado si saliste fuera tras no encontrar nada
- [ ] Entidades resueltas (usuario, repositorio y subreddits nombrados, o «no encontrado»)
- [ ] Conjunto de comunidades vecinas nombrado cuando aplica
- [ ] Cada afirmación tiene cita en línea y fecha de acceso; las cifras de interacción nunca se inventan (usa `[no disponible]`)
- [ ] Nada más antiguo que `--days N`, salvo que se marque como contexto de fondo
- [ ] Ninguna historia aparece tres veces desde tres fuentes
- [ ] El pie de cobertura lista las fuentes que se ejecutaron, las que dieron poco y las saltadas
- [ ] Si la señal alimenta copy de outbound: con fecha, de 12 meses o menos, y solo de la empresa actual de la persona
- [ ] Las afirmaciones inferidas van marcadas `[INFERIDO]`

## Al terminar

- Guarda como `MMAA-signal-<slug>.md` (por ejemplo `1126-signal-clay.md`) según el tema:

| Tema | Carpeta |
|---|---|
| Un competidor o referente | `context/competitors/` |
| Un mercado, tecnología o tendencia para contenido | `outputs/content/research/` |
| Un prospecto o empresa de un proyecto o cliente | `active-projects/<proyecto>/` |

- Si existe un archivo actual sin fecha para ese tema (por ejemplo la ficha del competidor), propón el cambio en ese archivo en vez de duplicarlo. No toques `context/` sin enseñar antes el cambio y recibir el visto bueno.
- Evidencia: toda afirmación lleva fuente con URL y fecha de acceso; lo que sea suposición va como `[INFERIDO]`; las citas se copian textuales en su idioma original y con quién las dijo. Las cifras propias de tu empresa salen solo de `context/docs/pruebas-y-casos.md`; este brief informa de lo que hay fuera.
- El brief es una nota de investigación, no texto publicable. Si de aquí sale un post o un email, ese texto pasa por `.claude/rules/escritura-sin-ia.md` (o `/anti-ai-slop`) antes de entregarse.
- Siguiente paso: `/competitor-research` si el tema es un competidor y merece ficha completa; `/content-strategy` o `/thought-leadership` si las señales dan para contenido; `/marketing-team-tracker` si el tema es un equipo de marketing del que quieres copiar jugadas.
