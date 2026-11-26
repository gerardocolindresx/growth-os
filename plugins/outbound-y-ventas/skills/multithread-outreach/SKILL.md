---
name: multithread-outreach
description: 'Escribe mensajes adaptados a cada persona que interviene en una operación: dirección, mandos operativos, perfil técnico, usuarios finales y compras o finanzas. Elige el escenario (presentación por recomendación, resumen para quien no estuvo en la llamada, material para tu campeón, apoyo de dirección) y entrega para cada persona asunto, email completo, momento de envío y notas de coordinación, más el orden de contacto y los riesgos. Úsala para abrir más contactos en una cuenta o para venta basada en cuentas. Disparadores: "escribe a varias personas de esta cuenta", "multihilo", "abre más contactos en la cuenta", "mensaje para el director financiero", "resumen para quien no vino a la llamada", "material para mi campeón", "multithread outreach", "multi-threading", "stakeholder emails". No es para secuencias automáticas de email (usa /email-sequences).'
version: '1.0.0'
---

# Contacto multihilo

Esta skill crea mensajes adaptados a las distintas personas de una cuenta, para que puedas implicar a varios decisores e influenciadores con un mensaje pensado para el rol de cada uno.

## Antes de empezar

Lee estos archivos antes de escribir:

- `context/messaging/`: mensajes por audiencia. Es la base de la propuesta de valor común y de cómo cambia por rol.
- `context/positioning/`: para que el mensaje central sea el mismo en todos los hilos.
- `context/icp/`: personas compradoras (campeón, comprador económico) y sus dolores.
- `context/brand/`: voz y tono. Si falta, ofrece `/tov-guidelines`.
- `context/docs/pruebas-y-casos.md`: la única fuente de cifras, resultados y casos de cliente que puedes citar.
- `context/competitors/`: por si alguna persona compara con otro proveedor.
- `context/transcripciones/`: llamadas anteriores con la cuenta, para el resumen de quien no estuvo.
- `outputs/ventas/`: cualificación de la cuenta y cápsulas de prospecto (`/account-qualification`, `/prospect-research`).

Si falta `context/messaging/`, dilo y ofrece `/messaging`; si falta `context/positioning/`, ofrece `/positioning`; si falta `context/icp/`, ofrece `/icp-research`. Si falta `context/docs/pruebas-y-casos.md`, escribe los mensajes sin cifras ni casos y deja el hueco marcado: no te inventes resultados ni nombres de clientes.

Pregunta al usuario: qué cuenta es, en qué fase está la operación, quién es tu contacto principal o campeón, a qué personas quieres llegar (nombre y cargo) y qué ha pasado hasta ahora. Plan primero: enseña antes un plan corto (personas, escenario de cada una, orden de contacto, archivo que vas a crear) y espera el visto bueno.

## Objetivo

Generar mensajes personalizados y adecuados al rol de cada persona de la operación, de modo que cada una reciba algo relevante para sus prioridades y el mensaje central se mantenga coherente.

## Por qué importa el multihilo

### El problema de depender de un solo contacto
- La operación se para si tu campeón se va o deja de contestar
- Te pierdes el punto de vista de decisores clave
- No tienes defensores internos más allá de tu contacto principal
- Ves poco del proceso de compra

### Ventajas del multihilo
- **Resistencia**: la operación sigue viva aunque un contacto desaparezca
- **Velocidad**: varias conversaciones en paralelo aceleran la decisión
- **Información**: conoces las distintas perspectivas y prioridades
- **Influencia**: construyes un grupo de apoyo dentro de la organización

## Categorías de personas

### Patrocinadores de dirección (comité de dirección, VP)
**Qué les importa:**
- Resultados de negocio y ROI
- Alineación estratégica
- Reducción de riesgos
- Ventaja competitiva
- Asignación de recursos

**Cómo escribirles:**
- Empieza por el impacto en el negocio
- Breve y de alto nivel
- Cuantifica el valor cuando puedas (con cifras de `pruebas-y-casos.md`)
- Habla de resultados, no de funcionalidades
- Respeta su tiempo

