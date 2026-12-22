Cuenta 1:

Antes de la caída tenía valor 1111. Se realizaba una operación de UPDATE sobre esta cuenta y estaba confirmada con un COMMIT.

Cuenta 2:

Antes de la caída tenía valor 2222. Se estaba realizando un UPDATE sobre ella, pero aún no estaba confirmado (no hay COMMIT).

Tras la caída:

- Cuenta 1 mantiene el valor 1111.

- Cuenta 2 vuelve al valor inicial 1000.

Razones:

Cuenta 1 ha sobrevivido debido a la durabilidad. Al haber realizado un COMMIT, el LGWR ha escrito ese redo en disco. Así que Oracle puede recuperar ese cambio.

En el caso de la cuenta 2 no estaba confirmada esa operación de update. Por lo tanto, Oracle realizó un rollback de dicha operación.

Líneas del alert log que confirman esta situación:

```text
Shutting down Oracle instance (abort) (OS id: 18223).
Instance terminated by USER, PID = 18223
Crash Recovery excluding pdb 2 which was cleanly closed.
Started redo application at
Completed redo application of 0.21MB
Completed crash recovery at
```

Además, tras la caída había 0 procesos PMON de la instancia en marcha.

Evidencias: 20261222T153628Z_C12_provocar.txt, 20261222T153750Z_C12_diagnosticar.txt, 20261222T153818Z_C12_solucionar.txt, 20261222T153853Z_C12_validar.txt
# Laboratorio 8 · Respuestas · E055

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?


