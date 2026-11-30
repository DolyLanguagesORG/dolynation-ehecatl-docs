# Diagrama de arquitectura

Estructura del sistema (`v2.3.0`): los cinco repositorios activos, los **19
módulos** del backend, el BFF seguro de Next.js con PWA offline, la landing
estática, la base de **24 tablas** y los servicios externos.

```mermaid
flowchart TB
    subgraph USUARIOS["Usuarios"]
        U["Estudiante (Web / PWA Offline)"]
        ADM["Administrador"]
    end

    subgraph LANDING["dolynation-tetl-landing · Astro"]
        SITE["Landing publica estatica (dev / staging / prod)"]
    end

    subgraph FRONT["dolynation-tonatiuh-front · Next.js 16.4.6"]
        FE_ROUTES["App Router, i18n (es, en, fr, it), PWA Offline y Tour"]
        FE_AUTH_BFF["BFF OAuth PKCE (/api/auth/oauth/*), MFA Cookie y Refresh HttpOnly"]
        FE_PROXY["Proxy BFF (/api/v1/*) + Validacion CSRF (Origin/Referer/Sec-Fetch-Site)"]
        FE_STRIPE["UI Stripe Elements + Turnstile + MFA QR SVG"]
    end

    subgraph BACK["dolynation-atl-back · NestJS 11 (v1.2.1)"]
        subgraph MODULES["19 modulos de negocio e integracion"]
            M_AUTH["auth + oauth (Google / Microsoft) + MFA TOTP + sesiones + recovery/"]
            M_STUDY["readings, evaluation, history, content, moderation, friendships"]
            M_PAY["billing, subscriptions, access-requests"]
            M_CORE["users, settings, ia, mail"]
            M_GOV["security (Turnstile / IP), admin, logs, health, version"]
        end
        subgraph COMMON["CommonModule y Drizzle"]
            C_GUARDS["JwtAuthGuard (token_version), SubscriptionGuard, IpRateLimitGuard, CaptchaGuard"]
            DB_ACCESS["Drizzle ORM (src/database/drizzle)"]
        end
    end

    subgraph INFRA["dolynation-tlalli-infra"]
        PROXY["Nginx + Cloudflare Full (strict) + WireGuard dev"]
        SCHEMA["Schema PostgreSQL 15 (01-init.sql + updates/, 24 tablas)"]
    end

    subgraph DOCS["dolynation-ehecatl-docs"]
        U2["Arquitectura, convenciones, manual v2.x, QA/Seguridad y BUGS"]
    end

    subgraph EXT["Servicios externos"]
        AI["MiniMax-M3 / Google Gemini"]
        IDP["Google OAuth y Microsoft Entra ID v2.0"]
        CF["Cloudflare Turnstile"]
        STRIPE["Stripe (Checkout, Portal y Webhooks)"]
        BREVO["Brevo SMTP (no-reply@dolynation.app)"]
        TWILIO["Twilio Verify v2 / SMS y Voz"]
    end

    DB[("PostgreSQL 15 (24 tablas, 301 columnas)")]

    U -->|"dev / dolynation.app"| PROXY
    ADM -->|"Panel /admin"| PROXY
    PROXY --> SITE
    PROXY --> FE_ROUTES
    PROXY -->|"location = /api/v1/billing/webhook"| M_PAY
    FE_ROUTES --> FE_STRIPE
    FE_ROUTES --> FE_AUTH_BFF
    FE_ROUTES --> FE_PROXY
    FE_AUTH_BFF --> M_AUTH
    FE_PROXY --> M_AUTH
    FE_PROXY --> M_STUDY
    FE_PROXY --> M_PAY
    FE_PROXY --> M_CORE
    FE_PROXY --> M_GOV
    C_GUARDS -.->|"protege"| M_STUDY
    C_GUARDS -.->|"protege"| M_PAY
    C_GUARDS -.->|"protege"| M_CORE
    M_AUTH --> DB_ACCESS
    M_STUDY --> DB_ACCESS
    M_PAY --> DB_ACCESS
    M_CORE --> DB_ACCESS
    M_GOV --> DB_ACCESS
    DB_ACCESS --> DB
    M_STUDY --> AI
    M_CORE --> AI
    M_AUTH --> IDP
    FE_AUTH_BFF -.->|"authorize redirect"| IDP
    M_GOV --> CF
    M_PAY --> STRIPE
    STRIPE -->|"POST /api/v1/billing/webhook"| PROXY
    M_CORE --> BREVO
    M_AUTH --> TWILIO
    SCHEMA -.->|"fuente de verdad"| DB
    DOCS -.->|"contratos y QA"| BACK
    DOCS -.->|"contratos y QA"| FRONT
    DOCS -.->|"entornos"| INFRA

    classDef landing fill:#e0f7fa,stroke:#00838f,color:#111111
    classDef front fill:#e8f2ff,stroke:#2864a5,color:#111111
    classDef back fill:#f3e8ff,stroke:#7b3fa0,color:#111111
    classDef infra fill:#fff4e0,stroke:#c77700,color:#111111
    classDef docs fill:#e8f5e9,stroke:#388e3c,color:#111111
    classDef ext fill:#fdecec,stroke:#c0392b,color:#111111
    classDef data fill:#f5f5f5,stroke:#555555,color:#111111

    class SITE landing
    class FE_ROUTES,FE_AUTH_BFF,FE_PROXY,FE_STRIPE front
    class M_AUTH,M_STUDY,M_PAY,M_CORE,M_GOV,C_GUARDS,DB_ACCESS back
    class PROXY,SCHEMA infra
    class U2 docs
    class AI,IDP,CF,STRIPE,BREVO,TWILIO ext
    class DB data
```

**Estado (`v2.x`):** los **19 módulos** del backend (autenticación + MFA TOTP +
recuperación multi-canal por correo/pregunta secreta/SMS/llamada +
multisesiones por dispositivo + OAuth Google/Microsoft, seguridad Turnstile/rate
limit/CORS/XSS/SQLi/413, correo Brevo, lecturas con caché `prompt_hash`,
glosario, evaluación PNL, amigos y rachas compartidas, pagos Stripe,
moderación, administración y auditoría) y el frontend con BFF CSRF, PWA offline
y recorridos guiados están implementados y verificados en CI ([`plan/QA-PRUEBAS.md`](../plan/QA-PRUEBAS.md),
[`plan/QA-SEGURIDAD.md`](../plan/QA-SEGURIDAD.md)). La landing estática
(`dolynation-tetl-landing`) corre de forma independiente en `dev` y `staging`.
