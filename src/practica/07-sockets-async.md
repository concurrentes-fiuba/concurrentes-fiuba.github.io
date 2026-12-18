# 7. Sockets y async: 300.000 personas esperando

> **Qué pasa en Entrada Crítica:** hasta ahora todo pasaba dentro de un mismo proceso. Pero los compradores están en sus casas: la web y la app se conectan al servidor **por la red**. A las 9:30 ya hay 300.000 personas en la "sala de espera", cada una con una conexión abierta que recibe "faltan X minutos". Casi todo el tiempo esas conexiones no hacen nada: esperan.

> 🖱️ **Experiencia interactiva: [Sockets y async](../interactivos/07-sockets-async.html).** Separá mensajes en un flujo de bytes, compará threads con tareas y congelá un event loop con una tarea que bloquea.
>
> - **7.1 b:** pestaña «El flujo TCP».
> - **7.3:** pestaña «Threads o tareas».
> - **7.5:** pestaña «El event loop».
> - **Extra:** pestaña «Entre dos .await».

## Ejercicios

**7.1 📝 El protocolo de la sala de espera.** El cliente y el servidor se comunican por un socket TCP.

a. Diseñá los mensajes del protocolo: entrar a la fila, informar la posición, avisar que es tu turno, pedir una compra, informar el resultado. Para cada uno indicá quién lo envía y qué datos lleva.

b. TCP entrega un flujo de bytes, no mensajes. En una lectura el servidor recibe `COMPRAR 12\nCOMPR` y en la siguiente `AR 13\n`. ¿Cómo sabe dónde termina cada mensaje? Proponé dos formas de resolverlo.

c. El cliente envía `COMPRAR 12` y se corta la conexión antes de recibir la respuesta. ¿Sabe si compró? ¿Qué pasa si, al reconectarse, vuelve a enviar el pedido? ¿Cómo diseñarías el mensaje para que reenviarlo no compre dos veces?

**7.2 📝 ¿TCP o UDP?** Para cada mensaje, elegí el protocolo y justificá. ¿Qué pasa si el mensaje se pierde o llega desordenado?

- "Faltan X minutos", enviado cada segundo.
- La posición en la fila.
- El pedido de compra.
- La confirmación de la compra.
- La transmisión en vivo del recital, para quienes no consiguieron entrada.

**7.3 📝 Un thread por conexión.** La primera versión del servidor es:

```
loop:
    conexion = aceptar()
    spawn_thread(atender(conexion))
```

Cada thread reserva unos 100 KB de stack.

a. ¿Cuánta memoria hace falta para las 300.000 conexiones? ¿Qué hace cada thread la mayor parte del tiempo?

b. Para limitar la memoria, se usa un pool de 1.000 threads. ¿Qué le pasa a la persona número 1.001?

c. Una tarea asincrónica ocupa unos pocos KB (supongamos 2 KB). ¿Cuánta memoria hace falta con una tarea por conexión?

d. ¿Qué tienen en común las cargas en las que async conviene?

**7.4 📝 La latencia de una compra.** Al confirmar una compra, Entrada Crítica hace estas operaciones, que son llamadas a otros servicios:

| Operación | Duración | Necesita que haya terminado |
| --------- | -------- | --------------------------- |
| validar sesión | 20 ms | — |
| antifraude | 300 ms | validar sesión |
| consultar precio | 30 ms | validar sesión |
| cobrar | 800 ms | antifraude y consultar precio |
| emitir entrada | 100 ms | cobrar |
| enviar mail | 200 ms | emitir entrada |
| notificar a la app | 150 ms | emitir entrada |

a. ¿Cuánto espera el cliente si todo se hace en secuencia?

b. Dibujá el grafo de dependencias y la línea de tiempo de la versión concurrente. ¿Cuánto espera ahora?

c. ¿Hace falta que el cliente espere el mail para ver "compra confirmada"? ¿Cuánto espera si no?

d. ¿Por qué con 300.000 clientes no alcanza con mejorar la latencia de cada compra? ¿Qué otra cosa importa?

