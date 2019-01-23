# _23 Enero, 2019_

En base a los comentarios de corrección, se ha estudiado una mejor versión del modelo de clases para el proyecto. Se ha tratado de buscar simplificar los diferentes elementos que conformaban la versión anterior, así como centrarnos más en pulir los detalles de los patrones fijándonos mucho en los diagramas originales de los mismos. 

Además de esto, se han llevado a cabo otra serie de modificaciones menores que reduzcan aún más la complicación del problema. 

Trataremos de exponer los cambios llevados a cabo, y el por qué de los mismos.

##  Modelo

El cambio principal del modelo a simple vista es la reducción del número de clases. Un Composite mal aplicado empezaba a generar multitud de clases para un problema que no requiere tanto, y violábamos con ello el principio _OCP_ al posibilitar al cliente que cambios futuros en la estructura del Composite pudieran afectar su código.

Reducir el número de clases del Composite nos ha llevado también a reducir el número de clases de la Factoría, ya que tampoco son necesarios tantos subtipos en el modelado.

También se puede apreciar la reducción en los elementos de tipo Command, obligando a que el método execute() requiera de más que una única acción en su ejecución.

Otro cambio importante reside en las colecciones de datos. Se ha diseñado una estructura totalmente nueva, basada en la clase List, ya que trabajar con vectores de objetos resultará demasiado tedioso en cuanto se empiece a implementar, y el tiempo para experimentar a estas alturas no abunda. 

La aplicación del patrón Iterator también se adapta al uso de objetos de clase List, y de manera general se han actualizado los nombres de las clases y los métodos al castellano, ya que antes había un _mix_ español/inglés que no me hacía mucha gracia.

Se han eliminado las interfaces _PlayableContent_, _iDLC_, _iJugador_, _iVideojuego_ e _iRecompensa_ porque carecían de mucho sentido al almacenar sólo los getters. No eran interfaces realmente necesarias, al menos tal como he definido yo el proyecto en base a los patrones elegidos y las estructuras de datos diseñadas.

Se han corregido los parámetros de algunos métodos del modelo de clases, para ajustarlo a la posterior implementación.

##  El Nuevo Composite

Ahora poco tiene que ver con lo anterior:

<p align="center">
<img src="https://github.com/pablopastormunoz/SistemaRecompensas/blob/master/Modelos/newComposite.jpg?raw=true">
</p>

Se define una interfaz _iMenu_ que es la que el cliente conoce, con un método _mostrar()_ el cual se encargará de mostrar las diferentes opciones para ejecutar. Dichas opciones, en caso de ser un menú compuesto, se definen como objetos iMenú que conforman el agregado. Podemos encontrar métodos privados para añadir, quitar y obtener la opción que deseemos. Como esta estructura de opciones sólo tiene sentido en los menús compuestos, se decide implementarla sólo en ellos por seguridad, para que el cliente no pueda modificar las listas de opciones ya que no es lo que queremos. 

Podríamos haber incluido esto en la interfaz y así ganaríamos transparencia, pero guardar listas de opciones en los menús que son hoja no tendría sentido, ya que no van a usarse.

##  La Nueva Factoría (de menús)

La Factoría es de lo que menos ha cambiado. Simplemente se han eliminado clases redundantes, y se ha señalado en el modelado la dependencia existente entre una factoría concreta y el producto concreto que crea, con el fin de ser lo más preciso posible a los modelos originales de los patrones.

<p align="center">
<img src="https://github.com/pablopastormunoz/SistemaRecompensas/blob/master/Modelos/newFactory.jpg?raw=true">
</p>

##  El Nuevo Command

<p align="center">
<img src="https://github.com/pablopastormunoz/SistemaRecompensas/blob/master/Modelos/newCommand.jpg?raw=true">
</p>

Puede verse ahora cómo el Command ha evolucionado y se vuelve más genérico, en el sentido de que no necesitamos tantos Command ni tantos submenús para el cometido del proyecto.

Apréciese que los menús que son hoja (menús finales) actúan como _invocadores_ del objeto Command que realizará acciones concretas sobre los objetos.

Para cada tipo concreto de Command, se ha señalado la dependencia existente con las clases _receptoras_ con las que trabaja, es decir, aquellas clases sobre las que ejecutan alguna acción.

