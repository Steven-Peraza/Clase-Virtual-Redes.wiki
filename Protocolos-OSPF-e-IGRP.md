Como se observó en el Home de nuestro wiki, éste trabajo está dirigido a los protocolos OSPF e IGRP, primero se definirá qué son cada uno y su algoritmo utilizado, para luego seguir con los demás puntos referenciados en el Home.

* ## **Open Shortest Path First (OSPF)**

Éste protocolo de enrutamiento es de tipo Estado de Enlace (LSR por sus siglas en inglés), ésto quiere decir que cada router se trata de comunicar con otros nodos de la red con los que está conectado (sus vecinos) donde cada uno de éstos ofrece un Estado de Enlace (Link State) con datos como la dirección IP de la interfaz, la máscara, el tipo de red a la que se conecta, los routers conectados a esa red y así sucesivamente. Con ésto se genera una base de datos de estados similar a un mapa, el cual puede ser recorrido utilizando el algoritmo para encontrar la ruta más corta. (Wikipedia contributors, 2019)

### Ventajas del OSFP

Según Cisco (sf.), el protocolo posee las siguientes ventajas con respecto a otros protocolos como el RIP:

* No hay limitación para el conteo de saltos.
* Permite gestionar Máscaras de Subred de Longitud Variable (VLSM por sus siglas en inglés).
* Utiliza IP Multicast para enviar actualizaciones de estado de link, por lo que tiene mejor convergencia al actualizar los estados sólo cuando existen cambios, no periódicamente, asegurando un mejor ancho de banda.
* Permite un mejor balanceo de carga.
* Permite una definición lógica de redes en la que los routers se pueden dividir en áreas.
* Permite la autenticación de ruteo a través de distintos métodos de autenticación de contraseñas.



* ## **Interior Gateway Routing Protocol (IGRP)**

El IGRP es un protocolo del tipo de Vector de Distancias, es decir, para realizar el enrutamiento se basa en las distancias, las cuales se calculan según el número de routers, de ahí utilizando su algoritmo, elige la mejor ruta según el menor número de saltos. (Wikipedia contributors, 2019). 

Sin embargo, el IGRP toma otros aspectos en consideración para decidir la mejor ruta, como lo son ancho de banda, retraso, confiabilidad y carga, donde une éstas métricas en una sola para buscar la ruta más eficaz.
Además posee una serie de contadores de tiempo para mejorar su rendimiento y funcionalidad, por ejemplo, el Contador de Actualización, el cual indica qué tan frecuentes son enviados las actualizaciones de rutas; el Contador de Invalidez, que indica cuánto debe esperar el router antes de declarar una ruta como inválida al no tener respuesta; entre otros contadores. (Firewall, 2018)

Como dato importante, se debe aclarar que éste protocolo es obsoleto y que fue reemplazado hace muchos años por el EIGRP, el cual es una versión extendida de éste protocolo, por lo que se explicarán las ventajas de ésta versión extendida. (Wikipedia contributors, 2019). 

### Ventajas del IGRP

Según Wikipedia contributors (2019), las ventajas del OSPF son:

* Soporte para Enrutamiento de Dominios Sin Clase (CIDR por sus siglas en inglés) y Máscaras de Subred de Longitud Variable (VLSM por sus siglas en inglés).
* Mejor balanceo de rutas que el IGRP.
* Utilización de diferentes contraseñas de autentificación como MD5 y SHA-2
* Envío de cambios en la topología de la red, en vez de enviar toda la tabla de rutas.
* Chequa periódicamente si las rutas están disponibles y proapaga los cambios de rutas a los routers vecinos.
* Posee compatiblidad con los protocolos IGRP, por lo que no es necesario cambiarlos.