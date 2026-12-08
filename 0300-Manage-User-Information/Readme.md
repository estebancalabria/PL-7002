# Power Automate: Automatización de tareas personales y gestión de información

## Introducción

Microsoft Power Automate es una plataforma de automatización que permite crear flujos de trabajo para conectar aplicaciones, servicios y datos, reduciendo tareas repetitivas y mejorando la productividad.

Aunque Power Automate se utiliza ampliamente para automatizar procesos empresariales, también ofrece funcionalidades orientadas a la productividad individual.

Entre sus posibilidades se encuentran:

- Automatizar recordatorios y notificaciones.
- Utilizar información contextual, como la fecha, la hora o la ubicación.
- Ejecutar procesos desde dispositivos móviles.
- Solicitar información al usuario al iniciar una automatización.
- Gestionar eventos del calendario.
- Integrar información de Microsoft 365, como perfiles de usuarios y relaciones organizacionales.

El objetivo es simplificar actividades cotidianas mediante automatizaciones que puedan ejecutarse cuando el usuario las necesite.

---

## 1. Flujos instantáneos (Instant Cloud Flows)

Los **flujos instantáneos** son automatizaciones que se ejecutan manualmente cuando un usuario decide iniciarlas.

A diferencia de los flujos automatizados, que responden a eventos específicos, o los flujos programados, que se ejecutan según una planificación temporal, los flujos instantáneos requieren una acción explícita del usuario.

Pueden ejecutarse desde diferentes interfaces, incluyendo:

- El portal web de Power Automate.
- La aplicación móvil de Power Automate.
- Otras aplicaciones o servicios compatibles.

### Características principales

- **Ejecución bajo demanda:** el usuario determina cuándo iniciar el proceso.
- **Interacción:** pueden solicitar información antes de ejecutarse.
- **Contexto:** pueden utilizar información disponible en el momento de la ejecución.
- **Movilidad:** permiten iniciar automatizaciones desde dispositivos móviles.
- **Integración:** pueden interactuar con diferentes aplicaciones y servicios mediante conectores.

Los flujos instantáneos son especialmente útiles cuando una tarea necesita automatizarse, pero su ejecución depende de una decisión humana.

---

## 2. Tokens del desencadenador (Trigger Tokens)

Los **tokens del desencadenador** representan información disponible cuando se inicia un flujo.

En determinados flujos instantáneos, Power Automate puede obtener información contextual relacionada con el dispositivo, el usuario o el momento de ejecución.

Esta información puede utilizarse como contenido dinámico dentro de las acciones del flujo.

### Información de ubicación

| Token | Descripción |
|---|---|
| City | Ciudad donde se encuentra el dispositivo. |
| Country/Region | País o región del dispositivo. |
| Full address | Dirección completa de la ubicación. |
| Latitude | Coordenada geográfica de latitud. |
| Longitude | Coordenada geográfica de longitud. |
| PostalCode | Código postal. |
| State | Provincia, estado o región administrativa. |
| Street | Calle correspondiente a la ubicación. |

### Información temporal

| Token | Descripción |
|---|---|
| Timestamp | Fecha y hora asociadas al momento de ejecución. |
| Date | Fecha correspondiente al momento de ejecución. |

### Información del usuario

| Token | Descripción |
|---|---|
| User name | Nombre del usuario que ejecuta el flujo. |
| User email | Dirección de correo electrónico del usuario. |

### Consideraciones importantes

Los tokens disponibles dependen del tipo de desencadenador y del contexto de ejecución.

Por ejemplo, la información geográfica puede depender de:

- Las capacidades del dispositivo.
- Los permisos de ubicación.
- La disponibilidad de los servicios de geolocalización.
- La configuración de privacidad.

No todos los desencadenadores ofrecen los mismos tokens.

### Aplicaciones

La información contextual permite desarrollar automatizaciones como:

- Comunicar una ubicación actual.
- Registrar el momento en que se realiza una actividad.
- Incorporar automáticamente fechas en mensajes.
- Identificar al usuario que inició un proceso.
- Generar notificaciones basadas en información contextual.

**Concepto clave:** los tokens permiten que un flujo utilice información del contexto sin necesidad de que el usuario la introduzca manualmente.

---

