# Plan de pruebas

> **Qué es:** el plan de pruebas de DolyNation: que se prueba, con que
> herramientas, quién prueba cada cosa y cuando se puede dar por buena una
> entrega.
>
> **Alcance de la versión:** la **v2.0.0** de la aplicación (la
> `app_version` del manifiesto `versions.yml`), es decir, el producto de los
> cinco sprints: registro y sesión, lecturas con IA, vocabulario con audio,
> evaluación por lenguaje natural, progreso y racha, módulo de pagos con
> Stripe, acceso con OAuth y panel de administración.
>
> **Complementa, no sustituye:** la matriz de casos funcionales
> [`QA-PRUEBAS.md`](./QA-PRUEBAS.md) (`TC-001`–`TC-020`) dice **que** se
> prueba en cada flujo; este documento dice **cómo**, **con qué** y
> **cuando**. El índice de bugs ([`BUGS.md`](./BUGS.md)) recoge lo que
> sale de aquí.

---

## 1. Objetivos

1. **Confiar en el despliegue.** Que una versión que llega a staging se
   pueda publicar sin sorpresas, porque hay una lista de comprobaciones
   pública y firmada ([`operations/CHECKLIST-SALIDA-STAGING.md`](../operations/CHECKLIST-SALIDA-STAGING.md)).
2. **Detectar los fallos antes de que lleguen al usuario.** Los fallos de
   la QA se reportan con la plantilla `bug.yml`, con severidad y entorno, y
   el equipo los ve en el tablero.
3. **Medir el estado de la base de pruebas.** Publicar la cobertura en cada
   PR (backend y frontend) para ver si la base crece o se encoge.
4. **Cubrir los riesgos que importan.** La cobertura de las pruebas sigue
   los riesgos del [plan de riesgos y Scrum](./RIESGOS-Y-SCRUM-POR-SPRINTS.md):
   el dinero (pagos), la seguridad (OAuth, admin, webhooks) y la calidad de
   lo que genera la IA.
5. **Ser reproducibles.** Una prueba que falla en CI debe fallar igual en
   local, yviceversa: por eso la base de datos de las e2e es PostgreSQL 15
   real, no una simulación.

---

## 2. Alcance

### 2.1 Qué entra

| Area | Se prueba | Cómo |
| --- | --- | --- |
| Autenticación | Registro, login, refresh, logout, recuperación, OAuth (Google, Microsoft) | Unit + e2e con Postgres real |
| Lecturas | Generación con IA, caché por `prompt_hash`, historial, límites | Unit + e2e |
| Vocabulario | Diccionario contextual, explicación profunda, TTS | Unit + e2e |
| Evaluación | Motor PNL (cobertura, precisión, coherencia), feedback, puntos | Unit + e2e |
| Progreso | Racha diaria, gráfica de puntos, dashboard | Unit + e2e + Playwright |
| Pagos | Checkout, suscripciones, desbloqueo de idioma, webhooks, portal, reembolsos | Unit + e2e contra Postgres 15 |
| Seguridad | Prompt injection, CAPTCHA, OAuth admin, roles, rate limit | Unit + e2e + smoke |
| Administracion | Usuarios, `error_logs`, `audit_logs`, trazabilidad por `requestId` | Unit + e2e |
| Interfaz | Render de vistas, flujos de a-z, responsive | Playwright (Chromium) |
| Infraestructura | Compose válido, migraciones, paridad Drizzle/SQL, deploy y smoke | Scripts + CI |
| Documentación | Enlaces internos, sintaxis de los workflows | lychee + actionlint |

### 2.2 Qué no entra (y por que)

| Fuera | Por que |
| --- | --- |
| Pruebas de carga en cada PR | Se ejecutan aparte (`back#25`, `scripts/load-smoke.mjs`) porque consumen minutos de runner. En el PR se comprueba que el smoke test pasa. |
| Pruebas contra `dev` (VPN) | Es el entorno de desarrollo diario, no un entorno de prueba: no hay datos ni configuración de QA. |
| Pagos reales | Sólo la tarjeta de prueba `4242 4242 4242 4242` en modo test. Nunca una tarjeta real. |
| Proveedores de IA reales | Las pruebas usan un proveedor simulado (`AIProvider` mockeado). Una clave real en un test gastaria cuota en cada push, por eso el guard `check-no-real-keys.sh` la prohibe. |
| La PWA offline completa | Es la v2 del producto y va en su propio carril (`feat/issue-131-pwa`). Cuando entre, este plan se amplia con sus casos. |
| Compatibilidad de navegadores | Sólo Chromium (el que usa el runner). Los demás navegadores no se prueban: no hay presupuesto para la matriz. |

