# 8. Exclusión mutua distribuida: una sola vez

> **Qué pasa en Entrada Crítica:** para soportar la carga, Entrada Crítica ahora corre **5 réplicas** del servicio en distintas máquinas. Todo funciona, hasta que la banda recibe **5 facturas** idénticas y cada persona con una reserva vencida recibe **5 mails** de "tu reserva venció".

Las réplicas no comparten memoria: un lock del sistema operativo ya no sirve.

> 🖱️ **Experiencia interactiva: [Una sola vez](../interactivos/08-exclusion-distribuida.html).** Seguí los relojes de Lamport en un diagrama espacio-tiempo, compará los tres algoritmos y tirá réplicas para ver cuál se traba.
>
> - **8.2 y 8.3:** pestaña «Tres algoritmos».
> - **8.4:** pestaña «Relojes de Lamport».
> - **8.5:** pestaña «La factura duplicada».

## Ejercicios

**8.1 📝 ¿Hace falta exclusión mutua?** Para cada tarea programada, indicá qué pasa si la corren las 5 réplicas a la vez y si hace falta exclusión mutua, o si alcanza con que la operación sea **idempotente** (que hacerla varias veces dé el mismo resultado que hacerla una).

a. Liberar las reservas vencidas (marcar las butacas como libres).

b. Mandar el mail de "tu reserva venció".

c. Emitir la factura a la banda.

d. Recalcular el contador de entradas disponibles a partir de la base.

e. ¿Cómo podrías volver idempotente el envío de mails?

**8.2 📝 Elegí el algoritmo.** Compará el algoritmo centralizado, el distribuido (Ricart-Agrawala) y el token ring.

a. ¿Cuántos mensajes se envían en cada uno para entrar y salir de la sección crítica, con n procesos?

b. ¿Qué pasa en cada uno si se cae un proceso? ¿Y si se cae el que tiene el permiso?

c. ¿Cuál elegirías para las 5 réplicas de Entrada Crítica en un mismo datacenter?

d. Entrada Crítica instala 200 kioscos de venta en estaciones de tren, con conexión intermitente, que comparten un cupo de entradas de cortesía. ¿Cuál elegirías ahí? ¿Algún algoritmo sirve?

**8.3 📝 Simulá Ricart-Agrawala.** Las réplicas R1, R2 y R3 usan relojes de Lamport. R1 y R3 piden la sección crítica casi al mismo tiempo, ambas con timestamp 4. R2 no quiere entrar.

a. Dibujá el diagrama espacio-tiempo con todos los mensajes.

b. ¿Quién entra primero? ¿Cómo se desempata?

c. ¿Qué le pasa al sistema si R2 se cae antes de responder?

**8.4 📝 Reconstruir qué pasó.** Una clienta reclama: "me cobraron, pero la butaca figura libre". Las tres réplicas involucradas tienen relojes físicos desfasados por varios segundos, así que los logs no se pueden ordenar por hora.

| Réplica | Evento |
| ------- | ------ |
| R1 | recibe pedido de compra; envía *reservar* a R2 |
| R2 | recibe *reservar*; marca reservada; envía *cobrar* a R3 |
| R3 | recibe *liberar vencidas* del scheduler; envía *liberar* a R2 |
| R3 | recibe *cobrar*; cobra; envía *confirmar* a R2 |
| R2 | recibe *liberar*; marca libre |
| R2 | recibe *confirmar*; ignora porque la butaca no está reservada |

a. Dibujá el diagrama espacio-tiempo y asigná timestamps de Lamport a cada evento.

b. ¿Qué eventos son concurrentes entre sí?

c. ¿Qué pasó? ¿Qué cambio de diseño lo habría evitado?

**8.5 💬 El lock que se queda colgado.** R2 obtiene el permiso para emitir la factura, con un vencimiento (*lease*) de 10 segundos. Justo después, el proceso queda congelado 15 segundos por el garbage collector. El lease vence, R4 obtiene el permiso y emite la factura. R2 se descongela y también la emite.

a. ¿Por qué no alcanza con que R2 verifique que tiene el permiso antes de emitir?

b. Proponé un mecanismo en el que el **servicio de facturación** rechace la operación de R2. (Pista: cada permiso otorgado lleva un número que siempre crece).

## 🧩 Actividad: el token

Los estudiantes forman un anillo y se pasan un objeto (el token). Solo quien tiene el token puede escribir en el pizarrón.

- ¿Cuánto espera quien quiere escribir si el anillo es de 30 personas?
- El docente le saca el token a alguien sin avisar. ¿Cómo se dan cuenta? ¿Cómo evitan que, al regenerarlo, aparezcan dos tokens?

## 💻 Ejercicio de programación: el cierre de caja distribuido

Varias réplicas de Entrada Crítica, cada una en su propio proceso, comparten una tarea que solo una puede ejecutar a la vez: el cierre de caja.

**Qué hay que hacer**

1. Levantá entre 3 y 5 procesos réplica que se comuniquen por TCP. Cada uno quiere ejecutar el cierre de caja cada cierto tiempo.
2. Implementá la exclusión mutua con **uno** de los tres algoritmos vistos: centralizado, distribuido (Ricart-Agrawala) o token ring.
3. Usá relojes de Lamport en los mensajes y registrá cada evento con su timestamp, para poder reconstruir el orden después.
4. El cierre de caja envía un resumen a un proceso **Facturación**. Agregá un *fencing token* para que Facturación rechace los envíos de una réplica que perdió el permiso.
5. Matá una réplica en distintos momentos y documentá qué pasa.

**Qué tenés que poder explicar**

- Por qué elegiste ese algoritmo y cuántos mensajes usa por entrada a la sección crítica.
- Cómo detectás que otra réplica se cayó, qué timeout usaste y qué pasa si es demasiado corto o demasiado largo.
- Si en tu implementación pueden quedar dos réplicas en la sección crítica al mismo tiempo, con un escenario o un argumento.

**Pistas:** `std::net` o `tokio`, `serde` para serializar los mensajes.
