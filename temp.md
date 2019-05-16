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
