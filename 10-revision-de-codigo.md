---
titulo: "Revisión de código y trabajo en equipo"
curso: "Ingeniería de software"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/desarrollo-de-aplicaciones/10-revision-de-codigo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Revisión de código y trabajo en equipo

*Antes de que el código de una persona llegue a producción, otra persona lo lee. Este capítulo sigue la pull request en la que Bruno Salas agrega la cancelación de citas: sus pruebas pasan y la herramienta de estilo marca una sola cosa, pero esconde cuatro problemas que cobran a quien no debe pagar o callan un error. Vas a ver para qué sirve revisar, cómo se arma una pull request que se puede revisar, qué mira una lista de chequeo, cómo se escribe un comentario que ayuda sin herir y qué acuerdos necesita un equipo para que todo esto no dependa del ánimo del día.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/desarrollo-de-aplicaciones/10-revision-de-codigo.html.

## Para qué revisar: errores, conocimiento compartido y estándares

Bruno Salas terminó la cancelación de citas. Corrió las pruebas, todas en verde; corrió Ruff, que marcó una línea; la miró, le pareció un detalle y abrió su pedido de cambio para que el equipo lo revisara. Elena Vidal, la analista de calidad, lo leyó con calma y encontró que el sistema le cobraría la mitad de la consulta a un paciente que cancela con tres días de anticipación. Ninguna prueba lo vio, porque ninguna lo probaba. Ese es el primer motivo para revisar.

> **Imagínalo así.** Un periódico serio no publica una nota sin que la lea alguien más que quien la escribió: el editor. No porque el periodista escriba mal, sino porque quien escribe lee lo que quiso decir, no lo que dijo. El editor encuentra el dato equivocado, la frase que se puede entender al revés y el párrafo que sobra. Y algo más: después de años editando a todo el equipo, sabe lo que pasa en todas las secciones. La revisión de código es el editor del software.

La **revisión de código** (*code review*) es la práctica de que una o varias personas, distintas de quien lo escribió, lean un cambio antes de que entre a la rama principal del proyecto. La idea tiene medio siglo. En 1976, Michael Fagan publicó en IBM la **inspección de código** (*code inspection*): reuniones formales, con roles fijos (moderador, lector, autor, inspectores), en las que se leía el código línea por línea con una lista de defectos frecuentes. Funcionaba, pero era lenta y cara, y pocos equipos la sostenían.

La versión de hoy, que Alberto Bacchelli y Christian Bird llamaron **revisión de código moderna** (*modern code review*) en un estudio de 2013 en Microsoft, es informal, asincrónica y se hace con herramientas: el autor publica el cambio, los revisores lo leen cuando pueden y dejan comentarios en las líneas, y se conversa hasta aprobarlo. El estudio observó a 17 desarrolladores, clasificó 570 comentarios de revisión y encuestó a 165 gerentes y 873 programadores. Su hallazgo más citado: aunque encontrar defectos es lo que la gente **espera** de una revisión, los comentarios sobre defectos fueron una parte pequeña, y lo que la revisión **dio** fue además transferencia de conocimiento, que el equipo supiera qué estaba cambiando y mejores soluciones a los problemas. También encontró que lo más difícil de revisar es **entender** el cambio.

*Diagrama: **Lo que da una revisión y lo que dan las herramientas.** Al centro, la pull request #7 de Bruno. A la izquierda, tres flechas hacia lo que da la revisión entre personas: ① errores que las pruebas no ven (el cobro con tres días de anticipación), ② conocimiento compartido (Elena ahora sabe cómo funciona la cancelación; Bruno aprende por qué `timedelta.seconds` no son los segundos totales), ③ estándares del equipo (constantes con nombre en lugar de números sueltos). A la derecha, en gris, lo que hacen solas las herramientas antes de que llegue una persona: Ruff (formato e imports, el `except` que atrapa todo), pytest (las pruebas que existen) y la cobertura. Abajo, la regla: lo que una herramienta puede comprobar no se discute en la revisión.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/10-revision-de-codigo.html#10-diagrama-1))

En la práctica, una revisión sirve para tres cosas, en este orden:

