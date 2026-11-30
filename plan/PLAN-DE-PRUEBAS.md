# Plan de pruebas

> **Qué es:** el plan de pruebas de DolyNation: qué se prueba, con qué
> herramientas, quién prueba cada cosa y cuándo se puede dar por buena una
> entrega.
>
> **Alcance de la versión:** la **`v2.3.0`** de la aplicación
> (`dolynation-atl-back v1.2.1`, `dolynation-tonatiuh-front v2.3.0`,
> `dolynation-tlalli-infra v0.24.0`, `app_version: 2.3.0` en `versions.yml`,
> desplegada en `staging` vía `rc-2.3.0`):
> registro, verificación y recuperación de cuenta, MFA TOTP y multisesiones por
> dispositivo, OAuth PKCE (Google/Microsoft), lecturas con IA, diccionario
> contextual y glosario personal, evaluación por lenguaje natural, progreso y
> racha diaria, amigos y rachas compartidas, PWA con cola offline idempotente,
> recorridos guiados (Tour), módulo de pagos con Stripe y panel administrativo.
>
> **Complementa, no sustituye:** la matriz de casos funcionales y de seguridad
> [`QA-PRUEBAS.md`](./QA-PRUEBAS.md) (`TC-001`–`TC-026`) y el reporte
> [`QA-SEGURIDAD.md`](./QA-SEGURIDAD.md) detallan **qué** se prueba y su
> evidencia; este documento define **cómo**, **con qué** y **cuándo**. El
> índice de bugs ([`BUGS.md`](./BUGS.md)) recoge los hallazgos abiertos y
> cerrados.

---

## 1. Objetivos

1. **Confiar en el despliegue.** Que una versión que llega a `staging` se
   pueda publicar sin sorpresas, porque hay una lista de comprobaciones
   pública y verificable ([`operations/CHECKLIST-SALIDA-STAGING.md`](../operations/CHECKLIST-SALIDA-STAGING.md)).
2. **Detectar los fallos antes de que lleguen al usuario.** Los fallos de
   la QA se reportan con la plantilla `bug.yml`, con severidad y entorno, y
   el equipo los ve en el tablero.
3. **Medir el estado de la base de pruebas.** Publicar la cobertura en cada
   PR (backend y frontend) para ver si la base crece o se encoge.
4. **Cubrir los riesgos que importan.** La cobertura de las pruebas sigue
   los riesgos del [plan de riesgos y Scrum](./RIESGOS-Y-SCRUM-POR-SPRINTS.md):
   el dinero (pagos e idempotencia), la seguridad (MFA, multisesiones, CSRF en
   BFF, XSS, SQLi, OAuth, admin, webhooks) y la calidad/determinismo de lo que
   genera la IA.
5. **Ser reproducibles.** Una prueba que falla en CI debe fallar igual en
   local, y viceversa: por eso la base de datos de las E2E es PostgreSQL 15
   real, no una simulación.

---

## 2. Alcance

### 2.1 Qué entra

| Área | Qué se prueba | Cómo |
| --- | --- | --- |
| Autenticación y MFA | Registro, login, refresh, logout, recuperación multi-canal (correo, pregunta secreta, SMS y llamada), OAuth (Google, Microsoft), MFA TOTP + 8 códigos de respaldo, reto 2FA en cookie `HttpOnly` y multisesiones por dispositivo (`token_version`) | Unit + E2E con Postgres 15 real + Playwright |
| Lecturas | Generación con IA, caché por `prompt_hash`, historial, límites diarios | Unit + E2E |
| Vocabulario y glosario | Diccionario contextual, explicación profunda, audio/pronunciación y glosario personal | Unit + E2E + Playwright |
| Evaluación | Motor PNL (cobertura `45 %`, precisión `35 %`, coherencia `20 %`), umbral `80`, feedback, puntos | Unit + E2E |
| Progreso | Racha diaria, calendario de actividad, gráficas y dashboard | Unit + E2E + Playwright |
| Amigos y rachas compartidas | Solicitudes por correo/enlace, bloqueos, lecturas copiadas en privado y racha diaria en pareja | Unit + E2E + Playwright |
| PWA y Tour guiado | Instalación PWA, vista `/offline`, encolado idempotente (`evaluation_operation_id`), sincronización y recorridos guiados | Unit + Playwright + E2E concurrencia |
| Pagos | Checkout, suscripciones, desbloqueo de idioma, webhooks idempotentes y portal Stripe | Unit + E2E contra Postgres 15 |
| Seguridad | CSRF en BFF (`Origin`/`Referer`/`Sec-Fetch-Site`), XSS en React/Chromium, SQLi contra Postgres 15, HTTP `413` en payloads excesivos, Prompt Injection, Turnstile, OAuth admin y rate limit | Unit + E2E + Playwright + análisis estático |
| Administración | Usuarios, solicitudes manuales, `error_logs`, `audit_logs` y trazabilidad por `requestId` | Unit + E2E + Playwright |
| Interfaz | Render de vistas, accesibilidad, responsive y 4 idiomas (`es`, `en`, `fr`, `it`) | React Testing Library + Playwright (Chromium) |
| Infraestructura | Compose válido, runner de schema, paridad Drizzle/SQL (24 tablas, 301 columnas), deploy y smoke | Scripts + CI |
| Documentación | Enlaces internos, sintaxis de los workflows | `lychee` + `actionlint` |

