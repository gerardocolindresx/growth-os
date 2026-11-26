---
name: account-qualification
description: 'Cualifica y clasifica cuentas en cuatro niveles según su encaje con tu ICP, las señales de compra y su valor potencial. Lee los criterios de encaje de context/icp/, puntúa cada cuenta con una tabla ponderada y una tabla de señales, y entrega una ficha por cuenta con nivel, puntuación, estado de cualificación, siguiente paso y personas a contactar. Úsala para montar listas objetivo, priorizar cuentas o decidir dónde invertir tiempo de prospección. Disparadores: "cualifica esta cuenta", "prioriza estas cuentas", "haz un tiering de mi lista", "qué cuentas atacar primero", "puntúa estas empresas", "lista de cuentas objetivo", "account qualification", "account tiering", "score these accounts". No es para investigar a una persona concreta (usa /prospect-research) ni para definir el ICP desde cero (usa /icp-research).'
version: '1.0.0'
---

# Cualificación de cuentas

Esta skill te ayuda a cualificar y clasificar cuentas de forma sistemática para que tu esfuerzo comercial vaya a las oportunidades con más potencial.

## Antes de empezar

Lee estos archivos de `context/` antes de puntuar nada:

- `context/icp/` (obligatorio): de aquí salen los criterios de encaje. Sector, tamaño, geografía, modelo de negocio, stack, disparadores de compra, ICP negativo y señales de intención. Los criterios imprescindibles y los pesos de la tabla de puntuación se basan en lo que diga este archivo, no en suposiciones.
- `context/company/`: qué vendes y a quién, para juzgar el encaje del modelo de negocio.
- `context/competitors/`: qué proveedores competidores puede tener ya la cuenta.
- `context/win-loss/`: patrones de cuentas que se ganan y que se pierden (alimentan el ICP negativo y las señales de alarma).
- `outputs/ventas/`: cualificaciones anteriores de la misma cuenta o lista, para no repetir trabajo.

Si falta `context/icp/` o está sin rellenar, para y dilo. Ofrece `/icp-research` para rellenarlo. Si el usuario quiere seguir igualmente, usa la plantilla de ICP de más abajo solo como borrador que él completa y confirma; no inventes los criterios. Si falta `context/company/`, ofrece `/company-context`. Si faltan `competitors/` o `win-loss/`, sigue y anota el hueco en la ficha.

Plan primero: si te pasan más de una cuenta o una lista, enseña antes un plan corto (qué criterios vas a usar y de qué archivo salen, qué fuentes vas a consultar, cuántas cuentas, qué archivo vas a crear) y espera el visto bueno.

## Objetivo

Identificar, puntuar y priorizar cuentas según sus señales de encaje, sus indicadores de compra y su valor estratégico, para sacar el máximo rendimiento al esfuerzo comercial y ganar más operaciones.

## Sistema de niveles de cuenta

### Nivel 1: cuentas de alta prioridad (HPA)
- Coincidencia fuerte de señales
- Encaje excelente con el ICP
- Indicadores de compra activos
- Valor estratégico alto

**Acción**: contacto inmediato y personalizado, con inversión en investigación.

### Nivel 2: cuentas cualificadas
- Buena coincidencia de señales
- Encaje sólido con el ICP
- Algunos indicadores de compra
- Buen valor potencial

**Acción**: contacto priorizado con personalización moderada.

### Nivel 3: cuentas en desarrollo
- Coincidencia parcial de señales
- Encaje razonable con el ICP
- Pocos indicadores de compra
- Potencial moderado

**Acción**: secuencias de nurturing y seguimiento.

### Nivel 4: baja prioridad o descartadas
- Pocas o ninguna señal
- Mal encaje con el ICP
- Sin indicadores de compra
- Potencial limitado

**Acción**: bajar la prioridad o sacarlas de la prospección activa.

## Categorías de señales

### Señales de intención de compra

**Señales activas (valor alto):**
- Buscan soluciones como la tuya
- Piden demos o pruebas a competidores
- Asisten a webinars o eventos relevantes
- Interactúan con tu contenido de forma repetida
- Hacen preguntas en foros del sector

