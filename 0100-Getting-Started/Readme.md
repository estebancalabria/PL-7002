# Microsoft Power Automate

## ¿Qué es Power Automate?

**Power Automate** es un servicio de automatización de workflows de Microsoft Power Platform.

Permite conectar aplicaciones y servicios para automatizar tareas repetitivas, mover información entre sistemas, generar notificaciones, ejecutar procesos de aprobación y crear integraciones entre distintas herramientas.

Ejemplo:

**Cuando se crea un issue en Jira → publicar automáticamente un mensaje en Microsoft Teams.**

Power Automate puede conectarse con cientos de servicios, tanto en la nube como on-premises, por ejemplo:

- Microsoft Outlook
- Microsoft Teams
- SharePoint
- OneDrive
- Excel
- SQL Server
- Dynamics 365
- Salesforce
- Jira
- Dropbox
- Power BI

---

# Concepto fundamental: Trigger + Actions

Todo flow comienza con un **trigger** y contiene una o más **actions**.

## Trigger

Es el evento que inicia el flujo.

Ejemplos:

- Llega un email.
- Se crea un archivo.
- Se agrega un registro a SharePoint.
- Se cumple determinado horario.
- Un usuario ejecuta manualmente el flujo.

## Action

Es una operación que se ejecuta después del trigger.

Ejemplos:

- Enviar un email.
- Crear un archivo.
- Publicar un mensaje en Teams.
- Insertar datos en Excel.
- Crear un registro en SQL Server.
- Enviar una notificación.

Conceptualmente:

**Trigger → Action → Action → Action**

Ejemplo:

**Nuevo email → obtener adjunto → guardar archivo en SharePoint → notificar en Teams**

---

# ¿Qué podemos automatizar?

Algunos casos frecuentes:

- Responder ante emails o notificaciones importantes.
- Capturar y dar seguimiento a leads.
- Copiar automáticamente archivos entre servicios.
- Guardar adjuntos de emails.
- Recopilar datos.
- Generar notificaciones.
- Automatizar aprobaciones.
- Sincronizar información entre aplicaciones.
- Conectar datos con Power BI.
- Ejecutar tareas programadas.
- Integrar aplicaciones que normalmente funcionan de manera independiente.

Ejemplo:

**Nuevo archivo en Dropbox → copiar automáticamente a SharePoint**

Otro ejemplo:

**Nuevo lead en Dynamics 365 → enviar notificación al vendedor**

---

# Tipos de automatización

Los flows pueden comenzar de distintas maneras.

### Automatizados

Se ejecutan cuando ocurre un evento.

Ejemplo:

**Cuando llega un email con un adjunto → guardar el archivo en SharePoint**

### Programados

Se ejecutan según una frecuencia determinada.

Ejemplo:

**Todos los días a las 10:00 → leer registros de Excel → enviar emails**

### Manuales

Son iniciados explícitamente por un usuario.

---

# Power Automate + Copilot

Copilot permite crear automatizaciones utilizando **lenguaje natural**.

En lugar de configurar manualmente cada componente, podemos describir lo que queremos hacer.

Ejemplo:

> Cuando llegue un email de mi manager, publicar el asunto en el canal General de Teams.

Copilot puede:

- Interpretar la intención del usuario.
- Generar automáticamente el flow.
- Seleccionar triggers y actions.
- Configurar conexiones.
- Completar parámetros.
- Agregar o reemplazar acciones.
- Modificar flows existentes.
- Explicar qué hace un flow.

El flujo generado debe ser siempre **revisado y probado** antes de utilizarlo.

---

# Cómo escribir buenos prompts para Power Automate

Una estructura útil es:

**When X happens, do Y**

Por ejemplo:

> When an email arrives from contoso@contoso.com, post it in Teams.

Otros ejemplos:

> When an item is created in SharePoint, send me a mobile notification with the item title.

> When a new file is added to OneDrive, copy it to a SharePoint document library.

Buenas prácticas:

- Indicar claramente el evento.
- Indicar qué acción debe ejecutarse.
- Especificar las aplicaciones involucradas.
- Mencionar conectores como Outlook, Teams, Excel o SharePoint.
- Refinar el prompt si el resultado inicial no es correcto.

