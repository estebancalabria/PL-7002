# Flujos de aprobación y procesos de negocio en Power Automate

## Introducción

Microsoft Power Automate permite automatizar procesos empresariales combinando acciones automáticas, decisiones humanas y reglas de negocio.

Entre sus capacidades se encuentran dos mecanismos diferentes pero complementarios:

- **Approval Flows (flujos de aprobación):** automatizan solicitudes de autorización, revisión y toma de decisiones.
- **Business Process Flows (flujos de procesos de negocio):** guían a los usuarios a través de etapas estructuradas de un proceso empresarial.

Ambos permiten estandarizar procedimientos, mejorar la trazabilidad y reducir errores, aunque responden a necesidades diferentes.

---

# 1. Flujos de aprobación (Approval Flows)

## ¿Qué es un flujo de aprobación?

Un flujo de aprobación permite solicitar una decisión a una o varias personas y utilizar su respuesta para determinar cómo continúa un proceso automatizado.

Se utiliza cuando una actividad requiere intervención humana antes de avanzar.

Algunos ejemplos son:

- Aprobación de documentos.
- Autorización de gastos.
- Solicitudes de vacaciones.
- Revisión de contenido.
- Validación de solicitudes internas.
- Autorización de operaciones comerciales.

Los flujos de aprobación permiten reemplazar intercambios manuales de correos electrónicos por procesos estructurados, con seguimiento y registro de decisiones.

## El conector Approvals

Power Automate incluye un conector estándar denominado **Approvals**, diseñado para administrar solicitudes de aprobación.

Este conector proporciona acciones que permiten crear solicitudes, esperar respuestas y recuperar los resultados.

A diferencia de otros conectores, Approvals no dispone de desencadenadores propios.

Por lo tanto, las aprobaciones forman parte de flujos que comienzan mediante otros eventos, como:

- La creación de un documento en SharePoint.
- La incorporación de un registro en Dataverse.
- La recepción de una solicitud.
- La ejecución manual de un flujo.
- Un evento producido en otra aplicación.

### Acciones principales

| Acción | Descripción |
|---|---|
| Create an approval | Crea una solicitud de aprobación sin detener el flujo para esperar la respuesta. |
| Start and wait for an approval | Crea una solicitud y mantiene el flujo en espera hasta que se resuelva. |
| Start and wait for an approval of text | Permite que los aprobadores revisen y editen un texto antes de responder. |
| Wait for an approval | Espera la resolución de una aprobación creada previamente. |

La acción **Start and wait for an approval** es una de las más utilizadas porque combina la creación de la solicitud con la espera de su resultado.

## Funcionamiento de un flujo de aprobación

Un flujo de aprobación suele incluir tres componentes fundamentales.

### 1. Desencadenador (Trigger)

Es el evento que inicia el proceso.

Por ejemplo, la incorporación de un documento a una biblioteca de SharePoint.

### 2. Solicitud de aprobación

Power Automate genera una solicitud dirigida a uno o varios responsables.

La solicitud puede contener:

- Título.
- Descripción.
- Personas responsables de aprobar.
- Información contextual.
- Enlaces a documentos o registros.
- Opciones de respuesta.

Los aprobadores pueden recibir notificaciones por correo electrónico y gestionar las solicitudes desde el centro de aprobaciones de Power Automate o desde Microsoft Teams, según la configuración disponible.

### 3. Evaluación del resultado

Una vez resuelta la aprobación, el flujo puede utilizar el resultado para ejecutar diferentes acciones.

Por ejemplo:

- Continuar con el procesamiento de un documento aprobado.
- Mover un documento rechazado a otra carpeta.
- Enviar una notificación.
- Actualizar el estado de un registro.
- Iniciar otro proceso.

Este comportamiento se implementa mediante condiciones que evalúan las respuestas recibidas.

## Tipos de aprobación

Power Automate permite configurar distintas modalidades de aprobación.

### Approve/Reject: Everyone must approve

Todos los aprobadores deben aceptar la solicitud.

- Cada participante recibe una solicitud.
- La aprobación requiere una decisión favorable de todos.
- Un rechazo puede finalizar anticipadamente el proceso.

Es apropiado cuando una operación necesita autorización conjunta.

### Approve/Reject: First to respond

La primera respuesta determina el resultado.

- Varios usuarios pueden recibir la solicitud.
- El primero que responde resuelve la aprobación.
- No es necesario esperar al resto.

Es útil cuando cualquiera de los responsables está autorizado para tomar la decisión.

### Custom Responses

Permite definir respuestas personalizadas en lugar de limitarse a aprobar o rechazar.

Por ejemplo:

- Aprobado.
- Requiere modificaciones.
- Escalar.
- Cancelado.

