---
titulo: "Requisitos e historias de usuario"
curso: "Ingeniería de software"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/desarrollo-de-aplicaciones/02-requisitos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Requisitos e historias de usuario

*«Queremos que los pacientes reserven citas en línea» parece un pedido claro hasta que alguien pregunta qué pasa a las 11:45, quién puede cancelar o qué tan rápido tiene que responder. Este capítulo convierte esa frase en requisitos funcionales y no funcionales, en historias de usuario con criterios de aceptación escritos con Dado, Cuando y Entonces, en historias pequeñas que cumplen INVEST y en un mapa que dice qué va en la primera entrega.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/desarrollo-de-aplicaciones/02-requisitos.html.

## Requisitos funcionales y no funcionales

En el capítulo 1, Joaquín Ferrer pidió en una frase lo que quiere para Clínica Ejemplo: «queremos que los pacientes reserven citas en línea». Es una buena frase para empezar una conversación y una pésima frase para empezar a programar. Bruno Salas, el desarrollador, podría escribir algo esta misma tarde, pero tendría que decidir solo decenas de cosas que nadie le dijo: qué servicios se reservan, con cuánta anticipación, qué pasa con el almuerzo, si un paciente puede tener dos citas el mismo día. Cada decisión que tome sin preguntar es una apuesta, y en el capítulo 1 viste lo que cuesta perderla cuando se descubre en producción.

Un **requisito** (*requirement*) es algo que el sistema debe hacer o una condición que debe cumplir para resolver el problema de quien lo pide. Se suelen separar en dos grandes grupos.

> **Imagínalo así.** Cuando encargas una casa, le dices al arquitecto «tres dormitorios, una cocina abierta y un patio». Eso es lo que la casa tiene que tener. Pero también esperas que no se llueva, que aguante un sismo, que la luz del día entre en la cocina y que la cuenta de electricidad no sea una fortuna, aunque quizá no lo digas. Lo primero se ve en el plano; lo segundo se nota cuando ya vives en ella. Un buen arquitecto pregunta por las dos cosas.

Los **requisitos funcionales** (*functional requirements*) dicen **qué hace** el sistema: el paciente ve los horarios libres, reserva uno, recibe un correo de confirmación, cancela su cita; la recepción ve la agenda del día por consultorio. Son los «tres dormitorios y la cocina».

Los **requisitos no funcionales** (*non-functional requirements*) dicen **qué tan bien** lo hace y bajo qué condiciones: qué tan rápido responde, cuántas horas al día está disponible, quién puede ver qué datos, si se usa bien desde un celular. También se les llama **atributos de calidad** (*quality attributes*). La norma ISO/IEC 25010 los ordena en un modelo de calidad del producto que, en su versión de 2023, tiene nueve características: adecuación funcional, eficiencia de desempeño, compatibilidad, capacidad de interacción, fiabilidad, seguridad, mantenibilidad, flexibilidad y protección (*safety*, que no causar daño a personas ni bienes). El capítulo 9 los usa para tomar decisiones de arquitectura; aquí importa aprender a pedirlos.

Hay un tercer tipo que conviene nombrar aparte: las **restricciones** (*constraints*), límites que no se discuten. En la clínica, los datos de salud de los pacientes no pueden salir del país ni verlos cualquiera, y el sistema tiene que funcionar con el presupuesto que hay, sin un equipo de operación de guardia.

*Diagrama: **Lo que la reserva de citas hace y qué tan bien lo hace.** Dos columnas. A la izquierda, cinco requisitos funcionales, cada uno con un verbo: ver horarios libres, reservar, recibir confirmación, cancelar y ver la agenda del día. A la derecha, cinco requisitos no funcionales escritos de dos maneras: en gris, la versión vaga que se suele oír («rápido», «siempre disponible», «seguro», «fácil de usar», «que aguante») y debajo, en negrita, la versión que se puede comprobar (la lista de horarios en menos de 2 segundos para el 95 % de las peticiones; disponible de 07:00 a 20:00 de lunes a viernes; solo la recepción ve teléfonos y correos; reservar en menos de un minuto desde un celular; 50 reservas en la misma hora sin errores). Abajo, una franja con las restricciones: datos de salud que no salen de la clínica y un presupuesto sin guardias nocturnas.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/02-requisitos.html#02-diagrama-1))

