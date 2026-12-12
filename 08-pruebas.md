---
titulo: "Pruebas: de la pirámide a TDD"
curso: "Ingeniería de software"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pruebas: de la pirámide a TDD

*Una prueba automática es una pregunta que el equipo le hace al código cada vez que algo cambia: ¿todavía reservas bien una cita?, ¿todavía rechazas el sábado? Este capítulo cuenta la metodología: cuántas pruebas de cada tipo conviene tener (la pirámide), cómo se escribe una buena prueba unitaria, cómo se reemplaza el reloj, la base de datos y el aviso por dobles, qué mide la cobertura y qué no, cómo se escribe la prueba antes del código (TDD) y cómo los criterios de aceptación se vuelven pruebas que se ejecutan (BDD), todo sobre la reserva de citas de Clínica Ejemplo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html.

## Para qué se prueba: confianza para cambiar

En el capítulo anterior, Bruno Salas cambió la reserva de citas para que devolviera un Result en lugar de lanzar excepciones. Fue un cambio grande: tocó cinco funciones y la forma en que todo el resto del código las usa. Lo hizo un jueves por la tarde y lo subió el mismo día sin miedo. No porque sea temerario, sino porque el proyecto tenía veinte pruebas que, en menos de un segundo, comprobaron que cada regla de la clínica seguía respondiendo lo mismo. Si alguna hubiera fallado, lo habría sabido antes que cualquier paciente.

> **Imagínalo así.** Piensa en un trapecista y en su red. La red no sirve para hacer el número: el número es el mismo con o sin ella. Sirve para que el trapecista se atreva a intentar el salto nuevo, el difícil, porque sabe que si falla no se rompe nada. Las pruebas automáticas son la red de un equipo de software: no hacen que el código funcione, pero permiten cambiarlo (refactorizarlo, agregarle una regla, actualizar una biblioteca) sabiendo que si algo se rompe, se va a notar en segundos y no en producción.

Esa es la razón principal para probar, y conviene decirla así porque cambia lo que se busca: **una prueba automática** (*automated test*) es código que ejecuta otro código y comprueba que hace lo que debe, y su valor no está en el día en que se escribe, sino en todos los días siguientes, cuando alguien cambia algo. Cuando una prueba que pasaba empieza a fallar, encontró una **regresión** (*regression*): algo que funcionaba dejó de funcionar. Y cuanto antes se encuentra un error, más barato es arreglarlo, una idea que el capítulo 1 mostró con su laboratorio del costo de un error según la etapa (con el debate sobre las cifras famosas incluido).

Cómo se escribe la primera prueba con `pytest`, qué es un `assert` y cómo se corre está en [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/temario.html). Aquí se da por sabido y se trata la **metodología**: qué probar, cuánto de cada tipo, cómo aislar lo que se prueba, cómo saber si las pruebas alcanzan y en qué orden escribirlas. Todo con el proyecto `citas-ejemplo`, en la carpeta `cap08_pruebas/`, que prueba un `ServicioDeReservas` como el del capítulo 6 (recibe su reloj, su repositorio y su avisador desde afuera) con las reglas y el Result del capítulo 7.

## La pirámide: unitarias, de integración y de punta a punta

No todas las pruebas son iguales. Algunas prueban una función sola, en milésimas de segundo. Otras prueban el sistema entero, como lo usaría un paciente, y tardan segundos o minutos. Las tres familias clásicas son:

- **Pruebas unitarias** (*unit tests*): una unidad pequeña (una función, una clase) aislada de todo lo demás: sin disco, sin red, sin reloj de verdad. Son rápidas, precisas (cuando fallan, dicen exactamente dónde) y baratas de mantener.
- **Pruebas de integración** (*integration tests*): varias piezas juntas, con algo real de por medio: un archivo, una base de datos, otra biblioteca. Comprueban que las piezas encajan, lo que las unitarias no pueden ver.
- **Pruebas de punta a punta** (*end-to-end tests*, o E2E): el sistema completo, desde afuera, como lo usaría una persona: abrir el formulario, elegir la hora, presionar «Reservar» y ver la confirmación. Dan la mayor confianza, pero son lentas, frágiles (fallan por razones que no son errores, como una animación que tardó) y, cuando fallan, cuesta saber por qué.

La **pirámide de pruebas** (*test pyramid*) dice cuántas conviene tener de cada una: muchas unitarias en la base, menos de integración en el medio y pocas de punta a punta en la punta. La popularizó Mike Cohn en su libro *Succeeding with Agile* (2009), y la idea de fondo es económica: poner la mayor parte de la confianza donde es más barata y más rápida de obtener, y reservar las pruebas caras para lo que solo ellas pueden comprobar.

*Diagrama: **La pirámide de pruebas de la reserva de citas.** Un triángulo en tres franjas. Abajo, la más ancha: «unitarias», con los archivos `test_unitarias.py`, `test_dobles.py` y `test_aceptacion.py` (13 pruebas) y una etiqueta «milisegundos, sin disco ni red». En el medio: «integración», con `test_integracion.py` (2 pruebas: el `clinica.json` real y un archivo de citas de verdad), «centésimas de segundo». Arriba, la punta: «de punta a punta», con `test_punta_a_punta.py` (1 prueba: corre el programa entero en otro proceso), «la más lenta». A la izquierda, una flecha que sube: «más confianza en el sistema completo, más lentas, más frágiles». A la derecha, una flecha que baja: «más rápidas, más baratas, más precisas al fallar». Al lado, en pequeño, el cono de helado invertido: muchas pruebas manuales y de punta a punta arriba y pocas unitarias abajo, el antipatrón.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html#08-diagrama-1))

