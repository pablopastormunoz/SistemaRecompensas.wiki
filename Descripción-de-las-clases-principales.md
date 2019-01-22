# _11 Enero, 2019_

Tomando como base el primer modelo conceptual que se ha diseñado _(1_Modelo_Conceptual.pdf)_, se definen en esta sección las cuatro clases principales que modelan el problema, junto con una breve explicación de cada una de ellas.

Estas anotaciones deben tomarse como un primer acercamiento a la comprensión del problema, y no como algo definitivo e invariable en el transcurso del proyecto. En páginas posteriores dicha comprensión inicial será modificada, replanteada e incluso completada con la actualización del modelo aplicando patrones de diseño.

### **Clase Videojuego** 
Representa los Videojuegos que se dan de alta en el sistema y que los jugadores
pueden jugar. Un Videojuego está representado por su *título*,*descripción*,
*genero* y *dispositivo*. Como un videojuego puede pertenecer a varios generos,
esto se representa con una lista de de *GenJuego*, que es un tipo enumerado para
representar los generos. El dispositivo esta representado por un tipo enumerado 
*Dispositivo*.

Hay un metodo observador y modificador para cada atributo para cumplir con 
los casos de uso *CU-04/05/06*.

La clase Videojuego tiene asociaciones con las clases: varios a varios con *Juagador*, uno a varios con *Recompensa* y uno a varios con *DLC*.

La asociación con *Jugador* se implementa con un atributo lista de Jugador y 
los métodos *asociaJugador* y *desasociaJugador*. Se puede consultar los Jugadores que juegan a un Videojuego con el método *getJugadores* que devuelve
un iterator de Jugador.

La asociación con *Recompensa* se implementa con un atributo lista de Recompensa
y los métodos *asociaRecompensa* y *desasociaRecompensa*. Se puede consultar
las recompensas de un Videojuego con el método *getRecompensas* que devuelve
un iterator de Recompensa.

La asociación con *DLC* se implementa con un atributo lista de *DLC* y los 
métodos *asociaDLC* y *desasociaDLC*. Se puede consultar los DLC de un Videojuego con el método *getDLCs* que devuelve un iterator de DLC.

### **Clase DLC**
Representa los DLC de un *Videojuego*. Un *DLC* está representado por un *título*
y una *descripción*.

Hay un metodo observador para cada atributo para cumplir con 
los casos de uso *CU-11/12*.

La clase DLC tiene asociaciones con las clases: varios a uno con *Videojuego* y uno a varios con *Recompensa*.

La asociación con *Videojuego* se implementa con una referencia a Videojuego que se pasa como argumento en el constructor, un DLC queda asociado a un *Videojuego* desde su creación. Se puede consultar el Videojuego con con el método *getVideojuego*.

La asociación con *Recompensa* se implementa con un atributo lista de *Recompensa* y los métodos *asociaRecompensa* y *desasociaRecompensa*. Se puede consultar las Recompensa de un DLC con el método *getRecompensas* que devuelve un iterator de Recompensa.

### **Clase Recompensa**
Representa las recompensas que pertenecen a los Videojuegos o DLC que se dan de alta en el sistema. Una Recompensa está representada por su *título* y *dificultad*. La dificultad se representa un tipo enumerado *Dificultad*.

Hay un metodo observador y modificador para cada atributo para cumplir con 
los casos de uso *CU-07/08/09/10*.

La clase Recompensa tiene asociaciones con las clases: varios a varios con *Juagador*, varios a uno con *Videojuego* y varios a uno con *DLC*.

La asociación con *Jugador* es unidireccional de *Jugador* a *Recompensa* y no se implementa en la clase *Recompensa* (una *Recompensa* no necesita saber los jugadores que la han conseguido).

La asociación con *Videojuego* se implementa con un atributo referencia a Videojuego y el método *setRefVideojuego*. Se puede consultar el Videojuego con el que está asociado con el método *getRefVideojuego*.

La asociación con *DLC* se implementa con un atributo referencia a DLC y el método *setRefDLC*. Se puede consultar el DLC con el que está asociado con el método *getRefDLC*.

### **Clase Jugador**
Representa a los jugadores que se dan de alta en el sistema. Un Jugador está representado por su *nombre*, *apellidos*, *nickname* y *email* y *fecha de nacimiento*.

Hay un metodo observador para cada atributo para cumplir con 
los casos de uso *CU-01/02*.

La clase Jugador tiene asociaciones con las clases: varios a varios con *Videojuego* y varios a varios con *Recompensa*.

La asociación con *Videojuego* se implementa con un atributo lista de Videojuego y los métodos *asociaVideojuego* y *desasociaVideojuego*. Se puede consultar los Videojuego a los que juega un Jugador con el método *getVideojuegos* que devuelve
un iterator de Videojuego.

La asociación con *Recompensa* es unidireccional de Jugador a Recompensa, se implementa con un atributo lista de Recompensa y los métodos *asociaRecompensa* y *desasociaRecompensa*. Se puede consultar las recompensas de un Videojuego con el método *getRecompensas* que devuelve un iterator de Recompensa.