# Defensa Oral EP2 - Campus Emprende

## Distribucion de 30 minutos

| Tiempo | Tema | Responsable |
|---:|---|---|
| 0-3 min | Presentacion y problema | Equipo |
| 3-6 min | Solucion y alcance MVP | Equipo |
| 6-10 min | Arquitectura fullstack | Elías Delgado Manríquez |
| 10-14 min | Seguridad y configuracion | Elías Delgado Manríquez |
| 14-18 min | Estado funcional y demo guiada | Equipo |
| 18-22 min | Ambiente de pruebas y CI/CD | Elías Delgado Manríquez |
| 22-25 min | KPI, riesgos y gestion | Equipo |
| 25-28 min | Roadmap y pendientes reales | Equipo |
| 28-30 min | Cierre y conclusiones | Equipo |

## Preguntas probables y respuestas recomendadas

| Pregunta | Respuesta recomendada |
|---|---|
| Que problema resuelve? | Ordena servicios estudiantiles y mejora trazabilidad, moderacion y evidencia profesional. |
| Es un marketplace? | No. No procesa pagos ni crea relacion laboral; es una plataforma academica de servicios y evidencia. |
| Que esta funcional? | Auth, email verification, perfil, servicios, reviews y comentarios. |
| Que esta parcial? | ServiceRequest, Report y Admin. OAuth2 esta en evolucion. |
| Como se protege el sistema? | JWT, Spring Security, DTO sin password, CORS configurable y secretos fuera del repositorio. |
| Como se valida? | Backend con Maven/JUnit y frontend con pnpm/Vitest/ESLint/build. |
| Que significa 28 warnings? | Son warnings heredados de lint, no errores. El pipeline pasa, pero quedan como deuda tecnica menor. |
| Cumple Ley 21.719? | No se declara cumplimiento completo. Hay alineacion inicial con principios de seguridad, finalidad y minimizacion. |
| Que falta para produccion? | Despliegue, observabilidad, privacidad formal, OAuth2 cerrado, modulos parciales terminados y pruebas E2E. |
| Que aporta Elías? | Hardening técnico, configuración segura, pruebas, CI/CD, documentación y preparación de release. |

## Mensajes clave

- El avance es fullstack y validable.
- No se ocultan modulos parciales.
- La seguridad mejoro desde configuracion y manejo de datos.
- La evidencia academica esta ordenada por documentacion, producto y gestion.
- El repo personal debe presentarse como release tecnica de un proyecto academico colaborativo.

## Cierre sugerido

"Campus Emprende no se presenta como producto terminado de produccion. Se presenta como un MVP fullstack defendible, con arquitectura clara, pruebas, CI/CD, seguridad base, documentacion academica y roadmap realista."
