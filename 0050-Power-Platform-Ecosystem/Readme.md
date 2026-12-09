# Microsoft Power Platform: introducción al ecosistema


## Objetivos

Al finalizar esta introducción, podrás:

- Explicar qué es Microsoft Power Platform y por qué resulta relevante para las organizaciones.
- Diferenciar las funciones de Power Apps, Power Automate, Power BI, Power Pages y Copilot Studio.
- Reconocer el papel de Dataverse, los conectores, los entornos y las soluciones.
- Identificar oportunidades de automatización y comprender cuándo conviene utilizar herramientas *no-code*, *low-code* o desarrollo tradicional.
- Ubicar los principales portales de trabajo y administración.

## 1. ¿Por qué necesitamos estas herramientas?

En muchas organizaciones, un proceso aparentemente sencillo atraviesa varias aplicaciones: alguien recibe un correo, descarga un archivo, actualiza una planilla, consulta una base de datos, solicita una aprobación y comunica el resultado. Cada paso manual consume tiempo, puede introducir errores y dificulta saber en qué estado se encuentra el trabajo.

La transformación digital no consiste solamente en reemplazar papel por pantallas. También implica **conectar información, personas y decisiones** para que los procesos sean más consistentes, visibles y escalables.

Las plataformas de automatización y desarrollo visual permiten:

- **Reducir tareas repetitivas:** copiar datos, enviar avisos o preparar reportes periódicos.
- **Conectar sistemas:** aprovechar información de Microsoft 365 y otros servicios.
- **Estandarizar procesos:** definir reglas y pasos que se ejecuten de manera consistente.
- **Mejorar la trazabilidad:** conocer cuándo se ejecutó un flujo y qué ocurrió.
- **Acercar la tecnología al negocio:** permitir que analistas y especialistas de procesos participen directamente en la creación de soluciones.
- **Liberar tiempo para el análisis:** dedicar menos esfuerzo a mover información y más a interpretarla y tomar decisiones.

**Idea central:** no se trata de automatizar todo, sino de identificar tareas y decisiones donde la automatización aporta valor real. Un proceso confuso o mal diseñado no mejora automáticamente por ejecutarse más rápido.

## 2. ¿Qué es Microsoft Power Platform?

**Microsoft Power Platform** es una familia de productos *low-code* para crear aplicaciones, automatizar procesos, analizar datos, construir sitios web y desarrollar agentes. Sus herramientas pueden utilizarse por separado o combinarse en soluciones de negocio.

| Producto | Pregunta que ayuda a responder | Función principal |
|---|---|---|
| **Power Apps** | ¿Cómo capturamos y consultamos información? | Crear aplicaciones empresariales. |
| **Power Automate** | ¿Cómo hacemos que el proceso se ejecute? | Automatizar tareas y flujos de trabajo. |
| **Power BI** | ¿Qué nos dicen los datos? | Analizar y visualizar información. |
| **Power Pages** | ¿Cómo interactúan usuarios externos con nuestros servicios? | Crear sitios web empresariales. |
| **Copilot Studio** | ¿Cómo construimos agentes que asistan y ejecuten tareas? | Diseñar agentes y flujos de agentes. |
| **Microsoft Dataverse** | ¿Dónde estructuramos y protegemos los datos del negocio? | Plataforma de datos con tablas, relaciones y seguridad. |

Dataverse es una capacidad transversal de datos, no simplemente otra aplicación del mismo tipo que Power Apps. Tampoco es obligatorio usarlo en todas las soluciones: un flujo puede trabajar con SharePoint, Excel, SQL u otros servicios.

Documentación oficial: https://learn.microsoft.com/es-es/power-platform/

## 3. Componentes principales

### 3.1 Power Apps: aplicaciones para trabajar con datos

Power Apps permite crear interfaces para ingresar, consultar y modificar información sin construir desde cero toda una aplicación tradicional.

Dos enfoques frecuentes:

- **Aplicaciones de lienzo (canvas apps):** se diseña la experiencia visual y se conectan los datos necesarios.
- **Aplicaciones basadas en modelos (model-driven apps):** la experiencia se organiza alrededor del modelo de datos de Dataverse, con formularios, vistas y procesos.

**Ejemplo:** una aplicación interna para registrar solicitudes comerciales, consultar su estado y actualizar información.

Portal: https://make.powerapps.com/

Documentación: https://learn.microsoft.com/es-es/power-apps/

