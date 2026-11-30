# Bugs conocidos

> Este fichero es un **indice**, no un sitio donde se abren bugs. Dice que
> bugs conocemos, su identificador **`BUG-NNN`** y **donde esta la explicacion
> de cada uno**: la explicacion vive en la issue real de GitHub y no se
> duplica ni se queda vieja.
>
> **Se regenera solo**: `.github/workflows/bugs-index.yml` lo reescribe cada
> lunes (o bajo demanda con `workflow_dispatch`) y abre un PR si algo cambio.
> Para reportar un bug nuevo, abre la issue con la plantilla `bug.yml` en el
> repositorio correspondiente y referencia el caso de [`QA-PRUEBAS.md`](./QA-PRUEBAS.md).

## Como se lee

| Columna | Que significa |
| --- | --- |
| `ID` | Identificador unico y estable (`BUG-001`...) asignado por orden cronologico (o tomado de `[BUG-NNN]` en el titulo). |
| `Issue` | Enlace corto a la issue en su repo: [`back#134`](https://github.com/DolyLanguagesORG/dolynation-atl-back/issues/134). |
| `Severidad` | Impacto (`Crítica`, `Alta`, `Media`, `Baja`) leido del cuerpo de la plantilla. Los bugs anteriores a la plantilla no lo declaran: su severidad es la que el equipo les dio al reportarlos (ver la nota de abajo). |
| `Entorno` | Ambiente reportado (`dev`, `staging`, `prod`, `local`). |
| `Que es` | Titulo de la issue. |
| `Sprint` | Milestone asignado (si tiene). |
| `Desde` | Fecha de apertura (`YYYY-MM-DD`). |

> **Severidades de los bugs anteriores a la plantilla.** Seis bugs se
> reportaron antes de que existiera la plantilla `bug.yml` (con su
> desplegable de severidad), asi que su cuerpo no la declara. La que se
> muestra aqui es la que el equipo les dio al reportarlos, segun la
> [discusion de cierre de tanda](https://github.com/DolyLanguagesORG/dolynation-ehecatl-docs/discussions/92):
> `infra#166` Crítica, `infra#167` Alta, `front#100` Alta, `infra#168` Media
> y `back#134` Media. `back#168` se reporto aparte y su severidad (`Alta`)
> se deduce de su propio impacto, que documenta la issue: un atacante
> conserva la sesion de otra persona con acceso total a su historial,
> sus pagos y sus datos.

## Abiertos

_Ninguno._

## Cerrados

| ID | Issue | Severidad | Entorno | Que es | Sprint | Desde |
| --- | --- | --- | --- | --- | --- | --- |
| `BUG-001` | [`infra#166`](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra/issues/166) | Crítica | Desarrollo (y cualquier ambiente con base preexistente). | [bug] El schema nunca se aplicaba a los ambientes existentes: 500 en /auth/register y /auth/login | Sprint 2: Fundamentos: autenticación, perfil y base del frontend | 2026-11-16 |
| `BUG-002` | [`infra#167`](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra/issues/167) | Alta | Staging (el environment `prod` y `rehearsal` tenian el mismo riesgo). | [bug] Dos juegos de credenciales para la misma base: el backend no podia conectarse (503) | Sprint 2: Fundamentos: autenticación, perfil y base del frontend | 2026-11-16 |
| `BUG-003` | [`infra#168`](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra/issues/168) | Media | Rehearsal y staging. | [bug] El smoke test comprobaba un contrato viejo: el deploy podia salir verde con el contrato roto | Sprint 2: Fundamentos: autenticación, perfil y base del frontend | 2026-11-16 |
| `BUG-004` | [`front#100`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/issues/100) | Alta | CI (los 4 repos; el backend tiene su propio PR #122). | [bug] El build de imagenes se colgaba 3 horas y dejaba el repositorio sin imagen publicada | Sprint 2: Fundamentos: autenticación, perfil y base del frontend | 2026-11-16 |
| `BUG-005` | [`back#134`](https://github.com/DolyLanguagesORG/dolynation-atl-back/issues/134) | Media | Todos (el endpoint es el mismo en los 4 ambientes). | [bug] El catalogo de categorias se servia vacio: el selector de la UI nunca tenia nada que ofrecer | Sprint 2: Fundamentos: autenticación, perfil y base del frontend | 2026-11-16 |
| `BUG-006` | [`back#168`](https://github.com/DolyLanguagesORG/dolynation-atl-back/issues/168) | Alta | — | Login con Google permite tomar cuentas creadas por otro y los correos distinguen mayúsculas | Sprint 4: Vocabulario, TTS, evaluación y progreso | 2026-11-22 |
| `BUG-007` | [`front#172`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/issues/172) | Alta | dev local / staging | [bug] No se muestran los precios de los paquetes Dolly Plus y Dolly Pro en la selección de plan | — | 2026-11-23 |
| `BUG-008` | [`front#174`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/issues/174) | Alta | dev local / staging | [bug] Desbloquear +1 crédito de cambio de idioma no redirige a Stripe y permite cambiar idioma libremente | — | 2026-11-23 |
| `BUG-009` | [`back#188`](https://github.com/DolyLanguagesORG/dolynation-atl-back/issues/188) | Media | dev (VPN) | [bug] Asimetría entre registro/login por formulario y Google OAuth (auto-vinculación silenciosa en un solo sentido) | — | 2026-11-24 |
| `BUG-010` | [`front#176`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/issues/176) | Alta | dev (VPN) | [bug] Error de hidratación SSR en StreakSummaryCard por diferencia de zona horaria (UTC vs navegador) | — | 2026-11-24 |
| `BUG-011` | [`back#193`](https://github.com/DolyLanguagesORG/dolynation-atl-back/issues/193) | Media | dev | [bug] Cuenta OAuth-only puede establecer contraseña mediante recuperación | — | 2026-11-24 |
| `BUG-012` | [`front#186`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/issues/186) | — | — | Enviar token Turnstile en flujos de Stripe y evitar sondeo de /auth/me sin lista de espera | — | 2026-11-24 |
| `BUG-013` | [`infra#308`](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra/issues/308) | Media | staging | [bug] ACCESS_REQUESTS_ENABLED queda en true por defecto en staging y prod al no propagarse en los workflows de despliegue con Stripe activo | Sprint 5: Calidad, integración y release v1.0.0 | 2026-11-24 |
| `BUG-014` | [`front#189`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/issues/189) | Media | staging | [bug] GET /api/v1/auth/me sigue devolviendo 403 (SUBSCRIPTION_REQUIRED) al enfocar /select-plan o interactuar con el modal de Stripe | Sprint 5: Calidad, integración y release v1.0.0 | 2026-11-24 |
| `BUG-015` | [`front#190`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/issues/190) | Media | staging | [bug] Presionar "Atrás" en el navegador desde /select-plan tras iniciar sesión con Microsoft OAuth muestra error AADSTS900561 | Sprint 5: Calidad, integración y release v1.0.0 | 2026-11-24 |
| `BUG-016` | [`front#193`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/issues/193) | — | — | [bug] Mapear errores AUTH_PASSWORD_LOGIN_NOT_ALLOWED y AUTH_OAUTH_ACCOUNT_LINK_REQUIRED en api-errors | — | 2026-11-24 |
| `BUG-017` | [`front#196`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/issues/196) | — | — | Conectar y alinear el módulo de amistades con el contrato real del backend | — | 2026-11-25 |
| `BUG-018` | [`landing#46`](https://github.com/DolyLanguagesORG/dolynation-tetl-landing/issues/46) | — | — | Corregir caché de sprites en staging y recorrido directo de Doly en accesos rápidos | — | 2026-11-25 |
| `BUG-019` | [`front#204`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/issues/204) | — | — | Protección ante recarga/navegación, sincronización de racha, validación unificada de categorías y mejoras UX | — | 2026-11-26 |
| `BUG-020` | [`infra#350`](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra/issues/350) | — | — | fix(ci): corregir workflow smoke-test.yml y alinear release.target en versions.yml | Sprint 5: Calidad, integración y release v1.0.0 | 2026-11-30 |
| `BUG-021` | [`back#225`](https://github.com/DolyLanguagesORG/dolynation-atl-back/issues/225) | — | — | fix(auth): usar locale corto y fallback automatico en Twilio Verify v2 | — | 2026-11-30 |

## Hallazgos de auditoria sin issue propia

Los encontro la auditoria y no tenian issue: viven dentro del issue
de la auditoria que los detecto, con su checklist.

_Ninguno._

## Observabilidad de errores en runtime

Los errores que ocurren en tiempo de ejecucion (HTTP 4xx/5xx y fallos de
proveedores de IA, SMTP o Stripe) se registran en las tablas `error_logs` y
`audit_logs` y pueden inspeccionarse desde el panel de administracion (`/admin`)
y los endpoints `/api/v1/admin/logs/errors`, `/api/v1/admin/logs/audit` y
`/api/v1/admin/logs/trace/:requestId`. Cuando uno revele un defecto
reproducible, abre su issue con la plantilla `bug.yml` para que reciba un
`BUG-NNN` en este indice.

## El modulo de pagos

La auditoria del modulo de pagos esta en **una sola issue con checklist**
(`back#150`), no en una issue por hallazgo: el tablero deja de servir si
cada matiz es una issue, y todos esos hallazgos viven en el mismo modulo y
se revisan con el mismo par de ojos.

### La checklist de la auditoria

Fuente: [back#150](https://github.com/DolyLanguagesORG/dolynation-atl-back/issues/150).

| # | Que es | Estado |
| --- | --- | --- |
| `A-1` | una suscripcion `incomplete`/`paused` concedia el plan pagado sin cobrar | corregido |
| `A-2` | los reembolsos (`charge.refunded` y `refund.created`) no revocaban nada | corregido |
| `A-3` | el pago asincrono (`checkout.session.async_payment_succeeded`) nunca se acreditaba | corregido |
| `A-4` | un webhook atascado en `processing` se perdia para siempre | corregido |
| `A-5` | doble cobro posible: la comprobacion era solo contra la base local. (ahora se consulta a la pasarela) | corregido |
| `M-5` | la clave de idempotencia del checkout es **opcional**: si el cliente no la manda y el SDK reintenta tras un timeout ambiguo, se crean **dos sesiones de checkout**. Derivar una clave determinista en el servidor | corregido |
| `M-6` | `updateSubscriptionPlan` manda `cancel_at_period_end: false`: cambiar de plan **deshace silenciosamente** una cancelacion programada. O se quita, o se documenta y se testea | corregido |
| `M-4` | los bloqueos (`withUserLock`, `customerLocks`) son **en memoria de cada proceso**: con mas de una replica no serializan nada. Con una sola replica (la de ahora) no es un problema; si se escala, mover el cerrojo a la base (`pg_advisory_xact_lock`) o a Redis | pendiente |
| `M-9` | el webhook es publico y **sin limite de tamano de cuerpo ni de peticiones por IP**. La firma protege la autenticidad, no el volumen. Anadir `limit` al parser del cuerpo y un limite por IP | corregido |
| `B-5` | el guard `check-no-real-keys.sh` solo escanea `src` y `test`: una `sk_live_` colada en `.github/workflows/` o en `.env.example` no se detecta. Anadir esos objetivos | corregido |
| `B-8` | el `idempotencyKey` del cliente de Stripe es **fijo** (`doly-cust-<env>-<userId>`): si el usuario se borra y se recrea con el mismo id en 24 h, Stripe devuelve el cliente antiguo | corregido |
| `B-6` | el registro de auditoria del credito de idioma se escribe **dentro de la transaccion** que puede revertirse: queda auditado un cambio que no ocurrio. Sacarlo fuera | corregido |
| `B-3` | `GET /billing/invoices` usa `limit: 24` fijo, sin paginacion, y la documentacion no lo dice. Aceptar `limit`/`cursor` con tope, o documentar el tope | corregido |
| `M-11 (a medias)` | `checkout.session.expired` ya no deja filas `pending`; faltan `invoice.payment_action_required` y `invoice.voided` | pendiente |
| `Firmas` | hay que cubrir firma valida sobre un cuerpo **distinto** al firmado, `timestamp` fuera de la tolerancia de 300 s, y `v1` con otro secreto (rotacion) | pendiente |
| `Eventos que nunca se probaron` | `invoice.payment_succeeded`, `invoice.payment_failed`, `customer.subscription.created` con `incomplete`, `charge.refunded` y `checkout.session.async_payment_succeeded` (los que se corrigieron ya tienen prueba) | pendiente |
| `Concurrencia real` | dos compras simultaneas contra Postgres de verdad (el e2e actual no abre conexiones en paralelo) | pendiente |
| `El e2e de billing es un solo `it()` gigante` | (~420 lineas): si falla una asercion a mitad, no se ejecutan las 200 siguientes y el diagnostico es pesoso. Partirlo en 8-12 `it()` independientes | corregido |
| `Paridad del schema` | hay un issue abierto en infra (#25) para automatizar el test de paridad entre el schema de Drizzle y el SQL de PostgreSQL. Ese test habria atrapado el fallo de CI que hubo hoy. Refs #143 | corregido |
