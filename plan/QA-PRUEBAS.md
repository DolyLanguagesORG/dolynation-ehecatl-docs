# Matriz de pruebas QA (`v2.x`)

Bitácora y matriz de verificación funcional y de seguridad para **`v2.x`**
(`dolynation-atl-back v1.1.0`, `dolynation-tonatiuh-front v2.2.0`,
`dolynation-tlalli-infra v0.23.0`), cubriendo la evidencia automatizada en CI y
la validación manual en **`dev` (VPN)**
(`https://dev.dolynation.app` / `https://devplay.dolynation.app`) y
**`staging`** (`https://staging.dolynation.app` /
`https://stagingplay.dolynation.app`).

> **Cómo trabajar los hallazgos durante QA**
>
> 1. Si un caso falla, abre un issue usando la plantilla `bug.yml` **en el repo
>    donde vive la corrección** (`back`, `front`, `landing`, `infra` o `docs`).
> 2. Cita el identificador del caso (`TC-NNN`) en la descripción e indica la
>    **Severidad** y el **Entorno** (`CI`, `dev (VPN)` o `staging`).
> 3. El índice [`BUGS.md`](./BUGS.md) asigna un ID estable **`BUG-NNN`** y se
>    actualiza automáticamente los lunes o bajo demanda ejecutando
>    `gh workflow run bugs-index.yml -R DolyLanguagesORG/dolynation-ehecatl-docs`.

## Responsables y control

| Rol | Responsable | Área que valida |
| --- | --- | --- |
| **Lead QA / Infra** | Jesús Alberto Villarreal Pérez | Smoke tests, paridad de schema, despliegue staging y coordinación de seguridad |
| **QA Backend** | José Elías Galarza Pedroza | Suites E2E contra PostgreSQL 15, endpoints y seguridad de API |
| **QA Frontend** | Juan Antonio Deras Duron | Unitarias RTL, Playwright en Chromium, accesibilidad y PWA offline |
| **QA IA / Evaluación** | Aozmar Azael García Candela | Prompts, moderación multicapa, evaluación PNL y modo degradado |
| **Aprobación PO** | Sebastián Rodriguez Contreras | Criterios de aceptación y verificación funcional integral |

## Leyenda de estado

- **`PASS (CI)`**: cubierto y aprobado en las últimas corridas verdes de CI (`atl-back #46472772341`, `tonatiuh-front #46475067731` en PR `#247`, `tlalli-infra #46473096769`).
- **`Solo manual`**: depende de integraciones externas reales en vivo (SMTP Brevo, Cloudflare Turnstile en navegador real, tarjeta de prueba Stripe o salto entre dominios).
- **`Pendiente (staging v2.x)`**: pendiente de ejecución manual tras desplegar la versión `v2.x` en `staging`.
- **`OK`**: flujo verificado extremo a extremo sin errores bloqueantes en el entorno indicado.
- **`N/A`**: no aplica por diseño de red o ambiente.

---

## Matriz de casos de prueba (`TC-001`–`TC-026`)