La forma contraria tiene nombre: el **cono de helado** (*ice cream cone*), con muchas pruebas manuales y de punta a punta arriba y pocas unitarias abajo. Es lo que aparece cuando un equipo prueba solo «haciendo clic»: cada versión tarda días en revisarse, las pruebas automáticas que existen fallan a cada rato por razones ajenas, y el equipo empieza a ignorarlas.

La pirámide no es una ley. Kent C. Dodds propuso el **trofeo de pruebas** (*testing trophy*) para aplicaciones de interfaz, con más peso en la integración, porque en un frontend la mayoría de los errores están en cómo encajan los componentes. Lo que no cambia es el principio: cada prueba se escribe en el nivel más bajo que pueda detectar el error. Si una regla de la clínica se puede probar con una función, no hace falta abrir un navegador para probarla.

> **Laboratorio interactivo: Arma la pirámide de un proyecto y mira cuánto tarda y cuánto cuesta cada forma**
>
> Mueve cuántas pruebas unitarias, de integración y de punta a punta tiene la reserva de citas (o elige una forma ya armada: pirámide, trofeo, cono de helado) y mira la figura, el tiempo que tarda la suite completa, cuántas fallan por razones que no son errores en cada corrida y qué tipos de errores quedan sin vigilar. Los tiempos y las tasas son simulados, con valores típicos de cada tipo.
>
> Simulación con valores típicos (no medidos en un proyecto real): una unitaria tarda 5 ms, una de integración 150 ms y una de punta a punta 8 s; en cada corrida, una de punta a punta falla sin que haya un error 3 veces de cada 100, una de integración 2 de cada 1.000 y una unitaria 1 de cada 10.000. Las 20 corridas usan una semilla fija.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html#08-lab-3

### Práctica (en la terminal): Corre la pirámide piso por piso y mira cuánto tarda cada uno

Vas a correr por separado los tres pisos de pruebas del capítulo y a pedirle a `pytest` la lista de las más lentas. Necesitas el proyecto `citas-ejemplo` con su entorno virtual activado (la instalación está en la práctica del capítulo 7). Desde la carpeta `citas-ejemplo`:

```
python -m pytest cap08_pruebas/test_unitarias.py cap08_pruebas/test_dobles.py cap08_pruebas/test_aceptacion.py
python -m pytest cap08_pruebas/test_integracion.py
python -m pytest cap08_pruebas/test_punta_a_punta.py
python -m pytest cap08_pruebas --durations=3
```

1. Anota cuántas pruebas pasan en cada piso y el tiempo que informa cada comando.
2. Lee la lista del último comando: las pruebas más lentas, de mayor a menor.
3. Abre `cap08_pruebas/test_punta_a_punta.py` y busca qué ejecuta con `subprocess.run`.

**Qué observar:** los tres primeros comandos informan `13 passed`, `2 passed` y `1 passed`, y la única prueba de punta a punta tarda más que las trece unitarias juntas (en la máquina donde se escribió el curso, 0,16 s contra 0,09 s), porque arranca otro Python y corre el programa entero. El último comando la pone primera en la lista. Los tiempos cambian de una máquina a otra; la proporción, no tanto. Multiplica por mil pruebas y se entiende la forma de la pirámide.

## Una buena prueba unitaria: preparar, actuar y verificar

Una prueba unitaria bien escrita se lee como un experimento, en tres tiempos. Primero se **prepara** el escenario (*arrange*): se crean los objetos y los datos. Después se **actúa** (*act*): se llama, una sola vez, a lo que se quiere probar. Y al final se **verifica** (*assert*): se comprueba el resultado. Es el patrón **AAA** (*Arrange, Act, Assert*), que describió Bill Wake en 2001, y en el proyecto se ve así:

```
def test_una_reserva_valida_queda_guardada_y_se_avisa_una_vez():
    # Preparar
    servicio, repositorio, avisador = nuevo_servicio()          # «ahora» es el lunes a las 08:00
    # Actuar
    resultado = servicio.reservar("P-001", "consulta", MARTES_10)
    # Verificar
    assert isinstance(resultado, Ok)
    assert repositorio.citas_del_dia(MARTES_10.date()) == [resultado.valor]
    assert avisador.avisos == [("P-001", "Consulta general el 08/12 a las 10:00 en Consultorio 1.")]
```

*Diagrama: **Anatomía de una prueba unitaria.** Tres bloques apilados, cada uno con su color y las líneas de código de la prueba de arriba. «Preparar» (azul): crear el servicio con un reloj fijo, un repositorio en memoria y un avisador espía. «Actuar» (violeta): una sola llamada, `servicio.reservar("P-001", "consulta", MARTES_10)`. «Verificar» (verde): tres `assert` sobre el resultado, lo guardado y el aviso. A la derecha, el nombre de la prueba dividido en partes, «una reserva válida / queda guardada / y se avisa una vez», con la nota: el nombre dice el escenario y lo esperado, para que al fallar se entienda sin abrir el archivo. Abajo, las cinco letras de FIRST con su palabra: rápida, independiente, repetible, se verifica sola, oportuna.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html#08-diagrama-2))