**Señales pasivas (valor medio):**
- Siguen a competidores en redes sociales
- Descargan informes del sector
- Publican ofertas de empleo que indican una necesidad relevante
- Cambian su stack tecnológico

### Señales de la organización

**Indicadores de crecimiento:**
- Anuncios de financiación
- Oleadas de contratación (sobre todo en departamentos relevantes)
- Apertura de nuevas oficinas
- Hitos de facturación
- Expansión a nuevos mercados

**Indicadores de cambio:**
- Nuevos directivos (sobre todo en puestos relevantes)
- Fusiones o adquisiciones
- Giros estratégicos anunciados
- Cambios de plataforma tecnológica
- Cambios en la relación con proveedores

### Señales de encaje

**Características de la empresa:**
- Sector alineado
- Tamaño de empresa (empleados, facturación)
- Geografía compatible
- Stack tecnológico compatible
- Modelo de negocio compatible

**Indicadores de momento:**
- Calendario del año fiscal
- Ciclos de presupuesto
- Ventanas de renovación de contratos
- Plazos regulatorios
- Patrones estacionales

## Marco de criterios de cualificación

### Criterios imprescindibles (descartan si faltan)
Define los requisitos absolutos. Sácalos de `context/icp/` (firmografía y ICP negativo):
- Tamaño mínimo de empresa
- Sector o vertical obligatorio
- Restricciones geográficas
- Requisitos tecnológicos previos
- Nivel de autoridad sobre presupuesto

### Criterios de puntuación de encaje

Pesos por defecto. Si `context/icp/` o `context/win-loss/` indican que un criterio pesa más o menos para tu negocio, ajusta los pesos, di de dónde sale el ajuste y que sumen 100 %.

| Criterio | Peso | Puntuación 1-5 |
|----------|------|----------------|
| Encaje de sector | 20 % | |
| Tamaño de empresa | 15 % | |
| Encaje geográfico | 10 % | |
| Stack tecnológico | 15 % | |
| Potencial de presupuesto | 20 % | |
| Señales de momento | 10 % | |
| Nivel de interacción | 10 % | |

Para pasar a una puntuación sobre 100: suma (puntuación × peso) de cada criterio y multiplica por 20.

### Puntuación de señales

| Tipo de señal | Puntos |
|---------------|--------|
| Intención de compra activa | +10 |
| Financiación reciente | +8 |
| Cambio de directivo | +7 |
| Ofertas de empleo relevantes | +5 |
| Cambio de tecnología | +5 |
| Interacción con tu contenido | +3 |
| Crecimiento de la empresa | +3 |
| Interés pasivo | +1 |

## Checklist de investigación de la cuenta

### Investigación a nivel empresa
- [ ] Web de la empresa y página "quiénes somos"
- [ ] Notas de prensa recientes
- [ ] Perfiles del equipo directivo
- [ ] Ofertas de empleo (áreas de crecimiento)
- [ ] Stack tecnológico (herramientas de detección como BuiltWith o Wappalyzer)
- [ ] Historial de financiación (bases de datos como Crunchbase o PitchBook, o registros públicos)
- [ ] Resultados financieros (si cotiza o publica cuentas)
- [ ] Noticias y menciones del sector

Si tienes un conector de búsqueda web, de datos de empresas o de CRM, úsalo para estas comprobaciones. Si no, pide al usuario los datos que falten o deja el hueco marcado en la ficha.

### Validación de señales
- [ ] Comprueba que las señales son actuales (de los últimos 90 días)
- [ ] Confirma que hay alguien con poder de decisión
- [ ] Revisa si tienen relación con proveedores competidores
- [ ] Valora el momento y la urgencia
- [ ] Identifica posibles bloqueos

## Plantilla de perfil de cliente ideal (ICP)

Úsala para leer `context/icp/` de forma ordenada. Si el archivo no existe y el usuario quiere seguir, úsala como borrador para que él la rellene y la confirme; cada campo que propongas sin fuente va marcado `[INFERIDO]`.

### Firmografía
- **Sector**: [verticales principales y secundarias]
- **Tamaño de empresa**: [rango de empleados]
- **Facturación**: [rango de facturación]
- **Geografía**: [regiones objetivo]
- **Fase de crecimiento**: [startup, crecimiento, gran empresa]

