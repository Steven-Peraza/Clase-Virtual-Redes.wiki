Cada uno de los Protocolos estudiados en éste wiki utiliza su propio algoritmo o variación de algoritmo, por lo que a continuación se explicará cada uno de ellos.

* ## Algoritmo OSPF

OSPF usa un algoritmo de trayectoria más corta primero para construir y calcular la trayectoria más corta a todos los destinos conocidos. La trayectoria más corta se calcula con el uso del algoritmo Dijkstra, siguiendo la ruta de menor costo. Este costo se calcula sobre la base del ancho de banda; es decir, a mayor ancho de banda, menor será el costo. (CITAR CISCO)

Esto indica que los routers son nodos de un grafo, donde cada nodo se comunica con sus vecinos enviando su Estado, por eso se le llama del tipo de Estado de Enlaces, de éste modo, todos los routers intercambian Estados de Enlace guardando una copia en sus respectivas bases de datos y luego propagando la actualización hacia otros vecinos. (CITAR CISCO)

Una vez que todos los routers/nodos enviaron su Estado y cada router/nodo tiene su base de datos de rutas llena, el router utiliza el algoritmo Dijkstra para calcular la trayectoria más corta donde los destinos, el costo asociado y el salto siguiente para alcanzar dichos destinos forman la Tabla de Enrutamiento. (CITAR CISCO)

Ante cualquier cambio que ocurra, se comunica a través de Estados de Enlace, y el algoritmo Dijkstra se recalcula nuevamente. (CITAR CISCO)

# PONER IMAGEN!!!


* ## Algoritmo IGRP