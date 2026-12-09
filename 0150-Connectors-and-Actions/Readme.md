# 0150 - Conectores y acciones de Power Automate

## Objetivo

Conocer los principales grupos de acciones y conectores disponibles en **Microsoft Power Automate**, comprender para qué sirven y qué información requieren para su configuración.

Este módulo funciona como una guía de referencia para identificar las acciones que podemos utilizar al construir automatizaciones.

Las acciones disponibles pueden variar según el entorno, las conexiones, los permisos y las licencias.

---

# 1. Control

Permite controlar la lógica, las decisiones y el orden de ejecución de un flujo.

- **Condición**
  - Evalúa una condición y ejecuta diferentes acciones según el resultado. Se configura indicando los valores que se comparan y el operador correspondiente.

- **Aplicar a cada uno**
  - Recorre los elementos de una colección y ejecuta acciones para cada uno. Se configura seleccionando una colección, normalmente obtenida de una acción anterior.

- **Cambiar**
  - Permite ejecutar diferentes acciones según el valor de una variable o propiedad. Se configura indicando el valor que se evalúa y los casos posibles.

- **Ámbito**
  - Agrupa varias acciones dentro de un bloque lógico. Se configura incorporando las acciones que deben ejecutarse dentro del grupo. Resulta útil para organizar procesos y manejar errores.

- **Hacer hasta**
  - Repite un conjunto de acciones hasta que se cumple una condición. Se configura indicando la condición de finalización y los límites de iteraciones o tiempo.

- **Terminar**
  - Finaliza la ejecución de un flujo. Permite indicar si la ejecución debe considerarse correcta, fallida o cancelada y, cuando corresponde, proporcionar un mensaje.

---

# 2. Operaciones de datos

Permite preparar, transformar y procesar información dentro de un flujo.

- **Redactar**
  - Genera un valor de salida a partir de texto, contenido dinámico o expresiones. Se configura indicando el contenido que se desea producir.

- **Filtrar matriz**
  - Selecciona elementos de una colección que cumplen una condición. Se configura indicando la colección de origen y los criterios de filtrado.

- **Seleccionar**
  - Transforma la estructura de los elementos de una colección. Se configura indicando la colección de origen y el mapeo de los campos de salida.

- **Crear tabla HTML**
  - Convierte una colección de registros en una tabla HTML. Se configura indicando la colección y seleccionando columnas automáticas o personalizadas.

- **Crear tabla CSV**
  - Convierte una colección de registros en contenido CSV. Se configura indicando la colección y las columnas que deben incluirse.

- **Analizar JSON**
  - Interpreta información JSON para utilizar sus propiedades como contenido dinámico. Se configura proporcionando el contenido JSON y un esquema que describe su estructura.

- **Unir**
  - Combina los elementos de una colección en una cadena de texto. Se configura indicando la colección y el separador que se utilizará.

---

# 3. Variables

Permite almacenar y modificar información durante la ejecución de un flujo.

- **Inicializar variable**
  - Crea una variable. Se configura indicando su nombre, tipo de dato y valor inicial.

- **Establecer variable**
  - Modifica el valor de una variable existente. Se configura seleccionando la variable y proporcionando el nuevo valor.

- **Incrementar variable**
  - Aumenta el valor de una variable numérica. Se configura seleccionando la variable y la cantidad que se sumará.

- **Disminuir variable**
  - Reduce el valor de una variable numérica. Se configura seleccionando la variable y la cantidad que se restará.

- **Anexar a variable de cadena**
  - Agrega texto al contenido de una variable. Se configura seleccionando la variable y el texto que se incorporará.

- **Anexar a variable de matriz**
  - Agrega un elemento a una colección almacenada en una variable. Se configura seleccionando la variable y el elemento que se añadirá.

---

# 4. Programación

Permite introducir esperas y controlar la ejecución temporal de un flujo.

