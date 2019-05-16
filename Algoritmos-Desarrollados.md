> "Cada generación de Gladiadores selecciona los individuos con las mejores características. Se debe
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
Para la población inicial se realizaron 3 posibles tipos de gladiadores, los de tipo A, B y C, donde hay un 10% de posibilidades de que sea A, estos son los mejores, los B son intermedios con un 30% y los C los de una resistencia más baja con un 60% de probabilidades de ser seleccionados, no obstante al inicio todos van a tener una resistencia muy baja ya que de otra manera siempre lograrían cruzar el laberinto al primer intento.

Para el calculo de la resistencia se tomaron en cuenta ciertos atributos los cuales contribuyen en diferente medida,la edad un 10%, condición física un 26%, fuerza de tronco superior e inferior 27% y la inteligencia emocional un 10% este se calcula en base a otros 2 atributos los cuales son furia y autocontrol.

La probabilidad de supervivencia en la siguiente generación la calculamos con la resistencia pero tomando en cuenta que va a tener un año más y luego se divide entre 270, que es el valor en resistencia que generalmente necesita el gladiador para poder superar el laberinto y finalmente se multiplica por 100 para obtener la probabilidad como un porcentaje.

La generaciones esperadas se calculan en base al indice que posea ese gladiador en la lista y luego se divide entre 6 que es la cantidad de nuevos gladiadores por iteración.

El fitness se calcula como la sumatoria de la resistencia, las generaciones esperadas y la probabilidad de supervivencia en la siguiente generación.
![](https://github.com/tati2327/Gladiators_Project2/blob/08d59e8f17681cae9765be2768c5666d6052ff3c/Captura%20de%20pantalla%20de%202019-05-15%2023-32-57.png)

### Cruce genético

Para el cruce es necesario utilizar una string de 40 ceros como base, el cual utilizaremos al momento de pasar el valor de cada atributo a "binario" donde la función convertToString va poner una cantidad de 1's equivalente al integer que tiene el gen. Otro aspecto a tomar en cuenta es que se utilizarán mascaras de cruce.

Ya teniendo conocimiento de lo anterior, el cruce consiste en tomar 2 de los mejores gladiadores y cruzar sus genes entre si, sin embargo es importante que para cruzar los genes se debe realizar de forma binaria para poder interpretarlo como cromosomas y que el cruce en realidad sea de la forma más minuciosa. La decisión de cual gen tomar de cada padre se realiza con las mascaras de cruce.

![](https://github.com/tati2327/Gladiators_Project2/blob/master/Imagenes/Captura%20de%20pantalla%20de%202019-05-16%2000-05-39.png)

![](https://github.com/tati2327/Gladiators_Project2/blob/b24933d19a604f9c63f354a865bea727584a6c2d/Imagenes/Captura%20de%20pantalla%20de%202019-05-16%2000-00-33.png)

### Mutación e inversión
Estas partes tan importantes del algoritmo genético se realizan con el fin de brindar una mayor varianza al material genético que posee la generación.

Para la mutación se utiliza el mismo concepto de pasar el valor del gen a "binario". Aquí lo que se hace es tomar un bit de forma aleatoria de la cadena de cromosomas y se invierte.

# Pathfinding A*
***
En los juegos, a menudo queremos encontrar caminos de un lugar a otro. No solo estamos tratando de encontrar la distancia más corta, también queremos tener en cuenta el tiempo de viaje. Desde un punto inicial hasta un punto final.

Para encontrar este camino, podemos usar un algoritmo de búsqueda de gráficos , que funciona cuando el mapa se representa como un gráfico. A * es una opción popular para la búsqueda de gráficos.

Lo primero que debe hacer al estudiar un algoritmo es comprender los datos . ¿Cuál es la entrada? ¿Cuál es la salida?

A * es una modificación del algoritmo de Dijkstra que está optimizado para un solo destino. El algoritmo de Dijkstra puede encontrar rutas a todas las ubicaciones; A * encuentra rutas a una ubicación, o la más cercana de varias ubicaciones. Prioriza los caminos que parecen estar más cerca de un objetivo.

![DIjkstra](https://github.com/tati2327/Gladiators_Project2/blob/master/Imagenes/Captura%20de%20pantalla%20de%202019-05-15%2023-53-30.png)

Despues de tener todas estas consideraciones en cuenta, podemos comenzar a desarrollar el algoritmo. Este algoritmo tiene una openSet y una closeSet, en la openSet se van agregando los vecinos del campo que se esta evaluando en el momento, mientras que en la closeSet solo van los campos a los cuales ya se les evaluó todos los vecinos. 

![vecinos](https://github.com/tati2327/Gladiators_Project2/blob/master/Imagenes/Captura%20de%20pantalla%20de%202019-05-15%2023-58-55.png)

Para evaluar cada campo A * necesita determinar cuál de sus caminos se extenderá. Lo hace basándose en el costo de la ruta y una estimación del costo requerido para extender la ruta hasta la meta. Específicamente, A * selecciona la ruta de menor **F**.
>         F(n) = G(n) + H(n)

Donde n es el siguiente nodo en la ruta, G(n) es el costo de la ruta desde el nodo de inicio hasta n, y H(n) es una función heurística que estima el costo de la ruta más barata desde n hasta la meta.

También cada campo posee un padre, y cuando se evalúan los campos se van colocando los respectivos padres, de modo que a la hora de obtener la ruta simplemente se busca el padre del ultimo nodo, y el padre de ese nodo... hasta llegar al principio.   

Para la inversión lo que se hace es tomar una subcadena aleatoria de la cadena principal del gen y aplicarle el complemento, en este caso se está utilizando el complemento tipo a1.



