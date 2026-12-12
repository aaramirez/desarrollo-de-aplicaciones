---
titulo: "Código limpio, SOLID y refactorización"
curso: "Ingeniería de software"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/desarrollo-de-aplicaciones/04-codigo-limpio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Código limpio, SOLID y refactorización

*La primera versión de la reserva de citas funciona, pero nadie quiere tocarla: nombres de una letra, cinco niveles de if y precios escritos a mano. Este capítulo cuenta qué hace que un código se entienda (nombres, funciones pequeñas, comentarios que dicen por qué), los principios DRY, KISS, YAGNI y SOLID, cómo se refactoriza paso a paso sin romper nada gracias a las pruebas, qué es la deuda técnica y cómo un formateador y un linter como Ruff se encargan de las convenciones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/desarrollo-de-aplicaciones/04-codigo-limpio.html.

## Nombres que explican

En el capítulo 3, el equipo de Clínica Ejemplo organizó su tablero y Bruno Salas tomó la historia H2, «Reservar una cita». Escribió rápido una función que funciona: la clínica la probó, los pacientes reservan y las pruebas pasan. Este es su comienzo; el archivo completo es `cap04_codigo_limpio/antes.py` en el proyecto del curso:

```
def procesar(d, p, s, h, citas=[]):
    # Devuelve True si la cita es válida
    f = open(os.path.join(os.path.dirname(__file__), "..", "datos", "clinica.json"), encoding="utf-8")
    c = json.load(f)
    f.close()
    n = len(citas)
    if d.weekday() < 5:
        if (d - h) >= timedelta(hours=2):
            # buscar el servicio
            if s == "consulta":
                m = 30
                x = 25.0
            ...
```

Seis semanas después, Lucía Paredes, la dueña de producto, pide un cambio pequeño: tres horas de anticipación mínima en lugar de dos. Bruno abre el archivo y tarda un buen rato en entender su propio código. ¿Qué es `h`? ¿Y `x`? ¿Por qué `f` es un archivo en una línea y una hora de fin cuarenta líneas más abajo? El código se lee muchas más veces de las que se escribe, y casi siempre lo lee alguien que no lo escribió, o que lo escribió hace tanto que es como si no.

Robert C. Martin popularizó el nombre de **código limpio** (*clean code*) en su libro de 2008 con ese título: código que otra persona entiende y puede cambiar sin miedo. No es una regla única, es un conjunto de hábitos, y el primero es el más barato: elegir buenos nombres. Un buen nombre dice **qué es** o **qué hace**, sin que haga falta leer el resto. Compara:

```
def procesar(d, p, s, h, citas=[]):
def reservar(inicio, paciente, servicio, ahora, citas):
```

La segunda línea se entiende sola: reservar una cita que empieza en `inicio`, para un `paciente`, de un `servicio`, sabiendo qué hora es `ahora` y qué `citas` ya existen. La primera obliga a leer el cuerpo entero para descubrirlo. Algunas pautas que sostienen casi todos los equipos:

- **Nombres del dominio.** `paciente`, `consultorio`, `anticipacion`: las palabras que usan Joaquín Ferrer y Lucía. Si el código dice `cliente` y la clínica dice «paciente», cada conversación necesita una traducción.
- **Largo según el alcance.** Una variable que vive dos líneas, como `c` en una comprensión de lista, puede ser corta. Una que cruza una función de cuarenta líneas, no.
- **Verbos para las funciones, sustantivos para los datos.** `buscar_servicio`, `cargar_clinica`; `fin`, `precio`.
- **Sin números mágicos.** Un `25.0` suelto es un **número mágico** (*magic number*): un valor que tiene un significado que el código no dice. ¿Es un precio, un porcentaje, un límite? Mejor un nombre, o mejor aún, leerlo del lugar donde ya está escrito, como `clinica.json`.
- **Un nombre, una cosa.** Reusar `f` para un archivo y para una hora es pedirle al lector que lleve la cuenta.

> **Imagínalo así.** Un buen nombre es como la etiqueta de un frasco en la despensa. Puedes guardar el azúcar en un frasco que dice «F», y tú sabrás qué es mientras te acuerdes. El día que otra persona cocine en tu casa, o que tú vuelvas después de un mes, la etiqueta «Azúcar» ahorra abrir y probar cada frasco.

## Funciones pequeñas que hacen una cosa

El segundo problema de `procesar` es su forma. Tiene unas cincuenta líneas y cinco niveles de `if` anidados: el día, la anticipación, el servicio, el horario, el almuerzo. Para saber qué pasa con una reserva de las 11:45 hay que bajar por todos los niveles, y los `else` que dan los mensajes de error están al final, lejos de la condición que los produce. Esa forma de flecha que apunta a la derecha tiene nombre en la jerga: el **código flecha** (*arrow code*).

La recomendación clásica es que cada función haga **una sola cosa** y que esa cosa se pueda decir en una frase sin «y». «Revisa que el día sea hábil» es una cosa. «Lee el archivo de la clínica, revisa el día, la anticipación, el horario y el almuerzo, busca un consultorio libre y calcula el precio» son siete. Así queda la función principal de `despues.py`, la versión refactorizada:

```
def reservar(inicio, paciente, servicio, ahora, citas, clinica=None):
    clinica = clinica or cargar_clinica()
    error = rechazo_por_dia(clinica, inicio) or rechazo_por_anticipacion(clinica, inicio, ahora)
    if error:
        return _rechazo(error)
    datos_servicio = buscar_servicio(clinica, servicio)
    if datos_servicio is None:
        return _rechazo("servicio desconocido")
    fin = inicio + timedelta(minutes=datos_servicio["minutos"])
    error = (
        rechazo_por_horario(clinica, inicio, fin)
        or rechazo_por_almuerzo(clinica, inicio, fin)
        or rechazo_por_cita_del_dia(paciente, inicio, citas)
    )
    if error:
        return _rechazo(error)
    consultorio = primer_consultorio_libre(clinica, inicio, fin, citas)
    if consultorio is None:
        return _rechazo("no hay consultorio libre")
    return {"ok": True, "consultorio": consultorio, "fin": fin, "precio": datos_servicio["precio"]}
```

Se lee de arriba abajo como la lista de reglas de la clínica, y cada regla es una función de tres o cuatro líneas con un nombre que dice cuál es. Si mañana cambia la regla del almuerzo, se cambia `rechazo_por_almuerzo` y nada más. Fíjate en dos técnicas. La primera son las **cláusulas de guarda** (*guard clauses*): en lugar de anidar el camino feliz dentro de cada condición, la función sale apenas encuentra un problema (`if error: return ...`), y lo que sigue es el caso normal, sin sangría extra. La segunda es mantener **un solo nivel de abstracción** por función: `reservar` habla de reglas y consultorios; los detalles de cómo se compara una hora con el almuerzo viven un nivel más abajo.

*Diagrama: **De una función flecha a funciones pequeñas.** A la izquierda, la silueta de `procesar` en `antes.py`: cada línea es una barra cuyo largo es su sangría, y la forma de flecha llega a cinco niveles; las condiciones están arriba y sus mensajes de error, abajo, lejos. A la derecha, el mismo comportamiento en `despues.py`: `reservar` arriba, plana, y debajo, unidas por líneas, las funciones que llama, una por regla: `rechazo_por_dia`, `rechazo_por_anticipacion`, `buscar_servicio`, `rechazo_por_horario`, `rechazo_por_almuerzo`, `rechazo_por_cita_del_dia` y `primer_consultorio_libre`. Abajo, la medida de Ruff: complejidad 16 en `procesar`; 5 en `reservar` y 3 o menos en cada regla.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/04-codigo-limpio.html#04-diagrama-1))

¿Qué tan pequeña es pequeña? No hay un número mágico. Martin defiende funciones de pocas líneas; otros autores, como John Ousterhout en *A Philosophy of Software Design* (2018), advierten que partir demasiado también cuesta, porque el lector salta de función en función para seguir una idea simple. Una guía práctica: si para entender una función tienes que llevar más de tres o cuatro cosas en la cabeza a la vez, conviene partirla; si al partirla los pedazos solo tienen sentido juntos, no.

Una medida objetiva ayuda a decidir. La **complejidad ciclomática** (*cyclomatic complexity*), que Thomas McCabe propuso en 1976, cuenta los caminos independientes que hay dentro de una función: uno más por cada `if`, `elif`, `for`, `while` o `except`. `procesar` tiene 16; la `reservar` de arriba, 5. Muchas herramientas avisan cuando una función pasa de 10, y Ruff es una de ellas, como verás en la última sección.

## Comentarios: cuándo ayudan y cuándo sobran

La primera línea de `procesar` es un comentario: «Devuelve True si la cita es válida». Es falso. La función devuelve un diccionario, nunca `True`. Alguna vez fue cierto, el código cambió y nadie actualizó el comentario. Un comentario así es peor que ninguno, porque el lector confía en él.

Los comentarios no se ejecutan ni se prueban, y por eso envejecen mal. La regla que más se repite es que el código diga **qué** hace y **cómo**, con buenos nombres, y que los comentarios digan **por qué**, que es lo que el código no puede decir. Compara:

```
# Suma 2 horas a ahora
limite = ahora + timedelta(hours=2)

# La clínica necesita 2 horas para preparar la historia clínica del paciente
limite = ahora + timedelta(hours=horas_de_anticipacion)
```

El primer comentario repite el código y sobra. El segundo explica una razón del negocio que nadie deduciría leyendo la línea, y además la línea ya no tiene el número mágico. Los comentarios que suelen sobrar son los que repiten el código, los que marcan secciones dentro de una función larga (`# buscar el servicio` es una función que pide nacer), el código comentado «por si acaso» (para eso está el historial de Git) y los que mienten. Los que ayudan son los que explican una decisión, advierten de una consecuencia no evidente («esta consulta tarda varios segundos con muchas citas»), citan una norma o una fuente, o documentan la interfaz pública con un **docstring** (*docstring*, la cadena de documentación que Python guarda con la función y que muestra `help()`).