- **Errores** que las pruebas y las herramientas no ven: un borde mal resuelto, un caso que nadie probó, una regla de negocio mal entendida. Revisar es más barato cuanto antes se encuentra el error; en el capítulo 1 viste cuánto cuesta el mismo error descubierto en producción.
- **Conocimiento compartido**. Después de revisar la cancelación, Elena sabe cómo funciona, y si Bruno se va de vacaciones alguien puede arreglarla. Y Bruno aprende algo que no sabía. Un código que solo conoce una persona es un riesgo para el equipo.
- **Estándares**. Las decisiones del equipo (los ADR del capítulo 9, las convenciones del capítulo 4) se cumplen porque alguien las mira en cada cambio, no porque estén escritas.

La guía pública de revisión de Google lo resume en un principio que vale la pena tener a mano: un cambio se aprueba cuando **mejora claramente la salud del código**, aunque no sea perfecto, porque no existe el código perfecto, solo el código mejor. El revisor no busca que el cambio quede como él lo habría escrito; busca que el proyecto quede mejor que antes. Y hay un último principio, más viejo, que da título al cierre de este capítulo. Gerald Weinberg lo llamó en 1971, en *The Psychology of Computer Programming*, **programación sin ego** (*egoless programming*): el código es del equipo, los errores se buscan en el código y no en la persona, y quien lo escribió es el primer interesado en que se encuentren.

## Una pull request que se puede revisar: pequeña y con contexto

Un cambio llega a revisión como una **pull request** (pedido de incorporación de cambios), el nombre que le dio GitHub en 2008; GitLab lo llama *merge request*. Es un pedido para mezclar una rama con cambios en la rama principal, con un título, una descripción, la lista de archivos cambiados y un espacio para conversar. Antes de que la pull request llegue a una persona, la **integración continua** (*continuous integration*, CI) corre sola las pruebas y Ruff en un servidor. Cómo funcionan por dentro las ramas, los *commits*, las fusiones y la integración continua está en DevOps; aquí importa lo que la hace fácil o difícil de revisar.

*Diagrama: **El flujo de una pull request, con el tiempo hacia abajo.** Cuatro participantes arriba: Bruno (autor), el repositorio, la integración continua (CI) y Elena (revisora). ① Bruno crea la rama `cancelar-cita` y sube sus *commits*. ② Abre la pull request #7 con su descripción. ③ La CI corre las pruebas y Ruff, y responde en verde con una advertencia. ④ El repositorio le avisa a Elena. ⑤ Elena lee la descripción, aplica el cambio en una copia y deja comentarios en las líneas, con «pedir cambios». ⑥ Bruno responde cada comentario y sube nuevos *commits*. ⑦ La CI vuelve a correr. ⑧ Elena aprueba. ⑨ Bruno fusiona en `main`. A la derecha, dos fases: «revisión» del paso ② al ⑧ y «una vuelta de cambios» del ⑤ al ⑦; el objetivo es que la primera respuesta llegue en menos de un día hábil.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/10-revision-de-codigo.html#10-diagrama-2))

### Pequeña

La regla más importante es la del tamaño. Una revisión pierde atención rápido: la guía de buenas prácticas de SmartBear, a partir de un estudio con un equipo de programación de Cisco, recomienda revisar **no más de 200 a 400 líneas a la vez**, a un ritmo de menos de 500 líneas por hora y no más de 60 minutos seguidos, porque por encima de esos números la cantidad de defectos encontrados por línea cae. Son cifras de un estudio de una empresa que vende una herramienta de revisión, así que tómalas como orden de magnitud y no como ley; la experiencia de casi cualquier equipo dice lo mismo: una pull request de 50 líneas recibe comentarios precisos, y una de 2.000 recibe un «se ve bien».

*Diagrama: **Lo mismo, en una pull request grande y en tres pequeñas.** Arriba, una barra larga: «cancelar citas, pantalla, correo y cambio de nombres: 1.400 líneas», con comentarios genéricos («se ve bien») y una flecha a «se aprueba sin entenderla». Abajo, la misma funcionalidad partida en tres barras cortas una tras otra: «renombrar sin cambiar el comportamiento: 120 líneas», «cancelar citas con sus pruebas: 90 líneas» y «pantalla de cancelar: 180 líneas», cada una con comentarios concretos en líneas concretas. A la derecha, una escala esquemática, sin datos: cuanto más larga la pull request, menos atención recibe cada línea; la guía de SmartBear pone el límite práctico entre 200 y 400 líneas por revisión.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/10-revision-de-codigo.html#10-diagrama-3))

