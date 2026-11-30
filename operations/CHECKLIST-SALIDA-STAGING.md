# Checklist de salida a staging

> **Qué es:** la lista que decide si una versión puede pasar de **staging** a
> producción. Una persona la recorre, la firma, y sólo entonces se abre el
> PR de `rc-<versión>` a `main`.
>
> **Quién la recorre:** el **Scrum Master** o el **Product Owner**, con el
> resultado de la QA de [`QA-PRUEBAS.md`](../plan/QA-PRUEBAS.md) a la vista.
>
> **Qué NO sustituye:** el smoke test automático
> ([`scripts/smoke-test.sh`](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra/blob/develop/scripts/smoke-test.sh))
> y el gate de `main` en GitHub. Este checklist comprueba lo que **no se puede
> automatizar**: que la lectura generada tenga sentido, que el diseño se vea
> bien y que la versión que se va a publicar sea la que se ha probado.

---

## 1. Por que existe

El release train tiene **cuatro frenos** y este es el tercero:

| # | Freno | Dónde |
| --- | --- | --- |
| 1 | En el PR de release: «Request changes» o cerrarlo | `FLUJO-DE-RELEASE.md` §7 |
| 2 | En el deploy: si falla el healthcheck o el smoke, el ambiente se queda con la versión anterior | `FLUJO-DE-RELEASE.md` §7 |
| 3 | **En este checklist**: una persona lo recorre y lo firma | este documento |
| 4 | En el PR a `main`: 2 aprobaciones + code owner + el gate de staging | `FLUJO-DE-RELEASE.md` §7 |

El frenoautomatico no puede comprobar que una lectura generada por IA sea
útil, que los cuatro idiomas se vean bien o que el precio que se muestra en
la pantalla de planes sea el correcto. Eso lo comprueba una persona.

> **Regla:** si algo de está lista falla, **no se firma** y **no se abre el
> PR a `main`**. La versión se queda en staging, se corrige en una rama
> nueva y se repite el ciclo `rc -> rehearsal -> staging`.

---

## 2. Datos de la salida

| Dato | Valor |
| --- | --- |
| Versión candidata | `rc-<versión>` (p. ej. `rc-1.0.0`) |
| Manifiesto | `versions.yml` en `dolynation-tlalli-infra` |
| Ambiente verificado | `https://stagingplay.dolynation.app` (app) · `https://staging.dolynation.app` (landing) |
| Ambiente de simulación | `rehearsal` (no sale a internet) |
| Fecha de la verificación | `YYYY-MM-DD` |
| Verificado por | (nombre) |

---

## 3. El recorrido

### 3.1 El despliegue automático ya paso

- [ ] El deploy a **rehearsal** terminó en `success` y su smoke test dio **8/8**.
- [ ] El deploy a **staging** terminó en `success` y su smoke test dio **9/9**.
- [ ] La versión que responde `GET /api/v1/versión` en staging es **exactamente** la de la rama `rc`, y coincide con la fila del manifiesto.
- [ ] La cabecera `X-App-Versión` viene en todas las respuestas.
- [ ] `GET /api/v1/health/ready` responde `200` con la base de datos **realmente** conectada (`db.status: up`).

> Si el smoke test fallo, el ambiente se quedó con la versión anterior. Esto
> no se firma: se repite el despliegue.

### 3.2 La versión que se va a publicar

- [ ] El `CHANGELOG.md` de la release describe **lo que se entrega**, no sólo la lista de commits.
- [ ] La `GitHub Release` está en **borrador** o marcada cómo *pre-release*, no cómo *latest*.
- [ ] El tag es **anotado** y apunta al commit exacto de la rama `rc`.
- [ ] La fila del repo en `versions.yml` coincide con el tag y con el commit (**los tres**, no sólo uno).

### 3.3 Funcionalidad que se recorre a mano

Lo que el smoke test no puede ver. En cada caso: **funciona**, no «no da error».

