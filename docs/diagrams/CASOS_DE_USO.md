# Casos de Uso

```mermaid
flowchart TB
    student["Estudiante"]
    admin["Administrador"]
    mail["Sistema de correo"]
    oauth["Proveedor OAuth2"]

    subgraph plataforma["Campus Emprende"]
        register["Registrarse"]
        verify["Verificar correo"]
        login["Iniciar sesion"]
        recover["Recuperar contrasena"]
        profile["Gestionar perfil"]
        publish["Publicar servicio"]
        manageService["Editar / eliminar servicio"]
        request["Solicitar servicio"]
        review["Crear review"]
        comment["Publicar comentario"]
        report["Reportar contenido"]
        moderate["Moderar contenido"]
        users["Gestionar usuarios"]
        oauthLogin["Login OAuth2 en evolucion"]
    end

    student --> register
    student --> login
    student --> recover
    student --> profile
    student --> publish
    student --> manageService
    student --> request
    student --> review
    student --> comment
    student --> report
    admin --> moderate
    admin --> users
    mail --> verify
    oauth --> oauthLogin
```
