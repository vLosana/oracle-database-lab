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
	docs/bitacora/lab7/evidencia/casos/20261206T184044Z_C03_observar.txt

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
Antes de crear el grupo de columnas, en la línea 3 aparecía un problema (TABLE ACCESS CLIENTE): el optimizador calculaba que obtendría solo 3 filas (E-Rows = 3) cuando en realidad salían 56 (A-Rows = 56). Ese fallo de cálculo se va arrastrando hacia arriba en el plan, haciendo que los NESTED LOOPS de las líneas 2 y 1 estimen 30 y 28 filas respectivamente, cuando en realidad devuelven 599. Después de crear el grupo de columnas, la línea 3 pasa a estimar 50 filas frente a las 56 reales y ajusta la línea 1, que sube a 496 estimadas frente a 599. Leyendo el plan de dentro afuera, se separan por primera vez en la línea 3 y no en la 4. Esta línea (INDEX RANGE SCAN por ciudad) acierta bastante al principio (estima 50 frente a 56 reales), por lo que el desajuste nace justo en el paso siguiente, cuando se aplica el filtro por comunidad en la línea 3.
- Evidencia: 
	docs/bitacora/lab7/evidencia/casos/20261206T195213Z_C08_diagnosticar.txt 
	docs/bitacora/lab7/evidencia/casos/20261206T195330Z_C08_solucionar.txt

2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?
Porque al tener solo estadísticas por separado de cada columna, el optimizador asume que CIUDAD y COMUNIDAD son independientes entre sí y multiplica sus selectividades individuales (100 000 × 1/2 000 × 1/18 ≈ 2,8; la salida del caso da 2,9, unos 3 clientes, frente a 56 reales). En realidad están totalmente relacionadas (MAX_COMUNIDADES_POR_CIUDAD = 1): cada ciudad pertenece a una única comunidad, así que filtrar por comunidad no descarta ninguna fila. El grupo de columnas (SYS_STUBJHRJ63BYYQ61EBQAQU2TM_) lo corrige al contar las 2 000 combinaciones distintas reales que existen entre ambas columnas.
- Evidencia: 
	docs/bitacora/lab7/evidencia/casos/20261206T195159Z_C08_entender.txt
	docs/bitacora/lab7/evidencia/casos/20261206T195512Z_C08_observar.txt


## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
Las estadísticas antiguas decían que CARRITO tenía 100 filas, pero en realidad tenía 200 100. Como Oracle creía que era muy pequeña, elegía un NESTED LOOPS y hacía 212 113 lecturas. Al actualizar las estadísticas de CARRITO, cambia a un HASH JOIN y baja a 5 907 lecturas (36 veces menos).
- Evidencia:
	docs/bitacora/lab7/evidencia/casos/20261206T202009Z_C12_entender.txt
	docs/bitacora/lab7/evidencia/casos/20261206T202333Z_C12_validar.txt

2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?
La tarea automática solo salta por la noche, en la ventana de mantenimiento (la siguiente es el lunes 7 de diciembre a las 22:00, y solo actúa si hay más de un 10 % de cambios, STALE_PERCENT = 10). Si la carga termina fuera de la ventana, las estadísticas no se actualizan hasta la noche siguiente y los informes de todo el día van con el plan equivocado, haciendo 36 veces más lecturas. Por eso tiene que ser el propio proceso de carga quien recoja las estadísticas justo al terminar (runbook RB-2), y solo de la tabla CARRITO, que es la que ha cambiado.
- Evidencia:
	docs/bitacora/lab7/evidencia/casos/20261206T202339Z_C12_observar.txt


## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
Pendientes: Puse PUBLISH = FALSE y recogí estadísticas para que quedaran guardadas sin aplicarse (las de las 20:43:05 frente a las de las 20:40:50), comprobándolo en DBA_TAB_PENDING_STATS.
Probar: Activé optimizer_use_pending_statistics = TRUE solo en mi sesión y generé un EXPLAIN PLAN, viendo en PLAN_TABLE que la estimación ya clavaba las 185277 filas reales sin afectar al resto de usuarios.
Publicar: Ejecuté PUBLISH_PENDING_STATS y volví a poner PUBLISH = TRUE, verificando en DBA_TAB_COL_STATISTICS que aparecía el histograma FREQUENCY en ESTADO, que DBA_TAB_PENDING_STATS quedaba vacío y en DBA_TAB_STATISTICS que STALE = NO.
Restaurar: Revertí el cambio con RESTORE_TABLE_STATS a 60 s antes, revisé DBA_TAB_STATS_HISTORY —donde salen las 3 recogidas y la retención de 31 días— y confirmé en DBA_TAB_COL_STATISTICS que el histograma de ESTADO volvía a NONE.
Bloquear: Fijé las estadísticas con LOCK_TABLE_STATS y lo comprobé con DBA_TAB_STATISTICS, asegurando que nuevas recogidas no las sobrescribieran.
- Evidencias:
	docs/bitacora/lab7/evidencia/casos/20261206T204309Z_C13_solucionar.txt
	docs/bitacora/lab7/evidencia/casos/20261206T204314Z_C13_validar.txt
	docs/bitacora/lab7/evidencia/casos/20261206T204323Z_C13_observar.txt

2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?
Cuando la tabla está bloqueada (STATTYPE_LOCKED = ALL) y se ejecuta GATHER_TABLE_STATS, Oracle devuelve ORA-20005: object statistics are locked (stattype = ALL).
Las dos formas de sortearlo si de verdad hace falta son:
Desbloquear antes la tabla con DBMS_STATS.UNLOCK_TABLE_STATS y recoger con normalidad, decidiendo después si se vuelve a bloquear.
Forzar la recogida puntual pasando force => TRUE en GATHER_TABLE_STATS sin eliminar el bloqueo permanente.
La clave no es aplicar ninguna a ciegas, sino actuar con criterio: si las estadísticas estaban bloqueadas era para proteger un estado concreto frente a recogidas automáticas o rutinarias.
- Evidencia:
	docs/bitacora/lab7/evidencia/casos/20261206T204323Z_C13_observar.txt

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
La lectura de antes era 5 266 lecturas lógicas (con TABLE ACCESS FULL) en un tiempo de 16,9 ms; una vez creado el índice compuesto IX_T6_C14_PEND en (estado, canal, fecha_pedido), bajan a 118 lecturas por apertura (45 veces menos que antes, pasando de 16,9 ms a 0,26 ms).
Para ello se creó el índice directamente como INVISIBLE (VALID), comprobando con un EXPLAIN PLAN normal que el optimizador seguía haciendo TABLE ACCESS FULL para el resto de sesiones; luego se activó optimizer_use_invisible_indexes = TRUE únicamente a nivel de sesión, verificando que el plan cambiaba a INDEX RANGE SCAN usando las tres columnas como predicado de acceso antes de pasarlo a VISIBLE.
- Evidencias:
	docs/bitacora/lab7/evidencia/casos/20261206T211115Z_C14_solucionar.txt
	docs/bitacora/lab7/evidencia/casos/20261206T211202Z_C14_validar.txt

2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?
Los tres datos de redo (al actualizar el canal de 20 000 pedidos):
	Con el índice en INVISIBLE: 10402 KB de redo.
	Con el índice en VISIBLE: 10403 KB de redo.
	Sin mantenerlo (UNUSABLE): 9008 KB de redo.
Esto demuestra que hacer un índice INVISIBLE no evita que se actualice al escribir (INSERT/UPDATE/DELETE), solo lo oculta al optimizador, mantenerlo supone 1,4 MB más de redo (alrededor de un 15 %) tanto si está VISIBLE como INVISIBLE. Como consecuencia práctica, ponerlo INVISIBLE sirve como marcha atrás rápida en los planes, pero no ahorra el coste de escritura, lo que significa que para evitar ese mantenimiento hay que eliminarlo.
- Evidencia:
	docs/bitacora/lab7/evidencia/casos/20261206T211216Z_C14_observar.txt

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
El SLI es la latencia p95 de la búsqueda por código postal registrada en la telemetría web (T6.APP_LOG), frente a un SLO fijado por debajo de 20 ms. En la versión V1 el p95 era de 71 ms (incumpliendo el SLO) y tras el cambio bajó a 1,14 ms (cumpliendo el SLO). Para medir la carga V1 utilicé las instantáneas AWR 75 (21:32:12) a 76 (21:34:13), y para validar V2 usé las dos instantáneas generadas durante la repetición de la carga.
- Evidencia:
	docs/bitacora/lab7/evidencia/casos/20261206T213438Z_C17_entender.txt
	docs/bitacora/lab7/evidencia/casos/20261206T214040Z_C17_validar.txt