- [ ] **Registro** con correo y contraseña: llega el correo de confirmación desde `no-reply@dolynation.app` y el enlace apunta al dominio correcto.
- [ ] **Login** con la cuenta recién creada y **refresh** de sesión: la sesión sobrevive a recargar la página.
- [ ] **Logout**: la sesión se cierra de verdad y la cookie desaparece.
- [ ] **Google OAuth**: entra y **vuelve** a la app (callback correcto, sin bucles).
- [ ] **Microsoft Entra ID OAuth**: entra y vuelve con una cuenta personal (`tenant=common`).
- [ ] **Recuperar contraseña**: llega el correo, el enlace funciona y se puede entrar con la nueva contraseña.
- [ ] **Generar una lectura** en cada uno de los **4 idiomas**: el texto sale en el idioma pedido y **no se mezcla** con otro.
- [ ] **Leer la lectura** completa: se ve bien en móvil y en escritorio.
- [ ] **Seleccionar una palabra** dentro de la lectura: aparece el diccionario contextual con la **oración original**.
- [ ] **Escribir el resumen** y evaluarlo: llega la calificación con cobertura, precisión y coherencia, y el **feedback** explica el resultado.
- [ ] **El glosario** guarda la palabra consultada y la muestra al volver.
- [ ] **La racha** sube tras evaluar y coincide entre el encabezado y el calendario.
- [ ] **El historial** lista las lecturas y la paginación funciona.
- [ ] **El dashboard** muestra métricas, contador de racha, historial y gráfica de puntos.
- [ ] **La pantalla de planes** muestra el precio de los tres planes: `Dolly` (gratis), `Dolly Plus` y `Dolly Pro`, con su importe y su periodicidad.
- [ ] **Desbloquear un crédito de cambió de idioma** redirige a Stripe y, al volver, el idioma cambia **una** vez.
- [ ] **Cambiar de plan o cancelar** desde el perfil: la operación se refleja en el panel de facturación.
- [ ] **El panel de administración** (`/admin`): lista usuarios, y el registro de errores y de auditoría se puede consultar.

### 3.4 Stripe (si la versión toca pagos)

- [ ] El botón de pago de `Dolly Plus` abre Stripe Checkout con el **importe correcto** (99 MXN) y el plan indicado.
- [ ] El botón de pago de `Dolly Pro` abre Stripe Checkout con el **importe correcto** (199 MXN).
- [ ] La compra con la tarjeta de prueba `4242 4242 4242 4242` **se completa** y el plan queda activo.
- [ ] El desbloqueo de idioma con la tarjeta de prueba **se completa** y suma **un** crédito.
- [ ] El flujo de **devolución** (`/billing/return`) deja al usuario en la app con la sesión viva.
- [ ] El panel de facturación lista las facturas.
- [ ] **No** hay cobro doble al reintentar el checkout (la clave de idempotencia funciona).

> Los pagos **no** se prueban en `dev`: la red de desarrollo está aislada
> detrás de WireGuard y Stripe no puede entregar webhooks entrantes a
> `devapi`. Por eso `dev` corre con `BILLING_PROVIDER=manual` y la pasarela
> real se prueba aquí, en staging.

### 3.5 Seguridad

- [ ] **Turnstile** está activo: el registro y el login **exigen** el token y rechazan las peticiones sin el (`400 CAPTCHA_REQUIRED`).
- [ ] El rate limit por IP responde `429` cuando se repite la llamada de demasiado.
- [ ] Una cuenta con rol `admin` **no** puede entrar por OAuth (`AUTH_OAUTH_ADMIN_FORBIDDEN`).
- [ ] Los registros del panel (`error_logs`, `audit_logs`) se pueden consultar y la trazabilidad por `requestId` funciona.
- [ ] El botón de **Atrás** del navegador, desde `/select-plan` tras un login con Microsoft OAuth, **no** muestra el error `AADSTS900561`.
- [ ] `/auth/me` **no** devuelve `403 SUBSCRIPTION_REQUIRED` al enfocar `/select-plan` con el modal de Stripe abierto.

