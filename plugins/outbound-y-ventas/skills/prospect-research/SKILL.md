---
name: prospect-research
description: 'Investiga a un prospecto concreto y te deja una cápsula de conocimiento lista para preparar el contacto: perfil profesional, qué gestiona y por qué le miden, actividad reciente, puntos de conexión, temas para abrir la conversación y dolores probables según tu ICP, con el nivel de confianza de la investigación y lo que aún falta saber. Úsala antes de una llamada, al abrir una cuenta nueva o para actualizar lo que sabes de alguien. Disparadores: "investiga a este prospecto", "prepárame la llamada con", "quién es esta persona", "perfil de este contacto", "cápsula del prospecto", "qué sé de este decisor", "prospect research", "research this prospect", "prep me for a call with". No es para cualificar o priorizar cuentas (usa /account-qualification) ni para investigar la empresa en profundidad (usa /company-context).'
version: '1.0.0'
---

# Investigación de prospectos

Esta skill crea perfiles completos de prospectos ("cápsulas de conocimiento") con todo lo que necesitas para tener conversaciones comerciales relevantes y personalizadas.

## Antes de empezar

Lee estos archivos antes de investigar:

- `context/icp/`: personas compradoras, sus dolores y sus disparadores. Sirve para formular los dolores probables y para saber qué rol es campeón y cuál comprador económico.
- `context/company/`: qué vendes, para orientar los temas de conversación hacia lo que resuelves.
- `context/messaging/`: mensajes por audiencia, para que los ganchos de conversación cuadren con lo que dices.
- `outputs/ventas/`: la cualificación de la cuenta (`/account-qualification`) y cápsulas anteriores de la misma persona o empresa.
- `context/transcripciones/`: si ya has hablado con esta persona o con su empresa.

Si falta `context/icp/`, dilo y ofrece `/icp-research`; puedes seguir, pero los dolores probables irán todos marcados `[INFERIDO]`. Si falta `context/company/`, ofrece `/company-context`. No inventes ese contexto.

Pregunta al usuario lo mínimo para arrancar: nombre de la persona, empresa, cargo si lo sabe, URL de su perfil de LinkedIn si la tiene y para qué es la investigación (primera llamada, reunión ya agendada, cuenta nueva). Si te pide varios prospectos a la vez, enseña antes un plan corto (personas, fuentes, archivo que vas a crear) y espera el visto bueno.

## Objetivo

Entender a fondo a cada prospecto (trayectoria, rol, prioridades y puntos de conexión) para poder personalizar el contacto y tener conversaciones con sentido.

## Dimensiones de la investigación

### 1. Perfil profesional

**Información básica:**
- Nombre completo y cómo prefiere que le llamen
- Cargo y empresa actuales
- Ubicación y zona horaria
- URL del perfil de LinkedIn
- Email profesional (si está disponible de forma pública o lo aporta el usuario)

**Contexto de carrera:**
- Tiempo en el puesto actual
- Puestos y empresas anteriores
- Trayectoria y progresión
- Profundidad de experiencia en el sector

### 2. Rol y responsabilidades

**Qué gestiona:**
- Departamento o función que dirige
- Tamaño y estructura del equipo
- Métricas clave por las que le miden
- Autoridad y alcance sobre el presupuesto

**Su día a día:**
- Cómo es un día normal para esta persona
- Qué herramientas y sistemas usa
- A quién reporta
- Quién le reporta

### 3. Intereses profesionales

**Actividad en LinkedIn:**
- Temas sobre los que publica
- Contenido con el que interactúa
- Grupos a los que pertenece
- Temas de referencia en los que se posiciona

**Contenido público:**
- Artículos o blogs que ha escrito
- Podcasts o webinars en los que ha participado
- Ponencias en congresos
- Opiniones o puntos de vista publicados

### 4. Puntos de conexión

**Contactos en común:**
- Contactos compartidos en LinkedIn
- Empresas anteriores en común
- Asociaciones del sector
- Redes de antiguos alumnos

**Contexto compartido:**
- Trayectorias parecidas
- Intereses o aficiones en común (solo los que la persona comparte en público)
- Conexiones geográficas
- Eventos del sector a los que ha asistido

### 5. Noticias y actividad reciente

**Noticias de la persona:**
- Cambios de trabajo o ascensos
- Premios o reconocimientos
- Declaraciones públicas o entrevistas
- Actividad en redes sociales

**Contexto de la empresa:**
- Anuncios recientes de la empresa
- Tendencias del sector que afectan a su rol
- Presión competitiva
- Crecimiento o dificultades

## Formato de la cápsula de conocimiento

Crea un perfil condensado y accionable:

```
## [Nombre] - [Cargo] en [Empresa]

### Datos rápidos
- Ubicación: [Ciudad, zona horaria]
- Antigüedad: [X años en la empresa, Y meses en el puesto]
- Trayectoria: [resumen de carrera en 1-2 frases]

### Foco del rol
[2-3 frases sobre de qué es responsable y por qué le miden]

### Actividad reciente
- [Evento o noticia reciente relevante] - [fuente y fecha]
- [Otro elemento relevante] - [fuente y fecha]

### Puntos de conexión
- [Contacto en común o contexto compartido]
- [Interés o trayectoria en común]

### Temas para abrir la conversación
1. [Tema concreto basado en sus intereses]
2. [Referencia a una noticia o actividad reciente]
3. [Pregunta sobre sus prioridades]

### Dolores probables
Según su rol y su sector (cruzado con context/icp/):
- [Reto probable 1]
- [Reto probable 2]
- [Reto probable 3]
```

## Fuentes de investigación

### Fuentes primarias
- Perfil y actividad de LinkedIn
- Web de la empresa (páginas "quiénes somos" y "equipo")
- Biografía profesional en congresos o publicaciones
- Web personal o blog

### Fuentes secundarias
- Artículos de prensa que mencionan al prospecto
- Notas de prensa de la empresa
- Publicaciones del sector
- Apariciones en podcasts o entrevistas

### Inteligencia social
- Presencia en X (Twitter)
- Publicaciones y comentarios en LinkedIn
- Artículos publicados o contenido de referencia
- Ponencias en congresos (SlideShare, YouTube)

Si tienes un conector de búsqueda web, de enriquecimiento de contactos o de CRM, úsalo para estas fuentes. Si no, pide al usuario que te pegue el perfil o los enlaces y trabaja con eso.

## Proceso de investigación

### Paso 1: perfil básico (5 minutos)
1. Encuentra el perfil de LinkedIn
2. Recoge la información básica (cargo, empresa, ubicación)
3. Anota antigüedad y trayectoria
4. Identifica la estructura de reporte

### Paso 2: a fondo (10 minutos)
1. Revisa la actividad en LinkedIn (publicaciones, comentarios, contenido compartido)
2. Busca menciones en prensa
3. Encuentra el contenido que haya publicado
4. Comprueba si hay contactos en común

### Paso 3: síntesis (5 minutos)
1. Identifica 2 o 3 puntos de conexión clave
2. Redacta los temas para abrir la conversación
3. Formula hipótesis sobre sus dolores probables
4. Monta la cápsula de conocimiento

## Pautas de personalización

### Qué hace que la investigación sirva

**Concreto antes que genérico:**
- Flojo: "Es VP de Ventas"
- Útil: "Ha pasado de un equipo de ventas de 5 a uno de 25 en 18 meses"

**Reciente antes que histórico:**
- Flojo: "Trabajó en Salesforce"
- Útil: "Acaba de publicar que cerró el trimestre al 150 % de su cuota"

**Relevante antes que curioso:**
- Flojo: "Estudió en Stanford"
- Útil: "En una publicación reciente contó que le cuesta incorporar a comerciales nuevos"

(Los ejemplos de arriba son ilustrativos. En la cápsula, cada dato así lleva su fuente.)

### Señales de alarma que conviene anotar

- Presencia online muy escasa (más difícil personalizar)
- Cambio de trabajo reciente (puede que aún no decida)
- Noticias negativas de la empresa (ve con cuidado)
- Mala experiencia previa con proveedores parecidos

## Formato de salida

Cuando investigues a un prospecto, entrega:

1. **Cápsula de conocimiento**: perfil condensado en el formato estándar
2. **Confianza de la investigación**: cómo de completa es la imagen (alta, media o baja) y por qué
3. **Mejor enfoque**: estrategia de contacto recomendada según lo investigado
4. **Ganchos de conversación**: de 3 a 5 temas concretos
5. **Preguntas pendientes**: lo que todavía necesitas averiguar

## Al terminar

- Guarda la cápsula en `outputs/ventas/MMAA-prospecto-<empresa>-<cargo>.md` (ej. `1126-prospecto-clinica-norte-directora-operaciones.md`). Si trabajas para un cliente, guárdala en `active-projects/<cliente>/outputs/ventas/`. Si ya existe una cápsula de esa persona, propón actualizarla en vez de crear otra.
- Evidencia: cada dato de la cápsula lleva su fuente (URL, publicación con fecha, transcripción o lo que te dijo el usuario). Los dolores probables y todo lo que deduzcas sin fuente van marcados `[INFERIDO]`. Si citas una llamada de `context/transcripciones/`, cita textual y con hablante.
- Datos personales: quédate en lo profesional y público. No guardes teléfonos ni emails personales, ni datos de su vida privada que no haya hecho públicos en un contexto profesional. Si un email profesional no es público, no lo deduzcas por patrones: déjalo como pendiente. Aplica `.claude/rules/pii-redaction.md` si el registro incluye datos de clientes finales.
- Siguiente paso: `/cold-call-scripts` para un guion de llamada con el gancho personalizado, `/multithread-outreach` si hay varias personas en la cuenta, o `/email-sequences` si el primer contacto va por email. Después de hablar con la persona, `/call-analysis` para analizar la llamada y actualizar la cápsula con lo aprendido, y `/follow-up-emails` para el seguimiento.
