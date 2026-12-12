---
titulo: "Arquitectura como decisión: ADR, C4 y atributos de calidad"
curso: "Ingeniería de software"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Arquitectura como decisión: ADR, C4 y atributos de calidad

*La arquitectura de un sistema no es un dibujo con cajas ni una lista de tecnologías: son las pocas decisiones que después cuesta mucho cambiar. Este capítulo sigue a la reserva de citas de Clínica Ejemplo mientras el equipo decide dónde guardar las citas y cómo mandar los recordatorios: cómo se convierte «que sea rápido y que no se caiga» en atributos de calidad que se pueden medir, por qué ganar en uno casi siempre es perder en otro, cómo se deja cada decisión por escrito en un ADR y cómo se dibuja el sistema en los cuatro niveles del modelo C4.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html.

## Qué es arquitectura y qué no

Hasta el capítulo 8, el trabajo de Bruno Salas en la reserva de citas cabía en una función o en una clase: si mañana descubre un nombre más claro, lo cambia en dos minutos y las pruebas le dicen si rompió algo. Pero hay preguntas que el equipo tuvo que contestar antes de escribir la primera línea, y que no se cambian en dos minutos: ¿dónde se guardan las citas?, ¿la página habla directo con la base de datos o pasa por una API?, ¿el correo de confirmación se manda en el momento o después? Esas preguntas son la arquitectura.

> **Imagínalo así.** Piensa en la remodelación de una casa. Pintar una pared es una tarde de trabajo; si no te gusta, la vuelves a pintar. Mover una pared de carga es otra cosa: hay que apuntalar el techo, pedir un ingeniero, romper el piso. Nadie discute la pintura con el arquitecto, pero sí dónde van las paredes que sostienen la casa. La arquitectura de un sistema son sus paredes de carga.

No hay una definición única. La norma ISO/IEC/IEEE 42010 habla de los conceptos o propiedades fundamentales de un sistema: sus elementos, sus relaciones y los principios de su diseño y su evolución. Grady Booch, uno de los creadores del lenguaje de modelado UML, la resumió de forma más útil para el día a día: toda arquitectura es diseño, pero no todo diseño es arquitectura; la arquitectura son las decisiones de diseño significativas, y lo significativo se mide por el **costo de cambiarlas**. Martin Fowler, en su artículo «Who Needs an Architect?» (2003), cita a Ralph Johnson, uno de los cuatro autores de *Design Patterns*: la arquitectura son «las decisiones que te gustaría tomar bien desde el principio», y también «lo importante, sea lo que sea».

Las tres ideas apuntan al mismo lugar: la **arquitectura de software** (*software architecture*) es el conjunto de decisiones de un sistema que después cuesta mucho cambiar, y que por eso conviene pensar con cuidado y dejar por escrito. En la reserva de citas, algunas lo son y otras no:

| Decisión | ¿Arquitectura? | Por qué |
|---|---|---|
| El nombre de la función que calcula el cargo | No | Se cambia en minutos; el editor renombra todos los usos |
| El color del botón «Reservar» | No | Una línea de CSS |
| Dónde se guardan las citas (un archivo, SQLite, un servidor de base de datos) | Sí | Cambiarla obliga a migrar los datos y a reescribir cómo se leen |
| Si la página habla con una API o directo con la base | Sí | Define qué piezas existen y quién depende de quién |
| Si el recordatorio se manda en el momento o desde un proceso aparte | Sí | Cambia qué pasa cuando el correo no responde |
| El lenguaje en que se escribe la API | Sí | Cambiarlo es reescribir todo |

*Diagrama: **Decisiones de la reserva de citas, ordenadas por lo que cuesta cambiarlas.** Una flecha horizontal va de «barato de cambiar» a la izquierda a «caro de cambiar» a la derecha. Sobre ella, en orden: el nombre de una variable, el color de un botón, la biblioteca para formatear fechas, el formato del JSON de la API, dónde se guardan las citas, el lenguaje de la API. Una línea punteada vertical separa el diseño del día a día (izquierda, en gris) de la arquitectura (derecha, en color). Debajo, dos rótulos: a la izquierda «puertas de dos vías: se prueba y, si no sirve, se vuelve atrás»; a la derecha «puertas de una vía: se piensa, se escribe un ADR».* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html#09-diagrama-1))

Jeff Bezos usó en su carta a los accionistas de Amazon de 2015 una imagen que se volvió popular entre arquitectos: hay decisiones que son **puertas de una sola vía** (una vez que cruzas, volver cuesta muchísimo) y otras que son **puertas de dos vías** (si no te gusta lo que hay del otro lado, regresas). Las primeras merecen análisis cuidadoso; las segundas, rapidez. Tratar todo como de una vía paraliza al equipo en reuniones sobre el color del botón; tratar todo como de dos vías decide en cinco minutos dónde viven los datos.

Y la arquitectura **no** es un diagrama (el diagrama la muestra, pero las decisiones existen aunque nadie las dibuje), ni la lista de tecnologías de moda (una tecnología es la consecuencia de una decisión), ni un documento enorme que se escribe al principio y no se vuelve a abrir: en un equipo ágil se decide de a poco, cuando aparece la pregunta, y queda escrita en documentos cortos.