Partir un cambio grande es un oficio en sí mismo. Las formas más comunes:

- **Primero el orden, después el cambio**: una pull request que solo renombra o reorganiza (una refactorización del capítulo 4, sin cambiar comportamiento, con las pruebas iguales) y otra que agrega la funcionalidad. Mezcladas, el revisor no distingue qué cambia el comportamiento y qué no.
- **Por capas o por partes**: la regla de negocio con sus pruebas, después la pantalla, después el correo.
- **Detrás de un interruptor**: la funcionalidad entra apagada en varias pull requests pequeñas y se enciende al final (las *feature flags* están en DevOps).

La pull request #7 de Bruno es un buen ejemplo de tamaño: 29 líneas nuevas, una función y dos pruebas. La pantalla y el correo van en otras.

### Con contexto

Lo segundo que necesita el revisor es entender **por qué** existe el cambio, antes de leer el **cómo**. El código dice lo que hace; no dice qué problema resuelve, qué alternativas se descartaron ni cómo se prueba. Eso va en la descripción. La de Bruno, en `cap10_revision_de_codigo/pr/descripcion.md`, tiene las cuatro partes que casi todas las plantillas piden:

```
# Pull request #7: Permitir cancelar una cita

## Qué cambia
Agrega Agenda.cancelar(id, ahora), que marca la cita como cancelada y devuelve el cargo …

## Por qué
Historia del tablero: «Como paciente quiero cancelar mi cita para liberar la hora si no puedo ir».
Criterios de aceptación de Elena Vidal: …

## Cómo probarlo
python -m pytest cap10_revision_de_codigo/test_agenda.py

## Qué no incluye
La pantalla de cancelar y el correo de aviso van en otras pull requests.
```

Los criterios de aceptación del capítulo 2 son oro en una descripción: el revisor los usa como lista de lo que el código tiene que cumplir. Y el «qué no incluye» evita comentarios inútiles del tipo «¿y la pantalla?».

Por último, el cambio mismo se lee como un **diff** (diferencias): el formato con que Git muestra qué líneas se quitaron y cuáles se agregaron. Cada archivo empieza con `--- a/…` (la versión de antes) y `+++ b/…` (la de después); cada tramo empieza con una línea como `@@ -52,3 +52,19 @@`, que dice que el tramo empieza en la línea 52 y pasa de 3 líneas a 19; y después cada línea lleva un signo: `+` si se agregó, `-` si se quitó y un espacio si es contexto que no cambió. Es lo que ves en la pestaña de archivos de cualquier pull request, y lo que trae el proyecto en `pr/pr-7-cancelar-cita.diff`.

## La lista de chequeo del revisor

Leer un cambio sin un orden lleva a dos errores: perder media hora discutiendo el nombre de una variable y no ver que la función cobra mal. Una **lista de chequeo** (*checklist*) corta, en orden de importancia, hace que lo grave se mire primero. La del proyecto, en `cap10_revision_de_codigo/lista_de_chequeo.md`, tiene siete bloques:

1. **Contexto**: ¿entiendo qué problema resuelve y por qué? ¿El tamaño permite revisarla con atención?
2. **Funciona**: ¿cumple todos los criterios de aceptación? ¿Qué pasa en los bordes (justo en el límite, vacío, cero, la hora exacta)? ¿Qué pasa cuando algo falla: avisa o se calla?
3. **Pruebas**: ¿hay una prueba por criterio y por borde? ¿Fallarían si el código estuviera mal?
4. **Diseño**: ¿sigue las decisiones registradas? ¿Se puede probar sin trucos (el reloj, la red o la base llegan de afuera)? ¿Las reglas de negocio vienen de su fuente o son números mágicos?
5. **Legibilidad**: ¿los nombres explican? ¿Se entiende sin preguntarle al autor?
6. **Seguridad y datos**: ¿expone datos de pacientes en mensajes o registros? ¿Valida lo que llega de afuera?
7. **Cierre**: ¿quedó código de depuración? ¿Hay que actualizar documentación, un ADR o el README?

