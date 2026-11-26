# outbound-y-ventas

De una lista de cuentas a la reunión, y de la reunión al cierre. Todo se guarda en `outputs/ventas/`.

| Skill | Qué hace |
|---|---|
| [account-qualification](skills/account-qualification/) | Puntúa y clasifica cuentas en cuatro niveles según tu ICP y sus señales de compra |
| [prospect-research](skills/prospect-research/) | Ficha de una persona antes de contactarla: rol, actividad reciente y temas de conversación |
| [multithread-outreach](skills/multithread-outreach/) | Un mensaje distinto para cada persona de una cuenta, con orden y notas de coordinación |
| [cold-call-scripts](skills/cold-call-scripts/) | Guion de llamada en frío en cinco pasos, con respuestas a objeciones |
| [email-sequences](skills/email-sequences/) | Secuencias de email de bienvenida, nurturing, conversión, lanzamiento, onboarding y reactivación |
| [follow-up-emails](skills/follow-up-emails/) | Email de seguimiento tras una llamada, con resumen y próximos pasos |
| [call-analysis](skills/call-analysis/) | Analiza una llamada con el framework POWERFUL, con citas y próximos pasos |
| [powerful-framework](skills/powerful-framework/) | Puntúa un deal sobre 40 y saca los huecos de información y el plan de acción |
| [battlecards](skills/battlecards/) | Ficha para vender contra un competidor, legible en 30 segundos |
| [objection-library](skills/objection-library/) | Las objeciones reales de todas tus llamadas, por frecuencia y fase del embudo |

## Orden típico
`/account-qualification` → `/prospect-research` → `/multithread-outreach` → `/email-sequences` o `/cold-call-scripts` → llamada → `/call-analysis` → `/follow-up-emails` → `/powerful-framework`. El flujo completo está en `sistema/flujos.md`.

## Cuál elegir
- `call-analysis` mira una llamada. `objection-library` y `/win-loss` miran todas a la vez.
- `powerful-framework` evalúa el deal entero; `call-analysis` usa el mismo framework sobre lo que se dijo en una llamada.

## Instalar
```
/plugin install outbound-y-ventas --marketplace gerardocolindresx/growth-os
```
