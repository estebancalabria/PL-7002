# LAB: Business Process Flow para la calificación de clientes empresariales

## Objetivo

Crear un Business Process Flow (BPF) que guíe el proceso de registro y calificación de clientes empresariales mediante Power Apps y Dataverse.

## En este laboratorio aprenderás

- Crear una solución en Power Platform.
- Utilizar una tabla estándar de Microsoft Dataverse.
- Crear un Business Process Flow.
- Organizar un proceso mediante fases y pasos.
- Asociar pasos con columnas de Dataverse.
- Configurar campos obligatorios para controlar el avance entre fases.
- Validar y activar un BPF.
- Crear una aplicación basada en modelos (Model-driven App).
- Ejecutar y verificar un proceso de negocio desde la aplicación.

---

## Pasos

### Paso 1. Comprender el escenario de negocio

Una empresa recibe contactos de posibles clientes corporativos.

Antes de iniciar una relación comercial, el equipo necesita registrar la empresa, investigar su potencial comercial y completar los datos necesarios para establecer contacto.

Este trabajo puede realizarse en diferentes momentos y por distintas personas.

Para estandarizar el procedimiento, implementaremos un Business Process Flow con tres fases:

| Fase | Objetivo | Información |
|---|---|---|
| Registro | Identificar al potencial cliente | Nombre de cuenta |
| Calificación | Evaluar su potencial comercial | Sector, ingresos anuales |
| Contacto comercial | Completar los datos de contacto | Teléfono |

El proceso utilizará cuatro pasos de datos (Data Steps).

No crearemos tablas ni columnas personalizadas. Utilizaremos la tabla estándar **Cuenta (Account)** de Dataverse.

---

### Paso 2. Crear una solución

1. Ingresar a https://make.powerapps.com.
2. Seleccionar el entorno que utilizarás para el laboratorio.
3. En el menú izquierdo, seleccionar **Soluciones**.
4. Seleccionar **Nueva solución**.
5. Completar los siguientes campos:

| Campo | Valor |
|---|---|
| Nombre para mostrar | CalificacionClientes |
| Nombre | CalificacionClientes |
| Editor | Editor predeterminado de la organización |
| Versión | 1.0.0.0 |

6. Seleccionar **Crear**.

La solución permitirá organizar el Business Process Flow y la aplicación que construiremos.

---

### Paso 3. Agregar la tabla Cuenta a la solución

1. Abrir la solución **CalificacionClientes**.
2. Seleccionar **Agregar existente**.
3. Elegir **Tabla**.
4. Buscar la tabla **Cuenta (Account)**.
5. Seleccionarla.
6. Seleccionar **Siguiente**.
7. Mantener las opciones predeterminadas para los objetos y metadatos de la tabla.
8. Seleccionar **Agregar**.

La solución incluirá la tabla estándar Cuenta.

**Importante:** agregar una tabla existente a una solución no crea una nueva tabla en Dataverse.

---

### Paso 4. Crear el Business Process Flow

1. Dentro de la solución, seleccionar **Nuevo**.
2. Elegir **Automatización → Proceso → Flujo de proceso de negocio**.
3. Completar:

| Campo | Valor |
|---|---|
| Nombre para mostrar | Calificación de clientes empresariales |
| Nombre | Generado automáticamente |
| Tabla | Cuenta |

4. Seleccionar **Crear**.

Se abrirá el diseñador del Business Process Flow.

Inicialmente aparecerá una fase asociada a la tabla Cuenta.

---

### Paso 5. Configurar la primera fase: Registro

1. Seleccionar la fase inicial.
2. Abrir la pestaña **Propiedades**.
3. En **Nombre para mostrar**, escribir:

   `Registro`

4. Seleccionar **Aplicar**.

Esta fase representa el registro inicial de un potencial cliente empresarial.

---

### Paso 6. Agregar la segunda fase: Calificación

1. Abrir la pestaña **Componentes**.
2. Localizar el componente **Fase (Stage)**.
3. Arrastrarlo al símbolo **+** ubicado a la derecha de la fase Registro.
4. Seleccionar la nueva fase.
5. Abrir **Propiedades**.
6. Configurar:

| Campo | Valor |
|---|---|
| Nombre para mostrar | Calificación |
| Tabla | Cuenta |

7. Seleccionar **Aplicar**.

Esta fase representa la investigación comercial de la empresa.

---

### Paso 7. Agregar la tercera fase: Contacto comercial

1. Abrir nuevamente **Componentes**.
2. Arrastrar otra **Fase (Stage)** a continuación de Calificación.
3. Seleccionar la nueva fase.
4. Abrir **Propiedades**.
5. Configurar:

| Campo | Valor |
|---|---|
| Nombre para mostrar | Contacto comercial |
| Tabla | Cuenta |

6. Seleccionar **Aplicar**.

El proceso tendrá tres fases:

1. Registro
2. Calificación
3. Contacto comercial

---

### Paso 8. Agregar un Data Step a la fase Registro

Vamos a asociar un paso del BPF con una columna de Dataverse.

1. Seleccionar la fase **Registro**.
2. Seleccionar **Detalles** para expandirla.
3. Abrir la pestaña **Componentes**.
4. Arrastrar un componente **Paso de datos (Data Step)** dentro de la fase.
5. Seleccionar el paso agregado.
6. Abrir **Propiedades**.
7. Configurar:

| Campo | Valor |
|---|---|
| Nombre del paso | Identificar empresa |
| Campo de datos | Nombre de cuenta |
| Obligatorio | Sí |

8. Seleccionar **Aplicar**.

El campo **Nombre de cuenta (Account Name)** permitirá identificar a la empresa.

Este dato es obligatorio para avanzar a la siguiente fase.

---

### Paso 9. Agregar Data Steps a la fase Calificación

En esta fase registraremos información para evaluar el potencial comercial de la empresa.

#### Agregar el campo Sector

1. Seleccionar la fase **Calificación**.
2. Expandir sus detalles.
3. Arrastrar un componente **Paso de datos**.
4. Seleccionar el nuevo paso.
5. Configurar:

| Campo | Valor |
|---|---|
| Nombre del paso | Identificar sector |
| Campo de datos | Sector (Industry) |
| Obligatorio | No |

6. Seleccionar **Aplicar**.

#### Agregar el campo Ingresos anuales

1. Arrastrar otro componente **Paso de datos** dentro de la misma fase.
2. Seleccionar el nuevo paso.
3. Configurar:

| Campo | Valor |
|---|---|
| Nombre del paso | Evaluar ingresos |
| Campo de datos | Ingresos anuales (Annual Revenue) |
| Obligatorio | Sí |

4. Seleccionar **Aplicar**.

**Importante:** el campo Ingresos anuales será obligatorio para avanzar a la siguiente fase.

Esto permitirá demostrar el mecanismo de **Stage Gating**.

El BPF impedirá avanzar mientras no se complete este dato.

---

### Paso 10. Agregar un Data Step a la fase Contacto comercial

1. Seleccionar la fase **Contacto comercial**.
2. Expandir sus detalles.
3. Arrastrar un componente **Paso de datos**.
4. Seleccionar el nuevo paso.
5. Abrir **Propiedades**.
6. Configurar:

| Campo | Valor |
|---|---|
| Nombre del paso | Registrar teléfono |
| Campo de datos | Teléfono principal (Main Phone) |
| Obligatorio | No |

7. Seleccionar **Aplicar**.

Esta fase permitirá completar la información necesaria para contactar a la empresa.

---

### Paso 11. Guardar y validar el BPF

1. En la barra superior del diseñador, seleccionar **Guardar (Save)**.
2. Seleccionar **Validar (Validate)**.
3. Revisar el resultado.

Si aparecen errores:

1. Seleccionar el componente que presenta el error.
2. Revisar sus propiedades.
3. Corregir la configuración.
4. Seleccionar **Aplicar**.
5. Ejecutar nuevamente la validación.

El proceso debe superar la validación antes de activarse.

---

### Paso 12. Activar el BPF

1. Una vez validado, seleccionar **Activar (Activate)**.
2. Confirmar la activación si aparece una solicitud.
3. Esperar a que finalice el proceso.

El BPF quedará disponible para utilizarse en aplicaciones basadas en modelos, de acuerdo con los permisos del usuario.

---

### Paso 13. Crear una aplicación basada en modelos

Ahora vamos a construir una aplicación sencilla para utilizar el BPF.

1. Regresar a https://make.powerapps.com.
2. Abrir la solución **CalificacionClientes**.
3. Seleccionar **Nuevo → Aplicación → Aplicación basada en modelos**.
4. Asignar el nombre:

   `Gestión de clientes empresariales`

5. Seleccionar **Crear**.

Se abrirá el diseñador de aplicaciones basadas en modelos.

---

### Paso 14. Incorporar la tabla Cuenta a la aplicación

1. En el diseñador de la aplicación, seleccionar **Agregar página**.
2. Elegir **Tabla de Dataverse**.
3. Buscar la tabla **Cuenta (Account)**.
4. Seleccionarla.
5. Seleccionar **Agregar**.

La aplicación incorporará una página para consultar y administrar registros de empresas.

No necesitamos diseñar formularios personalizados para este laboratorio.