| ID | Flujo / Módulo | Precondiciones y pasos clave | Resultado esperado | Evidencia CI (automatizada) | Staging `v2.x` | Bugs |
| --- | --- | --- | --- | --- | --- | --- |
| `TC-001` | **Landing → App** | Visitar landing pública y pulsar acceso/registro hacia la app web. | Carga correcta en `< 3 s` y redirección exacta al dominio de la app (`devplay` / `stagingplay`). | `Solo manual` (`scripts/smoke-site.sh` cubre landing) | Pendiente (`staging v2.x`) | — |
| `TC-002` | **Páginas legales y soporte** | Abrir `/terms`, `/privacy` y `/support` en español, inglés, francés e italiano. | Documentación legal renderizada en el idioma activo y enlaces consistentes en pie de página y auth. | `PASS (CI)` (`legal-docs.test.ts` en `front`) | Pendiente (`staging v2.x`) | — |
| `TC-003` | **Salud, versión y BFF** | Consultar `GET /api/v1/version`, `/version` y `GET /api/v1/health/ready` sobre HTTPS. | Código `200 OK`, TLS válido, cabecera `X-App-Version` y coincidencia con `versions.yml`. | `PASS (CI)` (`bootstrap-ordering.e2e-spec.ts`, `version-badge.spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-004` | **Cloudflare Turnstile** | Abrir `/login`, `/register` o `/forgot-password`; enviar con widget resuelto y sin token válido. | Permite el envío con verificación válida y rechaza peticiones sin token válido en producción/staging. | `PASS (CI)` (`captcha.e2e-spec.ts`, `captcha-turnstile.spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-005` | **Rate limit por IP** | Enviar intentos repetidos inválidos contra `/login` o `/forgot-password`. | Bloqueo temporal controlado con código HTTP `429` sin tumbar el servicio. | `PASS (CI)` (`ip-rate-limit.service.spec.ts`, `billing-rate-limit.service.spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-006` | **Registro + Brevo SMTP** | Registrar cuenta nueva con contraseña robusta y abrir el enlace recibido en `/verify-email`. | Correo entregado desde `no-reply@dolynation.app`; marca `email_verified_at` y habilita onboarding. | `PASS (CI)` (`auth-email-verification.e2e-spec.ts`, `auth-readings-q1.spec.ts`; entrega SMTP real: `Solo manual`) | Pendiente (`staging v2.x`) | — |
| `TC-007` | **Login, refresh y logout** | Iniciar sesión, recargar la aplicación (rotación silenciosa de refresh token) y cerrar sesión. | Cookie `HttpOnly` rotada en `auth_access_tokens`; el token revocado queda inválido en `logout`. | `PASS (CI)` (`auth.e2e-spec.ts`, `auth-readings-q1.spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-008` | **Recuperar contraseña (4 canales)** | Configurar pregunta secreta y teléfono E.164 en `/profile`; recuperar en `/forgot-password` vía correo, pregunta secreta, SMS o llamada y confirmar nueva contraseña en `/reset-password`. | Pregunta Argon2id en tiempo constante, OTP SHA-256 6 dígitos (máx. 5 intentos), token de reset de un solo uso y revocación global (`token_version`). | `PASS (CI)` (`auth-email.e2e-spec.ts`, `password-recovery.e2e-spec.ts`, `password-recovery.spec.ts`; entrega Twilio SMS/voz real: `Solo manual`) | Pendiente (`staging v2.x` + Twilio Trial) | — |
| `TC-009` | **Google OAuth PKCE** | Pulsar *Continuar con Google* en `/login`, autorizar y volver al callback BFF. | Intercambio PKCE validado contra JWKS; vincula o crea cuenta y establece sesión `HttpOnly`. | `PASS (CI)` (`auth-oauth.e2e-spec.ts`, `oauth-google.spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-010` | **Microsoft Entra ID OAuth** | Iniciar sesión con cuenta Microsoft personal o institucional (`/api/auth/oauth/microsoft`). | Callback válido con `tenant=common`, alta de vínculo en `user_oauth_accounts` y sesión activa. | `PASS (CI)` (`microsoft-oauth.provider.spec.ts`, `auth-oauth.e2e-spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-011` | **Bloqueo OAuth para `admin`** | Intentar acceso vía Google o Microsoft con un correo registrado con rol `admin`. | Rechazo explícito con error `AUTH_OAUTH_ADMIN_FORBIDDEN` sin emitir sesión. | `PASS (CI)` (`auth-oauth.e2e-spec.ts`, `route-guards.test.tsx`) | Pendiente (`staging v2.x`) | — |
| `TC-012` | **Onboarding y selección de plan** | Elegir plan en registro o `/select-plan` (`Dolly`, `Dolly Plus`, `Dolly Pro`). | Tarjetas renderizadas sin desbordes, límites claros y transición a preferencias o pago. | `PASS (CI)` (`onboarding-gating.spec.ts`, `subscription-language-flows.spec.ts`) | Pendiente (`staging v2.x`) | — (`BUG-007` cerrado) |
| `TC-013` | **Preferencias e idiomas** | Seleccionar idioma(s) de estudio y al menos 3 temas (incluyendo tema personalizado moderado). | Categorías validadas/cacheadas en `moderated_categories`; preferencias persistidas en `user_settings`. | `PASS (CI)` (`subscription-language-flows.e2e-spec.ts`, `layout-and-categories.spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-014` | **Generación de lectura IA** | Generar lectura desde `/` o `/generate` eligiendo idioma, categoría, dificultad y longitud. | Respuesta estructurada con conteo de palabras, caché `prompt_hash` y modo degradado controlado ante fallo IA. | `PASS (CI)` (`reading-cache.e2e-spec.ts`, `readings-eval-vocab-degraded.e2e-spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-015` | **Diccionario contextual y glosario** | Seleccionar palabra o frase en `/readings/[id]`, pedir explicación y guardar en `/glossary`. | Explicación contextual cacheada en `reading_explanations`, síntesis de audio y filtros en glosario. | `PASS (CI)` (`glossary-immersion.spec.ts`, `reading-cards-immersion.spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-016` | **Evaluación, racha e historial** | Escribir resumen (15–500 palabras) en `/readings/[id]/evaluate` y revisar `/readings/[id]/result` e `/history`. | Cálculo servidor (`45 % / 35 % / 20 %`), aprobación con `>= 80`, actualización de racha y registro en historial. | `PASS (CI)` (`readings-eval-vocab-degraded.e2e-spec.ts`, `concurrency.e2e-spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-017` | **Stripe Checkout (planes pagos)** | Contratar `Dolly Plus` o `Dolly Pro` en `staging` usando tarjeta de prueba `4242...` (`mxn`). | Retorno `/billing/return`, suscripción sincronizada en `billing_subscriptions` y actualización inmediata de límites. | `PASS (CI)` (`billing.e2e-spec.ts`; pasarela Stripe real: `Solo manual`) | Pendiente (`staging v2.x`) | — |
| `TC-018` | **Stripe desbloqueo de idioma** | Adquirir crédito único de cambio de idioma desde `/profile`. | Pago registrado sin duplicados (`fulfilled_at`) e incremento de `language_change_credits`. | `PASS (CI)` (`billing.e2e-spec.ts`; pasarela Stripe real: `Solo manual`) | Pendiente (`staging v2.x`) | — |
| `TC-019` | **Portal de facturación y webhooks** | Cambiar plan, actualizar tarjeta o cancelar suscripción y validar `POST /api/v1/billing/webhook`. | Deduplicación en `billing_webhook_events` y sincronización consistente del tier activo. | `PASS (CI)` (`billing.e2e-spec.ts`; webhook Stripe real: `Solo manual`) | Pendiente (`staging v2.x`) | — |
| `TC-020` | **Panel administrativo (`/admin`)** | Entrar con cuenta `admin`, listar usuarios, revisar `access_requests`, `audit_logs` y `error_logs`. | Trazabilidad por `requestId`, aprobación/rechazo de solicitudes con notificación y acceso restringido a `admin`. | `PASS (CI)` (`critical-endpoints.e2e-spec.ts`, `access-requests.e2e-spec.ts`, `admin-access-requests.spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-021` | **Amigos y rachas compartidas** | Enviar solicitud por correo o enlace (`/friends`), aceptar, copiar lectura en privado y crear racha compartida. | Respeta privacidad (sin exponer notas), valida bloqueos en `user_blocks` y avanza racha diaria en `friend_streaks`. | `PASS (CI)` (`friends.spec.ts`, `friendships.service.spec.ts`, `friend-streak.service.spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-022` | **PWA y modo sin conexión** | Instalar PWA desde sidebar, abrir lecturas cacheadas offline (`/offline`) y enviar resumen sin red. | Encole local seguro con `evaluation_operation_id`; al reconectar sincroniza una sola vez (idempotente). | `PASS (CI)` (`offline-pwa.spec.ts`, `offline-reading.spec.ts`, `concurrency.e2e-spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-023` | **Tour interactivo in-app** | Abrir el tour de bienvenida y el centro *Ayuda y tutoriales* desde el menú lateral o botón flotante. | Recorre pasos contextuales por pantalla, permite saltar o finalizar y repetir recorridos después. | `PASS (CI)` (`app-tour.spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-024` | **MFA (TOTP RFC 6238 + códigos de respaldo)** | Activar MFA en `/profile` escaneando QR SVG, guardar los 8 códigos de respaldo e iniciar sesión (contraseña y OAuth). | Secreto cifrado AES-256-GCM; login emite reto 2FA vía cookie `HttpOnly` `doly_mfa_challenge`; respaldo consume 1 solo uso. | `PASS (CI)` (`mfa-and-sessions.e2e-spec.ts`, `mfa-and-sessions.spec.ts`, `auth-mfa.service.spec.ts`) | Pendiente (`staging v2.x`) | — |
| `TC-025` | **Multisesiones y revocación por dispositivo** | Iniciar sesión en múltiples navegadores/dispositivos, inspeccionar la lista en `/profile`, revocar una sesión y probar *Cerrar todos los dispositivos*. | Lista `ip_address`, `user_agent` y `device_label`; revocar expulsa esa sesión; `logout-all` incrementa `token_version` e invalida todo de inmediato. | `PASS (CI)` (`mfa-and-sessions.e2e-spec.ts`, `mfa-and-sessions.spec.ts`, `active-sessions-card.test.tsx`) | Pendiente (`staging v2.x`) | — |
| `TC-026` | **Seguridad activa: CSRF, XSS, SQLi y 413** | Probar mutación BFF con `Origin` externo, payloads `<script>`/`onerror=`, cargas SQLi (`' OR 1=1 --`) y cuerpo mayor al límite. | BFF devuelve `403 RESOURCE_FORBIDDEN` + `Vary: Origin`; React escapa JSX sin ejecución; Drizzle evita SQLi; backend responde HTTP `413` controlado (ver [`QA-SEGURIDAD.md`](./QA-SEGURIDAD.md)). | `PASS (CI)` (`security-xss-sqli.e2e-spec.ts`, `bff-csrf.test.ts`, `xss-rendering.test.tsx`, `security-xss-csrf.spec.ts`) | Pendiente (`staging v2.x`) | — |

---

> **Nota sobre pagos en `dev`:** por diseño de red (`dev` aislado detrás de
> WireGuard + mTLS), Stripe no puede entregar webhooks entrantes a `devapi`.
> Por ello `dev` corre con `BILLING_PROVIDER=manual` y la pasarela completa de
> Stripe se prueba en `staging` (o en local con `stripe listen`). Ver
> [`../conventions/environment.md`](../conventions/environment.md#estrategia-por-ambiente-y-red-vpn--sandbox).