Sesión SID 225 (Serial # 53436), pertenece al proceso pantalla-ana. Está en STATUS INACTIVE desde hace 118 segundos (81 dentro del Diagnóstico). La última instrucción fue UPDATE... saldo -10. Está esperando un mensaje del cliente (`SQL*Net message from client`).

Hay 3 sesiones esperando.

SID 22, 39 y 57. Están en ACTIVE. Esperan el evento "enq: TX - row lock contention". Esto ocurre por un Lock de Fila en la tabla CUENTA.

Evidencias: NOMBRE_T8_BLOQUEOS, 20261215T174720Z_C01_diagnosticar.txt

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

Aumentar el nivel de aislamiento no ayuda para resolver el problema, ya que la causa es una transacción que tiene abierto un bloqueo en una fila debido a un usuario que ha abandonado su sesión (no está interactuando más). Este tipo de bloqueos no son liberados por un cambio del nivel de aislamiento. Por otro lado, reiniciar la base no es una opción adecuada, ya que generaría un corte del servicio y afectaría a todos los usuarios.

MAX_IDLE_BLOCKER_TIME permite definir un tiempo (en minutos) durante el cual una sesión que bloquee a otras y esté inactiva será terminada automáticamente. Si se coloca 0, está deshabilitado.

Asigné MAX_IDLE_BLOCKER_TIME=5. De esta forma, cualquier sesión bloqueadora que esté inactiva durante 5 minutos será terminada automáticamente. Para resolver este bloqueo particular tuve que ejecutar KILL SESSION '225,53436' IMMEDIATE.

Después de esto hay 0 sesiones esperando. El Saldo está en 1015, ya que se revirtió la operación realizada por Ana (restar 10).

Evidencias: 20261215T174835Z_C01_solucionar.txt, 20261215T174912Z_C01_validar.txt


## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

Se copian las 2 líneas correspondientes al deadlock graph:

TX-0001001E-000004E6-CE1992F3-00000000

Sesión 214 tiene un lock X sobre esta fila (SERIAL # 11255). La sesión 55 está esperando este tipo de Lock (X) (SERIAL # 36636)

TX-00090021-000005EE-CE1992F3-00000000

Sesión 55 tiene un lock X sobre esta fila (SERIAL # 36636). Sesión 214 está esperando este tipo de Lock (X) (SERIAL # 11255)

Como se puede ver hay un interbloqueo entre estas 2 sesiones, Oracle detectó el problema y generó el error ORA-00060 en el Alert Log.

Evidencias: 20261215T181322Z_C02_diagnosticar.txt, 20261215T175452Z_C02_entender.txt

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

Oracle deshace solamente la sentencia de la sesión que eligió como víctima del interbloqueo. En este caso era el segundo UPDATE de la sesión involucrada. En este ejemplo al final se realizó un ROLLBACK completo de la transferencia de L1, pero esto no fue realizado automáticamente por Oracle sino que fue ejecutado posteriormente por el handler del lote.

Este problema era causado porque las sesiones bloqueaban las cuentas en órdenes diferentes. Las dos actualizaban primero su cuenta de origen y luego la de destino, pero el origen de una era el destino de la otra (201 -> 202 y 202 -> 201). Como resultado cada sesión esperaba tener un bloqueo X sobre una fila que estaba siendo bloqueada por la otra sesión.

Al usar el cursor con ORDER BY id_cuenta FOR UPDATE, bloqueamos siempre en el mismo orden las 2 filas antes de realizar las actualizaciones. De esta forma evitamos que haya un orden diferente de bloqueo entre las sesiones y no se produce así el ciclo de espera que lleva a un interbloqueo.

Tras hacer este cambio no se presentaron más errores ORA-00060 (0 errores), se realizaron 2 operaciones correctamente. Los saldos finales fueron de 1010 y 990. El tiempo que esperó L2 para que terminara L1 fue aproximadamente 2 segundos.

Evidencias: 20261215T181414Z_C02_solucionar.txt, 20261215T181457Z_C02_validar.txt, 20261215T181524Z_C02_observar.txt


## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

SID=228 está esperando el evento “enq: TX - row lock contention”. Esto debido a que hay una sesión (SID=62), llamada cafeteria, que tiene bloqueado este DELETE.

Bloqueo tipo TX (transacción). La cafetería tiene ese TX en modo X(6), que es exclusivo, y el DELETE lo pide con Request = S(4).

ROW_WAIT_OBJ# Apunta a la tabla MOVIMIENTO (Tabla hija de la relación).

Evidencias: 20261216T175848Z_C03_entender.txt, 20261216T175925Z_C03_diagnosticar.txt

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

Se trata de una FK llamada FK_MOV_CUENTA entre la columna ID_CUENTA de la tabla MOVIMIENTO y PK_CUENTA. Esta FK no cuenta con un índice sobre esta columna.

Antes de crear el índice, el DELETE permanecía bloqueado durante 1.365 segundos.

Después de crearlo, pudo ejecutar el DELETE en 0,01 segundos. En ese momento había un INSERT abierto y no había ninguna sesión esperando.

¿Por qué elegí hacerlo ONLINE?

Para garantizar disponibilidad de la tabla durante la creación del índice y así no afectar al resto de las operaciones de la aplicación. Así, se puede seguir haciendo uso de la tabla mientras se crea el índice. Se utilizó la opción ONLINE. El nombre del índice creado es U8.IX_MOV_CUENTA sobre la tabla MOVIMIENTO (ID_CUENTA). Tardó 0,80 segundos en su creación.

Evidencias: 20261216T180037Z_C03_solucionar.txt, 20261216T180519Z_C03_validar.txt

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.

Saldo esperado: 1.300.

Saldo obtenido: 1.100. Por lo tanto se han perdido 200 € debido a una actualización concurrente.

Proceso seguido:

```text
Saldo inicial: 1.000
I1 lee el saldo: 1.000
I2 lee el saldo: 1.000
I3 lee el saldo: 1.000
I1 calcula: 1.000 + 100 = 1.100
I2 calcula: 1.000 + 100 = 1.100
I3 calcula: 1.000 + 100 = 1.100
I1 escribe: 1.100
I2 escribe: 1.100 (sobrescribe a I1)
I3 escribe: 1.100 (sobrescribe a I2)
Saldo final obtenido: 1.100
Saldo esperado: 1.300
```

¿Por qué ha ocurrido esto?

Las 3 sesiones han leído el mismo valor inicial de saldo. Luego realizan su cálculo del nuevo saldo de manera independiente e individual. Posteriormente escriben sus valores sobre el saldo, y así se van sobrescribiendo unos datos a otros. Este fenómeno recibe el nombre de Actualización Perdida.

Evidencias: 20261216T181132Z_C04_entender.txt, 20261216T181154Z_C04_diagnosticar.txt

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

SELECT ... FOR UPDATE :

Bloquea la fila mientras se lee y se va a realizar la actualización. De esta forma impide que otras sesiones puedan realizar actualizaciones concurrentes sobre esa fila. Garantiza que la operación se realizará correctamente. Inconvenientes son que las sesiones deben esperar hasta que termina la operación y se realizan operaciones de forma secuencial. En mi caso concreto obtuve el saldo esperado (1.300). No se ha producido ningún error. Tiempo total empleado: 4 segundos.

UPDATE Atómico:

Se realiza directamente sobre el campo saldo. Ejemplo: saldo = saldo + p_importe. No hace falta realizar una lectura previa del valor del campo para poder realizar este cálculo en la aplicación. Al no hacerse ninguna lectura previa, se evitan las actualizaciones perdidas y se reduce el riesgo de sobrescribir los cambios realizados por otras sesiones.

Limitación del UPDATE atómico: solo es adecuado cuando no necesitamos tomar decisiones basadas en el valor del saldo leído previamente. Por ejemplo, una comprobación antifraude necesita conocer el saldo antes de realizar la operación, por lo que un `UPDATE` atómico no sería suficiente por sí solo, ya que modifica el saldo directamente sin leerlo previamente para tomar esa decisión. Además, su principal inconveniente es que las sesiones pueden tener que esperar cuando intentan modificar la misma fila, algo que también sucede con los otros métodos.

Control Optimista (con control de versiones):

Permite que diferentes sesiones lean los datos sin bloqueo inicial. Cuando se realiza la actualización se comprueba que la versión de la fila no ha variado. Si ha sido modificada por otra sesión no se realiza la actualización y habrá que volver a leer los datos y repetir la operación. Reducimos el tiempo de bloqueo durante la fase de lectura, aunque tenemos que gestionar los posibles conflictos y reintentos.

Evidencias: 20261216T181256Z_C04_solucionar.txt, 20261216T181423Z_C04_validar.txt, 20261216T182421Z_C04_observar.txt


## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

En este momento estaba siendo bloqueada por la sesión con SID=223. En esta sesión tenemos que el valor del MODULE es L8-C09 y su acción ACTION es cobros. Está en estado INACTIVE desde hace 165 segundos y tiene bloqueada la tabla en modo ROW EXCLUSIVE (RX). Es decir, modo 3.

Tenemos configurado el parámetro DDL_LOCK_TIMEOUT con valor 0, por lo que al ejecutar el ALTER TABLE no esperaba a que se liberara el bloqueo sobre la tabla y fallaba de forma inmediata produciendo el error ORA-00054. El SELECT con NOWAIT del segundo cobrador, además, mostraba el ORA-40097 con la transacción que tenía la fila.

Evidencias: 20261216T183219Z_C09_entender.txt, 20261216T183239Z_C09_diagnosticar.txt

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

El segundo cobrador ha utilizado la opción SKIP LOCKED y ha podido capturar los siguientes pagos: 3, 4, 5 y 6. Con sus importes de 30 €, 40 €, 50 € y 60 €.

Con el valor DDL_LOCK_TIMEOUT = 60 segundos, el ALTER TABLE ha esperado durante 5,09 segundos para realizar la operación y finalmente ha terminado correctamente mostrando el mensaje "Table altered".

Diferencias entre estas opciones:

NOWAIT: Si encuentra alguna fila bloqueada falla de forma inmediata.

WAIT n: Espera hasta el nº de segundos indicados como máximo. Si sigue existiendo el bloqueo, falla.

SKIP LOCKED: No espera ni falla ante filas bloqueadas. Simplemente salta estas filas y sigue con el resto de filas disponibles.

Evidencias: 20261216T183302Z_C09_solucionar.txt, 20261216T183321Z_C09_validar.txt, 20261216T183340Z_C09_observar.txt


## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

Antes del fix:

Cuenta 501=1.000

Cuenta 502=1.000

Cuenta 503=0.

Después del fix:

Cuenta 501=900

Cuenta 502=1.100

Cuenta 503=0.

¿Qué hace ROLLBACK TO SAVEPOINT?

Revoca las operaciones realizadas después del savepoint. En nuestro caso fue la operación de la comisión, por eso está pendiente. Pero mantiene las operaciones realizadas previamente al savepoint. Es por esto que el pago sigue vigente y los saldos de las cuentas son 900 y 1.100 respectivamente.

¿Por qué la transacción sigue activa?

ROLLBACK TO SAVEPOINT no termina la transacción completa ni la confirma (COMMIT), sólo revoca parte de sus operaciones. Por esto la transacción sigue abierta.

Evidencias: 20261215T173242Z_C13_entender.txt, 20261215T173316Z_C13_diagnosticar.txt, 20261215T173552Z_C13_validar.txt

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

S2 estaba bloqueado por la transacción de S1 (enq: TX - row lock contention) sobre la fila 502. Como el ROLLBACK TO SAVEPOINT no termina la transacción, S2 sigue esperando su finalización. S3 pudo tomar la fila 502 inmediatamente mediante SELECT FOR UPDATE NOWAIT porque al hacer el rollback parcial se liberó el lock sobre dicha fila realizado después del savepoint.

Modo TM de la tabla: ROW EXCLUSIVE (RX) Modo 3.

Al solicitar SHARE MODE NOWAIT se genera el error ORA-00054, debido a que el modo SHARE no es compatible con el bloqueo actual (RX).

Sin embargo el ROW SHARE MODE es compatible con el modo RX, por ello no se presentó ningún problema.

Evidencias: 20261215T173316Z_C13_diagnosticar.txt

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

En modo READ COMMITTED tenemos que cada consulta ve una instantánea del estado de los datos en el momento que empieza la consulta. Entonces, si entre estas dos consultas hay un UPDATE confirmado, podemos tener resultados diferentes. En este ejemplo la diferencia fue de 500. La primera vez que hizo la suma fue a los 0,4 segundos. Luego se realizó el UPDATE (ingreso de 500 €) y fue confirmado a los 1,5 segundos. Y luego se volvió a hacer la suma a los 3,4 segundos.

Con SERIALIZABLE estamos trabajando sobre la misma instantánea de datos a lo largo de toda la transacción. Por esto, aunque se realizó el UPDATE entre ambas consultas, no se refleja en ninguna de ellas. La diferencia fue 0.

Al igual que SERIALIZABLE, en el modo READ ONLY todas las consultas de la transacción están viendo una instantánea consistente de los datos. En este caso también hubo una diferencia de 0. Se realizó el UPDATE y quedó confirmado. Al final la cuenta tuvo un saldo de 1.500.

Esta diferencia se da porque en READ COMMITTED estamos asegurando la consistencia de cada consulta individualmente y en SERIALIZABLE y READ ONLY mantenemos la misma instantánea durante toda la duración de la transacción.

Evidencias: 20261216T183733Z_C14_entender.txt, 20261216T183905Z_C14_diagnosticar.txt, 20261216T183953Z_C14_validar.txt

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

Intenté realizar un UPDATE dentro de una transacción en modo READ ONLY y recibí el siguiente error:

ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction.

Esto sucede porque una transacción en modo READ ONLY no permite modificaciones de datos.

Al extenderse una transacción sólo de lectura, debemos mantener activa una instantánea más antigua del conjunto de datos durante más tiempo. Esto incrementa el uso del espacio UNDO para poder recrear dichas versiones. Si este espacio se reutiliza (por estar la transacción activa más allá del período de retención configurado), puede presentarse el siguiente error en la consulta:

ORA-01555: snapshot too old.

En este caso la PDB tenía seteado undo_retention=900 segundos y estaba usando el tablespace UNDOTBS1. Por esta razón no conviene mantener abiertas transacciones sólo de lectura durante más tiempo del necesario y realizar el COMMIT al finalizar la transacción.

Evidencias: 20261216T183905Z_C14_diagnosticar.txt, 20261216T183933Z_C14_solucionar.txt, 20261216T184015Z_C14_observar.txt


## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?

Configuración inicial:

Tablespace UNDO: UNDO_L8.

Tamaño: 10MB.

Autoextensible: NO.

UNDO_RETENTION: 900 segs.

Fallo del Reporte a los 20,29 segs luego de leer una fila. Error ORA-01555: snapshot too old.

En el V$UNDOSTAT tenemos SSOLDERRCNT=1, lo cual significa que hubo un fallo ORA-01555 en el periodo que está siendo monitoreado por esta view. También tenemos MAXQUERYLEN=0: la franja de V$UNDOSTAT aún estaba abierta y el reporte terminó con error, por lo que su duración no llegó a registrarse, aunque la consulta sí duró unos 20 segundos.

Posteriormente se realizó un ajuste aumentando el tamaño del UNDO hasta 200MB, habilitando el autoextensible y aumentando el tiempo de UNDO_RETENTION a 1.800 segs. Con esto finalizó correctamente el reporte procesando 200.000 filas.

Evidencias: 20261222T150616Z_C05_provocar.txt, 20261222T150801Z_C05_entender.txt, 20261222T150934Z_C05_diagnosticar.txt, 20261222T151047Z_C05_solucionar.txt, 20261222T151145Z_C05_validar.txt


2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?


Recibe el error el LECTOR (Reporte) debido a que requiere acceder a una versión anterior de los datos cuyo UNDO Oracle ya reutilizó.

Generadores de la presión sobre el UNDO son LOS ESCRITORES (en este caso los lotes de UPDATE). Al confirmar con frecuencia sus transacciones están permitiendo que el UNDO sea reutilizado antes de que el reporte termine de ejecutarse y leer toda la información requerida.

Retention Guarantee:

Protege al LECTOR (reporte), evitando que Oracle reutilice el UNDO necesario para la consulta. Esto hace que no aparezca el error mencionado. No es gratuito porque si se llena el UNDO, puede presentarse el error ORA-30036 en los escritores (generadores de UNDO), debido a que no hay espacio suficiente para seguir generando dicho tipo de información. Se trasladó el riesgo de presentar el error desde el LECTOR hacia los ESCRITORES.

Evidencias: 20261222T150801Z_C05_entender.txt, 20261222T151259Z_C05_observar.txt


## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

Se necesitaban 5.651 bloques de UNDO (44,1MB) para realizar esta carga masiva de 200.000 filas en una única transacción.

En el momento del fallo, el tablespace 'UNDO_L8' disponía sólo de 10MB de espacio y estaba configurado con AUTOEXTENSIBLE=NO, por lo que no disponía del espacio suficiente y se generó el error ORA-30036 tras un tiempo de ejecución de 0,71 segundos. La retención estaba en NOGUARANTEE. Como esta carga era una sola transacción, la sentencia se deshizo entera y no quedó nada a medias.

Una vez aumentamos el tamaño del UNDO hasta 200MB, activamos el Autoextend y configuramos un aumento de 50MB con un límite máximo de 2GB, finalmente pudo completarse correctamente actualizando esas 200.000 filas.

Evidencias: 20261222T152240Z_C06_provocar.txt, 20261222T152635Z_C06_entender.txt, 20261222T152820Z_C06_diagnosticar.txt, 20261222T152914Z_C06_solucionar.txt, 20261222T153047Z_C06_validar.txt

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

Al hacer commits entre lotes, ya no sería una operación atómica. Si se produjera un error durante su ejecución, tendríamos algunos lotes confirmados y otros no. Por eso no podríamos revertir toda la operación con un único rollback.

Además, al realizar estos commits con mayor frecuencia liberaremos más rápido el uso del Undo, pero esto puede suponer problemas para las consultas que estén corriendo durante ese tiempo y tengan necesidades de ver versiones pasadas de los datos. Estas consultas podrían fallar con ORA-01555.

Estaría dispuesto a hacer esta carga en lotes en aquellos casos en los que pueda ser interrumpida y reiniciada o repetida sin generar ningún problema, y siempre que contara con puntos de control para conocer qué partes están realizadas correctamente. En situaciones donde no sea importante asegurar la atomicidad total (todos los cambios confirmados o ninguno), sí lo emplearía. Sin embargo, si fuera necesario preservar dicha atomicidad no lo haría.

Evidencias: 20261222T152635Z_C06_entender.txt, 20261222T153245Z_C06_observar.txt


## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

Cuenta 1:

Antes de la caída tenía valor 1111. Se realizaba una operación de UPDATE sobre esta cuenta y estaba confirmada con un COMMIT.

Cuenta 2:

Antes de la caída tenía valor 2222. Se estaba realizando un UPDATE sobre ella, pero aún no estaba confirmado (no hay COMMIT).

Tras la caída:

- Cuenta 1 mantiene el valor 1111.

- Cuenta 2 vuelve al valor inicial 1000.

Razones:

Cuenta 1 ha sobrevivido debido a la durabilidad. Al haber realizado un COMMIT, el LGWR ha escrito ese redo en disco. Así que Oracle puede recuperar ese cambio.

En el caso de la cuenta 2 no estaba confirmada esa operación de update. Por lo tanto, Oracle realizó un rollback de dicha operación.

Líneas del alert log que confirman esta situación:

```text
Shutting down Oracle instance (abort) (OS id: 18223).
Instance terminated by USER, PID = 18223
Crash Recovery excluding pdb 2 which was cleanly closed.
Started redo application at
Completed redo application of 0.21MB
Completed crash recovery at
```

Además, tras la caída había 0 procesos PMON de la instancia en marcha.

Evidencias: 20261222T153628Z_C12_provocar.txt, 20261222T153750Z_C12_diagnosticar.txt, 20261222T153818Z_C12_solucionar.txt, 20261222T153853Z_C12_validar.txt


2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

Roll Forward (Redo): Aplica nuevamente todos los cambios incluidos en el redo log, tanto los confirmados como los no confirmados. Esto permite recuperar todas las operaciones que estuvieran confirmadas (con COMMIT) antes de la caída del sistema. Es el motivo por el cual la cuenta 1 mantiene su valor 1111. Después de esta fase se abre la base.

Roll Back (Undo): Deshace aquellas operaciones que no habían sido confirmadas (sin COMMIT) en el momento de la caída. En este caso, la cuenta 2 volvió a tener su valor inicial (1000), ya que no se había hecho COMMIT del cambio a 2222.

No fue necesario hacer ninguna restauración porque no se ha producido ninguna pérdida de archivos de la BD: solo se perdió la instancia (memoria y procesos), y la recuperación la hizo SMON automáticamente con los redo en línea y el undo.

Evidencias: 20261222T153818Z_C12_solucionar.txt, 20261222T153929Z_C12_observar.txt


## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

SCN registrado: 10466643.

Hora: 15:43.

Cuenta 77 antes de realizar el DELETE: 20 registros.

Después de realizar el DELETE (20 registros) y confirmarlo (COMMIT), en esta cuenta hay 0 registros.

Usando AS OF SCN 10466643 pudo realizarse una consulta para recuperar esos 20 registros utilizando INSERT ... AS OF SCN. Se validó que se han recuperado correctamente estos 20 registros.

¿Hasta cuándo podría hacerse esa recuperación? Hasta que Oracle mantenga la información correspondiente en el UNDO para poder generar dicha recuperación. Tenemos configurado UNDO_RETENTION=900 segundos pero debido a que tenemos NOGUARANTEE no está garantizada. En mi caso pude recuperar estos datos aproximadamente 28 minutos después del borrado dado que aún no se había reutilizado el espacio UNDO. Si se hubiera producido ese reuso, aparecería el error ORA-01555. Sólo con RETENTION GUARANTEE estaría garantizada esa recuperación, aunque correría el riesgo de que se produjera falta de espacio en UNDO (ORA-30036) al realizar algunas operaciones de escritura.

Evidencias: 20261222T154334Z_C15_provocar.txt, 20261222T160610Z_C15_entender.txt, 20261222T160702Z_C15_diagnosticar.txt, 20261222T161135Z_C15_solucionar.txt, 20261222T161352Z_C15_validar.txt, 20261222T161416Z_C15_observar.txt

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

Con TEMP_UNDO_ENABLED = FALSE se ha generado un redo de 124.776 bytes al cargar 20.000 filas en la tabla temporal.

Con TEMP_UNDO_ENABLED = TRUE sólo hemos generado 280 bytes de redo. Esto muestra cómo, al guardar el undo de las tablas temporales en el tablespace temporal (TEMP) en lugar de en el tablespace de undo, podemos reducir notablemente la generación de redo.

Al modificar el UNDO_TABLESPACE de UNDOTBS1 a UNDO_L8B:

- El antiguo UNDO (UNDOTBS1): se encuentra en estado OFFLINE y tiene 10 Segmentos.

- El nuevo UNDO (UNDO_L8B): se encuentra en estado ONLINE y tiene 10 Segmentos.

En mi caso el antiguo UNDO pasa directamente a OFFLINE porque no tenía transacciones activas. Si tuviera transacciones activas pasaría a un estado PENDING OFFLINE hasta que finalizaran estas transacciones.

Evidencias: 20261222T160702Z_C15_diagnosticar.txt, 20261222T161416Z_C15_observar.txt

## Parte D · Incidente 1 · INC-802
- **Síntoma (con números):**
 Al realizar una transferencia entre las cuentas 2110 y 2111 (Lote U8.TRANSFERIR_LOTE) se presentó el error ORA-00060 a las 16:28:34. En la primera verificación (16:28:40) se obtuvo 1 error ORA-00060 y 3 errores más, y el saldo de la cuenta 2110 quedó en 1020 cuando debía ser 1010 (1000 - 10 + 20). Evidencias: 20261222T162834Z_INC-802_romper.txt, 20261222T162840Z_INC-802_verificar.txt
- **Pasos del PB-8 seguidos (herramientas y vistas):**
 Paso 0: el síntoma ORA-00060 lleva al apartado B. 1) Se utilizó el comando t8 alert 30 ORA-00060 para encontrar las trazas del interbloqueo (FREE_ora_21131.trc y FREE_ora_21218.trc). 2) Se usó el comando t8 interbloqueo para conocer las sesiones involucradas y el tipo de bloqueo TX: la sesión 217 tenía una fila y esperaba la de la sesión 18, y la sesión 18 al revés. 3) Consultamos DBA_SOURCE para ver el código del procedimiento.
