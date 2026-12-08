# Laboratorio: Bloquear una hora en el calendario con Power Automate

**Curso:** PL-7002 – Crear y administrar procesos automatizados mediante Power Automate  
**Duración estimada:** 15–20 minutos  
**Modalidad:** Laboratorio práctico

## Objetivo

Crear un flujo instantáneo que bloquee automáticamente una hora en el calendario de Outlook a partir del momento en que se ejecuta.

El flujo utilizará una expresión para calcular la hora de finalización del evento.

Al finalizar el laboratorio, podrás:

- Crear un flujo de nube instantáneo.
- Utilizar información temporal del desencadenador.
- Introducir expresiones en Power Automate.
- Utilizar la función `addHours()`.
- Crear eventos automáticamente en Outlook.
- Verificar los resultados de una automatización.

## Requisitos previos

- Acceso a Microsoft Power Automate.
- Acceso a Outlook de Microsoft 365.
- Una cuenta profesional o educativa de Microsoft 365.
- Permisos para crear eventos en el calendario de Outlook.

---

# Parte 1. Crear el flujo instantáneo

## Paso 1. Crear un nuevo flujo

1. Accedé a [Power Automate](https://make.powerautomate.com).
2. En el menú izquierdo, seleccioná **Crear**.
3. Seleccioná **Flujo de nube instantáneo**.
4. Ingresá el siguiente nombre:

   **Bloquear una hora en mi calendario**

5. Seleccioná el desencadenador **Desencadenar un flujo manualmente**.
6. Seleccioná **Crear**.

## Paso 2. Agregar una acción para crear un evento

1. Debajo del desencadenador, seleccioná **+**.
2. Buscá el conector **Office 365 Outlook**.
3. Seleccioná la acción **Crear evento (V4)**.
4. Si Power Automate solicita una conexión, iniciá sesión con tu cuenta de Microsoft 365.

Vamos a configurar un evento que comience al ejecutar el flujo y finalice exactamente una hora después.

## Paso 3. Configurar el evento

En la acción **Crear evento (V4)**, configurá los siguientes campos:

| Campo | Valor |
|---|---|
| Id. de calendario | Calendario |
| Asunto | Bloqueo de calendario - Power Automate |
| Hora de inicio | Se configurará en el siguiente paso |
| Hora de finalización | Se configurará mediante una expresión |
| Zona horaria | Tu zona horaria |
| Mostrar como | Ocupado |

En **Id. de calendario**, seleccioná tu calendario principal de Outlook.

En **Zona horaria**, seleccioná la que corresponda a tu ubicación. Para Buenos Aires, utilizá **(UTC-03:00) Ciudad de Buenos Aires**, si aparece disponible.

Si el campo **Mostrar como** no aparece inicialmente, revisá los parámetros avanzados de la acción.

No agregues asistentes al evento.

---

# Parte 2. Utilizar expresiones para calcular la duración

## Paso 1. Configurar la hora de inicio

Vamos a utilizar la fecha y hora en que se ejecuta el flujo.

1. Seleccioná el campo **Hora de inicio**.
2. Hacé clic en **fx** para abrir el editor de expresiones.
3. Ingresá la siguiente expresión:

```text
convertTimeZone(utcNow(), 'UTC', 'Argentina Standard Time', 'yyyy-MM-ddTHH:mm:ss')
```

4. Seleccioná **Agregar**.

Esta expresión obtiene la fecha y hora actuales y las convierte a la zona horaria de Argentina.

**Importante:** El ejemplo utiliza la zona horaria de Argentina. Si trabajás desde otra región, adaptá la zona horaria de destino y asegurate de que coincida con la configurada en la acción de Outlook.

## Paso 2. Configurar la hora de finalización

Ahora vamos a utilizar una expresión para calcular una hora después del inicio.

1. Seleccioná el campo **Hora de finalización**.
2. Hacé clic en **fx**.
3. Ingresá la siguiente expresión:

```text
addHours(convertTimeZone(utcNow(), 'UTC', 'Argentina Standard Time', 'yyyy-MM-ddTHH:mm:ss'), 1)
```

4. Seleccioná **Agregar**.

### ¿Qué hace la expresión?

La función `addHours()` permite sumar una cantidad determinada de horas a una fecha y hora.

Su estructura es:

```text
addHours(fecha, cantidad_de_horas)
```

En nuestro ejemplo:

- `utcNow()` obtiene la fecha y hora actuales en UTC.
- `convertTimeZone()` convierte ese valor a la zona horaria de Argentina.
- `addHours()` suma una hora al resultado.

De esta manera, el evento tendrá una duración de aproximadamente 60 minutos.

**Nota:** Las dos expresiones consultan la hora actual por separado. La diferencia entre ambas evaluaciones normalmente será mínima, pero no garantiza una duración matemáticamente exacta de 60 minutos. Si necesitás garantizarla, podés guardar primero la hora de inicio en una acción **Redactar** y reutilizar esa salida para ambos cálculos.

---

# Parte 3. Guardar y ejecutar el flujo

## Paso 1. Guardar el flujo

1. Seleccioná **Guardar**.
2. Verificá que Power Automate confirme que el flujo se guardó correctamente.

## Paso 2. Ejecutar el flujo

1. En el menú izquierdo, seleccioná **Mis flujos**.
2. Buscá **Bloquear una hora en mi calendario**.
3. Abrí el flujo.
4. Seleccioná **Ejecutar**.
5. Confirmá la ejecución.

## Paso 3. Comprobar la ejecución

1. Abrí el historial de ejecuciones del flujo.
2. Seleccioná la ejecución más reciente.
3. Verificá que la acción **Crear evento (V4)** se haya completado correctamente.
4. Examiná las entradas y salidas de la acción.

---

# Parte 4. Verificar el resultado en Outlook

## Paso 1. Abrir el calendario

1. Accedé a *Se ha eliminado un vínculo potencialmente inseguro*.
2. Seleccioná **Calendario**.
3. Navegá hasta el día actual.
4. Buscá el evento:

   **Bloqueo de calendario - Power Automate**

## Paso 2. Comprobar el evento

Abrí el evento y verificá:

- **Asunto:** Bloqueo de calendario - Power Automate.
- **Inicio:** Hora aproximada en la que ejecutaste el flujo.
- **Finalización:** Una hora después del inicio.
- **Duración:** Aproximadamente 60 minutos.
- **Disponibilidad:** Ocupado.
- **Asistentes:** Ninguno.

### Resultado esperado

El calendario muestra un nuevo evento que bloquea una hora de disponibilidad a partir de la ejecución del flujo.

---

# Parte 5. Analizar el funcionamiento

Respondé las siguientes preguntas:

1. ¿Qué información utiliza el flujo para determinar cuándo comienza el evento?
2. ¿Qué función permite calcular la hora de finalización?
3. ¿Qué sucedería si cambiáramos el segundo parámetro de `addHours()` de `1` a `2`?
4. ¿Por qué es importante configurar correctamente la zona horaria?
5. ¿Qué diferencia existe entre utilizar una fecha fija y calcularla mediante una expresión?

---

# Conclusiones

En este laboratorio creaste un flujo instantáneo que bloquea automáticamente un período de tiempo en Outlook Calendar.

Aprendiste a:

- Utilizar expresiones en Power Automate.
- Obtener la fecha y hora actuales.
- Realizar operaciones con fechas mediante `addHours()`.
- Crear eventos automáticamente en Outlook.
- Configurar la disponibilidad del calendario.
- Verificar los resultados de una automatización.

**Concepto clave:** Las expresiones permiten transformar y calcular valores dinámicamente, ampliando las posibilidades de automatización más allá del uso directo del contenido dinámico.
