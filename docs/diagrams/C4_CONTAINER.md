# C4 Container - Campus Emprende

```mermaid
flowchart LR
    user["Estudiante / Administrador"]
    browser["Navegador"]
    frontend["Frontend React + Vite"]
    api["Backend Spring Boot API REST"]
    db[("PostgreSQL")]
    mail["Java Mail Sender / SMTP"]
    swagger["Swagger UI"]
    actions["GitHub Actions"]

    user --> browser
    browser --> frontend
    frontend -->|"Axios / JSON / JWT"| api
    api -->|"JPA / Hibernate"| db
    api -->|"SMTP"| mail
    api --> swagger
    actions -->|"mvnw test"| api
    actions -->|"pnpm lint/build/test"| frontend
```
