# 2. Fork-Join: generar 40.000 entradas

> **Qué pasa en Entrada Crítica:** terminó la venta. Ahora hay que generar el PDF con QR de cada entrada, calcular la recaudación por sector y buscar posibles revendedores. Todo eso es mucho cómputo, pero con datos que ya no cambian.

## Ejercicios

**2.1 📝 ¿Vale la pena comprar más núcleos?** Generar cada PDF lleva 50 ms de CPU. Al final hay que armar un único archivo comprimido con todas las entradas, paso que es secuencial y tarda 100 s.

a. ¿Cuánto tarda todo el proceso con 1 núcleo?

b. ¿Cuánto tarda con 8 núcleos? ¿Y con 32? ¿Y con infinitos núcleos? Calculá el speedup en cada caso.

c. Una máquina de 32 núcleos cuesta 4 veces lo que una de 8. ¿Conviene? ¿Qué parte del proceso convendría mejorar primero?

**2.2 📝 ¿Se puede partir?** Para cada tarea, decidí si se puede resolver con fork-join. Si se puede, indicá **cómo partirías** el trabajo y **cómo se combinan** los resultados. Si no se puede, explicá qué lo impide.

a. Recaudación total por sector.

b. Generar los PDF de las entradas.

c. Detectar compradores que superaron el límite de 4 entradas sumando compras en varios sectores. (Ojo: ¿partir por sector sirve?)

d. Asignar butacas contiguas a grupos de amigos, en orden de llegada.

e. Un mapa de calor del estadio que muestra qué zonas se vendieron más rápido, suavizado con un *blur*: el valor de cada butaca es el promedio con sus vecinas.

**2.3 📝 El árbol de tareas.** La recaudación se calcula partiendo recursivamente el listado de ventas en mitades hasta tener 16 bloques. Procesar un bloque (hoja) lleva 1 s y combinar dos resultados lleva 0,1 s.

a. Dibujá el árbol de tareas.

b. Calculá el **trabajo** (tiempo total si hay un solo procesador) y el **span** (camino más largo de la raíz a una hoja).

c. ¿Cuál es el speedup máximo posible, aunque haya infinitos procesadores?

d. Si se cortara la recursión en 4 bloques en vez de 16, ¿qué cambia? ¿Y en 1.000.000 de bloques, si cada `fork` tiene un costo fijo?

## 🧩 Puzzle: repartir el estadio

Hay 4 workers y hay que generar las entradas de los 4 sectores (Campo 20.000, Platea A 8.000, Platea B 8.000, Palco 4.000).

1. Asigná un sector a cada worker y dibujá el diagrama de Gantt. ¿Cuánto tiempo quedan ociosos los workers?
2. Repartí de nuevo, ahora pudiendo dividir sectores en bloques de 2.000 butacas. ¿Mejora?
3. **Work stealing en el aula:** cada estudiante es un worker con un mazo de cartas-tarea. Cuando se queda sin cartas, puede robarle la mitad del mazo a otro. Comparar el tiempo total con un reparto fijo.

💬 ¿Por qué generar las entradas en paralelo no tiene el problema de la butaca vendida dos veces de la clase 1? ¿Qué condición tienen que cumplir las tareas para que fork-join sea correcto sin agregar nada? En la clase 3 vamos a ver qué hacer cuando esa condición no se cumple.
