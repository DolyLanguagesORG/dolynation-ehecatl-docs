# Modelo de datos

Fuente de verdad del schema: `dolynation-tlalli-infra`
(`database/postgres/01-init.sql`). El backend no ejecuta DDL; Drizzle solo
mapea las tablas para type-safety.

## Estado actual vs. planificado

Las **24 tablas** vigentes (**301 columnas** verificadas entre Drizzle y SQL en
CI mediante `check-schema-parity.mjs`) se definen en
`database/postgres/01-init.sql` (repositorio `dolynation-tlalli-infra`). El
backend usa Drizzle ORM únicamente para type-safety; los cambios de DDL siempre
nacen en `dolynation-tlalli-infra`.

| Tabla / cambio | Estado | Dónde | Issue |
| --- | --- | --- | --- |
| `roles` | **Existe** (`student`, `admin`; reemplaza a la antigua tabla `admins`) | `01-init.sql` | — |
| `users` | **Existe** (incluye `role_id`, `subscription_tier`, `stripe_customer_id`, `email_verified_at`, `locale`, `token_version`, campos MFA y recuperación: `security_question`, `security_answer_hash`, `phone_e164`, `phone_verified_at`) | `01-init.sql` / `updates/01`, `updates/02` | `infra#196`, `infra#351`, `infra#362` |
| `user_oauth_accounts` | **Existe** (identidades Google y Microsoft Entra ID vinculadas por `provider` + `provider_user_id`) | `01-init.sql` | `back#185` |
| `user_mfa_backup_codes` | **Existe** (8 códigos SHA-256 de respaldo de un solo uso para MFA) | `01-init.sql` / `updates/01` | `infra#351` |
| `user_settings` | **Existe** (`preferred_language`, `selected_languages`, `last_language_change_at`, `language_change_credits`, `preferred_categories`, `saved_categories`) | `01-init.sql` | `infra#22` |
| `access_requests` | **Existe** (solicitudes manuales cuando `ACCESS_REQUESTS_ENABLED=true`) | `01-init.sql` | — |
| `auth_access_tokens` | **Existe** (refresh tokens opacos rotados en cookie `HttpOnly` desde el BFF + `ip_address`, `user_agent`, `device_label`) | `01-init.sql` / `updates/01` | `infra#351` |
| `auth_email_tokens` | **Existe** (confirmación de cuenta y restablecimiento de contraseña) | `01-init.sql` | — |
| `auth_recovery_otps` | **Existe** (códigos OTP de 6 dígitos SHA-256 para verificación de teléfono y reset por SMS/llamada) | `01-init.sql` / `updates/02` | `infra#362` |
| `readings` | **Existe** (incluye `origin_type`, `source_reading_id`, `friend_streak_day_id`, `evaluation_operation_id`, `prompt_hash`) | `01-init.sql` | `back#9` |
| `friendships` | **Existe** (solicitudes y relaciones de amistad con origen `email` \| `invite_link`) | `01-init.sql` | — |
| `friend_invite_links` | **Existe** (enlaces compartibles almacenados por `token_hash`, cupo y vigencia) | `01-init.sql` | — |
| `user_blocks` | **Existe** (bloqueos unidireccionales `blocker_id` → `blocked_id`) | `01-init.sql` | — |
| `friend_streaks` | **Existe** (racha diaria compartida entre pares canónicos `user_low_id < user_high_id`) | `01-init.sql` | — |
| `friend_streak_days` | **Existe** (lectura diaria generada para ambos participantes de una racha) | `01-init.sql` | — |
| `reading_explanations` | **Existe** (explicaciones cacheadas y glosario personal) | `01-init.sql` | `back#11` |
| `prompt_logs` | **Existe** | `01-init.sql` | — |
| `moderated_categories` | **Existe** (caché de moderación y blueprint editorial compartido) | `01-init.sql` | — |
| `category_daily_usage` | **Existe** (cuota diaria anti-abuso por usuario) | `01-init.sql` | — |
| `audit_logs` | **Existe** (bitácora de auditoría por módulo/acción/estado) | `01-init.sql` | — |
| `error_logs` | **Existe** (registro estructurado de errores y fallos de proveedores) | `01-init.sql` | — |
| `billing_subscriptions` | **Existe** (estado local sincronizado de suscripción Stripe y resumen de tarjeta) | `01-init.sql` | `infra#196` |
| `billing_payments` | **Existe** (historial e idempotencia vía `fulfilled_at` y sesión/factura única) | `01-init.sql` | `infra#196` |
| `billing_webhook_events` | **Existe** (deduplicación atómica por `event_id` recibido desde Stripe) | `01-init.sql` | `infra#196` |
| `categories` (relacional) | Sustituida por `moderated_categories` + librería personal en `user_settings` | — | — |
| `evaluations` / `vocabulary_logs` | `evaluations` planificada (`infra#21`); vocabulario cubierto hoy por `reading_explanations` | — | `infra#21` |

