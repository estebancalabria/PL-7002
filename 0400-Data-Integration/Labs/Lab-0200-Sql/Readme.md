# Laboratorio: Sincronizar datos entre Microsoft Lists y Azure SQL Database

**Curso:** PL-7002 – Crear y administrar procesos automatizados mediante Power Automate  
**Duración estimada:** 30–40 minutos  
**Modalidad:** Laboratorio práctico opcional

## Objetivo

Crear un flujo automatizado que detecte cuándo se crea o modifica un elemento en Microsoft Lists y sincronice esa información con una tabla de Azure SQL Database.

El flujo deberá:

- Detectar cambios en una lista de Microsoft Lists.
- Consultar si el registro ya existe en SQL.
- Insertar un registro cuando no exista.
- Actualizar un registro cuando ya exista.
- Verificar que los datos se sincronizaron correctamente.

## Requisitos previos

- Acceso a Microsoft Power Automate.
- Una lista de Microsoft Lists previamente creada.
- Una base de datos Azure SQL Database con una tabla preparada.
- Permisos para consultar, insertar y actualizar registros en SQL.
- Acceso al conector SQL Server de Power Automate, que requiere licenciamiento Premium.

**Importante:** Este laboratorio requiere infraestructura SQL previamente configurada. No incluye la creación de la base de datos ni de la tabla de destino.

---

# Parte 1. Comprender el escenario

Vamos a sincronizar una lista de clientes de Microsoft Lists con una tabla de Azure SQL Database.

### Origen: Microsoft Lists

La lista **Clientes** contiene los siguientes campos:

| Campo | Tipo |
|---|---|
| Título | Texto |
| CustomerID | Número |
| Correo | Texto |
| Ciudad | Texto |

### Destino: Azure SQL Database

La tabla **Clientes** contiene los siguientes campos:

| Campo | Tipo |
|---|---|
| CustomerID | Entero, clave primaria |
| Nombre | Texto |
| Correo | Texto |
| Ciudad | Texto |

El campo **CustomerID** permite identificar unívocamente cada cliente.

### Comportamiento esperado

Cuando se agrega o modifica un cliente en Microsoft Lists:

1. Power Automate detecta el cambio.
2. Consulta si el cliente existe en SQL.
3. Si no existe, inserta un nuevo registro.
4. Si existe, actualiza el registro correspondiente.

La sincronización será **unidireccional**, desde Microsoft Lists hacia Azure SQL Database.

---

# Parte 2. Crear el flujo automatizado

## Paso 1. Crear un nuevo flujo

