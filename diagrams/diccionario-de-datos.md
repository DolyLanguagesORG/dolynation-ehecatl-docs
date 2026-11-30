# Diccionario de datos

Modelo de la base PostgreSQL (**24 tablas activas**, **301 columnas** verificadas
en paridad Drizzle/SQL). La fuente de verdad del DDL es
`dolynation-tlalli-infra/database/postgres/01-init.sql`. Ver también
[`../architecture/data-model.md`](../architecture/data-model.md).

**Cómo leerlo:** cada tabla indica si **existe hoy** (`01-init.sql`) o si sigue
**planificada** o fue **sustituida**.

| Estado | Tablas |
| --- | --- |
| ✅ Existen (24) | `roles`, `users`, `user_oauth_accounts`, `user_mfa_backup_codes`, `user_settings`, `access_requests`, `auth_access_tokens`, `auth_email_tokens`, `auth_recovery_otps`, `readings`, `friendships`, `friend_invite_links`, `user_blocks`, `friend_streaks`, `friend_streak_days`, `reading_explanations`, `prompt_logs`, `moderated_categories`, `category_daily_usage`, `audit_logs`, `error_logs`, `billing_subscriptions`, `billing_payments`, `billing_webhook_events` |
| 🕓 Planificada (1) | `evaluations` (`infra#21`) |
| 🔁 Sustituidas | `admins` (→ `roles` + `users.role_id`), `categories` (→ `moderated_categories`), `user_preferences` + `user_selected_categories` (→ `user_settings`), `vocabulary_logs` (→ `reading_explanations`) |

---

## 1. `roles` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador del rol (`1 = student`, `2 = admin`). |
| `name` | `VARCHAR(30)` | `NOT NULL, UNIQUE` | Nombre estable del rol (`student` \| `admin`). |
| `description` | `VARCHAR(255)` | `NULL` | Descripción del nivel de acceso. |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Creación. |

## 2. `users` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador del usuario. |
| `full_name` | `VARCHAR(255)` | `NULL` | Nombre completo. |
| `email` | `VARCHAR(254)` | `NOT NULL, UNIQUE` | Correo de acceso (normalizado en minúsculas). |
| `password` | `VARCHAR(255)` | `NULL` | Hash Argon2id; `NULL` si se creó solo vía OAuth. |
| `role_id` | `INTEGER` | `NOT NULL, DEFAULT 1, FK roles.id` | Rol RBAC (`student` \| `admin`). |
| `subscription_tier` | `VARCHAR(30)` | `NULL` | Plan activo (`dolly` \| `dolly_plus` \| `dolly_pro`). |
| `stripe_customer_id` | `VARCHAR(64)` | `NULL, UNIQUE` parcial | Identificador del cliente en Stripe (`cus_...`). |
| `current_streak` | `INTEGER` | `NOT NULL, DEFAULT 0` | Días consecutivos de actividad. |
| `last_streak_date` | `DATE` | `NULL` | Última actividad registrada. |
| `email_verified_at` | `TIMESTAMP` | `NULL` | Marca de verificación de correo. |
| `locale` | `VARCHAR(10)` | `NOT NULL, DEFAULT 'es'` | Idioma de interfaz y correos transaccionales. |
| `token_version` | `INTEGER` | `NOT NULL, DEFAULT 1` | Versión de tokens; se incrementa en `logout-all` y reset de contraseña para invalidar al instante los JWT vigentes. |
| `mfa_enabled` | `BOOLEAN` | `NOT NULL, DEFAULT FALSE` | Indica si la autenticación multifactor (TOTP) está activa. |
| `mfa_secret_encrypted` | `TEXT` | `NULL` | Secreto TOTP cifrado con AES-256-GCM en servidor. |
| `mfa_enabled_at` | `TIMESTAMP` | `NULL` | Fecha de activación del MFA. |
| `security_question` | `VARCHAR(80)` | `NULL` | Clave de pregunta secreta elegida (`first_pet`, etc.). |
| `security_answer_hash` | `VARCHAR(255)` | `NULL` | Hash Argon2id de la respuesta secreta normalizada. |
| `security_question_updated_at` | `TIMESTAMP` | `NULL` | Última actualización de la pregunta secreta. |
| `phone_e164` | `VARCHAR(20)` | `NULL, INDEX` parcial | Número telefónico verificado en formato E.164 (`+5255...`). |
| `phone_verified_at` | `TIMESTAMP` | `NULL` | Marca temporal de verificación del teléfono. |
| `created_at` | `TIMESTAMP` | `NOT NULL` | Fecha de creación. |
| `updated_at` | `TIMESTAMP` | `NULL` | Última modificación. |
| `deleted_at` | `TIMESTAMP` | `NULL` | Soft delete. |

