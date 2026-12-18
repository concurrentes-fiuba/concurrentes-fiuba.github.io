# 10. Transacciones: todo o nada

> **Qué pasa en Entrada Crítica:** comprar una entrada ya no es una sola operación. Hay que **reservar la butaca** (servicio Sala), **cobrar** (servicio Pagos, externo), **emitir la entrada** (servicio Emisión) y **sumar puntos** (servicio Fidelidad). Si algo falla a mitad de camino, el cliente puede quedar cobrado y sin entrada. La transacción da **seguridad**: o se hace todo, o no se hace nada.

> 🖱️ **Experiencia interactiva: [Todo o nada](../interactivos/10-transacciones.html).** Hacé fallar a cualquiera en un two-phase commit, armá schedules y mirá su grafo de precedencia, y compensá una saga.
>
> - **10.2:** pestaña «Two-phase commit».
> - **10.3:** pestaña «Saga».
> - **10.4:** pestaña «¿Es serializable?».

## Ejercicios

**10.1 📝 ¿Qué propiedad se rompió?** Para cada incidente, indicá qué propiedad ACID (atomicidad, consistencia, aislamiento, durabilidad) se violó.

a. Se cobró, pero la entrada no se emitió.

b. Una persona compró una butaca a precio viejo, porque el precio cambió a mitad de su compra.

c. Una persona terminó con 5 entradas, cuando el límite es 4.

d. Se cortó la luz y una venta que ya se había confirmado desapareció.

e. El reporte de recaudación mostró una butaca como vendida sin el cobro correspondiente.

**10.2 📝 Two-phase commit.** El servicio Compras coordina a Sala, Pagos y Fidelidad con 2PC. Completá qué pasa con la compra y con la butaca en cada caso:

| Falla | ¿Qué decide cada participante? | ¿Qué pasa con la butaca? |
| ----- | ------------------------------ | ------------------------ |
| Pagos vota NO (tarjeta rechazada) | | |
| Sala se cae antes de votar | | |
| Todos votan SÍ y el coordinador se cae antes de enviar la decisión | | |
| El coordinador envía COMMIT, Fidelidad se cae antes de recibirlo | | |

a. En el tercer caso, la butaca queda bloqueada hasta que vuelva el coordinador. Si tarda 20 minutos durante el pico, ¿cuánto le cuesta a Entrada Crítica?

b. ¿Por qué un participante que votó SÍ no puede decidir por su cuenta?

**10.3 📝 Sagas: deshacer en lugar de bloquear.** En lugar de 2PC, Entrada Crítica hace los pasos en orden y, si uno falla, ejecuta **compensaciones** de los anteriores.

a. Para cada paso (reservar, cobrar, emitir, sumar puntos, mandar mail), escribí su compensación.

b. ¿Qué pasos no se pueden compensar? ¿En qué orden conviene hacer los pasos?

c. Volvé al ejercicio 7.8 (el timeout de la pasarela). ¿Cómo lo resolverías ahora?

d. ¿Qué ve un cliente que mira el mapa de la sala mientras se compensa una compra? ¿Qué propiedad ACID se resigna con las sagas?

**10.4 📝 ¿Es serializable?** Hay dos transacciones:

- T1 (compra): lee el estado de la butaca 10, la escribe como vendida, lee `vendidas`, escribe `vendidas + 1`.
- T2 (reporte): lee `vendidas`, lee el estado de la butaca 10.

Para cada orden de ejecución, construí el grafo de precedencia y decidí si es serializable. Si no lo es, describí qué inconsistencia ve el reporte.

a. `T1: r(b10) w(b10) | T2: r(vendidas) r(b10) | T1: r(vendidas) w(vendidas)`

b. `T2: r(vendidas) | T1: r(b10) w(b10) r(vendidas) w(vendidas) | T2: r(b10)`

**10.5 📝 ¿Quién espera y quién muere?** Ana (timestamp 5) y Beto (timestamp 8) hacen compras en grupo cruzadas: Ana tiene la butaca 10 y quiere la 11; Beto tiene la 11 y quiere la 10. Resolvé el conflicto con *wait-die* y con *wound-wait*. ¿Qué compra se aborta en cada caso? ¿Puede alguien quedar abortado para siempre?

**10.6 📝 Deadlock distribuido.** El Campo y la Platea están en servidores distintos. La compra T1 tiene una butaca del Campo y espera una de Platea. La compra T2 tiene una de Platea y espera una del Campo.

a. Dibujá el grafo *wait-for* de cada servidor. ¿Alguno ve un ciclo?

b. Uní los dos grafos. ¿Qué aparece?

c. ¿Por qué un servidor coordinador que junta los grafos podría detectar un deadlock que no existe?

## 💻 Ejercicio de programación: todo o nada

Una compra involucra tres servicios independientes, y tiene que completarse en todos o en ninguno.

**Qué hay que hacer**

1. Levantá cuatro procesos: **Compras** (coordinador), **Sala** (reserva la butaca), **Pagos** (cobra) y **Fidelidad** (suma puntos). Cada participante puede aceptar o rechazar su parte.
2. Implementá *two-phase commit* entre ellos. Cada proceso guarda en un archivo de log lo necesario para recuperarse después de una caída.
3. Agregá opciones para hacer caer a cada proceso en distintos momentos del protocolo. Comprobá que, al volver, todos llegan a la misma decisión.
4. Implementá la misma compra como una **saga**, con compensaciones, y compará qué ve otro usuario mientras la operación está en curso.

**Qué tenés que poder explicar**

- En qué estado quedan los participantes si el coordinador se cae entre la votación y la decisión, y cómo se recupera tu sistema cuando vuelve.
- Qué información guarda cada log y en qué momento.
- Qué operación de tu sistema no se puede deshacer, y dónde la ubicaste en el protocolo para que eso no sea un problema.
