
### Historia de Usuario 1 || _Interfaz_  (1 hora)

***

> * Como desarrollador se quiere imprimir una matriz de 10x10 de juego para que el que el juegue pueda visualizar el movimiento del gladiador. 


### Historia de Usuario 2 || _Interfaz_ (2.5 horas)

***

> * Como desarrollador al iniciar el juego se quiere ver una pantalla de inicio, pantalla de juego, fin de juego y datos de poblaciones para que el que juegue tenga un conocimiento de cuando empieza a jugar y cómo progresa el juego. 


### Historia de Usuario 3 || _Interfaz_ (1 hora)

***

> * Como desarrollador se quiere que por ronda se coloquen obstáculos al azar en distintas posiciones de la matriz para que el juego tenga dificultad y el gladiador no pueda completar el laberinto. 


### Historia de Usuario 4 || _Interfaz_ (3 horas)

***

> * Como desarrollador se quiere que al gladiador al ser entregada una lista de coordenadas se mueva por el mapa

 ### Historia de Usuario 5 || _Lógica_ (2 horas)

***

> * Crear clase torres y clase flechas para poner obstáculos en el laberinto

### Historia de Usuario 6 || _Lógica_ (4.5 horas)

***

> * Como desarrollador se quiere ver en funcionamiento el algoritmo A* para incorporarlo en la lógica del juego


###  Historia de Usuario 7 || _Lógica_ (6 horas)


***

> * Como desarrollador se quiere crear un algoritmo genético para crear una población de gladiadores


### Historia de Usuario 8 || _Lógica_ (3 horas)


***

> * Como desarrollador se quiere crear una clase gladiador para manejar todas sus características 


### Historia de Usuario 9 || _Lógica_ (2 horas)


***

> * Como desarrollador se quiere correr el algoritmo A* y que este me retorne una lista de coordenadas para que el gladiador sepa a dónde dirigirse 


### Historia de Usuario 10 || _Lógica_ (1.5 horas)


***

> * Como desarrollador se quiere  llevar un contador de la cantidad de iteraciones corridas para saber cuando aplicar movimiento a las torres o agregar más


### Historia de Usuario 11 || _Lógica_ (1 hora)


***

> * Como desarrollador se quiere saber si el gladiador logró o no logró salir del laberinto para terminar el juego o enviar a otro gladiador


### Historia de Usuario 12 || _Servidor-Cliente_ (1 hora)


***

> * Como desarrollador se quiere poner enviar datos entre el servidor y el cliente para poner tener la lógica e imprimirla en la pantalla


### Historia de Usuario 13 || _Interfaz_ (1.5 horas)


***

> * Como desarrollador se quiere que las torres se agreguen cada  iteración para aumentar la dificultad del juego


### Historia de Usuario 14 || _Interfaz_ (4 horas)


***

> * Como desarrollador se quiere ver animación en los ataques de las torres para que el que juegue sepa de donde está siendo atacado

### Historia de Usuario 15 || _Interfaz_ (1 hora)


***

> * Como desarrollador se quiere ver los datos del gladiador que está en juego para saber su resistencia y su evolución 


### Historia de Usuario 16 || _Interfaz_ (1 hora)


***

> * Como desarrollador se quiere ver un cronómetro del tiempo del gladiador en el laberinto para saber el tiempo que le tomó recorrer el laberinto

### Historia de Usuario 17 || _Lógica_ (2 horas)


***

> * Como desarrollador quiero escoger el gladiador más fuerte de una población para enviarlo al laberinto 


### Historia de Usuario 18 || _Lógica_ (2 horas)


***

> * Como desarrollador se quiere que las torretas bajen la resistencia del gladiador para eliminarlo


### Historia de Usuario 19 || _Lógica_ (2 horas)


***

> * Como desarrollador se quiere que cada iteración se corra una después de otra para intentar que un gladiador complete el laberinto 

### Historia de Usuario 20 || _Lógica_ (2 horas)


***

> * Como desarrollador quiero que después de cada iteración los gladiadores tengan una evolución y mejoren para que pueden salir del laberinto o lleguen más lejos

### Historia de Usuario 21 || _Servidor-Cliente_ (3 horas)


***

> * Como desarrollador se quiere recibir toda la información del gladiador y sus estadísticas para imprimirlas en pantalla y ver la progresión de los gladiadores 

### Historia de Usuario 22 || _Interfaz_ (3 horas)


***

> * Como desarrollador se quiere ver el gráfico de la evolución de los gladiadores al finalizar el juego para imprimirlo en pantalla y el que juegue pueda verlo en pantalla 

### Historia de Usuario 23 || Lógica (2 horas)


***

> * Como desarrollador se quiere mover las torres una posición por cada movimiento del gladiador cada 3 iteraciones 