### 3.2 Power Automate: automatización de procesos

Power Automate permite construir flujos que responden a eventos, se ejecutan manualmente o siguen una programación. Un flujo combina **desencadenadores (triggers)**, **acciones (actions)**, conexiones y lógica de control.

Tipos de automatización relevantes:

- **Flujos de nube automatizados:** reaccionan a eventos, como la creación de un archivo.
- **Flujos instantáneos:** se inician bajo demanda, por ejemplo desde un botón.
- **Flujos programados:** se ejecutan según una frecuencia u horario.
- **Flujos de escritorio:** automatizan interacciones con aplicaciones e interfaces mediante RPA.

**Ejemplo:** al recibir un documento en SharePoint, iniciar una aprobación y notificar la decisión.

Portal: https://make.powerautomate.com/

Documentación: https://learn.microsoft.com/es-es/power-automate/

### 3.3 Power BI: análisis y visualización

Power BI permite conectar, transformar, modelar y visualizar datos para construir informes que apoyen decisiones. Su valor no está solamente en producir gráficos, sino en facilitar el seguimiento de indicadores y la exploración de información.

**Ejemplo:** analizar el volumen de solicitudes, los tiempos de resolución y los casos pendientes.

Power Automate puede complementar ese proceso automatizando tareas alrededor de los datos e informes. Las operaciones disponibles dependen del conector, los permisos, la capacidad y las licencias.

Servicio web: https://app.powerbi.com/

Documentación: https://learn.microsoft.com/es-es/power-bi/

### 3.4 Power Pages: experiencias web externas

Power Pages permite crear sitios web empresariales orientados, por ejemplo, a clientes, proveedores o socios. Puede utilizar Dataverse como plataforma de datos y aplicar mecanismos de acceso y seguridad.

**Ejemplo:** un portal donde proveedores consultan el estado de sus solicitudes.

Portal: https://make.powerpages.microsoft.com/

Documentación: https://learn.microsoft.com/es-es/power-pages/

### 3.5 Microsoft Copilot Studio: agentes

Copilot Studio permite diseñar agentes que conversan con usuarios, consultan información y utilizan herramientas o flujos para realizar tareas, según su configuración.

Un agente no es lo mismo que un flujo convencional: el agente puede interpretar una solicitud y seleccionar una respuesta o herramienta; el flujo ejecuta una secuencia de pasos definida. Ambos enfoques pueden complementarse.

**Ejemplo:** un agente que recibe una consulta sobre una solicitud y utiliza una acción para consultar su estado.

Portal: https://copilotstudio.microsoft.com/

Documentación: https://learn.microsoft.com/es-es/microsoft-copilot-studio/

### 3.6 Microsoft Dataverse: datos empresariales compartidos

Dataverse permite almacenar datos en **tablas**, con **columnas**, **relaciones**, reglas y controles de seguridad. Facilita que distintas aplicaciones y procesos trabajen sobre un modelo de datos común.

**Ejemplo:** una tabla de oportunidades comerciales utilizada por una aplicación de Power Apps y por flujos de Power Automate.

Conceptos iniciales:

- **Tabla:** conjunto de registros de una entidad de negocio.
- **Columna:** atributo de cada registro.
- **Relación:** vínculo entre tablas.
- **Rol de seguridad:** permisos para acceder y operar sobre datos.

Dataverse no equivale a Excel ni es un requisito universal de Power Automate. Su uso y las operaciones disponibles pueden requerir licencias y permisos específicos.

Administración y creación de tablas: https://make.powerapps.com/

Documentación: https://learn.microsoft.com/es-es/power-apps/maker/data-platform/

## 4. Conceptos que conectan todo el ecosistema

### Conectores y conexiones

Un **conector** ofrece desencadenadores y acciones para interactuar con un servicio, como Outlook, SharePoint, Teams, SQL o Dataverse. Una **conexión** representa la configuración y autenticación que permite utilizar ese servicio.

No todos los conectores tienen las mismas condiciones de uso: existen conectores estándar y Premium, además de conectores personalizados. Tener acceso a una aplicación no garantiza que se pueda utilizar cualquier acción desde un flujo.

### Entornos

Un **entorno** es un espacio de Power Platform donde se organizan recursos como aplicaciones, flujos, conexiones y, cuando está disponible, Dataverse. Las organizaciones pueden separar desarrollo, pruebas y producción, o distintos equipos y necesidades.

Antes de crear recursos, conviene comprobar **en qué entorno estamos trabajando**.

