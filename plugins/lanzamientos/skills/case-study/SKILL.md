---
name: case-study
description: 'Convierte una entrevista o una victoria con un cliente en un caso de éxito B2B con historia de antes y después, métricas con fuente y citas textuales, listo para una página web o un PDF. Nunca inventa cifras ni citas: lo que falta queda marcado. Úsala para "caso de éxito", "caso de cliente", "historia de cliente", "escribe esta victoria", "prueba de cliente para el lanzamiento", "caso a partir de esta entrevista", "case study" o "customer story". No es para una sola cita de testimonio (sácala directamente) ni para una campaña de varias semanas (usa /storytelling).'
version: '1.0.0'
---

# Caso de éxito

Convierte lo que un cliente dijo y midió en una historia que un comprador se crea. Un caso de éxito vale lo que vale su evidencia: cada número tiene una fuente y cada cita son las palabras del propio cliente.

Regla que no se negocia: esta skill nunca inventa, redondea ni estima cifras, y nunca escribe una cita que el cliente no haya dicho. Si falta un dato, se marca y se pregunta.

## Antes de empezar

Lee esto (si trabajas para un cliente, sus archivos en `active-projects/<cliente>/context/`):

- La transcripción de la entrevista, las notas de la llamada o las respuestas del cliente por escrito, normalmente en `context/transcripciones/`. Es con diferencia la mejor fuente.
- Los datos de resultados que haya compartido el cliente: cifras de antes y de después, con su origen.
- `context/icp/`: para que la historia le hable al comprador que la va a leer.
- `context/messaging/`: para que la sección de solución use el lenguaje de tu producto.
- `context/win-loss/` si existe: por qué te eligieron.
- `context/docs/pruebas-y-casos.md`: para ver si el caso ya está registrado y no duplicarlo. Si el caso es de tu propio trabajo (marca personal o servicios), las cifras tienen que estar ya ahí.

Si falta el ICP o los mensajes, dilo y ofrece `/icp-research` o `/messaging`; si falta el análisis de por qué ganas, `/win-loss`. No inventes ese contexto.

Datos personales: antes de trabajar con la transcripción, enmascara los datos de clientes finales (consumidores, pacientes, usuarios de tu cliente): nombres, emails, teléfonos y números de cuenta, según `.claude/rules/pii-redaction.md`. El nombre, el cargo y la empresa de la persona entrevistada solo se usan si ha dado permiso.

Mínimo para empezar: nombre y sector del cliente, el problema con sus palabras, cómo usa el producto y al menos un resultado con fuente. Si todavía no hay entrevista, dale al usuario las preguntas de abajo y para hasta que lleguen las respuestas.

Es una tarea de varios pasos: antes de redactar, enseña un plan corto (qué fuentes tienes, qué resultado propones como titular, qué falta por confirmar y qué archivo vas a crear) y espera el visto bueno.

## Cuándo usarla

- Tienes una victoria con un cliente y quieres sacar de ella una página, un PDF o una pieza para ventas.
- Tienes la transcripción de una entrevista o las notas de una llamada y necesitas sacar la historia.
- Un lanzamiento necesita una prueba con un cliente (es el paso de prueba de `/product-launch`).

No la uses para una sola cita de testimonio (sácala directamente) ni para una campaña completa de varias semanas (usa `/storytelling`).

## Preguntas para la entrevista

Hazlas en este orden y apunta las respuestas palabra por palabra:

1. ¿Cuál era tu puesto y tu equipo cuando empezó esto?
2. ¿Qué hacíais antes y qué os estaba costando? (tiempo, dinero, riesgo, objetivos que no se cumplían)
3. ¿Qué os hizo buscar algo nuevo en ese momento?
4. ¿Qué más valorasteis y por qué elegisteis esto?
5. ¿Cómo fue el primer mes? ¿Qué te sorprendió?
6. ¿Qué ha cambiado desde entonces? ¿Qué podéis medir?
7. ¿De dónde salen esos números? (panel, informe, estimación)
8. ¿Qué le dirías a alguien que está donde estabas tú?

Pide también permiso: ¿podemos usar tu nombre, tu cargo, el nombre y el logo de la empresa y estas citas?

## Pasos

### 1. Saca la evidencia

De la transcripción, haz una lista con:
- la situación de antes, lo más concreta posible
- el detonante que les hizo actuar
- cada resultado, con su fuente y su periodo
- de 3 a 5 citas que merezca la pena usar, copiadas exactamente, con nombre, cargo y empresa (y marca de tiempo si la transcripción la tiene)

