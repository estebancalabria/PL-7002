# LAB-0100: Exploring the Microsoft 365 and Power Platform Ecosystem

## Objetivo

En este laboratorio realizaremos un recorrido guiado por las principales herramientas de Microsoft 365 y Microsoft Power Platform.

El propósito es familiarizarnos con los portales, comprender cómo se relacionan los distintos productos e identificar qué funcionalidades tenemos disponibles en nuestro entorno corporativo.

También exploraremos las diferencias entre licencias, permisos y capacidades disponibles.

No crearemos aplicaciones, flujos ni otros recursos. El laboratorio está orientado a conocer y comprender el ecosistema tecnológico que utilizaremos durante el curso.

## 1. Microsoft 365

### Acceder al portal principal

**URL:** https://www.microsoft365.com/

1. Ingresar al portal utilizando la cuenta corporativa.
2. Explorar las aplicaciones disponibles.
3. Identificar las herramientas principales:
   - Outlook.
   - Teams.
   - Excel.
   - Word.
   - PowerPoint.
   - OneDrive.
   - SharePoint.
   - Planner.
   - Microsoft Lists.
   - Microsoft 365 Copilot.
4. Observar qué aplicaciones aparecen disponibles y cuáles no.
5. Identificar las opciones para acceder a los archivos recientes y compartidos.

### Conceptos importantes

Microsoft 365 es un ecosistema de aplicaciones y servicios de productividad y colaboración.

Muchas de estas aplicaciones pueden integrarse con Power Automate mediante conectores.

Por ejemplo:

- Outlook puede iniciar un flujo cuando llega un correo.
- SharePoint puede iniciar un flujo cuando se crea un archivo.
- Excel puede proporcionar datos para una automatización.
- Teams puede recibir notificaciones automáticas.
- Planner puede recibir tareas creadas por un flujo.

**Pregunta:** ¿Qué tareas realizamos diariamente utilizando estas aplicaciones que podrían automatizarse?

---

## 2. Microsoft SharePoint

### Acceder a SharePoint

**URL:** https://NOMBRE-EMPRESA.sharepoint.com/

La dirección anterior representa el formato habitual de un sitio de SharePoint. Debe reemplazarse por la dirección real de la organización.

También podemos acceder desde Microsoft 365.

1. Abrir SharePoint.
2. Identificar los sitios disponibles.
3. Ingresar a un sitio al que tengamos acceso.
4. Explorar las bibliotecas de documentos.
5. Identificar las carpetas y archivos.
6. Observar las opciones para compartir documentos.
7. Identificar dónde se administran los permisos, si nuestra cuenta tiene acceso.

### Conceptos importantes

SharePoint permite organizar, almacenar y compartir información dentro de una organización.

Power Automate puede interactuar con:

- Sitios.
- Bibliotecas de documentos.
- Archivos.
- Carpetas.
- Listas.
- Metadatos.

### Relación con los laboratorios

En el laboratorio de aprobaciones utilizaremos SharePoint como origen de documentos.

Power Automate podrá detectar un archivo nuevo, iniciar una aprobación y ejecutar acciones según el resultado.

**Pregunta:** ¿Qué procesos de aprobación de documentos podrían automatizarse en nuestra organización?

---

## 3. Microsoft Lists

### Acceder a Microsoft Lists

**URL:** https://lists.microsoft.com/

1. Ingresar al portal.
2. Explorar las listas disponibles.
3. Identificar las columnas y los registros.
4. Observar las opciones para crear listas.
5. Reconocer los distintos tipos de columnas.

No es necesario crear una lista.

### Conceptos importantes

Microsoft Lists permite organizar información estructurada mediante listas.

Podemos utilizarlo para administrar:

- Solicitudes.
- Incidentes.
- Tareas.
- Inventarios.
- Registros de operaciones.
- Seguimiento de procesos.

Las listas de Microsoft Lists se apoyan en la tecnología de listas de SharePoint.

Power Automate permite detectar cambios en los elementos, consultar registros y actualizar información.

**Pregunta:** ¿Cuándo utilizaríamos una lista en lugar de un archivo Excel?

---

## 4. Microsoft Outlook

### Acceder a Outlook

**URL:** https://outlook.office.com/

1. Ingresar al correo corporativo.
2. Identificar las carpetas principales.
3. Explorar el calendario.
4. Observar las opciones de creación de eventos.
5. Identificar las funciones de búsqueda y organización de mensajes.

### Conceptos importantes

Outlook es uno de los servicios más utilizados en automatizaciones empresariales.

Power Automate puede:

- Detectar correos nuevos.
- Enviar mensajes.
- Consultar correos.
- Crear eventos de calendario.
- Enviar notificaciones.
- Procesar archivos adjuntos.

### Relación con los laboratorios

Utilizaremos Outlook para:

- Enviar notificaciones automáticas.
- Informar resultados de aprobaciones.
- Crear eventos.
- Enviar reportes programados.

**Pregunta:** ¿Cuántos correos repetitivos enviamos diariamente que podrían generarse automáticamente?

---

## 5. Microsoft Teams

### Acceder a Teams

**URL:** https://teams.microsoft.com/

1. Abrir Microsoft Teams.
2. Explorar los chats.
3. Identificar los equipos y canales disponibles.
4. Observar cómo se organizan las conversaciones.
5. Identificar las aplicaciones integradas.

### Conceptos importantes

Teams es una plataforma de comunicación y colaboración.

Power Automate permite integrar Teams en distintos procesos:

- Publicar mensajes en chats o canales.
- Enviar notificaciones.
- Comunicar resultados.
- Integrar aprobaciones.
- Coordinar procesos entre equipos.

### Ejemplo

Cuando se registra una solicitud importante:

1. Power Automate detecta el evento.
2. Evalúa una condición.
3. Publica una notificación en Teams.
4. El equipo correspondiente recibe la información.

**Pregunta:** ¿Qué notificaciones sería útil recibir automáticamente en un canal de Teams?

---

## 6. Microsoft Excel

### Acceder a Excel Online

**URL:** https://www.microsoft365.com/

1. Abrir Excel desde el portal de Microsoft 365.
2. Explorar los archivos disponibles.
3. Identificar los libros almacenados en OneDrive o SharePoint.
4. Reconocer las tablas de Excel.
5. Observar las opciones de colaboración.

### Conceptos importantes

Excel es una herramienta fundamental para el análisis y la administración de datos.

Power Automate puede utilizar el conector Excel Online (Business) para:

- Consultar filas de una tabla.
- Agregar registros.
- Actualizar información.
- Eliminar registros.
- Integrar datos con otros servicios.

Para muchas operaciones del conector, los datos deben estar organizados como una tabla de Excel.

### Relación con los laboratorios

Utilizaremos Excel como origen de información para automatizar procesos y generar notificaciones o reportes.

**Pregunta:** ¿Qué operaciones manuales realizamos sobre archivos Excel que podrían automatizarse?

---

## 7. Microsoft Planner

### Acceder a Planner

**URL:** https://planner.cloud.microsoft/

1. Abrir Microsoft Planner.
2. Explorar los planes disponibles.
3. Identificar las tareas.
4. Observar las asignaciones, fechas y estados.
5. Reconocer la organización de tareas dentro de un plan.

### Conceptos importantes

Planner permite organizar y administrar tareas de equipos de trabajo.

Power Automate puede utilizarse para:

- Crear tareas.
- Consultar tareas.
- Actualizar información.
- Asignar responsables.
- Integrar tareas con otros procesos.

### Relación con los laboratorios

En el laboratorio de integración con Dataverse utilizaremos Power Automate para crear tareas de Planner a partir de registros empresariales.

**Pregunta:** ¿Qué situaciones deberían generar automáticamente una tarea para un integrante del equipo?

---

# Microsoft Power Platform

## 8. Power Platform

### Explorar el ecosistema

**URL:** https://www.microsoft.com/power-platform

Power Platform reúne herramientas para crear aplicaciones, automatizar procesos, analizar información y desarrollar soluciones empresariales.

Sus principales componentes incluyen:

| Producto | Función |
|---|---|
| Power Apps | Crear aplicaciones empresariales |
| Power Automate | Automatizar procesos |
| Power BI | Analizar y visualizar datos |
| Power Pages | Crear sitios web empresariales |
| Copilot Studio | Crear agentes |
| Dataverse | Almacenar y administrar datos empresariales |

Estas herramientas pueden utilizarse individualmente o integrarse entre sí.

---

## 9. Power Automate

### Acceder al portal

**URL:** https://make.powerautomate.com/

1. Ingresar con la cuenta corporativa.
2. Identificar el entorno seleccionado.
3. Explorar la página de inicio.
4. Identificar las opciones para crear flujos.
5. Observar los tipos de flujos disponibles:
   - Flujos automatizados.
   - Flujos instantáneos.
   - Flujos programados.
   - Flujos de escritorio.
6. Explorar las plantillas.
7. Identificar la sección de conexiones.
8. Identificar la sección de soluciones.

### Explorar las licencias

1. Abrir el menú de configuración.
2. Buscar la opción **Ver mis licencias**.
3. Identificar la información disponible sobre el plan asignado.
4. Observar si existen restricciones relacionadas con conectores Premium.

Si la opción no aparece, no asumir que la cuenta carece de licencia.

### Conceptos importantes

Power Automate permite crear automatizaciones mediante:

- Desencadenadores.
- Acciones.
- Conectores.
- Condiciones.
- Bucles.
- Expresiones.
- Aprobaciones.

