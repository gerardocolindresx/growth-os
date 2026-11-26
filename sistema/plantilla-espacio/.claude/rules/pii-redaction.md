# Regla · datos personales (enmascarar antes de pasar al modelo, guardar o compartir)

Cuando trabajes con transcripciones de llamadas o reuniones (por ejemplo, con `/win-loss` o `/call-analysis`) o con cualquier registro que lleve datos personales de clientes finales, enmascara los identificadores antes de que los vea el modelo, antes de guardar el resultado y antes de compartirlo. Conserva la señal sobre la que se hace el análisis: roles, empresa y contexto del deal.

Si los datos no llevan información personal (investigación pública de empresas, tus documentos de estrategia), esta regla no aplica.

## Las tres puertas

1. Antes del modelo. Quita los identificadores antes de pegar una transcripción en una sesión. Para encontrar patrones de win-loss no hace falta el nombre del cliente final ni su número de cuenta; hacen falta las palabras, los roles y la forma del deal.
2. Antes de guardar. El archivo que se guarda lleva la versión enmascarada, nunca la original.
3. Antes de compartir. Lo que va a un documento, a Slack o a un email se enmascara primero. Lo que sale fuera se cachea y se indexa: un nombre que borres después puede seguir guardado en algún sitio.

## Qué se enmascara

| Dato | Se sustituye por |
|---|---|
| Nombres de clientes finales o consumidores | `[CLIENTE]`, `[CLIENTE-2]` (el mismo para la misma persona en todo el documento) |
| Emails | `[EMAIL]` |
| Teléfonos | `[TELEFONO]` |
| Números de cuenta, póliza o referencia | `[CUENTA]` |
| Tarjetas, IBAN | `[TARJETA]` |
| Direcciones y códigos postales | `[DIRECCION]` |

## Qué no se enmascara

Pasarse también es un error: si quitas la señal, el análisis no sirve. Se conserva el nombre y el rol de quien vende, la empresa del prospect (en B2B), los cargos, la fase del deal, los nombres de producto y de competidores, lo que se dijo palabra por palabra y las marcas de tiempo. Lo que se protege es la identidad de las personas, no el contexto.

## Cómo comprobarlo

Antes de procesar en bloque, pasa una búsqueda con expresiones regulares. Los nombres de persona necesitan además una revisión a mano:

```
email      :  [A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}
teléfono   :  (\+?\d[\d\s().-]{7,}\d)
tarjeta    :  \b(?:\d[ -]*?){13,16}\b
```

Si no puedes pasar la búsqueda sobre una transcripción larga, enmascara a mano antes de procesar. Nunca proceses el original con la idea de limpiarlo después.