- **Retrasar**
  - Detiene temporalmente la ejecución durante un intervalo determinado. Se configura indicando una cantidad y una unidad de tiempo.

- **Retrasar hasta**
  - Suspende la ejecución hasta una fecha y hora específicas. Se configura indicando el momento hasta el cual debe esperar.

- **Recurrencia**
  - Desencadenador que inicia automáticamente un flujo según una programación. Se configura indicando frecuencia, intervalo y, cuando corresponda, días, horarios y zona horaria.

---

# 5. Office 365 Outlook

Permite automatizar operaciones relacionadas con el correo electrónico y el calendario.

- **Enviar un correo electrónico (V2)**
  - Envía un correo electrónico. Se configura indicando destinatarios, asunto y cuerpo del mensaje. Puede incluir contenido dinámico y archivos adjuntos.

- **Obtener correos electrónicos (V3)**
  - Recupera mensajes de una carpeta de correo. Permite configurar la carpeta, la cantidad de mensajes y criterios de búsqueda o filtrado.

- **Obtener correo electrónico (V2)**
  - Recupera un mensaje específico. Se configura proporcionando el identificador del correo.

- **Responder a un correo electrónico (V3)**
  - Responde un mensaje existente. Se configura indicando el identificador del correo y el contenido de la respuesta.

- **Reenviar un correo electrónico (V2)**
  - Reenvía un mensaje a otros destinatarios. Se configura indicando el identificador del correo y las direcciones de destino.

- **Crear evento (V4)**
  - Crea un evento en Outlook Calendar. Se configura indicando calendario, asunto, fecha y hora de inicio, fecha y hora de finalización y zona horaria.

- **Actualizar evento (V4)**
  - Modifica un evento existente. Se configura indicando el calendario, el identificador del evento y los campos que se desean actualizar.

- **Eliminar evento (V2)**
  - Elimina un evento del calendario. Se configura indicando el calendario y el identificador del evento.

### Desencadenadores relevantes

- **Cuando llega un nuevo correo electrónico (V3)**
  - Inicia un flujo al recibir un mensaje. Permite configurar la carpeta y diferentes criterios de filtrado.

- **Cuando se agrega, actualiza o elimina un evento**
  - Inicia un flujo ante cambios en el calendario. Se configura indicando el calendario y el tipo de cambio que se desea detectar.

---

# 6. SharePoint

Permite automatizar procesos relacionados con listas, documentos y bibliotecas de SharePoint.

- **Obtener elementos**
  - Recupera registros de una lista. Se configura indicando el sitio, la lista y, opcionalmente, filtros y criterios de ordenamiento.

- **Obtener elemento**
  - Recupera un registro específico. Se configura indicando el sitio, la lista y el identificador del elemento.

- **Crear elemento**
  - Inserta un nuevo registro en una lista. Se configura indicando el sitio, la lista y los valores de las columnas.

- **Actualizar elemento**
  - Modifica un registro existente. Se configura indicando el sitio, la lista, el identificador y los campos que se actualizarán.

- **Eliminar elemento**
  - Elimina un registro. Se configura indicando el sitio, la lista y el identificador del elemento.

- **Obtener archivos (solo propiedades)**
  - Recupera información de los archivos de una biblioteca. Se configura indicando el sitio, la biblioteca y los filtros necesarios.

- **Obtener contenido del archivo**
  - Recupera el contenido de un archivo. Se configura indicando el sitio y el identificador del archivo.

- **Crear archivo**
  - Crea un archivo en una biblioteca. Se configura indicando el sitio, la carpeta, el nombre y el contenido.

- **Copiar archivo**
  - Copia un archivo a otra ubicación. Se configura indicando el archivo de origen y la ubicación de destino.

- **Mover archivo**
  - Traslada un archivo a otra carpeta o biblioteca. Se configura indicando el archivo de origen y la ubicación de destino.

### Desencadenadores relevantes