### Soluciones

Las **soluciones** permiten agrupar componentes relacionados y gestionar su ciclo de vida, por ejemplo para trasladarlos entre entornos. Son importantes cuando una automatización deja de ser un experimento individual y pasa a formar parte de un proceso empresarial mantenido por un equipo.

### Seguridad, gobierno y licencias

Una solución empresarial necesita considerar:

- Quién puede crear, modificar, ejecutar y administrar los recursos.
- Qué identidad y conexiones se utilizan para acceder a los datos.
- Qué información puede salir de un sistema hacia otro.
- Cómo se supervisan ejecuciones y errores.
- Qué licencias, créditos, capacidad o conectores Premium requiere.

**Importante:** que una acción aparezca en el diseñador no significa necesariamente que esté habilitada para todos los usuarios. La disponibilidad real depende de licencias, permisos, políticas y configuración del entorno.

Centro de administración: https://admin.powerplatform.microsoft.com/

Documentación de administración: https://learn.microsoft.com/es-es/power-platform/admin/

## 5. No-code, low-code y desarrollo tradicional

**No-code** describe la creación de soluciones mediante interfaces visuales, configuraciones y componentes predefinidos, sin escribir código de programación tradicional para la mayor parte del trabajo.

**Low-code** combina ese enfoque visual con expresiones, fórmulas, consultas, APIs o código cuando hace falta mayor flexibilidad. Power Platform se presenta principalmente como una plataforma **low-code**.

| Enfoque | Característica | Ejemplo |
|---|---|---|
| **No-code** | Configurar componentes visuales | Flujo que envía una notificación al crearse un archivo. |
| **Low-code** | Añadir lógica y expresiones | Flujo que filtra registros, calcula valores y maneja errores. |
| **Código tradicional** | Implementar lógica y arquitectura a medida | Servicio personalizado que procesa transacciones mediante APIs. |

La frontera no es absoluta. Un flujo puede comenzar sin código y necesitar expresiones o integración técnica a medida al crecer.

### ¿Por qué importa?

- **Velocidad:** facilita probar una idea y construir un primer resultado.
- **Participación del negocio:** quienes conocen el proceso pueden intervenir directamente en su diseño.
- **Reutilización:** conectores y componentes evitan implementar cada integración desde cero.
- **Colaboración:** analistas y desarrolladores pueden trabajar sobre una misma solución.
- **Evolución:** una automatización sencilla puede convertirse en un proceso gobernado y mantenible.

Pero **no-code no significa ausencia de diseño técnico**. Siguen siendo necesarias decisiones sobre calidad de datos, seguridad, permisos, excepciones, costos, mantenimiento y responsabilidad por los resultados.

## 6. Un ejemplo de solución de extremo a extremo

Imaginemos un proceso de aprobación de solicitudes:

1. **Power Apps** ofrece un formulario para ingresar una solicitud.
2. **Dataverse** almacena los datos y su estado.
3. **Power Automate** inicia una aprobación según las reglas del negocio.
4. **Outlook o Teams** notifica a las personas involucradas.
5. **Power Automate** actualiza el estado según el resultado.
6. **Power BI** permite analizar cantidades, demoras y tendencias.
7. Opcionalmente, **Copilot Studio** permite consultar el estado mediante un agente.

Este ejemplo es conceptual: no todas las piezas son obligatorias ni están incluidas automáticamente en una misma licencia. Una versión más sencilla podría utilizar Microsoft Lists o SharePoint en lugar de Dataverse.

### Aplicación al trabajo de un analista de datos

Un analista puede utilizar Power Automate para recibir archivos, validar condiciones, registrar incidencias, iniciar aprobaciones, distribuir resultados y programar avisos. Así, el análisis deja de depender exclusivamente de tareas manuales repetidas.

La pregunta útil no es **«¿qué herramienta puedo usar?»**, sino **«¿qué proceso quiero mejorar y qué combinación mínima de herramientas lo resuelve?»**.

## 7. Portales y sitios web principales

Las siguientes direcciones se muestran completas para facilitar su identificación y acceso directo.