##  El Nuevo Iterator

El Iterator se actualiza y se adapta a la nueva interfaz _Coleccion_ diseñada, usando objetos de clase List para tener mejor control sobre los objetos que contienen las diferentes colecciones. Apréciese la relación _crea_ entre las diferentes colecciones concretas y su iterador específico.

<p align="center">
<img src="https://github.com/pablopastormunoz/SistemaRecompensas/blob/master/Modelos/newIterator.jpg?raw=true">
</p>

## Resumen

Básicamente, hemos intentado con esta evolución respetar los principios _SOLID_ que ya considerábamos que cumplíamos en la anterior versión del modelo, sólo que dándole media vuelta de tuerca más, eliminando elementos redundantes e innecesarios, y afinando más el modelado original de cada patrón para que todo resulte más correcto.

# _11 Enero, 2019_

Antes de empezar a desgranar el modelado UML, es preciso refrescar los principios SOLID para comprender mejor nuestra línea de desarrollo, y el por qué de las decisiones de diseño que se han tomado.



##  Principios _SOLID_


### Principio de responsabilidad única _(Single responsibility principle)_
La noción de que _"un objeto solo debería tener una única responsabilidad"_.
### Principio de abierto/cerrado _(Open/closed principle)_
La noción de que las _“entidades de software … deben estar abiertas para su extensión, pero cerradas para su modificación”_.
### Principio de sustitución de Liskov _(Liskov substitution principle)_
La noción de que los _“objetos de un programa deberían ser reemplazables por instancias de sus subtipos sin alterar el correcto funcionamiento del programa”_.
### Principio de segregación de la interfaz _(Interface segregation principle)_
La noción de que _“muchas interfaces cliente específicas son mejores que una interfaz de propósito general”_.
### Principio de inversión de la dependencia _(Dependency inversion principle)_
La noción de que se debe _“depender de abstracciones, no depender de implementaciones”_.

##  Modelo

De un vistazo, claramente se puede apreciar que el modelo se compone, de arriba a a abajo, de varios niveles. En cada uno de estos niveles hay, o bien un patrón que hemos aplicado, o el modelo de clases necesario para representar la idea del proyecto. Vamos a ir desglosando en el mismo orden.

Encontramos:

* **Patrón Factory Method**

Se encarga de construir los diferentes tipos de menús que tenemos. Debido a que la factoría se aplica en la creación de objetos de una misma familia, tiene más sentido hacer una factoría con los menús que con los objetos _Videojuego, Jugador_, etcétera. Debido a que por ejemplo, un _Videojuego_ no tiene nada que ver con una Recompensa, ni un _Jugador_ con un _DLC_. Se trata de objetos de familias distintas que comparten relaciones entre ellos.

* **Patrón Composite** 

Se encarga de estructurar la arquitectura de menús del programa. Es preciso indicar que la clásica flecha con punta triangular que normalmente viene a representar herencia de clases en _UML_, en nuestro diagrama no está representando esto (no va a haber un _extends_ en la implementación). Lo que está representando es el _conjunto objetos de tipo iMenu que sabemos de antemano que va a componer a un Compuesto_ en el Composite. Por ejemplo, sabemos que el objeto _Menu_CR_Jugador_ se compone de objetos de tipo iMenu, pero a la vez sabemos que esos objetos van a ser, concretamente, _Menu_C_Jugador_ y _Menu_R_Jugador_. 

* **Patrón Command** 

Una interfaz que cada objeto _Command_ concreto implementará para ejecutar la función que le toque. La idea de esto es que los menús finales de la jerarquía deleguen el trabajo en su objeto _Command_ para hacer los cambios sobre los objetos, y así los menús sigan teniendo únicamente la función de actuar como menús.

* **Clases modificadas**  

La idea inicial para las clases que conforman el problema quedaron incompletas. Con el fin de favorecer el principio _DIP_ se han implementado sendas interfaces. para cumplir el principio _DIP_, los _Command_ trabajarán a nivel de interfaces. Haremos más comentarios respecto a las modificaciones más abajo.

* **Colecciones**  

