---
titulo: "Metodologías: cascada, Scrum, Kanban y cómo estimar"
curso: "Ingeniería de software"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/desarrollo-de-aplicaciones/03-metodologias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Metodologías: cascada, Scrum, Kanban y cómo estimar

*Con las historias de la reserva escritas, el equipo de Clínica Ejemplo tiene que decidir en qué orden se hacen, quién hace qué y cuándo estará listo. Este capítulo cuenta las formas más usadas de organizar ese trabajo (la cascada, Scrum y Kanban), por qué el Manifiesto Ágil de 2001 cambió la conversación, por qué estimar es tan difícil y qué métricas del flujo dicen la verdad sobre cuánto tarda un equipo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/desarrollo-de-aplicaciones/03-metodologias.html.

## Cascada: cuándo funciona y cuándo no

En el capítulo 2, Joaquín Ferrer, el administrador de Clínica Ejemplo, pidió que los pacientes reserven citas en línea, y Lucía Paredes, la dueña de producto, convirtió ese pedido en historias de usuario con criterios de aceptación. Ahora hay diez historias sobre la mesa, de la H1 a la H10: ver los horarios libres, reservar, recibir la confirmación, cancelar, la agenda del día por consultorio, pagar en línea y otras. Falta decidir **cómo se organiza el trabajo**: en qué orden se hacen, quién decide qué entra, cuándo se muestra algo a Joaquín y cómo se sabe si el proyecto va bien. Una **metodología** (*methodology*, *process framework*) es ese conjunto de acuerdos.

La forma más intuitiva es la de una obra: primero se piden todos los requisitos, después se diseña todo, después se construye todo, después se prueba todo y al final se entrega. Cada etapa empieza cuando termina la anterior y produce un documento que la siguiente toma como entrada. A ese modelo se lo llama **cascada** (*waterfall*), porque en los diagramas las etapas bajan como escalones y el agua no vuelve hacia arriba.

> **Imagínalo así.** Construir una casa se hace en cascada por buenas razones: nadie vierte los cimientos antes de tener los planos, y cambiar la ubicación de un baño cuando las paredes ya están levantadas cuesta mucho más que cambiarla en el plano. Si sabes exactamente qué casa quieres y no vas a cambiar de idea, conviene. El problema aparece cuando el dueño ve la casa terminada y recién ahí descubre que la cocina debía mirar al jardín.

La historia del modelo tiene una ironía. El artículo que se cita como su origen, *Managing the Development of Large Software Systems*, de Winston Royce (1970), dibuja la secuencia de etapas y enseguida advierte que, hecha así, es riesgosa e invita al fracaso: los problemas de diseño se descubren en las pruebas, al final, cuando corregirlos obliga a rehacer todo. Royce proponía agregar vueltas atrás entre etapas, construir una primera versión piloto para tirarla y aprender, y meter al cliente en el proceso. La palabra «cascada» ni siquiera aparece en su artículo; se le puso después, y la versión que se enseñó durante décadas fue la secuencia que el propio Royce criticaba.

*Diagrama: **La cascada y lo que Royce advirtió.** Cinco escalones de izquierda a derecha y de arriba abajo: requisitos, diseño, construcción, pruebas y operación, cada uno con el documento que entrega a la siguiente. Las flechas llenas son el camino que se enseñó: siempre hacia abajo. Las flechas punteadas que suben son las que Royce dibujó en 1970: de pruebas a diseño y de diseño a requisitos, porque lo que se descubre tarde obliga a volver. Abajo, la reserva de citas en cascada: Joaquín ve la primera pantalla funcionando recién en el mes cinco.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/03-metodologias.html#03-diagrama-1))

¿Cuándo funciona la cascada? Cuando los requisitos son estables y se conocen bien, cuando el costo de cambiar es alto por naturaleza (software que va dentro de un equipo médico, de un auto o de un satélite, donde cada versión pasa por una certificación) y cuando un contrato o una norma exige documentos aprobados antes de seguir. ¿Cuándo no? Cuando quien pide no sabe del todo lo que quiere hasta que lo ve, que es el caso de casi todo el software de negocio. En la reserva de citas, Joaquín no sabe todavía si los pacientes prefieren elegir el consultorio o les da igual, ni si van a cancelar desde el celular o por teléfono. En cascada, esas respuestas llegan cuando ya está todo construido.

Además, como viste en el capítulo 1, un error cuesta más cuanto más tarde se descubre, y la cascada pone todas las pruebas al final. Las metodologías que siguen intentan lo contrario: descubrir pronto, en ciclos cortos, que algo estaba mal.

## El Manifiesto Ágil (2001)

