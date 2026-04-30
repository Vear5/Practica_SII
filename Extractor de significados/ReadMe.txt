Extractor de significados en texto

Básicamente el programa fue hecho para extraer ya sea resúmenes o clasificaciones en una gran cantidad de filas de una columna específica, lo que se extrae de esta columna depende del usuario y sus necesidades.

Requisitos:

Para utilizar el programa se necesita conexión a internet obligatoriamente, ya que las extracciones se realizan a través de la API de Ollama en línea. El ejecutable (.exe) está diseñado para correr en Windows. No requiere instalar Python, librerías ni ningún programa adicional: basta con tener el archivo .exe para usarlo.

Aviso de seguridad de Windows:

Si Windows muestra una advertencia de seguridad al abrir el ejecutable, haz clic en "Más información" y luego en "Ejecutar de todas formas". Esto ocurre porque el ejecutable no tiene firma digital, pero el programa es completamente seguro.

API KEY:

Esta es de suma importancia porque es básicamente la llave que se le da al programa para utilizar el LLM, sin esta llave el programa no servirá y se dará un error de que falta la api key o que no sirve una api key errónea, esta se consigue en el sitio web de ollama (https://ollama.com) en este se deberá ingresar sesión o registrarse para conseguir una api key gratuita en la parte de ajustes.

El programa guarda automáticamente la API key entre sesiones, por lo que no será necesario ingresarla cada vez que se abra el programa. Esta se almacena en un archivo llamado .clasificador_config.json en la carpeta personal del usuario (por ejemplo sería C:\Users\TuNombre\.clasificador_config.json). Si se quiere cambiar la api key, simplemente se escribe la nueva en el campo y se inicia una extracción, el programa la guardará automáticamente.

El campo de la API key muestra el texto oculto con puntos por defecto. Si se quiere verificar lo que se escribió, se puede marcar el checkbox "Mostrar" que aparece a la derecha del campo para alternar entre texto oculto y visible.

Archivo que se usará:

Este archivo tiene que ser una tabla con datos en una columna de la que se quiera extraer algún significado, básicamente el programa admite las siguientes extensiones del archivo: .csv, .tsv, .txt, .xlsx, .xls, .xlsm, .xlsb, .odf, .ods, .odt

Prompt y cómo usarlo:

El programa viene con un prompt predeterminado orientado a clasificar activos fijos en categorías específicas (departamento, vehículo, terreno, etc.). Este prompt puede modificarse libremente para adaptarse a cualquier otra tarea de procesamiento de texto: resúmenes, extracción de datos, etiquetado, entre otros.

Por ejemplo si el usuario quiere sacar clasificaciones específicas de una columna, en el prompt del programa se deben entregar las clasificaciones que se quieren utilizar como una regla para que el LLM clasifique específicamente los datos en alguna de esas categorías.

Hay que tener en cuenta que el programa viene por defecto con las siguientes reglas, las cuales están hardcodeadas para que no se puedan cambiar, básicamente estas reglas de los prompt tienen que estar sí o sí o el código dejará de funcionar debidamente:

Reglas hardcodeadas:

PROMPT_OBLIGATORIO = """Reglas obligatorias
-. Si es ambigua, vacía o no encaja, responde 'otro'.
-. Debes responder EXACTAMENTE la misma cantidad de líneas que descripciones recibiste.
-. Respeta las tildes y caracteres especiales exactamente como están escritas.

Prohibido en la respuesta: Explicaciones, puntuación extra, comillas, mayúsculas.

Formato obligatorio:
1: [Respuesta 1]
2: [Respuesta 2]
3: [Respuesta 3]
"""

Este prompt se usará sí o sí en cada extracción, así que se tiene que tener en cuenta si es que se busca extraer un dato con palabras específicas es que la categoría "otro" debe ser usada para datos que no se pueda extraer.

También se informa que cualquier fila vacía o con valores inválidos (NaN, vacíos, puntos solos) no pasará por el LLM y no será clasificada o resumida y se dejará vacía en la columna de respuestas del LLM.

El programa también guarda automáticamente el prompt entre sesiones, por lo que si se modifica el prompt y se cierra el programa, la próxima vez que se abra estará el prompt modificado. Si se quiere volver al prompt original se puede usar el botón '↺ Restaurar' que aparece junto al área del prompt.

Boton de iniciar extraccion y detener:

Para comenzar a realizar la extracción es básicamente apretar el botón de iniciar extracción, luego de esto se iniciará la extracción de significado, esta se puede detener en cualquier momento pero puede demorar en detenerse dependiendo de cuánto tarde en terminar la llamada a la API que ya estaba en curso al momento de presionar el botón 'Detener'.

Barra de progreso:

La barra de progreso es determinista y avanza por lotes completos. Esto significa que no se mueve de forma continua sino que da saltos cada vez que se termina de procesar un lote. El número de saltos depende del total de lotes que tenga el archivo. Esto es normal y esperado.

Se puede observar también que se iniciará un contador que informa cuánto se demorará aproximadamente el extractor, esto se hace sacando el promedio de cuánto se demora en extraer la información de un lote de datos y comparar este promedio a cuántos lotes faltan.

Log:

Básicamente en este se muestra lo que sucede en el código, ya sea cuáles archivos se extraerán, cuál fue la extracción que se tuvo de un dato, cuáles son los datos únicos que se extraerá información, los errores que se pudieran producir, la finalización de la extracción, etc.

Cómo funciona el código de extracción:

En el código los datos son normalizados (se eliminan espacios sobrantes, valores vacíos, NaN y caracteres sin sentido como puntos solos) y se crea una librería de cada dato único, esto para que cuando se saque la información requerida de un dato específico, se vuelva a usar para cada dato igual a este y así no poner datos repetidos en el LLM. Los valores se envían al LLM tal como están en el archivo original (sin convertirlos a minúsculas); es la respuesta del modelo la que sí se lleva a minúsculas al momento de parsearla.

Luego estos datos únicos son separados en lotes, cada lote puede contener 300 datos distintos entre sí, esto se hace porque el LLM no tiene la capacidad de extraer una mayor cantidad de datos de forma correcta, debido a que si se extrajera por ejemplo 500, al ser demasiados datos y descripciones distintas entre sí el código empezaría a dar como respuesta que todos los datos son 'otro' debido a que no puede comprender los datos recibidos.

Teniendo en cuenta por qué estos lotes tienen esta cantidad, luego de separarlos entre sí, estos lotes entran a un hilo de 3 (básicamente los hilos son procesos dentro de un código que se hacen a la misma vez que otros hilos, para que en alguna parte del código se vuelvan a juntar los resultados de los hilos en una sola parte) para procesarse en la api de OLLMA en donde se usara el modelo ia de GPT-oss:120b, por las observaciones que he hecho la api en su forma gratuita solamente recibe 2 request al mismo tiempo y la siguientes request entran en una fila dentro de la api, por lo que este sería su flujo:

Primero entra un hilo en la api y se empieza a procesar, luego entra el siguiente y empieza a procesar en la api también, llega el tercero y entra en una fila para entrar al procesamiento de la api, una vez terminado el primer hilo el proceso en la api este vuelve a buscar otro lote, el cual sería el cuarto y se pondría en la fila no pasa a procesarce inmediatamente debido que al mismo tiempo el tercer hilo entraría en la api para procesarse, y así seguiría repitiéndose este ciclo hasta que se acaben los lotes.

Sistema de reintentos:

Si el LLM devuelve 'otro' para todos los datos del lote (lo que indica que no pudo comprenderlos), el lote se reintenta hasta 3 veces antes de marcarse como fallido. Esto se puede ver en el log cuando aparece el aviso de reintento.

Estos hilos que vuelven de la api de Ollama vienen con la misma cantidad de datos que se le entregaron, por lo tanto se recogen estos datos y a través de la posición que están se le asigna como significado de la posición de los datos que se entregaron a la api, creando las definiciones que debería tener la librería para cada dato único y a través de esta librería, se compararían los datos sin modificar de la columna original y se le asignaría a una nueva columna llamada respuesta_LLM los significados en la librería.

Esta tabla con su nueva columna será llamada igual que la original, pero se le agrega '_extraccion' al final y se crea como un xlsx si es que era algún otro tipo de extensión, además cuando todo esté terminado, se mostrará un mensaje que la extracción ha finalizado y la ruta donde se guardó el archivo. El archivo generado siempre se guardará en la misma carpeta donde se encuentra el archivo original que se seleccionó.

Caso de detener:

Si es que el programa se detiene por el usuario el programa guardará toda la extracción ya completada en un archivo del mismo nombre pero que termina en _extraccion_ok.xlsx y todas las que faltaron después de que se detuviera en un archivo también llamado del mismo nombre pero que termina en _pendientes.xlsx, esto se hace para no perder el progreso ya hecho y utilizar el archivo de pendientes si es que se quiere más tarde.
El archivo _pendientes.xlsx puede contener dos tipos de filas: las marcadas como PENDIENTE (lotes que fueron cancelados antes de siquiera enviarse al LLM) y las marcadas como FALLIDO (lotes que se enviaron al LLM pero agotaron los 3 reintentos sin obtener un resultado válido).

Casos de error:

Si es que ocurre algún error al empezar a extraer información en la columna se mostrará un mensaje de error, los cuales pueden ser errores de la api, errores al introducir la columna equivocada, etc y se guardará toda la extracción ya completada en un archivo del mismo nombre pero que termina en _extraccion_ok.xlsx y todas las que faltaron después de este error en un archivo también llamado del mismo nombre pero que termina en _pendientes.xlsx.

El archivo _pendientes.xlsx puede contener dos tipos de filas: las marcadas como FALLIDO (el lote que provocó el error, tras agotar los 3 reintentos) y las marcadas como PENDIENTE (los lotes que no alcanzaron a procesarse después del error).

Otros errores que podrían aparecer serían los cuales les falta un campo para realizar la extracción, ya sea la api key o el archivo del que se debe extraer información.

Privacidad:

El ejecutable corre directamente en el computador del usuario, pero el texto de la columna del archivo SÍ se envía a la API de Ollama en la nube para ser procesado. Se recomienda revisar las políticas de privacidad de Ollama si se manejan datos sensibles o confidenciales.

Importante:

-.Si el archivo que se quiere procesar está abierto en Excel al mismo tiempo, el programa no podrá cargarlo. Ciérralo antes de seleccionarlo. Tampoco funcionará si el archivo está protegido con contraseña; en ese caso hay que quitarla antes de cargarlo.

-.El archivo original no se borrará, pero si existen archivos que tengan el mismo nombre que el original, pero que terminan con el siguiente texto: _extraccion.xlsx, _extraccion_ok.xlsx o _pendientes.xlsx tienen el riesgo de ser borrados.

Ejemplos de archivos:
Original.xlsx                 ------------> Completamente a salvo
Original_extraccion.xlsx     ------------> Riesgo de ser borrado
Original_extraccion_ok.xlsx  ------------> Riesgo de ser borrado
Original_pendientes.xlsx      ------------> Riesgo de ser borrado

-.Otro aviso importante es que sucede cuando se cierra el programa mientras está extrayendo datos (ya sea usando el botón X de la ventana o cualquier otro método de cierre), el programa hará lo mismo que cuando se detiene con el botón 'Detener': parará todos los lotes que se iban a extraer y se pondrán como pendientes y los datos que ya fueron extraidos serán guardados, pero al estar haciendo este proceso, no se podrá abrir el programa inmediatamente debido a que sigue corriendo pero no se puede visualizar, una vez haya finalizado este guardado, el cual puede demorar dependiendo de cuánto tarde en terminar la llamada a la API que ya estaba en curso, se podrá abrir el programa sin problemas y visualizar estos archivos guardados por el programa anterior.