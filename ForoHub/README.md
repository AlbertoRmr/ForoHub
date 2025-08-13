# ForoHub
Proyecto de ejemplo de un foro con Spring Boot, MySQL y JWT.

## Funcionalidades
- Registro de tópicos
- Listado de tópicos
- Detalle de un tópico por ID
- Actualización y eliminación de tópicos
- Autenticación de usuarios con JWT

## Configuración
1. Configurar base de datos MySQL y actualizar `application.properties`
2. Ejecutar migraciones con Flyway
3. Ejecutar el proyecto con `mvn spring-boot:run`

## Endpoints
- POST /topicos
- GET /topicos
- GET /topicos/{id}
- PUT /topicos/{id}
- DELETE /topicos/{id}
- POST /login (autenticación)