### 3.6 La QA y los bugs

- [ ] La matriz [`QA-PRUEBAS.md`](../plan/QA-PRUEBAS.md) (`TC-001` … `TC-020`) está ejecutada en staging.
- [ ] Cada caso fallido tiene su **issue** con la plantilla `bug.yml`, con su severidad y su entorno.
- [ ] Los bugs abiertos están en el índice ([`BUGS.md`](../plan/BUGS.md)) con su `BUG-NNN`.
- [ ] Ningún bug abierto es de severidad **Crítica** o **Alta** sin una decisión escrita de por que no bloquea la salida.

### 3.7 La auditoría del módulo de pagos

Sólo si la versión toca el módulo de pagos.

- [ ] La checklist de la auditoría ([`BUGS.md`](../plan/BUGS.md), sección *La checklist de la auditoría*) está **al día**: los puntos corregidos están corregidos y los pendientes, pendientes.
- [ ] Los cinco hallazgos graves (`A-1` … `A-5`) están **corregidos** y probados.
- [ ] Los puntos que siguen pendientes tienen su corrección planificada y su issue.

### 3.8 Lo que se documenta antes de publicar

- [ ] La documentación afectada por está versión está **actualizada** en el mismo PR (no «se actualizara después»).
- [ ] Si se anadio un endpoint: el contrato de la API lo refleja y el `openapi-guard` pasa.
- [ ] Si se anadio un código de error: está en el catálogo **y** mapeado en los 4 idiomas del frontend.
- [ ] Si se tocó el despliegue: `PLAN-DE-DESPLIEGUE.md` y los runbooks siguen siendo ciertos.
- [ ] El changelog del repo cuenta la historia: **que se hizo y por que**.

---

## 4. La firma

| | |
| --- | --- |
| **Versión** | `rc-________` |
| **Fecha** | `YYYY-MM-DD` |
| **Verificado por** | (nombre y rol) |
| **Resultado** | [ ] **Firmado**: todo lo anterior pasa. Se puede abrir el PR a `main`.<br>[ ] **No firmado**: hay algo que falla. La versión se queda en staging. |

**Qué pasa después:**

1. Se abre el PR `rc-<versión>` → `main` en los cuatro repos.
2. Se mergean con **2 aprobaciones** + **code owner**, y el **gate de
   staging** en verde (GitHub exige un deployment exitoso del environment
   `staging` para ese commit).
3. La cascada `infra -> back/front` abre los PRs correspondientes.
4. **Producción no se despliega sola**: alguien dispara `deploy-prod` a mano
   y el environment `prod` (2 revisores, sin auto-aprobación) lo aprueba.

> Mergear el PR a `main` **no pública nada en producción**. Publicar es un
> acto aparte y deliberado.

---

## Documentos relacionados

| Qué | Dónde |
| --- | --- |
| El mapa completo del release train | [`operations/FLUJO-DE-RELEASE.md`](./FLUJO-DE-RELEASE.md) |
| Los ambientes, puertos y secretos | [`operations/PLAN-DE-DESPLIEGUE.md`](./PLAN-DE-DESPLIEGUE.md) |
| La matriz de pruebas QA (`TC-001`–`TC-020`) | [`plan/QA-PRUEBAS.md`](../plan/QA-PRUEBAS.md) |
| El índice de bugs conocidos | [`plan/BUGS.md`](../plan/BUGS.md) |
| El plan de pruebas | [`plan/PLAN-DE-PRUEBAS.md`](../plan/PLAN-DE-PRUEBAS.md) |
| Los riesgos y las ceremonias por sprint | [`plan/RIESGOS-Y-SCRUM-POR-SPRINTS.md`](../plan/RIESGOS-Y-SCRUM-POR-SPRINTS.md) |
