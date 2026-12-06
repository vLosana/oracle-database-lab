## Pregunta 1
¿Cuántos errores ORA- tenía tu alert log en 24 h en la Parte B y a qué se debían? ¿Por qué ese número no es una alarma por sí solo?
**Respuesta:** Tenía 2 errores ORA-, ambos eran ORA-00800, Set Priority Failed [LGWR], correspondientes al del propio arranque de las 17:46 UTC, esto se debe a que Linux no permitía a Oracle aumentar la prioridad del proceso LGWR. Es un ruido conocido del entorno que aparece en cada arranque.
**Evidencia:** script/20261125T180015Z_01-turno.script.log y script/20261125T180757Z_02-estados-pdb.script.log
 
## Pregunta 2
¿A qué hora empieza y cuánto dura la ventana de mantenimiento de un miércoles en tu base? ¿Qué tareas automáticas corren en ella?
**Respuesta:** La ventana WEDNESDAY_WINDOW empieza a las 22:00 y dura 4 horas. En ella se ejecutan la recopilación de estadísticas del optimizador, asesor de espacio y de ajuste SQL
**Evidencia:** spool/20261125T180022Z_01-automatizacion.spool.log

## Pregunta 3
Explica con tu salida de la Parte C la diferencia entre lo que mostraban V$SPPARAMETER y V$PARAMETER tras el SCOPE = SPFILE. ¿Qué habría pasado en el siguiente reinicio sin el RESET?
**Respuesta:** V$SPPARAMETER mostraba db_files=250 y V$PARAMETER seguía en 200 porque el cambio solo afectó a SPFILE sin el RESET, tras el siguiente reinicio la instancia habría arrancado con 250
**Evidencia:** script/20261125T180337Z_02-parametros.script.log

## Pregunta 4
¿Por qué RESET fue la vuelta atrás correcta para db_files y no lo habría sido para processes? Cita la línea de tu PFILE que lo demuestra.
**Respuesta:** Porque no aparecía en el PFILE y volvería a su valor predeterminado. Para processes no, porque tenía configurado explícitamente el valor 200
**Evidencia:** config/20261125T180338Z_02-init_desde_spfile.ora

## Pregunta 5
Tras el reinicio sin estado guardado, ¿qué error obtuvo C##OPS_RO y por qué la instancia decía «Database opened»?
**Respuesta:** C##OPS_RO obtuvo ORA-01109: database not open, esto es porque FREEPDB1 quedó en MOUNTED tras el reinicio. Database opened indica que se abrió la CDB, pero no necesariamente todas sus PDB
**Evidencia:** script/20261125T180757Z_02-estados-pdb.script.log

## Pregunta 6
¿Qué SID, SPID y evento tenía la sesión de la aplicación en tu ejecución? ¿Qué te dicen MODULE, ACTION y CLIENT_IDENTIFIER que no te diría USERNAME?
**Respuesta:** La sesión tenía SID 176 y SPID 3105
**Evidencia:** script/20261125T181200Z_03-sesiones.script.log

## Pregunta 7
Tras CANCEL SQL, ¿cuántas transacciones abiertas tenía la aplicación? ¿Y tras KILL SESSION? ¿En qué estado quedó la fila 101 y por qué?
**Respuesta:** Quedaba 1 transacción abierta. Tras KILL SESSION quedaron 0 sesiones activas, el estado de la fila 101 quedó en ACTIVO 
**Evidencia:** script/20261125T181200Z_03-sesiones.script.log

## Pregunta 8
¿Qué valor tiene common_user_prefix en tu imagen? ¿Qué implica para el nombre de una cuenta común?
**Respuesta:** common_user_prefix vale C##, todas las cuentas comunes deben tener ese prefijo
**Evidencia:** script/20261125T181200Z_03-cuenta-app.script.log

## Pregunta 9
Completa con tus cifras la tabla de las tres miradas (ALL_TABLES, DBA_USERS, CDB_USERS, V$DATAFILE) y explica una diferencia.
**Respuesta:**
**Evidencia:**

## Pregunta 10
Con tu salida de 04-deltas: ¿cuántas lecturas lógicas por recorrido y cuánto DB time costó la carga? ¿Qué indica la relación entre DB time y DB CPU?
**Respuesta:** La carga registró 5367 lecturas lógicas por recorrido, 0,31s de DB y 0,30s de DB CPU. DB time y DB CPU son prácticamente iguales, el trabajo pasó casi todo el tiempo en CPU y apenas tuvo esperas no inactivas
**Evidencia:** script/20261125T181547Z_04-deltas.script.log

## Pregunta 11
Da las tres medidas (asignado, libre, máximo) de TBS_ACADEMIA_HIST antes de la carga y explica cuál usarías para alertar.
**Respuesta:** Tenía 10MB asignados, 3,9MB libres y un máximo de 40MB. Usaría el procentaje de uso sobre el máximo, que era del 15,16% porque tiene en cuenta el crecimiento permitido por AUTOEXTEND y evita falsas alarmas basadas en el espacio libre actual
**Evidencia:** script/20261125T181942Z_05-almacenamiento.script.log

## Pregunta 12
¿Quién insertó y quién «pagó» en el ORA-01950? ¿Por qué ampliar el tablespace no habría resuelto el ORA-01536?
**Respuesta:** El INSERT lo ejecutó SYS pero quien necesitaba cuota era CARGA_HIST, por ser el propietario de la tabla y su segmento. El ORA-01536 se debe a que su cuota estaba limitada a 2MB, no a falta de espacio en el tablespace, que podía crecer hasta 40MB
**Evidencia:** script/20261125T181942Z_05-almacenamiento.script.log