> **Imagínalo así.** Un buen comentario es como la nota que deja un electricista en el tablero de la casa: no dice «este es un interruptor», que se ve, sino «este circuito alimenta también el portón, no lo cortes de noche». Explica lo que el próximo no puede ver mirando los cables.

## DRY, KISS y YAGNI

Tres siglas en inglés resumen buena parte de la sabiduría del oficio. Las tres se aplican a `antes.py`.

**DRY** (*Don't Repeat Yourself*, no te repitas) viene de *The Pragmatic Programmer*, de Andrew Hunt y David Thomas (1999). Su formulación original no habla de líneas repetidas, sino de **conocimiento**: cada pieza de conocimiento del sistema debe tener una sola representación, autorizada y sin ambigüedad. En `antes.py`, los precios y duraciones de los servicios están escritos en el código (`m = 30`, `x = 25.0`) y también en `datos/clinica.json`. Son el mismo conocimiento en dos lugares. El día que la consulta suba a 30 USD, alguien cambiará el JSON, las pantallas mostrarán 30 y la reserva cobrará 25. `despues.py` lee los precios del JSON y no repite nada.

Un matiz: dos fragmentos que se parecen no siempre son el mismo conocimiento. Juntar la validación de la reserva y la de un formulario de contacto porque las dos revisan un texto vacío ata dos cosas que cambiarán por razones distintas. Esa duplicación es accidental, y está bien dejarla.

**KISS** (*Keep It Simple, Stupid*, mantenlo simple) se atribuye a Kelly Johnson, ingeniero de los aviones espía de Lockheed en los años sesenta, que pedía diseños que un mecánico pudiera reparar en el campo con herramientas comunes. En software significa elegir la solución más simple que resuelve el problema de hoy. Para saber si un consultorio está libre basta comparar intervalos de tiempo; no hace falta un motor de reglas configurable.

**YAGNI** (*You Aren't Gonna Need It*, no lo vas a necesitar) viene de la programación extrema de Kent Beck y Ron Jeffries, a fines de los noventa: no construyas algo porque crees que lo vas a necesitar, constrúyelo cuando lo necesites. Si Bruno agregara hoy soporte para varias clínicas, monedas y zonas horarias «por si acaso», tendría más código que leer, probar y mantener, y lo más probable es que, cuando llegue el pedido real, sea distinto de lo que imaginó.

Los tres pueden chocar (DRY llevado al extremo produce abstracciones que violan KISS): son criterios para pensar, no leyes.

## SOLID, principio por principio

**SOLID** es un acrónimo de cinco principios de diseño orientado a objetos que Robert C. Martin reunió en un artículo del año 2000, *Design Principles and Design Patterns*; el acrónimo lo armó Michael Feathers unos años después. Algunos principios son más viejos que el nombre. Aunque nacieron pensando en clases, se aplican a módulos y funciones en cualquier lenguaje.

*Diagrama: **Los cinco principios SOLID con la reserva de citas.** Cinco columnas, cada una con la letra, el nombre, la pregunta que hace y un ejemplo antes y después. S, responsabilidad única: una clase `Reserva` que guarda, envía correos y calcula precios se parte en tres. O, abierto/cerrado: un `if` por servicio se reemplaza por servicios que se leen de los datos. L, sustitución de Liskov: una `CitaVirtual` que lanza error al pedirle consultorio no puede reemplazar a una `Cita`. I, segregación de interfaces: un `Notificador` con cuatro métodos se parte en interfaces de uno. D, inversión de dependencias: la agenda deja de crear su base de datos y la recibe desde afuera.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/04-codigo-limpio.html#04-diagrama-2))

**S: principio de responsabilidad única** (*Single Responsibility Principle*, SRP). Martin lo formuló primero como «una clase debe tener una sola razón para cambiar» y después, en *Clean Architecture* (2017), con más precisión: un módulo debe responder ante un solo actor, es decir, ante un solo grupo de personas que piden cambios. Una clase `Reserva` que valida las reglas, guarda en la base de datos y arma el correo de confirmación cambia cuando Lucía cambia una regla, cuando Bruno cambia la base de datos y cuando Joaquín quiere otro texto en el correo. Tres actores, tres razones: tres módulos.

**O: principio abierto/cerrado** (*Open/Closed Principle*, OCP). Bertrand Meyer lo enunció en 1988: el software debe estar abierto a la extensión y cerrado a la modificación. Cada vez que la clínica agrega un servicio, `antes.py` necesita un `elif` nuevo; `despues.py` no cambia, porque el servicio nuevo se agrega en el JSON. El capítulo 6 muestra la forma más común de lograrlo con objetos, el patrón Strategy.

**L: principio de sustitución de Liskov** (*Liskov Substitution Principle*, LSP). Barbara Liskov lo presentó en una conferencia de 1987 y lo formalizó con Jeannette Wing en 1994: donde el programa espera un objeto de un tipo, cualquier subtipo tiene que poder ocupar su lugar sin sorpresas. Si la clínica agrega citas por videollamada con una clase `CitaVirtual(Cita)` y su método `asignar_consultorio()` lanza un error, todo el código que recorre las citas para asignar consultorios se rompe con las virtuales. La herencia prometía algo que la subclase no cumple.

**I: principio de segregación de interfaces** (*Interface Segregation Principle*, ISP). Ningún código debería depender de métodos que no usa. Una interfaz `Notificador` con `enviar_correo`, `enviar_sms`, `enviar_whatsapp` e `imprimir_carta` obliga a la clase que solo manda correos a implementar tres métodos que lanzan «no soportado». Mejor interfaces pequeñas, y que cada clase implemente las que sabe cumplir.

**D: principio de inversión de dependencias** (*Dependency Inversion Principle*, DIP). Los módulos de alto nivel (las reglas de la reserva) no deberían depender de los de bajo nivel (la base de datos concreta); los dos deberían depender de una abstracción. Así se ve en TypeScript y en Python:

```
class Agenda {
  private repo = new RepositorioSqlite('citas.db'); // la crea ella
}
class Agenda {
  constructor(private repo: RepositorioDeCitas) {}   // la recibe
}
```

```
class Agenda:
    def __init__(self):
        self.repo = RepositorioSqlite("citas.db")   # la crea ella

class Agenda:
    def __init__(self, repo: RepositorioDeCitas):
        self.repo = repo                             # la recibe
```

Con la segunda forma, las pruebas pueden pasarle un repositorio falso en memoria y la clínica puede cambiar de base de datos sin tocar la agenda. Cómo se arma eso en un proyecto real, con inyección de dependencias, es el tema del capítulo 6.

> **Laboratorio interactivo: ¿Qué principio de SOLID rompe? Fragmentos para diagnosticar**
>
> Seis fragmentos cortos de la reserva de citas, en Python, TypeScript, Java y Kotlin. Para cada uno, elige qué principio rompe. Recibes la explicación y cómo se arregla, y al final, cuántos acertaste.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/04-codigo-limpio.html#04-lab-2

SOLID no es dogma: aplicado a ciegas en un programa de cien líneas produce interfaces para todo, y eso viola KISS. La señal para aplicarlo es el dolor de un cambio, no la anticipación de uno.

## Malos olores del código y refactorización segura, paso a paso

**Refactorizar** (*refactoring*) es cambiar la estructura interna del código para que sea más fácil de entender y de modificar, sin cambiar su comportamiento observable. La definición es de Martin Fowler, en *Refactoring* (1999, segunda edición en 2018). Lo importante está al final: sin cambiar lo que hace. Agregar una regla nueva no es refactorizar; reordenar el código para que la regla nueva sea fácil de agregar, sí.

¿Cómo se sabe qué refactorizar? Kent Beck propuso, en el mismo libro, la idea de **mal olor** (*code smell*): un síntoma en el código que suele indicar un problema más profundo. No es un error (el programa funciona), es una pista. Algunos olores del catálogo de Fowler, todos presentes en `antes.py`:

- **Función larga** (*long method*): `procesar` hace siete cosas.
- **Lista larga de parámetros** (*long parameter list*): cinco parámetros de una letra.
- **Código duplicado** (*duplicated code*): los precios, en el código y en el JSON.
- **Comentarios** (*comments*) que tapan código confuso: `# buscar el servicio` en lugar de una función `buscar_servicio`.
- **Condicionales anidados** (*nested conditionals*): la flecha de cinco niveles.
- **Código muerto** (*dead code*): `n = len(citas)` y el `import math` que nadie usa.

Cada olor tiene sus refactorizaciones con nombre: **extraer función** (*extract function*), **renombrar variable** (*rename variable*), **reemplazar condicional anidado por cláusulas de guarda** (*replace nested conditional with guard clauses*), **reemplazar número mágico por constante simbólica**. Fowler las describe como recetas de pasos pequeños, cada uno seguro por sí mismo.

> **Imagínalo así.** Refactorizar es como reordenar una cocina mientras el restaurante sigue abierto. No puedes cerrar un mes para remodelar: mueves un estante a la vez, y después de cada movimiento te aseguras de que los cocineros siguen encontrando todo y los platos siguen saliendo. Si un movimiento rompe algo, lo deshaces enseguida, mientras todavía sabes cuál fue.

¿Y cómo se asegura uno de que «los platos siguen saliendo»? Con pruebas. Antes de tocar `antes.py`, Bruno escribió 16 casos que fijan lo que la función hace hoy: una consulta el lunes a las 10:00 cuesta 25 USD y va al Consultorio 1; un sábado se rechaza; una consulta de las 11:45 choca con el almuerzo; con los tres consultorios ocupados no hay lugar. Michael Feathers llama a este tipo **pruebas de caracterización** (*characterization tests*), en *Working Effectively with Legacy Code* (2004): no dicen lo que el código *debería* hacer, sino lo que *hace*, para detectar cualquier cambio. Con esa red puesta, el ciclo de cada paso es siempre el mismo:

*Diagrama: **El ciclo de la refactorización segura.** Un círculo de cuatro pasos. ① Las pruebas están en verde: es el punto de partida obligatorio. ② Un paso pequeño con nombre: renombrar `x` a `precio`, extraer `rechazo_por_almuerzo`, cambiar un `if` anidado por una guarda. ③ Correr las pruebas. ④ Si siguen en verde, se guarda el avance (un commit) y se vuelve a ①; si alguna se pone en rojo, se deshace el paso, no se depura. A un costado, la trampa: un paso grande que mezcla cinco cambios y deja una prueba en rojo, sin saber cuál de los cinco la rompió.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/04-codigo-limpio.html#04-diagrama-3))

El laboratorio te deja hacer ese recorrido con una versión corta de la función. Cada botón aplica una refactorización con nombre, y las seis pruebas corren después de cada clic. Uno de los botones es una trampa: parece una mejora inocente y cambia el comportamiento.

> **Laboratorio interactivo: Refactorizador: aplica una refactorización a la vez a un fragmento con mal olor y mira cómo cambia, sin romper sus pruebas**
>
> Aplica las refactorizaciones en el orden que quieras y mira cómo cambian el código, sus medidas (líneas, anidamiento, complejidad, números mágicos, nombres de una letra) y las seis pruebas. Después prueba el «atajo» y mira qué prueba lo detecta. Puedes deshacer cada paso.
>
> Una versión corta de la regla de la reserva: devuelve el precio de la cita o `None` si no se puede reservar. Las seis pruebas usan el lunes 2 de marzo de 2026 y «ahora» a las 07:00. Las pruebas de este laboratorio comparan el resultado de cada versión; las de verdad están en `cap04_codigo_limpio/test_reserva.py`.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/04-codigo-limpio.html#04-lab-1

En el proyecto hay un ejemplo de la trampa a tamaño real. `refactor_roto.py` es una copia de `despues.py` en la que alguien «simplificó» la regla del almuerzo para que mire solo la hora de inicio: `if inicio.hour == desde.hour`. Se lee mejor que la original, y está mal: una consulta de 30 minutos a las 11:45 empieza fuera del almuerzo pero termina a las 12:15. Las pruebas lo atrapan en el acto.

### Práctica (en la terminal): Refactoriza con la red de pruebas puesta

Vas a cambiar `antes.py` paso a paso, corriendo las pruebas después de cada cambio, y a ver cómo atrapan un error. Si todavía no tienes el proyecto, el capítulo 3 explica cómo descargarlo y crear el entorno virtual. Desde la carpeta `citas-ejemplo`, con el entorno virtual activado:

```
python -m pytest cap04_codigo_limpio
python -m pytest cap04_codigo_limpio/rojo_refactor.py
```

1. Corre el primer comando: es tu punto de partida en verde.
2. Abre `cap04_codigo_limpio/antes.py` en tu editor. Renombra `x` a `precio` dentro de `procesar` (en Visual Studio Code o PyCharm, con F2 sobre la variable) y corre el primer comando otra vez.
3. Cambia `if t == None:` por `if t is None:` y `if libre == True:` por `if libre:`. Corre las pruebas.
4. Ahora un error a propósito: cambia `(d - h) >= timedelta(hours=2)` por `(d - h) > timedelta(hours=2)`. Corre las pruebas, lee qué caso falla y deshaz el cambio con Ctrl+Z (en macOS, Cmd+Z).
5. Corre el segundo comando, la refactorización rota, y lee qué caso falla.

**Qué observar:** el punto de partida termina en `33 passed`: los 16 casos contra `antes.py`, los mismos 16 contra `despues.py` y una prueba más. Después de renombrar y de cambiar las comparaciones sigue en verde, porque no cambiaste lo que la función hace. El `>` en lugar de `>=` rompe un solo caso, `test_antes[justo dos horas antes]`: una cita exactamente dos horas después de «ahora» ya no se acepta, y la prueba te dice cuál regla tocaste. La refactorización rota falla en `cruza el comienzo del almuerzo` (`1 failed, 15 passed`). Ninguno de estos errores habría hecho caer el programa: solo una prueba los ve.

Las pruebas de caracterización fijan lo que se probó, no todo lo que el programa hace. Con los servicios de la clínica, de 15 y 30 minutos, `antes.py` y `despues.py` responden igual en todo. Pero si algún día hubiera un servicio de 90 minutos, `antes.py` dejaría pasar una cita de 11:30 a 13:00, que cruza todo el almuerzo, y `despues.py` no. Ninguno de los 16 casos lo cubre. Cuánto y cómo probar es el tema del capítulo 8.

## Deuda técnica: qué es, cómo se mide y cuándo se paga

En 1992, Ward Cunningham, uno de los firmantes del Manifiesto Ágil, escribió un informe para la conferencia OOPSLA sobre un sistema financiero que su equipo construía, y usó una metáfora que se quedó para siempre: entregar código que todavía no refleja bien lo que el equipo entiende del problema es como **pedir un préstamo**. Permite ir más rápido hoy, y está bien hacerlo, siempre que se pague pronto reescribiendo el código con lo aprendido. Si no se paga, cada cambio futuro cuesta un poco más: esos son los **intereses**. A eso se lo llama **deuda técnica** (*technical debt*).

`antes.py` es deuda: Bruno la escribió rápido para mostrarle algo a Joaquín en la revisión del sprint, y fue una buena decisión. Los intereses aparecieron con el primer cambio de Lucía, cuando entender la función costó más que hacer el cambio. Martin Fowler propuso en 2009 un cuadrante para distinguir tipos de deuda según dos preguntas: ¿fue **deliberada** o **inadvertida**? ¿Fue **prudente** o **imprudente**?

*Diagrama: **El cuadrante de la deuda técnica y sus intereses.** A la izquierda, cuatro casillas. Deliberada e imprudente: «no hay tiempo para diseñar». Deliberada y prudente: «entregamos ahora y pagamos después», como la primera versión de la reserva para la demo. Inadvertida e imprudente: «¿qué es eso de separar en capas?». Inadvertida y prudente: «ahora sabemos cómo deberíamos haberlo hecho». A la derecha, dos curvas del costo de cada cambio a lo largo de los sprints: con la deuda sin pagar, el costo sube sprint a sprint; con una refactorización en el sprint 3, baja y se mantiene.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/04-codigo-limpio.html#04-diagrama-4))

¿Cómo se mide? No hay una sola cifra, pero sí señales que se pueden contar:

- **Avisos de herramientas**: cuántos problemas marca una herramienta como Ruff, cuántas funciones pasan el límite de complejidad. Ruff le encuentra 6 problemas a `antes.py` y 0 a `despues.py`.
- **Estimaciones de remediación**: plataformas como SonarQube (un ejemplo del mercado, con alternativas como CodeClimate o Codacy) estiman cuánto tiempo llevaría arreglar cada problema y lo suman como «deuda» en horas o días.
- **Puntos calientes** (*hotspots*): los archivos que más cambian y a la vez son más complejos. Un archivo feo que nadie toca no cobra intereses; uno feo que se cambia cada semana, sí. Adam Tornhill desarrolló esta idea en *Your Code as a Crime Scene* (2015), cruzando el historial de Git con la complejidad.
- **Señales del equipo**: el tiempo de ciclo del capítulo 3 que crece sin que las historias sean más grandes, los errores que reaparecen en el mismo módulo, la frase «eso mejor no lo toques».

¿Cuándo se paga? La respuesta corta: cuando cobra intereses. Tres estrategias comunes, que se combinan:

1. **La regla del boy scout** (*boy scout rule*, la regla del explorador): dejar el código un poco mejor de lo que lo encontraste, cada vez que pasas por él. Martin la tomó del lema de los scouts sobre el campamento. Es el patrón de este capítulo y la forma más barata de pagar, porque se hace justo donde se está trabajando.
2. **Antes de un cambio**: Kent Beck lo resumió así: primero haz que el cambio sea fácil (puede ser difícil), después haz el cambio fácil. Si Lucía pide la regla de las tres horas, primero se refactoriza para que la regla viva en un solo lugar, y después se cambia ese lugar.
3. **Deuda visible en el backlog**: lo que no cabe en el día a día va como tarjeta, con su costo y su beneficio explicados en términos que Lucía pueda priorizar («cada cambio en las reglas de reserva tarda el doble»).

Lo que casi nunca funciona es detener todo un sprint para limpiar: compite con las historias de negocio y, cuando gana, mezcla cientos de cambios sin una red que los proteja.

## Convenciones y formato automático, según algunos lineamientos de referencia

Hay decisiones de estilo sin respuesta correcta, pero que necesitan una respuesta compartida: ¿cuatro espacios o dos? ¿Comillas simples o dobles? ¿Dónde se parte una línea larga? Discutirlas en cada revisión de código es tiempo perdido. Los lineamientos de desarrollo de muchos equipos resuelven esto con tres acuerdos que conviene copiar.

**Primero, una guía de estilo pública.** En Python es **PEP 8**, la guía de estilo que Guido van Rossum, Barry Warsaw y luego Alyssa Coghlan escribieron en 2001: cuatro espacios por nivel, `snake_case` para funciones y variables, `PascalCase` para clases, `MAYUSCULAS` para constantes, los `import` arriba y agrupados. Cada lenguaje tiene la suya: Go trae `gofmt` en el propio lenguaje, Rust tiene `rustfmt`, y en JavaScript y TypeScript es común Prettier.

**Segundo, que el formato lo aplique una máquina.** Un **formateador** (*formatter*) reescribe el código con un estilo fijo, y así nadie discute el formato porque nadie lo elige. En Python, Black (2018) popularizó la idea de un formateador con casi ninguna opción, y Ruff, de la empresa Astral, escrito en Rust y mucho más rápido, trae un formateador compatible con Black: `ruff format`.

**Tercero, un linter que avise de los problemas.** Un **linter** (*linter*, por la herramienta `lint` de Unix de 1978, que buscaba «pelusas» en programas en C) lee el código sin ejecutarlo y avisa de errores probables y malas prácticas: imports que no se usan, variables que nadie lee, un `open` sin cerrar. `ruff check` reemplaza a varias herramientas que antes se instalaban por separado (Flake8, isort, pyupgrade y otras). Desde la versión 0.16, de julio de 2026, Ruff activa por defecto más de 400 reglas, en lugar de las 59 de antes. En el proyecto del curso la configuración vive en `pyproject.toml`, que fija el largo de línea en 100 y la versión de Python en 3.11.

*Diagrama: **Dónde corre cada herramienta.** Cuatro etapas de izquierda a derecha. ① En el editor, al guardar: `ruff format` acomoda el archivo y los avisos de `ruff check` aparecen subrayados. ② Antes de cada commit, un gancho (*hook*) de pre-commit corre las dos herramientas y detiene el commit si algo falla. ③ En la integración continua, cada *pull request* corre `ruff format --check`, `ruff check` y las pruebas; si algo falla, no se puede integrar. ④ En la revisión de código, las personas hablan de diseño y de nombres, no de espacios. Debajo de cada etapa, lo que cuesta arreglar un problema allí: segundos en el editor, minutos en la integración continua, una conversación en la revisión.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/04-codigo-limpio.html#04-diagrama-5))

### Práctica (en la terminal): Pásale Ruff a la versión con mal olor

Vas a ver qué encuentra Ruff en `antes.py` y en `despues.py`, a medir la complejidad y a dejar que Ruff arregle lo que puede arreglar sin riesgo. Desde la carpeta `citas-ejemplo`, con el entorno virtual activado:

```
ruff check --output-format concise cap04_codigo_limpio/antes.py cap04_codigo_limpio/despues.py
ruff check --output-format concise --extend-select E7 cap04_codigo_limpio/antes.py cap04_codigo_limpio/despues.py
ruff check --select C901 --output-format concise cap04_codigo_limpio/antes.py cap04_codigo_limpio/despues.py
ruff format --diff cap04_codigo_limpio/antes.py
ruff check --fix cap04_codigo_limpio/antes.py
python -m pytest cap04_codigo_limpio
```

1. Lee los avisos del primer comando: el código de cada regla (`F401`, `B006`, `SIM115`…), la línea y el mensaje. ¿De qué archivo son todos?
2. Con el segundo, agrega la familia `E7` de pycodestyle y busca las dos líneas nuevas.
3. Con el tercero, mira la complejidad de `procesar`.
4. Con el cuarto, mira qué cambiaría el formateador sin escribir nada.
5. Con el quinto, deja que Ruff arregle lo seguro, y con el último confirma que las pruebas siguen en verde.

**Qué observar:** Ruff encuentra seis problemas, todos en `antes.py` y ninguno en `despues.py`: el bloque de imports desordenado (`I001`), `math` importado sin usar (`F401`), una lista como valor por defecto de un parámetro (`B006`, un error clásico de Python, porque la lista se comparte entre llamadas), un `open` sin `with` (`SIM115`), la variable `n` que nadie usa (`F841`) y dos `if` que podrían ser uno (`SIM102`). Con `E7` aparecen `E712` y `E711`, las comparaciones con `True` y con `None`, que Ruff dejó de activar por defecto en la versión 0.16. La complejidad de `procesar` es 16, contra un máximo de 10. `--fix` arregla solo dos (`Found 6 errors (2 fixed, 4 remaining).`) porque los otros arreglos podrían cambiar lo que hace el programa, y Ruff no los aplica sin que se lo pidas; las pruebas siguen en `33 passed`. En macOS y Linux las rutas salen con `/`.

> **En la práctica.** **Dónde vive esto hoy.** En pocos años, Ruff se volvió muy común en los equipos de Python, y muchos proyectos de código abierto migraron a él desde Flake8 y Black. Los editores lo integran con extensiones oficiales (Visual Studio Code, PyCharm, Neovim) y arreglan el archivo al guardar. El gancho de [pre-commit](https://pre-commit.com/) y el paso de integración continua que bloquea una *pull request* con avisos son configuración de [DevOps](https://aaramirez.github.io/devops/temario.html). En otros lenguajes la cadena es la misma con otras herramientas: ESLint y Prettier o Biome en JavaScript y TypeScript, `gofmt` y `go vet` en Go, `rustfmt` y Clippy en Rust, ktlint en Kotlin. Los editores, además, refactorizan con seguridad: renombrar un símbolo (F2), extraer una función. En TypeScript, renombrar con el compilador en lugar de buscar y reemplazar es uno de los argumentos centrales del [capítulo 1 del curso de TypeScript](https://aaramirez.github.io/typescript/01-el-problema.html).

## Lo que te llevas

**Dejar el código un poco mejor de lo que lo encontraste.** El problema era una función que funciona y que nadie quiere tocar, porque cuesta entenderla y cualquier cambio da miedo. La respuesta no es una regla, sino varios hábitos que se refuerzan entre sí: nombres que explican, funciones pequeñas que hacen una cosa con cláusulas de guarda, comentarios que dicen por qué, cada conocimiento en un solo lugar (DRY), lo más simple que resuelve el problema de hoy (KISS y YAGNI) y, cuando el código crece, los cinco principios SOLID. Para llegar ahí desde un código con mal olor se refactoriza en pasos pequeños con nombre, con pruebas de caracterización que corren después de cada paso y avisan si algo cambió. La deuda técnica es legítima si se toma a propósito y se paga cuando cobra intereses, y lo que una máquina puede decidir (el formato, los imports, las variables sin usar) lo decide una máquina, como Ruff, para que la revisión entre personas hable de diseño. En el capítulo siguiente verás soluciones con nombre para problemas de diseño que se repiten: los patrones.

## Pruébate

### Pruébate

- **¿Por qué el comentario «Devuelve True si la cita es válida» de `antes.py` es peor que no tener comentario?**
  Respuesta: Porque es falso: la función devuelve un diccionario. Los comentarios no se ejecutan ni se prueban, así que envejecen sin que nadie lo note, y el lector confía en ellos.
- **¿Qué conocimiento está repetido en `antes.py` y qué problema puede causar?**
  Respuesta: Los precios y las duraciones de los servicios, que están en el código y en `datos/clinica.json`. Si alguien cambia el JSON, las pantallas mostrarán el precio nuevo y la reserva seguirá cobrando el viejo.
- **¿Qué es una cláusula de guarda y qué problema resuelve?**
  Respuesta: Una condición al principio que sale de la función apenas encuentra un problema (`if error: return ...`). Evita anidar el camino normal dentro de varios `if` y deja cada mensaje de error junto a la condición que lo produce.
- **Una clase `Reserva` valida las reglas, guarda en la base de datos y arma el correo de confirmación. ¿Qué principio rompe y por qué?**
  Respuesta: El de responsabilidad única: cambia por tres razones y ante tres actores distintos (las reglas de Lucía, la base de datos de Bruno, el texto del correo de Joaquín).
- **¿Qué es una prueba de caracterización y por qué se escribe antes de refactorizar?**
  Respuesta: Una prueba que fija lo que el código hace hoy, no lo que debería hacer. Se escribe antes para que cualquier cambio de comportamiento durante la refactorización la ponga en rojo.
- **¿Por qué `ruff check --fix` arregla solo dos de los seis avisos de `antes.py`?**
  Respuesta: Porque solo aplica sin pedir permiso los arreglos seguros, que no cambian lo que hace el programa (ordenar imports, quitar uno sin usar). Los demás, como cambiar el valor por defecto de un parámetro, podrían cambiar el comportamiento y los deja para una persona.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué en Python una lista como valor por defecto de un parámetro (`citas=[]`) se comparte entre llamadas?
   Pista: busca «Python mutable default argument evaluated once».
2. ¿Qué es la complejidad cognitiva y en qué se diferencia de la complejidad ciclomática de McCabe?
   Pista: busca «cognitive complexity G. Ann Campbell».
3. ¿Qué es la «ley de Conway» y qué relación tiene con el principio de responsabilidad única?
   Pista: busca «Conway's law 1968 organizations design systems».
4. ¿Qué es el *mutation testing* y cómo ayuda a saber si unas pruebas de caracterización son suficientes?
   Pista: busca «mutation testing mutmut Python».
5. ¿Por qué Ruff está escrito en Rust y no en Python, y qué otras herramientas de Python siguieron el mismo camino?
   Pista: busca «Python tooling written in Rust uv ruff».

## Para saber más

### Para saber más

- [PEP 8: guía de estilo para el código Python](https://peps.python.org/pep-0008/) · la guía oficial de estilo de Python, en inglés
- [Ruff](https://docs.astral.sh/ruff/) · la documentación del linter y formateador, con la lista de [reglas por defecto](https://docs.astral.sh/ruff/default-rules/), en inglés
- [Catálogo de refactorizaciones](https://refactoring.com/catalog/) · las refactorizaciones del libro de Martin Fowler, cada una con su nombre y sus pasos, en inglés
- [Malos olores del código](https://refactoring.guru/es/refactoring/smells) · un catálogo ilustrado de olores y de las refactorizaciones que los curan, en español
- [Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html) · el cuadrante de Martin Fowler sobre los tipos de deuda técnica, en inglés
- [Ward Explains Debt Metaphor](https://wiki.c2.com/?WardExplainsDebtMetaphor) · Ward Cunningham explica, en sus palabras, qué quiso decir con la metáfora de la deuda, en inglés