Además de su forma, una buena prueba unitaria tiene cinco cualidades que se resumen con el acrónimo **FIRST**, que popularizó el libro *Clean Code* (2008): es rápida (*fast*), **independiente** (*independent*) de las demás y del orden en que se corran, **repetible** (*repeatable*): da lo mismo hoy, mañana y en otra máquina, **se verifica sola** (*self-validating*): pasa o falla, sin que nadie tenga que leer una salida para decidir, y es **oportuna** (*timely*): se escribe junto con el código, no meses después.

La repetible es la que más se rompe sin que se note. Una prueba que usa la hora real (`datetime.now()`) para revisar la regla de las 2 horas pasa hoy y falla el sábado, o pasa en la mañana y falla en la tarde. Por eso todas las pruebas del capítulo usan un reloj fijo, y por eso `ServicioDeReservas` recibe el reloj desde afuera: es la inyección de dependencias del capítulo 6 rindiendo su fruto.

Otras dos costumbres hacen que las pruebas sirvan de verdad:

- **Una prueba, un comportamiento.** Si una prueba revisa la regla del horario y la de la anticipación a la vez, cuando falla no se sabe cuál de las dos se rompió.
- **Probar los bordes.** Los errores viven en los límites: la regla dice «al menos 2 horas», así que hay que probar 2 horas y 1 minuto, exactamente 2 horas y 1 hora con 59 minutos. `pytest.mark.parametrize` corre la misma prueba con varios datos, y cada caso aparece por separado en el informe:

```
@pytest.mark.parametrize(("ahora", "aceptada"), [
    (datetime(2026, 12, 8, 7, 59), True),    # 2 h 1 min antes
    (datetime(2026, 12, 8, 8, 0), True),     # exactamente 2 h: el borde se acepta
    (datetime(2026, 12, 8, 8, 1), False),    # 1 h 59 min antes
])
def test_anticipacion_minima_de_dos_horas(ahora, aceptada):
    servicio, _, _ = nuevo_servicio(ahora)
    resultado = servicio.reservar("P-001", "control", MARTES_10)
    assert resultado.ok is aceptada
```

## Dobles de prueba: *stub*, *mock*, *fake* y *spy*

El `ServicioDeReservas` depende de tres cosas que no conviene usar en una prueba unitaria: el reloj del sistema (cambia), el repositorio (escribe en disco) y el avisador (en producción envía un mensaje de texto de verdad a un paciente de verdad). La solución es la misma que usa el cine con las escenas peligrosas: un doble.

> **Imagínalo así.** En una película, el doble de riesgo reemplaza al actor solo en la escena del salto. Desde la cámara se ve igual, hace lo que la escena necesita, y el actor no corre peligro. Hay dobles que solo se quedan quietos en el fondo, dobles que repiten una frase fija y dobles que, además, llevan una cámara para grabar lo que pasó. Los dobles de prueba son lo mismo: objetos que se hacen pasar por la dependencia real, cada uno con un propósito distinto.

El nombre general, **doble de prueba** (*test double*), y la clasificación que se usa hoy vienen del libro *xUnit Test Patterns* de Gerard Meszaros (2007), que Martin Fowler difundió en su artículo «Mocks Aren't Stubs». Los cuatro del título del capítulo están en el proyecto:

- Un **stub** (*stub*, talón) responde siempre lo que la prueba le dijo. `RelojFijo` devuelve siempre la misma hora: así la prueba decide qué hora es.
- Un **fake** (*fake*, falso) funciona de verdad, pero con un atajo que lo hace inservible en producción. `RepositorioEnMemoria` guarda y busca citas en una lista: recuerda, y por eso la regla de una cita por día funciona con él.
- Un **spy** (*spy*, espía) hace lo mínimo y anota cada llamada, para que la prueba revise después qué pasó. `AvisadorEspia` no envía nada; guarda cada aviso en una lista.
- Un **mock** (*mock*, simulacro) viene con la expectativa incluida: la prueba le dice qué llamadas debe recibir, y él mismo falla si no se cumplen. En Python se arma con `unittest.mock`, de la biblioteca estándar desde la versión 3.3 (2012).

Meszaros nombra un quinto, el **dummy** (*dummy*, maniquí): un objeto que se pasa solo para llenar un parámetro y que nunca se usa. Así se ven, resumidos, el stub y el spy de `dobles.py` y el mock de `test_dobles.py`:

```
class RelojFijo:                            # stub
    def __init__(self, momento): self.momento = momento
    def ahora(self): return self.momento

class AvisadorEspia:                        # spy
    def __init__(self): self.avisos = []
    def avisar(self, paciente, texto): self.avisos.append((paciente, texto))

def test_mock_trae_la_expectativa_y_falla_si_no_se_cumple():
    avisador = Mock(spec=AvisadorSMS)      # spec: solo deja llamar lo que existe en AvisadorSMS
    servicio = ServicioDeReservas(CLINICA, RelojFijo(LUNES_8), RepositorioEnMemoria(), avisador)
    resultado = servicio.reservar("P-001", "consulta", MARTES_10)
    avisador.avisar.assert_called_once_with("P-001", confirmacion(resultado.valor))
```

