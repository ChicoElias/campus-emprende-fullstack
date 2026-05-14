# Campus Emprende Fullstack

Campus Emprende Fullstack es una plataforma fullstack académica orientada a servicios y emprendimientos estudiantiles. Nace desde un proyecto colaborativo de TPY1101 y esta publicación corresponde a una release personal curada para portafolio y entrega EP2. El foco de esta versión es ordenar la evidencia técnica, la configuración y la documentación sin ocultar el estado real del software. No es un sistema listo para producción.

## Estado del proyecto

| Área | Estado |
|---|---|
| Backend validado | 14 tests OK |
| Frontend validado | 8 tests OK |
| Lint | 0 errores / 28 warnings heredados |
| CI/CD | Workflow configurado |
| Producción | No disponible |
| Módulos parciales | ServiceRequest, Report, Admin, OAuth2 |

## Stack

**Backend**
- Java 21
- Spring Boot 3.3.5
- Maven Wrapper
- Spring Security
- Spring Data JPA / Hibernate
- JWT
- PostgreSQL
- H2 para pruebas

**Frontend**
- React 19
- Vite 8
- pnpm 10.22.0
- Redux Toolkit
- Axios
- Tailwind CSS
- Vitest

**DevOps**
- GitHub Actions
- ESLint
- Variables de entorno

## Arquitectura

```text
React/Vite -> API Client -> Spring Boot REST API -> JPA/Hibernate -> Base de datos relacional
```

## Seguridad

- JWT parametrizado por variables de entorno.
- CORS configurable por entorno.
- `UserDTO` no expone password.
- Los archivos `.env` reales están ignorados.
- Se versionan `application-example.yaml` y `.env.example`.
- Existe una alineación inicial con riesgos OWASP.
- Esto no implica certificación legal ni cumplimiento productivo.

## Ejecución local

**Backend**

```powershell
cd Campus-Emprende
.\mvnw.cmd spring-boot:run
```

**Frontend**

```powershell
cd campus-emprende-frontend
corepack prepare pnpm@10.22.0 --activate
corepack pnpm install
corepack pnpm dev
```

## Testing

**Backend**

```powershell
cd Campus-Emprende
.\mvnw.cmd test
.\mvnw.cmd clean verify
```

**Frontend**

```powershell
cd campus-emprende-frontend
corepack prepare pnpm@10.22.0 --activate
corepack pnpm install --frozen-lockfile
corepack pnpm lint
corepack pnpm build
corepack pnpm test
```

Resultados conocidos:
- Backend: 14 tests OK.
- Frontend: 8 tests OK.
- Lint frontend: 0 errores / 28 warnings heredados.
- Build backend y frontend: OK.

## CI/CD

El repositorio incluye un workflow de GitHub Actions para validación fullstack. Las validaciones locales de backend y frontend fueron ejecutadas correctamente.

## Documentación

- `docs/academic/`
- `docs/diagrams/`
- `docs/academic/delivery-template/`
- `docs/academic/evidence/ev2/`

## Roadmap

- Resolver los warnings heredados de ESLint.
- Completar los módulos parciales.
- Cerrar OAuth2.
- Dockerizar el entorno local.
- Preparar un despliegue cloud referencial.
- Validar UX con SUS.

## Autor y origen

**Release personal:** Elías Delgado Manríquez  
**Origen:** proyecto académico colaborativo TPY1101
