# Diagrama de secuencia — autenticación, MFA, recuperación multi-canal y sesiones

Inicio de sesión con segundo factor opcional (TOTP / códigos de respaldo),
validación CSRF en el BFF de Next.js, acceso con *access token* (`token_version`),
rotación del *refresh token*, revocación remota por dispositivo y recuperación de
contraseña multi-canal (correo, pregunta secreta, SMS y llamada telefónica).

```mermaid
sequenceDiagram
    autonumber

    actor U as Usuario
    participant FE as Next.js BFF (/api/v1 y OAuth)
    participant BE as NestJS (Auth + MFA + Recovery + Guards)
    participant DB as PostgreSQL (24 tablas)

    Note over U,DB: FASE 1 - INICIO DE SESION Y RETO MFA OPCIONAL

    U->>FE: Ingresa correo/contraseña o autoriza OAuth PKCE
    FE->>FE: validateBffCsrf verifica Origin, Referer y Sec-Fetch-Site
    FE->>BE: POST /api/v1/auth/login o oauth/:provider/exchange
    BE->>DB: Verificar usuario (Argon2id o vinculo OIDC) y estado MFA
    alt Cuenta tiene mfa_enabled = true
        BE-->>FE: HTTP 200 mfaRequired=true + mfaChallengeToken (temporal)
        FE-->>U: Guardar reto en cookie HttpOnly doly_mfa_challenge y pedir codigo
        U->>FE: Envia codigo TOTP de 6 digitos o codigo de respaldo
        FE->>BE: POST /api/v1/auth/mfa/verify (con challenge + codigo)
        BE->>DB: Descifrar secreto AES-256-GCM o consumir hash SHA-256 en user_mfa_backup_codes
    end
    BE->>DB: Persistir hash de Refresh Token + IP, user_agent y device_label en auth_access_tokens
    BE-->>FE: Access Token JWT (con token_version) + Refresh Token opaco
    FE-->>U: Guardar refresh en cookie HttpOnly SameSite=Lax y JWT en memoria

    Note over U,DB: FASE 2 - PETICION PROTEGIDA CON CSRF BFF Y TOKEN VERSION

    U->>FE: Solicita accion mutante (ej. generar lectura o configurar perfil)
    FE->>FE: validateBffCsrf() rechaza origenes cruzados con HTTP 403 RESOURCE_FORBIDDEN
    FE->>BE: POST /api/v1/... con Bearer JWT
    BE->>BE: JwtAuthGuard valida firma JWT y compara token_version contra DB
    alt Token vigente y version coincide
        BE-->>FE: HTTP 200 / 201 OK
        FE-->>U: Respuesta renderizada de forma segura (escape JSX anti-XSS)
    else Token expirado o token_version revocado
        BE-->>FE: HTTP 401 Unauthorized
    end

    Note over U,DB: FASE 3 - ROTACION, REVOCACION POR DISPOSITIVO Y CIERRE GLOBAL

    alt Rotacion silenciosa en BFF
        FE->>BE: POST /api/v1/auth/refresh con cookie HttpOnly
        BE->>DB: Validar registro activo y rotar hash en auth_access_tokens
        BE-->>FE: Nuevo Access Token + nueva cookie HttpOnly
    else Revocar sesion remota individual
        U->>FE: Pulsa Revocar acceso en /profile
        FE->>BE: DELETE /api/v1/auth/sessions/:id
        BE->>DB: Marcar deleted_at en auth_access_tokens
    else Cerrar todos los dispositivos (logout-all)
        U->>FE: Pulsa Cerrar todos los dispositivos
        FE->>BE: POST /api/v1/auth/logout-all
        BE->>DB: Incrementar users.token_version y marcar sesiones en deleted_at
        DB-->>BE: Todos los dispositivos quedan invalidados al instante
    end

    Note over U,DB: FASE 4 - RECUPERACION DE CONTRASENA MULTI-CANAL (CORREO, PREGUNTA, SMS Y LLAMADA)

    U->>FE: Elige correo, pregunta secreta, SMS o llamada en /forgot-password
    FE->>BE: POST /api/v1/auth/recovery/options (con Turnstile)
    alt Pregunta secreta
        BE->>DB: Verificar security_answer_hash (Argon2id tiempo constante)
    else Telefono SMS o llamada de voz (Twilio Verify v2 o TwiML)
        BE->>DB: Guardar OTP SHA-256 en auth_recovery_otps y despachar SMS o Call
        U->>FE: Envia codigo OTP de 6 digitos
        FE->>BE: POST /api/v1/auth/recovery/phone/verify
    else Correo electronico
        FE->>BE: POST /api/v1/auth/forgot-password
    end
    BE-->>FE: Token de reset de un solo uso para /reset-password (revoca sesiones al confirmar)
```

**Estado (`v2.x`):** implementado y verificado en CI tanto en backend
(`test/auth.e2e-spec.ts`, `test/mfa-and-sessions.e2e-spec.ts`,
`test/password-recovery.e2e-spec.ts`) como en frontend y BFF real
(`src/lib/server/bff-csrf.test.ts`, `e2e/mfa-and-sessions.spec.ts`,
`e2e/password-recovery.spec.ts`, `e2e/security-xss-csrf.spec.ts`).
