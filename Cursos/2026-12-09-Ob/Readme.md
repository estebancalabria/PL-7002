# Curso PowerAutomate - 9 de Diciembre del 2026

# Revision General

Para uso General
   * https://www.office.com/
   * Vamos a tener siempre Copilot a Mano
* Plataforma Power
   * https://make.powerautomate.com/
       * Observar si la interfaz aparece en ingles o Spanish
       * Observar las plantillas y ver cuales les resuenan con su trabajo
   * https://make.powerapps.com/
       * Observen la interfaz El idioma y las opciones
   * https://app.powerbi.com/
         * Observen la interfaz
   * https://admin.powerplatform.microsoft.com/
         * Para el administrador
* 365
   * https://outlook.com/
   * https://outlook.cloud.microsoft/calendar/
   * https://teams.cloud.microsoft/
   * https://excel.cloud.microsoft/
   * https://www.microsoft365.com/launch/onedrive
   * https://www.microsoft365.com/launch/sharepoint
   * https://onenote.cloud.microsoft/
   * https://forms.cloud.microsoft/
* Posibilidad de uso Mobile
  * PoweAutomate se puede utilizar desde el celular
  * PowerApps tiene la aplicacion de celular


# Programa

* Introduccion a la Plataforma Power

* Tennant
  * Organizacion
* Entornos
  * Es como un espacio de trabajo asilado donde se crean aplicaciones, flujos, conexiones y datos.
  * Tiene sus permisos, tiene capacidad de procesamiento, unifica costos
* Dataverse
  * Es una base de datos (por detras hay un SQL server) que utiliza todos los flujos y las applicaciones
  * En Make.powerapps.com se puede ver las tablas del Dataverse
  * En generarl se crean un monton de tablas por defecto (Esto esta Relacionado con Dynamics 365 tambien)
* Soluciones
  * Es un contenedor de:
    * Aplicaciones
    * Flujos
    * Agentes
    * Tablas
    * Permisos
* Gobernanza
    * Permisos
* Licencia

# Programa del Curso

* Introduccion al Ecosistema Power
* Power Automate : conceptos, conectos, triggers, acciones
   * Orientar a  pipelines de Consumo De Datos
* Flujos de Power Automate
  * Ejecutar un flujo manualmente
  * Ejecutar un flujo periodicamente
  * Ejecutar flujos como respuesta a una accion
    * Se agrego un archivo a Sharepoint
    * Se completo una encuesta en forms
    * Se recibio un correo
* Acciones dentro de los flujos
  * Conectar acciones
  * Formulas dinamicas
* Flujo de Datos (con excel)
* Fujo con Aprobaciones
    * Human-In-The-Loop
* Integracion de los flujos con datos y servicios empresariales
    * Integrar con los productos de Office que usamos diariamente
* IA en Flujos
    * IA para ayudarnos a generar el flujo
    * IA en el medio del flujo
        * Nirvana de la productividad
* Montoreo y manejo de Errores
* Pensar desde los objetivo de negocio com plantear automatizaciones para estandarizar la forma de trabajo
    * Evitar tareas repetivas
    * Evitar errores manuales
    * Concentrarnos en cuestiones de negocio mas que en cuestiones tecnicas
    * Construir procesos mas inteligentes

* Referencia
  * https://learn.microsoft.com/en-us/credentials/applied-skills/create-and-manage-automated-processes-with-power-automate/
      * Pueden Rendir la applied Skill

---

# Evaluemos lo aprendido

> https://kahoot.it/?pin=522680&refer_method=link

---

# Power Automate

* Vamos a crear nuestro primer Flujo

* Voy a power Automate

* Voy a Home -> Create Blank
  * Desencadenador o Trigger
      * Manual Trigger Flow
      * Recurrence (Cada X Tiempo)
      * Cuando pasa algo
        * Forms - When a REsponse is Submited
        * 365 Outlook - When an Email Arrives
       
* Vamos a usar "Manual Trigger Flow"

* Accione
    * Algunas tienen conectores : la forma de autenticarse con la herramienta

* Vamos a usar:
  * Office 365 Outlook -> Send an Email V2
    * La primera vez hay que autenticar para crear la conexion
    * Hay que completar el mail de destino, el subject y el body

* Salvamos y vamos a dar test

> [!NOTE]
> Sugiera abrir en una solapa nueva e log de ejectucion de fluos

* Cheque en el correo que se ejecuto el primer flujo de power automate

* Ahora manda un correo fijo, pero quiero que me mande el clima que hace en una ciudad
    * Voy a usar la Accion:
      * MSN Weather -> Get Forecast for today
      * Completar para que me de el tiempo en "San Juan, Puerto Rico"
      * Si tengo una duda de como completar un campo se lo pregunto a Copilot

* El cuerpo de correo queda