- **Causa raíz:**
 En este procedimiento se está bloqueando p_origen primero y luego p_destino dos segundos después. Al tener transferencias entre 2110 y 2111 y viceversa se van a bloquear las mismas cuentas pero en orden inverso, creándose así un ciclo de espera entre ambos procesos que genera el interbloqueo.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
 Se modificó el procedimiento incluyendo un cursor ORDER BY id_cuenta FOR UPDATE:

  ```sql
  CREATE OR REPLACE PROCEDURE u8.transferir_lote (p_origen NUMBER, p_destino NUMBER, p_importe NUMBER) AS
    CURSOR c IS SELECT id_cuenta FROM u8.cuenta
                WHERE id_cuenta IN (p_origen, p_destino) ORDER BY id_cuenta FOR UPDATE;
  BEGIN
    FOR r IN c LOOP NULL; END LOOP;
    UPDATE u8.cuenta SET saldo = saldo - p_importe WHERE id_cuenta = p_origen;
    DBMS_SESSION.SLEEP(2);   -- el resto del trabajo del lote
    UPDATE u8.cuenta SET saldo = saldo + p_importe WHERE id_cuenta = p_destino;
    COMMIT;
  END;
  /
  ```

  De esta forma todas las veces que se ejecute este procedimiento se van a bloquear las cuentas en el mismo orden, evitando así el ciclo de espera que causaba el interbloqueo.