La trampa de los no funcionales es que se dicen con adjetivos. «Que sea rápido» no se puede comprobar: ¿rápido para quién, haciendo qué, con cuántos pacientes a la vez? Un requisito no funcional útil tiene un número y una condición: «la lista de horarios aparece en menos de 2 segundos, en un celular con datos móviles, para el 95 % de las peticiones». Así Elena Vidal, la analista de calidad, puede medirlo, y Bruno sabe cuándo terminó. Si nadie sabe el número, la pregunta correcta no es «¿qué número pongo?» sino «¿qué pasa en la clínica si tarda 5 segundos? ¿y si tarda 10?»: la respuesta suele aparecer sola.

## Hablar con quien pide: preguntas que aclaran

Lo primero que hay que entender de un pedido es que casi nunca llega como un problema: llega como una solución. Joaquín no dijo «la línea telefónica se satura y perdemos pacientes»; dijo «reservas en línea». A veces la solución que pide es la correcta, y a veces hay otra más simple (una segunda línea, un mensaje automático con los horarios libres). Por eso la primera conversación busca el **problema detrás del pedido**. Una técnica sencilla es preguntar «¿para qué?» varias veces seguidas, hasta llegar a algo que se pueda medir: reservas en línea, ¿para qué? Para que los pacientes no tengan que llamar. ¿Para qué? Porque en las mañanas la línea está ocupada y muchos cuelgan. ¿Qué pasa cuando cuelgan? Algunos no vuelven a llamar, y la agenda queda con huecos. Ahí está el problema, y también la forma de saber si la solución funcionó: menos llamadas para reservar y menos horarios vacíos.

> **Imagínalo así.** Un buen médico no receta lo que el paciente pide. Si alguien llega diciendo «necesito un antibiótico», el médico pregunta desde cuándo, dónde duele, qué empeora y qué alivia, y a veces termina recetando reposo. No desconfía del paciente: sabe que el paciente conoce sus síntomas mejor que nadie, pero que el diagnóstico es otro oficio. Con un pedido de software pasa lo mismo: quien pide conoce su problema, y el equipo ayuda a encontrar la solución.

A esta etapa se la llama **elicitación de requisitos** (*requirements elicitation*): sacar a la luz lo que quien pide sabe pero no ha dicho. Las técnicas más usadas son la **entrevista** (*interview*), observar a las personas trabajar (pasar una mañana en la recepción de la clínica enseña más que tres reuniones) y los **talleres** (*workshops*) con varias partes interesadas a la vez. Algunas preguntas rinden más que otras:

- **Por ejemplos concretos.** «Cuénteme la última vez que un paciente no pudo conseguir cita» da más información que «¿cuáles son los problemas?».
- **Por quién.** ¿Reserva el paciente, un familiar, la recepción? ¿Quién más mira la agenda?
- **Por los bordes.** ¿Qué pasa si una consulta de 30 minutos empieza a las 11:45? ¿Si dos pacientes eligen el mismo horario al mismo tiempo? ¿Si alguien cancela una hora antes? Los casos raros son donde se esconden las reglas.
- **Por lo que no se dijo.** Cuántos pacientes a la vez, desde qué dispositivos, qué datos se guardan y quién los ve: los no funcionales casi nunca salen solos.
- **Por lo que queda fuera.** ¿Pago en línea? ¿Recordatorios? Decir explícitamente qué no entra en la primera versión evita malentendidos.

Una práctica que ahorra muchas discusiones es anotar un pequeño **glosario** (*glossary*) desde la primera reunión. En la clínica, «cita», «turno», «hora» y «consulta» se usan como sinónimos en el pasillo, pero «Consulta general» es además el nombre de un servicio de 30 minutos. Si el equipo no acuerda qué significa cada palabra, el código va a mezclarlas.

*Diagrama: **Del pedido vago a las historias.** Un recorrido de izquierda a derecha en cinco pasos. ① La frase de Joaquín, «queremos reservas en línea». ② Las preguntas de Lucía y Elena (para qué, quién, los bordes, lo que no se dijo, lo que queda fuera). ③ Los requisitos que salen de las respuestas: funcionales, no funcionales y restricciones, más el glosario. ④ Las historias de usuario, cada una con su rol, su objetivo y su para qué. ⑤ Los criterios de aceptación con Dado, Cuando y Entonces. Debajo de cada paso, quién lo lleva (negocio y producto al principio, producto y calidad al final) y una flecha de vuelta desde los criterios hasta las preguntas: escribir un criterio suele destapar una pregunta nueva.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/02-requisitos.html#02-diagrama-2))

### Práctica (en la terminal): Prepara la primera conversación con Joaquín

Vas a hacer, con papel y lápiz, el trabajo de Lucía Paredes y Elena Vidal antes de la primera reunión, y después lo vas a comparar con las preguntas que llevaron ellas, que están en el proyecto `citas-ejemplo` (lo descargaste en la primera práctica del capítulo 1). Abre una terminal dentro de `citas-ejemplo`.

