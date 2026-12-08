# Laboratorio 7 · Respuestas · E055

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?

En 1 sesión logramos rendimientos de 7,7 Llamadas/S. Tiempo P95 de 134.2ms.
Al aumentar a 2 sesiones logramos 15.6 Llamadas/S. El tiempo P95 se mantiene casi igual (130 ms).
Aumentamos a 8 sesiones y mantenemos prácticamente el mismo número de llamadas/s (15.5) que con 2 sesiones. Sin embargo el tiempo P95 aumenta considerablemente hasta 1 027 ms.
De 2 a 8 sesiones no hay ganancia alguna (trabajo), sólo espera. Se recomienda mantener Pool=2 Sesiones (igual al valor de CPU_COUNT ). Este es el máximo número de sesiones concurrentes que puede trabajar en esta base.
Evidencia: 20261205T190520Z_C01_entender.txt, 20261205T191432Z_C01_validar.txt.

2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?

Resmgr:cpu quantum el mayor número de muestras con 8 sesiones. De ASH hay 238 muestras (73,9%) frente a 84 muestras en CPU (26,1%). Con un AAS de 7,8 cuando CPU_COUNT=2, tenemos casi 4 sesiones activas por CPU. Este evento nos indica que la sesión está esperando ser asignada un quantum de CPU, esta asignación la hace el Resource Manager. En este caso particular estamos en modo Oracle Free, por lo cual el límite de 2 CPU lo establece el Resource Manager. Casi 3/4 del tiempo durante la hora punta no corresponde a trabajo, sino a espera en cola.
(Evidencia: 20261205T190814Z_C01_diagnosticar.txt )

3. Comprueba la ley de Little (N = X · R) con tus tres medidas.

Multiplicamos el Throughput (en number of sessions) por la Latency Media en segundos:
1 sesión: 7,7 0,127 ≈ 1,0
2 sesiones: 15,6 0,127≈ 2,0
8 sesiones: 15,5 0,504≈ 7,8
Como el resultado coincide con el número de sesiones estamos cumpliendo con esta Ley. En este caso la tanda de 8 sesiones muestra la lección. Cuando la CPU está saturada no podemos aumentar más el valor de X (15,5). Si queremos aumentar N sólo podemos incrementar R (latencia percibida por cada usuario).
(Evidencia: 20261205T191821Z_C01_observar.txt)

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).

Hard Parses cercanos al 1 por llamada (5047 para 5000). El 86% del tiempo de sesión está destinado al análisis (C03_diagnosticar).
VARIABLES DE ENLACE:
Hard Parses reducido a 31. Tiempo reducido a 120ms (aproximadamente 24 veces menos que con LITERALES). En Shared Pool sólo queda 1 Cursor frente a unos 4000 (un solo uso) (C03_validar)
CURSOR_SHARING=FORCE:
Hard Parses son igual que con Variables de enlace (31). Tiempo ligeramente superior al caso BIND (170ms) (C03_observar).

2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?

El DBA está aplicando FORCE para cambiar los literales de la consulta por variables del sistema (SYS_B_0). Esto soluciona momentáneamente el problema, pero tiene algunas limitaciones:
Cambia todos los literales de la consulta. Incluye aquellos que contenían información relevante para el optimizador (ejemplo valores con diferentes selectividades). Esto puede provocar un empeoramiento del plan de ejecución respecto al que tenía antes de esta medida.

Esconde el problema. La aplicación sigue haciendo concatenación de literales.
Solución correcta: Arreglo de la Aplicación para usar bind variables. Retirar el FORCE una vez este cambio haya sido implementado.

Señales en V$SQL:
- Muestra muchos SQL_ID diferentes. Cada uno con una sola ejecución. Y sólo varía en el valor del literal. Todos están agrupados bajo la misma FORCE_MATCHING_SIGNATURE.
La firma era 1.4573E+19 y reunía 3968 cursores (ver esto manualmente para hacer diagnóstico). El Kit reportó 3926 SQL_ID dentro de esa firma.

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?

Antes de resolver el problema:

