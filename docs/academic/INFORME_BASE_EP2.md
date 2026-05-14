# Informe Base EP2 - Campus Emprende Fullstack

## Portada

- Proyecto: Campus Emprende Fullstack
- Asignatura: TPY1101 Taller Aplicado de Programacion
- Evaluacion: Parcial Nro. 2 - Estado de avance 2
- Ponderacion: 35%
- Encargo: 40%
- Presentacion: 60%
- Duracion presentacion: 30 minutos + 10 minutos de preguntas
- Grupo: [Grupo]
- Seccion: [Seccion]
- Integrantes: [Nombres completos]
- Release personal: Elías Delgado Manríquez
- Repositorio personal destino: `ChicoElias/campus-emprende-fullstack`

## Indice

1. Introduccion
2. Resumen ejecutivo
3. Contexto del problema
4. Antecedentes EP1
5. Objetivos
6. Alcance
7. Investigacion y justificacion
8. Legal y seguridad
9. Metodologia
10. Arquitectura
11. Diseno
12. Ambiente de pruebas
13. Respaldo y restauracion de base de datos
14. Implementacion
15. Plan de pruebas
16. Resultados
17. CI/CD
18. KPI
19. Estado de modulos
20. Riesgos
21. Roadmap
22. Conclusiones
23. Lecciones aprendidas
24. Bibliografia
25. Anexos

## Introduccion

Campus Emprende es una plataforma web fullstack orientada a servicios entre estudiantes. El objetivo es ordenar la publicacion de servicios, solicitudes, comentarios, reviews y reportes, manteniendo evidencia tecnica y academica del avance.

## Resumen ejecutivo

La version EP2 cuenta con backend Spring Boot, frontend React/Vite, configuracion por entorno, validaciones base, JWT, CI/CD y pruebas automatizadas. El sistema no se presenta como production-ready. Los modulos Auth, Email Verification, Profile, ServiceListing, Review y Comment se documentan como funcionales. ServiceRequest, Report y Admin permanecen parciales. OAuth2 sigue en evolucion.

## Contexto del problema

Los servicios estudiantiles se coordinan muchas veces mediante canales informales. Eso reduce la trazabilidad, dificulta la moderacion y debilita la evidencia profesional. La plataforma propone una solucion controlada para visibilizar servicios dentro de una comunidad educativa.

## Antecedentes EP1

EP1 permitio definir problema, oportunidad, alcance inicial y flujo principal. Las correcciones aplicadas para EP2 incluyen eliminar restricciones basadas en disponibilidad personal y documentar caminos alternativos.

## Objetivos

Objetivo general: desarrollar y evidenciar un MVP fullstack que permita publicar, solicitar, comentar, evaluar y moderar servicios estudiantiles con trazabilidad tecnica.

Objetivos especificos:
- implementar autenticacion y perfiles;
- publicar y gestionar servicios;
- registrar reviews, comentarios y reportes;
- documentar arquitectura, pruebas, seguridad y gestion;
- preparar evidencia defendible para evaluacion academica.

## Alcance

Incluye backend, frontend, configuracion local, pruebas automatizadas, CI/CD, documentacion y estructura de entrega. No incluye pagos, relacion laboral, despliegue productivo, certificacion legal ni OAuth2 terminado.

## Investigacion y justificacion

Datos base usados como soporte academico:

| Dimension | Dato |
|---|---:|
| Matricula educacion superior 2024 | 1.385.828 estudiantes |
| Matricula total educacion superior 2025 | 1.455.639 estudiantes |
| Matricula pregrado 2025 | 1.327.344 matriculas |
| Universidades pregrado 2025 | 55,1% |
| IP pregrado 2025 | 33,4% |
| CFT pregrado 2025 | 11,5% |
| Smartphone como acceso predominante en hogares | 98,9% |
| Acceso aproximado a internet en hogares | 96,5% |
| TEA GEM Chile 2024 | 27% |
| Intencion de emprender | 39% |
| Miedo al fracaso | alrededor de 50% |

## Legal y seguridad

La solucion considera de forma inicial la Ley 19.628 y la Ley 21.719. La Ley 21.719 fue publicada el 13-12-2024 y su vigencia plena comienza el 01-12-2026. La documentacion considera principios de finalidad, proporcionalidad, seguridad y transparencia, sin declarar cumplimiento legal completo.