- **Cuando se crea un elemento**
  - Inicia un flujo cuando se agrega un registro a una lista.

- **Cuando se crea o modifica un elemento**
  - Inicia un flujo cuando se agrega o actualiza un registro.

- **Cuando se crea un archivo (solo propiedades)**
  - Inicia un flujo cuando se incorpora un archivo a una biblioteca.

- **Cuando se crea o modifica un archivo (solo propiedades)**
  - Inicia un flujo cuando se agrega o actualiza un archivo.

---

# 7. OneDrive para la Empresa

Permite trabajar con archivos y carpetas almacenados en OneDrive.

- **Crear archivo**
  - Crea un archivo. Se configura indicando la carpeta, el nombre y el contenido.

- **Obtener contenido del archivo**
  - Recupera el contenido de un archivo. Se configura indicando el archivo que se desea leer.

- **Copiar archivo**
  - Copia un archivo a otra ubicación. Se configura indicando el archivo de origen y el destino.

- **Mover o cambiar nombre de archivo**
  - Traslada o cambia el nombre de un archivo. Se configura indicando el archivo y su nueva ubicación o nombre.

- **Eliminar archivo**
  - Elimina un archivo. Se configura indicando el archivo correspondiente.

- **Enumerar archivos de una carpeta**
  - Recupera los archivos de una carpeta. Se configura indicando la ubicación que se desea consultar.

- **Crear carpeta**
  - Crea una nueva carpeta. Se configura indicando la ubicación y el nombre.

---

# 8. Excel Online (Business)

Permite consultar y modificar información almacenada en tablas de Excel.

- **Enumerar las filas de una tabla**
  - Recupera registros de una tabla de Excel. Se configura indicando ubicación, biblioteca, archivo y tabla. Permite utilizar filtros y otros parámetros avanzados.

- **Obtener una fila**
  - Recupera un registro específico. Se configura indicando el archivo, la tabla, una columna clave y el valor que identifica la fila.

- **Agregar una fila a una tabla**
  - Inserta un registro en una tabla de Excel. Se configura indicando el archivo, la tabla y los valores de las columnas.

- **Actualizar una fila**
  - Modifica un registro existente. Se configura indicando el archivo, la tabla, una columna clave, el valor identificador y los campos que se actualizarán.

- **Eliminar una fila**
  - Elimina un registro. Se configura indicando el archivo, la tabla y la clave que identifica la fila.

- **Crear tabla**
  - Crea una tabla dentro de un libro de Excel. Se configura indicando el archivo, el rango de celdas y el nombre de la tabla.

- **Ejecutar script**
  - Ejecuta un Office Script sobre un libro de Excel. Se configura indicando el archivo, el script y los parámetros que requiera.

**Importante:** Las acciones que trabajan con filas requieren datos organizados como tablas de Excel.

---

# 9. Microsoft Teams

Permite automatizar comunicaciones y procesos colaborativos.

- **Publicar un mensaje en un chat o canal**
  - Envía un mensaje a Teams. Se configura indicando si publica como usuario o bot, el destino y el contenido del mensaje.

- **Publicar un mensaje para mí mismo**
  - Envía un mensaje al propio usuario mediante las capacidades de Teams disponibles en el entorno. Se configura indicando el contenido del mensaje.

- **Obtener detalles de un mensaje**
  - Recupera información de un mensaje existente. Se configura indicando el chat o canal y el identificador del mensaje.

- **Publicar una tarjeta adaptable en un chat o canal**
  - Envía una tarjeta con información estructurada. Se configura indicando el destino y el contenido JSON de la tarjeta.

- **Publicar una tarjeta adaptable y esperar una respuesta**
  - Publica una tarjeta interactiva y espera la respuesta del usuario. Se configura indicando el destino, el contenido de la tarjeta y los parámetros correspondientes.

- **Crear un chat**
  - Crea una conversación. Se configura indicando los participantes.

