Todo el mundo sabe, y sino debería saberlo, que todas las pantallas de los juegos están compuestas por elementos, sean textos, personajes o cualquier otro tipo de objeto.

Hacer un objeto en un videojuego es a veces bastante complicado. Bueno, más que complicado es tedioso, sobretodo si el escenario está comopuesto por muchos, la forma más fácil de resolver ese problema es agrupar todos los elementos en listas o algo parecido... Pero a la hora de insertar todos los elementos también supone una gran perdida de tiempo, puesto que tienes que pasar las listas como argumentos y todo ese rollo.
Esta clase está optimizada, bueno realmente no sé si esa será la palabra, para actuar como un elemento, añadirse a una lista automáticamente, renderizar los gráficos, si es que el elemento está compuesto de alguno y actualizarse.

`def __init__(self, state, x = 0, y y = 0, autoUpdate = True, autoRender = True, width = 0, height = 0)`
+ state(State): El escenerio al cual se añadirá el elemento.
+ x(Float): La posición X inicial del elemento.
+ y(Float): La posición Y inicial del elemento.
+ autoUpdate(Bool): Si el elemento será actualizado automáticamente por el escenario.
+ autoRender(Bool): Si el elemento será dibujado automáticamente por el escenario.
+ width: Ancho del elemento, usado para la detección de colisiones.
+ height: Ancho del elemento, usado para la detección de colisiones.

`def doRender(self)`
