# Laboratorio 8 · Respuestas · E042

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

Lo vi en el árbol de `t8 bloqueos`, pero las cifras que doy son las de diagnosticar, que lancé un minuto después.
El bloqueador era la sesión 43 (SERIAL# 36497, pantalla-ana), con STATUS = INACTIVE y 641 s de LAST_CALL_ET, o sea, parada desde su última sentencia (el UPDATE ... - 10). Esperaban 3 sesiones (177, 44 y 212) en `enq: TX - row lock contention`, bloqueadas por la 43. El TX 131086/1139 lo tiene la 43 en X(6) con BLOCK = 1 y las otras lo piden en X(6). Como 131086 = 2*65536 + 14, es la transacción 2.14.1139, el mismo XID que sale en el ORA-40097 de entender a los 5,01 s.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T170925Z_C01_diagnosticar.txt` (pasos 1, 2 y 3)
  `docs/bitacora/lab8/evidencia/casos/20261220T165915Z_C01_entender.txt`

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

Cambiar el aislamiento no ayuda: decide qué versión de los datos ve una consulta, pero un UPDATE en la cuenta 1 tiene que conseguir igual el TX de esa fila, y leer ya iba bien (el SELECTde entender devolvió 1000 sin esperar). Reiniciar la instancia es matar moscas a cañonazos: tira todas las conexiones con su trabajo y, como el origen es una transacción abierta mientras el usuario piensa, volvería a pasar. Con un KILL de la 43 sobra. MAX_IDLE_BLOCKER_TIME (existe desde 21c) termina las sesiones INACTIVE que llevan más de N minutos bloqueando a otras; con 0 está desactivado y yo puse 5. Al cortar a Ana se perdió su −10 (saldo 1015), así que hay que avisarla.

  Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T165915Z_C01_entender.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T171115Z_C01_solucionar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T171142Z_C01_validar.txt`

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

```
TX-0005000A-000003FC-CE1992F3-00000000   89   217   X   27670   90   43    X  32234
TX-00080014-00000418-CE1992F3-00000000   90    43   X   32234   89  217    X  27670
```

Es un ciclo. La sesión 217 tiene en X el TX 0005000A-000003FC (XID 5.10.1020) y espera en X el 00080014-00000418 (XID 8.20.1048), que es justo el que tiene la 43. 
La 43, a su vez, espera el de la 217. Cada una cogió con la línea 3 su cuenta origen y con la línea 5 pidió la destino, que era el origen de la otra. 
Así ninguna puede avanzar hasta que la otra suelte, cosa que no va a pasar nunca, y Oracle rompe el ciclo con el ORA-00060.

   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T181129Z_C02_diagnosticar.txt` (pasos 1 y 2)

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

   Oracle solo deshizo la sentencia de la víctima, no su transacción. A L1 le saltó el ORA-00060 en "U8.L8_TRANSFERIR", line 5 (el UPDATE del destino), pero su primer UPDATE y su bloqueo seguían ahí. 
   Lo que se llevó la transferencia entera fue el ROLLBACK del manejador EXCEPTION; por eso en entender queda 201 = 1020 y 202 = 980, sin la transferencia de L1. 
   Con `ORDER BY id_cuenta FOR UPDATE` las dos bloquean primero la cuenta de id menor, así que la que espera aún no tiene nada cogido y no se puede cerrar el ciclo: simplemente hacen cola. En validar sale 0 ORA-00060 y 1010 / 990, y en observar L2 terminó 2 s después que L1.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T180731Z_C02_provocar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T180802Z_C02_entender.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T181255Z_C02_solucionar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T181318Z_C02_validar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T181345Z_C02_observar.txt`

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

El DELETE estaba en `enq: TX - row lock contention` (en versiones anteriores salía como `enq: TM - contention`) y pedía S(4) sobre el TX de la cafetería, la sesión 219. 
ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, aunque el DELETE es sobre CUENTA. 
La culpa es de FK_MOV_CUENTA, que no tiene índice. Al borrar en la tabla padre, Oracle tiene que mirar si quedan hijos en MOVIMIENTO, y como no puede hacerlo con un índice, acaba esperando a las transacciones que hay abiertas en la hija, aunque la cafetería y el DELETE no toquen ninguna fila en común.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T183649Z_C03_diagnosticar.txt`

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

Antes del índice el DELETE no terminaba: en entender llevaba 16 s esperando, en diagnosticar seguía igual y al final hubo que cortarlo, después de unos 5 min. Con el índice tarda 0,01 s (Elapsed), y eso que el INSERT de la cafetería sigue abierto.
Lo creé ONLINE para que MOVIMIENTO se pudiera seguir usando mientras se construía (tardó 1,56 s), sin bloquear sus INSERT ni UPDATE. 
Eso sí, un índice ONLINE tiene que esperar a que terminen las transacciones que ya estaban abiertas en la tabla, y por eso en el paso 1 de solucionar cerré antes las sesiones.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T183443Z_C03_entender.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T183649Z_C03_diagnosticar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T183941Z_C03_solucionar.txt` 
  `docs/bitacora/lab8/evidencia/casos/20261220T184016Z_C03_validar.txt`

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.

Esperaba 1300 (1000 + tres ingresos de 100) y obtuve 1100. En diagnosticar no hay ninguna espera, porque no es un problema de bloqueos: cada ingreso lee el saldo (línea 4), duerme 1 s (línea 5) y escribe lo que calculó con su lectura (línea 6). 
Como las tres leen 1000 antes de que nadie escriba, las tres escriben 1100 y la última pisa a las otras dos. El ORA_ROWSCN marca esa escritura ganadora a las 18:48:21.

```
t0  I1 lee 1000 · I2 lee 1000 · I3 lee 1000         (línea 4)
t1  las tres duermen 1 s con 1000 en su variable     (línea 5)
t2  I1 escribe 1000 + 100 = 1100                     (línea 6)
t3  I2 escribe 1100 -> pisa a I1
t4  I3 escribe 1100 -> pisa a I1 e I2                saldo final: 1100
```

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T184822Z_C04_entender.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T184846Z_C04_diagnosticar.txt`

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

Yo apliqué el FOR UPDATE (solucionar) y en validar ya sale 1300, aunque las tres van en fila y tardan 4 s. Las otras dos curas no las probé: observar solo las enumera.

| Cura | Qué ganas | Qué pierdes |
   |---|---|---|
   | `SELECT ... FOR UPDATE` (pesimista) | Puedo leer el saldo, comprobar cosas con él (como el antifraude) y luego escribir, sabiendo que nadie lo ha tocado entre medias | Los demás esperan su turno: en mi prueba las tres tardaron 4 s en fila. Si alguien se deja la fila cogida mientras piensa, vuelvo al lío de C01, y si bloqueo varias filas tengo que hacerlo siempre en el mismo orden o me arriesgo a un C02 |
   | `saldo = saldo + x` (atómica) | Oracle hace la suma dentro del propio UPDATE, así que no hay hueco entre leer y escribir y la fila apenas queda bloqueada | Nunca tengo el saldo en mi código, así que no puedo mirarlo antes para decidir algo, como rechazar un cargo |
   | Columna de versión (optimista) | Nadie bloquea nada mientras leo o mientras el usuario se lo piensa; el conflicto solo aparece al escribir | Tengo que mirar cuántas filas cambió el UPDATE y, si es 0, volver a leer y repetir. Con muchos usuarios a la vez sobre la misma fila, me paso el rato reintentando |


Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T185146Z_C04_solucionar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T185214Z_C04_validar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T185233Z_C04_observar.txt`

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

Cuando falló el ALTER TABLE, la tabla PAGO_PENDIENTE la tenía la sesión 226 (MODULE L8-C09, ACTION cobros), INACTIVE desde hacía 48 s y con LOCKED_MODE RX(3), o sea, con filas cogidas y la transacción abierta. DDL_LOCK_TIMEOUT valía 0.
Un ALTER TABLE necesita la tabla en exclusiva, y mientras otra sesión tenga RX no la puede conseguir. 
Como el timeout era 0, no esperó nada y devolvió el ORA-00054 al momento, que es lo que sale en entender.

   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T192550Z_C09_diagnosticar.txt`
   `docs/bitacora/lab8/evidencia/casos/20261220T192508Z_C09_entender.txt`

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

El segundo cobrador, con SKIP LOCKED, se llevó los pagos 3, 4, 5 y 6 y pasó de largo por el 1 y el 2, que seguía teniendo el primero. 
El ALTER TABLE con DDL_LOCK_TIMEOUT = 60 esperó 5,31 s y terminó porque el bloqueador acabó dentro de ese margen (en el kit, cortando la sesión de cobros): el timeout hace esperar al DDL, pero no obliga al otro a terminar. NOWAIT falla en el acto si la fila está cogida; WAIT n aguanta hasta n segundos y, si sigue ocupada, falla igual; SKIP LOCKED ni espera ni falla, se queda con las filas libres, que es lo que quieres en una cola. DDL_LOCK_TIMEOUT viene a ser un WAIT n, pero para DDL y a nivel de sesión. En validar, ESTADO ya queda en VARCHAR2(12).

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T193647Z_C09_solucionar.txt`
   `docs/bitacora/lab8/evidencia/casos/20261220T193650Z_C09_validar.txt`
   `docs/bitacora/lab8/evidencia/casos/20261220T193711Z_C09_observar.txt`

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

Antes de arreglarlo, el UPDATE de la comisión daba ORA-02290. Ese error solo deshace esa sentencia, pero luego el ROLLBACK del manejador EXCEPTION se llevaba todo el pago y 501/502/503 se quedaban en 1000/1000/0 (PAGO FALLIDO). Con `SAVEPOINT antes_comision` (línea 5) y `ROLLBACK TO antes_comision` (línea 9) me queda 900/1100/0 y el pago sale OK.
El ROLLBACK TO deshace todo lo que va después del savepoint (aquí solo la comisión, que ya había fallado sola) y deja la transferencia de 100 €, sus bloqueos y el savepoint. La transacción sigue abierta porque solo la cierran COMMIT o ROLLBACK: tras el ROLLBACK TO, 501 sigue en 900 y la sesión todavía tiene identificador de transacción (2.9.1095), no «(ninguna)».

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T052741Z_C13_entender.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T054634Z_C13_solucionar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T054651Z_C13_validar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T054735Z_C13_observar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T053410Z_C13_diagnosticar.txt` (bloque 1)

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

S2 no esperaba a la fila en sí, sino a la transacción de S1 (su TX, SID 58). Con el ROLLBACK TO (3,7 s) se deshace el cambio de la 502 y la fila queda libre, pero como la transacción sigue abierta el TX no se suelta, y a los 6,5 s S2 seguía en `enq: TX - row lock contention`. S3 llegó después, vio la fila libre y la cogió al momento con NOWAIT (6,8 s). S2 no avanzó hasta el ROLLBACK completo de S1 (10,8 s). En el bloque 3, el UPDATE de S1 (ahí SID 54) deja CUENTA en TM RX(3).
SHARE pide S(4), que no es compatible con RX, y da ORA-00054. ROW SHARE pide RS(2), que sí lo es, así que la orden funciona sin error: sale «Table(s) Locked», que es el mensaje normal cuando LOCK TABLE va bien.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T053410Z_C13_diagnosticar.txt` (bloques 2 y 3)

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

En READ COMMITTED la DIFERENCIA sale 500, y con SERIALIZABLE y READ ONLY sale 0. Cada consulta por separado está bien, pero en READ COMMITTED cada sentencia saca su propia foto en el momento en que empieza. Si entre las consultas del cuadre otra sesión hace COMMIT de un cambio, la siguiente consulta ya lo ve y las cuentas dejan de cuadrar (lectura no repetible).
En SERIALIZABLE y READ ONLY la foto es la del inicio de la transacción para todas las sentencias, así que todas ven lo mismo: Oracle usa el undo para reconstruir los bloques que han cambiado desde entonces.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T195649Z_C14_entender.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T195750Z_C14_diagnosticar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T200533Z_C14_validar.txt`

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

El UPDATE dentro de READ ONLY dio ORA-01456, porque en ese modo no se puede modificar nada. El precio de alargarla es que su foto se va quedando vieja, y cuanto más dura, más undo necesita Oracle para seguir reconstruyendo los datos como estaban al principio. Con undo_retention = 900 s, Oracle intenta guardar unos 15 min de undo, pero es un objetivo, no una garantía: si la transacción dura más y ese undo se reutiliza, la siguiente consulta falla con ORA-01555 (snapshot too old), que es lo de C05. Así que READ ONLY va bien para un cuadre rápido, pero no para dejarla abierta horas.
   
Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T195750Z_C14_diagnosticar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T200556Z_C14_observar.txt`

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?

El undo es UNDO_L8, de 10 MB y con AUTOEXTENSIBLE = NO, y UNDO_RETENTION está en 900 s. 
El informe falló con ORA-01555 a los 20,62 s (Elapsed). En V$UNDOSTAT, SSOLDERRCNT = 1, que es justo ese ORA-01555, y MAXQUERYLEN (la consulta más larga del intervalo) sale 0, o sea, no refleja los 20 s del informe. Lo importante es TUNED_UNDORETENTION = 19 s: como el undo no puede crecer, Oracle solo consigue guardar unos 19 s de undo en vez de los 900 que le pido, y un informe que necesita datos de hace 20 s ya no los encuentra. En diagnosticar, el alert log también recoge el error.

Evidencia: `docs/bitacora/lab8/evidencia/casos/ 20261220T212806Z_C05_provocar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T212843Z_C05_entender.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T212914Z_C05_diagnosticar.txt`

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

Lo sufre el lector: el informe abre su cursor con la foto de un momento y, para seguir viendo los datos como estaban entonces, necesita el undo de los bloques que se van cambiando. Lo provoca el escritor, el proceso por lotes que hace COMMIT cada 1000 filas. 
Ese undo confirmado no se libera, pasa a UNEXPIRED (en diagnosticar los 9 MB estaban así), pero como no hay sitio ni garantía, Oracle lo reutiliza para que el lote pueda seguir (gastó 6195 bloques) y el informe se queda sin su foto.
RETENTION GUARANTEE prohíbe justo eso y protege al lector, pero entonces paga el escritor: si no queda sitio, su DML falla con ORA-30036, que es lo de C06.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T212843Z_C05_entender.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T212914Z_C05_diagnosticar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T213152Z_C05_observar.txt`


## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

   Cuando falló, el undo era UNDO_L8, de 10 MB y con AUTOEXTENSIBLE = NO. La carga petó a los 0,85 s con ORA-30036 sobre
   'UNDO_L8', y en diagnosticar NOSPACEERRCNT = 1 lo confirma. Al repetirla con el undo ya ampliado, USED_UBLK salió 5651
   bloques, que son 44,1 MB, más de 4 veces lo que había. El undo de una transacción activa no se puede reutilizar hasta que
   termina, así que tiene que caber entero: el tamaño mínimo del undo es el de la transacción más grande que vayas a lanzar.

   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T214332Z_C06_provocar.txt`
   `docs/bitacora/lab8/evidencia/casos/20261220T214339Z_C06_entender.txt`
   `docs/bitacora/lab8/evidencia/casos/20261220T214345Z_C06_diagnosticar.txt`
   `docs/bitacora/lab8/evidencia/casos/20261220T214550Z_C06_validar.txt`

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

   Ahora la carga es un solo UPDATE, así que va a todo o nada: cuando falló, se deshizo entera (entender). Si la parto en lotes
   con COMMIT deja de ser atómica: si falla a mitad, los lotes confirmados se quedan y solo se deshace el último, así que la
   tabla queda a medias y tengo que saber por dónde seguir. Además el problema pasa a los lectores: el undo de cada lote
   confirmado queda UNEXPIRED, pero sin sitio ni garantía se reutiliza, y un informe largo se lleva un ORA-01555, como en C05
   (allí con COMMIT cada 1000 filas). Solo lo aceptaría si la carga se puede reanudar o repetir sin problema y la lanzo en
   una ventana sin informes, sin nadie leyendo mucho rato a la vez.

   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T214339Z_C06_entender.txt`
   `docs/bitacora/lab8/evidencia/casos/20261220T214601Z_C06_observar.txt`
   `docs/bitacora/lab8/evidencia/casos/20261220T212843Z_C05_entender.txt`

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

Antes de la caída, la cuenta 1 tenía 1111 con COMMIT y la cuenta 2 tenía 2222 sin confirmar. 
Después del arranque quedaron 1111 y 1000. La 1 sobrevive porque el COMMIT no termina hasta que LGWR escribe su redo en el redo log en disco, así que el cambio ya era durable aunque el bloque todavía no estuviera en el datafile. La 2 se pierde porque su transacción estaba pendiente: en la recuperación Oracle la deshace entera y vuelve a 1000 (atomicidad). En el alert log de solucionar se ve:

```
Crash Recovery excluding pdb 2 which was cleanly closed
Started redo application
Completed redo application of 35.74MB
Completed crash recovery
```

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T214936Z_C12_provocar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T215114Z_C12_solucionar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T215129Z_C12_validar.txt`

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

El roll forward lo hace SMON al arrancar, con el redo en línea: rehace todo desde el último checkpoint, también lo que no estaba confirmado (aquí 35,74 MB de redo). Así los ficheros quedan como estaban justo al caer y la base ya se puede abrir (7,0 s). Después viene el rollback, que usa el undo (que también se ha rehecho con el redo) para deshacer lo pendiente, como el 2222 de la cuenta 2. No hubo que restaurar nada porque lo que se cayó fue la instancia, la memoria y los procesos, no los ficheros: estaban intactos y bastó con un STARTUP. Restaurar es para la recuperación del medio (Tema 9).

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T215114Z_C12_solucionar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T215218Z_C12_observar.txt`

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

Anoté el SCN 14058842 cuando la cuenta 77 tenía 20 movimientos. Después del borrado se quedó en 0, pero con AS OF SCN la consulta seguía viendo los 20, y con el INSERT ... SELECT ... AS OF SCN volvieron las 20 filas (20 rows created, y 20 en validar), eso sí, con id_mov nuevos porque es IDENTITY. Se podían recuperar mientras siguiera existiendo el undo necesario para reconstruirlas: en teoría unos 900 s por UNDO_RETENTION, pero es un objetivo, no una garantía, así que si el undo se reutiliza antes, el AS OF SCN falla con ORA-01555.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T220233Z_C15_provocar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T220334Z_C15_entender.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T220409Z_C15_diagnosticar.txt` (bloque 1)
  `docs/bitacora/lab8/evidencia/casos/20261220T220616Z_C15_solucionar.txt`
  `docs/bitacora/lab8/evidencia/casos/20261220T220703Z_C15_validar.txt`

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

Con TEMP_UNDO_ENABLED = FALSE la carga en la tabla temporal generó 124776 bytes de redo, y con TRUE solo 280. Con TRUE el undo de la tabla temporal va al tablespace TEMP, que no genera redo; con FALSE va al undo normal, y ese undo sí lleva redo.
Al cambiar UNDO_TABLESPACE, los 10 segmentos de UNDOTBS1 quedaron OFFLINE y los 10 de UNDO_L8B ONLINE, porque solo puede haber un undo activo por PDB. El antiguo pasó directamente a OFFLINE porque no tenía transacciones abiertas; si las hubiera tenido, se habría quedado en PENDING OFFLINE hasta que acabasen. Por eso el DROP de solucionar se reintenta hasta 20 veces cada 3 s.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261220T220409Z_C15_diagnosticar.txt` (bloques 2 y 3)
  `docs/bitacora/lab8/evidencia/casos/20261220T220616Z_C15_solucionar.txt`


## Parte D · Incidente 1 · INC-807
- **Síntoma (con números):** el script de mantenimiento `/tmp/t8/mantenimiento_807.sql` falla siempre en el `ALTER TABLE` con `ORA-00054: Failed to acquire a lock (Type: "TM", Name: "DML"...)`, o sea, un bloqueo de tipo TM. Por eso `U8.PAGO_PENDIENTE.ESTADO` se queda en `VARCHAR2(10)`, cuando lo que se pedía era `VARCHAR2(14)`. La verificación de antes da 2 FALLO: la longitud sale '10' en vez de '14', y hay 1 sesión con `PAGO_PENDIENTE` bloqueada cuando tendría que haber 0.
- **Pasos del PB-8 seguidos (herramientas y vistas):**
  - Paso 0 (triaje): como el error es ORA-00054, voy por la rama C (bloqueos).
  - Lanzo el script tal cual como U8 y me leo el error entero.
  - `t8 locks PAGO_PENDIENTE`: la sesión 64 tiene un TX en modo X (6) y un TM en modo RX (3) sobre la tabla, o sea, una transacción con DML sin confirmar.
  - `V$SESSION` (`WHERE module = 'INC-807'`, como SYSDBA en FREEPDB1): SID 64, SERIAL# 38031, `STATUS = INACTIVE` y `LAST_CALL_ET = 734` s, que son unos 12 min sin hacer nada.
  - C.4 (¿cortar o esperar a que confirme?): elijo la A, cortar la sesión.
- **Causa raíz:** una sesión de cobro de la pasarela (U8 · INC-807 · cobro) abrió una transacción sobre `PAGO_PENDIENTE` y se quedó ahí abandonada, sin COMMIT ni ROLLBACK. Mientras siga abierta, mantiene el TM RX (3). El `ALTER TABLE ... MODIFY` necesita la tabla en exclusiva (TM X, 6), y como `DDL_LOCK_TIMEOUT = 0` el DDL no espera nada: pide el bloqueo en NOWAIT y falla al momento.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
  - `t8 matar 64` → termina la sesión 64,38031 y su transacción se deshace.
  - `docker exec -i oralab-26ai sqlplus -s 'u8/"<PWD_DEMO>"@//localhost:1521/freepdb1'` con:
    - `ALTER SESSION SET ddl_lock_timeout = 30;`
    - `@/tmp/t8/mantenimiento_807.sql` → `Table altered.`
  - Por qué: la sesión llevaba 734 s INACTIVE, así que ni estaba trabajando ni iba a confirmar. Si solo subo `ddl_lock_timeout`, el DDL se come los 30 s igualmente y vuelve a fallar, así que cortarla es la única forma de soltar el bloqueo. Aun así hace falta el `ddl_lock_timeout = 30`: la pasarela no para nunca, y entre el kill y el ALTER se pueden colar cobros nuevos y cortos que vuelvan a coger el TM. Con 30 s, el DDL espera a que terminen en vez de fallar a la primera.
- **Verificación (archivo de evidencia con todo OK):**
  - Antes: `docs/bitacora/lab8/evidencia/incidentes/20261220T221908Z_INC-807_verificar.txt` (2 FALLO).
  - Después: `docs/bitacora/lab8/evidencia/incidentes/20261220T223146Z_INC-807_verificar.txt` (3 OK: incidente roto para E042, ESTADO en VARCHAR2(14) y 0 sesiones con PAGO_PENDIENTE bloqueada).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
  - Poner `ALTER SESSION SET ddl_lock_timeout = <N>` al principio de todos los scripts de mantenimiento, para que el DDL espere un rato razonable en vez de fallar en NOWAIT (Tema 8, 8.3.2).
  - Configurar `MAX_IDLE_BLOCKER_TIME` (en minutos) para que Oracle corte él solo las sesiones que llevan un tiempo inactivas bloqueando a otras.
  - Precio: cortar una sesión deshace su cobro, y la pasarela tiene que reintentarlo. Además, el mantenimiento puede tardar hasta N s más esperando a los bloqueos.

## Parte D · Incidente 2 · INC-804
- **Síntoma (con números):** después de «optimizar» el undo de la PDB, los informes de cierre (que duran hasta 22 min, o sea 1320 s) fallan a los 20,3 s, tras devolver 1 fila, con `ORA-01555: snapshot too old: rollback segment number 12 with name "_SYSSMU12_3441847504$" too small`. Pasa justo mientras los lotes están escribiendo. La verificación de antes da 3 FALLO: el informe falla con ORA-01555, `UNDO_RETENTION = 300` s frente a los 1320 s del informe, y el undo no puede crecer (AUTOEXTENSIBLE '0' cuando se esperaba '1').
- **Pasos del PB-8 seguidos (herramientas y vistas):**
  - Paso 0 (triaje): como el error es ORA-01555, voy por la rama E (undo).
  - `t8 undo`: el tablespace `UNDO_L8` es de 10 MB con AUTOEXTENSIBLE = NO (`DBA_DATA_FILES`), `UNDO_RETENTION` = 300 s, la retención ajustada (`TUNED_UNDORETENTION` en `V$UNDOSTAT`) es de solo 24 s y el contador de ORA-01555 está en 1.
- **Causa raíz:** el undo de la PDB es pequeño (10 MB) y fijo, y encima `UNDO_RETENTION` (300 s) se queda muy por debajo del informe más largo (1320 s). Con un tablespace de tamaño fijo, Oracle ajusta la retención a lo que cabe (aquí solo 24 s) y los lotes reutilizan el undo enseguida. Cuando el informe tiene que reconstruir un bloque tal como estaba en su SCN de inicio, ese undo ya está machacado y salta el ORA-01555.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
  - Como SYSDBA, dentro de FREEPDB1 (los dos `ALTER DATABASE DATAFILE` los lancé desde un bloque PL/SQL que recorre `DBA_DATA_FILES` para sacar el datafile de UNDO_L8):
    - `ALTER DATABASE DATAFILE '<datafile de UNDO_L8>' RESIZE 200M;`
    - `ALTER DATABASE DATAFILE '<datafile de UNDO_L8>' AUTOEXTEND ON NEXT 50M MAXSIZE 2G;`
    - `ALTER SYSTEM SET undo_retention = 1800;`
  - Por qué: hacen falta las dos cosas a la vez. Si solo subo la retención, con 10 MB fijos Oracle seguiría reutilizando el undo, porque la retención es un objetivo, no una garantía. Si solo dejo crecer el undo, el mínimo de retención se queda en 300 s, que sigue por debajo del informe. Con 1800 s (30 min) el mínimo cubre los 1320 s y me sobran 8 min de margen. Empiezo en 200 MB para que los lotes tengan sitio desde el principio y no haya que ampliar el fichero en plena carga, y el `MAXSIZE 2G` pone un techo para que un lote desbocado no me llene el disco. No uso `RETENTION GUARANTEE` porque, si el undo se llenara, Oracle no podría reutilizar el undo sin expirar, y entonces los que fallarían serían los lotes (los escritores, con ORA-30036) en vez del informe.
- **Verificación (archivo de evidencia con todo OK):**
  - Antes: `docs/bitacora/lab8/evidencia/incidentes/20261220T223321Z_INC-804_verificar.txt` (3 FALLO).
  - Después: `docs/bitacora/lab8/evidencia/incidentes/20261220T223541Z_INC-804_verificar.txt` (4 OK: incidente roto, el informe termina sin ORA-01555, UNDO_RETENTION por encima de 1320 s y undo AUTOEXTENSIBLE).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
  - Dimensionar el undo con `V$UNDOSTAT`: tamaño ≈ `UNDO_RETENTION` × bloques de undo por segundo en el pico (`UNDOBLKS` / duración del intervalo) × `DB_BLOCK_SIZE`, y mirar `MAXQUERYLEN` para saber cuánto dura la consulta más larga.
  - Mantener `UNDO_RETENTION` por encima del informe más largo y revisarla cuando los informes crezcan, en vez de reducir el undo a ciegas.
  - Precio: más disco, porque el undo puede llegar a 2 GB. Y rechazo GUARANTEE porque le pasaría el fallo a los escritores.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
