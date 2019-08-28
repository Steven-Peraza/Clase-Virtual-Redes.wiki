# IGRP - Carga

![](https://github.com/Steven-Peraza/Clase-Virtual-Redes/blob/master/grafo.gif?raw=true)

En este ejemplo se quiere llegar del enrutador E al enrutatador A, y para eso se sacan todos los caminos disponibles que en este caso existen tres formas de llegar a la Red X, que son:

* EBA con una métrica de 30
* ECA con una métrica de 20
* EDA con una métrica de 45

El enrutador E elige la ruta ECA con una métrica de 20 porque 20 es mejor que 30 y 45. 

Esto seria un ejemplo básico de carga con el protocolo IGRP.

# OSPF - Dijkstra

En el caso del algoritmo OSPF, se aplica el algoritmo Dijkstra para elegir la ruta que vaya generando un menor costo entre los nodos vecinos.
Para realizar dicho cálculo, se toma el costo que hay entre cada enlace. Dicho costo es calculado mediante la fórmula 100.000.000/Bw, donde esos 100.000.000 representan el ancho de banda de referencia y Bw el ancho de banda.

![](https://github.com/Steven-Peraza/Clase-Virtual-Redes/blob/master/topolOSPF.png?raw=true)

En la imagen anterior se puede apreciar como desde el Router