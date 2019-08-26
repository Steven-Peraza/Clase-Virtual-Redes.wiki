# IGRP

* IGRP envía actualizaciones de enrutamiento a intervalos de 90 segundos, publicando las redes en un sistema autónomo en particular.
* La ruta elegida será la de menor métrica compuesta, en esta intervienen 5 factores que son:
  * Ancho de banda
  * Retraso
  * Carga
  * Confiabilidad
  * Unidad máxima de transferencia (MTU)

* Utiliza por defecto dos métricas las cuales son: ancho de banda y retardo. IGRP puede utilizar una combinación de variables para determinar una métrica compuesta, lo cual permitirá obtener la mejor ruta.
* La distancia administrativa (La medida usada por los router Cisco para seleccionar la mejor ruta) es de 100
* La consideración principal para encontrar la mejor ruta es la velocidad.
