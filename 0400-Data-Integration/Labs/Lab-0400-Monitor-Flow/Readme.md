# Laboratorio: Supervisar y diagnosticar flujos en Power Automate

**Curso:** PL-7002 – Crear y administrar procesos automatizados mediante Power Automate  
**Duración estimada:** 15–20 minutos  
**Modalidad:** Laboratorio práctico

## Objetivo

Aprender a supervisar las ejecuciones de los flujos de Power Automate, identificar errores y analizar el comportamiento de cada acción.

Al finalizar el laboratorio, podrás:

- Consultar el historial de ejecuciones.
- Identificar ejecuciones correctas y fallidas.
- Analizar la duración de un flujo.
- Examinar las entradas y salidas de las acciones.
- Identificar las causas de los errores.
- Utilizar la información del historial para diagnosticar problemas.

## Requisitos previos

- Acceso a Microsoft Power Automate.
- Al menos un flujo creado previamente.
- Permisos para consultar el historial de ejecución del flujo.

**Nota:** Utilizaremos uno de los flujos desarrollados durante los laboratorios anteriores.

---

# Parte 1. Consultar el historial de ejecuciones

## Paso 1. Abrir Power Automate

1. Accedé a https://make.powerautomate.com.
2. Iniciá sesión con tu cuenta de Microsoft 365.
3. Seleccioná el entorno donde creaste tus flujos.
4. En el menú izquierdo, seleccioná **Mis flujos**.

## Paso 2. Seleccionar un flujo

1. Buscá uno de los flujos creados anteriormente.

   Por ejemplo:

   **Enviarme un recordatorio en X minutos**

2. Seleccioná el nombre del flujo.
3. Buscá la sección **Historial de ejecuciones**.

Si el flujo todavía no tiene ejecuciones, ejecutalo al menos una vez para generar información.

## Paso 3. Examinar el historial

En el historial, identificá:

- Fecha y hora de inicio.
- Estado de la ejecución.
- Duración.
- Identificador de la ejecución, si está disponible.

### Preguntas

1. ¿Cuántas veces se ejecutó el flujo?
2. ¿Cuántas ejecuciones finalizaron correctamente?
3. ¿Hay ejecuciones fallidas?
4. ¿Cuánto duró la última ejecución?

---

# Parte 2. Examinar los detalles de una ejecución

## Paso 1. Abrir una ejecución

1. En el historial, seleccioná una ejecución completada correctamente.
2. Se abrirá la vista de detalles.
3. Observá las acciones que componen el flujo.

## Paso 2. Identificar los estados

Power Automate utiliza indicadores visuales para mostrar el resultado de cada acción.

Entre los estados posibles se encuentran:

- **Correcto:** La acción se ejecutó satisfactoriamente.
- **Error:** La acción no pudo completarse.
- **Omitido:** La acción no se ejecutó porque no se cumplieron las condiciones necesarias.
- **En ejecución:** La acción todavía está procesándose.

## Paso 3. Examinar la duración

1. Seleccioná una acción del flujo.
2. Observá su duración.
3. Compará el tiempo de ejecución de las diferentes acciones.

Si utilizaste el flujo **Enviarme un recordatorio en X minutos**, identificá la acción **Retrasar**.

### Preguntas

1. ¿Qué acción consumió más tiempo?
2. ¿Cuánto tiempo permaneció el flujo en espera?
3. ¿La duración total coincide aproximadamente con el tiempo configurado?

---

# Parte 3. Examinar las entradas y salidas

## Paso 1. Seleccionar una acción

1. Dentro de los detalles de ejecución, seleccioná una acción.
2. Buscá las secciones **Entradas** y **Salidas**.
3. Expandí la información disponible.

## Paso 2. Analizar los datos

Las entradas representan la información que recibe una acción.

Las salidas representan la información que produce después de ejecutarse.

Por ejemplo, en una acción **Enviar un correo electrónico (V2)**, las entradas pueden incluir:

- Destinatario.
- Asunto.
- Cuerpo del mensaje.

En otras acciones, las salidas pueden contener identificadores, valores devueltos o información del resultado.

**Importante:** Algunas entradas y salidas pueden estar ocultas por configuraciones de seguridad o por las características del conector.

### Preguntas

1. ¿Qué información recibió la acción?
2. ¿Qué información devolvió?
3. ¿Se utilizaron valores de contenido dinámico?
4. ¿Los valores coinciden con los esperados?

---

# Parte 4. Diagnosticar una ejecución fallida

## Paso 1. Buscar una ejecución con errores

1. Regresá al historial del flujo.
2. Buscá una ejecución cuyo estado sea **Error**.
3. Seleccionala para examinar sus detalles.

Si no existen ejecuciones fallidas, podés utilizar una ejecución correcta para analizar los estados y las entradas y salidas. No es necesario provocar un error.

## Paso 2. Identificar la acción que falló

1. Localizá la acción marcada con un indicador de error.
2. Seleccionala.
3. Revisá el mensaje mostrado por Power Automate.
4. Examiná las entradas y salidas disponibles.

## Paso 3. Analizar la causa

Los errores pueden producirse por diferentes motivos:

- Conexiones inválidas o vencidas.
- Permisos insuficientes.
- Parámetros incorrectos.
- Datos faltantes.
- Recursos que no existen.
- Problemas temporales del servicio.

### Preguntas

1. ¿Qué acción produjo el error?
2. ¿Qué mensaje mostró Power Automate?
3. ¿El problema está relacionado con los datos, la configuración o la conexión?
4. ¿Qué modificación permitiría resolverlo?

---

# Parte 5. Comparar diferentes ejecuciones

## Paso 1. Seleccionar dos ejecuciones

1. Regresá al historial.
2. Abrí una ejecución anterior.
3. Registrá su estado y duración.
4. Repetí el procedimiento con otra ejecución.

## Paso 2. Comparar los resultados

Analizá:

- Diferencias en la duración.
- Diferencias en los valores de entrada.
- Acciones ejecutadas.
- Acciones omitidas o fallidas.

### Preguntas

1. ¿Todas las ejecuciones tuvieron la misma duración?
2. ¿Qué diferencias encontraste?
3. ¿Cómo puede ayudarte esta información a mejorar un flujo?

---

# Conclusiones

En este laboratorio aprendiste a supervisar y diagnosticar flujos de Power Automate utilizando el historial de ejecuciones.

Trabajaste con:

- Estados de ejecución.
- Duración de flujos y acciones.
- Entradas y salidas.
- Mensajes de error.
- Comparación de ejecuciones.

**Concepto clave:** Crear un flujo es solamente una parte de la automatización. Supervisar sus ejecuciones permite comprobar que funciona correctamente, identificar problemas y mejorar su confiabilidad.
