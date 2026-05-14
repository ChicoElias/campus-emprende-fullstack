# DFD Datos Personales

```mermaid
flowchart LR
    usuario["Usuario"]
    frontend["Frontend React"]
    auth["AuthController / AuthService"]
    profile["ProfileController / ProfileService"]
    services["Servicios, comentarios, reviews y reportes"]
    db[("Base de datos relacional")]
    mail["Servicio de correo"]
    jwt["JWT"]

    usuario -->|"email, password, nombre"| frontend
    frontend -->|"registro/login"| auth
    auth -->|"hash password, usuario, tokens"| db
    auth -->|"token verificacion / reset"| mail
    auth -->|"JWT"| jwt
    frontend -->|"JWT"| profile
    profile -->|"datos perfil"| db
    frontend -->|"contenido del servicio / review / reporte"| services
    services --> db
```

Notas:
- No publicar passwords reales ni tokens reales.
- Los datos personales requieren finalidad, proporcionalidad, seguridad y transparencia.
- Este DFD es base academica, no una certificacion de cumplimiento legal.
