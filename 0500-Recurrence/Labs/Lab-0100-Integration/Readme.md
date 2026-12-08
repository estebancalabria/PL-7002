# Laboratorio: Generar informes automáticos con flujos programados

**Curso:** PL-7002 – Crear y administrar procesos automatizados mediante Power Automate  
**Duración estimada:** 40–50 minutos  
**Modalidad:** Laboratorio práctico

## Objetivo

Crear un flujo programado que consulte diariamente las oportunidades comerciales registradas en Microsoft Dataverse y envíe un informe por correo electrónico.

El flujo se ejecutará automáticamente de lunes a viernes y recuperará únicamente las oportunidades cuyo estado sea **Nuevo**.

Al finalizar el laboratorio, podrás:

- Crear una tabla personalizada en Dataverse.
- Definir columnas de texto, moneda y elección.
- Insertar registros manualmente.
- Crear un flujo de nube programado.
- Configurar el desencadenador Recurrencia.
- Consultar registros de Dataverse.
- Aplicar filtros mediante OData.
- Generar tablas HTML.
- Enviar informes automáticamente por correo electrónico.

## Requisitos previos

- Acceso a Microsoft Power Automate.
- Acceso a Microsoft Power Apps.
- Un entorno con Microsoft Dataverse habilitado.
- Permisos para crear tablas y registros en Dataverse.
- Acceso a Outlook de Microsoft 365.

---

# Parte 1. Crear la tabla de oportunidades en Dataverse

## Paso 1. Acceder a Dataverse

1. Ingresá a https://make.powerapps.com.
2. Iniciá sesión con tu cuenta de Microsoft 365.
3. Seleccioná el entorno de trabajo.
4. En el menú izquierdo, seleccioná **Tablas**.

## Paso 2. Crear una tabla

1. Seleccioná **Nueva tabla**.
2. Elegí **Tabla (propiedades avanzadas)**.
3. Ingresá el nombre:

   **Oportunidades**

4. Configurá la columna principal con el nombre **Nombre**.
5. Guardá la tabla.

Dataverse creará automáticamente la columna principal y otras columnas del sistema.

## Paso 3. Agregar columnas

1. Regresá a **Tablas**.
2. Buscá y abrí la tabla **Oportunidades**.
3. En la sección **Esquema**, seleccioná **Columnas**.
4. Seleccioná **Nueva columna**.

Vamos a agregar las siguientes columnas:

| Columna | Tipo de dato |
|---|---|
| Asunto de oportunidad | Una línea de texto |
| Cliente | Una línea de texto |
| Estado de oportunidad | Elección |
| Importe | Moneda |

La columna principal **Nombre** ya existe y no debe crearse nuevamente.

### Crear Asunto de oportunidad

1. Seleccioná **Nueva columna**.
2. Nombre para mostrar: **Asunto de oportunidad**.
3. Tipo de dato: **Una línea de texto**.
4. Guardá.

### Crear Cliente

1. Seleccioná **Nueva columna**.
2. Nombre para mostrar: **Cliente**.
3. Tipo de dato: **Una línea de texto**.
4. Guardá.

### Crear Estado de oportunidad

1. Seleccioná **Nueva columna**.
2. Nombre para mostrar: **Estado de oportunidad**.
3. Tipo de dato: **Elección**.
4. Configurá el campo como **Obligatorio para la empresa**.
5. Creá una nueva elección llamada **Estado de oportunidad**.

Definí los siguientes valores:

| Etiqueta | Valor |
|---|---|
| Nuevo | 1 |
| Abierto | 2 |
| Cerrado | 3 |

6. Guardá la elección.
7. Asociá la columna con la elección creada.
8. Guardá la columna.

**Importante:** Si Dataverse no permite asignar los valores numéricos 1, 2 y 3, conservá los valores que genere automáticamente. En ese caso, deberás utilizar el valor real correspondiente a **Nuevo** cuando configures el filtro del flujo.

### Crear Importe

1. Seleccioná **Nueva columna**.
2. Nombre para mostrar: **Importe**.
3. Tipo de dato: **Moneda**.
4. Guardá.

## Paso 4. Identificar el nombre interno de la columna Estado

Este paso es importante para configurar posteriormente el filtro OData.

1. Abrí la tabla **Oportunidades**.
2. Seleccioná **Esquema → Columnas**.
3. Buscá **Estado de oportunidad**.
4. Identificá su propiedad **Nombre**.

Por ejemplo, podría tener un nombre interno similar a:

`cr123_estadodeoportunidad`

El prefijo dependerá del entorno y del publicador.

**Anotá el nombre interno real. No utilices el nombre del ejemplo sin verificarlo.**

---

# Parte 2. Insertar oportunidades de prueba

Antes de construir el flujo, vamos a preparar los datos que utilizará el informe.

## Paso 1. Abrir los datos de la tabla

1. En Power Apps, seleccioná **Tablas**.
2. Abrí **Oportunidades**.
3. Accedé a la sección de datos de la tabla.
4. Seleccioná la opción para agregar una nueva fila.

## Paso 2. Crear oportunidades

Ingresá los siguientes registros:

| Nombre | Asunto de oportunidad | Cliente | Estado de oportunidad | Importe |
|---|---|---|---|---|
| Oportunidad 001 | Implementación de Microsoft 365 | Empresa Alfa | Nuevo | 15000 |
| Oportunidad 002 | Migración a Azure | Empresa Beta | Nuevo | 25000 |
| Oportunidad 003 | Capacitación en Power Platform | Empresa Gamma | Abierto | 8000 |
| Oportunidad 004 | Implementación de Power BI | Empresa Delta | Cerrado | 12000 |
| Oportunidad 005 | Automatización de procesos | Empresa Épsilon | Nuevo | 18000 |

Guardá los registros.

### Resultado esperado

La tabla contiene cinco oportunidades:

- Tres con estado **Nuevo**.
- Una con estado **Abierto**.
- Una con estado **Cerrado**.

El informe deberá recuperar solamente las tres oportunidades nuevas.

---

# Parte 3. Crear un flujo programado

## Paso 1. Acceder a Power Automate

1. Ingresá a https://make.powerautomate.com.
2. Seleccioná el mismo entorno donde creaste la tabla.
3. En el menú izquierdo, seleccioná **Crear**.
4. Seleccioná **Flujo de nube programado**.

## Paso 2. Configurar la programación

Ingresá el siguiente nombre:

**Informe diario de oportunidades**

Configurá la programación para ejecutar el flujo semanalmente, de lunes a viernes.

| Parámetro | Valor |
|---|---|
| Frecuencia | Semana |
| Intervalo | 1 |
| Días | Lunes, martes, miércoles, jueves y viernes |
| Hora | 09:00 |
| Zona horaria | Tu zona horaria local |

Si el formulario inicial no permite configurar todos estos valores, completá la configuración desde el desencadenador **Recurrencia**.

Seleccioná **Crear**.

## Paso 3. Revisar el desencadenador

1. Seleccioná **Recurrencia**.
2. Revisá la frecuencia y el intervalo.
3. Expandí los parámetros avanzados si es necesario.
4. Verific
