# Laboratorio: Generar informes meteorológicos inteligentes en Microsoft Teams

**Curso:** Track 2 – Power Automate + AI Agents in Microsoft 365  
**Módulo:** 0800 – Teams Integration  
**Duración estimada:** 30–40 minutos  
**Modalidad:** Laboratorio práctico

## Objetivo

Crear un flujo de Power Automate que consulte las condiciones meteorológicas actuales mediante MSN El Tiempo y envíe un informe a Microsoft Teams.

Primero construiremos una automatización tradicional utilizando contenido dinámico.

Después, modificaremos el mismo flujo para incorporar inteligencia artificial generativa mediante AI Builder y generar un resumen meteorológico en lenguaje natural.

Al finalizar el laboratorio, podrás:

- Utilizar conectores de servicios externos.
- Consultar información meteorológica mediante MSN El Tiempo.
- Recuperar información utilizando contenido dinámico.
- Construir mensajes mediante la acción Redactar.
- Enviar mensajes a Microsoft Teams.
- Incorporar IA generativa mediante AI Builder.
- Utilizar prompts con información dinámica.
- Comparar automatizaciones tradicionales con automatizaciones enriquecidas mediante IA.

## Requisitos previos

- Acceso a Microsoft Power Automate.
- Acceso a Microsoft Teams.
- Una cuenta profesional o educativa de Microsoft 365.
- Disponibilidad del conector MSN El Tiempo.
- Permisos para utilizar el conector de Microsoft Teams.

**Para la segunda parte:**

- Acceso a AI Builder.
- Disponibilidad de la acción Ejecutar una solicitud (Run a prompt).
- Capacidad de ejecución de IA disponible en el entorno.

**Importante:** La primera parte utiliza conectores estándar. La segunda depende de capacidades adicionales de AI Builder.

---

# Parte 1. Crear el flujo instantáneo

## Paso 1. Acceder a Power Automate

1. Ingresá a https://make.powerautomate.com.
2. Iniciá sesión con tu cuenta de Microsoft 365.
3. Seleccioná el entorno de trabajo.
4. En el menú izquierdo, seleccioná **Crear**.
5. Seleccioná **Flujo de nube instantáneo**.

## Paso 2. Configurar el flujo

Ingresá el siguiente nombre:

**Informe meteorológico en Teams**

Seleccioná el desencadenador:

**Desencadenar un flujo manualmente**

Seleccioná **Crear**.

Utilizaremos un flujo instantáneo para poder ejecutarlo cuando queramos durante el laboratorio.

---

# Parte 2. Consultar las condiciones meteorológicas

## Paso 1. Agregar el conector MSN El Tiempo

1. Debajo del desencadenador, seleccioná **+**.
2. Seleccioná **Agregar una acción**.
3. Buscá el conector:

   **MSN El Tiempo**

4. Seleccioná la acción:

   **Obtener el tiempo actual**

   En inglés: **Get current weather**.

## Paso 2. Configurar la consulta

Completá los siguientes campos:

| Campo | Valor |
|---|---|
| Ubicación | Buenos Aires, Argentina |
| Unidades | Métrico |

La opción **Métrico** permite trabajar con temperaturas expresadas en grados Celsius.

## Paso 3. Guardar el flujo

1. Seleccioná **Guardar**.
2. Verificá que no existan errores de configuración.

## Paso 4. Probar la consulta

1. Seleccioná **Probar**.
2. Elegí **Manualmente**.
3. Ejecutá el flujo.
4. Abrí el historial de ejecución.
5. Seleccioná la acción **Obtener el tiempo actual**.
6. Examiná las salidas.

### ¿Qué información devuelve?

El conector puede proporcionar información como:

- Ubicación.
- Temperatura.
- Condiciones meteorológicas.
- Humedad.
- Información adicional del estado del tiempo.

**Importante:** Los campos disponibles deben comprobarse en las salidas de la acción. No todos los datos meteorológicos están necesariamente presentes en todas las respuestas.

---

# Parte 3. Construir un informe meteorológico

Vamos a utilizar los datos obtenidos para generar un mensaje con formato fijo.

## Paso 1. Agregar la acción Redactar

1. Regresá al editor del flujo.
2. Debajo de **Obtener el tiempo actual**, seleccioná **+**.
3. Buscá la acción:

   **Redactar**

   En inglés: **Compose**.

4. Agregá la acción.

## Paso 2. Configurar el mensaje

En el campo **Entradas**, escribí:

**Informe meteorológico**

Ubicación: Buenos Aires, Argentina

Temperatura:

Condiciones actuales:

Humedad:

Fecha de consulta:

## Paso 3. Incorporar contenido dinámico

Para completar cada campo:

1. Colocá el cursor después de la etiqueta correspondiente.
2. Seleccioná el ícono del rayo para abrir **Contenido dinámico**.
3. Buscá los valores devueltos por **Obtener el tiempo actual**.
4. Insertá cada valor en su posición.

Utilizá los campos disponibles para:

| Campo del mensaje | Información |
|---|---|
| Temperatura | Temperatura actual |
| Condiciones actuales | Descripción meteorológica |
| Humedad | Humedad relativa, si está disponible |

Para la fecha de consulta, utilizá una expresión.

1. Colocá el cursor después de **Fecha de consulta:**.
2. Seleccioná **fx**.
3. Ingresá:

```text
utcNow()
```

4. Insertá la expresión.

### ¿Qué hace utcNow()?

Devuelve la fecha y hora actuales en UTC.

El valor permitirá identificar cuándo se ejecutó la consulta.

## Paso 4. Revisar el resultado

El mensaje tendrá una estructura similar a:

**Informe meteorológico**

Ubicación: Buenos Aires, Argentina

Temperatura: 29 °C

Condiciones actuales: Parcialmente nublado

Humedad: 65 %

Fecha de consulta: 2026-12-08T20:00:00Z

**Nota:** Los valores anteriores son 
