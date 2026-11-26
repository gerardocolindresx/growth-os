---
name: funnel-strategy
description: 'Averigua el motor de crecimiento de una empresa (product-led, sales-led o híbrido) a partir de su web y sus precios, y mapea el embudo etapa a etapa: definición, estrategia, inputs que controla el equipo, outputs con objetivo, cadencia y responsable de cada etapa, criterios de MQL, SQL y PQL, etapas de postventa, vías de reentrada de oportunidades perdidas y la cuenta hacia atrás desde un objetivo de ingresos. Úsala cuando digas "mapea nuestro embudo", "etapas del embudo", "etapas del pipeline", "somos PLG o SLG", "criterios para cualificar leads", "cómo fluyen los leads", "funnel strategy" o "pipeline stages". Alimenta /goals. No es para fijar el objetivo en sí (usa /goals).'
version: '1.0.0'
---

# Estrategia de embudo

Mapea cómo pasa un comprador del primer contacto a la renovación, con la forma en que esta empresa vende de verdad. El motor de crecimiento decide las etapas: una empresa product-led y una sales-led no deberían compartir embudo. Cada etapa separa lo que hace el equipo (inputs) de lo que mide (outputs), y las cuentas van hacia atrás desde el objetivo de ingresos.

## Antes de empezar

- Lee estos archivos si existen:
  - `context/company/`: tamaño de operación, equipo y financiación afinan la decisión sobre el motor.
  - `context/icp/`: los disparadores de compra dan forma a la cualificación.
  - `context/positioning/` y `context/messaging/`: esta skill va después de ambos en la cadena.
  - `context/goals/`: si ya hay un objetivo comprometido, lo usas para la cuenta hacia atrás.
  - `context/win-loss/`: los motivos de pérdida alimentan la tabla de reentrada.
- Si falta `context/company/` o `context/icp/`, dilo y ofrece `/company-context` o `/icp-research`. Si faltan posicionamiento o mensajes, avisa y ofrece `/positioning` o `/messaging`, pero puedes seguir. Nunca inventes ese contexto.
- Si trabajas para un cliente, todo lo que lees y escribes va en `active-projects/<cliente>/context/` en lugar de `context/`.
- Plan primero: antes de mapear, enseña un plan corto (qué has entendido, qué señales vas a revisar, si hay etapas reales de CRM, qué archivo vas a crear) y espera el visto bueno.

## Cuándo usarla

- Al montar la carpeta `context/`, después del posicionamiento y los mensajes y antes de `/goals`.
- Al montar o limpiar las etapas del CRM.
- Cuando marketing y ventas no se ponen de acuerdo en qué es un lead cualificado.

No la uses para fijar el objetivo de ingresos (`/goals` parte de un objetivo con el que alguien ya se ha comprometido) ni para diseñar campañas sueltas.

## Entradas

**Obligatoria:** la URL de la web de la empresa.

**Recomendadas:** `context/company/` (tamaño de operación, equipo y financiación afinan el motor), `context/icp/` (los disparadores de compra dan forma a la cualificación), las etapas reales del CRM si existen (mandan sobre cualquier cosa deducida), y los precios o el tamaño medio de operación.

**Rutas.** Escribe en `context/goals/MMAA-funnel.md`, junto al archivo de alcance que escribirá `/goals`.

**Herramientas.** Lectura de páginas web y búsqueda web. Si tienes un conector de búsqueda web o de CRM, úsalo; si no, pide al usuario los datos.

## Pasos

1. **Lee las señales.** CTA de la home («Empieza gratis» frente a «Pide una demo»), precios (pago autoservicio frente a «Habla con ventas»), prueba gratuita o freemium, documentación y API en la navegación, tamaño medio de operación, tamaño del equipo comercial.
2. **Decide el motor.**
   - **Product-led:** las señales apuntan a autoservicio.
   - **Sales-led:** apuntan a demos y ventas.
   - **Híbrido:** ambas son fuertes.
   - **Poco claro:** pregunta al usuario.

   Dilo con tus dos o tres señales más fuertes y un nivel de confianza.
