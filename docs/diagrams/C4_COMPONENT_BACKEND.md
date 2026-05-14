# C4 Component Backend - Spring Boot

```mermaid
flowchart TB
    client["Frontend Axios Client"]
    security["Spring Security + JwtValidator"]
    controllers["Controllers REST"]
    handler["GlobalExceptionHandler"]
    services["Services"]
    mappers["Mappers / DTOs"]
    repositories["Repositories JPA"]
    db[("PostgreSQL / H2 test")]
    mail["Email Service"]
    swagger["Swagger/OpenAPI"]

    client --> security
    security --> controllers
    controllers --> services
    controllers --> handler
    services --> mappers
    services --> repositories
    repositories --> db
    services --> mail
    swagger --> controllers
```
