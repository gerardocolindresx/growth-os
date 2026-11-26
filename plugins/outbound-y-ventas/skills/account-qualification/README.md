# account-qualification

Puntúa una cuenta o una lista entera con los criterios de tu ICP y la coloca en uno de cuatro niveles. Te llevas una ficha por cuenta con la nota de encaje, las señales de compra con su fuente y el siguiente paso.

## Cuándo usarla
- Tienes 80 empresas en una hoja y quieres saber a cuáles llamar esta semana.
- Una cuenta ha levantado una ronda o ha cambiado de director y dudas si merece el esfuerzo.
- Quieres repasar la lista de cuentas objetivo del trimestre antes de repartirla.

## Ejemplo
> "Cualifica estas 20 clínicas dentales de Madrid y Valencia para Lumo y dime cuáles van primero."

Lumo (empresa ficticia) vende un software de turnos para clínicas. La skill lee `context/icp/` para sacar los criterios imprescindibles y los pesos, te enseña el plan y espera tu visto bueno. Después busca señales recientes de cada clínica (ofertas de empleo, aperturas, cambios de dirección), puntúa encaje y señales, y te avisa de los huecos que no ha podido comprobar.

## Qué entrega
- `outputs/ventas/MMAA-cualificacion-<cuenta-o-lista>.md`
- Tabla resumen de la lista ordenada por prioridad.
- Ficha por cuenta: nivel, nota sobre 100 y desglose por criterio.
- Señales detectadas, cada una con fuente y fecha.
- Recomendación de seguir o descartar y a qué personas contactar.

## Lee y alimenta
- Lee: `context/icp/`, `context/company/`, `context/competitors/`, `context/win-loss/`.
- Antes: `/icp-research` y `/company-context`.
- Después: `/prospect-research`, `/multithread-outreach`, `/cold-call-scripts`, `/email-sequences`.

## Cómo llamarla
`/account-qualification` o con tus palabras: "dime qué cuentas de esta lista atacar primero".
