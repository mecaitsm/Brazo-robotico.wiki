Se utiliza fundamentalmente el álgebra vectorial y matricial para representar y describir la localización de un objeto en el espacio tridimensional con respecto a un sistema de referencia fijo. Dado que un robot se puede considerar como una cadena cinemática formada por objetos rígidos o eslabones unidos entre sí mediante articulaciones, se puede establecer un sistema de referencia fijo situado en la base del robot y describir la localización de cada uno de los eslabones con respecto a dicho sistema de referencia. De esta forma, el problema cinemático directo se reduce a encontrar una matriz homogénea de transformación **T** que relacione la posición y orientación del extremo del robot respecto del sistema de referencia fijo de la base del mismo. Esta matriz T será función de las coordenadas articulares.

La resolución del problema cinemático directo consiste en encontrar las relaciones que permiten conocer la localización espacial del extremo del robot a partir de los valores de sus coordenadas articulares.

Así, si se han escogido coordenadas cartesianas y ángulos de Euler para representar la posición y orientación del extremo de un robot de 5 grados de libertar, la solución al problema cinemático directo vendrá dada por las relaciones:

![](https://github.com/mecaitsm/Brazo-robotico/blob/master/Imagenes/matrizxyz.JPG)

Un robot de n grados de libertad está formado por n eslabones unidos por n articulaciones, de forma
que cada par articulación-eslabón constituyen un grado de libertad. A cada eslabón se le puede asociar un
sistema de referencia solidario a él y, utilizando las transformaciones homogéneas, es posible representar
las rotaciones y traslaciones relativas entre los distintos eslabones que componen el robot. Normalmente
la matriz de transformación homogénea que representa la posición y orientación relativa entre los
sistemas asociados a dos eslabones consecutivos del robot se suele denominar matriz ![](https://github.com/mecaitsm/Brazo-robotico/blob/master/Imagenes/ai-1.JPG). Así pues, 0A1
describe la posición y orientación del sistema de referencia solidario al primer eslabón con respecto al
sistema de referencia de la base y así sucesivamente. Del mismo modo, denominando 0Ak a las matrices
resultantes del producto de las matrices i-1Ai con i desde 1 hasta k, se puede representar de forma total o
parcial la cadena cinemática que forma el robot. Así, por ejemplo, la posición y orientación del sistema
solidario con el segundo eslabón del robot con respecto al sistema de coordenadas de la base se puede
expresar mediante la matriz 0A2: