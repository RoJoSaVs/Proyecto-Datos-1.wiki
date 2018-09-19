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

![](https://drive.google.com/file/d/1Ct3ZGvIiSBMW74fQ5bCYqucoQHT2QzKf/view?usp=sharing)