```
# Windows (PowerShell)
Get-Content cap02_requisitos/preguntas.md -Encoding utf8

# macOS y Linux
cat cap02_requisitos/preguntas.md
```

1. Antes de correr el comando, pon un cronómetro de 10 minutos y escribe todas las preguntas que le harías a Joaquín sobre «queremos que los pacientes reserven citas en línea».
2. Agrupa tus preguntas en cinco montones: para qué, quién, qué se reserva, reglas y casos raros, y lo que no se pidió.
3. Corre el comando y compara tus montones con los de `preguntas.md`.

**Qué observar:** casi todo el mundo llena rápido los montones de «qué se reserva» y «reglas», y deja casi vacíos «para qué» y «lo que no se pidió». Sin el primero no sabrás si el sistema funcionó; sin el segundo, los no funcionales (cuántos pacientes a la vez, desde qué dispositivo, quién ve los datos de salud) aparecen recién en producción. Fíjate también en la pregunta 11, la consulta de las 11:45: una sola pregunta por un caso raro destapa la regla de que una cita no puede cruzar el almuerzo, que no estaba en la frase de Joaquín.

## Historias de usuario: «como… quiero… para…»

Con las respuestas de Joaquín, Lucía podría escribir un documento largo con todos los requisitos numerados. Durante décadas se hizo así, y todavía se hace en contratos y en sistemas regulados. El problema es que un documento de cuarenta páginas se lee una vez, se aprueba y se olvida, mientras el equipo construye lo que entendió. Los métodos ágiles propusieron otra unidad de trabajo, más pequeña y más conversada: la **historia de usuario** (*user story*).

Kent Beck introdujo el término a fines de los años noventa como parte de la **programación extrema** (*Extreme Programming*, XP). La idea era deliberadamente modesta: una historia es una tarjeta con una frase que describe algo que un usuario quiere, lo justo para no olvidarlo y para empezar a conversar. Ron Jeffries, otro de los creadores de XP, resumió en 2001 lo que hace falta para que funcione en tres palabras que empiezan con C:

- **Tarjeta** (*card*): la frase escrita, corta, que cabe en una tarjeta de cartulina.
- **Conversación** (*conversation*): lo importante no está en la tarjeta sino en lo que el equipo y quien pide hablan sobre ella.
- **Confirmación** (*confirmation*): los criterios que dicen cuándo está terminada, que son el tema de la sección siguiente.

La plantilla más usada para la tarjeta se popularizó hacia 2001 desde un equipo de la empresa británica Connextra, y Mike Cohn la difundió en *User Stories Applied* (2004):

```
Como <rol>, quiero <objetivo>, para <beneficio>.
```

Por ejemplo: «Como paciente, quiero reservar un horario libre, para no tener que llamar a la clínica». Cada parte responde una pregunta distinta, y cada una tiene su error típico:

- **Como…** dice **quién** lo necesita. El error es escribir «como usuario»: en la clínica hay pacientes, familiares y recepcionistas, y no quieren lo mismo. Un rol concreto obliga a pensar en una persona real.
- **quiero…** dice **qué** quiere hacer, no **cómo** se hace. «Quiero un botón verde en la esquina» es una decisión de diseño disfrazada de historia; «quiero reservar un horario libre» deja espacio para encontrar la mejor manera.
- **para…** dice **por qué**. Es la parte que más se omite y la que más ayuda a decidir: si dos historias compiten por el mismo tiempo, gana la que tiene un «para» que vale más.

*Diagrama: **Anatomía de una historia de usuario.** Las tres C de Ron Jeffries. Arriba a la izquierda, ① la tarjeta con la historia H2: «Como paciente, quiero reservar un horario libre, para no tener que llamar a la clínica», con las tres partes coloreadas y rotuladas a un costado (quién, qué, por qué) y, en una esquina, su prioridad y su tamaño en puntos. Debajo, ② la conversación: dos preguntas y sus respuestas entre Elena, Joaquín, Bruno y Lucía. A la derecha, ③ la confirmación, con tres criterios de aceptación, que la conversación alimenta.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/02-requisitos.html#02-diagrama-3))

Las historias se juntan en una lista ordenada por prioridad, la **pila del producto** (*product backlog*), que Lucía mantiene como dueña de producto. El capítulo 3 cuenta cómo un equipo saca trabajo de esa lista y lo organiza en un tablero. Una historia demasiado grande para terminarse en unos pocos días se llama **épica** (*epic*): «Como paciente, quiero gestionar mis citas en línea» es una épica, y la sección «Dividir historias grandes» muestra cómo partirla.

