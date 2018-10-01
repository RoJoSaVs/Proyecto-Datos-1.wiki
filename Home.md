## Lista de Features:
* Hacer pull cada n segundos el estado del servidor.
* Mostrar en pantalla el estado del juego cargado desde el servidor.
* Interactuar con la malla de puntos.
* Enviar cambios hechos al servidor
* Efectuar cambios recibidos en el servidor.
* Ingresar jugadores en cola.
* Enviar petición de juego.
* Indicar a los clientes cuando el juego finaliza.
* Crear un nuevo juego.

## Distribución de las historias de usuario en tareas:
### Hacer pull cada n segundos el estado del servidor.
* Creación de una interfaz gráfica que refresque según datos tomados del servidor.
### Mostrar en pantalla el estado del juego cargado desde el servidor.
### Interactuar con la malla de puntos.
* Creación de clase lista y nodo.
* Creación de lista de listas.
* Creación de relaciones entre nodos.
### Enviar cambios hechos al servidor.
* Creación de métodos en la interfaz que envíen cambios al servidor.
### Efectuar cambios recibidos en el servidor.
* Creación de método que cambie las relaciones de los nodos modificados.
### Ingresar jugadores en cola.
* Creación de una lista de jugadores.
* Creación de un método que inserte y saque utilizando cola.
### Enviar petición de juego.
* Creación de interfaz para petición de juego
* Implementación del patrón de diseño 
### Indicar a los clientes cuando el juego finaliza.
* Creación de atributo booleano .
### Crear un nuevo juego.
* Creación de patrón de diseño Singleton.

## Breve descripción del problema:
_Se desea crear un juego a partir de unir puntos y con esto crear figuras geométricas, cada figura geométrica tiene diferente valor, según la cantidad de segmentos así será la puntuación asignada para cada una de las figuras construidas, este juego debe ser desarrollado en un servidor el cual se encargará de mantener actualizado el estado del juego en los dispositivos que se estarán utilizando para poder jugar._

* Hacer pull cada n segundos el estado del servidor.
(Cliente) // Alta importancia // cada n segundos
* Mostrar en pantalla el estado del juego cargado desde el servidor.
(Cliente) // Alta importancia // cada n segundos
* Interactuar con la malla de puntos.
(Cliente) // Alta importancia // cada n segundos
* Enviar cambios hechos al servidor 
(Cliente) // Alta importancia // cada n segundos
* Efectuar cambios recibidos en el servidor.
(Servidor) // Alta importancia // cada n segundos
* Ingresar jugadores en cola.
(Servidor) // Media importancia // cada cinco minutos
* Enviar petición de juego.
(Cliente) // Media importancia // cada cinco minutos
* Indicar a los clientes cuando el juego finaliza.
(Servidor) // Media importancia // cada cinco minutos
* Crear un nuevo juego.
(Servidor) // Alta importancia // cada cinco minutos

