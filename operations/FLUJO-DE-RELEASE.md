# El flujo de release, de punta a punta

Este documento explica **cómo viaja un cambio desde un PR hasta producción**,
qué se hace automático y qué requiere una persona, y por qué hay cuatro
ambientes.

Es el mapa de referencia del proyecto: cuando algo no esté claro, se empieza
por aquí.

Todo lo que está descrito aquí **se ha ejecutado de verdad** al menos una
vez. Donde algo es manual, está dicho como manual.

---

## 1. El mapa de un vistazo

```
   PR de feature  ──►  develop  ──►  PR "chore(release)"  ──►  tag vX.Y.Z
   (1 aprobación)      (CI verde)     (merge automático)       + manifiesto
                                                                   │
                                                                   v
                                    rc-<app_version> en los 4 repos
                                    (una sola a la vez: el guard)
                                                                   │
             ┌─────────────────────────────────────────────────────┤
             v                                                     v
   REHEARSAL (simulación)                                  STAGING (preproducción)
   se despliega solo                                        se despliega SOLO si el
   smoke test 8/8                                           smoke de rehearsal pasó
             │                                                     │
             └──────────────────────► smoke test 8/8 ◄────────────┘
                                           │
                                           v
                              PR rc -> main  (2 aprobaciones + code owner
                              + gate de staging en verde)
                                           │
                                           v
                              cascada: PRs rc -> main en back y front
                                           │
                                           v
                              PRODUCCIÓN: se dispara a mano y lo aprueban
                              2 revisores (sin self-review)
```

**Lo importante de este mapa:** nada llega a producción sin haber pasado por
rehearsal **y** por staging. El gate de `main` lo impone GitHub de forma
nativa: si no hay un deployment exitoso del environment `staging` para ese
commit, el PR a `main` no se puede mergear.

---

## 2. La máquina de versionado: qué es `chore(release): v0.3.2`

Es el PR que `release-please` abre (o actualiza) **solo**, en cada
repositorio, cuando algo entra a `develop`.

### De dónde sale el número

`release-please` lee los mensajes de commit (Conventional Commits) de todo
lo que se fusionó a `develop` desde la última release y decide el salto:

| Tipo de commit | Salto | Ejemplo |
| --- | --- | --- |
| `fix: ...` | patch (0.3.1 → 0.3.2) | corrige un error |
| `feat: ...` | minor (0.3.2 → 0.4.0) | agrega algo |
| `feat!: ...` | major (0.4.0 → 1.0.0) | rompe la API |
| `docs:`, `chore:`, `ci:`, `test:` | no cuentan | no cambian el número |

La decisión se puede forzar con un commit `Release-As: 1.0.0` en el PR de
release: el número que digas es el que sale.

### Qué lleva dentro

- `package.json` / `version.txt`: la versión de **ese** repositorio.
- `CHANGELOG.md`: el resumen de lo que trae la versión.
- `versions.yml`: la fila de ese repositorio en el manifiesto (versión, tag
  y commit exacto).

### Cada cuánto sale

**En cada merge a `develop`.** No hay que pedirlo ni escribir nada: si hubo
un `fix`, sale `v0.3.2`; si hubo un `feat`, sale `v0.4.0`.

### Qué pasa al mergearlo

1. Se publica el **tag** `v0.3.2` y se guarda la GitHub Release como **Draft**
   (para promocionarla manualmente a *Pre-release* en staging o a *Release
   (`Latest`)* cuando quede estable en producción).
2. Se dispara `build-images` con ese tag: la imagen se construye **por
   architecturas** (`amd64` y `arm64`) y se publica en GHCR con dos
   etiquetas: el **SHA** del commit (inmutable, la que se despliega) y la
   **versión** (cómoda de leer).
3. Se dispara `sync-versions`: actualiza la fila de ese repositorio en
   `versions.yml` con versión, tag y commit, y abre un PR con ese cambio.

### Los manifiestos: `versions.yml` y `versions-site.yml`

Son **dos**, porque son **dos productos**: la aplicación y el sitio.

- `versions.yml` -> la **aplicación** (backend, frontend, infra, docs). Su
  versión única es `app_version`.
