### > "Cada generación de Gladiadores selecciona los individuos con las mejores características. Se debe
implementar un algoritmo genético sobre las dos poblaciones. La forma de calcular el mejor gladiador queda a
criterio de cada grupo."<br> **Proyecto II – Gladiators GBP 
Genetic, Pathfinding**

# Algortimo Genético
Para implementar el algoritmo genético se siguieron los siguientes pasos:
* Crear una población inicial.
* Calcular el fitness para cada uno de los gladiadores.
* Ordenar la población de gladiadores de menor a mayor en base al fitness.
* Realizar el cruce genético entre los mejores gladiadores de la generación.
* Realizar la mutación y la inversión.
* Reordenar la lista de gladiadores en base al fitness.
* Aumentarle la edad a cada gladiador despues de cada iteración.

###  Población inicial
Para la población inicial se realizaron 3 posibles tipos de gladiadores, los de tipo A, B y C, donde los A son los mejores, los B los intermedios y los C los de una resistencia más baja, no obstante al inicio todos van a tener una resistencia muy baja ya que de otra manera siempre lograrían cruzar el laberinto al primer intento.

Para el calculo de la resistencia se tomaron en cuenta ciertos atributos los cuales contribuyen en diferente medida,la edad un 10%, condición física un 26%, fuerza de tronco superior e inferior 27% y la inteligencia emocional un 10% este se calcula en base a otros 2 atributos los cuales son furia y autocontrol. 