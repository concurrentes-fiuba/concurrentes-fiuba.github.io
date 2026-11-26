# Práctica conceptual: Entrada Crítica

Esta práctica complementa a la práctica de código. No hace falta programar: los ejercicios se resuelven en papel, con diagramas, o con pequeñas actividades tipo juego en clase. El objetivo es afianzar **las ideas** detrás de cada modelo de concurrencia y, sobre todo, entender **para qué se usan**: qué problema real resuelven y qué pasa si no se usan.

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

| Clase | Qué le pasa a Entrada Crítica |
| ----- | ------------------ |
| [1. Introducción](./01-introduccion.md) | Se vende la misma butaca dos veces |
| [2. Fork-Join](./02-fork-join.md) | Hay que generar 40.000 entradas y los reportes de venta |
| [3. Corrección y locks](./03-locks.md) | Arreglar la sobreventa sin que el sistema se vuelva lentísimo |
| [4. Sincronización](./04-sincronizacion.md) | Cola virtual, límites de la pasarela de pago, emisión de entradas |
| [5. Redes de Petri](./05-petri.md) | Verificar el flujo de compra antes de construirlo |
| [6. Pasaje de mensajes y actores](./06-mensajes-actores.md) | Rediseño: cada show es un actor dueño de sus butacas |
| [7. Sockets y async](./07-sockets-async.md) | 300.000 personas conectadas por la red esperando que abra la venta |
| [8. Exclusión mutua distribuida](./08-exclusion-distribuida.md) | Varias réplicas y tareas que deben correr una sola vez |
| [9. Elección de líder](./09-lider.md) | Réplicas de la base: un solo escritor, resiliencia ante caídas |
| [10. Transacciones](./10-transacciones.md) | Butaca + pago + entrada: todo o nada |
| [11. Ambientes distribuidos](./11-ambientes.md) | Avisar a 200 nodos del país que un sector se agotó |

## Cómo leer los ejercicios

- 📝 **Papel**: se resuelve escribiendo, dibujando un diagrama o completando una tabla.
- 🧩 **Actividad / puzzle**: se juega en clase (con fichas, tarjetas o roles) o con una pequeña herramienta visual.
- 💬 **Para discutir**: preguntas abiertas, sin una única respuesta correcta. Lo importante es justificar la decisión.

Muchos ejercicios proponen que **vos seas el scheduler**: elegís qué proceso avanza en cada paso y tu objetivo es romper el sistema. Si encontrás aunque sea un intercalado que lo rompe, el sistema es incorrecto.