Estaba usando la configuración LEGADO. En este caso se escribieron y leyeron 6.294 bloques de TEMP (49,2MB). Para hacer la ordenación completa requería 52,6MB, pero sólo tenía disponible aproximadamente 1MB (1.032KB), entonces se producía un desborde hacia el TEMP y se realizaban 2 pasadas (2 PASSES).
Después de habilitar la gestión automática de PGA:
Se tiene suficiente memoria para realizar la ordenación completa. Se realiza en memoria (OPTIMAL) y no utiliza el TEMP. También el TOP 100 se realiza en memoria (no usa TEMP)
Tiempo de ejecución antes y después:
Antes (con LEGADO – 1.000.000 filas): 1.750 ms.
Después (AUTO Completo – 1.000.000 filas): 570 ms.
Después (AUTO TOP 100 – 100 filas): 70 ms.
Disparador del logon T6.C04_LEGADO está habilitado. Está asociado al evento de LOGON del esquema T6_INF. Ejecuta dos sentencias ALTER SESSION:
ALTER SESSION SET workarea_size_policy = MANUAL; ALTER SESSION SET sort_area_size = 1048576;
Esto inhabilita la gestión automática de PGA y limita el tamaño del área de ordenación a 1MB. Al eliminar este disparador se soluciona el problema.
Evidencia:
20261205T205145Z_C04_provocar.txt 20261205T205216Z_C04_entender.txt 20261205T211831Z_C04_diagnosticar.txt 20261205T212029Z_C04_solucionar.txt

2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

Para el Top 100 basta con seleccionar y ordenar 100 filas. Por esto sólo requiere una pequeña cantidad de memoria (óptimo 0,0MB). Se realiza en modo OPTIMAL. Lee el millón de filas, pero descartando aquellas que no forman parte de las 100 más altas. Por eso cabe en memoria.
Para el reporte completo hay que ordenar 1.000.000 filas y requiere 52,6 MB. Antes, con la configuración LEGADO sólo había disponible aproximadamente 1MB (1.032KB). Por esta razón se necesitaba usar TEMP y realizar 2 pasadas (2 PASSES).
Una vez eliminado el disparador y volviendo a tener gestión automática de PGA, hay suficiente memoria (óptimo estimado 67,8MB) para realizar el reporte completo en memoria (OPTIMAL). Además, el TOP 100 aparece en el plan de ejecución como SORT ORDER BY STOPKEY porque sólo necesita mantener las 100 filas solicitadas.
Evidencias:
20261205T211831Z_C04_diagnosticar.txt 20261205T212529Z_C04_validar.txt 20261205T212545Z_C04_observar.txt

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.

V1:
```
filter(TO_NUMBER("CODIGO_POSTAL")=:B1)
```

Es debido a que :B1 es una variable de tipo NUMBER (Valor=30038) y la columna CODIGO_POSTAL está definida como VARCHAR2. Cuando se hace el bind de esta variable al campo de la base de datos, Oracle realiza una conversión implícita usando la función TO_NUMBER en esa columna. Esto evita el uso adecuado del índice IX_T6_PED_CP y genera un TABLE ACCESS FULL.
V2:
Se usa %TYPE para declarar la variable. Por esto tiene el mismo tipo que la columna CODIGO_POSTAL.
```
access("CODIGO_POSTAL"=:B1)
```

Ahora sí se puede usar el índice IX_T6_PED_CP generando un INDEX RANGE SCAN.
Evidencias: 20261205T222229Z_C07_diagnosticar.txt, 20261205T223120Z_C07_solucionar.txt

2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

En V1 tenemos 5.789 lecturas por búsqueda. El P95 de la Web es de 41,5 ms.
En V2 se reduce a 3 lecturas por búsqueda. Su P95 es inferior a 1ms.
Lo que ocurre es que en el primer caso se genera un TABLE ACCESS FULL y en el segundo utiliza el índice IX_T6_PED_CP haciendo un INDEX RANGE SCAN.
EXPLAIN PLAN no detecta este problema porque sólo genera una predicción del plan de ejecución de la consulta. No ejecuta la consulta y no conoce el tipo y valor real de la variable bind. Para conocer el plan real de ejecución debemos usar DISPLAY_CURSOR. Allí podemos ver cómo se produce la conversión implícita y el acceso completo a la tabla.
Evidencias: 20261205T223214Z_C07_validar.txt, 20261205T221520Z_C07_entender.txt

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?