Resultado: una hoja de evidencias. Todo lo que no tenga fuente va a una lista aparte de «sin confirmar».

### 2. Encuentra el arco de la historia

Antes, punto de giro, después. Elige como titular el resultado que más le importa al lector. Tiene que ser un resultado (ingresos, tiempo ahorrado, riesgo eliminado), no una actividad («lo desplegamos a 40 usuarios»).

Busca un momento que lo resuma: lo concreto que muestra el cambio mejor que un número. Tiene que venir del cliente, no de ti.

Resultado: una frase principal (menos de 25 palabras) y el arco en tres líneas.

### 3. Monta las métricas

Elige hasta tres números para la barra de métricas. Para cada uno, escribe el número, qué mide, el periodo y la fuente.

Si falta un número, escribe `[FALTA MÉTRICA: qué hay que pedir]`. Nunca redondees al alza, nunca estimes en nombre del cliente y nunca tomes prestado un número de otro cliente o de otro contexto.

Resultado: una tabla de métricas con sus fuentes.

### 4. Redacta las secciones

- **Frase principal:** una frase, el resultado.
- **Barra de métricas:** hasta tres números con fuente.
- **Sobre el cliente:** dos o tres frases.
- **El reto:** la situación de antes con sus palabras. Un dolor concreto, no «les costaba crecer».
- **Por qué te eligieron:** el detonante y la decisión.
- **La solución:** cómo usan de verdad el producto, ligado a funcionalidades con nombre.
- **Los resultados:** la situación de después, las métricas en contexto y una o dos citas.
- **Llamada a la acción:** un siguiente paso para un lector que está en la misma situación.

### 5. Revisa antes de publicar

Pasa las comprobaciones de «Cómo se ve un buen resultado». Envía el borrador al cliente para que apruebe cada cita y cada número.

## Estructura del resultado

El documento tiene las secciones del paso 4 y, al final, una lista corta de fuentes: cada métrica y cada cita y de dónde salió (archivo, hablante, marca de tiempo). Esa lista se quita antes de publicar.

## Cómo se ve un buen resultado

- El titular es un resultado que dijo el cliente, no un recuento de actividad.
- Cada número tiene fuente y periodo. Cada cita es textual y lleva hablante.
- La situación de antes es tan concreta que un lector reconoce la suya.
- El cliente aprobó el texto final.
- Todo lo que siga abierto está marcado con `[CONFIRMAR: detalle]`.

## Errores que evitar

- Inventar o redondear métricas. Marca el hueco.
- Retocar una cita para que suene «mejor». Usa sus palabras o no pongas cita. Limpiar una palabra que el transcriptor automático se comió vale, marcándolo `(limpiada)`; resumir tres frases en una «cita», no.
- Un arranque genérico tipo «La empresa X tenía problemas para crecer».
- Saltar a la solución sin una situación de antes clara.
- Escribirlo todo en tercera persona, sin la voz del cliente.
- Publicar antes de que el cliente haya aprobado nombres, citas y números.

Vuelve a hablar con el cliente a los tres y a los seis meses. Los mejores resultados suelen llegar más tarde; actualiza el caso cuando lleguen.

## Al terminar

- Guarda el caso en `outputs/product-marketing/MMAA-caso-<cliente>.md` (por ejemplo, `1126-caso-clinica-norte.md`). Si trabajas para un cliente, en `active-projects/<cliente>/outputs/product-marketing/`.
- Evidencia: cada cita va textual, con hablante y marca de tiempo si existe; cada cifra, con fuente y periodo. Nada inventado: lo que falta va como `[FALTA MÉTRICA: ...]` o `[CONFIRMAR: ...]`, y lo deducido, como `[INFERIDO]`. La versión guardada mantiene enmascarados los datos personales de clientes finales.
- Cuando el cliente apruebe el caso, propón añadirlo a `context/docs/pruebas-y-casos.md` (enseña el cambio y espera confirmación) para que el resto de skills puedan usar esas cifras.
- El caso es texto publicable: antes de entregarlo, repásalo contra `.claude/rules/escritura-sin-ia.md` (o con `/anti-ai-slop`). Las citas del cliente no se tocan.
- Siguiente paso: `/product-launch` si el caso es la prueba de un lanzamiento, o `/storytelling` si va a ser el ancla de una campaña.