### Tecnografía
- **Stack actual**: [tecnologías que probablemente usan]
- **Herramientas complementarias**: [soluciones que funcionan con la tuya]
- **Soluciones competidoras**: [alternativas que podrían tener]

### Indicadores de comportamiento
- **Disparadores de compra**: [eventos que crean urgencia]
- **Intereses de contenido**: [temas que les importan]
- **Proceso de decisión**: [cómo suelen comprar]

### Indicadores negativos
- **Descalificadores**: [motivos de descarte inmediato]
- **Señales de alarma**: [banderas rojas a vigilar]
- **Patrones de mal encaje**: [características de las malas operaciones]

## Salida de la puntuación

### Plantilla de ficha de cuenta

```
## Cuenta: [Nombre de la empresa]

### Nivel asignado: [Nivel 1/2/3/4]

### Puntuación de encaje: [X/100]
- Sector: [Puntuación] - [Notas y fuente]
- Tamaño: [Puntuación] - [Notas y fuente]
- Geografía: [Puntuación] - [Notas y fuente]
- Stack tecnológico: [Puntuación] - [Notas y fuente]
- Presupuesto: [Puntuación] - [Notas y fuente]
- Momento: [Puntuación] - [Notas y fuente]
- Interacción: [Puntuación] - [Notas y fuente]

### Puntuación de señales: [X puntos]
- [Señal 1]: +X puntos - [fuente y fecha]
- [Señal 2]: +X puntos - [fuente y fecha]
- [Señal 3]: +X puntos - [fuente y fecha]

### Estado de cualificación
- [ ] Cumple los criterios imprescindibles
- [ ] Persona con poder de decisión identificada
- [ ] Momento validado
- [ ] Sin bloqueos identificados

### Acción recomendada
[Siguiente paso concreto según el nivel y las señales]

### Personas clave a contactar
1. [Nombre, cargo] - [Por qué es relevante]
2. [Nombre, cargo] - [Por qué es relevante]
```

## Formato de salida

Cuando cualifiques una cuenta, entrega:

1. **Nivel asignado**: qué nivel y por qué
2. **Puntuación de encaje**: desglose detallado de la puntuación
3. **Resumen de señales**: señales activas identificadas, con fuente y fecha
4. **Estado de cualificación**: recomendación de seguir o no seguir
5. **Acción recomendada**: siguientes pasos concretos
6. **Mapa de personas**: a quién conviene contactar

Si cualificas una lista, añade al principio una tabla resumen (cuenta, nivel, encaje /100, señales, siguiente paso) ordenada de mayor a menor prioridad.

## Al terminar

- Guarda el resultado en `outputs/ventas/MMAA-cualificacion-<cuenta-o-lista>.md` (ej. `1126-cualificacion-lista-clinicas-madrid.md`). Si trabajas para un cliente, guárdalo en `active-projects/<cliente>/outputs/ventas/` y no mezcles sus cuentas ni sus criterios con los de otro.
- Evidencia: cada puntuación y cada señal lleva su fuente (URL, archivo de `context/` o dato que te dio el usuario) y su fecha. Lo que deduzcas sin fuente va marcado `[INFERIDO]`. Una señal de más de 90 días se marca como antigua y no suma puntos completos.
- Datos personales: guarda solo datos profesionales públicos de las personas (nombre, cargo, empresa). No guardes emails ni teléfonos personales. Si la lista incluye datos de clientes finales, enmascáralos antes de guardar o compartir según `.claude/rules/pii-redaction.md`.
- Si al cualificar ves que los criterios de `context/icp/` se quedan cortos o chocan con lo que observas, no edites el archivo: propón el cambio al usuario.
- Siguiente paso: `/prospect-research` para perfilar a las personas clave de las cuentas de nivel 1 y 2, y después `/multithread-outreach` o `/cold-call-scripts` para el primer contacto. Para investigar más a fondo una cuenta concreta, `/company-context`. Las cuentas de nivel 3 pueden ir a `/email-sequences` (secuencia de nurturing).
