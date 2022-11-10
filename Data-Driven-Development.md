# ddd
- ddd: Data Driven Development
- Suele ser la estrategia comunmente enseñada para desarrollar web.
- Prioriza el desarrollo de la base de datos necesaria para sustentar el desarrollo.
- Es frecuente que el desarrollo inicie realizando el mantenimiento de las tablas involucradas.
- Más adelante, para cada caso de uso, se empieza determinando primero el conjunto de tablas que permitan resolverlo. Luego, se desarrollan los controladores necesarios para formar las vistas. Y, finalmente, se implementan las vistas que requiere el caso.

## MVC en ddd
- Los modelos son entidades que facilitan el acceso a las tablas.
- Los controladores clásicos organizan las entidades necesarias para publicar directamente las vistas.
- Los controladores REST, organizan las entidades necesarias para publicar un API que pueda ser consumido por aplicaciones web, como páginas SPA.
- Las vistas clásicas son generadas por los controladores y forman parte del servicio.
- Las vistas modernas consumen data del API REST y pueden estar alojadas en cualquier lugar, o ser parte de otras aplicaciones.

## Pros
- La mayoría de desarrolladores conoce este esquema de trabajo y puede adaptarse a él.
- Funciona bien en un ambiente como el académico, cuando el escenario es muy conocido y las reglas del negocio son simples y estables.

## Contras
- No es muy eficiente en el mundo real, cuando el escenario no es conocido o las reglas del negocio son complejas y variables.
  - Para modificar una vista, es necesario modificar primero tablas, modelos, servicios y controladores.
    - Esto crea bastante inercia mental y dificulta hacer ensayos rápidos o plantear innovaciones.
  - Es fácil que el business logic esté desperdigado y repetido entre los controladores, los servicios y los modelos.
    - Eso hace difícil ubicar dónde hacer los cambios para la implementación de cierto comportamiento.
- Dificulta aplicar patrones como la inyección de dependencias.
- Es relativamente fácil introducir entidades que no tienen contraparte en el modelado del problema.

## Alternativas
- [Front First Development](Front-First-Development)
  - Pone el desarrollo del frontend en primer lugar
- [Domain Drive Development](Home#DDD)
  - Pone el modelado del dominio en primer lugar