---

## 3. Tipos de prueba

### 3.1 Unitarias — la lógica aislada

Prueban una función o un servicio sin tocar la base de datos ni la red.

- **Backend** (`dolynation-atl-back`): `*.spec.ts` junto al código, con
  `ts-jest`. Configuración en `jest.config.ts`.
- **Frontend** (`dolynation-tonatiuh-front`): `*.test.ts` / `*.test.tsx` con
  `next/jest` y `@testing-library/react`. Configuración en `jest.config.mjs`.

Ejemplos reales de lo que cubren: el catálogo de códigos de error
(`error-codes.spec.ts`), el filtro de excepciones que no filtra mensajes
internos (`all-exceptions.filter.spec.ts`), el hash de la contraseña, el
motor de puntuación PNL, la sanitización contra prompt injection
(`prompt-injection.guard.ts`), el caché por `prompt_hash`
(`reading-caché.service.ts`) y los componentes de interfaz con React
Testing Library.

### 3.2 End-to-end — el contrato HTTP completo

Levantan la aplicación de NestJS contra un **PostgreSQL 15 real** (con
contenedor de servicio en CI) y hacen peticiones HTTP con `supertest`.

- Configuración propia: `test/jest-e2e.json` (separada de las unitarias
  para que `npm run verify` no exija base de datos).
- Suites reales: `auth.e2e-spec.ts`, `auth-oauth.e2e-spec.ts`,
  `billing.e2e-spec.ts`, `concurrency.e2e-spec.ts`,
  `readings-eval-vocab-degraded.e2e-spec.ts`, `critical-endpoints.e2e-spec.ts`,
  `openapi-envelope.e2e-spec.ts` y otras.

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

- `dolynation-tonatiuh-front`, con `playwright.config.ts`.
- El `webServer` levanta `next dev` sólo; la suite `live-backend` (que pega
  contra el backend desplegado) queda fuera salvo que se defina
  `E2E_TARGET`.
- El **API mock** (`e2e/support/mock-api.ts`) es el que habla con la app:
  las pruebas nunca dependen del backend real ni gastan cuota de IA.
- Cubre los flujos de a-z: registro, generación, lectura, evaluación,
  historial, plan y pago.

### 3.5 De smoke — el despliegue responde

Scripts de `dolynation-tlalli-infra`, que corren **dentro** del deploy:

| Script | Qué comprueba | Cuando |
| --- | --- | --- |
| `scripts/smoke-test.sh` | 8 comprobaciones del ambiente de la app: `/health/live`, `/health/ready`, la versión desplegada contra el manifiesto, la cabecera `X-App-Versión`, que el login devuelve token, que `/auth/me` responde, el proxy del frontend al backend y el healthcheck de la base. | En cada deploy a rehearsal (8/8) y a staging (9/9). |
| `scripts/smoke-site.sh` | 11 comprobaciones del contrato de la landing: contenido, título, healthcheck, assets y su caché, que el HTML no se cachea, cabeceras de seguridad y compresión. | En cada deploy del sitio. |
| `scripts/smoke-live.sh` | Comprobaciones contra el ambiente ya desplegado. | Bajo demanda. |
| `scripts/check-schema-parity.mjs` | Que el schema de Drizzle y el SQL de PostgreSQL coincidan (22 tablas, 271 columnas). | En el CI de infra. |
| `scripts/e2e-staging.mjs` | La suite E2E contra el backend desplegado (28 casos). | Antes de promover a producción. |
| `scripts/load-smoke.mjs` | Carga sostenida: 60 s de peticiones contra los endpoints críticos. | A demanda, en el S5 (`back#25`). |

> Un smoke test que no puede fallar no sirve de nada. Todos estos scripts
> salen con código distinto de cero si algo no cuadra, y el deploy se
> detiene.

### 3.6 Estaticas y de configuración

| Qué | Herramienta | Dónde |
| --- | --- | --- |
| Sintaxis de los workflows | `actionlint` | En los cuatro repos |
| Tipos | `tsc --noEmit` | `back`, `front` |
| Lint y formato | `eslint`, `prettier` | `back`, `front` |
| Enlaces de la documentación | `lychee` (modo offline) | `docs` |
| Sin claves reales | `check-no-real-keys.sh` | `back`, `front` |
| Sin vulnerabilidades altas | `npm audit --omit=dev --audit-level=high` | `back`, `front` |
| Compose válido | `docker compose config` | `infra` |
| Formato del mensaje de commit | `commitlint` (husky) | `back`, `front` |

