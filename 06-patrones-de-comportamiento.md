---
titulo: "Patrones de comportamiento e inyección de dependencias"
curso: "Ingeniería de software"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Patrones de comportamiento e inyección de dependencias

*El capítulo 5 trató de cómo se crean y se arman los objetos; este trata de cómo se reparten el trabajo y cómo se hablan. Con la reserva de citas de Clínica Ejemplo, tres patrones de comportamiento a fondo: Strategy, para cambiar la regla de precio sin tocar el código que la usa; Observer, para que la agenda avise a quien le interese cuando se reserva o se cancela; y Command, para que la recepción pueda deshacer. Después, la galería con el resto de los 23 patrones, uno por tarjeta, y la inyección de dependencias: el servicio de reservas pide su base de datos, su reloj y su notificador en lugar de crearlos, y así se prueba sin tocar nada real. Cierra con los contenedores de inyección que usan Spring, ASP.NET Core, Angular, FastAPI y pytest.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html.

## Strategy

Lucía Paredes, la dueña de producto, trae tres historias nuevas para la reserva de citas. Joaquín Ferrer firmó convenios con empresas de la zona: sus empleados pagan un 20 % menos. En marzo habrá una jornada de vacunación con la vacuna a 5 USD. Y hay una tarifa social en conversación. Ninguna de estas reglas está en `datos/clinica.json`: son ejemplos nuevos de este capítulo, y lo único seguro es que vendrán más.

La primera versión de Bruno Salas es la que escribe casi todo el mundo:

```
def precio_con_if(servicio, regla):
    if regla == "lista":
        return servicio.precio
    elif regla == "convenio":
        return servicio.precio * Decimal("0.8")
    elif regla == "jornada":
        return Decimal("5.00") if servicio.codigo == "vacuna" else servicio.precio
    raise ValueError(f"Regla desconocida: {regla!r}")
```

Cada regla nueva es un `elif` más en una función que ya funciona, y cada cambio obliga a volver a probar todas las ramas. Si además el precio se calcula en la web, en la recepción y en el reporte de caja, la cadena de `if` se copia en los tres.

> **Imagínalo así.** Piensa en el GPS del teléfono. Le pides ir a la clínica y te pregunta cómo: en auto, a pie o en transporte público. La pantalla, el mapa y la voz que te guía son los mismos; lo que cambia es la forma de calcular la ruta. Cambiar de «auto» a «a pie» no reinstala la aplicación: elige otra estrategia y la misma pantalla la usa.

El patrón **estrategia** (*Strategy*) separa una familia de algoritmos intercambiables del código que los usa. Cada regla es una clase con el mismo método; el **contexto** (*context*), aquí el cotizador, guarda una y la llama sin saber cuál es:

```
class ReglaDePrecio(Protocol):
    nombre: str
    def precio(self, servicio: Servicio) -> Decimal: ...

class DescuentoConvenio:
    def __init__(self, porcentaje: int = 20) -> None:
        self.porcentaje = porcentaje
        self.nombre = f"Convenio con empresas (-{porcentaje} %)"

    def precio(self, servicio: Servicio) -> Decimal:
        return (servicio.precio * Decimal(100 - self.porcentaje) / 100).quantize(CENTAVO)

class Cotizador:
    def __init__(self, regla: ReglaDePrecio) -> None:
        self.regla = regla

    def cotizar(self, servicio: Servicio) -> str:
        return f"{servicio.nombre}: {self.regla.precio(servicio):.2f} USD ({self.regla.nombre})"
```

`ReglaDePrecio` es un `Protocol` de Python: no hace falta heredar de él, basta con tener un atributo `nombre` y un método `precio`. Es el **tipado estructural** (*structural typing*), el mismo que usa TypeScript, y es la forma más liviana de escribir «programa contra una interfaz». Con la regla de lista, una consulta general cuesta 25,00 USD; con el convenio, 20,00 USD; con la jornada, la vacunación baja de 10,00 a 5,00 USD y la consulta sigue en 25,00. El `Cotizador` es el mismo en los tres casos.

*Diagrama: **Strategy: el contexto no cambia, la regla sí.** Arriba, el diagrama de clases: `Cotizador` guarda una `ReglaDePrecio` (la flecha de composición) y solo conoce su método `precio(servicio)`. Debajo de la interfaz, tres estrategias concretas: `PrecioDeLista`, `DescuentoConvenio(20)` y `JornadaDeVacunacion`; una cuarta, `TarifaSocial`, con borde punteado, se agrega sin tocar nada de lo anterior. Abajo, la secuencia: ① la recepción le da al cotizador la regla del convenio; ② le pide `cotizar(consulta)`; ③ el cotizador llama `precio(consulta)` a la regla; ④ la regla devuelve 20,00; ⑤ el cotizador arma «Consulta general: 20.00 USD». A la derecha, la tabla de precios de los tres servicios con cada regla.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html#06-diagrama-1))