Durante los años noventa varios grupos probaron, cada uno por su lado, formas más livianas de trabajar: **Scrum**, **programación extrema** (*Extreme Programming*, XP), **DSDM** (*Dynamic Systems Development Method*, método de desarrollo de sistemas dinámicos), **Crystal**, **desarrollo guiado por funcionalidades** (*Feature-Driven Development*, FDD). En febrero de 2001, diecisiete de esas personas se reunieron tres días en una estación de esquí de Snowbird, en Utah (Estados Unidos), para ver qué tenían en común. Entre ellos estaban Kent Beck, Ward Cunningham, Martin Fowler, Robert C. Martin, Ken Schwaber y Jeff Sutherland, nombres que vuelven en este curso. El resultado fue una página corta, el **Manifiesto por el Desarrollo Ágil de Software** (*Manifesto for Agile Software Development*), con cuatro valores. Así dice la traducción oficial al español:

- **Individuos e interacciones** sobre procesos y herramientas.
- **Software funcionando** sobre documentación extensiva.
- **Colaboración con el cliente** sobre negociación contractual.
- **Respuesta ante el cambio** sobre seguir un plan.

Y cierra con la frase que más se olvida: «Esto es, aunque valoramos los elementos de la derecha, valoramos más los de la izquierda». El manifiesto no dice que no haya documentación, ni planes, ni herramientas. Dice qué gana cuando hay que elegir. Un equipo que no documenta ni planifica nada no es ágil: improvisa.

Además, el manifiesto trae doce principios. Tres resumen el espíritu: entregar software que funciona con frecuencia, de un par de semanas a un par de meses, prefiriendo el plazo más corto; aceptar que los requisitos cambien, incluso tarde; y que el software que funciona sea la medida principal del progreso. El último principio pide que el equipo reflexione a intervalos regulares sobre cómo ser más efectivo y ajuste su conducta: la mejora del propio proceso es parte del trabajo.

> **Imagínalo así.** La diferencia entre la cascada y lo ágil se parece a la de un viaje con itinerario cerrado frente a uno con escalas. En el primero, compras todo antes de salir y, si llueve en la playa, igual vas a la playa. En el segundo, decides la siguiente parada al llegar a cada ciudad, con lo que aprendiste en la anterior. Sigues teniendo un destino y un presupuesto; lo que cambia es cada cuánto vuelves a decidir.

Lo ágil no es una metodología: es una familia de valores. Las dos formas concretas más extendidas de ponerlos en práctica son Scrum y Kanban, y muchos equipos mezclan piezas de las dos. «Ágil» también se volvió una etiqueta comercial: lo que importa es si el equipo entrega con frecuencia algo que funciona y aprende de lo que pasó.

## Scrum: roles, sprints y ceremonias

**Scrum** es un marco de trabajo que organiza el desarrollo en ciclos de duración fija llamados **sprints** (*sprints*), de un mes o menos (lo más común son dos semanas). Su nombre viene del *scrum* del rugby, la formación en que todo el equipo empuja junto; Hirotaka Takeuchi e Ikujiro Nonaka usaron la imagen en 1986, en un artículo sobre equipos de producto en empresas japonesas, y Ken Schwaber y Jeff Sutherland presentaron Scrum para software en 1995. Desde entonces lo mantienen en una guía corta y gratuita, la **Guía de Scrum** (*The Scrum Guide*), cuya versión de 2020 es la vigente. Todo lo que sigue sale de ella.

El **equipo Scrum** (*Scrum Team*) es pequeño, normalmente de diez personas o menos, y tiene tres responsabilidades:

- La **dueña de producto** (*Product Owner*) decide qué se construye y en qué orden, para maximizar el valor. En la reserva de citas es Lucía Paredes: habla con Joaquín, ordena el backlog y acepta o rechaza lo terminado.
- Los **desarrolladores** (*Developers*) son quienes construyen el incremento: programan, prueban, diseñan. En el proyecto de reservas, Bruno Salas escribe el código y Elena Vidal, la analista de calidad, escribe los criterios de aceptación y revisa las pruebas. Para Scrum los dos son «desarrolladores», porque el término incluye a todo el que hace el trabajo.
- El **Scrum Master** cuida que el equipo use Scrum bien: facilita las reuniones, quita obstáculos y ayuda a la organización a entender el método. No es un jefe de proyecto que reparte tareas.

El trabajo vive en tres **artefactos** (*artifacts*), cada uno con un compromiso que le da sentido. La **pila del producto** (*Product Backlog*), que casi todos los equipos llaman backlog, es la lista ordenada de todo lo que podría hacerse, con su **objetivo del producto** (*Product Goal*). El **backlog del sprint** (*Sprint Backlog*) es lo que el equipo eligió para este sprint, con su **objetivo del sprint** (*Sprint Goal*), una frase que explica para qué. Y el **incremento** (*Increment*) es lo terminado, que tiene que cumplir la **definición de terminado** (*Definition of Done*): la lista de condiciones que todo trabajo cumple para considerarse hecho (con pruebas, revisado, desplegado en el ambiente de pruebas).