Línea 3 (CLIENTE):
- Antes de crear el grupo de columnas tenemos 3 filas estimadas y 50 reales. Tras crear el grupo de columnas, tenemos 50/50. Coinciden.
Línea 1 (NESTED LOOPS):
- Antes era 28/539 y ahora es 496/539. Por lo tanto la primera diferencia está en la línea 3.
Evidencias: 20261205T232446Z_C08_diagnosticar.txt, 20261205T232750Z_C08_solucionar.txt, 20261205T232938Z_C08_validar.txt

2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

El optimizador asume que las columnas CIUDAD y COMUNIDAD son independientes y realiza el producto de las selectividades como si no existiese ninguna relación entre ellas. Sin embargo, cada ciudad pertenece a una sola comunidad, por lo que existe una relación entre estas dos columnas.
Como no tiene esta información, estaba realizando una estimación inferior al verdadero número de filas. Al crear el grupo de columnas podemos capturar todas las diferentes combinaciones de estos dos campos mejorando así las estimaciones del optimizador.
Evidencias: 20261205T232300Z_C08_entender.txt, 20261205T233016Z_C08_observar.txt

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.

Estadísticas anteriores: estimaba 100 filas. Filas reales: 200.100. En este caso las estadísticas estaban obsoletas (STALE=YES) por haber realizado 200.000 inserciones desde la última vez que fueron recolectadas. Se estaba usando tipo de JOIN NESTED LOOPS, dando lugar a 212.396 lecturas.
Tras actualizar las estadísticas:
La estimación ahora coincide con las filas reales (200.100). Ya no están obsoletas (STALE=NO). Cambia el tipo de JOIN a HASH JOIN y el número de lecturas del reporte pasa a ser de 6.485.
Evidencias: 20261205T235849Z_C12_entender.txt, 20261206T000029Z_C12_diagnosticar.txt, 20261206T000133Z_C12_solucionar.txt, 20261206T000404Z_C12_validar.txt

2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

Esta tarea sólo recolecta estadísticas durante las ventanas de mantenimiento. Si el proceso de carga de datos ha terminado a las 3:00 horas, puede llegar a ser demasiado tarde para realizar esta actualización de estadísticas mediante la tarea programada.
Por ello es necesario que el propio proceso de carga realice esta recolección de estadísticas al finalizar su ejecución. Esto se hace ejecutando el comando GATHER_TABLE_STATS dentro del propio trabajo (como se describe en el Runbook RB-2). Debemos hacerlo justo tras finalizar el proceso de carga de datos, no esperar a la siguiente ventana de mantenimiento.
Evidencias: 20261206T000929Z_C12_observar.txt

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.