## 3. Entradas personalizadas (User Inputs)

Los flujos instantáneos pueden configurarse para solicitar información al usuario antes de comenzar su ejecución.

Estas entradas permiten que un mismo flujo se comporte de manera diferente según los valores proporcionados.

Por ejemplo, una automatización de recordatorios puede solicitar la cantidad de minutos que debe esperar antes de enviar una notificación.

En lugar de crear múltiples flujos con diferentes tiempos de espera, es posible utilizar un único flujo parametrizado.

### Tipos de entradas

Entre los tipos de entradas que pueden utilizarse se encuentran:

- **Texto:** permite introducir cadenas de caracteres.
- **Número:** permite proporcionar valores numéricos.
- **Sí/No:** representa una decisión booleana.
- **Fecha:** permite seleccionar una fecha.
- **Correo electrónico:** permite introducir una dirección de correo.
- **Archivo:** permite proporcionar un archivo como entrada.

La disponibilidad de cada tipo depende del desencadenador y de la interfaz utilizada.

### Entradas obligatorias y opcionales

Las entradas pueden configurarse según las necesidades del proceso.

- **Obligatorias:** requieren que el usuario proporcione un valor.
- **Opcionales:** permiten ejecutar el flujo sin completar determinada información.

### Ventajas de utilizar entradas

- Mayor flexibilidad.
- Reutilización de automatizaciones.
- Menor necesidad de crear flujos similares.
- Adaptación del comportamiento según el contexto.
- Mayor interacción entre el usuario y el proceso automatizado.

**Concepto clave:** las entradas personalizadas permiten transformar un flujo fijo en una automatización parametrizada y reutilizable.

---

## 4. Contenido dinámico (Dynamic Content)

El **contenido dinámico** permite utilizar información obtenida durante la ejecución de un flujo.

Los datos pueden provenir de:

- El desencadenador.
- Las entradas proporcionadas por el usuario.
- Las respuestas de acciones anteriores.
- Aplicaciones y servicios conectados.

Por ejemplo, un flujo puede utilizar:

- La fecha obtenida del desencadenador.
- Un número introducido por el usuario.
- La dirección de correo recuperada desde Microsoft 365.
- La información de un evento de Outlook.

### Funcionamiento conceptual

Las acciones de un flujo pueden producir información que posteriormente utilizan otras acciones.

De esta manera, Power Automate permite construir procesos donde los datos circulan entre diferentes componentes.

Por ejemplo:

1. Un desencadenador proporciona información inicial.
2. Una acción consulta información adicional.
3. Otra acción utiliza los resultados obtenidos.
4. El flujo ejecuta una operación utilizando esos datos.

Esta capacidad permite construir automatizaciones dinámicas en lugar de procesos basados exclusivamente en valores fijos.

### Contenido dinámico y valores estáticos

| Valores estáticos | Contenido dinámico |
|---|---|
| Se definen durante el diseño. | Se obtienen durante la ejecución. |
| Permanecen constantes. | Pueden cambiar en cada ejecución. |
| Son útiles para configuraciones fijas. | Son útiles para procesos adaptables. |

**Concepto clave:** el contenido dinámico permite conectar los resultados de distintas acciones y utilizar información real durante la ejecución.

---

## 5. Expresiones (Expressions)

Las **expresiones** permiten realizar operaciones y transformaciones sobre los datos utilizados por un flujo.

Complementan al contenido dinámico cuando se necesita aplicar lógica adicional.

Power Automate dispone de funciones para trabajar con:

- Fechas y horas.
- Cadenas de texto.
- Valores numéricos.
- Condiciones lógicas.
- Colecciones de datos.
- Conversiones de tipos.

### Operaciones con fechas y horas

Una aplicación frecuente consiste en calcular fechas u horarios a partir de un valor inicial.

Por ejemplo, la función:

`addHours()`

Permite sumar una cantidad determinada de horas a una fecha y hora.

La expresión:

`addHours(triggerOutputs()['headers']['x-ms-user-timestamp'], 1)`

Representa un cálculo que agrega una hora al valor temporal obtenido del desencadenador.

Esto resulta útil para determinar automáticamente la finalización de un evento a partir de su hora de inicio.

### Diferencia entre contenido dinámico y expresiones