---

## 4. Herramientas

| Herramienta | Para que | Repos |
| --- | --- | --- |
| **Jest** | Unitarias de backend (con `ts-jest`) y de frontend (con `next/jest`) | `back`, `front` |
| **React Testing Library** | Componentes de interfaz: se prueba lo que ve el usuario, no el estado interno | `front` |
| **Supertest** | Peticiones HTTP contra la app de NestJS en las e2e | `back` |
| **Playwright** | E2E de navegador (Chromium) con la API simulada | `front` |
| **actionlint** | Sintaxis de los workflows de GitHub Actions | los cuatro |
| **lychee** | Enlaces de la documentación (modo offline: sólo los locales) | `docs` |
| **eslint** + **prettier** | Estilo y formato del código | `back`, `front` |
| **commitlint** (vía husky) | Que los mensajes de commit sigan Conventional Commits | `back`, `front` |
| **`npm audit`** | Dependencias sin vulnerabilidades `high`/`critical` | `back`, `front` |
| **`check-no-real-keys.sh`** | Que ninguna clave real se versione | `back`, `front` |
| **`check-schema-parity.mjs`** | Paridad entre el schema de Drizzle y el SQL | `infra` |
| **`smoke-test.sh`** / **`smoke-site.sh`** | El contrato de cada ambiente desplegado | `infra` |
| **`load-smoke.mjs`** | Carga y latencia de los endpoints críticos | `back` |
| **`e2e-staging.mjs`** | La suite E2E contra el ambiente desplegado | `back` |

### 4.1 La cobertura

| | Backend | Frontend |
| --- | --- | --- |
| Cómo se mide | `npm run test:cov` (`jest --coverage`) | `npm test -- --coverage` |
| Umbral | **70 %** de líneas y de sentencias (`coverageThreshold` en `jest.config.ts`) | **Ninguno**: se mide y se pública, no bloquea |
| Artefacto | `backend-coverage` | `frontend-coverage` |
| Retencion | 7 días | 14 días |
| Medido hoy | 73.58 % de sentencias, 74.93 % de líneas | 67.25 % de sentencias, 68.67 % de líneas |

> **El frontend no tiene umbral a propósito.** Medir es el paso previo a
> poder exigirlo: hoy está en 67 %, así que un umbral del 70 % (el del
> backend) dejaría el CI en rojo de inmediato. Se sube cuando la base de
> pruebas lo sostenga.
>
> El umbral vive en el código (`jest.config.ts`), no en este documento:
> ver [`conventions/testing.md`](../conventions/testing.md) para el detalle.

---

## 5. Criterios de entrada

Una tarea entra a pruebas cuando:

- [ ] La issue tiene sus **criterios de aceptación** y su **evidencia esperada**.
- [ ] El **alcance** está acotado y lo que no entra, escrito.
- [ ] Las **dependencias** están resueltas (o el bloqueo es del entorno, no del código).
- [ ] Existe el **código** que probar: una historia sin código no tiene pruebas unitarias, y una corrección sin reproducción no tiene prueba de regresión.
- [ ] Para un `fix`: existe una **reproducción** que falla antes del cambió.

## 6. Criterios de salida

Una tarea sale de pruebas cuando:

- [ ] `npm run verify` pasa en local (en `back` y `front`: `typecheck` + `lint` + `format` + tests).
- [ ] Los **checks del CI** del repo están en verde.
- [ ] Hay al menos una **prueba que falle sin el cambió** (para un `fix`, la reproducción; para un `feat`, la prueba nueva).
- [ ] El cambió que toca la **API** tiene su DTO documentado y su envelope respetado.
- [ ] Si añade un **código de error**: está en el catálogo y mapeado en los 4 idiomas del frontend.
- [ ] Si toca el **despliegue**: el compose y los runbooks siguen siendo ciertos.
- [ ] La **documentación** afectada está actualizada en el mismo PR.

Una **entrega** sale de pruebas cuando, además:

- [ ] La **matriz QA** (`TC-001`–`TC-020`) está ejecutada en el ambiente indicado.
- [ ] Los bugs encontrados están **reportados** con la plantilla `bug.yml` y tienen su `BUG-NNN`.
- [ ] La **checklist de salida a staging** está recorrida y firmada.
- [ ] La **cobertura** no ha bajado respecto a la rama base.

---

## 7. Responsables

Los cinco integrantes del equipo, con lo que cada uno tiene asignado hoy en
el [cronograma](./cronograma.md).