Las respuestas personalizadas pueden configurarse para esperar la primera respuesta o las respuestas de todos los participantes.

Esto permite representar decisiones empresariales más complejas.

### Aprobaciones secuenciales

Las aprobaciones también pueden organizarse en una secuencia definida.

En este modelo, cada responsable recibe la solicitud después de que se complete la aprobación anterior.

Es útil cuando existen diferentes niveles de autorización.

## Contenido dinámico y condiciones

Uno de los conceptos fundamentales de Power Automate es el **contenido dinámico (Dynamic Content)**.

Permite utilizar información generada por acciones anteriores dentro del mismo flujo.

En los procesos de aprobación, algunos valores importantes son:

- **Outcome:** resultado de la aprobación.
- **Responses:** información sobre las respuestas recibidas.
- **Link to item:** vínculo al elemento que originó el proceso.
- **Identifier:** identificador de un archivo o elemento, según el conector utilizado.

El resultado de la aprobación puede evaluarse mediante una acción **Condition**.

Por ejemplo:

- Si `Outcome = Approve`, continuar con el procesamiento.
- En caso contrario, ejecutar una acción alternativa.

Es importante distinguir entre el resultado de la aprobación y los identificadores utilizados para operar sobre documentos o registros.

El resultado determina la decisión; los identificadores permiten localizar los elementos sobre los que se ejecutarán las acciones.

## Integración con SharePoint

SharePoint es uno de los servicios que pueden integrarse con los flujos de aprobación.

Una biblioteca de documentos puede funcionar como punto de entrada de un proceso de revisión.

Por ejemplo, una organización puede establecer la siguiente lógica:

- Los documentos nuevos requieren aprobación.
- Los documentos aprobados permanecen disponibles en la biblioteca.
- Los documentos rechazados se trasladan a una carpeta específica.

Este modelo combina:

- SharePoint como repositorio documental.
- Power Automate como motor de automatización.
- Approvals como mecanismo de decisión humana.

**Concepto clave:** Power Automate no reemplaza la decisión humana. Automatiza la solicitud, el seguimiento y las acciones que dependen de esa decisión.

---

# 2. Flujos de procesos de negocio (Business Process Flows)

## ¿Qué es un Business Process Flow?

Un **Business Process Flow (BPF)** es un mecanismo que permite guiar a los usuarios a través de un proceso empresarial estructurado.

A diferencia de un flujo automatizado tradicional, un BPF se presenta como una interfaz visual dentro de una aplicación basada en modelos (*model-driven app*).

Su objetivo es ayudar a que los usuarios completen las actividades necesarias siguiendo una secuencia definida.

Algunos escenarios habituales son:

- Procesos comerciales.
- Incorporación de empleados.
- Gestión de oportunidades de venta.
- Atención de clientes.
- Resolución de incidentes.
- Procesos administrativos.

Los BPF son especialmente útiles cuando un proceso requiere interacción humana y el cumplimiento de determinadas etapas.

## Diferencia entre Cloud Flows y Business Process Flows

Aunque ambos pertenecen al ecosistema de Power Platform, cumplen funciones distintas.

| Característica | Cloud Flow | Business Process Flow |
|---|---|---|
| Objetivo | Automatizar tareas y acciones | Guiar procesos empresariales |
| Ejecución | Automatizada, programada o manual | Interacción del usuario |
| Interfaz | Se ejecuta principalmente en segundo plano | Se muestra dentro de una aplicación basada en modelos |
| Estructura | Desencadenadores, acciones y condiciones | Etapas, pasos y condiciones |
| Participación humana | Opcional | Central en el avance del proceso |
| Datos | Puede integrar múltiples servicios | Utiliza Dataverse |
| Ejemplo | Enviar una aprobación cuando se crea un documento | Guiar a un usuario durante la gestión de una oportunidad comercial |

**La diferencia fundamental es que un Cloud Flow automatiza acciones, mientras que un BPF estructura y guía el trabajo de las personas.**

Ambos mecanismos pueden complementarse dentro de una misma solución empresarial.

## Microsoft Dataverse

Los Business Process Flows utilizan **Microsoft Dataverse** para almacenar y administrar la información del proceso.

Dataverse es la plataforma de datos de Microsoft Power Platform.

Permite trabajar con:

- Tablas.
- Columnas.
- Registros.
- Relaciones.
- Reglas de seguridad.
- Procesos empresariales.

Cada BPF está asociado inicialmente a una tabla de Dataverse.

Por ejemplo, un proceso comercial puede utilizar la tabla Account para representar cuentas de clientes.

La estructura de la tabla determina qué campos pueden utilizarse en las etapas correspondientes.

Un BPF también puede abarcar varias tablas relacionadas.

## Componentes de un Business Process Flow

