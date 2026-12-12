---
titulo: "El ciclo de vida de una aplicación"
curso: "Ingeniería de software"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/desarrollo-de-aplicaciones/01-ciclo-de-vida.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El ciclo de vida de una aplicación

*Un programa que funciona en tu computador está a mitad de camino. Antes hubo que decidir qué construir, y después hay que probarlo, instalarlo, cuidarlo y cambiarlo durante años. Este capítulo recorre ese camino completo con la petición que acompaña todo el curso, «queremos que los pacientes reserven citas en línea», y muestra quién interviene en cada etapa, en qué ambientes vive el programa y por qué la mayor parte del costo llega después de la primera entrega.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/desarrollo-de-aplicaciones/01-ciclo-de-vida.html.

## Qué es la ingeniería de software y por qué no basta con programar

Joaquín Ferrer administra **Clínica Ejemplo**, un centro de salud pequeño con tres consultorios. Cada mañana la línea telefónica se satura: los pacientes llaman para pedir hora, muchos cuelgan después de esperar y la recepción pasa el día anotando citas en una planilla. Un lunes, Joaquín reúne al equipo y lo dice en una frase: «queremos que los pacientes reserven citas en línea». Esa frase es el punto de partida de todo el curso. En cada capítulo la vas a ver transformarse: en historias de usuario, en un tablero de trabajo, en código limpio, en pruebas, en decisiones de arquitectura, en una revisión entre colegas y, al final, en código escrito con ayuda de un agente de IA.

Si sabes programar, quizá pienses que esto se resuelve en un fin de semana: un formulario, una tabla de horarios y listo. Para una persona que reserva sola, en su computador, puede ser. Pero Joaquín no pidió un programa para él. Pidió algo que van a usar cientos de pacientes desde sus celulares, que tiene que respetar las reglas de la clínica, que no puede perder una cita, que guarda datos de salud y que va a seguir funcionando, y cambiando, durante años. Lo que hay entre «un programa que funciona» y «un sistema que una clínica puede usar» es el tema de este curso.

> **Imagínalo así.** Cocinar para tu familia y llevar la cocina de un restaurante usan las mismas técnicas: cortar, saltear, sazonar. Pero el restaurante agrega un oficio entero alrededor de la receta: decidir el menú con el dueño, comprar a proveedores, cumplir normas de higiene, repartir turnos, lograr que el plato salga igual el martes que el sábado, aunque lo prepare otra persona, y cambiar la carta sin cerrar el local. Programar es saber cocinar. La ingeniería de software es saber llevar la cocina.

La **ingeniería de software** (*software engineering*) es la disciplina que se ocupa de ese oficio. La definición clásica, la del glosario del IEEE de 1990, habla de aplicar un enfoque sistemático, disciplinado y medible al desarrollo, la operación y el mantenimiento del software. Fíjate en las tres palabras del final: desarrollar es solo una de ellas. El nombre se volvió popular en octubre de 1968, cuando la OTAN reunió en Garmisch, Alemania, a programadores y científicos de varios países para discutir lo que llamaban la **crisis del software** (*software crisis*): proyectos que se atrasaban años, costaban varias veces lo previsto y entregaban sistemas que no hacían lo que se esperaba. Los organizadores eligieron la palabra «ingeniería» a propósito, como provocación: querían que construir software se pareciera más a construir puentes, con métodos, mediciones y responsabilidad.

Una forma moderna de decirlo viene del libro *Software Engineering at Google* (2020), de Titus Winters, Tom Manshreck y Hyrum Wright: la ingeniería de software es programación integrada en el tiempo. Un programa que corres una vez y tiras no necesita ingeniería. Uno que va a vivir cinco o diez años, que van a tocar decenas de personas y que tiene que adaptarse a cambios que nadie imagina hoy, sí. Cuanto más larga es la vida esperada del código, más importa todo lo que no es escribirlo.

Fred Brooks puso números a esa diferencia en *The Mythical Man-Month* (1975), uno de los libros más leídos del oficio. Distinguió cuatro cosas que se suelen llamar igual. Un **programa** que funciona para quien lo escribió. Un **producto de programación**, que otra persona puede usar, instalar y mantener: tiene que estar probado en casos raros, documentado y escrito para que lo entienda alguien más, y según Brooks cuesta al menos tres veces más. Un **sistema de programación**, un componente que encaja con otros a través de interfaces precisas, que también cuesta unas tres veces más. Y el **producto de sistema de programación**, que es las dos cosas a la vez: unas nueve veces el programa original. La reserva de citas de la clínica es de esta última clase. Los factores de Brooks son estimaciones de su experiencia en IBM, no una ley medida; lo que sigue vigente es la forma del argumento.

