---
name: cold-call-scripts
description: 'Escribe guiones de llamada en frío personalizados con un marco de 5 pasos: apertura, motivo de la llamada con un disparador investigado, propuesta de valor con prueba real, 2 o 3 preguntas de cualificación y cierre con un siguiente paso concreto. Añade respuestas a las objeciones más probables y notas de qué investigación se ha usado. Úsala para preparar llamadas de prospección, formar a comerciales en la estructura de la llamada o crear plantillas para una campaña. Disparadores: "guion de llamada en frío", "prepárame una llamada en frío", "qué digo cuando llame a", "guion para llamar a esta cuenta", "respuestas a objeciones por teléfono", "plantilla de llamada para la campaña", "cold call script", "cold calling", "call script". No es para investigar a la persona (usa /prospect-research antes) ni para emails (usa /multithread-outreach o /email-sequences).'
version: '1.0.0'
---

# Guiones de llamada en frío

Esta skill crea guiones de llamada en frío personalizados y eficaces con un marco de 5 pasos que te ayuda a enganchar al prospecto, cualificar la oportunidad y conseguir la reunión.

## Antes de empezar

Lee estos archivos antes de escribir el guion:

- `context/messaging/`: pitch, propuesta de valor y mensajes por audiencia. De aquí sale la frase de especialización y la propuesta de valor.
- `context/positioning/`: para que la propuesta de valor cuadre con cómo te posicionas.
- `context/icp/`: dolores y disparadores del rol al que llamas, para el gancho y las preguntas.
- `context/docs/pruebas-y-casos.md`: la única fuente de cifras y casos que puedes citar como prueba.
- `context/competitors/`: para responder a "ya tenemos una solución".
- `context/brand/`: voz y tono.
- `outputs/ventas/`: la cápsula del prospecto (`/prospect-research`) y la cualificación de la cuenta (`/account-qualification`).

Si falta `context/messaging/`, dilo y ofrece `/messaging`; si falta `context/icp/`, ofrece `/icp-research`; si no hay cápsula del prospecto y el guion es para una persona concreta, ofrece `/prospect-research` antes de seguir. Si falta `context/docs/pruebas-y-casos.md`, escribe el guion sin prueba y marca el hueco: nunca te inventes una cifra o un cliente.

Pregunta al usuario: a quién llama (rol, empresa o tipo de campaña), qué disparador conoce y qué siguiente paso quiere conseguir (reunión de 20 minutos, demo, otra persona). Si es una plantilla para una campaña con varios perfiles, enseña antes un plan corto (perfiles, variantes del guion, archivo que vas a crear) y espera el visto bueno.

## Objetivo

Generar guiones de llamada en frío que suenen naturales, destaquen tu propuesta de valor y lleven al prospecto hacia un siguiente paso, evitando los errores típicos que hacen que te cuelguen.

## El marco de 5 pasos

### Paso 1: apertura y presentación
Marca el tono y capta la atención en los primeros 10 segundos.

**Estructura:**
```
"Hola, [Nombre], soy [Tu nombre], de [Empresa]."
[Ruptura de patrón o apertura pidiendo permiso]
```

**Opciones de ruptura de patrón:**
- "¿Te pillo en mal momento?" (va al revés de lo esperado y despierta curiosidad)
- "Sé que te llamo sin avisar..." (reconoce la situación)
- "No hemos hablado nunca, pero..." (da un contexto honesto)
- Menciona algo concreto de la persona o de su empresa

**Qué evitar:**
- "¿Qué tal estás?" (suena a llamada comercial a la primera)
- "¿Es buen momento?" (invita a que te despachen)
- Pedir perdón por llamar
- Hablar del tiempo o charla genérica
- Halagos exagerados o tono pelota

### Paso 2: motivo de la llamada (el gancho)
Explica por qué llamas de forma que te ganes más tiempo.