- **Enumerar chats**
  - Recupera conversaciones disponibles para el usuario según los permisos de la conexión.

- **Crear una reunión de Teams**
  - Programa una reunión. Se configura indicando asunto, participantes, fecha y hora.

**Importante:** Algunas acciones dependen de las políticas de Teams y de que la aplicación Workflows esté habilitada.

---

# 10. Aprobaciones

Permite incorporar decisiones humanas dentro de procesos automatizados.

- **Iniciar y esperar una aprobación**
  - Crea una solicitud de aprobación y espera una respuesta. Se configura indicando tipo de aprobación, título, aprobadores y detalles.

- **Crear una aprobación**
  - Genera una solicitud sin esperar inmediatamente el resultado. Se configura indicando tipo, título, destinatarios y detalles.

- **Esperar una aprobación**
  - Espera la respuesta de una aprobación previamente creada. Se configura utilizando el identificador de la aprobación.

- **Cancelar una aprobación**
  - Cancela una solicitud de aprobación existente. Se configura indicando el identificador correspondiente.

---

# 11. Microsoft Dataverse

Permite consultar y modificar información almacenada en tablas de Dataverse.

- **Enumerar filas**
  - Recupera registros de una tabla. Se configura indicando la tabla y, opcionalmente, filtros OData, columnas seleccionadas y criterios de ordenamiento.

- **Obtener una fila por identificador**
  - Recupera un registro específico. Se configura indicando la tabla y el identificador único del registro.

- **Agregar una nueva fila**
  - Inserta un registro. Se configura indicando la tabla y los valores de las columnas obligatorias y opcionales.

- **Actualizar una fila**
  - Modifica un registro existente. Se configura indicando la tabla, el identificador y los valores que se actualizarán.

- **Eliminar una fila**
  - Elimina un registro. Se configura indicando la tabla y el identificador correspondiente.

- **Realizar una acción enlazada**
  - Ejecuta una acción de Dataverse asociada a un registro. Se configura indicando la acción, el registro y los parámetros requeridos.

- **Realizar una acción no enlazada**
  - Ejecuta una acción de Dataverse que no está asociada a un registro específico. Se configura seleccionando la acción y sus parámetros.

### Desencadenador relevante

- **Cuando se agrega, modifica o elimina una fila**
  - Inicia un flujo cuando cambia información de una tabla. Se configura indicando tipo de cambio, tabla y ámbito.

---

# 12. Microsoft Planner

Permite automatizar la creación y administración de tareas.

- **Crear una tarea**
  - Crea una tarea en Planner. Se configura indicando grupo, plan, título y, opcionalmente, depósito, fechas y asignaciones.

- **Enumerar tareas**
  - Recupera las tareas de un plan. Se configura indicando el plan correspondiente.

- **Obtener una tarea**
  - Recupera información de una tarea. Se configura indicando su identificador.

- **Actualizar una tarea**
  - Modifica las propiedades de una tarea. Se configura indicando su identificador y los campos que se actualizarán.

- **Actualizar detalles de una tarea**
  - Modifica información adicional, como descripción y otros detalles. Se configura indicando la tarea y los valores correspondientes.

- **Eliminar una tarea**
  - Elimina una tarea existente. Se configura indicando su identificador.

**Importante:** Verificar que el plan sea compatible con el conector y que el usuario tenga permisos de acceso.

---

# 13. Power BI

Permite integrar procesos automatizados con modelos semánticos e informes de Power BI.

- **Actualizar un conjunto de datos**
  - Solicita la actualización de un modelo semántico. Se configura indicando el área de trabajo y el modelo correspondiente.

- **Ejecutar una consulta en un conjunto de datos**
  - Ejecuta una consulta DAX. Se configura indicando el área de trabajo, el modelo semántico y la consulta.

- **Exportar a archivo para informes de Power BI**
  - Genera una exportación de un informe. Se configura indicando el área de trabajo, el informe, el formato y los parámetros admitidos.