*Diagrama: **Cuatro dobles alrededor del servicio de reservas.** En el centro, `ServicioDeReservas`. Arriba, una franja «en producción», con sus tres dependencias reales: `RelojDelSistema` (la hora real), `RepositorioArchivo` (un archivo en disco) y `AvisadorSMS` (un mensaje al paciente). Abajo, una franja «en las pruebas», con los dobles que toman su lugar, cada uno con su etiqueta y lo que hace: `RelojFijo`, stub («responde lo que le digo»); `RepositorioEnMemoria`, fake («funciona, con un atajo»); `AvisadorEspia`, spy («anota y la prueba revisa después»); `Mock(spec=AvisadorSMS)`, mock («trae la expectativa y falla solo»). Las flechas del servicio van a la interfaz del medio (`Reloj`, `Repositorio`, `Avisador`), no a las clases: por eso cualquiera de las dos franjas encaja.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html#08-diagrama-3))

La diferencia entre un spy y un mock es sutil y produce discusiones largas. La práctica que más se recomienda es usar mocks con moderación: una prueba llena de `assert_called_once_with` verifica **cómo** trabaja el código por dentro (qué llama, en qué orden), y se rompe cada vez que se refactoriza aunque el comportamiento siga igual. Fowler llama «clásicos» a quienes prefieren verificar el estado final con stubs y fakes, y «mockistas» a quienes verifican las interacciones con mocks. Un criterio útil: usa un mock o un spy cuando la llamada **es** el comportamiento que importa (enviar el aviso al paciente, y solo si la reserva salió bien), y verifica el estado en todo lo demás.

Un mock también sirve para simular lo que es difícil de provocar con la dependencia real. En `test_dobles.py`, el avisador lanza `TimeoutError` (`avisador.avisar.side_effect = TimeoutError(...)`) y la prueba muestra algo incómodo: la cita ya quedó guardada cuando el aviso falló, y el error sale tal cual. ¿Debería deshacerse la reserva? ¿Reintentar el aviso más tarde? Las pruebas no deciden eso, pero lo ponen sobre la mesa, que es la mitad del trabajo.

## Cobertura: qué mide y qué no

¿Cuántas pruebas son suficientes? La métrica más usada para responderlo es la **cobertura de código** (*code coverage*): el porcentaje de las líneas del programa que se ejecutaron al menos una vez mientras corrían las pruebas. En Python la mide `coverage.py`, una de las tres dependencias del proyecto:

```
python -m coverage run -m pytest cap08_pruebas
python -m coverage report -m --include="cap08_pruebas/*"
```

El informe da, por archivo, las líneas, las que no se ejecutaron y el porcentaje. Las del capítulo están casi todas al 100 %, y las dos líneas que faltan cuentan una historia cada una. Una es `RelojDelSistema.ahora()`, que ninguna prueba usa a propósito. La otra es el `print` de `AvisadorSMS`, que **sí se ejecuta**: lo hace la prueba de punta a punta, pero en otro proceso, que `coverage` no mide. La cobertura dice qué líneas corrieron en este proceso, no qué tan bien está probado el sistema.

Hay dos formas comunes de medirla. La **cobertura de líneas** (*line coverage*) cuenta las líneas ejecutadas. La **cobertura de ramas** (*branch coverage*), que `coverage.py` mide con `--branch`, además pide que cada `if` se haya recorrido por sus dos caminos, el verdadero y el falso. La segunda es más exigente, pero las dos tienen el mismo límite, y es el tema del laboratorio de esta sección.

```
def en_horario(inicio: time, minutos: int) -> bool:
    if inicio < ABRE or inicio >= CIERRA:
        return False
    en_almuerzo = ALMUERZO[0] <= inicio < ALMUERZO[1]
    return not en_almuerzo
```

`cobertura_enganosa.py` tiene esta función, y `test_cobertura_enganosa.py` tres pruebas que la recorren completa: 100 % de líneas y 100 % de ramas. Las tres pasan. Y la función tiene un error: una Consulta general de 30 minutos a las 11:45 termina a las 12:15, dentro del almuerzo, y `en_horario` dice que sí, porque solo mira la hora de inicio. Su parámetro `minutos` ni siquiera se usa. Ninguna de las tres pruebas preguntó por una cita que **termina** en el almuerzo.

*Diagrama: **Lo que la cobertura ve y lo que no.** Arriba, la función `en_horario` con sus cinco líneas, todas marcadas en verde («ejecutada»), y el contador «5 de 5 líneas, 2 de 2 ramas: 100 %». Abajo, una línea de tiempo del día en la clínica, de 08:00 a 17:00, con el almuerzo sombreado de 12:00 a 13:00, y las citas que prueban las tres pruebas: 07:30 (rechazada, bien), 12:15 (rechazada, bien) y 10:00 a 10:30 (aceptada, bien). En naranja, la cita que nadie probó: de 11:45 a 12:15, que cruza el borde del almuerzo y la función acepta. La nota: la cobertura dice qué líneas corrieron, no qué casos se pensaron.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html#08-diagrama-4))

