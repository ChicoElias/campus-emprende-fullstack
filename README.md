# Campus Emprende Fullstack

[![Java](https://img.shields.io/badge/Java-21-blue)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.5-brightgreen)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19-61dafb)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646cff)](https://vite.dev/)
[![CI](https://img.shields.io/badge/CI-GitHub%20Actions-black)](.github/workflows/ci.yml)
[![Tests](https://img.shields.io/badge/tests-22%20passing-success)](#metricas-tecnicas)

Campus Emprende Fullstack es una aplicacion web para organizar servicios entre estudiantes, mejorar la trazabilidad de solicitudes y convertir actividad academica real en evidencia profesional defendible.

El proyecto nace desde un trabajo academico colaborativo de TPY1101. Esta version corresponde a una preparacion personal de release realizada por **Elias Delgado Manriquez**, enfocada en seguridad de configuracion, pruebas, CI/CD, documentacion tecnica y estructura de entrega. No se presenta como software listo para produccion.

## Problema que resuelve

Los servicios estudiantiles suelen coordinarse de manera informal mediante grupos o mensajes directos. Eso dificulta la moderacion, la trazabilidad y la construccion de evidencia verificable. Campus Emprende propone un flujo controlado para publicar servicios, solicitarlos, comentar, evaluar y reportar contenido dentro de una comunidad estudiantil.

## Estado del proyecto

| Area | Estado | Evidencia |
|---|---|---|
| Backend | Validado | Maven Wrapper, Spring Boot, 14 tests OK |
| Frontend | Validado | pnpm, Vite, build OK, 8 tests OK |
| CI/CD | Configurado | `.github/workflows/ci.yml` |
| Seguridad/configuracion | Mejorada | variables de entorno, DTO sin password, CORS configurable |
| ServiceRequest | Parcial | modulo conectado con brechas funcionales |
| Report | Parcial | flujo base disponible, requiere cierre funcional |
| Admin | Parcial | gestion basica disponible, requiere consolidacion |
| OAuth2 | En evolucion | integracion no cerrada para release |
| Produccion | No disponible | no hay despliegue cloud productivo |

## Funcionalidades principales

- Registro, login, verificacion de correo, recuperacion y restablecimiento de contrasena.
- Sesion con JWT y rutas protegidas por rol.
- Perfil de usuario y actualizacion de informacion.
- Creacion, listado, detalle, edicion y eliminacion de servicios.
- Reviews y comentarios asociados a usuarios o servicios.
- Reportes y administracion en estado parcial.
- Swagger/OpenAPI para inspeccion de endpoints.

## Stack tecnologico

**Backend**
- Java 21
- Spring Boot 3.3.5
- Spring Security
- Spring Data JPA / Hibernate
- JWT
- Java Mail Sender
- PostgreSQL
- H2 para perfil de pruebas
- Springdoc OpenAPI
- Maven Wrapper

**Frontend**
- React 19
- Vite 8
- Redux Toolkit
- React Router DOM
- Axios
- Tailwind CSS
- shadcn/ui
- Radix UI
- Vitest + Testing Library
- pnpm

**DevOps y calidad**
- GitHub Actions
- ESLint
- tests backend y frontend
- configuracion por variables de entorno

## Arquitectura general

```text
React/Vite SPA -> Axios API Client -> Spring Boot REST API -> JPA/Hibernate -> PostgreSQL
                                      |
                                      +-> JWT / Spring Security
                                      +-> Java Mail Sender
                                      +-> Swagger/OpenAPI
```

El backend mantiene una arquitectura por capas: `Controller -> Service -> Repository -> Database`. El frontend concentra el acceso HTTP en `campus-emprende-frontend/src/api/client.js` y consume la API REST mediante modulos por dominio.

## Seguridad y privacidad

- JWT parametrizado por entorno mediante `JWT_SECRET` y `JWT_EXPIRATION_MS`.
- CORS configurable mediante `APP_CORS_ALLOWED_ORIGINS`.
- `UserDTO` no expone password.
- Errores globales normalizados sin stacktrace expuesto al cliente.
- Secretos retirados de configuracion versionada.
- `.env` reales ignorados y ejemplos seguros versionados.
- Alineacion inicial con riesgos OWASP Top 10: control de acceso, configuracion segura, autenticacion e integridad.
- Consideracion inicial de Ley 19.628 y Ley 21.719. Esto no equivale a certificacion legal ni cumplimiento completo de produccion.

## Metricas tecnicas

| Metrica | Resultado |
|---|---:|
| Tests backend | 14 OK |
| Tests frontend | 8 OK |
| Tests totales | 22 OK |
| Lint frontend | 0 errores / 28 warnings heredados |
| Build backend | OK |
| Build frontend | OK |
| CI/CD | workflow fullstack configurado |
| Commits tecnicos base | 8 sobre `origin/main` |
| Commits de preparacion release | 2 antes de esta pasada |

## Estructura del repositorio

```text
Campus-Emprende/              Backend Spring Boot
campus-emprende-frontend/     Frontend React + Vite
docs/                         Documentacion tecnica y academica
EP_TPY1101_GRUPO_SECCION/     Estructura ordenada para entrega academica
Entrega_EV2_TPY1101_Grupo8/   Evidencia EV2 historica preservada
```

## Instalacion y ejecucion

**Backend**

1. Instalar Java 21.
2. Revisar `Campus-Emprende/src/main/resources/application-example.yaml`.
3. Configurar variables de entorno reales en la maquina local.
4. Ejecutar:

```powershell
$env:JAVA_HOME="C:\Program Files\Java\jdk-21.0.10"
cd Campus-Emprende
.\mvnw.cmd spring-boot:run
```

**Frontend**

1. Crear `campus-emprende-frontend/.env` desde `.env.example`.
2. Ejecutar:

```powershell
cd campus-emprende-frontend
corepack prepare pnpm@10.22.0 --activate
corepack pnpm install
corepack pnpm dev
```

URLs locales:
- Frontend: `http://localhost:5173`
- Backend: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger-ui.html`

## Variables de entorno

Backend:
- `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`
- `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`
- `JWT_SECRET`, `JWT_EXPIRATION_MS`
- `OAUTH_GITHUB_CLIENT_ID`, `OAUTH_GITHUB_CLIENT_SECRET`
- `FRONTEND_BASE_URL`, `APP_CORS_ALLOWED_ORIGINS`
- `APP_BOOTSTRAP_ADMIN_ENABLED`, `APP_BOOTSTRAP_ADMIN_EMAIL`, `APP_BOOTSTRAP_ADMIN_PASSWORD`, `APP_BOOTSTRAP_ADMIN_FULL_NAME`

Frontend:
- `VITE_API_BASE_URL`
- `VITE_CLOUDINARY_CLOUD_NAME`
- `VITE_CLOUDINARY_UPLOAD_PRESET`

Archivos de referencia:
- `Campus-Emprende/src/main/resources/application-example.yaml`
- `campus-emprende-frontend/.env.example`

## Testing

Backend:

```powershell
$env:JAVA_HOME="C:\Program Files\Java\jdk-21.0.10"
cd Campus-Emprende
.\mvnw.cmd test
.\mvnw.cmd clean verify
```

Frontend:

```powershell
cd campus-emprende-frontend
corepack prepare pnpm@10.22.0 --activate
corepack pnpm install --frozen-lockfile
corepack pnpm lint
corepack pnpm build
corepack pnpm test
```

## CI/CD

El workflow `.github/workflows/ci.yml` ejecuta validacion fullstack en GitHub Actions:
- backend con Java 21 y Maven Wrapper;
- frontend con Node 22, Corepack, pnpm, lint, build y tests.

No existe deployment automatizado. El pipeline actual es de validacion, no de entrega productiva.

## Documentacion academica

La evidencia para TPY1101 EP2 esta organizada en:
- `docs/academic/`: informe base, PPT base, defensa oral, metricas y checklist de rubrica.
- `docs/diagrams/`: C4, DFD, ERD, CI/CD y casos de uso en Mermaid.
- `EP_TPY1101_GRUPO_SECCION/`: estructura solicitada para entrega por link.
- `Entrega_EV2_TPY1101_Grupo8/`: evidencia EV2 historica preservada.

Las capturas visuales no se declaran como realizadas si no existe archivo real asociado.

## Roadmap

- Resolver los 28 warnings heredados de ESLint.
- Completar ServiceRequest, Report y Admin.
- Cerrar OAuth2 Google/GitHub.
- Agregar Docker Compose para entorno local.
- Preparar despliegue cloud referencial.
- Ejecutar validacion UX ligera con SUS sin inventar resultados.
- Profundizar auditoria de privacidad frente a Ley 21.719.

## Autor y origen

**Release personal:** Elias Delgado Manriquez  
**Origen:** proyecto academico colaborativo TPY1101  
**Nota de trazabilidad:** se mantiene la evidencia academica y el historial de mejoras para no ocultar el origen colaborativo del sistema.
