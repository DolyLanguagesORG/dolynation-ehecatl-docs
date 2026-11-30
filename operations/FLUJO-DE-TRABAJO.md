# Flujo de trabajo del repositorio

Este documento es el mapa completo de cómo se trabaja en la organización
`DolyLanguagesORG` (repos separados de front, back, infra y docs): qué ramas
existen, cómo viaja una tarea desde el cronograma hasta producción, dónde se
registra el trabajo y qué reglas te bloquean.

Para el paso a paso de abrir un PR, ve a
[COMO-HACER-UN-PR.md](./COMO-HACER-UN-PR.md).

## El panorama en una imagen

```
   CRONOGRAMA                 PLANIFICACIÓN (GitHub)
   cronograma.md         ──►  issues  +  milestones  +  Project
   33 + 5 + 3, 5 sprints       │        │              │
   quién / cuándo                │        │              │
                                 │        │              │
                          ┌──────┴────────┴──────────────┴──────┐
                          │  Asignar → In Progress             │
                          │  Tarjeta en el Kanban              │
                          └──────┬─────────────────────────────┘
                                 │
                          ┌──────▼──────────┐
                          │  Rama de trabajo │  tipo/issue-<n>-...
                          │  + commits      │  validados por husky local
                          └──────┬──────────┘
                                 │
                          ┌──────▼──────────┐
                          │  PULL REQUEST    │  ← aquí va Closes #N
                          │  checks de CI    │
                          │  1 aprobación    │
                          └──────┬──────────┘
                                 │  squash
                          ┌──────▼──────────┐
                          │    develop      │  integración diaria
                          └──────┬──────────┘
                                 │  el bot mantiene el PR de release
                          ┌──────▼──────────┐
                          │ PR de release   │  chore(release): v0.x.y
                          │ auto-merge      │  (version + changelog)
                          └──────┬──────────┘
                                 │  se dispara
                          ┌──────▼──────────┐
                          │ release-please  │  tag + GitHub Release
                          │  v0.x.y         │
                          └─────────────────┘
```

> **Aprobaciones:** 1 en `develop` y en las ramas de trabajo; **2** en `main`.

## Las tres ramas

| Rama | Qué es | Recibe PR de | Qué pasa al mergear |
| --- | --- | --- | --- |
| `develop` | **Integración diaria.** Aquí vive el trabajo del día. | `tipo/issue-*` o el formato `<n>-<detalle>` | El bot actualiza el PR de release. |
| `main` | **Producción.** Estable entre releases. | Solo `develop` o `hotfix/*` | Se despliega a producción |
| `hotfix/*` | Corrección urgente sobre producción. | — | Sale de `main`, luego se lleva a `develop` |

`main` es la única que genera releases. Ese es el motivo de que esté tan
protegida: tocarla es un acto, no un merge rutinario.

`develop` recibe todo el trabajo y por eso es la que se abre y se cierra
constantemente. Nunca debe estar en un estado que no se pueda construir.

### Por qué `develop` es la rama por defecto

`develop` es la rama por defecto del repositorio, y `main` no lo es. Esto no es
un detalle menor: de la rama por defecto dependen cosas que **no funcionan si no
coincide con la rama de trabajo**.

| Depende de la default | Consecuencia |
| --- | --- |
| **Palabras clave de cierre** (`Closes`, `Fixes`, `Resolves`) | GitHub solo las interpreta si el PR apunta a la default. Con `main` como default, ningún PR a `develop` cerraba su issue. |
| **Enlaces issue ↔ PR** (sección *Development*, campo *Linked pull requests* del Project) | Con `main` como default no se creaban, y el campo quedaba siempre vacío. |
| **Workflows con `schedule` o `workflow_dispatch`** | Solo se activan si el archivo del workflow existe en la default. |

Por eso se invirtió. `develop` es el tronco real del proyecto: es donde se
integra el trabajo, donde siempre se puede construir y **donde se versiona**
(el workflow `release-please.yml` vive ahí y no depende de la default).

**El único costo:** el PR de release `develop` → `main` apunta a una rama que
ya no es la default, así que ahí la palabra clave se ignora. Ese PR debe usar
`Refs #N`, nunca `Closes #N`.

