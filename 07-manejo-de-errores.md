---
titulo: "Manejo de errores: excepciones y el patrón Result"
curso: "Ingeniería de software"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Manejo de errores: excepciones y el patrón Result

*Una reserva de citas puede fallar de dos maneras muy distintas: porque la regla dice que no (el paciente pidió un sábado, o ya tiene cita ese día) o porque algo se rompió (la base de datos no responde). Este capítulo separa esos dos mundos, muestra cómo viaja un error con excepciones y con el patrón Result, en Python y en otros cuatro lenguajes, nombra los antipatrones que esconden los errores y termina con errores que se pueden rastrear: un código estable, un mensaje para cada quien y un traceId que une la respuesta con el registro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html.

## Errores esperados (de negocio) e inesperados (de sistema)

Hasta aquí, la reserva de citas de Clínica Ejemplo ha crecido por el camino bueno: Lucía Paredes priorizó las historias, Bruno Salas escribió el código con nombres claros y con patrones, y la reserva funciona cuando todo sale bien. Pero Elena Vidal, la analista de calidad, abre el formulario y en cinco minutos encuentra diez maneras de que algo salga mal. Un paciente pide una cita para el sábado. Otro pide para dentro de media hora. Otro ya tiene una cita ese día. Y una tarde, sin que nadie toque nada, la base de datos deja de responder.

> **Imagínalo así.** Piensa en la recepcionista de la clínica atendiendo el teléfono. Si un paciente pide cita para el sábado, ella no se asusta: le dice «los sábados no atendemos; ¿le sirve el lunes?». Es una respuesta prevista, con una salida para el paciente. Pero si se va la luz y la computadora se apaga en medio de la llamada, eso no es una regla de la clínica: es un problema que ella no puede resolver, y lo que hace es otra cosa: anota el número del paciente, avisa a quien arregla las computadoras y promete llamar de vuelta. Las dos son «errores», pero se atienden de forma distinta y las resuelven personas distintas.

En el software pasa lo mismo, y conviene darles nombre desde el principio. Un **error esperado** (*expected error*), también llamado **error de negocio** (*domain error* o *business error*), es un resultado previsto de la operación: la regla dice que no, y el sistema funciona perfectamente al decirlo. Un **error inesperado** (*unexpected error*), o **error de sistema** (*system error*), es una falla del entorno o del propio programa: un disco lleno, una red caída, un campo mal escrito en el código. El primero es parte de lo que el programa hace; el segundo, algo que le pasa.

| En la reserva de citas | ¿Qué tipo? | Quién lo resuelve | Qué recibe el paciente |
|---|---|---|---|
| Pide un sábado, o a las 12:30 (almuerzo) | esperado | el paciente, eligiendo otra hora | un mensaje claro y la regla |
| Pide con menos de 2 horas de anticipación | esperado | el paciente | un mensaje claro y la regla |
| Ya tiene una cita ese día | esperado | el paciente | un mensaje claro |
| No queda ningún consultorio libre a esa hora | esperado | el paciente | un mensaje y otra hora |
| La base de datos no responde | inesperado | operación, después | un mensaje genérico y un número para reclamar |
| `KeyError` por un campo mal escrito en el código | inesperado (un *bug*) | Bruno, corrigiendo el código | un mensaje genérico y un número para reclamar |

La tabla tiene una consecuencia práctica que recorre todo el capítulo: **los errores esperados se manejan cerca de donde ocurren y se le explican al usuario; los inesperados se dejan subir hasta un solo lugar, el borde del sistema, que los registra completos y responde con un mensaje genérico**. Mezclarlos es el origen de casi todos los problemas que siguen: tratar una regla de negocio como una catástrofe (el programa se cae porque alguien pidió un sábado) o tratar una catástrofe como una regla de negocio (el paciente lee «ese horario no está disponible» cuando en realidad la base de datos está caída y nadie se entera).

*Diagrama: **Dos familias de errores en la reserva de citas.** A la izquierda, en verde, los errores esperados, con su código estable: `fuera-de-horario`, `anticipacion-insuficiente`, `paciente-con-cita`, `sin-consultorio-libre` y `servicio-desconocido`; debajo, cómo se atienden: cerca de donde ocurren, con un mensaje para el paciente y una respuesta 409 o 422. A la derecha, en naranja, los inesperados: la base de datos caída, el disco lleno, un `KeyError` en el código; debajo, cómo se atienden: suben hasta el borde, se registran completos con su `traceId` y el paciente recibe un 500 con un mensaje genérico. En el centro, la pregunta que los separa: «¿el usuario puede hacer algo distinto para que funcione?».* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html#07-diagrama-1))

La pregunta del centro de la figura es la prueba más útil. Si el usuario puede corregir algo (elegir otra hora, otro servicio, otro día), el error es esperado y merece un mensaje que lo diga. Si no puede hacer nada, porque el problema está del lado del sistema, el error es inesperado y lo que necesita es una disculpa y una forma de reclamar. Hay casos de frontera: un proveedor de mensajes de texto que tarda mucho es inesperado, pero tan frecuente que se planifica (se reintenta más tarde y la cita no se pierde). El laboratorio de esta sección tiene varios de esos casos.