---

# Modificar flows con Copilot

Copilot también puede modificar automatizaciones existentes.

Ejemplos de instrucciones:

> Delete the Send an email action.

> Instead of email, post a message to a Teams channel.

> Add a condition that checks if the subject contains "urgent".

También podemos preguntarle:

> What does my flow do?

Copilot genera una explicación en lenguaje natural del flujo.

---

# Ejemplo: flujo programado con Excel

Supongamos que tenemos un Excel almacenado en OneDrive con:

- `ContactEmail`
- `FirstName`
- `LastName`

Queremos enviar información automáticamente a cada contacto una vez por día.

El flujo sería:

**Recurrence**

↓

**List rows present in a table (Excel)**

↓

**Apply to each**

↓

**Send an email**

Power Automate:

1. Ejecuta el flujo según la programación.
2. Lee las filas del Excel.
3. Recorre cada registro.
4. Obtiene el email y nombre.
5. Envía un email personalizado.

Esto elimina la necesidad de enviar los mensajes manualmente.

---

# Recurrence Trigger

El trigger **Recurrence** permite ejecutar flows periódicamente.

Ejemplos:

- Cada 15 minutos.
- Cada hora.
- Una vez por día.
- Una vez por semana.
- En horarios específicos.

Ejemplo:

**Todos los días a las 10:00 → consultar Excel → procesar registros → enviar emails**

---

# Dynamic Content

Power Automate permite utilizar información generada por pasos anteriores mediante **Dynamic Content**.

Ejemplo:

Una acción obtiene:

- ContactEmail
- FirstName
- LastName

La siguiente acción puede reutilizar esos valores.

Por ejemplo:

**To:** `ContactEmail`

**Body:** `Dear FirstName`

Esto permite construir automatizaciones dinámicas utilizando datos obtenidos durante la ejecución.

---

# Apply to each

Cuando una acción devuelve múltiples elementos, Power Automate puede procesarlos individualmente utilizando:

**Apply to each**

Ejemplo:

Excel devuelve 50 contactos.

Power Automate ejecuta:

**For each contact → Send email**

El mismo concepto aparece al procesar:

- Filas de Excel.
- Archivos.
- Elementos de SharePoint.
- Adjuntos de emails.
- Resultados de APIs.

---

# Ejemplo: monitorear emails y guardar adjuntos

Podemos crear un flow que monitoree Outlook.

Trigger:

**When a new email arrives (V3)**

Filtros:

- From
- Subject
- Importance
- Folder
- Only with Attachments
- Include Attachments

Ejemplo:

**Email recibido**

Condición:

**Subject = "Daily report"**

Luego:

**Create file (SharePoint)**

Usamos Dynamic Content para obtener:

- `Attachments Name`
- `Attachments Content`

Arquitectura:

**Outlook → detectar email → obtener adjuntos → crear archivos en SharePoint**

Si existen varios adjuntos, Power Automate puede utilizar automáticamente **Apply to each** para crear un archivo por adjunto.

---

# Compartir flows

Los flows pueden compartirse agregando **co-owners**.

Esto permite que varias personas administren una automatización.

Los co-owners pueden:

- Ver el historial de ejecución.
- Editar el flow.
- Iniciar o detener el flow.
- Administrar propiedades.
- Agregar o remover owners.
- Administrar conexiones.
- Eliminar el flow.

Una ventaja importante es evitar que una automatización crítica dependa exclusivamente de una sola persona.

Si el creador deja la organización, otros owners pueden continuar administrando el flujo.

> Para crear y administrar determinados shared flows pueden aplicarse requisitos de licenciamiento.

---

# Connections

Los connectors utilizan **connections** para autenticarse contra los servicios.

Ejemplos:

- Outlook Connection
- SharePoint Connection
- Teams Connection
- SQL Server Connection

Las conexiones pueden clasificarse como:

### Embedded

Actualmente utilizadas por el flow.

### Other

Definidas para el flow pero actualmente no utilizadas.

Es importante tener en cuenta que las credenciales pertenecen a conexiones específicas.

