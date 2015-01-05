Un estado son las diferentes pantallas que aparecen en un videojuego. Por ejemplo la pantalla de los créditos, el menú principal, la pantalla donde se juego, etc...

Para crear un nuevo estado simplemente tienes que crear un objeto State(statesManager)

`def __init__(self, statesManager):` __Constructor de la clase, se encarga de añadir el estado al organizador de estados para su posterior uso.__
+ statesManager: Debe ser un objeto del tipo __statesManager__ correctamente inicializado

***

`def __update(self):` __Método encargado de actualizar todos los elementos existentes en el estado. Es usado por el organizador de estados y no requiere de ninguna modificación por parte del usuario.__

***

`def __render(self, screen):` __Método encargado de dibujar todos los elementos, existentes en el stado, en la pantalla. Es llamado por el organizador de estados y no requiere de ninguna modificación por parte del usuario.__
+ screen: Debe ser una superficie de Pygame valida