> **Laboratorio interactivo: ¿Esperado o inesperado? Clasifica errores y elige cómo manejar cada uno**
>
> Para cada error de la reserva de citas, decide si es esperado o inesperado. El laboratorio te dice si acertaste, cómo se maneja (con Result y un mensaje, o con una excepción que sube al borde), qué código de estado HTTP recibe el paciente y por qué. Mira con atención el error de programación y los dos pacientes que piden el último consultorio a la vez.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html#07-lab-2

## Excepciones: lanzar, propagar y atrapar

La forma más común de señalar un error en Python, Java, C#, JavaScript y Kotlin es la **excepción** (*exception*): un objeto que describe lo que salió mal y que, al **lanzarse** (*raise* en Python, *throw* en los demás), interrumpe el flujo normal del programa. La función que lanza deja de ejecutarse en esa línea, y la excepción **se propaga** (*propagates*): sube a la función que la llamó, y a la que llamó a esa, hasta que alguna la **atrapa** (*catch*) con un bloque `try`/`except`. Si ninguna la atrapa, el programa se detiene e imprime la **traza de la pila** (*stack trace*), la lista de llamadas por las que pasó.

En el proyecto, la versión con excepciones de la reserva lanza `ReservaRechazada` en cada regla:

```
class ReservaRechazada(Exception):
    def __init__(self, codigo: str, mensaje: str) -> None:
        super().__init__(mensaje)
        self.codigo = codigo
        self.mensaje = mensaje

def reservar(clinica, agenda, paciente, codigo_servicio, inicio, ahora) -> Cita:
    servicio = clinica.servicios.get(codigo_servicio)
    if servicio is None:
        raise ReservaRechazada("servicio-desconocido", f"No existe el servicio «{codigo_servicio}».")
    ...
    if inicio - ahora < timedelta(hours=clinica.anticipacion_horas):
        raise ReservaRechazada("anticipacion-insuficiente", "Las citas se reservan con al menos 2 horas…")
    ...
    agenda.guardar(cita)      # si la base de datos se cae, de aquí sale un ConnectionError
    return cita
```

Y quien la llama decide dónde atraparla:

```
try:
    cita = reservar(clinica, agenda, "P-002", "consulta", martes_11_45, ahora)
    print(f"Reservada en {cita.consultorio}")
except ReservaRechazada as e:
    print(f"No se pudo: {e.mensaje} ({e.codigo})")
```

*Diagrama: **Una excepción sube por la pila de llamadas.** Cuatro participantes de izquierda a derecha: el formulario, `atender_reserva()` (el borde), `reservar()` y `agenda.guardar()`. El tiempo corre hacia abajo. ① El formulario envía la petición. ② El borde llama a `reservar()`. ③ `reservar()` revisa las reglas y llama a `guardar()`. ④ `guardar()` lanza `ConnectionError`: la flecha naranja sube saltándose el resto de `reservar()`, que no tiene un `except` para ese error, y llega al `try` del borde. ⑤ El borde lo registra con su `traceId` y responde 500. A la derecha, una nota: cada función que no atrapa la excepción simplemente se interrumpe; nadie escribe código para «pasarla hacia arriba».* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html#07-diagrama-2))

Esa es la gran virtud de las excepciones: las funciones del medio no tienen que hacer nada para que el error llegue a quien sabe qué hacer con él. `reservar()` no menciona `ConnectionError` en ningún lado, y aun así el error llega al borde. Python agrega tres piezas que conviene conocer:

- `else` y `finally`: el bloque `else` de un `try` corre solo si no hubo excepción, y `finally` corre siempre, haya o no error. Este último sirve para cerrar archivos y conexiones; hoy se usa más `with`, que hace lo mismo con menos código.
- `raise … from …`: al atrapar un error y lanzar otro más significativo, `raise ReservaRechazada(...) from error` guarda el original como causa. La traza muestra los dos, con la frase «The above exception was the direct cause of the following exception». Es el **encadenamiento de excepciones** (*exception chaining*), que llegó en Python 3.0 con el PEP 3134.
- **Pedir perdón en lugar de permiso**: el estilo de Python prefiere intentar la operación y atrapar el error (*EAFP*, *easier to ask for forgiveness than permission*) en lugar de comprobar todo antes (*LBYL*, *look before you leap*). Abrir un archivo y atrapar `FileNotFoundError` evita la carrera entre «¿existe?» y «ábrelo».

La gran debilidad está en la firma. `def reservar(...) -> Cita` promete una cita y no dice que puede fallar, ni de cuántas maneras. Quien la llama tiene que leer la documentación, o el código, para saber que existe `ReservaRechazada`. Si se olvida del `try`, nada se lo recuerda: el programa funciona hasta el día en que un paciente pide un sábado y la excepción llega hasta arriba sin que nadie la espere.

