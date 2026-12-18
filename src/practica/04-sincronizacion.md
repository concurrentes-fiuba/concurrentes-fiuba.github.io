# 4. Sincronización: cola virtual, pasarela y emisión

> **Qué pasa en Entrada Crítica:** el sitio no puede atender a 300.000 personas comprando a la vez, la pasarela de pago tiene un límite de transacciones simultáneas, y la emisión de entradas es más lenta que la venta. No alcanza con exclusión mutua: hay que **coordinar**.

> 🖱️ **Experiencia interactiva: [Coordinar sin trabarse](../interactivos/04-sincronizacion.html).** Manejá un semáforo con fichas, equilibrá productores y consumidores, encontrá el bug del `if` y sincronizá la apertura de la venta.
>
> - **4.1 d:** pestaña «Apertura a las 10:00».
> - **4.2:** pestaña «El semáforo de la pasarela».
> - **4.4:** pestañas «La cola de emisión» y «¿if o while?».

## Ejercicios

**4.1 📝 Elegí la herramienta.** Para cada situación, elegí el mecanismo más adecuado (semáforo contador, mutex, lock de lectura/escritura, barrera, productor-consumidor con buffer acotado, variable de condición) y justificá.

a. La pasarela de pago acepta como máximo 50 transacciones simultáneas.

b. La cola virtual deja entrar al sitio de compra a 2.000 personas a la vez. Cuando una sale, entra la siguiente.

c. El mapa de la sala lo consultan miles de personas por segundo, pero se modifica solo cuando se vende una butaca.

d. La venta abre exactamente a las 10:00, y todos los servidores tienen que haber cargado el mapa de la sala antes de abrir.

e. Los servidores de venta dejan pedidos de emisión, y un grupo de workers genera los PDF.

f. La pantalla "procesando tu compra" tiene que quedarse esperando hasta que la compra esté confirmada.

**4.2 📝 Traza de un semáforo.** El semáforo de la pasarela se inicializa en 3. Completá la tabla con el valor del semáforo y el conjunto de compras bloqueadas después de cada evento.

| Evento | Valor | Bloqueadas |
| ------ | ----- | ---------- |
| C1 wait | | |
| C2 wait | | |
| C3 wait | | |
| C4 wait | | |
| C5 wait | | |
| C1 signal | | |
| C2 signal | | |
| C6 wait | | |
| C3 signal | | |

Según la definición vista en clase, al hacer `signal` se despierta a un proceso **arbitrario** del conjunto de bloqueados. ¿Qué problema le puede traer eso a una persona que lleva mucho tiempo esperando? ¿Cómo cambiarías la definición?

**4.3 📝 Lectores y escritores en el mapa.** Usando un lock de lectura/escritura para el mapa de la sala:

a. Con 300.000 personas consultando, ¿qué le puede pasar a la operación que marca una butaca como vendida?

b. ¿Qué es peor para Entrada Crítica: que el mapa muestre una butaca libre que ya se vendió, o que la venta quede esperando? ¿Cómo influye eso en la política de prioridades?

**4.4 📝 La cola de emisión.** Las ventas llegan en el pico a 500 por segundo y los workers generan 200 PDF por segundo. El buffer entre ambos tiene capacidad para 10.000 pedidos.

a. ¿Cuánto tarda en llenarse el buffer?

b. ¿Qué le pasa a la venta cuando el buffer está lleno? ¿Y si el buffer fuera infinito?

c. Escribí en pseudocódigo un monitor `ColaEmision` con operaciones `encolar` y `desencolar`, usando variables de condición.

d. Cuando se encola un pedido, ¿alcanza con despertar a un solo worker o hay que despertar a todos? ¿Por qué?

**4.5 📝 El orden de cada compra.** Tres procesos se encargan de reservar, cobrar y emitir. Para cada compra, el cobro debe hacerse después de la reserva, y la emisión después del cobro. Dibujá el grafo de precedencia y resolvelo con semáforos. ¿Con qué valor inicializás cada uno?

## 🧩 Actividad: el estacionamiento del estadio

El estacionamiento tiene 5 lugares. Sobre la mesa hay 5 fichas (el semáforo). Cada estudiante es un auto: para entrar toma una ficha y, si no hay, hace fila. Para salir, deja la ficha.

- Variante 1: hay 2 lugares para autos con discapacidad. ¿Cuántos semáforos hacen falta?
- Variante 2: un micro ocupa 3 lugares. ¿Qué le puede pasar al micro si entran autos todo el tiempo?

## 💻 Ejercicio de programación: coordinar la venta

Construí tres mecanismos de coordinación de Entrada Crítica usando solo `Mutex`, `Condvar` y `Barrier`, sin canales.

**Qué hay que hacer**

1. **La pasarela:** la biblioteca estándar de Rust no tiene semáforos. Implementá uno con `Mutex` y `Condvar`, y usalo para que nunca haya más de 5 cobros simultáneos.
2. **La cola de emisión:** implementá un buffer acotado con `Mutex` y dos `Condvar` (`no_llena` y `no_vacia`). Varios threads de venta encolan pedidos y varios workers generan las entradas (simulá el PDF con un `sleep`). Mostrá qué pasa cuando las ventas son más rápidas que la emisión.
3. **La apertura de las 10:00:** cuatro servidores cargan el mapa de la sala con tiempos distintos y ninguno puede empezar a vender hasta que todos terminaron. Resolvelo con `std::sync::Barrier`.

**Qué tenés que poder explicar**

- Qué condición espera cada `Condvar` de tu solución y por qué la verificás con `while` y no con `if`.
- Qué invariante mantiene tu semáforo, y qué pasaría si `signal` despertara a todos los que esperan.
- Si tu solución puede llegar a deadlock o a starvation, con un argumento.

**Pistas:** `std::sync::{Mutex, Condvar, Barrier}`, `Condvar::wait_while`.