*Diagrama: **El ciclo de un sprint de Scrum.** A la izquierda, el backlog del producto ordenado por Lucía, con las historias de la reserva. ① La planificación del sprint elige las de arriba y escribe el objetivo del sprint. ② El backlog del sprint queda en el centro, dentro de un círculo grande que representa las dos semanas, con un círculo pequeño encima: ③ la reunión diaria de 15 minutos. ④ Al final sale el incremento, que cumple la definición de terminado. ⑤ La revisión del sprint lo muestra a Joaquín y ajusta el backlog. ⑥ La retrospectiva mira cómo trabajó el equipo. Una flecha vuelve del final al principio: el siguiente sprint empieza enseguida.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/03-metodologias.html#03-diagrama-2))

Los **eventos** (*events*), que mucha gente llama ceremonias, son cinco, y la guía les pone un tiempo máximo para un sprint de un mes (para sprints más cortos, menos):

1. **El sprint** contiene a todos los demás. Durante el sprint no se cambia el objetivo, aunque el detalle del trabajo puede ajustarse.
2. **La planificación del sprint** (*Sprint Planning*), de hasta ocho horas: por qué este sprint es valioso, qué se puede terminar y cómo.
3. **La reunión diaria** (*Daily Scrum*), de 15 minutos, para que los desarrolladores revisen el avance hacia el objetivo y ajusten el plan del día. No es un informe al jefe.
4. **La revisión del sprint** (*Sprint Review*), de hasta cuatro horas: el equipo muestra lo terminado a los interesados y juntos deciden qué sigue. Aquí Joaquín prueba la pantalla de reservas y dice si los horarios se entienden.
5. **La retrospectiva** (*Sprint Retrospective*), de hasta tres horas: qué salió bien, qué no y qué se cambia en el siguiente sprint.

### Práctica (en la terminal): Lee el backlog del proyecto y arma tu sprint en un archivo

Vas a descargar el proyecto de ejemplo del curso, crear su entorno virtual y abrir el backlog de la versión 2 de las reservas. Necesitas Python 3.11 o más nuevo.

```
# Windows (PowerShell)
cd $HOME
curl.exe -L -o citas-ejemplo.zip https://aaramirez.github.io/desarrollo-de-aplicaciones/citas-ejemplo.zip
Expand-Archive citas-ejemplo.zip -DestinationPath .
cd citas-ejemplo
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
Get-Content cap03_metodologias\backlog.md
Get-Content cap03_metodologias\sprints.csv

# macOS y Linux
cd ~
curl -L -o citas-ejemplo.zip https://aaramirez.github.io/desarrollo-de-aplicaciones/citas-ejemplo.zip
unzip citas-ejemplo.zip
cd citas-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cat cap03_metodologias/backlog.md
cat cap03_metodologias/sprints.csv
```

1. Lee las siete historias del backlog, ordenadas por Lucía. Fíjate en cuáles tienen puntos y cuáles dicen `?`.
2. Mira `sprints.csv`: cuántos puntos comprometió el equipo en cada sprint y cuántos terminó.
3. En un papel (o en un archivo `sprint6.md`), escribe un objetivo del sprint de una frase y elige las historias de arriba que entran, sin pasarte de lo que el equipo terminó en promedio.

**Qué observar:** en `sprints.csv` el equipo comprometió más de lo que terminó en tres de los cinco sprints (15 y 8 en el primero). Es lo normal al principio y es la razón por la que la planificación usa lo que el equipo terminó, no lo que prometió. El objetivo del sprint te obliga a elegir historias que tengan sentido juntas, no solo las que caben. Las que dicen `?` todavía no se pueden planificar: les pondrás número en la sección de estimación.

## Kanban: el flujo, el tablero y el límite de trabajo en curso

Kanban viene de otro lado: de las fábricas. En japonés, *kanban* quiere decir tarjeta o cartel, y en el sistema de producción de Toyota, que Taiichi Ohno desarrolló entre los años cuarenta y setenta, una tarjeta autorizaba a producir una pieza solo cuando la etapa siguiente la necesitaba. A esa idea se la llama **sistema de tirar** (*pull system*): el trabajo no se empuja hacia adelante porque alguien terminó su parte, sino que la etapa siguiente lo tira cuando tiene lugar. David J. Anderson adaptó la idea al trabajo de software y la contó en un libro de 2010; hoy la describe una guía breve y gratuita, la **Guía de Kanban** (*The Kanban Guide*).

