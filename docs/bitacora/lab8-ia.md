He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E055

## Entrada 1
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
(captura de pantalla de t8 alert 30 ORA-00060 y t8 interbloqueo, sin texto)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
SELECT text FROM dba_source WHERE owner = 'U8' AND name = 'TRANSFERIR_LOTE' ORDER BY line;
```
- **Dónde lo usé (parte, script o pregunta):**
 Parte D, incidente INC-802 (paso 3 del apartado B del PB-8)
- **Propósito (para qué lo necesitaba):**
 leer el código del procedimiento como SYS, porque la consulta con user_source de las pistas solo funciona conectado como U8
- **Qué hace (con mis palabras; línea a línea si es SQL corto):**
 Para conocer el código fuente del procedimiento llamado TRANSFERIR_LOTE dentro del esquema U8, debemos consultar la vista DBA_SOURCE. Para ello realizamos un filtro por el dueño del procedimiento (owner = 'U8') y su nombre. Ordenamos por la columna LINE (número de línea) para visualizar todo el código fuente en el orden correcto.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):**
 no hay spool; ejecutada en la TERMINAL 2 (sqlplus) 

## Entrada 2
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
(captura de pantalla del código de U8.TRANSFERIR_LOTE leído de DBA_SOURCE, sin texto)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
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
- **Dónde lo usé (parte, script o pregunta):**
 Parte D, incidente INC-802 (arreglo, apartado B.4 del PB-8)
- **Propósito (para qué lo necesitaba):** 
corregir la causa del ORA-00060 aplicando al procedimiento del lote el patrón de C02 (orden fijo de bloqueo)
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 
CREATE OR REPLACE PROCEDURE: sustituye el procedimiento por la nueva versión.

CURSOR c IS SELECT ... ORDER BY id_cuenta FOR UPDATE: selecciona las 2 cuentas involucradas (origen y destino), ordenadas por ID_CUENTA, y con FOR UPDATE las bloquea, para que siempre se bloqueen en ese mismo orden.

FOR r IN c LOOP NULL; END LOOP;: abre y recorre el cursor sin hacer nada más; al abrirlo es cuando se bloquean las dos cuentas, de menor a mayor ID_CUENTA.

UPDATE ... saldo - p_importe: primero restamos al origen el importe de la transferencia.

DBMS_SESSION.SLEEP(2);: espera 2 segundos, simulando el resto del trabajo del lote.

UPDATE ... saldo + p_importe: luego sumamos el importe al destinatario.

COMMIT: finalmente confirmamos la operación y se liberan los bloqueos de las dos cuentas.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):**
 docs/bitacora/lab8/evidencia/incidentes/20261222T163916Z_INC-802_verificar.txt

## Entrada 3
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
(captura de pantalla de t8 undo y t8 parametros, sin texto)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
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
- **Dónde lo usé (parte, script o pregunta):**
 Parte D, incidente INC-804 (arreglo, apartado E.3 del PB-8)
- **Propósito (para qué lo necesitaba):**
 dar espacio y autoextensión al undo UNDO_L8 y subir la retención por encima de los 35 minutos de los informes (el bloque es el de caso8 C05 solucionar; el valor 2400 lo propuso la IA)
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 
1.- Declaramos una variable donde almacenaremos nuestras sentencias SQL:

DECLARE v VARCHAR2(400);

2.- Recorremos cada uno de los archivos de datos del tablespace UNDO_L8:

FOR f IN (SELECT file_name FROM dba_data_files WHERE tablespace_name = 'UNDO_L8') LOOP

3.- Construimos en la variable la sentencia que aumenta su tamaño a 200MB:

RESIZE 200M

4.- Construimos la sentencia que activa la autoextensión con incrementos de 50MB y un tamaño máximo de 2GB:

AUTOEXTEND ON NEXT 50M MAXSIZE 2G

5.- Ejecutamos dinámicamente cada sentencia guardada en la variable:

EXECUTE IMMEDIATE

6.- Mostramos en pantalla estas sentencias SQL mediante el siguiente procedimiento:

DBMS_OUTPUT.PUT_LINE

7.- Configuramos el tiempo de retención del UNDO a 2400 segundos (40 minutos) para permitir la ejecución de nuestros reportes, que duran hasta 35 minutos (2100 segundos):

ALTER SYSTEM SET undo_retention = 2400
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):**
 docs/bitacora/lab8/evidencia/incidentes/20261222T170558Z_INC-804_verificar.txt

## Entrada 4
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
(captura de pantalla de la verificación final con 2 FALLO, sin texto)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
SELECT object_name, object_type FROM dba_objects WHERE owner = 'U8' AND status = 'INVALID';
ALTER PROCEDURE u8.l8_pagar COMPILE;
```
- **Dónde lo usé (parte, script o pregunta):** 
Parte E, verificación final (FALLO «objetos inválidos en U8»)
- **Propósito (para qué lo necesitaba):**
 saber qué objeto de U8 estaba inválido y recompilarlo para que la verificación diera OK
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 
SELECT object_name, object_type FROM dba_objects WHERE owner = 'U8' AND status = 'INVALID': consulta los objetos del esquema U8 que tienen estado inválido y muestra sus nombres y tipos.

ALTER PROCEDURE u8.l8_pagar COMPILE: vuelve a compilar el procedimiento L8_PAGAR para ponerlo de nuevo en estado válido. 
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):**
 docs/bitacora/lab8/evidencia/09-verificacion-final.txt (objetos inválidos en U8 = 0)
