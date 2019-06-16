# Algoritmo Floyd

Con el objetivo de recorrer el camino más corto (en cuestión de los pesos) desde un vértice hasta cualquier otro se implementó el algoritmo Floyd.

Este algoritmo consiste en **procesar una matriz adyacente con los respectivos pesos y retornar dos matrices**. La primera nos proporciona la suma de pesos de menor valor para llegar de un vértice a cualquier otro y la segunda matriz nos proporciona la ruta que debe de ser seguida para realizar este recorrido entre un par de nodos. Siguiendo con el grafo expuesto anteriormente, la matriz con las distancias mas cortas entre cualquier par de nodos es la siguiente:

![](http://res.cloudinary.com/dxl68kzoe/image/upload/v1560545016/Sin_t%C3%ADtulo_ieefd9.png)

Donde la interpretación de la figura anterior es la siguiente:

Cada fila de la matriz representa los vértices de partida y las columnas los vértices de llegada, donde el valor en la casilla que los relaciona corresponde a la distancia mínima para lograr moverse entre eses par de vértices a través de lo que vendría siendo la rutas mas corta. 

Seguidamente se muestra la segunda matriz:

![](http://res.cloudinary.com/dxl68kzoe/image/upload/v1560545676/Sin_t%C3%ADtulo1_tvcz3e.png)

Esta ultima matriz representa la secuencia de nodos por los cuales hay que moverse para llegar de un vértice a otro en caso de que exista la posibilidad de hacerlo donde el valor que se almacena entre las casillas es el nodo siguiente al que hay que desplazarse, para continuar con el recorrido debemos de verificar en la fila del vértice encontrado en la casilla cual es el siguiente y así sucesivamente

# Algoritmo Warshall - Matriz de caminos

Este algoritmo calcula la matriz de caminos P (también llamado cierre transitivo) de un grafo G de n vértices, representado por su matriz de adyacencia A. La estrategia que sigue el algoritmo consiste en definir, a nivel lógico, una secuencia de matrices de orden n:  P0, P1, P2, P3 ... Pn; los elementos de cada una de las matrices Pk[i,j] tienen el valor 0 si no hay camino y 1 si existe un camino del vértice i y al j.
La matriz P0 es la matriz de adyacencia.

Los elementos P(i,j) de P1 son igual a 1 si lo son(o si existe un arco) en la matriz P0, o bien si se puede formar un
camino desde el vértice vi a vj, con la ayuda del vértice 1. En definitiva, P1[i,j] = 1 si lo es P0[i,j], o bien, hay un camino: 

![](http://res.cloudinary.com/dxl68kzoe/image/upload/v1560659125/Sin_t%C3%ADtulo_u9xnfc.png)

La matriz P2 se forma a partir de P1, añadiendo el vértice 2 para poder formar camino entre dos vértices todavía no conectados.
La diferencia entre dos matrices consecutivas Pk y Pk-1 viene dada por la incorporación del vértice de orden k, para estudiar si es posible formar camino del vértice i y al j con la ayuda del vértice k. Esto se repite de manera transitiva hasta llegar a la matriz Pn