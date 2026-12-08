# Laboratorio: Crear un flujo instantáneo que reciba información del usuario

**Curso:** PL-7002 – Crear y administrar procesos automatizados mediante Power Automate  
**Duración estimada:** 15–20 minutos  
**Modalidad:** Laboratorio práctico

## Objetivo

Crear un flujo instantáneo que permita al usuario indicar cuántos minutos desea esperar antes de recibir un recordatorio por correo electrónico.

El flujo utilizará ese valor para establecer dinámicamente el tiempo de espera.

Al finalizar el laboratorio, podrás:

- Crear un flujo de nube instantáneo.
- Agregar parámetros de entrada al desencadenador.
- Utilizar contenido dinámico.
- Configurar una acción de espera.
- Ejecutar un flujo proporcionando información.
- Comprobar los resultados de la ejecución.

## Requisitos previos

- Acceso a Microsoft Power Automate.
- Acceso a Outlook de Microsoft 365.
- Una cuenta profesional o educativa de Microsoft 365.

---

# Parte 1. Crear el flujo instantáneo

## Paso 1. Crear un nuevo flujo

1. Accedé a [Power Automate](https://make.powerautomate.com).
2. En el menú izquierdo, seleccioná **Crear**.
3. Seleccioná **Flujo de nube instantáneo**.
4. Ingresá el siguiente nombre:

   **Enviarme un recordatorio en X minutos**

5. Seleccioná el desencadenador **Desencadenar un flujo manualmente**.
6. Seleccioná **Crear**.

## Paso 2. Agregar un parámetro de entrada

Vamos a permitir que el usuario indique cuántos minutos desea esperar antes de recibir el recordatorio.

1. Seleccioná el desencadenador **Desencadenar un flujo manualmente**.
2. Hacé clic en **Agregar una entrada**.
3. Seleccioná el tipo **Número**.
4. Configurá los siguientes valores:

   - **Nombre:** Tiempo
   - **Descripción:** Ingresá el tiempo de espera en minutos.

Este parámetro permitirá que cada ejecución utilice un tiempo diferente sin necesidad de modificar el flujo.

## Paso 3. Agregar una acción de espera

1. Debajo del desencadenador, seleccioná **+**.
2. Buscá la acción **Retrasar** del conector **Programación**.
3. Agregá la acción al flujo.
4. Configurá los siguientes campos:

   **Recuento:** Seleccioná el ícono del rayo y elegí **Tiempo** desde el contenido dinámico.

   **Unidad:** Minuto.

De esta manera, el flujo esperará la cantidad de minutos indicada por el usuario.

## Paso 4. Agregar una acción para enviar un correo

1. Debajo de la acción **Retrasar**, seleccioná **+**.
2. Buscá el conector **Office 365 Outlook**.
3. Seleccioná **Enviar un correo electrónico (V2)**.
4. Configurá los campos:

   **Para:** Tu propia dirección de correo electrónico.

   **Asunto:** Recordatorio de Power Automate

   **Cuerpo:**

   Tu recordatorio se ha ejecutado correctamente.

   El tiempo de espera configurado fue de **Tiempo** minutos.

5. En el cuerpo del correo, reemplazá la palabra **Tiempo** por el parámetro **Tiempo** disponible en el contenido dinámico.

**Importante:** El correo debe enviarse exclusivamente a tu propia cuenta.

## Paso 5. Guardar el flujo

1. Seleccioná **Guardar**.
2. Verificá que Power Automate confirme que el flujo se guardó correctamente.

---

# Parte 2. Ejecutar el flujo

## Paso 1. Abrir el flujo

1. En Power Automate, seleccioná **Mis flujos**.
2. Buscá **Enviarme un recordatorio en X minutos**.
3. Abrí el flujo.
4. Seleccioná **Ejecutar**.

## Paso 2. Proporcionar el valor de entrada

Al ejecutar el flujo, Power Automate solicitará el valor del parámetro **Tiempo**.

1. Ingresá el valor **1**.
2. Seleccioná **Ejecutar flujo**.
3. Esperá aproximadamente un minuto.

El flujo utilizará el valor ingresado para determinar cuánto tiempo debe esperar antes de enviar el correo.

## Paso 3. Comprobar el resultado

1. Abrí Outlook.
2. Buscá el correo con el asunto **Recordatorio de Power Automate**.
3. Verificá que el mensaje indique que el tiempo de espera fue de **1 minuto**.

### Resultado esperado

El flujo espera un minuto y luego envía un correo electrónico a tu propia cuenta.

---

# Parte 3. Probar diferentes valores de entrada

Vamos a comprobar que podemos modificar el comportamiento del flujo sin editar su definición.

1. Regresá a Power Automate.
2. Abrí **Enviarme un recordatorio en X minutos**.
3. Seleccioná **Ejecutar**.
4. Esta vez, ingresá **2** en el parámetro **Tiempo**.
5. Ejecutá el flujo.
6. Esperá aproximadamente dos minutos.
7. Comprobá que recibiste un nuevo correo electrónico.

### Preguntas para analizar

1. ¿Fue necesario modificar el flujo para cambiar el tiempo de espera?
2. ¿Qué acción utiliza el valor proporcionado por el usuario?
3. ¿Qué diferencia existe entre ingresar un valor fijo y utilizar contenido dinámico?
4. ¿Qué otras situaciones podrían beneficiarse de un flujo que reciba parámetros al ejecutarse?

---

# Conclusiones

En este laboratorio creaste un flujo instantáneo que permite al usuario proporcionar información durante su ejecución.

Aprendiste a:

- Agregar parámetros de entrada al desencadenador.
- Utilizar esos parámetros como contenido dinámico.
- Configurar tiempos de espera variables.
- Ejecutar un mismo flujo con diferentes valores.
- Enviar recordatorios mediante Outlook.

**Concepto clave:** Los parámetros de entrada permiten que un mismo flujo se comporte de manera diferente en cada ejecución, sin necesidad de modificar su diseño.
