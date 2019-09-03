# TecFlix

TecFlix es una aplicación de escritorio para ver trailers e información de películas y series.

La aplicación se conecta a la página web IMDB y extrae el póster y el trailer de la peícula, la información será obtenida de un dataset en formato csv.

Para mantener una experiencia de usuario se cargará en memoria la página actual, la anterior y la siguiente.

En la interfaz se muestra el listado de películas, la cantidad de películas en pantalla dependerá de el zoom hecho por el usuario pero en estado normal será de 9 películas.
Para ver más películas se puede hacer scroll con las flechas para ver la página anterior o la siguiente, también tendrá la opción de seleccionar el número de página que desea ver por medio de un paginador que muestra los números de las páginas de 5 en 5. 

Además tendrá un modo en donde no se utilice la paginación y se cargue todo el dataset, mostrará al final una comparación del uso de memoria de este modo y del modo con paginación.