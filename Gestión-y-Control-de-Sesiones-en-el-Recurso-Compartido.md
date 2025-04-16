Título de la Épica
Gestión y Control de Sesiones en el Recurso Compartido
________________________________________
Contexto y Objetivo
La plataforma permitirá a los usuarios iniciar y detener sesiones de uso sobre un recurso compartido, garantizando que la capacidad total del recurso nunca sea superada. Además, ofrecerá información consolidada sobre las sesiones activas para los usuarios con roles privilegiados (p. ej., administradores). La épica tiene como objetivo cubrir:
•	El registro e inicio de sesión para autenticar a los usuarios.
•	La gestión eficiente y en tiempo real de las sesiones, respetando los límites de capacidad.
•	La consulta de sesiones activas solo por usuarios autorizados, protegiendo la información sensible.
________________________________________
Descripción Narrativa
Imagina que eres un usuario regular que necesita acceder a una impresora 3D compartida en el laboratorio de innovación. Al ingresar a la plataforma, debes poder registrarte y, posteriormente, iniciar sesión de forma segura. Una vez autenticado, inicias una sesión para usar la impresora; el sistema verifica que haya suficiente capacidad disponible para tu proceso. Durante la sesión, se reserva el recurso y se actualizan los indicadores de capacidad en tiempo real. Cuando terminas, detienes tu sesión y el sistema libera la capacidad para que otros usuarios puedan utilizar el recurso sin inconvenientes.
Por otro lado, como administrador o usuario con privilegios, necesitas tener una visión consolidada de todas las sesiones activas. Esto te permite identificar si en algún momento la suma de recursos consumidos se acerca al límite o si hay algún comportamiento irregular que deba investigarse. Todo el proceso se realiza mediante una API RESTful robusta, escalable y segura, que garantiza que no se exceda la capacidad compartida y que la información se maneje de forma confiable.
________________________________________
Historias de Usuario y Tareas Relacionadas
1. Usuario Regular
•	Historia 1:
Como usuario, quiero poder registrarme en la plataforma para poder acceder a las funcionalidades del sistema de forma segura.
Tareas:
o	Diseño e implementación de endpoint /auth/register.
o	Validación y almacenamiento seguro de credenciales (contraseñas encriptadas).
o	Confirmación de registro mediante email o notificación interna (opcional).
•	Historia 2:
Como usuario, quiero iniciar sesión utilizando mis credenciales para obtener un token de autenticación (JWT) y acceder a mis funcionalidades permitidas.
Tareas:
o	Implementación del endpoint /auth/login.
o	Emisión de JWT y configuración de políticas de vencimiento.
•	Historia 3:
Como usuario, quiero iniciar una sesión de uso del recurso para poder utilizarlo sin afectar a otros usuarios, siempre que exista capacidad disponible.
Tareas:
o	Endpoint /sesiones/iniciar con validación de capacidad.
o	Implementación de mecanismos de bloqueo y transacciones para evitar condiciones de carrera.
o	Notificación al usuario en caso de que la capacidad no sea suficiente.
•	Historia 4:
Como usuario, quiero detener mi sesión de uso una vez finalizado el proceso para liberar la capacidad y registrar el final de mi sesión.
Tareas:
o	Endpoint /sesiones/detener validando la propiedad de la sesión o permiso de administrador.
o	Actualización del estado de la sesión y la capacidad del recurso en la base de datos.
2. Administrador
•	Historia 5:
Como administrador, quiero consultar todas las sesiones activas para monitorizar el uso del recurso compartido y anticipar posibles saturaciones o problemas.
Tareas:
o	Endpoint /sesiones/activas restringido mediante roles.
o	Agregación y presentación de datos en formato claro (p. ej.: lista con información de usuario, tiempos, y recursos consumidos).
o	Implementación de mecanismos de filtrado y paginación si es necesario.
________________________________________
Criterios de Aceptación
Para considerar la épica como completada, se deben cumplir los siguientes criterios en cada historia:
1.	Autenticación y Registro:
o	Los endpoints /auth/register y /auth/login deben estar protegidos y validar correctamente los datos de entrada.
o	Las contraseñas deben almacenarse en forma cifrada usando métodos robustos (p.ej., bcrypt o Argon2).
2.	Gestión de Sesiones:
o	Al iniciar una sesión, el sistema debe comprobar que la suma de recursos consumidos (incluyendo la nueva sesión) no exceda la capacidad total del recurso.
o	El proceso de inicio y detención de sesión debe realizarse de forma atómica mediante transacciones para evitar condiciones de carrera.
o	Si no hay capacidad suficiente, se debe devolver un error controlado (por ejemplo, HTTP 409 Conflict) con un mensaje claro.
3.	Acceso Restringido:
o	Solo los usuarios autenticados pueden iniciar o detener sus propias sesiones.
o	La consulta de sesiones activas está restringida a administradores, validado a través del token JWT y comprobación del rol.
4.	Escalabilidad y Mantenibilidad:
o	La arquitectura de la solución debe ser modular, permitiendo el desacoplamiento de la lógica de negocio, controladores y acceso a datos.
o	La API debe estar documentada (por ejemplo, mediante Swagger/OpenAPI) para facilitar el mantenimiento y la integración con otros sistemas.
o	Se deben implementar pruebas unitarias e integrales para cubrir los casos críticos de inicio/detención de sesión.
________________________________________
Conclusión
Esta épica abarca la funcionalidad completa requerida para la gestión de sesiones en un recurso compartido, cubriendo desde el registro y autenticación de usuarios, hasta la implementación de endpoints protegidos para el manejo en tiempo real de los recursos. Al cumplir todos los criterios de aceptación, se garantiza una solución robusta, segura y escalable, permitiendo a la plataforma satisfacer las demandas de un entorno con múltiples usuarios y sesiones concurrentes.

