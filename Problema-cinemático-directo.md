Se utiliza fundamentalmente el álgebra vectorial y matricial para representar y describir la localización de un objeto en el espacio tridimensional con respecto a un sistema de referencia fijo. Dado que un robot se puede considerar como una cadena cinemática formada por objetos rígidos o eslabones unidos entre sí mediante articulaciones, se puede establecer un sistema de referencia fijo situado en la base del robot y describir la localización de cada uno de los eslabones con respecto a dicho sistema de referencia. De esta forma, el problema cinemático directo se reduce a encontrar una matriz homogénea de transformación **T** que relacione la posición y orientación del extremo del robot respecto del sistema de referencia fijo de la base del mismo. Esta matriz T será función de las coordenadas articulares.

La resolución del problema cinemático directo consiste en encontrar las relaciones que permiten conocer la localización espacial del extremo del robot a partir de los valores de sus coordenadas articulares.

Así, si se han escogido coordenadas cartesianas y ángulos de Euler para representar la posición y orientación del extremo de un robot de 5 grados de libertar, la solución al problema cinemático directo vendrá dada por las relaciones:

![](https://github.com/mecaitsm/Brazo-robotico/blob/master/Imagenes/matrizxyz.JPG)

