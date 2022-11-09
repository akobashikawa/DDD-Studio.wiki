## Idea
- Involucrar las partes costosas del backend tan tarde como sea posible.
- Para prototipar rápido, se puede empezar por el frontend, y que cuando requiera datos use datos estáticos o hardcodeados.
- Una vez que se valida el frontend, se puede proceder a implementar el backend.
- En lugar de implementar el backend desde las tablas, con ddd, es posible implementarlo desde el controller, pasando luego a los servicios.

## Arquitextura Hexagonal
- La idea es organizar el código de modo que el código costoso permanezca lo más estable posible y se usen adaptadores para permitirle actuar en diversos escenarios.
- La capa de servicios implementa el business logic.
- La capa de controladores comunica los servicios con el mundo web.
- La capa de acceso a datos comunica los servicios con el storage.
- Cada capa se puede probar de manera independiente, mockeando sus dependencias.
  - El frontend se puede probar con un controlador mockeado que devuelva un json estático
  - Un controlador se puede probar con servicios mockeados que devuelvan estructuras estáticas

## Pros
- Permite realizar más agilmente propuestas al usuario final. Si la propuesta es rechazada, solamente se descarta el trabajo en el frontend, ya que aún no se ha involucrado al backend.
- Permite probar más agilmente los controladores.
- Permite probar más agilmente los servicios.
- Permite desarrollar código más confiable y documentado.

## Contras
- Requiere más disciplina para mantener las capas separadas y testables.

## Alternativas
- [Data Driven Development](Data-Driven-Development)
- [Domain Driven Development](Home#DDD)