- **Agregar filas a un conjunto de datos**
  - Agrega registros a un conjunto de datos compatible. Se configura indicando el área de trabajo, el conjunto de datos, la tabla y los registros.

**Importante:** Algunas acciones requieren licencias, capacidades o permisos adicionales. No todas las operaciones están disponibles para todos los modelos e informes.

---

# 14. Power Apps

Permite ejecutar flujos desde aplicaciones desarrolladas en Power Apps.

### Desencadenador principal

- **Power Apps (V2)**
  - Inicia un flujo desde una aplicación. Se configura agregando las entradas que recibirá el flujo y vinculándolo con la aplicación.

### Acción relacionada

- **Responder a Power Apps o flujo**
  - Devuelve información a la aplicación o flujo que inició la ejecución. Se configura definiendo los valores de salida que se desean devolver.

---

# 15. Office 365 Users

Permite consultar información de los usuarios de Microsoft 365.

- **Obtener mi perfil (V2)**
  - Recupera información del usuario conectado, como nombre, correo y otros datos disponibles en el directorio.

- **Obtener perfil de usuario (V2)**
  - Recupera información de otro usuario. Se configura indicando su identificador o nombre principal de usuario.

- **Obtener responsable (V2)**
  - Recupera información del responsable de un usuario. Se configura indicando el usuario que se desea consultar.

- **Buscar usuarios (V2)**
  - Busca usuarios del directorio. Se configura indicando un texto de búsqueda y los parámetros disponibles.

- **Obtener subordinados directos (V2)**
  - Recupera los usuarios que reportan directamente a una persona. Se configura indicando el identificador del usuario.

**Importante:** La información depende de los datos registrados en Microsoft Entra ID.

---

# 16. Microsoft Forms

Permite automatizar procesos a partir de formularios.

- **Obtener detalles de la respuesta**
  - Recupera las respuestas enviadas a un formulario. Se configura indicando el formulario y el identificador de la respuesta.

### Desencadenador principal

- **Cuando se envía una nueva respuesta**
  - Inicia un flujo cuando alguien completa un formulario. Se configura seleccionando el formulario que se desea supervisar.

---

# 17. Microsoft To Do

Permite automatizar tareas personales.

- **Crear una tarea**
  - Crea una tarea en una lista. Se configura indicando la lista, el título y los campos opcionales.

- **Obtener una tarea**
  - Recupera una tarea específica. Se configura indicando la lista y el identificador.

- **Enumerar tareas**
  - Recupera las tareas de una lista. Se configura seleccionando la lista correspondiente.

- **Actualizar una tarea**
  - Modifica una tarea existente. Se configura indicando la lista, el identificador y los valores que se actualizarán.

- **Eliminar una tarea**
  - Elimina una tarea. Se configura indicando la lista y el identificador.

---

# 18. SQL Server

Permite trabajar con bases de datos SQL Server y Azure SQL Database.

- **Obtener filas (V2)**
  - Consulta registros de una tabla SQL. Se configura indicando servidor, base de datos, tabla y filtros opcionales.

- **Obtener fila (V2)**
  - Recupera un registro específico. Se configura indicando servidor, base de datos, tabla y clave del registro.

- **Insertar fila (V2)**
  - Inserta un registro. Se configura indicando servidor, base de datos, tabla y valores de las columnas.

- **Actualizar fila (V2)**
  - Modifica un registro existente. Se configura indicando servidor, base de datos, tabla, identificador y campos que se actualizarán.

- **Eliminar fila (V2)**
  - Elimina un registro. Se configura indicando servidor, base de datos, tabla y clave correspondiente.

- **Ejecutar procedimiento almacenado (V2)**
  - Ejecuta un procedimiento almacenado. Se configura indicando servidor, base de datos, procedimiento y parámetros requeridos.

**Licenciamiento:** Conector Premium.

---

# 19. HTTP