Los objetos _Videojuego, Jugador, Recompensa y DLC _deberán almacenarse en algún sitio. Es por esto que se define una nueva interfaz _Colección_ que represente a las estructuras que guardan los objetos. Además, nos son necesarias las colecciones porque también se ha usado un...

* **Patrón Iterador** 

Trabajará sobre las colecciones previamente descritas, y habrá un iterador específico para cada tipo de colección, aunque todos acaben representados por la interfaz _Iterador_ para cumplir el principio _DIP_.

Nos explayaremos un poco más en cada uno de estos puntos ahora.


***

### El Composite

<p align="center">
<img src="https://github.com/pablopastormunoz/SistemaRecompensas/blob/master/Modelos/CompositeExample.jpg?raw=true">
</p>

_Un menú se compone de opciones, las cuales a su vez pueden ser otro menú._

Leído de esta manera, un _Composite_ encaja perfectamente en la estructura de menús del sistema. 

Se crea una interfaz _iMenu_ con un método _display()_ que todos deberán implementar.

Los menús que son hojas no tienen que implementar más que este método. Sin embargo, los compuestos tienen que implementar además los métodos _addchild(), removechild() y getchildindex()_ para recorrer la lista que define la agregación de elementos de tipo _iMenu_ (sus submenús, sean compuestos o sean hojas).

Esto podría haberse hecho de dos maneras:

**Forma 1:** Los métodos _addchild(), removechild() y getchildindex()_ formando parte de la interfaz _iMenu_. Esto añade transparencia a la implementación, pero lo hace menos seguro, ya que el cliente podría manejar a los hijos de los compuestos y esto no nos interesa. Nos interesa que el cliente solo use el método display() que mostrará el contenido de los menús. Además, habría que implementar estos métodos en las hojas dejándolos vacíos, con lo que representa peor la jerarquía que queremos tener.

**Forma 2:** Implementando los métodos sólo donde nos interesa, es decir, en los compuestos. Esto nos quita transparencia pero añade seguridad al saber que el cliente no podrá modificar la estructura de menús. Además, como sólo se van a usar a nivel de compuesto, se implementan de forma privada (signo **menos** a la izquierda del nombre del método en el Modelo)

De este modo, todos los objetos de los que se compone el menú respetan la estructura del patrón Composite.

Además, todos los menús tienen una responsabilidad única, que viene a ser mostrarse (**favorece _SRP_**).

Todos los menús están preparados para que, si algún día estos cambiaran o creciesen, no haya que modificar lo actual, sino simplemente añadir otros menús a las listas, al haber dependido de la interfaz iMenu para la instanciación de estos ( **favoreciendo así _OCP_ + _DIP_**).

Además, como todos los menús del Composite aplican la misma interfaz, todos son sustituibles por sus subclases y funcionarían en un mismo contexto (**ayudando a cumplir o favorecer _LSP_**).

### La Factoría

<p align="center">
<img src="https://github.com/pablopastormunoz/SistemaRecompensas/blob/master/Modelos/FactoriaExample.jpg?raw=true">
</p>

La factoría tiene sentido en el momento en el que cada menú compuesto va a componerse de diferentes objetos de tipo _iMenu_ entre todo el catálogo posible que tenemos. Por tanto, se define una interfaz que van a implementar el resto de clases que representan a todos los menús que podemos tener. 

El método _FactoryMethod_ tiene un parámetro, de tipo _iMenu_, llamado _Parent_. Esto se debe a que ciertos menús, concretamente los que hacen el Read (mostrar los atributos por pantalla) tienen una opción para volver atrás, y seguir pudiendo hacer cosas en el programa. Por tanto, necesitamos tener una referencia al menú desde el que se llama a otro para poder retroceder. 

La interfaz vuelve a ser totalmente genérica para cualquier tipo de menú que queramos crear.

Para finalizar con el Factory, se añade una dependencia respecto a la interfaz _iMenu _para representar que trabajará con objetos que implementan esa interfaz.

Es cierto que acaban quedando muchas clases que depeden de la interfaz _FactoriaMenu_, pero esto **favorece el ISP **en el sentido de que no tenemos una única clase usando la interfaz FactoriaMenu para crear cualquier tipo de menú que tengamos, a base de estructuras condicionales o switch case. Dividimos la responsabilidad de crear los diferentes menús en diferentes factorías concretas, pero a la vez homogeneizando todo mediante una interfaz común.

