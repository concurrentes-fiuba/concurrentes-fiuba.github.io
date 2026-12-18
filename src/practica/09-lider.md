# 9. Elección de líder: un solo escritor

> **Qué pasa en Entrada Crítica:** la base de datos de butacas se replica en varias máquinas para que, si una se cae, la venta siga. Pero si todas las réplicas aceptan ventas, dos de ellas pueden vender la misma butaca. La solución: **una sola réplica, el líder, acepta escrituras**; las demás copian sus cambios y atienden lecturas. Si el líder se cae, las demás eligen uno nuevo.

Esta es una forma de **resiliencia**: el sistema sigue funcionando aunque se caiga una máquina.

> 🖱️ **Experiencia interactiva: [Un solo escritor](../interactivos/09-lider.html).** Elegí líderes con Bully y anillo, partí la red para provocar un split-brain y resolvelo exigiendo mayoría.
>
> - **9.2:** pestaña «¿Quién manda ahora?».
> - **9.3 a y b:** pestaña «Partí la red».
> - **9.3 c y d:** pestaña «¿Cuántas réplicas?».

## Ejercicios

**9.1 📝 ¿Por qué un solo escritor?**

a. Mostrá con un ejemplo qué pasa si dos réplicas aceptan escrituras y venden la misma butaca a la vez.

b. Las réplicas seguidoras pueden estar unos segundos atrasadas respecto del líder. Para cada lectura, decidí si se puede leer de cualquier réplica o si debe leerse del líder:

- El mapa de la sala con las butacas libres.
- La pantalla "tu compra fue confirmada".
- Verificar si una persona ya compró 4 entradas.
- El listado histórico de shows.

**9.2 📝 Simulá Bully.** Hay 5 nodos con IDs 1 a 5. El líder es el 5.

a. El 5 se cae y el 2 lo detecta. Escribí todos los mensajes que se envían hasta que hay nuevo líder. ¿Quién gana?

b. ¿Cuántos mensajes se enviaron? ¿Cuál es el peor caso, y quién tiene que detectar la caída para que ocurra?

c. El 5 vuelve a levantarse. ¿Qué pasa?

d. Repetí (a) con el algoritmo de anillo y compará la cantidad de mensajes.

**9.3 📝 Split-brain.** Hay 5 réplicas y el líder es la 2. Un corte de red las separa en dos grupos: {1, 2} y {3, 4, 5}. Ambos grupos siguen recibiendo compras.

a. Con Bully, ¿qué hace cada grupo? ¿Cuántos líderes hay? ¿Qué pasa con las butacas cuando vuelve la red?

b. Ahora, para ser líder hay que tener los votos de la **mayoría** (3 de 5). ¿Qué hace cada grupo? ¿Qué pierde Entrada Crítica con esta regla y qué gana?

c. Completá la tabla:

| Réplicas | Votos necesarios | Caídas que tolera |
| -------- | ---------------- | ----------------- |
| 3 | | |
| 4 | | |
| 5 | | |
| 7 | | |

d. ¿Por qué casi nunca se usan 4 réplicas?

**9.4 📝 ¿Cuándo declarar muerto al líder?** El líder envía un *heartbeat* cada segundo. Las seguidoras inician una elección si no reciben un heartbeat durante un tiempo T. Cada tanto, el líder se congela 3 segundos por el garbage collector. Durante el pico, cada segundo sin líder son 500 ventas que no se pueden hacer.

a. ¿Qué pasa con T = 2 s? ¿Y con T = 30 s?

b. ¿Qué valor elegirías para Entrada Crítica durante la venta del recital? ¿Y para un sistema que vende 10 entradas por día?

**9.5 📝 La venta que desapareció.** El líder confirma la venta al cliente y **después** la copia a las réplicas. Justo entre ambos pasos, se cae.

a. ¿Qué pasa con esa venta cuando se elige un nuevo líder? ¿Y con el cobro?

b. Si el líder espera a que la mayoría tenga la copia antes de confirmar, ¿qué se gana y qué se pierde?

## 🧩 Puzzle: ¿quién gana?

Se muestra un guión de caídas, recuperaciones y cortes de red, paso a paso. Antes de cada paso, los estudiantes escriben quién creen que es el líder y si el sistema puede aceptar ventas. Gana quien acierta más.

## 💻 Ejercicio de programación: un solo escritor

La base de butacas se replica en varios procesos. Solo el líder acepta ventas; las demás réplicas copian sus cambios.

**Qué hay que hacer**

1. Levantá 5 procesos réplica que se comuniquen por la red. El líder envía un *heartbeat* periódico a las demás.
2. Implementá la elección de líder con **Bully** o con **anillo**. Cuando una réplica deja de recibir el heartbeat, inicia una elección.
3. Las réplicas que no son líder rechazan las ventas e indican quién es el líder. Un cliente de prueba envía compras y sigue esas redirecciones.
4. Matá al líder en plena venta y medí cuánto tiempo el sistema no pudo aceptar ventas.
5. **Opcional:** exigí la mayoría de las réplicas para ser líder, y probá qué pasa al aislar dos réplicas del resto.

**Qué tenés que poder explicar**

- Cómo detecta tu implementación que el líder se cayó, y cómo elegiste el timeout.
- Si puede haber dos líderes al mismo tiempo, con el escenario o un argumento de por qué no.
- Qué pasa con una venta que el líder confirmó justo antes de caerse.

**Pistas:** `std::net::UdpSocket` o `tokio`, `serde`.
