Cualquier videojuego actual o del pasado está compuesto por temporizadores, se podría decir que un temporizador es un elemento básico de cualquier videojuego. Lo puedes usar para infinidad de cosas, desde reproducir una animación hasta lanzar un objeto tras una cuenta atrás.

Crear un temporizador usando Facesmash es tan fácil como crear un objeto del tipo `Timer(self, delay)`  
`timer = Timer([Milisegundos que tadará el temporizador en mandar un pulso])`

Ahora para usarlo simplemente tienen que hacer:  
`if timer.update(): hazAlgo()`

¿Qué esperaban? ¿200 líneas de código?

El método `timer.update()` devuelve True cada X milisegundos, y False el resto del tiempo por tanto es obligatorio usar el temporizador junto con un `if`