```
Reporte del Clima para @{outputs('Get_forecast_for_today')?['body/responses/daily/valid']} en @{outputs('Get_forecast_for_today')?['body/responses/source/location']}

Condiciones: @{outputs('Get_forecast_for_today')?['body/responses/daily/pvdrCap']}
Probabilidad Lluvia: @{outputs('Get_forecast_for_today')?['body/responses/daily/precip']} %
Humedad entre @{outputs('Get_forecast_for_today')?['body/responses/daily/rhLo']} y @{outputs('Get_forecast_for_today')?['body/responses/daily/rhHi']}
Temperatura entre @{outputs('Get_forecast_for_today')?['body/responses/daily/tempLo']} y @{outputs('Get_forecast_for_today')?['body/responses/daily/tempHi']}

```

* Creo que la idea mejor es que este flujo se ejecute todos los dias solo y no dependa de hacerlo manuanalmente

* Voy a borrar el trigger manual y lo voy a reemplazar por recurrencia

> [!NOTE]
> Tip: No se olvide que si no saben  que completar hagan una captura de pantalla con [Windows] + [Shift] + S

* Queda ASI:

<img width="396" height="371" alt="image" src="https://github.com/user-attachments/assets/49326fcc-18cc-4cc9-98d7-04467acc0006" />

* El workflow me quedo asi

<img width="286" height="253" alt="image" src="https://github.com/user-attachments/assets/450a20a5-1669-44d8-8ea8-0bfed7ee6153" />

---

# Evaluamos lo aprendido
*  https://play.kahoot.it/v2/lobby?quizId=e2c9a0be-072b-4891-a110-e02f48878234

---

# Formulas y Trabajo con Fechas

* Voy a ver el tema del formato de la fecha y le pido ayuda a Copilot

```
Estoy en power automate. A mandar un correo LA fecha me la muestra asi  2026-12-09T04:00:00+00:00 y quiero que me la mueste con el formato dd/mm/aaaaa (dia/mes/anio). Que funcion uso y como la uso
```

* Me deberia haber devuelto

```
formatDateTime(outputs('Get_forecast_for_today')?['body/responses/daily/valid'], 'dd/MM/yyyy' )
```

* Las formulas me permiten transfomrmar una entrada en otra cosa
    * Formato de fecha
    * Poner texto con Mayuscula
    * Contar un pparte de un texto
    * Parsear un json o XML

* MAnejar Fecha y Hora es un tema en cualquier plataforma
  * Tambien se puede hacer por acciones
  * Hay acciones que aparecen con "Date Time"
 
<img width="439" height="390" alt="image" src="https://github.com/user-attachments/assets/b21dd0a7-ef35-4878-9de0-27276eadf782" />

* Vamos a agregar el Get Current Time

* Ante un error la vista de codigo es muy util para que copilot entienda cual es eerror que ocurre

```
Tengo esta accion : "{
 "type": "OpenApiConnection",
 "inputs": {
 "parameters": {
 "emailMessage/To": "Instructor365.1@itcollege.com.ar",
 "emailMessage/Subject": "Clima informado desde Power Automate",
 "emailMessage/Body": "<b>Reporte del Clima para </b>@{formatDateTime(outputs('Get_forecast_for_today')?['body/responses/daily/valid'], 'dd/MM/yyyy' )}<b> </b>en @{San Juan, Puerto Rico}<br>Hora Actual: @{body('Current_time')}<br>Condiciones: @{Mostly sunny}Probabilidad Lluvia: @{2} %Humedad entre @{63} y @{85}Temperatura entre @{25} y @{30}<br><br>",
 "emailMessage/Importance": "Normal"
 },
 "host": {
 "apiId": "/providers/Microsoft.PowerApps/apis/shared_office365",
 "connection": "shared_office365",
 "operationId": "SendEmailV2"
 }
 },
 "runAfter": {
 "Current_time": [
 "SUCCEEDED"
 ]
 }
}" Agregue un paso de get Current Time y agora me tra el error "Los parámetros de entrada de la operación "Send_an_email_(V2)" contienen expresiones no válidas. Corrija las expresiones no válidas para los parámetros de entrada de la operación "Send_an_email_(V2)"." Arregle lo de la formula pero sigue igual. Dame el json corregido
```

> [!NOTE]
> Es posible que cuando agregue acciones entre acciones existentes tenga que volver a chequer lo que hice antes por si Power Automate cambio algo detras 


--- 

# Integracion con Herramientas 365 

## Integracion con Microsoft Forms y Outlook

* Vamos a entrar a Microsoft Forms y crear un formulario
  * https://forms.cloud.microsoft/
 
* Creo el formulario con Microsoft Forms

```
Quiero un formulario donde el usuario pueda evaluar un servicio de 1 a 5 estrellas y un campo libre para poner un comentario
```

* Vamos a crear un flujo que mande un mail (o que agregue una respuesta a una lista de sharepoint)

* Creamos el Flujo
  * Trigger : Microsoft Forms -> When a new response is submited
      * Tenemos que autenticar
      * Tenemos que elegir el form
  * Accion : Microsofr Forms -> Get Response Details
      * Completamos el form ID
      * Response ID lo sacamos del paso anterior
  * Accion : Send Mail V2
      * La usamos para ver la respuesta

