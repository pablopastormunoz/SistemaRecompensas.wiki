# _25 de Enero de 2019_

Se ha implementado una TestSuite de JUnit con diversas pruebas sobre el código. Probándolas sobre Eclipse funcionan correctamente. He configurado la ejecución automática en Travis mediante un fichero _build.xml_ de Ant que Eclipse puede generar automáticamente para ahorrarnos trabajo. Además, se ha incluido una carpeta _lib_ dentro del proyecto con las librerías de JUnit 4.12, ya que Ant las necesita en Travis de forma local para poder ejecutar las pruebas.

Con esto doy por concluido el trabajo en el proyecto. Ha faltado tiempo para pasar la implementación en memoria a una versión persistente, pero estoy contento con el trabajo realizado. Creía que iba a conseguir bastante menos con el tiempo que me quedaba.

## Listado de Cambios Pendientes (Para cumplir todos los puntos del guión de prácticas)

* Aplicar una base de datos a la implementación en memoria para volverla persistente.

# _24 de Enero de 2019_

Sobrevivimos a base de café y no dormir, pero pese a los retrasos conseguimos tener una versión implementada y operativa del proyecto. Compilarlo no resulta complicado, el proyecto está desarrollado bajo _Eclipse_, y he subido al repositorio directamente la carpeta _workspace_ sobre la que he trabajado.

Los retrasos han sido básicamente por falta de bagaje en el lenguaje _Java_ debido a la necesidad de aplicar funciones que no conocía, y más concretamente con las estadísticas, debido a que la manera de organizar los datos que se ha aplicado complicaba un poco obtener los datos que necesitaba para cumplir con esta parte del proyecto. Nada que un poco más de tiempo no arreglase.

De hecho, esperaba tener que modificar mucho más del nuevo modelado conforme fuera codificando pero no ha sido así. Imagino que es lo que DSS trata de enseñarte, que gastar tiempo en plantear un buen diseño acaba ahorrándote tiempo, trabajo y quebraderos de cabeza después.

El único cambio de importancia en el modelado fue eliminar de la interfaz _Coleccion_ los métodos encargados de añadir, eliminar y obtener elementos de las colecciones. Esto se debió a que inicialmente puse que dichos métodos recibirían un parámetro de tipo _Object_ en la interfaz, lo cual me obligaba a redefinir métodos con parámetros de tipo _Object_ en las colecciones concretas, algo que no tiene ningún sentido puesto que conocemos perfectamente el tipo de dato con el que cada colección va a trabajar. Por tanto, recolocamos sus métodos en cada una de las colecciones concretas.

Otro cambio de menor importancia fue el de modificar el nombre de la interfaz _Iterator_ a _Iterador_. El motivo es que, aunque he diseñado el Patrón Iterator para las colecciones de objetos, también estoy usando la propia interfaz _Iterator_ de Java para recorrer colecciones propias del lenguaje, como son las _List_, y me originaba errores en el compilado al tener ambas el mismo nombre.

El patrón _Command_ toma con este diseño un peso considerable, teniendo en cuenta que se encarga ahora de prácticamente toda la funcionalidad de la aplicación. Quizás hubiera estado bien aplicar una Factoría al _Command_ encargado de crear los objetos, pero como leí que el _FactoryMethod_ tiene sentido usarlo cuando queremos generar distintos subtipos de objetos de un tipo determinado, decidí aplicarlo mejor en la creación de menús. Porque un _Videojuego_, un _DLC_ o un _Jugador_ en el dominio del problema son objetos que comparten relaciones entre sí, pero no pertenecen a una misma familia de objetos.

Con esto, todavía faltaría trabajo por terminar. Queda pendiente de momento implementar las pruebas para _JUnit_ y integrarlas en _Travis CI_, que espero me de tiempo a hacerlo de aquí a mañana. Y faltaría estudiar cómo poder mapear los objetos a tablas en una base de datos en _Java_, para poder recuperar el estado de la información al cerrar y volver a abrir el programa. Pero no me va a dar tiempo a hacer tanto de aquí a mañana.

## Listado de Cambios Pendientes (Para cumplir todos los puntos del guión de prácticas)

* Implementar pruebas para JUnit que sean ejecutadas sobre el código con Travis CI.
* Aplicar una base de datos a la implementación en memoria para volverla persistente.

# _22 de Enero de 2019_