No todo lo que el equipo tiene que hacer es una historia. «Actualizar la versión de Python» o «configurar el respaldo diario» no tienen un usuario que diga «quiero», y forzarlos en la plantilla («como sistema, quiero un respaldo…») no aporta nada. Son **tareas técnicas** (*technical tasks*) y pueden vivir en la misma lista, con otro formato.

## Criterios de aceptación y el formato Dado, Cuando, Entonces

La tarjeta de H2 dice «reservar un horario libre». ¿Qué pasa si el paciente intenta reservar para dentro de una hora? ¿Si ya tiene otra cita ese día? ¿Si la consulta cruza el almuerzo? La historia no lo dice, y no tiene por qué: para eso están los **criterios de aceptación** (*acceptance criteria*), las condiciones que la historia tiene que cumplir para que Lucía la acepte como terminada. Son la tercera C, la confirmación, y son el puente entre lo que se habló y lo que Elena va a probar.

Un criterio de aceptación sirve si cualquiera del equipo, leyéndolo, llega a la misma conclusión sobre si se cumple o no. «La reserva funciona correctamente» no sirve: ¿correctamente según quién? «Si faltan menos de 2 horas para el horario elegido, la reserva se rechaza con el mensaje "Reserva con al menos 2 horas de anticipación"» sí sirve: es un caso, con un dato y un resultado que se pueden comprobar.

El formato más usado para escribirlos viene del **desarrollo guiado por el comportamiento** (*behavior-driven development*, BDD), que Dan North y Chris Matts propusieron a mediados de la década de 2000. Cada criterio es un **escenario** (*scenario*) con tres partes:

- **Dado** (*Given*): la situación de partida. Qué es cierto antes de que pase nada.
- **Cuando** (*When*): la acción, una sola, que hace alguien.
- **Entonces** (*Then*): el resultado que se puede observar.

```
Escenario: menos de 2 horas de anticipación
  Dado que son las 14:00 del lunes
  Cuando intento reservar el lunes a las 15:00
  Entonces la reserva se rechaza con el mensaje «Reserva con al menos 2 horas de anticipación»
```

*Diagrama: **Un escenario es una pequeña película en tres tomas.** Una línea de tiempo de izquierda a derecha. En la primera toma, «Dado», una foto fija del estado de la clínica: el reloj marca las 14:00 del lunes y el Consultorio 2 está libre a las 15:00. En la segunda, «Cuando», una sola flecha: el paciente P-0042 pide la cita de las 15:00. En la tercera, «Entonces», lo que se puede ver: el mensaje de rechazo y la agenda sin cambios. Debajo, tres reglas: el Dado no tiene acciones, el Cuando tiene una sola y el Entonces solo describe cosas observables. A la derecha, la misma estructura con el nombre que le da la teoría de pruebas: preparar, actuar y verificar, que el capítulo 8 usa para las pruebas unitarias.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/02-requisitos.html#02-diagrama-4))

Fíjate en que el escenario usa **datos concretos**: las 14:00, las 15:00, el lunes. No dice «cuando el paciente reserva con poca anticipación», porque «poca» es justo lo que hay que precisar. Escribir los criterios con ejemplos de verdad tiene un nombre, **especificación por ejemplos** (*specification by example*), y un efecto que vale oro: los ejemplos destapan preguntas. Al escribir «Dado que son las 13:00 del lunes, cuando reservo a las 15:00», Elena se pregunta: ¿y si son las 13:00 exactas, se acepta? ¿Dos horas justas cuentan como «al menos 2 horas»? Joaquín responde que sí, y esa respuesta se convierte en otro escenario.

Este formato tiene otra ventaja: herramientas como Cucumber, behave o pytest-bdd leen escenarios escritos en el lenguaje **Gherkin**, que admite las palabras clave en español (`Escenario`, `Dado`, `Cuando`, `Entonces`), y los convierten en pruebas automáticas. Cómo se hace eso es tema del capítulo 8; aquí basta con saber que un criterio bien escrito ya es casi una prueba.

> **Laboratorio interactivo: Escribe los criterios de aceptación de una historia y mira qué casos quedan sin cubrir**
>
> La historia es H2, «reservar un horario libre», y abajo hay diez situaciones que la clínica va a vivir en su primer mes. Elige qué criterios de aceptación escribir: cada uno cubre algunas situaciones. Mira cuáles quedan sin cubrir (en esas, Bruno decidirá solo qué hace el sistema) y qué criterio parece útil pero no cubre ninguna.
>
> Las diez situaciones y qué criterio cubre cada una son del laboratorio, con las reglas de `datos/clinica.json`: de lunes a viernes, de 08:00 a 17:00, almuerzo de 12:00 a 13:00, al menos 2 horas de anticipación y una cita por paciente por día.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/02-requisitos.html#02-lab-2

### Práctica (en la terminal): Escribe los criterios de la cancelación y revísalos

La historia H4, «cancelar una cita», llegó sin criterios de aceptación. Vas a escribirlos en una copia del archivo de historias y a revisarla con `revisar_historias.py`, un programa del proyecto que comprueba el formato de cada historia. Usa la terminal dentro de `citas-ejemplo`, con el entorno virtual activado.

```
# Windows (PowerShell)
python -m cap02_requisitos.revisar_historias
Copy-Item cap02_requisitos/historias.md mis-historias.md
python -m cap02_requisitos.revisar_historias --archivo mis-historias.md

# macOS y Linux
python -m cap02_requisitos.revisar_historias
cp cap02_requisitos/historias.md mis-historias.md
python -m cap02_requisitos.revisar_historias --archivo mis-historias.md
```

1. Corre el primer comando y lee qué historias marca como `MAL` y por qué.
2. Copia el archivo y ábrelo en tu editor. Debajo de «### Criterios de aceptación» de H4, escribe al menos dos escenarios con el formato de H2: una línea `- Escenario: …` y debajo, con dos espacios al principio, una línea que empiece con `Dado`, otra con `Cuando` y otra con `Entonces`. Usa la regla de la clínica: se cancela sin cargo hasta 24 horas antes.
3. Revisa tu copia con el último comando.

**Qué observar:** el borrador termina con `6 de 8 historias pasan la revisión` y marca dos: H4 por no tener criterios con Dado, Cuando y Entonces (la T de INVEST, de la próxima sección) y H5 por tres problemas a la vez. Después de tu cambio, H4 pasa a `ok` y queda solo H5. El programa revisa la forma, no el contenido: no sabe si tu escenario de las 24 horas es correcto, eso lo decide una persona. Compara los tuyos con los de H4 en `cap02_requisitos/historias_referencia.md`: ¿escribiste el caso de una cita que ya pasó?

## Dividir historias grandes (INVEST)

La H5 del borrador dice: «El sistema debe permitir que la recepción administre todas las citas», y le pusieron 20 puntos. No tiene rol, no tiene para qué, no tiene criterios y nadie sabe cuándo estaría terminada. Es una épica disfrazada de historia, y el revisor la marcó por eso.

Para reconocer una buena historia, Bill Wake propuso en 2003 una regla mnemotécnica que se volvió estándar, **INVEST**, por sus seis letras en inglés:

- **I, independiente** (*Independent*): se puede construir y entregar sin esperar a otra. «Reservar» y «cancelar» son independientes; «la pantalla de horarios» y «los datos de los horarios», no, porque una no sirve sin la otra.
- **N, negociable** (*Negotiable*): es una invitación a conversar, no un contrato con todos los detalles. «Quiero ver los horarios libres en una tabla de 5 columnas con el botón verde arriba» ya no se puede negociar.
- **V, valiosa** (*Valuable*): le da algo a alguien que no es el equipo. «Crear las tablas de la base de datos» no le da nada a ningún paciente.
- **E, estimable** (*Estimable*): el equipo entiende lo suficiente para decir cuánto trabajo es. La H5 no es estimable: «administrar todas las citas» puede ser una semana o tres meses.
- **S, pequeña** (*Small*): cabe en unos pocos días de trabajo. En el proyecto del curso, el revisor pide 8 puntos o menos; cómo se estiman los puntos está en el capítulo 3.
- **T, comprobable** (*Testable*): se puede saber si está terminada, porque tiene criterios de aceptación.

> **Imagínalo así.** Una torta de tres capas (bizcocho, crema y cobertura) se puede repartir de dos maneras. Puedes servir primero todo el bizcocho, después toda la crema y al final toda la cobertura: nadie come torta hasta el último plato. O puedes cortar porciones de arriba abajo, cada una con las tres capas: cada invitado come torta desde la primera porción, aunque sea pequeña. Dividir bien una historia es cortar en porciones verticales, no en capas.

Esa es la idea más importante para dividir: cortar en **rebanadas verticales** (*vertical slices*). Una historia dividida por capas técnicas («la pantalla», «el servicio», «la base de datos») produce piezas que no valen nada por separado: viola la I y la V. Una dividida en rebanadas produce historias más pequeñas que atraviesan todas las capas y que, cada una, alguien puede usar. Algunas formas de cortar que funcionan casi siempre:

- **Por pasos del flujo.** «Gestionar mis citas» se parte en ver horarios, reservar, recibir la confirmación y cancelar.
- **Por reglas de negocio.** Primero reservar respetando el horario de atención; después agregar la regla de una cita por día; después la de 2 horas de anticipación.
- **Por variaciones de datos.** Primero un solo servicio, Control, de 15 minutos; después los de duración distinta.
- **Por rol.** Lo que hace el paciente y lo que hace la recepción son historias distintas.
- **El camino feliz primero.** La reserva que sale bien es una historia; los rechazos y los casos raros pueden ser otras.

*Diagrama: **INVEST y dos maneras de partir una épica.** Arriba, las seis letras de INVEST en seis cajas, cada una con su pregunta (¿se entrega sola?, ¿se puede conversar?, ¿le sirve a alguien?, ¿sabemos cuánto es?, ¿cabe en unos días?, ¿sabemos cuándo está terminada?). Abajo, la épica H5 «administrar las citas» partida de dos formas. A la izquierda, en capas horizontales: pantalla, servicio y base de datos; ninguna capa sola le sirve a la recepción y las tres fallan la I y la V. A la derecha, en rebanadas verticales: ver las citas de un paciente (2 puntos), mover una cita a otro horario (3 puntos) y marcar que el paciente no llegó (1 punto); cada rebanada atraviesa las tres capas y cumple las seis letras.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/02-requisitos.html#02-diagrama-5))

> **Laboratorio interactivo: De pedido vago a historias: parte «queremos reservas en línea» en historias y mira cuáles cumplen INVEST**
>
> Ocho historias candidatas para la reserva de citas. Toca una para ver su evaluación letra por letra; si es demasiado grande, divídela en rebanadas. Agrega a la pila las que quieras construir y mira cuántas cumplen INVEST y qué actividades del paciente y de la recepción quedan cubiertas.
>
> La evaluación letra por letra es la de este laboratorio, pensada para la clínica; en un equipo real la discuten producto, desarrollo y calidad. El revisor del proyecto (`revisar_historias.py`) solo puede comprobar la forma: el formato, la T y la S.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/02-requisitos.html#02-lab-1

### Práctica (en la terminal): Divide la H5 en rebanadas verticales

Vas a partir la H5 de tu copia `mis-historias.md` en historias que pasen la revisión. Sigue en la misma terminal.

```
python -m cap02_requisitos.revisar_historias --archivo mis-historias.md
python -m cap02_requisitos.revisar_historias --archivo cap02_requisitos/historias_referencia.md
```

1. En tu copia, borra la H5 y escribe en su lugar dos o tres historias pequeñas para la recepción, con el formato «Como recepcionista, quiero…, para…», la actividad `Atender en la clínica` o `Cancelar o cambiar`, una prioridad (`Debe`, `Debería`, `Podría` o `No esta vez`), un tamaño de 1, 2, 3, 5 u 8 y al menos un escenario cada una. Usa identificadores nuevos (H9, H10).
2. Revisa tu copia con el primer comando hasta que todas pasen.
3. Corre el segundo comando y compara tu división con la de referencia.

**Qué observar:** tu copia termina con todas las historias en `ok` y el programa sale sin error. La versión de referencia termina con `10 de 10 historias pasan la revisión. Primera entrega (Debe): 16 puntos.`: la H5 de 20 puntos se volvió tres historias de 2, 3 y 1 punto, y la suma es menor que 20, porque al partirla el equipo descubrió que «administrar todas las citas» incluía cosas que nadie necesitaba todavía. Si la dividiste por capas («la pantalla de la recepción», «la tabla de citas»), el revisor no lo detecta: la forma está bien, pero ninguna sirve sola. Esa revisión sigue siendo de personas.

## Mapas de historias y priorización

Con una docena de historias, una lista ordenada todavía se entiende. Con cien, se pierde lo más importante: cómo encajan entre sí. Jeff Patton propuso una forma de verlas que hoy usan muchos equipos, el **mapa de historias** (*user story mapping*), descrito en su libro de 2014.

El mapa se arma en dos direcciones. De izquierda a derecha va la **columna vertebral** (*backbone*): las actividades que hace una persona, en el orden en que las hace. En la clínica: buscar un horario, reservar, recibir la confirmación, cancelar o cambiar, y atender en la clínica. Debajo de cada actividad se cuelgan sus historias, de arriba abajo según su importancia. Después se trazan líneas horizontales que cortan el mapa en **entregas** (*releases*): todo lo que queda por encima de la primera línea es la primera versión que se instala.