- `versions-site.yml` -> el **sitio** (la landing). Su versión única es
  `site_version`.

Cada repositorio versiona por su cuenta, y su manifiesto dice **exactamente
qué versión está publicada en él**:

```yaml
project: dolynation
app_version: 0.3.1        # la versión de la app (backend y frontend)
repositories:
  dolynation-atl-back:
    version: 0.3.1
    tag: v0.3.1
    commit: 6733505cfcd31c385d46dd587e263080be6334bf
  dolynation-tonatiuh-front:
    version: 0.3.1
    tag: v0.3.1
    commit: ca2f039cd01bb511e149dfa55c6256c3682fcceb
  dolynation-tlalli-infra:
    version: 0.3.3
    tag: v0.3.3
    commit: a7b11f9be540c569008e49d77c4a5bfc010e048f
  dolynation-ehecatl-docs:
    version: 0.1.4
    tag: v0.1.4
    commit: a91262a8d7b973abc641bf86f5d1014c420e2c3d
```

`app_version` es **la versión de la aplicación** y sigue a la más alta entre
backend y frontend (los dos componentes que ve el usuario). Infra y docs
versionan su propio software, pero no mandan en la versión de la app.

---

## 3. Las cuatro ramas y los tres ambientes

### Ramas

| Rama | Qué es | Quién entra |
| --- | --- | --- |
| `develop` | donde se trabaja | cualquier PR de feature |
| `rc-<app_version>` | la combinación de versiones candidata de la **app** | se corta al liberar |
| `site-rc-<site_version>` | la candidata del **sitio** | se corta al liberar el sitio |
| `main` | lo que está en producción | solo desde `develop` o una `rc` |
| `hotfix/*` | una urgencia en producción | directo a `main` |

La app y el sitio tienen **candidatas distintas** (`rc-` y `site-rc-`) y por
eso **guards distintos**: una rc no bloquea a la otra. Los dos carriles
tienen el mismo rigor.

### Ambientes

| Ambiente | Puertos | Se despliega | Para qué sirve |
| --- | --- | --- | --- |
| desarrollo | 57010-57013 | merge a `develop` | el día a día del equipo (app: 57010-57012, landing: 57013) |
| **rehearsal** | 57040-57043 | al empujar una `rc` | simulación: el tren completo sin tocar staging ni producción (landing: 57043) |
| **staging** | 57020-57023 | al empujar una `rc`, **después** de que rehearsal pase su smoke test | preproducción con datos de prueba (landing: 57023) |
| producción | 57030-57033 | **a mano**, con 2 revisores | usuarios reales (landing: 57033) |

Rehearsal y staging comparten el mismo `docker-compose.env.yml`; se
distinguen por `COMPOSE_PROJECT_NAME` y por los puertos. El servidor nunca
compila: baja imágenes de GHCR.

---

## 3-bis. El sitio: su propio ciclo

La **landing** (`dolynation-tetl-landing`) es un producto aparte: vive en
`dolynation.app` / `www` y la aplicación, en `play.`. Por eso tiene **su
propio ciclo de release**, con el mismo rigor que el de la app pero **en su
propio carril**.

```
develop ──PR + 5 checks + 1 aprobación──► merge (squash)
      │
      └──► release-please corta vX.Y.Z ──► tag + CHANGELOG + GitHub Release (Draft)
                    │
                    └──► versions-site.yml  (fila propia + site_version)
                          │  (app_version NO se mueve)
                          ▼
                    site-rc-<site_version>   ← la candidata DEL SITIO
                          │
        ┌─────────────────┴─────────────────┐
        ▼                                   ▼
   rehearsal-site                        staging-site
   (doly-site-rehearsal)                (doly-site-staging)
   smoke del sitio                       smoke del sitio
        └─────────────────┬─────────────────┘
                          ▼
                    PR site-rc -> main  (2 aprobaciones + code owner
                                         + gate de staging en verde)
                          │
                          ▼
                    producción: a mano, con 2 revisores
```

