---
name: positioning-angles
description: 'Busca ángulos diferenciados para una campaña, un lanzamiento o un copy usando 8 frameworks (marca retadora, creación de categoría, dominio de nicho, Value Proposition Canvas, matriz competitiva, plantilla de Geoffrey Moore, Océano Azul y JTBD). Entrega 3 a 5 ángulos con pros y contras, el recomendado, una frase de posicionamiento y sus pruebas. Parte del posicionamiento de la empresa y no lo cambia. Úsala al lanzar un producto o servicio, al entrar en un mercado con mucha competencia, al refrescar una campaña gastada o cuando el copy suena como el de todos. Disparadores: "busca ángulos para esta campaña", "ángulos de posicionamiento", "¿qué ángulo usamos para el lanzamiento?", "nuestro copy suena como el de todos", "dame ángulos diferentes", "positioning angles", "campaign angles". No es para fijar el posicionamiento de la empresa (usa /positioning).'
version: '1.0.0'
---

# Positioning angles

## Antes de empezar

Esta skill y `/positioning` (del plugin contexto) se confunden con facilidad:
- `/positioning` fija el posicionamiento de la empresa: la categoría, la alternativa con la que te comparan y los diferenciadores. Se guarda en `context/positioning/` y manda sobre todo lo demás.
- `positioning-angles` busca ángulos concretos para una campaña, un lanzamiento, una landing o un copy, dentro de ese posicionamiento. No lo reescribe. Si un ángulo bueno choca con el posicionamiento, lo señalas como propuesta para revisar con `/positioning`; no lo aplicas por tu cuenta.

Lee, antes de preguntar nada:
- `context/positioning/`: el posicionamiento vigente, que es el marco de los ángulos.
- `context/icp/`: quién es el cliente, sus dolores y las palabras que usa.
- `context/competitors/`: cómo se presentan las alternativas.
- `context/expert-pov/`: las creencias que la marca defendería (dan ángulos con opinión).
- `context/messaging/`: el mensaje aprobado, para que los ángulos no lo contradigan.
- `context/docs/pruebas-y-casos.md`: las pruebas con las que sostener cada ángulo.
- `context/win-loss/`: por qué se gana y se pierde, si existe.

Si falta `context/positioning/`, dilo: sin posicionamiento los ángulos no tienen marco; ofrece `/positioning` primero. Si faltan `context/icp/` o `context/competitors/`, ofrece `/icp-research` o `/competitor-research`. No inventes ese contexto.

Es una tarea de varios pasos: enseña primero un plan corto (qué campaña o pieza, qué frameworks vas a usar y qué archivo vas a crear) y espera el visto bueno.

## Objetivo

Encontrar el ángulo que da a la marca una ventaja difícil de igualar: una posición que los competidores no pueden o no quieren copiar y que conecta con el público objetivo.

El principio de fondo: un ángulo con fuerza dice algo con lo que una persona razonable podría estar en desacuerdo. Si todos los de la categoría lo afirman, es un mínimo exigible, y no te diferencia.

## Preguntas de entrada

Contesta lo que puedas con los archivos de `context/` y pregunta solo lo que falte:

1. **Producto o servicio**: qué ofrece exactamente la marca. Funciones y capacidades principales.
2. **Posicionamiento actual**: cómo se describe hoy. Cuál es el pitch de ascensor.
3. **Público objetivo**: quién es el cliente ideal. Concreto (perfil, motivaciones, comportamiento).
4. **Competidores**: las 3 a 5 alternativas principales y cómo se presentan.
5. **Fortalezas únicas**: qué hace la marca mejor que nadie. Cuál es su ventaja injusta.
6. **Feedback de clientes**: qué dicen los clientes contentos y con qué palabras (textual y con fuente).
7. **Historia de origen**: por qué se creó y qué problema quería resolver quien la fundó.
8. **Uso del ángulo**: para qué campaña, lanzamiento o pieza es, y en qué canal.

## Los 8 frameworks

### 1. Marca retadora (Challenger Brand)
**Mejor para**: mercados maduros con líderes dominantes.

Posiciónate frente al líder atacando su punto débil o reformulando la categoría.

**Plantilla**: «A diferencia de [líder], que [su enfoque], nosotros [tu enfoque distinto] porque [por qué importa]».

**Ejemplo**: «A diferencia de los grandes bancos, que te tratan como un número, nosotros sabemos tu nombre y tus objetivos».

### 2. Creación de categoría
**Mejor para**: productos de verdad nuevos o enfoques nuevos a problemas viejos.

Crea y ocupa una categoría nueva en vez de competir en una existente.

**Plantilla**: «Somos el primer [categoría nueva] que [diferenciador clave], dentro de lo que hasta ahora se llamaba [categoría existente]».

**Ejemplo**: «La primera plataforma de inteligencia de ingresos que predice tus operaciones, para equipos que hoy viven en un CRM».

### 3. Dominio de nicho
**Mejor para**: mercados amplios con segmentos mal atendidos.

Ocupa por completo un vertical, un caso de uso o un segmento concreto.

**Plantilla**: «El único [tipo de producto] hecho específicamente para [segmento]».

**Ejemplo**: «El único software de contabilidad hecho específicamente para fotógrafos autónomos».

### 4. Value Proposition Canvas
**Mejor para**: posicionamiento centrado en el cliente y encaje producto-mercado.

Cruza los trabajos, dolores y ganancias del cliente con las funciones, los aliviadores de dolor y los creadores de ganancia del producto.

**Estructura**:
- **Trabajos del cliente**: qué intenta conseguir.
- **Dolores**: qué le frustra de las soluciones actuales.
- **Ganancias**: qué le haría la vida mejor.
- **Aliviadores de dolor**: cómo eliminas sus frustraciones.
- **Creadores de ganancia**: cómo le das los resultados que quiere.

