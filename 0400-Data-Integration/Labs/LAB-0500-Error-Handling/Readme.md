# LAB-0500: Error Handling in Power Automate

## Objetivo

Crear un flujo de nube que produzca un error controlado, lo detecte y ejecute un tratamiento de excepciones. Al finalizar, podremos:

- Diferenciar un error de ejecución de un error de configuración.
- Utilizar **Scope (Ámbito)** para organizar acciones.
- Configurar **Run after (Configurar ejecución posterior)**.
- Enviar una notificación mediante **Office 365 Outlook**.
- Finalizar una ejecución con **Terminate (Terminar)**.
- Consultar el historial de ejecuciones y reconocer cuándo conviene usar **Retry Policy (Directiva de reintentos)**.

**Modalidad:** laboratorio práctico individual.  
**Requisitos:** acceso a Power Automate y conexión operativa con Office 365 Outlook. No requiere Dataverse, SQL ni conectores Premium.

> **Importante:** el error de este laboratorio es intencional. No utilizaremos recursos reales ni alteraremos datos de la organización.

## 1. Crear el flujo

1. Ingresar a https://make.powerautomate.com/.
2. Verificar el entorno seleccionado.
3. Seleccionar **Crear > Flujo de nube instantáneo**.
4. Asignar el nombre `LAB-0500-Error-Handling`.
5. Seleccionar el desencadenador **Desencadenar un flujo manualmente (Manually trigger a flow)**.
6. Seleccionar **Crear**.

## 2. Agregar el ámbito de procesamiento

1. Debajo del desencadenador, seleccionar **+** para agregar una acción.
2. Buscar **Scope** (en español, **Ámbito**) dentro de las acciones integradas de **Control**.
3. Agregarlo y cambiar su nombre a `TRY - Procesamiento`.
4. Dentro de ese ámbito, agregar la acción integrada **Compose (Redactar)**, del grupo **Operaciones de datos**.
5. Cambiar su nombre a `Provocar error`.
6. En **Entradas**, seleccionar el editor de **expresiones (fx)** e ingresar:

   ```text
   div(1,0)
   ```

7. Confirmar la expresión y guardar el flujo.

**¿Qué estamos haciendo?** La expresión intenta dividir por cero. El objetivo es producir un error durante la ejecución, no introducir una configuración incorrecta que impida guardar el flujo.

> Si el diseñador rechaza la expresión antes de guardar, no continúes con una versión distinta sin validarla: el instructor deberá utilizar otra operación que falle en tiempo de ejecución en el entorno de la clase.

## 3. Crear el ámbito de manejo de errores

1. Debajo de `TRY - Procesamiento` (no dentro de él), agregar otro **Scope (Ámbito)**.
2. Cambiar su nombre a `CATCH - Manejo de errores`.
3. En el menú **…** del ámbito `CATCH - Manejo de errores`, abrir **Configurar ejecución posterior (Configure run after)**. En algunas versiones esta opción se encuentra en **Configuración**.
4. Para el ámbito `TRY - Procesamiento`, activar **Ha fallado (has failed)** y **Ha agotado el tiempo de espera (has timed out)**.
5. Desactivar **Se ha realizado correctamente (is successful)** y **Se ha omitido (is skipped)**.
6. Guardar la configuración.

**Resultado esperado:** `CATCH` solo se ejecutará cuando `TRY` falle o supere el tiempo de espera. No depende de que la acción inmediatamente anterior termine correctamente.

## 4. Enviar una notificación de error

1. **Dentro** de `CATCH - Manejo de errores`, agregar **Office 365 Outlook > Enviar un correo electrónico (V2) (Send an email (V2))**.
2. Configurar:
   - **Para:** tu propia dirección de correo corporativo.
   - **Asunto:** `LAB-0500 - Error detectado en Power Automate`.
   - **Cuerpo:**

     ```text
     Se detectó un error durante el procesamiento del flujo LAB-0500.

     Revisar el historial de ejecuciones para identificar la acción fallida.
     ```

3. Guardar el flujo.

**¿Por qué notificamos?** En una automatización empresarial, un error no debería pasar inadvertido. En este ejercicio la notificación es simple; en producción se puede enriquecer con el identificador de ejecución, fecha, acción y detalles del error, evitando exponer datos sensibles.

