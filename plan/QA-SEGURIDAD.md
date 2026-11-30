# Reporte formal de QA y Seguridad (`v2.3.0`)

> **Alcance:** versión `v2.3.0` de DolyNation (`dolynation-atl-back v1.2.1`,
> `dolynation-tonatiuh-front v2.3.0`, `dolynation-tlalli-infra v0.24.0`,
> manifiesto `app_version: 2.3.0` en `versions.yml`, desplegada en `staging`
> mediante `rc-2.3.0`).
>
> **Fecha de corte:** 2026-11-30 · **Complementa:**
> [`PLAN-DE-PRUEBAS.md`](./PLAN-DE-PRUEBAS.md) y
> [`QA-PRUEBAS.md`](./QA-PRUEBAS.md).

---

## 1. Resumen ejecutivo

La superficie de seguridad de DolyNation fue verificada mediante pruebas
unitarias, de integración sobre PostgreSQL 15 real, pruebas E2E de navegador
(Playwright + BFF real de Next.js) integradas en CI en cada pull request y
comprobaciones en vivo contra `staging` (`https://stagingplay.dolynation.app`).

| Indicador | Backend (`atl-back v1.2.1`) | Frontend (`tonatiuh-front v2.3.0`) | Infraestructura (`tlalli-infra v0.24.0`) |
| --- | --- | --- | --- |
| Suites unitarias en CI | **81/81** (691 tests) | **66/66** (318 tests) | — |
| Cobertura de código | **73.47 %** sentencias / **74.68 %** líneas (umbral bloqueante `>= 70 %`) | **66.01 %** sentencias / **67.43 %** líneas | — |
| Suites E2E en CI | **20/20** (117 tests sobre PG 15) | **17/17** specs activos (60 tests en Chromium/offline) | Paridad Drizzle/SQL: **24 tablas, 301 columnas** |
| Alertas abiertas en Dependabot | **0 abiertas** (`#1 esbuild`, `#3 minimatch` = `fixed`; `#2 glob` = `auto_dismissed`) | **0 abiertas** | **0 abiertas** |
| Auditoría `npm audit --omit=dev --audit-level=high` | **0 vulnerabilidades** | **2 avisos `high` transitivos** (`deepmerge-ts <8.0.0` vía `flowbite-react`, sin fix no disruptivo) | — |
| Guard de secretos en CI | `check-no-real-keys.sh` + Push Protection | `check-no-real-keys.sh` + Push Protection | Push Protection + GitHub Environments |

> **Transparencia de alcance:** las métricas automatizadas de CI corresponden a
> las corridas verdes en `develop` (`atl-back #46514453168`, `tonatiuh-front
> #46518354920` y `tlalli-infra #46518469829`). Tras desplegar **`rc-2.3.0`**
> en `rehearsal` (`#46521252538`, smoke `8/8`) y **`staging`**
> (`#46521252542`, smoke `9/9`), se verificaron en vivo sobre
> `https://stagingplay.dolynation.app` la salud (`200`), versión (`2.3.0` /
> `1.2.1`), `e2e-staging.mjs` (`8/8`), rutas OpenAPI (`18` rutas MFA, sesiones
> y recuperación), defensa CSRF BFF (`403 RESOURCE_FORBIDDEN` + `Vary: Origin`
> con origen externo), bloqueo Turnstile en `/auth/recovery/options` (`400
> CAPTCHA_REQUIRED`) y PWA real en Chromium (`/serwist/sw.js` activo + modo
> offline). Las pruebas interactivas con usuario autenticado, correo Brevo SMTP,
> tarjeta de prueba Stripe y recepción de SMS/llamada real Twilio quedan listas
> para su demostración manual guiada.

---

## 2. Responsables de QA y seguridad

| Integrante | Rol | Alcance en seguridad y QA |
| --- | --- | --- |
| **Jesús Alberto Villarreal Pérez** | Scrum Master / Lead Dev | Auditoría de dependencias y secretos (`infra#9`), revisión general (`infra#3`), smoke tests y despliegue controlado. |
| **José Elías Galarza Pedroza** | Backend (soporte / QA) | Suites E2E contra PostgreSQL 15, validación de seguridad backend (`back#27`), contratos OpenAPI y estabilidad de endpoints. |
| **Juan Antonio Deras Duron** | Frontend | Pruebas RTL/Jest, seguridad de renderizado JSX, BFF CSRF y flujos Playwright en Chromium. |
| **Aozmar Azael García Candela** | Backend (IA / evaluación) | Guardas anti prompt-injection, moderación multicapa de categorías y modo degradado ante fallos del proveedor IA. |
| **Sebastián Rodriguez Contreras** | Product Owner | Aceptación funcional contra criterios de rúbrica, pruebas de integración y validación final de entrega. |

