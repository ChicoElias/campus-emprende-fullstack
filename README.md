# Campus Emprende

Campus Emprende is a fullstack web application for the student community. It formalizes service publishing, request handling, reviews, comments, moderation, and traceability so student work can be presented as verifiable experience in an academic setting.

This repository is based on a collaborative academic project. The current release branch also includes a personal technical hardening pass by **Elias Delgado Manriquez** to make the codebase safer, more testable, easier to run locally, and suitable for portfolio review without hiding its original context.

## Problem solved

Student services are often managed informally through chat groups or direct messages. That creates poor traceability, weak moderation, and little reliable evidence of completed work. Campus Emprende addresses that gap with a role-based platform focused on visibility, moderation, and technical auditability.

## Current status

The MVP includes functional modules for authentication, email verification, profile management, service publishing, reviews, and comments. Service requests, reports, and admin flows are partially implemented. OAuth2 login remains in progress.

| Module | Status |
|---|---|
| Auth | Functional |
| Email Verification | Functional |
| Profile | Functional |
| ServiceListing | Functional |
| ServiceRequest | Partial |
| Review | Functional |
| Comment | Functional |
| Report | Partial |
| Admin | Partial |
| OAuth2 Google/GitHub | In progress |

## Main features

- User registration, login, email verification, password recovery, and JWT-based session flow
- Student profile view and update
- Service publishing, listing, detail, update, and delete
- Reviews and comments linked to the service experience
- Basic reporting and moderation flows
- Swagger/OpenAPI exposure for backend inspection
- Environment-based configuration for backend and frontend
- Backend and frontend test baseline with GitHub Actions validation

## Product scope

- No payments are processed inside the MVP
- The platform is limited to the student community context
- The application does not create an employment relationship
- Admin moderation is part of the operating model

## Tech stack

**Backend**
- Java 21
- Spring Boot 3.3.5
- Spring Security
- Spring Data JPA
- JWT
- Java Mail Sender
- PostgreSQL
- H2 for test profile
- Springdoc OpenAPI

**Frontend**
- React 19
- Vite
- Redux Toolkit
- React Router DOM
- Axios
- Tailwind CSS
- shadcn/ui
- Radix UI
- Vitest + Testing Library

**Tooling**
- Maven Wrapper
- pnpm
- GitHub Actions

## Architecture overview

- Modular monolith backend with layered architecture: `Controller -> Service -> Repository -> PostgreSQL`
- SPA frontend with centralized API client and route-based navigation
- JWT-based protected endpoints with environment-driven security configuration
- Separate academic evidence and technical documentation to preserve project traceability

## Repository structure

```text
Campus-Emprende/              Spring Boot backend
campus-emprende-frontend/     React + Vite frontend
docs/                         Technical notes and contribution guidance
Entrega_EV2_TPY1101_Grupo8/   Academic delivery, evidence, QA, and management
```

## Environment variables

**Backend**
- `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`
- `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`
- `JWT_SECRET`, `JWT_EXPIRATION_MS`
- `OAUTH_GITHUB_CLIENT_ID`, `OAUTH_GITHUB_CLIENT_SECRET`
- `FRONTEND_BASE_URL`, `APP_CORS_ALLOWED_ORIGINS`
- `APP_BOOTSTRAP_ADMIN_ENABLED`, `APP_BOOTSTRAP_ADMIN_EMAIL`, `APP_BOOTSTRAP_ADMIN_PASSWORD`, `APP_BOOTSTRAP_ADMIN_FULL_NAME`

**Frontend**
- `VITE_API_BASE_URL`

Safe examples are available in:
- `Campus-Emprende/src/main/resources/application-example.yaml`
- `campus-emprende-frontend/.env.example`

## Backend setup

1. Install Java 21.
2. Review `Campus-Emprende/src/main/resources/application-example.yaml`.
3. Export the required environment variables.
4. Start the backend from `Campus-Emprende/`.

Windows:

```powershell
$env:JAVA_HOME="C:\Program Files\Java\jdk-21.0.10"
cd Campus-Emprende
.\mvnw.cmd spring-boot:run
```

Linux/macOS:

```bash
cd Campus-Emprende
./mvnw spring-boot:run
```

## Frontend setup

1. Copy `campus-emprende-frontend/.env.example` to `.env`.
2. Install dependencies from `campus-emprende-frontend/`.
3. Start the Vite development server.

```bash
cd campus-emprende-frontend
pnpm install
pnpm dev
```

## Local URLs

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger-ui.html`

## Running tests

**Backend**

```powershell
$env:JAVA_HOME="C:\Program Files\Java\jdk-21.0.10"
cd Campus-Emprende
.\mvnw.cmd test
.\mvnw.cmd clean verify
```

**Frontend**

```bash
cd campus-emprende-frontend
pnpm install --frozen-lockfile
pnpm lint
pnpm build
pnpm test
```

Validated results on this branch:
- Backend: `14` tests passing
- Frontend: `8` tests passing
- Frontend lint: passes with `28` inherited warnings and `0` errors

## CI/CD

`.github/workflows/ci.yml` validates:
- backend tests on Java 21
- frontend install, lint, build, and test on Node 22 with pnpm

There is no deployment workflow yet. CI is currently focused on validation quality gates.

## Security and configuration

- Versioned secrets were removed from runtime configuration
- JWT secret and expiration are environment-driven
- CORS is configured by environment instead of a permissive wildcard with credentials
- `UserDTO` does not expose passwords
- Validation errors and backend exceptions are normalized through a global handler
- Frontend API access is centralized in `campus-emprende-frontend/src/api/client.js`

## Academic documentation and evidence

The academic delivery remains part of the repository on purpose. It documents EV2 design decisions, QA, presentation material, evidence planning, project control, and risk tracking.

Key paths:
- `Entrega_EV2_TPY1101_Grupo8/`
- `COMO_EJECUTAR.md`
- `DISENO_DEL_SISTEMA.md`
- `docs/TECHNICAL_AUDIT.md`

Visual evidence is tracked honestly. Missing screenshots remain marked as pending capture until real files are produced.

## Roadmap

- Complete ServiceRequest, Report, and Admin flows
- Finish OAuth2 integration
- Reduce inherited frontend lint warnings
- Improve chunk splitting for the frontend production bundle
- Define deployment, observability, and production hardening strategy

## Author and origin

**Personal release preparation:** Elias Delgado Manriquez  
**Project origin:** collaborative academic project developed for TPY1101  
**Collaborative base acknowledged:** original team implementation and EV2 evidence remain preserved in the repository history and documentation
