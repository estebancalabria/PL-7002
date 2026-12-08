# Laboratorio: Crear tareas en Microsoft Planner a partir de registros de Dataverse

**Curso:** PL-7002 – Crear y administrar procesos automatizados mediante Power Automate  
**Duración estimada:** 30–40 minutos  
**Modalidad:** Laboratorio práctico

## Objetivo

Crear un flujo automatizado que detecte cuándo se agrega un nuevo registro a una tabla de Microsoft Dataverse y genere automáticamente una tarea en Microsoft Planner.

Al finalizar el laboratorio, podrás:

- Crear una tabla personalizada en Microsoft Dataverse.
- Configurar un flujo de nube automatizado.
- Utilizar desencadenadores basados en eventos.
- Integrar Dataverse con Microsoft Planner.
- Utilizar contenido dinámico entre diferentes servicios.
- Insertar registros manualmente en Dataverse.
- Verificar la ejecución automática de un flujo.

## Requisitos previos

- Acceso a Microsoft Power Automate.
- Acceso a Microsoft Power Apps.
- Un entorno de Power Platform con Dataverse habilitado.
- Permisos para crear tablas y registros en Dataverse.
- Acceso a Microsoft Planner.
- Permisos para crear un plan básico de Planner en un grupo de Microsoft 365.

---

# Parte 1. Crear una tabla en Microsoft Dataverse

## Paso 1. Acceder a Dataverse

1. Ingresá a *Se ha eliminado un vínculo potencialmente inseguro*.
2. Iniciá sesión con tu cuenta de Microsoft 365.
3. Seleccioná el entorno de trabajo.
4. En el menú izquierdo, seleccioná **Tablas**.

## Paso 2. Crear una nueva tabla

1. Seleccioná **Nueva tabla**.
2. Elegí la opción para crear una tabla desde cero.
3. Configurá el nombre:

   **Solicitudes**

4. Configurá la columna principal con el nombre:

   **Nombre**

5. Creá la tabla.

## Paso 3. Agregar columnas

Agregá las siguientes columnas:

| Nombre | Tipo de dato |
|---|---|
| Nombre | Texto (columna principal) |
| Descripción | Texto |
| Prioridad | Texto |

Para agregar cada columna:

1. Abrí la tabla **Solicitudes**.
2. Seleccioná **Nueva columna**.
3. Ingresá el nombre.
4. Seleccioná el tipo de dato.
5. Guardá la columna.

**Nota:** La columna principal y otras columnas del sistema se crean automáticamente. No es necesario volver a crearlas.

## Paso 4. Verificar la tabla

Comprobá que la tabla **Solicitudes** contiene las tres columnas definidas.

Por el momento, no agregues registros.

---

# Parte 2. Preparar Microsoft Planner

## Paso 1. Abrir Microsoft Planner

1. Accedé a *Se ha eliminado un vínculo potencialmente inseguro*.
2. Iniciá sesión con tu cuenta de Microsoft 365.
3. Seleccioná **Nuevo plan**.
4. Creá un plan básico con el nombre:

   **Solicitudes PL-7002**

5. Seleccioná un grupo de Microsoft 365 al que tengas acceso o creá uno si tu organización lo permite.
6. Confirmá la creación del plan.

**Importante:** El plan debe ser compatible con el conector de Microsoft Planner utilizado por Power Automate.

## Paso 2. Verificar el plan

1. Abrí **Solicitudes PL-7002**.
2. Comprobá que podés visualizar el tablero de tareas.
3. Identificá el depósito predeterminado donde se crearán las tareas.

No es necesario crear ninguna tarea manualmente.

---

# Parte 3. Crear un flujo automatizado

## Paso 1. Crear el flujo

