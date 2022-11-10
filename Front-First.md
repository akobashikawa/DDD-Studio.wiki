## Idea
- Involucrar las partes costosas del backend tan tarde como sea posible.
- Requiere una arquitectura como [[MVC]] y [Arquitectura Hexagonal](Arquitectura-Hexagonal), para separar las capas y poder hacer pruebas usando mockup de las otras capas.
- Para prototipar rápido, se puede empezar por el frontend, y que cuando requiera datos use datos estáticos o hardcodeados.
- Una vez que se valida el frontend, se puede proceder a implementar el backend.
- En lugar de implementar el backend desde las tablas, como se hace en ddd, se hace desde el controller, pasando luego a los servicios.

## Pros
- Permite realizar más agilmente propuestas al usuario final. Si la propuesta es rechazada, solamente se descarta el trabajo en el frontend, ya que aún no se ha involucrado al backend.
- Permite probar más agilmente los controladores.
- Permite probar más agilmente los servicios.
- Permite desarrollar código más confiable y documentado.

## Contras
- Requiere más disciplina para mantener las capas separadas y testables.