Agregar la tarifa social es escribir una clase nueva, sin abrir el cotizador ni las otras reglas. Es el principio abierto/cerrado del [capítulo 4](https://aaramirez.github.io/desarrollo-de-aplicaciones/04-codigo-limpio.html) otra vez, y es también la razón por la que Strategy se lleva tan bien con las pruebas: cada regla se prueba sola, con tres servicios, y el cotizador se prueba una vez con cualquier regla.

En Python hay una versión todavía más corta: una estrategia puede ser **una función**. Si una regla no necesita guardar datos, `def mitad_de_precio(servicio): return servicio.precio / 2` ya cumple el papel, y quien la usa recibe un `Callable[[Servicio], Decimal]`. Así funcionan `sorted(citas, key=lambda c: c.inicio)` o `max(servicios, key=precio)`: el parámetro `key` es una estrategia de comparación. Las clases ganan cuando la estrategia tiene configuración (el porcentaje del convenio) o un nombre que mostrar.

¿Cuándo no vale la pena? Cuando hay dos casos que nunca van a crecer. Un `if` con dos ramas es más claro que una interfaz con dos clases. La señal para pasar a Strategy es la segunda vez que copias la cadena de `if`, o la tercera rama que agregas.

> **Laboratorio interactivo: Strategy en vivo: cambia la regla de precio de una cita sin tocar el código que la usa**
>
> Elige la regla de precio y el servicio, y mira el precio, la clase de la estrategia y el código del cotizador, que no cambia. Después pulsa «Agregar la tarifa social» y compara qué hay que tocar con Strategy y qué hay que tocar en la versión con la cadena de if.
>
> Los precios de lista son los de `datos/clinica.json`; el convenio, la jornada y la tarifa social son reglas de ejemplo de este capítulo.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html#06-lab-1

### Práctica (en la terminal): Agrega una regla de precio sin tocar el cotizador

Vas a escribir una estrategia nueva y comprobar que el resto del código no cambia. Desde la carpeta `citas-ejemplo`, con el entorno virtual activado:

```
python -m cap06_patrones_de_comportamiento.demo
python -m pytest cap06_patrones_de_comportamiento/test_comportamiento.py -k precio -vv
```

1. Lee el bloque «Strategy» de la salida: los mismos dos servicios con tres reglas.
2. Abre `cap06_patrones_de_comportamiento/estrategias.py` y agrega, después de `JornadaDeVacunacion`, una clase `TarifaSocial` con `nombre = "Tarifa social"` y un método `precio` que devuelva `(servicio.precio / 2).quantize(CENTAVO)`.
3. En `cap06_patrones_de_comportamiento/demo.py`, importa `TarifaSocial` y agrégala a la tupla de reglas del bloque Strategy. Corre la demostración.
4. Corre `git diff` si el proyecto está en un repositorio, o compara a ojo: ¿cambió alguna línea de la clase `Cotizador`?

**Qué observar:** aparece una cuarta línea con la consulta general a 12.50 USD y la vacunación a 5.00 USD, y la clase `Cotizador` sigue intacta: la regla nueva entró como una clase nueva y una línea en la lista. Las pruebas de `-k precio` siguen pasando porque ninguna regla anterior se tocó. Para la misma regla en `precio_con_if`, habría que agregar un `elif` dentro de una función que ya estaba probada. Deshaz los cambios al terminar.

## Observer

Cuando un paciente reserva una cita, varias cosas tienen que pasar: sale un SMS de confirmación, el tablero de la recepción suma una cita al consultorio, y Elena Vidal pidió que quede una entrada para las estadísticas. Cuando alguien cancela, además, Joaquín quiere ofrecer el hueco a la **lista de espera**, otra regla nueva de este capítulo: los pacientes que no encontraron hora y pidieron que les avisen. Si la agenda llamara a cada uno de esos módulos, tendría que conocerlos a todos, y cada módulo nuevo obligaría a cambiarla.

> **Imagínalo así.** Es como suscribirse a las noticias de una biblioteca. La biblioteca no sabe qué hace cada lector con el aviso de que llegó un libro: uno corre a buscarlo, otro lo anota para después, otro avisa a un amigo. Solo mantiene la lista de suscritos y, cuando llega algo, avisa a todos. Quien se cansa, se borra de la lista, y la biblioteca no cambia nada.

El patrón **observador** (*Observer*) define una relación de uno a muchos: cuando un objeto, el **sujeto** (*subject*), cambia, avisa a todos los **observadores** (*observers*) que se suscribieron, sin saber qué hará cada uno. Es el mismo patrón que [Aplicaciones web, cap. 5 «Técnicas de manipulación del DOM»](https://aaramirez.github.io/aplicaciones-web/05-manipular-el-dom.html) muestra en el DOM, donde cada elemento es un sujeto y `addEventListener` agrega un observador; aquí está en su forma general.

```
class AgendaObservable:
    def __init__(self) -> None:
        self.citas = []
        self._observadores = []

    def suscribir(self, observador) -> None:
        self._observadores.append(observador)

    def reservar(self, cita: Cita) -> None:
        self.citas.append(cita)
        self._avisar("reservada", cita)

    def cancelar(self, cita: Cita) -> None:
        self.citas.remove(cita)
        self._avisar("cancelada", cita)

class ListaDeEspera:
    def actualizar(self, evento: str, cita: Cita) -> None:
        if evento == "cancelada" and self.esperando:
            paciente = self.esperando.popleft()
            self.ofertas.append(f"{paciente}: se liberó {cita.inicio:%d/%m %H:%M} en {cita.consultorio}")
```

La agenda solo conoce un método, `actualizar(evento, cita)`. El recordatorio por SMS, el tablero de la recepción y la lista de espera lo implementan cada uno a su modo. Para agregar las estadísticas de Elena no se toca la agenda: se escribe un observador y se suscribe. En Python, un observador también puede ser una función: el código del proyecto acepta `agenda.suscribir(lambda evento, cita: print(evento))`.

*Diagrama: **Observer: la agenda avisa, cada observador decide.** Arriba, el diagrama de clases: `AgendaObservable` con `suscribir()`, `desuscribir()` y la lista de observadores; la interfaz `Observador` con `actualizar(evento, cita)`; tres implementaciones: `RecordatorioSMS`, `TableroRecepcion` y `ListaDeEspera`. Abajo, la secuencia de una cancelación, con el tiempo hacia abajo: ① la recepción llama `cancelar(cita)` a la agenda; ② la agenda quita la cita; ③, ④ y ⑤ llama `actualizar("cancelada", cita)` a cada observador, en el orden en que se suscribieron. El SMS avisa al paciente, el tablero resta uno al Consultorio 2 y la lista de espera ofrece el hueco de las 09:00 a P-0107. La agenda no sabe cuántos observadores hay ni qué hace cada uno.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html#06-diagrama-2))

El patrón tiene costos que conviene conocer antes de usarlo en todas partes:

- **El flujo se vuelve difícil de seguir.** Leyendo `cancelar` no se ve que sale un SMS; hay que buscar quién se suscribió. En un sistema grande, un evento puede disparar una cadena de avisos que nadie dibujó.
- **El orden importa y casi nunca está escrito.** Si la lista de espera ofrece el hueco antes de que el tablero lo marque libre, la recepción puede ver datos viejos por un instante.
- **Un observador que falla puede cortar a los demás.** En la versión simple, una excepción en el primero impide que se avise al segundo; los sistemas de verdad atrapan el error de cada observador por separado.
- **Los observadores olvidados.** Un objeto suscrito que nunca se desuscribe sigue recibiendo avisos y no se libera de la memoria: el problema del **oyente caducado** (*lapsed listener*).

Observer está en todas partes con otros nombres. Las **señales** (*signals*) de Django avisan cuando se guarda un modelo; los **eventos** de los navegadores, de Node y de las interfaces de escritorio son observadores; y cuando el sujeto y los observadores viven en máquinas distintas y se comunican por una cola de mensajes, el patrón se llama **publicar y suscribir** (*publish/subscribe*), que se estudia con las colas y los patrones de integración en [Backend y APIs](https://aaramirez.github.io/backend/temario.html). La programación reactiva (los observables de RxJS en Angular) y las señales de los frameworks de interfaz son Observer con superpoderes, como cuenta [Aplicaciones web, cap. 15](https://aaramirez.github.io/aplicaciones-web/15-arbol-de-patrones.html).

## Command

En la recepción de Clínica Ejemplo, la persona que atiende el teléfono mueve citas todo el día: reserva una, la cambia de hora, cancela otra. A veces se equivoca de paciente o de hora, y pide lo que pide cualquiera que usa un editor de texto: un botón de deshacer.

> **Imagínalo así.** Piensa en la comanda de un restaurante. El mesero no cocina: escribe el pedido en un papel y lo deja en la cocina. Como el pedido es un papel, se puede poner en fila, se puede anular («la mesa 4 ya no quiere el postre») y al final del día se puede contar cuántos platos salieron. La acción se volvió una cosa que se guarda.

El patrón **comando** (*Command*) convierte una petición en un objeto. Cada comando sabe ejecutarse y, si se diseña para eso, deshacerse. Un **invocador** (*invoker*), aquí la recepción, ejecuta los comandos sin saber qué hacen y los guarda en un historial; el **receptor** (*receiver*), la agenda, es quien sabe agregar y quitar citas.

```
class MoverCita:
    def __init__(self, agenda, cita, nuevo_inicio) -> None:
        self.agenda, self.original = agenda, cita
        self.movida = replace(cita, inicio=nuevo_inicio)

    def ejecutar(self) -> None:
        self.agenda.quitar(self.original)
        self.agenda.agregar(self.movida)

    def deshacer(self) -> None:
        self.agenda.quitar(self.movida)
        self.agenda.agregar(self.original)

class Recepcion:
    def hacer(self, comando) -> None:
        comando.ejecutar()
        self.hechos.append(comando)
        self.deshechos.clear()          # una acción nueva borra lo que se podía rehacer

    def deshacer(self) -> None:
        comando = self.hechos.pop()
        comando.deshacer()
        self.deshechos.append(comando)
```

Con dos pilas, `hechos` y `deshechos`, la recepción deshace y rehace cualquier cantidad de pasos. La línea `self.deshechos.clear()` es la regla que usan todos los editores: si deshaces dos pasos y haces algo nuevo, lo que habías deshecho ya no se puede rehacer, porque la historia tomó otro camino.

*Diagrama: **Command: cada acción es un objeto, y el historial es una pila.** Arriba, el diagrama de clases: `Recepcion` (el invocador) guarda una lista de `Comando`; la interfaz `Comando` tiene `ejecutar()` y `deshacer()`; tres comandos concretos, `ReservarCita`, `MoverCita` y `CancelarCita`, guardan una referencia a `AgendaSimple` (el receptor), que es la única que sabe `agregar()` y `quitar()`. Abajo, las dos pilas en cuatro momentos: después de reservar dos citas, mover una y cancelar otra, `hechos` tiene cuatro comandos; dos «deshacer» pasan los dos de arriba a `deshechos`; un «rehacer» devuelve uno; y una acción nueva vacía `deshechos`.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html#06-diagrama-3))

Además de deshacer, convertir acciones en objetos permite:

- **Una bitácora.** La recepción guarda la descripción de cada comando: «mover 10:00 → 11:00 (P-0042)». Es la auditoría de lo que pasó, gratis.
- **Colas y tareas diferidas.** Un comando se puede guardar, enviar a otro proceso o ejecutar más tarde. Las colas de tareas en segundo plano, como Celery en Python, reciben exactamente eso: una acción con sus datos, para ejecutarla después.
- **Macros.** Una lista de comandos es un comando: «reprogramar la mañana del doctor» puede ser veinte `MoverCita` que se deshacen juntos.

La separación entre invocador y receptor también aparece en las interfaces: el botón «Cancelar cita» de la pantalla y el atajo de teclado ejecutan el mismo comando, y ninguno de los dos sabe cómo se cancela. En la arquitectura de un backend, la idea de separar las órdenes que cambian datos de las consultas que solo leen se llama CQRS y está en [Backend y APIs](https://aaramirez.github.io/backend/temario.html).

## La galería: el resto de los 23, uno por tarjeta

Con Factory Method, Abstract Factory, Builder, Adapter, Decorator y Facade del capítulo 5, el Singleton como advertencia y Strategy, Observer y Command aquí, quedan 13 de los 23. No se usan menos por estar en la galería: algunos, como Iterator o Template Method, están tan metidos en los lenguajes modernos que ya no se les ve. Cada tarjeta responde tres preguntas: qué problema resuelve, cómo se vería en la reserva de citas y dónde lo encuentras hoy.

**Creacional**

- **Prototype** (prototipo): crear objetos copiando uno existente en lugar de armarlo desde cero. En la clínica, el control de la semana siguiente es una copia de la cita de hoy con otra fecha: `dataclasses.replace(cita, inicio=...)`. En Python, `copy.copy` y `copy.deepcopy` lo resuelven.

**Estructurales**

- **Bridge** (puente): separar una abstracción de su implementación para que cada una crezca por su lado. Los tipos de aviso (recordatorio, cancelación, lista de espera) y los canales (SMS, correo) son dos jerarquías unidas por una referencia, en lugar de una clase por cada combinación. Los controladores de bases de datos de Java (JDBC) son el ejemplo clásico.
- **Composite** (compuesto): tratar igual a un objeto suelto y a un grupo de objetos. Un paquete «chequeo anual» con consulta, control y vacuna calcula su duración y su precio con los mismos métodos que un servicio suelto. El árbol del DOM y las carpetas de un disco son composites.
- **Flyweight** (peso ligero): compartir las partes que no cambian entre muchos objetos. Miles de citas apuntan a los mismos tres objetos `Servicio` en lugar de copiar el nombre, la duración y el precio en cada una. CPython guarda una sola copia de los enteros chicos, del −5 al 256.
- **Proxy** (sustituto): un objeto que se pone en el lugar de otro para controlar el acceso. Un proxy de la historia clínica la carga de la base de datos solo cuando alguien la pide, o revisa que quien la pide tenga permiso. La **carga diferida** (*lazy loading*) de los ORM funciona así.

**De comportamiento**

- **Chain of Responsibility** (cadena de responsabilidad): pasar una petición por una cadena de objetos hasta que uno la atiende o la rechaza. Los validadores de una reserva (horario, anticipación, una por día) en fila, y el primero que objeta corta la cadena. El *middleware* de los servidores web es una cadena.
- **Interpreter** (intérprete): representar una gramática pequeña con clases y evaluar frases escritas en ella. Reglas de precio escritas como texto («vacuna y jornada → 5») que el sistema evalúa. Las expresiones regulares y los motores de reglas de negocio usan la idea.
- **Iterator** (iterador): recorrer una colección sin conocer cómo está guardada. Un generador que entrega los huecos libres de un día, de a uno, solo cuando se le pide. En Python es el lenguaje mismo: cada `for` usa `__iter__` y cada función con `yield` es un iterador.
- **Mediator** (mediador): que varios objetos se coordinen a través de uno central en vez de hablarse entre sí. En el formulario de reserva, elegir el servicio cambia las horas disponibles y el precio; el formulario coordina las tres piezas y ninguna conoce a las otras. La torre de control de un aeropuerto es la imagen de siempre.
- **Memento** (recuerdo): guardar el estado de un objeto para restaurarlo después, sin exponer cómo está hecho por dentro. Guardar el borrador del formulario de reserva para volver atrás. Es la otra forma de deshacer, por fotos del estado en lugar de comandos.
- **State** (estado): un objeto que cambia de comportamiento cuando cambia su estado, con una clase por estado. Una cita reservada se puede confirmar o cancelar; una atendida, ninguna de las dos. Las máquinas de estado de los flujos de trabajo y de los protocolos de red se escriben así.
- **Template Method** (método plantilla): el esqueleto de un algoritmo en una clase base, con pasos que las subclases cambian. El reporte del día tiene siempre título, filas ordenadas y total; el de recepción y el de caja cambian solo cómo se escribe cada fila. `unittest.TestCase`, con `setUp` y `tearDown`, es un método plantilla.
- **Visitor** (visitante): agregar operaciones nuevas a una estructura de objetos sin cambiar sus clases. Recorrer la agenda (citas, bloqueos de consultorio, feriados) una vez para facturar y otra para exportar a un calendario. `ast.NodeVisitor` de Python recorre el árbol de un programa exactamente así.

*Diagrama: **State en la galería: el ciclo de vida de una cita.** Cuatro estados en cajas: `Reservada`, `Confirmada`, `Atendida` y `Cancelada`. Las flechas son las acciones permitidas: de `Reservada` a `Confirmada` con «confirmar»; de `Confirmada` a `Atendida` con «atender»; de `Reservada` y de `Confirmada` a `Cancelada` con «cancelar». `Atendida` y `Cancelada` son finales (doble borde). Abajo, el diagrama de clases: la clase base `EstadoCita` con `confirmar()`, `atender()` y `cancelar()`, que por omisión lanzan «no se puede…»; cada estado concreto sobrescribe solo las acciones que permite y devuelve el estado siguiente. En lugar de un `if estado == …` en cada método, cada clase sabe lo suyo.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html#06-diagrama-4))

El proyecto trae cinco de estos patrones escritos en pocas líneas, con la reserva de citas, en `cap06_patrones_de_comportamiento/galeria.py`: Iterator, Chain of Responsibility, State, Template Method y Prototype. Sus pruebas, en `test_comportamiento.py`, sirven de ejemplo de uso de cada uno.

> **Laboratorio interactivo: Galería interactiva: filtra los 23 patrones por familia y por el problema que resuelven**
>
> Filtra por familia (creacionales, estructurales, de comportamiento) y por el problema que tienes, o escribe una palabra. Cada tarjeta trae la intención del patrón, cómo se vería en la reserva de citas, dónde lo encuentras hoy y en qué capítulo se explica a fondo. Pulsa «Más» en una tarjeta para ver su nombre en español, dónde está hoy y si Python ya lo resuelve con el lenguaje.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html#06-lab-2

## Inyección de dependencias: pedir lo que necesitas en lugar de crearlo

Bruno escribe el servicio que reserva una cita de verdad: revisa la anticipación con la hora actual, revisa que el paciente no tenga otra cita ese día, guarda en la base de datos y avisa por SMS. Su primera versión crea todo lo que necesita:

```
class ServicioAcoplado:
    def reservar(self, paciente, servicio, inicio):
        repositorio = RepositorioSQLite("citas.db")      # un archivo en la carpeta actual
        ahora = datetime.now()                           # la hora real: cambia en cada corrida
        ...
        repositorio.guardar(cita)
        AvisadorSMS().avisar(paciente, ...)              # un SMS de verdad
```

Funciona en su computador. Pero Elena, cuando quiere escribir las pruebas, se encuentra con tres problemas. Cada prueba escribe en un archivo `citas.db` de verdad, que la siguiente prueba encuentra lleno. La regla de las 2 horas depende de `datetime.now()`, así que una prueba que pasa a las 9 de la mañana falla a las 4 de la tarde. Y cada corrida de las pruebas mandaría un SMS a un paciente. Para probar el servicio habría que cambiar su código.

> **Imagínalo así.** Piensa en un cocinero que, cada vez que va a cocinar, sale a comprar los ingredientes al mercado que él elige. Funciona, pero no se le puede pedir que pruebe una receta con otros tomates, ni que cocine cuando el mercado está cerrado. Un cocinero de restaurante dice qué necesita y alguien le deja los ingredientes en la mesa. El cocinero cocina igual con los tomates de siempre o con los de prueba, porque no es él quien los elige.

La **inyección de dependencias** (*dependency injection*, DI) es eso: un objeto declara lo que necesita, sus **dependencias** (*dependencies*), y alguien de afuera se las entrega ya armadas. La forma más común es la **inyección por el constructor** (*constructor injection*):

```
class ServicioDeReservas:
    def __init__(self, clinica: Clinica, repositorio: Repositorio, reloj: Reloj,
                 avisador: Avisador) -> None:
        self.clinica, self.repositorio = clinica, repositorio
        self.reloj, self.avisador = reloj, avisador

    def reservar(self, paciente, servicio, inicio) -> Cita:
        if inicio - self.reloj.ahora() < self.clinica.anticipacion_minima:
            raise ValueError("se reserva con al menos 2 horas de anticipación")
        if self.repositorio.cuantas_del_paciente(paciente, inicio.date()) >= 1:
            raise ValueError(f"{paciente} ya tiene una cita ese día")
        cita = Cita(paciente, self.clinica.servicio(servicio), self.clinica.consultorios[0], inicio)
        self.repositorio.guardar(cita)
        self.avisador.avisar(paciente, f"cita el {inicio:%d/%m %H:%M}")
        return cita
```

`Repositorio`, `Reloj` y `Avisador` son `Protocol`: interfaces que dicen qué métodos hacen falta. En producción se le pasan las piezas reales (`RepositorioSQLite`, `RelojDelSistema`, `AvisadorSMS`); en las pruebas, unas falsas que el [capítulo 8](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html) llama **dobles de prueba** (*test doubles*): un `RepositorioEnMemoria`, un `RelojFijo` que siempre dice «viernes 4 de diciembre de 2026, 09:00» y un `AvisadorFalso` que guarda los avisos en una lista. El servicio no cambia ni una línea.

```
servicio = ServicioDeReservas(clinica, RepositorioEnMemoria(), RelojFijo(AHORA), AvisadorFalso())
```

¿Y quién arma las piezas reales? Un solo lugar del programa, al arrancar, que Mark Seemann llamó la **raíz de composición** (*composition root*). En el proyecto es la función `armar_produccion()`: es el único código que nombra `RepositorioSQLite` y `AvisadorSMS`. Todo lo demás recibe interfaces.

*Diagrama: **Sin inyección y con inyección.** A la izquierda, sin inyección: `ServicioAcoplado` en el centro, con tres flechas que salen de él hacia `RepositorioSQLite`, `datetime.now()` y `AvisadorSMS` (las crea él); una prueba que quiere usarlo arrastra las tres, marcadas como efectos reales: un archivo real, la hora real y un SMS real. A la derecha, con inyección: `ServicioDeReservas` depende solo de tres interfaces (`Repositorio`, `Reloj`, `Avisador`); dos raíces de composición le entregan piezas distintas: `armar_produccion()` las reales y la prueba, `RepositorioEnMemoria`, `RelojFijo` y `AvisadorFalso`. Las flechas de dependencia apuntan hacia las interfaces, no hacia las clases concretas.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html#06-diagrama-5))

Hay otras dos formas de entregar las dependencias, que Martin Fowler describió en su artículo de enero de 2004, el que le dio nombre al patrón: por un **método asignador** (*setter injection*), después de crear el objeto, y por una interfaz que el objeto implementa para recibirlas (*interface injection*). La del constructor es la preferida porque el objeto nunca existe a medio armar. Y en funciones sueltas, la inyección es simplemente un parámetro: `puede_reservar(horas_antes, config)` del capítulo 5 ya era inyección.

Dos ideas vecinas se confunden con esta. La **inversión de control** (*inversion of control*, IoC) es más amplia: el framework llama a tu código, en lugar de que tu código llame al framework, y se resume como el «principio de Hollywood», no nos llames, nosotros te llamamos. La inyección de dependencias es una forma de inversión de control aplicada a cómo se consiguen las dependencias. Y el **principio de inversión de dependencias**, la D de SOLID del [capítulo 4](https://aaramirez.github.io/desarrollo-de-aplicaciones/04-codigo-limpio.html), dice *hacia dónde* deben apuntar las dependencias (hacia las abstracciones); la inyección es la técnica que lo hace posible en el código.

Fíjate en que ya usaste inyección de dependencias sin saberlo: en `pytest`, una prueba que escribe `def test_reserva(servicio, avisador):` recibe esos objetos porque pytest busca **fixtures** con esos nombres, los arma (y arma las que ellas piden) y se los entrega. La prueba pide; pytest inyecta.

> **Laboratorio interactivo: Con y sin inyección: reemplaza la base de datos real por una falsa y mira qué código tiene que cambiar**
>
> Elige la versión del servicio (sin inyección o con inyección) y qué piezas quieres reemplazar en la prueba: la base de datos, el reloj o el SMS. El laboratorio marca las líneas del servicio que habría que editar, corre una prueba simulada y muestra qué efectos reales produjo: archivos escritos, mensajes enviados y si el resultado depende de la hora.
>
> Simulación: no se escribe ningún archivo ni se envía ningún mensaje. La prueba reserva una consulta general para hoy a las 11:30 y espera que se acepte; con la hora real, el resultado depende de cuándo la corras.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html#06-lab-3

### Práctica (en la terminal): Mira a pytest inyectar las piezas de cada prueba

Vas a correr las pruebas del servicio de reservas y pedirle a pytest que muestre qué fixtures recibió cada una. Desde la carpeta `citas-ejemplo`, con el entorno virtual activado:

```
python -m pytest cap06_patrones_de_comportamiento/test_inyeccion.py -vv
python -m pytest cap06_patrones_de_comportamiento/test_inyeccion.py --fixtures-per-test
python -m cap06_patrones_de_comportamiento.demo
```

1. En la salida de `--fixtures-per-test`, busca `test_reserva_y_avisa_sin_tocar_nada_real` y lee qué fixtures usó y de dónde salieron.
2. Abre `test_inyeccion.py` y mira el fixture `servicio`: pide a su vez el fixture `avisador`. Busca en la salida si los dos aparecen.
3. Lee `test_el_mismo_servicio_con_la_base_de_datos_real`: usa el fixture `tmp_path` que trae pytest y un `RepositorioSQLite` de verdad, con el mismo `ServicioDeReservas`.
4. En la salida de la demostración, lee el bloque «Inyección de dependencias».

**Qué observar:** `servicio` y `avisador` aparecen en la lista de la primera prueba, aunque la prueba nunca llamó a esas funciones: pytest vio los nombres en los parámetros y las armó en orden, primero `avisador` y después `servicio`, que lo necesita. La prueba con SQLite usa el mismo servicio con otra pieza: no hubo que cambiar el servicio para probarlo contra una base real, solo la raíz de composición de esa prueba. En la demostración, la reserva «avisa» sin mandar nada, y la segunda reserva del mismo día se rechaza gracias al repositorio en memoria. Ninguna prueba dejó un archivo `citas.db` en la carpeta del proyecto.

## Contenedores de inyección y cómo los usan los frameworks

En un programa chico, la raíz de composición es una función de diez líneas. En una aplicación con doscientas clases, armar el árbol a mano se vuelve tedioso: el servicio de reservas necesita el repositorio, que necesita la conexión, que necesita la configuración… Para eso existen los **contenedores de inyección** (*dependency injection containers*, también llamados contenedores de IoC): un objeto al que se le registra qué clase entregar para cada interfaz y que, cuando se le pide algo, arma todo el árbol solo.

El proyecto trae uno de unas cincuenta líneas, `contenedor.py`, para ver por dentro lo que hacen los grandes:

```
contenedor = Contenedor()
contenedor.instancia(Clinica, cargar_clinica())
contenedor.registrar(Repositorio, RepositorioEnMemoria)
contenedor.registrar(Reloj, lambda: RelojFijo(AHORA))
contenedor.registrar(Avisador, AvisadorFalso)
contenedor.registrar(ServicioDeReservas)

servicio = contenedor.resolver(ServicioDeReservas)
```

Al resolver `ServicioDeReservas`, el contenedor lee las anotaciones de tipo de su constructor (`clinica: Clinica`, `repositorio: Repositorio`, …), resuelve cada una (recursivamente, por si a su vez tienen dependencias) y recién entonces construye el servicio. El orden en que se crean las piezas es de las hojas hacia la raíz: `RepositorioEnMemoria`, `RelojFijo`, `AvisadorFalso` y al final `ServicioDeReservas`. A esa forma de resolver por los tipos se le llama **autoconexión** (*autowiring*).

*Diagrama: **Cómo resuelve un contenedor.** A la izquierda, el registro: una tabla con cada interfaz y lo que se entrega (`Clinica` → la instancia leída del JSON; `Repositorio` → `RepositorioEnMemoria`, única; `Reloj` → `RelojFijo`, por una función; `Avisador` → `AvisadorFalso`, única; `ServicioDeReservas` → él mismo). En el centro, el pedido `resolver(ServicioDeReservas)` y el árbol que el contenedor recorre: lee las cuatro anotaciones del constructor, baja a cada una y construye las que faltan en orden ①②③ (la clínica ya existe), y por último ④ el servicio. A la derecha, los tres ciclos de vida: única (*singleton*, la misma instancia siempre), transitoria (*transient*, una nueva cada vez) y por petición (*scoped*, una por cada petición web). Abajo, lo que el contenedor detecta al armar: una dependencia circular `Huevo → Gallina → Huevo`.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html#06-diagrama-6))

Un contenedor resuelve, además, tres cosas que a mano se olvidan:

- **El ciclo de vida** (*lifetime*): cuántas instancias hay de cada cosa. Una **única** (*singleton*) se crea la primera vez y se reutiliza; una **transitoria** (*transient*) se crea cada vez que alguien la pide; y en los servidores web existe la **por petición** (*scoped*), una por cada petición que llega. Aquí está la forma sana del Singleton del capítulo 5: una sola instancia, pero entregada por el contenedor y no tomada de una variable global.
- **Los errores de armado**, al arrancar y con un mensaje claro: «nadie registró Clinica» en lugar de un `AttributeError` en mitad de una reserva.
- **Las dependencias circulares**: si A necesita B y B necesita A, el contenedor lo dice en vez de entrar en un bucle infinito.

Así lo hacen los frameworks, todos con la misma idea y distinta sintaxis:

| Framework | Lenguaje | Cómo se declara una dependencia | Ciclos de vida |
|---|---|---|---|
| Spring | Java, Kotlin | Parámetros del constructor de una clase con `@Component` o `@Service` | *singleton* por omisión, *prototype* y por petición |
| ASP.NET Core | C# | Parámetros del constructor; se registra con `AddSingleton`, `AddScoped` o `AddTransient` | los tres de la tabla de arriba |
| Angular | TypeScript | `inject(ServicioDeCitas)` o parámetros del constructor de una clase con `@Injectable` | único en la raíz o por componente |
| NestJS | TypeScript | Parámetros del constructor de un proveedor con `@Injectable` | único por omisión, por petición y transitorio |
| FastAPI | Python | `Depends(obtener_repositorio)` en los parámetros de la función de una ruta | por petición, con caché dentro de la petición |
| pytest | Python | El nombre del parámetro de la prueba es el de un fixture | por prueba, módulo o sesión |

En Python no hace falta un contenedor la mayoría de las veces: la raíz de composición a mano es corta y se lee mejor. Hay bibliotecas como `dependency-injector` para proyectos grandes, y los frameworks como FastAPI traen el suyo. En Java y en C#, en cambio, el contenedor es parte del paisaje: casi ninguna aplicación de Spring o de ASP.NET Core arma su árbol a mano. Cómo llegó la inyección al navegador con AngularJS en 2010, con su contenedor que leía los nombres de los parámetros, está en [Aplicaciones web, cap. 10 «MVC en el cliente y Angular»](https://aaramirez.github.io/aplicaciones-web/10-mvc-en-el-cliente.html), que trae un laboratorio con un inyector de verdad.

El contenedor también tiene su antipatrón. Si las clases, en lugar de recibir sus dependencias, le piden cosas al contenedor desde adentro (`contenedor.resolver(Repositorio)` en mitad de `reservar`), el contenedor se vuelve un Singleton gigante con otro nombre: las dependencias vuelven a esconderse. Ese uso se llama **localizador de servicios** (*service locator*). La regla es que solo la raíz de composición habla con el contenedor.

> **En la práctica.** En un proyecto real, la inyección de dependencias se nota sobre todo en las pruebas y en los cambios de proveedor. Un equipo que inyecta su repositorio puede correr cientos de pruebas unitarias en segundos con un repositorio en memoria, y dejar unas pocas de integración contra la base de verdad: es la pirámide del capítulo 8. Cuando la clínica cambie de proveedor de SMS, se escribe un `AvisadorNuevo` y se cambia una línea en la raíz de composición. Y cuando un servicio de producción necesita un reloj controlable (para probar qué pasa a fin de mes o en un cambio de horario), la inyección es lo que hace posible probarlo un martes cualquiera.

## Dónde siguen: los patrones de cada tipo de aplicación están en Aplicaciones web, Frontend, Backend y APIs y Aplicaciones móviles

Los patrones de estos dos capítulos son generales: sirven en cualquier programa con objetos, sea una página web, un servidor o una aplicación de teléfono. Cada tipo de aplicación, además, tiene sus patrones propios, que combinan estos y agregan otros a escala de arquitectura. Cada uno está en su curso:

- **La web, época por época**: [Aplicaciones web, cap. 15 «El árbol genealógico de los patrones»](https://aaramirez.github.io/aplicaciones-web/15-arbol-de-patrones.html) cuenta de dónde viene cada idea de los frameworks actuales: Front Controller, Template View, MVC de servidor, la delegación de eventos (Observer en el DOM), la fachada de jQuery, el enlace de datos, la inyección de dependencias de Angular y el DOM virtual de React.
- **El frontend de hoy**: contenedor y presentación, hooks personalizados, máquinas de estado y arquitectura por funcionalidades, en [Frontend](https://aaramirez.github.io/frontend/temario.html).
- **El backend y la integración**: repositorio, Unit of Work, servicio de dominio, CQRS, publicar y suscribir, saga, *outbox* y *circuit breaker*, en [Backend y APIs](https://aaramirez.github.io/backend/temario.html).
- **Las aplicaciones móviles**: MVC, MVP, MVVM, MVI, BLoC y arquitectura limpia, en [Aplicaciones móviles](https://aaramirez.github.io/aplicaciones-moviles/temario.html).

Lo que estos capítulos dejan para todos esos cursos es el vocabulario: cuando un framework dice que su almacén de estado «notifica a los suscriptores», que su enrutador recibe sus servicios «inyectados» o que su *middleware* «envuelve» la petición, ya sabes qué patrón hay debajo y qué esperar de él.

## Lo que te llevas

**Depender de interfaces y recibir las dependencias desde afuera.** Los patrones de comportamiento reparten el trabajo entre objetos que no se conocen. Strategy pone cada regla en su clase (o en una función) y deja que el contexto la use sin saber cuál es, así que una regla nueva no toca el código que ya funciona. Observer deja que un sujeto avise a muchos sin conocerlos, a cambio de un flujo más difícil de seguir. Command convierte cada acción en un objeto que se guarda, se encola y se deshace. Los otros 13 patrones de la galería resuelven problemas igual de concretos, y varios ya vienen dentro de Python. La inyección de dependencias junta todas esas ideas: un objeto declara lo que necesita, una raíz de composición le entrega las piezas reales o las de prueba, y el mismo código sirve en producción y en una prueba de milisegundos. Los contenedores automatizan ese armado y manejan los ciclos de vida, y solo la raíz debería hablar con ellos. En el capítulo 7, el manejo de errores agrega una pieza que estos patrones usan sin decirlo: qué hace cada objeto cuando algo sale mal.

## Pruébate

### Pruébate

- **¿Qué cambia y qué no cambia cuando se agrega una regla de precio con Strategy?**
  Respuesta: Se agrega una clase nueva (o una función) con el método precio. No cambian el cotizador ni las otras reglas, que siguen probadas tal como estaban. Con la cadena de if, en cambio, hay que editar la función que ya funcionaba.
- **¿Por qué una función de Python puede ser una estrategia?**
  Respuesta: Porque en Python las funciones son valores: se pasan como argumentos y se llaman igual que un método. Si la regla no necesita guardar datos, una función que recibe un servicio y devuelve un precio cumple el mismo contrato que una clase con un método precio.
- **¿Qué sabe la agenda de sus observadores?**
  Respuesta: Solo que tienen un método actualizar(evento, cita), o que son funciones que reciben esos dos datos. No sabe cuántos son ni qué hace cada uno: el SMS, el tablero y la lista de espera pueden agregarse o quitarse sin cambiar la agenda.
- **¿Por qué la recepción vacía la pila de deshechos cuando ejecuta un comando nuevo?**
  Respuesta: Porque la historia tomó otro camino: lo que se había deshecho dependía de un estado que la acción nueva ya cambió, y rehacerlo podría dejar la agenda incoherente. Es la regla de deshacer de todos los editores.
- **¿Qué problemas de pruebas tiene un servicio que crea su base de datos, usa datetime.now() y manda el SMS por dentro?**
  Respuesta: Las pruebas escriben en una base real que queda sucia para la siguiente, el resultado de la regla de anticipación depende de la hora a la que se corre la prueba y cada corrida mandaría mensajes reales. Para probarlo habría que cambiar su código.
- **¿Qué diferencia hay entre usar un contenedor desde la raíz de composición y pedirle cosas desde adentro de una clase?**
  Respuesta: Desde la raíz, el contenedor arma el árbol y cada clase recibe sus dependencias por el constructor, a la vista en su firma. Pedirle cosas desde adentro es el localizador de servicios: la dependencia se esconde otra vez, como con un Singleton.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la programación reactiva y en qué se diferencia un observable de RxJS de un Observer clásico?
   Pista: busca «ReactiveX observable vs observer pattern».
2. ¿Qué son la covarianza y la contravarianza, y por qué importan al escribir una interfaz como ReglaDePrecio con tipos genéricos?
   Pista: busca «covariance contravariance Python typing».
3. ¿Cómo implementan el deshacer los editores de texto colaborativos, donde dos personas editan a la vez?
   Pista: busca «operational transformation» y «CRDT undo».
4. ¿Qué es el patrón Null Object y por qué Gamma lo propuso para una nueva edición del catálogo?
   Pista: busca «Null Object pattern Bobby Woolf».
5. ¿Cómo resuelve Dagger la inyección de dependencias al compilar, en lugar de al ejecutar, y por qué eso importa en Android?
   Pista: busca «Dagger compile-time dependency injection».

## Para saber más

### Para saber más

- [Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html) · el artículo de Martin Fowler de 2004 que le dio nombre a la inyección de dependencias, con sus tres formas, en inglés
- [Dependency injection in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection) · la documentación del contenedor de .NET, con los ciclos de vida singleton, scoped y transient explicados, en inglés
- [Dependencies (FastAPI)](https://fastapi.tiangolo.com/tutorial/dependencies/) · la inyección de dependencias de FastAPI con Depends, en Python, en inglés
- [How to use fixtures (pytest)](https://docs.pytest.org/en/stable/how-to/fixtures.html) · los fixtures de pytest, que son inyección de dependencias en las pruebas, en inglés
- [Strategy](https://refactoring.guru/es/design-patterns/strategy) · el patrón con diagramas y ejemplos en varios lenguajes; desde ahí se navega al resto del catálogo, en español