## Atributos de calidad: rendimiento, disponibilidad, seguridad, mantenibilidad

Cuando Joaquín Ferrer, el administrador de Clínica Ejemplo, pidió las reservas en línea, dijo dos cosas: lo que quería que hiciera («que los pacientes reserven y cancelen sus citas») y cómo quería que lo hiciera («que sea rápido, que no se caiga y que los datos de los pacientes estén seguros»). En el capítulo 2 las segundas se llamaron requisitos no funcionales, y son las que mandan en la arquitectura: casi cualquiera puede reservar una cita, pero no cualquiera lo hace en un segundo con 200 pacientes a la vez.

A esas cualidades se las llama **atributos de calidad** (*quality attributes*): propiedades medibles de un sistema que dicen qué tan bien hace lo que hace. La norma ISO/IEC 25010 los ordena en un modelo de calidad del producto (eficiencia de desempeño, compatibilidad, fiabilidad, seguridad, mantenibilidad y otros). Para empezar alcanza con cuatro:

- **Rendimiento** (*performance*): qué tan rápido responde y cuánto trabajo aguanta. Se mide con la **latencia** (*latency*), el tiempo que tarda una respuesta, y con el **rendimiento por unidad de tiempo** (*throughput*), cuántas peticiones atiende por segundo. La latencia se informa con percentiles: «el 95 % responde en menos de 1 segundo» dice más que un promedio, que esconde a quien esperó diez.
- **Disponibilidad** (*availability*): qué fracción del tiempo el sistema funciona cuando alguien lo necesita. Se expresa en porcentaje, y el porcentaje se nombra por sus nueves: «tres nueves» es 99,9 %.
- **Seguridad** (*security*): que solo quien debe pueda ver o cambiar cada dato. Se parte en **confidencialidad** (*confidentiality*), **integridad** (*integrity*) y disponibilidad. Los datos de salud la vuelven prioritaria aquí. Cómo se ataca y se defiende un sistema está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).
- **Mantenibilidad** (*maintainability*): qué tan fácil es cambiar el sistema sin romperlo. Los capítulos 4 a 8 la cuidaron en pequeño; la arquitectura la protege en grande, separando las piezas para que un cambio en una no obligue a tocar las demás.

El problema es que «rápido», «que no se caiga» y «seguro» no se pueden medir, y lo que no se mide no se comprueba. Len Bass, Paul Clements y Rick Kazman, del Instituto de Ingeniería de Software (SEI) de la Universidad Carnegie Mellon, propusieron en su libro *Software Architecture in Practice* una forma de escribirlos que obliga a precisar: el **escenario de atributo de calidad** (*quality attribute scenario*). Tiene seis partes, y se parece mucho a un criterio de aceptación del capítulo 2:

*Diagrama: **Un escenario de atributo de calidad, de izquierda a derecha.** Seis cajas unidas por flechas. ① Fuente: «200 pacientes». ② Estímulo: «abren la agenda al mismo tiempo». Las dos entran a ③ Artefacto: «la API de reservas», dentro de un recuadro que es ④ Entorno: «operación normal, lunes a las 07:00». De la API sale ⑤ Respuesta: «devuelve las horas libres», y de ella ⑥ Medida de la respuesta: «en menos de 1 s para el 95 % de las peticiones». Debajo, en gris, el pedido original de Joaquín: «que sea rápido», con una flecha hacia el escenario que dice «se vuelve medible».* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html#09-diagrama-2))

La **fuente** (*source*) es quién provoca la situación; el **estímulo** (*stimulus*), lo que pasa; el **artefacto** (*artifact*), la parte del sistema que lo recibe; el **entorno** (*environment*), en qué condiciones; la **respuesta** (*response*), qué debe hacer el sistema, y la **medida de la respuesta** (*response measure*), el número que dice si se cumplió.

Con el mismo molde, Lucía Paredes, la dueña de producto, y Elena Vidal, la analista de calidad, escribieron con Joaquín los demás escenarios. Disponibilidad: «si se cae el servidor de la API en horario de atención, el sistema vuelve a aceptar reservas en menos de 15 minutos y no se pierde ninguna cita confirmada». Seguridad: «si alguien que no inició sesión pide las citas de un paciente, el sistema responde que no está autorizado y registra el intento». Mantenibilidad: «agregar un servicio nuevo, por ejemplo Odontología, toma menos de un día de trabajo y no cambia el código de las reglas de reserva». Cada uno se puede probar, y cada uno empuja la arquitectura hacia un lado distinto.

### La disponibilidad, con números

Los nueves engañan, porque 99 % suena casi perfecto. Pero un año tiene 525.600 minutos, y el 1 % restante son 5.256 minutos, casi cuatro días caído. Cada nueve más divide ese tiempo por diez, y suele multiplicar el esfuerzo.

