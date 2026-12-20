# Spring Boot Microservices Lab

A Java 17 learning project exploring service discovery, API gateways, independent services and inter-service communication.

## Architecture

| Module | Responsibility | Spring Boot |
| --- | --- | --- |
| service-reg | Eureka service registry | 3.2.2 |
| api-gateway | Spring Cloud Gateway, security, Eureka client | 2.7.17 |
| hotel-service | Hotel data service, JPA and PostgreSQL | 2.7.17 |
| ratings | Ratings service, MongoDB and Actuator | 2.7.17 |
| user-service | User data service, MySQL and OpenFeign | 2.7.17 |

The modules are independent Maven projects. The repository name reflects its original learning goal; the current modules use mixed Spring Boot versions.

## Local setup

1. Install JDK 17 and Maven (or use the included Maven wrappers).
2. Provision PostgreSQL, MySQL and MongoDB as required by the respective service.
3. Review each module's application configuration and supply local database and authentication settings. Never commit credentials.
4. Start the registry first, then the data services, then the gateway.

From each module directory:
    
    ./mvnw spring-boot:run

On Windows use `mvnw.cmd spring-boot:run`.

## Verification

Run `./mvnw test` in each module. End-to-end startup requires compatible Spring Cloud versions, local databases and service configuration. This README documents the existing module structure; compatibility and runtime behavior have not been revalidated.

## Next steps

- Align Spring Boot and Spring Cloud versions across modules.
- Document API contracts and example requests.
- Add repeatable local infrastructure and integration tests.
