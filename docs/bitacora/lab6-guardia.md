## INC-601
## Deteccion
El incidente se detectó a las 18:39:50 UTC, cuando la usuaria Ana notificó que no podía guardar la ficha del alumno, al no existir un sistema de monitorización de bloqueos se intentó reiniciar el PC sin éxito, ya que el problema se encontraba en la base de datos y no en el equipo

## Impacto
Ana no pudo guardar la ficha del alumno 101 debido a un bloqueo que afectó únicamente a una fila de ACA_ESTUDIANTES durante aproximadamente 5 minutos, desde las 18:39:53 (SEG=10, a las 18:40:03) hasta las 18:44:50 (KILL, última muestra en ASH), mientras el resto del sistema funcionaba con normalidad, con los servicios arrancados y sin más esperas

## Diagnostico
La sesión 22 (ANA) estaba bloqueada esperando a la sesión 216/46551 (APP_ACADEMIA), que mantenía una transacción abierta mientras ejecutaba PL/SQL lock timer (idle) en el módulo matriculas/cierre-periodo, lo que provocó un conflicto de bloque de fila, sobre la fila 5 del bloque 782, archivo 1024, de ACA_ESTUDIANTES, con la sesión 216 en LMODE 6 y BLOCK 1 y la 22 en REQUEST 6. El bloqueo identificado como BLOQ=216, tenía pendiente 1 bloque y 1 registro de undo, se descartó como causa la caída de la base de datos, problemas de red o del propio PC de Ana

## Causa raiz
la causa raíz era que la pantalla se quedaba colgada porque la fila del alumno 101 estaba bloqueada por la transacción abierta de la sesión 216, cuya raíz era que la aplicación ejecutaba un UPDATE y después quedaba inactiva sin realizar COMMIT ni ROLLBACK, manteniendo la transacción abierta, mientras el cierre de período y secretaría intentaban modificar la misma fila sin coordinarse

## Intervención
Se ejecutó una única sentencia 'KILL SESSION 216,46551 INMEDIATE' como SYSDBA, ya que cancelar únicamente el SQL no termina la transacción, como demuestra la parte D, en la que quedó una transacción abierta tras el CANEl, tampoco se reinició la instancia ni se mató el proceso en Linux, porque habría afectado a todos o habría sido una medida más drástica de lo necesario, y aunque se obtuvo ORA-00031, la sesión quedó marcada y terminó al instante, deshaciéndose como efecto colateral el UPDATE del cierre de periodo (101 -> EGRESADO) manteniendose el ACTIVO de Ana, por lo que hay que avisar al equipo de matrículas

## Validación
En el diagnóstico de las 18:45:58, las secciones 1 a 4 estaban vacías y la última muestra de espera en ASH correspondía a las 18:44:50, posteriormente, en la consulta de las 18:47:08, se confirmó que el alumno 101 estaba en el estado ACTIVO, por lo que el guardado de Ana se había completado correctamente

## Acción preventiva
- **Aplicación:** esta es de prioridad alta, las transacciones cortas con COMMIT o ROLLBACK antes de cualquier espera
- **Monitorización:** esta es de prioridad alta, si hay sesiones bloqueadas más de N segundos. La sección 6 de turno.sql ya las cuenta así que solo falta automatizarlas
- **Procedimiento:** esta es de prioridad media, antes de un KILL, contactar al dueño del módulo y dejar registrado qué cambio se pierde


## INC-602
## Deteccion
El incidente se detectó a las 21:11:57 UTC mediante un ticket de prioridad CRITICA del equipo de matrículas, notificado por el propio consumidor y no por una alerta automática. Aunque el ticket planteaba que la base de datos podía estar caída, esta era solo una hipótesis que debía comprobarse antes de continuar el diagnóstico

## Impacto
El incidente impidió que las instancias de la aplicación de matrículas se conectaran a la base de datos debido al error ORA-12514 durante 12 minutos, desde las 21:11:57 hasta las 21:24:15, aunque la base de datos y el servicio freepdb1 seguían funcionando con normalidad, por lo que secretaría podía seguir trabajando. El impacto se limitó a matrículas y no se perdieron datos ni quedaron transacciones a medias