| Servicio | URL |
|---|---|
| Documentación de Power Platform | https://learn.microsoft.com/es-es/power-platform/ |
| Power Apps | https://make.powerapps.com/ |
| Power Automate | https://make.powerautomate.com/ |
| Power BI (servicio) | https://app.powerbi.com/ |
| Power Pages | https://make.powerpages.microsoft.com/ |
| Copilot Studio | https://copilotstudio.microsoft.com/ |
| Administración de Power Platform | https://admin.powerplatform.microsoft.com/ |
| Microsoft 365 | https://www.microsoft365.com/ |
| Centro de administración de Microsoft 365 | https://admin.microsoft.com/ |
| Microsoft Learn | https://learn.microsoft.com/ |

**Nota:** algunos portales redirigen según la cuenta, región o experiencia actual. El acceso a cada producto depende de los permisos y las licencias asignadas. Dataverse se administra habitualmente desde las experiencias de Power Apps y Power Platform, no desde un portal independiente de uso general.

## 8. Productos y servicios relacionados

Power Platform no funciona de manera aislada. Suele integrarse con:

- **Microsoft 365:** Outlook, Excel, Teams, SharePoint, Microsoft Lists y Planner.
- **Microsoft Dynamics 365:** aplicaciones de negocio para ventas, servicio y otras operaciones.
- **Microsoft Azure:** servicios de integración, almacenamiento, bases de datos, APIs e inteligencia artificial.
- **Microsoft Fabric:** plataforma de datos y análisis que puede complementar los escenarios de Power BI.
- **AI Builder:** capacidades de IA integrables en aplicaciones y flujos, por ejemplo para procesamiento de documentos y extracción de información; su uso puede requerir capacidad o créditos.
- **Power Fx:** lenguaje de fórmulas low-code utilizado en experiencias de Power Platform.
- **Conectores de terceros:** integración con servicios externos, cuando existen conectores compatibles y están autorizados.

Estas herramientas amplían las posibilidades, pero no es necesario conocerlas todas para comenzar a automatizar procesos útiles.

## 9. Más allá de Microsoft: otras plataformas de automatización

El enfoque visual de automatización no es exclusivo de Power Platform. Existen alternativas y herramientas complementarias como **Zapier**, **Make** y **n8n**. Comparten la idea de conectar sistemas y ejecutar tareas mediante flujos, aunque difieren en arquitectura, integración, gobierno, licenciamiento y posibilidades de extensión.

### n8n

**n8n** es una plataforma de automatización de flujos de trabajo que combina nodos visuales, integraciones y capacidades de IA. Permite utilizar un servicio administrado en la nube o alojar la plataforma en infraestructura propia (*self-hosted*). Su licencia se describe como *fair-code*, lo que no debe confundirse automáticamente con software de código abierto bajo una licencia OSI.

- Sitio web: https://n8n.io/
- Documentación: https://docs.n8n.io/
- Opciones de despliegue: https://docs.n8n.io/deploy/

**¿Por qué mencionarla?** Porque aprender los conceptos de desencadenadores, acciones, condiciones, datos, credenciales y monitoreo desarrolla habilidades transferibles entre distintas plataformas. Power Automate es especialmente relevante en organizaciones que trabajan con Microsoft 365 y Power Platform; n8n puede ser interesante cuando se buscan otros modelos de integración, despliegue o control técnico.

La elección de una plataforma debe responder a las necesidades del proceso, no solamente a la popularidad de la herramienta.

## 10. Ideas clave para recordar

1. **Power Platform es un ecosistema**, no una única aplicación.
2. **Power Apps crea experiencias; Power Automate ejecuta procesos; Power BI ayuda a analizar resultados.**
3. **Dataverse organiza datos**, pero no es obligatorio en todas las automatizaciones.
4. **Los conectores unen sistemas**, mientras que las conexiones y permisos determinan cómo se accede a ellos.
5. **No-code y low-code reducen barreras**, pero no eliminan la necesidad de diseñar, probar, proteger y mantener soluciones.
6. **Automatizar tiene sentido cuando mejora un proceso real**, no cuando simplemente reemplaza clics manuales.

## Referencias oficiales y lecturas recomendadas

- Microsoft Power Platform: https://learn.microsoft.com/es-es/power-platform/
- Introducción para desarrolladores: https://learn.microsoft.com/es-es/power-platform/developer/get-started
- Ruta de aprendizaje Power Platform Fundamentals: https://learn.microsoft.com/es-es/training/paths/pl-900-power-platform-fundamentals/
- Administración de Power Platform: https://learn.microsoft.com/es-es/power-platform/admin/
- Documentación de n8n: https://docs.n8n.io/

---

**Siguiente módulo:** `0100-Getting-Started/` — fundamentos de Power Automate.