Permite comunicarse directamente con servicios que exponen APIs HTTP.

- **HTTP**
  - Realiza una solicitud a un servicio externo. Se configura indicando método, URL, encabezados, autenticación y cuerpo cuando corresponda.

- **HTTP con Microsoft Entra ID**
  - Permite realizar solicitudes autenticadas a servicios compatibles con Microsoft Entra ID. Requiere configurar la conexión y los parámetros de la solicitud.

**Licenciamiento:** Estas capacidades HTTP generales requieren licenciamiento Premium.

---

# 20. AI Builder

Permite incorporar inteligencia artificial en procesos automatizados.

- **Ejecutar una solicitud**
  - Ejecuta un prompt de IA generativa. Se configura seleccionando un prompt y proporcionando las entradas que necesita.

- **Procesar documentos**
  - Extrae información de documentos mediante un modelo compatible. Se configura seleccionando el modelo y proporcionando el documento.

- **Clasificar texto**
  - Clasifica contenido mediante un modelo adecuado. Se configura indicando el texto y el modelo que realizará la clasificación.

- **Extraer entidades**
  - Identifica información relevante dentro de un texto. Se configura proporcionando el contenido y seleccionando la capacidad o modelo correspondiente.

- **Analizar imágenes**
  - Procesa información visual mediante modelos compatibles. Se configura proporcionando la imagen y los parámetros requeridos.

**Importante:** Los nombres y las acciones disponibles dependen del modelo y de las capacidades habilitadas.

AI Builder puede requerir créditos, capacidad de ejecución y licenciamiento adicional.

---

# 21. MSN El Tiempo

Permite consultar información meteorológica.

- **Obtener el tiempo actual**
  - Recupera las condiciones meteorológicas actuales. Se configura indicando la ubicación y las unidades de medida.

- **Obtener la previsión para hoy**
  - Recupera el pronóstico meteorológico del día. Se configura indicando ubicación y unidades.

- **Obtener la previsión para mañana**
  - Recupera el pronóstico del día siguiente. Se configura indicando ubicación y unidades.

**Ejemplo:** consultar el tiempo actual y enviar un resumen a Microsoft Teams.

---

# 22. Azure Blob Storage

Permite almacenar y administrar archivos y objetos en Azure Storage.

- **Crear blob**
  - Carga contenido en un contenedor. Se configura indicando la conexión, el contenedor, el nombre y el contenido.

- **Obtener contenido de blob**
  - Recupera el contenido de un objeto. Se configura indicando el contenedor y el identificador del blob.

- **Enumerar blobs**
  - Recupera objetos almacenados en un contenedor. Se configura indicando la ubicación y los parámetros de consulta.

- **Eliminar blob**
  - Elimina un objeto almacenado. Se configura indicando el contenedor y el blob correspondiente.

**Consideración:** Requiere acceso a una cuenta de Azure Storage y permisos sobre los recursos.

---

# 23. Azure DevOps

Permite automatizar procesos relacionados con el desarrollo de software.

- **Crear un elemento de trabajo**
  - Crea un work item. Se configura indicando organización, proyecto, tipo de elemento y campos requeridos.

- **Obtener un elemento de trabajo**
  - Recupera información de un work item. Se configura indicando organización, proyecto e identificador.

- **Actualizar un elemento de trabajo**
  - Modifica un work item. Se configura indicando el identificador y los campos que se actualizarán.

- **Consultar elementos de trabajo**
  - Recupera work items mediante una consulta. Se configura indicando organización, proyecto y criterios de búsqueda.

---

# 24. GitHub

Permite integrar Power Automate con repositorios y actividades de desarrollo.

- **Crear una incidencia**
  - Crea un issue en un repositorio. Se configura indicando propietario, repositorio, título y descripción.

- **Obtener una incidencia**
  - Recupera información de un issue. Se configura indicando repositorio e identificador.

