Code challenge #2.

⚡ Code Challenge - Plataforma de Gestión de Recursos Compartidos.

🧠 Descripción General.

Estás desarrollando el backend de una plataforma que permite a distintos usuarios acceder a un recurso compartido de manera controlada.
Cada usuario puede iniciar y detener sesiones de uso sobre dicho recurso, pero la plataforma debe asegurarse de que la capacidad total disponible nunca sea superada. Solo ciertos usuarios podrán visualizar información consolidada sobre las sesiones activas en el sistema.
Tu desafío consiste en diseñar e implementar una API RESTful que permita a los usuarios interactuar con este sistema, cuidando tanto el acceso como la integridad del recurso compartido.

🎯 Objetivos Principales
•	Diseñar el modelo de datos necesario para representar usuarios, sesiones de uso y cualquier otra entidad relevante.
•	Implementar una API RESTful que permita: 
o	Registrarse e iniciar sesión.
o	Iniciar y detener sesiones de uso del recurso.
o	Consultar las sesiones activas (con acceso restringido por tipo de usuario).
•	Implementar una estrategia de autenticación y autorización para proteger los endpoints.
•	Asegurar que la solución sea escalable, limpia y mantenible.

🔄 Lógica del sistema.

Uno de los requisitos fundamentales del sistema es que la capacidad del recurso compartido es limitada. Cada sesión de uso consume una cierta cantidad de esta capacidad (definida por el usuario o el sistema).
Antes de iniciar una nueva sesión, el sistema debe:
•	Evaluar la suma total del consumo actual de las sesiones activas.
•	Verificar si existe capacidad suficiente para aceptar la nueva sesión.
•	Si no hay capacidad disponible, la sesión debe ser rechazada con una respuesta adecuada.
Este comportamiento es crítico para el sistema y debe ser implementado de forma clara, eficiente y testeable.

🌟 Nice to Have
•	Dockerización completa del proyecto (incluyendo base de datos y dependencias).
•	Documentación de la API (Swagger o Postman).
•	Uso de Redis como mecanismo de cache para acelerar la consulta de sesiones activas.
•	Script de datos iniciales (por ejemplo, un usuario admin).

📝 Entregables

•	Repositorio Git con el código fuente (público o privado con acceso compartido).
•	Instrucciones claras en un archivo README.md para levantar y probar el proyecto localmente.
•	Tests unitarios que validen la lógica principal del sistema, especialmente la validación de capacidad al iniciar sesiones.
•	Estructura de proyecto clara y modular, siguiendo buenas prácticas de desarrollo.