La lección no es que la cobertura no sirva. Una línea que ninguna prueba ejecuta es una línea de la que no se sabe nada, y el informe la señala con su número: es un buen lugar para empezar. La lección es que **una cobertura alta no prueba que las pruebas sean buenas**, y que convertirla en meta («nadie integra código con menos de 90 %») invita a escribir pruebas que ejecutan líneas sin verificar nada. Es la **ley de Goodhart** aplicada al código: cuando una medida se vuelve un objetivo, deja de ser una buena medida. Para saber si las pruebas de verdad detectan errores existe otra técnica, que queda en las preguntas para investigar.

> **Laboratorio interactivo: Cobertura engañosa: un código con 100 % de cobertura y un error que ninguna prueba ve**
>
> Activa y desactiva las pruebas de `en_horario` y mira qué líneas pinta la cobertura y qué porcentaje marca. Después agrega casos tuyos (una hora de inicio y una duración) en la línea de tiempo del día y descubre la cita que la función acepta mal aunque la cobertura diga 100 %. Al final, cambia a la versión corregida y mira cómo cambia el veredicto de cada prueba.
>
> El código y las pruebas son los de `cap08_pruebas/cobertura_enganosa.py`. La cobertura de esta simulación cuenta las líneas que ejecutan las pruebas marcadas, como `coverage report`.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html#08-lab-2

### Práctica (en la terminal): Mide la cobertura y escribe la prueba que faltaba

Vas a medir la cobertura del capítulo, comprobar que `cobertura_enganosa.py` está al 100 % y luego escribir la prueba que encuentra su error. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `citas-ejemplo`:

```
python -m coverage run -m pytest cap08_pruebas
python -m coverage report -m --include="cap08_pruebas/*"
python -m coverage run --branch -m pytest cap08_pruebas/test_cobertura_enganosa.py
python -m coverage report -m --include="cap08_pruebas/cobertura_enganosa.py"
```

1. En el primer informe, busca `infraestructura.py` y las dos líneas que faltan (columna `Missing`); ábrelo y mira qué hay en ellas.
2. En el segundo, confirma el 100 % de `cobertura_enganosa.py`, ahora con ramas.
3. Agrega al final de `cap08_pruebas/test_cobertura_enganosa.py` esta prueba y corre `python -m pytest cap08_pruebas/test_cobertura_enganosa.py`:

```
def test_una_consulta_que_termina_en_el_almuerzo_no():
    assert en_horario(time(11, 45), 30) is False
```

4. Al terminar, borra la prueba que agregaste, para que `python -m pytest` siga en verde.

**Qué observar:** el primer informe marca `15, 56` en `infraestructura.py`: el reloj del sistema, que nadie usa, y el `print` de `AvisadorSMS`, que la prueba de punta a punta sí ejecuta en otro proceso. El segundo informe dice `100%` con las columnas `Branch` y `BrPart` en 2 y 0. La prueba nueva falla con `assert True is False`: con la cobertura al tope, faltaba el caso. En Windows las rutas del informe salen con `\`; en macOS y Linux, con `/`.

## TDD: rojo, verde y refactorizar

Hasta aquí, las pruebas se escribieron después del código. El **desarrollo guiado por pruebas** (*test-driven development*, TDD) invierte el orden: primero se escribe una prueba que falla, después el código mínimo para que pase, y al final se mejora el código con la prueba de guardia. Kent Beck lo formuló en su libro *Test-Driven Development: By Example* (2002), dentro de la Programación Extrema, y lo resumió en un ciclo de tres colores:

1. **Rojo** (*red*): escribe una prueba pequeña para el siguiente comportamiento que quieres, córrela y **mírala fallar**. Si pasa sin código nuevo, la prueba no prueba lo que crees.
2. **Verde** (*green*): escribe el código más simple que la haga pasar, aunque sea feo. Nada más.
3. **Refactorizar** (*refactor*): con todas las pruebas en verde, limpia el código (nombres, duplicación), corriendo las pruebas después de cada cambio. Las técnicas son las del capítulo 4.

*Diagrama: **El ciclo rojo, verde, refactorizar con la regla de cancelación.** Tres estaciones en círculo, unidas por flechas en el sentido del reloj. Rojo: «escribe una prueba que falla», con la prueba `cancelar 23 h 59 min antes cobra 12,5` y el resultado `NotImplementedError`. Verde: «el código mínimo que la hace pasar», con `if cita.inicio - ahora >= timedelta(hours=24): return 0.0` y `return cita.servicio.precio * 0.5`, y el resultado `3 passed`. Refactorizar: «mejora sin cambiar lo que hace», con las constantes `HORAS_SIN_CARGO = 24` y `FRACCION_DEL_CARGO = 0.5`, y el resultado, otra vez, `3 passed`. En el centro, la regla: nunca se escribe código de producción sin una prueba en rojo que lo pida. Al costado, el paso intermedio que muchos se saltan: con `return 0.0`, `1 failed, 2 passed`.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html#08-diagrama-5))

El capítulo lo practica con una regla nueva de la clínica, que agrega aquí: cancelar es gratis hasta 24 horas antes de la cita (`cancelacionSinCargoHoras` en `datos/clinica.json`) y, con menos de 24 horas, se cobra la mitad del precio del servicio. La función `cargo_por_cancelar(cita, ahora)` todavía no existe: `cancelacion.py` solo lanza `NotImplementedError`. Las pruebas ya están escritas en `rojo_cancelacion.py`, que no se llama `test_*.py` para que la suite del proyecto siga en verde mientras tanto:

```
def test_con_dos_dias_de_anticipacion_no_se_cobra():
    assert cargo_por_cancelar(CITA, datetime(2026, 12, 8, 10, 0)) == 0

