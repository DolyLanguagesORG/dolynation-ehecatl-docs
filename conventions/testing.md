# Testing

El backend usa Jest con ts-jest. Hay dos tipos de tests:

## Unit tests (co-localizados)

- Archivos: `*.spec.ts` junto al código que prueban.
- Corren con `npm run test` o `npm run test:watch`.
- Configuración: [`jest.config.ts`](https://github.com/DolyLanguagesORG/dolynation-atl-back/blob/develop/jest.config.ts).

Ejemplos actuales:

- [`src/common/errors/error-codes.spec.ts`](https://github.com/DolyLanguagesORG/dolynation-atl-back/blob/develop/src/common/errors/error-codes.spec.ts) —
  verifica que **cada** código del catálogo tiene `code`, `status` y `message`.
- [`src/common/errors/all-exceptions.filter.spec.ts`](https://github.com/DolyLanguagesORG/dolynation-atl-back/blob/develop/src/common/errors/all-exceptions.filter.spec.ts) —
  verifica que el filtro **no leak** mensajes internos (SQL, secrets, paths)
  en respuestas de error.
- `src/modules/auth/auth.service.spec.ts`, etc.

## E2E tests (en `test/`)

- Archivos: `*.e2e-spec.ts` en [`test/`](https://github.com/DolyLanguagesORG/dolynation-atl-back/blob/develop/test/).
- Corren con `npm run test:e2e` (config: [`test/jest-e2e.json`](https://github.com/DolyLanguagesORG/dolynation-atl-back/blob/develop/test/jest-e2e.json)).
- Construyen `AppModule` completo y verifican el comportamiento end-to-end
  (HTTP request → respuesta).

Tests de regresión críticos (NO romper):

- [`openapi-envelope.e2e-spec.ts`](https://github.com/DolyLanguagesORG/dolynation-atl-back/blob/develop/test/openapi-envelope.e2e-spec.ts) —
  cada respuesta 2xx debe usar el patrón `allOf` con `ApiSuccessEnvelopeDto`.
- [`openapi-response-coverage.e2e-spec.ts`](https://github.com/DolyLanguagesORG/dolynation-atl-back/blob/develop/test/openapi-response-coverage.e2e-spec.ts) —
  cada respuesta 2xx debe tener schema real (no placeholders), y cada
  `$ref` debe resolver en `components.schemas`.
- [`bootstrap-ordering.e2e-spec.ts`](https://github.com/DolyLanguagesORG/dolynation-atl-back/blob/develop/test/bootstrap-ordering.e2e-spec.ts) —
  verifica que `setGlobalPrefix` corre antes que `createDocument`
  (regresión del bug que rompía `/docs` en producción).
- [`openapi-schema.e2e-spec.ts`](https://github.com/DolyLanguagesORG/dolynation-atl-back/blob/develop/test/openapi-schema.e2e-spec.ts),
  [`readings-request-body.e2e-spec.ts`](https://github.com/DolyLanguagesORG/dolynation-atl-back/blob/develop/test/readings-request-body.e2e-spec.ts) —
  contratos específicos.

## Qué testear

✅ **SÍ**:

- Lógica de catálogo de errores (cada `ErrorCode` mapea a status correcto).
- Filtro de excepciones (incluyendo el caso de no-leak de mensajes internos).
- Parsers, formateadores, validadores custom.
- Servicios con decisiones de negocio (e.g. `ReadingsService`).
- Contratos HTTP completos (e2e).

❌ **NO**:

- Wrappers triviales alrededor de una sola llamada a la BD.
- DTOs sin lógica.
- Constantes y enums.
- Configuración de módulos de NestJS (es boilerplate del framework).

## Política por tipo de cambio

| Tipo de cambio            | Test requerido                                              |
| ------------------------- | ----------------------------------------------------------- |
| `feat`                    | Al menos un test que **falle** sin el cambio                 |
| `fix`                     | Un test que reproduce el bug + verifica el fix               |
| `refactor`                | Tests existentes deben seguir pasando sin modificación      |
| `docs`                    | Ninguno                                                     |
| `chore` (deps, build)     | Verificar que `npm run verify` pasa                         |
| `feat` que añade endpoint | Unit + e2e con `supertest`                                  |

## Cobertura

### Backend: sí hay umbral, y es de 70 %

El backend **sí** exige un mínimo de cobertura, y lo hace el propio Jest:
`jest.config.ts` declara

```ts
coverageThreshold: {
  global: {
    lines: 70,
    statements: 70,
  },
},
```

`npm run test:cov` (`jest --coverage`) corre las unitarias **y verifica el
umbral**: si la cobertura baja del 70 % de líneas o de sentencias, el
comando sale con error y el CI (`unit-and-static`, en `ci-backend.yml`) se
queda en rojo. El umbral aplica solo a `src/`: quedan fuera `main.ts` y los
propios `*.spec.ts`.

> Los umbrales sugeridos en la plantilla (`70 %` de statements, branches y
> functions; `75 %` de lines) **no son los que se aplican**: los que valen
> son los de `jest.config.ts`, y son `70 %` de líneas y de sentencias.

### Frontend: se mide y se publica, todavía no bloquea

El frontend (`dolynation-tonatiuh-front`) **no** tiene umbral. Su
`jest.config.mjs` define qué se mide (`collectCoverageFrom`, limitado a
`src/lib`, `src/context`, los componentes de `auth` y `study` y los hooks de
`use-*` de `src/app`), y el job `unit` de `ci-frontend.yml` publica el
resultado: imprime el resumen en el log y sube el artefacto
`frontend-coverage` con 14 días de retención.

La cobertura medida es hoy de **67.25 % de sentencias y 68.67 % de
líneas**: por debajo del 70 % que exige el backend. Por eso el frontend
**mide y publica, pero no bloquea** — un umbral del 70 % dejaría el CI en
rojo de inmediato. Medir es el paso previo a poder exigirlo.

Los dos repositorios publican su cobertura, pero cada uno con su regla:

| | Cómo se mide | Umbral | Artefacto | Retención |
| --- | --- | --- | --- | --- |
| Backend | `npm run test:cov` | **70 %** de líneas y sentencias (bloquea) | `backend-coverage` | 7 días |
| Frontend | `npm test -- --coverage` | Ninguno (mide y publica) | `frontend-coverage` | 14 días |

El plan completo de pruebas (tipos, herramientas, criterios de entrada y
salida y responsables) está en
[`plan/PLAN-DE-PRUEBAS.md`](../plan/PLAN-DE-PRUEBAS.md).

## Mocks

- Para Drizzle / pg, mockear el provider `DRIZZLE` con un objeto que
  expone las mismas funciones (`.select()`, `.insert()`, etc.).
- Para HTTP en e2e, no mockear — usar `supertest` contra
  `app.getHttpServer()`.
- Para providers externos de IA (`MiniMax-M3`), mockear la interfaz `AIProvider`
  (`src/modules/ia/providers/ai-provider.interface.ts`).

## Helpers y fixtures

Si un test necesita datos, prefiere factories locales al inicio del archivo:

```ts
const makeUser = (overrides: Partial<User> = {}): User => ({
  id: '1',
  email: 'a@b.com',
  ...overrides,
});
```

No compartas fixtures globales entre specs — los tests deben poder correr
aislados.