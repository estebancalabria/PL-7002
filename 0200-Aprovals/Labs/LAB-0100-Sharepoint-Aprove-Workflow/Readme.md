# LAB: Aprobación de documentos en SharePoint con Power Automate

## Objetivo

Crear un flujo automatizado para aprobar o rechazar documentos de SharePoint y mover los documentos rechazados a una carpeta específica.

## En este laboratorio aprenderás

- Crear una biblioteca de documentos en SharePoint.
- Crear un flujo automatizado en Power Automate.
- Configurar un desencadenador de SharePoint.
- Implementar una solicitud de aprobación.
- Utilizar condiciones para evaluar el resultado de una aprobación.
- Mover automáticamente archivos entre carpetas de SharePoint.
- Ejecutar y verificar el funcionamiento de un flujo.

---

## Pasos

### Paso 1. Crear una biblioteca de documentos en SharePoint

1. Ingresar al sitio de SharePoint que utilizarás para el laboratorio.
2. En la página principal, seleccionar **Nuevo → Biblioteca de documentos**.
3. Elegir **Biblioteca en blanco**.
4. Asignar el nombre:

   `Approvals Library`

5. Seleccionar **Crear**.

### Paso 2. Crear una carpeta para documentos rechazados

1. Ingresar a la biblioteca **Approvals Library**.
2. Seleccionar **Nuevo → Carpeta**.
3. Asignar el nombre:

   `Rejected Documents`

4. Seleccionar **Crear**.

La biblioteca tendrá la siguiente estructura:

- Approvals Library
  - Rejected Documents

Los documentos nuevos se cargarán directamente en la biblioteca.

Los documentos rechazados se moverán automáticamente a la carpeta **Rejected Documents**.

---

### Paso 3. Crear un flujo automatizado

1. Ingresar a https://make.powerautomate.com.
2. Seleccionar **Crear**.
3. Elegir **Flujo de nube automatizado**.
4. Asignar el nombre:

   `Aprobación de documentos SharePoint`

5. Buscar el desencadenador de SharePoint:

   **Cuando se crea un archivo (solo propiedades)**

6. Seleccionar **Crear**.

Este desencadenador ejecutará el flujo cada vez que se agregue un archivo a la biblioteca configurada.

### Paso 4. Configurar el desencadenador de SharePoint

Seleccionar el desencadenador **Cuando se crea un archivo (solo propiedades)**.

Configurar los siguientes campos:

| Campo | Valor |
|---|---|
| Dirección del sitio | Seleccionar el sitio de SharePoint |
| Nombre de biblioteca | Approvals Library |

El flujo quedará preparado para detectar nuevos documentos.

---

### Paso 5. Agregar una solicitud de aprobación

1. Debajo del desencadenador, seleccionar el botón **+**.
2. Elegir **Agregar una acción**.
3. Buscar el grupo **Aprobaciones estándar**.
4. Seleccionar la acción:

   **Iniciar y esperar una aprobación**

Esta acción enviará una solicitud de aprobación y mantendrá el flujo esperando hasta recibir una respuesta.

### Paso 6. Configurar la aprobación

Completar los siguientes campos:

| Campo | Valor |
|---|---|
| Tipo de aprobación | Aprobar/Rechazar: el primero en responder |
| Título | Document Approval |
| Asignado a | Correo electrónico del aprobador |
| Vínculo del elemento | Vínculo al elemento (contenido dinámico de SharePoint) |

Para este laboratorio, podés utilizar tu propia dirección de correo electrónico como aprobador.

**Configurar el vínculo del documento:**

1. Seleccionar el campo **Vínculo del elemento**.
2. Hacer clic en el ícono del **rayito ⚡ (Contenido dinámico)**.
3. Buscar los valores del desencadenador **Cuando se crea un archivo (solo propiedades)**.
4. Seleccionar **Vínculo al elemento (Link to item)**.

Este vínculo permitirá que el aprobador acceda al documento desde la solicitud recibida.

---

### Paso 7. Agregar una condición

Una vez recibida la respuesta, necesitamos determinar si el documento fue aprobado o rechazado.

1. Debajo de **Iniciar y esperar una aprobación**, seleccionar **+**.
2. Elegir **Agregar una acción**.
3. Buscar el grupo **Control**.
4. Seleccionar **Condición**.

### Paso 8. Configurar la condición

La condición debe evaluar el resultado de la aprobación.

Configurar:

| Campo | Valor |
|---|---|
| Valor izquierdo | Resultado |
| Operador | es igual que |
| Valor derecho | Approve |

**Configurar el valor izquierdo:**

1. Seleccionar el primer campo de la condición.
2. Hacer clic en el ícono del **rayito ⚡ (Contenido dinámico)**.
3. Buscar la acción **Iniciar y esperar una aprobación**.
4. Seleccionar **Resultado**.

**Configurar el operador:**

1. Abrir el desplegable del operador.
2. Seleccionar **es igual que**.

**Configurar el valor derecho:**

1. Seleccionar el campo de la derecha.
2. Escribir manualmente:

   `Approve`

**Importante:**