### 2.2 Qué no entra (y por qué)

| Fuera | Por qué |
| --- | --- |
| Pruebas de carga en cada PR | Se ejecutan aparte (`back#25`, `scripts/load-smoke.mjs`) porque consumen minutos de runner. En los PR se priorizan suites deterministas de contrato, regresión y seguridad. |
| Pruebas funcionales completas contra `dev` (VPN) | Es el entorno de desarrollo diario y corre detrás de WireGuard con `BILLING_PROVIDER=manual`. La validación de entrega ocurre en `staging`. |
| Pagos reales | Solo tarjetas de prueba (`4242...`) en modo Stripe Test. Nunca una tarjeta real. |
| Proveedores de IA reales en cada push | Las pruebas usan proveedores simulados (`AIProvider` mockeado). Una clave real en un test gastaría cuota en cada push; el guard `check-no-real-keys.sh` lo bloquea explícitamente. |
| Matriz multi-navegador en CI | En CI se ejecuta Chromium en Playwright; Safari/WebKit y Firefox se reservan para validación manual puntual (ver sección PWA en el manual). |

---

## 3. Tipos de prueba

### 3.1 Unitarias — la lógica aislada

Prueban una función, un guard o un servicio sin tocar la base de datos ni la red.

- **Backend** (`dolynation-atl-back`): **81 suites** `*.spec.ts` junto al
  código, con `ts-jest` (**691 tests**). Configuración en `jest.config.ts`.
- **Frontend** (`dolynation-tonatiuh-front`): **66 suites** `*.test.ts` /
  `*.test.tsx` con `next/jest` y `@testing-library/react` (**318 tests**).
  Configuración en `jest.config.mjs`.

Ejemplos reales de lo que cubren: catálogo de códigos de error
(`error-codes.spec.ts`), filtro de excepciones incl. HTTP `413` y sanitización
(`all-exceptions.filter.spec.ts`), hashing Argon2id, utilidades TOTP
(`totp.util.spec.ts`, `auth-mfa.service.spec.ts`), recuperación multi-canal
(`auth-recovery.service.spec.ts`, `twilio-phone-recovery.provider.spec.ts`,
`security-recovery-card.test.tsx`, `forgot-password-view.test.tsx`), motor PNL,
sanitización anti prompt-injection (`prompt-injection.guard.ts`), caché por
`prompt_hash` (`reading-cache.service.ts`), validación CSRF del BFF
(`bff-csrf.test.ts`), renderizado seguro anti-XSS (`xss-rendering.test.tsx`)
y tarjetas de MFA/sesiones/QR en React Testing Library.

### 3.2 End-to-end — el contrato HTTP completo

Levantan la aplicación de NestJS contra un **PostgreSQL 15 real** (servicio en
CI) y hacen peticiones HTTP con `supertest`.

- Configuración propia: `test/jest-e2e.json` (separada de las unitarias
  para que `npm run verify` no exija base de datos).
- **20 suites activas (117 tests)**: `auth.e2e-spec.ts`,
  `auth-email.e2e-spec.ts`, `auth-email-verification.e2e-spec.ts`,
  `password-recovery.e2e-spec.ts`, `auth-oauth.e2e-spec.ts`,
  `mfa-and-sessions.e2e-spec.ts`, `security-xss-sqli.e2e-spec.ts`,
  `billing.e2e-spec.ts`, `concurrency.e2e-spec.ts`,
  `readings-eval-vocab-degraded.e2e-spec.ts`, `reading-cache.e2e-spec.ts`,
  `critical-endpoints.e2e-spec.ts`, `openapi-envelope.e2e-spec.ts` y otras.

### 3.3 De contrato — la API no se rompe

- `openapi-guard` (CI del backend): falla si el contrato cambia sin que el
  DTO y el documento se actualicen.