Verificación de que las estadísticas están obsoletas: DBA_TAB_STATISTICS y DBA_TAB_MODIFICATIONS.
Teníamos 135.300 modificaciones. STALE=YES. ESTADO no tiene histograma. Estimación de 250.000 filas.
Recogida de estadísticas sin publicarlas (PUBLISH=FALSE). Creando histograma sobre el campo ESTADO. Verificación de las estadísticas pendientes a través de DBA_TAB_PENDING_STATS. Allí vemos las nuevas estadísticas pendientes de ser publicadas.
Prueba de estas nuevas estadísticas en una sesión activando el parámetro optimizer_use_pending_statistics = TRUE. Usamos EXPLAIN PLAN para ver la estimación del número de filas a través de la tabla PLAN_TABLE. Resultado obtenido: 185.300 filas estimadas. Coincide con el valor real.
Publicación de las estadísticas pendientes. PUBLISH_PENDING_STATS. Parámetro PUBLISH=TRUE. Verificación a través de DBA_TAB_STATISTICS y DBA_TAB_COL_STATISTICS. STALE=NO. No quedan estadísticas pendientes. ESTADO tiene histograma de frecuencia (FREQUENCY).
Restauración de las estadísticas a un momento anterior. Uso del comando RESTORE_TABLE_STATS. Verificación del historial de estadísticas a través de DBA_TAB_STATS_HISTORY. Mostraba 3 versiones. Tiempo de retención de 31 días. El histograma siguió siendo FREQUENCY porque la versión de hace 1 minuto ya era la publicada (observar se lanzó más de un minuto después de publicar).
Bloqueo de las estadísticas. Comando LOCK_TABLE_STATS. Verificación del estado del bloqueo a través de DBA_TAB_STATISTICS.STATTYPE_LOCKED. Devuelve el valor ALL.
Evidencias: 20261206T001931Z_C13_entender.txt, 20261206T002035Z_C13_diagnosticar.txt, 20261206T002200Z_C13_solucionar.txt, 20261206T002307Z_C13_validar.txt, 20261206T002433Z_C13_observar.txt

2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

Error producido: ORA-20005: object statistics are locked (stattype = ALL).
¿Cómo se recogen en este caso? Si realmente tenemos necesidad de hacerlo podemos optar por:
Opción 1: Desbloquear previamente las estadísticas con UNLOCK_TABLE_STATS e iniciar el proceso de recopilación.
Opción 2: Utilizar force=>TRUE para forzar la recopilación aunque estén bloqueadas.
En ambos casos tenemos que tomar esta decisión de forma consciente, dado que estando bloqueadas evitamos modificaciones no deseadas sobre las mismas.
Evidencias: 20261206T002433Z_C13_observar.txt

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?

Antes de crear el índice teníamos un total de 5.813 lecturas lógicas al abrir el panel y tardaba 14,1 ms. Usando un TABLE ACCESS FULL contra 1.000.000 de pedidos.
Tras crear el índice (invisible) y hacerlo visible, tenemos ahora sólo 23 lecturas lógicas y tarda 0,2 ms.
Como no quería que afectase a otras sesiones, creamos el índice como invisible. Posteriormente activamos la opción optimizer_use_invisible_indexes = TRUE sólo para nuestra sesión. De esta forma hemos podido comprobar que nuestra sesión está usando el INDEX RANGE SCAN, mientras que el resto de sesiones continúan usando el TABLE ACCESS FULL.
Evidencias: 20261206T014139Z_C14_provocar.txt, 20261206T014146Z_C14_entender.txt, 20261206T014151Z_C14_diagnosticar.txt, 20261206T014228Z_C14_solucionar.txt, 20261206T014332Z_C14_validar.txt

2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

Sin índice: 8.998 KB.
Con índice Invisible: 10.189 KB.
Con índice Visible: 10.189 KB.
Demostración de que aunque un índice esté invisible, al modificar los datos del objeto también genera redo y requiere de mantenimiento. Esto no quiere decir que no se mantenga, simplemente el optimizador no lo va a utilizar normalmente.
Por otro lado, la marcha atrás es inmediata. Basta con ejecutar ALTER INDEX ... INVISIBLE para volver a tenerlo invisible. No hace falta realizar ninguna reconstrucción del índice.
Evidencias: 20261206T014338Z_C14_observar.txt

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.

SLI: P95 de la búsqueda por CP.
SLO definido: Debe ser menor a 20 ms.
Antes de la solución: 50,1ms (no cumple con el SLO).
Después de aplicar la solución: 0,47ms (cumple con el SLO)
Adicionalmente con la misma carga el sistema soporta ahora 34.163 búsquedas contra las 6.246 anteriores.
Instantáneas AWR utilizadas:
V1: Instantáneas 119 y 120. Tiempo analizado: entre 15:56:58 y 15:58:59.
V2: instantáneas creadas durante la fase de validación.
Evidencias: 20261206T155900Z_C17_provocar.txt, 20261206T160025Z_C17_entender.txt, 20261206T161104Z_C17_validar.txt

2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