- **Verificación (archivo de evidencia con todo OK):**
 Archivo de evidencia: 20261222T163916Z_INC-802_verificar.txt. Resultado: 4 OK (0 ORA-00060, 0 errores más y la cuenta 2110 = 1010).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
 Definir como política que cualquier procedimiento que realice bloqueo de múltiples filas debe hacerlo siempre en un determinado orden (por ejemplo ordenado por id_cuenta). Esto tendrá como consecuencia que algunas transferencias cruzadas deberán esperar algunos segundos y disminuirá un poco la concurrencia. Sin embargo evitará el interbloqueo y los errores ORA-00060. Costo: algunas transferencias cruzadas tendrán que esperar algunos segundos a que la otra termine y libere las cuentas.

## Parte D · Incidente 2 · INC-804
- **Síntoma (con números):**
 Durante la ejecución de los informes de cierre, con los lotes de movimientos en marcha, estos fallaban con el error ORA-01555 (INFORME FALLIDO tras 1 filas a los 20,7 segundos, rollback segment 14 "_SYSSMU14_3057460527$") debido a que el espacio UNDO no mantenía la información antigua de los datos durante un periodo suficientemente largo. Los tiempos de ejecución de los reportes eran de hasta 35 minutos (2.100 segundos). La primera verificación dio 3 FALLO: el informe falla con ORA-01555, UNDO_RETENTION = 300 s y el undo no es AUTOEXTENSIBLE. Evidencias: 20261222T165026Z_INC-804_romper.txt, 20261222T165047Z_INC-804_verificar.txt