| Disponibilidad | Caído como máximo al año | Al mes (30 días) |
|---|---|---|
| 99 % | 3,7 días | 7 h 12 min |
| 99,9 % | 8 h 46 min | 43,2 min |
| 99,99 % | 52,6 min | 4,3 min |
| 99,999 % | 5,3 min | 26 s |

Dos reglas explican casi todas las decisiones de disponibilidad. Cuando un pedido necesita **varias piezas en serie** (la aplicación web, la API y la base de datos), las disponibilidades se multiplican y el total es peor que la peor pieza: tres al 99,5 % dan 98,5 %. Cuando hay **copias en paralelo** y basta con una, el sistema falla solo si fallan todas: dos copias al 99,5 % dan 99,9975 %, si fallan de forma independiente. La redundancia mejora solo la pieza que se duplica.

La tercera palanca se olvida: el tiempo de reparación. La disponibilidad de una pieza es el **tiempo medio entre fallas** (*MTBF*, *mean time between failures*) dividido por la suma de ese tiempo y el **tiempo medio de reparación** (*MTTR*, *mean time to repair*). Un servidor que falla una vez al mes y tarda cuatro horas en volver da 99,45 %; si una alarma avisa enseguida y alguien lo reinicia en 15 minutos, el mismo servidor da 99,97 %, sin comprar nada. Los objetivos de disponibilidad que se acuerdan con el negocio y cómo se operan (SLO, presupuestos de error, guardias) son parte de [DevOps](https://aaramirez.github.io/devops/temario.html).

### Práctica (en la terminal): Calcula los nueves de la reserva de citas

Vas a comprobar las dos reglas con las cuentas del proyecto. Necesitas `citas-ejemplo` con su entorno virtual, como en el capítulo 1. Desde la raíz del proyecto:

```
# Windows
.venv\Scripts\activate
python -m cap09_arquitectura_como_decision.disponibilidad

# macOS y Linux
source .venv/bin/activate
python -m cap09_arquitectura_como_decision.disponibilidad
```

1. Busca en la primera tabla cuánto puede caerse al mes un sistema de tres nueves.
2. Lee el bloque de la reserva de citas: en serie, con dos copias de la API y con dos copias de todo.
3. Abre `cap09_arquitectura_como_decision/disponibilidad.py`, cambia en `main()` la disponibilidad de `base` de `0.995` a `0.9999` y vuelve a correrlo. Al terminar, deshaz el cambio.

**Qué observar:** tres nueves son 43,2 minutos al mes. Las tres piezas al 99,5 % en serie dan 98,507 %, unos 5,4 días caídos al año; duplicar solo la API sube el total a apenas 99,000 %, porque la web y la base siguen solas, y hace falta duplicar las tres para llegar a 99,993 %. En el paso 3 mejora la línea en serie, pero la web y la API siguen limitando el total: manda el eslabón más débil. Al final, reparar en 15 minutos en lugar de 4 horas sube un servidor de 99,448 % a 99,965 %.

## Compromisos: no se puede tener todo

Si todos los atributos pudieran subir a la vez, la arquitectura sería fácil. No funciona así: casi cada táctica que mejora un atributo empeora otro, o el costo, o la complejidad. A esa tensión se la llama **compromiso** (*trade-off*), y elegir bien los compromisos es el centro del trabajo de arquitectura.

> **Imagínalo así.** Un auto no puede ser a la vez el más rápido, el que menos gasta, el más barato y el más espacioso. El deportivo gana en velocidad y pierde en consumo y precio; la camioneta familiar gana en espacio y pierde en velocidad. Ninguno está mal hecho: cada uno eligió qué sacrificar. Por eso no existe «la mejor arquitectura», sino la que mejor encaja con lo que se pide.

En la reserva de citas aparecen los compromisos clásicos:

- **Disponibilidad contra consistencia.** Una copia de la base en otro servidor mantiene las reservas si la primera se cae. Pero si las dos aceptan reservas mientras no se hablan, dos pacientes pueden quedarse con la misma hora. Se gana disponibilidad y se arriesga la **consistencia** (*consistency*): que todos vean los mismos datos.
- **Rendimiento contra frescura.** Guardar en memoria las horas libres (una **caché**, *cache*) abre la agenda al instante, pero la lista puede estar unos segundos vieja.
- **Seguridad contra facilidad de uso.** Un código enviado al teléfono en cada reserva protege la cuenta, pero complica la reserva a quien solo quiere ver al médico.
- **Mantenibilidad contra rendimiento.** Capas y módulos con interfaces claras facilitan el cambio, a cambio de algo más de trabajo en cada llamada.
- **Todo contra el costo.** Cada copia, cada servidor más y cada herramienta de monitoreo se paga cada mes, y alguien tiene que entenderla.

*Diagrama: **Las tácticas y lo que cada una tira hacia arriba y hacia abajo.** Cinco filas, una por táctica de la reserva de citas: copia de la base de datos, caché de horas libres, código por teléfono al reservar, capas y módulos, alarmas y reinicio rápido. Siete columnas: rendimiento, disponibilidad, consistencia, seguridad, facilidad de uso, mantenibilidad y costo. En cada celda, un triángulo verde hacia arriba si la táctica mejora ese atributo, uno naranja hacia abajo si lo empeora (en el costo, si cuesta más) y un guion si no lo toca. Ninguna fila es toda verde; las alarmas y las capas son las que menos pagan.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html#09-diagrama-3))

El SEI formalizó esta mirada en el **método de análisis de compromisos de arquitectura** (*ATAM*, *Architecture Tradeoff Analysis Method*), publicado alrededor del año 2000: en un taller se ordenan los escenarios por importancia y dificultad, y se buscan los **puntos de compromiso**, decisiones que afectan a varios atributos en direcciones opuestas. Un proyecto pequeño no necesita el taller, pero sí su pregunta: ¿qué atributo importa más aquí, y cuál estamos dispuestos a sacrificar?

Joaquín fue claro después del mes de prueba: nunca dos pacientes a la misma hora en el mismo consultorio. La integridad de la agenda está por encima de la disponibilidad de 24 horas (la clínica atiende de lunes a viernes de 08:00 a 17:00) y de poder crecer a muchas sedes. Ese orden de prioridades permite decidir, y queda escrito en el ADR de la sección siguiente.

> **Laboratorio interactivo: Balanza de atributos: sube la disponibilidad y mira qué pasa con el costo y la complejidad**
>
> Elige la disponibilidad que pide el negocio y activa las tácticas una por una: una segunda copia de la aplicación, una réplica de la base de datos, alarmas con reinicio rápido y un segundo centro de datos. El laboratorio calcula la disponibilidad que logras, los minutos caídos al mes y al año, el costo mensual relativo y la complejidad, y dice qué atributo pagó cada mejora. Busca la combinación más barata que cumple tres nueves, y luego intenta llegar a cinco. Los números de las piezas son simulados.
>
> Simulado: cada pieza tiene un tiempo entre fallas y de reparación inventado; el costo y la complejidad son unidades relativas, no dinero. Las copias se suponen independientes, y pasar de una a otra funciona el 99,995 % de las veces.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html#09-lab-2

## Registros de decisiones de arquitectura (ADR)

Seis meses después del lanzamiento llega al equipo una desarrolladora nueva. Ve que las citas están en SQLite, una base de datos en un archivo, y piensa: «esto no escala, hay que pasarlo a un servidor». No sabe que el equipo ya lo pensó ni que nadie en la clínica administraría ese servidor. Sin esa historia tiene dos malas opciones: aceptar la decisión sin entenderla o cambiarla sin saber qué rompe.

> **Imagínalo así.** La historia médica de un paciente no guarda solo el tratamiento: guarda por qué el médico lo eligió, con los datos que tenía ese día. El médico que lo atiende un año después la lee antes de cambiar nada. Un registro de decisiones de arquitectura es la historia médica del sistema.

El **registro de decisión de arquitectura** (*ADR*, *Architecture Decision Record*) es un documento corto que guarda una sola decisión con su contexto y sus consecuencias. Lo propuso Michael Nygard el 15 de noviembre de 2011 en «Documenting Architecture Decisions»: en lugar de un gran documento que nadie actualiza, archivos de una o dos páginas guardados en el mismo repositorio que el código. Cada ADR tiene cinco partes:

- **Título**: una frase corta con la decisión, numerada. «3. Guardar las citas en SQLite con una restricción única».
- **Estado** (*status*): propuesta, aceptada, rechazada, obsoleta o reemplazada por otra.
- **Contexto** (*context*): las fuerzas en juego: el problema, las restricciones y los atributos de calidad que importan.
- **Decisión** (*decision*): lo que se decidió, en voz activa: «Vamos a…». Conviene nombrar las opciones descartadas.
- **Consecuencias** (*consequences*): lo bueno y lo malo que viene después. Toda decisión tiene costos.

Nygard pedía escribirlos como «una conversación con un futuro desarrollador». Este es el ADR 3 del proyecto, un poco recortado (completo en `cap09_arquitectura_como_decision/adr/`):

```
# 3. Guardar las citas en SQLite con una restricción única

Fecha: 2026-10-26

## Estado

Aceptada

## Contexto

Durante el mes de prueba (ver la 2) hubo dos reservas dobles: dos pacientes con la misma hora en el mismo
consultorio, porque dos reservas llegaron casi a la vez y cada una leyó el archivo antes de que la otra lo
escribiera. […] La clínica sigue sin nadie que administre un servidor de base de datos.

Atributos de calidad en juego: integridad de los datos (lo más importante), simplicidad de operación, rendimiento
suficiente para tres consultorios.

## Decisión

Vamos a guardar las citas en SQLite, la base de datos en un archivo que viene con Python (`sqlite3`), con una
restricción única sobre (consultorio, inicio). […]

## Consecuencias

- La regla «una hora, una cita» la garantiza la base, no la buena voluntad del código. […]
- SQLite admite un solo escritor a la vez. Con tres consultorios sobra; si la clínica abre sedes y las reservas
  crecen mucho, habrá que revisar esta decisión (y escribir la que la reemplace).
```

El detalle más importante del formato: las decisiones **no se borran**. Primero el equipo guardó las citas en un archivo JSON (ADR 2), razonable para un mes de prueba. Cuando las reservas dobles mostraron su límite, nadie editó el ADR 2: se escribió el 3 con lo aprendido y el 2 pasó a «Reemplazada por la 3». Quien llega lee los dos y ve también lo que ya se probó y no funcionó. Por eso los números no se reutilizan.

*Diagrama: **El ciclo de vida de un ADR, con los del proyecto.** Un estado inicial, «Propuesta», del que salen dos flechas: «se acepta en la revisión» hacia «Aceptada» y «se descarta» hacia «Rechazada». De «Aceptada» salen otras dos: «ya no aplica» hacia «Obsoleta» y «otra decisión la cambia» hacia «Reemplazada por la N». A la derecha, los cuatro ADR de la reserva de citas, cada uno en su estado: el 1 y el 3 en Aceptada, el 2 en Reemplazada con una flecha que apunta al 3, y el 4 en Propuesta. Abajo, la regla: el archivo nunca se borra; cambia su estado.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html#09-diagrama-4))

¿Qué merece un ADR? Lo que costaría caro cambiar y alguien va a preguntar «¿por qué así?»: dónde viven los datos, cómo se comunican las piezas, qué es síncrono y qué asíncrono, qué biblioteca grande se adopta, qué no se va a hacer. No lo merece lo que el código ya explica o se cambia en una tarde: eso es pintura.

Hay variantes: **MADR** (*Markdown Architectural Decision Records*) agrega las opciones con sus pros y contras, y las **declaraciones Y** (*Y-statements*) de Olaf Zimmermann lo comprimen en una frase («en el contexto de…, frente a…, decidimos…, para lograr…, aceptando…»). El Technology Radar de Thoughtworks puso los ADR livianos en su anillo «adoptar» en 2018, con la recomendación de guardarlos en el control de versiones y no en una wiki, para que cambien junto al código.

### Práctica (en la terminal): Lista, revisa y escribe un ADR

Vas a ver los cuatro ADR del proyecto, crear el quinto y ver qué le falta. Desde la raíz de `citas-ejemplo`, con el entorno virtual activado:

```
python -m cap09_arquitectura_como_decision.adr listar
python -m cap09_arquitectura_como_decision.adr nuevo "Mandar recordatorios por SMS"
python -m cap09_arquitectura_como_decision.adr revisar
```

1. En la lista, mira el estado de cada uno y abre el ADR 2 y el ADR 3 en tu editor: busca qué dice cada uno del otro.
2. Crea el ADR 5 y corre `revisar`. Lee los tres problemas.
3. Escribe el contexto, la decisión y las consecuencias del ADR 5 en cinco o seis líneas: Joaquín pregunta si los recordatorios pueden ir por mensaje de texto, que cuesta por mensaje. Vuelve a correr `revisar`.
4. Al terminar, borra el archivo `0005-…md`: las pruebas del proyecto esperan cuatro ADR.

**Qué observar:** el ADR 2 dice «Reemplazada por la 3» y el 3 empieza su contexto con «ver la 2»: la historia se lee en los dos sentidos. Recién creado, el ADR 5 está «Propuesta» y `revisar` responde `5 ADR revisados, 3 problemas` y sale con código 1, lo que necesitaría una revisión automática para frenar una *pull request* con un ADR a medias. En el paso 3 lo difícil no es el formato, sino las consecuencias: qué cuesta cada mensaje y cómo comprobarías que los pacientes leen más un SMS que un correo.

## El modelo C4: contexto, contenedores, componentes y código

Los dibujos de arquitectura tienen mala fama: flechas sin rótulos, colores sin significado, un diagrama que mezcla servidores, clases y personas. Simon Brown propuso el **modelo C4** (*C4 model*) para ordenarlos, a partir de los cursos de arquitectura que daba a equipos de desarrollo: sus raíces son de 2006 a 2009 y el nombre «C4» se usó por primera vez a comienzos de 2011, inspirado en UML y en el modelo de vistas 4+1. La idea es tener **varios diagramas de un mismo modelo**, cada uno con un nivel de detalle, en lugar de uno que intenta mostrarlo todo.

> **Imagínalo así.** Un mapa en el teléfono no muestra a la vez el país y el número de cada casa. Alejado ves países; acercas y aparecen ciudades, barrios y al final cada calle. Es el mismo mapa, y cada nivel responde una pregunta distinta. El modelo C4 es ese zoom aplicado a un sistema.

Las cuatro C son los cuatro niveles:

1. **Contexto del sistema** (*system context*): el sistema como una sola caja, las personas que lo usan y los otros sistemas con los que habla. No hay tecnología: se entiende sin saber programar, y es el diagrama que se le muestra a Joaquín. Aquí: el paciente y la recepción usan «Reservas en línea», que habla con un servicio de correo y con el sistema administrativo que factura.
2. **Contenedores** (*containers*): el zoom dentro del sistema. Un **contenedor**, en C4, es algo que tiene que estar corriendo (o guardando datos) para que el sistema funcione: una aplicación web en el navegador, una API en un servidor, una base de datos, una tarea programada. La palabra **no tiene nada que ver con Docker**; la página del modelo lo aclara con un «Not Docker!». Aquí aparecen tecnologías y protocolos: la aplicación web llama a la API (Python) con JSON sobre HTTPS, la API usa la base SQLite y la tarea de recordatorios lee la base y pide los correos.
3. **Componentes** (*components*): el zoom dentro de un contenedor. En la API: las rutas HTTP, el servicio de reservas con las reglas, el calendario de horas libres y el repositorio que habla con la base.
4. **Código** (*code*): el zoom dentro de un componente, con sus clases e interfaces (un diagrama de clases de UML, por ejemplo). El propio modelo **no recomienda** dibujarlo salvo para los componentes más importantes o complejos: los editores lo generan cuando hace falta.

*Diagrama: **La reserva de citas en los cuatro niveles del C4.** Cuatro paneles de izquierda a derecha, cada uno un zoom del anterior, unidos por una lupa. Nivel 1, contexto: Paciente y Recepción (personas) usan «Reservas en línea» (caja de color), que manda correos por el Servicio de correo y avisa al Sistema administrativo (cajas grises, externas). Nivel 2, contenedores: dentro de un borde punteado «Reservas en línea», la Aplicación web, la API de reservas, la Base de datos SQLite (cilindro) y la tarea de Recordatorios, con flechas rotuladas «JSON/HTTPS» y «SQL». Nivel 3, componentes de la API: Rutas HTTP, Servicio de reservas, Calendario y Repositorio de citas. Nivel 4, código del Servicio de reservas: las clases ServicioDeReservas, Cita y la interfaz RepositorioDeCitas. Bajo cada panel, para quién es: todos; el equipo; quien trabaja en la API; quien trabaja en ese componente.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html#09-diagrama-5))

El modelo no impone una notación: basta con un título, una leyenda, y que cada caja diga su nombre, su tipo, su tecnología y qué hace. Las flechas van en una dirección y llevan rótulo, porque una flecha sin rótulo obliga a adivinar. Además de los cuatro niveles, C4 propone diagramas complementarios: el de **despliegue** (*deployment*), que muestra en qué servidores corre cada contenedor, y el **dinámico** (*dynamic*), que muestra el orden de las llamadas en un caso de uso concreto.

Cada vez más, los diagramas se escriben como texto en el repositorio, junto a los ADR (**diagramas como código**, *diagrams as code*). Brown creó Structurizr, con un lenguaje para describir el modelo una vez y sacar de él las vistas. Un pedazo del modelo de la reserva de citas, en `cap09_arquitectura_como_decision/c4/reserva-de-citas.dsl`:

```
reservas = softwareSystem "Reservas en línea" "Ofrece las horas libres y toma las reservas." {
    web = container "Aplicación web" "Las pantallas de reservar y cancelar." "HTML y JavaScript"
    api = container "API de reservas" "Aplica las reglas y guarda las citas." "Python"
    base = container "Base de datos" "Las citas, una por consultorio y hora (ADR 3)." "SQLite"
}
paciente -> web "Usa" "HTTPS"
web -> api "Pide horas libres y reserva" "JSON sobre HTTPS"
api -> base "Lee y escribe citas" "SQL"
```

El modelo se escribe **una vez** y las vistas lo filtran: la de contexto muestra `reservas` como una caja y la de contenedores la abre. Un cambio se edita en una línea y llega a todas las vistas. Otras herramientas públicas entienden la misma idea: Mermaid tiene una sintaxis C4 (`C4Context`, `C4Container`) que se dibuja en el navegador, y PlantUML tiene la biblioteca C4-PlantUML.

> **Laboratorio interactivo: Dibuja la reserva de citas en los cuatro niveles del C4 y acerca o aleja el zoom**
>
> Toca una caja con lupa para entrar en ella: el sistema se abre en sus contenedores, la API en sus componentes y el servicio de reservas en sus clases. Usa la ruta de arriba para alejar el zoom. En cada nivel, el laboratorio dice para quién es el diagrama, cuántos elementos tiene y qué pregunta responde, y lista sus relaciones con su rótulo. Prueba a buscar en qué nivel aparece por primera vez la palabra SQLite, y en cuál desaparece el paciente.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html#09-lab-1

### Práctica (en el navegador): Dibuja el contexto en Mermaid Live

Vas a dibujar el nivel 1 escrito como texto en el editor público de Mermaid, que no pide registro. Abre [mermaid.live](https://mermaid.live), borra el ejemplo del panel de código y pega el contenido de `cap09_arquitectura_como_decision/c4/contexto.mmd`, que tiene esta forma (aquí, recortado):

```
C4Context
  title Nivel 1, contexto: las reservas en línea de Clínica Ejemplo
  Person(paciente, "Paciente", "Reserva, consulta y cancela sus citas.")
  System(reservas, "Reservas en línea", "Ofrece las horas libres, toma las reservas y aplica las reglas de la clínica.")
  System_Ext(correo, "Servicio de correo", "Envía confirmaciones y recordatorios.")
  Rel(paciente, reservas, "Reserva y cancela citas", "HTTPS")
```

1. Mira el diagrama que aparece a la derecha y compáralo con el nivel 1 del laboratorio.
2. Agrega una persona: `Person(joaquin, "Administración", "Revisa las reservas del mes.")` y una relación `Rel(joaquin, reservas, "Consulta el informe")`.
3. Reemplaza el contenido por el de `c4/contenedores.mmd` y busca qué cajas nuevas aparecen.

**Qué observar:** en el nivel 1 no aparece ninguna tecnología salvo el protocolo de las flechas, y el servicio de correo se dibuja distinto (es externo, `System_Ext`). Al pegar el nivel 2 aparece un borde con el nombre del sistema y adentro sus contenedores, entre ellos la base SQLite con forma de cilindro (`ContainerDb`). El dibujo lo acomoda Mermaid: si las cajas quedan en un orden raro, cambia el orden de las líneas.

## Cómo elegir una arquitectura

Queda la pregunta que más asusta: ¿cómo se elige? No hay receta, pero sí un proceso que evita los dos errores comunes: elegir lo que está de moda y elegir lo que el equipo ya conoce sin preguntarse si sirve.

*Diagrama: **Cómo se toma una decisión de arquitectura, como un ciclo.** Cinco pasos en círculo, en el sentido del reloj. ① Impulsores: los dos o tres escenarios de calidad más importantes y las restricciones (presupuesto, equipo, plazos). ② Opciones: dos o tres alternativas reales, no una sola. ③ Evaluar: recorrer cada escenario con cada opción y anotar los compromisos. ④ Decidir y escribir: un ADR con el contexto, la decisión y las consecuencias. ⑤ Comprobar: una prueba de concepto o una medición que confirme lo que se supuso. Desde ⑤, una flecha punteada vuelve a ① con el rótulo «cambió el contexto: se escribe el ADR que reemplaza al anterior». En el centro, el ejemplo: «¿dónde guardar las citas?».* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html#09-diagrama-6))

1. **Los impulsores** (*architectural drivers*). Antes de mirar tecnologías, los dos o tres escenarios que más importan y las restricciones fijas: presupuesto, equipo, plazos, lo que ya existe. En la clínica: la integridad de la agenda, nadie que administre servidores y un equipo pequeño que programa en Python.
2. **Las opciones**. Al menos dos de verdad; con una sola no hay decisión, hay costumbre. Para las citas: JSON con un candado en el código, SQLite o un servidor de base de datos.
3. **Evaluar**. Cada escenario contra cada opción: ¿dos reservas simultáneas?, ¿quién la administra?, ¿y si la clínica crece? Alcanza una tabla pequeña.
4. **Decidir y escribir**. La decisión va a un ADR, con las opciones descartadas y las consecuencias que se aceptan.
5. **Comprobar**. Lo supuesto se confirma con algo que corre: una prueba con dos reservas simultáneas contra SQLite, una medición de la latencia con datos de un año. Si se automatiza, avisa cuando un cambio futuro rompe el atributo.

Dos consejos completan el proceso. **Empieza simple**: cada pieza agregada es algo más que puede fallar, que hay que entender y que hay que pagar. Dan McKinley lo llamó en 2015 «elegir tecnología aburrida» (*choose boring technology*): cada equipo tiene pocas «fichas de innovación» para gastar, y conviene gastarlas donde el negocio gana algo, no en la base de datos. Y **no decidas todo el primer día**: las puertas de dos vías pueden esperar; las de una vía merecen una conversación hoy.

Este capítulo es dueño del método para decidir y documentar; los **estilos concretos** que aparecen entre las opciones se explican en los cursos de cada tipo de aplicación. Monolito, monolito modular, capas, arquitectura hexagonal, microservicios, arquitectura orientada a eventos y sus compromisos están en [Backend y APIs](https://aaramirez.github.io/backend/temario.html); cómo se organiza una aplicación en el navegador (componentes, estado, arquitectura por funcionalidades, micro frontends), en [Frontend](https://aaramirez.github.io/frontend/temario.html); y los patrones de una app móvil (MVVM, MVI, arquitectura limpia, *offline-first*), en [Aplicaciones móviles](https://aaramirez.github.io/aplicaciones-moviles/temario.html). Con este capítulo, cada estilo se lee como lo que es: una respuesta posible, con sus compromisos, a unos impulsores concretos.

> **En la práctica.** En los equipos que usan ADR, los registros viven en una carpeta del repositorio (`docs/adr/` o `doc/architecture/decisions/` son nombres frecuentes) y entran por *pull request* como cualquier cambio, así que la decisión se revisa y se discute antes de aceptarla; el estado «Propuesta» dura lo que dura esa revisión. Hay herramientas públicas que ayudan sin ser obligatorias: adr-tools, de Nat Pryce, crea y enlaza los archivos desde la línea de comandos (como hace en pequeño `adr.py` del proyecto), y Log4brains publica la colección como un sitio navegable. Los diagramas C4 se guardan al lado, como texto (Structurizr DSL, Mermaid o C4-PlantUML), para que el dibujo no se aleje del código. Y vale la idea de Nygard: un ADR corto que existe vale más que un documento perfecto que nadie escribió.

## Lo que te llevas

**Decidir por escrito: cada decisión con su contexto, sus opciones y sus consecuencias.** La arquitectura no es el dibujo ni la lista de tecnologías, sino las pocas decisiones de un sistema que después cuesta mucho cambiar, las paredes de carga de la casa. Para tomarlas bien, primero se convierte el «que sea rápido y que no se caiga» en escenarios de atributos de calidad que se pueden medir: rendimiento, disponibilidad, seguridad y mantenibilidad, con su fuente, su estímulo y su medida. Después se acepta que no se puede tener todo: cada táctica mejora un atributo y paga en otro, y elegir es decir qué se sacrifica. La decisión queda en un ADR de una o dos páginas, en el repositorio, que no se borra cuando cambia, sino que se reemplaza por otro. Y el sistema se dibuja con el zoom del modelo C4: contexto para todos, contenedores para el equipo, componentes para quien trabaja adentro, y el código solo cuando de verdad ayuda. En el capítulo siguiente, esas decisiones y todo el código del equipo pasan por otro filtro: la revisión entre personas.

## Pruébate

### Pruébate

- **¿Qué distingue una decisión de arquitectura de una decisión de diseño cualquiera?**
  Respuesta: El costo de cambiarla. Renombrar una función se deshace en minutos; cambiar dónde se guardan los datos obliga a migrarlos y a reescribir partes del sistema.
- **¿Por qué «que sea rápido» no sirve como requisito y cómo se arregla?**
  Respuesta: Porque no se puede medir ni comprobar. Se reescribe como un escenario de atributo de calidad con fuente, estímulo, artefacto, entorno, respuesta y una medida concreta, por ejemplo «en menos de 1 segundo para el 95 % de las peticiones».
- **Tres piezas en serie tienen cada una 99,5 % de disponibilidad. ¿Cuánto da el total y por qué duplicar solo una no basta?**
  Respuesta: Unos 98,5 %, porque en serie las disponibilidades se multiplican. Duplicar una pieza mejora solo esa pieza; el total queda limitado por las que siguen solas.
- **¿Qué cambia si el tiempo de reparación de un servidor baja de 4 horas a 15 minutos?**
  Respuesta: Su disponibilidad sube (de 99,45 % a 99,97 % si falla una vez al mes), porque la disponibilidad es el tiempo entre fallas dividido por ese tiempo más el de reparación. Se mejora sin comprar otra copia.
- **¿Qué se hace con un ADR cuando la decisión cambia?**
  Respuesta: No se borra ni se edita para que parezca que siempre fue así: se escribe un ADR nuevo con lo aprendido y el estado del anterior pasa a «Reemplazada por la N». Los números no se reutilizan.
- **¿Qué es un contenedor en el modelo C4 y qué no es?**
  Respuesta: Algo que tiene que estar corriendo o guardando datos para que el sistema funcione: una aplicación web, una API, una base de datos, una tarea programada. No tiene relación con los contenedores de Docker.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema CAP sobre la consistencia y la disponibilidad cuando se corta la red entre dos copias, y por qué se lo critica?
   Pista: busca «CAP theorem Brewer 2000 Gilbert Lynch» y «PACELC».
2. ¿Qué es la ley de Conway y qué tiene que ver la forma de un equipo con la arquitectura del sistema que construye?
   Pista: busca «Conway's law 1968» e «inverse Conway maneuver».
3. ¿Qué son los percentiles p50, p95 y p99 de la latencia y por qué el p99 importa más de lo que parece en un sistema con muchas llamadas?
   Pista: busca «tail latency» y «The Tail at Scale».
4. ¿Qué es el modelo de vistas 4+1 de Philippe Kruchten y qué muestra cada vista?
   Pista: busca «4+1 view model Kruchten 1995».
5. ¿Qué son las funciones de aptitud (*fitness functions*) de una arquitectura evolutiva y cómo se automatizan?
   Pista: busca «architectural fitness functions Building Evolutionary Architectures».

## Para saber más

### Para saber más

- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) · el artículo de Michael Nygard (2011) que propuso los ADR, en inglés
- [Architectural Decision Records](https://adr.github.io/) · plantillas, herramientas y ejemplos de ADR, incluido MADR, en inglés
- [The C4 model for visualising software architecture](https://c4model.com/) · el sitio de Simon Brown con los cuatro niveles, la notación y ejemplos, en inglés
- [Structurizr DSL](https://docs.structurizr.com/dsl) · el lenguaje para escribir un modelo C4 como texto, en inglés
- [C4 Diagrams en Mermaid](https://mermaid.js.org/syntax/c4.html) · la sintaxis C4 que usa la práctica del capítulo, en inglés
- [Software Architecture Guide](https://martinfowler.com/architecture/) · la guía de Martin Fowler sobre qué es la arquitectura y por qué importa, en inglés