### Historia de Usuario 24 || _Lógica_ (3 horas)


***

> * Como desarrollador se quiere manejar los datos de los gladiadores para representarlos en un gráfico 


### Historia de Usuario 25 || _Lógica_ (2 horas)


***

> * Como desarrollador se quiere finalizar el juego para completar el juego y mostrar el gráfico de evolución 


***

***


### Tareas por Historia de Usuario
 * Historia de Usuario 1:
> 1. Crear una matriz 10x10
> 2. Imprimir la matriz en pantalla
* Historia de Usuario 2:
> 1. Crear diferentes ventanas donde estén menú principal, juego, datos y gráfica después de finalizado el juego. 
> 2. Poder pasar de una a otra ventana por medio de botones o de ciertas acciones (que se haya terminado el juego)
* Historia de Usuario 3:
> 1. Colocar aleatoriamente 3 torres de cualquier tipo en la matriz de 10x10
* Historia de Usuario 4:
> 1. Hacer una función que reciba una lista de coordenadas 
> 2. Hacer que el gladiador se mueva según las coordenadas que está recibiendo de dicha lista
> 3. Mostrar gráficamente el movimiento del gladiador
* Historia de Usuario 5:
> 1. Hacer clase torre
> 2. Hacer clase flechas
* Historia de Usuario 6:
> 1. Implementar el algoritmo A*
> 2. Hacer pruebas que determine que el algoritmo funciona correctamente
* Historia de Usuario 7:
> 1. Crear un algoritmo genético 
> 2. Crear una población base
* Historia de Usuario 8:
> 1. Crear la clase gladiador 
> 2. Asignar todas las variables importantes al gladiador
> 3. Asignar una resistencia según diferentes características 
> 4. Unir el algoritmo genético con la clase gladiador
* Historia de Usuario 9:
> 1. Aplicar el algoritmo funcional A* a la matriz de 10x10
> 2. Que el algoritmo retorne una lista de coordenadas x, y para enviarlas al gladiador y este se mueva
* Historia de Usuario 10:
> 1. Hacer diferentes iteraciones metiendo gladiadores al laberinto 
> 2. Cada vez que un gladiador entre es una iteración 
> 3. Llevar un contador de estas iteraciones
* Historia de Usuario 11:
> 1. Hacer que el gladiador llegue al final del laberinto
> 2. Enviar un booleano de si llegó o no para llevar un seguimiento del gladiador
* Historia de Usuario 12:
> 1. Hacer un servidor 
> 2. Hacer un cliente 
> 3. Comunicarlos y enviar mensajes entre ellos
* Historia de Usuario 13:
> 1. Cada iteración agregar aleatoriamente tres torretas
> 2. Correr el algoritmo A*, sí no tiene solución reacomodar las torretas
* Historia de Usuario 14:
> 1. Hacer que las torres ataquen a los gladiadores 
> 2. Animar la flecha de una torre hacia un gladiador
* Historia de Usuario 15:
> 1. Imprimir en pantalla la generación del gladiador  y sus características 
* Historia de Usuario 16:
> 1. Poner un cronómetro desde que el gladiador entra al laberinto hasta que sale o muere
* Historia de Usuario 17:
> 1. Seleccionar el gladiador más fuerte de una población basándose en sus características y enviarlo al laberinto
* Historia de Usuario 18:
> 1. Bajar la resistencia del gladiador sí es golpeado por una torre
> 2. Identificar qué el gladiador está a pasando cerca de una torre y atacarlo.
* Historia de Usuario 19:
> 1. Después de que un gladiador terminó, enviarlo de vuelta
> 2. Traer otro gladiador mejor calificado después de la mutación 
* Historia de Usuario 20:
> 1. Aplicar el algoritmo genético a la población después de cada iteración 
> 2. Eliminar los más débiles 
* Historia de Usuario 21:
> 1. Enviar información de cada gladiador al cliente para que lo imprima
> 2. Enviar información al cliente del gladiador que entra al laberinto 
> 3. Enviar información al cliente de las funciones que tiene que correr 
* Historia de Usuario 22:
> 1. Cuando el juego termine presentar un gráfico de la mejora de los gladiadores a través del tiempo
> 2. Abrir una pantalla nueva para imprimir la información y el gráfico 
* Historia de Usuario 23:
> 1. Cada 3 iteraciones si un jugador se mueve mover una posición todas las torres
> 2. Correr el A* y si no hay solución reacomodarlas
* Historia de Usuario 24:
> 1. Tener toda la información de todos los gladiadores que han pasado al laberinto (puede ser un txt) 
* Historia de Usuario 25:
> 1. Finalizar el juego
> 2. Condición de parada para cerrar venta
> 3. Desplegar el gráfico de progreso
> > 
***
