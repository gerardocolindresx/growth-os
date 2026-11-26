# multithread-outreach

Escribe un email distinto para cada persona que pinta algo en una operación: dirección, el responsable del día a día, IT, quien usa la herramienta y finanzas. Te llevas los mensajes listos, el orden en que mandarlos y qué contarle a tu contacto principal.

## Cuándo usarla
- Solo hablas con una persona de la cuenta y quieres llegar a quien firma.
- Hubo una demo y el director financiero no estaba.
- Tu contacto tiene que convencer a su jefa y le quieres dar material.

## Ejemplo
> "En Clínica Norte solo hablo con la coordinadora de recepción. Escribe a la gerente y al responsable de IT para Lumo."

Para Lumo (empresa ficticia), la skill lee tus mensajes por audiencia, tu voz y tus casos reales en `context/docs/pruebas-y-casos.md`. Te pregunta en qué punto está la operación y te enseña un plan con el escenario de cada persona. Luego escribe cada email con la longitud que toca para su cargo y lo repasa contra la lista anti-IA.

## Qué entrega
- `outputs/ventas/MMAA-multihilo-<cuenta>.md`
- Un email por persona con asunto, texto completo y momento de envío.
- Notas de coordinación para tu contacto principal.
- Orden de contacto y riesgos del enfoque.

## Lee y alimenta
- Lee: `context/messaging/`, `context/positioning/`, `context/icp/`, `context/brand/`, `context/docs/pruebas-y-casos.md`, `context/transcripciones/`.
- Antes: `/prospect-research`, `/messaging`.
- Después: `/follow-up-emails`, `/call-analysis`, `/powerful-framework`, `/win-loss`.

## Cómo llamarla
`/multithread-outreach` o con tus palabras: "ayúdame a escribir a más gente de esta cuenta".