3. **Elige el juego de etapas** solo para ese motor. No mezcles etapas product-led en un embudo sales-led. El híbrido va en dos carriles, con una regla para cuándo un usuario del producto pasa a ventas.
4. **Define cada etapa de preventa:**
   - una definición para esta empresa
   - la estrategia
   - **inputs**: actividades adelantadas que controla el equipo, con frecuencia («3 posts de LinkedIn a la semana»)
   - **outputs**: resultados retrasados con objetivo («500 visitas al mes»)
   - cadencia y responsable

   Nunca pongas una métrica en los inputs.
5. **Fija los criterios de cualificación.** De 3 a 5 señales medibles para MQL (de marketing a ventas), SQL (confirmado por ventas) y, en product-led o híbrido, PQL (uso del producto). «Encaja bien» no vale como criterio; «más de 50 empleados y ha visitado precios dos veces» sí.
6. **Mapea la reentrada de oportunidades perdidas.** Motivo de pérdida, en qué etapa vuelve a entrar, el disparador y el momento.
7. **Mapea las etapas de postventa** con el mismo formato: onboarding (el camino al primer valor), retención, expansión y prevención de bajas. Que encajen con el motor: en product-led es dentro del producto; en sales-led lo lleva un gestor de cuenta.
8. **Haz la cuenta hacia atrás** si hay un objetivo de ingresos. De ingresos a operaciones, de operaciones a oportunidades, y luego SQL, MQL, leads y tráfico, con tasas de conversión reales cuando las tengas y estimaciones marcadas cuando no. Comprueba si los volúmenes actuales llegan.
9. **Dibuja el recorrido** como un diagrama de texto simple, del primer contacto a la expansión.
10. **Lista huecos y recomendaciones,** y pasa el testigo a `/goals`.

## Forma del resultado

1. Tabla de evaluación del motor: señal, qué viste, a qué apunta.
2. Etapas de preventa, todas con el mismo formato.
3. Criterios de cualificación.
4. Etapas de postventa.
5. Tabla de reentrada de oportunidades perdidas.
6. Diagrama del recorrido.
7. Cuenta hacia atrás (si hay objetivo).
8. Huecos y recomendaciones.
9. Fuentes con URL y confianza.

## Cómo se ve un buen resultado

- El motor se apoya en al menos tres señales.
- Cada input tiene frecuencia, cada output un objetivo, cada etapa una cadencia y un responsable.
- Inputs y outputs nunca se intercambian.
- Los criterios de cualificación son umbrales que alguien podría meter en un CRM.
- La postventa encaja con la preventa. Una empresa product-led no pasa de repente a una renovación llevada por customer success.

## Errores que evitar

- Inventar etapas que la empresa no tiene en lugar de preguntar por las reales.
- Suponer el motor por la categoría («es una herramienta para desarrolladores, así que es product-led»).
- Inventarse tasas de conversión u objetivos de KPI sin marcarlos como estimaciones.
- Forzar la misma plantilla de embudo en todas las empresas.

## Cadena sugerida

Paso 10: `/company-context` → `/icp-research` → `/competitor-research` → `/win-loss` → `/expert-pov` → `/tov-guidelines` → `/brand-kit` → `/positioning` → `/messaging` → **funnel-strategy** → `/goals`.

## Al terminar

- Guarda `context/goals/MMAA-funnel.md` (o en `active-projects/<cliente>/context/goals/` si es un cliente). Si ya existe en `context/goals/` un archivo actual sin fecha con el embudo, propón el cambio en ese archivo en lugar de duplicarlo y espera confirmación.
- Evidencia: cada señal del motor lleva su URL y su confianza. Las tasas de conversión y los objetivos que no salgan de datos reales se marcan `[INFERIDO]` o como estimación. Las cifras propias de la empresa (conversiones, operaciones, ingresos) salen solo de `context/docs/pruebas-y-casos.md` o de los datos que dé el usuario, con su fuente. Si usas una exportación del CRM, quita nombres, emails y teléfonos antes de guardar y quédate con agregados (`.claude/rules/pii-redaction.md`).
- Siguiente paso: `/goals`, que toma este embudo y el objetivo comprometido para fijar KPIs, ritmo y canales.
