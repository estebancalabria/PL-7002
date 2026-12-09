# Laboratorio: Automatizar el monitoreo de transacciones bancarias con Excel

**Curso:** Track 2 – Power Automate + AI Agents in Microsoft 365  
**Módulo:** 0600 – Excel Integration  
**Duración estimada:** 45–60 minutos  
**Modalidad:** Laboratorio práctico integrador

## Objetivo

Crear un flujo de Power Automate que identifique transacciones bancarias de alto importe y las copie automáticamente a un segundo archivo Excel para su posterior revisión y análisis.

Inicialmente, construiremos una automatización sencilla que copiará las transacciones seleccionadas.

Después, ejecutaremos nuevamente el flujo para identificar un problema: la duplicación de registros.

Finalmente, modificaremos el flujo existente para comprobar si una transacción ya fue procesada antes de insertarla.

Al finalizar el laboratorio, podrás:

- Utilizar Excel Online (Business) como origen y destino de datos.
- Leer registros de una tabla de Excel.
- Filtrar transacciones mediante condiciones.
- Procesar colecciones con Apply to each.
- Insertar registros en otro archivo Excel.
- Identificar problemas de duplicación.
- Comprobar la existencia de registros mediante identificadores únicos.
- Implementar controles para evitar duplicados.
- Verificar los resultados de una automatización.

---

# Parte 1. Preparar los archivos Excel

## Paso 1. Crear el archivo de origen

1. Abrí Microsoft Excel.
2. Creá un nuevo libro.
3. Guardalo con el nombre:

   **Transacciones.xlsx**

4. En la primera hoja, ingresá los siguientes datos:

| ID | Cliente | Importe | Estado |
|---|---|---:|---|
| TX001 | Cliente A | 15000 | Completada |
| TX002 | Cliente B | 85000 | Completada |
| TX003 | Cliente C | 120000 | Completada |
| TX004 | Cliente D | 45000 | Completada |
| TX005 | Cliente E | 95000 | Completada |

## Paso 2. Convertir los datos en una tabla

Power Automate necesita que los datos estén organizados como una tabla de Excel.

1. Seleccioná el rango que contiene los datos.
2. Seleccioná **Insertar → Tabla**.
3. Confirmá que la tabla tiene encabezados.
4. Asignale el nombre:

   **TablaTransacciones**

5. Guardá el archivo.

**Importante:** El nombre de la tabla no es necesariamente el mismo que el nombre de la hoja.

## Paso 3. Crear el archivo de destino

1. Creá otro libro de Excel.
2. Guardalo con el nombre:

   **TransaccionesParaRevision.xlsx**

3. Ingresá los siguientes encabezados:

| ID | Cliente | Importe | Estado |
|---|---|---|---|

4. Convertí el rango de encabezados en una tabla.
5. Asignale el nombre:

   **TablaRevision**

6. Guardá el archivo.

La tabla debe estar vacía, sin registros de transacciones.

## Paso 4. Almacenar los archivos

Guardá ambos archivos en OneDrive para la Empresa o en una biblioteca de documentos de SharePoint.

Para este laboratorio utilizaremos OneDrive para la Empresa.

Verificá que ambos archivos estén disponibles desde el navegador.

**Importante:** Los archivos deben estar guardados en una ubicación compatible con Excel Online (Business). No utilizaremos archivos almacenados únicamente en el disco local.

---

# Parte 2. Crear el flujo de Power Automate

## Paso 1. Crear un flujo instantáneo

1. Accedé a https://make.powerautomate.com.
2. Iniciá sesión con tu cuenta de Microsoft 365.
3. Seleccioná **Crear**.
4. Seleccioná **Flujo de nube instantáneo**.
5. Ingresá el nombre:

   **Monitorear transacciones bancarias**

6. Seleccioná el desencadenador:

   **Desencadenar un flujo manualmente**

7. Seleccioná **Crear**.

Utilizaremos un flujo instantáneo para poder ejecutarlo varias veces durante el laboratorio.

Posteriormente, este proceso podría ejecutarse automáticamente mediante Recurrencia.

---

# Parte 3. Leer las transacciones desde Excel

## Paso 1. Agregar una acción de Excel