- **Pasos del PB-8 seguidos (herramientas y vistas):**
 Paso 0: el síntoma ORA-01555 lleva al apartado E. Con t8 undo se evaluó la configuración del espacio UNDO en la PDB (parámetros undo_tablespace y undo_retention), el tablespace UNDO_L8 (tamaño, AUTOEXTENSIBLE y retención) y el estado de sus extensiones (DBA_UNDO_EXTENTS). Se consultó V$UNDOSTAT para obtener más detalles (ORA_01555 = 1 en la franja 16:48-16:51, retención ajustada de 26 segundos). Con t8 parametros se comparó UNDO_RETENTION con la duración de los informes.
- **Causa raíz:**
 La PDB está utilizando el tablespace UNDO_L8. Este tiene una configuración fija (solo 10MB), no está habilitada la auto extensión (AUTOEXTENSIBLE=NO, MAX_MB=0). Está configurado con NOGUARANTEE. Además, el parámetro undo_retention está establecido en 300 segundos (5 minutos), pero los reportes requieren aproximadamente 35 minutos. En este caso, los lotes de escritura están reutilizando muy rápidamente el espacio UNDO (la retención ajustada que calcula Oracle es de solo ~26 segundos) y están sobrescribiendo esa información que requieren los reportes para generar el resultado correcto.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
 Se ejecutaron las dos órdenes siguientes:

  ```sql
  DECLARE v VARCHAR2(400);
  BEGIN
    FOR f IN (SELECT file_name FROM dba_data_files WHERE tablespace_name = 'UNDO_L8') LOOP
      v := 'ALTER DATABASE DATAFILE ''' || f.file_name || ''' RESIZE 200M';
      EXECUTE IMMEDIATE v; DBMS_OUTPUT.PUT_LINE(v);
      v := 'ALTER DATABASE DATAFILE ''' || f.file_name || ''' AUTOEXTEND ON NEXT 50M MAXSIZE 2G';
      EXECUTE IMMEDIATE v; DBMS_OUTPUT.PUT_LINE(v);
    END LOOP;
  END;
  /

  ALTER SYSTEM SET undo_retention = 2400;
  ```

  Se aumentó el tamaño del UNDO a 200 MB, se activó la autoextensión con incrementos de 50 MB y un máximo de 2 GB, y se elevó undo_retention a 2.400 segundos, que deja margen sobre los 2.100 segundos de los informes. Era necesario corregir tanto la falta de espacio como la retención insuficiente: con un undo fijo, la retención es solo un objetivo (NOGUARANTEE), y con espacio pero 300 segundos de retención el informe seguiría fallando. No se utilizó RETENTION GUARANTEE para evitar que los escritores pudieran quedarse sin espacio y recibir ORA-30036.
