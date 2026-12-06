# Laboratorio 7 · Respuestas · E042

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
- 1 sesión: 7,5 llamadas/s, 134,7 ms de p95
- 2 sesiones: 15,2 llamadas/s, 140 ms de p95
- 8 sesiones: 15,6 llamadas/s, 968,1 ms de p95
- Recomiendo 2 sesiones, porque coincide con CPU_COUNT = 2: con 2 CPU solo pueden ejecutarse 2 sesiones a la vez y el resto tienen que esperar turno, así que subir de 2 sesiones no aumenta el throughput y solo hace crecer la cola y la latencia.
- Evidencia: docs/bitacora/lab7/evidencia/casos/20261206T180312Z_C01_entender.txt (1 y 8 sesiones) y docs/bitacora/lab7/evidencia/casos/20261206T180853Z_C01_validar.txt (2 sesiones)

2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
- El evento que domina es resmgr:cpu quantum, con un 74,4 % de las muestras. Esto en Oracle Free significa que una sesión en este evento está esperando turno de CPU en el Resource Manager porque no le toca ejecutar en ese momento, ya que el Resource Manager limita la base a 2 CPU porque es lo que permite la edición Free.
- Evidencia: docs/bitacora/lab7/evidencia/casos/20261206T180313Z_C01_diagnosticar.txt

3. Comprueba la ley de Little (N = X · R) con tus tres medidas.
- 1 sesión: 7,5 × 0,1297 s = 0,97 (coincide con 1 sesión).
- 2 sesiones: 15,2 × 0,1299 s = 1,97 (coincide con 2 sesiones).
- 8 sesiones: 15,6 × 0,5027 s = 7,84 (coincide con 8 sesiones y con el AAS de 7,8).
- Como el throughput X queda topado por las 2 CPU, al subir las sesiones N de 2 a 8 toda esa concurrencia extra se absorbe aumentando el tiempo de respuesta R = N / X (pasa de 129,9 ms a 502,7 ms) mientras X apenas cambia.
- Evidencia: docs/bitacora/lab7/evidencia/casos/20261206T181003Z_C01_observar.txt

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).
Con literales: 3350ms en total, siendo mas o menos 0.67ms/ficha y 5056 hard parses
Con variables de enlace 160ms en total y, siendo 0.032ms/ficha y 28 hard parses, siendo el más rápido
Con CURSOR_SHARING = FORCE 190ms en total, siendo 0.038ms/ficha y 28 hard parses, siendo el segundo más rápido
- Evidencia: docs/bitacora/lab7/evidencia/casos/20261206T184044Z_C03_observar.txt

2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?
FORCE es solo un parche temporal, sustituye todos los literales a ciegas por variables bind internas, incluso los que el optimizador necesita conocer para calcular buenos planes. En V$SQL los literales se detectan porque aparecen cientos o miles de SQL_ID distintos con una sola ejecución en cada uno, en mi caso 1 760 SQL_ID, pero todos comparten la misma firma (FORCE_MATCHING_SIGNATURE)
- Evidencia: 
	docs/bitacora/lab7/evidencia/casos/20261206T183631Z_C03_diagnosticar.txt
	docs/bitacora/lab7/evidencia/casos/20261206T184044Z_C03_observar.0

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
Al principio el modo LEGADO tardaba 2060ms porque escribía y leía 5456 bloques escritos en TEMP, pasada 1 PASS (necesitaba 48MB). Al quitar el disparador (AUTO_COMPLETO), bajó a 880ms con 0 bloques en TEMP y pasada OPTIMAL, usando 63.7MB en memoria, con la consulta Top-N para que haya un top de 100 cayó hasta los 80ms, igual con 0 bloques en TEMP y 0.0MB usados. El disparador de LOGON lo que hacía al conectarse era forzar la política de memoria en MANUAL y limitar el sort_area_size a 1MB
- Evidencia: 
	docs/bitacora/lab7/evidencia/casos/20261206T185858Z_C04_diagnosticar.txt
	docs/bitacora/lab7/evidencia/casos/20261206T190441Z_C04_observar.txt

2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
El informe completo necesitaba entre 48 y 63.7MB de área para ordenar el millón de filas entero: en PGA automática sí cabe, el global memory bound es de 100MB, pero no cabía en el límite de 1MB que forzaba el disparador y por eso desbordaba a TEMP. En cambio, el TOP 100 usa una ordenación Top-N solo mantiene en memoria las 100 primeras filas descartando el resto al vuelo, esto quiere decir que prácticamente ocupa 0.0MB y habría cabido aún con ese límite de 1MB
- Evidencia: docs/bitacora/lab7/evidencia/casos/20261206T190441Z_C04_observar.txt

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
El predicado es filter(TO_NUMBER("CODIGO_POSTAL")=:B1). Sale porque la columna CODIGO_POSTAL es de tipo VARCHAR2, pero la aplicación en V1 le pasa el parámetro como NUMBER (en Peeked Binds se ve :B1 (NUMBER): 30038). Con tipos distintos, Oracle aplica la conversión implícita TO_NUMBER sobre la columna de cada fila para poder compararlas, lo que impide usar el índice IX_T6_PED_CP y obliga a hacer un TABLE ACCESS FULL. 
- Evidencia: docs/bitacora/lab7/evidencia/casos/20261206T192922Z_C07_diagnosticar.txt

2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?
En V1 hacía 5 227 lecturas por búsqueda con un p95 de 52,6 ms, mientras que en V2 baja a 95 lecturas (55 veces menos) y un p95 de 0,7 ms. EXPLAIN PLAN no lo vio porque no ejecuta realmente la consulta ni mira el tipo real de la variable enlazada, la trató por defecto como texto y predijo el plan 2982358210 (INDEX RANGE SCAN), que es el que luego se ejecuta en V2, pero no el 2571571058, que es el que ocurría en V1.
- Evidencia: 
	docs/bitacora/lab7/evidencia/casos/20261206T193147Z_C07_validar.txt
	docs/bitacora/lab7/evidencia/casos/20261206T192917Z_C07_entender.txt
  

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
