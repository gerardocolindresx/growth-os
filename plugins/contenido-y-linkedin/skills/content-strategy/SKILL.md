---
name: content-strategy
description: 'Construye una estrategia de contenido B2B a partir de tus archivos de contexto: clústeres de temas atados a problemas reales del ICP, mapa del embudo, mezcla de canales, cadencia y volumen, y un plan de 90 días. Úsala cuando digas "estrategia de contenido", "pilares de contenido", "plan de contenido", "plan de 90 días de contenido", "qué deberíamos publicar", "hoja de ruta de contenido", "estrategia de LinkedIn", "content strategy" o "content plan". No es para escribir piezas sueltas ni para auditar lo que ya hay (usa /content-audit). Pasa el relevo a /content-ops para convertir el plan en calendario y flujo de producción.'
version: '1.0.0'
---

# Estrategia de contenido

Convierte lo que sabes de tus compradores, tu posicionamiento y tu contenido actual en un plan que un equipo pequeño pueda ejecutar: sobre qué escribir, para qué problema del comprador, en qué canales, con qué frecuencia y cómo son los próximos 90 días.

## Antes de empezar

Lee estos archivos si existen. Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/` y su `context/`) y no mezcles nada con otro cliente ni con tu marca.

- `context/icp/`: segmentos, roles y los problemas que nombran. Esto lo mueve todo; es la única entrada imprescindible.
- `context/positioning/` y `context/messaging/`: por qué quiere ser conocida la empresa y sus pruebas.
- `context/competitors/`: lo que ya cubren los rivales, para encontrar terreno libre.
- `context/expert-pov/`: las opiniones fuertes del fundador o de los expertos; se convierten en el contenido más distintivo.
- `context/goals/`: qué tiene que conseguir el contenido y para cuándo.
- `context/brand/`: reglas de voz.
- `context/docs/pruebas-y-casos.md`: casos y cifras propias que el contenido puede usar.
- `outputs/content/*-auditoria-contenido.md`: la línea base de `/content-audit`, si ya se ha hecho.

Pide al usuario el tamaño del equipo y las horas a la semana para contenido, y si hay canales que ya están decididos.

Si no hay archivo de ICP, pide al usuario que describa a su comprador y sus tres problemas principales con sus propias palabras antes de seguir, y ofrécele `/icp-research` para dejarlo bien hecho. Si faltan otros archivos, sigue y lista las suposiciones que has hecho, marcadas como `[INFERIDO]`. Para lo que falte, ofrece la skill que lo rellena: `/positioning`, `/messaging`, `/competitor-research`, `/expert-pov`, `/goals`, `/tov-guidelines`. No inventes ese contexto.

Plan primero: antes de construir la estrategia, enseña un plan corto (qué has entendido, qué archivos vas a usar, qué suposiciones haces y qué archivo vas a crear) y espera el visto bueno.

## Cuándo usarla

Úsala al arrancar o reiniciar un programa de contenido, cuando un equipo publica mucho pero no sabe explicar por qué, o cuando alguien pregunta "¿qué deberíamos publicar?".

No la uses para escribir posts o artículos, para construir los mensajes desde cero (hazlo antes con `/messaging` y vuelve) ni para planificar un único lanzamiento.

## Pasos

1. Fija los objetivos. Elige de dos a cuatro objetivos de contenido por orden de prioridad (pipeline, notoriedad, contratación, retención de clientes), cada uno con su medida. Resultado: tabla de objetivos.
2. Lista los problemas del ICP. Saca de 5 a 10 problemas concretos de `context/icp/`, con las palabras del comprador. Resultado: lista de problemas. Es la columna vertebral de la estrategia.
3. Construye los clústeres de temas. Agrupa los problemas en cuatro o cinco clústeres. Cada clúster es un tema que la empresa puede hacer suyo con credibilidad y se nombra por el problema del comprador al que responde; evita cajones genéricos como "educativo" o "thought leadership". Dale a cada uno un porcentaje de la producción (por ejemplo 30/25/20/15/10). El tema central del posicionamiento atraviesa todos los clústeres en lugar de ser uno más. Resultado: tabla de clústeres con el problema, el ángulo y el porcentaje.
4. Mapea el embudo. Para cada clúster, nombra contenido de la parte alta (el problema existe y cuesta dinero), media (cómo resolverlo) y baja (por qué esta empresa). Un reparto típico es 40/35/25. Resultado: cuadrícula de clúster por etapa del embudo con un ejemplo con nombre en cada casilla.
5. Elige los canales. Empieza por LinkedIn más un blog o newsletter. Añade vídeo, pódcast o eventos solo si el equipo tiene capacidad y el ICP está ahí. Elige un formato ancla, la pieza que más esfuerzo cuesta, y enseña cómo se divide en 5 a 10 piezas más pequeñas. Resultado: tabla de canales con formato, frecuencia, clúster principal y la métrica que hay que vigilar.
6. Fija volumen y cadencia. Calcula los totales mensuales por canal y por clúster que caben en la capacidad del equipo. Resultado: objetivos de volumen y un ritmo semanal.
7. Planifica 90 días. El mes 1 asienta los clústeres y el formato ancla. El mes 2 profundiza en los problemas que han tenido tracción. El mes 3 se inclina hacia las pruebas: historias de clientes, comparativas, piezas de parte baja del embudo. Nombra las series recurrentes. Resultado: plan mes a mes y una semana de ejemplo.
8. Fija medidas y reglas de revisión. Métrica principal y secundaria por canal, una revisión mensual y qué dispara un cambio (cortar un clúster, doblar un formato). Resultado: tabla de medición.
9. Lista huecos y suposiciones. Lo que no sabías y qué investigación lo resolvería.

## Cómo es un buen resultado

- Cada clúster se puede rastrear hasta un problema del ICP con nombre. Si no puedes señalar el problema, quita el clúster.
- Los clústeres son tan concretos que un competidor no podría copiar la lista sin cambiarla.
- Las dos mezclas (por clúster y por embudo) suman 100 %, con recuentos mensuales.
- El volumen cabe en el equipo. Dos personas no sostienen 40 piezas al mes.
- Los 90 días se construyen unos sobre otros en vez de repetir tres veces el mes 1.
- Cada canal tiene una métrica que importa, atada a un objetivo.

## Errores que evitar

- Pilares genéricos (educativo, personal, promocional). Describen un formato y no dicen por qué te van a conocer.
- Dispersarse en canales. Dos canales bien hechos ganan a cinco a medias.
- Planificar sin capacidad. Pregunta las horas antes de fijar el volumen.
- Todo en la parte alta del embudo. El contenido de notoriedad sin camino hacia el producto no crea pipeline.
- Inventar datos: nada de benchmarks ni tamaños de audiencia inventados. Marca las estimaciones como estimaciones (`[INFERIDO]`).

## Estructura del resultado

1. Resumen: los objetivos, los clústeres y los canales en cinco líneas.
2. Objetivos y medidas.
3. Problemas del ICP y clústeres de temas, con porcentajes.
4. Cuadrícula de clúster por embudo con piezas de ejemplo.
5. Plan de canales, formato ancla y cómo se divide.
6. Volumen, cadencia y una semana de ejemplo.
7. Plan de 90 días y series recurrentes.
8. Medición y reglas de revisión.
9. Suposiciones y preguntas abiertas.

## Al terminar

- Guarda el resultado como `outputs/content/MMAA-estrategia-contenido.md` (MMAA = mes y año, por ejemplo `1126-estrategia-contenido.md`), o en la carpeta del proyecto si es para un cliente. Si ya existe una estrategia vigente sin fecha (por ejemplo `outputs/content/estrategia-contenido.md`), propón los cambios sobre ese archivo en vez de crear otro.
- Evidencia: cada problema del ICP cita el archivo del que sale; cada dato externo lleva su fuente; las suposiciones van marcadas `[INFERIDO]`; las cifras propias solo salen de `context/docs/pruebas-y-casos.md`.
- Siguiente paso: `/content-ops` convierte esto en calendario, briefs y proceso de revisión. `/thought-leadership` y `/newsletter` escriben las piezas, y `/content-atomizer` reparte el formato ancla por canales.
