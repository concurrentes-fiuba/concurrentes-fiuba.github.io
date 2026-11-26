# 1. Introducción: la butaca vendida dos veces

> **Qué pasó en Entrada Crítica:** el día de la preventa, dos personas recibieron una entrada para la misma butaca (Platea A, fila 3, butaca 12). A las dos se les cobró.

La primera versión de Entrada Crítica atiende cada compra en un thread distinto, con este código:

```
comprar(cliente, butaca):
  1. estado = leer(butaca)
  2. si estado == LIBRE:
  3.     cobrar(cliente)
  4.     escribir(butaca, VENDIDA, cliente)
```

Cada línea se considera una instrucción atómica.

## Ejercicios

**1.1 📝 Encontrá la sobreventa.** Ana y Beto compran la misma butaca al mismo tiempo.

a. Escribí un intercalado de las instrucciones de ambos que termine con los dos cobrados.

b. Escribí un intercalado donde todo salga bien.

c. ¿Cuántos intercalados posibles hay en total si los dos ejecutan las 4 líneas?

d. Enunciá la condición general: ¿qué tiene que pasar para que haya sobreventa? (Pista: no hace falta enumerar los intercalados uno por uno).

e. ¿Quién es el dueño final de la butaca en tu intercalado de (a)? ¿Qué le dirías al otro cliente?

**1.2 📝 El contador que miente.** Entrada Crítica lleva la cuenta de entradas vendidas con `vendidas = vendidas + 1`, que en realidad son tres instrucciones: `load`, `add`, `store`. Tres boleterías venden 100 entradas cada una.

a. ¿Cuál es el valor máximo que puede quedar en `vendidas`? ¿Y el mínimo? Mostrá el intercalado que lleva al mínimo.

b. Con ese número, Entrada Crítica le liquida el dinero a la banda y declara impuestos. ¿Qué consecuencias tiene que el contador quede por debajo de lo real?

**1.3 📝 ¿Para qué quiere concurrencia Entrada Crítica?** Para cada necesidad, indicá cuál es la motivación principal (que el sistema **responda** mientras hace otra cosa, atender **mucha gente a la vez**, o **terminar antes** usando más procesadores) y qué recurso se comparte, si hay alguno.

| Necesidad | Motivación | Recurso compartido |
| --------- | ---------- | ------------------ |
| La página sigue respondiendo mientras se procesa el pago | | |
| Atender a 300.000 personas a las 10:00 | | |
| Generar los 40.000 PDF de las entradas con su QR | | |
| Mandar mails de confirmación | | |
| Mostrar el mapa de la sala actualizado | | |

## 🧩 Actividad: el scheduler malicioso

Dos estudiantes son Ana y Beto. Cada uno tiene 4 tarjetas con sus instrucciones. Un tercer estudiante es el **scheduler**: en cada turno elige quién ejecuta su próxima tarjeta. El pizarrón es la memoria compartida (el estado de la butaca).

- Ronda 1: el scheduler gana si logra la sobreventa.
- Ronda 2: el scheduler gana si logra que **todo salga bien**.
- Para discutir: ¿cuál de las dos rondas representa lo que hace el sistema operativo? ¿Podemos confiar en que "casi nunca" pase lo de la ronda 1?