* El cody del send Mail me va a quedar

```
Se responsdio
Puntaje : @{outputs('Get_response_details')?['body/r79b22f9c431440dda9ace978aa91aa35']}
Comentario : @{outputs('Get_response_details')?['body/redbba67a97ed4eeaa0fe53b5e4d2d68e']}
```

<img width="587" height="251" alt="image" src="https://github.com/user-attachments/assets/5f8b1222-a65b-4138-a63d-89daa80982b0" />

---

# Vamos  a evaluar nuestros conocimientos

* https://kahoot.it/?pin=490423&refer_method=link

---


### Condiciones

* Vamos incorporar que se notifique la respuesta solamente si es menor que 2 la calificacion

* Vamos a buscar la accion
  * Control -> Condition

<img width="803" height="299" alt="image" src="https://github.com/user-attachments/assets/6f89a156-74cf-459e-83e9-a68644c1f5a7" />


> [!NOTE]
> Cuando hay condiciones es recomendable ponerle un nombre significativo para que se mas facil entender de un vistazo que hace el flujo

<img width="426" height="368" alt="image" src="https://github.com/user-attachments/assets/05d27b1a-3f8c-4ff0-b38b-d6f91e7aca12" />

* Me tiro un error

* Copilot me dice como corregirlo

```
El error ocurre porque estás comparando un String (texto) con un Integer (número).

En tu condición:

Izquierda: la calificación de Microsoft Forms llega como texto.
Operador: is less or equal to
Derecha: 2 es un número entero.
✅ Solución recomendada

Aunque preferís modificar el 2, lo correcto es convertir la calificación a número.

En el primer campo (donde está el contenido dinámico de Forms), hacé clic.
Seleccioná Expresión (fx).
Escribí:
int(outputs('Get_response_details')?['body/r79b22f9c...'])


Importante: la ruta body/r79b22f9c... está incompleta porque en tu captura aparece truncada. Tenés que conservar la referencia completa de tu campo.

Dejá el operador is less or equal to.
Dejá el valor 2 como está.
¿Por qué no modificar el 2?

Podrías convertirlo a texto mediante:

string(2)


Pero lessOrEquals() necesita comparar valores numéricos para evaluar correctamente una calificación.

Conclusión: usá int() sobre la respuesta de Forms y mantené el 2 como número. Así la condición evaluará correctamente si la calificación es menor o igual a 2.
```

* Tengo que copiar el texto tecnico del contenido dinamico y ponerselo como parametro de una una formula f(X). Me tendria que quedar algo asi

```
int( outputs('Get_response_details')?['body/r79b22f9c431440dda9ace978aa91aa35'] )
```

### Curiosidad

* Prestarle atencion a las acciones que estan bajo el grupo
  * Ai Builder
  * AI Capabilities

---

## Integrcion con  Sharepoint

* Vamos a Crear un Sitio o en su defecto Usar un sitio de Pruebas

* En el inicio creamos una lista llamada "RevisionEncuesta"
  * A la lista agregarle dos culumnas
    * Puntaje
      * Tipo Numero
    * Observacion
      * Tipo Texto / Varias Lineas de Texto
     
* Reemplazr el mandar un email por una accion "Agregar elemento a lista de Sharepoint"
  * Accion : Create Iteam
  * En avanzado elegir : Titulo, Puntuacion, Observacion
    * Titulo : Pongo un texto arbitrario (Esta columna ya venia pero no la borre)
    * Puntuacion : Tengo que usar la formula que tenia en la condicion porque espera un valor numerico
    * Observacion : Ahi puedo hacer el mapeo directo con la respuesta del form

<img width="762" height="410" alt="image" src="https://github.com/user-attachments/assets/dbf95413-35be-4013-ad82-c10477334c5d" />


----

# Aprobacion y Pipeline de Datos

* Primero vamos a generar dos Excel
  * Transacciones
  * TransaccionesParaInformar

* Columnas
  * Cliente
  * Monto

* Convertir ambos campos en una tabla con copilot dentro de Excel

```
Convertir ambos campos en un tabla
```

* Trigger : Manual
  
* Accion : List Rows Present in a table
  * Location : One Drive for Business

* Accion : Control -> Apply to Each
    * Parametro de elementos del paso anterior

* Adentro voy a poner una condicion
  
  * Uso esta formula
 
```
int(items('Apply_to_each')?['Monto'])
```

* Accion : Add row into a Table
  * Elijo el libro
    * Cliente -> items('Apply_to_each')?['Ciente']
    * Monto -> items('Apply_to_each')?['Monto']

<img width="383" height="371" alt="image" src="https://github.com/user-attachments/assets/afd7d7ac-1008-4511-964f-d0f45542eee1" />

* Le agregaria la accion
  * Start and wait for aproval