Riesgos OWASP considerados:
- A01 Broken Access Control;
- A02 Cryptographic Failures;
- A05 Security Misconfiguration;
- A07 Identification and Authentication Failures;
- A08 Software and Data Integrity Failures.

## Metodologia

Se uso enfoque iterativo incremental, priorizacion MVP, commits trazables, validacion por pruebas y documentacion por evidencia. La gestion se apoya en Gantt, riesgos, KPI y checklist de rubrica.

## Arquitectura

La arquitectura general es SPA React/Vite conectada a API REST Spring Boot, con persistencia relacional y seguridad JWT. El backend sigue capas `Controller -> Service -> Repository -> Database`.

## Diseno

Los diagramas Mermaid se encuentran en `docs/diagrams/`. Incluyen C4 Context, C4 Container, Component Backend, DFD de datos personales, CI/CD, casos de uso y MER/ERD.

## Ambiente de pruebas

Backend:
- Java 21;
- Maven Wrapper;
- perfil test con H2;
- JUnit 5, Mockito y MockMvc.

Frontend:
- pnpm 10.22.0;
- Vitest;
- Testing Library;
- jsdom.

## Respaldo y restauracion de base de datos

El procedimiento documentado usa `pg_dump` para respaldo y `psql` para restauracion en base de datos de pruebas. No se deben respaldar secretos ni datos personales reales en archivos publicos.

## Implementacion

Backend: `Campus-Emprende/`  
Frontend: `campus-emprende-frontend/`  
CI/CD: `.github/workflows/ci.yml`

## Plan de pruebas

Incluye pruebas unitarias backend, validacion de DTOs, exception handler, mapper, cliente API frontend, rutas protegidas y pagina no encontrada. Las pruebas visuales permanecen como evidencia pendiente si no existen capturas reales.

## Resultados

| Validacion | Resultado |
|---|---:|
| Backend tests | 14 OK |
| Frontend tests | 8 OK |
| Total tests | 22 OK |
| Frontend lint | 0 errores / 28 warnings |
| Backend build | OK |
| Frontend build | OK |

## CI/CD

GitHub Actions valida backend y frontend en pipeline fullstack. DORA se usa solo como marco conceptual; las metricas proxy son build success, test pass rate, lint errors, commits trazables y pipeline automatizado.

## KPI

| KPI | Estado |
|---|---|
| Tests automatizados | 22 OK |
| Lint errors | 0 |
| CI configurado | Documentado |
| Secretos reales | No detectados |
| Capturas visuales | Pendientes si no existe archivo real |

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

## Riesgos

- warnings heredados de ESLint;
- modulos parciales;
- OAuth2 no finalizado;
- ausencia de despliegue productivo;
- evidencia visual incompleta;
- necesidad de auditoria legal y privacidad mas profunda.

## Roadmap

- cerrar ServiceRequest, Report y Admin;
- finalizar OAuth2;
- agregar Docker Compose;
- preparar despliegue cloud referencial;
- ejecutar validacion SUS real;
- profundizar privacidad y trazabilidad de consentimiento.

## Conclusiones

Campus Emprende presenta un avance defendible para EP2: codigo fullstack, pruebas, configuracion segura, CI/CD y documentacion. El valor principal de la version es combinar producto funcional parcial con evidencia tecnica clara.

## Lecciones aprendidas

- la configuracion por entorno evita exponer secretos;
- los estados parciales deben comunicarse con precision;
- CI/CD ayuda a convertir avance en evidencia verificable;
- la documentacion debe reflejar el estado real del software.

## Bibliografia

- Ministerio de Educacion, datos de matricula educacion superior 2024 y 2025.
- SUBTEL, indicadores de acceso a internet 2024.
- GEM Chile 2024.
- Ley 19.628 sobre proteccion de la vida privada.
- Ley 21.719 sobre proteccion de datos personales.
- OWASP Top 10.

## Anexos

- `docs/diagrams/`
- `docs/academic/`
- `docs/academic/evidence/ev2/Entrega_EV2_TPY1101_Grupo8/`
- `docs/academic/delivery-template/`
