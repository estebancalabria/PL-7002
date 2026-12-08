# 0500 - Recurrence: Flujos programados

## Objetivo

Comprender cómo automatizar procesos que deben ejecutarse de forma periódica mediante **flujos de nube programados** (*Scheduled Cloud Flows*) de Microsoft Power Automate.

## ¿Qué es un flujo programado?

Es un flujo que se inicia automáticamente según una programación definida, sin que una persona deba ejecutarlo manualmente ni que ocurra un evento en otro servicio.

Se configura mediante el desencadenador **Recurrencia (Recurrence)**.

Algunos ejemplos:

- Enviar un informe de ventas cada mañana.
- Consultar oportunidades comerciales de lunes a viernes.
- Generar resúmenes semanales.
- Ejecutar tareas de mantenimiento periódicas.

## Configuración de Recurrencia

Los parámetros principales son:

| Parámetro | Función |
|---|---|
| Frecuencia | Unidad de repetición: minuto, hora, día, semana, etc. |
| Intervalo | Cantidad de unidades entre ejecuciones. |
| Zona horaria | Zona utilizada para interpretar la programación. |
| Hora de inicio | Momento a partir del cual se programa la ejecución. |
| Días y horas | Permiten precisar cuándo ejecutar el flujo, según la frecuencia y las opciones disponibles. |

Por ejemplo, una programación semanal con intervalo **1**, de **lunes a viernes** a las **09:00**, permite ejecutar un proceso cada día hábil a esa hora.

## Diferencias entre los tipos de flujos

| Tipo de flujo | ¿Cómo se inicia? | Ejemplo |
|---|---|---|
| Instantáneo | Una persona lo ejecuta | Presionar un botón para crear un recordatorio. |
| Automatizado | Ocurre un evento | Crear una tarea cuando se agrega una fila en Dataverse. |
| Programado | Llega la fecha u hora configurada | Enviar un informe cada mañana. |

## Escenario integrador: informe de oportunidades

El laboratorio de este módulo utiliza un proceso de informes comerciales:

1. **Recurrencia:** inicia el flujo según la programación.
2. **Microsoft Dataverse - Enumerar filas:** consulta oportunidades comerciales.
3. **Filtro OData:** selecciona únicamente las oportunidades con estado **Nuevo**.
4. **Operaciones de datos - Crear tabla HTML:** transforma los registros recuperados en una tabla.
5. **Office 365 Outlook - Enviar un correo electrónico (V2):** envía el informe al destinatario configurado.

### Conceptos complementarios

- **Consultas OData:** permiten filtrar registros antes de procesarlos. Por ejemplo, `nombre_interno_estado eq 1`, siempre que `1` sea el valor real de la opción **Nuevo**.
- **Contenido dinámico:** permite utilizar la colección `value` devuelta por Dataverse.
- **Tablas HTML:** presentan varios registros en un formato adecuado para un informe por correo.
- **Historial de ejecuciones:** permite comprobar cuándo se ejecutó el flujo, su duración y posibles errores.

## Consideraciones importantes

- Configurar correctamente la **zona horaria** para evitar ejecuciones en horarios inesperados.
- Comprobar el **nombre interno** de las columnas y los valores reales de las opciones de Dataverse antes de escribir filtros OData.
- Cargar datos de prueba antes de validar el informe; una tabla vacía no permite comprobar el filtrado.
- Enviar los correos de prueba a la **propia cuenta**, no a una lista de distribución.
- Utilizar **Probar** y el **historial de ejecuciones** para validar el flujo sin esperar necesariamente a la próxima ejecución programada.

## Recursos oficiales

- [Ejecutar un flujo según una programación](https://learn.microsoft.com/es-es/power-automate/run-scheduled-tasks)
- [Filtrar filas mediante OData](https://learn.microsoft.com/es-es/power-apps/developer/data-platform/webapi/query/filter-rows)
- [Operaciones de datos en Power Automate](https://learn.microsoft.com/en-us/power-automate/data-operations)

---

**Idea clave:** un flujo programado automatiza tareas recurrentes y permite combinar una programación temporal con consultas, transformaciones de datos y acciones en otros servicios.