### 5. Matriz de posicionamiento competitivo
**Mejor para**: mercados saturados que necesitan una diferencia clara.

Sitúa a los competidores en dos ejes que importan al cliente y ocupa el cuadrante vacío.

**Proceso**:
1. Lista lo que más le importa al cliente.
2. Elige dos dimensiones en las que los competidores varían.
3. Coloca a todos los competidores en la matriz 2x2.
4. Identifica el cuadrante vacío o mal atendido.
5. Posiciónate ahí si puedes cumplirlo de verdad.

**Ejes de ejemplo**: precio/calidad, sencillo/potente, tradicional/moderno, rápido/exhaustivo.

### 6. Plantilla de posicionamiento de Geoffrey Moore
**Mejor para**: productos B2B, productos técnicos, presentaciones a inversores.

El clásico de rellenar huecos:

**Plantilla**:
«Para [cliente objetivo]
que [necesidad u oportunidad],
[nombre del producto] es un [categoría de producto]
que [beneficio clave o motivo de compra].
A diferencia de [alternativa competitiva principal],
nuestro producto [diferenciación principal]».

### 7. Estrategia del Océano Azul (Blue Ocean)
**Mejor para**: mercados comoditizados, posicionamiento de ruptura.

Encuentra un espacio de mercado sin competencia eliminando, reduciendo, aumentando o creando factores.

**Marco de las cuatro acciones**:
- **Eliminar**: qué factores que el sector da por hechos puedes eliminar.
- **Reducir**: qué factores puedes bajar muy por debajo del estándar del sector.
- **Aumentar**: qué factores puedes subir muy por encima del estándar del sector.
- **Crear**: qué factores puedes crear que el sector nunca ha ofrecido.

### 8. Jobs-to-be-Done (JTBD)
**Mejor para**: posicionamiento centrado en resultados y que cruza fronteras de categoría.

Posiciónate en torno al resultado para el que el cliente «contrata» tu producto, en vez de en torno a las funciones.

**Plantilla**: «Cuando [situación], quiero [motivación], para poder [resultado]».

**Frase de posicionamiento**: «Ayudamos a [cliente] a [conseguir el resultado] cuando [situación desencadenante]».

**Ejemplo**: «Ayudamos a profesionales con prisa a salir de casa bien vestidos cuando tienen 10 minutos para arreglarse».

## Guía para elegir framework

| Situación | Framework recomendado |
|-----------|----------------------|
| El mercado tiene un líder dominante | Marca retadora |
| Producto de verdad nuevo | Creación de categoría |
| Mercado grande, audiencia concreta | Dominio de nicho |
| Falta encaje producto-mercado | Value Proposition Canvas |
| Muchos competidores parecidos | Matriz de posicionamiento competitivo |
| Producto B2B o complejo | Plantilla de Geoffrey Moore |
| Mercado comoditizado | Océano Azul |
| Paridad de funciones con la competencia | Jobs-to-be-Done |

Usa 2 o 3 frameworks por encargo, los que mejor encajen con la situación. No pases los 8 por sistema.

## Criterios de validación

Comprueba cada ángulo contra estos criterios:

- [ ] **Distintivo**: ningún competidor podría afirmar lo mismo.
- [ ] **Relevante**: al público objetivo le importa esa diferencia.
- [ ] **Creíble**: la marca puede cumplir la promesa, y hay prueba en `context/docs/pruebas-y-casos.md` o en la voz del cliente.
- [ ] **Sostenible**: los competidores no lo copian con facilidad.
- [ ] **Memorable**: cabe en una sola frase.
- [ ] **Motivador**: da al público un motivo para elegirte.
- [ ] **Coherente**: encaja en el posicionamiento de `context/positioning/`; si no, se marca como propuesta para revisar con `/positioning`.

## Formato de salida

1. **Resumen de contexto**: panorama del mercado y set competitivo, con la fuente de cada dato.
2. **Análisis por framework**: a fondo con los 2 o 3 frameworks más relevantes.
3. **Opciones de ángulo**: 3 a 5 ángulos posibles con pros y contras, y la nota de los criterios de validación.
4. **Ángulo recomendado**: el ganador y por qué.
5. **Frase de posicionamiento**: un párrafo que lo formula para esta campaña.
6. **Pruebas**: la evidencia que sostiene el ángulo, cada una con su fuente.

Las plantillas son herramientas para pensar, no copy final. Algunas (por ejemplo, la de creación de categoría si se escribe «no somos X, somos Y») caen en estructuras de la lista anti-IA; al pasar un ángulo a texto publicable, reescríbelo con palabras normales.

## Al terminar

- Guarda el resultado como `outputs/product-marketing/MMAA-angulos-<campaña>.md` (ej. `1126-angulos-lanzamiento-app.md`), o en `active-projects/<proyecto>/` si es para un cliente. Un cliente, una carpeta.
- Evidencia: cada dato de mercado o de competidor lleva su fuente; las citas de clientes van textuales y con hablante; las cifras propias salen solo de `context/docs/pruebas-y-casos.md`. Lo que supongas se marca `[INFERIDO]`.
- No toques `context/positioning/`. Si un ángulo pide cambiar el posicionamiento, déjalo apuntado como propuesta y sugiere `/positioning`.
- La frase de posicionamiento y cualquier titular que propongas son texto publicable: repásalos con `/anti-ai-slop` o contra `.claude/rules/escritura-sin-ia.md`.
- Siguiente paso: `/claim-check` para comprobar que el ángulo elegido tiene pruebas, y `/messaging` para llevarlo a los mensajes por audiencia.
