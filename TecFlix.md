_**Proyecto I – TecFlix**_

_**Instituto Tecnológico de Costa Rica**_

_**Área de Ingeniería en Computadores**_

_**Algoritmos y Estructuras de Datos II (CE 2103)**_

_**Primer Semestre 2019**_



_**Valor 25%**_


**Objetivo General**
* Implementar una aplicación que permita paginar miles de resultados.

**Objetivos Específicos**
* Desarrollar una aplicación en el lenguaje de programación C++
*  Investigar acerca de programación orientada a objetos en C++.
*  Aplicar patrones de diseño en la solución de un problema.
*  Aplicar conceptos de paginación en C++.

**Descripción del Problema**
Se desea implementar una aplicación para visualizar metadata y trailers de películas o series. Dicha aplicación deberá consumir dataset de las películas; estos serán archivos svc.
  La interfaz deberá mostrar todas las películas incluidas en el dataset y su respectiva información. La aplicación se conectara a IMDB para mostrar el póster y el trailer de la película o serie.
  TecFlix debe ser escalable, las películas deben estar paginadas de forma que en memoria solo estén cargadas la pagina actual, la anterior y la siguiente.
  Las paginas se pueden cambiar tanto usando la paginación tradicional como scroll infinito. Para la vista de las películas se deben tener en cuenta ciertas características:
* Cada tarjeta para cada película tiene un tamaño fijo dependiendo del nivel de zoom que tenga la pantalla.
* Considerando el tamaño de la ventana, se calcula dinámicamente la cantidad de tarjetas que puede ver el
  usuario sin hacer scroll, es decir el tamaño de cada página dependen del tamaño de la ventana y del tamaño
  de las tarjetas.
Además se monitorea el evento de scroll. Cuando el usuario hace scroll, se cargan nuevas páginas y se descargan las páginas no visibles.
Al utilizar la paginación tradicional, se muestra un paginador con números que permite al usuario avanzar entre
páginas haciendo click en los números de página. 

La aplicación tiene un modo de no paginación, en el que se carga todo el dataset. 
La aplicación debe mostrar el uso de memoria y que se vea claramente cómo se reduce al usar paginación. Se debe calcular y mostrar cuanta memoria usa cada página.


