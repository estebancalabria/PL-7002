# Power Automate + AI Agents in M365 | Classroom Planning Real

**Fecha:** 9 de diciembre de 2026  
**Proveedor:** NetCom Learning · **Cliente:** Oriental Bank  
**Modalidad:** Microsoft Teams · **Track:** 2 · **Instructor:** Mct Esteban Calabria  
**Propósito:** registrar lo efectivamente desarrollado, no el programa previsto.

> **Criterio temporal:** las cinco transcripciones aportadas duran 82, 62, 72, 55 y 55 minutos (326 minutos de grabación). Los horarios de inicio y fin de los archivos no encajan exactamente entre sí: algunas grabaciones se solapan y hay huecos que incluyen pausas y tiempo no documentado. Por eso se distinguen **duración grabada**, **pausa anunciada** y **duración real no verificable**. No se presentan estimaciones como mediciones exactas.

## Cronograma 

| Secuencia | Bloque real | Duración documentada | Pausa siguiente |
|---|---|---:|---|
| 1 | Exploración de Microsoft 365 y Power Platform; tenant, entornos, Dataverse, soluciones, gobernanza, programa y recursos | 82 min | Break de **10 min**, anunciado al cierre |
| 2 | Primer flujo: Outlook, MSN Weather, contenido dinámico, pruebas, historial y recurrencia | 62 min | Almuerzo de **1 hora**, anunciado al cierre |
| 3 | Kahoot; expresiones y fechas; diagnóstico con Copilot; Microsoft Forms → Outlook | 72 min | Break de **10 min**, anunciado al cierre |
| 4 | Kahoot; condiciones; conversión de tipos; Microsoft Forms → SharePoint; AI Builder como panorama | 55 min | Merienda de **20 min**, acordada al cierre |
| 5 | Kahoot; Excel → Excel con filtro y bucle; demostración de aprobación humana; cierre | 55 min | Fin de la capacitación |
| **Total de bloques grabados** | | **326 min (5 h 26 min)** | |
| **Pausas expresamente acordadas** | 10 + 60 + 10 + 20 | **100 min (1 h 40 min)** | |
| **Suma de bloques y pausas anunciadas** | | **426 min (7 h 06 min)** | **No equivale a duración total verificada** |

**Observación sobre los tiempos:** el encuentro estaba planificado para 480 minutos (8 horas). La diferencia de **54 minutos** respecto de la suma anterior no se puede atribuir con seguridad a una actividad concreta. Las marcas de inicio de las grabaciones, las transiciones, el inicio del Kahoot y las pausas no permiten reconstruir un cronómetro continuo exacto. En particular, el hueco entre las partes 4 y 5 es mayor que los 20 minutos de merienda anunciados; no debe interpretarse automáticamente como una merienda de 56 minutos.

---

## 1. Introducción al ecosistema Power Platform | 82 min

- Recorrido participativo por los portales de Power Automate, Power Apps, Power BI y administración de Power Platform.
- Exploración de plantillas para identificar oportunidades de automatización relacionadas con el trabajo diario.
- Revisión de aplicaciones de Microsoft 365: Outlook, calendario, Teams, Excel, OneDrive, SharePoint, OneNote y Forms; mención de Planner.
- Comparación de idiomas e interfaces, reconocimiento de herramientas disponibles y posibilidad de acceso móvil.
- Conceptos de **tenant**, **entornos** (Default, prueba, sandbox y producción), **Dataverse**, **tablas**, **soluciones**, **licencias**, permisos y gobernanza.
- Navegación por Power Apps para observar tablas de Dataverse; intento de crear una solución y reconocimiento de restricciones de permisos.
- Presentación del programa, los laboratorios y el repositorio de GitHub; referencia a Microsoft Learn y Applied Skills.
- Enfoque del curso: pasar de tareas manuales a procesos integrados, con criterio de negocio, IA asistiva y supervisión humana.

**Participación relevante:** se indagó qué herramientas usaban; un participante propuso agregar Forms; se detectaron diferencias de permisos y conocimientos.

**Break anunciado:** 10 minutos.

## 2. Primer flujo, integración externa y recurrencia | 62 min

- Creación de un flujo desde cero con **Manually trigger a flow**.
- Reconocimiento de desencadenadores manuales, programados y basados en eventos; exploración de acciones y favoritos.
- Acción **Office 365 Outlook → Send an email (V2)**: conexión, autenticación, destinatario, asunto y cuerpo.
- Guardado, ejecución de prueba, ejecución desde **My flows**, revisión de historial, entradas, salidas y analítica.
- Ampliación del flujo con **MSN Weather → Get forecast for today**, usando San Juan, Puerto Rico como ejemplo.
- Incorporación de fecha, condiciones, precipitación, humedad y temperaturas mediante **contenido dinámico**.
- Introducción al botón **fx**, a Code View y a las salidas JSON para depuración.
- Sustitución del desencadenador manual por **Recurrence**, con ejecución diaria a las 7:00 según la configuración mostrada.
- Uso de Copilot y capturas de pantalla para resolver dudas de configuración.

**Resultado demostrado:** envío de correo con datos meteorológicos y transformación del flujo en uno programado.

**Almuerzo anunciado:** 1 hora.

## 3. Expresiones, fechas y Microsoft Forms | 72 min

- **Kahoot de repaso** sobre conceptos iniciales.
- Recuperación de una pregunta de participantes sobre el formato de fecha.
- Uso de **formatDateTime()** y contenido dinámico para presentar una fecha como día/mes/año.
- Exploración de acciones de fecha y hora; incorporación de **Get current time**.
- Errores al modificar el flujo, uso de **Flow Checker**, **Code View**, JSON y Copilot para investigar referencias inválidas.
- Distinción entre expresiones y acciones, con énfasis en probar cada modificación.
- Creación con Copilot de un formulario de evaluación de servicio: puntuación de 1 a 5 y comentario libre.
- Flujo **Microsoft Forms → When a new response is submitted → Get response details → Send an email (V2)**.
- Uso del **Response ID** y del contenido dinámico para enviar puntuación y comentario por correo.
- Prueba real enviando una respuesta y verificando el correo recibido.

