# 3. Corrección y locks: arreglar la sobreventa

> **Qué pasa en Entrada Crítica:** después del incidente de la butaca doble, hay que garantizar que nunca vuelva a pasar. Pero la venta no puede volverse lenta: si 300.000 personas esperan, cada segundo cuenta.

> 🖱️ **Experiencia interactiva: [Rompé el algoritmo](../interactivos/03-locks.html).** Jugá de scheduler contra algoritmos de exclusión mutua, elegí el tamaño del lock y destrabá compras en grupo.
>
> - **3.3:** pestaña «¿Qué tan grande el lock?».
> - **3.4:** pestaña «Compras en grupo».
> - **Puzzle:** pestaña «Rompé el algoritmo».

## Ejercicios

**3.1 📝 Safety o liveness.** Clasificá cada requisito de Entrada Crítica como propiedad de *safety* (algo malo nunca pasa) o de *liveness* (algo bueno eventualmente pasa).

a. Ninguna butaca tiene dos dueños.

b. Si pagaste, eventualmente recibís tu entrada.

c. Nunca se cobra sin emitir una entrada.

d. Todo el que está en la fila eventualmente puede intentar comprar.

e. Nadie compra más de 4 entradas.

f. El sistema nunca queda trabado sin poder avanzar.

Elegí uno de *safety* y uno de *liveness* y explicá cómo verificarías en producción que se está cumpliendo. ¿Cuál es más fácil de verificar?

**3.2 📝 Post-mortems.** Para cada incidente, indicá qué propiedad se violó y proponé una causa posible.

a. A los 5 minutos de abrir la venta, nadie pudo comprar más. Los servidores estaban al 0% de CPU.

b. Los usuarios de la web compraban sin problemas, pero los de la app casi nunca lo lograban.

c. Dos personas con la misma butaca (otra vez).

d. Los servidores estaban al 100% de CPU, pero todos los pedidos respondían "intente más tarde".

**3.3 📝 ¿Qué tan grande el lock?** Una compra tarda 1 segundo, del cual 800 ms son el cobro. Se evalúan tres opciones:

- A: un único lock para toda la sala.
- B: un lock por sector.
- C: un lock por butaca.

a. Con la opción A, ¿cuántas compras por segundo se pueden hacer? ¿Cuánto tarda en venderse el estadio?

b. ¿Qué mejora con B y con C? ¿Qué se complica?

c. ¿Hace falta tener el lock tomado durante el cobro? Proponé un estado intermedio para la butaca que permita soltar el lock antes de cobrar. ¿Qué nuevo problema aparece? (Pista: ¿qué pasa si el cliente nunca termina de pagar?)

d. Si el lock solo se tiene 5 ms, ¿cuánto tarda en venderse el estadio con la opción A?

**3.4 📝 Compras en grupo.** Con un lock por butaca, Ana quiere las butacas 10 y 11, y Beto quiere las 11 y 10. Cada uno toma los locks en el orden en que eligió las butacas.

a. Mostrá un intercalado que lleve a deadlock.

b. ¿Cuáles de las cuatro condiciones de Coffman se cumplen? ¿Cuál es más barata de romper en este caso?

c. Proponé una regla simple que lo evite, y explicá por qué funciona para grupos de cualquier tamaño.

## 🧩 Puzzle: rompé el algoritmo

Antes de tener locks del sistema operativo, dos boleterías intentan coordinarse solamente con variables compartidas. Para cada versión, jugá de scheduler e intentá que **las dos boleterías vendan la misma butaca a la vez**, que **queden trabadas**, o que **una nunca pueda vender**.

```
// Versión 1: turnos
loop:
    esperar hasta que turno == yo
    vender()
    turno = otro

// Versión 2: banderas
loop:
    esperar hasta que quiere[otro] == false
    quiere[yo] = true
    vender()
    quiere[yo] = false

// Versión 3: banderas, al revés
loop:
    quiere[yo] = true
    esperar hasta que quiere[otro] == false
    vender()
    quiere[yo] = false
```

💬 La versión 1 nunca vende doble, pero ¿qué pasa si una boletería cierra a la noche y la otra sigue abierta?

## 💻 Ejercicio de programación: la sala con locks

Implementá el corazón de la venta: la sala de butacas compartida entre muchos threads de compra.

**Qué hay que hacer**

1. Implementá una `Sala` con tres operaciones: `reservar(butaca, cliente)`, `confirmar(butaca, cliente)` y `liberar_vencidas()`. Una reserva vence si no se confirma en un tiempo dado.
2. Simulá 500 compradores en threads. Cada compra reserva, cobra (un `sleep` de 50 ms que a veces falla) y confirma o libera.
3. Implementá tres versiones de la protección: un lock para toda la sala, un lock por sector y un lock por butaca. Medí cuántas compras por segundo logra cada una, con el cobro dentro y fuera del lock.
4. Agregá compras en grupo (varias butacas a la vez). Primero tomando los locks en el orden en que se eligieron las butacas, hasta reproducir un deadlock, y después con un orden global.

**Qué tenés que poder explicar**

- Qué invariante protege cada lock de tu solución, y qué intercalado concreto lo rompería si lo sacaras.
- Por qué tu versión final no puede llegar a deadlock, con un argumento y no con "lo probé".
- Qué ganaste y qué complicaste al achicar la granularidad del lock.

**Pistas:** `std::sync::{Mutex, RwLock}`, `std::time::Instant`.
