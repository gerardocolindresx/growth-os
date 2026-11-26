---
name: website-score
description: 'Puntúa sobre 100 la calidad de product marketing de una web B2B SaaS. Comprueba si un visitante entiende qué es el producto, para quién es, qué problema resuelve, por qué es mejor que las alternativas y qué tiene que hacer después, con una cita textual de la página detrás de cada nota. Termina con arreglos priorizados y reescrituras antes/después del hero. Úsala cuando digas "puntúa esta web", "audita mi web", "qué falla en nuestra home", "revisa esta URL", "desmonta esta landing", "compara nuestra web con la competencia", "website audit" o "score this website". No es para escribir el copy nuevo (usa /website-copy) ni para revisar etiquetas del head (usa /metadata-lint).'
version: '1.0.0'
---

# Website score

Puntúa una web B2B SaaS sobre 100 con preguntas básicas de product marketing y dile al usuario exactamente qué arreglar primero. Cada nota se apoya en palabras que están de verdad en la página, nunca en lo que la web probablemente dice.

## Antes de empezar

Lo único obligatorio es la URL de la web. Si falta, pídela.

Lee estos archivos de `context/` si existen (si la web es tuya o de tu cliente):

- `context/positioning/` y `context/messaging/`: para juzgar si la web dice lo que la empresa decidió decir.
- `context/icp/`: para contrastar el copy con el lenguaje y los dolores reales del comprador.
- `context/competitors/`: URLs de competidores para una comparación lado a lado.

Si falta un archivo de contexto, puntúa solo con la web y di en el informe qué comparación no has podido hacer. Ofrece la skill que lo rellena (`/positioning`, `/messaging`, `/icp-research` o `/competitor-research`). No inventes ese contexto.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<proyecto>/`) y su contexto. Nunca mezcles datos de un cliente con otro.

Plan primero: si vas a puntuar varias webs o comparar con competidores, enseña antes un plan corto (qué páginas vas a leer, qué comparaciones harás, qué archivo vas a crear) y espera el visto bueno.

## Cuándo usarla

- Antes de rehacer una web, para encontrar los huecos que merece la pena arreglar.
- Para hacerte una idea rápida de la web de un cliente potencial o de un competidor.
- Después de un relanzamiento, para comprobar que el copy nuevo cumple su función.

No la uses para escribir el copy nuevo (después de esta, pasa a `/website-copy`) ni para SEO técnico o velocidad de carga. Para etiquetas del head y previsualizaciones en redes, usa `/metadata-lint`.

## Pasos

1. **Descarga las páginas.** Primero la home, después precios, producto o funcionalidades, clientes y "sobre nosotros" si existen. Si el CTA principal lleva a una demo o a un formulario de contacto, descarga también esa página. Usa la lectura web de Claude Code o, si tienes un conector de búsqueda o scraping web, úsalo. Puntúa solo las páginas que hayas descargado de verdad. *Produce: el texto de las páginas, con el hero copiado palabra por palabra.*
2. **Haz el test de los 5 segundos.** Solo con el hero, ¿puede un desconocido decir qué es, para quién es y por qué debería importarle? Apunta aprobado o suspenso y anota si el hero nombra una herramienta que el comprador ya conoce o una tarea que ya hace. *Produce: una línea de aprobado o suspenso con el motivo.*
3. **Puntúa las nueve categorías** con la rúbrica de abajo. Cada nota lleva una cita textual como evidencia, o "no aparece en la página". *Produce: una tabla de puntuación.*
4. **Suma e interpreta.** Suma las nueve notas y aplica las bandas de abajo. *Produce: un número y una etiqueta.*
5. **Prioriza los arreglos** en tres niveles: arreglar esta semana (cambios solo de copy), este mes (secciones o pruebas nuevas) y este trimestre (cambios de estructura). Al menos uno por nivel. *Produce: una lista de arreglos ordenada.*
6. **Escribe reescrituras antes/después** para el hero y las dos secciones más flojas. Cita el "antes" exacto; escribe copy de verdad en el "después", sin instrucciones en su lugar. *Produce: bloques lado a lado.*
7. **Compara con la competencia** si tienes sus URLs: una fila por competidor con la promesa del hero, el problema que nombran, el diferenciador y el CTA principal. *Produce: una tabla comparativa corta.*

## Rúbrica (100 puntos)

| Categoría | Puntos | La pregunta |
|---|---|---|
| Claridad del producto | 12 | ¿Puedes decir qué es el producto en una frase? |
| Especificidad de la audiencia | 12 | ¿Queda claro para quién es, por puesto o tipo de empresa? |
| Formulación del problema | 15 | ¿Nombra un problema que el comprador reconoce, con sus palabras? |
| Diferenciación | 15 | ¿Dice por qué esto es mejor que la alternativa, incluida la de no hacer nada? |
| Claridad de la acción | 10 | ¿Hay un único siguiente paso claro, con un formulario corto? |
| Claridad del resultado | 15 | ¿Dice qué cambia para el comprador, a ser posible con un número? |
| Confianza y pruebas | 10 | ¿Clientes con nombre, logos, citas, resultados, señales de seguridad? |
| Reducción del riesgo | 6 | ¿Prueba gratis, precios visibles, baja fácil, ayuda con la implantación? |
| Visualización del producto | 5 | ¿Se ve el producto funcionando (pantallas, vídeo, demo)? |

Bandas: de 85 a 100, excelente; de 70 a 84, buena; de 55 a 69, necesita trabajo; de 40 a 54, floja; por debajo de 40, crítica.

## Cómo se ve un buen resultado

- Cada nota tiene al lado una cita de una página descargada.
- Los arreglos son lo bastante concretos para hacerlos hoy: "cambia 'plataforma todo en uno' por lo que hace el producto".
- El copy del "después" está escrito, en vez de descrito.
- Las cifras de la web se recogen tal cual. Lo que la página no cuantifica se marca "no cuantificado" y nunca se estima.

## Errores que evitar

- Puntuar páginas que no has descargado o dar por hecho lo que dice la página de precios.
- Premiar copy ingenioso que no responde a las preguntas de los 5 segundos.
- Bajar la nota a una web porque no es de tu estilo. Puntúa contra las preguntas, dejando fuera el gusto.
- Listas de arreglos largas y sin orden. Quien lo lea tiene que saber qué hacer el lunes.
- Inventar métricas para el copy del "después". Usa un hueco como `[X %]` y di que el número necesita fuente.

## Al terminar

Guarda el informe en `outputs/website/MMAA-website-score-<empresa>.md` (o en `active-projects/<proyecto>/outputs/website/` si es para un cliente):

```
# Website score: <Empresa>
Nota: <N>/100 (<banda>)    Test de 5 segundos: aprobado/suspenso, <motivo>

| Categoría | Nota | Evidencia (textual) |

## Arreglar esta semana / este mes / este trimestre
## Antes y después
## Comparación con la competencia (si se ha hecho)
```

Evidencia: cada nota lleva su cita textual y la URL de la página de donde sale. Las cifras propias que uses en el "después" salen solo de `context/docs/pruebas-y-casos.md`; si no están, deja el hueco `[X]`. Lo que sea una suposición se marca `[INFERIDO]`.

El copy del "después" es texto publicable: repásalo contra `.claude/rules/escritura-sin-ia.md` o con `/anti-ai-slop` antes de entregarlo.

Siguiente paso: pasa la lista de arreglos a `/website-copy` para la reescritura, o a `/ab-testing` si el arreglo es una apuesta que prefieres testear antes.