## 3. `user_oauth_accounts` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador del vínculo OAuth. |
| `user_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Usuario propietario. |
| `provider` | `VARCHAR(30)` | `NOT NULL` | Proveedor OIDC (`google` \| `microsoft`). |
| `provider_user_id` | `VARCHAR(255)` | `NOT NULL` | Claim `sub` único del proveedor (`UNIQUE (provider, provider_user_id)` y `UNIQUE (user_id, provider)`). |
| `provider_email` | `VARCHAR(254)` | `NULL` | Correo devuelto por el IdP al vincular. |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Vinculación inicial. |
| `updated_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Última actualización. |

## 4. `user_mfa_backup_codes` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador del código de respaldo. |
| `user_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Usuario propietario. |
| `code_hash` | `VARCHAR(64)` | `NOT NULL, UNIQUE (user_id, code_hash)` | Hash SHA-256 del código normalizado de un solo uso (nunca se almacena en claro). |
| `used_at` | `TIMESTAMP` | `NULL` | Fecha y hora en que se consumió el código. |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Generación del lote de códigos. |

## 5. `user_settings` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `user_id` | `INTEGER` | `PK, FK users.id ON DELETE CASCADE` | Usuario dueño de las preferencias. |
| `preferred_language` | `VARCHAR(10)` | `NULL, DEFAULT 'en'` | Idioma principal de estudio. |
| `selected_languages` | `JSONB` | `NOT NULL, DEFAULT '[]'` | Lista ordenada por prioridad de idiomas de estudio. |
| `last_language_change_at` | `TIMESTAMP` | `NULL` | Último cambio anual consumido. |
| `language_change_credits` | `INTEGER` | `NOT NULL, DEFAULT 0` | Créditos pagados disponibles para cambiar idioma. |
| `preferred_categories` | `JSONB` | `NOT NULL, DEFAULT '[]'` | Categorías seleccionadas por el estudiante. |
| `saved_categories` | `JSONB` | `NOT NULL, DEFAULT '[]'` | Biblioteca personal de categorías guardadas. |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Creación. |
| `updated_at` | `TIMESTAMP` | `NULL` | Última modificación. |

## 6. `access_requests` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador de solicitud manual. |
| `user_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Solicitante. |
| `request_type` | `VARCHAR(30)` | `NOT NULL` | Tipo (`plan_upgrade` \| `language_unlock`). |
| `requested_tier` | `VARCHAR(30)` | `NULL` | Plan solicitado cuando aplica. |
| `current_tier` | `VARCHAR(30)` | `NULL` | Plan al momento de la solicitud. |
| `user_message` | `TEXT` | `NULL` | Nota opcional del usuario. |
| `status` | `VARCHAR(20)` | `NOT NULL, DEFAULT 'pending'` | `pending` \| `approved` \| `rejected` (única pendiente por usuario/tipo). |
| `rejection_reason` | `TEXT` | `NULL` | Motivo registrado por el admin. |
| `reviewed_by_user_id` | `INTEGER` | `NULL, FK users.id ON DELETE SET NULL` | Administrador revisor. |
| `reviewed_at` | `TIMESTAMP` | `NULL` | Fecha de resolución. |
| `created_at` / `updated_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Tiempos de auditoría. |

## 7. `auth_access_tokens` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador de la sesión / token de refresco. |
| `tokenable_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Usuario propietario (índice parcial de activas `WHERE deleted_at IS NULL`). |
| `type` | `VARCHAR(255)` | `NOT NULL` | `refresh`. |
| `name` | `VARCHAR(255)` | `NULL` | Etiqueta opcional del token. |
| `hash` | `VARCHAR(255)` | `NOT NULL` | Hash del refresh token opaco. |
| `abilities` | `TEXT` | `NOT NULL` | Permisos serializados. |
| `ip_address` | `VARCHAR(64)` | `NULL` | Dirección IP registrada al iniciar o rotar la sesión. |
| `user_agent` | `VARCHAR(512)` | `NULL` | Cabecera `User-Agent` del cliente. |
| `device_label` | `VARCHAR(120)` | `NULL` | Nombre legible del navegador/SO para control de dispositivos activos. |
| `created_at` / `updated_at` / `last_used_at` / `expires_at` / `deleted_at` | `TIMESTAMP` | `NULL` | Ciclo de vida, último uso y revocación (`deleted_at`). |