*Diagrama: **La lista de chequeo como un embudo, de lo que más importa a lo que menos.** Siete franjas apiladas, la más ancha arriba: contexto, funciona, pruebas, diseño, legibilidad, seguridad y datos, cierre. A la izquierda de cada franja, una pregunta de ejemplo de la pull request #7 («¿justo 24 horas antes se cobra?», «¿hay prueba del caso sin cargo?», «¿de dónde sale el 0.5?»). A la derecha, una columna gris separada, «lo hace la máquina antes»: formato e imports (Ruff), las pruebas que existen (pytest), la cobertura (coverage). Una flecha indica que la atención de la persona va de arriba hacia abajo y que lo de la columna gris no se discute en los comentarios.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/10-revision-de-codigo.html#10-diagrama-4))

Fíjate en lo que **no** está en la lista: el formato, el orden de los imports, el largo de las líneas, las comillas simples o dobles. Eso lo decide una herramienta antes de que llegue una persona (Ruff, como en el capítulo 4, o el formateador de cada lenguaje) y la integración continua lo hace cumplir. Discutir formato en una revisión gasta la atención del revisor y la paciencia del autor en lo que una máquina hace sola.

Con la lista en la mano, la pull request #7 se revisa rápido. El **contexto** es claro: la descripción trae la historia y los criterios. En **funciona**, el segundo criterio dice «24 horas o más, sin cargo», y el código compara con `horas > 24`: justo 24 horas antes se cobra. Peor, la cuenta usa `(c.inicio - ahora).seconds`, que en Python no es el total de segundos, sino solo los que sobran después de los días: con tres días y dos horas de anticipación da dos horas, y se cobra. Y el tercer criterio pide avisar si la cita no existe, pero un `except Exception: return 0` se traga el error y devuelve «sin cargo». En **pruebas**, las dos de Bruno prueban un solo caso con cargo; ninguna prueba el caso sin cargo, que es justo donde está el error. En **diseño**, `datetime.now()` dentro de la función obliga a las pruebas a depender del reloj, y el 24 y el 0.5 son reglas de negocio escritas como números sueltos. En **cierre**, quedó un `print`.

> **Laboratorio interactivo: Una pull request para revisar: marca los problemas con la lista de chequeo y compara con la revisión de referencia**
>
> Toca una línea del diff de la pull request #7 y elige qué punto de la lista de chequeo falla y si bloquea o no. Puedes marcar todas las líneas que quieras. Cuando termines, compara con la revisión de Elena Vidal: el laboratorio muestra qué encontraste, qué se te pasó y qué marcaste de más, con la explicación de cada caso. Empieza por los problemas que bloquean.
>
> Las líneas con `+` son las que agrega la pull request; las demás son contexto. El número es la línea del archivo después del cambio.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/10-revision-de-codigo.html#10-lab-1

### Práctica (en la terminal): Aplica la pull request en una copia y revísala con pruebas

Vas a aplicar el diff de Bruno en una copia de la carpeta del capítulo, a ver todo en verde, y a correr las pruebas que pide la revisión. Necesitas el proyecto `citas-ejemplo` con su entorno virtual activado y Git instalado (solo para `git apply`; no hace falta un repositorio). Desde la raíz del proyecto:

```
# Windows (PowerShell)
New-Item -ItemType Directory ..\revision-pr
Copy-Item -Recurse cap10_revision_de_codigo ..\revision-pr\
cd ..\revision-pr
git apply cap10_revision_de_codigo/pr/pr-7-cancelar-cita.diff
python -m pytest cap10_revision_de_codigo/test_agenda.py
python -m ruff check cap10_revision_de_codigo
python -m pytest cap10_revision_de_codigo/rojo_revision.py

# macOS y Linux
mkdir ../revision-pr
cp -r cap10_revision_de_codigo ../revision-pr/
cd ../revision-pr
git apply cap10_revision_de_codigo/pr/pr-7-cancelar-cita.diff
python -m pytest cap10_revision_de_codigo/test_agenda.py
python -m ruff check cap10_revision_de_codigo
python -m pytest cap10_revision_de_codigo/rojo_revision.py
```