> **Notas de arquitectura vigentes respecto al diseño inicial:**
>
> - Los roles RBAC usan **`roles`** referenciada desde **`users.role_id`** (y no una tabla separada `admins`).
> - En web (`dolynation-tonatiuh-front`), los tokens opacos de refresco persistidos en **`auth_access_tokens`** viajan dentro de **cookies `HttpOnly`** gestionadas por el BFF de Next.js, manteniendo el `accessToken` JWT en memoria y protegiendo mutaciones con validación CSRF.
> - La propiedad **`users.token_version`** permite invalidar globalmente todos los `accessToken` emitidos con versiones anteriores al instante tras `logout-all` o cambio de contraseña.
> - La propiedad **`users.stripe_customer_id`** enlaza al usuario con su cliente en Stripe Sandbox (índice único parcial `uq_users_stripe_customer_id`).

Los cambios de schema se hacen **en `dolynation-tlalli-infra`**, nunca en el backend.

---

## `users`

| Columna | Tipo | Notas |
| --- | --- | --- |
| `id` | `SERIAL` | PK |
| `full_name` | `VARCHAR(255)` | Nullable |
| `email` | `VARCHAR(254)` | `NOT NULL`, `UNIQUE` |
| `password` | `VARCHAR(255)` | **Hash Argon2id**, nullable en cuentas creadas por OAuth |
| `role_id` | `INTEGER` | FK `roles.id` (`student` \| `admin`) |
| `subscription_tier` | `VARCHAR(30)` | `dolly` \| `dolly_plus` \| `dolly_pro` (nullable en cuentas nuevas) |
| `stripe_customer_id` | `VARCHAR(64)` | Nullable; índice único parcial `uq_users_stripe_customer_id` |
| `current_streak` | `INTEGER` | Default 0 |
| `last_streak_date` | `DATE` | Última actividad |
| `email_verified_at` | `TIMESTAMP` | Nullable; confirmación de cuenta |
| `locale` | `VARCHAR(10)` | Idioma de interfaz/correos (`es` \| `en` \| ...) |
| `token_version` | `INTEGER` | `NOT NULL`, default `1`; invalidación global de JWT |
| `mfa_enabled` | `BOOLEAN` | `NOT NULL`, default `FALSE` |
| `mfa_secret_encrypted` | `TEXT` | Nullable; secreto TOTP cifrado AES-256-GCM |
| `mfa_enabled_at` | `TIMESTAMP` | Nullable; fecha de habilitación de MFA |
| `security_question` | `VARCHAR(80)` | Nullable; clave del catálogo de pregunta secreta |
| `security_answer_hash` | `VARCHAR(255)` | Nullable; hash Argon2id de respuesta normalizada |
| `security_question_updated_at` | `TIMESTAMP` | Nullable; fecha de actualización de pregunta secreta |
| `phone_e164` | `VARCHAR(20)` | Nullable; número E.164 (índice parcial `idx_users_phone_e164`) |
| `phone_verified_at` | `TIMESTAMP` | Nullable; marca temporal de verificación telefónica |
| `created_at` | `TIMESTAMP` | `NOT NULL` |
| `updated_at` | `TIMESTAMP` | Nullable |
| `deleted_at` | `TIMESTAMP` | Soft delete |

