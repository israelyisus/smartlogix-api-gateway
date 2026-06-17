# SmartLogix — api-gateway

Punto de entrada único para todas las peticiones del frontend. Centraliza la validación de tokens JWT y enruta las peticiones al microservicio correspondiente.

## Tecnologías

- Java 17
- Spring Boot 3.5.14
- Spring Cloud Gateway (WebFlux)
- JJWT (validación de tokens)

## Funcionalidad principal

El API Gateway no implementa lógica de negocio. Su responsabilidad es:

1. Recibir todas las peticiones del frontend en `http://localhost:8080`.
2. Validar el token JWT en el header `Authorization` (excepto en rutas públicas como login y registro).
3. Enrutar la petición al microservicio correspondiente según la ruta solicitada.
4. Aplicar configuración CORS centralizada para todo el sistema.

## Requisitos

- Java 17 (JDK)
- Maven (incluido como `mvnw`)
- Los microservicios backend corriendo (recomendado usar Docker Compose desde el repositorio principal)

## Configuración de rutas

Las rutas se definen en `application.yml` usando `spring.cloud.gateway.server.webflux.routes`:

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: ms-usuarios
              uri: http://ms-usuarios:8084
              predicates:
                - Path=/api/auth/**
            - id: ms-inventario
              uri: http://ms-inventario:8081
              predicates:
                - Path=/api/inventario/**
            - id: ms-pedidos
              uri: http://ms-pedidos:8082
              predicates:
                - Path=/api/pedidos/**
            - id: ms-envios
              uri: http://ms-envios:8083
              predicates:
                - Path=/api/envios/**
```

## Instalación y ejecución

```bash
./mvnw clean install
./mvnw spring-boot:run
```

El Gateway queda disponible en `http://localhost:8080`.

## Cómo probarlo

Todas las peticiones del frontend y de la colección Postman pasan por este Gateway. Por ejemplo:

```
POST http://localhost:8080/api/auth/login
GET  http://localhost:8080/api/inventario/productos
POST http://localhost:8080/api/pedidos
```

El Gateway valida el JWT y reenvía la petición al microservicio real sin que el cliente necesite conocer los puertos internos de cada servicio.

## Estructura del proyecto

```
api-gateway/
├── src/main/java/com/smartlogix/gateway/
│   ├── filter/         AuthFilter (valida JWT)
│   ├── security/         JwtUtil
│   └── config/             Configuración CORS
├── src/main/resources/
│   └── application.yml    Definición de rutas
├── Dockerfile
└── pom.xml
```
