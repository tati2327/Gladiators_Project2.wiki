-------------------------
# Conexion por JSON: 
Se tuvieron problemas con la conexion en el cliente porque a la hora de la lectura de los datos no se estaban obteniendo de la mejor manera y se tenian que distribuir por cada iteracion, ademas que se tenia que pedir una nueva iteracion cada vez que muriera el gladiador.

# Interfaz / Cliente:
A la hora de correr ambos en QT generaba un problema porque habia que separarlos por hilos, de manera que se tuvo que hacer y probar las conexiones ademas que se debian de tener variables globales para poder pasarlas de un hilo a otro.

# Evoluvion:
La evolucion no se daba por cromosomas sino por genes de manera que no se hacia binario, por lo cual se tuvo que modificar el algoritmo para cumplir las necesidades

# Pathfinding:
No se estaba tomando en cuenta poner las torres en la salida

