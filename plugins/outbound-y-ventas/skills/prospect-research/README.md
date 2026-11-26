# prospect-research

Investiga a una persona concreta antes de contactarla. Te deja una cápsula de una página con su rol, lo que ha publicado hace poco, puntos en común y temas para abrir la conversación.

## Cuándo usarla
- Mañana tienes una llamada con una directora de operaciones y solo sabes su nombre.
- Vas a escribir en frío al gerente de una cuenta de nivel 1 y quieres un gancho de verdad.
- Ha cambiado tu contacto en una cuenta y necesitas ponerte al día con la persona nueva.

## Ejemplo
> "Investiga a la directora de operaciones de Clínica Norte antes de mi llamada del jueves. Vendo Lumo."

Con Lumo (empresa ficticia) como contexto, la skill lee los dolores de ese rol en `context/icp/` y la cualificación de la cuenta si existe. Te pide el perfil de LinkedIn si no lo encuentra, revisa su actividad pública y monta la cápsula. Cada dato lleva su fuente y los dolores supuestos van marcados como inferidos.

## Qué entrega
- `outputs/ventas/MMAA-prospecto-<empresa>-<cargo>.md`
- Cápsula con datos rápidos, foco del rol y actividad reciente.
- De 3 a 5 temas para abrir la conversación.
- Dolores probables cruzados con tu ICP.
- Nivel de confianza y lista de lo que falta por saber.

## Lee y alimenta
- Lee: `context/icp/`, `context/company/`, `context/messaging/`, `context/transcripciones/`.
- Antes: `/account-qualification`.
- Después: `/cold-call-scripts`, `/multithread-outreach`, `/follow-up-emails`, `/call-analysis`.

## Cómo llamarla
`/prospect-research` o con tus palabras: "prepárame la llamada con esta persona".
