# Metricas y KPI - Campus Emprende

## Metricas internas

| Metrica | Valor | Estado |
|---|---:|---|
| Tests backend | 14 | OK |
| Tests frontend | 8 | OK |
| Tests totales | 22 | OK |
| Lint errors frontend | 0 | OK |
| Lint warnings frontend | 28 | Pendiente menor |
| Build backend | OK | Validado |
| Build frontend | OK | Validado |
| CI/CD | Configurado | OK |
| Secretos reales detectados | 0 | OK |

## Mercado y contexto

| Indicador | Valor |
|---|---:|
| Matricula educacion superior 2024 | 1.385.828 |
| Matricula total educacion superior 2025 | 1.455.639 |
| Matricula pregrado 2025 | 1.327.344 |
| Universidades pregrado 2025 | 55,1% |
| IP pregrado 2025 | 33,4% |
| CFT pregrado 2025 | 11,5% |
| Smartphone como acceso predominante | 98,9% |
| Acceso internet hogares aproximado | 96,5% |
| TEA GEM Chile 2024 | 27% |
| Intencion de emprender | 39% |

## Pruebas

| Tipo | Herramienta | Evidencia |
|---|---|---|
| Backend unitario/integracion ligera | JUnit 5, Mockito, MockMvc | `Campus-Emprende/src/test` |
| Frontend unitario/componente | Vitest, Testing Library | `campus-emprende-frontend/src/**/*.test.*` |
| Build backend | Maven Wrapper | `.\mvnw.cmd clean verify` |
| Build frontend | Vite | `corepack pnpm build` |
| Lint frontend | ESLint | `corepack pnpm lint` |

## CI/CD

| KPI proxy | Estado |
|---|---|
| Pipeline automatizado | Configurado |
| Build success | Validado localmente |
| Test pass rate | 22/22 |
| Lint errors | 0 |
| Commits trazables | Si |

## Riesgos

| Riesgo | Nivel | Mitigacion |
|---|---|---|
| 28 warnings ESLint heredados | Bajo | Resolver en pasada dedicada |
| ServiceRequest parcial | Medio | Cierre funcional con pruebas |
| Report parcial | Medio | Completar moderacion y evidencia |
| Admin parcial | Medio | Consolidar casos de gestion |
| OAuth2 en evolucion | Medio | Cerrar flujo y callbacks |
| Sin despliegue productivo | Medio | Preparar Docker/cloud |
| Validacion visual incompleta | Medio | Capturas reales antes de defensa |

## Estado de modulos

| Modulo | Estado |
|---|---|
| Auth | Funcional |
| Email Verification | Funcional |
| Profile | Funcional |
| ServiceListing | Funcional |
| ServiceRequest | Parcial |
| Review | Funcional |
| Comment | Funcional |
| Report | Parcial |
| Admin | Parcial |
| OAuth2 | En evolucion |

## Roadmap

| Hito | Prioridad |
|---|---|
| Resolver warnings ESLint | Baja |
| Cerrar ServiceRequest | Alta |
| Cerrar Report/Admin | Alta |
| Finalizar OAuth2 | Media |
| Docker Compose local | Media |
| Despliegue cloud referencial | Media |
| SUS con usuarios reales | Media |
| Auditoria privacidad Ley 21.719 | Alta antes de produccion |
