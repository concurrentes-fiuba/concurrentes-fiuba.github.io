# 11. Ambientes distribuidos: avisar a todo el país

> **Qué pasa en Entrada Crítica:** para que el mapa de la sala cargue rápido en todo el país, Entrada Crítica tiene **200 nodos de borde** en distintas ciudades, conectados entre sí por unos **600 enlaces**. Cuando un sector se agota, hay que avisarles a todos para que dejen de mostrarlo como disponible. Cada nodo solo conoce a sus vecinos.

> 🖱️ **Experiencia interactiva: [Avisar a todos](../interactivos/11-ambientes.html).** Propagá un aviso a todo el país con flooding, árbol o gossip, contá mensajes y rondas, y tirá nodos.
>
> - **11.1:** modos «Flooding» y «Árbol generador».
> - **11.3:** modo «Gossip».

## Ejercicios

**11.1 📝 Flooding contra árbol.**

a. Con *flooding*, el nodo que se entera reenvía el aviso a todos sus vecinos, salvo a quien se lo mandó, y los demás hacen lo mismo la primera vez que lo reciben. ¿Cuántos mensajes se envían en total con 200 nodos y 600 enlaces? Deducí una fórmula general en función de la cantidad de nodos y de enlaces.

b. Si ya existe un árbol generador, ¿cuántos mensajes hacen falta?

c. Un nodo intermedio del árbol se cae. ¿Qué pasa con cada estrategia? ¿Qué se paga a cambio de la robustez?

**11.2 📝 Las reglas de cada nodo.** Cada nodo tiene un estado (`INICIADOR`, `OCIOSO`, `HECHO`) y reacciona a eventos (recibir un mensaje, o el impulso espontáneo del iniciador).

a. Escribí las reglas de *flooding* con el formato `estado × evento → acción, nuevo estado`.

b. Dibujá un grafo de 8 nodos y ejecutá las reglas a mano, paso a paso. Contá mensajes y unidades de tiempo.

c. Modificá las reglas para que, además de avisar, cada nodo recuerde a quién le llegó primero el aviso. ¿Qué estructura queda armada al final? ¿Para qué le serviría a Entrada Crítica en el próximo aviso?

**11.3 📝 Gossip.** Otra estrategia: en cada ronda, cada nodo que ya sabe la noticia se la cuenta a **un** nodo elegido al azar.

a. Simulalo con un dado y 12 nodos. ¿Cuántas rondas hicieron falta?

b. ¿Cómo crece la cantidad de nodos informados en las primeras rondas? Estimá cuántas rondas harían falta para 200 nodos.

c. ¿Por qué esta estrategia es popular en sistemas grandes, aunque no garantice que la noticia llegue a todos?

**11.4 💬 ¿Qué tan grave es que un nodo se entere tarde?** Para cada aviso, decidí qué estrategia usarías y qué tan rápido tiene que llegar:

- "El Campo está agotado."
- "Se suspendió el show."
- "Se cambió el logo de la banda."

## 🧩 Puzzle: avisar con pocos mensajes

Se da un grafo con un nodo iniciador. El objetivo es diseñar las reglas para que el aviso llegue a todos los nodos con la menor cantidad de mensajes. Se compara el resultado de cada grupo y se discute qué información extra tendría que tener cada nodo para hacerlo mejor.

## 💻 Ejercicio de programación: avisar a todos

Este ejercicio es opcional.

**Qué hay que hacer**

1. Simulá una red de nodos de borde: cada nodo es un thread (o una tarea) que solo puede enviar mensajes a sus vecinos por canales.
2. Implementá las reglas de cada nodo para *flooding*, para construir un árbol generador y para *gossip*.
3. Medí mensajes y rondas en grafos de distintos tamaños, y repetí las mediciones tirando nodos al azar.

**Qué tenés que poder explicar**

- Cómo sabe cada nodo que ya terminó, si solo conoce a sus vecinos.
- Por qué los números que mediste coinciden, o no, con las fórmulas que dedujiste en papel.

---

## Cierre integrador: la arquitectura de Entrada Crítica

📝 Dibujá la arquitectura final de Entrada Crítica con todos los componentes que aparecieron en la práctica. Para cada uno, indicá:

- qué problema resuelve,
- qué modelo o algoritmo de la materia usa,
- qué pasaría si se lo saca.

💬 Si Entrada Crítica vendiera entradas para un teatro de 200 butacas con 50 personas interesadas, ¿cuánto de todo esto haría falta? ¿Qué decisiones dependen del tamaño del problema?
