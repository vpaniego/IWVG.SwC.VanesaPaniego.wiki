### Point
Maneja coordenadas de dos dimensiones **x** e **y**.

La mejora a realizar se detalla a continuación y permitirá manejar coordenadas sobre los ejes X-Y-Z para definir la posición de un punto.

## Aumentar a una tercera coordenada

***

Se pide:
1. Añadir un nuevo atributo _**z**_ de tipo **int** que represente a la tercera coordenada con sus método de acceso **_getZ()_** y **_setZ(int z)_**.
2. Añadir nuevo constructor para tres coordenadas **_Point(int x, int y, int z)_**.
3. Añadir método unitVector(). Este método calculará la norma del vector unitario.
   * El cálculo se hará siguiendo la siguiente fórmula: sqrt((x * x) + (y * y) + (z * z)) 
4. Modificar el método **_toString()_** para tener en cuenta la tercera coordenada.
5. Añadir y superar test específico de la mejora.
   * Crear método **_testPointIntIntInt()_** en la clase _**PointTest()**_.