- El valor **Resultado** debe seleccionarse desde **Contenido dinámico**.
- Debe pertenecer a la acción **Iniciar y esperar una aprobación**.
- El texto `Approve` se escribe manualmente.
- Aunque Power Automate esté en español, el valor de comparación es `Approve`.

La condición genera dos ramas:

**True (Verdadero)**

El documento fue aprobado.

No agregaremos ninguna acción adicional en esta rama.

**False (Falso)**

El documento no fue aprobado.

En esta rama agregaremos una acción para moverlo a la carpeta de documentos rechazados.

---

### Paso 9. Agregar la acción para mover documentos rechazados

1. Dentro de la rama **False**, seleccionar **+**.
2. Elegir **Agregar una acción**.
3. Buscar **SharePoint**.
4. Seleccionar:

   **Mover el archivo**

Esta acción permitirá mover el documento desde la biblioteca hacia la carpeta de documentos rechazados.

### Paso 10. Configurar la acción Mover el archivo

Completar los siguientes campos:

| Campo | Valor |
|---|---|
| Dirección del sitio actual | Sitio de SharePoint utilizado |
| Archivo que se va a mover | Identificador del archivo |
| Dirección del sitio de destino | El mismo sitio de SharePoint |
| Carpeta de destino | /Approvals Library/Rejected Documents |
| Si ya existe otro archivo | Move with a new name |

**Configurar el archivo que se va a mover:**

1. Seleccionar el campo **Archivo que se va a mover**.
2. Hacer clic en el ícono del **rayito ⚡ (Contenido dinámico)**.
3. Buscar los valores del desencadenador **Cuando se crea un archivo (solo propiedades)**.
4. Seleccionar **Identificador (Identifier)**.

**Importante:** no utilizar el vínculo del documento (`Link`) en este campo. La acción necesita el identificador del archivo, no su dirección URL.

**Configurar la carpeta de destino:**

1. Seleccionar el ícono de carpeta.
2. Abrir la biblioteca **Approvals Library**.
3. Seleccionar la carpeta **Rejected Documents**.
4. Confirmar la selección.

### Paso 11. Guardar el flujo

1. Seleccionar **Guardar**.
2. Comprobar que Power Automate no muestre errores de configuración.

El flujo tendrá cuatro componentes principales:

1. **Cuando se crea un archivo (solo propiedades)**.
2. **Iniciar y esperar una aprobación**.
3. **Condición**.
4. **Mover el archivo**, dentro de la rama False.

---

## Verificación

### Prueba 1. Aprobar un documento

1. Ingresar a SharePoint.
2. Abrir la biblioteca **Approvals Library**.
3. Cargar un documento de prueba.
4. Esperar a que Power Automate genere la solicitud de aprobación.
5. Ingresar a https://make.powerautomate.com.
6. Abrir **Elementos de acción → Aprobaciones**.
7. Buscar la solicitud recibida.
8. Seleccionar **Aprobar**.
9. Confirmar la respuesta.

**Resultado esperado:**

- El flujo se ejecuta correctamente.
- La condición devuelve **True**.
- El documento permanece en la biblioteca original.
- No se ejecuta la acción **Mover el archivo**.

### Prueba 2. Rechazar un documento

1. Volver a SharePoint.
2. Abrir **Approvals Library**.
3. Cargar otro documento de prueba.
4. Esperar la solicitud de aprobación.
5. Ingresar a **Elementos de acción → Aprobaciones**.
6. Seleccionar la solicitud correspondiente.
7. Elegir **Rechazar**.
8. Confirmar la respuesta.
9. Volver a SharePoint.
10. Actualizar la biblioteca si es necesario.

**Resultado esperado:**

- El flujo se ejecuta correctamente.
- La condición devuelve **False**.
- Se ejecuta la acción **Mover el archivo**.
- El documento desaparece de la ubicación original.
- El documento aparece en **Rejected Documents**.

### Prueba 3. Revisar el historial de ejecución

1. Ingresar a Power Automate.
2. Seleccionar **Mis flujos**.
3. Abrir el flujo **Aprobación de documentos SharePoint**.
4. Acceder al historial de ejecuciones.
5. Seleccionar una ejecución.
6. Revisar el resultado de cada acción.

Comprobar:

- El desencadenador de SharePoint se ejecutó correctamente.
- La solicitud de aprobación recibió una respuesta.
- La condición evaluó el resultado.
- La rama correspondiente se ejecutó correctamente.

---

## Conclusiones

En este laboratorio aprendimos a:

- Automatizar procesos que comienzan con la creación de documentos en SharePoint.
- Utilizar desencadenadores para iniciar flujos automáticamente.
- Incorporar aprobaciones humanas dentro de un proceso automatizado.
- Utilizar contenido dinámico para conectar las distintas acciones.
- Evaluar respuestas mediante condiciones.
- Ejecutar acciones diferentes según el resultado de una aprobación.
- Mover documentos automáticamente entre carpetas.
- Verificar el comportamiento de un flujo mediante su historial de ejecución.

**Resultado final:** construimos un proceso automatizado de aprobación de documentos que combina SharePoint y Power Automate, sin necesidad de utilizar Copilot.