## `user_oauth_accounts`

Identidades externas OAuth 2.0 / OIDC vinculadas (Google y Microsoft Entra ID):

| Columna | Tipo | Notas |
| --- | --- | --- |
| `id` | `SERIAL` | PK |
| `user_id` | `INTEGER` | `NOT NULL`, FK `users.id` (`ON DELETE CASCADE`) |
| `provider` | `VARCHAR(30)` | `'google'` \| `'microsoft'` |
| `provider_user_id` | `VARCHAR(255)` | `sub` estable del proveedor (único junto a `provider`) |
| `provider_email` | `VARCHAR(254)` | Nullable; correo reportado por el IdP |
| `created_at` / `updated_at` | `TIMESTAMP` | `NOT NULL`, default `CURRENT_TIMESTAMP` |

## `user_mfa_backup_codes`

Códigos de respaldo de un solo uso emitidos al activar o regenerar MFA TOTP:

| Columna | Tipo | Notas |
| --- | --- | --- |
| `id` | `SERIAL` | PK |
| `user_id` | `INTEGER` | `NOT NULL`, FK `users.id` (`ON DELETE CASCADE`) |
| `code_hash` | `VARCHAR(64)` | `NOT NULL`; hash SHA-256 del código normalizado (único por usuario) |
| `used_at` | `TIMESTAMP` | Nullable; marca de consumo de un solo uso |
| `created_at` | `TIMESTAMP` | `NOT NULL`, default `CURRENT_TIMESTAMP` |

## `auth_access_tokens`

Sesiones y tokens de refresco persistidos. Almacena también los metadatos de dispositivo mostrados en el control de sesiones activas.

| Columna | Tipo | Notas |
| --- | --- | --- |
| `id` | `SERIAL` | PK |
| `tokenable_id` | `INTEGER` | FK `users.id`, `ON DELETE CASCADE` |
| `type` | `VARCHAR(255)` | `refresh` |
| `name` | `VARCHAR(255)` | Nullable |
| `hash` | `VARCHAR(255)` | Hash del token |
| `abilities` | `TEXT` | Permisos serializados |
| `ip_address` | `VARCHAR(64)` | Nullable; IP de la sesión |
| `user_agent` | `VARCHAR(512)` | Nullable; `User-Agent` |
| `device_label` | `VARCHAR(120)` | Nullable; navegador y sistema operativo legibles |
| `created_at` / `updated_at` / `last_used_at` / `expires_at` / `deleted_at` | `TIMESTAMP` | Ciclo de vida y revocación (`deleted_at`) |

## `auth_recovery_otps`

Retos OTP temporales de 6 dígitos (10 minutos de vigencia, máximo 5 intentos) usados para verificar números telefónicos E.164 y restablecer contraseña por SMS o llamada telefónica.

| Columna | Tipo | Notas |
| --- | --- | --- |
| `id` | `SERIAL` | PK |
| `user_id` | `INTEGER` | `NOT NULL`, FK `users.id` (`ON DELETE CASCADE`) |
| `purpose` | `VARCHAR(30)` | `'phone_verify'` \| `'password_reset'` |
| `channel` | `VARCHAR(20)` | `'sms'` \| `'voice'` |
| `target_phone_e164` | `VARCHAR(20)` | Número telefónico destino E.164 |
| `code_hash` | `VARCHAR(64)` | Hash SHA-256 del código OTP |
| `provider` | `VARCHAR(20)` | `'mock'` \| `'twilio'` |
| `provider_ref` | `VARCHAR(120)` | Nullable; SID de Twilio Verify / Message / Call |
| `attempts` | `INTEGER` | `NOT NULL`, default `0` |
| `max_attempts` | `INTEGER` | `NOT NULL`, default `5` |
| `expires_at` | `TIMESTAMP` | `NOT NULL` |
| `consumed_at` | `TIMESTAMP` | Nullable; marcado al validar o agotar intentos |
| `created_at` | `TIMESTAMP` | `NOT NULL`, default `CURRENT_TIMESTAMP` |