> ¿Por qué la convención de GitHub es que la default sea `main`? Porque su
> modelo de trabajo ([GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow))
> tiene **una sola rama**, que es a la vez la de trabajo y la de release. Ahí no
> hay conflicto. Este repositorio tiene dos ramas vivas, y la default tiene que
> ser la del trabajo.


## El viaje de una tarea

### 1. Sale del cronograma

El plan vive en [`cronograma.md`](../plan/cronograma.md). 33 entregables de producto, 5 tareas de plataforma y 3 migraciones, en 5 sprints,
del 5 de octubre al 10 de diciembre de 2026. Cada fila tiene: número, issue
asociado, descripción, responsable, fecha de inicio y fecha de entrega.

**El "Responsable" del cronograma es texto, no una asignación.** Es
documentación. Para que GitHub notifique a alguien, filter por persona o lo
muestre en el tablero, necesitas el campo **Assignee** del issue.

### 2. Se registra en GitHub

Cada tarea del cronograma tiene un issue. Los tres registros de planificación
se complementan, no se sustituyen:

| Dónde | Pregunta que responde | Ejemplo |
| --- | --- | --- |
| **Issue** | ¿Qué hay que hacer? | `#12` Ver detalle, comments,PRs |
| **Milestone** | ¿En qué sprint cae? | `Sprint 1: Infraestructura, Autenticación y Perfil` |
| **Project** | ¿Dónde va en el tiempo y en el flujo? | Kanban con Status y fechas |

Y dentro del issue, tres campos de clasificación:

| Campo | Qué es | Cuántos | Ejemplo |
| --- | --- | --- | --- |
| **Type** | Qué clase de cosa es. Lo define la organización, es cerrado. | exactamente 1 | `Task` · `Feature` |
| **Labels** | Etiquetas libres para filtrar. Dos ejes: cuándo y qué parte. | varias | `sprint-1`, `area:backend` |
| **Assignee** | Quién lo hace. Cuenta real de GitHub. | varias | `@XxjesusalbertoxX` |

**Type vs Labels.** El Type es uno solo y no lo inventas: en esta organización
hay `Task`, `Bug` y `Feature`. Las labels son muchas y las define el equipo.
La regla que se aplicó para los 33 issues:

- **`Feature`** → entrega una capacidad que el usuario puede ejercer
  (endpoints de negocio, vistas, componentes, servicios de dominio).
- **`Task`** → setup, infraestructura interna, pruebas, revisión,
  documentación y release.

**Labels.** Dos familias, dos ejes distintos:

| Familia | Eje | Valores |
| --- | --- | --- |
| `sprint-1` … `sprint-5` | **cuándo** | una por sprint |
| `area:*` | **qué parte del producto** | `backend` `frontend` `fullstack` `qa` `infra` `docs` |

Las labels sobreviven al cierre, así que sirven para buscar histórico:
`label:area:backend is:closed`.

### 3. Entra al tablero

