## Lista de tareas

* Meter Unit Tests. Hacer una evaluacion de que framework usar

* Tomar como ejemplo el MemoryStorage implementar un wrapper para ElasticSearchStorage  
Una funcion que se adecue a cada uno de los verbos.  
Hacer factor-out de las operaciones y hacer un Trait  

* Implemnetar Beacon/search  
En Spray requiere que sea un Nested Resource  
Implementar dos sabores de QueryParam  
Uno que responda al search de texto de "description"  
Otro que responda al matcheo de las Señales (que se renombran a Beacons) (este es el complicado)  
Implementar un Ranking custom de Elastic Search para el caso del search por Beacons  

* Investigar el manejo de Chunks para el post request. Streaming en general.  


