# Laboratorio: Crear un flujo instantáneo utilizando información del dispositivo

**Curso:** PL-7002 – Crear y administrar procesos automatizados mediante Power Automate  
**Duración estimada:** 30–40 minutos  
**Modalidad:** Laboratorio práctico

## Objetivo

Crear un flujo instantáneo de Power Automate que utilice información proporcionada automáticamente por un dispositivo móvil, incluyendo ubicación geográfica, fecha, hora e información del usuario.

El flujo enviará un correo electrónico con los datos obtenidos a la misma persona que lo ejecuta.

Al finalizar el laboratorio, podrás:

- Crear un flujo de nube instantáneo.
- Utilizar tokens del desencadenador.
- Incorporar contenido dinámico en un correo electrónico.
- Ejecutar flujos desde Power Automate Mobile.
- Analizar los resultados de una ejecución.
- Identificar información faltante o no disponible.

## Requisitos previos

- Acceso a Microsoft Power Automate.
- Acceso a Outlook de Microsoft 365.
- Aplicación Power Automate Mobile instalada en un dispositivo Android o iOS.
- Una cuenta profesional o educativa de Microsoft 365.
- Permisos para acceder a la ubicación del dispositivo.

---

# Parte 1. Crear el flujo instantáneo

## Paso 1. Crear un nuevo flujo

