# Arquitectura — overview

Cómo está organizado el backend (`dolynation-atl-back v1.2.1`) y cómo fluye un
request desde que llega al servidor hasta que vuelve la respuesta.

## Vista de módulos

```
                  ┌─────────────────────────────────────────┐
                  │           Bootstrap (main.ts)           │
                  │  helmet, CORS, rawBody, ValidationPipe  │
                  └────────────────────┬────────────────────┘
                                       │
                  ┌────────────────────▼────────────────────┐
                  │                AppModule                │
                  │  ConfigModule (Zod) · Schedule · Logger │
                  │  DatabaseModule · CommonModule (Global) │
                  └────────────────────┬────────────────────┘
                                       │
   ┌───────────────┬───────────┬───────┴───┬───────────────┬──────────────┐
   ▼               ▼           ▼           ▼               ▼              ▼
┌──────┐     ┌───────────┐ ┌────────┐ ┌─────────┐   ┌────────────┐  ┌──────────┐
│ auth │     │ readings  │ │billing │ │security │   │  settings  │  │  admin   │
│mfa   │     │evaluation │ │subscr. │ │mail     │   │  history   │  │logs/audit│
│oauth │     │friendships│ │acc.req.│ │recovery │   │            │  │          │
└──┬───┘     └─────┬─────┘ └───┬────┘ └────┬────┘   └──────┬─────┘  └────┬─────┘
   │               │           │           │               │             │
   └───────────────┴───────────┴───────────┴───────────────┴─────────────┘
                                       │
                ┌──────────────────────▼──────────────────────┐
                │       PostgreSQL 15 (Drizzle · 24 tablas)   │
                │ MiniMax/Gemini · OAuth · Stripe · Brevo · Twilio │
                └─────────────────────────────────────────────┘
```