## Modelo de planeamiento y minimal system span
![](https://i.imgur.com/ErQfoax.png)

## Diagrama de clases inicial
![](https://i.imgur.com/m9vrCd0.png)

## Diagrama de clases inicial
![](https://i.imgur.com/0u2Kxzi.jpg)

## Diagrama de componentes
![](https://i.imgur.com/YB6zSN0.jpg)

## Bitácora
* 4/9/2018: _Creación de las clases Node y LinkedList para manejo inicial de datos._
* 6/9/2018: _Implementación de un chat de prueba con el fin de empezar a trabajar con sockets._
* 7/9/2018: _Pruebas con sockets, creacion de una clase Server y una clase Cliente para verificar la recepcion de datos por parte del server._
* 8/9/2018: _Revisión de tutoriales para decidir cual código tomar como base para la creación del servidor que se utilizaré en el juego._
* 10/9/2018: _Análisis de requerimientos que tendrá el servidor para poder crear el juego. Se realizaron pruebas a cada uno de los códigos creados para decidir cual es el que más conviene para la realización de el juego._	
* 11/9/2018: _Inicio del modelado, creacion de un diagrama de secuencia con features clasificados por relevancia y etiquetados segun quien lo realiza. Ademas de la frecuencua de uso. Establecimiento del Minimal system span._
* 12/9/2018: _A partir del diagrama de secuencia se inicia la division de los features en tareas y se empieza a realizar el diagrama de clases, con sus atributos y metodos identificados. Investigación sobre la biblioteca JACKSON para el envio de datos entre el servidor y el cliente._
* 13/9/2018: _Reunión por parte de los miembros del grupo para conocer el progreso del proyecto hasta este momento. Distribución de nuevas tareas a realizar._	
* 14/9/2018: _Creación del MarcoLog en donde los jugadores solicitan el ingreso al juego. Creación del FrameJuego con sus respectivos paneles de información(PanelInfo) y malla(PanelMalla)._	
* 15/9/2018: _Implementacion de las clases LinkedList y Node para la creacion de la matriz. Inicio de la creacion de la clase Punto._
* 16/9/2018: _Desarrollo de la clase Punto y se inicia la clase Figuras con el fin de reconocer figuras, sus areas y demás características._
* 17/9/2018: _Creacion de la clase Constructor con el fin de crear las filas y columnas de la matriz a partir de la clase LinkedList y a partir de un tamaño cualquiera._
* 18/9/2018: _Creacion de LinkedList vecinos en clase Punto para establecer mas facil las relaciones de un punto. Establecimiento de metodo Matriz que crea listas de listas. Investigación acerca de JSON en la transmisión del estado del juego que se corre en el servidor._
* 19/9/2018: _Implementación de la lógica de matriz para la graficación de la malla de puntos en la interfáz. Modificación de la clase Punto, se redefine como una subclase de Nodo. Leves modificaciones al método Matriz a partir de la redefinición de la clase Punto. Creación de método recorrer en la clase LinkedList para obtener determinado dato._
* 20/9/2018: _Creación del método getVecinos para obtener la lista vecinos. Inicio del desarrollo del método recursivo recorrerFig para identificar cuando se completa una figura. Investigación del mapeo y eventos al presionar un punto para crear lineas._
* 21/9/2018: _Finalización del método recursivo recorrerFig, ademas de la modificación de ciertos métodos y atributos en las clases Punto y LinkedList para facilitar el desarrollo del método recursivo._
* 24/9/2018: _Se implementa la clase MouseListener para la detección de clicks en los puntos, además se establece el posicionamiento de puntos de colores sobre los puntos negros cuando se seleccionan._
* 25/9/2018: _Se crea una atributo de tipo booleano "b_temp" en la interfáz gráfica que permite analizar si el punto se encuentra seleccionado o no, con esto se logran seleccionar y deseleccionar los puntos. Además se crearon métodos "setEstado()", "getEstado()" y un atributo "estado" to inicial y el final, guardando las coordenadas del inicial en una lista "coords_tmp"._
* 29/9/2018: _Se logró el trazado de lineas entre puntos, añadiendo las coordenadas del punto inicial a una lista temporal "coords_temp", además se creó un atributo booleano "pto_inicial" que indica si existe un punto inicio activado para poder enazarlo con uno final._
* 30/9/2018: _Se hacen modificaciones en el sistema de trazado de lineas, se añaden restricciones que impiden crearlas más allá de los vecinos y crearlas sobre enlaces ya existentes, por otro lado se crea una ventana de advertencia para aquellos movimientos no válidos.
Se modificaron errores no corregidos de insercion y recorrido en la clase "Figura". Se modificó el método recorrerFig, se cambia por un boolean para verificar mas rapidamente si se cierra una figura o no, ademas se cambia su nombre a "cierraFig". Se crea método "setVecinos" en la clase "Constructor" para setear vecinos automaticamente recibiendo la matriz creada previamente. Se modifico la clase "Punto" para poder implementar el método "setVecinos". Se realizó una modificación en los métodos de enlace, se crea metodo que verifique si puede enlazar, otro para setear el enlace y otro para verificar si esta enlazado. Se agrega al metodo el set de los vecinos durante la construccion de la matriz._
* 1/10/2018: _Se elimina el "main", y se agrega un método "Interfaz" para poder ser implementada en el "Cliente". Se modifica el boolean recursivo para su ideal funcionamiento para reconocer figuras. Modificaciones menores paralelas. Cambio de puntos que ingresan a la hora de devolverse en la llamada. Se crea la función para detección de puntaje y se comenta el código._