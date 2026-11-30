# Plan de despliegue — DolyNation

Este documento describe **cómo se despliegan los 4 entornos** de DolyNation
(desarrollo, rehearsal, staging y producción) sobre un **servidor único**
(self-host), con los secretos gestionados en **GitHub Environments**.

> Para el pipeline completo de CI/CD y versionado, ver
> [CI-CD-Y-VERSIONADO.md](./CI-CD-Y-VERSIONADO.md). Para las reglas de ramas,
> commits y PR, ver [FLUJO-DE-TRABAJO.md](./FLUJO-DE-TRABAJO.md).

## El entorno de entrega es staging

**El ambiente donde se entrega y se evalúa el proyecto es `staging`, real y
funcionando.** No es un «casi producción» ni una maqueta: es la misma
arquitectura que producción, con los mismos contenedores, el mismo proxy y la
misma base de datos, alimentada con **datos de prueba**.

| | |
| --- | --- |
| **Aplicación** | `https://stagingplay.dolynation.app` |
| **Landing** | `https://staging.dolynation.app` |
| **Dónde vive** | El mismo servidor, en `/srv/doly/staging`, puertos `57020`–`57023` |
| **Cómo se despliega** | Docker + `docker-compose.env.yml` de `dolynation-tlalli-infra`, con las imágenes del manifiesto `versions.yml` |
| **Base de datos** | **PostgreSQL 15**, con el schema de `database/postgres/01-init.sql` aplicado por `scripts/apply-schema.sh` en cada deploy |
| **TLS** | **HTTPS** con el **Origin Certificate de Cloudflare**: Cloudflare termina el TLS con el navegador y se cifra otra vez, con su propio certificado, hasta nginx |
| **Proxy** | **nginx** delante, que es lo único que escucha en la red. Los contenedores escuchan **solo en `127.0.0.1`** |
| **Cómo se llega a él** | Es la `rc-<version>` cortada, desplegada en **rehearsal** primero y, si su smoke test pasa en verde, en **staging**, donde vuelve a validarse con su smoke test |

### Por qué staging y no producción

**Producción está reservada y sin datos de prueba.** Es una decisión de
alcance y de presupuesto, y tiene tres razones que se sostienen juntas:

1. **El presupuesto del proyecto es el de un servidor propio.** El
   anteproyecto (§14) justifica el *self-hosting* justamente por el control
   de los costos operativos. Un segundo ambiente con datos reales sería un
   servidor más (o una instancia más) y, con el presupuesto del proyecto, no
   cabe. Staging reutiliza el **mismo** servidor, los **mismos** contenedores y
   los **mismos** puertos base: el costo marginal de tener staging es
   prácticamente cero, y el de tener producción con datos de prueba sería el
   de un entorno más.
2. **Los datos de prueba no se mezclan con los reales.** En staging se
   registran cuentas de prueba, se paga con la tarjeta de prueba `4242…` y se
   generan lecturas sin restricción. En producción eso no puede pasar: el
   ambiente está para usuarios reales y sus datos reales.
3. **El gate de `main` hace imposible saltárselo.** El ruleset
   `proteccion main` exige un **deployment exitoso del environment
   `staging`** para ese commit: sin staging en verde, GitHub no deja mergear
   a `main`. La promoción no es una decisión de una persona, es una
   condición técnica.

Además, **el despliegue a producción no es automático**: `deploy-prod` es
`workflow_dispatch` y espera los 2 revisores del environment `prod` (sin
autoaprobación). Mergear el PR a `main` **no publica nada**: publicar es un
acto aparte y deliberado.

### Qué se verifica en staging

El recorrido completo de la entrega está en el
[checklist de salida a staging](./CHECKLIST-SALIDA-STAGING.md): una persona
lo recorre, lo firma, y solo entonces se abre el PR de `rc-<version>` a
`main`. Ahí está la matriz de QA funcional
([`plan/QA-PRUEBAS.md`](../plan/QA-PRUEBAS.md), `TC-001`–`TC-020`) y el
índice de bugs conocidos ([`plan/BUGS.md`](../plan/BUGS.md)).

> **Los pagos no se prueban en `dev`.** La red de desarrollo está aislada
> detrás de WireGuard y Stripe no puede entregar webhooks entrantes a
> `devapi`; por eso `dev` corre con `BILLING_PROVIDER=manual` y la pasarela
> real se prueba en staging (o en local con `stripe listen`).

