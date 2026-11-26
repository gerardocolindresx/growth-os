---
name: linkedin-content-audit
description: 'Audita los posts recientes de uno o varios perfiles de LinkedIn (el tuyo, un competidor o gente a la que siguen tus compradores) y enseña qué funciona: tipos de gancho, tipos de post, formatos, llamadas a la acción y engagement, con una comparativa entre perfiles. Solo diagnostica; no escribe posts. Úsala cuando digas "audita mi LinkedIn", "auditoría de contenido de LinkedIn", "analiza los posts de este creador", "compara estos perfiles de LinkedIn", "qué me funciona en LinkedIn", "patrones de LinkedIn", "LinkedIn content audit" o "benchmark LinkedIn creators". No es para auditar todos tus canales (usa /content-audit), escribir posts (usa /linkedin-expert-posts o /linkedin-personal-posts) ni sacar ganchos (usa /linkedin-hooks).'
version: '1.0.0'
---

# Auditoría de contenido de LinkedIn

Lee un conjunto de posts de LinkedIn, clasifica cada uno y encuentra los patrones que hay detrás de los que funcionan. El resultado dice qué ganchos, formatos y llamadas a la acción consiguen engagement con esta audiencia, con pruebas sacadas de posts reales.

## Antes de empezar

Lee estos archivos de `context/`:
- `context/icp/`: quién es el comprador, para juzgar la relevancia además del alcance. Recomendado.
- `context/competitors/`: competidores y referentes, si vas a auditar perfiles de fuera. Opcional.
- `context/goals/`: qué se busca en LinkedIn (leads, llamadas, seguidores), para leer los resultados. Opcional.

Si falta `context/icp/`, puedes auditar igual, pero di que no puedes juzgar si el engagement viene del público correcto y ofrece `/icp-research`.

Si trabajas para un cliente, usa la carpeta de su proyecto (`active-projects/<cliente>/`) y guarda allí la auditoría. No mezcles sus datos con los de otro.

Plan primero: enseña antes la lista de perfiles, la ventana de tiempo, cómo vas a conseguir los posts y cuántos por perfil (paso 1), y espera el visto bueno.

## Cuándo usarla

- Antes de planificar contenido, para ver qué funciona ya en tu propio perfil.
- Para compararte con dos a cinco creadores a los que siguen tus compradores.
- Cada trimestre, para comprobar si tu mezcla se ha desviado.

No sirve para escribir posts (usa `/linkedin-expert-posts` o `/linkedin-personal-posts`) ni para generar ganchos (usa `/linkedin-hooks`).

## Datos de entrada

| Dato | ¿Obligatorio? | De dónde sale |
|---|---|---|
| De 1 a 10 URL de perfiles | Obligatorio | El usuario |
| Los posts | Obligatorio | Ver abajo |
| Quién es tu comprador | Recomendado | `context/icp/`, para juzgar la relevancia y no solo el alcance |
| Ventana de tiempo | Opcional | Por defecto: los últimos 6 meses |

Cómo conseguir los posts. Lo más sencillo es que el usuario pegue los posts o los exporte en CSV desde una herramienta de analítica de LinkedIn, con reacciones, comentarios, compartidos y fechas. Si tienes conectada una herramienta de scraping o de datos de LinkedIn, puedes usarla; comprueba antes lo que cuesta ejecutarla y pide el visto bueno. Las capturas de pantalla también sirven. Apunta a entre 50 y 100 posts por perfil.

Si un perfil tiene menos de 10 posts, márcalo como «datos insuficientes» y déjalo fuera de las comparativas.

## Pasos

