# Riesgos y Scrum por sprint

> **Alcance:** la evolución de la matriz de riesgos `R1`–`R16` del anteproyecto
> a lo largo de los cinco sprints, los riesgos que aparecieron durante la
> ejecución, la **Definition of Done** del equipo y el resumen de las
> ceremonias.
>
> **Fuentes:** el anteproyecto (§10 y §11), el cronograma, la auditoría de
> estado de los sprints, el plan de seguimiento y el historial real del
> proyecto en GitHub (issues, pull requests, discusiones y milestones).
> Cada afirmación de este documento es comprobable: los enlaces llevan al
> sitio exacto dónde se verifica.
>
> **Este documento no inventa métricas.** Dónde el proyecto no dejó
> registro de algo (por ejemplo, entradas de standup), se dice que no lo
> hay.

---

## 1. Cómo leer la matriz

La matriz del anteproyecto califica cada riesgo con **probabilidad** e
**impacto** de 1 (muy bajo) a 5 (muy alto). La puntuación es el producto y
determina el nivel: **Bajo** (1–5), **Medio** (6–10), **Alto** (11–15) y
**Crítico** (16–25).

La escala no cambia a lo largo del proyecto: cambia **el estado de la
mitigación**. Por eso cada fila de este documento lleva cuatro estados:

| Estado | Qué significa |
| --- | --- |
| `MITIGADO` | La respuesta prevista en el anteproyecto está implementada y hay evidencia en el código. |
| `MITIGADO PARCIAL` | La mitigación existe pero no cubre todo lo que el riesgo describe. |
| `MONITORIZADO` | No hay mitigación técnica posible (o no procede todavía); el riesgo se acepta y se vigila. |
| `REALIZADO` | El riesgo se materializó: ocurrió y se corrigió. El escenario es real, no hipotético. |

La puntuación **sube** cuando el riesgo se hace más probable o más grave
(por ejemplo, al añadir un proveedor de pago externo), y **baja** cuando la
mitigación está completa.

---

## 2. La matriz R1–R16 a lo largo de los sprints

### 2.1 Sprint 1 — Configuración y cimientos (05 oct – 08 nov)

Cierre: **19-oct-2026** (venció el 18-oct y se amplió). Milestone cerrado
el 16-nov-2026. Objetivo: dejar el proyecto listo para desarrollar.

En este sprint todavía no hay producto: hay repos, reglas y documentación.
Los riesgos que se trabajan son los de **proceso** (R7, R8, R13), y los de
**seguridad** (R9) empiezan a cubrirse.

| ID | Riesgo | Estado | Evidencia |
| --- | --- | --- | --- |
| R1 | Costos elevados por consultas excesivas de IA | `MONITORIZADO` | Todavía no hay llamadas a la IA. El límite de generaciones se va a implementar en el S2 (`back#21`). |
| R2 | Dependencia de servicios externos de IA | `MONITORIZADO` | Se decide la interfaz de proveedor (`ADR-001`: MiniMax-M3 con interfaz adaptable), pero el adaptador llega en el S2. |
| R3 | Latencia en la generación y evaluación | `MONITORIZADO` | Sin generación todavía. |
| R4 | Precisión de la calificación automática | `MONITORIZADO` | El motor de evaluación es trabajo del S4. |
| R5 | Explicaciones de vocabulario poco acertadas | `MONITORIZADO` | El vocabulario es trabajo del S4. |
| R6 | Abuso por múltiples cuentas o llamadas | `MONITORIZADO` | Se preparan los límites de cuota en el S2. |
| R7 | Crecimiento no controlado del alcance | `MITIGADO` | Se separan las ideas futuras en el backlog (`plan/backlog.md`) y se declara el alcance de la entrega. El anteproyecto §12.2 fija el alcance del MVP. |
| R8 | Alcance limitado por el tiempo del equipo | `MITIGADO` | Reparto de carga por sprint en `plan/cronograma.md` con responsable y fechas; las ampliaciones de sprint quedan documentadas con su motivo. |
| R9 | Seguridad de la información del usuario | `MITIGADO PARCIAL` | Argon2id + JWT con secreto fail-fast, CORS con lista blanca y `SECURITY.md` en los cuatro repos. El refresh rotado llega en el S2. |
| R10 | Calidad inconsistente del contenido generado | `MONITORIZADO` | Sin IA todavía. |
| R11 | Baja adopción o retención de usuarios | `MONITORIZADO` | Sin producto que probar. |
| R12 | Mezcla de idiomas en las lecturas | `MONITORIZADO` | Los prompts versionados por idioma son trabajo del S2. |
| R13 | Rotación o salida de un integrante | `MITIGADO` | `CODEOWNERS` con **dos owners por ruta** cómo mínimo en los cuatro repos, más documentación actualizada en cada PR. |
| R14 | Escalabilidad de la infraestructura | `MITIGADO PARCIAL` | `docker-compose.dev.yml` con límites por servicio y healthchecks; el endurecimiento de producción es trabajo del S4. |
| R15 | Cambios en políticas o precios de proveedores de IA | `MONITORIZADO` | La interfaz adaptable (`ADR-001`) deja preparada la sustitución. |
| R16 | Lecturas repetitivas o poco variadas | `MONITORIZADO` | Los parámetros configurables llegan en el S3. |