1. Debajo del desencadenador, seleccioná **+**.
2. Seleccioná **Agregar una acción**.
3. Buscá el conector:

   **Excel Online (Business)**

4. Seleccioná la acción:

   **Enumerar las filas de una tabla**

   También puede aparecer como **List rows present in a table**.

## Paso 2. Configurar el archivo de origen

Completá los siguientes campos:

| Campo | Valor |
|---|---|
| Ubicación | OneDrive para la Empresa |
| Biblioteca de documentos | OneDrive |
| Archivo | Transacciones.xlsx |
| Tabla | TablaTransacciones |

Guardá la configuración.

La acción recuperará los registros de la tabla de origen.

### ¿Qué devuelve esta acción?

La acción devuelve una colección de registros.

Cada elemento contiene información correspondiente a una fila de Excel.

Por ejemplo:

- ID
- Cliente
- Importe
- Estado

La colección de filas está disponible mediante la propiedad **value**.

---

# Parte 4. Filtrar las transacciones de alto importe

Vamos a seleccionar únicamente las transacciones cuyo importe sea superior a 50.000.

## Paso 1. Agregar la acción Filtrar matriz

1. Debajo de la acción de Excel, seleccioná **+**.
2. Buscá **Filtrar matriz**.

   En inglés: **Filter array**.

3. Seleccioná la acción de **Operaciones de datos**.

## Paso 2. Configurar el origen

En el campo **Desde**:

1. Seleccioná el ícono del rayo.
2. Abrí **Contenido dinámico**.
3. Buscá **value** de la acción **Enumerar las filas de una tabla**.
4. Seleccionalo.

## Paso 3. Configurar la condición

Vamos a comparar el importe de cada transacción con el umbral establecido.

En la condición de **Filtrar matriz**:

1. Seleccioná el primer campo.
2. Abrí el editor de expresiones mediante **fx**.
3. Ingresá:

```text
float(item()?['Importe'])
```

4. Seleccioná el operador:

   **es mayor que**

5. En el último campo, ingresá:

   **50000**

### ¿Qué hace la expresión?

La expresión:

```text
float(item()?['Importe'])
```

Obtiene el importe de cada registro y lo convierte a un número decimal para realizar la comparación.

Esto resulta útil porque los valores recuperados desde Excel pueden necesitar una conversión de tipo.

**Importante:** Para este laboratorio, todos los importes deben contener valores numéricos válidos.

### Resultado esperado

La acción deberá seleccionar tres transacciones:

| ID | Cliente | Importe |
|---|---|---:|
| TX002 | Cliente B | 85000 |
| TX003 | Cliente C | 120000 |
| TX005 | Cliente E | 95000 |

Las transacciones TX001 y TX004 no cumplen la condición.

---

# Parte 5. Copiar las transacciones seleccionadas

## Paso 1. Agregar un bucle

1. Debajo de **Filtrar matriz**, seleccioná **+**.
2. Buscá **Aplicar a cada uno**.

   En inglés: **Apply to each**.

3. Seleccioná la acción.

## Paso 2. Configurar la colección

En el campo de selección de elementos:

1. Abrí **Contenido dinámico**.
2. Buscá **Cuerpo** de la acción **Filtrar matriz**.
3. Seleccionalo.

El bucle recorrerá únicamente las transacciones que superaron el filtro.

## Paso 3. Configurar el procesamiento secuencial

Para evitar escrituras simultáneas sobre el archivo Excel:

1. Abrí la configuración de **Aplicar a cada uno**.
2. Buscá **Control de simultaneidad**.
3. Mantené el procesamiento secuencial.

Si la simultaneidad está habilitada, configurá el grado de paralelismo en **1**.

## Paso 4. Agregar una fila al Excel de destino

Dentro de **Aplicar a cada uno**:

1. Seleccioná **Agregar una acción**.
2. Buscá **Excel Online (Business)**.
3. Seleccioná:

   **Agregar una fila a una tabla**

   En inglés: **Add a row into a table**.

## Paso 5. Configurar el destino

Completá los siguientes campos:

| Campo | Valor |
|---|---|
| Ubicación | OneDrive para la Empresa |
| Biblioteca de documentos | OneDrive |
| Archivo | TransaccionesParaRevision.xlsx |
| Tabla | TablaRevision |