Hoy se ha llevado a cabo un gran avance en el proyecto, aunque aún queda bastante trabajo de cara a la entrega. 

Empezamos por un traslado de todo el proyecto a este nuevo repositorio, incluyendo el código (aún pendiente de reimplementar) y la actualización de la Wiki.

Se generó una página de _Planificación_ en la que pueden seguirse los hitos del proyecto desde su inicio, y en la que se seguirán marcando los pasos a dar.

Se sincronizó el repositorio con Travis CI, de manera que todo quede preparado para cuando sean incluidas las pruebas. Dió un poco de trabajo hacer que esto funcionara por elfichero _build.xml_, pero se acabó solucionando.

Se ha terminado y presentado una nueva versión del modelado UML con patrones, y se han actualizado las _Justificaciones_ de los cambios en la Wiki para que no se pierda el planteamiento que tenemos del proyecto.

Ha sido un día largo...pero productivo!

# _14 de Enero de 2019_

Puedo decir que el modelado con patrones propuesto en un principio lo considero correcto, y se mantiene más o menos estable, aunque sigue siendo susceptible a cambios. 

No puedo decir lo mismo de la codificación, la cual se encuentra en un estado esquemático y "en pañales". La coexistencia de este proyecto con otros de otras asignaturas que tenían una fecha de entrega más temprana así como la propia extensión del mismo han provocado que haya tenido que priorizar y retrasar su codificación en pos del resto hasta el 9 de enero, con lo que he hecho prácticamente lo que he podido en el tiempo que me quedaba para dedicarle.

El código del proyecto, como digo, está en un estado esquemático. Faltan muchas cosas por definir, muchas por modificar, y muchas otras por conectar y replantear para que compile y todo tenga sentido. Sólo considero que tiene utilidad para ver si he comprendido a lo largo del curso el funcionamiento de los patrones y cómo deberían implementarse e interaccionar para hacer un diseño correcto que satisfaga los principios _SOLID_. El contenido de cada uno de los métodos está hecho con prisa y es claramente criticable y corregible, pero no dispongo del tiempo para codificarlo como debe ser.

Aun no habiendo podido cumplir los objetivos de la práctica, considero que los contenidos de DSS me han servido muchísimo. Más concretamente, aportan una visión de la programación que hasta el momento ninguna otra asignatura me había aportado.

Me ha ayudado a comprender la necesidad real de un buen diseño base en el desarrollo de un proyecto de carácter medio-grande, así como la importancia del uso de las interfaces (algo que curiosamente cuando aprendes a programar 'en serio' ni te comentan) y espero poder demostrar todo lo aprendido en el próximo examen de Febrero.

_Pablo_

## Listado de Cambios Pendientes (Para conseguir la Implementación con Memoria)

* Reajustar los parámetros de las factorías concretas, y generar correctamente sus constructores.
* Generar los constructores de los menús, rellenando las listas de hijos con los submenús concretos que necesitan mediante uso de las factorías.
* Modificar las estructuras de las colecciones de datos para que dependan de la clase List, en vez de vectores concretos
* Debido a lo anterior, reajustar los iteradores
* Reajustar las estructuras switch de los menús para que tengan capacidad de retroceder (usando el parámetro _iMenu_ Parent)
* Reajustar las clases Recompensa y DLC para asociarlas al Videojuego
* Terminar de implementar los submenús de estadísticas que quedaron vacíos
* Reajustar las clases de objetos que usaban tipos enumerados para que realmente los usen
* Añadir métodos que están en el código pero no en el modelo, y modificar los métodos de Jugador_Videojuego y Jugador_Recompensas para que coincidan en el modelo y en el código.
* Reajustar los Command concretos, para que hagan lo que deben hacer con los parámetros que necesitan
* Comprobar todo el código, y reestructurar los archivos del proyecto para aportar mayor claridad
* Lograr que compile

## Listado de Cambios Pendientes (Para conseguir la Implementación con Base de Datos)

* Plantear un sistema de Base de Datos en Java para las colecciones diseñadas, codificarlo correctamente y hacer que funcione (no he hecho esto nunca en Java, en ninguna asignatura, era nuevo para mí)

## Listado de Cambios Pendientes (Para conseguir cumplir los objetivos)

* Implementar las pruebas
* Integrar el proyecto con Travis CI (no soy administrador del repositorio, por lo que no pude hacerlo)