**Pregunta:** ¿Cuál es la diferencia entre un flujo automatizado, instantáneo y programado?

---

## 10. Power Apps

### Acceder al portal

**URL:** https://make.powerapps.com/

1. Ingresar al portal.
2. Identificar el entorno seleccionado.
3. Explorar las aplicaciones disponibles.
4. Identificar las opciones de creación de aplicaciones.
5. Reconocer las aplicaciones de lienzo y las basadas en modelos.
6. Identificar la sección de soluciones.

### Conceptos importantes

Power Apps permite construir aplicaciones empresariales mediante herramientas visuales y capacidades low-code.

Estas aplicaciones pueden conectarse con diferentes orígenes de datos.

También pueden ejecutar flujos de Power Automate.

### Ejemplo

Una aplicación permite registrar una solicitud.

Al presionar un botón:

1. Se ejecuta un flujo de Power Automate.
2. Se procesa la información.
3. Se actualiza un registro.
4. Se envía una notificación.

**Pregunta:** ¿Cuándo sería conveniente crear una aplicación en lugar de trabajar directamente con una planilla?

---

## 11. Microsoft Dataverse

### Explorar Dataverse

**URL:** https://make.powerapps.com/

1. Ingresar al portal de Power Apps.
2. Identificar el entorno seleccionado.
3. Buscar la sección de tablas.
4. Explorar las tablas disponibles, si tenemos permisos.
5. Observar las columnas y relaciones.
6. Identificar las opciones relacionadas con seguridad.

No crear tablas ni modificar registros.

### Conceptos importantes

Dataverse es una plataforma de datos empresariales utilizada por distintas soluciones de Power Platform.

Permite trabajar con:

- Tablas.
- Columnas.
- Relaciones.
- Reglas de negocio.
- Roles de seguridad.
- Procesos empresariales.

### Relación con los laboratorios

Utilizaremos Dataverse en laboratorios relacionados con:

- Business Process Flows.
- Integración con Planner.
- Automatización de procesos.
- Generación de informes recurrentes.

### Licencias y disponibilidad

Dataverse no está necesariamente disponible con todas las licencias de Microsoft 365.

Su utilización depende de las licencias, los permisos y la configuración del entorno.

**Pregunta:** ¿Qué ventajas puede ofrecer Dataverse frente a almacenar toda la información en Excel?

---

## 12. Power BI

### Acceder a Power BI

**URL:** https://app.powerbi.com/

1. Ingresar al portal.
2. Identificar las áreas de trabajo disponibles.
3. Explorar los informes existentes.
4. Observar los paneles y modelos semánticos, si están disponibles.
5. Identificar las opciones de colaboración.

### Explorar las licencias

1. Abrir el menú de perfil.
2. Buscar la información de la licencia asignada.
3. Identificar si corresponde a:
   - Fabric (gratuita).
   - Power BI Pro.
   - Power BI Premium por usuario (PPU).
4. Registrar la información encontrada.

Las licencias por usuario y las capacidades Premium o Fabric son conceptos diferentes.

### Conceptos importantes

Power BI permite:

- Conectar datos.
- Transformar información.
- Construir modelos.
- Crear informes.
- Visualizar indicadores.
- Compartir análisis.

Power Automate puede complementar Power BI mediante automatizaciones relacionadas con datos, informes y procesos analíticos.

**Pregunta:** ¿Qué tareas asociadas a la generación y distribución de reportes podrían automatizarse?

---

## 13. Power Pages

### Acceder al portal

**URL:** https://make.powerpages.microsoft.com/

1. Ingresar al portal.
2. Explorar los sitios disponibles.
3. Observar las plantillas.
4. Identificar las opciones de creación de sitios.

No crear sitios.

### Conceptos importantes

Power Pages permite construir sitios web empresariales.

Puede utilizarse para ofrecer experiencias a:

- Clientes.
- Proveedores.
- Socios comerciales.
- Usuarios externos.

**Pregunta:** ¿En qué situaciones sería conveniente utilizar un portal web en lugar de una aplicación interna?

---

## 14. Microsoft Copilot Studio

### Acceder al portal

**URL:** https://copilotstudio.microsoft.com/

1. Ingresar con la cuenta corporativa.
2. Observar si tenemos acceso.
3. Identificar las opciones relacionadas con agentes.
4. Explorar las capacidades visibles.
5. Registrar si aparecen restricciones de licencia o permisos.

No crear agentes ni activar períodos de prueba.

### Conceptos importantes

Copilot Studio permite desarrollar agentes que pueden:

- Interactuar con usuarios.
- Consultar información.
- Utilizar herramientas.
- Ejecutar acciones.
- Integrarse con procesos empresariales.

Los agentes pueden complementar automatizaciones construidas con Power Automate.

### Licencias

