# Plan

Planificación del producto y seguimiento del trabajo.

- [PENDIENTES.md](./PENDIENTES.md) — **el apartado de lo que falta**: lo que
  queda dentro de la entrega (por sprint), lo recién completado en fase de QA
  y lo diferido post-MVP (tutorial, amistades, PWA offline).
- [cronograma.md](./cronograma.md) — 5 sprints, 33 entregables, 5 tareas de
  plataforma y 3 migraciones de schema.
- [PLAN-Y-SEGUIMIENTO.md](./PLAN-Y-SEGUIMIENTO.md) — ruta crítica,
  dependencias, compuerta de sprint y monitoreo.
- [AUDITORIA-ESTADO-SPRINTS.md](./AUDITORIA-ESTADO-SPRINTS.md) — qué trabajo ya
  está mergeado, qué issues se pueden cerrar y qué inconsistencias tiene el plan.
- [PENDIENTES-AUDITORIA.md](./PENDIENTES-AUDITORIA.md) — lo que quedó en
  suspense tras la auditoría, con responsable y prioridad.
- [QA-PRUEBAS.md](./QA-PRUEBAS.md) — **matriz de pruebas QA (`TC-001`–`TC-026`)**:
  casos funcionales y de seguridad para CI, `dev` (VPN) y `staging`.
- [QA-SEGURIDAD.md](./QA-SEGURIDAD.md) — **reporte formal de QA y seguridad (`v2.x`)**:
  controles OWASP, pruebas activas CSRF/XSS/SQLi/413/MFA/sesiones, Dependabot y riesgos residuales.
- [PLAN-DE-PRUEBAS.md](./PLAN-DE-PRUEBAS.md) — **el plan de pruebas (`v2.x`)**: qué se
  prueba y con qué herramientas, coberturas medidas, los criterios de entrada y
  salida, y la tabla de responsables (los cinco integrantes).
- [RIESGOS-Y-SCRUM-POR-SPRINTS.md](./RIESGOS-Y-SCRUM-POR-SPRINTS.md) — **los
  riesgos y el Scrum por sprint**: cómo evolucionó la matriz `R1`–`R16` del
  anteproyecto, los riesgos que aparecieron durante la ejecución (Stripe,
  OAuth, PWA offline, seguridad), la Definition of Done del equipo y el
  resumen de las ceremonias con su evidencia.
- [BUGS.md](./BUGS.md) — **índice de bugs conocidos (`BUG-001`...)**: ID estable,
  severidad, entorno y enlace a cada issue. Se regenera automáticamente.
- [PLAN-TOUR.md](./PLAN-TOUR.md) — **el tour de la app**: los recorridos
  guiados de dentro, su motor y cómo se añade uno nuevo.
- [PLAN-PWA-OFFLINE.md](./PLAN-PWA-OFFLINE.md) — **la PWA y el modo offline**
  (ya integrada en `v2.x`): arquitectura, caché local y sincronización idempotente.
- [backlog.md](./backlog.md) — mejoras y pendientes fuera del cronograma.
- [RUBRICA-UNIDAD-2.md](./RUBRICA-UNIDAD-2.md) — índice de evidencias de la
  Unidad 2: cada criterio de la rúbrica con el archivo que lo respalda.

El detalle operativo (ramas, PRs, CI/CD y releases) vive en
[`../operations/`](../operations/README.md).