`CommonModule` registra filtros, interceptores y cuatro guards globales en
[`src/common/common.module.ts`](https://github.com/DolyLanguagesORG/dolynation-atl-back/blob/develop/src/common/common.module.ts):

- `APP_FILTER` → `AllExceptionsFilter` (envelope uniforme, mapeo de `PayloadTooLargeError` a HTTP `413` y persistencia en `error_logs`)
- `APP_INTERCEPTOR` → `LoggingInterceptor` (log HTTP estructurado con `nestjs-pino`)
- `APP_GUARD` → `JwtAuthGuard` (auth opt-out vía `@Public()` y validación de `users.token_version`)
- `APP_GUARD` → `SubscriptionGuard` (requiere plan salvo `@Public()` o `@AllowWithoutSubscription()`)
- `APP_GUARD` → `IpRateLimitGuard` (rate limit vía `@RateLimitByIp(...)`)
- `APP_GUARD` → `CaptchaGuard` (Cloudflare Turnstile vía `@RequireCaptcha(...)`)

## Estructura de directorios del backend

```
src/
├── main.ts                          # Bootstrap (helmet, CORS, rawBody, Scalar)
├── app.module.ts                    # Composition root
├── config/                          # env.config.ts, env.validation.ts (Zod)
├── common/                          # Concerns transversales
│   ├── decorators/                  # @Public(), @AllowWithoutSubscription(), @CurrentUser(), @AdminOnly()
│   ├── errors/                      # AllExceptionsFilter, ErrorCode, AppHttpException
│   ├── guards/                      # JwtAuthGuard, SubscriptionGuard
│   ├── interceptors/                # LoggingInterceptor
│   └── types/                       # ApiResponse, ApiSuccessEnvelopeDto, envelope decorators
├── database/                        # @Global con Drizzle (24 tablas)
│   └── drizzle/                     # schema.ts, relations.ts, types.ts
└── modules/                         # 19 módulos de negocio e integración
    ├── access-requests/             # Solicitudes manuales de plan o desbloqueo de idioma
    ├── admin/                       # Panel admin, usuarios, solicitudes y consultas de logs (+ AdminGuard)
    ├── auth/                        # register, login, refresh, logout, logout-all, sessions, mfa/, recovery/ y oauth/
    ├── billing/                     # Stripe Checkout/Portal, PaymentSheet, webhooks e historial
    ├── content/                     # Catálogos y recursos compartidos
    ├── evaluation/                  # Evaluación PNL de comprensión lectora
    ├── friendships/                 # Solicitudes de amistad, enlaces compartibles, bloqueos y rachas compartidas
    ├── health/                      # /health/live, /health/ready (Terminus)
    ├── history/                     # Historial de lecturas y puntajes
    ├── ia/                          # Adaptadores MiniMax / Google Gemini y fábrica de proveedor
    ├── logs/                        # AuditLogService, ErrorLogService y RequestContextMiddleware
    ├── mail/                        # Brevo SMTP y plantillas multi-idioma
    ├── moderation/                  # Moderación multi-capa de categorías (regex + IA + caché)
    ├── readings/                    # Lecturas, caché prompt_hash, glosario contextual y prompt-logs
    ├── security/                    # CaptchaGuard (Turnstile) y IpRateLimitGuard
    ├── settings/                    # Idiomas, categorías y cambio anual / créditos
    ├── subscriptions/               # Reglas y cuotas por plan (Dolly, Dolly Plus, Dolly Pro)
    ├── users/                       # Perfil, racha diaria y preferencias de usuario
    └── version/                     # Metadatos de versión y build (`GET /api/v1/version`)
```

## Patrones de diseño aplicados

| Patrón | Implementación real en el proyecto | Propósito técnico |
| --- | --- | --- |
| **Inyección de Dependencias y Singleton modular** | Contenedor NestJS en `AppModule`, módulos globales `@Global` (`DatabaseModule`, `CommonModule`, `ConfigModule`) | Desacopla servicios, facilita el reemplazo con mocks en unitarias/E2E y garantiza una sola instancia del pool PostgreSQL |
| **Strategy / Adapter** | `AIProvider` (`MiniMaxProvider` / `GoogleProvider` en `modules/ia/providers`), `PaymentGateway` (`StripeGateway` en `modules/billing/gateway`), `OAuthProvider` (`GoogleOAuthProvider` / `MicrosoftOAuthProvider` en `modules/auth/oauth`) y `CaptchaService` | Intercambia proveedores externos sin tocar la lógica de negocio ni las pruebas E2E |
| **Factory** | `AIProviderFactory` (`src/modules/ia/providers/ai-provider.factory.ts`) y fábricas `useFactory` en `DatabaseModule` / `JwtModule` | Resuelve dinámicamente el proveedor IA activo o solicitado (`minimax` \| `google`) e inicializa dependencias desde configuración validada por Zod |
| **Chain of Responsibility (Pipeline HTTP)** | `RequestContextMiddleware` → Helmet → `JwtAuthGuard` → `SubscriptionGuard` → `IpRateLimitGuard` → `CaptchaGuard` → `ValidationPipe` → `LoggingInterceptor` → `AllExceptionsFilter` | Aplica seguridad, autorización, límites de tasa, validación de DTOs, logging y formato uniforme de errores en cadena ordenada |
| **Backend for Frontend (BFF) / Proxy** | `dolynation-tonatiuh-front`: `src/app/api/v1/[...path]/route.ts`, `src/app/api/auth/oauth/[provider]/*` y `src/lib/server/bff-csrf.ts` | Mantiene los tokens de refresco y retos MFA en cookies `HttpOnly`, oculta `BACKEND_INTERNAL_URL` al navegador y bloquea mutaciones cross-site con HTTP `403 RESOURCE_FORBIDDEN` |
| **Idempotencia, Caché y Modo Degradado** | `reading_cache.service.ts` (`prompt_hash`), `moderated_categories`, `readings.evaluation_operation_id`, `billing_webhook_events` y fallback en evaluación/vocabulario | Evita cobros o evaluaciones duplicadas desde la cola offline PWA o reintentos de webhooks Stripe y degrada con elegancia si un proveedor IA falla |

## Ciclo de vida de un request (happy path)

```
1. HTTP request entra al BFF de Next.js (/api/v1/*) y pasa validación CSRF (mutaciones)
2. Express + helmet añaden headers de seguridad y body-parser valida tamaño
3. JwtAuthGuard valida firma JWT y compara token_version contra PostgreSQL:
   - sin token / token_version inválido → AUTH_UNAUTHORIZED / AUTH_TOKEN_INVALID (401)
   - token expirado → AUTH_TOKEN_EXPIRED (401)
4. SubscriptionGuard, IpRateLimitGuard y CaptchaGuard validan reglas de acceso
5. ValidationPipe (whitelist + forbidNonWhitelisted) valida el DTO:
   - campos extra / inválidos → VALIDATION_ERROR (400)
6. Service ejecuta la lógica de negocio (Drizzle ORM, proveedor IA, Stripe o Brevo)
7. Controller envuelve la respuesta con apiOk(message, data)
8. LoggingInterceptor registra latencia y correlación por requestId
```

## Ciclo de vida de un error

```
1. Cualquier paso lanza excepción HTTP, AppHttpException o error de parser (body-parser)
2. AllExceptionsFilter intercepta:
   - PayloadTooLargeError (entity.too.large / 413) → HTTP 413 controlado
   - AppHttpException con ErrorCode → metadata exacta del catálogo
   - HttpException de Nest → mapea código estándar por status
   - Error genérico → loggea stack completo en error_logs y responde INTERNAL_ERROR (500) sin filtrar detalles internos
3. La respuesta se envuelve con apiFail(code, message, details?)
```

**Code path** del filtro:
[`src/common/errors/all-exceptions.filter.ts`](https://github.com/DolyLanguagesORG/dolynation-atl-back/blob/develop/src/common/errors/all-exceptions.filter.ts).

## Estado por módulos (`v2.x`)

| Grupo de módulos | Estado | Alcance |
| --- | --- | --- |
| `auth` (incluye `mfa/`, `recovery/`, `oauth/` y sesiones), `users`, `settings`, `security`, `mail` | **Implementado** | Registro, verificación SMTP, recuperación multi-canal (correo, pregunta secreta Argon2id, SMS y llamada vía `PhoneRecoveryProvider`), JWT + `token_version`, refresh en cookie `HttpOnly`, MFA TOTP RFC 6238 + 8 códigos de respaldo, gestión de sesiones por dispositivo, OAuth Google y Microsoft Entra ID, Turnstile y rate limit |
| `readings`, `evaluation`, `history`, `moderation`, `ia`, `content`, `friendships` | **Implementado** | Generación con MiniMax/Gemini, caché por `prompt_hash` (`back#9`), moderación multicapa, glosario (`reading_explanations`), evaluación PNL con idempotencia offline, amigos, enlaces compartibles y rachas compartidas |
| `billing`, `subscriptions`, `access-requests` | **Implementado** | Planes `dolly`/`dolly_plus`/`dolly_pro`, Stripe Checkout/Portal + webhooks e idempotencia, modo manual |
| `admin`, `logs`, `health`, `version` | **Implementado** | Panel administrativo, `audit_logs`, `error_logs`, traza por `requestId` y sondas Terminus |
| TTS de palabra/frase vía backend externo | En backlog (`back#44`) | Cubierto hoy en navegador por síntesis de voz del visor de lectura y glosario |

## Próximos pasos arquitecturales

- Evaluar un lock distribuido (`pg_advisory_lock` o Redis) para operaciones concurrentes de billing (`M-4` / `back#150`) si el backend escala a múltiples réplicas.
- Completar las pruebas manuales de entrega SMS y llamada con credenciales reales de Twilio Trial una vez desplegado `v2.x` en `staging`.
