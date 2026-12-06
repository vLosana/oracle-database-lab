He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 6 · E042

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab6-ia.md (junto a lab6-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: en el Lab 7 será docs/bitacora/lab7-ia.md.
- Si NO has usado IA: deja solo la línea «No he usado IA.» y borra la entrada de ejemplo.
- Si la has usado: borra la línea «No he usado IA.» y escribe UNA entrada por cada uso, con los 7 campos.
  Un campo vacío es una entrada incompleta (D3: −0,5 por entrada).
- Preguntar a la IA como tutor o corregir la ortografía de un texto propio está permitido: decláralo también.
  Si no copiaste código, escribe «no aplica» en «Código recibido» y en «Evidencia de ejecución» (no cuentan como vacíos).
  Los demás campos son siempre obligatorios.
- Una entrada con TODOS los campos vacíos (la de ejemplo sin tocar) no cuenta: se ignora.
- El código copiado de una IA puntúa si lo EJECUTAS en tu contenedor, lo EXPLICAS con tus palabras,
  dices para qué lo usaste y adjuntas aquí el código y el prompt LITERAL.
-->



## Entrada 1
- **Herramienta:**Claude
- **Prompt:**
```text
[Fichero pdf del Lab 6] Tengo que realizar esta tarea del Laboratorio 6 de ADministración de Basese de Datos (ADB), necesito saber qué hacer paso a paso, voy a enviarte capturas de la ejecución de cada línea de código para asegurarme de que todo vaya bien
```
- **Código recibido:**
```sql
Voy a leer el enunciado del Lab 6 y el contenido del zip para corregirtelo cuando lo necesites.

Lo he leído entero (las 84 páginas y el kit). Lo primero: este lab tiene normas de uso de IA con descuentos fijos, y esta conversación ya cuenta como un uso. Por eso van delante de los pasos.

0. Lo que te puede hundir la nota
Tienes que declarar esta conversación en docs/bitacora/lab6-ia.md. Abre una entrada con los 7 campos:
Herramienta: Claude.
Prompt: tu mensaje tal cual lo escribiste.
Código recibido: «no aplica».
Dónde lo usé: guía de todo el lab.
Propósito y Qué hace: con tus palabras.
Evidencia de ejecución: «no aplica».

Después borra la línea «No he usado IA.»: si dejas las dos cosas, la verificación da FALLO. Cada vez que vuelvas a preguntarme, es una entrada nueva.

Los commits los haces tú. Tu equipo está enlazado a esta sesión, pero no voy a ejecutar nada en tu repo: si un agente hace un commit, es D2 (−3 puntos como mínimo).
Las respuestas y los postmortems los escribes tú, con cifras de tus evidencias. Si son texto generado, es D5. Te digo de dónde sale cada respuesta, pero no las redacto.
Toda evidencia en script/ o spool/ tiene que empezar con la cabecera == EVIDENCIA alumno=…. Si no, es D6 (esa evidencia no puntúa y −1). Los scripts del kit, ro.sh, sysdba.sh y app.sh la ponen solos. Un docker exec … | tee a mano no la pone.
Haz el commit justo después de generar cada evidencia. Y una vez abierto el PR, nada de --force, rebase ni --amend.

Todos los comandos de abajo son los del enunciado, en orden. No he añadido código mío.

Cada vez que abras una terminal
bash
cd ~/oracle-database-lab
source scripts/deployment/env/00-config.sh && mkdir -p "$EVID_LAB6"/{script,spool,config}
export PATH=$HOME/sqlcl/bin:$PATH   # solo si 'sql' no está en el PATH

Sin esto, $(ts) y $EVID_LAB6 salen vacíos y los tee fallan.
```
- **Dónde lo usé:** A lo largo de toda la práctica
- **Propósito:** Tutoría para cuando vea un script
- **Qué hace:** Analiza el pdf, toma en cuenta las limitaciones del uso de IA dadas por el profesor y me puede corregir en alguna duda específica sobre la practica, además de esto me avisaba qué capturas debía revisar de cara a las preguntas del apartado J
- **Evidencia de ejecución:** no aplica

## Entrada 2
- **Herramienta:** Claude
- **Prompt:**
```text
[Imagen del estado de arranque del Docker]
```
- **Código recibido:**
```sql
La base ya está arriba: el contenedor está healthy y la CDB y FREEPDB1 están en READWRITE. Ahora toca la Parte A.1. Pega esto en la terminal:

bash
source scripts/deployment/env/00-config.sh && mkdir -p "$EVID_LAB6"/{script,spool,config}
git switch main && git pull && git status
git tag -l "lab*-final"
bash scripts/lab5/16-verificacion-final.sh | tail -3
df -h ~

Lo que tienes que ver para seguir:

git status dice que el working tree está limpio. Si aparecen archivos modificados o sin seguimiento, no sigas y pégame la salida.
git tag lista lab3-final, lab4-final y lab5-final.
La verificación del Lab 5 termina con RESULTADO: TODO OK.
df -h ~ muestra al menos 4 GB libres en la columna «Avail».

Si las cuatro cosas salen bien, sigues con la A.2: copia el kit con el Explorador (Desbloquear, Extraer todo y copiar las carpetas, como te expliqué). Si algo no sale así, pégame la salida.
```
- **Dónde lo usé:** Al iniciar la práctica
- **Propósito:** Asegurarme de que el Docker estaba ejecutandose correctamente, vi que exigía la verificación del Laboratorio 5, que en ese momento no tenía hecho, así que hice una pausa para terminarlo fuera de plazo para poder seguir con el laboratorio 6
- **Qué hace:** Analiza la imágen de la salida del código de Ubuntu y busca fallos a la hora de ejecutar el código
- **Evidencia de ejecución:** no aplica

## Entrada 3
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
qué es ana garcia? Si no merece la pena podrías inventarte las contraseñas? y la de estudiante?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```text
ANA_GARCIA es una persona inventada del laboratorio: una administrativa de secretaría. En la Parte G le creas una cuenta nominal (una persona, una cuenta) con:
el perfil PRF_PERSONAS, que la bloquea tras 3 intentos fallidos;
el rol de secretaría, que le deja leer Academia y cambiar solo la columna estado.
No es opcional. Su cuenta se usa en la G.2 (prueba de permisos y bloqueo por contraseñas erróneas) y en el incidente 1 de la guardia: es su pantalla la que se queda colgada. Además, la verificación final comprueba que existe, que está abierta y que tiene su perfil y su rol.
Contraseñas: sí, aquí tienes dos. Cumplen todas las reglas: 16 caracteres, mayúsculas, minúsculas, dígitos y _. No llevan @ / " $ ni nada que se parezca a ana_garcia o free (el nombre de la base, que la función de verificación también rechaza).

Cambia 2 o 3 caracteres de cada una antes de guardarlas, sin quitar el _ ni dejarlas sin dígitos. Así la versión que usas no es la que queda en este chat. No tienes 
que memorizarlas: ningún script te las pide, todos las leen de config/.env.

ESTUDIANTE: ese no te lo puedo inventar. Es el código que te asignó el profesor en la lista de clase (una E y tres dígitos), y es lo que demuestra que las evidencias son tuyas. Si pones uno que no es el tuyo, cada evidencia que lleve ese código no puntúa y resta 1. Búscalo en la lista del campus virtual o pregúntaselo al profesor. Mientras no lo tengas, deja la línea vacía y no sigas: sin código, los scripts del Lab 6 se niegan a generar evidencia.
```
- **Dónde lo usé (parte, script o pregunta):** Parte A.3 (config/.env)
- **Propósito (para qué lo necesitaba):** Aclarar dudas sobre una parte del enunciado A.3
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me aclaró la duda sobre Estudiante y generó las dos contraseñas, de la app academia y de ana garcia
- **Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** no aplica

## Entrada 4
- **Herramienta:** Claude
- **Prompt:**
```text
Recuerdas que cerré una terminal?
```
- **Código recibido:**
```sql
No me consta que me lo dijeras en esta conversación. Lo último relacionado con la terminal fue el git diff que se te quedó en el visor. Lo que importa es cuándo la cerraste, porque cambia mucho lo que hay que hacer.

Caso 1: la cerraste fuera de la copia (por ejemplo, entre ayer y hoy). No pasa nada. Solo se perdieron las variables ($EVID_LAB6, la función ts…). En la terminal nueva:

bash
cd ~/oracle-database-lab
source scripts/deployment/env/00-config.sh && mkdir -p "$EVID_LAB6"/{script,spool,config}

Caso 2: la cerraste mientras corría backup-estado.sh (la A.5). Es delicado. Ese script para la base, copia el volumen y la vuelve a arrancar. Si se cortó a medias, puede que la base siga parada y que la copia esté incompleta. Compruébalo así, después de las dos líneas de arriba:

bash
docker ps -a --filter name=oralab-26ai
ls -d backups/*_lab6-inicio
tail -3 "$EVID_LAB6"/script/*_00-*

Qué mirar:

Contenedor: si no pone Up … (healthy), arráncalo con docker start oralab-26ai y luego bash scripts/ops/esperar-healthy.sh.
Log de la evidencia 00: si no termina en == Copia terminada ==, la copia no vale. Borra ese log incompleto y repite la A.5 entera. La verificación final usa la copia lab6-inicio más reciente, así que la incompleta no molesta, aunque luego puedes borrarla para recuperar espacio.

Pégame la salida de esos tres comandos y te digo en qué caso estás.
```
- **Dónde lo usé:** Duda puntual cuando estuve haciendo el laboratorio 5
- **Propósito:** Saber si tenía que realizar el laboratorio 6 desde el principio
- **Qué hace:** Analiza la situación en la que cerré la terminal, propone 2 posibles situaciones y sus soluciones respectivas, en este caso fue un cierre fuera de la copia
- **Evidencia de ejecución:** no aplica


## Entrada 5
- **Herramienta:** Claude
- **Prompt:**
```text
Dame un formato/estructura útil o básico a la hora de declarar el postmortem general para los incidentes
```
- **Código recibido:**
```sql
Entendido: buscas la estructura del documento, no el contenido. Te doy una plantilla profesional con huecos para el postmortem.
Si te referías a la entrada de lab6-ia.md, ese formato no lo toques: son los 7 campos de la plantilla, y el script de evaluación los lee tal cual. Si cambias la estructura, puede marcar la entrada como incompleta (−0,5).
Plantilla para docs/bitacora/lab6-guardia.md
Conserva los 7 apartados del PDF (Detección, Impacto, Diagnóstico, Causa raíz, Intervención, Validación y Acción preventiva) y añade lo que se usa en un postmortem real: ficha resumen, cronología y referencias a las evidencia.

## INC-601 
## Detección: <hora del ticket> + <quién avisó>
## Impacto: <quién no podía hacer qué>
## Diagnóstico: <qué viste en el diagnóstico: evento, SID que bloqueaba, de quién era>
## Causa raíz: <por qué pasó, sin culpar a nadie>
## Intervención: <la sentencia exacta y por qué era la más pequeña>
## Validación: <cómo comprobaste que se resolvió>
## Acción preventiva: <qué cambiarías para que no se repita>

## INC-602
## Detección: <hora del ticket> · <quién avisó>
## Impacto: <quién no podía hacer qué>
## Diagnóstico: <qué viste en el diagnóstico: evento, SID que bloqueaba, de quién era>
## Causa raíz: <por qué pasó, sin culpar a nadie>
## Intervención: <la sentencia exacta y por qué era la más pequeña>
## Validación: <cómo comprobaste que se resolvió>
## Acción preventiva: <qué cambiarías para que no se repita>

## INC-603
## Detección: <hora del ticket> · <quién avisó>
## Impacto: <quién no podía hacer qué>
## Diagnóstico: <qué viste en el diagnóstico: evento, SID que bloqueaba, de quién era>
## Causa raíz: <por qué pasó, sin culpar a nadie>
## Intervención: <la sentencia exacta y por qué era la más pequeña>
## Validación: <cómo comprobaste que se resolvió>
- Acción preventiva: <qué cambiarías para que no se repita>
```
- **Dónde lo usé:** docs/bitacora/lab6-guardia.md (Apartado I)
- **Propósito:** Facilitar la escritura del fichero docs/bitacora/lab6-guardia.md
- **Qué hace:** Separar el fichero por incidente (INC-601, INC-602, INC-603)
- **Evidencia de ejecución:** docs/bitacora/lab6-guardia.md

## Entrada 6
- **Herramienta:** Claude
- **Prompt:**
```text
Generame un .md que tenga la plantilla de las  preguntas que exige el apartado J, es decir, que aparezca "Pregunta 1: enunciado de la pregunta..." y un hueco para yo responder las preguntas con mis propias palabras y así con todas las que pide el apartado J
```
- **Código recibido:**
```sql
lab6-respuestas.md, la plantilla que entregas. Lleva las 20 preguntas con su enunciado literal, un hueco de Respuesta y otro de Evidencia en cada una para que tú la rellenes.
lab6-ia.md: añade una entrada para esta consulta, con el prompt literal y la plantilla como recurso recibido. Cuenta como uso de tutor más una plantilla, y la evidencia es «no aplica».
Cuando tengas las respuestas escritas, lanza bash scripts/lab6/09-verificacion-final.sh y pégame el resultado. Comprueba, entre otras cosas, que ese archivo existe y no tiene marcas de texto generado.
```
- **Dónde lo usé:** docs/bitacora/lab6-respuestas.md (Apartado J)
- **Propósito:** Facilita la escritura de las respuestas que tnego que hacer de cara al apartado J, aunque Claude generó un fichero .md, copié el texto y lo pegué en el que había creado con el comando nano
- **Qué hace:** Redactas las preguntas del apartado 9 en un fichero siguiendo el formato que le indiqué "Pregunta X (Enunciado) Respuesta:(salto de línea) Evidencia: (salto de linea)"
- **Evidencia de ejecución:** docs/bitacora/lab6-respuestas.md