1. Accedé a [Power Automate](https://make.powerautomate.com).
2. En el menú izquierdo, seleccioná **Crear**.
3. Seleccioná **Flujo de nube automatizado**.
4. Ingresá el nombre:

   **Sincronizar clientes con SQL**

5. Buscá el desencadenador de SharePoint:

   **Cuando se crea o modifica un elemento**

6. Seleccioná **Crear**.

## Paso 2. Configurar el desencadenador

Configurá los siguientes campos:

| Campo | Valor |
|---|---|
| Dirección del sitio | Sitio de SharePoint que contiene la lista |
| Nombre de lista | Clientes |

**Nota:** Microsoft Lists utiliza la infraestructura de listas de SharePoint, por lo que utilizamos el conector de SharePoint.

El flujo se ejecutará automáticamente cuando se agregue o modifique un elemento.

---

# Parte 3. Consultar los registros de SQL

## Paso 1. Agregar una acción SQL

1. Debajo del desencadenador, seleccioná **+**.
2. Seleccioná **Agregar una acción**.
3. Buscá el conector **SQL Server**.
4. Seleccioná la acción **Obtener filas (V2)**.
5. Si se solicita, configurá la conexión a Azure SQL Database.

## Paso 2. Configurar la conexión

Completá los siguientes campos:

| Campo | Valor |
|---|---|
| Nombre del servidor | Servidor de Azure SQL |
| Nombre de la base de datos | Base de datos de destino |
| Nombre de la tabla | Clientes |

Los valores deben corresponder a los recursos SQL preparados previamente.

## Paso 3. Agregar un filtro

Necesitamos consultar únicamente el cliente que fue creado o modificado.

1. Expandí **Parámetros avanzados**.
2. Habilitá **Consulta de filtro**.
3. Ingresá la condición correspondiente al campo CustomerID.

La consulta debe utilizar el identificador recibido desde Microsoft Lists.

Por ejemplo, la estructura del filtro será:

`CustomerID eq [CustomerID]`

Donde el segundo valor debe insertarse mediante **Contenido dinámico**, seleccionando el campo CustomerID del desencadenador.

**Importante:** El filtro debe respetar el nombre real de la columna SQL y su tipo de dato. En este ejemplo, CustomerID es numérico.

---

# Parte 4. Comprobar si el registro existe

## Paso 1. Agregar una condición

1. Debajo de **Obtener filas (V2)**, seleccioná **+**.
2. Agregá la acción **Condición**.
3. En el primer campo, seleccioná **fx**.
4. Ingresá una expresión que cuente los registros devueltos por SQL:

   `length(body('Obtener_filas_(V2)')?['value'])`

5. Configurá el operador **es igual a**.
6. Ingresá el valor **0**.

**Importante:** El nombre `Obtener_filas_(V2)` es ilustrativo. Debés utilizar el nombre interno real de la acción, que podés consultar en la vista de código o mediante las opciones del diseñador.

### ¿Qué hace la expresión?

La función **length()** devuelve la cantidad de elementos de una colección.

En nuestro caso:

- Si devuelve **0**, el cliente no existe.
- Si devuelve **1**, el cliente ya existe.

Como CustomerID es una clave primaria, esperamos encontrar como máximo un registro.

### Resultado de la condición

| Resultado | Acción |
|---|---|
| Verdadero: cantidad = 0 | Insertar una fila |
| Falso: cantidad ≠ 0 | Actualizar una fila |

---

# Parte 5. Insertar un registro nuevo

Vamos a configurar la rama **Verdadero** de la condición.

## Paso 1. Agregar la acción

1. En la rama **Verdadero**, seleccioná **Agregar una acción**.
2. Buscá **SQL Server**.
3. Seleccioná **Insertar fila (V2)**.

## Paso 2. Configurar el destino

Seleccioná:

- Servidor de Azure SQL.
- Base de datos.
- Tabla **Clientes**.

## Paso 3. Asignar los campos

Utilizá contenido dinámico del desencadenador de SharePoint para completar:

| Campo SQL | Campo de Microsoft Lists |
|---|---|
| CustomerID | CustomerID |
| Nombre | Título |
| Correo | Correo |
| Ciudad | Ciudad |

**Importante:** Los campos obligatorios de la tabla SQL deben recibir valores compatibles con sus tipos de datos.

---

# Parte 6. Actualizar un registro existente

Ahora configuraremos la rama **Falso**.

## Paso 1. Agregar la acción

1. En la rama **Falso**, seleccioná **Agregar una acción**.
2. Buscá **SQL Server**.
3. Seleccioná **Actualizar fila (V2)**.

## Paso 2. Configurar la conexión

Seleccioná el mismo servidor, base de datos y tabla utilizados anteriormente.

## Paso 3. Identificar el registro

En el campo **Id. de fila**, debemos proporcionar la clave primaria del registro que queremos actualizar.

Como CustomerID identifica unívocamente al cliente, podemos utilizar ese identificador.

Si la acción requiere obtenerlo desde la consulta SQL anterior, utilizá una expresión que acceda al primer elemento devuelto por **Obtener filas**.

Por ejemplo:

`first(body('Obtener_filas_(V2)')?['value'])?['CustomerID']`

**Nota:** La expresión debe adaptarse al nombre interno real de la acción y al nombre de la propiedad devuelta por SQL. El campo Id. de fila debe recibir el valor de la clave primaria, no el objeto completo.

## Paso 4. Configurar los campos

Asigná los siguientes valores:

| Campo SQL | Campo de Microsoft Lists |
|---|---|
| Nombre | Título |
| Correo | Correo |
| Ciudad | Ciudad |

De esta manera, el registro existente se actualizará con la información más reciente.

---

# Parte 7. Guardar y probar el flujo

## Paso 1. Guardar

1. Seleccioná **Guardar**.
2. Verificá que no existan errores de configuración.
3. Comprobá que el flujo esté activado.

## Paso 2. Probar una inserción

1. Abrí la lista **Clientes** en Microsoft Lists.
2. Agregá un nuevo elemento:

| Campo | Valor |
|---|---|
| Título | Empresa de prueba |
| CustomerID | 1001 |
| Correo | prueba@example.com |
| Ciudad | Buenos Aires |

3. Guardá el elemento.

### Resultado esperado

Power Automate detecta el nuevo elemento.

Como CustomerID 1001 no existe previamente en SQL, ejecuta la acción **Insertar fila (V2)**.

## Paso 3. Verificar la inserción

1. Abrí Power Automate.
2. Accedé a **Mis flujos**.
3. Seleccioná **Sincronizar clientes con SQL**.
4. Abrí el historial de ejecuciones.
5. Comprobá que:
   - El desencadenador se ejecutó.
   - La consulta SQL se completó.
   - La condición devolvió Verdadero.
   - La acción de inserción finalizó correctamente.

Consultá la tabla SQL y verificá que se creó el registro.

---

# Parte 8. Probar una actualización

## Paso 1. Modificar el registro

Regresá a Microsoft Lists.

1. Buscá el elemento con CustomerID **1001**.
2. Modificá el campo Ciudad:

   **Córdoba**

3. Guardá los cambios.

## Paso 2. Verificar la ejecución

1. Regresá a Power Automate.
2. Abrí el historial de ejecuciones.
3. Seleccioná la nueva ejecución.
4. Comprobá que:
   - La consulta encontró el registro.
   - La condición devolvió Falso.
   - Se ejecutó **Actualizar fila (V2)**.

## Paso 3. Verificar SQL

Consultá nuevamente la tabla Clientes.

El registro con CustomerID **1001** debe conservar su identificador y mostrar la ciudad **Córdoba**.

No debe haberse creado un registro duplicado.

---

# Parte 9. Analizar el funcionamiento

Respondé las siguientes preguntas:

1. ¿Qué evento desencadena el flujo?
2. ¿Para qué utilizamos el campo CustomerID?
3. ¿Qué función permite determinar si existe un registro?
4. ¿Cuándo se ejecuta la acción INSERT?
5. ¿Cuándo se ejecuta la acción UPDATE?
6. ¿Qué sucedería si elimináramos un elemento de Microsoft Lists?
7. ¿Por qué es importante evitar la sincronización bidireccional sin controles adicionales?

---

# Conclusiones

En este laboratorio creaste un flujo automatizado que sincroniza información entre Microsoft Lists y Azure SQL Database.

Aprendiste a:

- Detectar cambios en una lista.
- Consultar registros de una base de datos SQL.
- Utilizar filtros para localizar información.
- Aplicar expresiones como **length()**.
- Evaluar condiciones.
- Insertar registros nuevos.
- Actualizar registros existentes.
- Verificar la sincronización de datos.

**Concepto clave:** Power Automate permite integrar diferentes orígenes de datos y mantener información sincronizada mediante flujos automatizados que combinan consultas, condiciones y operaciones de inserción y actualización.
