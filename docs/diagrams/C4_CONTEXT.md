# C4 Context - Campus Emprende

```mermaid
flowchart LR
    student["Estudiante<br/>Publica, solicita, comenta y evalua servicios"]
    admin["Administrador<br/>Modera usuarios, servicios y reportes"]
    system["Campus Emprende<br/>Plataforma web para servicios estudiantiles"]
    mail["Servicio de correo<br/>Verificacion y recuperacion de cuenta"]
    oauth["Proveedor OAuth2<br/>Login social en evolucion"]
    github["GitHub<br/>Repositorio y CI/CD"]

    student -->|"usa desde navegador"| system
    admin -->|"gestiona y modera"| system
    system -->|"envia correos"| mail
    system -->|"integra autenticacion social"| oauth
    github -->|"valida cambios con pipeline"| system
```