2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?
ASH mostró que casi toda la actividad se concentraba en el SQL 0dbx7196jdajy en ON CPU (245 muestras). AWR confirmó que era el SQL con más tiempo del intervalo (4 533 ejecuciones, 257 s y 5 125 lecturas lógicas por ejecución, llamado desde el bucle PL/SQL 4hyvggxmf6usw). ADDM cuantificó el impacto sobre un DB time de 315 s y AAS de 2,58: el SQL representaba el 96,3 % de la actividad y sugería ejecutar SQL Tuning Advisor. Sin embargo, ninguna de estas tres herramientas muestra la causa raíz en el código de la aplicación ni por qué falla el acceso: eso lo reveló el plan de ejecución real con filter(TO_NUMBER("CODIGO_POSTAL")=:B1) por conversión implícita, motivo por el que la recomendación de ADDM no ataca el origen. El único cambio aplicado fue desplegar la V2 usando el tipo VARCHAR2 (sin tocar índices, estadísticas ni hints).
- Evidencia:
	docs/bitacora/lab7/evidencia/casos/20261206T213613Z_C17_diagnosticar.txt
	docs/bitacora/lab7/evidencia/casos/20261206T213749Z_C17_solucionar.txt

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
En el SQL_ID 8hn59jfgw00y7, el lunes (con histograma) el plan 1767728868 hacía un INDEX RANGE SCAN de IX_T6_PED_ESTADO con 194 lecturas por ejecución. El martes (sin histograma) pasó al plan 2571571058 (TABLE ACCESS FULL) y subió a 5 227 lecturas. Al cargar la línea base SQL_PLAN_0a27u7nan424ba00b9863 desde AWR (instantáneas 79 → 80) con ORIGIN = MANUAL-LOAD-FROM-AWR y ACCEPTED = YES, volvió al plan 1767728868 con 190 lecturas por ejecución.
- Evidencia:
	docs/bitacora/lab7/evidencia/casos/20261206T214917Z_C18_entender.txt
	docs/bitacora/lab7/evidencia/casos/20261206T215120Z_C18_solucionar.txt
	docs/bitacora/lab7/evidencia/casos/20261206T215126Z_C18_validar.txt

2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?
El optimizador capturó el plan nuevo (...b95a18d93) vía AUTO-CAPTURE con ACC = NO, y la evolución lo descartó (failed the benefit criterion) al comprobar que rendía un 11,6 % peor que la línea base (0.11610 times worse), dejando el plan sin aceptar. Para evitar que vuelva a ocurrir en futuras recogidas, falta cambiar la preferencia METHOD_OPT = FOR ALL COLUMNS SIZE 1 de PEDIDO aplicando el ciclo de C13 / runbook RB-2.
- Evidencia:
	docs/bitacora/lab7/evidencia/casos/20261206T214839Z_C18_provocar.txt
	docs/bitacora/lab7/evidencia/casos/20261206T215230Z_C18_observar.txt
  
