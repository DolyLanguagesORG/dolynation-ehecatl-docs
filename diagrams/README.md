# Diagramas

Diagramas del proyecto (UML y arquitectura). Están escritos en **Mermaid**, que
GitHub **renderiza de forma nativa**: se ven en el propio archivo, sin plugins,
sin exportar imágenes y sin que se rompan al cambiar el diagrama.

## Contenido

| Archivo | Tema |
| --- | --- |
| [Arquitectura](./diagrama-de-arquitectura.md) | Arquitectura del sistema (`v2.x`): 5 repositorios, **19 módulos** backend, BFF/PWA y servicios externos |
| [Actores y casos de uso](./diagrama-de-actores.md) | Actores, casos de uso del estudiante y servicios externos |
| [Entidad-relación (DER)](./diagrama-de-ER%28Entidad-Relacion%29.md) | Las **24 tablas vigentes** (301 columnas), sus claves y relaciones |
| [Secuencia — flujo principal](./diagrama-de-secuencia.md) | Generación, vocabulario/audio y evaluación |
| [Secuencia — autenticación y seguridad](./diagrama-de-secuencia-de-securidad.md) | Login, MFA TOTP, recuperación multi-canal, CSRF en BFF, cookies `HttpOnly` y revocación por dispositivo |
| [Diccionario de datos](./diccionario-de-datos.md) | Tipos, restricciones y descripción de columnas (**24 tablas activas**) |

## Convenciones

- Un archivo por diagrama, en `kebab-case`, con el diagrama dentro de una valla
  ` ```mermaid `.
- Todo diagrama se escribe en **Mermaid** para que se renderice solo en GitHub.
  Si necesitas el mismo diagrama fuera de GitHub, se exporta a PNG/SVG y se
  guarda junto al `.md` con el mismo nombre.
- Cada diagrama lleva arriba su título, una frase de qué muestra y una nota de
  **estado** (qué está implementado y qué es el flujo objetivo pendiente), para
  que no se lea como si todo existiera ya.
- El bloque `---` de configuración de Mermaid (por ejemplo `layout: fixed`) va
  al principio del diagrama, dentro de la valla.
- **No uses `;` dentro de los textos** de los diagramas de secuencia, ni lo
  escribas como entidad HTML (`&#59;`). GitHub decodifica las entidades del
  bloque antes de pasarlo a Mermaid, y el `;` resultante corta la gramática y
  deja el diagrama en error ("Unable to render rich display"). Usa comas o
  guiones.
- Antes de subir un diagrama nuevo, comprueba que parsea. Si no hay forma de
  probarlo, revisa que no tenga `;` ni caracteres poco habituales.
- Referencia los diagramas desde el documento correspondiente con un enlace
  relativo.
- Mantén el ER y el diccionario alineados con
  [`../architecture/data-model.md`](../architecture/data-model.md) y con el
  schema de `dolynation-tlalli-infra`.