## 8. `auth_email_tokens` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador del token de correo. |
| `user_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Usuario asociado. |
| `type` | `VARCHAR(30)` | `NOT NULL` | Propósito (`verify_email` \| `reset_password`). |
| `token_hash` | `VARCHAR(64)` | `NOT NULL, UNIQUE` | Hash SHA-256 del token de un solo uso. |
| `expires_at` | `TIMESTAMP` | `NOT NULL` | Expiración. |
| `consumed_at` | `TIMESTAMP` | `NULL` | Marca cuando fue consumido. |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Creación. |

## 9. `readings` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador de la lectura. |
| `user_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Usuario propietario. |
| `origin_type` | `VARCHAR(20)` | `NOT NULL, DEFAULT 'personal', CHECK` | Origen (`personal` \| `friend_copy` \| `friend_streak`). |
| `source_reading_id` | `INTEGER` | `NULL, FK readings.id ON DELETE SET NULL` | Lectura original si es copia privada de un amigo (única activa por usuario). |
| `friend_streak_day_id` | `INTEGER` | `NULL, FK friend_streak_days.id ON DELETE SET NULL` | Día de racha compartida al que pertenece la lectura. |
| `title` | `VARCHAR(255)` | `NOT NULL` | Título. |
| `description` | `TEXT` | `NOT NULL` | Descripción corta. |
| `content` | `TEXT` | `NOT NULL` | Contenido completo. |
| `category` | `VARCHAR(50)` | `NOT NULL, DEFAULT 'technology'` | Categoría editorial. |
| `difficulty` | `VARCHAR(20)` | `NOT NULL, DEFAULT 'medium'` | `easy` \| `medium` \| `hard`. |
| `language` | `VARCHAR(10)` | `NOT NULL, DEFAULT 'en'` | Idioma del texto. |
| `word_count` | `INTEGER` | `NOT NULL, DEFAULT 0` | Conteo de palabras. |
| `status` | `VARCHAR(20)` | `NOT NULL, DEFAULT 'pending'` | `pending` \| `completed`. |
| `score` | `INTEGER` | `NULL` | Puntuación obtenida (`0`–`100`). |
| `passed` | `BOOLEAN` | `NULL` | Indicador de aprobación (`>= 80`). |
| `user_response` | `TEXT` | `NULL` | Resumen del estudiante. |
| `feedback` | `TEXT` | `NULL` | Retroalimentación generada por IA. |
| `evaluation_operation_id` | `VARCHAR(100)` | `NULL, UNIQUE` parcial | Clave de idempotencia de evaluación para sincronización offline PWA. |
| `prompt_hash` | `VARCHAR(64)` | `NULL` | Hash determinista de parámetros de generación para caché (`RNF-04` / `back#9`). |
| `created_at` / `updated_at` / `deleted_at` | `TIMESTAMP` | `created_at NOT NULL` | Tiempos y soft delete. |

## 10. `friendships` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador de la relación o solicitud. |
| `requester_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Usuario que envía la solicitud (`CHECK requester_id <> addressee_id`). |
| `addressee_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Usuario que recibe la solicitud. |
| `status` | `VARCHAR(20)` | `NOT NULL, DEFAULT 'pending', CHECK` | `pending` \| `accepted` \| `rejected` \| `cancelled` (único par activo vía `LEAST`/`GREATEST`). |
| `origin` | `VARCHAR(20)` | `NOT NULL, DEFAULT 'email', CHECK` | Canal de alta (`email` \| `invite_link`). |
| `responded_at` | `TIMESTAMP` | `NULL` | Fecha de aceptación o rechazo. |
| `created_at` / `updated_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Auditoría temporal. |

## 11. `friend_invite_links` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador del enlace compartible. |
| `creator_user_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Usuario creador del enlace. |
| `token_hash` | `VARCHAR(64)` | `NOT NULL, UNIQUE` | Hash SHA-256 del token compartible (el secreto nunca se persiste en claro). |
| `max_uses` | `INTEGER` | `DEFAULT 1, CHECK (max_uses IS NULL OR max_uses >= 1)` | Cupo máximo de usos (`NULL` = ilimitado). |
| `uses_count` | `INTEGER` | `NOT NULL, DEFAULT 0, CHECK >= 0` | Usos consumidos. |
| `expires_at` | `TIMESTAMP` | `NOT NULL` | Expiración del enlace. |
| `revoked_at` | `TIMESTAMP` | `NULL` | Marca de revocación manual anticipada. |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Creación. |