Kanban no tiene sprints ni roles nuevos; agrega tres prácticas a lo que el equipo ya hace: **hacer visible el flujo** en un **tablero** (*board*), **limitar el trabajo en curso** y **medir y mejorar** el flujo. El tablero tiene una columna por etapa (por hacer, desarrollo, revisión, hecho) y una tarjeta por cada pieza de trabajo.

La pieza central es el **límite de trabajo en curso** (*work in progress limit*, límite de WIP): un número máximo de tarjetas que puede haber al mismo tiempo en una columna o en todo el tablero. Si la columna de desarrollo tiene límite 3 y ya tiene tres tarjetas, nadie empieza una cuarta, aunque esté libre: primero ayuda a terminar lo que está en curso. De ahí sale el patrón de este capítulo: terminar antes de empezar.

> **Imagínalo así.** Una cocina de restaurante con diez platos a medio hacer no sirve más rápido que una con tres: sirve más lento, porque el cocinero salta de una sartén a otra, se le enfrían cosas y se olvida de alguna. Un buen jefe de cocina no acepta más comandas de las que la cocina puede terminar; las deja esperando en el riel. Las comandas en el riel son el «por hacer», las sartenes en el fuego son el trabajo en curso, y el límite es cuántas sartenes se encienden a la vez.

*Diagrama: **Un tablero Kanban con límites.** Cuatro columnas: «Por hacer», «Desarrollo (límite 3)», «Revisión (límite 2)» y «Hecho». En desarrollo hay tres tarjetas, una de ellas marcada como bloqueada porque espera una respuesta de Joaquín; la columna está llena. En revisión hay una. Las flechas van de derecha a izquierda, porque el trabajo se tira: cuando Elena termina una revisión, queda un lugar y la columna de desarrollo puede pasarle una tarjeta; solo entonces entra una nueva desde «Por hacer». Una nota al pie: con la columna llena, quien queda libre ayuda a destrabar la tarjeta bloqueada en lugar de empezar otra.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/03-metodologias.html#03-diagrama-3))

¿Por qué limitar ayuda, si parece que deja gente sin hacer nada? Por tres razones. La primera es el **cambio de contexto** (*context switching*): una persona que alterna entre cuatro tareas pierde tiempo cada vez que retoma una. La segunda es que el trabajo empezado y no terminado no le sirve a nadie: una historia al 90 % no la puede usar ningún paciente. La tercera es que el límite saca a la luz los problemas. Sin límite, cuando una tarjeta se bloquea esperando una respuesta, el equipo empieza otra y el bloqueo pasa inadvertido durante días; con límite, el tablero se traba y alguien tiene que resolverlo.

El laboratorio simula el tablero del equipo de reservas: treinta tarjetas, tres personas que desarrollan, una que revisa y treinta días de trabajo, con bloqueos al azar pero siempre los mismos (semilla fija), para que puedas comparar límites con justicia.

> **Laboratorio interactivo: Tablero Kanban simulado: sube y baja el límite de trabajo en curso y mira cómo cambian el tiempo de ciclo y los bloqueos**
>
> Mueve el límite de trabajo en curso y mira el resumen: cuántas tarjetas se terminaron en treinta días, cuánto tardó cada una en promedio y cuántos días pasaron tarjetas bloqueadas. Después mueve el día para ver el tablero como estaba en ese momento. La gráfica de abajo marca dónde está tu límite entre todos los posibles. La simulación es la misma que corre `kanban.py` en el proyecto, con la misma semilla.
>
> Simulación con semilla fija: 30 tarjetas de 1 a 5 unidades de trabajo, tres personas que desarrollan (cada una avanza una unidad por día en una tarjeta), una que revisa hasta dos tarjetas por día, un 6 % de probabilidad diaria de que una tarjeta en desarrollo quede bloqueada dos días y una pérdida de eficiencia por cada tarjeta en desarrollo por encima de tres. Es el mismo modelo de `kanban.py`.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/03-metodologias.html#03-lab-1

Los números de la simulación cuentan la historia completa. Con límite 1, cada tarjeta tarda poco (4,3 días en promedio), pero el equipo termina solo 6 en treinta días, porque dos de las tres personas no tienen en qué trabajar. Con límite 3 termina 22 y cada una tarda 3,9 días. Con límite 5 termina 24, pero cada una ya tarda 5,5 días. Con límite 10 termina 16, y cada una tarda casi 13 días. Y sin límite el equipo empieza las treinta tarjetas el primer día y, al día treinta, no terminó ninguna. El modelo es simple a propósito (la pérdida por cambio de contexto es una constante inventada), pero la forma de la curva es la que ven los equipos reales: hay una zona buena, y pasarse es peor que quedarse corto.

### Práctica (en la terminal): Corre el tablero simulado con distintos límites