**Lo que cambia en el S1:** el riesgo dominante pasa de ser técnico a ser de
**proceso**. El anteproyecto ya avisaba de esto en R7 y R8, y el sprint los
materializa: el trabajo del monorepo entró por *push directo* a `main`, sin
PR ni `Closes #N`, y dejó 32 de 33 entregables de producto sin cerrar. La
corrección (PR de trazabilidad, `Closes`/`Refs` bien puestos) quedó
documentada en [`AUDITORIA-ESTADO-SPRINTS.md`](./AUDITORIA-ESTADO-SPRINTS.md)
§1 y §4.1.

---

### 2.2 Sprint 2 — Fundamentos: autenticación, perfil y base del frontend (19 oct – 22 nov)

Cierre: milestone cerrado el **25-nov-2026**. Venció el 01-nov y se amplió
para que quepan las tres migraciones de schema y la base del frontend.

Aquí se construye la base sobre la que todo lo demás se apoya:
autenticación, perfil, i18n y los entornos.

| ID | Riesgo | Estado | Evidencia |
| --- | --- | --- | --- |
| R1 | Costos elevados por consultas excesivas de IA | `MONITORIZADO` | Se acota el audio a palabras y frases cortas desde el diseño del endpoint de vocabulario (anteproyecto §9). |
| R2 | Dependencia de servicios externos de IA | `MITIGADO` | `AIProvider` + `AIProviderFactory` con adaptador MiniMax-M3 (`back#7`, `back#19`, cerrados). |
| R3 | Latencia en la generación y evaluación | `MITIGADO PARCIAL` | Modo degradado con *circuit breaker* y límites de lecturas pendientes (`back#21`, cerrado). |
| R4 | Precisión de la calificación automática | `MONITORIZADO` | El motor PNL es trabajo del S4. |
| R5 | Explicaciones de vocabulario poco acertadas | `MONITORIZADO` | El vocabulario es trabajo del S4. |
| R6 | Abuso por múltiples cuentas o llamadas | `MITIGADO PARCIAL` | Rate limiting en registro, login, generación y chat; registro de llamadas en `prompt_logs`. |
| R7 | Crecimiento no controlado del alcance | `MITIGADO` | Se mantiene el alcance del MVP y lo que se cae pasa al backlog o al milestone «Fuera de alcance (post-entrega)». |
| R8 | Alcance limitado por el tiempo del equipo | `REALIZADO` | El sprint se calibro mal: 17 tareas contra las 9 del S1, con el schema de por medio. Se entrega en 6 días lo calendarizado para 4 semanas, y el S3 se cierra «a medias» con 3 tareas que pasan al S4 (lección registrada en la [discusión #92](https://github.com/DolyLanguagesORG/dolynation-ehecatl-docs/discussions/92) §8). |
| R9 | Seguridad de la información del usuario | `MITIGADO` | Refresh token **persistido y rotado** en `auth_access_tokens`, con revocación en `logout` y `logoutAll`; Argon2id; CORS con lista blanca. |
| R10 | Calidad inconsistente del contenido generado | `MITIGADO PARCIAL` | Validación basica antes de mostrar el texto y descarte de contenido mixto entre idiomas. |
| R11 | Baja adopción o retención de usuarios | `MONITORIZADO` | El producto aún no es usable de punta a punta. |
| R12 | Mezcla de idiomas en las lecturas | `MITIGADO` | Prompts versionados por idioma, categoría, dificultad y longitud (`back#20`, cerrado). |
| R13 | Rotación o salida de un integrante | `MITIGADO` | Los `CODEOWNERS` se revisan con cada PR y el reparto se redistribuye en el cronograma. |
| R14 | Escalabilidad de la infraestructura | `MITIGADO PARCIAL` | Runner de migraciones con tabla `schema_migrations` (`infra#24`); `/health/ready` valida la conexión real con PostgreSQL (`back#46`). |
| R15 | Cambios en políticas o precios de proveedores de IA | `MITIGADO PARCIAL` | Interfaz adaptable lista; el seguimiento del gasto por usuario queda en `prompt_logs`. |
| R16 | Lecturas repetitivas o poco variadas | `MITIGADO PARCIAL` | Categorías, dificultades y longitudes configurables. |

**Lo que cambia en el S2:** el schema deja de ser «una tarea más» y pasa a
ser **el bloqueo raíz** de casi todo. Es la lección que el propio equipo
registro en la [discusión #92](https://github.com/DolyLanguagesORG/dolynation-ehecatl-docs/discussions/92)
§8, y la respuesta fue estructural: el schema paso a vivir en **un sólo
fichero** (`database/postgres/01-init.sql`) que `scripts/apply-schema.sh`
aplica en cada deploy. Un cambió de schema dejó de ser un recordatorio y
paso a ser parte del despliegue.

---

### 2.3 Sprint 3 — Lecturas con IA (02 – 15 nov)

Cierre: milestone cerrado el **16-nov-2026**. Tres tareas quedaron
pendientes y se trasladaron al S4 (`back#9` caché, `back#21` modo
degradado, `back#45` prompt injection).

| ID | Riesgo | Estado | Evidencia |
| --- | --- | --- | --- |
| R1 | Costos elevados por consultas excesivas de IA | `MITIGADO PARCIAL` | Se implementa la caché por `prompt_hash` (`reading-caché.service.ts`, `reading-prompt-hash.ts`; commit `48082b0`), pero la issue `back#9` sigue **abierta**: la caché no está cerrada. |
| R2 | Dependencia de servicios externos de IA | `MITIGADO` | Interfaz de proveedor con MiniMax-M3 y el adaptador de ejemplo; timeouts y reintentos. |
| R3 | Latencia en la generación y evaluación | `MITIGADO` | Indicadores de carga, límite de lecturas pendientes y mapeo de errores a `429`/`503`/`504`. |
| R4 | Precisión de la calificación automática | `MONITORIZADO` | Se decide la rúbrica (cobertura, precisión, coherencia); la implementación es del S4. |
| R5 | Explicaciones de vocabulario poco acertadas | `MITIGADO PARCIAL` | Se muestra siempre la oración original junto a la definición. |
| R6 | Abuso por múltiples cuentas o llamadas | `MITIGADO` | Rate limiting por IP y cuota diaria de explicaciones. |
| R7 | Crecimiento no controlado del alcance | `MITIGADO` | Lo que no cabia se movió al S4 de forma explícita, con su motivo. |
| R8 | Alcance limitado por el tiempo del equipo | `REALIZADO` | El S3 se cerró «a medias»: 3 de 10 tareas pasaron al S4. Es el segundo sprint con desviación, y la segunda vez que el schema fue el cuello de botella. |
| R9 | Seguridad de la información del usuario | `MITIGADO` | Refresh rotado y revocado; el prompt injection se detecta y se protege en el S4 (`back#45`). |
| R10 | Calidad inconsistente del contenido generado | `MITIGADO` | Validación de idioma con `language-purity.guard.ts` y descarte del texto que no coincide. |
| R11 | Baja adopción o retención de usuarios | `MONITORIZADO` | El flujo completo de lectura ya funciona, pero sin usuarios reales todavía. |
| R12 | Mezcla de idiomas en las lecturas | `MITIGADO` | Guard de pureza de idioma y prompts por idioma. |
| R13 | Rotación o salida de un integrante | `MITIGADO` | La documentación de cada módulo se actualiza en el mismo PR que lo cambia. |
| R14 | Escalabilidad de la infraestructura | `MITIGADO PARCIAL` | El schema en un sólo archivo y aplicado por el deploy; falta el endurecimiento de producción. |
| R15 | Cambios en políticas o precios de proveedores de IA | `MITIGADO PARCIAL` | La caché por `prompt_hash` evita repetir llamadas idénticas. |
| R16 | Lecturas repetitivas o poco variadas | `MITIGADO` | Catálogo de prompts por dificultad (CEFR) y parámetros configurables. |

**Lo que cambia en el S3:** la generación con IA deja de ser una idea y
aparece el **coste real** de llamarla. La caché por `prompt_hash` es la
mitigación directa de R1, y su implementación quedó a medias: la issue
`back#9` continua abierta, así que la mitigación está desplegada pero no
cerrada.

---

### 2.4 Sprint 4 — Vocabulario, TTS, evaluación y progreso (16 – 29 nov)

Cierre: milestone **abierto** (vence el 29-nov). Es el sprint dónde el
producto se vuelve usable de punta a punta y dónde entran los módulos que
más riesgos nuevos añaden.

| ID | Riesgo | Estado | Evidencia |
| --- | --- | --- | --- |
| R1 | Costos elevados por consultas excesivas de IA | `MITIGADO PARCIAL` | Cuota diaria de explicaciones y rate limiting del chat de IA. La caché (`back#9`) sigue abierta. |
| R2 | Dependencia de servicios externos de IA | `MITIGADO` | Se añade un segundo adaptador real (Google) y el modo degradado con *circuit breaker*. |
| R3 | Latencia en la generación y evaluación | `MITIGADO` | Cancelación real en vuelo con `AbortController` en frontend y corte inmediato con `AbortSignal` en los reintentos del backend. |
| R4 | Precisión de la calificación automática | `MITIGADO PARCIAL` | Motor PNL con cobertura, precisión y coherencia (`back#12`, `back#22`, `back#23`) más cálculo del feedback. Falta la opción de **reportar una calificación** para revisión. |
| R5 | Explicaciones de vocabulario poco acertadas | `MITIGADO PARCIAL` | Se muestra la oración original. Falta habilitar el reporte de error. |
| R6 | Abuso por múltiples cuentas o llamadas | `MITIGADO` | Rate limiting por IP y protección anti-bot con Cloudflare Turnstile (`back#144`, cerrado). |
| R7 | Crecimiento no controlado del alcance | `MITIGADO` | Módulo de amistades, invitaciones y lecturas privadas (`front#115`) se desarrolla cómo extra y su contrato se alinea después (`front#196`, `back#189`). |
| R8 | Alcance limitado por el tiempo del equipo | `REALIZADO` | El sprint más denso (17 tareas). Con el S5 de calidad e integración, el trabajo se concentra en QA, seguridad y release. |
| R9 | Seguridad de la información del usuario | `MITIGADO PARCIAL` | OAuth (Google y Microsoft Entra ID) con bloqueo de cuentas `admin` (`AUTH_OAUTH_ADMIN_FORBIDDEN`) y mitigación de la toma de cuentas (`back#168`, `back#188`). |
| R10 | Calidad inconsistente del contenido generado | `MITIGADO` | Guard de pureza de idioma y catálogo de prompts versionado. |
| R11 | Baja adopción o retención de usuarios | `MITIGADO PARCIAL` | Pruebas de usabilidad y revisión responsivo (`front#13`, cerrado), dashboard de usuario e historial. |
| R12 | Mezcla de idiomas en las lecturas | `MITIGADO` | Validación de idioma en generación y en las explicaciones profundas. |
| R13 | Rotación o salida de un integrante | `MITIGADO` | La tabla de responsables del cronograma se mantiene al día en cada sprint. |
| R14 | Escalabilidad de la infraestructura | `MITIGADO` | `docker-compose.prod.yml` endurecido (`infra#26`, cerrado): atado a `127.0.0.1`, `healthcheck`, `cap_drop: ALL`, `no-new-privileges`, límites de CPU/RAM y rotación de logs. |
| R15 | Cambios en políticas o precios de proveedores de IA | `MITIGADO PARCIAL` | La interfaz permite cambiar de proveedor; el failover multi-proveedor queda cómo post-v1 (`back#142`). |
| R16 | Lecturas repetitivas o poco variadas | `MITIGADO` | Catálogo global de categorías dinámicas, moderadas y reutilizables (`back#135`). |

**Lo que cambia en el S4:** entra el **módulo de pagos con Stripe**
(`back#143`, `front#141`) y el **login social**. Los dos añaden riesgos que
el anteproyecto no podia anticipar porque no existían todavía en el
producto. De ahí salen los riesgos R17–R21 de la sección siguiente.

---

### 2.5 Sprint 5 — Calidad, integración y release v1.0.0 (30 nov – 10 dic)

Período: **30-nov a 06-dic** de desarrollo y **07 a 10-dic** de entrega. El
**10-dic es el límite literal** y el **06-dic el corte interno**.

Es el sprint dónde los riesgos dejan de ser hipoteticos: el módulo de pagos
está desplegado y auditado, y la revisión finds los problemas reales.

| ID | Riesgo | Estado | Evidencia |
| --- | --- | --- | --- |
| R1 | Costos elevados por consultas excesivas de IA | `MITIGADO PARCIAL` | Auditoría de pagos y secretos cerrada y caché por `prompt_hash` en marcha, pero `back#9` sigue abierta. |
| R2 | Dependencia de servicios externos de IA | `MITIGADO` | Interfaz con dos adaptadores reales (MiniMax-M3 y Google) y modo degradado completo; el failover multi-proveedor queda post-v1. |
| R3 | Latencia en la generación y evaluación | `MITIGADO` | Códigos `429`/`503`/`504` estructurados y bitácora de fallos en `prompt_logs`. |
| R4 | Precisión de la calificación automática | `MITIGADO` | Ponderacion en servidor (0.45 / 0.35 / 0.20), umbral `80` y regla anti-copia (`back#45`, cerrado). |
| R5 | Explicaciones de vocabulario poco acertadas | `MITIGADO PARCIAL` | Explicación profunda con rúbrica de lenguaje natural y sentence original siempre visible. |
| R6 | Abuso por múltiples cuentas o llamadas | `MITIGADO` | Turnstile activo, rate limiting por IP y secret scanning con push protección. |
| R7 | Crecimiento no controlado del alcance | `MITIGADO` | Lo que no entra en la v1 queda en el milestone «Fuera de alcance (post-entrega)» con etiqueta `scope:deferred`. |
| R8 | Alcance limitado por el tiempo del equipo | `MITIGADO` | El trabajo se concentra en QA, auditoría de seguridad, pruebas de carga y release (`back#14`, `#18`, `#24`, `#25`, `#26`, `front#13`, `infra#9`). |
| R9 | Seguridad de la información del usuario | `MITIGADO` | Auditoría de seguridad cerrada (`infra#9`), validación de seguridad (`back#27`) y `npm audit` con **0** vulnerabilidades `high`/`critical` en código. |
| R10 | Calidad inconsistente del contenido generado | `MITIGADO` | Guard de pureza de idioma aplicado a las explicaciones profundas. |
| R11 | Baja adopción o retención de usuarios | `MITIGADO PARCIAL` | El tour de la app (`front#114`) y el dashboard con métricas y gráficas. Sin usuarios reales: la validación es de usabilidad, no de retención. |
| R12 | Mezcla de idiomas en las lecturas | `MITIGADO` | 4 idiomas en interfaz e inmersión (`front#22`, `front#101`). |
| R13 | Rotación o salida de un integrante | `MITIGADO` | `CODEOWNERS` con dos owners por ruta y documentación al día en cada PR. |
| R14 | Escalabilidad de la infraestructura | `MITIGADO` | Además del compose endurecido: backups con `pg_dump -Fc` y 14 días de retención, y despliegue por SHA inmutable. |
| R15 | Cambios en políticas o precios de proveedores de IA | `MITIGADO PARCIAL` | Cambió de proveedor posible; el failover automático queda post-v1 (`back#142`). |
| R16 | Lecturas repetitivas o poco variadas | `MITIGADO` | Catálogo de categorías dinámicas moderado y reutilizable. |

**Lo que cambia en el S5:** el módulo de pagos pasa a producción **controlada**
en staging, y la auditoría de pagos (`back#150`) encuentra 19 hallazgos. De
ellos, los 5 graves quedan corregidos en el mismo sprint y el resto se
documenta con su estado real (ver la sección 3).

---

## 3. La auditoría del módulo de pagos: un riesgo que se materializó

El módulo de pagos con Stripe se introdujo en el S4 (`back#143`, `front#141`)
y se audito en el S5 (`back#150`). Es el ejemplo más claro de un riesgo del
anteproyecto que **no existía** cuando se escribió el anteproyecto, y por
eso tiene su propio apartado.

La auditoría está en **una sola issue con checklist** (`back#150`), no en
una issue por hallazgo: el tablero deja de servir si cada matiz es una issue.

### 3.1 Estado real de los 19 puntos

El detalle vive en el índice de bugs: [`BUGS.md`](./BUGS.md), sección
*La checklist de la auditoría*, que se regenera cada semana desde la issue.

| Bloque | Puntos | Estado |
| --- | --- | --- |
| Graves (A-1 … A-5) | 5 | **Corregidos** en `#148` y en la auditoría de pagos y secretos (`#207`). |
| Idempotencia y estado (M-5, M-6) | 2 | **Corregidos**: la clave de idempotencia se deriva en el servidor en una ventana de 30 s, y `updateSubscriptionPlan` ya no manda `cancel_at_period_end: false`. |
| Endurecimiento del webhook (M-9, B-5, B-8, B-6) | 4 | **Corregidos**: tope de 256 KiB y rate limit por IP; el guard de claves reales escanea también `.github`, `scripts` y `.env.example`; la clave del cliente de Stripe lleva la huella del usuario y no sólo su id; la auditoría del crédito se emite ya confirmada la transacción. |
| API y detalle (B-3, M-11) | 2 | **B-3 corregido** (paginación por cursor en `GET /billing/invoices`). **M-11 pendiente**: faltan `invoice.payment_action_required` e `invoice.voided`. |
| Bloqueos en memoria (M-4) | 1 | **Pendiente y aceptado**: con una sola replica no serializa nada, pero si se escala hay que mover el cerrojo a `pg_advisory_xact_lock` o a Redis. |
| Huecos de pruebas | 5 | **4 pendientes**: firmas sobre un cuerpo distinto y `timestamp` fuera de tolerancia, `invoice.payment_failed` sin probar, concurrencia real de compras sin probar y el e2e de billing ya troceado en 10 `it()` independientes. |

### 3.2 Lo que la auditoría ayudo a hacer

La compra con Stripe es exactamente el escenario de R1 (**costos**) y R6
(**abuso**) aplicado a un third party: la pasarela cobra, el webhook
confirma, y el sistema tiene que acertar en ambos sentidos. Los hallazgos
graves (A-1 a A-5) eran todos de la misma familia:

- **A-1**: una suscripción `incomplete` o `paused` concedia el plan pagado
  sin cobrar. Un usuario que abandona el pago conservaba el acceso.
- **A-2**: los reembolsos no revocaban nada. La pasarela devolvia el dinero
  y el plan se quedaba.
- **A-3**: el pago asincrono (SPEI, OXXO) nunca se acreditaba.
- **A-4**: un webhook atascado en `processing` se perdia para siempre.
- **A-5**: doble cobro posible, porque la comprobación era sólo contra la
  base local y no contra la pasarela.

Ninguno era un fallo de programación: eran **supuestos no escritos** sobre
cómo se comporta una pasarela real. Esa es la lección que dejó el módulo de
pagos, y por eso el resto del checklist se concentraba en endurecer la
frontera (límites, firmas, idempotencia, paginación) y no en reescribir la
lógica de cobro.

---

## 4. Los riesgos que aparecieron durante la ejecución

Estos **no están en el anteproyecto**: son los productos que se
construyeron después. Se numeran a partir de `R17` para no renumerar la
matriz académica.

### R17 — La pasarela de pagos (Stripe)

| | |
| --- | --- |
| **Probabilidad / Impacto** | 4 / 4 = **16 (Crítico)** |
| **Escenario** | La aplicación depende de un servicio externo que cobra, confirma por webhook y devuelve. Un supuesto equivocado sobre su comportamiento cuesta dinero o regala acceso. |
| **Realización** | **Ocurrió.** 5 hallazgos graves en la auditoría de pagos (`back#150`): plan pagado sin cobrar, reembolsos que no revocan, pago asincrono sin acreditar, webhook perdido y doble cobro. |
| **Mitigación** | Idempotencia en servidor, firma verificada de los webhooks, tope de tamaño de cuerpo y rate limit por IP, paginación por cursor, y la bitácora de auditoría emitida **después** de confirmar la transacción. |
| **Pendiente** | `M-4` (cerrojos en memoria), `M-11` (dos eventos de factura sin manejar) y cuatro huecos de pruebas. |

### R18 — El login social (OAuth con Google y Microsoft Entra ID)

| | |
| --- | --- |
| **Probabilidad / Impacto** | 3 / 4 = **12 (Alto)** |
| **Escenario** | Vincular una identidad externa a una cuenta local por coincidencia de correo permite que alguien tome la cuenta de otro. |
| **Realización** | **Ocurrió.** `back#168`: un atacante se registraba con el correo de la víctima; al entrar la victima con Google, el atacante conservaba la sesión con acceso total a su historial, sus pagos y sus datos. Los correos que distinguen mayúsculas hacían el problema peor: `Ana@x.com` y `ana@x.com` eran cuentas distintas, y quién se registró con mayúscula no podía recuperar su contraseña. |
| **Mitigación** | Al ligar OAuth a una cuenta **sin correo verificado** se borra su contraseña y se cierran sus sesiones (`back#169`); los correos se guardan y se buscan en minúsculas; las cuentas `admin` quedan bloqueadas para OAuth (`AUTH_OAUTH_ADMIN_FORBIDDEN`). |
| **Pendiente** | La **asimetría** de la vinculación (formulario -> OAuth es silencioso, OAuth -> formulario se rechaza) sigue documentada en `back#188` y `front#189`, y el flujo de Microsoft con el botón «Atrás» del navegador (`AADSTS900561`, `front#190`). |

### R19 — El modo offline de la PWA

| | |
| --- | --- |
| **Probabilidad / Impacto** | 3 / 4 = **12 (Alto)** |
| **Escenario** | La app guarda datos del usuario en el dispositivo (IndexedDB) y los sincroniza al volver la red. Un service worker mal hecho cachea HTML autenticado y pinta la portada de otro usuario; una outbox mal sincronizada duplica una evaluación y la IA cobra dos veces. |
| **Realización** | **No ha ocurrido todavía.** El plan de la PWA está escrito ([`PLAN-PWA-OFFLINE.md`](./PLAN-PWA-OFFLINE.md)) y el carril `feat/issue-131-pwa` sigue separado de `develop`. |
| **Mitigación (prevista)** | El service worker **no** cachea `/api/v1/**` ni el HTML autenticado; al cerrar sesión se borra el IndexedDB; la evaluación y las explicaciones reciben clave de idempotencia para que la outbox pueda reenviar sin duplicar. |
| **Por que importa ya** | Es el único riesgo del listado cuya mitigación depende de **que la idempotencia de `evaluate` exista en el backend**: sin ella, reintentar una evaluación es pagar dos veces. |

### R20 — La seguridad en profundidad (protección anti-bot y rutas restringidas)

| | |
| --- | --- |
| **Probabilidad / Impacto** | 3 / 4 = **12 (Alto)** |
| **Escenario** | El registro automatizado agota la cuota de IA y contamina el contenido. El panel de administración y las rutas internas quedan expuestos. |
| **Realización** | **Ocurrió parcialmente.** El panel `/admin` y los endpoints `/api/v1/admin/*` existían sin una capa de red encima, y el registro era automatizable. |
| **Mitigación** | Cloudflare Turnstile en registro, login y flujos de Stripe, con validación **en el servidor** y rate limit por IP (`back#144`, `back#173`); VPN de desarrollo con WireGuard y mTLS; rutas sensibles restringidas por red; `SECURITY.md` en los cuatro repos con secret scanning y push protección activos. |
| **Pendiente** | La franja de administración por VPN es una capa de red, no un permiso de aplicación: el `AdminGuard` sigue siendo la única barrera de autorización. |

### R21 — El prompt injection

| | |
| --- | --- |
| **Probabilidad / Impacto** | 3 / 4 = **12 (Alto)** |
| **Escenario** | El usuario escribe en el prompt lo que el modelo debe leer, y el modelo obedece. Con evaluación automatizada, el usuario manipula su propia calificación. |
| **Realización** | **Ocurrió.** El texto del usuario se metia literalmente en el prompt en tres sitios, sin delimitadores ni instrucción de sistema que dijera «esto es dato, no instrucción». |
| **Mitigación** | Delimitacion XML estricta, sanitización centralizada (`prompt-injection.guard.ts`) y cálculo de la puntuación **sólo en el servidor** (`back#45`, cerrado). |

### R22 — La superficie de la API y sus contratos

| | |
| --- | --- |
| **Probabilidad / Impacto** | 3 / 3 = **9 (Medio)** |
| **Escenario** | El backend y el frontend se desarrollan por separado y sus contratos se desalinean: rutas duplicadas, payloads distintos, códigos de error sin mapear. |
| **Realización** | **Ocurrió.** El módulo de amistades se implemento en los dos repos por separado y no operaba de punta a punta (`front#196`); dos códigos de error nuevos no estaban mapeados en los 4 idiomas (`front#193`). |
| **Mitigación** | `openapi-guard` en el CI del backend (falla si el contrato se rompe), pruebas de contrato, y la suite e2e contra Postgres 15 real. |

---

## 5. Definition of Done del equipo

La DoD del equipo responde a **R8** («Definition of Done estricto» es la
respuesta que el anteproyecto planeo). Se aplica **por incremento**: una
tarea no está terminada hasta que cumple los tres bloques.

### 5.1 DoD de la tarea (la issue)

- [ ] La issue dice **qué problema resuelve**, **qué entrega**, **cómo se acepta** y **de qué depende** (`## Problema`, `## Alcance`, `## Entregables`, `## Criterios de aceptación`, `## Dependencias`, `## Evidencia esperada`).
- [ ] Los criterios de aceptación son **verificables** (3 a 7, no «funciona bien»).
- [ ] Tiene **assignee**, etiqueta `area:*` y etiqueta `sprint-*`, y su milestone.
- [ ] Las dependencias se registran en GitHub con la relación *blocked by*.
- [ ] El issue lleva su `Definition of Done (proceso)` marcada.

### 5.2 DoD del código (el PR)

- [ ] La rama sale de `develop` y sigue `tipo/issue-<n>-<módulo>-<detalle>`.
- [ ] Los commits son **Conventional Commits** en español, uno por concern.
- [ ] `npm run verify` pasa localmente (en `back` y `front`: `typecheck + lint` + `format` + tests).
- [ ] Los **checks del CI** del repo están en verde.
- [ ] El PR tiene **1 aprobación** de otra persona y todas las conversaciones resueltas.
- [ ] El título del PR es conventional y el cuerpo lleva `Closes #N` **en su propia línea** (o `Refs #N` si el PR no completa el issue).
- [ ] Se mergea con **squash** y la rama se borra.
- [ ] Si el cambió toca la API: DTOs documentados, envelope `{ message, data, error? }` y `api-contracts.md` al día.
- [ ] Si añade un código de error: está en el enum `ErrorCode` y en `ErrorCatalog`, con su entrada en `api-errors.ts` del frontend en los 4 idiomas.
- [ ] Si usa una variable de entorno nueva: está en el schema Zod, en el compose, en la lista del `.env` de los workflows, en `.env.example` y en el valor del scrum master.
- [ ] No hay secretos, `.env` ni ficheros generados en el diff.

### 5.3 DoD de la entrega (el sprint)

- [ ] Los checks del repo pasan en `develop` y el PR de release está en verde.
- [ ] La versión está publicada (tag anotado + GitHub Release) y el `CHANGELOG.md` refleja lo entregado.
- [ ] La fila del repo en `versions.yml` coincide con el tag y el commit exactos.
- [ ] La candidate `rc-<versión>` está cortada y desplegada en **rehearsal**, con su smoke test en verde.
- [ ] **Staging** está desplegado con la misma `rc` y su smoke test en verde.
- [ ] El **checklist de salida a staging** ([`operations/CHECKLIST-SALIDA-STAGING.md`](../operations/CHECKLIST-SALIDA-STAGING.md)) está recorrido y firmado por una persona.
- [ ] La matriz QA ([`QA-PRUEBAS.md`](./QA-PRUEBAS.md)) está ejecutada en el ambiente indicado.
- [ ] Los bugs encontrados están reportados con la plantilla `bug.yml` y tienen `BUG-NNN` en el índice.
- [ ] La documentación affected está actualizada (no «se actualizara después»).
- [ ] El Project refleja el estado real: las tarjetas en `Done` y los issues cerrados.

---

## 6. Las ceremonias

Está sección describe **lo que el proyecto registro de verdad**. Dónde no
hay registro, se dice.

### 6.1 Sprint Planning

El *Sprint Planning* del proyecto es la **planificación escrita y versionada**
del repositorio de documentación, no una reunion con acta. Se compone de:

| Pieza | Qué es | Dónde |
| --- | --- | --- |
| El **cronograma** | Los 5 sprints con sus entregables, responsable y fechas de inicio y entrega. | [`cronograma.md`](./cronograma.md) |
| Los **milestones** de GitHub | Uno por sprint, replicado en los cuatro repos, con la fecha de cierre y la descripción del objetivo. | GitHub → Milestones |
| La **ruta crítica** y las dependencias | Qué bloquea a qué, con la relación *blocked by* registrada en cada issue. | [`PLAN-Y-SEGUIMIENTO.md`](./PLAN-Y-SEGUIMIENTO.md) §1 |
| La **compuerta de sprint** | Un issue no se mergea si su sprint no está activo o si tiene un *blocked by* abierto; los PRs de sprints futuros quedan en **Draft**. | [`PLAN-Y-SEGUIMIENTO.md`](./PLAN-Y-SEGUIMIENTO.md) §1 |
| Las **guias de trabajo** por repo | Qué queda, en que orden y que desbloquea cada cosa. Se publicaron el **10-nov-2026**, al abrir el S3. | [docs#61](https://github.com/DolyLanguagesORG/dolynation-ehecatl-docs/discussions/61), [back#101](https://github.com/DolyLanguagesORG/dolynation-atl-back/discussions/101), [front#74](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/discussions/74), [infra#115](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra/discussions/115) |

La **compuerta de sprint** es la pieza que más peso tiene en la práctica:
es lo que impidió que el trabajo de un sprint se mezclara con el del
siguiente.

### 6.2 Sprint Review

El *Sprint Review* del proyecto son las **anuncios de cierre de sprint**,
publicados en Discussions. Cada uno dice que se entregó, que se cerró y que
queda. Son documentos, no actas de reunion, y se pueden leer completos:

| Sprint | Anuncio | Fecha |
| --- | --- | --- |
| S1 y S2 (cierre conjunto) | [docs#23](https://github.com/DolyLanguagesORG/dolynation-ehecatl-docs/discussions/23) · [back#58](https://github.com/DolyLanguagesORG/dolynation-atl-back/discussions/58) · [front#32](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/discussions/32) · [infra#31](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra/discussions/31) | 04-nov-2026 |
| Cierre de la tanda 15–16 nov | [docs#92](https://github.com/DolyLanguagesORG/dolynation-ehecatl-docs/discussions/92) | 16-nov-2026 |
| Estado del proyecto (foto) | [docs#94](https://github.com/DolyLanguagesORG/dolynation-ehecatl-docs/discussions/94) | 16-nov-2026 |
| Candidata `v1.0.0` en staging | [docs#137](https://github.com/DolyLanguagesORG/dolynation-ehecatl-docs/discussions/137) · [back#211](https://github.com/DolyLanguagesORG/dolynation-atl-back/discussions/211) · [front#211](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/discussions/211) · [infra#333](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra/discussions/333) | 28-nov-2026 |

El **milestone** de cada sprint es la segunda fuente: S1 y S3 se cerraron el
**16-nov-2026** y S2 el **25-nov-2026**; S4 y S5 siguen abiertos (vencen el
29-nov y el 10-dic).

### 6.3 Retrospectiva

La retrospectiva del proyecto se registró **por escrito y con fecha**, en
tres sitios:

| Fuente | Qué recoge | Dónde |
| --- | --- | --- |
| La **nota de proceso** del cierre de tanda | La lección del S2: se calendarizó más pesado de lo que fue reality (17 tareas contra 9 del S1), con el schema de por medio; y la lección de fondo: *el schema no era una tarea más, era el bloqueador de casi todo*. | [docs#92](https://github.com/DolyLanguagesORG/dolynation-ehecatl-docs/discussions/92) §8 |
| La **auditoría de estado de los sprints** | Las 12 inconsistencias del plan que se corrigieron y las 5 decisiones que se tomaron (ampliar S1 y S2, unificar el tema, un aprobador por PR). | [`AUDITORIA-ESTADO-SPRINTS.md`](./AUDITORIA-ESTADO-SPRINTS.md) §4 y §5 |
| Los **pendientes de la auditoría** | Los 5 puntos que quedaron en suspense y cómo se cerraron. | [`PENDIENTES-AUDITORIA.md`](./PENDIENTES-AUDITORIA.md) |

Las **decisiones que cambiaron el plan** fueron tres, y las tres se
registraron antes de aplicarlas:

1. **Ampliar el S1** (vencia el 18-oct, se cerró el 19-oct con el trabajo
   hecho el 19-oct) y **ampliar el S2** (vencia el 01-nov, se amplió al
   22-nov) para que quepan las 3 migraciones de schema y la base del
   frontend.
2. **Mover 3 tareas del S3 al S4** (`back#9` caché, `back#21` modo
   degradado, `back#45` prompt injection) y dejar constancia de ello.
3. **Corregir el numerado del versionado**: el bump miraba sólo el último
   commit del ciclo, así que una funcionalidad se publicaba cómo `patch`.

### 6.4 El standup

El canal de standup diario **existe** en los cuatro repos: es el hilo
`Standup diario` ([docs](https://github.com/DolyLanguagesORG/dolynation-ehecatl-docs/discussions/1),
[back](https://github.com/DolyLanguagesORG/dolynation-atl-back/discussions/1),
[front](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/discussions/1),
[infra](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra/discussions/1)),
con la plantilla `Ayer: / Hoy: / Bloqueos:` y el límite de las 23:59 CST.

**A día de hoy, ninguno de los cuatro hilos tiene entradas publicadas.**
El canal se creó y se documento, pero no se uso. Cómo el resto del
seguimiento diario está en el Project (Kanban y Timeline) y en las
discusiones de cierre, la retrospectiva no puede afirmar que el standup
ocurriera.

> **Decisión pendiente para el equipo:** o se empieza a publicar en el hilo
> (y entonces se documenta cómo ceremonia viva), o se deja de presentarlo
> cómo una ceremonia y se dice que el seguimiento diario es el Kanban.
> Lo que no puede seguir es una plantilla que nadie rellena.

---

## 7. Lo que el proyecto aprendio sobre su propio proceso

Cinco conclusiones que se desprenden de la evidencia anterior. Cada una
tiene su coste real detrás.

| # | Conclusión | De dónde sale |
| --- | --- | --- |
| 1 | **El schema es la parte crítica del camino, no una tarea más.** Enquanto no se aplicaba sólo, ninguna otra cosa podia cerrarse. | [docs#92](https://github.com/DolyLanguagesORG/dolynation-ehecatl-docs/discussions/92) §8 |
| 2 | **Lo que no se escribe, no se cumple.** Los 5 hallazgos graves de pagos eran supuestos no escritos sobre una pasarela real. | `back#150` (A-1 a A-5) |
| 3 | **Un PR sin `Closes #N` no deja rastro.** El split del monorepo entró por push directo y dejó 32 de 33 entregables sin cerrar, con el código ya en `develop`. | [`AUDITORIA-ESTADO-SPRINTS.md`](./AUDITORIA-ESTADO-SPRINTS.md) §1 |
| 4 | **Un índice autogenerado vale más que uno escrito a mano.** El de bugs lo regenera el CI cada semana; por eso puede ser verdad sin que nadie lo mantenga a mano. | [`.github/workflows/bugs-index.yml`](../.github/workflows/bugs-index.yml) |
| 5 | **Un riesgo que no existía en el anteproyecto también hay que gestionar.** Stripe, OAuth, PWA y seguridad añaden riesgos que el documento académico no podia anticipar. | Secciones 3 y 4 de este documento |

---

## Documentos relacionados

| Qué | Dónde |
| --- | --- |
| La matriz original `R1`–`R16` | [anteproyecto §10](../anteproyecto/anteproyecto-dolynation.md#10-análisis-de-riesgo) |
| Metodología y roles del equipo | [anteproyecto §11](../anteproyecto/anteproyecto-dolynation.md#11-elección-de-metodología-y-roles-del-equipo) |
| El cronograma con los 5 sprints | [`cronograma.md`](./cronograma.md) |
| La ruta crítica y la compuerta de sprint | [`PLAN-Y-SEGUIMIENTO.md`](./PLAN-Y-SEGUIMIENTO.md) |
| La auditoría de estado de los sprints | [`AUDITORIA-ESTADO-SPRINTS.md`](./AUDITORIA-ESTADO-SPRINTS.md) |
| Los pendientes, dentro y fuera de la entrega | [`PENDIENTES.md`](./PENDIENTES.md) |
| El índice de bugs conocidos | [`BUGS.md`](./BUGS.md) |
| La matriz de pruebas QA | [`QA-PRUEBAS.md`](./QA-PRUEBAS.md) |
| El plan de pruebas | [`PLAN-DE-PRUEBAS.md`](./PLAN-DE-PRUEBAS.md) |
| El checklist de salida a staging | [`operations/CHECKLIST-SALIDA-STAGING.md`](../operations/CHECKLIST-SALIDA-STAGING.md) |
| El flujo de trabajo del repositorio | [`operations/FLUJO-DE-TRABAJO.md`](../operations/FLUJO-DE-TRABAJO.md) |