1. Antes de correr nada, abre `cap10_revision_de_codigo/agenda.py` en la copia y lee el método `cancelar` (líneas 56 a 70) con la lista de chequeo. Anota lo que encuentres.
2. Corre las pruebas de Bruno y Ruff. Lee lo que dice cada uno.
3. Corre `rojo_revision.py` y lee los cuatro fallos.
4. Compara tus notas con `revision_de_referencia.md`. Al terminar, vuelve a `citas-ejemplo` y borra la copia (`revision-pr`), como indica el `README.md` del capítulo.

**Qué observar:** `git apply` no imprime nada si todo sale bien. Las pruebas de Bruno dan `5 passed` y Ruff marca una sola cosa, `BLE001 Do not catch blind exception`, en la línea 69: con eso, alguien que no revisa aprobaría. Las pruebas de la revisión dan `4 failed`: dos con `assert 12.5 == 0` (se cobra con tres días y con justo 24 horas de anticipación) y dos con `DID NOT RAISE` (cancelar una cita que no existe o cancelarla dos veces no avisa). Ruff vio uno de los cuatro problemas que bloquean; los otros tres los encuentra una persona que lee con la lista y escribe la prueba que falta. La versión corregida está en `agenda_revisada.py`, con esas pruebas en verde.

## Comentar sin herir: qué decir y cómo

Encontrar el problema es la mitad del trabajo de revisar; la otra mitad es decirlo de forma que el autor lo entienda, lo arregle y quiera volver a pedir revisión. Un comentario puede tener toda la razón y aun así hacer daño, y un equipo donde las revisiones duelen termina con pull requests que se esconden, se abren tarde o se aprueban sin leer.

> **Imagínalo así.** Piensa en dos entrenadores que ven el mismo error de un jugador. Uno le grita desde la banda: «¡otra vez, eso está mal!». El otro, en el descanso, le muestra el video: «en esta jugada te quedaste quieto; si te mueves a la izquierda, te queda el pase libre». Los dos vieron lo mismo. Solo el segundo consiguió que la próxima jugada salga mejor.

Cinco hábitos cambian casi todo:

- **Habla del código, no de la persona.** «Aquí `seconds` descarta los días» en lugar de «no sabes usar `timedelta`». La guía de Google lo pide expresamente: el comentario va sobre el código; el desarrollador no está en revisión.
- **Explica por qué.** «Tiene que ser `>=`: el criterio dice 24 horas o más» se discute y se aprende; «cámbialo a `>=`» solo se obedece.
- **Propón, o pregunta.** Una sugerencia concreta («¿y si comparamos con `timedelta(hours=24)`?») ayuda más que señalar el problema y dejar al autor solo. Y cuando no estás seguro, pregunta de verdad: «¿qué pasa si la cita no existe?» a veces descubre algo que tú no sabías.
- **Di qué bloquea y qué no.** El autor necesita saber qué es obligatorio para aprobar y qué es una preferencia. Sin esa marca, todo parece igual de grave, o igual de opcional.
- **Reconoce lo que está bien.** Una descripción clara, una prueba bien pensada. La gente aprende también de lo que hace bien, y un comentario positivo hace que los críticos se lean como lo que son: ayuda.

Para la cuarta regla hay una convención pública que muchos equipos adoptan, **Conventional Comments** (comentarios convencionales): cada comentario empieza con una etiqueta y, si hace falta, una decoración, con la forma `etiqueta (decoración): asunto`. Las etiquetas más usadas son `praise` (algo bueno), `issue` (un problema concreto), `suggestion` (una mejora propuesta), `question` (una duda), `nitpick` (un detalle de gusto), `todo` (un cambio pequeño necesario) y `thought` (una idea que surgió); las decoraciones, `(blocking)`, `(non-blocking)` e `(if-minor)`. La guía de Google usa una versión más corta con los prefijos «Nit:», «Optional:» y «FYI:».

