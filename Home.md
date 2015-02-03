Lista de tareas

* Meter Unit Tests.
** Hacer una evaluacion de que framework usar

* Tomar como ejemplo el MemoryStorage implementar un wrapper para ElasticSearchStorage
** Una funcion que se adecue a cada uno de los verbos.
** Hacer factor-out de las operaciones y hacer un Trait

* Hacer el siguiente renaming
** Beacon --> Location
** Signal --> Beacon
** case class Location(id: UUID, name: String, description: String, status: String, signals: List[Beacon] = List[Beacon]())
** case class Beacon(ssid: String, level: Int)
*** Hay un pullrequest pendiente con estos cambios y algunos mas.

* Implemnetar Beacon/search
** En Spray requiere que sea un Nested Resource
** Implementar dos sabores de QueryParam
*** Uno que responda al search de texto de "description"
*** Otro que responda al matcheo de las Señales (que se renombran a Beacons) (este es el complicado)
** Implementar un Ranking custom de Elastic Search para el caso del search por Beacons

* investigar el manejo de Chunks para el post request. Streaming en general.