*Diagrama: **Del programa al producto, según Brooks.** Una cuadrícula de dos por dos. Abajo a la izquierda, el programa que funciona para quien lo escribió (×1). Hacia la derecha, el producto de programación: probado, documentado y mantenible por otros (×3). Hacia arriba, el sistema de programación: encaja con otros componentes a través de interfaces (×3). Arriba a la derecha, las dos cosas juntas, el producto de sistema de programación (×9), que es donde está la reserva de citas de Clínica Ejemplo. Las flechas dicen qué se agrega en cada salto. Los factores son las estimaciones que Brooks publicó en 1975, no mediciones.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/01-ciclo-de-vida.html#01-diagrama-1))

## Las etapas: idea, análisis, diseño, construcción, pruebas, despliegue y operación

Todo software que se usa de verdad pasa por las mismas preguntas, en un orden que tiene sentido: ¿vale la pena?, ¿qué hay que construir exactamente?, ¿cómo lo vamos a construir?, ¿lo escribimos bien?, ¿hace lo que se pidió?, ¿cómo llega a los usuarios?, ¿funciona con usuarios de verdad? A esa secuencia se le llama **ciclo de vida del desarrollo de software** (*software development life cycle*, SDLC), y cada pregunta es una **etapa**. Los nombres cambian de un libro a otro; las preguntas no.

*Diagrama: **El ciclo de vida como un ciclo.** Siete etapas dispuestas en un anillo, en el sentido de las agujas del reloj: ① idea, ② análisis, ③ diseño, ④ construcción, ⑤ pruebas, ⑥ despliegue y ⑦ operación. Junto a cada una, la pregunta que responde y lo que entrega a la siguiente (la petición, las historias, las decisiones de diseño, el código, la versión aprobada, la versión instalada y los datos de uso). De la operación sale una flecha de vuelta a la idea: lo que se aprende con usuarios reales genera las peticiones siguientes. En el centro, la frase que resume el capítulo: el software no se entrega una vez, se cuida mientras se usa.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/01-ciclo-de-vida.html#01-diagrama-2))

Así se ve cada etapa con la petición de Joaquín:

1. **Idea.** Joaquín explica el problema (la línea saturada, los pacientes que cuelgan) y Lucía Paredes, la dueña de producto del proyecto, ayuda a decidir si vale la pena y qué significa que salga bien: menos llamadas para reservar y menos horarios vacíos en la agenda.
2. **Análisis** (*requirements analysis*). Lucía y Elena Vidal, la analista de calidad, conversan con Joaquín y con la recepción para convertir la frase en requisitos precisos: qué servicios se reservan, con cuánta anticipación, qué pasa con el almuerzo, quién puede cancelar. El resultado son **historias de usuario** con **criterios de aceptación**, el tema del capítulo 2.
3. **Diseño** (*design*). Bruno Salas, el desarrollador, decide cómo se construye: qué piezas tiene el sistema, dónde se guardan las citas, cómo se envían los correos. Algunas de esas decisiones son difíciles de cambiar después, y por eso se escriben (capítulo 9).
4. **Construcción** (*implementation*). Bruno escribe el código, con sus pruebas, en pasos pequeños que otra persona revisa (capítulos 4 a 8 y 10).
5. **Pruebas** (*testing*). Elena comprueba que la versión hace lo que dicen los criterios de aceptación, incluidos los casos raros, como una consulta de 30 minutos que empieza a las 11:45 y chocaría con el almuerzo.
6. **Despliegue** (*deployment*). La versión aprobada se instala en los servidores donde la usarán los pacientes, sin perder las citas que ya existen.
7. **Operación** (*operations*). El sistema funciona con pacientes de verdad. Alguien vigila que esté disponible, responde cuando algo falla y mira cómo se usa. De ahí salen errores que corregir e ideas nuevas: Joaquín pide un recordatorio el día antes, y el ciclo vuelve a empezar.

Un error frecuente es leer esta lista como un calendario: primero tres meses de análisis, después tres de diseño, y así. Ese modo de trabajar existe y se llama **cascada** (*waterfall*); el capítulo 3 cuenta cuándo funciona y por qué casi siempre se trabaja de otra manera. En un equipo ágil las siete etapas ocurren igual, pero en vueltas cortas: una historia pequeña puede pasar de la idea a producción en una semana, o en un día. Lo que no desaparece nunca es ninguna de las preguntas. Un equipo que «se salta» el análisis no deja de analizar: analiza tarde, cuando el código ya está escrito y el paciente ya encontró el problema.

