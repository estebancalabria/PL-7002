# 0600 - Excel Integration

## Objetivo

Integrar **Excel Online (Business)** con **Power Automate** para automatizar el procesamiento de datos y aplicar reglas de negocio sin modificar manualmente cada registro.

## Conceptos principales

- **Tablas de Excel:** los datos deben estar organizados como tablas y almacenados en OneDrive para la Empresa o SharePoint.
- **Enumerar las filas de una tabla:** obtiene los registros de un archivo Excel.
- **Filtrar matriz (Filter array):** selecciona los registros que cumplen una condición.
- **Aplicar a cada uno (Apply to each):** procesa cada registro seleccionado.
- **Agregar una fila a una tabla:** copia información a otro archivo Excel.
- **Condiciones y expresiones:** permiten validar datos antes de ejecutar acciones.
- **Idempotencia:** evita que ejecuciones repetidas generen registros duplicados.

## Laboratorio integrador: monitoreo de transacciones

El laboratorio trabaja con dos archivos:

- `Transacciones.xlsx`: contiene las operaciones bancarias de origen.
- `TransaccionesParaRevision.xlsx`: recibe las operaciones cuyo importe supera **50.000** para su posterior análisis.

### Etapas

1. Leer las transacciones desde Excel.
2. Filtrar las operaciones que superan el importe definido.
3. Copiar las operaciones seleccionadas al segundo archivo.
4. Ejecutar nuevamente el flujo y observar la aparición de duplicados.
5. Mejorar el flujo para consultar el **ID** antes de insertar cada registro.
6. Comprobar que una nueva ejecución no duplica las transacciones existentes y sí incorpora las nuevas.

## Consideraciones

- Utilizar identificadores únicos para comparar registros.
- Mantener las escrituras al archivo de destino en forma secuencial.
- Tener en cuenta que Excel Online (Business) puede presentar demoras al reflejar cambios.
- La validación previa del ID evita duplicados en el escenario secuencial del laboratorio, pero no garantiza unicidad ante ejecuciones simultáneas.
- Superar el umbral de importe **no implica que una operación sea sospechosa**: solamente se selecciona para revisión.

## Recursos oficiales

- [Conector Excel Online (Business)](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/)
- [Operaciones de datos en Power Automate](https://learn.microsoft.com/en-us/power-automate/data-operations)
- [Control de concurrencia](https://learn.microsoft.com/en-us/power-automate/guidance/coding-guidelines/implement-parallel-execution)

---

**Idea clave:** automatizar no es solo mover datos, sino aplicar reglas de negocio y asegurar resultados consistentes al repetir el proceso.