Java intentó resolverlo desde su primera versión, de 1996, con las **excepciones verificadas** (*checked exceptions*): una función que puede lanzar `IOException` tiene que declararlo con `throws IOException`, y el compilador obliga a quien la llama a atraparla o a declararla también. La idea es la misma de este capítulo, el error dentro del contrato, pero en la práctica muchos programadores terminaron envolviéndolas en excepciones no verificadas para no escribir `throws` en cien firmas, y los lenguajes que vinieron después (C#, Kotlin, Scala) decidieron no tenerlas. El patrón Result, más adelante, es otra forma de llegar al mismo lugar.

## Los antipatrones: tragarse el error y el `catch` que todo lo atrapa

Un **antipatrón** (*anti-pattern*) es una solución que parece razonable, se repite mucho y trae más problemas de los que resuelve. En el manejo de errores hay dos que aparecen en casi todos los proyectos, y los dos esconden el error en lugar de manejarlo.

El primero es **tragarse el error** (*swallowing the exception*): atraparlo y no hacer nada. En el proyecto, `antipatrones.py` lo tiene así:

```
def guardar_tragando(agenda, cita) -> str:
    try:
        agenda.guardar(cita)
    except Exception:
        pass  # «ya lo veremos después»
    return "Reserva confirmada"
```

Con la base de datos caída, la función responde «Reserva confirmada». El paciente se va tranquilo, llega el martes a las 10:00 y no tiene cita. Nadie en la clínica sabe por qué, porque el error no quedó en ningún registro. Es el peor resultado posible: un error de sistema convertido en un dato falso.

El segundo es el **`catch` que todo lo atrapa**, al que algunos llaman con humor *Pokémon exception handling* («hay que atraparlos a todos»): un `except Exception` (o, peor, un `except:` sin nada, que atrapa hasta el Ctrl+C) alrededor de una operación grande, con un único mensaje para todo:

```
def reservar_atrapando_todo(clinica, agenda, paciente, codigo_servicio, inicio, ahora) -> str:
    try:
        reservar(clinica, agenda, paciente, codigo_servicio, inicio, ahora)
        return "Reserva confirmada"
    except Exception:
        return "Ese horario no está disponible"
```

La demo del proyecto lo prueba con dos errores que no tienen nada en común: un servicio mal escrito (`vacunacion` en lugar de `vacuna`) y la base de datos caída. Los dos responden «Ese horario no está disponible». El paciente prueba otra hora, y otra, y nunca va a funcionar. Y si mañana Bruno introduce un error de programación dentro de `reservar()`, también se disfraza de «horario no disponible».

*Diagrama: **Tres formas de atrapar el mismo error, y lo que ve cada quien.** Tres filas. Primera, «tragarse el error» (`except Exception: pass`): el paciente ve «Reserva confirmada», el registro queda vacío y la cita no existe; marca naranja. Segunda, «atrapar todo» (`except Exception: return "no disponible"`): el paciente ve un mensaje equivocado, el registro queda vacío y el error real queda escondido; marca naranja. Tercera, «atrapar lo esperado cerca, lo inesperado en el borde»: el paciente ve un mensaje correcto o un 500 con su `traceId`, el registro tiene la traza completa con el mismo `traceId`, y el error se puede encontrar; marca verde.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html#07-diagrama-3))

La regla que evita los dos es simple de decir: **atrapa solo lo que sabes manejar, y solo donde sabes qué hacer con ello**. `except ReservaRechazada` cerca del formulario está bien, porque ahí se sabe qué decirle al paciente. `except Exception` está bien en un solo lugar, el borde, y solo si registra el error completo y responde que algo falló. En medio, lo correcto casi siempre es no atrapar nada. Hay otros antipatrones vecinos: registrar el error y volver a lanzarlo en cada capa (el mismo error aparece cinco veces en el registro), lanzar uno nuevo sin `from` (se pierde la causa) y usar excepciones para el flujo normal (lanzar `Encontrado` para salir de un bucle).

Lo bueno es que estos antipatrones se detectan solos. **Ruff**, el revisor de estilo (*linter*) que el curso usa desde el capítulo 4, tiene reglas para ellos: `E722` marca el `except:` sin tipo, `BLE001` el `except Exception` amplio y `S110` el `try`/`except`/`pass`.

### Práctica (en la terminal): Deja que Ruff encuentre los antipatrones

Vas a pedirle a Ruff que revise el capítulo sin respetar los comentarios `# noqa` que lo silencian. Necesitas el proyecto `citas-ejemplo` con su entorno virtual activado (la instalación está en la práctica de la sección «El patrón Result»). Desde la carpeta `citas-ejemplo`:

```
ruff check cap07_manejo_de_errores
ruff check cap07_manejo_de_errores --ignore-noqa
```

1. El primer comando debería decir `All checks passed!`.
2. Lee los avisos del segundo: el código de la regla, el archivo y la línea.
3. Abre `cap07_manejo_de_errores/antipatrones.py` y `manejador.py` en las líneas que señala.

**Qué observar:** sin los `noqa`, Ruff marca cuatro lugares: `S110` y `BLE001` en `guardar_tragando`, `BLE001` en `reservar_atrapando_todo` y `BLE001` en `manejador.py`. Los tres primeros son los antipatrones de esta sección. El cuarto es el único `except Exception` justificado: el del borde, que registra el error con su `traceId` y responde 500. El comentario `# noqa: BLE001` que lo acompaña explica por qué; así, quien lea el código sabe que alguien lo pensó, y Ruff sigue vigilando el resto del proyecto.

## El patrón Result: el error como valor de retorno

Las excepciones dejan el error fuera de la firma. El **patrón Result** (*Result pattern*) lo mete adentro: la función no lanza nada, sino que **devuelve** uno de dos valores, el bueno o el error, y quien la llama tiene que mirar cuál le tocó antes de seguir. El error deja de ser un salto en el flujo y pasa a ser un dato más, igual que la cita.

> **Imagínalo así.** Es la diferencia entre una alarma de incendios y un sobre con dos ventanillas. La alarma (la excepción) suena y todos salen corriendo, estén donde estén, hasta el punto de reunión. El sobre (el Result) llega a tu escritorio con una de dos cosas adentro: la cita confirmada o una nota que dice por qué no se pudo. No puedes usar la cita sin abrir el sobre, y al abrirlo ves cuál de las dos trae.

En el curso [TypeScript, cap. 5 «Uniones, estrechamiento y uniones discriminadas»](https://aaramirez.github.io/typescript/05-uniones.html), el Result es una unión discriminada por el campo `ok`, y en el [cap. 6 «Genéricos»](https://aaramirez.github.io/typescript/06-genericos.html) se vuelve genérico: `Resultado<T, E = ErrorApi>`, que es `{ ok: true; valor: T }` o `{ ok: false; error: E }`, con un `ErrorApi` que trae `mensaje` y `traceId`. En Python, el proyecto lo escribe con dos clases inmutables y el mismo vocabulario:

```
@dataclass(frozen=True)
class Ok(Generic[T]):
    valor: T

@dataclass(frozen=True)
class Err(Generic[E]):
    error: E

Resultado = Ok[T] | Err[E]

@dataclass(frozen=True)
class ErrorReserva:
    codigo: str      # estable: "fuera-de-horario", "paciente-con-cita"…
    mensaje: str     # para el paciente
```

Cada regla de la reserva devuelve un `Resultado`, y la firma lo dice: `revisar_anticipacion(...) -> Resultado[datetime, ErrorReserva]`. La función principal revisa cada paso y se detiene en el primer `Err`:

```
def reservar(clinica, agenda, paciente, codigo_servicio, inicio, ahora) -> Resultado[Cita, ErrorReserva]:
    r_servicio = buscar_servicio(clinica, codigo_servicio)
    if isinstance(r_servicio, Err):
        return r_servicio
    servicio = r_servicio.valor

    r_horario = revisar_horario(clinica, servicio, inicio)
    if isinstance(r_horario, Err):
        return r_horario
    ...
    cita = Cita(paciente, servicio, r_consultorio.valor, inicio)
    agenda.guardar(cita)      # un error inesperado aquí sigue siendo una excepción
    return Ok(cita)
```

Y quien la usa abre el sobre con `match`, la **coincidencia de patrones estructural** (*structural pattern matching*) que Python tiene desde la versión 3.10:

```
match reservar(clinica, agenda, "P-001", "consulta", martes_10, ahora):
    case Ok(cita):
        print(f"Reservada en {cita.consultorio}")
    case Err(error):
        print(f"No se pudo: {error.mensaje} ({error.codigo})")
```

*Diagrama: **La reserva como dos vías de tren.** De izquierda a derecha, cuatro estaciones: `buscar_servicio`, `revisar_horario`, `revisar_anticipacion` y `elegir_consultorio`. Arriba corre la vía verde, la de `Ok`: el valor pasa de una estación a la siguiente hasta `Ok(cita)`. Abajo corre la vía naranja, la de `Err`. De cada estación sale un desvío hacia abajo: en este dibujo, `revisar_horario` desvía con `Err(fuera-de-horario)` y desde ahí el error sigue por la vía de abajo sin pasar por las estaciones restantes, que quedan atenuadas, hasta la salida. Debajo, la regla: una vez en la vía del error, no se vuelve; y fuera del tren, en una caja aparte, el `ConnectionError` de `guardar()`, que no viaja por ninguna vía porque es inesperado.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html#07-diagrama-4))

La imagen de las dos vías tiene nombre: Scott Wlaschin la llamó **programación orientada a vías de tren** (*railway oriented programming*) en una charla de 2014 sobre F#, y él mismo escribió después un artículo, «Against Railway-Oriented Programming», para advertir que no conviene meter cada error del programa en las vías. El proyecto tiene la pieza que la hace explícita, `encadenar(r, paso)`: si `r` es `Ok`, aplica el paso siguiente; si es `Err`, lo deja pasar sin tocarlo. Otros lenguajes la llaman `and_then`, `flatMap` o `bind`.

Fíjate en la última línea del código: `agenda.guardar(cita)` puede lanzar `ConnectionError`, y el Result no lo atrapa. Es a propósito. **Result es para los errores esperados**, los que son parte del contrato; los inesperados siguen siendo excepciones y suben al borde. Meter la base de datos caída dentro de `Err` obligaría a cada función del camino a mirar un error del que no puede hacer nada. La división de trabajo queda así:

| Si el error es… | Úsalo así | Lo maneja |
|---|---|---|
| esperado, de negocio | `Err(ErrorReserva(codigo, mensaje))` en la firma | quien llama, cerca: le explica al paciente |
| inesperado, de sistema o un *bug* | una excepción que nadie atrapa en el medio | el borde: registra con `traceId` y responde 500 |

Python, a diferencia de TypeScript, Rust o Kotlin, **no obliga** a abrir el sobre. Nada impide escribir `reservar(...).valor` sin mirar si es `Ok`: con un `Err` sale un `AttributeError` en tiempo de ejecución. Un revisor de tipos como mypy o Pyright marca algunos de esos descuidos, pero la protección es más débil que en un lenguaje con compilador. Por eso, en Python, el Result funciona mejor cuando lo acompañan pruebas que recorren cada `Err`, que es lo que hace el capítulo siguiente.

> **Laboratorio interactivo: El mismo flujo de reserva con `try`/`catch` y con Result: falla un paso y sigue el camino del error en cada versión**
>
> Elige qué paso de la reserva falla (ninguno, el servicio, el horario, la anticipación, el consultorio o la base de datos) y mira, lado a lado, por dónde viaja el error en la versión con excepciones y en la versión con Result: qué líneas se ejecutan, cuáles se saltan, quién lo atrapa y qué respuesta recibe el paciente. Después marca «olvidar el try» o «olvidar revisar el Err» y mira qué pasa en cada versión cuando alguien se descuida.
>
> Un paciente pide un Control para el martes 8 de diciembre a las 10:00; «ahora» es el lunes a las 08:00. Simulación de las dos versiones del proyecto (`reserva_excepciones.py` y `reserva_result.py`), con el borde de `manejador.py`.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html#07-lab-1

### Práctica (en la terminal): Las dos versiones de la reserva, y qué pasa si nadie mira el Err

Vas a descargar el proyecto de ejemplo, correr la demo del capítulo y sus pruebas, y luego romper a propósito la versión con Result. Si ya tienes `citas-ejemplo` con su entorno virtual desde un capítulo anterior, actívalo y empieza por la línea de la demo.

```
# Windows (PowerShell)
curl.exe -L -o citas-ejemplo.zip https://aaramirez.github.io/desarrollo-de-aplicaciones/citas-ejemplo.zip
tar -xf citas-ejemplo.zip
cd citas-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m cap07_manejo_de_errores.demo
python -m pytest cap07_manejo_de_errores

# macOS y Linux
curl -L -o citas-ejemplo.zip https://aaramirez.github.io/desarrollo-de-aplicaciones/citas-ejemplo.zip
unzip citas-ejemplo.zip
cd citas-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m cap07_manejo_de_errores.demo
python -m pytest cap07_manejo_de_errores
```

1. En la salida de la demo, compara el bloque «Con Result» con «Con excepciones»: son los mismos casos y los mismos códigos.
2. Las pruebas deberían terminar con `21 passed`.
3. Abre `cap07_manejo_de_errores/reserva_result.py` y borra (o comenta) las dos líneas que revisan `r_horario`: el `if isinstance(r_horario, Err):` y su `return`. Guarda y corre otra vez las pruebas.
4. Al terminar, deshaz el cambio.

**Qué observar:** sin ese `if`, Python no se queja al cargar el archivo: el `Err` del horario queda guardado en una variable que nadie mira y la reserva sigue. Fallan cuatro pruebas (`4 failed, 17 passed`): la consulta de las 11:45, la de las 16:45, el control del sábado y la del borde, que esperaba un 422 para un control a las 12:30. Todas esas citas ahora se reservan. El lenguaje no te obligó a abrir el sobre; te avisaron las pruebas. En TypeScript o en Rust, leer el valor sin mirar el caso es un error de compilación.

## Result en distintos lenguajes: Rust, Go, TypeScript y Kotlin

La idea del error como valor no la inventó nadie de golpe: viene de los lenguajes funcionales (Haskell tiene `Either` desde los años noventa) y hoy está, con distintos nombres, en casi todos los lenguajes modernos. Mira la misma regla, «se reserva con al menos 2 horas de anticipación», en cuatro de ellos. Los fragmentos son para leer; cada lenguaje se aprende en su curso: [Rust](https://aaramirez.github.io/rust/temario.html), [Go](https://aaramirez.github.io/go/temario.html), [TypeScript](https://aaramirez.github.io/typescript/temario.html), y Kotlin aparece en [Aplicaciones móviles](https://aaramirez.github.io/aplicaciones-moviles/temario.html).

**Rust** tiene `Result<T, E>` en su biblioteca estándar desde la versión 1.0 (2015), y no tiene excepciones para los errores esperados. El compilador avisa si un `Result` se ignora, y el operador `?`, estable desde Rust 1.13 (noviembre de 2016), hace en un carácter lo que en Python ocupa dos líneas: si es `Err`, devuelve el error; si es `Ok`, saca el valor.

```
fn revisar_anticipacion(inicio: Hora, ahora: Hora) -> Result<Hora, ErrorReserva> {
    if inicio - ahora < Duracion::horas(2) {
        return Err(ErrorReserva::AnticipacionInsuficiente);
    }
    Ok(inicio)
}

fn reservar(pedido: Pedido, ahora: Hora) -> Result<Cita, ErrorReserva> {
    let servicio = buscar_servicio(&pedido.servicio)?;     // si es Err, sale aquí
    revisar_anticipacion(pedido.inicio, ahora)?;
    Ok(Cita::nueva(pedido, servicio))
}
```

**Go** no tiene excepciones para el flujo normal ni un tipo Result: una función devuelve **dos valores**, el resultado y un `error`, y la convención es revisar el segundo inmediatamente. Es el patrón Result sin la unión: nada impide leer el primer valor sin mirar el segundo, pero la costumbre (y las herramientas de revisión) lo vuelven muy visible. Desde Go 1.13 (2019), un error puede envolver a otro con `%w`, y `errors.Is` pregunta por la causa.

```
var ErrAnticipacion = errors.New("anticipacion-insuficiente")

func revisarAnticipacion(inicio, ahora time.Time) (time.Time, error) {
    if inicio.Sub(ahora) < 2*time.Hour {
        return time.Time{}, ErrAnticipacion
    }
    return inicio, nil
}

cita, err := reservar(pedido, ahora)
if errors.Is(err, ErrAnticipacion) {
    // explicarle la regla al paciente
}
```

**TypeScript** lo arma con una unión discriminada, como se vio arriba; el compilador no deja leer `valor` sin preguntar antes por `ok`. Para no escribirlo a mano hay bibliotecas como neverthrow, que agregan `andThen` y `map`.

```
function revisarAnticipacion(inicio: Date, ahora: Date): Resultado<Date> {
  if (inicio.getTime() - ahora.getTime() < 2 * 3_600_000) {
    return { ok: false, error: { mensaje: 'Se reserva con 2 horas de anticipación.', traceId } };
  }
  return { ok: true, valor: inicio };
}
```

**Kotlin** no tiene excepciones verificadas, y ofrece dos caminos. Su biblioteca estándar trae `Result<T>` desde la versión 1.3 (2018), pensado sobre todo para envolver excepciones con `runCatching`. Para los errores de negocio, lo habitual es una **clase sellada** (*sealed class*), una jerarquía cerrada que el compilador conoce completa, de modo que un `when` sin todos los casos no compila.

```
sealed interface Reserva {
    data class Confirmada(val cita: Cita) : Reserva
    data class Rechazada(val codigo: String, val mensaje: String) : Reserva
}

when (val r = reservar(pedido, ahora)) {
    is Reserva.Confirmada -> mostrar(r.cita)
    is Reserva.Rechazada  -> avisar(r.mensaje)
}
```

*Diagrama: **El error como valor en cinco lenguajes.** Una tabla de cinco filas (Python, Rust, Go, TypeScript y Kotlin) y cuatro columnas. «Cómo se escribe»: `Ok | Err` con dataclasses; `Result<T, E>`; dos valores `(T, error)`; unión `{ ok: true } | { ok: false }`; clase sellada o `Result<T>`. «Cómo se propaga»: `if isinstance(r, Err): return r`; el operador `?`; `if err != nil { return err }`; `if (!r.ok) return r`; `when` o `getOrElse`. «¿Obliga a mirar el error?»: no (las pruebas avisan); sí, el compilador avisa si se ignora; por costumbre y herramientas; sí, para leer el valor; sí, con `when` exhaustivo. «Desde»: Python 3.10 (`match`); Rust 1.0 (2015), `?` en 1.13; Go 1 (2012), `%w` en 1.13; uniones en TypeScript 2.0 (2016); Kotlin 1.3 (2018).* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html#07-diagrama-5))

La tabla muestra una tendencia clara: los lenguajes diseñados en los últimos quince años tratan los errores esperados como valores y dejan las excepciones (o el `panic` de Rust y Go) para lo que de verdad no debería pasar. Swift agregó su propio `Result` en la versión 5 (2019) por la misma razón. Python y Java, más viejos, siguen siendo lenguajes de excepciones; en ellos, el Result es una disciplina del equipo, no una obligación del compilador.

## Errores que se pueden rastrear: mensajes, códigos y un identificador de traza

Un error bien manejado todavía puede ser un error inútil. «Algo salió mal» no le sirve al paciente, ni a quien atiende el teléfono, ni a Bruno cuando le toca investigar. Un error útil tiene tres partes, y cada una es para alguien distinto.

**El mensaje es para una persona.** Para el paciente, en su idioma, sin jerga, y con lo que puede hacer: «La clínica atiende de lunes a viernes, de 08:00 a 17:00, sin citas de 12:00 a 13:00». Nunca con detalles internos: ni la traza, ni el nombre de la tabla, ni el texto de la excepción de la base de datos, que además de no servirle le muestra a un atacante cómo está hecho el sistema. Cómo se protege eso a fondo está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).

**El código es para un programa.** El mensaje puede cambiar (otra redacción, otro idioma) y el código no: `fuera-de-horario` significa lo mismo hoy y en tres años. Por eso el frontend decide qué mostrar según el código, y no buscando palabras dentro del mensaje. Los lineamientos REST de referencia que usa la biblioteca escriben los códigos en minúsculas con guiones, igual que la tarea `tarea-no-encontrada` de Aplicaciones web.

**El identificador de traza es para encontrar el caso.** Un **traceId** (*trace identifier*, identificador de traza) es un valor único, generado al recibir cada petición, que viaja en la respuesta y queda escrito en cada línea del **registro** (*log*) del servidor que tenga que ver con ella. Cuando el paciente llama y dice «me salió un error», quien lo atiende le pide el número que aparece en pantalla, y con ese número Bruno encuentra en el registro, entre millones de líneas, exactamente lo que pasó.

En el proyecto, `manejador.py` es el borde que arma las tres partes. Una reserva rechazada y una con la base de datos caída responden así (la segunda línea de cada par es el cuerpo JSON):

```
422 {"error": {"codigo": "fuera-de-horario", "mensaje": "La clínica atiende de lunes a viernes, de 08:00 a 17:00, sin citas de 12:00 a 13:00."}, "traceId": "f38b2ffc80a4df5a"}

[registro] ERROR traceId=a5aec7978306d03b la reserva falló por un error inesperado
    ConnectionError: la base de datos no responde (tiempo de espera agotado)
500 {"error": {"codigo": "error-interno", "mensaje": "Ocurrió un error inesperado. Intenta más tarde."}, "traceId": "a5aec7978306d03b"}
```

Es el mismo sobre que usan Aplicaciones web y TypeScript, `{"error": {"codigo", "mensaje"}, "traceId"}`: el éxito va en `{"data": …}` y el error trae su `traceId`. Fíjate en el 500: el detalle (`ConnectionError: …`) está en el registro, con el mismo `traceId`, y no en la respuesta. Por qué cada parte del sobre es como es, cómo se eligen los códigos de estado y cómo se diseña una API completa está en [Backend y APIs](https://aaramirez.github.io/backend/temario.html), dueño de esos lineamientos.

*Diagrama: **El viaje de un traceId.** Cinco participantes: el paciente, el formulario, la API de reservas, el registro y Bruno. ① El paciente presiona «Reservar». ② La API recibe la petición y genera el `traceId` `a5aec7978306d03b`. ③ Al guardar, la base de datos no responde; la API escribe en el registro una línea con ese `traceId` y la traza completa. ④ La API responde 500 con el mensaje genérico y el mismo `traceId`, también en la cabecera `X-Trace-Id`. ⑤ El formulario muestra «Ocurrió un error inesperado (código a5aec797…)». ⑥ El paciente llama y dicta el código. ⑦ Bruno busca ese valor en el registro y encuentra la línea exacta. A la derecha, una barra: sin el `traceId`, el paso ⑦ es buscar a mano por la hora aproximada.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html#07-diagrama-6))

En un sistema con varios servicios (la API de reservas llama a la de avisos, que llama al proveedor de mensajes), el mismo `traceId` tiene que viajar entre todos, para que una sola búsqueda muestre el recorrido completo. Para eso existe la recomendación **Trace Context** del W3C, que define la cabecera HTTP `traceparent`, con un identificador de traza de 32 caracteres hexadecimales que cada servicio copia en sus llamadas, y **OpenTelemetry**, el proyecto abierto que la implementa en casi todos los lenguajes. El proyecto del curso usa 16 caracteres, como el de TypeScript, porque es un solo programa; la idea es la misma. Para el cuerpo de los errores también hay una norma pública, *Problem Details for HTTP APIs* ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457), de 2023), que algunas APIs usan en lugar de un sobre propio.

### Práctica (en la terminal): Del traceId de la respuesta a la línea del registro

Vas a hacer lo que hace quien investiga un reclamo: tomar el `traceId` que recibió el paciente y buscarlo en lo que imprimió el servidor. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `citas-ejemplo`:

```
# Windows (PowerShell)
python -m cap07_manejo_de_errores.demo | Select-String a5aec7978306d03b

# macOS y Linux
python -m cap07_manejo_de_errores.demo | grep a5aec7978306d03b
```

1. Corre la demo completa una vez y busca, en el bloque «En el borde», la respuesta 500 y su `traceId`.
2. Corre el comando de tu sistema, que filtra solo las líneas con ese valor.
3. Abre `cap07_manejo_de_errores/manejador.py` y busca las dos llamadas que usan `trace_id`: la del registro y la de la respuesta.

**Qué observar:** el filtro devuelve dos líneas, la del registro (`ERROR traceId=a5aec7978306d03b la reserva falló…`) y la de la respuesta 500 con el mismo valor: así se une lo que vio el paciente con lo que pasó por dentro. La línea siguiente del registro, con el `ConnectionError`, no aparece en el filtro porque no repite el `traceId`; en producción se usa un registro estructurado (una línea JSON por evento, con el `traceId` como campo) para que todo lo de una petición se encuentre de una vez. La demo usa una semilla fija para que el valor se repita; en el programa de verdad, `nuevo_trace_id()` lo genera al azar con `secrets.token_hex(8)`.

> **Un caso real.** Los equipos que operan servicios en línea tratan el identificador de la petición como una pieza del producto, no como un detalle técnico. Las respuestas de error de las APIs de Amazon Web Services traen un `RequestId`, y su documentación pide incluirlo al abrir un caso de soporte; las de Azure devuelven la cabecera `x-ms-request-id` con el mismo propósito. Es la misma idea del `traceId` del curso, con otro nombre. La consecuencia en un equipo como el de Clínica Ejemplo es concreta: cuando Joaquín Ferrer, el administrador, reenvía el reclamo de un paciente con el código que vio en pantalla, Bruno no tiene que reproducir el error ni preguntar «¿a qué hora fue, más o menos?». Busca el código, lee la traza, y el error esperado o inesperado queda clasificado en minutos.

## Lo que te llevas

**Que el error sea parte del contrato de la función.** El problema era que una misma palabra, «error», cubre dos cosas distintas: la regla que dice que no, que es parte de lo que el programa hace, y la falla del sistema, que es algo que le pasa. Las excepciones sirven bien para lo segundo, porque suben solas hasta el borde sin que las funciones del medio escriban nada, pero dejan lo primero fuera de la firma, y por eso los antipatrones de tragarse el error y atraparlo todo son tan fáciles de cometer. El patrón Result mete el error esperado en el tipo de retorno: un `Ok` o un `Err` que hay que abrir antes de seguir, como en Rust, Go, TypeScript y Kotlin, aunque en Python esa obligación la cumplen las pruebas y no el compilador. Y todo error que llega al usuario lleva tres partes, cada una para alguien: un mensaje para la persona, un código estable para el programa y un `traceId` que lo une con el registro. En el capítulo siguiente, las pruebas recorren cada uno de esos caminos.

## Pruébate

### Pruébate

- **¿Qué pregunta separa un error esperado de uno inesperado?**
  Respuesta: Si el usuario puede hacer algo distinto para que funcione (otra hora, otro servicio), es esperado y merece un mensaje que se lo diga. Si no puede hacer nada porque el problema es del sistema (la base de datos caída, un *bug*), es inesperado.
- **¿Por qué `except Exception: pass` es peor que dejar que el programa se caiga?**
  Respuesta: Porque convierte un error de sistema en un dato falso: en el ejemplo, el paciente recibe «Reserva confirmada» y la cita no existe, y como no queda nada en el registro nadie sabe que pasó.
- **¿Dónde sí está justificado un `except Exception`?**
  Respuesta: En el borde del sistema, en un solo lugar, siempre que registre el error completo con su `traceId` y responda que algo falló (un 500 con un mensaje genérico), sin esconderlo.
- **¿Por qué el `ConnectionError` de `guardar()` no se convierte en un `Err` en la versión con Result?**
  Respuesta: Porque es un error inesperado: ninguna función del camino puede hacer nada con él. Result es para los errores esperados, que son parte del contrato; los inesperados siguen siendo excepciones que suben al borde.
- **¿Qué hace el operador `?` de Rust y cuál es su equivalente en el proyecto en Python?**
  Respuesta: Si el `Result` es `Err`, devuelve ese error de inmediato; si es `Ok`, saca el valor. En Python son dos líneas: `if isinstance(r, Err): return r` y luego `r.valor`.
- **¿Para quién es cada parte de un error: el mensaje, el código y el `traceId`?**
  Respuesta: El mensaje es para la persona (qué pasó y qué puede hacer), el código es para el programa (estable, para decidir qué mostrar) y el `traceId` es para encontrar el caso en el registro.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los grupos de excepciones (`ExceptionGroup`) y la sintaxis `except*` de Python 3.11, y qué problema de la programación concurrente resuelven?
   Pista: busca «PEP 654 exception groups».
2. ¿En qué se diferencian `panic` en Rust y en Go de una excepción, y cuándo se recomienda usarlos?
   Pista: busca «Rust panic vs Result», «Go defer panic recover».
3. ¿Qué es un registro estructurado y por qué facilita encontrar todas las líneas de un mismo `traceId`?
   Pista: busca «structured logging JSON».
4. ¿Qué diferencia hay entre un `traceId` y un `spanId` en OpenTelemetry?
   Pista: busca «OpenTelemetry traces spans».
5. ¿Por qué el Result de Kotlin no se podía usar como tipo de retorno en sus primeras versiones?
   Pista: busca «Kotlin Result return type 1.5».

## Para saber más

### Para saber más

- [Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html) · el capítulo del tutorial oficial de Python sobre try, except, else, finally, raise … from y los grupos de excepciones, en inglés
- [Error Handling](https://doc.rust-lang.org/book/ch09-00-error-handling.html) · el capítulo del libro oficial de Rust sobre panic!, Result<T, E> y el operador ?, en inglés
- [Working with Errors in Go 1.13](https://go.dev/blog/go1.13-errors) · el artículo oficial sobre envolver errores con %w, errors.Is y errors.As, en inglés
- [Railway Oriented Programming](https://fsharpforfunandprofit.com/rop/) · la charla y las diapositivas de Scott Wlaschin con la metáfora de las dos vías, en inglés
- [Trace Context](https://www.w3.org/TR/trace-context/) · la recomendación del W3C que define la cabecera traceparent para que un mismo identificador viaje entre servicios, en inglés