ASH muestra que hay 277 muestras en estado ON CPU y 14 en resmgr:cpu quantum de la sentencia con SQL_ID 0dbx7196jdajy.
AWR muestra que el SQL más importante tiene 6.194 ejecuciones, un tiempo promedio de 43,3 ms y realiza 5.387 lecturas por ejecución. El ADDM indica que este Top SQL representa un 100% de la actividad del sistema y recomienda usar SQL Tuning Advisor.
Con esta información pudimos determinar cuál era el SQL responsable y el impacto que estaba teniendo. Sin embargo no nos dicen la razón exacta de ese comportamiento. Para conocerla tuvimos que ver el plan de ejecución real del SQL, donde vemos que está realizando un TABLE ACCESS FULL y además existe una conversión implícita debido a que se usa una variable de tipo NUMBER para una columna de tipo VARCHAR2. Esta conversión se ve reflejada en la línea TO_NUMBER("CODIGO_POSTAL")=:B1.
Único cambio realizado:
Usamos la V2 del procedimiento, que define el parámetro P_CP como VARCHAR2 para que coincida con el tipo de dato de la columna. Esto permitió a Oracle hacer uso del índice IX_T6_PED_CP mediante un INDEX RANGE SCAN.
Como resultado, redujo las lecturas de 5.387 a 3 por ejecución y redujo el tiempo de 43,3 ms a 0,11 ms.
Evidencias: 20261206T160243Z_C17_diagnosticar.txt, 20261206T160607Z_C17_solucionar.txt, 20261206T161714Z_C17_observar.txt


## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.

Lunes (Histograma activado) Plan utilizado: 1767728868 (INDEX RANGE SCAN IX_T6_PED_ESTADO) Nº de lecturas por ejecución: 221. Tiempo de Ejecución : 3,4 ms.
Martes (Sin Histograma activado):
Plan utilizado: 2571571058 (TABLE ACCESS FULL).
Nº de lecturas por ejecución: 5.788.
Tiempo de Ejecución : 16,3 ms.
Línea Base SPM:
Volvió a usar el plan 1767728868.
Nº de lecturas por ejecución: 215.
Tiempo de Ejecución: 9,5 ms.
Evidencias: 20261206T163429Z_C18_provocar.txt, 20261206T163504Z_C18_entender.txt, 20261206T163758Z_C18_solucionar.txt, 20261206T163907Z_C18_validar.txt

2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

En este caso el plan TABLE ACCESS FULL fue capturado de forma AUTO-CAPTURE, y no fue aceptado. La evolución realizó el test entre ambos planes y rechaza este nuevo plan al no cumplir el criterio de mejora (failed the benefit criterion). Es decir, este nuevo plan resultaba ser aproximadamente 0,12 veces peor que el anterior.
Gracias a la línea base SPM hemos podido seguir manteniendo el plan anterior, que utiliza el índice y tiene menos nº de lecturas.
Pendiente:
Corregir la causa que provocó el cambio de plan. En este caso estaba configurada la preferencia METHOD_OPT SIZE 1, que suprime el histograma. Para evitar esta situación debemos realizar la recolección de estadísticas incluyendo el histograma, siguiendo el proceso de red indicado en el caso C13 (RunBook RB-2).
Evidencias: 20261206T163625Z_C18_diagnosticar.txt, 20261206T164427Z_C18_observar.txt


## Parte G · Incidente 1 · INC-606
- **Síntoma (con números):**
 En V2 hay un problema de performance al hacer búsqueda por CP. No hay despliegue. Tiene 5873 lecturas y tarda 16.9ms por ejecución. En C17 sólo son 3 lecturas.
- **Playbook y pasos seguidos (herramientas y vistas):**
 PB-2. `incidente INC-606 verificar`: 3 comprobaciones en FALLO. `t6 top 5 gets t6_cp`: la V2 usa el plan 2571571058 con 5873 lecturas. `t6 plan 53mx77snb43uw`: en AWR aparece el mismo SQL_ID con 2 planes diferentes: 2982358210 (3 lecturas) y 2571571058 (5873 lecturas). `t6 indices PEDIDO`: IX_T6_PED_CP está VALID pero INVISIBLE.