---

## 3. Matriz de controles OWASP y evidencia verificada

| Categoría OWASP | Control implementado | Dónde vive en código | Evidencia automatizada / resultado |
| --- | --- | --- | --- |
| **A01 — Control de acceso y CSRF** | Cookies `HttpOnly; SameSite=Lax` gestionadas en BFF (`doly_refresh`, `doly_mfa_challenge`), RBAC (`JwtAuthGuard`, `AdminGuard`, `SubscriptionGuard`) y validación estricta de `Origin`, `Referer` y `Sec-Fetch-Site` para mutaciones en `/api/v1/*` (`403 RESOURCE_FORBIDDEN` + `Vary: Origin`). | [`dolynation-tonatiuh-front`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/blob/develop/src/lib/server/bff-csrf.ts) · [`route.ts`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/blob/develop/src/app/api/v1/%5B...path%5D/route.ts) | **PASS (CI):** 7 unit tests (`bff-csrf.test.ts`), 2 E2E Playwright (`e2e/security-xss-csrf.spec.ts` contra BFF real) y `critical-endpoints.e2e-spec.ts`. |
| **A02 — Fallos criptográficos y secretos** | Hashing de contraseñas con **Argon2id**; cifrado autenticado **AES-256-GCM** para secretos TOTP; hashes **SHA-256** para tokens de correo, códigos de respaldo MFA y enlaces de amistad; secreto de Stripe/AI/JWT fuera del repo (`check-no-real-keys.sh` + Push Protection). | `src/modules/auth/mfa/auth-mfa.service.ts` · `scripts/check-no-real-keys.sh` | **PASS (CI):** verificado en `auth-mfa.service.spec.ts`, `mfa-and-sessions.e2e-spec.ts` y step `check-no-real-keys.sh` en ambos repositorios. |
| **A03 — Inyección SQL (SQLi)** | Consultas tipadas y parametrizadas con **Drizzle ORM** sobre PostgreSQL 15; rechazo explícito de payloads de inyección en DTOs, búsquedas y autenticación sin exponer trazas SQL. | `src/database/drizzle/` · `src/modules/admin/` · `src/modules/readings/` | **PASS (CI):** `test/security-xss-sqli.e2e-spec.ts` (4 suites/casos activos contra PG 15 incluyendo `' OR 1=1 --`, `UNION SELECT` y `'; DROP TABLE users; --`). |
| **A03 — Cross-Site Scripting (XSS)** | Escape automático de React JSX sin uso de `dangerouslySetInnerHTML`, combinado con sanitización de entrada y cabeceras HTTP de **Helmet** (`X-Content-Type-Options: nosniff`, `X-Frame-Options`, `Referrer-Policy`). | `dolynation-tonatiuh-front/src/` · `dolynation-atl-back/src/main.ts` | **PASS (CI):** `src/components/security/xss-rendering.test.tsx` (2 casos RTL) y `e2e/security-xss-csrf.spec.ts` (sin ejecución de `window.__xssExecuted` en Chromium). |
| **A03 — Prompt Injection (IA)** | Aislamiento con delimitadores XML (`<tag>...</tag>`), neutralización de etiquetas/comillas triples y cálculo de calificación final en servidor (`45 %` cobertura, `35 %` precisión, `20 %` coherencia; umbral `80`). | [`prompt-injection.guard.ts`](https://github.com/DolyLanguagesORG/dolynation-atl-back/blob/develop/src/modules/readings/prompt-injection.guard.ts) | **PASS (CI):** `prompt-injection.guard.spec.ts` y `language-purity.guard.spec.ts` en `unit-and-static`. |
| **A04 / A05 — Validación de entrada, Mass Assignment y DoS por tamaño** | `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true })`, validación de variables de entorno con Zod y mapeo explícito de `PayloadTooLargeError` de `body-parser` a **HTTP `413`** (en lugar de `500`) en `AllExceptionsFilter`. | `src/common/errors/all-exceptions.filter.ts` · `src/config/env.validation.ts` | **PASS (CI):** `all-exceptions.filter.spec.ts` y `test/security-xss-sqli.e2e-spec.ts` (verifica rechazo `400` a campos extra y `413` ante cargas excesivas). |
| **A07 — Autenticación, MFA y Multisesiones** | JWT de corta duración + refresh token opaco rotado con hash y metadatos de dispositivo (`ip_address`, `user_agent`, `device_label`); **MFA TOTP RFC 6238** con 8 códigos de respaldo SHA-256 de un solo uso; reto 2FA por cookie `doly_mfa_challenge` para login clásico y **OAuth Google/Microsoft**; revocación individual por dispositivo y global mediante `users.token_version`. | `src/modules/auth/` · `src/app/profile/_components/` | **PASS (CI):** `test/mfa-and-sessions.e2e-spec.ts` (backend PG 15), `totp.util.spec.ts`, `auth-mfa.service.spec.ts`, `security-mfa-card.test.tsx`, `active-sessions-card.test.tsx`, `totp-qr-code.test.tsx` y `e2e/mfa-and-sessions.spec.ts` (3 escenarios Playwright). |
| **A05 / A07 — Fuerza bruta y bots** | `IpRateLimitGuard` (HTTP `429`), `CaptchaGuard` (Cloudflare Turnstile en flujos públicos sensibles) y bloqueo de acceso OAuth para cuentas administrativas (`AUTH_OAUTH_ADMIN_FORBIDDEN`). | `src/modules/security/` · `src/modules/auth/oauth/` | **PASS (CI):** `captcha.guard.spec.ts`, `ip-rate-limit.service.spec.ts`, `captcha.e2e-spec.ts` y `auth-oauth.e2e-spec.ts`. |
| **A06 — Componentes vulnerables y desactualizados** | Eliminación de paquete no utilizado `drizzle-kit` (eliminando vulnerabilidad en `esbuild`), override en `npm` para `minimatch` (`^11.0.9`) y monitoreo activo con Dependabot en los 4 repositorios. | `dolynation-atl-back/package.json` · `.github/dependabot.yml` | **0 alertas Dependabot abiertas** en back y front (`esbuild` `#1` y `minimatch` `#3` en estado `fixed`). Ver nota de auditoría en §4. |
| **A09 — Registro, monitoreo y trazabilidad** | Bitácora CRUD con estado anterior/posterior en `audit_logs`, captura centralizada de excepciones en `error_logs` y correlación por `requestId` (`x-request-id`) en JSON (`nestjs-pino`), consultable desde `/admin`. | `src/modules/logs/` · `src/modules/admin/` | **PASS (CI):** cubierto en `critical-endpoints.e2e-spec.ts` y pruebas unitarias de `logs`/`admin`. |

---

## 4. Auditoría de dependencias y postura de alertas (`2026-11-30`)

| Repositorio | Estado Dependabot (GitHub) | Resultado `npm audit` | Detalle técnico |
| --- | --- | --- | --- |
| `dolynation-atl-back` | **0 abiertas** (`#1 esbuild` = `fixed`, `#3 minimatch` = `fixed`, `#2 glob` = `auto_dismissed`) | `--omit=dev --audit-level=high`: **0 vulnerabilidades**. Con `devDependencies`: **0 `high`/`critical`**, 18 `moderate` en herramientas dev (`@nestjs/cli`, `jest` / `glob`). | Corrección aplicada en `back#219`: retiro de `drizzle-kit` no usado y `overrides` de `minimatch` a `^11.0.9` sin romper ESLint. |
| `dolynation-tonatiuh-front` | **0 abiertas** | `--omit=dev --audit-level=high`: **2 avisos `high`** en dependencia transitiva `deepmerge-ts <8.0.0` (requerida por `flowbite-react >=0.11.0`, `GHSA-ggr8-5vv4-36mx`). | Sin parche no disruptivo en `flowbite-react`; la superficie expuesta requiere grafos de objetos recursivos profundos y no recibe objetos arbitrarios de usuario sin esquema validado. Queda en seguimiento. |
| `dolynation-tlalli-infra` | **0 abiertas** | N/A | Rulesets, `backup-db.sh` con `umask 077` (respaldos `0600`), TLS Cloudflare Full (strict) y aislamiento por subdominio/red. |

---

## 5. Pruebas activas de seguridad destacadas (inventarios exactos)

### 5.1 Backend (`dolynation-atl-back`, PostgreSQL 15 en CI)
- `test/security-xss-sqli.e2e-spec.ts` (**4 pruebas**): inyección SQL clásica en login/búsquedas/parámetros, preservación literal sin ejecución ni error SQL, rechazo de propiedades no declaradas (`Mass Assignment`) y respuesta HTTP **`413`** (en lugar de `500`) ante payloads que exceden el límite del parser.
- `test/mfa-and-sessions.e2e-spec.ts` (**2 flujos completos**): alta/confirmación/verificación TOTP RFC 6238, consumo único de códigos de respaldo, listado de sesiones activas con metadatos de dispositivo, revocación remota individual (`DELETE /api/v1/auth/sessions/:id`) e invalidación global inmediata por incremento de `users.token_version` (`POST /api/v1/auth/logout-all`).
- `test/password-recovery.e2e-spec.ts`: configuración y recuperación multi-canal (pregunta secreta con Argon2id y verificación en tiempo constante, envío y confirmación OTP SHA-256 de 6 dígitos con bloqueo tras 5 fallos para SMS y llamada vía `mock`, emisión/consumo de token de restablecimiento y cierre de sesiones).
- `test/concurrency.e2e-spec.ts`, `test/captcha.e2e-spec.ts` y `test/auth-oauth.e2e-spec.ts`: idempotencia de evaluación offline, bloqueo de Cloudflare Turnstile inválido y restricción OAuth para administradores.

### 5.2 Frontend y BFF (`dolynation-tonatiuh-front`, Jest + Playwright Chromium)
- `src/lib/server/bff-csrf.test.ts` (**7 tests**): permite métodos seguros (`GET`/`HEAD`/`OPTIONS`), bloquea `Sec-Fetch-Site: cross-site`, origen cruzado en `Origin`, origen `null`, `Referer` cruzado y mutaciones con cookie de sesión sin cabecera de origen; permite origen coincidente (incluyendo proxies con `x-forwarded-proto`/`x-forwarded-host`).
- `src/components/security/xss-rendering.test.tsx` (**2 tests**): verifica que cadenas con `<script>`, `<img onerror=...>` y enlaces maliciosos se renderizan como texto plano sin ejecución ni nodos ejecutables en vistas de lectura.
- `e2e/security-xss-csrf.spec.ts` (**2 tests E2E**): dispara `POST /api/v1/...` contra el **Route Handler real del BFF** simulando un `Origin` externo malicioso (`403 RESOURCE_FORBIDDEN` + `Vary: Origin`) y verifica renderizado seguro anti-XSS en el visor de lectura en Chromium.
- `e2e/mfa-and-sessions.spec.ts` (**3 tests E2E**): activación MFA con QR SVG y descarga/copia de códigos de respaldo, desafío MFA obligatorio en login con contraseña/OAuth y revocación de sesión por dispositivo en `/profile`.
- `e2e/password-recovery.spec.ts`: configuración en `/profile` (`#security-recovery`) y recuperación en `/forgot-password` mediante los 4 canales (correo, pregunta secreta, SMS y llamada) hasta `/reset-password`.

---

## 6. Riesgos residuales y puntos de atención

| ID / Referencia | Descripción | Mitigación actual y decisión |
| --- | --- | --- |
| **`M-4`** (`back#150`) | Lock en memoria para operaciones concurrentes de facturación en `BillingService`. | Suficiente mientras el backend opere con **1 réplica** en Docker Compose; obligatorio migrar a lock distribuido (`pg_advisory_lock` o Redis) antes de escalar horizontalmente. |
| **Recuperación de contraseña (Criterio 12)** | Implementada en los **4 canales** en backend y frontend y desplegada en `staging v2.3.0`: correo electrónico (Brevo SMTP, token SHA-256 60 min), **pregunta secreta** (Argon2id en tiempo constante), **SMS** y **llamada telefónica** (`PhoneRecoveryProvider`: `mock` en desarrollo/CI, **Twilio Verify v2** configurado en `staging` y `prod`). | Pruebas unitarias (`691` back / `318` front), E2E (`password-recovery.e2e-spec.ts`, `password-recovery.spec.ts`), rutas OpenAPI, defensa CSRF (`403 RESOURCE_FORBIDDEN`) y fail-closed Turnstile en `/auth/recovery/options` (`400 CAPTCHA_REQUIRED`) verificados en `staging`; entrega SMS/llamada en vivo con **Twilio Trial** lista para demostración con número verificado del equipo (`+528719165776`). |
| **Verificación en vivo de `staging v2.3.0`** | El entorno `staging` activo ya corre **`v2.3.0`** (`atl-back v1.2.1` + `tonatiuh-front v2.3.0`) tras `rc-2.3.0` (`#46521252542`). | Smoke test (`9/9`), `e2e-staging.mjs` (`8/8`), CSRF BFF (`403`), rutas `401` y PWA (`/serwist/sw.js` + `/offline`) verificados en vivo; falta completar el recorrido interactivo humano en [`QA-PRUEBAS.md`](./QA-PRUEBAS.md) y [`CHECKLIST-SALIDA-STAGING.md`](../operations/CHECKLIST-SALIDA-STAGING.md) antes de promover a `main`. |
