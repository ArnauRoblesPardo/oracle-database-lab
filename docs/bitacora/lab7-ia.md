He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E055

## Entrada 1
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
vale te comento, soy un alumno de la universidad UCAM y estoy cursando una asignatura de administracion de base de datos y tengo q seguir unos pdfs para realizar practicas y estoy teniendo problemas con Chantgpt pq no me hace bien lo q quiero y da errores, yo tengo q seguir un pdf paso a pasoy para eso te quiero para q leas detenidamente el pdf y me ayudes poniendome el comando q toca poner ahora, es decir, tu me pones el comando q toca empezando por el primero obviamente y yo te respondo con la captura de la salida compruebas q es el resultado esperado y sigues poniendome el siguiente comando, te voy a pasar el pdf de la practica q tengo q hacer q es la 7 y de las anteriores para q tengas el contexto suficiente, empezaremos desde el final de la practica 6, no quiero q te inventes ningun comando, como puedes leer en el pdf q tenemos q seguir q es el 7 haay q declarar el uso de la ia asiq no te inventes comandos
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (los comandos que no venían en el PDF están en las entradas 3 a 8)
- **Dónde lo usé (parte, script o pregunta):** durante el Lab 7 como guia
- **Propósito (para qué lo necesitaba):** seguir el PDF paso a paso y comprobar cada salida con la esperada
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** me indicaba el siguiente comando del PDF, adaptado a mi rama (master), a mi usuario y a mi issue (#13), y me explicaba cómo leer cada salida
- **Evidencia de ejecución:** no aplica 


## Entrada 2
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
solucionalo con los menos comandos inventados posibles, no vamos a poner nada aun en la declaracion de la IA pero tengo en cuenta para el final
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
-- diagnóstico (solo lectura): grep -n -B3 -A3 "comunidad" scripts/t6/00_preparar.sql ; una consulta con REGEXP_LIKE sobre tiendasur.cliente ; grep -n -i "ciudad" y sed -n '155,200p' sobre mi V004__banco_tiendasur.sql
UPDATE tiendasur.cliente SET ciudad = 'Ciudad' || LPAD(MOD(id_cliente, 2000), 4, '0') WHERE ciudad <> 'Lorca';
COMMIT;
SELECT COUNT(DISTINCT ciudad) AS ciudades, SUM(CASE WHEN ciudad = 'Ciudad0042' THEN 1 ELSE 0 END) AS ciudad0042 FROM tiendasur.cliente;
```
- **Dónde lo usé (parte, script o pregunta):**
 Parte A, `caso --preparar` (fallaba con ORA-01722)
- **Propósito (para qué lo necesitaba):**
 mi V004 del Lab 5 genera solo las ciudades Sevilla y Lorca, y el kit espera ciudades «CiudadNNNN» para calcular la comunidad
- **Qué hace (con mis palabras; línea a línea si es SQL corto):**
 cambia la ciudad de todos los clientes que no son de Lorca por CiudadNNNN (2 000 ciudades, 99 902 filas); la consulta final comprueba que hay 2 001 ciudades y 50 clientes en Ciudad0042
- **Evidencia de ejecución:**
 docs/bitacora/lab7/evidencia/casos/20261205T165054Z_00_preparar.txt



## Entrada 3
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
 sin texto: envié la captura del error ORA-00904: "ETIQUETA": invalid identifier
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
DESC t6.app_log
SELECT etq, COUNT(*), PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY ms) AS p95 FROM t6.app_log GROUP BY etq;
```
- **Dónde lo usé (parte, script o pregunta):** 
Parte B, C01 entender (la consulta a mano del PDF usa la columna «etiqueta», que no existe)
- **Propósito (para qué lo necesitaba):** 
corregir la consulta a mano del PDF
- **Qué hace (con mis palabras; línea a línea si es SQL corto):**
 DESC muestra que la columna se llama ETQ; la consulta calcula, por etiqueta, el número de llamadas y su p95 en ms
- **Evidencia de ejecución:** ejecutado a mano en sqlplus, sin fichero propio; el mismo resultado (p95 por etiqueta) aparece en docs/bitacora/lab7/evidencia/casos/20261205T190520Z_C01_entender.txt


## Entrada 4
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
haz la A pero tomate tu tiempo para analizar los comandos necesarios, ni uno mas, termina de arreglar los errores y avancemos
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
-- diagnóstico (solo lectura): grep -n -i -A20 "CREATE TABLE t6.pedido" scripts/t6/00_preparar.sql
-- 1.º intento (repartía los pedidos por toda la tabla: 2 011 lecturas, FALLO)
UPDATE tiendasur.pedido SET estado = 'P', canal = 'T', fecha_pedido = DATE '2026-01-01' + MOD(id_pedido, 300) WHERE MOD(id_pedido, 500) = 0;
-- 2.º intento (pedidos consecutivos, pero con las fechas desordenadas respecto a la tabla)
UPDATE tiendasur.pedido SET estado = 'C' WHERE MOD(id_pedido, 500) = 0;
UPDATE tiendasur.pedido SET estado = 'P', canal = 'T', fecha_pedido = DATE '2026-01-01' + MOD(id_pedido, 300) WHERE id_pedido BETWEEN 500001 AND 502000;
-- 3.º (el definitivo): la fecha avanza en el mismo orden que los pedidos en la tabla
UPDATE tiendasur.pedido SET fecha_pedido = DATE '2026-01-01' + TRUNC((id_pedido - 500001) / 10) WHERE id_pedido BETWEEN 500001 AND 502000;
COMMIT;
```
- **Dónde lo usé (parte, script o pregunta):** 
Parte E, caso C14 (con mis datos del Lab 5 el panel no encontraba ningún pedido y validar daba FALLO)
- **Propósito (para qué lo necesitaba):**
 que existieran unos 2 000 pedidos pendientes del canal teléfono desde enero de 2026, como en los datos del kit
- **Qué hace (con mis palabras; línea a línea si es SQL corto):**
 crea 2 000 pedidos 'P'/'T' consecutivos (del 500 001 al 502 000) con fechas que avanzan con el id, para que queden juntos en pocos bloques y el índice los recorra en el mismo orden que la tabla; los dos primeros intentos fallaron por el reparto de filas en bloques y por el orden del índice
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261206T014115Z_00_preparar.txt y la serie de C14 de 20261206T014139Z a 20261206T014338Z (validar con 3 OK en 20261206T014332Z_C14_validar.txt)


## Entrada 5
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
entonces estos errores de que manera se solucionarian?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
ls docs/bitacora/lab7/evidencia/casos/ | grep -E "C03|C04"
ls docs/bitacora/lab7/evidencia/incidentes/ | grep 608
git ls-files | grep -E '\.(dbf|ctl|arc|trc|prf)$'
grep -n -B2 -A8 "archivos de la base" scripts/lab7/09-verificacion-final.sh
git ls-files | grep -E '^backups/|\.(ora|dbf|ctl|arc|bkp|trc|prf)$'
git rm --cached docs/bitacora/lab4/evidencia/config/initFREE_lab4.ora docs/bitacora/lab4/evidencia/config/initFREE_lab4_memoria.ora docs/bitacora/lab6/evidencia/config/20261126T000852Z_02-init_desde_memoria.ora docs/bitacora/lab6/evidencia/config/20261126T000852Z_02-init_desde_spfile.ora
git commit -m "chore: untrack Lab 4 and Lab 6 .ora evidence files Refs #13"
```
- **Dónde lo usé (parte, script o pregunta):**
 Partes C y H (nombres de evidencias para las respuestas y FALLO «hay archivos de la base o trazas en Git» de la verificación final).
- **Propósito (para qué lo necesitaba):** 
citar los nombres exactos de las evidencias y encontrar y quitar de Git los .ora de los Labs 4 y 6
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 
los ls listan los ficheros de evidencia; los git ls-files buscan ficheros de la base en Git; el grep muestra qué comprueba el script; git rm --cached quita los 4 .ora del control de Git sin borrarlos del disco (siguen en las etiquetas lab4-final y lab6-final)
- **Evidencia de ejecución:**
 commit 4fcbb9b y docs/bitacora/lab7/evidencia/09-verificacion-final.txt