- **Causa raíz:**
 Se hizo invisible este índice. Está presente y siendo mantenido, pero no es tomado en cuenta por el optimizador. Por eso la V2 realiza full table scan.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
 `ALTER INDEX t6.ix_t6_ped_cp VISIBLE;` (RB-3). Es el menor esfuerzo posible para resolverlo. Como estaba en estado VALID no es necesario reconstruirlo ni crear uno nuevo.
- **Verificación (archivo de evidencia con todo OK):**
 Resultado: Todo OK. El índice está VALID y VISIBLE. La V2 utiliza el índice (9 lecturas por búsqueda). Archivo de evidencia: 20261208T134204Z_INC-606_verificar.txt (rotura: 20261206T184012Z_INC-606_romper.txt; verificación antes del arreglo: 20261206T184036Z_INC-606_verificar.txt).
- **Prevención (qué evitaría que se repita):**
 Que cambios de visibilidad de índices sigan el proceso RB-3 (invisible->probar->medir), y estén documentados. Además monitorear su estado y uso (con la herramienta t6 indices o la vista DBA_INDEX_USAGE) para evitar esto nuevamente.

## Parte G · Incidente 2 · INC-608
- **Síntoma (con números):**
 Al realizar un reporte de pedidos donde el estado = 'D', está leyendo toda la tabla. Esta situación ocurre luego de hacer la recolección nocturna. Se estima 250 000 filas cuando realmente hay 27 944 filas.
- **Playbook y pasos seguidos (herramientas y vistas):**
 PB-3. `incidente INC-608 verificar`: 3 comprobaciones en FALLO. `t6 estad PEDIDO`: ESTADO tiene 4 valores diferentes. Histogram NONE. Densidad=0.25. Tiempo de recolección: 13:51:43. Preferencia METHOD_OPT= FOR ALL COLUMNS SIZE 1. PUBLISH=TRUE.
- **Causa raíz:**
 En la tabla PEDIDO la preferencia METHOD_OPT está definida para SIZE 1. Esto provoca que al realizar la recolección de estadísticas, se borra el histograma del campo ESTADO. Al no tener este histograma, el optimizador realiza una estimación de ¼ de la tabla para cualquier valor del campo ESTADO.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
 RB-2: `SET_TABLE_PREFS … METHOD_OPT ... 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS ESTADO SIZE 254'` (causa del problema). PUBLISH=FALSE. Luego ejecutar GATHER_TABLE_STATS. Probar la nueva configuración dentro de una sesión con parámetro optimizer_use_pending_statistics = TRUE. Posteriormente ejecutar PUBLISH_PENDING_STATS. Finalmente establecer nuevamente PUBLISH=TRUE. Corregimos esta preferencia porque si sólo hiciésemos la recolección de estadísticas, la próxima recolección nocturna volvería a provocar este mismo problema.
- **Verificación (archivo de evidencia con todo OK):** 
4 OK (20261208T142553Z_INC-608_verificar.txt). Antes del arreglo: 20261208T135145Z_INC-608_romper.txt y 20261208T135154Z_INC-608_verificar.txt (3 FALLO).
- **Prevención (qué evitaría que se repita):**
 Revisar y aprobar antes cualquier cambio en las preferencias de estadísticas (como METHOD_OPT = 'FOR ALL COLUMNS SIZE 1' en PEDIDO), comprobando si alguna columna importante necesita histograma. Después de cada recogida nocturna, comprobar en DBA_TAB_COL_STATISTICS que ESTADO conserva su histograma (HISTOGRAM distinto de NONE).

## Parte G · Incidente 3 · INC-612
- **Síntoma (con números):**
 Tiempo de respuesta para recuperar una contraseña olvidada vía e-mail estaba entre 11 y 60 ms. Esto generaba un incremento de CPU. Para obtener una sola fila hacía 1.206 bloques de lectura.