## Decisiones tomadas

| Tema | Decisión |
| --- | --- |
| Servidor | **Uno solo** aloja los 4 entornos (por directorio y puertos) |
| Puertos | **≥ 55000** y < 65535 |
| Secretos | **GitHub Environments** (`desarrollo`, `rehearsal`, `staging`, `prod`); ningún valor sensible en el repo |
| Llave SSH | **Con passphrase**, cargada en un **agente SSH** durante el job (el runner no es interactivo) |
| Usuario de despliegue | **`ddeploy`**, sin sudo ni shell interactivo; su `authorized_keys` usa `restrict` (sin forwarding, sin PTY) |
| Publicación | **nginx** delante, con **Origin Certificate** de Cloudflare. Los contenedores escuchan **solo en `127.0.0.1`** |
| Merge | **Solo squash** (ya forzado por los rulesets) |
| `rc-<version>` | **No es un entorno**: rama/estado efímero y *single-flight* |
| Entrega y evaluación | **Staging** (el ambiente real de la entrega); producción reservada y sin datos de prueba |

### El servidor de desarrollo

| Dato | Valor |
| --- | --- |
| IP | `141.148.148.45` |
| Sistema | Ubuntu 24.04.5, Docker 29.9.1, Compose v5.6.0, nginx 1.24.0 |
| Raíz de los repos | `/srv/doly/dev` (los tres repos, hermanos) |
| Red de Docker | `doly-dev-net` (definida en `docker-compose.dev.yml`) |
| Puertos | `57010` (DB), `57011` (backend), `57012` (frontend), **solo en `127.0.0.1`** |
| Proxy | nginx en `80` (redirige) y `443` (Cloudflare) |
| DNS | `devplay.dolynation.app` → frontend, `devapi.dolynation.app` → API, `dev.dolynation.app` → landing (VPN) |

> El `compose` de desarrollo vive **solo** en `dolynation-tlalli-infra` y
> levanta los tres contenedores a la vez. No hay un compose por repositorio:
> el `PLAN-DE-DESPLIEGUE.md` anterior lo contemplaba, pero el modelo real es
> un compose central en infra que monta `../dolynation-atl-back` y
> `../dolynation-tonatiuh-front`.

### TLS

Cloudflare gestiona el TLS con el navegador. El tramo Cloudflare → origen va
cifrado con un **Origin Certificate**, que solo es válido entre Cloudflare y
el servidor: el navegador nunca negocia TLS contra el origen y el certificado
no sale del servidor. El CSR se genera en el servidor y se emite en el panel
de Cloudflare.

Detalle operativo en
[`nginx/README.md`](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra/blob/develop/nginx/README.md).

## Arquitectura

### Desarrollo — autodespliegue por repositorio

En desarrollo **no** se usan imágenes: cada repo despliega su propio servicio en
cada merge a `develop`.

- `tlalli-infra` provee **Postgres de desarrollo** y una **red Docker externa**
  (`dolynglish-dev`), más el directorio del servidor (`/srv/doly/dev`).
- `atl-back` tiene su `docker-compose.dev.yml` (servicio backend) conectado a la
  red externa.
- `tonatiuh-front` tiene su `docker-compose.dev.yml` (servicio frontend)
  conectado a la red externa.
- Cada repo, en `push` a `develop`: `ssh` al servidor → `git pull` → `docker
  compose up -d --build` de **su** servicio → healthcheck.
- El deploy de desarrollo es **automático**.

### Staging y producción — por imágenes

Para staging y producción se trabaja con **imágenes**, no con build en el server:

- `atl-back` y `tonatiuh-front` construyen y **publican su imagen** en GHCR
  (`ghcr.io/dolylanguagesorg/...`), con dos etiquetas: el **SHA** del commit
  y la **versión**.
- `tlalli-infra` **jala la imagen** y despliega el stack con
  `scripts/deploy-env.sh`, que lee `versions.yml` y despliega exactamente las
  versiones declaradas.
- El **sitio** va aparte: `tetl-landing` publica su propia imagen y
  `scripts/deploy-site.sh` la despliega con `docker-compose.site.yml`, leyendo
  **`versions-site.yml`** (no `versions.yml`). Publicar el sitio **no**
  reinicia ni la base, ni el backend, ni el frontend de la app. Al final del
  despliegue se ejecuta el **smoke test del sitio** (`scripts/smoke-site.sh`):
  si el contrato no se cumple, el deploy falla.