## `readings`

| Columna | Tipo | Notas |
| --- | --- | --- |
| `id` | `SERIAL` | PK |
| `user_id` | `INTEGER` | FK `users.id` (`ON DELETE CASCADE`) |
| `origin_type` | `VARCHAR(20)` | `personal` \| `friend_copy` \| `friend_streak` (`NOT NULL`, default `personal`) |
| `source_reading_id` | `INTEGER` | Nullable, FK `readings.id` (`ON DELETE SET NULL`) |
| `friend_streak_day_id` | `INTEGER` | Nullable, FK `friend_streak_days.id` (`ON DELETE SET NULL`) |
| `title` | `VARCHAR(255)` | `NOT NULL` |
| `description` | `TEXT` | `NOT NULL` |
| `content` | `TEXT` | `NOT NULL` |
| `category` | `VARCHAR(50)` | `NOT NULL`, default `technology` |
| `difficulty` | `VARCHAR(20)` | `easy` \| `medium` \| `hard` |
| `language` | `VARCHAR(10)` | `en` \| `fr` \| `es` \| `it`, default `en` |
| `word_count` | `INTEGER` | Default `0` |
| `status` | `VARCHAR(20)` | `pending` \| `completed` |
| `score` | `INTEGER` | Nullable (`0`–`100`) |
| `passed` | `BOOLEAN` | Nullable (`score >= 80`) |
| `user_response` | `TEXT` | Nullable |
| `feedback` | `TEXT` | Nullable |
| `evaluation_operation_id` | `VARCHAR(100)` | Nullable, `UNIQUE` parcial para sincronización offline PWA |
| `prompt_hash` | `VARCHAR(64)` | Nullable; hash determinista de parámetros para caché (`back#9`) |
| `created_at` / `updated_at` / `deleted_at` | `TIMESTAMP` | Tiempos y soft delete |

Índices principales: `idx_readings_user_id`, `idx_readings_status`,
`uq_readings_evaluation_operation_id`, `idx_readings_user_status`,
`idx_readings_user_created_at`, `uq_readings_user_source_reading`,
`idx_readings_user_origin_created` e `idx_readings_user_prompt_hash`.

## Tablas sociales y de rachas compartidas (`friendships`, `friend_invite_links`, `user_blocks`, `friend_streaks`, `friend_streak_days`)

- `friendships`: gestiona solicitudes (`requester_id`, `addressee_id`, `status` `pending` \| `accepted` \| `rejected` \| `cancelled`, `origin` `email` \| `invite_link`, `responded_at`) con índice único parcial sobre el par canónico (`LEAST`/`GREATEST`) mientras esté `pending` o `accepted`.
- `friend_invite_links`: almacena enlaces compartibles únicamente por su hash SHA-256 (`token_hash`), con control de usos (`max_uses`, `uses_count`), expiración (`expires_at`) y revocación (`revoked_at`).
- `user_blocks`: bloqueos unidireccionales (`blocker_id`, `blocked_id`) con unicidad por par.
- `friend_streaks`: configura el reto diario compartido entre `user_low_id < user_high_id` (referenciando `friendship_id`), categorías de cada usuario, idioma/dificultad/tamaño, `current_streak` y `longest_streak`.
- `friend_streak_days`: registra cada día (`streak_date`) del reto compartido con referencias independientes a la lectura generada para cada amigo (`user_low_reading_id`, `user_high_reading_id`) y su marca de cumplimiento.

## `evaluations` (S3 / S4 — planificada)