**Estructura:**
```
"Te llamo porque..."
[Disparador concreto o contexto relevante]
[Tu frase de especialización]
```

**Elementos clave:**
- **Referencia al disparador**: demuestra que has investigado
  - "He visto que [empresa] acaba de anunciar..."
  - "He visto que estáis contratando para..."
  - "Leí tu publicación sobre..."

- **Frase de especialización**: sitúa tu experiencia
  - "Ayudamos a [tipo de empresa] con [problema concreto]"
  - "Trabajamos con [empresas parecidas] para [conseguir un resultado]"

**Ejemplo (ilustrativo):**
"Te llamo porque he visto que acabáis de cerrar una ronda Serie B, y nos dedicamos a ayudar a equipos de ventas que crecen rápido a que los comerciales nuevos estén listos un 50 % antes."

En tu guion, la cifra de la frase de especialización sale de `context/docs/pruebas-y-casos.md`. Si no tienes una, di el resultado sin número.

### Paso 3: propuesta de valor
Explica el valor concreto que aportas.

**Estructura:**
```
[Problema que resuelves]
[Resultado que consigues]
[Prueba, si la tienes]
```

**Fórmula de la propuesta de valor:**
"Ayudamos a [público objetivo] a [conseguir un resultado] mediante [cómo lo haces]."

**Hazla concreta:**
- Flojo: "Ayudamos a las empresas a ser más eficientes"
- Concreto: "Ayudamos a equipos de ventas a reducir de 6 a 3 meses lo que tarda un comercial nuevo en rendir"

**Incluye una prueba cuando puedas** (solo casos y cifras de `pruebas-y-casos.md`):
- "Empresas como [empresa parecida] han visto..."
- "De media, nuestros clientes..."
- "El trimestre pasado ayudamos a [cliente] a..."

### Paso 4: preguntas de cualificación
Comprueba si hay encaje con preguntas bien pensadas.

**Estructura:**
```
[Frase de transición]
[2-3 preguntas de cualificación]
```

**Frases de transición:**
- "Por curiosidad..."
- "Una pregunta rápida..."
- "Ayúdame a entender..."

**Preguntas eficaces:**
- **Preguntas de situación**: "¿Cómo lleváis ahora [proceso]?"
- **Preguntas de problema**: "¿Qué es lo que más os cuesta con [área]?"
- **Preguntas de implicación**: "¿Qué pasa si eso no se resuelve?"
- **Preguntas de necesidad y beneficio**: "Si pudierais [resultado], ¿qué supondría para vosotros?"

**Reglas:**
- No hagas más de 2 o 3 preguntas
- Escucha más de lo que hablas
- Toma nota de sus respuestas
- No lo conviertas en un interrogatorio: que sea una conversación

### Paso 5: cierre y siguiente paso
Pide un siguiente paso concreto.

**Estructura:**
```
[Transición según cómo haya ido la conversación]
[Petición concreta con plazo]
[Pónselo fácil para decir que sí]
```

**Opciones de cierre:**
- **Petición directa**: "¿Tendría sentido que buscáramos 20 minutos para verlo con calma?"
- **Cierre alternativo**: "¿Te va mejor el martes o el jueves?"
- **Cierre por valor**: "Me gustaría enseñarte cómo [beneficio concreto]. ¿Buscamos 15 minutos?"
- **Cierre por curiosidad**: "Aunque al final no encajemos, te puedo contar lo que hemos aprendido con [tipo de empresa]. ¿Te vale una llamada corta?"

**Si duda:**
- Ofrece algo más pequeño: "¿Y una llamada rápida de 10 minutos?"
- Aporta valor en el momento: "Te puedo enviar [recurso] que te puede servir"
- Deja la puerta abierta: "¿Cuándo sería mejor momento para retomarlo?"

## Pautas del guion

