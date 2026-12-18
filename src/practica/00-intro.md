# Práctica: Entrada Crítica

Esta guía reúne toda la práctica de la materia. La mayoría de los ejercicios no requieren programar: se resuelven en papel, con diagramas, con pequeñas actividades tipo juego en clase, o con experiencias interactivas en el navegador. Cada clase cierra con un **ejercicio de programación** en Rust sobre el mismo caso. El objetivo es afianzar **las ideas** detrás de cada modelo de concurrencia y, sobre todo, entender **para qué se usan**: qué problema real resuelven y qué pasa si no se usan.

## El caso

**Entrada Crítica** es una ticketera ficticia. Le acaban de encargar la venta del recital de **Los Concurrentes** en un estadio de **40.000 butacas**:

| Sector    | Butacas |
| --------- | ------- |
| Campo     | 20.000  |
| Platea A  | 8.000   |
| Platea B  | 8.000   |
| Palco     | 4.000   |

La venta abre a las **10:00** y se estima que habrá **300.000 personas** intentando comprar. Cada persona puede comprar hasta **4 entradas**.

La primera versión de Entrada Crítica es un único servidor con una base de datos. Clase a clase, el sistema va a ir creciendo y apareciendo problemas nuevos. Cada concepto de la materia aparece como **la respuesta a un problema que Entrada Crítica tiene enfrente**.

| Clase | Qué le pasa a Entrada Crítica | Experiencia interactiva |
| ----- | ----------------------------- | ----------------------- |
| [1. Introducción](./01-introduccion.md) | Se vende la misma butaca dos veces | [El scheduler malicioso](../interactivos/01-scheduler.html) |
| [2. Fork-Join](./02-fork-join.md) | Hay que generar 40.000 entradas y los reportes de venta | [Repartí el estadio](../interactivos/02-fork-join.html) |
| [3. Corrección y locks](./03-locks.md) | Arreglar la sobreventa sin que el sistema se vuelva lentísimo | [Rompé el algoritmo](../interactivos/03-locks.html) |
| [4. Sincronización](./04-sincronizacion.md) | Cola virtual, límites de la pasarela de pago, emisión de entradas | [Coordinar sin trabarse](../interactivos/04-sincronizacion.html) |
| [5. Redes de Petri](./05-petri.md) | Verificar el flujo de compra antes de construirlo | [Redes de Petri](../interactivos/05-petri.html) |
| [6. Pasaje de mensajes y actores](./06-mensajes-actores.md) | Rediseño: cada show es un actor dueño de sus butacas | [Mailboxes y actores](../interactivos/06-mensajes-actores.html) |
| [7. Sockets y async](./07-sockets-async.md) | 300.000 personas conectadas por la red esperando que abra la venta | [Sockets y async](../interactivos/07-sockets-async.html) |
| [8. Exclusión mutua distribuida](./08-exclusion-distribuida.md) | Varias réplicas y tareas que deben correr una sola vez | [Una sola vez](../interactivos/08-exclusion-distribuida.html) |
| [9. Elección de líder](./09-lider.md) | Réplicas de la base: un solo escritor, resiliencia ante caídas | [Un solo escritor](../interactivos/09-lider.html) |
| [10. Transacciones](./10-transacciones.md) | Butaca + pago + entrada: todo o nada | [Todo o nada](../interactivos/10-transacciones.html) |
| [11. Ambientes distribuidos](./11-ambientes.md) | Avisar a 200 nodos del país que un sector se agotó | [Avisar a todos](../interactivos/11-ambientes.html) |

## Cómo leer los ejercicios

- 📝 **Papel**: se resuelve escribiendo, dibujando un diagrama o completando una tabla.
- 🧩 **Actividad / puzzle**: se juega en clase (con fichas, tarjetas o roles) o con una pequeña herramienta visual.
- 🖱️ **Experiencia interactiva**: cada clase tiene una página para explorar los conceptos con clics y animaciones. Al principio de cada clase se indica qué parte de la experiencia acompaña a cada ejercicio. Conviene intentar el ejercicio primero y usar la experiencia para comprobar o profundizar.
- 💻 **Programación**: el ejercicio de código de la clase. Además de lo que hay que construir, indica **qué tenés que poder explicar** sobre tu solución: los quizzes incluyen preguntas sobre tu propio código, y se apoyan en esos puntos.
- 💬 **Para discutir**: preguntas abiertas, sin una única respuesta correcta. Lo importante es justificar la decisión.

Muchos ejercicios proponen que **vos seas el scheduler**: elegís qué proceso avanza en cada paso y tu objetivo es romper el sistema. Si encontrás aunque sea un intercalado que lo rompe, el sistema es incorrecto. Las experiencias interactivas te dejan hacer exactamente eso.