| Columna | Tipo | Notas |
| --- | --- | --- |
| `id` | `SERIAL` | PK |
| `reading_id` | `INTEGER` | FK `readings.id`, `UNIQUE` |
| `user_id` | `INTEGER` | FK `users.id` |
| `user_summary` | `TEXT` | Resumen del estudiante |
| `score` | `INTEGER` | 0-100 |
| `passed` | `BOOLEAN` | `score >= 80` |
| `feedback` | `TEXT` | Feedback por criterio |
| `main_ideas_coverage` | `TEXT` | Cobertura de ideas |
| `created_at` | `TIMESTAMP` | `NOT NULL` |

## `reading_explanations` (glosario y ayuda contextual)

Almacena explicaciones estructuradas de palabras y oraciones seleccionadas dentro de una lectura (`01-init.sql`): `word` (`TEXT`), `normalized_word`, `entry_type` (`word` \| `phrase`), `language`, `difficulty`, `context`, `literal_meaning`, `explanation`, `word_breakdown` (`JSONB`), `other_ways_to_say` (`JSONB`), `other_contexts` (`JSONB`), `is_saved`, `saved_at`, `created_at` y `updated_at`. También alimenta la cuota diaria por suscripción, la caché por `(user_id, reading_id, normalized_word)` y el contador `wordsLookedUp` en `/history`.

## `moderated_categories`

Caché global persistente de moderación y biblioteca compartida de prompts por categoría (`01-init.sql`):

| Columna | Tipo | Notas |
| --- | --- | --- |
| `canonical_key` | `VARCHAR(120)` | PK normalizada (minúsculas, sin acentos) |
| `sample_category` | `VARCHAR(100)` | Nombre original de muestra |
| `allowed` | `BOOLEAN` | Veredicto de moderación reutilizado globalmente |
| `layer` | `VARCHAR(30)` | Capa que decidió el bloqueo (nullable) |
| `reason` | `VARCHAR(120)` | Motivo normalizado |
| `provider` | `VARCHAR(30)` | Proveedor que evaluó la categoría (`minimax`, `openai`, etc.) |
| `prompt_profile` | `JSONB` | Blueprint editorial reutilizable (`displayName`, `editorialGuidance`, `subtopics`, `uniqueFocusAngles`, `coreConcepts`) |
| `profile_model` | `VARCHAR(60)` | Modelo de IA que generó el blueprint (nullable) |
| `created_at` / `updated_at` | `TIMESTAMP` | Control temporal |

## `prompt_logs`

Auditoría de generación: `level`, `event`, `message`, `seed`, `user_id`,
`text_id`, `params` (JSONB), `system_prompt`, `user_prompt`, `error_message`,
`error_stack`, `duration_ms`, `created_at`.

## `billing_subscriptions` (`infra#196`)

Estado sincronizado de la suscripción recurrente pagada en Stripe (un registro por usuario):

| Columna | Tipo | Notas |
| --- | --- | --- |
| `id` | `SERIAL` | PK |
| `user_id` | `INTEGER` | `NOT NULL`, `UNIQUE`, FK `users.id` (`ON DELETE CASCADE`) |
| `provider` | `VARCHAR(20)` | `NOT NULL`, default `'stripe'` |
| `stripe_customer_id` | `VARCHAR(64)` | `NOT NULL`, índice `idx_billing_subscriptions_customer` |
| `stripe_subscription_id` | `VARCHAR(64)` | `NOT NULL`, `UNIQUE` |
| `stripe_price_id` | `VARCHAR(64)` | `NOT NULL` |
| `tier` | `VARCHAR(30)` | `NOT NULL` (`dolly_plus` \| `dolly_pro` \| `dolly`) |
| `status` | `VARCHAR(30)` | `NOT NULL`, índice `idx_billing_subscriptions_status` (`active`, `trialing`, `past_due`, `canceled`, etc.) |
| `current_period_start` / `current_period_end` | `TIMESTAMP` | Nullable; límites del ciclo actual |
| `cancel_at_period_end` | `BOOLEAN` | `NOT NULL`, default `false` |
| `canceled_at` | `TIMESTAMP` | Nullable |
| `payment_method_brand` / `payment_method_last4` / `payment_method_exp_month` / `payment_method_exp_year` | `VARCHAR` / `INTEGER` | Resumen no sensible de la tarjeta predeterminada (sin PAN ni CVC) |
| `created_at` / `updated_at` | `TIMESTAMP` | `NOT NULL`, default `NOW()` |