Si se elimina un owner cuyas credenciales utiliza el flow, puede ser necesario actualizar las conexiones para evitar que la automatización deje de funcionar.

---

# Troubleshooting

Power Automate mantiene un historial de ejecución:

**My flows → Flow → Run history**

Desde allí podemos inspeccionar cada ejecución y determinar qué paso falló.

Los pasos exitosos aparecen correctamente ejecutados y los fallidos muestran información del error.

---

# Errores de autenticación

Errores frecuentes:

- `401 Unauthorized`
- `403 Forbidden`

Generalmente indican problemas con la autenticación o los permisos de una conexión.

Solución habitual:

1. Abrir la ejecución fallida.
2. Identificar la acción con error.
3. Revisar la connection.
4. Actualizar las credenciales.
5. Ejecutar nuevamente el flow.

---

# Errores de configuración

Otros errores comunes:

- `400 Bad Request`
- `404 Not Found`

Generalmente indican:

- Parámetros incorrectos.
- Recursos inexistentes.
- URLs incorrectas.
- Configuración incorrecta de una action.

Debemos corregir la configuración y volver a ejecutar el flow.

---

# Errores temporales

Errores como:

- `500`
- `502`

pueden indicar problemas temporales o transitorios.

En estos casos puede ser suficiente volver a ejecutar el flow mediante **Resubmit**.

---

# Límites y throttling

La ejecución de flows está condicionada por:

- Plan de Power Automate.
- Límites de requests.
- Frecuencia de ejecución.
- Capacidad disponible.
- Límites de connectors externos.

Si se superan ciertos límites, Power Automate puede aplicar **throttling**, retrasando o limitando ejecuciones.

Algunos connectors externos también implementan sus propios mecanismos de throttling.

---

# Cuenta requerida

Power Automate requiere una **cuenta Microsoft de trabajo o educativa**.

Las cuentas Microsoft personales ya no son compatibles para iniciar sesión en Power Automate.

---

# Interfaz principal de Power Automate

Las principales áreas del portal incluyen:

### Home

Página principal y acceso a Copilot.

### Create

Creación de nuevos flows.

### Templates

Automatizaciones prediseñadas que pueden utilizarse como punto de partida.

### Learn

Recursos de aprendizaje.

### My flows

Flows creados y administrados por el usuario.

### Approvals

Gestión de procesos de aprobación.

### Solutions

Contenedores para organizar componentes de Power Platform, incluidos flows.

### Process Mining

Herramientas para analizar procesos y detectar oportunidades de optimización.

### AI Models

Gestión de modelos de AI Builder.

### Desktop Flow Activity

Monitoreo de ejecuciones de desktop flows.

---

# Cloud Flow → Agent Flow

Un **cloud flow** puede convertirse en un **agent flow**.

Un agent flow sigue teniendo:

**Trigger + Actions**

pero está pensado para integrarse con agentes creados en **Microsoft Copilot Studio**.

---

# ¿Qué es un Agent Flow?

Un agent flow:

- Consume capacidad de Copilot Studio en lugar de Power Automate.
- Puede utilizarse como una herramienta de un agente.
- Puede ser ejecutado por un agente durante una conversación o una tarea autónoma.
- Puede incluir acciones basadas en IA.
- Puede generar texto.
- Puede procesar documentos.
- Puede llamar a otros agentes.
- Se administra desde Copilot Studio.

Conceptualmente:

**Usuario → AI Agent → Agent Flow → Sistemas / Datos / APIs**

Esto permite que un agente no solamente responda preguntas, sino que también **ejecute acciones**.

---

# Requisitos para convertir un flow

Antes de convertir un cloud flow:

- Debe ser un **cloud flow**, no un desktop flow.
- Debe estar dentro de una **Solution**.
- El environment debe disponer de capacidad de **Copilot Studio**.

La conversión modifica el modelo de capacidad y billing.

> **Importante:** convertir un cloud flow en agent flow es una operación de una sola dirección. No puede revertirse directamente al estado anterior.

---

# Power Automate dentro de Power Platform

Power Automate forma parte del ecosistema **Microsoft Power Platform**.

Se integra especialmente con:

- Power Apps
- Power BI
-