- **Contenido dinámico:** permite recuperar y reutilizar valores.
- **Expresiones:** permiten calcular, transformar o evaluar esos valores.

Ambos mecanismos pueden utilizarse conjuntamente.

**Concepto clave:** las expresiones permiten incorporar lógica y cálculos dentro de una automatización sin necesidad de desarrollar una aplicación tradicional.

---

## 6. Integración con Microsoft 365

Power Automate puede interactuar con diferentes servicios de Microsoft 365 mediante conectores.

Estos conectores permiten que los flujos consulten información y ejecuten operaciones sobre aplicaciones empresariales.

### Office 365 Outlook

El conector de Outlook permite automatizar operaciones relacionadas con el correo electrónico y el calendario.

Entre sus capacidades se encuentran:

- Enviar mensajes de correo electrónico.
- Crear eventos de calendario.
- Consultar información de eventos.
- Gestionar determinadas operaciones relacionadas con mensajes y calendarios.

### Automatización del calendario

La integración con Outlook permite crear eventos utilizando información dinámica.

Un evento puede definirse mediante propiedades como:

- Calendario de destino.
- Asunto.
- Fecha y hora de inicio.
- Fecha y hora de finalización.
- Zona horaria.

La utilización de expresiones permite calcular automáticamente intervalos temporales.

Por ejemplo, es posible determinar que un evento finalice una hora después de su inicio.

### Zonas horarias

Las zonas horarias son importantes cuando se automatizan operaciones relacionadas con fechas y horarios.

Una configuración incorrecta puede provocar que los eventos se creen en horarios diferentes de los esperados.

Por eso, es necesario distinguir entre:

- El valor temporal utilizado por el flujo.
- La zona horaria asociada.
- La representación local de la fecha y hora.

---

## 7. Información de usuarios y estructura organizacional

El conector **Office 365 Users** permite consultar información de los usuarios de una organización.

Esta capacidad resulta útil cuando una automatización necesita identificar personas o recuperar información de sus perfiles.

### Get my profile (V2)

Esta acción permite recuperar información del perfil del usuario asociado a la conexión.

Entre los datos que pueden estar disponibles se encuentran:

- Nombre para mostrar.
- Dirección de correo electrónico.
- Identificador del usuario.
- User Principal Name (UPN).
- Información organizacional.

### User Principal Name (UPN)

El **User Principal Name** es un identificador utilizado para representar a un usuario dentro de Microsoft Entra ID.

Generalmente tiene un formato similar al de una dirección de correo electrónico.

Sin embargo, el UPN y la dirección de correo principal no necesariamente son iguales.

### Get manager (V2)

Esta acción permite recuperar información del responsable jerárquico asociado a un usuario.

Puede proporcionar datos como:

- Nombre del responsable.
- Dirección de correo electrónico.
- Identificador del usuario.
- Información del perfil organizacional.

La información depende de los datos registrados en Microsoft Entra ID y de los permisos disponibles.

### Aplicaciones

La combinación de estas acciones permite desarrollar automatizaciones que:

- Identifiquen automáticamente al usuario.
- Recuperen información de su perfil.
- Consulten relaciones jerárquicas.
- Envíen comunicaciones a responsables organizacionales.
- Eviten mantener direcciones de correo codificadas manualmente.

**Concepto clave:** la integración con los perfiles organizacionales permite construir automatizaciones adaptadas a la estructura real de una organización.

---

## 8. Conectores y conexiones

Los **conectores** permiten que Power Automate interactúe con aplicaciones y servicios externos.

Una **conexión** representa la configuración de acceso utilizada para comunicarse con uno de esos servicios.

Aunque están relacionados, son conceptos diferentes.

| Concepto | Descripción |
|---|---|
| Conector | Componente que permite interactuar con un servicio. |
| Conexión | Configuración de autenticación y acceso a ese servicio. |
| Acción | Operación que puede realizarse mediante un conector. |
| Desencadenador | Evento o mecanismo que inicia la ejecución de un flujo. |

### Autenticación y permisos

Las conexiones utilizan mecanismos de autenticación para acceder a los servicios correspondientes.

Las operaciones disponibles dependen de:

- Los permisos de la cuenta utilizada.
- Las políticas de seguridad de la organización.
- La configuración del servicio.
- Las capacidades del conector.
- Las licencias aplicables.