## `billing_payments` (`infra#196`)

Historial e idempotencia transaccional de checkout único (`language_unlock`), checkout inicial de suscripción y facturas (`subscription_invoice`):

| Columna | Tipo | Notas |
| --- | --- | --- |
| `id` | `SERIAL` | PK |
| `user_id` | `INTEGER` | `NOT NULL`, FK `users.id` (`ON DELETE CASCADE`) |
| `provider` | `VARCHAR(20)` | `NOT NULL`, default `'stripe'` |
| `kind` | `VARCHAR(40)` | `NOT NULL` (`subscription` \| `subscription_invoice` \| `language_unlock`) |
| `tier` | `VARCHAR(30)` | Nullable |
| `stripe_checkout_session_id` | `VARCHAR(128)` | `UNIQUE` (idempotencia por sesión) |
| `stripe_payment_intent_id` | `VARCHAR(128)` | Nullable |
| `stripe_invoice_id` | `VARCHAR(128)` | `UNIQUE` (idempotencia por factura) |
| `amount_cents` | `INTEGER` | `NOT NULL`, default `0` |
| `currency` | `VARCHAR(10)` | `NOT NULL`, default `'mxn'` |
| `status` | `VARCHAR(30)` | `NOT NULL`, default `'pending'` (`pending` \| `paid` \| `failed`) |
| `fulfilled_at` | `TIMESTAMP` | Marca atómica (`IS NULL`) para evitar acreditar dos veces en carrera webhook ↔ `/sync` |
| `metadata` | `JSONB` | `NOT NULL`, default `{}` |
| `created_at` / `updated_at` | `TIMESTAMP` | `NOT NULL`, default `NOW()` |

## `billing_webhook_events` (`infra#196`)

Tabla de deduplicación por identificador de evento de Stripe (`event_id`):

| Columna | Tipo | Notas |
| --- | --- | --- |
| `event_id` | `VARCHAR(120)` | PK (`evt_...`) |
| `provider` | `VARCHAR(20)` | `NOT NULL`, default `'stripe'` |
| `event_type` | `VARCHAR(100)` | `NOT NULL` (ej. `checkout.session.completed`, `customer.subscription.deleted`) |
| `status` | `VARCHAR(20)` | `NOT NULL`, default `'processing'` (`processing` \| `processed` \| `failed`) |
| `error_message` | `TEXT` | Nullable; error en caso de fallo recuperable |
| `processed_at` / `created_at` | `TIMESTAMP` | `processed_at` nullable; `created_at` `NOT NULL` |

## Cambios de schema y migraciones incrementales

La definición base completa vive en `database/postgres/01-init.sql`, y `scripts/apply-schema.sh` verifica su hash SHA-256 antes de recrear ambientes desechables sin datos (`FORCE=1`). Cuando la base ya contiene datos (`users > 0`), `apply-schema.sh` **se detiene sin borrar datos** para aplicar scripts incrementales idempotentes en `database/postgres/updates/NN-<nombre>.sql`:

- `database/postgres/updates/01-mfa-and-sessions.sql`: agrega de forma idempotente `token_version`, `mfa_enabled`, `mfa_secret_encrypted`, `mfa_enabled_at`, columnas de dispositivo en `auth_access_tokens` y la tabla `user_mfa_backup_codes` sobre instancias existentes sin pérdida de información.

Ver [`../conventions/database.md`](../conventions/database.md).
