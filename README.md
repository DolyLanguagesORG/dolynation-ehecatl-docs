# DolyNation — Documentación

DolyNation (Dolynglish) es una aplicación web de aprendizaje de idiomas que
genera lecturas con IA, evalúa la comprensión del usuario y analiza el
vocabulario en contexto. Este repositorio centraliza **toda la documentación
del proyecto**: el anteproyecto (Unidad 1) y la documentación de control de
versiones, diagramas y diccionario de datos (Unidad 2), además de las
convenciones, la arquitectura, el plan y el onboarding.

> El código vive en repos separados (ver abajo). Este repo no contiene el
> backend, el frontend ni la infraestructura.

## Repositorios de la organización

| Repo | Contenido |
| --- | --- |
| [`dolynation-tonatiuh-front`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front) | Frontend web (Next.js 16) |
| [`dolynation-tetl-landing`](https://github.com/DolyLanguagesORG/dolynation-tetl-landing) | Landing pública (Astro, sitio estático) |
| [`dolynation-atl-back`](https://github.com/DolyLanguagesORG/dolynation-atl-back) | API REST (NestJS 11 + Drizzle + PostgreSQL) |
| [`dolynation-tlalli-infra`](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra) | Docker Compose + schema SQL (dueño de la BD) |
| [`dolynation-ehecatl-docs`](https://github.com/DolyLanguagesORG/dolynation-ehecatl-docs) | Este repo: documentación |
| [`doly-languages`](https://github.com/DolyLanguagesORG/doly-languages) | Monorepo original (archivado, histórico) |

---

# Unidad 1 — Anteproyecto

El documento académico del proyecto: problema, justificación, alcance, MVP,
requerimientos, análisis de riesgo, roles, cronograma y entrega.

| Documento | Qué contiene |
| --- | --- |
| **[Anteproyecto del proyecto](./anteproyecto/anteproyecto-dolynation.md)** | El documento completo de la Unidad 1, con el índice navegable, los diagramas y el cronograma de 5 sprints |

### Maquetado y prototipo

El diseño y el prototipo están en **Figma** y su vista previa está versionada
en este repositorio:

![Vista previa del prototipo de DolyNation](./anteproyecto/assets/wireframes/dolynation-prototipo.webp)

- **Prototipo**: <https://www.figma.com/design/NpeSJlQsZhpa0233xNcYkP/DolyNation>
- **[Guía del prototipo](./operations/PROTOTIPO-FIGMA.md)**: dónde está, cómo se
  re-exporta la imagen y cómo se mantienen los tokens de diseño.

---

# Unidad 2 — Control de versiones, diagramas y diccionario de datos

## Flujo de trabajo y versionado

| Documento | Qué contiene |
| --- | --- |
| **[Flujo de trabajo](./operations/FLUJO-DE-TRABAJO.md)** | Ramas, tablero, CODEOWNERS, dependencias, releases y qué reglas bloquean de verdad |
| **[Cómo hacer un Pull Request](./operations/COMO-HACER-UN-PR.md)** | Paso a paso: rama, checks, `Closes #N`, resolución de conflictos y troubleshooting |
| **[CI/CD y versionado](./operations/CI-CD-Y-VERSIONADO.md)** | Entornos, `rc`, cascada de releases, versionado y deploy |
| **[Justificación de la plataforma](./operations/JUSTIFICACION-GITHUB.md)** | Por qué **Git** y **GitHub**: criterios, alternativas descartadas y límites reales |
| **[Flujo de release](./operations/FLUJO-DE-RELEASE.md)** | El mapa del proyecto: de un PR a producción, los ambientes, las `rc-*` y los frenos |
| **[Plan de despliegue](./operations/PLAN-DE-DESPLIEGUE.md)** | Los ambientes, puertos, secretos y flujo de despliegue. Por qué **staging es el entorno de entrega** |
| **[Checklist de salida a staging](./operations/CHECKLIST-SALIDA-STAGING.md)** | La lista que decide si una versión pasa de staging a producción |
| **[Integración Stripe Frontend](./operations/INTEGRACION-STRIPE-FRONTEND.md)** | Contrato `/api/v1/billing/*`, UI Blanco y Negro con Elements y flujos in-app |

### Índice de evidencias de la Unidad 2

| Documento | Qué contiene |
| --- | --- |
| **[Conformidad con la rúbrica](./plan/RUBRICA-UNIDAD-2.md)** | Cada criterio de la rúbrica con el archivo y el enlace que lo respalda |

## Configuración del entorno de versiones

| Elemento | Dónde |
| --- | --- |
| Reglas de protección, checks obligatorios y aprobaciones | *Rulesets* de la organización (1 por repositorio, sobre `develop`) |
| Quién revisa cada ruta | `.github/CODEOWNERS` de los cuatro repositorios |
| Archivos excluidos | `.gitignore` de los cuatro repositorios |
| Credenciales y reporte de fallos | `SECURITY.md` + secret scanning y push protection activos |
| Plantillas de issues y PRs | `.github/ISSUE_TEMPLATE/` y `PULL_REQUEST_TEMPLATE.md` |
| Actualizaciones de dependencias | `.github/dependabot.yml` (npm + GitHub Actions) |

## Diagramas del sistema

Están en **Mermaid**, que GitHub renderiza de forma nativa: se ven en el propio
archivo, sin plugins y sin exportar imágenes.

| Diagrama | Qué muestra |
| --- | --- |
| **[Arquitectura](./diagrams/diagrama-de-arquitectura.md)** | Los cinco repositorios, los **19 módulos** del backend, el BFF/PWA del frontend, PostgreSQL y servicios externos |
| **[Actores y casos de uso](./diagrams/diagrama-de-actores.md)** | Actores humanos, casos de uso del estudiante y servicios externos |
| **[Entidad-relación (DER)](./diagrams/diagrama-de-ER%28Entidad-Relacion%29.md)** | Las **24 tablas vigentes** (301 columnas), sus claves y relaciones |
| **[Secuencia — flujo principal](./diagrams/diagrama-de-secuencia.md)** | Generación de la lectura, diccionario con audio y evaluación PNL |
| **[Secuencia — autenticación y seguridad](./diagrams/diagrama-de-secuencia-de-securidad.md)** | Login, MFA TOTP, recuperación multi-canal (correo, pregunta, SMS y llamada), BFF CSRF y revocación por dispositivo |

## Diccionario de datos

| Documento | Qué contiene |
| --- | --- |
| **[Diccionario de datos](./diagrams/diccionario-de-datos.md)** | Por tabla: cada campo con su tipo, restricciones, llave primaria o foránea y descripción |

---

# El resto de la documentación

| Documento | Qué contiene |
| --- | --- |
| **[Manual de usuario](./manual/MANUAL-DE-USUARIO.md)** | Guía paso a paso (`v2.x` con capturas base): primeros pasos, registro, MFA y multisesiones, modo PWA sin conexión, recorridos guiados, lecturas, diccionario, evaluación, perfil, amigos, administración y acceso a `staging` |
| **[Convenciones](./conventions/README.md)** | Ramas, commits, contrato de la API, base de datos, seguridad, versionado y pruebas |
| **[Arquitectura](./architecture/README.md)** | Módulos del backend, patrones de diseño, modelo de datos y decisiones |
| **[Onboarding](./onboarding/README.md)** | Levantar el entorno (local o en Codespaces) |
| **[Cronograma](./plan/cronograma.md)** | Los 5 sprints, sus fechas, responsables y entregables |
| **[Conformidad con la rúbrica](./plan/RUBRICA-UNIDAD-2.md)** | Índice de evidencias de la Unidad 2, criterio por criterio |
| **[Plan y seguimiento](./plan/PLAN-Y-SEGUIMIENTO.md)** | El orden de trabajo, las dependencias y cómo justificar atrasos |
| **[Riesgos y Scrum por sprint](./plan/RIESGOS-Y-SCRUM-POR-SPRINTS.md)** | La evolución de la matriz de riesgos `R1`–`R22`, la Definition of Done y las ceremonias |
| **[Plan de pruebas (`v2.x`)](./plan/PLAN-DE-PRUEBAS.md)** | Qué se prueba, herramientas, coberturas medidas en CI y responsables |
| **[Matriz QA (`v2.x`)](./plan/QA-PRUEBAS.md)** | Casos de prueba `TC-001`–`TC-026` con evidencia CI y validación en `dev` (VPN) / `staging` |
| **[Reporte QA y seguridad (`v2.x`)](./plan/QA-SEGURIDAD.md)** | Controles OWASP Top 10, pruebas activas CSRF/XSS/SQLi/413/MFA/sesiones, Dependabot y riesgos residuales |
| **[Decisiones](./decisions/README.md)** | Los ADR con contexto, alternativas y consecuencias, y las decisiones pendientes |
| **[Bugs conocidos (`BUG-001`)](./plan/BUGS.md)** | Índice centralizado de bugs (`BUG-NNN`), severidad, entorno y enlaces a issues |
| **[Backlog](./plan/backlog.md)** | Mejoras sueltas que no forman parte de los 5 sprints |
| **[Assets](./assets/README.md)** | Logos oficiales de DolyNation, capturas y material de presentación |

## Documentación adicional

- [`dolynation-atl-back` README](https://github.com/DolyLanguagesORG/dolynation-atl-back) — quick start, scripts, arquitectura del backend.
- `TYPESCRIPT_STANDARDS.md` — reglas no negociables de TypeScript (en el repo del backend).
- [`dolynation-tlalli-infra` README](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra) — servicios dockerizados y schema PostgreSQL (24 tablas).

## Estado del proyecto

- Backend (`dolynation-atl-back`): activo en `develop` (`v1.2.1`, **19 módulos** + recuperación multi-canal).
- Frontend web (`dolynation-tonatiuh-front`): activo en `develop` (`v2.3.0`, Next.js `16.4.6`).
- Infraestructura (`dolynation-tlalli-infra`): activa en `develop` (`v0.24.0`, schema de **24 tablas / 301 columnas**).
- Landing pública (`dolynation-tetl-landing`): activa en `dev` y `staging` (`v0.5.1`).
- Staging actual (`https://stagingplay.dolynation.app`): corriendo **`v2.3.0`** en vivo (`rc-2.3.0`, API `v1.2.1`, `GET /api/v1/health/ready` → `200`, Twilio Verify v2 + Turnstile + PWA verificados).
- Mobile: pausado (fuera del alcance web `v2.3.0`).
- La planificación vive en GitHub: [Project con Kanban y Timeline](https://github.com/orgs/DolyLanguagesORG/projects/1).

## Licencia

`UNLICENSED`. El repositorio es público, pero no se ha definido una licencia
abierta, así que todos los derechos quedan reservados.