Tener Microsoft 365 Copilot no implica necesariamente disponer de todas las capacidades de Copilot Studio.

La disponibilidad depende de las licencias, la configuración y los permisos de la organización.

**Pregunta:** ¿Qué diferencia existe entre un flujo de Power Automate y un agente?

---

# Administración y licenciamiento

## 15. Power Platform Admin Center

### Acceder al centro de administración

**URL:** https://admin.powerplatform.microsoft.com/

1. Intentar ingresar con la cuenta corporativa.
2. Identificar si tenemos acceso administrativo.
3. Si tenemos permisos, explorar las opciones disponibles en modo lectura.
4. Identificar las secciones relacionadas con:
   - Entornos.
   - Seguridad.
   - Políticas.
   - Recursos.
   - Capacidad.
   - Licencias.

No modificar configuraciones.

### Conceptos importantes

El centro de administración permite gestionar y supervisar distintos aspectos de Power Platform.

No todos los usuarios tienen permisos para acceder a todas sus funcionalidades.

---

## 16. Microsoft 365 Admin Center

### Acceder al centro de administración

**URL:** https://admin.microsoft.com/

1. Intentar ingresar al portal.
2. Verificar si tenemos permisos administrativos.
3. Si tenemos acceso, identificar las secciones relacionadas con usuarios y licencias.
4. Observar cómo se administran los servicios de Microsoft 365.

No modificar usuarios, licencias ni configuraciones.

### Conceptos importantes

Las organizaciones administran las licencias y los servicios de Microsoft 365 de forma centralizada.

Es importante diferenciar:

- **Licencia:** determina los derechos de uso.
- **Permiso:** determina qué operaciones puede realizar un usuario.
- **Entorno:** organiza recursos y configuraciones de Power Platform.
- **Política:** establece restricciones y condiciones de utilización.

Una funcionalidad puede no estar disponible por distintas razones.

No debemos asumir que siempre se trata de un problema de licenciamiento.

---

# Actividad de cierre

## 17. Reconocimiento del entorno corporativo

Después de recorrer los portales, completar la siguiente tabla.

| Herramienta | ¿Puedo acceder? | ¿Qué funcionalidades observo? | ¿Identifiqué mi licencia? |
|---|---|---|---|
| Microsoft 365 | | | |
| SharePoint | | | |
| Microsoft Lists | | | |
| Outlook | | | |
| Teams | | | |
| Excel | | | |
| Planner | | | |
| Power Automate | | | |
| Power Apps | | | |
| Dataverse | | | |
| Power BI | | | |
| Power Pages | | | |
| Copilot Studio | | | |

Si no podemos identificar una licencia, registrar **No confirmado**.

## 18. Reflexión final

Consideremos un proceso empresarial donde necesitamos:

1. Registrar una solicitud.
2. Almacenar la información.
3. Solicitar una aprobación.
4. Comunicar el resultado.
5. Generar un informe.
6. Analizar los resultados.

¿Qué herramientas utilizaríamos para implementar este proceso?

Una posible solución podría combinar:

- Power Apps para registrar la solicitud.
- Dataverse o SharePoint para almacenar la información.
- Power Automate para ejecutar el proceso.
- Outlook o Teams para comunicar resultados.
- Power BI para analizar los datos.

No es obligatorio utilizar todos estos productos.

La solución debe adaptarse a las necesidades del negocio y a las herramientas disponibles.

---

## Resultado esperado

Al finalizar el laboratorio, los participantes deberían:

- Reconocer los principales portales de Microsoft 365 y Power Platform.
- Comprender para qué sirve cada herramienta.
- Identificar posibles integraciones.
- Reconocer las diferencias entre licencias, permisos y entornos.
- Comprender cómo Power Automate conecta distintos servicios.
- Identificar oportunidades de automatización en sus procesos de trabajo.

## Referencias

- Microsoft Power Platform: https://learn.microsoft.com/es-es/power-platform/
- Microsoft Power Automate: https://learn.microsoft.com/es-es/power-automate/
- Microsoft Power Apps: https://learn.microsoft.com/es-es/power-apps/
- Microsoft Dataverse: https://learn.microsoft.com/es-es/power-apps/maker/data-platform/
- Microsoft Power BI: https://learn.microsoft.com/es-es/power-bi/
- Microsoft 365: https://www.microsoft365.com/
- Microsoft SharePoint: https://learn.microsoft.com/es-es/sharepoint/
- Microsoft Teams: https://learn.microsoft.com/es-es/microsoftteams/
- Microsoft Copilot Studio: https://learn.microsoft.com/es-es/microsoft-copilot-studio/
- Power Automate Licensing: https://learn.microsoft.com/es-es/power-automate/guidance/coding-guidelines/understand-limits
- Power BI Licensing: https://learn.microsoft.com/es-es/power-bi/fundamentals/service-features-license-type