def test_exactamente_24_horas_antes_todavia_no_se_cobra():
    assert cargo_por_cancelar(CITA, datetime(2026, 12, 9, 10, 0)) == 0

def test_con_menos_de_24_horas_se_cobra_la_mitad():
    assert cargo_por_cancelar(CITA, datetime(2026, 12, 9, 10, 1)) == 12.5
```

Lo que TDD cambia no es solo el orden. Escribir la prueba primero obliga a decidir **qué** debe hacer el código antes de pensar en **cómo**: ¿24 horas exactas cobran o no? La prueba del medio obliga a responderlo (no cobran) antes de escribir un solo `if`. Y el código que sale de TDD es probable por construcción: nadie escribe una función que dependa de `datetime.now()` por dentro si tuvo que escribir antes una prueba que le pasa la hora.

TDD tiene críticos serios. En 2014, David Heinemeier Hansson, el creador de Ruby on Rails, publicó «TDD is dead. Long live testing», donde sostenía que escribir siempre la prueba antes lleva a diseños con capas de más; la discusión que siguió, con Kent Beck y Martin Fowler, se publicó en una serie de conversaciones llamada «Is TDD Dead?». La conclusión práctica de muchos equipos es intermedia: TDD brilla en la lógica de negocio con reglas claras, como la cancelación, y rinde menos en la exploración, cuando todavía no se sabe qué se quiere construir.

> **Laboratorio interactivo: TDD paso a paso: escribe la prueba antes, mírala en rojo y luego en verde**
>
> Construye la regla de cancelación en ciclos. En cada paso eliges qué prueba agregar y qué versión del código escribir (desde la que no hace nada hasta la completa), y el laboratorio corre las pruebas y pinta cada una en rojo o en verde. Intenta escribir código sin una prueba en rojo que lo pida, o una prueba que pasa sin código nuevo, y mira qué te dice.
>
> Regla de la clínica: cancelar es gratis hasta 24 horas antes de la cita; con menos de 24 horas se cobra la mitad del precio. La cita es una Consulta general (25 USD) el jueves 10 a las 10:00. Simulación de `python -m pytest cap08_pruebas/rojo_cancelacion.py`.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html#08-lab-1

### Práctica (en la terminal): De rojo a verde con la regla de cancelación

Vas a hacer el ciclo completo de TDD sobre `cancelacion.py`. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `citas-ejemplo`:

```
python -m pytest cap08_pruebas/rojo_cancelacion.py
```

1. Corre el comando: es el rojo. Lee el error de cada prueba.
2. Abre `cap08_pruebas/cancelacion.py` y reemplaza la línea del `raise` por lo mínimo, `return 0.0`. Corre el comando otra vez.
3. Escribe lo justo para el verde: si `cita.inicio - ahora` es mayor o igual que `timedelta(hours=24)`, devuelve `0.0`; si no, `cita.servicio.precio * 0.5` (agrega `timedelta` al `import` de `datetime`). Corre el comando.
4. Refactoriza: dale nombre al 24 y al 0,5, corre otra vez y compara con `cap08_pruebas/cancelacion_resuelta.py`.

**Qué observar:** en el paso 1, `3 failed` con `NotImplementedError: Todavía no existe: primero la prueba (rojo_cancelacion.py).` En el paso 2, `1 failed, 2 passed`: el código que no hace nada ya pasa dos pruebas, las que esperan 0, y la que falla dice `assert 0.0 == 12.5`. Por eso hacen falta las tres. En el paso 3, `3 passed`, y en el 4 sigue igual: refactorizar no cambia el comportamiento. Si en el paso 3 escribes `>` en lugar de `>=`, la prueba de las 24 horas exactas falla: el borde se decidió en la prueba antes que en el código.

## BDD: los criterios de aceptación como pruebas ejecutables

En el capítulo 2, Elena Vidal escribió los criterios de aceptación de las historias con el formato Dado, Cuando, Entonces. El **desarrollo guiado por comportamiento** (*behavior-driven development*, BDD) da el paso siguiente: que esos mismos criterios, escritos en el lenguaje del negocio, sean las pruebas. Lo propuso Dan North en su artículo «Introducing BDD» (2006), después de notar que a muchos equipos la palabra «prueba» de TDD los confundía: lo que de verdad estaban escribiendo era una descripción del comportamiento esperado.

En BDD, un criterio se escribe como un **escenario** (*scenario*) con tres partes: **Dado** (*Given*) un contexto, **Cuando** (*When*) ocurre algo y **Entonces** (*Then*) se espera un resultado. El proyecto lo escribe en `test_aceptacion.py`:

```
Escenario: reservo con menos de 2 horas de anticipación
  Dado que son las 09:00 del martes 8 de diciembre
  Cuando pido un Control para las 10:30 de ese día
  Entonces la reserva se rechaza con el código anticipacion-insuficiente
  Y no recibo ningún aviso
