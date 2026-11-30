# El tour de la app: el recorrido guiado de dentro

> **Estado**: implementado en `develop` (PRs #219, #221 y #223).
>
> **Issue con el detalle**: [`front#114`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/issues/114)
> **Dónde vive**: `src/components/tour/` del frontend
> **Versión**: entra en la **v1** (sale en la `1.0.0`), no en la v2

---

## 1. Qué queremos (el propósito)

Que quien llega por primera vez a DolyNation **se entere de cómo se usa**, sin
tener que adivinar el orden (elegir plan → idiomas → categorías → generar) ni
tener que buscar un manual que no existe.

Un **recorrido guiado** (un "tour"): una tarjeta que va señalando la pantalla
mientras te explica qué hay ahí y qué se puede hacer. Es lo que hacen Duolingo,
Linear o Notion, y es la diferencia entre "una app que hay que descubrir" y
"una app que te enseña a usarla".

## 2. Qué es esto exactamente (tres cosas)

| | Qué es | Qué aporta |
| --- | --- | --- |
| **1. El motor** | Un motor de recorridos: ancla un elemento, lo ilumina, avanza por los pasos, devuelve el foco | La infraestructura (que es lo difícil) |
| **2. Los recorridos** | Cinco recorridos con su guion, en los cuatro idiomas de la interfaz | El contenido (que es lo que se lee) |
| **3. La entrada** | Un botón `?` en la cabecera, una tarjeta en el perfil y un modal de bienvenida la primera vez | Que se pueda repetir cuando haga falta |

> **Un tour único de 30 pasos no funciona.** El recorrido de "leer una
> lectura" no tiene sentido si no tienes una lectura; el del perfil no
> tiene sentido si no has configurado nada. Por eso son **modulares**: el
> hub deja elegir **qué** quieres aprender, y cada recorrido dura lo que debe.

## 3. La arquitectura

### El motor (`src/components/tour/`)

| Fichero | Qué hace |
| --- | --- |
| `tour-types.ts` | Los tipos: pasos, recorridos, el contexto real del usuario |
| `tour-storage.ts` | La memoria (`localStorage`, versionada) |
| `use-tour-anchor.ts` | Resuelve el ancla de un paso y la sigue al hacer scroll |
| `tour-engine.tsx` | El estado, la navegación de pasos, el foco y el evento de medición |
| `tour-overlay.tsx` | El velo con el hueco y la tarjeta flotante |
| `tour-dialog.tsx` | El diálogo base (sobre `<dialog>` nativo) |
| `tour-hub-dialog.tsx` | El hub: la lista de recorridos |
| `tour-welcome-dialog.tsx` | El modal de la primera vez |
| `tour-definitions.ts` | **El contenido**: los cinco recorridos y sus anclas |
| `tour-root.tsx` | Monta el motor con el diccionario y la sesión |

### Las decisiones que importan

**El motor es propio, no una librería.** El repositorio no tiene `driver.js`,
`joyride` ni `shepherd`, y `flowbite-react` no trae un "Tour". Meter una
dependencia para esto añadiría peso al bundle de una PWA que tiene que
funcionar sin red. El motor son ~700 líneas y usa las piezas que ya tenía la
casa (`Button`, `Heading`, `Text`, `Eyebrow`).

**El velo es un recuadro con un `box-shadow` enorme**
(`0 0 0 9999px`), no una máscara SVG: es más barato y no depende del
navegador.

**La accesibilidad no es un extra.** La app se marca `inert` mientras el
recorrido está en marcha (el contenido no recibe el foco ni el clic, y los
lectores de pantalla solo leen la tarjeta), la tarjeta es un
`role="dialog"` con `aria-modal`, el foco entra en ella, queda atrapado
dentro y **vuelve al botón que lo abrió** al terminar.

**Un paso que no encuentra su ancla se salta, no rompe.** El ancla se busca
con reintentos (el elemento puede pintarse tarde) y, si no aparece, el paso
se salta y el recorrido sigue. Solo un paso marcado `required` aborta el
recorrido entero.

**Las anclas se comprueban, no se confían.** Los elementos se marcan con
`data-tour="<id>"` y el test `tour-definitions.test.ts` recorre `src/`,
recoge todos los `data-tour` y todos los `id` que hay en el código, y **falla
si un recorrido apunta a algo que no existe**. Un `data-tour` mal escrito
se descubre en la CI, no en producción (donde el paso simplemente se salta).

**El candado de navegación y el `top layer`.** El candado de la app abre su
diálogo con `showModal()`, que es el *top layer* nativo: mientras está
abierto, el resto del documento queda inerte. Por eso el motor no arranca un
recorrido con un candado activo, el `Escape` del recorrido no actúa si hay
un `<dialog>` abierto (si no, un solo `Escape` cerraría los dos) y el hub
**se cierra antes** de arrancar el recorrido.

## 4. Los seis recorridos

| Recorrido | Dónde vive | Qué enseña |
| --- | --- | --- |
| **Primeros pasos** | `/` | El menú, la racha, la generación rápida, las lecturas, el glosario y el perfil |
| **Crear una lectura** | `/generate` | El idioma meta, los dominios temáticos, la complejidad, la longitud y el botón de generar |
| **Mis lecturas** | `/readings` | La lista, los filtros, crear otra y borrar (con el aviso de que borrar no devuelve la cuota) |
| **Leer y evaluar** | `/readings/:id` | La barra, el texto, el glosario de la lectura, la descarga sin conexión, y **qué te pide la evaluación y cómo te califica** |
| **Tu perfil y tu plan** | `/profile` | El expediente, el calendario de racha, las preferencias y la suscripción |
| **Tu glosario** | `/glossary` | Los contadores, los filtros, el buscador y las entradas |

El primero es el que se ofrece **solo la primera vez** (el modal de
bienvenida). Los demás se invocan desde el hub.

## 5. Las tres preguntas de la issue, respondidas

**¿Dónde vive?** En las dos: un **modal de bienvenida** la primera vez y un
**botón `?`** en la cabecera (y una tarjeta en el perfil) siempre. Nadie
tiene que acordarse de dónde estaba el tutorial.

**¿Textos estáticos o dinámicos?** Estáticos, en los cuatro idiomas de la
interfaz (`src/i18n/locales/*.json`), pero **con una capa dinámica encima**:
el `body` de un paso puede ser una **función del estado real** (con cero
lecturas se explica otra cosa) y un paso puede tener una condición (`when`)
según el estado (el de la evaluación solo aparece si la lectura sigue sin
evaluarse).

**¿Se mide?** Sí, pero sin infraestructura nueva. El motor emite un
`CustomEvent("doly:tour")` en `window` con los momentos `start`, `step`,
`complete`, `skip` y `abort`. Hoy la app no tiene analítica, así que el
evento queda listo para enchufar Plausible o PostHog sin tocar el motor.

## 6. La memoria

El estado vive en `localStorage` (`doly.tour.v1`) y **no** en el backend:

1. No es dato del usuario: no tiene que ver con su cuenta, su plan ni su
   historial (y una migración de schema en este proyecto es SQL escrito a
   mano).
2. El recorrido tiene que funcionar **sin red**: es justo el caso de la PWA
   (leer en el avión).
3. No lleva datos personales: solo el id del tour y un estado.

La **versión** del contenido es lo que permite que el recorrido vuelva a
ofrecerse: si el guion cambia (versión 2), se vuelve a ofrecer, porque el
texto nuevo merece otra vuelta.

## 7. Cómo se añade un recorrido

1. Añadir el guion al diccionario (`src/i18n/locales/*.json`, los cuatro
   idiomas) en `tour.tours.<id>`.
2. Declarar el recorrido en `tour-definitions.ts` con sus pasos: el
   `target` (el selector del ancla), el `title`, el `body` y, si hace falta,
   el `when`.
3. Marcar el elemento que se resalta con `data-tour="<id>"`.
4. Añadir el `id` a `TOUR_IDS` (`tour-types.ts`) y su icono al hub
   (`tour-hub-dialog.tsx`).
5. Si el recorrido necesita una pantalla que cargue datos, avisar con
   `useTourHost("<id>", isReady)`: esa llamada es la que hace que el
   recorrido **se enseñe solo** la primera vez que la persona llega a la
   pantalla (y la que lo arranca cuando llega desde el hub).
6. Si el texto depende de lo que la persona tiene, el `body` del paso es
   una **función** del estado real (y la pantalla publica los recuentos
   con `useTourRunContext`).

El test de las anclas se encarga de que el paso 3 no se olvide, y el
simulador de las pruebas (`e2e/support/mock-api.ts`) de que un recorrido
nuevo no aparezca solo en todas las pruebas.

## 8. El proceso de las ramas

PRs con **squash** contra `develop` (nunca a `main`):

| PR | Qué |
| --- | --- |
| [`#219`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/pull/219) | El motor (tipos, memoria, motor, velo) y el recorrido de primeros pasos |
| [`#221`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/pull/221) | Los otros cuatro recorridos, sus anclas y sus textos |
| [`#223`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/pull/223) | El hub, el botón `?`, el modal de bienvenida y las pruebas de extremo a extremo |
| [`#224`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/pull/224) | El contenido exacto (los textos que mentían, los criterios de la evaluación y el recorrido de «Mis lecturas») |
| [`#226`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/pull/226) | El botón flotante y la entrada «Ayuda» del menú |
| [`#228`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/pull/228) | Los recorridos de primera vez, uno por pantalla |

## 9. Lo que NO se hace (todavía)

- **No hay analítica**: el evento existe, pero no hay a quién mandárselo.
- **No hay recorrido de "amigos"**: el módulo existe (`front#115`), pero su
  recorrido no se ha escrito. Cuando se escriba, será un séptimo `TourId`.
- **El recorrido de "crear una lectura" se lanza al llegar a la pantalla**,
  que es justo cuando la persona va a crear una. Si molesta, se puede
  cambiar a "después de la primera lectura creada" (es una línea).
- **No se toca el carril de la PWA**: el tour es una capa de UI y entra en la
  v1. Cuando la PWA se integre, el tour viajará con ella (y además valdrá
  **sin conexión**: es local entero).

## Referencias

- La issue: [`front#114`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/issues/114)
- El código: [`src/components/tour/`](https://github.com/DolyLanguagesORG/dolynation-tonatiuh-front/tree/develop/src/components/tour)
- El plan hermano: [`PLAN-PWA-OFFLINE.md`](./PLAN-PWA-OFFLINE.md)