### El Command

<p align="center">
<img src="https://github.com/pablopastormunoz/SistemaRecompensas/blob/master/Modelos/CommandExample.jpg?raw=true">
</p>

La idea del _Command_ es pasar un mensaje como un objeto, y que éste objeto se encargue de hacer una función en concreto. Por tanto, se define una interfaz _Command_ con un método _execute()_. Ésta interfaz será la que se implemente y “haga el trabajo sucio” para que los menús finales no tengan dos responsabilidades, la de mostrarse y la de ejecutar acciones sobre los objetos _Videojuego, DLC, Jugador, y Recompensa_. 

Por tanto, cada menú final tendrá un objeto, de tipo _Command_ (**la interfaz**, no el tipo concreto de _Command_ que implementa) que será el encargado de ejecutar las órdenes.

**Un ejemplo de esto:** Quiero crear un jugador. Llamo al _Menú_C_Jugador_, el cual muestra su display(). El método _createJugador()_ lo que hace internamente es una llamada al objeto _Command_ CreaJugador._execute()_, y es ese objeto de clase _C_Jugador_Command_ el que se encarga de crear al Jugador, obtener los atributos y demás. 

Le quitamos la responsabilidad al menú de trabajar con el objeto, y se la endosamos a su _Command_. **Ayudamos con esto a cumplir el SRP**.

Y para finalizar,** cumplimos también DIP **trazando dependencias hacia las interfaces _iDLC, iVideojuego, iJugador, iRecompensa_ ya que aunque lo que _Command_ va a acabar creando son instancias concretas de los objetos, debemos _depender de las abstracciones, no  de las implementaciones._

Además, cada menú final (último nivel de la jerarquía) tiene su dependencia con el tipo específico de _Command_ que usa y con ningún otro, ya que el resto de tipos no les interesa.

### El Iterador

<p align="center">
<img src="https://github.com/pablopastormunoz/SistemaRecompensas/blob/master/Modelos/IteratorExample.jpg?raw=true">
</p>

La manera estandarizada de recorrer colecciones sin mostrar la representación interna de las mismas es con iteradores. Tener iteradores permite además dividir las responsabilidades, ya que de lo contrario una colección podría encargarse de aglutinar las responsabilidades de almacenamiento y recorrido. En este aspecto, el uso de iteradores **favorece que se cumpla el SRP**.

A su vez, instancias concretas que implementan la interfaz _Iterador_ que hemos definido se encargarán de recorrer las colecciones de objetos diseñadas. Por ejemplo, un objeto _Iterador_Videojuego_ aplicará exclusivamente a un objeto _Coleccion_Videojuego_.

Es cierto que _Java_ ya incorpora su propia librería de clase Iterator para ahorrar todo este trabajo de diseño, pero usarla directamente no implicaba que estuviéramos comprendiendo el patrón, así que hemos diseñado y adaptado la estructura del patrón _Iterador_ a nuestro modelo de clases.

### Clases Modificadas

Ha sufrido una evolución considerable desde la versión primitiva:

* Para empezar, se crean las interfaces para que se dependa de ellas en vez de instancias concretas. Se suben los observadores a las interfaces.
* Se han eliminado los métodos CRUD de todas las clases, ya que se resitúan ahora en los Menús finales
* Se han eliminado las relaciones uno a muchos para limpiar un poco el modelo y que todo esté más claro, y se han adaptado al enunciado en el sentido de que sólo el videojuego debe conocer las recompensas y los DLC’s que tiene. Esto ayuda a simplificar el resto de clases.
* Las clases que eran sólo CR (_DLC, Jugador_) se les ha eliminado los métodos _setters_, puesto que no tienen sentido en el enunciado ni en el modelado ya que una vez creadas no van a cambiar.
* Los nombres de los métodos se han generalizado/simplificado.
* Las clases _Jugador_Videojuego_ y _Jugador_Recompensa_ tienen lugar ahora en las asociaciones, aunque no pueden hacer referencia a las interfaces porque representan las asociaciones de objetos concretos.
* Se añaden las colecciones de objetos al modelo de clases planteado con el fin de almacenar los objetos y dar soporte a los iteradores.


