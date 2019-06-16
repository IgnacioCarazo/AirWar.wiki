# Grafo

Un grafo G agrupa entes físicos o conceptuales y las relaciones entre ellos. Un grafo está formado por un conjunto de **vértices** (Entes) , y un conjunto de **arcos** A, que representan las relaciones entre un par de vértices, generando entre ellos, un nuevo concepto conocido como **adyacencia**. Un grafo se representa con el par G = (V, A). Pueden ser **dirigidos**, si sus arcos tienen un sentido o dirección, o **no dirigidos**, donde sus arcos no tienen una dirección entre la relación de nodos. Como los arcos son quienes relacionan a los vértices, en ocasiones se les asocia un **peso**, el cual representa cierta relación que existe entre estos vértices.

En nuestro caso optamos por utilizar grafos dirigidos para modelar las rutas a seguir por lo aviones a la hora de movilizarse.

![](http://res.cloudinary.com/dxl68kzoe/image/upload/v1560544761/gh_vudqhc.png)

Para este tipo de grafos se les asocia un **grado** de entrada y salida a cada vértice que lo conforma, donde se define como grado (tanto de entrada como de salida) a la cantidad de arcos (que entren y salgan) en cada vértice. Además, se habla de **camino** como la posibilidad de llegar a algún nodo desde cualquier otro nodo recorriendo alguna ruta posible.

# Representación de los grafos.

Los grafos pueden representarse mediante un **arreglo** **bidimensional** conocida como matriz de adyacencia donde la virtud de esta representación se debe a que tanta cantidad de arcos se vayan a generar en nuestro grafo, donde si estos son generados en gran cantidad (formando un **grafo** **denso**), esta sería la mejor opción. La representación de cómo se almacenarían las relaciones (los arcos) con sus respectivos pesos entre los vertices sería tal y como se muestra en la siguiente figura, donde los ceros indican relación en si mismos y los infinitos que no existe arco que relacione dichos vértice. Los valores distintos a los dos mencionados son el peso que relaciona a los vertices.

![](http://res.cloudinary.com/dxl68kzoe/image/upload/v1560545250/vfds_x5qhyk.png)

En la matriz anterior, cada fila representa un vertice y cada columna la "interaccion" o manera en que se relaciona con los demás vértices del grafo. 