Utilizaremos los formularios estándar de la tabla Cuenta.

---

### Paso 15. Incorporar el Business Process Flow

1. Comprobar que el BPF **Calificación de clientes empresariales** esté activado.
2. Regresar al diseñador de la aplicación.
3. Revisar los componentes o procesos de negocio disponibles para la aplicación.
4. Si aparece una sección **Flujos de proceso de negocio (Business Process Flows)**, seleccionar el proceso **Calificación de clientes empresariales** para incluirlo.
5. Guardar los cambios.

**Importante:** según la versión del diseñador, el BPF puede administrarse desde los componentes de la aplicación o desde la solución.

El proceso debe estar activado y disponible para la aplicación y el usuario.

---

### Paso 16. Publicar la aplicación

1. Seleccionar **Guardar**.
2. Seleccionar **Publicar** o **Guardar y publicar**, según la interfaz.
3. Esperar a que finalice la publicación.
4. Seleccionar **Reproducir (Play)**.

Se abrirá la aplicación **Gestión de clientes empresariales**.

---

## Verificación

### Prueba 1. Registrar un potencial cliente

1. Abrir la aplicación **Gestión de clientes empresariales**.
2. Ingresar a **Cuentas**.
3. Seleccionar **Nuevo**.
4. Completar el nombre:

   `Contoso Argentina`

5. Completar cualquier otro campo obligatorio que solicite el formulario.
6. Guardar el registro.

**Resultado esperado:**

- Se crea un registro en Dataverse.
- Aparece el BPF en la parte superior del formulario.
- La fase inicial es **Registro**.
- Se muestra el paso **Identificar empresa**.

---

### Prueba 2. Avanzar a la fase Calificación

1. Seleccionar la fase **Registro**.
2. Comprobar que el nombre de la empresa está completo.
3. Seleccionar **Siguiente fase (Next Stage)**.

**Resultado esperado:**

- El BPF permite avanzar.
- La fase activa cambia a **Calificación**.
- Aparecen los pasos **Identificar sector** y **Evaluar ingresos**.

---

### Prueba 3. Verificar el control de campos obligatorios

1. En la fase **Calificación**, seleccionar un sector para la empresa.
2. Dejar vacío el campo **Ingresos anuales**.
3. Intentar avanzar a **Contacto comercial**.

**Resultado esperado:**

El BPF impide avanzar porque el campo **Ingresos anuales** es obligatorio.

Esto demuestra el funcionamiento de **Stage Gating**.

---

### Prueba 4. Completar la calificación

1. Regresar a la fase **Calificación**.
2. Completar los siguientes valores:

| Campo | Valor |
|---|---|
| Sector | Seleccionar una opción disponible |
| Ingresos anuales | 5000000 |

3. Guardar los cambios.
4. Seleccionar **Siguiente fase**.

**Resultado esperado:**

- El BPF permite avanzar.
- La fase activa cambia a **Contacto comercial**.
- Se muestra el paso **Registrar teléfono**.

---

### Prueba 5. Completar el contacto comercial

1. En la fase **Contacto comercial**, completar el teléfono:

   `+54 11 5555-0100`

2. Guardar los cambios.
3. Seleccionar **Finalizar (Finish)** en el BPF.

**Resultado esperado:**

- El proceso queda finalizado.
- La información ingresada permanece almacenada en Dataverse.
- El BPF refleja que se completaron las tres fases.

---

### Prueba 6. Verificar los datos almacenados

1. Regresar a la aplicación.
2. Abrir la sección **Cuentas**.
3. Buscar el registro:

   `Contoso Argentina`

4. Abrirlo.
5. Revisar los valores registrados.

Comprobar:

- Nombre de cuenta: Contoso Argentina.
- Sector: el seleccionado durante la prueba.
- Ingresos anuales: 5000000.
- Teléfono principal: +54 11 5555-0100.

Los datos deben permanecer almacenados en Dataverse.

---

## Conclusiones

En este laboratorio aprendimos a:

- Representar un proceso de negocio mediante un Business Process Flow.
- Utilizar una tabla estándar de Dataverse sin crear estructuras personalizadas.
- Organizar el trabajo mediante fases y pasos.
- Asociar Data Steps con columnas de Dataverse.
- Establecer campos obligatorios para controlar el avance.
- Validar y activar un Business Process Flow.
- Incorporar un proceso de negocio a una aplicación basada en modelos.
- Guiar al usuario durante la calificación de un cliente empresarial.
- Verificar que la información ingresada queda almacenada en Dataverse.

**Resultado final:** construimos una aplicación que permite registrar y calificar clientes empresariales mediante un Business Process Flow de tres fases, controlando el avance del usuario y manteniendo la información en Dataverse.