## Parte G · Incidente 1 · INC-605
- **Síntoma (con números):** El informe de cestas abandonadas tardaba más desde la carga de anoche. Las estadísticas indicaban 100 filas en CESTA, cuando realmente había 192 100. Además, el informe no utilizaba HASH JOIN.
Evidencia: docs/bitacora/lab7/evidencia/incidentes/20261206T224516Z_INC-605_verificar.txt.
- **Playbook y pasos seguidos (herramientas y vistas):** Seguí PB-3 y RB-2. Consulté el ticket con incidente INC-605 pistas, las estadísticas con t6 estad CESTA y el resultado inicial con incidente INC-605 verificar. Comprobé que había 192 000 inserts desde la última recogida, con STALE = YES y LOCKED = ALL. 
Evidencia: docs/bitacora/lab7/evidencia/herramientas/20261206T224442Z_t6-estad.txt.
- **Causa raíz:** Las estadísticas de CESTA estaban bloqueadas y seguían reflejando las 100 filas de la última recogida, aunque después se habían insertado 192 000 más. La tarea automática nocturna se salta las tablas bloqueadas sin avisar, por lo que el optimizador seguía utilizando datos antiguos y elegía NESTED LOOPS en lugar de HASH JOIN.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Primero desbloqueé las estadísticas y después las recogí de nuevo. Actué solo sobre CESTA porque era la tabla que había cambiado. Utilicé no_invalidate => FALSE para que los cursores afectados dejaran de utilizar el plan anterior. Las órdenes fueron:
```sql
EXEC DBMS_STATS.UNLOCK_TABLE_STATS('T6', 'CESTA')
EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CESTA', no_invalidate => FALSE)
```
- **Verificación (archivo de evidencia con todo OK):** La verificación confirmó que las estadísticas reflejaban las 192 100 filas reales, que el informe utilizaba HASH JOIN y que las estadísticas estaban desbloqueadas. 
Evidencia: docs/bitacora/lab7/evidencia/incidentes/20261206T232756Z_INC-605_verificar.txt.
- **Prevención (qué evitaría que se repita):** El proceso de carga debe recoger las estadísticas de CESTA al terminar, siguiendo RB-2, sin depender únicamente de la tarea automática nocturna. Las dejé desbloqueadas para permitir que el propio proceso de carga pueda actualizarlas.

## Parte G · Incidente 2 · INC-606
- **Síntoma (con números):** La búsqueda por código postal volvió a ir lenta y desarrollo indicaba que seguía utilizando la V2. Esta versión realizaba 5 266 lecturas por búsqueda y no utilizaba el índice IX_T6_PED_CP. 
Evidencia: docs/bitacora/lab7/evidencia/incidentes/20261207T001841Z_INC-606_verificar.txt.
- **Playbook y pasos seguidos (herramientas y vistas):** Seguí PB-2 y RB-3. Consulté el ticket con incidente INC-606 pistas, comprobé el resultado con incidente INC-606 verificar y revisé con t6 top 5 gets t6_cp, t6 plan 53mx77snb43uw y t6 indices PEDIDO. En DBA_INDEXES, columna STATUS, comprobé que el índice estaba en UNUSABLE. El plan mostraba una variable VARCHAR2 y no tenía TO_NUMBER, pero realizaba un TABLE ACCESS FULL. En AWR encontré el plan utilizado el día anterior, con 96 lecturas y el mismo SQL_ID.
Evidencias: 
	docs/bitacora/lab7/evidencia/herramientas/20261207T002033Z_t6-plan.txt
	docs/bitacora/lab7/evidencia/herramientas/20261207T001934Z_t6-indices.txt.
- **Causa raíz:** El índice IX_T6_PED_CP estaba en estado UNUSABLE. Al estar así, no se mantiene y el optimizador lo ignora, por lo que la consulta termina recorriendo toda la tabla aunque el código de la búsqueda sea correcto.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Reconstruí el índice con REBUILD ONLINE para recuperar su funcionamiento sin bloquear las escrituras sobre PEDIDO durante el proceso. No bastaba con hacerlo visible, ya que el índice ya lo era. Tampoco era necesario eliminarlo y crearlo de nuevo ni añadir otro índice igual.
```sql
ALTER INDEX t6.ix_t6_ped_cp REBUILD ONLINE;
```
- **Verificación (archivo de evidencia con todo OK):** El índice volvió a estar VALID y VISIBLE, y la V2 pasó a utilizarlo. Las lecturas bajaron de 5 266 a 95 por búsqueda. 
Evidencia: docs/bitacora/lab7/evidencia/incidentes/20261207T002219Z_INC-606_verificar.txt.

- **Prevención (qué evitaría que se repita):** Los procesos que puedan dejar índices en estado UNUSABLE, como las cargas masivas, deben reconstruirlos al terminar siguiendo RB-3. También conviene revisar DBA_INDEXES después de cada mantenimiento para detectar índices con STATUS = 'UNUSABLE', ya que este problema no provoca necesariamente un error, sino una pérdida de rendimiento.