Vas a correr la misma simulación del laboratorio desde el proyecto de ejemplo. Desde la carpeta `citas-ejemplo`, con el entorno virtual activado:

```
python -m cap03_metodologias.kanban --wip 3
python -m cap03_metodologias.kanban --wip 0
python -m cap03_metodologias.kanban --todos
```

1. Con `--wip 3`, mira en qué columna quedó cada tarjeta el día treinta y el tiempo de ciclo promedio.
2. Con `--wip 0` (sin límite), compara la columna de desarrollo y el número de tarjetas hechas.
3. Con `--todos`, busca el límite que termina más tarjetas y el que tiene el tiempo de ciclo más corto. ¿Son el mismo?
4. Abre `cap03_metodologias/kanban.py`, cambia `COSTO_CAMBIO = 0.1` por `0.0` y corre `--todos` otra vez.

**Qué observar:** con límite 3 quedan 22 tarjetas hechas y 3,9 días de ciclo, igual que en el laboratorio. Sin límite, las treinta tarjetas están en desarrollo y ninguna en hecho. El límite que más termina (5) no es el que menos tarda (2 y 3): hay que elegir entre tardar poco por tarjeta y terminar mucho, y la zona de 3 a 5 es un buen equilibrio. Con el costo de cambio en cero, subir el límite ya no reduce lo que se termina (sin límite se terminan 28, igual que con 7), pero el tiempo de ciclo sigue creciendo hasta 21,3 días: aunque nadie pierda tiempo al saltar de tarea, cada tarjeta espera más su turno.

## Estimar: horas, puntos de historia y planning poker

Joaquín pregunta lo que todo cliente pregunta: ¿para cuándo? Responder exige **estimar** (*estimate*): decir cuánto esfuerzo lleva algo antes de hacerlo. Es de lo más difícil del oficio, porque el software que se construye es, casi por definición, algo que no se construyó antes: si fuera igual a algo existente, se copiaría. Douglas Hofstadter lo resumió con humor en 1979, en su ley: siempre lleva más tiempo de lo que esperas, incluso si tienes en cuenta la ley de Hofstadter.

Hay dos formas comunes de estimar. La primera, en **horas** o días: «la cancelación son tres días». Es directa, pero mezcla cuánto trabajo es con cuán rápido trabaja quien lo hace, y se lee como una promesa de calendario. La segunda, en **puntos de historia** (*story points*): un número relativo que compara historias entre sí. «Cancelar una cita» vale 2 si «reservar una cita» vale 5, porque es menos de la mitad del trabajo, aunque nadie diga cuántas horas son. Los puntos nacieron en los equipos de programación extrema a fines de los noventa, y hasta algunos de sus creadores han escrito después que se usan mal cuando se convierten en una meta o en una medida de productividad de las personas.

La escala de puntos no es lineal. La más usada se parece a la sucesión de Fibonacci: 1, 2, 3, 5, 8, 13, 20, 40, 100. La razón es que, cuanto más grande es una historia, menos precisa es la estimación: entre 1 y 2 hay diferencia, pero discutir si algo es 14 o 15 no tiene sentido, y la escala no lo permite. Una historia de 13 o más suele ser una señal de que hay que partirla (el capítulo 2 explica cómo, con INVEST).

Para estimar en grupo, la técnica más extendida es el **planning poker**, que James Grenning describió en 2002 y que Mike Cohn popularizó en su libro *Agile Estimating and Planning* (2005). Su idea de fondo viene del método **Delphi** (*Wideband Delphi*), en el que expertos estiman por separado y después discuten las diferencias. Cada persona tiene un mazo con los números de la escala. El juego sigue siempre los mismos pasos:

*Diagrama: **Una ronda de planning poker.** Cuatro participantes arriba con sus líneas de vida: Lucía (la dueña de producto, que no vota), Bruno, Elena y tú. ① Lucía lee la historia «Reservar una cita» y sus criterios de aceptación. ② Preguntas para aclarar. ③ Cada uno elige una carta en secreto. ④ Se dan vuelta todas a la vez: Bruno muestra 3, Elena 8 y tú 5. ⑤ Como las cartas están lejos, explican el más alto y el más bajo: Elena pensó en las pruebas de las cinco reglas de la reserva, que Bruno no había tenido en cuenta. ⑥ Segunda ronda: 5, 5 y 5. A la derecha, una nota: el valor no está en el número final, sino en la conversación del paso ⑤.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/03-metodologias.html#03-diagrama-4))

El paso que importa es mostrar las cartas **a la vez**. Si cada uno dijera su número en voz alta, el primero ancla a los demás: la persona con más experiencia dice «tres» y los demás ajustan su número hacia ahí. Con las cartas boca abajo, la diferencia entre un 3 y un 8 queda a la vista y obliga a hablar. A menudo la diferencia es de información: alguien sabe algo que los demás no.