## Diagnostico
El ORA-12514 indica que el listener no reconoce el servicio solicitado y apunta a un problema de conexión, no necesariamente en la base de datos. A las 21:12:07, TURNO confirmó que la instancia estaba OPEN y ALLOWED, FREEPDB1 en READ WRITE, descartando una caída de la base, mientras que a las 21:12:29, lsnrctl mostró que el listener estaba activo desde las 17:46:30 y anunciaba FREE, FREEXDB y freepdb1, pero no academia_app. Finalmente, la sección 6 de turno.sql, a las 21:12:20, confirmó que academia_app existía, pero tenía ARRANCADO=NO

## Causa Raíz
La aplicación no podía conectarse, debido a que el servicio academia_app estaba estaba parado, el listener no lo anunciaba. Esto ocurre porque el servicio se detuvo sin que ningún mecanismo lo detectase, aunque con la evidencia disponible es imposible determinar quién lo paró ni por qué

## Intervención
La intervención consistió en conectarse a FREEPDB1 y ejecutar START_SERVICE y SAVE_STATE, con WHENEVER SQLERROR para evitar guardar el estado si el arranque falla, ya que START_SERVICE era la medida mínima que SAVE STATE garantiza que el servicio vuelva a arrancar automáticamente tras un reinicio.  Se descartó reiniciar la base porque estaba funcionando y se interrumpiría el servicio a todos, reiniciar el listener porque no era el origen del problema y conectar la aplicación mediante freepdb1 porque rompería el aislamiento por aplicación y la interveción no tuvo efectos colaterales

## Validación
La intervención se validó a las 21:24:15 cuando academia_app apareció como ARRANCANDO = SI, y a las 21:24:20, cuando la aplicación consiguió conectarse mediante su propio servicio recorriendo el camino real
cliente -> listener -> servicio -> sesión con el rol correspondiente y compobando que podía leer y actualizar los datos correctamente

## Acción preventiva
- **Monitorización:** Esta de prioridad alta, la monitorización para generar alertas cuando un servicio existente no esté arrancado, aprovechando la lección 6 del diagnósitco ya detecta esta situación añadiendola a turno.sql o automatizandola
- **Procedimiento:** Esta es de prioridad media, se debe establecer un procedimiento que exija registrar cualquier parada o arranque de servicios e identificar quién lo realizó
- **Lección:** tener un servicio por aplicación limitó el impacto a las matrículas 



## INC-603
## Detección
El incidente se detectó a las 22:02 UTC mediante un ticket de prioridad ALTA del equipo de matrículas, que sospechaba que el despliegue de ñas 21:00 había provocado el problema, mientras que la nota del turno señalaba el script de bajas como posible origen

## Impacto
Desde las 22:02 UTC hasta la ejecución del UNLOCK, la aplicación no pudo abrir conexiones nuevas debido al error ORA-28000, que afectaba exclusivamente a la cuenta APP_ACADEMIA, mientras que la base de datos, los servicios y las demás cuentas funcionaron con normalidad

## Diagnóstico
El diagnóstico confirmó que, la cuenta APP_ACADEMIA estaba en estado LOCKED sin TIMED, lo que indicaba un bloqueo manual y no por intentos fallidos, además al tener el perfil en DEFAULT con un límite de 10 intentos, la cuenta no podía haberse bloqueado automáticamente sin cambios de contraseña

## Causa raíz
El síntoma fue el error ORA-28000, provocado por el bloqueo manual de la cuenta APP_ACADEMIA, cuya causa raíz fue que el script de bajas no distingue entre cuentas personales y cuentas de aplicación y que APP_ACADEMIA comparte el perfil DEFAULT, sin ninguna característica que la identifique como cuenta de servicio

## Intervención
La intervención consistió en ejecutar 08-inc3-intervencion.sql, conectandose a freepdb1 y aplicando ALTER USER APP_ACADEMIA ACCOUNT UNLOCK únicamente a esa cuenta, sin cambiar nada más, ya que no se comprometió nada

## Validación
La intervención del INC-603 se completó a las 22:06:46 con el mensaje User altered., y a las 22:06:54 el diagnóstico confirmó que la sección 7 estaba vacía, sin cuentas bloqueadas, mientras que los servicios seguían arrancados, para que a las 22:07:01 se validó que la aplicación podía conectarse mediante academia_app con su rol correspondiente

## Acción preventiva
- **Modificar el script de bajas:** Esta es de prioridad alta, el script de bajas excluye cuentas de aplicación, hay que modificarlo para que esto no vuelva a ocurrir
- **Crear una alerta:** Esta es de prioridad media, crear una alerta o línea en turno.sql que avise si una cuenta de aplicación deja estar en OPEN
- **
