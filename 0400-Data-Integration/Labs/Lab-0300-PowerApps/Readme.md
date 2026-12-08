# Laboratorio: Ejecutar un flujo de Power Automate desde Power Apps

**Curso:** PL-7002 – Crear y administrar procesos automatizados mediante Power Automate  
**Duración estimada:** 30–40 minutos  
**Modalidad:** Laboratorio práctico

## Objetivo

Crear una aplicación sencilla en Microsoft Power Apps que permita ejecutar un flujo de Power Automate mediante un botón.

Cada vez que el usuario presione el botón, el flujo creará automáticamente un registro en una lista de SharePoint.

Al finalizar el laboratorio, podrás:

- Crear una aplicación de lienzo en Power Apps.
- Incorporar un botón a una aplicación.
- Crear un flujo con el desencadenador Power Apps (V2).
- Vincular un flujo de Power Automate con una aplicación.
- Utilizar la propiedad `OnSelect` de un botón.
- Crear registros automáticamente en SharePoint.
- Ejecutar la aplicación desde un dispositivo móvil.

## Requisitos previos

- Acceso a Microsoft Power Apps.
- Acceso a Microsoft Power Automate.
- Acceso a un sitio de SharePoint.
- Permisos para crear listas y agregar elementos.
- Aplicación móvil Power Apps instalada en Android o iOS para realizar la última parte del laboratorio.

---

# Parte 1. Preparar la lista de SharePoint

Vamos a crear una lista donde se almacenarán los registros generados por nuestra aplicación.

## Paso 1. Crear una lista

1. Abrí el sitio de SharePoint donde vas a trabajar.
2. Seleccioná **Nuevo → Lista**.
3. Elegí **Lista en blanco**.
4. Ingresá el nombre:

   **Registros Power Apps**

5. Seleccioná **Crear**.

## Paso 2. Verificar la estructura

Para este laboratorio utilizaremos únicamente la columna predeterminada:

| Columna | Tipo |
|---|---|
| Título | Una línea de texto |

No es necesario agregar columnas adicionales.

Cada vez que se ejecute el flujo, se creará un nuevo elemento en esta lista.

---

# Parte 2. Crear una aplicación en Power Apps

## Paso 1. Acceder a Power Apps