1. Accedé a [Power Automate](https://make.powerautomate.com).
2. En el menú izquierdo, seleccioná **Crear**.
3. Seleccioná **Flujo de nube instantáneo**.
4. Ingresá el siguiente nombre:

   **Informe de información del dispositivo**

5. Seleccioná el desencadenador:
   
     **Herramientas Integradas**- > **Desencadenar un flujo manualmente**.

7. Hacé clic en **Crear**.

## Paso 2. Agregar una acción para enviar un correo

1. Debajo del desencadenador, seleccioná **+** para agregar una acción.
2. Buscá el conector **Office 365 Outlook**.
3. Seleccioná la acción **Enviar un correo electrónico (V2)**.
4. Configurá los siguientes campos:

   **Para:** Tu propia dirección de correo electrónico.

   **Asunto:** Informe de información del dispositivo

**Importante:** El correo debe enviarse exclusivamente a tu propia cuenta. No utilices listas de distribución ni direcciones de otros participantes.

## Paso 3. Incorporar los tokens del desencadenador

En el campo **Cuerpo** del correo, prepará el siguiente contenido:

**Informe de información del dispositivo**

**Información de ubicación**

- Ciudad:
- País o región:
- Dirección completa:
- Latitud:
- Longitud:
- Código postal:
- Provincia o estado:
- Calle:

**Fecha y hora**

- Fecha y hora:
- Fecha:

**Información del usuario**

- Nombre de usuario:
- Correo electrónico del usuario:

### Insertar el contenido dinámico

Para cada uno de los campos:

1. Colocá el cursor después de los dos puntos.
2. Seleccioná el ícono del rayo para abrir **Contenido dinámico**.
3. Buscá el token correspondiente.
4. Seleccionalo para incorporarlo al cuerpo del correo.

Utilizá los siguientes tokens:

| Campo del correo | Token |
|---|---|
| Ciudad | City |
| País o región | Country/Region |
| Dirección completa | Full address |
| Latitud | Latitude |
| Longitud | Longitude |
| Código postal | PostalCode |
| Provincia o estado | State |
| Calle | Street |
| Fecha y hora | Timestamp |
| Fecha | Date |
| Nombre de usuario | User name |
| Correo electrónico | User email |

**Nota:** Los nombres de los tokens pueden aparecer traducidos según el idioma de la interfaz. Si alguno no aparece disponible, registrá esa situación y continuá con los demás.

## Paso 4. Guardar el flujo

1. Seleccioná **Guardar**.
2. Verificá que Power Automate confirme que el flujo se guardó correctamente.

---

# Parte 2. Ejecutar el flujo desde un dispositivo móvil

## Paso 1. Abrir Power Automate Mobile

1. Abrí la aplicación **Power Automate** en tu dispositivo móvil.
2. Iniciá sesión con tu cuenta de Microsoft 365.
3. Verificá que estés utilizando el mismo entorno donde creaste el flujo.
4. Accedé a la sección de flujos instantáneos.
5. Buscá el flujo **Informe de información del dispositivo**.

## Paso 2. Ejecutar el flujo

1. Seleccioná el flujo.
2. Si el dispositivo solicita permisos para acceder a tu ubicación, autorizalos.
3. Seleccioná **Ejecutar flujo**.
4. Esperá a que finalice la ejecución.

## Paso 3. Revisar el correo recibido

1. Abrí Outlook.
2. Buscá el correo con el asunto **Informe de información del dispositivo**.
3. Revisá los valores incluidos en el mensaje.

### Preguntas para analizar

1. ¿Qué información de ubicación se obtuvo correctamente?
2. ¿Aparecen la latitud y la longitud?
3. ¿La dirección completa contiene información precisa?
4. ¿Se obtuvieron correctamente la fecha y la hora?
5. ¿El nombre de usuario y el correo electrónico son correctos?
6. ¿Hay campos vacíos o sin información?

## Paso 4. Examinar el historial de ejecución

1. Regresá a Power Automate desde el navegador.
2. Seleccioná **Mis flujos**.
3. Abrí **Informe de información del dispositivo**.
4. Accedé al historial de ejecuciones.
5. Seleccioná la ejecución más reciente.
6. Examiná las entradas y salidas del desencadenador y de la acción **Enviar un correo electrónico (V2)**.

Compará los valores recibidos por el desencadenador con los que aparecen en el correo.

### Resultado esperado

El flujo envía un correo electrónico a tu propia cuenta con la información disponible del dispositivo.

Algunos campos relacionados con la ubicación pueden aparecer vacíos o no estar disponibles, dependiendo de los permisos y de la información proporcionada por el dispositivo.

---

# Anexo. Manejo de valores faltantes mediante expresiones

**Actividad opcional**

## Objetivo

Modificar el flujo existente para que los campos sin información muestren el texto **«No disponible»** en lugar de quedar vacíos.

Esta actividad permite introducir el uso de expresiones en Power Automate y el tratamiento de valores faltantes.

## Paso 1. Abrir el flujo existente

1. Accedé a [Power Automate](https://make.powerautomate.com).
2. Seleccioná **Mis flujos**.
3. Abrí **Informe de información del dispositivo**.
4. Seleccioná **Editar**.
5. Expandí la acción **Enviar un correo electrónico (V2)**.

**No crees un nuevo flujo.** Vamos a mejorar el que ya construimos.

## Paso 2. Identificar el nombre interno de un token

Antes de modificar el correo, necesitamos conocer el nombre interno de la propiedad que contiene el valor.

1. Abrí una ejecución anterior del flujo.
2. Expandí el desencadenador **Desencadenar un flujo manualmente**.
3. Examiná las salidas del desencadenador.
4. Identificá la propiedad correspondiente al token que querés modificar.

El nombre interno de una propiedad puede ser diferente del nombre que aparece en la interfaz.

## Paso 3. Reemplazar un token por una expresión

Regresá al editor del flujo.

1. En la acción **Enviar un correo electrónico (V2)**, ubicá el campo **Ciudad** dentro del cuerpo.
2. Eliminá únicamente el token de contenido dinámico asociado a la ciudad.
3. Colocá el cursor después de **Ciudad:**.
4. Seleccioná **fx** para abrir el editor de expresiones.
5. Ingresá una expresión utilizando el nombre interno de la propiedad.

Por ejemplo, si la propiedad se llama `city`, utilizá:

```text
if(empty(triggerBody()?['city']), 'No disponible', triggerBody()?['city'])
```

6. Insertá la expresión en el cuerpo del correo.

**Importante:** `city` es un nombre ilustrativo. Verificá el nombre real de la propiedad antes de utilizar la expresión.

### ¿Cómo funciona la expresión?

Utilizamos dos funciones:

**empty()**

Comprueba si un valor está vacío o es nulo.

**if()**

Evalúa una condición y devuelve un resultado diferente según sea verdadera o falsa.

En nuestro ejemplo:

- Si el valor está vacío, devuelve **No disponible**.
- Si contiene información, devuelve el valor original.

## Paso 4. Aplicar el mismo tratamiento a otros campos

Repetí el procedimiento para los demás campos que puedan contener valores faltantes.

Para cada uno:

1. Identificá el nombre interno de la propiedad.
2. Eliminá el token original del cuerpo del correo.
3. Incorporá una expresión utilizando las funciones **if()** y **empty()**.
4. Conservá la etiqueta original del campo.

No asumas que todos los tokens utilizan la misma estructura interna.

## Paso 5. Guardar y ejecutar nuevamente

1. Seleccioná **Guardar**.
2. Abrí Power Automate Mobile.
3. Ejecutá nuevamente **Informe de información del dispositivo**.
4. Abrí el nuevo correo recibido.
5. Compará los resultados con los de la primera ejecución.

### Preguntas para analizar

1. ¿Qué campos aparecían vacíos originalmente?
2. ¿Las expresiones reemplazaron esos valores por «No disponible»?
3. ¿Qué diferencia existe entre utilizar directamente un token y utilizar una expresión?
4. ¿Por qué es importante controlar los valores faltantes en un proceso automatizado?

---

# Conclusiones

En este laboratorio creaste un flujo instantáneo que utiliza información proporcionada por un dispositivo móvil y la envía mediante correo electrónico.

Aprendiste a:

- Utilizar tokens del desencadenador.
- Incorporar contenido dinámico.
- Obtener información de ubicación, fecha, hora y usuario.
- Ejecutar flujos desde un dispositivo móvil.
- Examinar el historial de ejecución.

En el anexo opcional, mejoraste el flujo existente mediante expresiones que permiten controlar valores faltantes.

**Concepto clave:** El contenido dinámico permite utilizar información disponible durante la ejecución de un flujo. Las expresiones permiten procesar esa información y controlar cómo se presenta el resultado.