*Diagrama: **El mapa de historias de la reserva de citas.** Arriba, la columna vertebral con cinco actividades en orden: buscar un horario, reservar, recibir la confirmación, cancelar o cambiar, y atender en la clínica. Debajo de cada una, sus historias como tarjetas. Una línea horizontal marca la primera entrega, con una historia por actividad: H1 ver horarios libres, H2 reservar una cita, H3 recibir la confirmación, H4 cancelar una cita y H7 la agenda del día por consultorio, que suman 16 puntos. Debajo de la línea, «después»: H6 el recordatorio, H9 mover una cita, H5 ver las citas de un paciente y H10 marcar que no llegó. Al fondo, separada, H8 pagar en línea, «no esta vez». Una nota al pie dice que la primera entrega es delgada pero recorre todo el camino del paciente.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/02-requisitos.html#02-diagrama-6))

La lección del mapa está en la forma de la primera entrega: es una franja **delgada y ancha**, no una columna gruesa. Una primera versión que tiene una búsqueda de horarios perfecta, con filtros y calendario, pero que no deja cancelar, no sirve para operar la clínica. Una que hace lo mínimo en cada actividad (ver horarios, reservar, confirmar por correo, cancelar y que la recepción vea su día) ya resuelve el problema de Joaquín, aunque sea sencilla. A esa versión mínima que ya entrega valor se le suele llamar **producto mínimo viable** (*minimum viable product*, MVP).

Para decidir qué queda por encima de la línea hacen falta criterios de **priorización** (*prioritization*). Uno de los más usados es **MoSCoW**, que Dai Clegg creó en 1994 y que se difundió con el método DSDM. Ordena cada historia en cuatro grupos (las dos «o» solo están para que se pueda pronunciar):