- `openapi-envelope.e2e-spec.ts` y `openapi-response-coverage.e2e-spec.ts`:
  cada respuesta 2xx usa el envelope `ApiSuccessEnvelopeDto` y cada `$ref`
  resuelve.
- `bootstrap-ordering.e2e-spec.ts`: regresión del bug que rompía `/docs` en
  producción (el `setGlobalPrefix` tiene que correr antes de
  `createDocument`).

### 3.4 De interfaz (E2E de navegador) — Playwright

- **Frontend** (`dolynation-tonatiuh-front`), con `playwright.config.ts`.
- En CI levanta el servidor Next.js real e incluye **17 specs activos (60
  tests en Chromium/offline)** con mock API controlado
  (`e2e/support/mock-api.ts`) más `e2e/live-backend.spec.ts` cuando se define
  `E2E_TARGET` (`5/5` tests del proyecto `offline` verificados también en local
  contra `standalone` + Service Worker `/serwist/sw.js` activo).
- En el flujo de seguridad `e2e/security-xss-csrf.spec.ts`, las mutaciones se
  disparan contra el **Route Handler real `/api/v1/[...path]`** del BFF para
  comprobar `403 RESOURCE_FORBIDDEN` y `Vary: Origin`.
- Cubre autenticación, recuperación multi-canal (`e2e/password-recovery.spec.ts`),
  MFA/sesiones, OAuth Google, Turnstile, lecturas, glosario, evaluación,
  suscripciones/idiomas, amigos, PWA offline, tour y panel `/admin`.

### 3.5 De smoke — el despliegue responde

Scripts de `dolynation-tlalli-infra`, que corren **dentro** del deploy o bajo demanda:

| Script | Qué comprueba | Cuándo |
| --- | --- | --- |
| `scripts/smoke-test.sh` | Comprobaciones del ambiente de la app: `/health/live`, `/health/ready`, la versión desplegada contra el manifiesto, la cabecera `X-App-Version`, login, `/auth/me`, proxy del frontend al backend y healthcheck de la base. | En cada deploy a rehearsal y staging. |
| `scripts/smoke-site.sh` | Comprobaciones del contrato de la landing pública: contenido, título, healthcheck, assets y caché, HTML sin caché, cabeceras de seguridad y compresión. | En cada deploy de `dolynation-tetl-landing`. |
| `scripts/smoke-live.sh` | Prueba E2E liviana (1 lectura real) contra el ambiente desplegado. | Bajo demanda. |
| `scripts/check-schema-parity.mjs` | Paridad exacta entre `schema.ts` de Drizzle y PostgreSQL (`01-init.sql`): **24 tablas, 301 columnas**. | En el CI de `tlalli-infra` (`schema-sql`). |
| `scripts/e2e-staging.mjs` | Suite E2E contra el backend desplegado (28 casos). | Antes de aprobar paso final en staging. |
| `scripts/load-smoke.mjs` | Carga sostenida: 60 s de peticiones contra endpoints críticos. | Bajo demanda (`back#25`). |

> Un smoke test que no puede fallar no sirve de nada. Todos estos scripts
> salen con código distinto de cero si algo no cuadra, y el deploy se
> detiene.

### 3.6 Estáticas y de configuración

| Qué | Herramienta | Dónde |
| --- | --- | --- |
| Sintaxis de los workflows | `actionlint` | En los cuatro repos |
| Tipos | `tsc --noEmit` | `back`, `front` |
| Lint y formato | `eslint`, `prettier` | `back`, `front` |
| Enlaces de la documentación | `lychee` (modo offline) | `docs` |
| Sin claves reales | `check-no-real-keys.sh` | `back`, `front` |
| Auditoría de dependencias | `npm audit --omit=dev --audit-level=high` + Dependabot | `back`, `front` (ver [`QA-SEGURIDAD.md`](./QA-SEGURIDAD.md)) |
| Compose y scripts de deploy | `docker compose config` + `bash -n` + `apply-schema.sh` | `infra` |
| Formato del mensaje de commit | `commitlint` (husky) | `back`, `front` |

---

## 4. Herramientas