El Project de la organización es
[DolyNation — Plan de Desarrollo](https://github.com/orgs/DolyLanguagesORG/projects/1).
Tiene tres vistas y un campo `Status` de cuatro valores:

```
Todo  ──►  In Progress  ──►  In Review  ──►  Done
```

El ciclo de una tarea, con lo que hay que hacer en cada paso:

| Estado | Qué está pasando | Qué haces |
| --- | --- | --- |
| `Todo` | Planificada, sin empezar | — |
| `In Progress` | Alguien ya está trabajando | Asignar, crear la rama |
| `In Review` | El PR está abierto | Esperar checks y aprobación |
| `Done` | Mergeada | El issue ya se cerró solo |

**El Status del Project y el estado open/closed del issue son cosas
distintas.** Puedes tener un issue cerrado con la tarjeta en `In Progress`
(tecnicamente posible, significa "hay que sincronizar el tablero"), o al
revés. Cuando merges el PR, el issue se cierra; **mover la tarjeta a `Done`
es manual**.

### 4. Se desarrolla

Rama nueva desde `develop`, commits, y el PR. Todo eso está detallado en
[COMO-HACER-UN-PR.md](./COMO-HACER-UN-PR.md).

Lo que conecta el PR con la planificación es la palabra `Closes #N` en el
cuerpo del PR. Al mergear en `develop`, el issue se cierra solo. Ese PR
apunta a la rama por defecto, que es lo que hace que la palabra funcione.

### 5. Se revisa a fin de sprint

Cada sprint cierra con una tarea de integración (por ejemplo los issues
**back#6**, **back#14** e **infra#3**): pruebas, corrección de bugs y merge a
`develop`. Ahí es donde se detecta lo que se rompió antes de llegar a `main`.

### 6. Se libera

`v1.0.0` es la entrega de cierre (issue **infra#4**). Consiste en mergear el PR
de `develop` a `main` y desplegar. El tag anotado y la GitHub Release ya se
publicaron en `develop`, cuando se mergeó el PR de release del bot.

## CODEOWNERS

**Qué es.** Un archivo (`.github/CODEOWNERS`) que dice qué persona debe
revisar qué archivos. Cuando abres un PR que toca esos archivos, GitHub pide
su revisión automáticamente, sin que nadie lo solicite a mano.

**Qué hay hoy.** Cada repositorio tiene su **propio** `.github/CODEOWNERS`
(ya no hay un CODEOWNERS único del monorepo). El default es el mismo en todos:

| Repo | Owner por defecto (`*`) | Rutas con owner propio |
| --- | --- | --- |
| `dolynation-atl-back` | `@XxjesusalbertoxX` `@AzaelG26` `@EliasGalarza333` | `src/common/`, `src/modules/ia/`, `src/app.module.ts`, `src/main.ts`, `src/database/`, `src/config/` → `@AzaelG26`; `src/modules/{auth,readings,users}/` → `@AzaelG26` `@EliasGalarza333` |
| `dolynation-tonatiuh-front` | `@XxjesusalbertoxX` `@y0ADQ1` | — |
| `dolynation-tlalli-infra` | `@XxjesusalbertoxX` `@AzaelG26` | `database/` → `@AzaelG26` |
| `dolynation-ehecatl-docs` | `@XxjesusalbertoxX` `@SebastianRdzC04` `@y0ADQ1` | — |

En todos los repos, `/.github/` lo revisa `@XxjesusalbertoxX` y, en el backend y
en el frontend, también `@EliasGalarza333` y `@y0ADQ1` respectivamente. Cada
ruta tiene **dos owners como mínimo**, para que ninguna PR se quede sin
*approving owner* cuando quien la hace es el único responsable de esa ruta.

**Lo importante: la revisión de otra persona sí es obligatoria.**

Los cuatro repositorios exigen **1 aprobación** en `develop` de cualquier
persona con acceso al repositorio, y que todos los comentarios del PR estén
resueltos. Los `CODEOWNERS` se **solicitan automáticamente**, pero **no son
obligatorios** (`require_code_owner_review: false`).

`main` **sí tiene ruleset**, y es el más estricto de los tres: pide **2
aprobaciones**, **exige** la revisión del code owner
(`require_code_owner_review: true`), solo admite **squash**, y añade el
**gate de staging**: GitHub no deja mergear a `main` sin un deployment
exitoso del environment `staging` para ese commit.

Además, `require_last_push_approval: true` garantiza que **quien abrió el PR
no pueda aprobarlo**: si haces un push nuevo, la aprobación anterior se
descarta (`dismiss_stale_reviews_on_push: true`).

En otras palabras:

| Pregunta | Respuesta |
| --- | --- |
| ¿GitHub pide revisión al owner? | Sí, automáticamente, como sugerencia |
| ¿El merge se bloquea sin aprobación? | **Sí** en `develop`: hace falta 1 aprobación. **También** en `main`: hacen falta 2, y además la del code owner |
| ¿A quién puede aprobar? | A cualquier persona con acceso al repositorio, **excepto quien abrió el PR** |
| ¿El owner tiene que aprobar? | En `develop`, no (se le avisa, pero no bloquea). En `main`, **sí**: `require_code_owner_review: true` |

**Por qué está configurado así.** Los `CODEOWNERS` mantienen **dos owners por
ruta**, así que siempre hay alguien del equipo que puede revisar la ruta
tocada, y se le avisa automáticamente. Pero la regla de *una aprobación de
otra persona* es la que garantiza que **nadie se apruebe a sí mismo** — ni
siquiera cuando es code owner de la ruta.

**Salvedad: sí hay un bypass actor.** Los rulesets de `develop` y de `rc-*`
declaran a `@XxjesusalbertoxX` como *bypass actor* con `bypass_mode: always`,
así que esa cuenta puede mergear sin aprobación ni checks. No es un
descuido: es lo que permite que la maquinaria de versionado (el bot de
release-please) pueda mergear sus propios PR de release, que de otro modo se
quedarían bloqueados esperando una aprobación. El resto del equipo no puede
saltarse nada. El ruleset de `main` **no** tiene bypass: los releases a
producción se miran entre dos.

### Los tres rulesets de cada repositorio

Hay **tres rulesets por repositorio** (y cuatro en el frontend, que tiene
además el de su carril de la PWA). La tabla se puede verificar con
`gh api repos/DolyLanguagesORG/<repo>/rulesets`:

| Ruleset | Alcance | Qué exige |
| --- | --- | --- |
| `proteccion develop` | `refs/heads/develop` | 1 aprobación, `require_code_owner_review: false`, `require_last_push_approval: true`, `dismiss_stale_reviews_on_push: true`, `required_review_thread_resolution: true`, solo squash, los checks del repo, sin borrado ni force-push, historial lineal. **Bypass: el scrum master.** |
| `proteccion main` | `refs/heads/main` | **2 aprobaciones**, `require_code_owner_review: true`, solo squash, los checks del repo, **gate de `staging`** (deployment requerido), sin borrado ni force-push, historial lineal. **Sin bypass.** |
| `proteccion rc-*` | `refs/heads/rc-*` | Sin borrado ni force-push, historial lineal. **Bypass: el scrum master** (para poder cortar y abandonar una candidata). |

> El ruleset de `main` en `dolynation-atl-back`, `dolynation-tonatiuh-front` y
> `dolynation-tlalli-infra` exige el deployment del environment `staging`.
> En `dolynation-ehecatl-docs` no lo exige: este repo no despliega nada.

**Estado.** Elías (soporte de backend) está incorporado como
`@EliasGalarza333`: owner por defecto en el backend y revisor de los módulos
`auth`, `readings` y `users`. Juan (`@y0ADQ1`) es owner del frontend y del
repositorio de documentación, donde valida el anteproyecto, el plan y las
convenciones.

## Dependencias entre issues

A veces dos tareas tienen un orden obligatorio. El caso real del proyecto:
**infra#4** (PR final a `main` y tag `v1.0.0`) está **bloqueado por back#18**
(pruebas de rendimiento y seguridad), **front#13** (usabilidad/responsivo),
**infra#3** (revisión final S1-S4) e **infra#7/#8** (versionado y cascada). No se
puede cerrar la entrega sin esas piezas.

Eso se registra con la relación *blocked by* y aparece en la sección
*Relationships* de ambos issues. GitHub también ofrece *relates to* para
tareas que se tocan sin depender.

**Dependencia no es lo mismo que subtarea:**

| | Subtarea (*sub-issue*) | Dependencia (*blocked by*) |
| --- | --- | --- |
| Relación | Contiene. Jerárquica. | Orden. Horizontal. |
| Pregunta | "¿De qué partes se compone?" | "¿Qué tiene que pasar antes?" |
| Uso | Dividir una tarea grande | Bloquear el avance |
| Ejemplo | `front#12 Panel admin` → `#A CRUD usuarios`, `#B CRUD reportes` | `infra#4` espera a `back#18`, `front#13` e `infra#3` |

## Releases y versionado

`release-please` corre en cada `push` a `develop`. El **título del PR** decide el
salto de versión (ver [conventions/versioning.md](../conventions/versioning.md)):

| Título del PR | Salto | Ejemplo |
| --- | --- | --- |
| `fix:` `refactor:` `chore:` `docs:` `ci:` `test:` `perf:` | patch | `v0.1.0` → `v0.1.1` |
| `feat:` | minor | `v0.1.0` → `v0.2.0` |
| `!` (breaking change) | major | `v0.1.0` → `v1.0.0` |

Esto significa que **el título del PR no es solo cosmético**: decide el número
de versión que se publica. `v1.0.0` requiere un `!` o un `feat` en el PR de
release.

## Hotfixes

Corrección urgente sobre producción:

```bash
git switch main
git switch -c hotfix/logo-roto
# ... commitea el fix mínimo ...
    gh pr create --base main --title "fix(ui): corrige el logo" --body "Refs #52"
```

Después de mergearlo en `main`, hay que devolverlo a `develop`, o el fix
desaparece en el siguiente merge:

```bash
git switch develop
git cherry-pick <sha-del-hotfix>
git push origin develop
```

## Qué reglas te bloquean, y cuáles no

Esto es lo que tienes que saber para no confiar de más en las herramientas.

**Bloquean de verdad** (configuración de GitHub, no se pueden saltar por
ninguna vía):

- los checks de CI del repo en verde
- **1** aprobación de otra persona (en `develop`), **2** en `main`
- la revisión del code owner (en `main`: `require_code_owner_review: true`)
- el deployment de `staging` en verde (en `main`: el gate)
- Toda conversación del PR resuelta
- Nada de force-push, nada de borrar ramas, nada de merge commits
- Solo squash-merge

**No bloquean** (dependen de que tú seas disciplinado):

| Regla | Por qué no se aplica |
| --- | --- |
| **Mensajes de commit** | Solo los valida el hook local de husky. **CI no los revisa.** Si commiteas con `--no-verify` o sin `npm ci`, entra basura. |
| **Scopes de commit** | El regex del CI no los valida contra la lista de `commits.md`. |
| **Idioma de los mensajes** | Nadie lo comprueba. La convención es **español** (ver [commits.md](../conventions/commits.md)); no hay check. |
| **CODEOWNERS** | En `develop` se solicitan automáticamente, pero **no son obligatorios** (`require_code_owner_review: false`). Lo que sí es obligatorio es **1 aprobación de otra persona**. En `main` **sí** son obligatorios. |
| **Que la rama esté al día** | `develop` no exige estar al día con la base. Puedes mergear con la rama atrasada. |
| **El checklist de la plantilla** | Es un recordatorio, no un gate. |

**Y dos advertencias concretas**: la protección de ramas vive en *rulesets*, y
el de `develop` **sí** declara un *bypass actor* (`@XxjesusalbertoxX`, con
`bypass_mode: always`) para que la maquinaria de versionado pueda mergear sus
propios PR de release. El resto del equipo no tiene atajos. Y el de `main`
**no tiene bypass**: los releases a producción se miran entre dos, y el gate
de `staging` tampoco se puede saltar.

## Dónde vive cada cosa

| Necesitas... | Ve a |
| --- | --- |
| Saber qué hacer hoy | [Project](https://github.com/orgs/DolyLanguagesORG/projects/1) → vista Kanban |
| Ver fechas y qué se solapa | Project → vista Timeline |
| Leer el detalle de una tarea | El issue |
| Ver el avance del día | El standup diario del equipo (Discussions / canal del equipo) |
| Ver el plan completo | [`cronograma.md`](../plan/cronograma.md) |
| Saber qué depende de qué y no perder fechas | [PLAN-Y-SEGUIMIENTO.md](../plan/PLAN-Y-SEGUIMIENTO.md) |
| Saber cómo se despliega cada entorno | [PLAN-DE-DESPLIEGUE.md](./PLAN-DE-DESPLIEGUE.md) |
| Saber cómo abrir un PR | [COMO-HACER-UN-PR.md](./COMO-HACER-UN-PR.md) |
| Reglas de ramas | [conventions/git-workflow.md](../conventions/git-workflow.md) |
| Reglas de commits | [conventions/commits.md](../conventions/commits.md) |
| Reglas de versionado | [conventions/versioning.md](../conventions/versioning.md) |
| Montar el entorno | [onboarding/setup.md](../onboarding/setup.md) |

## Documentos relacionados

- [COMO-HACER-UN-PR.md](./COMO-HACER-UN-PR.md) — el paso a paso
- [CONTRIBUTING.md](../CONTRIBUTING.md) — entrada rápida
- [cronograma.md](../plan/cronograma.md) — los 68 issues, los sprints y sus fechas
- [PLAN-DE-DESPLIEGUE.md](./PLAN-DE-DESPLIEGUE.md) — los entornos y el despliegue
- [conventions/](../conventions/README.md) — todas las convenciones
