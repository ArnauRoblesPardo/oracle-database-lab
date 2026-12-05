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
2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

## Parte G · Incidente 1 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 2 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 3 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