| Persona | Rol | Qué prueba | Alcance |
| --- | --- | --- | --- |
| **Jesús Alberto Villarreal Pérez** | Scrum Master / Lead Dev | Pruebas de carga y latencia (`back#25`); auditoría de seguridad de dependencias y secretos (`infra#9`); revisión general del código (`infra#3`). | Coordinación de la QA del sprint y del gate de salida. |
| **Sebastián Rodriguez Contreras** | Product Owner | Pruebas de integración del sprint (`back#6`); pruebas del módulo de vocabulario y evaluación (`back#14`); unitarias del motor de evaluación PNL (`back#24`); usabilidad y revisión responsivo (`front#13`). | Validación de que lo entregado cumple los criterios de aceptación: es quién acepta la entrega. |
| **Aozmar Azael García Candela** | Desarrollador Backend (principal) | E2E del modo degradado ante fallos de la IA (`back#26`); motor de evaluación PNL (`back#12`, `back#22`, `back#23`). | Módulos de IA, prompts y motor de evaluación. |
| **José Elías Galarza Pedroza** | Desarrollador Backend (soporte) | Pruebas de rendimiento y manejo de errores de la IA (`back#18`); validación de seguridad (`back#27`); pruebas de los módulos de vocabulario y evaluación (`back#14`, `back#24`); suite E2E contra staging (`back#71`). | Endpoints, persistencia y suites e2e. |
| **Juan Antonio Deras Duron** | Desarrollador Frontend | Base de pruebas del frontend (`front#23`): unitarias con React Testing Library y E2E con Playwright; dashboard (`front#11`), gráficas de puntos (`front#15`) e historial paginado (`front#16`). | Toda la interfaz: componentes, flujos y responsive. |

### 7.1 Cómo se reparte en la práctica

- **Backend**: Elías y Sebastián escriben las suites e2e de sus módulos;
  Azael cubre los módulos de IA y el motor de evaluación; Jesús cubre
  carga, seguridad y la revisión general.
- **Frontend**: Juan es el dueño de la base de pruebas de la interfaz
  (unitarias con RTL y E2E con Playwright). Sebastián y Juan revisan
  juntos la usabilidad y el responsive (`front#13`).
- **Infra**: Jesús es el dueño de los smoke tests, del pipeline de despliegue
  y de la auditoría de seguridad.
- **Docs**: Sebastián mantiene la documentación final (`docs#3`) y la matriz
  de QA; Juan revisa el contenido.

> **Regla de equipo:** un PR lo aprueba **otra persona**. Quién escribe las
> pruebas de su propio módulo no es quién las valida.

---

## 8. Dónde mirar cuando algo falla

| Síntoma | Dónde mirar |
| --- | --- |
| El job `unit` falla en el frontend | `npm test` en local: el error trae el stack de Jest |
| El job `unit-and-static` falla en el backend | `npm run verify` (los e2e necesitan Postgres: `docker compose up -d` según el [onboarding](../onboarding/setup.md)) |
| El job `e2e` falla | Requiere el contenedor de Postgres 15: sin el, falla con `ECONNREFUSED 127.0.0.1:5432` |
| El job `e2e` del frontend falla | `npx playwright install chromium` antes: el runner lo hace, local no |
| `openapi-guard` falla | El error dice que campo se movió: el DTO y el contrato no coinciden |
| El deploy falla en el healthcheck | El ambiente se queda con la versión anterior; mirar `docker compose logs` en el servidor |
| El smoke test falla | Los mensajes van a stderr con el motivo: `scripts/smoke-test.sh` en el servidor |
| Un caso de la matriz QA falla | Abrir la issue con la plantilla `bug.yml` citando el `TC-NNN` |
| `link-check` falla | Un enlace local roto: se arregla el `.md` |

---

## Documentos relacionados

| Qué | Dónde |
| --- | --- |
| La matriz de casos funcionales (`TC-001`–`TC-020`) | [`QA-PRUEBAS.md`](./QA-PRUEBAS.md) |
| El índice de bugs conocidos | [`BUGS.md`](./BUGS.md) |
| Las convenciones de testing del código | [`conventions/testing.md`](../conventions/testing.md) |
| La checklist de salida a staging | [`operations/CHECKLIST-SALIDA-STAGING.md`](../operations/CHECKLIST-SALIDA-STAGING.md) |
| Los riesgos y las ceremonias por sprint | [`RIESGOS-Y-SCRUM-POR-SPRINTS.md`](./RIESGOS-Y-SCRUM-POR-SPRINTS.md) |
| Los entregables por sprint y sus responsables | [`cronograma.md`](./cronograma.md) |
| Levantar el entorno | [`onboarding/setup.md`](../onboarding/setup.md) |