**Participación relevante:** dificultades con el botón Add oculto por el tamaño de ventana; ayuda de un participante para diagnosticar referencias; propuesta de registrar respuestas en una lista de SharePoint.

**Break anunciado:** 10 minutos.

## 4. Condiciones y listas de SharePoint | 55 min

- **Kahoot de repaso**.
- Incorporación de **Control → Condition** para procesar calificaciones **menores o iguales a 2**.
- Reubicación de la acción de correo en la rama **True** y recomendación de renombrar condiciones y agregar notas.
- Diagnóstico de incompatibilidad entre una calificación recibida como texto y un umbral numérico.
- Uso de **int()** para convertir el dato antes de compararlo; prueba de las ramas.
- Presentación exploratoria de **AI Builder** y capacidades de IA, sin laboratorio completo.
- Acceso a un sitio de SharePoint; intento de crear biblioteca, descartado por problemas de permisos.
- Creación/demostración de lista **RevisionEncuesta**, con columnas numérica de puntuación y textual de observación.
- Sustitución del correo por **SharePoint → Create item** para registrar evaluaciones bajas.
- Mapeo de puntuación con expresión numérica y observación desde Forms.
- Prueba que creó un elemento; se detectó que el campo de observación había recibido por error la puntuación.

**Resultado demostrado:** una respuesta de baja calificación generó un registro en SharePoint. **Limitación:** no quedó confirmado que todos los participantes pudieran crear la lista por sus permisos.

**Merienda anunciada y acordada:** 20 minutos (la pausa comenzó algo más tarde de lo inicialmente previsto).

## 5. Excel, decisiones humanas y cierre | 55 min

- **Kahoot de repaso**.
- Creación de dos libros de Excel: **Transacciones** y **Transacciones para informar**, con columnas **Cliente** y **Monto**.
- Conversión de los datos en tablas y almacenamiento en OneDrive para la Empresa.
- Creación del flujo **Revisar transacciones**, con desencadenador manual.
- **Excel Online (Business) → List rows present in a table** para leer registros.
- **Control → Apply to each** sobre la colección `value`.
- Condición sobre el **monto de la fila actual**, convertido a número, para detectar transacciones superiores a **10.000**.
- **Excel Online (Business) → Add a row into a table** para copiar filas al segundo libro.
- Prueba: se copiaron dos importes correctamente, pero el campo Cliente estaba mal referenciado; se detectó y corrigió la expresión.
- **Demostración final**, no práctica completa de todos los participantes: **Start and wait for an approval**, con decisiones Approve/Reject y condición posterior.
- Se rechazó una transacción y se aprobó otra; la rechazada se registró en el Excel para informar y la aprobada no.
- Cierre oral: repaso del ecosistema, pensar procesos, comenzar pequeño, probar, documentar, apoyarse en Copilot, respetar permisos y mantener criterio humano.
- Agradecimiento a los participantes y referencia al repositorio para continuar practicando.

**Resultado demostrado:** flujo de datos entre dos Excel y una decisión humana que determina qué transacción se informa.

---

## Qué se cubrió realmente

| Tema | Alcance real |
|---|---|
| Ecosistema, entornos, Dataverse y soluciones | Exploración y explicación conceptual |
| Flujos manuales, programados y basados en eventos | Los tres se construyeron o probaron |
| Conectores, conexiones y contenido dinámico | Práctica con Outlook, MSN Weather, Forms, Excel y SharePoint |
| Expresiones y tipos de datos | Práctica con fechas, números y referencias de filas |
| Condiciones y bucles | Práctica con Forms y Excel |
| Aprobaciones y Human-in-the-Loop | Demostración funcional al final |
| Historial, Code View, Flow Checker y diagnóstico | Uso transversal durante los ejercicios |
| IA con Copilot | Asistencia transversal para fórmulas, configuración y errores |
| AI Builder | Exploración de acciones y posibilidades; sin ejecución completa |
| Teams | Navegación y mención; sin laboratorio de automatización con Teams |
| Prevención de duplicados | No se implementó |
| Manejo estructurado de errores (Scope, Run After, Try/Catch) | No se realizó el laboratorio específico |
| Integraciones SQL, Planner, Power Apps y Dataverse | Conceptuales o mencionadas; sin laboratorios de integración completos |

## Dinámica y decisiones pedagógicas observadas

- Se priorizó que los participantes construyeran y probaran automatizaciones antes que recorrer todo el programa previsto.
- Los laboratorios evolucionaron a partir de necesidades y preguntas: formato de fechas, Forms y lista de SharePoint.
- Se trabajó con errores reales y se verificaron tanto estados de ejecución como resultados de datos.
- Los Kahoot se usaron como repaso y comprobación de conceptos al retomar bloques.
- El último ejercicio se simplificó a dos columnas y terminó como demostración de aprobación por falta de tiempo.
- El repositorio quedó como material complementario para temas y laboratorios no realizados.


- **No asumir permisos uniformes:** algunos participantes no pudieron crear recursos en SharePoint.
- **No atribuir a la merienda todo el intervalo sin grabación:** solo están confirmados los 20 minutos acordados verbalmente.
- **Objetivo efectivamente enfatizado:** identificar oportunidades de automatización empresarial, combinar herramientas y conservar la responsabilidad humana sobre decisiones y resultados.
