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

APP_ACADEMIA_PWD="Kv7q_Tz4Mw9x_Rp2"
ANA_GARCIA_PWD="Ln3b_Hy8Qc5d_Fs6"

Cambia 2 o 3 caracteres de cada una antes de guardarlas, sin quitar el _ ni dejarlas sin dígitos. Así la versión que usas no es la que queda en este chat. No tienes que memorizarlas: ningún script te las pide, todos las leen de config/.env.
ESTUDIANTE: ese no te lo puedo inventar. Es el código que te asignó el profesor en la lista de clase (una E y tres dígitos), y es lo que demuestra que las evidencias son tuyas. Si pones uno que no es el tuyo, cada evidencia que lleve ese código no puntúa y resta 1. Búscalo en la lista del campus virtual o pregúntaselo al profesor. Mientras no lo tengas, deja la línea vacía y no sigas: sin código, los scripts del Lab 6 se niegan a generar evidencia.
```
- **Dónde lo usé (parte, script o pregunta):** Parte A.3 (config/.env)
- **Propósito (para qué lo necesitaba):** Aclarar dudas sobre una parte del enunciado A.3
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me aclaró la duda sobre Estudiante y generó las dos contraseñas, de la app academia y de ana garcia
- **Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** 


## Entrada 2
- **Herramienta:**
- **Prompt:**
```text

```
- **Código recibido:**
```sql

```
- **Dónde lo usé:**
- **Propósito:**
- **Qué hace:**
- **Evidencia de ejecución:**