| Herramienta | Para qué | Repos |
| --- | --- | --- |
| **Jest** | Unitarias de backend (`ts-jest`) y de frontend (`next/jest`) | `back`, `front` |
| **React Testing Library** | Componentes de interfaz: se prueba lo que ve el usuario, no el estado interno | `front` |
| **Supertest** | Peticiones HTTP contra NestJS sobre PostgreSQL 15 en las E2E | `back` |
| **Playwright** | E2E de navegador (Chromium) y validación real del Route Handler BFF | `front` |
| **actionlint** | Sintaxis estricta de workflows de GitHub Actions | Los cuatro |
| **lychee** | Enlaces locales de la documentación | `docs` |
| **eslint** + **prettier** | Estilo y formato del código | `back`, `front` |
| **commitlint** (vía husky) | Que los mensajes de commit sigan Conventional Commits | `back`, `front` |
| **`npm audit` + Dependabot** | Monitoreo de vulnerabilidades en dependencias | `back`, `front` |
| **`check-no-real-keys.sh`** | Que ninguna clave o secreto real se versione | `back`, `front` |
| **`check-schema-parity.mjs`** | Paridad exacta entre Drizzle y PostgreSQL (24 tablas, 301 columnas) | `infra` |
| **`smoke-test.sh`** / **`smoke-site.sh`** | Contrato de cada ambiente desplegado | `infra` |
| **`load-smoke.mjs`** | Carga y latencia de endpoints críticos | `back` |
| **`e2e-staging.mjs`** | Suite E2E contra el ambiente desplegado | `back` |

### 4.1 Cobertura medida en CI (`2026-11-30`)

| | Backend (`atl-back #46514453168`, `v1.2.1`) | Frontend (`tonatiuh-front #46518354920`, `v2.3.0`) |
| --- | --- | --- |
| Cómo se mide | `npm run test:cov` (`jest --coverage`) | `npm test -- --coverage` |
| Umbral | **70 %** de líneas y sentencias (`coverageThreshold` en `jest.config.ts`) | **Informativo**: se mide y publica en cada PR sin bloquear |
| Artefacto | `backend-coverage` | `frontend-coverage` |
| Retención | 7 días | 14 días |
| Medido en `develop` | **73.47 %** sentencias · **59.32 %** ramas · **64.04 %** funciones · **74.68 %** líneas (81 suites, 691 tests) | **66.01 %** sentencias · **56.12 %** ramas · **63.62 %** funciones · **67.43 %** líneas (66 suites, 318 tests) |

> **El frontend no tiene umbral bloqueante aún.** Medir es el paso previo a
> exigirlo: el artefacto `frontend-coverage` ya se publica en cada corrida de
> CI (`66.01 %` sentencias / `67.43 %` líneas) para subir progresivamente sin
> bloquear entregas en paralelo. Ver [`conventions/testing.md`](../conventions/testing.md).

---

## 5. Criterios de entrada

Una tarea entra a pruebas cuando:

- [ ] La issue tiene sus **criterios de aceptación** y su **evidencia esperada**.
- [ ] El **alcance** está acotado y lo que no entra, escrito.
- [ ] Las **dependencias** están resueltas (o el bloqueo es del entorno, no del código).
- [ ] Existe el **código** que probar: una historia sin código no tiene pruebas unitarias, y una corrección sin reproducción no tiene prueba de regresión.
- [ ] Para un `fix`: existe una **reproducción** que falla antes del cambio.

## 6. Criterios de salida

Una tarea sale de pruebas cuando:

- [ ] `npm run verify` pasa en local (en `back` y `front`: `typecheck` + `lint` + `format` + tests).
- [ ] Los **checks del CI** del repo están en verde.
- [ ] Hay al menos una **prueba que falle sin el cambio** (para un `fix`, la reproducción; para un `feat`, la prueba nueva).
- [ ] El cambio que toca la **API** tiene su DTO documentado y su envelope respetado.
- [ ] Si añade un **código de error**: está en el catálogo y mapeado en los 4 idiomas del frontend.
- [ ] Si toca el **despliegue**: el compose y los runbooks siguen siendo ciertos.
- [ ] La **documentación** afectada está actualizada en el mismo PR.

Una **entrega** sale de pruebas cuando, además:

- [ ] La **matriz QA** (`TC-001`–`TC-026`) y el reporte [`QA-SEGURIDAD.md`](./QA-SEGURIDAD.md) están actualizados para el corte correspondiente.
- [ ] Los bugs encontrados están **reportados** con la plantilla `bug.yml` y tienen su `BUG-NNN`.
- [ ] La **checklist de salida a staging** está recorrida y validada.
- [ ] La **cobertura** no ha bajado respecto a la rama base.

---

## 7. Responsables

Los cinco integrantes del equipo, alineados con el [cronograma](./cronograma.md):

