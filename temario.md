---
titulo: "Tabla de contenido"
curso: "Ingeniería de software"
url: https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html.

## Parte 1 · El oficio

Qué pasa con una idea desde que alguien la pide hasta que corre en producción.

### 01. El ciclo de vida de una aplicación

De la idea a la operación: análisis, diseño, construcción, pruebas, despliegue y mantenimiento.

- Qué es la ingeniería de software y por qué no basta con programar
- Las etapas: idea, análisis, diseño, construcción, pruebas, despliegue y operación
- Los roles de un equipo: producto, desarrollo, calidad, operación y negocio
- Ambientes: desarrollo, pruebas, preproducción y producción
- El mantenimiento: donde se va la mayor parte del costo
- La reserva de citas: la petición que recorre el curso
- Los lenguajes, sus paradigmas y sus sistemas de tipos están en Lenguajes de programación, cap. 1 «Un lenguaje es un acuerdo: sintaxis, semántica y pragmática»; cada lenguaje, en su curso

**Laboratorios**

- El viaje de un requisito: sigue la reserva de citas etapa por etapa hasta producción y mira quién interviene en cada una
- El costo de un error según la etapa en que se descubre

**Lo que te llevas:** Ver el software como un ciclo y no como una entrega.

## Parte 2 · Qué construir y cómo organizarse

Antes de escribir código hay que entender qué se pide y organizar el trabajo del equipo.

### 02. Requisitos e historias de usuario

Convertir un pedido vago en historias con criterios de aceptación que se puedan probar.

- Requisitos funcionales y no funcionales
- Hablar con quien pide: preguntas que aclaran
- Historias de usuario: «como… quiero… para…»
- Criterios de aceptación y el formato Dado, Cuando, Entonces
- Dividir historias grandes (INVEST)
- Mapas de historias y priorización

**Laboratorios**

- De pedido vago a historias: parte «queremos reservas en línea» en historias y mira cuáles cumplen INVEST
- Escribe los criterios de aceptación de una historia y mira qué casos quedan sin cubrir

**Lo que te llevas:** Una historia pequeña, con valor y con criterios que se pueden comprobar.

### 03. Metodologías: cascada, Scrum, Kanban y cómo estimar

Formas de organizar el trabajo de un equipo, sus ceremonias y por qué estimar es difícil.

- Cascada: cuándo funciona y cuándo no
- El Manifiesto Ágil (2001)
- Scrum: roles, sprints y ceremonias
- Kanban: el flujo, el tablero y el límite de trabajo en curso
- Estimar: horas, puntos de historia y planning poker
- Métricas del flujo: tiempo de ciclo y rendimiento

**Laboratorios**

- Tablero Kanban simulado: sube y baja el límite de trabajo en curso y mira cómo cambian el tiempo de ciclo y los bloqueos
- Planning poker: estima historias en ronda y compara con lo que tardaron de verdad

**Lo que te llevas:** Terminar antes de empezar: limitar el trabajo en curso.

## Parte 3 · Código que se entiende

El código se lee muchas más veces de las que se escribe. Principios, patrones y un manejo de errores que no sorprende.

### 04. Código limpio, SOLID y refactorización

Nombres, funciones pequeñas, SOLID, DRY y KISS, los malos olores y cómo se paga la deuda técnica.

- Nombres que explican
- Funciones pequeñas que hacen una cosa
- Comentarios: cuándo ayudan y cuándo sobran
- DRY, KISS y YAGNI
- SOLID, principio por principio
- Malos olores del código y refactorización segura, paso a paso
- Deuda técnica: qué es, cómo se mide y cuándo se paga
- Convenciones y formato automático, según algunos lineamientos de referencia

**Laboratorios**

- Refactorizador: aplica una refactorización a la vez a un fragmento con mal olor y mira cómo cambia, sin romper sus pruebas
- ¿Qué principio de SOLID rompe? Fragmentos para diagnosticar

**Lo que te llevas:** Dejar el código un poco mejor de lo que lo encontraste.

### 05. Patrones de diseño: creacionales y estructurales

Qué es un patrón y el catálogo GoF (1994): Factory, Builder, Adapter, Decorator y Facade a fondo.

- Qué es un patrón de diseño y de dónde viene (Alexander, GoF)
- Los 23 patrones en tres familias: creacionales, estructurales y de comportamiento
- Factory Method y Abstract Factory
- Builder
- Adapter
- Decorator
- Facade
- Patrones que se vuelven antipatrones: el Singleton

**Laboratorios**

- Cada patrón con su diagrama animado y su código: elige uno y mira cómo viaja una llamada entre los objetos
- Decora un objeto capa por capa y mira qué agrega cada envoltorio

**Lo que te llevas:** Reconocer un problema que ya tiene nombre y una solución conocida.

### 06. Patrones de comportamiento e inyección de dependencias

Strategy, Observer y Command a fondo, la galería del resto y la inyección de dependencias.

- Strategy
- Observer
- Command
- La galería: el resto de los 23, uno por tarjeta
- Inyección de dependencias: pedir lo que necesitas en lugar de crearlo
- Contenedores de inyección y cómo los usan los frameworks
- Dónde siguen: los patrones de cada tipo de aplicación están en Aplicaciones web, Frontend, Backend y APIs y Aplicaciones móviles