```

Y la prueba sigue el escenario paso por paso, con cada frase como comentario encima de su línea:

```
def test_escenario_reservo_con_menos_de_2_horas():
    # Dado que son las 09:00 del martes 8 de diciembre
    servicio, avisos = dado_que_son_las(datetime(2026, 12, 8, 9, 0))
    # Cuando pido un Control para las 10:30 de ese día
    resultado = servicio.reservar("P-001", "control", datetime(2026, 12, 8, 10, 30))
    # Entonces la reserva se rechaza con el código anticipacion-insuficiente
    assert resultado.error.codigo == "anticipacion-insuficiente"
    # Y no recibo ningún aviso
    assert avisos.avisos == []
```

*Diagrama: **De la conversación a la prueba que se ejecuta.** De izquierda a derecha, cuatro etapas. Primera: Lucía (producto), Elena (calidad) y Bruno (desarrollo) conversan sobre la regla de las 2 horas, con un ejemplo concreto. Segunda: el escenario escrito en Dado, Cuando, Entonces, en el idioma de la clínica. Tercera: los pasos enlazados con código, cada frase con su línea de Python (en el proyecto, a mano; con pytest-bdd o behave, desde un archivo `.feature`). Cuarta: `pytest` corre el escenario y lo pinta en verde o en rojo. Una flecha de vuelta, de la cuarta a la primera: cuando el escenario falla, la conversación se retoma con el ejemplo que no funcionó.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html#08-diagrama-6))

En proyectos grandes, los escenarios viven en archivos `.feature` escritos en **Gherkin** (*Gherkin*), el lenguaje de Cucumber, la herramienta de BDD más conocida, que nació en Ruby y hoy existe para Java, JavaScript y otros lenguajes. Gherkin tiene sus palabras clave en más de setenta idiomas, español incluido (`Dado`, `Cuando`, `Entonces`). En Python, behave y pytest-bdd leen esos archivos y enlazan cada frase con una función. El proyecto no los instala, para no sumar dependencias, pero la idea es la misma: el texto de Elena es la prueba.

Lo más valioso de BDD no es la herramienta, sino la conversación. Los escenarios se escriben **antes**, entre producto, calidad y desarrollo, con ejemplos concretos («¿qué pasa si pido a las 10:30 y son las 09:00?»). En esa conversación aparecen las preguntas que nadie había hecho, como el borde de las 2 horas exactas, y salen ya convertidas en pruebas. Una herramienta de BDD sin esa conversación es solo una forma más larga de escribir pruebas.

## Calidad en el proceso, según algunos lineamientos de referencia

Las pruebas rinden cuando son parte del proceso del equipo y no un esfuerzo heroico de alguien. Estos son algunos lineamientos de referencia, reunidos de buenas prácticas públicas y reconocidas, que la reserva de citas sigue:

- **Las pruebas corren solas, en cada cambio.** Cada *pull request* dispara la **integración continua** (*continuous integration*, CI), que corre Ruff y `pytest` en una máquina limpia. Si algo falla, el cambio no se integra. Cómo se arma ese flujo está en [DevOps](https://aaramirez.github.io/devops/temario.html).
- **Nadie integra con pruebas en rojo**, y nadie las «arregla» borrándolas o marcándolas para saltarlas sin decir por qué.
- **Cada error corregido trae su prueba.** Cuando Elena encuentra un error, la primera tarea de Bruno es una prueba que lo reproduzca (en rojo); después, el arreglo (verde). Así ese error no vuelve.
- **La cobertura es una señal, no una meta.** El informe se mira en cada revisión para encontrar código que nadie ejecuta; un porcentaje alto no reemplaza la pregunta «¿qué casos faltan?».
- **Las pruebas inestables se atienden.** Una **prueba inestable** (*flaky test*) pasa y falla sin que cambie el código, casi siempre por la hora real, el orden de ejecución o la red. Se aísla y se corrige pronto, porque un equipo que se acostumbra a ignorar rojos deja de ver los verdaderos.
- **Las pruebas se revisan como el código.** En la revisión de una *pull request* (capítulo 10), Elena mira si las pruebas prueban lo que dicen: nombres claros, bordes cubiertos, nada de `assert True`.
- **Terminado incluye probado.** La definición de terminado del equipo (capítulo 10) dice que una historia está terminada cuando sus criterios de aceptación corren como pruebas y pasan.

Las herramientas concretas de cada plataforma (las pruebas de componentes y de navegador en el frontend, las de contrato y de carga en el backend, las de dispositivos en móviles) están en [Frontend](https://aaramirez.github.io/frontend/temario.html), [Backend y APIs](https://aaramirez.github.io/backend/temario.html) y [Aplicaciones móviles](https://aaramirez.github.io/aplicaciones-moviles/temario.html). La metodología es la de este capítulo.

> **En la práctica.** En el proyecto `citas-ejemplo`, todo el capítulo cabe en una línea: `python -m pytest` desde la raíz corre las pruebas de todos los capítulos en un par de segundos, y `ruff check .` revisa el estilo. Son los dos comandos que correría la integración continua antes de aceptar cualquier cambio de Bruno. Los archivos `rojo_*.py` quedan fuera a propósito: son ejercicios que deben fallar, y el `README.md` de cada capítulo dice cómo correrlos.

## Lo que te llevas

**Escribir la prueba que falla antes del código que la hace pasar.** El problema era cambiar código que funciona sin romperlo, y la respuesta son las pruebas automáticas: una red que avisa en segundos cuando algo deja de funcionar. La pirámide dice dónde poner el esfuerzo: muchas unitarias, rápidas y precisas, menos de integración y pocas de punta a punta. Una buena prueba unitaria prepara, actúa y verifica, y es rápida, independiente y repetible, para lo cual los dobles (stub, fake, spy, mock) reemplazan el reloj, el disco y el aviso. La cobertura señala lo que nadie ejecuta, pero un 100 % no prueba que las pruebas piensen en los casos correctos. TDD invierte el orden (rojo, verde, refactorizar) y obliga a decidir qué debe hacer el código antes de cómo, y BDD convierte los criterios de aceptación de la conversación en pruebas que se ejecutan. En el capítulo siguiente, las decisiones dejan de ser sobre una función y pasan a ser sobre el sistema entero: la arquitectura.

## Pruébate

### Pruébate

- **¿Por qué la pirámide pone más pruebas unitarias que de punta a punta?**
  Respuesta: Porque las unitarias son rápidas, baratas de mantener y precisas al fallar, y las de punta a punta son lentas, frágiles y difíciles de diagnosticar. Cada error se prueba en el nivel más bajo que pueda detectarlo; las de punta a punta se reservan para lo que solo ellas comprueban.
- **¿Qué hace que una prueba que usa `datetime.now()` no sea repetible, y cómo lo resuelve el capítulo?**
  Respuesta: Su resultado depende del momento en que se corre: la regla de las 2 horas pasa en la mañana y falla en la tarde. El servicio recibe el reloj desde afuera y las pruebas le pasan un `RelojFijo`, un stub que siempre da la misma hora.
- **¿En qué se diferencian un spy y un mock?**
  Respuesta: Los dos registran llamadas, pero el spy solo las anota y la prueba las revisa después con sus propios `assert`, mientras que el mock trae la expectativa incluida y verifica él mismo (por ejemplo, con `assert_called_once_with`).
- **¿Por qué `cobertura_enganosa.py` tiene 100 % de cobertura y un error?**
  Respuesta: Porque la cobertura mide qué líneas se ejecutaron, no qué casos se probaron. Las tres pruebas recorren todas las líneas y ramas, pero ninguna prueba una cita que empieza antes del almuerzo y termina dentro, que es justo el caso que la función acepta mal.
- **En TDD, ¿por qué hay que ver la prueba en rojo antes de escribir el código?**
  Respuesta: Para comprobar que la prueba de verdad prueba algo. Si pasa sin código nuevo, o mide otra cosa o el comportamiento ya existía.
- **¿Qué tiene que ver un escenario Dado, Cuando, Entonces con una prueba?**
  Respuesta: En BDD son lo mismo: el escenario, escrito en el idioma del negocio, se enlaza paso a paso con código y se ejecuta. El criterio de aceptación deja de ser un documento y pasa a ser una prueba que pasa o falla.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las pruebas de mutación y cómo responden a la pregunta que la cobertura no puede responder?
   Pista: busca «mutation testing mutmut», «PIT mutation testing».
2. ¿Qué son las pruebas basadas en propiedades y qué habría encontrado una herramienta como Hypothesis en `en_horario`?
   Pista: busca «property-based testing Hypothesis Python».
3. ¿Qué es una prueba de contrato entre un frontend y un backend, y en qué piso de la pirámide quedaría?
   Pista: busca «consumer-driven contract testing Pact».
4. ¿Qué son los *fixtures* de pytest y en qué se diferencian de una función auxiliar como `nuevo_servicio()`?
   Pista: busca «pytest fixtures scope».
5. ¿Por qué `coverage` no mide lo que se ejecuta en otro proceso, y qué hay que configurar para que lo haga?
   Pista: busca «coverage.py subprocess measurement».

## Para saber más

### Para saber más

- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) · el artículo de Ham Vocke en el sitio de Martin Fowler que recorre la pirámide con ejemplos de cada piso, en inglés
- [Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html) · el artículo de Martin Fowler sobre los dobles de prueba de Meszaros y las escuelas clásica y mockista, en inglés
- [Canon TDD](https://tidyfirst.substack.com/p/canon-tdd) · Kent Beck explica, veinte años después de su libro, cómo es el ciclo de TDD y qué malentendidos tiene, en inglés
- [Introducing BDD](https://dannorth.net/introducing-bdd/) · el artículo de Dan North que propuso el desarrollo guiado por comportamiento y el formato Dado, Cuando, Entonces, en inglés
- [unittest.mock](https://docs.python.org/3/library/unittest.mock.html) · la documentación oficial de los mocks de la biblioteca estándar de Python, en inglés
- [Coverage.py](https://coverage.readthedocs.io/) · la documentación de la herramienta de cobertura del proyecto, con la medición de ramas y de subprocesos, en inglés