> **Laboratorio interactivo: Planning poker: estima historias en ronda y compara con lo que tardaron de verdad**
>
> Seis historias de la reserva de citas. Para cada una elige tu carta y dala vuelta junto con las de Bruno y Elena (simulados). Si las cartas están lejos, pide una segunda ronda y mira cómo se acercan. Al final, compara las estimaciones con los días que cada historia tardó de verdad (también simulados, con datos fijos) y mira qué se equivocó más: cada historia por separado o la suma.
>
> Simulado: las cartas de Bruno y Elena y los días que tardó cada historia son datos fijos inventados para el laboratorio. El equipo supone, por sus sprints anteriores, que un punto es más o menos un día de trabajo.
>
> Se usa en la página: https://aaramirez.github.io/desarrollo-de-aplicaciones/03-metodologias.html#03-lab-2

El laboratorio muestra algo que los equipos descubren pronto: las estimaciones individuales se equivocan mucho, a veces por el doble o la mitad, pero la suma se equivoca menos, porque unos errores compensan a otros. Por eso tiene sentido usar los puntos para planificar un conjunto de historias y no para prometer una historia en particular. Para ese conjunto se usa la **velocidad** (*velocity*): cuántos puntos terminó el equipo en cada sprint anterior. Un pronóstico honesto no da una fecha, da un rango: «con el peor sprint, cuatro sprints; con el mejor, dos».

### Práctica (en la terminal): Estima el backlog con planning poker y pronostica cuántos sprints faltan

Vas a estimar las cuatro historias sin puntos del backlog de la versión 2 y a calcular un rango con la velocidad del equipo. Si puedes, hazlo con dos o tres personas; si no, solo. Recorta seis papeles con los números 1, 2, 3, 5, 8 y 13. Desde la carpeta `citas-ejemplo`, con el entorno virtual activado:

```
python -m cap03_metodologias.velocidad
```

1. Mira la salida: cuántos puntos tiene el backlog y qué historias faltan.
2. Para cada historia con `?`, cada persona elige un papel sin mostrarlo y lo dan vuelta a la vez. Si los números están a más de un paso, el más alto y el más bajo explican, y repiten.
3. Abre `cap03_metodologias/backlog.md` en tu editor, cambia cada `?` por el número acordado y guarda.
4. Corre `python -m cap03_metodologias.velocidad` otra vez.

**Qué observar:** con el backlog sin estimar, el programa dice 8 puntos, «1 sprint» en los tres escenarios y avisa que no cuenta las historias con `?`: un pronóstico con historias sin estimar es engañosamente optimista. Con tus números aparece un rango. Si estimaste 8, 5, 3 y 2, el backlog suma 26 puntos y faltan entre 2 y 4 sprints. Fíjate en que la diferencia entre el escenario bueno y el malo es el doble: esa incertidumbre es real y conviene decirla en voz alta, no esconderla detrás de un solo número.

## Métricas del flujo: tiempo de ciclo y rendimiento

Los equipos que trabajan con Kanban (y cada vez más los que usan Scrum) prefieren medir lo que pasó a discutir lo que va a pasar. La Guía de Kanban pide cuatro **métricas del flujo** (*flow metrics*), todas fáciles de sacar de un tablero:

- **Trabajo en curso** (*work in progress*, WIP): cuántas tarjetas están empezadas y sin terminar.
- **Rendimiento** (*throughput*): cuántas tarjetas se terminan por unidad de tiempo, por ejemplo por semana.
- **Edad del trabajo** (*work item age*): cuántos días lleva en curso cada tarjeta que todavía no terminó.
- **Tiempo de ciclo** (*cycle time*): cuántos días pasaron desde que alguien empezó una tarjeta hasta que quedó terminada.

Muchos equipos miden además el **tiempo de entrega** (*lead time*): desde que se pidió algo hasta que se entregó. La diferencia importa. Para el equipo, la historia «Cancelar una cita» tardó tres días (su tiempo de ciclo). Para Joaquín, que la pidió el 2 de marzo, tardó once (su tiempo de entrega), porque pasó ocho días esperando en «por hacer». Si Joaquín se queja de que todo tarda, acortar el tiempo de ciclo no alcanza: hay que mirar también la espera.