| Qué | Cómo |
| --- | --- |
| **Versionado** | El suyo: `site_version` en `versions-site.yml`. La `app_version` es la de la app y no se mueve. |
| **Manifiesto** | El suyo: `versions-site.yml`. Publicar el sitio **no toca** el manifiesto de la app. |
| **Ambiente de desarrollo** | Merge a `develop` → la landing avisa a `tlalli-infra` (`repository_dispatch`) y el infra despliega. Va **dentro de la VPN**: `dev.dolynation.app` → IP de túnel. |
| **Candidata** | `site-rc-<version>`: guard propio (una sola a la vez), build de la imagen, rehearsal, staging y **smoke test del sitio** (11 comprobaciones del contrato). |
| **Promoción a `main`** | PR `site-rc-*` → `main`: 2 aprobaciones + code owner + los 5 checks + el gate de staging. |
| **Producción** | **A mano**, con el workflow `deploy-site` (`environment: prod`, 2 revisores). |
| **Qué se despliega** | **Solo el sitio.** Su compose es aparte (`docker-compose.site.yml`): ni la base, ni el backend, ni el frontend se tocan. |

**Por qué el prefijo `site-`:** la rc de la app se llama `rc-<version>` y
la del sitio `site-rc-<version>`. Los workflows de la app escuchan `rc-*`,
así que el prefijo evita que la candidata del sitio les dispare el
despliegue de la aplicación. Y los guards de cada uno solo miran su carril:
**una rc no bloquea a la otra**.

**El smoke test va dentro del despliegue**: si el sitio no cumple su
contrato, el deploy falla, **no se despliega en staging y no se abre ningún
PR**. Es el mismo criterio que usa la app (su `smoke-test.sh`).

**Lo que sí comparten:** las mismas reglas de rama, los mismos checks, las
mismas aprobaciones y el mismo gate de staging.

## 4. La `rc`: una sola a la vez

La `rc-<app_version>` es la combinación de versiones que se va a promover.
Se corta en **los cuatro repositorios**, en el commit de la release
correspondiente (el del tag `vX.Y.Z`).

El **guard single-flight** (`release-guard`) revisa, en los cuatro repos,
que no exista otra `rc` con otro nombre. Si la hay, el workflow falla con un
mensaje claro y el despliegue no se dispara.

> Por qué importa: si hubiera dos rc a la vez, dos combinaciones distintas
> de versiones podrían llegar a producción sin que nadie lo notara.

El guard corre en el runner de GitHub (consulta las ramas públicas con
`git ls-remote`), sin SSH ni credenciales, y por eso funciona igual en los
cuatro repos, incluido el de documentación.

---

## 5. El ciclo de vida de la `rc`

La `rc` es **una candidata**, no una publicación. Entender eso evita la
confusión más común del flujo.

| Momento | Qué es la `rc` |
| --- | --- |
| Se corta (al liberar) | La combinación de versiones que se quiere **probar** |
| Se prueba | La que está corriendo en rehearsal y staging |
| Se promueve (PR a `main`) | La que **queda registrada** en `main` |
| Se publica | La que tú **decides** desplegar a producción (`deploy-prod`, a mano, con 2 revisores) |

**Fusionar el PR a `main` NO publica nada.** El deploy a producción es un acto
aparte: `deploy-prod` es `workflow_dispatch` y espera los 2 revisores del
environment `prod`. Eso significa que `main` puede recibir **varias
promociones seguidas** (0.4.0, luego 0.5.0, …) y que **la que llega a
producción sea la que tú elijas desplegar**, no la última.

### Reglas de la rama

| Regla | Alcance |
| --- | --- |
| No force-push | `rc-*` en los 4 repos |
| Historial lineal | `rc-*` en los 4 repos |
| **No se borra sin que lo haga el scrum master** | `rc-*` (regla `deletion` + bypass del SM) |

### Si la candidata se abandona

1. **Cierra el PR** a `main` (la rama puede quedarse).
2. **Borra la rama `rc-*`**: el PR se cierra solo y **se libera el slot** del
   single-flight para poder cortar la siguiente rc.

> **Borrar la rc no revierte nada**: el ambiente de staging sigue con la
> versión que tenía desplegada hasta el próximo deploy. Y los deployments
> registrados (los que satisfacen el gate de `main`) no desaparecen: son
> registros históricos.