## 5. Finalizar explícitamente con error

1. **Dentro** de `CATCH - Manejo de errores`, después del correo, agregar la acción integrada **Terminate (Terminar)** del grupo **Control**.
2. En **Estado (Status)** seleccionar **Failed (Error)**.
3. En **Código (Code)**, si se muestra, ingresar `LAB_ERROR`.
4. En **Mensaje (Message)**, ingresar `El procesamiento falló y se envió una notificación.`.
5. Guardar.

**¿Por qué Terminate?** El correo informa el incidente, pero no debe confundirse con una ejecución correcta del proceso. `Terminate` permite marcar explícitamente la ejecución como fallida.

## 6. Probar el flujo

1. Seleccionar **Probar**.
2. Elegir la ejecución manual y continuar según el asistente.
3. Ejecutar el flujo.
4. Abrir el detalle de la ejecución.
5. Verificar:
   - `TRY - Procesamiento` muestra un error.
   - `Provocar error` es la acción que origina el fallo.
   - `CATCH - Manejo de errores` se ejecuta gracias a **Run after**.
   - El correo llega a la bandeja de entrada.
   - `Terminate` finaliza la ejecución con estado **Failed**.
6. Abrir la acción fallida y examinar el mensaje de error, las entradas y las salidas disponibles.

> Si falla el envío del correo por conexión o permisos, ese es un segundo problema distinto del error controlado. Revisar la conexión de Outlook antes de interpretar el resultado.

## 7. Explorar Retry Policy

No todos los errores se resuelven con un reintento. Una división por cero seguirá fallando aunque se repita.

1. Editar el flujo.
2. Seleccionar la acción **Enviar un correo electrónico (V2)**.
3. Abrir **Configuración (Settings)** de esa acción.
4. Buscar **Directiva de reintentos (Retry policy)**, si la acción la admite.
5. Observar las opciones disponibles, como política predeterminada, ninguna o políticas configurables.
6. **No cambiar la configuración** en este laboratorio.

**Para discutir:**

- Un fallo temporal de un servicio puede justificar un reintento.
- Un dato inválido o un permiso faltante normalmente requiere corregir la causa.
- Reintentar operaciones que generan efectos (por ejemplo, crear registros) exige considerar posibles duplicados.

## 8. Analizar el historial de ejecuciones

1. Regresar a la página de detalles del flujo.
2. Abrir el **historial de ejecuciones**.
3. Seleccionar la ejecución de prueba.
4. Identificar el estado general y el estado de cada ámbito.
5. Confirmar que la notificación no convirtió la ejecución fallida en una ejecución exitosa.

### Preguntas de repaso

1. ¿Cuál es la diferencia entre detectar un error en el historial y manejarlo durante la ejecución?
2. ¿Qué estados permite considerar **Run after**?
3. ¿Qué ventaja tiene agrupar acciones en **Scope**?
4. ¿Por qué el correo debe enviarse desde `CATCH` y no desde `TRY`?
5. ¿Por qué usamos **Terminate** con estado **Failed**?
6. ¿Por qué no sirve reintentar una división por cero?

## Resultado esperado

El flujo debe contener esta secuencia:

1. **Desencadenar un flujo manualmente**.
2. **TRY - Procesamiento**: contiene **Provocar error** (`div(1,0)`).
3. **CATCH - Manejo de errores**: configurado para ejecutarse si `TRY` falla o agota el tiempo de espera; contiene **Enviar un correo electrónico (V2)** y **Terminate**.

El resultado correcto de la prueba es **una ejecución marcada como fallida, pero con el error detectado y la notificación enviada**.

## Para profundizar (opcional)

En automatizaciones más complejas se puede agregar un ámbito `FINALLY` para realizar tareas finales, con **Run after** configurado para los resultados pertinentes de los ámbitos anteriores. No es necesario implementarlo en este laboratorio.

## Referencias oficiales

- Manejo robusto de errores: https://learn.microsoft.com/es-es/power-automate/guidance/coding-guidelines/error-handling
- Uso de ámbitos (Scope): https://learn.microsoft.com/es-es/power-automate/scopes
- Diagnóstico de errores en flujos de nube: https://learn.microsoft.com/es-es/power-automate/fix-flow-failures