> **Laboratorio interactivo: El viaje de un requisito: sigue la reserva de citas etapa por etapa hasta producción y mira quién interviene en cada una**
>
> Avanza por las siete etapas con los botones o tocando cada una. En cada paso mira qué forma tiene la petición (una frase, una historia, un fragmento de código, una versión instalada) y qué roles del equipo se encienden. Después elige una etapa que el equipo se salta y vuelve a recorrer el viaje: al llegar a la operación verás qué le pasó a la clínica.
>
> Simplificado: en un equipo ágil este viaje se repite por cada historia, en días y no en meses. Los roles son los de la figura «Quién interviene en cada etapa».
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/01-ciclo-de-vida.html#01-lab-1

### Práctica (en la terminal): Descarga el proyecto del curso y recorre el viaje desde la terminal

Vas a bajar `citas-ejemplo`, el proyecto que acompaña todo el curso, crear un entorno virtual de Python, instalar sus tres paquetes de versión fija (`pytest`, `coverage` y `ruff`) y correr el primer programa. Necesitas Python 3.11 o más nuevo (mira tu versión con `python --version`, o `python3 --version` en macOS y Linux).

```
# Windows (PowerShell)
cd $HOME
curl.exe -L -o citas-ejemplo.zip https://aaramirez.github.io/desarrollo-de-aplicaciones/citas-ejemplo.zip
Expand-Archive citas-ejemplo.zip -DestinationPath .
cd citas-ejemplo
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m cap01_ciclo_de_vida.viaje
python -m pytest cap01_ciclo_de_vida

# macOS y Linux
cd ~
curl -L -o citas-ejemplo.zip https://aaramirez.github.io/desarrollo-de-aplicaciones/citas-ejemplo.zip
unzip citas-ejemplo.zip
cd citas-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m cap01_ciclo_de_vida.viaje
python -m pytest cap01_ciclo_de_vida
```

1. Lee la salida de `viaje`: las siete etapas, quién interviene en cada una y qué produce.
2. Abre `datos/clinica.json` en tu editor y compáralo con la segunda línea que imprimió el programa.
3. Corre `python -m cap01_ciclo_de_vida.viaje --etapa 5` y fíjate en quién aparece.
4. Mira el resultado de `pytest`.

**Qué observar:** el programa no inventa la clínica: lee los tres consultorios, el horario y los servicios de `clinica.json`, el mismo archivo que usarán todos los capítulos. En la etapa 5, «Pruebas», aparecen Elena (calidad) y Lucía (producto), y no Bruno: quien escribe el código no es quien decide si está terminado. `pytest` termina con `10 passed`. Si PowerShell no te deja activar el entorno porque «la ejecución de scripts está deshabilitada», ejecuta una vez `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` y vuelve a intentarlo; si la terminal muestra mal las tildes, usa Windows Terminal o ejecuta `chcp 65001`.

## Los roles de un equipo: producto, desarrollo, calidad, operación y negocio

En el laboratorio viste que cada etapa enciende a personas distintas. No es casualidad: cada etapa pide un punto de vista, y un equipo sano se organiza para que ninguno falte. Más que de cargos, conviene hablar de **roles** (*roles*): sombreros que alguien se pone. En un equipo grande cada rol es una persona o un equipo entero; en uno pequeño, una misma persona lleva dos o tres sombreros. Lo importante es que alguien se pregunte lo que cada rol se pregunta.

- **Negocio** (*business*, también *stakeholders*, las partes interesadas). Quien tiene el problema y paga la solución. En el curso es Joaquín Ferrer. Responde a «¿para qué?»: qué gana la clínica, cuánto vale, qué reglas no se pueden romper.
- **Producto** (*product*). Traduce el problema del negocio en trabajo para el equipo y decide qué va primero. En el curso, Lucía Paredes, la **dueña de producto** (*product owner*). Responde a «¿qué, y en qué orden?».
- **Desarrollo** (*development*). Diseña y escribe el software, con sus pruebas automáticas. En el curso, Bruno Salas. Responde a «¿cómo?».
- **Calidad** (*quality assurance*, QA). Define cómo se sabe que algo está bien y lo comprueba, empezando por los criterios de aceptación. En el curso, Elena Vidal. Responde a «¿cómo sabemos que funciona, y qué puede salir mal?».
- **Operación** (*operations*). Instala, vigila y mantiene funcionando el sistema en producción, y responde cuando algo se cae. En el curso es un rol sin nombre propio, que en una clínica pequeña podría estar a cargo del mismo Bruno o de un proveedor de alojamiento. Responde a «¿sigue funcionando a las tres de la mañana?».

A ese grupo se suman los **usuarios** (*users*): los pacientes y la recepción de la clínica. No son parte del equipo, pero sin ellos no hay a quién preguntarle si el sistema sirve.