## 12. `user_blocks` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador del bloqueo. |
| `blocker_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Usuario que aplica el bloqueo (`CHECK blocker_id <> blocked_id`). |
| `blocked_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Usuario bloqueado (`UNIQUE (blocker_id, blocked_id)`). |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Fecha del bloqueo. |

## 13. `friend_streaks` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador de la racha compartida entre dos amigos. |
| `friendship_id` | `INTEGER` | `NOT NULL, FK friendships.id ON DELETE CASCADE` | Amistad que respalda el reto. |
| `user_low_id` / `user_high_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE, CHECK (user_low_id < user_high_id)` | Pares ordenados canónicamente (único par en estados `pending_partner` / `active` / `paused`). |
| `initiated_by_user_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Quien propuso la racha. |
| `status` | `VARCHAR(20)` | `NOT NULL, DEFAULT 'pending_partner', CHECK` | `pending_partner` \| `active` \| `paused` \| `ended`. |
| `user_low_categories` / `user_high_categories` | `JSONB` | `NOT NULL, DEFAULT '[]'` | Temas aportados por cada participante. |
| `language` / `difficulty` / `size` | `VARCHAR` | `NOT NULL, CHECK` | Parámetros compartidos (`es`/`en`/`fr`/`it`, `easy`/`medium`/`hard`, `short`/`medium`/`long`). |
| `current_streak` / `longest_streak` | `INTEGER` | `NOT NULL, DEFAULT 0` | Racha vigente y récord histórico en pareja. |
| `last_completed_date` | `DATE` | `NULL` | Último día cumplido por ambos. |
| `started_at` / `created_at` / `updated_at` | `TIMESTAMP` | `created_at / updated_at NOT NULL` | Ciclo de vida del reto. |

## 14. `friend_streak_days` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador de instancia diaria de una racha compartida. |
| `streak_id` | `INTEGER` | `NOT NULL, FK friend_streaks.id ON DELETE CASCADE` | Racha padre (`UNIQUE (streak_id, streak_date)`). |
| `streak_date` | `DATE` | `NOT NULL` | Fecha calendario asignada. |
| `selected_category` | `VARCHAR(100)` | `NOT NULL` | Tema elegido para la lectura compartida del día. |
| `user_low_reading_id` / `user_high_reading_id` | `INTEGER` | `NULL, FK readings.id ON DELETE SET NULL` | Copia de lectura independiente asignada a cada miembro. |
| `user_low_completed_at` / `user_high_completed_at` | `TIMESTAMP` | `NULL` | Marca cuando cada participante completa la lectura del día. |
| `status` | `VARCHAR(25)` | `NOT NULL, DEFAULT 'pending', CHECK` | `pending` \| `completed` \| `missed` \| `generation_failed`. |
| `error_message` | `TEXT` | `NULL` | Detalle técnico si falló la generación diaria. |
| `created_at` / `updated_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Auditoría temporal. |

## 15. `reading_explanations` ✅ existe

Almacena explicaciones contextuales de palabras/frases seleccionadas dentro de una lectura y funciona como glosario personal (`is_saved`):

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador de la explicación. |
| `reading_id` | `INTEGER` | `NOT NULL, FK readings.id ON DELETE CASCADE` | Lectura de origen. |
| `user_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Estudiante propietario. |
| `word` / `normalized_word` | `TEXT` | `NOT NULL` | Término seleccionado y forma normalizada para caché. |
| `entry_type` | `VARCHAR(20)` | `NOT NULL, DEFAULT 'word'` | `word` \| `phrase`. |
| `language` / `difficulty` | `VARCHAR` | `NOT NULL` | Idioma y nivel del contexto. |
| `context` / `literal_meaning` / `explanation` | `TEXT` | `explanation NOT NULL` | Oración original, sentido literal y explicación contextual. |
| `word_breakdown` / `other_ways_to_say` / `other_contexts` | `JSONB` | `NOT NULL, DEFAULT '[]'` | Desglose gramatical, sinónimos y otros usos. |
| `is_saved` / `saved_at` | `BOOLEAN` / `TIMESTAMP` | `is_saved NOT NULL DEFAULT FALSE` | Marca de guardado en el glosario personal. |
| `created_at` / `updated_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Auditoría temporal. |