- **Playbook y pasos seguidos (herramientas y vistas):**
 PB-5. 1) `incidente INC-612 verificar` → resultado: 3 FALLO. 2) `t6 top 5 cpu email` → identificamos el SQL_ID de la consulta problemática: dwfqpk5kmhb5y. 3) `t6 plan dwfqpk5kmhb5y` → el plan de ejecución mostraba un TABLE ACCESS FULL con el filtro `filter(UPPER("EMAIL")=...)`. 4) `t6 indices CLIENTE` → mostraba un índice llamado IX_T6_CLI_EMAIL sobre la columna EMAIL. No existía ningún índice sobre la función UPPER(EMAIL).
- **Causa raíz:** 
En este caso se está usando la función UPPER() sobre la columna EMAIL. El índice normal sobre esa columna no era útil para optimizar esta consulta. Sin embargo, existe otro tipo de índice que puede ser usado en este caso (basado en la función), pero fue eliminado porque parecía no estar siendo utilizado.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
 Creación del nuevo índice basado en función UPPER(EMAIL) (RB-3). 1) Se crea el índice como invisible: `CREATE INDEX t6.ix_t6_cli_email_upper ON t6.cliente (UPPER(email)) INVISIBLE ONLINE TABLESPACE tbs_t6;` 2) Se activa sólo en nuestra sesión: `ALTER SESSION SET optimizer_use_invisible_indexes = TRUE;` 3) Se realiza un EXPLAIN PLAN para verificar que está utilizando el índice: con el índice todavía invisible pero habilitado sólo en esta sesión, el plan ya lo utiliza (INDEX RANGE SCAN de IX_T6_CLI_EMAIL_UPPER). Después se vuelve a dejar la sesión como estaba: `ALTER SESSION SET optimizer_use_invisible_indexes = FALSE;` 4) Una vez confirmado que funciona bien, se hace visible el índice: `ALTER INDEX t6.ix_t6_cli_email_upper VISIBLE;` Se hizo invisible inicialmente para poder realizar pruebas sin afectar a otros usuarios. Posteriormente se hizo visible tras confirmar que funcionaba correctamente.
- **Verificación (archivo de evidencia con todo OK):**
 Al final tuvo 4 OK. Archivo de verificación: 20261208T171114Z_INC-612_verificar.txt. Anteriormente tuvo 3 FALLO en la primera verificación. Archivos correspondientes: 20261208T170337Z_INC-612_romper.txt y 20261208T170348Z_INC-612_verificar.txt.
- **Prevención (qué evitaría que se repita):**
 Si quiero eliminar algún índice que parece no estar siendo utilizado, primero lo marcaría como INVISIBLE (ALTER INDEX ... INVISIBLE) y observaría su uso durante varias semanas en DBA_INDEX_USAGE. De esta forma, si alguna consulta requiere utilizarlo, puedo volver a habilitarlo rápidamente. Por otra parte, debería revisar aquellas consultas que están haciendo uso de funciones sobre determinadas columnas (como UPPER(EMAIL) en este caso), porque un índice normal sobre la columna no va a ser útil para optimizarlas; en ese caso crearía un índice basado en dicha función como INVISIBLE y, una vez probado, lo pasaría a VISIBLE. Con esta medida evito eliminar índices que puedan ser necesarios para una consulta importante.

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.

En mi opinión el cambio que tuvo mayor relación calidad-riesgo fue el realizado en C07/C17. Se cambió el tipo de dato de la variable de la búsqueda por código postal para que coincidiera con el de la columna. Como resultado se redujo el número de lecturas por ejecución de 5.387 a 3, el P95 pasó de 50,1ms a 0,47ms y aumentó su capacidad a 34.163 búsquedas frente a las 6.246 anteriores. Adicionalmente este cambio presentó menor riesgo ya que sólo fue necesario modificar la aplicación sin requerir cambiar la base de datos. Esto hace que sea la opción más eficiente para obtener una gran mejora sin tener que hacer modificaciones complejas a la infraestructura.
Evidencias: 20261206T161104Z_C17_validar.txt, 20261206T161714Z_C17_observar.txt

2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

No realicé ningún caso no evaluable.