**Laboratorios**

- Strategy en vivo: cambia la regla de precio de una cita sin tocar el código que la usa
- Galería interactiva: filtra los 23 patrones por familia y por el problema que resuelven
- Con y sin inyección: reemplaza la base de datos real por una falsa y mira qué código tiene que cambiar

**Lo que te llevas:** Depender de interfaces y recibir las dependencias desde afuera.

### 07. Manejo de errores: excepciones y el patrón Result

Errores esperados e inesperados, excepciones, el patrón Result y mensajes que sirven.

- Errores esperados (de negocio) e inesperados (de sistema)
- Excepciones: lanzar, propagar y atrapar
- Los antipatrones: tragarse el error y el `catch` que todo lo atrapa
- El patrón Result: el error como valor de retorno
- Result en distintos lenguajes: Rust, Go, TypeScript y Kotlin
- Errores que se pueden rastrear: mensajes, códigos y un identificador de traza

**Laboratorios**

- El mismo flujo de reserva con `try`/`catch` y con Result: falla un paso y sigue el camino del error en cada versión
- ¿Esperado o inesperado? Clasifica errores y elige cómo manejar cada uno

**Lo que te llevas:** Que el error sea parte del contrato de la función.

## Parte 4 · Calidad, arquitectura y equipo

Las pruebas dan confianza para cambiar, la arquitectura se decide y se documenta, y el trabajo se revisa entre personas y con ayuda de la IA.

### 08. Pruebas: de la pirámide a TDD

Unitarias, de integración y de punta a punta, dobles de prueba, cobertura, TDD y BDD.

- Para qué se prueba: confianza para cambiar (la primera prueba se escribe en Fundamentos de programación; aquí está la metodología)
- La pirámide: unitarias, de integración y de punta a punta
- Una buena prueba unitaria: preparar, actuar y verificar
- Dobles de prueba: *stub*, *mock*, *fake* y *spy*
- Cobertura: qué mide y qué no
- TDD: rojo, verde y refactorizar
- BDD: los criterios de aceptación como pruebas ejecutables
- Calidad en el proceso, según algunos lineamientos de referencia (las herramientas de cada plataforma están en Frontend, Backend y Móviles)

**Laboratorios**

- TDD paso a paso: escribe la prueba antes, mírala en rojo y luego en verde
- Cobertura engañosa: un código con 100 % de cobertura y un error que ninguna prueba ve
- Arma la pirámide de un proyecto y mira cuánto tarda y cuánto cuesta cada forma

**Lo que te llevas:** Escribir la prueba que falla antes del código que la hace pasar.

### 09. Arquitectura como decisión: ADR, C4 y atributos de calidad

La arquitectura son las decisiones difíciles de cambiar: cómo se toman, se documentan y se dibujan.

- Qué es arquitectura y qué no
- Atributos de calidad: rendimiento, disponibilidad, seguridad, mantenibilidad
- Compromisos: no se puede tener todo
- Registros de decisiones de arquitectura (ADR)
- El modelo C4: contexto, contenedores, componentes y código
- Cómo elegir una arquitectura (los estilos concretos están en Backend y APIs, Frontend y Aplicaciones móviles)

**Laboratorios**

- Dibuja la reserva de citas en los cuatro niveles del C4 y acerca o aleja el zoom
- Balanza de atributos: sube la disponibilidad y mira qué pasa con el costo y la complejidad

**Lo que te llevas:** Decidir por escrito: cada decisión con su contexto, sus opciones y sus consecuencias.

### 10. Revisión de código y trabajo en equipo

Pull requests pequeñas, una lista de chequeo, comentarios que ayudan y acuerdos de equipo.

- Para qué revisar: errores, conocimiento compartido y estándares
- Una pull request que se puede revisar: pequeña y con contexto
- La lista de chequeo del revisor
- Comentar sin herir: qué decir y cómo
- Acuerdos de equipo: definición de terminado, convenciones y documentación
- Git, ramas y Conventional Commits a fondo están en DevOps

**Laboratorios**

- Una pull request para revisar: marca los problemas con la lista de chequeo y compara con la revisión de referencia
- Reescribe comentarios de revisión: del tono que hiere al que ayuda

**Lo que te llevas:** Revisar el código, no a la persona.

### 11. Programar con asistentes y agentes de IA

Asistentes, agentes, instrucciones del proyecto, revisión del código generado, límites y seguridad.

- Del autocompletado a los agentes que editan el proyecto
- Pedir bien: contexto, objetivo, restricciones y criterio de terminado
- De la demo a producción: los requisitos no funcionales que hay que pedir siempre (cada curso técnico trae sus prompts de producción)
- Instrucciones del proyecto y reglas para el agente
- Revisar el código generado: pruebas, lectura y diferencias
- Límites: alucinaciones, dependencias inventadas y código que parece correcto
- Seguridad: secretos, permisos y datos que no deben salir
- Cómo funcionan los modelos por dentro está en los cursos de Datos e IA

**Laboratorios**

- El mismo pedido con un prompt pobre y con uno bueno: compara el código que sale de cada uno
- Revisa el código de un agente: encuentra la dependencia inventada y la prueba que no prueba nada

**Lo que te llevas:** La IA escribe, la persona decide: todo código generado pasa por pruebas y revisión.
