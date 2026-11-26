# reuniones-a-estrategia

Baja las transcripciones de tus reuniones de Wispr Flow y guarda cada una como un archivo en la carpeta del proyecto. Así Claude puede cruzarlas y citar quién dijo qué, sin llenar la conversación con miles de palabras.

## Cuándo usarla
- Has tenido cinco llamadas con un cliente esta semana y quieres ver en qué se contradicen sus equipos.
- Vas a escribir una propuesta y quieres que cada recomendación cite a la persona que dio el dato.
- Quieres buscar en todas tus entrevistas de descubrimiento qué problema se repite.

## Ejemplo
> "Guarda mis reuniones con el equipo de Lumo de las dos últimas semanas en su carpeta de transcripciones."

Busca las reuniones en Wispr Flow y te enseña la lista con fecha y asistentes para que confirmes cuáles. Después las baja una a una con un hook que escribe cada transcripción directamente en su archivo dentro de la carpeta de Lumo (empresa ficticia). Al acabar te dice qué archivos ha creado y te ofrece el análisis.

## Qué entrega
- Un archivo por reunión en `active-projects/<proyecto>/transcripciones/MMAA-titulo.md` (o en `context/transcripciones/` si son de tu empresa).
- Cabecera con título, fecha, asistentes y el resumen de Wispr Flow.
- La transcripción completa con el nombre de quien habla.
- Datos de clientes finales enmascarados antes de compartir.
- Una propuesta de análisis con citas por archivo y hablante.

## Lee y alimenta
- Lee: el `CLAUDE.md` de tu espacio y el `README.md` del proyecto.
- Antes: instalar el hook desde https://github.com/gerardocolindresx/reuniones-a-estrategia. Funciona con Wispr Flow y se puede adaptar a Granola cambiando tres cosas que explica ese repositorio.
- Después: `/win-loss`, `/customer-language-bank`, `/icp-research`, `/case-study`.

## Cómo llamarla
`/reuniones-a-estrategia` o con tus palabras: "guarda mis reuniones de esta semana en la carpeta del cliente".
