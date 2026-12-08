# Power Automate: integración de múltiples orígenes de datos

Power Automate permite automatizar procesos que involucran aplicaciones y datos distribuidos entre distintos servicios. Su ecosistema de **conectores** facilita la integración de sistemas sin necesidad de implementar directamente cada API.

## 1. Conectores, desencadenadores y acciones

Un **conector** es una interfaz que permite a Power Automate comunicarse con un servicio, generalmente a través de su API. Los conectores ofrecen:

- **Desencadenadores (triggers):** eventos que inician un flujo, como la creación o modificación de un registro.
- **Acciones (actions):** operaciones que ejecuta el flujo, como consultar, crear o actualizar datos.
- **Conexiones:** configuraciones de autenticación y acceso al servicio correspondiente.
- **Contenido dinámico:** valores producidos por un desencadenador o una acción que pueden utilizarse en pasos posteriores.

Entre los servicios integrables se encuentran Microsoft Dataverse, SharePoint, Microsoft Lists, SQL Server, Azure SQL Database y Microsoft Planner, además de numerosos servicios externos.

## 2. Automatización basada en eventos con Dataverse

**Microsoft Dataverse** es una plataforma de datos de Power Platform que organiza la información en tablas, filas y columnas. Power Automate puede reaccionar a cambios en sus registros y coordinar acciones dentro de Dataverse o en otros servicios.

Por ejemplo, la creación de una cuenta puede originar una tarea en Dataverse y, posteriormente, esa tarea puede generar otra en Planner. Este patrón permite conectar procesos de negocio entre aplicaciones.

Aspectos importantes:

- Los desencadenadores pueden responder a registros **agregados, modificados o eliminados**, según su configuración.
- El **ámbito (scope)** determina qué cambios se consideran, por ejemplo, los de toda la organización o los de una unidad de negocio.
- Determinados escenarios requieren que el **seguimiento de cambios (change tracking)** esté habilitado en la tabla.
- Los valores de una acción deben ser compatibles con los **tipos de datos** de las columnas de destino: texto, números, fechas o referencias a otros registros.

### Ejecución y consistencia temporal

Un flujo desencadenado por un cambio no necesariamente se ejecuta de inmediato. Puede existir una demora entre el evento y su procesamiento. Si un registro cambia varias veces antes de que se ejecute el flujo, este puede trabajar con su estado más reciente, en lugar de procesar cada versión intermedia.

Por eso, las automatizaciones basadas en eventos deben diseñarse teniendo en cuenta la **latencia** y la **consistencia de los datos**.

## 3. Integración y sincronización con SQL

Power Automate puede transferir cambios desde un origen, como Microsoft Lists, hacia una tabla de Azure SQL Database.

Un patrón habitual de integración es **insertar o actualizar (upsert)**:

- Se identifica un registro mediante una clave compartida entre origen y destino.
- Se consulta si ese registro ya existe en el destino.
- Si existe, se actualiza; si no existe, se inserta.

Este enfoque permite mantener una copia operativa de los datos sin duplicar registros, siempre que las claves y las condiciones estén correctamente definidas.

### Consideraciones de diseño

- **Identificadores:** es fundamental contar con una clave que permita relacionar los registros de ambos sistemas.
- **Esquemas:** los nombres de las columnas pueden diferir, pero los valores deben respetar los tipos de datos y los campos obligatorios.
- **Direccionalidad:** el escenario presentado es de sincronización **unidireccional**; los cambios realizados en el destino no se replican automáticamente al origen.
- **Bucles:** implementar flujos bidireccionales sin controles puede provocar actualizaciones recursivas.
- **Eliminaciones:** un desencadenador de creación o modificación no detecta por sí mismo los registros eliminados; ese caso requiere un tratamiento específico.

### Consultas y condiciones

Los conectores pueden ofrecer parámetros avanzados para **filtrar** y **ordenar** resultados. En algunos casos se utilizan expresiones de consulta basadas en OData, como `$filter` y `$orderby`.

Las **condiciones** permiten tomar decisiones a partir de los resultados de una consulta. Por ejemplo, contar los registros devueltos ayuda a determinar si corresponde insertar o actualizar información.

## 4. Integración entre Power Automate, Power Apps y SharePoint

Estas herramientas cumplen funciones complementarias dentro de Power Platform:

| Herramienta | Función principal |
| --- | --- |
| **Power Apps** | Crear interfaces y aplicaciones empresariales para capturar y consultar información. |
| **Power Automate** | Orquestar procesos, ejecutar reglas y conectar servicios. |
| **SharePoint / Microsoft Lists** | Almacenar y administrar información estructurada en listas y facilitar la colaboración. |

Una aplicación de Power Apps puede invocar un flujo de Power Automate para ejecutar lógica de negocio. A su vez, una lista de SharePoint puede servir como origen de datos para una aplicación o como desencadenador de un proceso automatizado.

La combinación permite separar la **interfaz de usuario**, la **persistencia de datos** y la **automatización de procesos**, aunque las responsabilidades concretas dependen de la solución.

## 5. Copilot en el diseño de flujos

Copilot puede asistir en la creación de flujos a partir de descripciones en lenguaje natural, proponiendo desencadenadores, acciones y condiciones.

Su aporte principal es acelerar la construcción inicial, pero **la configuración generada debe revisarse**:

- Conexiones y permisos.
- Tablas, listas y recursos seleccionados.
- Parámetros obligatorios y contenido dinámico.
- Condiciones y correspondencia entre campos.
- Comportamiento esperado ante errores y datos inesperados.

Copilot facilita el diseño, pero no reemplaza la comprensión del proceso ni la validación del flujo.

## 6. Supervisión y diagnóstico

Power Automate permite consultar el **historial de ejecuciones** para conocer el estado de los flujos y diagnosticar problemas.

Entre los datos disponibles se encuentran:

- Ejecuciones exitosas y fallidas.
- Fecha y hora de ejecución.
- Duración de las acciones.
- Paso en el que se produjo un error y sus detalles.

La aplicación móvil de Power Automate también permite consultar flujos, revisar ejecuciones y recibir notificaciones. La supervisión es importante para detectar fallos de conexiones, errores de datos y problemas operativos.

## 7. Conceptos clave

- **Integración:** conectar aplicaciones y servicios mediante conectores y APIs.
- **Automatización por eventos:** iniciar procesos cuando se producen cambios en los datos.
- **Orquestación:** coordinar acciones entre varios sistemas.
- **Contenido dinámico:** reutilizar datos obtenidos durante la ejecución.
- **Sincronización unidireccional:** propagar cambios desde un sistema origen hacia otro destino.
- **Upsert:** insertar o actualizar registros según su existencia.
- **Observabilidad:** analizar el historial de ejecuciones y los errores para mantener los flujos.

## Referencias

- [Microsoft Learn: Work with multiple data sources in Power Automate](https://learn.microsoft.com/en-us/training/modules/multiple-data-sources/6-check/)
- [Microsoft Learn: Integrate Power Apps, Power Automate, and SharePoint](https://learn.microsoft.com/en-us/training/modules/multiple-data-sources/4-integrate/)