### Cerrar o rechazar el PR a `main`

- **Request changes**: el PR sigue abierto y no se puede mergear hasta que se
  resuelva. La rc sigue ocupando el slot.
- **Cerrarlo**: la rc sigue existiendo (slot tomado) y `promote-rc` **vuelve a
  abrir el PR** en el siguiente push a la rc.
- **La cascada no se dispara** al cerrar: solo corre cuando el PR se
  **mergea**.

## 6. Qué pasa cuando se empuja la `rc`

Un solo push a `rc-0.3.1` dispara, en paralelo:

| Workflow | Qué hace |
| --- | --- |
| `release-guard` (en los 4 repos) | verifica que no haya otra rc |
| `build-images` (back y front) | construye la imagen (amd64 + arm64) y la publica en GHCR con el SHA y la versión |
| `deploy-rehearsal` (infra) | despliega el ambiente de simulación con las versiones del manifiesto |
| `promote-rc` (infra) | abre el PR `rc -> main` (no lo mergea) |
| `deploy-staging` (infra) | **espera** a que el smoke de rehearsal esté en verde y solo entonces despliega a staging |
| `smoke-test` (infra) | se dispara solo cuando un deploy terminó bien: 8 comprobaciones contra el ambiente |

El **smoke test** verifica, contra el ambiente recién desplegado:

1. que la versión desplegada sea la del manifiesto;
2. que la cabecera `X-App-Version` venga bien;
3. que el login devuelva un token;
4. que `GET /auth/me` responda con ese token;
5. que el frontend cargue;
6. que el proxy del frontend al backend funcione;
7. que el healthcheck de la base de datos responda;
8. que la versión declarada y la que reporta la app coincidan.

Si algo no cuadra, **el smoke falla** y el ambiente se queda con la versión
anterior: no se promueve nada.

---

## 7. Las cuatro formas de frenar una versión

1. **En el PR de release**: "Request changes" o cerrarlo. El bot lo vuelve
   a abrir en el siguiente push a `develop`; para detenerlo de verdad, un
   commit `Release-As: <otra-version>`.
2. **En el deploy**: si falla el healthcheck o el smoke, el ambiente se
   queda con la versión anterior y no se promueve.
3. **En el checklist de salida** ([`CHECKLIST-SALIDA-STAGING.md`](./CHECKLIST-SALIDA-STAGING.md)):
   una persona lo recorre y lo firma. Si algo no está bien, no se firma y no
   se abre el PR a `main`.
4. **En el PR a `main`**: 2 aprobaciones + code owner + el gate de staging.

Y el último freno, en producción: el environment `prod` tiene **2 revisores
y no permite auto-aprobación**. GitHub pausa el workflow antes de tocar el
servidor.

---

## 8. Quién puede hacer qué (las reglas del repo)

| Regla | Alcance |
| --- | --- |
| 1 aprobación + CI en verde | `develop` |
| Bypass del scrum master | **solo `develop`** (`can_bypass: always`) |
| 2 aprobaciones + code owner | `main` |
| Gate de staging en `main` | `main` (required deployment del environment `staging`) |
| Sin bypass | `main` (`can_bypass: never`) |
| 2 revisores, sin self-review | environment `prod` |
| No force-push, historial lineal | `rc-*` |
| No se borra sin el scrum master | `rc-*` (regla `deletion` + bypass del SM) |

El bypass de `develop` existe porque el scrum master es quien aprueba y
mergea; el de `main` **no** existe: los releases a producción se miran entre
dos.

### Quién es el dueño de qué

| Ámbito | Dueño |
| --- | --- |
| **El release train**: versionado automático, releases, `versions.yml`, promoción de la `rc` y los deploys que salen de ahí | **el scrum master** (mergea el PR de release con la cuenta que tiene el token de release-please) |
| **Cada entregable** | el **Responsable** de la columna homónima del [`cronograma.md`](../plan/cronograma.md) |
| **Los chores de versionado** (`chore(release)`, `chore(versions)`) | **el scrum master**, siempre |

Una issue sin assignee no es un detalle: es trabajo que nadie ve. Al abrir
una, hay que poner **assignee + `area:*` + `sprint-*`** (las plantillas solo
añaden `bug` o `enhancement`).