## 16. `prompt_logs` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador. |
| `level` / `event` / `message` | `VARCHAR` / `TEXT` | `NOT NULL` | Nivel, tipo de evento IA y mensaje. |
| `seed` | `VARCHAR(255)` | `NULL` | Semilla o clave editorial. |
| `user_id` / `text_id` | `INTEGER` | `NULL, FK users/readings` | Usuario y lectura relacionados. |
| `request_id` / `ip_address` / `provider` / `model` | `VARCHAR` | `NULL` | Correlación HTTP, proveedor y modelo usado. |
| `params` | `JSONB` | `NULL` | Parámetros del prompt. |
| `system_prompt` / `user_prompt` | `TEXT` | `NULL` | Prompts enviados. |
| `error_message` / `error_stack` | `TEXT` | `NULL` | Detalle si la llamada falló. |
| `duration_ms` | `INTEGER` | `NULL` | Latencia en milisegundos. |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Timestamp del evento. |

## 17. `moderated_categories` y 18. `category_daily_usage` ✅ existen

- `moderated_categories` (`canonical_key` PK): cachea veredictos de moderación (`allowed`, `layer`, `reason`, `provider`) y `prompt_profile` (`JSONB`) reutilizable para categorías dinámicas aprobadas.
- `category_daily_usage` (`id` PK, único `(user_id, usage_date, canonical_key)`): controla la cuota diaria anti-abuso de categorías distintas por usuario.

## 19. `audit_logs` y 20. `error_logs` ✅ existen

- `audit_logs` (`id` PK): trazabilidad de acciones por `request_id`, `actor_user_id`, `target_user_id`, `module`, `action`, `event`, `before_state`/`after_state` (`JSONB`), `changed_fields` (`JSONB`) y `duration_ms`.
- `error_logs` (`id` PK): registro centralizado de fallos (`severity`, `source`, `module`, `error_code`, `http_status`, `error_stack`, `request_body`, `details`) consultable desde `/admin`.

## 21. `billing_subscriptions`, 22. `billing_payments` y 23. `billing_webhook_events` ✅ existen

Espejo local de suscripciones Stripe (`billing_subscriptions`), historial e idempotencia de pagos por `fulfilled_at` y sesión/factura única (`billing_payments`) y deduplicación atómica de eventos Stripe por `event_id` (`billing_webhook_events`). Ver columnas completas en [`../architecture/data-model.md`](../architecture/data-model.md).

## 24. `auth_recovery_otps` ✅ existe

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador del reto OTP de recuperación o verificación. |
| `user_id` | `INTEGER` | `NOT NULL, FK users.id ON DELETE CASCADE` | Usuario propietario del código OTP. |
| `purpose` | `VARCHAR(30)` | `NOT NULL, CHECK` | Propósito (`phone_verify` \| `password_reset`). |
| `channel` | `VARCHAR(20)` | `NOT NULL, CHECK` | Canal de envío (`sms` \| `voice`). |
| `target_phone_e164` | `VARCHAR(20)` | `NOT NULL` | Teléfono destino en formato internacional E.164. |
| `code_hash` | `VARCHAR(64)` | `NOT NULL` | Hash SHA-256 del código de 6 dígitos (nunca en claro). |
| `provider` | `VARCHAR(20)` | `NOT NULL, DEFAULT 'mock'` | Proveedor usado (`mock` \| `twilio`). |
| `provider_ref` | `VARCHAR(120)` | `NULL` | SID/referencia devuelta por Twilio Verify, SMS o Call. |
| `attempts` | `INTEGER` | `NOT NULL, DEFAULT 0` | Intentos fallidos acumulados sobre este OTP. |
| `max_attempts` | `INTEGER` | `NOT NULL, DEFAULT 5` | Límite de intentos antes de bloquear el código. |
| `expires_at` | `TIMESTAMP` | `NOT NULL, INDEX` | Expiración del código OTP (10 minutos). |
| `consumed_at` | `TIMESTAMP` | `NULL` | Marca cuando el código se consumió o invalidó. |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Fecha de emisión. |

## 25. `evaluations` 🕓 planificada (`infra#21`)

| Campo | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `SERIAL` | PK | Identificador. |
| `reading_id` | `INTEGER` | `NOT NULL, UNIQUE, FK readings.id` | Lectura evaluada. |
| `user_id` | `INTEGER` | `NOT NULL, FK users.id` | Estudiante. |
| `user_summary` | `TEXT` | `NOT NULL` | Resumen redactado. |
| `score` | `INTEGER` | `NOT NULL, CHECK 0-100` | Calificación. |
| `passed` | `BOOLEAN` | `NOT NULL` | Aprobación (`score >= 80`). |
| `feedback` | `TEXT` | `NOT NULL` | Retroalimentación. |
| `main_ideas_coverage` | `TEXT` | `NULL` | Cobertura de ideas. |
| `created_at` | `TIMESTAMP` | `NOT NULL` | Fecha de evaluación. |