### Etapas (Stages)

Representan los grandes momentos o fases de un proceso empresarial.

Por ejemplo:

- Calificación.
- Evaluación.
- Aprobación.
- Finalización.

Cada etapa agrupa actividades relacionadas con un objetivo específico.

Las etapas permiten visualizar el progreso general del proceso.

### Pasos (Steps)

Son los elementos que componen cada etapa.

Normalmente, cada paso está asociado a una columna de una tabla de Dataverse.

Por ejemplo, una etapa de evaluación comercial puede requerir:

- Nombre del cliente.
- Presupuesto estimado.
- Fecha de cierre.
- Categoría de oportunidad.

Los pasos pueden configurarse como obligatorios.

Cuando un paso es obligatorio, el usuario debe completar la información correspondiente antes de avanzar a la siguiente etapa.

Este mecanismo permite establecer controles sobre el avance del proceso.

### Categorías de etapas (Stage Categories)

Las etapas pueden clasificarse mediante categorías.

Por ejemplo:

- Qualify.
- Develop.
- Propose.
- Close.

Las categorías permiten agrupar etapas similares y facilitan el análisis y la elaboración de informes sobre el estado de los procesos.

### Condiciones (Conditions)

Las condiciones permiten establecer diferentes recorridos dentro de un mismo proceso.

En lugar de obligar a todos los usuarios a seguir exactamente las mismas etapas, el BPF puede adaptarse a los datos registrados.

Por ejemplo:

- Una oportunidad de alto valor requiere una evaluación adicional.
- Una oportunidad de menor valor continúa por un proceso simplificado.

Las condiciones permiten implementar lógica de negocio sin necesidad de crear procesos completamente independientes.

## Bifurcaciones (Branching)

Los Business Process Flows pueden incorporar bifurcaciones mediante condiciones lógicas.

Una bifurcación determina qué etapa corresponde ejecutar según los valores registrados durante el proceso.

Estas condiciones pueden utilizar operadores lógicos como:

- AND.
- OR.
- Comparaciones entre valores.
- Evaluaciones de campos.

Las bifurcaciones permiten construir procesos más flexibles y adaptados a diferentes escenarios.

### Restricciones importantes

Los BPF tienen determinados límites de diseño:

- Hasta 30 etapas por proceso.
- Hasta 30 pasos por etapa.
- Hasta cinco tablas diferentes por proceso.
- Hasta cinco niveles de profundidad en las bifurcaciones.
- Las condiciones de bifurcación deben basarse en pasos de la etapa inmediatamente anterior.

Estas restricciones deben considerarse al diseñar procesos empresariales complejos.

## Integración con automatizaciones

Un Business Process Flow puede combinar la interacción humana con mecanismos de automatización.

Por ejemplo, el avance de una etapa puede estar asociado con procesos que:

- Actualizan información.
- Ejecutan operaciones.
- Generan notificaciones.
- Inician otras actividades empresariales.

Históricamente, los BPF incorporaban componentes de Workflow de Dataverse.

Estos workflows clásicos representan una tecnología heredada.

Power Automate proporciona mecanismos modernos de automatización mediante flujos en la nube, aunque su integración específica con los BPF depende de las capacidades disponibles y de la configuración del entorno.

Por lo tanto, es importante distinguir entre:

- **Business Process Flow:** guía la ejecución del proceso empresarial.
- **Cloud Flow:** automatiza acciones y operaciones.
- **Workflow clásico:** mecanismo heredado de automatización de Dataverse.

## Validación, publicación y ciclo de vida

Los Business Process Flows tienen un ciclo de vida que permite controlar su disponibilidad.

### Diseño

Se definen las etapas, los pasos, las condiciones y las relaciones necesarias.

### Validación

Se comprueba que la estructura del proceso sea consistente.

La validación puede detectar:

- Etapas incompletas.
- Condiciones mal configuradas.
- Componentes sin referencias válidas.
- Errores de estructura.

### Borrador

Un BPF puede guardarse como borrador mientras continúa su desarrollo.

Los procesos en borrador no están disponibles para su utilización normal por los usuarios.

### Activación

Una vez validado, el proceso puede activarse para permitir su utilización en las aplicaciones correspondientes.

### Desactivación

Un proceso puede desactivarse sin necesidad de eliminar su definición.

Esto permite controlar su disponibilidad durante cambios o tareas de mantenimiento.

## Seguridad y permisos

Los Business Process Flows utilizan el modelo de seguridad de Dataverse.

Mediante roles de seguridad se pueden controlar permisos como:

- Crear.
- Leer.
- Actualizar.
- Eliminar.

Esto permite que diferentes grupos de usuarios tengan distintos niveles de acceso.

Por ejemplo:

- Un equipo operativo puede modificar el estado de un proceso.
- Un supervisor puede consultar su progreso.
- Un administrador puede mantener su definición.

Los permisos de acceso al BPF deben considerarse junto con los permisos sobre las tablas y registros relacionados.

## Soluciones (Solutions)

Los Business Process Flows se administran como componentes de soluciones de Power Platform.

Una solución permite agrupar elementos relacionados, como:

- Tablas de Dataverse.
- Aplicaciones.
- Flujos automatizados.
- Business Process Flows.
- Otros componentes de Power Platform.

Esto facilita la organización, el mantenimiento y la distribución de componentes entre entornos.

Los BPF se crean y administran mediante el explorador de soluciones de Power Platform.

---

# 3. ¿Cuándo utilizar cada tipo de flujo?

La elección depende principalmente de la naturaleza del proceso.

### Utilizar Approval Flows cuando:

- Se necesita solicitar una autorización.
- Una decisión humana determina cómo continúa una automatización.
- Se requiere registrar aprobaciones o rechazos.
- Es necesario coordinar decisiones entre varias personas.
- El proceso puede ejecutarse principalmente en segundo plano.

### Utilizar Business Process Flows cuando:

- Se necesita guiar a los usuarios a través de varias etapas.
- Es importante estandarizar procedimientos.
- Existen campos obligatorios para avanzar.
- El proceso depende de datos almacenados en Dataverse.
- Se requiere una experiencia visual dentro de una aplicación basada en modelos.
- Diferentes condiciones determinan recorridos alternativos.

### Utilizar ambos cuando:

Un proceso empresarial requiere tanto una secuencia estructurada de actividades como decisiones de autorización y acciones automatizadas.

Por ejemplo, un proceso comercial puede utilizar un BPF para guiar la evaluación de una oportunidad y un flujo de aprobación para solicitar autorización cuando se supera determinado importe.

---

# 4. Consideraciones sobre licencias y requisitos

Los requisitos dependen del tipo de flujo y de los servicios involucrados.

### Approval Flows

- El conector Approvals es un conector estándar.
- Su utilización está sujeta a los derechos de uso de Power Automate de la licencia correspondiente.
- La infraestructura de aprobaciones utiliza Dataverse.
- Algunas organizaciones pueden requerir configuración inicial y permisos específicos.

### Business Process Flows

- Requieren un entorno con Microsoft Dataverse.
- Necesitan tablas sobre las que definir los procesos.
- Requieren licencias que incluyan derechos de uso de BPF, como determinados planes de Power Apps, Power Automate o Dynamics 365.
- El acceso depende también de los roles de seguridad y los permisos asignados.

**Importante:** disponer de acceso a Power Automate no implica necesariamente contar con todas las capacidades, licencias o permisos necesarios para utilizar Business Process Flows.

---

# 5. Conceptos clave

- **Automatización y gestión de procesos no son lo mismo.** Power Automate permite tanto ejecutar acciones automáticas como estructurar procesos empresariales.

- **Las aprobaciones incorporan decisiones humanas a los flujos automatizados.** El sistema gestiona las solicitudes y ejecuta acciones según las respuestas.

- **Los Business Process Flows estandarizan procedimientos.** Su objetivo principal es guiar a los usuarios y asegurar el cumplimiento de las etapas definidas.

- **Dataverse es fundamental para los BPF.** Proporciona el modelo de datos y la seguridad sobre los que se construyen estos procesos.

- **Las condiciones permiten adaptar el comportamiento.** Tanto los flujos automatizados como los BPF pueden utilizar lógica condicional, aunque con mecanismos diferentes.

- **La seguridad forma parte del diseño.** No alcanza con definir un proceso: también es necesario determinar quién puede acceder a él y qué operaciones puede realizar.

- **Los distintos tipos de flujo son complementarios.** Una solución empresarial puede combinar automatización, aprobaciones y procesos guiados para resolver necesidades más complejas.

---

# Referencias

Documentación oficial de Microsoft Learn:

- [Introducción a las aprobaciones en Power Automate](https://learn.microsoft.com/es-es/power-automate/get-started-approvals)
- [Conector de aprobaciones estándar](https://learn.microsoft.com/es-es/connectors/approvals/)
- [Escenarios de aprobación en Power Automate](https://learn.microsoft.com/es-es/power-automate/approvals-howto)
- [Business Process Flows: conceptos generales](https://learn.microsoft.com/en-us/power-automate/business-process-flows-overview)
- [Crear y administrar Business Process Flows](https://learn.microsoft.com/es-es/power-automate/create-business-process-flow)
- [Bifurcaciones en Business Process Flows](https://learn.microsoft.com/es-es/power-automate/enhance-business-process-flows-branching)