### Mandos operativos (directores, responsables)
**Qué les importa:**
- Productividad y eficiencia del equipo
- Viabilidad de la implantación
- Impacto en el día a día
- Gestión del cambio
- Métricas de éxito

**Cómo escribirles:**
- Equilibra lo estratégico y lo táctico
- Responde a sus dudas sobre la implantación
- Demuestra que entiendes sus retos
- Incluye los detalles relevantes
- Ofrece apoyo a su equipo

### Perfil técnico (IT, seguridad, arquitectura)
**Qué les importa:**
- Requisitos de integración
- Seguridad y cumplimiento normativo
- Arquitectura técnica
- Carga de mantenimiento
- Fiabilidad del proveedor

**Cómo escribirles:**
- Empieza por la credibilidad técnica
- Trata pronto la integración y la seguridad
- Aporta documentación técnica
- Ofrece ponerles en contacto con tu equipo técnico
- Respeta su experiencia

### Usuarios finales
**Qué les importa:**
- Facilidad de uso
- Impacto en su flujo de trabajo diario
- Formación y adopción
- Problemas actuales
- Su productividad personal

**Cómo escribirles:**
- Céntrate en la experiencia de uso
- Reconoce sus problemas
- Destaca lo fácil que es empezar a usarlo
- Muestra empatía con su situación
- Ofrece demostraciones prácticas

### Compradores económicos (finanzas, compras)
**Qué les importa:**
- Coste total de propiedad
- Precio y condiciones
- Flexibilidad del contrato
- Momento del presupuesto
- Riesgo del proveedor

**Cómo escribirles:**
- Empieza por el valor y el ROI
- Sé transparente con el precio
- Responde a las dudas de compras
- Destaca la flexibilidad financiera
- Aporta datos de ROI de casos reales (solo de `pruebas-y-casos.md`)

## Estructura del mensaje según el escenario

Las plantillas son un punto de partida. Adapta cada una a la voz de `context/brand/` y al caso concreto.

### Escenario 1: presentación inicial (no os conocéis)
Alguien a quien tu contacto te ha sugerido escribir.

```
Asunto: [Nombre del contacto] me sugirió que te escribiera

Hola, [Nombre]:

[Nombre del contacto] me comentó que serías una buena persona
para sumarte a la conversación sobre [iniciativa].

Llevamos un tiempo hablando de [resumen breve] con [su equipo
o departamento] y, por tu papel en [su área], he pensado que
te interesaría [aspecto concreto].

[1-2 frases sobre el impacto en el negocio para su rol]

¿Te viene bien una conversación corta, o prefieres que te vaya
contando por email cómo avanza?

Un saludo,
[Tu nombre]
```

### Escenario 2: resumen tras una llamada (no estuvo)
Alguien que debería saber de una conversación en la que no participó.

```
Asunto: Resumen de la reunión entre [Empresa] y [Tu empresa]

Hola, [Nombre]:

Te paso un resumen rápido de la conversación que tuve con
[su compañero o compañera] [hoy / esta semana].

Lo que tratamos:
- [Punto relevante para su rol]
- [Otro punto relevante]
- [Resultado o siguiente paso]

Como tú llevas [su área], he pensado que [aspecto concreto]
te puede interesar especialmente.

Si te sirve, te lo cuento en diez minutos. Si no, te mantengo
al tanto de cómo avanza. Dime qué prefieres.

Un saludo,
[Tu nombre]
```

### Escenario 3: material para tu campeón
Ayudar a tu campeón a vender dentro de su empresa.

```
Asunto: Material para tu reunión interna

Hola, [Nombre]:

Como te dije, aquí tienes material para tu conversación con
[otras personas]:

Para [Persona 1 - rol]:
- [Recurso o argumento relevante]

Para [Persona 2 - rol]:
- [Recurso o argumento relevante]

Te adjunto también [resumen ejecutivo / one-pager] para que
lo compartas o lo reenvíes si te hace falta.

Si necesitas algo más para que la reunión vaya bien, dímelo
y lo preparo.

Un saludo,
[Tu nombre]
```

### Escenario 4: apoyo de dirección
Subir a dirección para conseguir su respaldo.