---

## 9. Rollback

El backend se despliega por **SHA**, que es inmutable. Para volver atrás:

```bash
# en el servidor, con ORG_DIR del ambiente
IMAGE_TAG=<sha-anterior> COMPOSE_PROJECT_NAME=doly-staging \
  DB_HOST_PORT=57020 BACKEND_HOST_PORT=57021 FRONTEND_HOST_PORT=57022 \
  bash /srv/doly/staging/dolynation-tlalli-infra/scripts/deploy-env.sh
```

El `deploy-env.sh` lee el manifiesto, baja esa imagen exacta y levanta el
stack. Como la imagen es inmutable, el rollback es exacto: no depende de que
"la versión 0.3.1" siga siendo la misma.

---

## 10. Lo que se hace automático y lo que no

| Paso | Automático | Quién decide |
| --- | --- | --- |
| Número de versión | sí | release-please, según los commits |
| PR de release | sí | release-please |
| Tag y GitHub Release (Draft) | sí | release-please, al mergear el PR (promoción manual a *Pre-release* / `Latest`) |
| Imagen en GHCR | sí | `build-images` (push a develop, rc o tag) |
| Manifiesto `versions.yml` | sí | `sync-versions` |
| **Schema de la base** | sí | `scripts/apply-schema.sh` (antes de levantar el backend; se detiene si la base tiene datos) |
| Despliegue a rehearsal | sí | al empujar la `rc` |
| Smoke test | sí | `workflow_run` tras cada deploy |
| Despliegue a staging | sí | al empujar la `rc`, si rehearsal pasó |
| PR `rc -> main` | sí (se abre) | **una persona lo mergea** |
| Aprobaciones de `main` | no | 2 revisores + code owner |
| Despliegue a producción | **no** | alguien lo dispara y lo aprueban 2 revisores |

---

## 10-bis. El schema viaja con el deploy

El schema de la base **no es un paso manual**: vive en **un solo archivo**
(`dolynation-tlalli-infra/database/postgres/01-init.sql`) y
`scripts/apply-schema.sh` lo aplica **en cada deploy**, antes de que arranque
el backend de la versión nueva.

El detalle está en
[`conventions/database.md`](../conventions/database.md) y en la
[discusión del repo de infra](https://github.com/DolyLanguagesORG/dolynation-tlalli-infra/discussions/169).

Lo que hay que saber para operar:

- **Si el deploy se detiene** con *"El schema cambió y la base tiene datos"*, no
  es un fallo: es el runner haciendo su trabajo. Hay que migrar a mano.
- En **rehearsal y staging** los datos son de prueba: se recrean sin
  preguntar. En **producción** nunca se borra nada.
- Cambiar el schema y desplegar son **la misma operación**: no hay paso
  forgotten que ejecutar con `psql`.

---

## 11. Si algo falla, dónde mirar

| Síntoma | Dónde |
| --- | --- |
| El PR de release no se mergea solo | el ruleset de `develop` pide 1 aprobación y el PR lo abre la misma cuenta: hay que aprobarlo con otra cuenta o usar el bypass del scrum master |
| "Permission denied (publickey)" en un deploy | el secret `DEPLOY_SSH_KEY` del environment no corresponde a la llave del servidor |
| "not found" al bajar una imagen | la imagen no se construyó: el `build-images` del commit del manifiesto no corrió o no se publicó |
| "exec format error" al arrancar | la imagen no es de la arquitectura del servidor (arm64): el build tiene que ser multi-arquitectura |
| El smoke test falla con URLs vacías | se disparó sin deploy: el smoke solo corre cuando el deploy terminó bien |
| El PR a `main` no se puede mergear | falta el deployment de staging de ese commit (gate nativo de GitHub) |

---

Ver también: `CI-CD-Y-VERSIONADO.md` (por qué así), `PLAN-DE-DESPLIEGUE.md`
(detalle de los ambientes) y
[`CHECKLIST-SALIDA-STAGING.md`](./CHECKLIST-SALIDA-STAGING.md) (la lista que
decide si el MVP está listo).