## Paso 6. Mapear las columnas

Utilizá el contenido dinámico correspondiente al elemento actual del bucle.

| Columna destino | Valor de origen |
|---|---|
| ID | ID |
| Cliente | Cliente |
| Importe | Importe |
| Estado | Estado |

**Importante:** Los valores deben provenir del elemento actual de **Aplicar a cada uno**, no de toda la colección original.

De esta manera, cada iteración insertará una transacción diferente.

---

# Parte 6. Ejecutar el flujo por primera vez

## Paso 1. Guardar

1. Seleccioná **Guardar**.
2. Verificá que no existan errores de configuración.

## Paso 2. Ejecutar

1. Seleccioná **Probar**.
2. Elegí **Manualmente**.
3. Ejecutá el flujo.

## Paso 3. Revisar la ejecución

En el historial, comprobá:

1. Se recuperaron las transacciones desde Excel.
2. La acción **Filtrar matriz** seleccionó tres registros.
3. **Aplicar a cada uno** procesó tres elementos.
4. Se insertaron tres filas en el archivo de destino.

## Paso 4. Verificar Excel

Abrí:

**TransaccionesParaRevision.xlsx**

La tabla deberá contener:

| ID | Cliente | Importe | Estado |
|---|---|---:|---|
| TX002 | Cliente B | 85000 | Completada |
| TX003 | Cliente C | 120000 | Completada |
| TX005 | Cliente E | 95000 | Completada |

### Resultado esperado

El flujo identificó correctamente las transacciones superiores a 50.000 y las copió al archivo de revisión.

---

# Parte 7. Identificar el problema de duplicados

Ahora vamos a ejecutar nuevamente el flujo sin modificarlo.

## Paso 1. Ejecutar por segunda vez

1. Regresá a Power Automate.
2. Abrí **Monitorear transacciones bancarias**.
3. Seleccioná **Ejecutar**.
4. Esperá a que finalice.

## Paso 2. Revisar el archivo de destino

Abrí nuevamente:

**TransaccionesParaRevision.xlsx**

### ¿Qué sucedió?

El flujo volvió a procesar las mismas transacciones.

Como no existe ninguna validación para comprobar si una transacción ya fue copiada, se insertaron nuevamente los registros.

El archivo debería contener seis filas:

| ID | Cliente | Importe |
|---|---|---:|
| TX002 | Cliente B | 85000 |
| TX003 | Cliente C | 120000 |
| TX005 | Cliente E | 95000 |
| TX002 | Cliente B | 85000 |
| TX003 | Cliente C | 120000 |
| TX005 | Cliente E | 95000 |

### Preguntas para analizar

1. ¿Por qué se duplicaron los registros?
2. ¿El flujo terminó correctamente?
3. ¿Puede una automatización ejecutarse correctamente y producir resultados incorrectos?
4. ¿Qué información podríamos utilizar para identificar una transacción que ya fue procesada?

### Concepto: Idempotencia

Una automatización es idempotente cuando ejecutarla repetidamente con los mismos datos no produce efectos adicionales no deseados.

En nuestro caso, queremos evitar que una transacción sea insertada varias veces.

Para lograrlo, utilizaremos el campo **ID** como identificador único.

---

# Parte 8. Preparar la mejora del flujo

Antes de modificar la automatización, vamos a eliminar los registros duplicados generados durante la prueba.

## Paso 1. Limpiar el archivo de destino

1. Abrí **TransaccionesParaRevision.xlsx**.
2. Eliminá los registros duplicados.
3. Conservá solamente una fila por cada ID.

El archivo debe volver a contener:

| ID | Cliente | Importe |
|---|---|---:|
| TX002 | Cliente B | 85000 |
| TX003 | Cliente C | 120000 |
| TX005 | Cliente E | 95000 |

4. Guardá el archivo.

**Importante:** Conservá la tabla **TablaRevision** y sus encabezados.

---

# Parte 9. Modificar el flujo para evitar duplicados

Vamos a mejorar el flujo existente.

No crearemos una automatización nueva.

## Paso 1. Abrir el flujo

1. Accedé a Power Automate.
2. Seleccioná **Mis flujos**.
3. Abrí **Monitorear transacciones bancarias**.
4. Seleccioná **Editar**.