*Diagrama: **El mismo hallazgo, dicho de dos formas.** A la izquierda, en naranja, el comentario que hiere: «¿En serio? `.seconds` está mal, esto ni lo probaste.» Debajo, lo que le falta, tachado en una lista: no dice por qué, no propone nada, no dice si bloquea, habla de la persona. A la derecha, en verde, el mismo hallazgo con sus partes rotuladas: la etiqueta y la decoración, `issue (blocking):`; el asunto, «`.seconds` no es el total de segundos»; el porqué, «descarta los días: con tres días y dos horas da 7.200, y se cobra»; la propuesta, «compara con `timedelta(hours=24)`»; y la prueba que lo muestra, `test_sin_cargo_si_faltan_tres_dias`.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/10-revision-de-codigo.html#10-diagrama-5))

La revisión de referencia del proyecto (`revision_de_referencia.md`) está escrita así. Empieza con un `praise` por la descripción, sigue con cuatro `issue (blocking)` con su porqué y su propuesta, dos `suggestion`, un `todo` por el `print`, un `nitpick (non-blocking)` sobre los nombres `id` y `c`, y termina con un veredicto claro: pedir cambios, y cuáles bloquean.

Del otro lado también hay oficio. Para quien **recibe** la revisión: el comentario es sobre el código, no sobre ti; responde cada uno, aunque sea con «hecho» o con por qué no estás de acuerdo; si una conversación se alarga en el texto, una llamada de diez minutos la resuelve; y agradece lo que encontraron, porque cada error que aparece en la revisión es uno que no apareció con un paciente.

> **Laboratorio interactivo: Reescribe comentarios de revisión: del tono que hiere al que ayuda**
>
> Elige uno de los comentarios duros de una revisión de la reserva de citas y arma su versión útil pieza por pieza: la etiqueta, si bloquea, el asunto, el porqué y la propuesta. El laboratorio muestra cómo queda el comentario y revisa cinco señales: si habla del código o de la persona, si explica, si propone, si dice si bloquea y si el tono suma. Compara al final con la versión de referencia.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/10-revision-de-codigo.html#10-lab-2

## Acuerdos de equipo: definición de terminado, convenciones y documentación

Todo lo anterior funciona mejor si no depende del ánimo de cada revisor. Un equipo deja por escrito unos pocos **acuerdos de trabajo** (*working agreements*) y los revisa de vez en cuando. Tres importan especialmente para la revisión.

**La definición de terminado** (*Definition of Done*). La Guía de Scrum de 2020 la define como la descripción formal del estado del incremento cuando cumple las medidas de calidad que el producto necesita, y agrega que lo que no la cumple no se puede entregar ni mostrar en la revisión del sprint. Es una lista que vale para **todas** las historias, distinta de los criterios de aceptación, que son de cada una. La del equipo de reservas podría ser:

- Cumple los criterios de aceptación de la historia, con una prueba por criterio.
- `python -m pytest` y `python -m ruff check` pasan en la integración continua.
- Una persona distinta del autor revisó y aprobó la pull request.
- Si cambió una decisión de arquitectura, hay un ADR (capítulo 9); si cambió cómo se usa, el README lo dice.
- No hay datos de pacientes reales en el código, en las pruebas ni en los registros.

*Diagrama: **La definición de terminado del equipo, separada en lo que comprueba la máquina y lo que comprueba una persona.** Dos columnas. A la izquierda, «lo comprueba la integración continua en cada pull request», con una casilla marcada por cada punto: las pruebas pasan (pytest), el estilo pasa (Ruff), la cobertura no bajó (coverage). A la derecha, «lo comprueba una persona en la revisión»: cumple los criterios de aceptación, una prueba por criterio y por borde, hay ADR si cambió la arquitectura, el README está al día, no hay datos reales de pacientes. Abajo, el acuerdo de tiempos: la primera respuesta a una pull request, en menos de un día hábil; una aprobación como mínimo; fusiona el autor.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/10-revision-de-codigo.html#10-diagrama-6))

**Las convenciones**. Qué estilo de código se sigue (en Python, PEP 8, aplicado por Ruff con la configuración del `pyproject.toml`, como en el capítulo 4), cómo se nombran las ramas, cómo se escriben los mensajes de *commit*, dónde van las pruebas. La regla de oro: toda convención que una herramienta pueda comprobar, la comprueba la herramienta. Las demás se escriben en un archivo del repositorio (muchos equipos usan `CONTRIBUTING.md`) para que nadie tenga que adivinarlas.