1. Accedé a [Power Automate](https://make.powerautomate.com).
2. Seleccioná el mismo entorno donde creaste la tabla de Dataverse.
3. En el menú izquierdo, seleccioná **Crear**.
4. Seleccioná **Flujo de nube automatizado**.
5. Ingresá el nombre:

   **Crear tarea en Planner desde Dataverse**

6. Buscá el desencadenador de **Microsoft Dataverse**:

   **Cuando se agrega, modifica o elimina una fila**

7. Seleccioná **Crear**.

## Paso 2. Configurar el desencadenador

Seleccioná el desencadenador y configurá:

| Campo | Valor |
|---|---|
| Tipo de cambio | Agregado |
| Nombre de tabla | Solicitudes |
| Ámbito | Organización |

### ¿Qué significa esta configuración?

- **Agregado:** El flujo se ejecuta cuando se crea un nuevo registro.
- **Solicitudes:** Es la tabla que Power Automate supervisará.
- **Organización:** El desencadenador puede detectar registros creados por usuarios de la organización, dentro de los permisos y el ámbito correspondientes.

**Importante:** Verificá que el seguimiento de cambios esté habilitado para la tabla si el desencadenador lo requiere. Esta configuración se encuentra entre las propiedades de la tabla en Dataverse.

## Paso 3. Agregar una acción de Planner

1. Debajo del desencadenador, seleccioná **+**.
2. Seleccioná **Agregar una acción**.
3. Buscá **Microsoft Planner**.
4. Seleccioná **Crear una tarea**.
5. Si se solicita, iniciá sesión con tu cuenta de Microsoft 365.

## Paso 4. Configurar la tarea

Configurá los siguientes campos:

| Campo | Valor |
|---|---|
| Id. de grupo | Grupo asociado al plan |
| Id. de plan | Solicitudes PL-7002 |
| Título | Nombre (contenido dinámico de Dataverse) |
| Id. de depósito | Depósito predeterminado del plan (opcional) |

### Incorporar contenido dinámico

1. Seleccioná el campo **Título**.
2. Hacé clic en el ícono del rayo para abrir **Contenido dinámico**.
3. Buscá la columna **Nombre** correspondiente al desencadenador de Dataverse.
4. Seleccionala.

De esta manera, el título de la tarea se obtendrá automáticamente del registro insertado en Dataverse.

Por ejemplo, si creamos una solicitud llamada **Revisar documentación**, Planner generará una tarea con ese mismo título.

## Paso 5. Guardar el flujo

1. Seleccioná **Guardar**.
2. Verificá que Power Automate no muestre errores de configuración.
3. Comprobá que el flujo esté activado.

---

# Parte 4. Insertar un registro en Dataverse

Ahora vamos a provocar el evento que desencadena automáticamente el flujo.

## Paso 1. Abrir la tabla

1. Regresá a *Se ha eliminado un vínculo potencialmente inseguro*.
2. Seleccioná el entorno donde creaste la tabla.
3. Accedé a **Tablas**.
4. Abrí **Solicitudes**.
5. Accedé a la sección de datos de la tabla.

## Paso 2. Crear un registro

1. Seleccioná la opción para agregar una nueva fila.
2. Ingresá los siguientes valores:

| Campo | Valor |
|---|---|
| Nombre | Revisar documentación |
| Descripción | Revisar la documentación del proyecto |
| Prioridad | Alta |

3. Guardá el registro.

### ¿Qué debería suceder?

Al guardar la fila:

1. Dataverse registra una nueva solicitud.
2. El desencadenador detecta la incorporación.
3. Power Automate inicia automáticamente el flujo.
4. La acción de Planner crea una nueva tarea.

**No es necesario ejecutar manualmente el flujo desde Power Automate.**

---

# Parte 5. Verificar la ejecución del flujo

## Paso 1. Revisar Power Automate

1. Regresá a Power Automate.
2. Seleccioná **Mis flujos**.
3. Abrí **Crear tarea en Planner desde Dataverse**.
4. Accedé al historial de ejecuciones.
5. Buscá la ejecución correspondiente al registro recién creado.

La ejecución puede tardar algunos minutos en aparecer.

## Paso 2. Examinar los resultados

1. Abrí la ejecución.
2. Verificá que el desencadenador de Dataverse se haya ejecutado correctamente.
3. Expandí la acción **Crear una tarea**.
4. Examiná sus entradas y salidas.

Comprobá que el título enviado a Planner sea:

**Revisar documentación**

---

# Parte 6. Verificar el resultado en Microsoft Planner

## Paso 1. Abrir el plan

1. Accedé a *Se ha eliminado un vínculo potencialmente inseguro*.
2. Abrí el plan **Solicitudes PL-7002**.
3. Buscá la tarea:

   **Revisar documentación**

## Paso 2. Comprobar la tarea

Verificá que:

- La tarea aparece en el plan correcto.
- El título coincide con el nombre de la solicitud.
- La tarea se creó automáticamente.
- No fue necesario agregarla manualmente desde Planner.

### Resultado esperado

Al insertar un registro en la tabla **Solicitudes** de Dataverse, Power Automate crea automáticamente una tarea en Microsoft Planner con el mismo nombre.

---

# Parte 7. Probar con un segundo registro

Vamos a comprobar que el flujo funciona con diferentes datos.

## Paso 1. Agregar otra solicitud

Regresá a Dataverse e insertá una nueva fila:

| Campo | Valor |
|---|---|
| Nombre | Preparar informe mensual |
| Descripción | Preparar el informe de actividades del mes |
| Prioridad | Media |

Guardá el registro.

## Paso 2. Verificar el resultado

1. Esperá a que se ejecute el flujo.
2. Abrí Microsoft Planner.
3. Comprobá que aparece una nueva tarea:

   **Preparar informe mensual**

4. Verificá que la tarea anterior continúa disponible.

### Preguntas para analizar

1. ¿Qué evento desencadena el flujo?
2. ¿Cuál es la diferencia entre este flujo y los flujos instantáneos de los laboratorios anteriores?
3. ¿Qué información obtiene Power Automate desde Dataverse?
4. ¿Cómo se utiliza el contenido dinámico para crear la tarea?
5. ¿Qué sucedería si modificáramos una solicitud existente en lugar de crear una nueva?
6. ¿Qué sucedería si elimináramos un registro de Dataverse?

---

# Conclusiones

En este laboratorio creaste una automatización que conecta Microsoft Dataverse con Microsoft Planner.

Aprendiste a:

- Crear tablas personalizadas en Dataverse.
- Insertar registros manualmente.
- Configurar desencadenadores basados en eventos.
- Crear flujos de nube automatizados.
- Utilizar contenido dinámico entre diferentes servicios.
- Crear tareas automáticamente en Planner.
- Verificar los resultados mediante el historial de ejecuciones.

**Concepto clave:** Los flujos automatizados permiten reaccionar ante eventos que ocurren en aplicaciones y servicios, sin necesidad de que un usuario inicie manualmente la ejecución.
