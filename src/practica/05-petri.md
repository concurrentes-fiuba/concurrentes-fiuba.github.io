# 5. Redes de Petri: verificar antes de construir

> **Qué pasa en Entrada Crítica:** después de varios incidentes, el equipo decide **modelar** el flujo de compra antes de reescribirlo. Una red de Petri permite responder preguntas como "¿puede quedar algo trabado?" o "¿cuánto puede acumularse acá?" sin escribir una línea de código.

> 🖱️ **Experiencia interactiva: [Redes de Petri](../interactivos/05-petri.html).** Dispará transiciones con un clic y recorré el grafo de alcance hasta encontrar los marcados muertos.
>
> - **5.1:** red «La vida de una butaca».
> - **5.2:** red «El flujo de compra».
> - **5.3:** red «Compras en grupo».

## Ejercicios

**5.1 📝 La vida de una butaca.** Una butaca puede estar libre, reservada o vendida. Desde libre se puede reservar; una reserva puede pagarse (y queda vendida) o vencer (y vuelve a estar libre); una entrada vendida puede devolverse.

a. Modelá el ciclo de vida de una butaca con una red de Petri.

b. ¿Puede una butaca estar reservada y vendida a la vez? Justificá usando la cantidad de tokens.

c. Agregá a la red el pago de una reserva que ya venció. ¿Qué debería pasar? ¿Cómo lo modelás?

**5.2 📝 El flujo de compra con recursos limitados.** Modelá el siguiente flujo con una red:

- Hay clientes en la fila.
- Para entrar al sitio de compra se necesita un **cupo** de la cola virtual (hay 2).
- Para pagar se necesita una **conexión a la pasarela** (hay 1). Al terminar de pagar se libera la conexión, se libera el cupo y queda un pedido de emisión.
- Un **worker de emisión** (hay 1) toma un pedido y genera la entrada.

a. Dibujá la red con 3 clientes en la fila.

b. Construí el grafo de alcance.

c. ¿Hay algún marcado sin transiciones habilitadas que no sea el estado final? ¿Qué significa en Entrada Crítica?

d. ¿Cuántos pedidos de emisión pueden acumularse como máximo? ¿Y si hubiera 1.000 clientes? ¿Qué decisión de diseño te permite tomar esto?

**5.3 📝 Encontrá el deadlock.** Modelá las compras en grupo de la clase 3: Ana toma la butaca 10 y después la 11; Beto toma la 11 y después la 10. Cada butaca es un lugar con un token.

a. Encontrá en el grafo de alcance el marcado de deadlock y la secuencia de disparos que lleva a él.

b. Modificá la red para que ambos tomen las butacas en el mismo orden. Mostrá que el deadlock desapareció.

**5.4 📝 Ida y vuelta.** Traducí a una red de Petri el semáforo de la pasarela de la clase 4 (inicializado en 3, con 5 compras). ¿Qué representa cada token?

## 🧩 Puzzle: el flujo de aprobación

Entrada Crítica vende entradas corporativas que requieren la aprobación de **Ventas** y de **Finanzas**. Cada área tiene un único analista, y cada aprobación necesita que ambos analistas revisen el pedido juntos, pero cada uno toma el pedido cuando le llega.

1. Modelalo con una red de Petri con 2 pedidos.
2. Encontrá la secuencia de disparos que traba el sistema.
3. Proponé un cambio en el proceso (no en el código) que lo evite.

💬 ¿En qué otros procesos, fuera del software, usarías esta herramienta?

## 💻 Ejercicio de programación: el explorador de alcance

Este ejercicio es opcional. La idea es construir la herramienta que te dice si una red de Petri puede trabarse.

**Qué hay que hacer**

1. Representá una red de Petri con sus lugares, sus transiciones y un marcado inicial.
2. Implementá un explorador que construya el grafo de alcance recorriendo todos los marcados posibles, y que informe:
   - los marcados sin transiciones habilitadas;
   - la secuencia de disparos que lleva a cada uno;
   - la cota máxima de tokens de cada lugar.
3. Cargá las redes de los ejercicios 5.2 y 5.3 y comprobá con tu programa lo que resolviste en papel.

**Qué tenés que poder explicar**

- Por qué tu explorador termina, y qué pasaría con una red no acotada.
- Cómo distinguís un deadlock del estado final esperado.
