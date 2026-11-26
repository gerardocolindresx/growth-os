# linkedin-content-audit

Analiza los últimos posts de uno o varios perfiles de LinkedIn y te dice qué ganchos, formatos y cierres consiguen más reacciones con tu público. Cada conclusión apunta a posts concretos.

## Cuándo usarla
- Llevas meses publicando y no sabes qué tipo de post te trae conversaciones.
- Quieres ver qué hacen tres creadores a los que siguen tus clientes antes de planificar el trimestre.
- Cada tres meses, para comprobar si tu mezcla de posts ha cambiado sin darte cuenta.

## Ejemplo
> "Audita mi perfil de LinkedIn y el de dos competidores de Lumo (empresa ficticia), un SaaS B2B de gestión de turnos para clínicas en España. Te paso el CSV de mis últimos seis meses y las URL de los otros dos."

La skill lee el ICP y te enseña primero qué perfiles, qué fechas y cuántos posts va a revisar. Después clasifica cada post por gancho, tipo, formato y llamada a la acción, y cruza esos datos con las reacciones, comentarios y compartidos. Si hay pocos posts, lo dice y no saca reglas.

## Qué entrega
- `outputs/social/linkedin/MMAA-auditoria-linkedin-<perfil>.md` por perfil.
- `outputs/social/linkedin/MMAA-auditoria-linkedin-comparativa.md` si comparas dos o más.
- La mezcla de ganchos, tipos de post, formatos y llamadas a la acción, con su engagement medio.
- Los 5 mejores posts de cada perfil.
- Patrones para copiar y patrones para evitar, con los posts que los respaldan.

## Lee y alimenta
- Lee: `context/icp/`, `context/competitors/`, `context/goals/`.
- Antes: `/icp-research`, `/competitor-research`.
- Después: `/linkedin-hooks`, `/linkedin-weekly-content`.

## Cómo llamarla
`/linkedin-content-audit` o con tus palabras: "¿qué es lo que mejor me funciona en LinkedIn?"