**La documentación y los tiempos**. Qué se documenta y dónde (el README para usar el proyecto, los ADR para las decisiones, los comentarios del código solo para el porqué) y cuánto se espera una revisión. La guía de Google pone como máximo **un día hábil** para la primera respuesta, porque una revisión lenta frena a todo el equipo y empuja a mandar cambios más grandes, para «esperar una sola vez». También se acuerda cuántas aprobaciones hacen falta y quién fusiona. Las plataformas permiten hacer cumplir parte de esto: GitHub, por ejemplo, tiene un archivo `CODEOWNERS` que pide automáticamente la revisión de los responsables de cada carpeta.

### Práctica (en el navegador): Mira cómo se revisa en un proyecto grande

Vas a leer revisiones reales en un proyecto de código abierto que revisa todo cambio en público, sin necesidad de cuenta. Abre la [lista de pull requests ya fusionadas de CPython](https://github.com/python/cpython/pulls?q=is%3Apr+is%3Amerged), el intérprete de Python.

1. Elige una pull request con varios comentarios (el número aparece con un globo de diálogo a la derecha de cada una).
2. Lee la descripción en la pestaña **Conversation**: ¿dice qué cambia, por qué y cómo se probó? ¿Enlaza un *issue*?
3. Abre la pestaña **Files changed** y mira el diff: busca las líneas con `+` y `-` y algún comentario en una línea concreta.
4. Lee los comentarios de los revisores y clasifícalos con las etiquetas de Conventional Comments, aunque no las usen.

**Qué observar:** el tamaño (en la parte de arriba aparece cuántas líneas se agregaron y quitaron) y cómo se relaciona con la cantidad de comentarios concretos. Busca las marcas de las herramientas automáticas (las comprobaciones con un visto o una cruz al final de la conversación), que corren antes de que una persona apruebe. Fíjate en el tono: es común ver preguntas en lugar de órdenes, agradecimientos y sugerencias con código propuesto. Lo que encuentres depende de la pull request que elijas.

> **Un caso real.** Google publicó en 2019 su guía interna de revisión de código como un sitio abierto, «Google Engineering Practices Documentation», con dos partes: una para quien revisa y otra para quien manda el cambio. Allí están varias de las ideas de este capítulo con sus propias palabras: aprobar cuando el cambio mejora claramente la salud del código, aunque no sea perfecto; preferir cambios pequeños; responder en menos de un día hábil; comentar sobre el código y no sobre la persona, explicar el porqué y marcar lo menor con «Nit:». La guía aclara que es una guía y no una ley, y que cada equipo la adapta. Que una empresa con decenas de miles de ingenieros llegue a reglas tan parecidas a las de un equipo pequeño como el de Clínica Ejemplo dice algo: la revisión de código es, sobre todo, una forma de trabajar juntos.

## Git, ramas y Conventional Commits a fondo están en DevOps

Este capítulo usó lo mínimo de Git: una rama con los cambios, un diff para leerlos y `git apply` para aplicarlos en una copia. Lo demás tiene su propio curso. En [DevOps](https://aaramirez.github.io/devops/temario.html) están Git por dentro (*commits*, ramas, fusiones y rebases), las estrategias de ramas (como el desarrollo basado en el tronco), la integración continua que corre las pruebas y Ruff en cada pull request, la protección de la rama principal y **Conventional Commits**, la convención de mensajes de *commit* con un tipo y un asunto, por ejemplo `feat(citas): permitir cancelar una cita` o `fix(citas): no cobrar con 24 horas o más`, que permite generar listas de cambios y versiones de forma automática. Para revisar alcanza con saber leer un diff y aplicar uno en una copia, que es lo que hiciste aquí.

## Lo que te llevas

**Revisar el código, no a la persona.** La revisión de código sirve para encontrar los errores que las pruebas no ven, para que el conocimiento no quede en una sola cabeza y para que los acuerdos del equipo se cumplan. Funciona cuando la pull request es pequeña y trae su contexto (qué cambia, por qué, cómo probarlo y qué no incluye), cuando el revisor sigue una lista de chequeo que mira primero lo grave (si funciona en los bordes, si las pruebas fallarían, si el diseño se puede probar) y deja el formato a las herramientas, y cuando los comentarios hablan del código, explican el porqué, proponen y dicen qué bloquea. Todo eso se sostiene con acuerdos escritos: una definición de terminado, convenciones que comprueba una máquina y tiempos de respuesta. La pull request de Bruno pasó sus pruebas y casi pasó Ruff; la encontró una persona con una lista y una prueba más. En el capítulo siguiente, el código ya no lo escribe solo una persona: un asistente de IA lo genera, y la revisión se vuelve todavía más importante.

## Pruébate

### Pruébate

- **¿Qué encontró el estudio de Bacchelli y Bird (2013) sobre lo que se espera de una revisión y lo que de verdad da?**
  Respuesta: Que encontrar defectos es la principal motivación, pero los comentarios sobre defectos fueron una parte pequeña; la revisión dio además transferencia de conocimiento, conciencia del equipo sobre los cambios y mejores soluciones. Lo más difícil fue entender el cambio.
- **¿Por qué conviene una pull request de 90 líneas y no una de 1.400 con lo mismo?**
  Respuesta: Porque la atención del revisor cae con el tamaño: en una pequeña cada línea se lee de verdad y los comentarios son concretos; en una grande se aprueba sin entenderla. La guía de SmartBear pone el límite práctico entre 200 y 400 líneas por revisión.
- **¿Qué cuatro partes debe tener la descripción de una pull request?**
  Respuesta: Qué cambia, por qué (la historia y sus criterios de aceptación), cómo probarlo y qué no incluye.
- **¿Por qué `(c.inicio - ahora).seconds` cobra a quien cancela con tres días de anticipación?**
  Respuesta: Porque `timedelta.seconds` solo guarda los segundos que sobran después de los días completos. Con tres días y dos horas da 7.200 segundos, dos horas, y el código cree que falta poco. Hacía falta `total_seconds()` o comparar con `timedelta(hours=24)`.
- **¿Qué cosas no se discuten en una revisión y por qué?**
  Respuesta: El formato, el orden de los imports, el largo de las líneas y lo demás que una herramienta como Ruff comprueba sola. Discutirlo gasta la atención en lo que una máquina hace mejor.
- **¿Qué diferencia hay entre la definición de terminado y los criterios de aceptación?**
  Respuesta: Los criterios de aceptación son de cada historia; la definición de terminado es una lista que vale para todas (pruebas en verde, revisión aprobada, documentación al día) y lo que no la cumple no se entrega.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las pull requests apiladas (*stacked pull requests* o *stacked diffs*) y qué problema resuelven cuando un cambio grande depende de otro?
   Pista: busca «stacked diffs» y «stacked pull requests».
2. ¿Qué es la programación en pareja (*pair programming*) y en qué casos reemplaza a la revisión después del cambio?
   Pista: busca «pair programming code review Extreme Programming».
3. ¿Qué dice la «ley de Linus» de Eric Raymond sobre los errores y los ojos que miran el código, y qué críticas recibió?
   Pista: busca «Linus's law given enough eyeballs».
4. ¿Qué es el desarrollo basado en el tronco (*trunk-based development*) y cómo cambia el tamaño de las pull requests?
   Pista: busca «trunk-based development short-lived branches».
5. ¿Qué es una revisión de seguridad del código y qué herramientas automáticas (análisis estático) la apoyan?
   Pista: busca «SAST static application security testing» y «secure code review checklist».

## Para saber más

### Para saber más

- [Google Engineering Practices: Code Review](https://google.github.io/eng-practices/review/) · la guía pública de revisión de Google, para revisores y para autores, en inglés
- [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html) · el principio de aprobar lo que mejora la salud del código, en inglés
- [Conventional Comments](https://conventionalcomments.org/) · las etiquetas y decoraciones para comentarios de revisión, en inglés
- [Best Practices for Peer Code Review](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/) · los números del estudio con un equipo de Cisco, en inglés
- [Acerca de las revisiones de solicitudes de incorporación de cambios](https://docs.github.com/es/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews) · cómo se comenta, aprueba y piden cambios en GitHub, en español
- [git apply](https://git-scm.com/docs/git-apply) · la documentación del comando que aplica un diff, en inglés
