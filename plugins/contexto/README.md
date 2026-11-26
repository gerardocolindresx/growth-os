# contexto

Los cimientos. Estas skills rellenan `context/`, que es lo que leen todas las demás antes de producir. Guardan en `context/<carpeta>/` y no en `outputs/`.

| Skill | Qué hace |
|---|---|
| [company-context](skills/company-context/) | Perfil de la empresa con fuente y nivel de confianza en cada dato |
| [icp-research](skills/icp-research/) | Cliente ideal sacado de evidencia: segmentos, personas, ICP negativo y voz del cliente |
| [icp-behavioural](skills/icp-behavioural/) | Personas que deciden y simulación de cómo leerían tu página, perfil o mensaje |
| [customer-interviews](skills/customer-interviews/) | Guías para cinco tipos de entrevista con clientes y plantilla de síntesis |
| [competitor-research](skills/competitor-research/) | Dossier de un competidor en 13 dimensiones con nivel de amenaza |
| [positioning](skills/positioning/) | Opciones de posicionamiento comparadas y la elegida puesta a prueba |
| [messaging](skills/messaging/) | Biblioteca de mensajes que une dolores, capacidades, beneficios y pruebas |
| [tov-guidelines](skills/tov-guidelines/) | Saca tu tono de voz del contenido publicado y lo convierte en reglas |
| [brand-kit](skills/brand-kit/) | Colores, tipografía y logo en un DESIGN.md con tokens |
| [expert-pov](skills/expert-pov/) | Tu punto de vista sobre el mercado y tu idea central para contenido |
| [funnel-strategy](skills/funnel-strategy/) | Motor de crecimiento y embudo por etapas con criterios MQL, SQL y PQL |
| [goals](skills/goals/) | Convierte un objetivo comprometido en KPIs, ritmo mensual y canales |
| [win-loss](skills/win-loss/) | Por qué ganas y pierdes, de una llamada o en síntesis de muchas |

## Orden recomendado
`/company-context` → `/icp-research` → `/competitor-research` → `/positioning` → `/messaging` → `/tov-guidelines`. Con eso ya se puede producir. `/funnel-strategy`, `/goals` y `/win-loss` se añaden cuando hay datos.

## Cuál elegir
- `icp-research` dice quién es tu cliente. `icp-behavioural` simula cómo decide y pone a prueba lo que le enseñas.
- `positioning` fija dónde juegas. Para ángulos de campaña dentro de ese posicionamiento está `/positioning-angles`, en calidad-del-mensaje.
- `win-loss` explica motivos de fondo. Para analizar una sola llamada de venta con detalle, `/call-analysis`.

## Instalar
```
/plugin install contexto --marketplace gerardocolindresx/growth-os
```
