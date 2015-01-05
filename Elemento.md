Todo el mundo sabe, y sino debería saberlo, que todas las pantallas de los juegos están compuestas por elementos, sean textos, personajes o cualquier otro tipo de objeto.

Hacer un objeto en un videojuego es a veces bastante complicado. Bueno, más que complicado es tedioso, sobretodo si el escenario está comopuesto por muchos, la forma más fácil de resolver ese problema es agrupar todos los elementos en listas o algo parecido... Pero a la hora de insertar todos los elementos también supone una gran perdida de tiempo, puesto que tienes que pasar las listas como argumentos y todo ese rollo.
Esta clase está optimizada, bueno realmente no sé si esa será la palabra, para actuar como un elemento, añadirse a una lista automáticamente, renderizar los gráficos, si es que el elemento está compuesto de alguno y actualizarse.

***

`def __init__(self, state, x = 0, y y = 0, autoUpdate = True, autoRender = True, width = 0, height = 0)`:
+ state(State): El escenerio al cual se añadirá el elemento.
+ x(Float): La posición X inicial del elemento.
+ y(Float): La posición Y inicial del elemento.
+ autoUpdate(Bool): Si el elemento será actualizado automáticamente por el escenario.
+ autoRender(Bool): Si el elemento será dibujado automáticamente por el escenario.
+ width: Ancho del elemento, usado para la detección de colisiones.
+ height: Ancho del elemento, usado para la detección de colisiones.

***

`def doRender(self, screen)`:
__Este método debe ser sobreescrito__
+ screen: Tiene que ser una superficie de Pygame valida

***

`def doUpdate(self)`:
__Este método debe ser sobreescrito__

***

`def update(self)`:
__Este método no debe ser sobreescrito, es el usado por el escenario para actualizar el elemento. Si autoUpdate es igual a True, entonces el elemento será actualizado automáticamente por el escenario por el contrario si es igual a False, el usuario deberá encargarse de actualizar el elemento usando para ello el método `doUpdate(self)`.__

***

`def render(self, screen)`:
__Al igual que el método anterior, este, no debe ser sobreescrito. Este método se encarga de dibujar el elemento en pantalla. El escenario lo hará automáticamente si autoRender es igual a True. Si por el contrario es igual a False el usuario tendrá que dibujar el elemento por su cuenta usando el método `doRender(self, screen)`__
+ screen: Tiene que ser una superficie de Pygame valida.