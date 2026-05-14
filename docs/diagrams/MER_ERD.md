# MER / ERD

```mermaid
erDiagram
    USER ||--o| PROFILE : has
    USER ||--o{ SERVICE_LISTING : publishes
    USER ||--o{ SERVICE_REQUEST : requests
    USER ||--o{ REVIEW : writes
    USER ||--o{ COMMENT : writes
    USER ||--o{ REPORT : creates
    USER ||--o{ EMAIL_VERIFICATION_TOKEN : owns
    USER ||--o{ PASSWORD_RESET_TOKEN : owns
    SERVICE_LISTING ||--o{ SERVICE_REQUEST : receives
    SERVICE_LISTING ||--o{ REVIEW : has
    SERVICE_LISTING ||--o{ COMMENT : has

    USER {
        long id
        string email
        string password_hash
        string full_name
        string role
        boolean verified
    }

    PROFILE {
        long id
        string bio
        string location
        string phone
    }

    SERVICE_LISTING {
        long id
        string title
        string description
        string category
        string status
    }

    SERVICE_REQUEST {
        long id
        string status
        datetime created_at
    }

    REVIEW {
        long id
        int rating
        string comment
    }

    COMMENT {
        long id
        string content
    }

    REPORT {
        long id
        string reason
        string status
        string target_type
    }

    EMAIL_VERIFICATION_TOKEN {
        long id
        string token
        datetime expires_at
    }

    PASSWORD_RESET_TOKEN {
        long id
        string token
        datetime expires_at
    }
```

Nota: los nombres reflejan el modelo conceptual observado en el backend. Ajustar nombres exactos de columnas si se exporta desde la base de datos real.