*Diagrama: **Quién interviene en cada etapa.** Una tabla con los cinco roles en las filas (negocio, producto, desarrollo, calidad y operación) y las siete etapas en las columnas. Un círculo lleno marca quién lleva la etapa; uno vacío, quién participa. Negocio y producto se concentran al principio y al final (idea, análisis y operación); desarrollo, en el medio (diseño, construcción y despliegue); calidad aparece temprano, en el análisis, y no solo en las pruebas; operación entra en el diseño y es dueña del despliegue y la operación. Ninguna columna queda con un solo rol.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/01-ciclo-de-vida.html#01-diagrama-3))

La tabla muestra dos ideas que vale la pena subrayar. La primera: calidad entra en el análisis, no al final. Si Elena recién ve la reserva cuando ya está construida, solo puede encontrar errores; si participa al escribir los criterios de aceptación, los evita. La segunda: desarrollo y operación se tocan en el diseño y en el despliegue. Durante décadas fueron dos departamentos que se pasaban el problema por encima de una pared («en mi máquina funciona»); el movimiento **DevOps** nació para juntarlos, y es el tema del curso de [DevOps](https://aaramirez.github.io/devops/temario.html).

## Ambientes: desarrollo, pruebas, preproducción y producción

El mismo programa vive en varios lugares a la vez, y cada lugar tiene un propósito. A esos lugares se les llama **ambientes** (*environments*, también entornos).

> **Imagínalo así.** Una obra de teatro no se estrena el día que se escribe. Los actores ensayan en una sala cualquiera, con ropa de calle y parando cada dos minutos (desarrollo). Después ensayan escenas completas para que el director las revise (pruebas). Antes del estreno hay un ensayo general en el teatro de verdad, con vestuario, luces y sonido, pero sin público (preproducción). Y por fin la función, con público que pagó la entrada, donde un error ya no se repite: se nota (producción).

- **Desarrollo** (*development*). El computador de Bruno. Allí escribe y prueba el código con datos inventados, puede romper cosas sin consecuencias y ve todo el detalle de lo que pasa.
- **Pruebas** (*testing*, también QA). Un servidor compartido donde Elena prueba cada versión con datos inventados que son los mismos en cada corrida, para que un resultado se pueda repetir. Los correos no les llegan a pacientes: van a un buzón de pruebas.
- **Preproducción** (*staging*, también *pre-production*). Una copia lo más fiel posible de producción: mismo tipo de servidor, misma configuración, a veces una copia de los datos reales con los datos personales borrados o cambiados. Allí Lucía y Joaquín aprueban la versión antes de que llegue a los pacientes, y allí se ensaya el despliegue.
- **Producción** (*production*). El sistema que usan los pacientes. Los datos son reales, los correos llegan y un error afecta a personas.

La regla que ordena todo esto es simple: **el código es el mismo en los cuatro ambientes; lo que cambia es la configuración**. Si Bruno tuviera que editar el programa para pasarlo de pruebas a producción, lo que Elena aprobó ya no sería lo que se instala. Por eso la base de datos, la dirección del servidor de correo o el nivel de detalle de los registros se leen de afuera, casi siempre de **variables de entorno** (*environment variables*), valores que el sistema operativo le pasa al programa al arrancar. La idea se hizo popular con *The Twelve-Factor App*, un manifiesto de 2011 escrito por ingenieros de la plataforma Heroku, que la pone como su tercer factor: guardar la configuración en el entorno.

*Diagrama: **Una versión de la reserva de citas, de ambiente en ambiente.** Cuatro columnas de izquierda a derecha: desarrollo, pruebas, preproducción y producción. Arriba, la misma caja, «versión 1.4», viaja de una columna a la siguiente sin cambiar. Debajo de cada columna, lo que sí cambia: quién lo usa (Bruno; Elena; Lucía y Joaquín; los pacientes), qué datos tiene (inventados; inventados y repetibles; copia sin datos personales; reales), qué pasa con los correos (se imprimen; buzón de pruebas; buzón de pruebas; llegan a los pacientes) y qué decide el paso siguiente (pruebas automáticas en verde; criterios de aceptación cumplidos; aprobación de producto). Una franja abajo marca de claro a oscuro cuánto cuesta un error en cada ambiente.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/01-ciclo-de-vida.html#01-diagrama-4))

Los ambientes también explican una de las frases más repetidas del oficio: «en mi máquina funciona». Casi siempre significa que algo difiere entre ambientes sin que nadie lo sepa: otra versión de Python, un archivo que solo existe en el computador de Bruno, una variable de entorno que nadie configuró en el servidor. Cuanto más se parezcan los ambientes entre sí, y cuanto más automático sea el paso de uno a otro, menos sorpresas hay. Automatizar ese paso es la **entrega continua** (*continuous delivery*), y también es tema de [DevOps](https://aaramirez.github.io/devops/temario.html).

### Práctica (en la terminal): Corre el mismo programa en los cuatro ambientes

Vas a correr `ambientes.py`, que muestra la configuración de cada ambiente, cambiando solo una variable de entorno. Usa la misma terminal de la práctica anterior, con el entorno virtual activado y dentro de `citas-ejemplo`.

```
# Windows (PowerShell)
python -m cap01_ciclo_de_vida.ambientes
$env:CITAS_AMBIENTE="pruebas"
python -m cap01_ciclo_de_vida.ambientes
$env:CITAS_AMBIENTE="produccion"
python -m cap01_ciclo_de_vida.ambientes
$env:CITAS_AMBIENTE="staging"
python -m cap01_ciclo_de_vida.ambientes
Remove-Item Env:CITAS_AMBIENTE

# macOS y Linux
python -m cap01_ciclo_de_vida.ambientes
export CITAS_AMBIENTE=pruebas
python -m cap01_ciclo_de_vida.ambientes
export CITAS_AMBIENTE=produccion
python -m cap01_ciclo_de_vida.ambientes
export CITAS_AMBIENTE=staging
python -m cap01_ciclo_de_vida.ambientes
unset CITAS_AMBIENTE
```

1. Compara las salidas de `desarrollo` (la primera, sin variable), `pruebas` y `produccion`, línea por línea.
2. Fíjate en qué pasa con el nombre `staging`.
3. Abre `cap01_ciclo_de_vida/ambientes.py` y busca dónde se lee la variable.

**Qué observar:** el comando es idéntico las cuatro veces; solo cambió la variable. En desarrollo los correos «se imprimen en la terminal» y en producción «se envían a los pacientes», y solo producción tiene datos reales. Con `staging`, un nombre que este proyecto no usa, el programa no adivina: responde `Error: ambiente desconocido: 'staging'` con la lista de los válidos y sale con código 2. Es mejor que el programa se niegue a arrancar a que arranque en producción creyendo que está en pruebas. En el código, toda la diferencia entre ambientes está en una línea: `entorno.get("CITAS_AMBIENTE", "desarrollo")`.

## El mantenimiento: donde se va la mayor parte del costo

La primera versión de la reserva de citas sale a producción un martes. Joaquín está contento, los pacientes reservan desde el celular y la línea telefónica respira. Para muchos programadores principiantes, ahí termina el proyecto. Para la clínica, ahí empieza la parte más larga: el **mantenimiento** (*software maintenance*), todo lo que se le hace al software después de entregarlo.

La norma internacional ISO/IEC 14764 lo divide en cuatro tipos, a partir de una clasificación que Bennet Lientz y Burton Swanson propusieron en 1980 después de estudiar cientos de organizaciones:

- **Correctivo** (*corrective*): arreglar algo que no hace lo que se pidió. Un paciente logró reservar dos citas el mismo día.
- **Adaptativo** (*adaptive*): ajustar el sistema a un entorno que cambió. El país cambió su horario oficial, o el navegador más usado dejó de aceptar algo que el formulario usaba.
- **Perfectivo** (*perfective*): agregar o mejorar lo que los usuarios piden. El recordatorio del día antes.
- **Preventivo** (*preventive*): evitar un problema que todavía no ocurrió. Partir una función enorme antes de que alguien la rompa, o actualizar Python antes de que la versión vieja deje de recibir parches de seguridad.

*Diagrama: **Los cuatro tipos de mantenimiento y el costo de toda la vida de un sistema.** Arriba, una barra horizontal que representa el costo total de la reserva de citas a lo largo de los años: un tramo corto para el desarrollo de la primera versión y un tramo mucho más largo para el mantenimiento, con una nota que dice que las estimaciones publicadas suelen ir del 40 al 80 %. Abajo, el tramo de mantenimiento abierto en cuatro cajas, una por tipo, cada una con su ejemplo de la clínica: correctivo (dos citas el mismo día), adaptativo (cambio del horario oficial), perfectivo (recordatorio del día antes) y preventivo (partir una función de 300 líneas). Tres de las cuatro cajas no corrigen ningún error.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/01-ciclo-de-vida.html#01-diagrama-5))

¿Cuánto pesa el mantenimiento en el costo total? La respuesta honesta es «la mayor parte, pero la cifra exacta depende de cómo se cuente». Robert L. Glass, en *Facts and Fallacies of Software Engineering* (2002), resume la literatura así: entre el 40 % y el 80 % del costo de un sistema se va en mantenimiento, y alrededor del 60 % de ese mantenimiento son mejoras, no correcciones. Otras fuentes dan cifras más altas o más bajas, porque cambian lo que llaman «mantenimiento» y el tipo de sistema medido. Lo que coincide en todas es la forma: un sistema exitoso se usa durante años, y durante esos años no deja de cambiar. Meir Lehman lo formuló en los años setenta como la primera de sus leyes de la evolución del software: un programa que se usa en el mundo real tiene que cambiar continuamente, o se vuelve cada vez menos útil.

Esta es la razón de fondo de casi todo lo que viene en el curso. Los nombres claros, las funciones pequeñas, los patrones, las pruebas automáticas y las decisiones escritas no hacen más rápida la primera versión; a veces la hacen un poco más lenta. Lo que hacen es abaratar las cien versiones siguientes, que son las que pagan la mayor parte de la cuenta.

Hay otra idea famosa que suele acompañar a esta, y conviene contarla con cuidado: **un error cuesta más cuanto más tarde se descubre**. Barry Boehm la popularizó en *Software Engineering Economics* (1981) con datos de grandes proyectos de su época, en los que un error de requisitos encontrado en operación costaba decenas o hasta cien veces más que si se hubiera encontrado en el análisis. La cifra se repitió durante décadas, muchas veces sin la fuente. Laurent Bossavit, en *The Leprechauns of Software Engineering*, rastreó las versiones que circulan y mostró que muchas citan gráficos que nadie puede reconstruir. Y en 2017, Tim Menzies y sus colegas revisaron 171 proyectos de 2006 a 2014 y no encontraron ese efecto: en esos proyectos, arreglar un problema más tarde no costaba sistemáticamente más; con una salvedad importante, porque todos usaban un mismo método de trabajo muy disciplinado. La lectura sensata es esta: la multiplicación por cien no es una ley; lo que sí es cierto en cualquier proyecto es que un error descubierto tarde obliga a rehacer más cosas (la historia, el diseño, el código, las pruebas, la versión instalada) y puede haber afectado ya a personas.

> **Laboratorio interactivo: El costo de un error según la etapa en que se descubre**
>
> Elige qué clase de error se cometió (un requisito mal entendido, una decisión de diseño o una línea de código) y en qué etapa se descubre. Las barras muestran las horas simuladas para arreglarlo en cada etapa y la lista dice qué hay que rehacer. Cambia el modelo entre el que crece con cada etapa, como en los datos de Boehm, y el plano, como en el estudio de 2017, y mira qué cambia y qué no.
>

>
> Simulación con números ilustrativos: 2 horas si el error se arregla en la misma etapa en que se cometió, multiplicadas por el factor en cada etapa que pasa. No son datos de ningún proyecto. Lo que no depende del modelo es la lista de cosas que hay que rehacer.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/01-ciclo-de-vida.html#01-lab-2

### Práctica (en la terminal): Clasifica los cambios del primer año

Vas a clasificar ocho cambios que la reserva de citas recibió en su primer año en producción (inventados para el curso) y a compararlos con la clasificación de referencia. Usa la terminal de las prácticas anteriores.

```
python -m cap01_ciclo_de_vida.mantenimiento
python -m cap01_ciclo_de_vida.mantenimiento --respuestas
```

1. Corre el primer comando y anota en un papel, para cada cambio, si es correctivo, adaptativo, perfectivo o preventivo.
2. Corre el segundo y compara.
3. Cuenta cuántos de los ocho cambios corrigen un error.

**Qué observar:** solo dos de los ocho son correctivos; el programa termina con `Cambios que no corrigen un error: 6 de 8`. La mayor parte del mantenimiento no es arreglar errores sino adaptar y mejorar un sistema que se usa. Los dos más fáciles de confundir son el 4 (el país cambió su horario oficial), que parece un error pero es adaptativo porque el programa hacía lo que se pidió en un mundo que cambió, y el 5 (partir una función de 300 líneas), que es preventivo porque nada estaba fallando todavía.

## La reserva de citas: la petición que recorre el curso

Ahora que conoces el ciclo completo, vale la pena fijar el ejemplo que vas a ver en cada capítulo, con todos sus datos.

**Clínica Ejemplo** (ficticia) es un centro de salud pequeño con tres consultorios: Consultorio 1, Consultorio 2 y Consultorio 3. Atiende de lunes a viernes, de 08:00 a 17:00, con almuerzo de 12:00 a 13:00. Ofrece tres servicios: **Consulta general** (30 minutos, 25 USD), **Control** (15 minutos, 15 USD) y **Vacunación** (15 minutos, 10 USD). Sus reglas: se reserva con al menos 2 horas de anticipación, se cancela sin cargo hasta 24 horas antes, y cada paciente tiene como máximo una cita por día. Los pacientes no tienen nombre en el curso: aparecen con un identificador, como P-0042.

El equipo son cuatro personas, y cada una conserva su papel en todo el curso:

- **Joaquín Ferrer**, administrador de la clínica, es quien hace la petición.
- **Lucía Paredes**, dueña de producto del proyecto de reservas, decide qué se construye y en qué orden.
- **Bruno Salas**, desarrollador, escribe el código y abre las *pull requests* (las propuestas de cambio que otra persona revisa antes de aceptarlas).
- **Elena Vidal**, analista de calidad, escribe los criterios de aceptación y revisa las pruebas.

*Diagrama: **La petición a lo largo del curso.** Una línea vertical con once estaciones, una por capítulo; a la izquierda, las cuatro partes del curso que las agrupan. Junto a cada estación, la forma que toma la reserva de citas: la frase de Joaquín y su ciclo de vida (1), las historias con criterios (2), el tablero del equipo (3), una función de validación limpia (4), los patrones que crean y envuelven objetos (5), la regla de precio intercambiable (6), el error como valor de retorno (7), la pirámide de pruebas (8), el diagrama C4 y su registro de decisiones (9), la pull request revisada (10) y el agente que propone código (11). En la última columna, la carpeta del proyecto citas-ejemplo que corresponde a cada estación.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/01-ciclo-de-vida.html#01-diagrama-6))

Todo esto vive también en código. El proyecto `citas-ejemplo` que descargaste en la primera práctica tiene `datos/clinica.json` con la clínica, sus consultorios, servicios y reglas, y una carpeta por capítulo (`cap01_ciclo_de_vida`, `cap02_requisitos` y así hasta `cap11_programar_con_ia`), cada una con su `README.md`, su código y sus pruebas. Usa solo Python y tres paquetes: `pytest` para las pruebas, `coverage` para medir qué líneas prueban y `ruff` para revisar el estilo. No necesita base de datos de servidor, ni framework web, ni contenedores. Si un capítulo necesita una regla nueva (un descuento, una lista de espera, un recordatorio), la agrega y lo dice.

> **En la práctica.** **Dónde vive el ciclo de vida hoy.** Cada etapa tiene sus herramientas, y conviene reconocerlas aunque cada equipo elija las suyas. Las peticiones y las historias viven en un gestor de trabajo, como GitHub Issues, Jira, Linear o Azure Boards. El código y su historia viven en un repositorio de Git alojado en servicios como GitHub, GitLab o Bitbucket, donde también se abren y revisan las *pull requests*. Las pruebas automáticas y el paso de un ambiente a otro los ejecuta un servicio de integración continua, como GitHub Actions o GitLab CI. Y en producción, herramientas de monitoreo y de registro de errores, como Grafana, Prometheus o Sentry, avisan cuando algo falla y muestran cómo se usa el sistema. Todos son ejemplos públicos; lo que importa es que cada etapa deja un rastro que el equipo puede consultar.

## Los lenguajes, sus paradigmas y sus sistemas de tipos están en Lenguajes de programación, cap. 1 «Un lenguaje es un acuerdo: sintaxis, semántica y pragmática»; cada lenguaje, en su curso

Este curso no enseña un lenguaje: enseña lo que se hace alrededor del código, en cualquier lenguaje. El proyecto de ejemplo y las prácticas usan Python, y algunos fragmentos para leer están en Java, TypeScript, Go, Rust o Kotlin, siempre cortos y, cuando ayuda, con lo mismo en Python al lado. Qué es un lenguaje, qué distingue a un paradigma imperativo de uno funcional y qué significa que un lenguaje tenga tipos estáticos o dinámicos se explica en [Lenguajes de programación, cap. 1 «Un lenguaje es un acuerdo: sintaxis, semántica y pragmática»](https://aaramirez.github.io/lenguajes-de-programacion/temario.html). Cada lenguaje tiene además su curso: [Programación en Python](https://aaramirez.github.io/programacion-python/temario.html), [JavaScript](https://aaramirez.github.io/javascript/temario.html), [TypeScript](https://aaramirez.github.io/typescript/temario.html), [Go](https://aaramirez.github.io/go/temario.html) y [Rust](https://aaramirez.github.io/rust/temario.html).

## Lo que te llevas

**Ver el software como un ciclo y no como una entrega.** La petición de Joaquín no termina cuando Bruno escribe la última línea: pasa por siete preguntas (¿vale la pena?, ¿qué exactamente?, ¿cómo?, ¿lo escribimos bien?, ¿hace lo que se pidió?, ¿cómo llega?, ¿funciona de verdad?), cada una con roles que la responden, y vuelve a empezar con lo que se aprende en producción. El mismo código recorre cuatro ambientes, y lo único que cambia entre ellos es la configuración. Después de la primera versión llega la parte más larga y más cara, el mantenimiento, y la mayor parte no es corregir errores sino adaptar y mejorar. Por eso la ingeniería de software se mide en años: cada práctica del curso existe para que la versión cien sea tan fácil de cambiar como la primera. En el capítulo siguiente, Lucía y Elena se sientan con Joaquín a convertir su frase en historias que se puedan construir y comprobar.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre programar e ingeniería de software, según la idea de «programación integrada en el tiempo»?**
  Respuesta: Programar es escribir código que funciona. La ingeniería de software agrega todo lo que hace falta para que ese código lo usen otros, lo mantengan otras personas y siga cambiando durante años: requisitos, pruebas, despliegue, operación y mantenimiento.
- **Un equipo dice que «se saltó el análisis para ir más rápido». ¿Por qué la pregunta del análisis no desaparece?**
  Respuesta: Porque alguien igual tiene que decidir qué hace el sistema en cada caso. Si no se decide antes, lo decide el programador al escribir el código, o se descubre en producción cuando un paciente encuentra el problema.
- **¿Por qué Elena, de calidad, participa en el análisis y no solo en las pruebas?**
  Respuesta: Porque al escribir los criterios de aceptación con producto evita errores en lugar de solo encontrarlos después, y porque así las pruebas comprueban lo que se acordó y no lo que cada uno entendió.
- **¿Qué cambia y qué no cambia entre el ambiente de pruebas y el de producción?**
  Respuesta: No cambia el código: es la misma versión. Cambia la configuración: la base de datos, los datos (inventados o reales), a dónde van los correos y el nivel de detalle de los registros.
- **El país cambia su horario oficial y las citas aparecen corridas una hora. ¿Qué tipo de mantenimiento es arreglarlo y por qué?**
  Respuesta: Adaptativo: el programa hacía lo que se le pidió, pero el entorno cambió. No es correctivo, porque no había un error respecto de lo pedido.
- **¿Qué parte de la idea «un error cuesta cien veces más si se descubre tarde» está en discusión y qué parte no?**
  Respuesta: Está en discusión la cifra y que sea una ley general: el estudio de 2017 sobre 171 proyectos no encontró ese efecto. No está en discusión que un error descubierto tarde obliga a rehacer más cosas y puede haber afectado ya a usuarios.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el IEEE y por qué publica normas y glosarios de ingeniería de software?
   Pista: busca «IEEE Std 610.12 glossary» y «SWEBOK».
2. ¿Qué fue el programa Apollo para la historia del software y qué papel tuvo Margaret Hamilton?
   Pista: busca «Margaret Hamilton Apollo guidance computer software engineering».
3. ¿Qué es Heroku y qué son los otros once factores de *The Twelve-Factor App*?
   Pista: busca «12factor.net».
4. ¿Qué es el *Team Software Process* (TSP) y por qué sus proyectos pueden comportarse distinto de otros?
   Pista: busca «Team Software Process Watts Humphrey».
5. ¿Qué dicen las otras leyes de Lehman sobre la evolución del software, además de la del cambio continuo?
   Pista: busca «Lehman's laws of software evolution».
6. ¿Qué significa que una versión de Python «deje de recibir parches de seguridad» y cómo se sabe cuándo pasa?
   Pista: busca «Python release status end of life devguide».

## Para saber más

### Para saber más

- [Software Engineering: Report of a conference sponsored by the NATO Science Committee (1968)](http://homepages.cs.ncl.ac.uk/brian.randell/NATO/nato1968.PDF) · el informe original de la conferencia de Garmisch, con las discusiones sobre la crisis del software, en inglés
- [SWEBOK: Software Engineering Body of Knowledge](https://www.computer.org/education/bodies-of-knowledge/software-engineering) · la guía del IEEE Computer Society que organiza las áreas de la disciplina, del ciclo de vida al mantenimiento, en inglés
- [La aplicación de doce factores: configuración](https://12factor.net/es/config) · el factor que explica por qué la configuración se guarda en el entorno y no en el código, en español
- [Are delayed issues harder to resolve?](https://arxiv.org/abs/1609.04886) · el estudio de Menzies y sus colegas sobre 171 proyectos y el costo de arreglar tarde, en inglés
- [The Leprechauns of Software Engineering](https://leanpub.com/leprechauns) · el libro de Laurent Bossavit que rastrea el origen de cifras famosas del oficio, entre ellas la del costo de los defectos, en inglés
