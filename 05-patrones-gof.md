---
titulo: "Patrones de diseño: creacionales y estructurales"
curso: "Ingeniería de software"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Patrones de diseño: creacionales y estructurales

*Bruno Salas tiene que crear notificadores, armar citas con muchos datos opcionales, cobrar con una pasarela que habla otro idioma y agregarle reintentos a los SMS sin romper nada. Ninguno de esos problemas es nuevo: tienen nombre desde 1994, cuando cuatro autores catalogaron 23 soluciones en el libro Design Patterns. Este capítulo cuenta de dónde vienen los patrones, cómo se ordenan en tres familias y, con la reserva de citas de Clínica Ejemplo, cinco de los más usados a fondo: Factory Method y Abstract Factory, Builder, Adapter, Decorator y Facade. Cierra con el Singleton, el patrón que casi todos aprenden primero y que sus propios autores quisieron quitar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html.

## Qué es un patrón de diseño y de dónde viene (Alexander, GoF)

En el capítulo 4, el código de la reserva de citas quedó limpio: nombres que explican, funciones cortas y los cinco principios SOLID. Pero los principios dicen *qué* buscar («que cada clase tenga una sola razón para cambiar», «depender de abstracciones»), no *cómo* lograrlo en un caso concreto. Cuando Bruno Salas tiene que mandar recordatorios por correo o por SMS sin llenar el código de `if canal == "sms"`, el principio no le dice qué clases escribir. Un patrón sí.

> **Imagínalo así.** Piensa en la cocina de un restaurante. Nadie inventa cada día cómo hacer un caldo, una salsa madre o un sofrito: son preparaciones con nombre que el equipo conoce, y cuando el jefe dice «arranca un sofrito» todos saben qué hacer y para qué sirve. El nombre ahorra la explicación. Y cada plato las combina distinto: el sofrito no es una receta completa, es una solución conocida para una parte del problema que se adapta al plato del día.

Un **patrón de diseño** (*design pattern*) es eso en el software: una solución con nombre a un problema que se repite al diseñar código. No es una biblioteca ni un fragmento para copiar: es una forma de repartir responsabilidades entre clases y objetos, con su problema, su solución y sus consecuencias, que cada uno escribe a la medida de su programa.

La idea viene de la arquitectura de edificios. En 1977, Christopher Alexander, Sara Ishikawa y Murray Silverstein publicaron *A Pattern Language*, con 253 patrones para construir ciudades, barrios y casas, cada uno con un nombre («café en la calle»), el problema que resuelve y su solución. Alexander sostenía que ponerles nombre a las soluciones que funcionan permitía a cualquiera, no solo a los arquitectos, diseñar con ellas.

Diez años después, en 1987, Kent Beck y Ward Cunningham presentaron en la conferencia OOPSLA un trabajo sobre cómo usar esa idea para programas orientados a objetos. Y en octubre de 1994 salió el libro que fijó el vocabulario: *Design Patterns: Elements of Reusable Object-Oriented Software*, de Erich Gamma, Richard Helm, Ralph Johnson y John Vlissides, con prólogo de Grady Booch. Como eran cuatro, la comunidad los llamó la **banda de los cuatro** (*Gang of Four*, GoF), y a los 23 patrones del libro, los patrones GoF. Los ejemplos del libro están en C++ y Smalltalk; las ideas valen para cualquier lenguaje con objetos.

Cada patrón del libro se describe con el mismo molde, y conviene aprenderlo porque es la forma de leer cualquier patrón:

| Parte | Qué dice | En Factory Method, por ejemplo |
|---|---|---|
| Nombre | Una o dos palabras para hablar del patrón | Factory Method (método fábrica) |
| Intención | Qué problema resuelve, en una frase | Dejar que las subclases decidan qué objeto crear |
| Estructura | Las clases que participan y cómo se relacionan, en un **diagrama de clases** (*class diagram*) | Un creador con un método abstracto que devuelve un producto |
| Colaboraciones | Quién llama a quién y en qué orden, en un **diagrama de secuencia** (*sequence diagram*) | El cliente llama al creador, que llama a su método fábrica |
| Consecuencias | Lo que se gana y lo que se paga | Más clases a cambio de poder agregar productos sin tocar al creador |

El libro también deja dos consejos que atraviesan todos sus patrones: «programa contra una interfaz, no contra una implementación» y «prefiere la composición de objetos a la herencia de clases». Los vas a ver en cada sección de este capítulo y del siguiente.