## Pregunta 13
¿Cuánto tiempo estuvo suspendida la carga reanudable y qué evidencia de ello dejó Oracle en el alert log?
**Respuesta:** Estuvo suspendida 15 segundos aproximadamente, desde las 18:20:42 hasta las 18:20:57, mientras se ampliaba la cuota, el alert log registró "was suspended due to" y "was resumed"
**Evidencia:** script/20261125T182042Z_05-resumable.script.log

## Pregunta 14
Antes y después del SHRINK: filas, bloques y cuota consumida. ¿Por qué un DELETE no devolvió el espacio?
**Respuesta:** El DELETE eliminó filas, pero no los bloques, siguen ocupando 2944 bloques y 23MB. SHRINK SPACE compactó las filas, bajó la HWM y devolvió espacio al tablespace
**Evidencia:** script/20261125T182141Z_05-hwm-shrink.script.log

## Pregunta 15
¿Qué valores tenía tu perfil DEFAULT? Justifica dos de los límites de PRF_PERSONAS para una persona de secretaría.
**Respuesta:** FAILED_LOGIN_ATTEMPTS: 10, PASSWORD_LIFE_TIME: 180, INACTIVE_ACCOUNT_TIME: 365, GRACE 7, LOCK_TIME: 1, REUSE: ilimitado, sin función de verificación
	- 3 intentos frente a 10: menos margen para aprobar contraseñas
	- 90 días de vida frente a los 180
**Evidencia:** script/20261125T182656Z_06-gobierno-acceso.script.log

## Pregunta 16
¿Por qué Ana pudo leer ACA_MATRICULAS si nadie se la concedió por nombre? ¿Qué error obtuvo al cambiar el nombre de un alumno?
**Respuesta:** Porque su rol incluía ROL_LECTURA_ACADEMIA, que contiene el privilegio SELECT ANY TABLE ON SCHEMA ADMIN_ACADEMIA
**Evidencia:** script/20261125T182657Z_06-probar-acceso.script.log

## Pregunta 17
¿Qué objetos se invalidaron en cada uno de los tres cambios de columna y por qué no se invalidó nada con la columna nueva?
**Respuesta:** Al añadir la columna nueva no se invalidó ningún objeto, ya que las dependencias se controlan por columna y ningún objeto dependía de ellas, sin embargo al cambiar email se invalidó solo V_CONTACTO_LAB6, del mismo modo que al cambiar los nombres se invalidaron V_ACTIVOS_LAB6, en cascada se eliminaron F_TOTAL_ACTIVOS_LAB6
**Evidencia:** script/20261125T183131Z_07-objetos.script.log

## Pregunta 18
Según tus advisors, ¿mejoraría el DB time duplicar la SGA? ¿Y por debajo de qué tamaño la PGA tendría sobreasignaciones?
**Respuesta:** No, duplicar la SGA no mejora el DB time. En el advisor de PGA hubieron sobreasignaciones con 128 y 256MB, pero no desde 384MB, por debajo de eso se producirían sobreasignaciones en esa prueba
**Evidencia:** script/20261125T183134Z_07-memoria.script.log

## Pregunta 19
¿Cuántas lecturas lógicas necesitó la consulta de la aplicación según la traza (o tkprof)? ¿Qué línea de la traza lo dice?
**Respuesta:** Se necesitaron 247 lecturas lógicas para devolver una fila. En la traza, el campo cr=247 indica las lecturas consistentes y r=1 la fila devuelta
**Evidencia:** script/20261125T183141Z_07-adr-trazas.script.log

## Pregunta 20
Para cada incidente de la guardia: evidencia clave, intervención y validación (una línea por cada uno).
**Respuesta:**
- INC-601: la evidencia clave espera enq: TX de la sesión 22, bloqueada por la sesión 216/46551 de APP_ACADEMIA en estado Idle, la intervención fue KILL SESSION '216,46551' IMMEDIATE, la validación se vió en el diagnóstico sin bloqueos y la fila 101 en ACTIVO
- INC-602: la evidencia el servicio academia_app existía pero no estbaa arrancado y el listener no lo anunciaba, la intervención está en  START_SERVICE y SAVE STATE y la validación se vió en el servicio activo y la aplicación que pudo entrar por él
- INC-603: la evidencia estaba en que APP_ACADEMIA estaba bloqueada manualmente, la intervención ACCOUNT UNLOCK y la validación está en la sección 7 vacía y la aplicación pudo conectarse
**Evidencia:**
- INC-601: script/20261125T183950Z_08-guardia-inc1.script.log, script/20261125T184002Z_08-diagnostico.script.log, script/20261125T184450Z_08-inc1-intervencion.script.log, script/20261125T184557Z_08-diagnostico.script.log y script/20261125T184708Z_08-inc1-validacion.script.log.
- INC-602: script/20261125T211157Z_08-guardia-inc2.script.log, script/20261125T211219Z_08-diagnostico.script.log, script/20261125T212415Z_08-diagnostico.script.log, script/20261125T212415Z_08-inc2-intervencion.script.log y script/20261125T212419Z_08-inc2-validacion.script.log.
- INC-603: script/20261125T220225Z_08-guardia-inc3.script.log, script/20261125T220232Z_08-diagnostico.script.log, script/20261125T220645Z_08-inc3-intervencion.script.log, script/20261125T220654Z_08-diagnostico.script.log y script/20261125T220700Z_08-inc3-validacion.script.log.