- **Actualizar una incidencia**
  - Modifica un issue existente. Se configura indicando repositorio, identificador y campos que se actualizarán.

- **Crear un comentario en una incidencia**
  - Agrega un comentario a un issue. Se configura indicando repositorio, identificador y texto.

---

# 25. RSS

Permite automatizar procesos a partir de fuentes RSS.

- **Enumerar elementos de una fuente**
  - Recupera publicaciones de una fuente RSS. Se configura indicando la URL de la fuente.

### Desencadenador principal

- **Cuando se publica un elemento en una fuente**
  - Inicia un flujo cuando aparece una nueva publicación. Se configura indicando la URL RSS.

**Ejemplo:** enviar a Teams las novedades publicadas en una fuente de información.

---

# 26. Otros conectores relevantes

Además de los anteriores, conviene conocer la existencia de conectores para:

- **Salesforce**
  - Integración con registros y procesos de CRM.

- **Dynamics 365**
  - Automatización de procesos de negocio mediante sus servicios y tablas.

- **SAP**
  - Integración con procesos y datos de sistemas ERP.

- **ServiceNow**
  - Automatización de incidentes y solicitudes de servicio.

- **Azure Service Bus**
  - Integración de sistemas mediante colas y mensajes.

- **Azure Key Vault**
  - Acceso controlado a secretos y credenciales.

- **SFTP**
  - Transferencia automatizada de archivos mediante un servidor SFTP.

- **Microsoft Entra ID**
  - Automatización de determinadas operaciones relacionadas con usuarios y grupos.

La disponibilidad y los requisitos de licencia deben verificarse para cada conector.

---

# 27. Acciones favoritas

Power Automate permite marcar acciones frecuentes como favoritas mediante el ícono de estrella.

Esto facilita encontrarlas durante el diseño de flujos.

Algunas acciones útiles para marcar como favoritas son:

- Condición.
- Aplicar a cada uno.
- Redactar.
- Filtrar matriz.
- Enviar un correo electrónico (V2).
- Enumerar las filas de una tabla.
- Crear elemento.
- Publicar un mensaje en un chat o canal.

Los favoritos no modifican los permisos ni las licencias.

---

# 28. Consideraciones de licenciamiento

No todas las acciones y conectores están disponibles con las mismas licencias.

- **Conectores estándar**
  - Incluyen numerosas integraciones habituales de Microsoft 365, como Outlook, SharePoint, Excel Online (Business), Teams y Planner.

- **Conectores Premium**
  - Incluyen capacidades como SQL Server, HTTP y conectores personalizados.

- **Capacidades de inteligencia artificial**
  - Pueden requerir capacidad adicional, créditos de IA o licencias específicas.

- **Conexiones y permisos**
  - Aunque un conector esté disponible, el usuario necesita permisos sobre el servicio y los recursos correspondientes.

---

# Recursos oficiales

- https://learn.microsoft.com/en-us/connectors/connector-reference/connector-reference-powerautomate-connectors
- [Operaciones de datos](https://learn.microsoft.com/en-us/power-automate/data-operations)
- [Conector Excel Online (Business)](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/)
- [Conector Microsoft Teams](https://learn.microsoft.com/en-us/connectors/teams/)
- [Conector SQL Server](https://learn.microsoft.com/en-us/connectors/sql/)
- [Conector MSN El Tiempo](https://learn.microsoft.com/en-us/connectors/msnweather/)
- [Licenciamiento de Power Automate](https://learn.microsoft.com/es-es/power-platform/admin/power-automate-licensing/types)

---

## Conclusión

Power Automate dispone de numerosos grupos de acciones y conectores que permiten integrar aplicaciones, servicios y procesos empresariales.

Conocer sus capacidades facilita seleccionar las herramientas adecuadas para cada automatización.

**Concepto clave:** No es necesario memorizar todas las acciones, sino comprender qué permite hacer cada grupo, qué información necesita y cómo combinarlo con otros servicios.