Los patrones que nacieron en la web, época por época (la fachada de jQuery, el Observer del DOM, la inyección de dependencias de Angular), están contados en [Aplicaciones web, cap. 15 «El árbol genealógico de los patrones»](https://aaramirez.github.io/aplicaciones-web/15-arbol-de-patrones.html), y lo que aquí se explica en general es lo mismo que allí se ve en su contexto.

## Los 23 patrones en tres familias: creacionales, estructurales y de comportamiento

El libro ordena sus 23 patrones según el tipo de problema que resuelven. Son tres familias:

- Los **patrones creacionales** (*creational patterns*) tratan de cómo se crean los objetos: quién decide qué clase instanciar y cómo se arma un objeto complicado, para que el resto del código no dependa de esas decisiones. Son cinco: Abstract Factory, Builder, Factory Method, Prototype y Singleton.
- Los **patrones estructurales** (*structural patterns*) tratan de cómo se combinan clases y objetos para formar estructuras más grandes: envolver, adaptar, simplificar, compartir. Son siete: Adapter, Bridge, Composite, Decorator, Facade, Flyweight y Proxy.
- Los **patrones de comportamiento** (*behavioral patterns*) tratan de cómo se reparten las responsabilidades y cómo se comunican los objetos: quién avisa a quién, quién decide, cómo se recorre o se deshace algo. Son once: Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method y Visitor.

*Diagrama: **Los 23 patrones GoF en sus tres familias.** Tres columnas: creacionales (5), estructurales (7) y de comportamiento (11). Cada patrón es una pastilla con su nombre en inglés y, debajo, el problema que resuelve en pocas palabras. Las pastillas con borde grueso se explican a fondo: Factory Method, Abstract Factory, Builder, Adapter, Decorator y Facade en este capítulo, y Strategy, Observer y Command en el capítulo 6. El Singleton, con borde punteado, aparece en este capítulo como advertencia. El resto, en gris claro, está en la galería del capítulo 6. Arriba de cada columna, la pregunta de la familia: ¿cómo se crea?, ¿cómo se arma?, ¿cómo se comporta?* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html#05-diagrama-1))

Los nombres se dejan en inglés porque así aparecen en la documentación y en los equipos. Cuando Bruno escriba en una *pull request* «agregué un Decorator para los reintentos», Elena Vidal, la analista de calidad, sabrá qué clases buscar sin abrir el código: ese es el valor principal de un patrón.

Dos advertencias. La primera: 23 no es una lista cerrada; después del libro se catalogaron cientos más, y en el capítulo 6 está uno que los propios autores quisieron agregar, la inyección de dependencias. La segunda: el libro piensa en C++ y Smalltalk de los noventa. A mediados de esa década, Peter Norvig mostró que 16 de los 23 patrones se simplifican o desaparecen en lenguajes dinámicos como Lisp o Dylan. Python está en ese grupo: tiene funciones que se pasan como valores, clases que se pueden guardar en un diccionario y módulos que ya son únicos. Por eso cada sección de este capítulo muestra el patrón en su forma clásica y, al lado, la forma en que se escribe en Python cuando el lenguaje ya hace parte del trabajo.

## Factory Method y Abstract Factory

Joaquín Ferrer, el administrador de Clínica Ejemplo, quiere que los pacientes reciban un recordatorio de su cita. Algunos prefieren correo y otros SMS, y Lucía Paredes, la dueña de producto, ya anotó en el tablero que el año que viene quieren mensajería instantánea. Bruno escribe la primera versión así:

```
def recordar(cita, canal):
    if canal == "correo":
        notificador = NotificadorCorreo()
    elif canal == "sms":
        notificador = NotificadorSMS()
    return notificador.enviar(cita)
```

Para dos canales es razonable. El problema aparece cuando el mismo `if` se repite en cinco lugares (recordatorio, confirmación, cancelación…) y cada canal nuevo obliga a encontrarlos todos. La pregunta que resuelven los patrones de esta sección es: ¿cómo escribo código que *use* un notificador sin decidir *cuál* crear?

### Factory Method

El **método fábrica** (*Factory Method*) pone la creación en un método que las subclases sobrescriben. La clase base, el **creador** (*creator*), tiene el algoritmo completo («crear un notificador y enviar»), pero deja un hueco: el método que fabrica el **producto** (*product*). Cada subclase llena el hueco con su producto concreto.

```
class Recordatorio(ABC):
    @abstractmethod
    def crear_notificador(self) -> Notificador: ...      # el método fábrica

    def recordar(self, cita: Cita) -> str:
        notificador = self.crear_notificador()          # no sabe qué clase concreta recibe
        return notificador.enviar(cita)

class RecordatorioPorSMS(Recordatorio):
    def crear_notificador(self) -> Notificador:
        return NotificadorSMS()
```

`recordar` no menciona ni el correo ni el SMS: trabaja contra la interfaz `Notificador`, que solo promete un método `enviar(cita)`. El canal de mensajería del año que viene será una clase `NotificadorMensajeria` y una subclase `RecordatorioPorMensajeria`; `Recordatorio` no cambia. Es el principio abierto/cerrado del capítulo 4 hecho estructura: abierto a canales nuevos, cerrado a modificaciones.

*Diagrama: **Factory Method: el diagrama de clases y el de secuencia.** Arriba, las clases en notación UML simplificada: `Recordatorio` (en cursiva, abstracta) con `recordar(cita)` y el método abstracto `crear_notificador()`; dos subclases, `RecordatorioPorCorreo` y `RecordatorioPorSMS`, unidas a ella con la flecha de herencia (punta triangular hueca). A la derecha, la interfaz `Notificador` con `enviar(cita)` y sus dos implementaciones. Las flechas punteadas «crea» van de cada creador concreto a su producto. Abajo, la secuencia con el tiempo hacia abajo: ① el cliente llama `recordar(cita)` a un `RecordatorioPorSMS`; ② este se llama a sí mismo `crear_notificador()`; ③ crea un `NotificadorSMS`; ④ le llama `enviar(cita)`; ⑤ vuelve el texto del SMS.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html#05-diagrama-2))

En Python, el Factory Method con subclases es poco común para algo tan chico, porque las clases son objetos que se pueden guardar en un diccionario. La versión que verás más seguido es una **función fábrica** (*factory function*) con un registro:

```
CANALES = {"correo": NotificadorCorreo, "sms": NotificadorSMS}

def crear_notificador(canal: str) -> Notificador:
    return CANALES[canal]()
```

Agregar un canal es agregar una línea al diccionario. En 2009 los propios autores propusieron generalizar el patrón a «Factory», sin exigir la herencia. Y la biblioteca estándar está llena de **constructores alternativos** (*alternative constructors*), como `datetime.fromisoformat("2026-12-07T09:00")`: métodos de clase que fabrican un objeto a partir de otra cosa.

### Abstract Factory

A veces no se crea un objeto suelto sino una **familia** de objetos que tienen que ir juntos. La reserva de citas necesita un repositorio (dónde se guardan las citas) y un notificador. En producción, un repositorio que escribe en un archivo y un SMS de verdad; en las pruebas de Elena, un repositorio en memoria y un notificador que no envía nada. Mezclarlos sería un error: una prueba que guarda en memoria pero manda SMS reales a pacientes de verdad.

La **fábrica abstracta** (*Abstract Factory*) es una interfaz con un método de creación por cada miembro de la familia, y una implementación por cada familia:

```
class FabricaDeAmbiente(ABC):
    @abstractmethod
    def crear_repositorio(self) -> Repositorio: ...
    @abstractmethod
    def crear_notificador(self) -> Notificador: ...

class FabricaPruebas(FabricaDeAmbiente):
    def crear_repositorio(self):  return RepositorioEnMemoria()
    def crear_notificador(self):  return NotificadorEnMemoria()

def reservar_con(fabrica: FabricaDeAmbiente, cita: Cita) -> str:
    repositorio = fabrica.crear_repositorio()          # ninguna clase concreta a la vista
    notificador = fabrica.crear_notificador()
    repositorio.guardar(cita)
    return notificador.enviar(cita)
```

Quien elige la fábrica elige la familia entera de una vez, y la mezcla equivocada deja de ser posible. El ejemplo clásico del libro es una interfaz gráfica con dos «temas» (botones, ventanas y barras de un mismo estilo); en la biblioteca de Java, `DocumentBuilderFactory.newInstance()` entrega la familia de objetos de un analizador de XML sin que el programa sepa cuál está instalado.

*Diagrama: **Abstract Factory: dos familias que no se mezclan.** A la izquierda, la interfaz `FabricaDeAmbiente` con `crear_repositorio()` y `crear_notificador()`, y sus dos implementaciones, `FabricaProduccion` y `FabricaPruebas`. A la derecha, dos filas de productos: en la de producción, `RepositorioArchivo` y `NotificadorSMS`; en la de pruebas, `RepositorioEnMemoria` y `NotificadorEnMemoria`; las dos implementan las mismas interfaces. Las flechas punteadas «crea» van de cada fábrica solo a los productos de su fila. Abajo, el cliente `reservar_con(fabrica, cita)` depende únicamente de las interfaces; una cruz marca la combinación que la fábrica impide: repositorio en memoria con SMS real.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html#05-diagrama-3))

Abstract Factory tiene un costo que conviene decir: agregar un *miembro* a la familia (por ejemplo, un cobrador) obliga a tocar la interfaz y todas las fábricas. Agregar una *familia* nueva (un ambiente de preproducción) es barato. Por eso sirve cuando las familias cambian más que sus miembros. En el capítulo 6 verás que la inyección de dependencias resuelve el mismo problema de otra manera, y hoy es la forma más común de elegir entre «lo de producción» y «lo de pruebas».

> **Laboratorio interactivo: Cada patrón con su diagrama animado y su código: elige uno y mira cómo viaja una llamada entre los objetos**
>
> Elige un patrón (Factory Method, Abstract Factory, Builder, Adapter, Decorator o Facade) y avanza paso a paso con «Siguiente», o pulsa «Reproducir». En cada paso se enciende el objeto que tiene el control, la flecha del mensaje y la línea del código de Python que lo hace; abajo, una lectura explica qué pasa. Vuelve a este laboratorio al final de cada sección del capítulo.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html#05-lab-1

## Builder

Una cita tiene paciente, servicio, fecha y hora, consultorio y, opcionalmente, un canal de recordatorio. Más adelante tendrá notas, un convenio de pago y un indicador de primera visita. Con un constructor común, crearla se vuelve una lista larga de argumentos en la que es fácil equivocarse de orden, y peor: la validación queda repartida. ¿La hora cae en horario de atención? ¿Respeta las 2 horas de anticipación? ¿Una consulta de 30 minutos a las 11:45 pisa el almuerzo de 12:00 a 13:00? Esas preguntas necesitan *todos* los datos a la vez.

> **Imagínalo así.** Es como pedir un sándwich en un mostrador donde lo arman a la vista. Dices el pan, después el relleno, después los agregados, en el orden que quieras y sin decir lo que no te importa. El que lo arma revisa todo junto al final, antes de envolverlo: si pediste algo que no hay, te lo dice en ese momento, no a mitad de camino.

El **constructor** (*Builder*) separa el armado de un objeto complejo de su representación final. Un objeto auxiliar recibe los datos paso a paso, con métodos de nombre claro, y un último método, `construir()`, revisa todo junto y entrega el objeto terminado, que puede ser inmutable:

```
cita = (ConstructorDeCita(clinica, ahora)
        .para("P-0042")
        .servicio("consulta")
        .el("2026-12-07T09:00")
        .en("Consultorio 2")
        .con_recordatorio("sms")
        .construir())
```

Cada método guarda un dato y devuelve el mismo constructor (`return self`), y por eso las llamadas se encadenan. Esa forma de escribir es una **interfaz fluida** (*fluent interface*), la misma que jQuery hizo famosa en la web y que [Aplicaciones web, cap. 7](https://aaramirez.github.io/aplicaciones-web/07-jquery.html) cuenta en su contexto. El trabajo importante está en `construir()`:

```
def construir(self) -> Cita:
    servicio = self._clinica.servicio(self._servicio)
    errores = []
    if not dentro_del_horario(self._clinica, self._inicio, servicio.minutos):
        errores.append("fuera del horario de atención")
    if self._inicio - self._ahora < self._clinica.anticipacion_minima:
        errores.append("se reserva con al menos 2 horas de anticipación")
    if errores:
        raise ValueError("; ".join(errores))
    return Cita(self._paciente, servicio, consultorio, self._inicio, self._recordatorio)
```

Una cita a medio armar nunca sale del constructor. Y como la `Cita` es una `dataclass(frozen=True)`, nadie puede cambiarle la hora después sin pasar otra vez por las reglas.

*Diagrama: **Builder: armar paso a paso, validar al final.** Arriba, el diagrama de clases: el cliente usa `ConstructorDeCita`, que tiene los pasos `para()`, `servicio()`, `el()`, `en()`, `con_recordatorio()` (cada uno devuelve el mismo constructor) y `construir()`, que devuelve una `Cita` inmutable. Abajo, la secuencia: cinco flechas cortas del cliente al constructor, una por paso, cada una con su dato; el constructor solo los guarda. La sexta flecha, `construir()`, abre una caja de validación con tres chequeos (horario, almuerzo, anticipación), y de ella salen dos caminos: la `Cita` terminada o un `ValueError` con la lista de fallas.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html#05-diagrama-4))

El libro de 1994 presenta el Builder con un «director» que sabe el orden de los pasos. La versión que domina hoy es la fluida, popularizada por Joshua Bloch en *Effective Java*, porque Java no tiene argumentos con nombre. En Java 11, el cliente HTTP de la biblioteca estándar se usa así:

```
HttpRequest pedido = HttpRequest.newBuilder()
        .uri(URI.create("https://ejemplo.com/api/citas"))
        .header("Accept", "application/json")
        .GET()
        .build();
```

En Python y en Kotlin la situación es otra: los argumentos con nombre y los valores por omisión resuelven gran parte del problema. `Cita(paciente="P-0042", servicio=consulta, inicio=..., consultorio="Consultorio 2")` ya es legible. El Builder sigue valiendo la pena cuando la validación necesita todos los datos juntos, cuando el armado tiene pasos que dependen unos de otros o cuando quieres que el objeto final sea inmutable sin un constructor gigante. Si no hay nada de eso, una `dataclass` con argumentos con nombre es la opción simple.

### Práctica (en la terminal): Corre los patrones creacionales y mira una cita rechazada

Vas a ejecutar la demostración del capítulo y sus pruebas. Necesitas el proyecto `citas-ejemplo` con su entorno virtual creado y los paquetes instalados (las instrucciones están en su `README.md`). Desde la carpeta `citas-ejemplo`:

```
# Windows
.venv\Scripts\activate
python -m cap05_patrones_gof.demo
python -m pytest cap05_patrones_gof -vv

# macOS y Linux
source .venv/bin/activate
python -m cap05_patrones_gof.demo
python -m pytest cap05_patrones_gof -vv
```

1. En la salida de la demostración, lee el bloque «Builder»: una cita aceptada y una rechazada. ¿Qué regla rompió la segunda?
2. Abre `cap05_patrones_gof/demo.py` y cambia la hora de la cita rechazada de `11:45` a `11:30`. Vuelve a correr la demostración.
3. Cambia el servicio de esa misma cita de `"consulta"` a `"control"` y deja la hora en `11:45`. Corre otra vez.
4. En la lista de pruebas (`-vv` muestra el nombre de cada una, porque el proyecto ya trae `-q` en su configuración), busca las de `test_creacionales.py` que hablan de fábricas y lee qué clase revisa cada una.

**Qué observar:** la consulta de las 11:45 se rechaza con «fuera del horario de atención» porque dura 30 minutos y terminaría a las 12:15, dentro del almuerzo; a las 11:30 termina justo a las 12:00 y pasa. Un control de 15 minutos a las 11:45 también pasa: la regla depende de la hora *y* del servicio, por eso se revisa en `construir()`, cuando el constructor ya tiene los dos datos. Las pruebas de fábricas comprueban el tipo de lo que se creó, no el texto: así siguen pasando aunque cambie el mensaje del SMS. Al terminar, deshaz los cambios de `demo.py`.

## Adapter

Para cobrar en línea, la clínica contrató una pasarela de pago. Su biblioteca viene del proveedor y no se puede cambiar: los métodos están en inglés, los montos van en centavos (`charge(amount_cents, currency, customer_ref)`) y la respuesta es un diccionario con `"status": "approved"`. El sistema de reservas, en cambio, espera un `Cobrador` con un método `cobrar(paciente, monto)` que recibe dólares y devuelve un `Pago`. Las dos piezas sirven; solo que no encajan.

> **Imagínalo así.** Es el adaptador de enchufe que llevas en un viaje. El cargador de tu teléfono funciona y el tomacorriente del hotel también, pero las patas no calzan. No abres el cargador ni cambias la pared: pones una pieza en el medio que por un lado recibe tus patas y por el otro tiene las del país.

El **adaptador** (*Adapter*) es esa pieza: una clase que implementa la interfaz que el sistema espera (el **objetivo**, *target*) y, por dentro, llama a la clase que no encaja (la **adaptada**, *adaptee*), traduciendo nombres, unidades y respuestas:

```
class AdaptadorPasarela(Cobrador):
    def __init__(self, pasarela: ClientePasarelaExterna) -> None:
        self._pasarela = pasarela

    def cobrar(self, paciente: str, monto: Decimal) -> Pago:
        centavos = int((monto * 100).to_integral_value())        # 25.00 USD -> 2500
        respuesta = self._pasarela.charge(centavos, "USD", paciente)
        if respuesta["status"] == "approved":
            return Pago(True, respuesta["id"])
        return Pago(False, "", self.MOTIVOS.get(respuesta.get("error_code", ""), "rechazado"))
```

Todo lo que se sabe del proveedor (centavos, moneda, nombres de los estados) está en esta clase. Si la clínica cambia de pasarela, se escribe otro adaptador; y en las pruebas se usa otra implementación de `Cobrador`, como `CobradorEnCaja`, sin red.

*Diagrama: **Adapter: traducir sin tocar a ninguno de los dos.** Arriba, las clases: el `SistemaDeReservas` depende de la interfaz `Cobrador` (`cobrar(paciente, monto)`); `AdaptadorPasarela` la implementa y guarda adentro un `ClientePasarelaExterna` (`charge(amount_cents, currency, customer_ref)`), marcado como «código del proveedor, no se cambia». `CobradorEnCaja` es otra implementación de la misma interfaz. Abajo, la secuencia: ① el sistema llama `cobrar("P-0042", 25.00)`; ② el adaptador convierte a 2500 centavos y llama `charge(2500, "USD", "P-0042")`; ③ la pasarela responde `{"status": "approved", "id": "tx_1001"}`; ④ el adaptador devuelve `Pago(aprobado=True, referencia="tx_1001")`. Las etiquetas junto a las flechas muestran el mismo dato en los dos idiomas.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html#05-diagrama-5))

El libro describe dos variantes: el **adaptador de objeto** (*object adapter*), que guarda a la adaptada adentro, como el de arriba, y el **adaptador de clase** (*class adapter*), que hereda de las dos. El de objeto es el más usado porque prefiere la composición.

Hay adaptadores en todo el software que conecta piezas de distinto origen. En Python, `io.TextIOWrapper` envuelve un flujo de bytes y lo presenta como un flujo de texto: `open("datos/clinica.json")` te entrega uno, y por eso lees cadenas aunque el disco guarde bytes. En Java, la biblioteca de registro SLF4J tiene adaptadores para hablar con las bibliotecas de registro que ya existían. Y en una arquitectura grande, la capa que traduce entre el modelo de tu sistema y el de un sistema externo, que el diseño guiado por el dominio llama **capa anticorrupción** (*anti-corruption layer*), es un adaptador a escala de servicio; la integración entre sistemas está en [Backend y APIs](https://aaramirez.github.io/backend/temario.html).

## Decorator

Los SMS fallan a veces: el operador no responde y el mensaje no sale. Bruno necesita agregar reintentos. Elena pide que cada envío quede en una bitácora para revisar quejas. Joaquín quiere que no se envíen mensajes de noche. Y Lucía anota una historia nueva: copia por correo para quien lo pida. Cuatro agregados, todos opcionales, que se pueden combinar de muchas maneras.

La primera idea es la herencia: `NotificadorSMSConReintentos`, `NotificadorSMSConReintentosYRegistro`, `NotificadorSMSConRegistroSinNoche`… Con cuatro agregados hay dieciséis combinaciones posibles, y con correo además de SMS, el doble. Es la **explosión de subclases** (*subclass explosion*) que el libro usa para presentar el patrón.

> **Imagínalo así.** Piensa en un regalo. La caja es la caja, con lo que trae adentro. Encima puedes ponerle papel, después una cinta, después una tarjeta. Cada capa agrega algo sin abrir la de abajo, y el resultado sigue siendo «un regalo» que se entrega igual. Puedes poner la tarjeta debajo de la cinta o encima, y no es lo mismo: el que lo recibe la ve en un momento distinto.

El **decorador** (*Decorator*) agrega responsabilidades a un objeto envolviéndolo en otro que tiene la misma interfaz. Cada envoltorio guarda adentro un `Notificador`, hace lo suyo antes o después y le pasa la llamada:

```
class ConReintentos(Envoltorio):
    def enviar(self, cita: Cita) -> str:
        for intento in range(1, self.intentos + 1):
            try:
                return self.interno.enviar(cita)
            except ConnectionError:
                if intento == self.intentos:
                    raise

class ConCopiaAlCorreo(Envoltorio):
    def enviar(self, cita: Cita) -> str:
        resultado = self.interno.enviar(cita)
        return f"{resultado} + copia por correo"
```

Como cada envoltorio *es* un `Notificador`, se pueden apilar en el orden que se quiera, y quien los usa sigue llamando `enviar(cita)` sin saber cuántas capas hay:

```
bitacora = []
notificador = ConRegistro(ConReintentos(SMSSimulado(fallas=2), intentos=3), bitacora)
```

*Diagrama: **Decorator: capas con la misma interfaz.** A la izquierda, el diagrama de clases: la interfaz `Notificador` con `enviar(cita)`; `SMSSimulado` la implementa (el componente concreto); `Envoltorio` también la implementa y además guarda un `Notificador` adentro (la flecha de composición que vuelve a la interfaz es lo que permite apilar). De `Envoltorio` heredan `ConRegistro`, `ConReintentos`, `ConHorarioSilencioso` y `ConCopiaAlCorreo`. A la derecha, la cebolla: tres rectángulos uno dentro de otro, `ConRegistro` afuera, `ConReintentos` en el medio y `SMSSimulado` en el centro. La llamada entra por fuera, baja capa por capa, el SMS falla dos veces (dos rebotes en la capa de reintentos) y la respuesta sube. La bitácora de la capa externa anota solo dos líneas: «enviar aviso» y «enviado».* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html#05-diagrama-6))

El orden importa, y es lo que más cuesta ver al principio. Con el registro *afuera* de los reintentos, la bitácora ve una sola llamada que terminó bien: dos líneas. Con el registro *adentro*, ve cada intento: seis líneas, dos fallas y un éxito. Las dos versiones son útiles (una para el resumen, otra para diagnosticar), y el decorador permite elegir sin escribir una clase nueva. Lo mismo pasa con el horario silencioso: si está afuera de la copia por correo, de noche no sale nada; si está adentro, la copia sale igual.

> **Laboratorio interactivo: Decora un objeto capa por capa y mira qué agrega cada envoltorio**
>
> Activa o quita capas (registro, reintentos, horario silencioso, copia por correo), cámbialas de orden con las flechas y elige cuántas veces falla el SMS simulado y a qué hora se envía. El laboratorio dibuja la cebolla, escribe la expresión de Python que la arma y muestra, paso a paso, qué hizo cada capa con la llamada. Prueba el registro arriba y abajo de los reintentos con dos fallas, y el horario silencioso a las 22:30 arriba y abajo de la copia por correo.
>
> Simulación: el SMS es falso y falla las veces que elijas; las capas hacen exactamente lo que hace `cap05_patrones_gof/decoradores.py`. La lista va de la capa de afuera (arriba) a la de adentro.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html#05-lab-2

Un aviso de nombres, porque confunde a todos: los **decoradores de Python** (*decorators*), la sintaxis `@algo` sobre una función que llegó con el PEP 318 en Python 2.4, comparten nombre e idea con este patrón (envolver algo para agregarle comportamiento), pero no son lo mismo. El `@` envuelve una *función* cuando se define; el Decorator de GoF envuelve un *objeto* mientras el programa corre, y se puede armar distinto según la configuración. Un `@functools.cache` es un decorador de Python que hace lo que haría un Decorator de caché.

> **Un caso real.** La biblioteca de entrada y salida de Java es el ejemplo de manual del Decorator, y el que cita casi todo libro sobre el tema. Para leer un archivo de texto línea por línea con un búfer se escribe `new BufferedReader(new InputStreamReader(new FileInputStream("citas.txt")))`: tres objetos envueltos uno dentro de otro, cada uno con la misma interfaz de lectura y un agregado propio (leer bytes del disco, convertirlos a caracteres, juntarlos en un búfer y partirlos en líneas). El módulo `io` de Python sigue la misma idea con otra cara: `open()` arma por ti un `TextIOWrapper` sobre un `BufferedReader` sobre un `FileIO`, y la documentación de `io` describe esa jerarquía de capas: la cruda, la de búfer y la de texto. En los servidores web, el *middleware* (las capas por las que pasa cada petición antes de llegar al código de la aplicación: registro, autenticación, compresión) es el mismo patrón, y su orden importa por la misma razón que en el laboratorio.

### Práctica (en la terminal): Cambia el orden de dos capas y compara la bitácora

Vas a comprobar en el código lo que viste en el laboratorio. Desde la carpeta `citas-ejemplo`, con el entorno virtual activado:

```
python -m cap05_patrones_gof.demo
python -m pytest cap05_patrones_gof/test_estructurales.py -vv
```

1. En la salida, busca el bloque «Decorator»: la línea `bitácora:` y la línea `al revés:`. Cuenta las entradas de cada una.
2. Abre `cap05_patrones_gof/demo.py` y, en la línea del `notificador` del bloque Decorator, cambia `SMSSimulado(fallas=2)` por `SMSSimulado(fallas=3)`. Corre la demostración.
3. Deshaz el cambio. Ahora busca la línea `nocturno = ...` e intercambia `ConCopiaAlCorreo` y `ConHorarioSilencioso` (el reloj de las 22:30 pasa a la capa de afuera). Corre otra vez y compara la última línea del bloque.
4. Lee la prueba `test_el_orden_de_las_capas_cambia_la_bitacora` y explica con tus palabras qué comprueba.

**Qué observar:** con dos fallas, `bitácora:` tiene dos entradas y `al revés:` seis, porque en la segunda el registro está adentro de los reintentos y ve cada intento. Con tres fallas los reintentos se rinden y la demostración termina con un `ConnectionError`: el decorador no oculta el error cuando ya no puede hacer nada, lo deja subir. Al cambiar el orden de la copia y el horario, de noche ya no aparece «+ copia por correo», porque la capa silenciosa corta la llamada antes de llegar a ella. Deshaz los cambios al terminar.

## Facade

Con todo lo anterior, reservar una cita ya involucra a varios objetos: el constructor que valida horario y anticipación, una agenda que sabe qué consultorio está libre, la regla de una cita por paciente por día, el cobrador (con su adaptador) y el notificador (con sus decoradores). La página web de reservas, la pantalla de la recepción y, más adelante, una aplicación móvil necesitan hacer todo eso, en ese orden, sin olvidar un paso.

> **Imagínalo así.** Es la ventanilla de un hospital donde dices «quiero una cita con medicina general el lunes». Detrás de la ventanilla alguien revisa la agenda, confirma que no tengas otra cita ese día, cobra y te imprime el comprobante. Tú no hablas con cuatro oficinas: hablas con una ventanilla, y las oficinas siguen existiendo detrás para quien las necesite.

La **fachada** (*Facade*) es una interfaz simple delante de un subsistema complicado. No agrega lógica nueva ni esconde las piezas para siempre: las coordina en el orden correcto para el caso común.

```
class SistemaDeReservas:
    def reservar(self, paciente, servicio, inicio, ahora) -> Comprobante:
        borrador = (ConstructorDeCita(self.clinica, ahora)                     # 1. validar
                    .para(paciente).servicio(servicio).el(inicio).construir())
        if len(self.agenda.citas_del_paciente(paciente, borrador.inicio.date())) >= 1:
            raise ValueError(f"{paciente} ya tiene una cita ese día")         # 2. una por día
        consultorio = next(c for c in self.clinica.consultorios               # 3. consultorio
                           if self.agenda.libre(c, borrador.inicio, borrador.fin))
        cita = Cita(paciente, borrador.servicio, consultorio, borrador.inicio)
        pago = self.cobrador.cobrar(paciente, cita.servicio.precio)           # 4. cobrar
        self.agenda.agregar(cita)                                             # 5. guardar
        return Comprobante(cita, pago, self.notificador.enviar(cita))         #    y avisar
```

(El código del proyecto, en `fachada.py`, trae además los casos de error: sin consultorio libre o con el pago rechazado.)

*Diagrama: **Facade: una llamada afuera, seis adentro.** Participantes arriba: la página web (cliente), la fachada `SistemaDeReservas` y, detrás de una franja que marca el subsistema, `ConstructorDeCita`, `Agenda`, `Cobrador` y `Notificador`. El tiempo corre hacia abajo. ① La web llama `reservar("P-0042", "control", "2026-12-07T10:00")`. ② La fachada pide `construir()` al constructor, que valida horario y anticipación. ③ Pregunta a la agenda si el paciente ya tiene cita ese día. ④ Busca el primer consultorio libre: «Consultorio 1». ⑤ Llama `cobrar(15.00)` al cobrador, el precio del control. ⑥ Agrega la cita a la agenda. ⑦ Llama `enviar(cita)` al notificador. ⑧ Devuelve a la web el comprobante. La web conoce un solo método; el orden de los pasos vive en un solo lugar: la fachada.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html#05-diagrama-7))

Una buena fachada no impide usar las piezas directamente: si un reporte necesita la agenda, la consulta; la fachada es un atajo, no un muro. Y no hace el trabajo de los subsistemas, solo los llama en orden. Si empieza a calcular precios o a validar horarios por su cuenta, crece hasta el antipatrón del **objeto dios** (*god object*), la clase que sabe y hace todo.

La fachada más famosa de la web es la función `$()` de jQuery, que puso una sola cara delante de los DOM distintos de cada navegador de 2006: está contada a fondo en [Aplicaciones web, cap. 7 «jQuery y su época»](https://aaramirez.github.io/aplicaciones-web/07-jquery.html). En Java, SLF4J lleva el patrón en el nombre (*Simple Logging Facade for Java*, fachada simple de registro para Java): el código de la aplicación escribe contra la fachada y, al desplegar, se elige qué biblioteca de registro hace el trabajo. En Python, el módulo `shutil` ofrece «operaciones de alto nivel» sobre archivos, como copiar una carpeta entera, delante de las llamadas de bajo nivel de `os`.

## Patrones que se vuelven antipatrones: el Singleton

Bruno necesita la configuración de la clínica (las 2 horas de anticipación, las 24 horas para cancelar sin cargo) en varios lugares. Alguien le sugiere: «hazla Singleton, así hay una sola y todos la ven».

El **Singleton** es el quinto patrón creacional. Su intención, en el libro, es asegurar que una clase tenga una sola instancia y dar un punto de acceso global a ella. En Python, la versión clásica se escribe sobrescribiendo `__new__`:

```
class ConfiguracionGlobal:
    _instancia = None

    def __new__(cls):
        if cls._instancia is None:
            cls._instancia = super().__new__(cls)
            cls._instancia.anticipacion_horas = 2
        return cls._instancia

def puede_reservar_global(horas_antes: float) -> bool:
    return horas_antes >= ConfiguracionGlobal().anticipacion_horas
```

Cualquiera que escriba `ConfiguracionGlobal()` recibe el mismo objeto. Parece cómodo, y por eso es el patrón que casi todos aprenden primero. También es el que más problemas trae, por cuatro razones:

1. **Es una variable global con otro nombre.** Un cambio hecho en un rincón aparece en todos los demás, y nadie sabe quién lo hizo.
2. **Esconde las dependencias.** La firma `puede_reservar_global(horas_antes)` no dice que depende de la configuración.
3. **Rompe las pruebas.** Si una prueba pone la anticipación en 4 horas y no la devuelve a 2, la siguiente falla por algo que no hizo, y aparecen métodos como `_reiniciar()` que solo existen para deshacer el estado compartido.
4. **Complica la concurrencia.** Dos hilos pueden ver `_instancia is None` a la vez y crear dos instancias; las soluciones (candados, el *double-checked locking* de Java) traen su propia complejidad.

*Diagrama: **El Singleton esconde una dependencia; pasarla por parámetro la muestra.** Arriba, con el Singleton: tres funciones (la reserva, la cancelación y una prueba) apuntan con flechas punteadas, invisibles en sus firmas, a una sola caja `ConfiguracionGlobal`. La prueba escribe `anticipacion_horas = 4` y no lo devuelve, y la reserva, que corre después, lee 4 sin saberlo: el estado se filtró de una prueba a otra. Abajo, con la configuración pasada por parámetro: la raíz del programa crea una `Configuracion` y la entrega a cada función (flechas sólidas, visibles en la firma); la prueba crea la suya, con 4 horas, y no toca a nadie más.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html#05-diagrama-8))

Los propios autores del libro llegaron a la misma conclusión. En una entrevista de 2009, a quince años de la publicación, Erich Gamma contó que en una sesión de revisión de 2005 el grupo había pensado reorganizar el catálogo, y dijo: «estoy a favor de quitar el Singleton; su uso es casi siempre una señal de mal diseño» (en el original, *a design smell*). En la misma propuesta aparecía, como patrón nuevo, la inyección de dependencias.

¿Qué hacer entonces? Separar las dos ideas que el Singleton junta. «Una sola instancia» está bien: la configuración se lee una vez al arrancar. «Acceso global desde cualquier parte» es lo que hace daño. La alternativa es crear el objeto una vez, en el arranque, y **pasarlo** a quien lo necesita:

```
@dataclass(frozen=True)
class Configuracion:
    anticipacion_horas: float = 2

def puede_reservar(horas_antes: float, config: Configuracion) -> bool:
    return horas_antes >= config.anticipacion_horas
```

Ahora la firma dice de qué depende la función, cada prueba pasa la configuración que quiere y nada se filtra. Esa idea, llevada a todo el programa, es la inyección de dependencias del capítulo 6, donde los contenedores ofrecen un «singleton del contenedor»: una sola instancia, pero entregada desde afuera y no tomada de una variable global. Y si de verdad necesitas algo único en Python, el lenguaje ya lo trae: un **módulo** se ejecuta una sola vez y queda guardado en `sys.modules`, así que cualquier objeto definido en él es compartido por todos los que lo importan.

El Singleton no es el único patrón que se vuelve antipatrón sin necesidad: un Builder para un objeto de dos campos o una Abstract Factory con una sola familia agregan clases sin resolver nada. KISS y YAGNI, del capítulo 4, pesan más que el catálogo: un patrón se usa cuando aparece su problema.

## Lo que te llevas

**Reconocer un problema que ya tiene nombre.** Los patrones son soluciones con nombre a problemas que se repiten: una idea de Christopher Alexander para los edificios (1977) que la banda de los cuatro llevó al software en 1994, con 23 patrones en tres familias. Los creacionales esconden la decisión de qué clase crear: Factory Method la pasa a una subclase o a una función con un registro, Abstract Factory entrega familias que no se mezclan y Builder arma paso a paso y valida todo junto al final. Los estructurales combinan objetos: Adapter traduce una interfaz ajena sin tocarla, Decorator agrega responsabilidades en capas cuyo orden importa y Facade pone una sola puerta delante de un subsistema. El Singleton recuerda que un patrón también puede hacer daño: «una sola instancia» está bien; «acceso global desde cualquier parte» es una dependencia escondida. En todos se repiten los dos consejos del libro: programar contra interfaces y preferir la composición a la herencia. En el capítulo 6 siguen los patrones de comportamiento y la inyección de dependencias, que convierte el «pásalo por parámetro» en la forma de armar un programa entero.

## Pruébate

### Pruébate

- **¿Qué tiene un patrón de diseño que no tiene una biblioteca?**
  Respuesta: Un patrón es una forma de repartir responsabilidades que cada uno escribe a la medida de su programa; una biblioteca es código que se instala y se llama. El patrón aporta sobre todo un nombre compartido.
- **¿En qué se diferencian Factory Method y Abstract Factory?**
  Respuesta: Factory Method crea un producto, y la decisión de cuál queda en un método que las subclases sobrescriben (o, en Python, en una función con un registro). Abstract Factory crea una familia de productos que tienen que ir juntos, con un método por miembro y una fábrica por familia, para que no se mezclen.
- **¿Por qué el Builder valida en construir() y no en cada paso?**
  Respuesta: Porque varias reglas necesitan todos los datos a la vez: que una cita pise el almuerzo depende de la hora y de la duración del servicio. Además, así una cita a medio armar nunca existe fuera del constructor: o sale completa y válida, o no sale.
- **¿Qué parte del sistema conoce los centavos y los nombres en inglés de la pasarela de pago?**
  Respuesta: Solo el adaptador. El resto del sistema habla con la interfaz Cobrador, en dólares y con un Pago, así que cambiar de proveedor es escribir otro adaptador.
- **Con dos fallas del SMS, ¿por qué la bitácora tiene dos entradas si el registro está afuera de los reintentos y seis si está adentro?**
  Respuesta: Afuera, el registro ve una sola llamada, la que hizo a la capa de reintentos, y esa terminó bien. Adentro, la capa de reintentos llama tres veces al registro, que anota cada intento: dos fallas y un éxito, con dos líneas cada uno.
- **¿Qué dos ideas junta el Singleton y cuál de ellas causa los problemas?**
  Respuesta: Junta «una sola instancia» y «acceso global desde cualquier parte». La segunda es la que esconde dependencias, filtra estado entre pruebas y hace que un cambio en un rincón aparezca en todos. La alternativa es crear el objeto una vez y pasarlo a quien lo necesita.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es UML, quiénes lo crearon y qué otros diagramas define, además del de clases y el de secuencia?
   Pista: busca «UML diagram types» y «Booch Rumbaugh Jacobson».
2. ¿Qué es el *double-checked locking* y por qué en Java estuvo roto hasta que cambió el modelo de memoria?
   Pista: busca «double-checked locking is broken declaration».
3. ¿Por qué el principio de sustitución de Liskov (la L de SOLID) es lo que permite apilar decoradores o cambiar de adaptador sin que el resto del código lo note?
   Pista: busca «Liskov substitution principle decorator».
4. ¿Qué hace exactamente `frozen=True` en una dataclass de Python, qué error lanza si intentas cambiar un campo y qué no alcanza a impedir?
   Pista: busca «dataclass frozen FrozenInstanceError».
5. ¿Qué decía Christopher Alexander sobre la «cualidad sin nombre» en *The Timeless Way of Building* (1979)?
   Pista: busca «quality without a name Alexander».

## Para saber más

### Para saber más

- [Design Patterns (libro)](https://en.wikipedia.org/wiki/Design_Patterns) · la ficha del libro de 1994, con la lista de los 23 patrones por familia y las críticas que recibió, en inglés
- [Design Patterns 15 Years Later](https://www.informit.com/articles/article.aspx?p=1404056) · la entrevista de 2009 a Gamma, Helm y Johnson, con la propuesta de quitar el Singleton y agregar la inyección de dependencias, en inglés
- [Catálogo de patrones de diseño](https://refactoring.guru/es/design-patterns/catalog) · los 23 patrones con diagramas y ejemplos en varios lenguajes, en español
- [Python Design Patterns](https://python-patterns.guide/) · la guía de Brandon Rhodes sobre qué patrones GoF siguen teniendo sentido en Python y cuáles el lenguaje ya resuelve, en inglés
- [A Pattern Language](https://en.wikipedia.org/wiki/A_Pattern_Language) · el libro de arquitectura de 1977 donde nació la idea de patrón, en inglés