| Persona | Rol | Qué prueba | Alcance |
| --- | --- | --- | --- |
| **Jesús Alberto Villarreal Pérez** | Scrum Master / Lead Dev | Pruebas de carga y latencia (`back#25`); auditoría de seguridad de dependencias y secretos (`infra#9`); revisión general del código (`infra#3`). | Coordinación de la QA del sprint y del gate de salida. |
| **Sebastián Rodriguez Contreras** | Product Owner | Pruebas de integración del sprint (`back#6`); pruebas del módulo de vocabulario y evaluación (`back#14`); unitarias del motor de evaluación PNL (`back#24`); usabilidad y revisión responsivo (`front#13`). | Validación de aceptación de criterios y usabilidad. |
| **Aozmar Azael García Candela** | Desarrollador Backend (principal) | E2E del modo degradado ante fallos de la IA (`back#26`); motor de evaluación PNL (`back#12`, `back#22`, `back#23`). | Módulos de IA, prompts, moderación y motor de evaluación. |
| **José Elías Galarza Pedroza** | Desarrollador Backend (soporte) | Pruebas de rendimiento y manejo de errores de la IA (`back#18`); validación de seguridad (`back#27`); módulos de vocabulario y evaluación (`back#14`, `back#24`); suite E2E contra staging (`back#71`). | Endpoints, persistencia, seguridad API y suites E2E. |
| **Juan Antonio Deras Duron** | Desarrollador Frontend | Base de pruebas del frontend (`front#23`): unitarias con React Testing Library y E2E con Playwright; dashboard (`front#11`), gráficas (`front#15`), historial (`front#16`), MFA/sesiones y PWA. | Toda la interfaz: componentes, flujos y responsive. |

### 7.1 Cómo se reparte en la práctica

- **Backend**: Elías y Sebastián escriben las suites E2E de sus módulos;
  Azael cubre los módulos de IA y el motor de evaluación; Jesús cubre
  carga, seguridad y la revisión general.
- **Frontend**: Juan es el dueño de la base de pruebas de la interfaz
  (unitarias con RTL y E2E con Playwright). Sebastián y Juan revisan
  juntos la usabilidad y el responsive (`front#13`).
- **Infra**: Jesús es el dueño de los smoke tests, del pipeline de despliegue
  y de la auditoría de seguridad.
- **Docs**: Elías y Sebastián mantienen el manual de usuario y la matriz QA;
  Juan y Jesús validan la consistencia técnica.

> **Regla de equipo:** un PR lo aprueba **otra persona**. Quien escribe las
> pruebas de su propio módulo no es quien las valida.

---

## 8. Dónde mirar cuando algo falla

| Síntoma | Dónde mirar |
| --- | --- |
| El job `unit` falla en el frontend | `npm test` en local: el error trae el stack de Jest |
| El job `unit-and-static` falla en el backend | `npm run verify` (las E2E necesitan Postgres: ver [onboarding](../onboarding/setup.md)) |
| El job `e2e` falla en backend | Requiere el contenedor de Postgres 15: sin él falla con `ECONNREFUSED 127.0.0.1:5432` |
| El job `e2e` del frontend falla | `npx playwright install chromium` antes: el runner lo hace, en local hay que instalarlo |
| `openapi-guard` falla | El error indica qué campo cambió: el DTO y el contrato OpenAPI deben coincidir |
| El deploy falla en el healthcheck | El ambiente conserva la versión anterior; mirar `docker compose logs` en el servidor |
| El smoke test falla | Los mensajes van a stderr con el motivo (`scripts/smoke-test.sh` / `smoke-site.sh`) |
| Un caso de la matriz QA falla | Abrir la issue con la plantilla `bug.yml` citando el `TC-NNN` |
| `link-check` falla | Un enlace local roto: corregir la ruta relativa en el `.md` |

---

## Documentos relacionados

| Qué | Dónde |
| --- | --- |
| La matriz de casos funcionales (`TC-001`–`TC-026`) | [`QA-PRUEBAS.md`](./QA-PRUEBAS.md) |
| El reporte formal de QA y seguridad (`v2.x`) | [`QA-SEGURIDAD.md`](./QA-SEGURIDAD.md) |
| El índice de bugs conocidos | [`BUGS.md`](./BUGS.md) |
| Las convenciones de testing del código | [`../conventions/testing.md`](../conventions/testing.md) |
| La checklist de salida a staging | [`../operations/CHECKLIST-SALIDA-STAGING.md`](../operations/CHECKLIST-SALIDA-STAGING.md) |
| Los riesgos y las ceremonias por sprint | [`RIESGOS-Y-SCRUM-POR-SPRINTS.md`](./RIESGOS-Y-SCRUM-POR-SPRINTS.md) |
| Los entregables por sprint y sus responsables | [`cronograma.md`](./cronograma.md) |
| Levantar el entorno | [`../onboarding/setup.md`](../onboarding/setup.md) |