> **El servidor nunca compila.** Si dos máquinas compilaran el mismo commit,
> no serían el mismo binario. Una imagen es inmutable: se sabe exactamente qué
> corre y se puede volver atrás.

**Las dos imágenes se despliegan por SHA** (inmutable: es lo que corre y lo
que permite el rollback). La etiqueta por versión también se publica, pero
solo para leerla: si el deploy usara esa etiqueta, una reconstrucción
posterior movería la versión y el rollback dejaría de ser exacto.

Las imágenes se construyen **multi-arquitectura** (`amd64` y `arm64`), porque
el servidor de despliegue es ARM64.

### El ambiente de simulación

`rehearsal` es un tercer ambiente, en el mismo servidor y con el mismo camino
de código que staging y producción, pero en otro directorio (`/srv/doly/rehearsal`)
y otros puertos (`5704x`). No sale a internet.

Existe para **probar el tren completo sin tocar staging ni producción**:
`develop` → `rc-<version>` → despliegue → healthcheck → smoke test. Es el
mismo `docker-compose.env.yml` con otros puertos, así que lo que se prueba
allí es exactamente lo que irá a producción.

**Staging no se despliega hasta que rehearsal pase su smoke test.** El paso
"Verificar el ambiente de simulación" del deploy a staging corre el mismo
`smoke-test.sh` contra los puertos de rehearsal y, si algo no cuadra, el
despliegue a staging no se hace. El orden simulación → staging es automático
y no depende de que nadie se acuerde.

| Ambiente | Directorio | Puertos | Sale a internet |
| --- | --- | --- | --- |
| Desarrollo | `/srv/doly/dev` | 57010-57013 | sí (`devplay`, `devapi`, `dev`) |
| Rehearsal | `/srv/doly/rehearsal` | 57040-57043 | no |
| Staging | `/srv/doly/staging` | 57020-57023 | sí (`stagingplay`, `staging`) |
| Producción | `/srv/doly/prod` | 57030-57033 | sí (`play.dolynation.app`, `dolynation.app`, `www`) |

> Los cuatro ambientes usan la **misma** imagen de **PostgreSQL 15** y el
> mismo `docker-compose.env.yml`; lo que cambia son los puertos, el
> directorio y el nombre del proyecto de compose.

### Verificación del despliegue

`scripts/smoke-test.sh` comprueba que el ambiente cumple el contrato (la API
responde, la versión es la del manifiesto, el login funciona, el frontend
sirve y su proxy llega al backend) y **falla** si algo no cuadra. Un smoke
test que no puede fallar no sirve de nada.

El **sitio** tiene el suyo: `scripts/smoke-site.sh` comprueba 11 cosas del
contrato del sitio (la página trae contenido y título, no es un error, el
healthcheck responde, los assets se sirven y se cachean para siempre, el
HTML **no** se cachea, las cabeceras de seguridad, la compresión). Va dentro
de `deploy-site.sh`: un despliegue del sitio que no comprueba nada es un
despliegue a ciegas.

> El smoke del sitio ya encontró un bug real: las cabeceras de seguridad se
> perdían en cada `location` de nginx (un `add_header` en un bloque hijo
> *reemplaza* a los del padre).

Lo que no se puede automatizar (que la lectura generada tenga sentido, que el
diseño se vea bien) lo verifica una persona con el
[checklist de salida a staging](./CHECKLIST-SALIDA-STAGING.md).

## Entornos y puertos

| Entorno | Directorio (server) | DB | Back | Front | Landing |
| --- | --- | --: | --: | --: | --: |
| Desarrollo | `/srv/doly/dev` | 57010 | 57011 | 57012 | 57013 |
| Rehearsal | `/srv/doly/rehearsal` | 57040 | 57041 | 57042 | 57043 |
| Staging | `/srv/doly/staging` | 57020 | 57021 | 57022 | 57023 |
| Producción | `/srv/doly/prod` | 57030 | 57031 | 57032 | 57033 |

Staging, producción y rehearsal comparten el mismo
`docker-compose.env.yml` de `infra`; lo que cambia son los puertos y el
nombre del proyecto. Todos escuchan **solo en `127.0.0.1`**: el único que
llega a los contenedores es el proxy (nginx) de este servidor.

