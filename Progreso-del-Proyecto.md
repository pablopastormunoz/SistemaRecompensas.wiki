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