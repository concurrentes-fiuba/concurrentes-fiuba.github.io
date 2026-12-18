# 6. Pasaje de mensajes y actores: cada show es dueño de sus butacas

> **Qué pasa en Entrada Crítica:** tantos locks se volvieron difíciles de mantener. El equipo propone un rediseño: en lugar de compartir el estado de las butacas y protegerlo, **un actor por show** es el único dueño de su mapa de butacas. Todo el que quiera comprar le manda un mensaje.

Por ahora, cada actor es un thread que recibe sus mensajes por un canal (su mailbox) y los procesa de a uno en un loop.

> 🖱️ **Experiencia interactiva: [Mailboxes y actores](../interactivos/06-mensajes-actores.html).** Mirá viajar los mensajes entre actores que los procesan de a uno, y provocá race conditions entre mensajes, deadlocks y backpressure.
>
> - **6.1 c:** escenario «Una butaca, dos compradores».
> - **6.4:** escenario «Backpressure».
> - **6.5:** escenario «Esperando dentro del handler».
> - **Extra:** escenario «Preguntar y después actuar».

## Ejercicios

**6.1 📝 Diseñá los actores.** Proponé los actores de Entrada Crítica: por ejemplo Show, Sesión de compra, Pasarela, Emisor de entradas, Notificador.

a. Para cada actor, indicá qué estado privado tiene y qué mensajes recibe.

b. Dibujá el diagrama de secuencia de "Ana compra las butacas 10 y 11".

c. Explicá por qué ahora es **imposible** vender dos veces la misma butaca, aunque no haya ningún lock.

d. ¿Qué pasó con el deadlock de las compras en grupo de la clase 3?

**6.2 📝 El actor cuello de botella.** Un actor procesa un mensaje por vez. Supongamos que el actor del show tarda 1 ms en procesar cada pedido.

a. ¿Cuántas compras por segundo soporta el show? ¿Alcanza para el pico de la venta?

b. Proponé partir el show en un actor por sector. ¿Qué gana y qué pierde? ¿Qué pasa con una compra de un grupo que quiere butacas en dos sectores distintos?

**6.3 📝 Cuando un actor se cae.** El Emisor de entradas falla con un PDF corrupto.

a. Dibujá un árbol de supervisión para Entrada Crítica. ¿Quién supervisa a quién?

b. Para cada actor, indicá qué se pierde si se reinicia. ¿Qué actores no pueden perder su estado? ¿Qué harías con ellos?

c. ¿Qué pasa con los mensajes que estaban en la mailbox del actor caído?

d. 💬 La filosofía de Erlang es "*let it crash*": dejar que el actor falle y reiniciarlo, en lugar de intentar manejar cada error. ¿En qué casos de Entrada Crítica la aplicarías y en cuáles no?

**6.4 📝 Backpressure.** El pipeline de Entrada Crítica es `Ventas → [canal] → Emisión → [canal] → Mails`. En el pico entran 500 ventas por segundo, y el proveedor de mails solo permite enviar 100 por segundo.

a. Si el canal hacia Mails no tiene buffer (es sincrónico), ¿a qué ritmo vende Entrada Crítica?

b. Con un buffer de 10.000, ¿cuánto tarda en llenarse? Si el pico dura 10 minutos, ¿cuánto tarda en llegar el último mail?

c. Para cada uno de estos mensajes, decidí qué hacer cuando el canal está lleno: **frenar al productor**, **encolar sin límite** o **descartar**.

- Mail con la entrada.
- Mail de "recomendaciones de otros shows".
- Actualización del contador de "quedan X entradas" en la página.

**6.5 📝 Deadlock con canales sincrónicos.** La Sesión le manda un pedido al Show y se queda esperando la respuesta. El Show, antes de responder, le manda a la Sesión una notificación de "precio actualizado". Ambos canales son sincrónicos. Mostrá que se produce un deadlock y proponé dos formas de evitarlo.

## 🧩 Actividad: el banco de Entrada Crítica

Cada estudiante es un actor y tiene un sobre que funciona como mailbox. Solo se puede comunicar escribiendo mensajes en papel y dejándolos en el sobre de otro. Procesa un mensaje por vez y **no puede mirar** el estado de los demás.

- Implementen la venta de 10 butacas entre 6 compradores, con un actor Show.
- Después, el actor Show "se cae": se le retira el estado. ¿Qué información se perdió? ¿Cómo la recuperarían?

## 💻 Ejercicio de programación: actores a mano

Reescribí la venta con actores, sin ningún lock. Cada actor es un thread que recibe mensajes por un canal y los procesa de a uno.

**Qué hay que hacer**

1. Implementá los actores **Show** (dueño de las butacas), **Sesión** (uno por comprador), **Pasarela** (simula el cobro, con demoras y fallas al azar) y **Emisor** (genera las entradas). Cada uno tiene su estado privado y un `enum` con los mensajes que acepta.
2. Simulá 200 compradores pidiendo butacas al mismo tiempo, incluidas compras en grupo. Verificá al final que ninguna butaca quedó vendida dos veces.
3. Agregá un **supervisor** que detecte cuando el Emisor termina con un `panic` (por ejemplo, ante un pedido corrupto) y lo vuelva a levantar.
4. Conectá el Emisor con un Notificador de mails por un canal acotado (`sync_channel`) y mostrá qué pasa con la venta cuando el Notificador es lento.

**Qué tenés que poder explicar**

- Cómo se ven tus actores y sus mensajes, y qué estado tiene cada uno.
- Si en algún lugar un actor espera bloqueado la respuesta de otro, y por qué eso no lleva a deadlock en tu diseño.
- Qué se pierde cuando un actor muere y qué pasa con los mensajes que le llegan.

**Pistas:** `std::sync::mpsc::{channel, sync_channel}`, `std::thread::spawn` y `JoinHandle::join` para detectar el `panic`.