1. Ingresá a [Power Apps](https://make.powerapps.com).
2. Iniciá sesión con tu cuenta de Microsoft 365.
3. Seleccioná el entorno donde vas a trabajar.
4. En el menú izquierdo, seleccioná **Crear**.
5. Elegí crear una **Aplicación de lienzo en blanco**.
6. Seleccioná el formato **Teléfono**, si aparece disponible.
7. Asignale el nombre:

   **Ejecutar automatización**

8. Creá la aplicación.

Se abrirá Power Apps Studio.

## Paso 2. Agregar un botón

1. En Power Apps Studio, seleccioná **Insertar**.
2. Buscá el control **Botón**.
3. Agregalo a la pantalla.
4. Seleccioná el botón.
5. Modificá su propiedad **Text** para mostrar:

   **Ejecutar flujo**

6. Ajustá su tamaño y posición para que quede visible en el centro de la pantalla.

Por ahora, el botón no realizará ninguna acción.

---

# Parte 3. Crear el flujo de Power Automate

Vamos a crear el flujo directamente desde Power Apps.

## Paso 1. Abrir Power Automate

1. En Power Apps Studio, buscá el ícono **Power Automate** en el menú lateral.
2. Seleccionalo.
3. En el panel que aparece, seleccioná **Crear nuevo flujo**.
4. Elegí **Crear desde cero**.

Se abrirá el diseñador de Power Automate.

## Paso 2. Configurar el desencadenador

1. Verificá que el flujo utilice el desencadenador:

   **Power Apps (V2)**

2. Asignale el nombre:

   **RegistrarSolicitud**

3. No agregues parámetros de entrada por el momento.

Este desencadenador permitirá ejecutar el flujo desde nuestra aplicación de Power Apps.

## Paso 3. Agregar una acción de SharePoint

1. Debajo del desencadenador, seleccioná **+**.
2. Seleccioná **Agregar una acción**.
3. Buscá el conector **SharePoint**.
4. Seleccioná **Crear elemento**.
5. Configurá los siguientes campos:

| Campo | Valor |
|---|---|
| Dirección del sitio | Sitio donde creaste la lista |
| Nombre de lista | Registros Power Apps |
| Título | Registro creado desde Power Apps |

## Paso 4. Incorporar la fecha y hora

Para distinguir los registros creados en cada ejecución, vamos a utilizar una expresión.

1. Seleccioná el campo **Título**.
2. Conservá el texto:

   **Registro creado desde Power Apps -**

3. Después del guion, seleccioná **fx**.
4. Ingresá la expresión:

```text
utcNow()
```

5. Insertá la expresión.

De esta manera, cada registro incluirá la fecha y hora de ejecución en UTC.

## Paso 5. Guardar el flujo

1. Seleccioná **Guardar**.
2. Verificá que el flujo no presente errores de configuración.
3. Regresá a Power Apps Studio.

---

# Parte 4. Vincular el flujo con el botón

## Paso 1. Agregar el flujo a la aplicación

1. En Power Apps Studio, abrí nuevamente el panel **Power Automate**.
2. Buscá el flujo **RegistrarSolicitud**.
3. Si todavía no aparece vinculado, seleccioná **Agregar flujo** y elegilo.
4. Verificá que figure entre los flujos disponibles en la aplicación.

## Paso 2. Configurar el botón

1. Seleccioná el botón **Ejecutar flujo**.
2. En el selector de propiedades, elegí **OnSelect**.
3. Ingresá la siguiente fórmula:

```powerfx
RegistrarSolicitud.Run()
```

### ¿Qué hace esta fórmula?

- `RegistrarSolicitud` identifica el flujo vinculado.
- `.Run()` ejecuta el flujo.
- Los paréntesis están vacíos porque no definimos parámetros de entrada.

**Importante:** El nombre utilizado en la fórmula debe coincidir con el nombre que Power Apps reconoce para el flujo agregado. Si el editor propone otro identificador, utilizá el que aparece en Power Apps.

---

# Parte 5. Probar la aplicación

## Paso 1. Ejecutar desde Power Apps Studio

1. Seleccioná **Vista previa**.
2. Presioná el botón **Ejecutar flujo**.
3. Si aparece una solicitud de autorización para utilizar las conexiones, revisala y aceptala.
4. Esperá unos segundos.

## Paso 2. Verificar Power Automate

1. Abrí [Power Automate](https://make.powerautomate.com).
2. Seleccioná el entorno correspondiente.
3. Accedé a **Mis flujos**.
4. Buscá **RegistrarSolicitud**.
5. Abrí el historial de ejecuciones.
6. Verificá que el flujo se haya ejecutado correctamente.

## Paso 3. Verificar SharePoint

1. Regresá al sitio de SharePoint.
2. Abrí la lista **Registros Power Apps**.
3. Comprobá que se creó un elemento con un título similar a:

   **Registro creado desde Power Apps - 2026-12-08T20:00:00Z**

La fecha y hora dependerán del momento de ejecución.

### Resultado esperado

Cada vez que presionamos el botón, Power Automate crea un nuevo elemento en SharePoint.

---

# Parte 6. Guardar y publicar la aplicación

## Paso 1. Guardar

1. Regresá a Power Apps Studio.
2. Salí de la vista previa.
3. Seleccioná **Guardar**.
4. Verificá que la aplicación se haya guardado correctamente.

## Paso 2. Publicar

1. Seleccioná **Publicar**.
2. Confirmá la publicación de la versión actual.

La aplicación estará disponible para ejecutarse desde Power Apps.

**Nota:** Si otros participantes necesitan utilizar tu aplicación, también tendrás que compartirla con ellos y asegurarte de que tengan los permisos necesarios para ejecutar el flujo y acceder a SharePoint.

---

# Parte 7. Ejecutar el flujo desde un dispositivo móvil

## Paso 1. Abrir Power Apps Mobile

1. Instalá la aplicación **Microsoft Power Apps** desde Google Play o App Store.
2. Abrí la aplicación.
3. Iniciá sesión con la misma cuenta de Microsoft 365.
4. Buscá la aplicación:

   **Ejecutar automatización**

5. Abrila.

## Paso 2. Ejecutar el flujo

1. Presioná el botón **Ejecutar flujo**.
2. Si aparece una solicitud de autorización, completala.
3. Esperá unos segundos.

El botón ejecutará el flujo de Power Automate desde el dispositivo móvil.

## Paso 3. Verificar el resultado

1. Abrí SharePoint desde el navegador.
2. Accedé a la lista **Registros Power Apps**.
3. Comprobá que se creó un nuevo elemento.

También podés verificar la ejecución desde el historial de Power Automate.

### Resultado esperado

La aplicación móvil ejecuta el flujo y crea un registro en SharePoint, del mismo modo que cuando utilizamos la aplicación desde el navegador.

---

# Parte 8. Analizar el funcionamiento

Respondé las siguientes preguntas:

1. ¿Qué desencadenador utiliza el flujo?
2. ¿Qué diferencia existe entre ejecutar un flujo desde Power Apps y ejecutarlo manualmente desde Power Automate?
3. ¿Qué propiedad del botón permite ejecutar el flujo?
4. ¿Para qué utilizamos `.Run()`?
5. ¿Qué acción crea el registro en SharePoint?
6. ¿Qué sucedería si presionáramos el botón cinco veces?
7. ¿Podríamos agregar parámetros para enviar información desde Power Apps hacia Power Automate?

---

# Conclusiones

En este laboratorio creaste una aplicación de Power Apps que permite ejecutar un flujo de Power Automate mediante un botón.

Aprendiste a:

- Crear una aplicación de lienzo.
- Incorporar controles interactivos.
- Utilizar el desencadenador Power Apps (V2).
- Vincular aplicaciones con flujos.
- Ejecutar flujos mediante la propiedad `OnSelect`.
- Crear registros automáticamente en SharePoint.
- Publicar y ejecutar aplicaciones desde dispositivos móviles.

**Concepto clave:** Power Apps proporciona la interfaz de usuario, mientras que Power Automate ejecuta la lógica de automatización. Ambas herramientas pueden integrarse para construir soluciones que conecten aplicaciones, procesos y datos.