## Paso 2. Identificar el punto de inserción

Localizá la acción:

**Aplicar a cada uno**

Dentro del bucle encontrarás:

**Agregar una fila a una tabla**

Antes de insertar cada transacción, vamos a comprobar si su ID ya existe en el archivo de destino.

## Paso 3. Agregar una consulta al Excel de destino

Dentro de **Aplicar a cada uno**, antes de la acción de inserción:

1. Seleccioná **+**.
2. Buscá **Excel Online (Business)**.
3. Agregá **Enumerar las filas de una tabla**.
4. Cambiá el nombre de esta acción a:

   **ConsultarDestino**

## Paso 4. Configurar la consulta

Seleccioná:

| Campo | Valor |
|---|---|
| Ubicación | OneDrive para la Empresa |
| Biblioteca de documentos | OneDrive |
| Archivo | TransaccionesParaRevision.xlsx |
| Tabla | TablaRevision |

Expandí los parámetros avanzados.

Buscá **Consulta de filtro**.

Vamos a buscar una transacción utilizando su ID.

La consulta tendrá esta estructura:

```text
ID eq 'TX002'
```

Pero no queremos buscar siempre TX002.

Necesitamos utilizar dinámicamente el ID de la transacción que está procesando el bucle.

## Paso 5. Construir el filtro dinámico

En el campo **Consulta de filtro**:

1. Seleccioná **fx**.
2. Ingresá la siguiente expresión:

```text
concat('ID eq ''', item()?['ID'], '''')
```

3. Insertá la expresión.

### ¿Qué hace?

La función `concat()` construye una consulta utilizando el ID del elemento actual.

Por ejemplo, para TX002 genera:

```text
ID eq 'TX002'
```

Para TX003 genera:

```text
ID eq 'TX003'
```

Y así sucesivamente.

**Importante:** Esta consulta supone que ID es una columna de texto y que sus valores no contienen comillas simples.

---

# Parte 10. Agregar una condición

Ahora necesitamos comprobar si la consulta encontró algún registro.

## Paso 1. Agregar la condición

Debajo de **ConsultarDestino**, dentro de **Aplicar a cada uno**:

1. Seleccioná **+**.
2. Buscá **Condición**.
3. Agregá la acción.

## Paso 2. Configurar la expresión

En el primer campo:

1. Seleccioná **fx**.
2. Ingresá:

```text
length(body('ConsultarDestino')?['value'])
```

3. Seleccioná el operador:

   **es igual a**

4. En el último campo, ingresá:

   **0**

### ¿Qué significa?

La acción **ConsultarDestino** devuelve una colección de registros.

La función `length()` cuenta cuántos elementos contiene esa colección.

- Si devuelve **0**, la transacción no existe.
- Si devuelve **1**, la transacción ya existe.

Como utilizamos un identificador único, esperamos encontrar como máximo un registro por ID.

## Paso 3. Configurar las ramas

La condición tendrá dos resultados.

### Si es verdadero

Significa que no existe una transacción con ese ID.

Debemos insertar el registro.

1. Mové o recreá la acción **Agregar una fila a una tabla** dentro de la rama **Verdadero**.
2. Conservá la configuración del archivo de destino.
3. Mantené el mapeo de columnas.

### Si es falso

Significa que ya existe una transacción con ese ID.

No agregues ninguna acción.

El flujo continuará con la siguiente transacción.

### Resultado de la lógica

| Resultado de la consulta | Acción |
|---|---|
| No existe el ID | Insertar transacción |
| Existe el ID | No insertar |

**Importante:** La acción de inserción debe quedar únicamente dentro de la rama **Verdadero**. No debe permanecer otra copia fuera de la condición.

---

# Parte 11. Validar la solución

## Paso 1. Guardar el flujo

1. Seleccioná **Guardar**.
2. Verificá que no existan errores de configuración.

## Paso 2. Ejecutar nuevamente

1. Seleccioná **Probar**.
2. Ejecutá el flujo manualmente.
3. Esperá a que finalice.

## Paso 3. Verificar el archivo de destino

Abrí:

**TransaccionesParaRevision.xlsx**

El archivo debe continuar teniendo tres registros.