**7.5 📝 El que congela a todos.** Un desarrollador agregó la generación del PDF (50 ms de CPU, sin ningún `await`) dentro de la tarea de compra. El executor corre en un solo thread.

a. Dibujá la línea de tiempo con 3 compras y 2 conexiones de la sala de espera. ¿Qué les pasa a las conexiones de la sala de espera?

b. ¿Por qué esto no pasaba con un thread por conexión?

c. Proponé una solución.

**7.6 📝 Predecí el orden.** Sin ejecutarlo, indicá qué imprime cada programa:

```
async fn compra(n, demora):
    print("inicio", n)
    sleep(demora).await
    print("fin", n)

// Programa A
compra(1, 300).await
compra(2, 100).await
compra(3, 200).await

// Programa B
join(compra(1, 300), compra(2, 100), compra(3, 200)).await
```

¿Cuánto tarda cada uno?

**7.7 📝 Actores livianos.** En la clase 6, cada actor era un thread con un canal como mailbox. Ahora se quiere un actor por cada persona en la sala de espera.

a. ¿Por qué eso no escala con un thread por actor?

b. Rediseñá el actor como una tarea async. ¿Qué cambia en su loop de recepción de mensajes? ¿Qué parte del modelo de actores sigue igual?

c. ¿Por qué los frameworks de actores reales suelen correr sobre un runtime async?

**7.8 💬 El timeout.** La pasarela de pago a veces tarda más de 10 segundos. Entrada Crítica decide cancelar la tarea y mostrar "intente nuevamente". ¿Qué pasa si el cobro **sí** se hizo, pero la respuesta llegó tarde? Guardá esta pregunta: vuelve en la clase de transacciones.

## 🧩 Actividad: los mozos

Un restaurante tiene 12 mesas. Cada mesa es una conexión: pide, espera la comida, come, pide de nuevo.

- **Versión 1:** un mozo por mesa. Los mozos pasan la mayor parte del tiempo parados al lado de su mesa. ¿Cuántos mozos hacen falta para 300.000 mesas?
- **Versión 2:** un solo mozo atiende todas las mesas. Toma un pedido, lo deja en la cocina y pasa a la siguiente mesa mientras espera. Cada estudiante es una mesa y levanta la mano cuando necesita algo.
- **Versión 3:** el mozo de la versión 2 se pone a cocinar un plato él mismo (trabajo de CPU sin `await`). ¿Qué les pasa a las demás mesas?

💬 ¿Qué representan la cocina, el mozo y el "levantar la mano" en un runtime async?

## 💻 Ejercicio de programación: la sala de espera

Construí el servidor al que se conectan los compradores, y comprobá cuántas conexiones soporta.

**Qué hay que hacer**

1. Diseñá un protocolo de texto sobre TCP para la sala de espera: entrar a la fila, informar la posición, avisar que es tu turno, comprar y responder el resultado. Definí cómo se delimitan los mensajes.
2. Implementá dos versiones del servidor: una con un thread por conexión (`std::net`) y otra con `tokio`.
3. Escribí un cliente generador de carga que abra miles de conexiones simultáneas. Medí la memoria y la cantidad de conexiones que soporta cada versión.
4. Al comprar, el servidor consulta tres servicios externos simulados (antifraude, precio y pago) con demoras distintas. Hacé en paralelo las consultas que no dependen entre sí, y poné un timeout al pago.

**Qué tenés que poder explicar**

- Cómo delimitás los mensajes, y qué pasa si una lectura trae un mensaje y medio.
- Si se corta la conexión a mitad de una compra, en qué estado quedan el servidor y el cliente, y cómo sabe el cliente si compró.
- Por qué la versión async soporta más conexiones, y qué pasaría si dentro de una tarea hicieras trabajo pesado de CPU o un `sleep` bloqueante.

**Pistas:** `tokio` (`TcpListener`, `BufReader::lines`, `join!`, `time::timeout`).