1. Revisa los datos de entrada. Confirma las URL, la ventana y cuántos posts hay por perfil. Resultado: la lista que vas a auditar.
2. Recoge y limpia. Reúne texto, fecha, formato y engagement (reacciones, comentarios, compartidos) de cada post. Excluye los posts compartidos de otras personas. Resultado: una tabla por perfil.
3. Elige los posts que vas a estudiar. Suma el engagement de cada post, ordena y toma los 25 mejores de cada perfil para el análisis a fondo. Guarda el conjunto completo para volumen y frecuencia. Resultado: las listas de los 25 mejores y la frecuencia de publicación.
4. Clasifica el gancho. Lee la primera o las dos primeras líneas. Etiqueta el tipo: afirmación fuerte, contracorriente, cifra o resultado, pregunta, inicio de historia, promesa de lista, error o aviso, cómo hacerlo. Resultado: la mezcla de ganchos con el engagement medio por tipo.
5. Clasifica el tipo de post. Educativo, historia personal, promocional, noticia de empresa o post para provocar conversación. Resultado: la mezcla de tipos de post por perfil.
6. Clasifica el formato. Solo texto, carrusel o documento, una imagen, vídeo, encuesta, artículo, enlace externo. Resultado: la mezcla de formatos con el engagement medio por formato.
7. Describe los visuales. En los posts con imagen, describe qué enseñan (captura, gráfico, foto de la persona, meme, texto sobre imagen) a partir del texto del post y de la imagen que te hayan pasado. Nunca lo adivines por el nombre del archivo. Resultado: notas sobre el contenido visual.
8. Clasifica el final. Petición de comentario, invitación a mensaje directo, enlace, petición de seguir, petición de guardar, sin llamada a la acción o varias. En los posts con enlace, apunta dónde iba (en el texto, como tarjeta de vista previa o en comentarios). Resultado: la mezcla de llamadas a la acción con el engagement por tipo.
9. Cruza los datos. Engagement por tipo de gancho, por formato, por tipo de post y por llamada a la acción. Lista los 5 mejores posts con un extracto corto de cada uno. Resultado: las tablas de patrones.
10. Compara perfiles (si hay dos o más). Mezcla de formatos, mezcla de ganchos, referencias de engagement y frecuencia de publicación, lado a lado. Resultado: una matriz comparativa.
11. Escribe los hallazgos. Patrones para copiar y patrones para evitar, cada uno citando los posts de los que sale. Resultado: el informe de la auditoría.

## Cómo se ve un buen resultado

- Cada hallazgo señala posts concretos. Ninguno se apoya en una corazonada.
- Los porcentajes de cada categoría suman 100.
- Las muestras pequeñas van etiquetadas. Un patrón visto en tres posts es una pista, todavía sin rango de regla.
- Las conclusiones son cosas que el usuario puede hacer la semana que viene, y no consejos generales.
- El engagement se lee junto a la relevancia: un post que se hizo viral con el público equivocado se anota como tal.

## Errores que evitar

- Sacar conclusiones de menos de 10 posts.
- Comparar el engagement bruto entre cuentas de tamaños muy distintos sin decirlo.
- Declarar «ganador» un formato que solo usaron dos posts.
- Inventar cifras de engagement o adivinar qué enseñaba una imagen.
- Copiar los ganchos de un creador palabra por palabra. Toma el patrón y deja la frase.

## Al terminar

Guarda en `outputs/social/linkedin/`:

- `MMAA-auditoria-linkedin-<perfil>.md` por cada perfil: resumen, frecuencia de publicación, mezcla de ganchos, mezcla de tipos de post, mezcla de formatos, mezcla de llamadas a la acción, los 5 mejores posts, patrones para copiar y patrones para evitar.
- `MMAA-auditoria-linkedin-comparativa.md` si hubo dos o más perfiles: la matriz comparativa y las 3 a 5 conclusiones que más importan.

Evidencia: cada cifra de engagement sale de los datos que aportó el usuario o la herramienta conectada, con la fecha de extracción y la fuente (CSV, captura, conector). Cada hallazgo cita los posts en los que se basa. Lo que sea una interpretación sin datos suficientes se marca `[INFERIDO]`. Las citas de posts son cortas y textuales. Si aparecen nombres o datos de clientes finales en los posts o comentarios, enmascáralos según `.claude/rules/pii-redaction.md`.

Es un informe interno: no hace falta el repaso anti-IA, salvo que alguna parte se vaya a publicar.

Siguiente paso: lleva los hallazgos a `/linkedin-hooks` (qué tipos de gancho priorizar) y a `/linkedin-weekly-content` (qué formatos y tipos de post planificar).