| ID | Cliente | Importe |
|---|---|---:|
| TX002 | Cliente B | 85000 |
| TX003 | Cliente C | 120000 |
| TX005 | Cliente E | 95000 |

No deben aparecer nuevos duplicados.

---

# Parte 12. Probar con una nueva transacción

Vamos a comprobar que el flujo sigue incorporando información nueva.

## Paso 1. Modificar el archivo de origen

Abrí:

**Transacciones.xlsx**

Agregá una nueva fila a **TablaTransacciones**:

| ID | Cliente | Importe | Estado |
|---|---|---:|---|
| TX006 | Cliente F | 175000 | Completada |

Guardá el archivo.

## Paso 2. Ejecutar el flujo

1. Regresá a Power Automate.
2. Ejecutá **Monitorear transacciones bancarias**.
3. Esperá a que finalice.

## Paso 3. Verificar el resultado

Abrí **TransaccionesParaRevision.xlsx**.

Ahora deberá contener cuatro transacciones:

| ID | Cliente | Importe |
|---|---|---:|
| TX002 | Cliente B | 85000 |
| TX003 | Cliente C | 120000 |
| TX005 | Cliente E | 95000 |
| TX006 | Cliente F | 175000 |

### Resultado esperado

El flujo:

- Identificó la nueva transacción.
- Comprobó que su ID no existía.
- Insertó únicamente el nuevo registro.
- Evitó duplicar las transacciones anteriores.

---

# Parte 13. Analizar el funcionamiento

Respondé las siguientes preguntas:

1. ¿Qué acción permite recuperar los registros desde Excel?
2. ¿Para qué utilizamos Filtrar matriz?
3. ¿Qué función cumple Aplicar a cada uno?
4. ¿Por qué se duplicaron las transacciones durante la segunda ejecución?
5. ¿Qué función cumple el campo ID?
6. ¿Cómo comprobamos si una transacción ya existe?
7. ¿Qué devuelve la función `length()`?
8. ¿Cuándo se ejecuta la acción Agregar una fila a una tabla?
9. ¿Qué significa que una automatización sea idempotente?
10. ¿Qué sucedería si dos ejecuciones del flujo intentaran insertar simultáneamente la misma transacción?

---

# Conclusiones

En este laboratorio construiste una automatización que identifica transacciones bancarias de alto importe y las copia a un archivo Excel destinado a su revisión.

Primero implementaste una solución sencilla y comprobaste su funcionamiento.

Después identificaste un problema de duplicación de registros y modificaste el flujo para evitarlo.

Aprendiste a:

- Integrar archivos Excel mediante Power Automate.
- Leer y filtrar registros.
- Procesar colecciones.
- Insertar información en otro archivo.
- Identificar registros mediante claves únicas.
- Aplicar condiciones para evitar duplicados.
- Verificar el comportamiento de una automatización.

**Concepto clave:** Una automatización no solamente debe ejecutar correctamente sus acciones. También debe garantizar que sus resultados sean consistentes cuando se ejecuta repetidamente.

---

## Consideraciones técnicas

- Los archivos deben estar almacenados en OneDrive para la Empresa o SharePoint.
- Los datos deben estar organizados como tablas de Excel.
- La columna ID debe contener valores únicos en el origen.
- Los importes deben ser numéricos.
- El procesamiento de las filas debe realizarse secuencialmente.
- Las operaciones de Excel Online (Business) pueden presentar demoras antes de que los cambios sean visibles.
- El control de duplicados implementado es adecuado para el escenario secuencial del laboratorio. No constituye una garantía de unicidad ante ejecuciones simultáneas del flujo.
- Para escenarios productivos con mayor volumen de datos, conviene evaluar un almacenamiento que permita imponer restricciones de unicidad.

## Recursos oficiales

- [Conector Excel Online (Business)](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/)
- [Operaciones de datos en Power Automate](https://learn.microsoft.com/en-us/power-automate/data-operations)
- [Procesar colecciones mediante Apply to each](https://learn.microsoft.com/en-us/power-automate/apply-to-each)
- [Control de concurrencia en Power Automate](https://learn.microsoft.com/en-us/power-automate/guidance/coding-guidelines/implement-parallel-execution)