### Errores de conexión

Un flujo puede presentar errores cuando una conexión:

- Ha expirado.
- Requiere autenticación nuevamente.
- Utiliza una cuenta sin los permisos necesarios.
- Ya no tiene acceso al recurso solicitado.

La correcta administración de las conexiones es fundamental para mantener la confiabilidad de las automatizaciones.

---

## 9. Power Automate Mobile

La aplicación móvil de Power Automate permite interactuar con automatizaciones desde dispositivos compatibles.

Entre sus funcionalidades se encuentran:

- Ejecutar flujos instantáneos.
- Proporcionar entradas personalizadas.
- Recibir notificaciones.
- Consultar información de flujos.
- Utilizar determinadas capacidades del dispositivo.

### Automatización contextual

Los dispositivos móviles aportan información que puede resultar útil para una automatización.

Por ejemplo:

- Ubicación geográfica.
- Fecha y hora.
- Identidad del usuario.
- Información introducida durante la ejecución.

La combinación de estos datos permite desarrollar procesos que se adapten al contexto en el que se ejecutan.

### Entornos de Power Platform

Los flujos se encuentran asociados a un entorno de Power Platform.

Un entorno funciona como un espacio de organización y administración de recursos.

Por este motivo, la disponibilidad de un flujo en la aplicación móvil depende también del entorno seleccionado y de los permisos del usuario.

---

## 10. Consideraciones de seguridad y privacidad

La automatización de información personal y organizacional requiere prestar atención a la seguridad y la privacidad.

### Información de ubicación

Los datos geográficos pueden revelar información sensible sobre la ubicación de una persona.

Por eso, su utilización debe responder a una necesidad concreta y respetar las políticas de privacidad aplicables.

### Información organizacional

Los datos recuperados mediante Microsoft 365 pueden incluir información sobre:

- Identidad de usuarios.
- Direcciones de correo.
- Relaciones jerárquicas.
- Información de perfiles corporativos.

El acceso y tratamiento de estos datos debe respetar los permisos y las políticas de la organización.

### Buenas prácticas

- Utilizar únicamente la información necesaria.
- Evitar incorporar datos sensibles cuando no sean indispensables.
- Revisar los permisos de las conexiones.
- Considerar quién puede ejecutar cada flujo.
- Validar los destinatarios de las comunicaciones automatizadas.
- Tener en cuenta las políticas de prevención de pérdida de datos (DLP).

---

## 11. Conceptos clave

| Concepto | Descripción |
|---|---|
| Instant Cloud Flow | Flujo que se ejecuta manualmente bajo demanda. |
| Trigger | Desencadenador que inicia un flujo. |
| Trigger Token | Información contextual disponible desde un desencadenador. |
| User Input | Información proporcionada por el usuario al ejecutar el flujo. |
| Dynamic Content | Datos obtenidos del desencadenador o de acciones anteriores. |
| Expression | Fórmula que permite realizar cálculos y transformaciones. |
| Connector | Componente de integración con aplicaciones y servicios. |
| Connection | Configuración de acceso autenticado a un servicio. |
| UPN | Identificador principal de un usuario en Microsoft Entra ID. |
| Environment | Espacio donde se organizan y administran recursos de Power Platform. |

---

## Conclusión

Power Automate permite automatizar tareas personales y organizacionales mediante flujos que combinan información contextual, entradas de usuario, contenido dinámico y servicios conectados.

Los flujos instantáneos representan una forma de automatización particularmente útil porque mantienen al usuario como responsable de decidir cuándo ejecutar un proceso, mientras delegan en la plataforma las operaciones repetitivas.

La integración con Microsoft 365 amplía estas posibilidades al permitir utilizar información de perfiles organizacionales, correo electrónico y calendarios.

El valor de estas capacidades no reside únicamente en automatizar acciones individuales, sino en **crear procesos reutilizables, adaptables y conectados con la información disponible en el entorno de trabajo**.

---

## Referencias

- [Microsoft Learn - Build flows to manage user information](https://learn.microsoft.com/en-us/training/modules/manage-user-information/)
- [Microsoft Learn - Documentación de Power Automate](https://learn.microsoft.com/en-us/power-automate/)
