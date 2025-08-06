# java-sprint-security-base

Proyecto base para crear microservicios web con Java Spring Boot. 
Actualmente incluye un microservicio de autenticación que soporta inicio de sesión con OAuth2 utilizando proveedores como Google y Facebook.

## Módulos

- **auth-service**: servicio encargado de gestionar la autenticación de usuarios mediante OAuth2.

## Requisitos

- Java 17
- Maven 3.8+

## Ejecución

Define las credenciales de los proveedores OAuth2 como variables de entorno:

```bash
export GOOGLE_CLIENT_ID=tu_client_id
export GOOGLE_CLIENT_SECRET=tu_client_secret
export FACEBOOK_CLIENT_ID=tu_client_id
export FACEBOOK_CLIENT_SECRET=tu_client_secret
```

Compila y ejecuta el microservicio:

```bash
mvn -pl auth-service spring-boot:run
```

Accede a `http://localhost:8080` y elige un proveedor para iniciar sesión.

## Próximos pasos

Este repositorio está preparado para incorporar nuevos microservicios y componentes como API Gateway, balanceo de carga y despliegue en contenedores para lograr una arquitectura escalable.