La **landing** va aparte: tiene su propio compose
(`docker-compose.site.yml`), su propio nombre de proyecto
(`doly-site-<ambiente>`) y sus propios puertos. Desplegarla **no** reinicia
ni la base, ni el backend, ni el frontend.

### Qué ambiente tiene dominio público

| Ambiente | Host público | Notas |
| --- | --- | --- |
| Desarrollo | `devplay` + `devapi` + `dev` | El front corre el **dev server** (`next dev`), así que necesita `NEXT_ALLOWED_DEV_ORIGINS` para que el websocket de HMR conecte. Los tres son **solo por VPN**: resuelven a la IP de túnel |
| Rehearsal | **ninguno** | No sale a internet: se accede por puerto (`5704x`) desde el propio servidor. No hay `server_name` en el nginx |
| Staging | `stagingplay.dolynation.app` (app) + `staging.dolynation.app` (landing) | El front corre **compilado** (`output: 'standalone'`): sin HMR, sin websocket |
| Producción | `play.dolynation.app` (app) + `dolynation.app` / `www.dolynation.app` (landing) | El dominio raíz y `www` son de la **landing**; la **aplicación** va en `play.` |

### Cambiar el dominio público

El **frontend nunca conoce el dominio público**: su `BACKEND_INTERNAL_URL` es
interno en los 4 ambientes (`http://backend:3333/api/v1`, por la red de
compose). El dominio aparece en **3 lugares**, y solo 2 son código:

| # | Dónde | Qué cambia | ¿Requiere código? |
| --- | --- | --- | --- |
| 1 | `tlalli-infra/nginx/dolynation.conf` → `server_name` | el ruteo | **Sí** |
| 2 | `NEXT_ALLOWED_DEV_ORIGINS` (variable del front, env `desarrollo`) | el HMR de desarrollo | **No** |
| 3 | `FRONTEND_BASE_URL` (variable del backend, por ambiente) | los enlaces de los correos | **No** |

Pasos:

1. **DNS / Cloudflare** → apuntar el host nuevo al servidor (y emitir el
   certificado de origen si hace falta).
2. **`tlalli-infra`**: `nginx/dolynation.conf` → `server_name` del host nuevo
   (y `upstream` si cambian los puertos). PR a `develop` y deploy.
3. **`NEXT_ALLOWED_DEV_ORIGINS`** del environment `desarrollo` del front →
   el patrón del dominio nuevo. Redeploy del front.
4. **`FRONTEND_BASE_URL`** del environment correspondiente del backend → la URL
   pública nueva. Redeploy del backend.

> `NEXT_ALLOWED_DEV_ORIGINS` admite comodines: `**.dolynation.app` matchea
> cualquier subdominio (no el apex). Y solo aplica al **dev server**: en
> rehearsal, staging y producción la app corre compilada, sin HMR.

## Secretos por Environment

Cada entorno define sus propios secretos (nada compartido en el repo):

| Grupo | Secretos |
| --- | --- |
| Conexión SSH | `DEPLOY_HOST`, `DEPLOY_PORT`, `DEPLOY_USER`, `DEPLOY_SSH_KEY` (privada ed25519), `DEPLOY_SSH_KEY_PASSPHRASE` |
| Rutas | `ORG_PATH` (directorio del ambiente en el servidor) |
| Postgres | `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` |
| Backend DB | `DB_USER`, `DB_PASSWORD`, `DB_DATABASE` |
| Auth | `JWT_SECRET` (mín. 32 chars), `JWT_ACCESS_TTL`, `JWT_REFRESH_TTL` |
| IA | `AI_DEFAULT_PROVIDER`, `MINIMAX_API_KEY`, `MINIMAX_MODEL` |
| PAT | `RELEASE_PLEASE_TOKEN` (versionado y cascada entre repos) |

> **Ojo**: la lista de variables que el deploy escribe en el `.env` del
> servidor está **escrita a mano** en los tres workflows `deploy-*.yml`. Si
> agregas una variable nueva, hay que añadirla ahí (y en el compose, y en el
> schema Zod del backend, y en `.env.example`), o **no llega al servidor**.
> Es el error clásico: el secret existe en GitHub y la variable nunca aparece
> en la aplicación.

Los **Environments** se configuran en los repos que despliegan:

- `atl-back` → `desarrollo`, `rehearsal`, `staging`, `prod`
- `tonatiuh-front` → `desarrollo`, `rehearsal`, `staging`, `prod`
- `tlalli-infra` → `desarrollo`, `rehearsal`, `staging`, `prod`, `smoke-test`

| Environment | Required reviewers | Self-review | Uso |
| --- | --- | --- | --- |
| `desarrollo` | ninguno | — | autodespliegue en cada merge a `develop` |
| `rehearsal` | ninguno | — | la simulación: el tren completo, sin salir a internet |
| `staging` | ninguno | — | despliegue de la `rc-<version>`, automático |
| `smoke-test` | ninguno | — | environment del **smoke test**, para que su deployment no cuente como uno de staging |
| `prod` | **2** (Azael y Elías) | **bloqueado** | promoción a producción |

> El environment de producción se llama **`prod`**. Es el que tiene los dos
> revisores; `deploy-prod.yml` usa ese. Y `deploy-prod.yml` es **manual**
> (`workflow_dispatch`): empujar una `rc` no publica a producción.

> **Un Environment con required reviewers no es lo mismo que "2 aprobaciones
> en el PR".** El PR con 2 aprobaciones dice "el código está bien revisado".
> El Environment dice "**alguien decide que esto sale a producción ahora**".
> Para producción se quiere las dos cosas.

`POSTGRES_PASSWORD`, `DB_PASSWORD` y `JWT_SECRET` son **propios de cada
ambiente**: un token de staging no tiene que valer en producción. La llave
SSH sí es la misma (`ddeploy` sirve para los tres).

## Healthcheck

El backend expone:

- `GET /api/v1/health/ready` — *readiness* (disponibilidad).
- `GET /api/v1/health/live` — *liveness* (proceso arriba).

El deploy debe terminar con un `curl -f` a `/api/v1/health/ready`.

## Ramas e issues propuestos

El despliegue de desarrollo vive en `back` y `front`; el aprovisionamiento del
servidor, en `infra`.

| Repo | Rama propuesta | Issue |
| --- | --- | --- |
| `tlalli-infra` | `ci/issue-12-stack-dev` | infra#12 — aprovisionar servidor + stack dev |
| `atl-back` | `ci/issue-<N>-deploy-dev` | por crear — autodespliegue a desarrollo (backend) |
| `tonatiuh-front` | `ci/issue-<M>-deploy-dev` | por crear — autodespliegue a desarrollo (frontend) |
| `tlalli-infra` | `ci/issue-14-deploy-staging` | infra#14 — deploy a staging |
| `tlalli-infra` | `ci/issue-15-deploy-prod` | infra#15 — deploy a producción |

## Pendientes (decisiones abiertas)

1. **Rollback de un comando**: falta registrar automáticamente el SHA
   desplegado anterior y un job que lo restaure. Hoy el rollback es cambiar
   `IMAGE_TAG` y volver a desplegar (`infra#27`).
2. **El primer despliegue real a producción**, cuando se autorize. Staging ya
   recibe despliegues reales (con su smoke test en verde).
3. **Migraciones incrementales (fase 2)**: el runner del schema ya existe
   (`scripts/apply-schema.sh` en `tlalli-infra`): compara el hash de
   `01-init.sql` con el guardado en la base y, si cambió, la recrea **si no
   tiene datos**. Cuando producción tenga datos reales, ese runner tiene que
   pasar a aplicar scripts incrementales en
   `database/postgres/updates/NN-<nombre>.sql` en lugar de recrear la base
   (`infra#112`).
4. **Limpieza de ramas**: al promover una `rc` se borra; las ramas de
   feature cerradas también.

## Decisiones ya tomadas

| Decisión | Valor |
| --- | --- |
| Registry | **GHCR** (`ghcr.io/dolylanguagesorg/...`) |
| Modelo de desarrollo | un `docker-compose.dev.yml` central en `infra` que monta los otros dos repos |
| Puertos | 5701x dev, 5702x staging, 5703x producción, 5704x rehearsal |
| Aprobaciones | `prod` con 2 required reviewers y sin self-review; los demás, automáticos |
| `main` | 2 aprobaciones + code owner + **deployment de staging** en verde, sin bypass |
| `develop` | 1 aprobación, con bypass para el scrum master |
| Etiqueta de imagen | **SHA** para el backend (inmutable, la del rollback) y **versión** para el frontend |