### Que suene humano
- Habla como hablas de verdad, con frases cortas
- Evita palabras de oficina (sinergia, apalancar, innovador)
- Habla como lo harías con un compañero de trabajo
- Haz pausas para que conteste: no sueltes un monólogo

### Seguridad, sin pedir perdón
- No pidas perdón por llamar
- Asume tu motivo para llamar
- Parte de que tienes algo valioso que ofrecer
- Transmite seguridad con el tono

### Personaliza con sentido
- Menciona investigación concreta sobre la persona
- Conecta con su situación o sus retos
- Usa su lenguaje y su terminología
- Que quede claro que no es una llamada masiva

### Mantén la flexibilidad
- El guion es una guía, no algo para leer palabra por palabra
- Adáptate según vaya la conversación
- Ten respuestas preparadas para las objeciones habituales
- Sabe cuándo cambiar de rumbo o cortar

## Respuestas a objeciones habituales

### "Ahora estoy ocupado"
"Lo entiendo. ¿Cuándo te viene mejor que hablemos cinco minutos?"

### "Mándame un email"
"Claro, te lo mando. Para que te envíe algo que te sirva, una pregunta rápida: ¿[pregunta de cualificación]?"

### "Ya tenemos una solución"
"Ya, la mayoría de la gente con la que hablo también. Por curiosidad, ¿qué tal os funciona? ¿Echáis algo en falta?"

### "No tenemos presupuesto"
"Gracias por decírmelo claro. Muchos clientes nos llaman cuando están preparando el trimestre siguiente. ¿Cuándo empieza vuestro próximo ciclo de presupuesto?"

### "No soy la persona adecuada"
"Sin problema. ¿Con quién debería hablar sobre [área concreta]? Así no te vuelvo a molestar."

Si `context/competitors/`, `context/win-loss/` o tu biblioteca de objeciones (`/objection-library`) recogen objeciones reales de tu mercado, añádelas aquí con su respuesta y su fuente.

## Formato de salida

Cuando crees un guion de llamada en frío, entrega:

1. **Apertura**: ruptura de patrón y presentación
2. **Gancho**: motivo de la llamada basado en la investigación
3. **Propuesta de valor**: frase concreta y centrada en resultados
4. **Preguntas**: 2 o 3 preguntas de cualificación
5. **Cierre**: siguiente paso claro
6. **Respuestas a objeciones**: de 3 a 5 objeciones probables con su respuesta
7. **Notas de personalización**: qué investigación concreta se ha usado y de dónde sale

## Al terminar

- Guarda el guion en `outputs/ventas/MMAA-guion-llamada-<cuenta-o-campana>.md` (ej. `1126-guion-llamada-clinicas-dentales.md`). Si trabajas para un cliente, guárdalo en `active-projects/<cliente>/outputs/ventas/`.
- Evidencia: cada disparador lleva su fuente y su fecha en las notas de personalización. Cada cifra o caso de cliente sale de `context/docs/pruebas-y-casos.md`. Lo que supongas sobre los dolores del prospecto va marcado `[INFERIDO]` en las notas, nunca dicho como hecho en el guion.
- Repaso anti-IA: el guion es texto que vas a decir en voz alta con tu nombre. Antes de entregarlo, repásalo contra `.claude/rules/escritura-sin-ia.md` (o pásalo por `/anti-ai-slop`): sin «no es X, es Y», sin preguntas retóricas en dos golpes, sin palabras de oficina y sin empezar dos frases seguidas igual. Léelo en voz alta: si no lo dirías así a un conocido, reescríbelo.
- Siguiente paso: si la llamada no conecta, `/follow-up-emails` para el seguimiento por email (o `/multithread-outreach` si hay más personas en la cuenta). Para afinar las preguntas de cualificación, `/powerful-framework`; para ampliar las respuestas a objeciones, `/objection-library`. Después de varias llamadas, `/call-analysis` o `/win-loss` para ver qué objeciones se repiten y llevarlas a `context/win-loss/`.