*Diagrama: **Tiempo de entrega, tiempo de ciclo y la ley de Little.** Arriba, una línea de tiempo de la historia «Cancelar una cita»: se crea el 2 de marzo, espera en «por hacer», empieza el 10 y termina el 12. Una llave larga marca el tiempo de entrega (11 días) y una corta, dentro, el tiempo de ciclo (3 días); la diferencia es espera. Abajo, la ley de Little como un tubo: lo que entra por día (rendimiento) por lo que tarda cada cosa adentro (tiempo de ciclo) es lo que hay adentro (trabajo en curso). Con el rendimiento fijo, más trabajo en curso significa más tiempo de ciclo.* ([ver el diagrama](https://aaramirez.github.io/desarrollo-de-aplicaciones/03-metodologias.html#03-diagrama-5))

Estas métricas están unidas por una fórmula que viene de la teoría de colas: la **ley de Little** (*Little's law*), que John Little demostró en 1961. En un sistema estable, el trabajo en curso promedio es igual al rendimiento por el tiempo de ciclo promedio. Dicho al revés: el tiempo de ciclo es el trabajo en curso dividido por el rendimiento. Si el equipo termina una tarjeta por día y tiene cinco en curso, cada tarjeta tarda, en promedio, cinco días. La consecuencia es la de la sección de Kanban, ahora con una fórmula: si el rendimiento no cambia (la capacidad del equipo es la que es), la única forma de acortar el tiempo de ciclo es tener menos trabajo en curso.

Con el tiempo de ciclo de las tarjetas terminadas se pueden hacer pronósticos sin estimar nada. En lugar de «esta historia son 5 puntos», el equipo dice «el 85 % de nuestras tarjetas termina en 9 días o menos»: es un dato, no una opinión, y viene con su probabilidad. Esa lectura en percentiles es la que recomiendan quienes trabajan con métricas del flujo, porque el promedio esconde las tarjetas que se trabaron.

### Práctica (en la terminal): Calcula las métricas del tablero de marzo

El archivo `cap03_metodologias/tablero.csv` tiene doce historias de la reserva con las fechas en que se crearon, empezaron y terminaron. Vas a calcular sus métricas y a mover una tarjeta. Desde la carpeta `citas-ejemplo`, con el entorno virtual activado:

```
python -m cap03_metodologias.metricas
python -m cap03_metodologias.metricas --hoy 2026-03-31
```

1. Mira la tabla: el tiempo de ciclo y el tiempo de entrega de cada tarjeta. Busca las que más esperaron antes de empezar.
2. Lee el resumen: el promedio, el percentil 85, el rendimiento semanal y las tarjetas que envejecen.
3. Abre `tablero.csv` y pon `2026-03-26` como fecha de fin de `H6` (la última columna de su fila). Guarda y corre el primer comando otra vez.

**Qué observar:** «Ver las citas de un paciente» (`H5`) tardó 5 días de ciclo, pero 13 de entrega: esperó ocho días en «por hacer», igual que «Cancelar una cita» (`H4`). El 85 % de las tarjetas terminó en 9 días o menos, y el promedio es 5,2. La ley de Little da 6,9 días, no 5,2, porque las dos tarjetas en curso cuentan para el trabajo en curso pero todavía no tienen tiempo de ciclo; la ley vale para promedios de un sistema estable, y un tablero de un mes con tarjetas abiertas no lo es del todo. `H6`, el recordatorio, envejece: lleva 10 días en curso, más que casi todas las terminadas, y es la primera tarjeta de la que hablar en la reunión diaria. Al cerrarla quedan 10 tarjetas hechas y el promedio de ciclo pasa de 5,2 a 5,6 días: una tarjeta que se arrastra empeora la métrica justo cuando por fin termina.

> **En la práctica.** **Dónde viven el tablero y las métricas hoy.** Casi ningún equipo usa ya un tablero de papel. Las herramientas más conocidas del mercado son Jira, Azure Boards, GitHub Projects, GitLab Issues, Linear y Trello: todas tienen tableros con columnas, límites de trabajo en curso y gráficos del flujo, como el **diagrama de flujo acumulado** (*cumulative flow diagram*), que muestra cuántas tarjetas había en cada columna cada día. Varias calculan solas el tiempo de ciclo y el rendimiento, y algunas hacen pronósticos con el **método de Montecarlo** (*Monte Carlo method*), que simula miles de futuros posibles a partir del rendimiento histórico. La tarjeta suele estar enlazada con la rama de código y la **pull request** (*pull request*, la petición para integrar un cambio) que la resuelven: cómo funcionan las ramas y las *pull requests* está en [DevOps](https://aaramirez.github.io/devops/temario.html) y cómo se revisan, en el capítulo 10.

## Lo que te llevas

**Terminar antes de empezar: limitar el trabajo en curso.** El problema era organizar a un equipo que construye algo nuevo para un cliente que todavía no sabe del todo lo que quiere. La cascada lo resuelve con un plan completo al principio y sirve cuando los requisitos son estables, pero descubre los errores al final. Las metodologías ágiles acortan el ciclo: Scrum lo hace con sprints de duración fija, una dueña de producto que ordena el backlog y una revisión con el cliente en cada vuelta; Kanban, con un tablero que hace visible el flujo y un límite de trabajo en curso que obliga a terminar lo empezado. Estimar sigue siendo difícil: los puntos y el planning poker sirven más por la conversación que provocan que por el número, y los pronósticos honestos son rangos. Las métricas del flujo, unidas por la ley de Little, dicen la verdad sin estimar: con la misma capacidad, menos trabajo en curso es menos espera. En el capítulo siguiente el equipo empieza a escribir el código de la reserva, y la pregunta pasa a ser cómo escribirlo para que el próximo que lo lea lo entienda.

## Pruébate

### Pruébate

- **¿Qué advirtió Winston Royce en 1970 sobre el modelo de etapas en secuencia?**
  Respuesta: Que, hecho así, es riesgoso e invita al fracaso, porque los problemas se descubren en las pruebas, al final, cuando corregirlos obliga a rehacer lo anterior. Proponía volver entre etapas, construir una versión piloto e involucrar al cliente.
- **¿Qué significa la frase final de los valores del Manifiesto Ágil?**
  Respuesta: Que los elementos de la derecha (procesos, documentación, contratos, planes) también tienen valor, pero cuando hay que elegir pesan más los de la izquierda. No dice que no haya documentación ni plan.
- **¿Qué diferencia hay entre la dueña de producto y el Scrum Master?**
  Respuesta: La dueña de producto decide qué se construye y en qué orden para maximizar el valor, y ordena el backlog. El Scrum Master cuida que el equipo use Scrum bien, facilita y quita obstáculos; no reparte tareas.
- **¿Por qué en planning poker todos muestran la carta a la vez?**
  Respuesta: Para evitar el anclaje: si el primero dice un número en voz alta, los demás ajustan el suyo hacia ese número. Con las cartas a la vez, las diferencias quedan a la vista y obligan a hablar de la información que cada uno tiene.
- **Un equipo termina en promedio dos tarjetas por día y tiene diez en curso. Según la ley de Little, ¿cuánto tarda una tarjeta? ¿Qué cambiarías para que tarde la mitad?**
  Respuesta: Diez dividido por dos: cinco días en promedio. Con el mismo rendimiento, para que tarde la mitad hay que tener la mitad de trabajo en curso, cinco tarjetas, por ejemplo con un límite de WIP.
- **¿Qué diferencia hay entre tiempo de ciclo y tiempo de entrega?**
  Respuesta: El tiempo de ciclo va desde que alguien empieza la tarjeta hasta que termina. El tiempo de entrega va desde que se pidió hasta que se entregó, y suma la espera antes de empezar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice la ley de Weber-Fechner sobre cómo percibimos las diferencias y por qué se usa para justificar escalas de estimación que crecen cada vez más rápido?
   Pista: busca «Weber-Fechner law estimation scale».
2. ¿Qué es el «cono de la incertidumbre» y por qué hay quienes discuten los datos en que se apoya?
   Pista: busca «cone of uncertainty Boehm McConnell» y «Bossavit leprechauns software engineering».
3. ¿Qué es la falacia de la planificación (*planning fallacy*) y quiénes la describieron?
   Pista: busca «planning fallacy Kahneman Tversky 1979».
4. ¿Qué es el movimiento #NoEstimates y qué propone en lugar de estimar?
   Pista: busca «NoEstimates Woody Zuill Vasco Duarte».
5. ¿Qué es un sistema de producción *just in time* y qué papel tienen en él las tarjetas kanban?
   Pista: busca «Toyota Production System just in time kanban Taiichi Ohno».
6. ¿Qué es SAFe y por qué es tan discutido entre quienes trabajan con métodos ágiles?
   Pista: busca «Scaled Agile Framework criticism».

## Para saber más

### Para saber más

- [Manifiesto por el Desarrollo Ágil de Software](https://agilemanifesto.org/iso/es/manifesto.html) · los cuatro valores y los firmantes, en la traducción oficial al español
- [Principios del Manifiesto Ágil](https://agilemanifesto.org/iso/es/principles.html) · los doce principios, en español
- [The Scrum Guide](https://scrumguides.org/scrum-guide.html) · la guía oficial de Scrum de 2020, de Ken Schwaber y Jeff Sutherland, en inglés (en el mismo sitio está la traducción al español)
- [The Kanban Guide](https://kanbanguides.org/english/) · la guía breve de Kanban con sus prácticas y sus cuatro métricas del flujo, en inglés
- [Planning Poker](https://www.mountaingoatsoftware.com/agile/planning-poker) · la técnica explicada por Mike Cohn, con el mazo y los pasos, en inglés