## Parte G · Incidente 3 · INC-612
- **Síntoma (con números):** La recuperación de contraseña tardaba y aumentaba el uso de CPU. La búsqueda por correo recorría toda la tabla CLIENTE y realizaba 1 426 lecturas para devolver una sola fila.
Evidencia: docs/bitacora/lab7/evidencia/incidentes/20261207T005533Z_INC-612_verificar.txt.
- **Playbook y pasos seguidos (herramientas y vistas):** Seguí PB-5 y RB-3. Consulté el ticket con incidente INC-612 pistas, comprobé el resultado con incidente INC-612 verificar y revisé el consumo, los planes y los índices con t6 top 5 cpu t6_inc612, t6 plan 9wzg5rx9mxf6a y t6 indices CLIENTE. El plan mostraba TABLE ACCESS FULL con filter(UPPER("EMAIL")=...). En CLIENTE solo quedaban los índices de CIUDAD, EMAIL y la clave primaria. 
Evidencias: 
	docs/bitacora/lab7/evidencia/herramientas/20261207T005941Z_t6-top.txt, 	docs/bitacora/lab7/evidencia/herramientas/20261207T010025Z_t6-plan.txt y 	docs/bitacora/lab7/evidencia/herramientas/20261207T005613Z_t6-indices.txt.
- **Causa raíz:** Se había borrado el índice basado en función sobre UPPER(EMAIL). El índice normal sobre EMAIL no servía para esta consulta porque la aplicación aplica UPPER() al correo, por lo que el optimizador terminaba recorriendo toda la tabla.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Creé un índice basado en función sobre UPPER(EMAIL) y lo dejé invisible mientras recogía sus estadísticas y comprobaba el plan en mi sesión. Después desactivé el uso de índices invisibles en mi sesión y publiqué el índice. Elegí este tipo porque la búsqueda utiliza UPPER() y lo mantuve invisible durante las pruebas para evitar cambios de plan en otras consultas.
```sql
CREATE INDEX t6.ix_t6_cli_email_up ON t6.cliente (UPPER(email)) INVISIBLE ONLINE TABLESPACE tbs_t6;
EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CLIENTE', method_opt => 'FOR ALL HIDDEN COLUMNS SIZE 1', no_invalidate => FALSE)
ALTER SESSION SET optimizer_use_invisible_indexes = TRUE;
SELECT MAX(id_cliente) FROM t6.cliente WHERE UPPER(email) = UPPER('Cliente35062@TiendaSur.es');
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR());
ALTER SESSION SET optimizer_use_invisible_indexes = FALSE;
ALTER INDEX t6.ix_t6_cli_email_up VISIBLE;
```
- **Verificación (archivo de evidencia con todo OK):** El índice basado en función volvió a estar VALID y VISIBLE, y la búsqueda pasó a utilizarlo. Las lecturas bajaron de 1 426 a 28, por debajo del límite de 500. Evidencia: docs/bitacora/lab7/evidencia/incidentes/20261207T011503Z_INC-612_verificar.txt. También comprobé el estado del índice con docs/bitacora/lab7/evidencia/herramientas/20261207T011502Z_t6-indices.txt.
- **Prevención (qué evitaría que se repita):** Antes de eliminar un índice, conviene dejarlo como INVISIBLE durante un tiempo y revisar DBA_INDEX_USAGE durante varias semanas para comprobar que realmente no se utiliza. Así se evita borrar índices que pueden ser importantes para funciones que se usan con poca frecuencia, como la recuperación de contraseñas. Seguiría el procedimiento de retirada de RB-3.


## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
Considero que C01 fue el cambio que consiguió una mejor relación entre mejora y riesgo. La latencia p95 bajó de **968 a 140 ms**, unas 7 veces menos, manteniendo prácticamente el mismo throughput y beneficiando al conjunto de la aplicación durante los periodos de mayor carga. Además, bastó con ajustar un parámetro del pool de conexiones, sin modificar la base de datos ni añadir costes, y era fácil volver a la configuración anterior si hubiera surgido algún problema. Aunque C14 consiguió una reducción mayor en su panel, implicaba un 15 % más de redo en cada escritura de PEDIDO. Por eso, doy más importancia al alcance de la mejora y al bajo impacto de C01.
- Evidencias:
	docs/bitacora/lab7/evidencia/casos/20261206T180853Z_C01_validar.txt
	docs/bitacora/lab7/evidencia/casos/20261206T211216Z_C14_observar.txt

2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