```
Asunto: [Resultado de negocio concreto] en [Empresa]

Hola, [Nombre]:

En [su empresa] estáis valorando [categoría de tu solución]
para resolver [reto de negocio]. Tu equipo ha detectado
[oportunidad o riesgo concreto].

En un caso parecido, con [empresa comparable], conseguimos
[resultado cuantificado] con [vuestro enfoque].

Estoy trabajando los detalles con [persona que le reporta].
Si te resulta útil, te preparo un resumen para dirección antes
de que llegue el momento de decidir.

¿Te parece que tengamos una llamada corta?

Un saludo,
[Tu nombre]
```

En el escenario 4, la empresa comparable y el resultado salen de `context/docs/pruebas-y-casos.md`. Si no hay un caso que encaje, quita esa frase en vez de rellenarla.

## Pautas del mensaje

### Coherencia entre personas
- La propuesta de valor central es la misma
- Los datos y afirmaciones clave coinciden
- Precio y plazos alineados
- Nada de información contradictoria

### Adaptación por rol
- Empieza por lo que le importa a esa persona
- Usa el nivel de detalle adecuado
- Ajusta la formalidad a su cargo
- Menciona los beneficios que le tocan

### Reglas de coordinación
- No contradigas lo que has dicho a otros
- Menciona las conexiones con tacto
- Elige bien el momento de cada contacto
- Comparte la información relevante con tu campeón

### Qué evitar
- El mismo mensaje exacto a varias personas (lo van a comparar)
- Saltarte a tu contacto sin avisarle
- Información distinta según a quién escribas
- Insistir de forma agresiva con la dirección

## Longitud del email

| Tipo de persona | Longitud objetivo |
|-----------------|-------------------|
| Dirección | 75-125 palabras |
| Mandos operativos | 150-250 palabras |
| Perfil técnico | 150-300 palabras |
| Usuarios finales | 100-175 palabras |
| Compradores económicos | 125-200 palabras |

## Formato de salida

Cuando crees los mensajes multihilo, entrega:

### Para cada persona
1. **Nombre y rol**: para quién es
2. **Prioridad**: cuánto importa implicarla
3. **Tipo de mensaje**: qué escenario aplica
4. **Asunto**: concreto y relevante
5. **Mensaje completo**: el email entero, con el tono y la longitud adecuados
6. **Momento de envío**: cuándo mandarlo respecto a los demás contactos
7. **Notas de coordinación**: qué contarle a tu campeón

### Estrategia general
- **Orden de contacto**: a quién escribir primero y después
- **Temas del mensaje**: cómo cambia el mensaje según el rol
- **Riesgos**: posibles problemas del enfoque

## Al terminar

- Guarda el resultado en `outputs/ventas/MMAA-multihilo-<cuenta>.md` (ej. `1126-multihilo-clinica-norte.md`). Si trabajas para un cliente, guárdalo en `active-projects/<cliente>/outputs/ventas/` y no mezcles su voz ni sus casos con los de otro.
- Evidencia: cada cifra, resultado o caso de cliente sale de `context/docs/pruebas-y-casos.md` y lo indicas en una nota bajo el mensaje. Lo que cuentes de una llamada sale de `context/transcripciones/`, con cita textual y hablante en las notas de coordinación. Lo que supongas sobre las prioridades de una persona va marcado `[INFERIDO]` en las notas, nunca dentro del email.
- Datos personales: si las transcripciones o registros que usas tienen datos de clientes finales, enmascáralos antes de guardar según `.claude/rules/pii-redaction.md`.
- Repaso anti-IA: los emails son texto publicable. Antes de entregarlos, repásalos contra `.claude/rules/escritura-sin-ia.md` (o pásalos por `/anti-ai-slop`): sin negritas de adorno, sin emojis, sin rayas largas, sin «no es X, es Y» ni las demás estructuras de la lista, y sin empezar dos frases seguidas igual.
- Siguiente paso: `/prospect-research` para perfilar a las personas que aún no conoces, `/follow-up-emails` para el seguimiento con tu contacto principal, `/call-analysis` para los resúmenes después de cada llamada, `/powerful-framework` para meter lo que aprendas de cada persona en la cualificación de la operación, y `/win-loss` cuando la operación se cierre, se gane o se pierda.