- **Debe** (*Must have*): sin esto la entrega no sirve. Reservar, cancelar.
- **Debería** (*Should have*): importante, pero la entrega se sostiene sin ello por un tiempo. Mover una cita desde la recepción.
- **Podría** (*Could have*): deseable si sobra tiempo. El recordatorio del día antes.
- **No esta vez** (*Won't have this time*): acordado explícitamente que no entra ahora. El pago en línea.

El cuarto grupo es el más valioso y el que más cuesta escribir: decir en voz alta qué no se va a hacer evita que Joaquín lo espere. Otra herramienta sencilla es una tabla de **valor contra esfuerzo**: lo que vale mucho y cuesta poco va primero, lo que vale poco y cuesta mucho probablemente no se haga nunca. Ninguna técnica reemplaza la decisión de Lucía como dueña de producto; lo que hacen es volverla visible y discutible.

El proyecto del curso dibuja el mapa en texto a partir del mismo archivo de historias, usando la actividad y la prioridad de cada una:

```
python -m cap02_requisitos.revisar_historias --archivo cap02_requisitos/historias_referencia.md --mapa
```

```
COLUMNA VERTEBRAL: Buscar un horario -> Reservar -> Recibir la confirmación -> Cancelar o cambiar -> Atender en la clínica

PRIMERA ENTREGA
  Buscar un horario: H1 Ver horarios libres
  Reservar: H2 Reservar una cita
  Recibir la confirmación: H3 Recibir la confirmación
  Cancelar o cambiar: H4 Cancelar una cita
  Atender en la clínica: H7 Agenda del día por consultorio

DESPUÉS
  Recibir la confirmación: H6 Recordatorio el día antes
  Cancelar o cambiar: H9 Mover una cita a otro horario
  Atender en la clínica: H5 Ver las citas de un paciente; H10 Marcar que el paciente no llegó

NO ESTA VEZ
  Reservar: H8 Pagar en línea
```

> **En la práctica.** **Dónde viven las historias hoy.** Las historias y sus criterios casi nunca viven en tarjetas de cartulina: viven en el gestor de trabajo del equipo, como Jira, GitHub Issues, Linear o Azure Boards, que permiten plantillas con los campos «Como…, quiero…, para…» y una sección de criterios de aceptación, y que enlazan cada historia con el código y las pruebas que la implementan. Los mapas de historias se arman en pizarras en línea, como Miro o FigJam, o con extensiones de esos mismos gestores. Y cuando los criterios se escriben en Gherkin, quedan en archivos `.feature` dentro del repositorio, junto al código, donde herramientas como Cucumber, behave o pytest-bdd los ejecutan como pruebas. Todos son ejemplos públicos; lo que no cambia de una herramienta a otra es la tarjeta, la conversación y la confirmación.

## Lo que te llevas

**Una historia pequeña, con valor y con criterios que se pueden comprobar.** La frase de Joaquín se convirtió en requisitos funcionales (lo que hace la reserva) y no funcionales con números (qué tan bien lo hace), gracias a preguntas por el para qué, por los bordes y por lo que nadie dijo. Esos requisitos se escribieron como historias de usuario con un rol concreto, un objetivo y un beneficio, y cada historia tiene criterios de aceptación con Dado, Cuando y Entonces y datos de verdad, que Elena puede comprobar y que el capítulo 8 convertirá en pruebas. Las historias grandes se dividieron en rebanadas verticales que cumplen INVEST, y el mapa de historias dejó a la vista una primera entrega delgada que recorre todo el camino del paciente. En el capítulo siguiente, el equipo saca esas historias de la pila y las organiza en un tablero.

## Pruébate

### Pruébate

- **¿Por qué «el sistema debe ser rápido» no es un buen requisito no funcional y cómo se mejora?**
  Respuesta: Porque no se puede comprobar: no dice para quién, haciendo qué ni cuánto es rápido. Se mejora con un número y una condición, por ejemplo «la lista de horarios aparece en menos de 2 segundos en un celular con datos móviles para el 95 % de las peticiones».
- **Joaquín pide «reservas en línea». ¿Qué gana el equipo preguntando «para qué» varias veces?**
  Respuesta: Encuentra el problema detrás del pedido (la línea saturada y los pacientes que cuelgan) y, con él, la forma de saber si la solución funcionó: menos llamadas para reservar y menos horarios vacíos.
- **¿Qué falla en «Como usuario, quiero un botón verde para reservar»?**
  Respuesta: El rol es genérico («usuario» en lugar de paciente o recepcionista), el objetivo describe una solución de diseño (un botón verde) en lugar de lo que la persona quiere hacer, y falta el beneficio, el «para qué».
- **¿Qué reglas cumple un buen escenario con Dado, Cuando y Entonces?**
  Respuesta: El Dado describe solo el estado de partida, el Cuando tiene una sola acción y el Entonces describe resultados observables. Además usa datos concretos (horas, días, servicios) en lugar de palabras vagas como «poca anticipación».
- **¿Por qué dividir una historia en «pantalla», «servicio» y «base de datos» es una mala división?**
  Respuesta: Porque ninguna de esas piezas le sirve a un usuario por separado: fallan la I (dependen unas de otras) y la V (no tienen valor solas). Una buena división corta rebanadas verticales que atraviesan todas las capas.
- **En un mapa de historias, ¿por qué la primera entrega debe ser delgada y ancha?**
  Respuesta: Porque tiene que recorrer todas las actividades del usuario, aunque sea con lo mínimo en cada una. Una entrega que hace muy bien una sola actividad (buscar horarios) pero no permite otra (cancelar) no resuelve el problema.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es DSDM y en qué se diferencia de Scrum?
   Pista: busca «Dynamic Systems Development Method Agile Business Consortium».
2. ¿Qué son los «puntos de historia» y por qué muchos equipos usan la serie 1, 2, 3, 5, 8?
   Pista: busca «story points Fibonacci estimation».
3. ¿Qué diferencia hay entre un requisito de negocio, uno de usuario y uno de sistema, según la ingeniería de requisitos clásica?
   Pista: busca «business requirements user requirements system requirements Wiegers».
4. ¿Qué es un percentil, como el «95 % de las peticiones» de un requisito de rendimiento, y por qué se prefiere al promedio?
   Pista: busca «latency percentile p95 vs average».
5. ¿Qué otras palabras clave tiene Gherkin además de Dado, Cuando y Entonces, y para qué sirven?
   Pista: busca «Gherkin reference Background Scenario Outline Examples».

## Para saber más

### Para saber más

- [User Story](https://martinfowler.com/bliki/UserStory.html) · Martin Fowler sobre el origen de las historias en XP, su plantilla y por qué la tarjeta es solo el comienzo, en inglés
- [User Stories](https://www.mountaingoatsoftware.com/agile/user-stories) · la introducción de Mike Cohn, autor de User Stories Applied, con ejemplos de historias y épicas, en inglés
- [Introducing BDD](https://dannorth.net/introducing-bdd/) · el artículo de Dan North que cuenta cómo nació el formato Dado, Cuando y Entonces, en inglés
- [Gherkin Reference](https://cucumber.io/docs/gherkin/reference/) · la referencia oficial del lenguaje de los escenarios, con sus palabras clave y los idiomas que admite, en inglés
- [INVEST (mnemonic)](https://en.wikipedia.org/wiki/INVEST_(mnemonic)) · las seis letras de Bill Wake explicadas una por una, con referencias, en inglés
