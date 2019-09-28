Para la realización de este proyecto se utilizaron listas genéricas, las cuales están compuestas por plantillas.

En C++ esto se puede lograr usando parámetros de plantilla. Un parámetro de plantilla es un tipo especial de parámetro que se puede usar para pasar un tipo como argumento: al igual que los parámetros de función normales se pueden usar para pasar valores a una función, los parámetros de plantilla permiten pasar también tipos a una función. Estas plantillas de función pueden usar estos parámetros como si fueran cualquier otro tipo regular.
En el proyecto se utilizó intercambiando la T por el tipo Movie para poder almacenar las películas
  
Node
Las listas están compuestas por nodos de tipo T (donde T representa cualquier dato por el cual esté compuesta la lista). Cada nodo está compuesto por un next y T data. El next es para ir entrelazando un nodo con otro de forma que quede una lista enlazada