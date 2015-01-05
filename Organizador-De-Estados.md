El organizador de estados es el encargado de actualizar y dibujar todos los estados existentes en un videojuego Lo hace de manera progresiva puesto que si actualizara y dibujara todos lo estados al mismo tiempo el videjuego colapsaaría además se producirían errores indeseables.  

El organizador de estados es el elemento más importante del motor, es el más básico e imprescindible. Ninguna parte del motor funcionará si no hay un organizador de estados disponible en el `main`.  

La utilización del organizador de estados es un poco extraña por lo que pasaré a explicar su uso paso a paso:  

Fuera del bucle principal del juego hay que crear un objeto del tipo `StateManager(self)`  
`statesManager = StatesManager()`  

Dentro del bucle principal del juego hay que llamar a los método actualizar y dibujar del organizador de estados.  
`while Condicion:`  
`statesManager.update()`  
`statesManager.render(self, screen)`

Y ya está, con eso tenemos todo listo para empezar. Pero la verdad es que un organizador de estados sin estados que dibujar y actualizar no puede cumplir la función para la cual fue creado. Por ello, necesitamos crear un nuevo estado.  

`class Estado(State):`  
`def __init__(self, statesManager):`  
`State.__init__(self, statesManager)`

Vale, ahora tan solo tenemos que escribir en el main, fuera del bucle del juego.  
`estado = Estado(statesManager)`

Es decir tenemos que agregar esa línea después de haber creado el objeto del tipo StatesManager()

Mi recomendación personal es que usen clases y herencia para crear tanto los estados como los elementos aunque puede prescindir de ella si desea, cabe decir que sin clases el código de su juego se puede liar un poco llegando a ser casi imposible de leer.