- **Verificación (archivo de evidencia con todo OK):** 
20261222T170558Z_INC-804_verificar.txt: resultado 4 OK. El informe terminó correctamente con 200.000 filas, UNDO_RETENTION = 2400 y AUTOEXTENSIBLE = 1.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
 Considerar el tiempo de ejecución de los informes y la cantidad de escrituras concurrentes para dimensionar correctamente el espacio UNDO. Habilitar la auto-extensión con un valor adecuado. Configurar el valor de undo_retention considerando el tipo de consultas que puedan requerir un tiempo prolongado de ejecución. Monitorear periódicamente el contenido de V$UNDOSTAT para detectar posibles errores ORA-01555 y una excesiva reutilización del UNDO. Costo: Mayor uso del almacenamiento. Si se usa RETENTION GUARANTEE existe el riesgo de fallo de las escrituras por falta de espacio UNDO.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?

Es el caso C02 (y el incidente INC-802 que preparaba). En este caso podemos tener varios usuarios realizando operaciones concurrentes sobre los mismos datos de la aplicación. Esto podría llevar a situaciones de conflicto entre estos usuarios cuando realizan operaciones tales como modificaciones o transferencias de información sobre las mismas cuentas. En este caso yo tomaría más en cuenta el tema de la concurrencia. Además definiría un determinado orden de bloqueo de las filas para evitar posibles interbloqueos entre los usuarios. También debería verificar cómo funciona la aplicación cuando hay múltiples sesiones abiertas al mismo tiempo. Esto debería hacerse antes de considerar finalizada la aplicación.

2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

No realizado.
