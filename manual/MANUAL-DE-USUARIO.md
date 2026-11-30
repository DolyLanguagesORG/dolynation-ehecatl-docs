# Manual de usuario — DolyNation

Guía para usar DolyNation **`v2.3.0`** (`staging` y próxima liberación), paso a paso y con capturas: desde crear tu
cuenta hasta activar verificación en dos pasos (MFA), controlar dispositivos,
leer incluso sin conexión (PWA), consultar palabras, evaluar tu comprensión,
estudiar con amigos y administrar la plataforma.

> **Cómo leer las capturas:** los recuadros rojos con número señalan los
> botones o campos de los que habla el texto. El número de la captura coincide
> con el de la lista que la acompaña.
>
> **Nota:** las capturas base se tomaron de `v1.0.0` con datos de ejemplo (la
> estudiante *Ana Torres*, su amigo *Carlos López* y una cuenta de
> administración) y el manual incorpora además las funciones vigentes en
> **`v2.3.0`** (recuperación multi-canal por correo/pregunta/SMS/llamada, MFA
> TOTP, multisesiones por dispositivo, modo PWA sin conexión, recorridos guiados
> y acceso a `staging`). Ningún nombre, correo ni lectura es real.

## Contenido

1. [Primeros pasos en 5 minutos](#1-primeros-pasos-en-5-minutos)
2. [Qué es DolyNation](#2-qué-es-dolynation)
3. [Crear cuenta e iniciar sesión](#3-crear-cuenta-e-iniciar-sesión)
4. [Configuración inicial: plan y preferencias](#4-configuración-inicial-plan-y-preferencias)
5. [Pantalla de inicio](#5-pantalla-de-inicio)
6. [Generar una lectura](#6-generar-una-lectura)
7. [Leer y consultar el diccionario contextual](#7-leer-y-consultar-el-diccionario-contextual)
8. [Glosario personal](#8-glosario-personal)
9. [Evaluación de comprensión](#9-evaluación-de-comprensión)
10. [Mis lecturas](#10-mis-lecturas)
11. [Perfil, preferencias, plan y seguridad](#11-perfil-preferencias-plan-y-seguridad)
12. [Amigos y rachas compartidas](#12-amigos-y-rachas-compartidas)
13. [Administración](#13-administración)
14. [Modo sin conexión e instalación como app (PWA)](#14-modo-sin-conexión-e-instalación-como-app-pwa)
15. [Ayuda y recorridos guiados](#15-ayuda-y-recorridos-guiados)
16. [Acceso al ambiente de demostración (`staging`)](#16-acceso-al-ambiente-de-demostración-staging)
17. [Problemas comunes](#17-problemas-comunes)
18. [Glosario de términos](#18-glosario-de-términos)

---

## 1. Primeros pasos en 5 minutos

Si solo quieres empezar, sigue estos pasos. Cada uno enlaza a su sección por si
necesitas más detalle.

| Paso | Qué haces | Dónde |
| --- | --- | --- |
| 1 | Crea tu cuenta con tu correo | [Crear cuenta](#crear-una-cuenta) |
| 2 | Abre el enlace que te llega por correo | [Verificar el correo](#verificar-el-correo) |
| 3 | Elige un plan (hay uno gratuito) | [Elegir un plan](#elegir-un-plan) |
| 4 | Marca el idioma que quieres practicar y escribe 3 temas que te gusten | [Preferencias](#configurar-tus-preferencias-de-estudio) |
| 5 | Pulsa **Nueva lectura** y luego **Generar y comenzar lectura** | [Generar una lectura](#6-generar-una-lectura) |
| 6 | Lee el texto; si no entiendes una palabra, haz clic en ella y pide la explicación | [Consultar una palabra](#consultar-una-palabra-o-frase) |
| 7 | Escribe un resumen de lo que entendiste y envíalo | [Evaluación](#9-evaluación-de-comprensión) |
| 8 | Revisa tu calificación y la retroalimentación | [Resultado](#ver-el-resultado) |

Repite del paso 5 al 8 cada día para mantener tu **racha**.

## 2. Qué es DolyNation

DolyNation es una plataforma para mejorar tu **comprensión lectora en otro
idioma**: inglés, francés, italiano o español. Funciona así:

```text
 1. Generar lectura  →  2. Leer y consultar palabras  →  3. Escribir resumen  →  4. Ver resultado
        (IA)                 (diccionario contextual)          (en el idioma)          (calificación)
```

- **La IA escribe lecturas a tu medida**, del tema, nivel y largo que elijas.
- **Si no entiendes una palabra**, la plataforma te la explica *según el texto
  que estás leyendo*, no con una definición genérica.
- **Al terminar escribes un resumen** y la IA te dice cuánto comprendiste.
- **Cada día que lees suma a tu racha**, y puedes practicar junto con amigos.

### Qué necesitas

- Un navegador actualizado (Chrome, Edge, Firefox o Safari) en computadora,
  tableta o celular.
- Un correo electrónico al que tengas acceso.
- Para escuchar la pronunciación, bocinas o audífonos.

## 3. Crear cuenta e iniciar sesión

### Iniciar sesión

![Pantalla de inicio de sesión](../assets/capturas/manual/01-inicio-de-sesion.png)

1. Escribe tu **correo**.
2. Escribe tu **contraseña**. El ícono del ojo la muestra u oculta.
3. Pulsa **Iniciar sesión en DolyNation**.
4. Si la plataforma lo tiene activado, también puedes entrar con tu cuenta de
   **Google** o **Microsoft**, sin crear contraseña.
5. **Regístrate aquí** si todavía no tienes cuenta.
6. **¿Olvidaste tu contraseña?** si no la recuerdas.

Marca **Mantener sesión activa en este dispositivo** solo en tu propio equipo.
En una computadora compartida déjalo sin marcar.

> **Si tienes activada la verificación en dos pasos (MFA):** después de iniciar
> sesión con tu correo o con **Google** / **Microsoft**, aparecerá la pantalla
> **Verificación en dos pasos** para escribir tu código temporal de 6 dígitos
> (TOTP) o uno de tus **códigos de respaldo**. Consulta cómo configurarlo en
> [Seguridad de la cuenta: autenticación en dos pasos (MFA)](#seguridad-de-la-cuenta-autenticación-en-dos-pasos-mfa).

### Recuperar la contraseña

![Restablecer la contraseña](../assets/capturas/manual/02-recuperar-contrasena.png)

En `/forgot-password` cuentas con **4 canales** para recuperar tu acceso:

1. **Correo electrónico (opción por defecto):** escribe tu correo y pulsa
   **Enviar enlace de recuperación**. Te llega un enlace que vale **60 minutos
   y se usa una sola vez**.
2. **Pregunta secreta:** elige la pestaña **Pregunta secreta**, consulta los
   métodos de tu correo, responde tu pregunta configurada y define una nueva
   contraseña.
3. **SMS:** elige **SMS**, solicita el código de **6 dígitos** (en desarrollo
   con proveedor `mock` verás el código en un aviso de prueba) y valídalo para
   ir directamente a `/reset-password`.
4. **Llamada telefónica:** elige **Llamada** para recibir el código por voz y
   continuar a `/reset-password`.

Al confirmar tu nueva contraseña en cualquiera de los 4 canales, todas tus
sesiones activas anteriores se cierran automáticamente por seguridad.

### Crear una cuenta

![Formulario de registro](../assets/capturas/manual/03-registro.png)

El registro tiene 4 pasos, que ves arriba: **Datos → Verificar → Plan →
Preferencias**. En el paso 1:

- Escribe tu **nombre** (los apellidos son opcionales) y tu **correo**.
- Crea una **contraseña de al menos 8 caracteres con un número y un
  símbolo**. La barra de abajo te indica si ya es suficientemente segura.
- Acepta los **Términos de Servicio** y la **Política de privacidad**.
- Pulsa **Crear cuenta y comenzar**.

### Verificar el correo

![Verificación del correo](../assets/capturas/manual/04-verificar-correo.png)

Te enviamos un correo con un enlace de confirmación. Ábrelo desde el mismo
dispositivo y tu cuenta quedará activa.

1. Si no ves el correo en unos minutos, revisa **spam** o **promociones** y
   pulsa **Reenviar correo de verificación**.

Si escribiste mal tu correo, usa **¿Correo incorrecto? Usar otra cuenta** y
regístrate de nuevo.

## 4. Configuración inicial: plan y preferencias

### Elegir un plan

![Selección del plan](../assets/capturas/manual/05-seleccion-de-plan.png)

El plan define cuántos idiomas, temas, lecturas y explicaciones puedes usar al
día:

| Plan | Idiomas a la vez | Temas (categorías) | Lecturas al día | Explicaciones de IA al día |
| --- | --- | --- | --- | --- |
| **Dolly** (gratis) | 1 | Hasta 10 | 10 | 30 |
| **Dolly Plus** | 2 | Hasta 25 | 20 | 80 |
| **Dolly Pro** | 4 | Ilimitados | Ilimitadas | Ilimitadas |

1. Haz clic en la tarjeta del plan que quieras.
2. Pulsa **Confirmar plan y configurar preferencias**.

Los planes de pago se pagan con un formulario de pago seguro. Según cómo esté
configurada la plataforma, el cambio también puede quedar como **solicitud**
que revisa la administración antes de activarse (ver
[Administración](#13-administración)). Puedes empezar con **Dolly** y cambiar
de plan después desde tu [perfil](#tu-plan-y-consumo-del-día).

### Configurar tus preferencias de estudio

![Preferencias de estudio](../assets/capturas/manual/06-preferencias-de-estudio.png)

1. Marca los **idiomas** que quieres practicar (tantos como permita tu plan).
2. Escribe un **tema que te interese** (por ejemplo, *Tecnología*, *Historia*,
   *Cocina*, *Fútbol*) y pulsa **+ Agregar**. Necesitas **al menos 3**.
3. Pulsa **Guardar preferencias y comenzar**.

> **Nota:** si eliges **Cancelar y explorar después** puedes navegar por la
> plataforma, pero no podrás generar lecturas hasta registrar un idioma y 3
> temas.

## 5. Pantalla de inicio

![Pantalla de inicio](../assets/capturas/manual/07-inicio.png)

Es lo primero que ves al entrar.

1. **Nueva lectura**: abre el generador con todas las opciones.
2. **Racha de consistencia**: cuántos días seguidos has leído y qué días de la
   última semana cumpliste.
3. **Generar y comenzar lectura**: crea una lectura al momento con tu
   configuración guardada. A su lado ves cuántas lecturas te quedan hoy.
4. **Racha**: tu racha actual, siempre visible arriba.
5. **Tu cuenta**: abre el menú de cuenta.

Más abajo están tus **últimas lecturas**, con un buscador. El menú lateral
lleva a **Inicio**, **Mis Lecturas**, **Glosario** y **Amigos**. En pantallas
pequeñas ese menú se abre con el botón ☰.

### Menú de cuenta

![Menú de cuenta](../assets/capturas/manual/08-menu-de-cuenta.png)

Desde tu nombre, arriba a la derecha, puedes ir a **Perfil y Progreso** o
**Cerrar sesión**. El ícono de engranaje también lleva a tu perfil, y el de
marcador lleva a tu glosario.

### Cambiar el idioma de la interfaz

![Selector de idioma](../assets/capturas/manual/09-idioma-de-la-interfaz.png)

El botón **ES** de arriba cambia el idioma de los menús y botones: español,
inglés, francés o italiano. Esto **no** cambia el idioma de tus lecturas, que
se configura en tus [preferencias](#idiomas-y-temas).

## 6. Generar una lectura

![Generador de lecturas](../assets/capturas/manual/10-generar-lectura.png)

En **Nueva lectura** eliges cómo quieres el texto:

1. **Idioma meta**: el idioma en el que se escribirá la lectura. Solo aparecen
   activos los de tu plan.
2. **Dominio temático**: uno de tus temas. Con **Añadir tema personalizado**
   agregas otro.
3. **Nivel de complejidad**:
   - **Fácil**: oraciones directas y vocabulario de uso diario.
   - **Medio**: lectura con matices y expresiones idiomáticas.
   - **Difícil**: textos densos con vocabulario especializado.
4. **Longitud del texto**: **Corto** (150–250 palabras, unos 2 minutos),
   **Medio** (300–450, unos 4 minutos) o **Largo** (500–750, unos 7 minutos).
5. **Generar y comenzar lectura**: la IA escribe el texto en unos segundos y te
   lleva directo a leerlo.

**Guardar preferencias** guarda esta combinación para que **Generar y comenzar
lectura** de la pantalla de inicio la use la próxima vez.

> **Consejo:** si es tu primera vez, empieza en **Fácil** y **Corto**. Sube de
> nivel cuando apruebes varias lecturas seguidas.

## 7. Leer y consultar el diccionario contextual

> **Importante:** la pantalla de lectura y la de evaluación se muestran **en el
> idioma que estás estudiando**, incluidos los botones, para que practiques
> todo el tiempo. Por eso, en esta sección y en la siguiente, los nombres de
> los botones aparecen en inglés con su traducción entre paréntesis.

### El visor de lectura

![Visor de lectura](../assets/capturas/manual/11-lectura.png)

1. **A-**: letra más pequeña.
2. **A+**: letra más grande.
3. **Bocina**: escuchar el texto en voz alta.
4. **Glossary** (glosario): abre el panel con las palabras que ya consultaste
   en esta lectura.
5. **Continue to evaluation** (continuar a la evaluación): cuando termines de
   leer.

### Consultar una palabra o frase

![Palabra seleccionada](../assets/capturas/manual/12-seleccionar-palabra.png)

1. **Haz clic en la palabra** que no entiendes. Queda resaltada.
   - Para una **frase**, haz clic en más palabras **del mismo párrafo**, o
     mantén presionado y arrastra para resaltarlas.
   - Para cancelar la selección, pulsa la **×**.
2. Pulsa **Ask help / Explain** (pedir ayuda / explicar).

### La explicación

![Explicación contextual de una palabra](../assets/capturas/manual/13-explicacion-de-palabra.png)

Se abre un panel a la derecha con:

- **Excerpt** (fragmento): la oración donde aparece la palabra.
- **Literal sense** (sentido literal): lo que significa la palabra por sí sola.

Los botones de la captura son:

1. **Meaning in this reading** (significado en esta lectura): qué quiere decir
   *en ese texto*. Es la parte más útil.
2. **Pronounce** (pronunciar): escuchar cómo se dice.
3. **Save to glossary** (guardar en el glosario): la guarda para repasarla
   después. Cambia a **Saved in glossary** (guardada).
4. **Regenerate help** (regenerar ayuda): pide otra explicación si la primera
   no fue clara.
5. **Deepen with AI tutor** (profundizar con el tutor de IA): abre una
   explicación más completa, con ejemplos y otros usos.

Cada explicación cuenta para tu límite diario de **explicaciones de IA** según
tu plan.

### Palabras consultadas en esta lectura

![Palabras consultadas](../assets/capturas/manual/14-palabras-consultadas.png)

La pestaña **Looked up** (consultadas) del panel lista todo lo que consultaste
en esta lectura. **All** (todas) o **Saved only** (solo guardadas) filtran la
lista, y la palomita guarda o quita una palabra. **Open full glossary** (abrir
glosario completo) te lleva a tu [glosario personal](#8-glosario-personal).

## 8. Glosario personal

![Glosario personal](../assets/capturas/manual/15-glosario.png)

Aquí están todas las palabras y frases que consultaste, de todas tus lecturas.

1. **Solo guardados**: muestra las que guardaste a propósito.
2. **Todas las consultas**: muestra todo lo que has consultado alguna vez.
3. **Buscar**: encuentra una palabra, una expresión o el contexto donde
   apareció.
4. **Open reading** (abrir lectura): vuelve al texto de donde salió.

También puedes filtrar por **Palabras** u **Oraciones y expresiones**, escuchar
la pronunciación y quitar una entrada de guardados.

> **Consejo:** repasa tu glosario antes de una lectura nueva del mismo tema.
> Las palabras que ya conoces aparecerán otra vez.

## 9. Evaluación de comprensión

### Escribir el resumen

![Evaluación: escribir el resumen](../assets/capturas/manual/16-evaluacion-resumen.png)

Al terminar de leer, escribe **con tus propias palabras** de qué trataba el
texto, **en el idioma de la lectura**.

1. **Comprehension summary** (resumen de comprensión): el cuadro donde
   escribes.
2. **Contador de palabras**: necesitas **mínimo 15** y como máximo 500. Se
   recomiendan **al menos 100** para una buena calificación.
3. **Save draft** (guardar borrador): guarda lo que llevas. Además, el texto se
   guarda solo en tu navegador mientras escribes.
4. **Submit summary for AI evaluation** (enviar resumen para evaluación):
   cuando termines.

Las etiquetas con **#** que aparecen arriba son **palabras clave del texto**:
usarlas en tu resumen mejora la calificación.

> **Consejo:** un buen resumen responde *de qué trata el texto*, *cuáles son
> sus ideas principales* y *a qué conclusión llega*. No copies oraciones
> completas de la lectura.

### Ver el resultado

![Resultado aprobado](../assets/capturas/manual/17-resultado-aprobado.png)

1. **Global assimilation index** (índice de comprensión): tu calificación de 0
   a 100.
2. **Comprehension level** (nivel de comprensión): **Passed** (aprobado) si
   sacaste **80 o más**.
3. **General AI feedback** (retroalimentación de la IA): lo que hiciste bien y
   lo que puedes mejorar.

Debajo de la calificación hay tres indicadores:

- **AI comprehension score** (puntaje de comprensión): qué tanto entendiste el
  texto.
- **Summary length** (longitud del resumen): cuántas palabras escribiste
  contra las 100 recomendadas.
- **Contextual lexicon** (vocabulario en contexto): cuántas palabras clave del
  texto usaste.

### Si no apruebas

![Resultado no aprobado](../assets/capturas/manual/18-resultado-no-aprobado.png)

Con menos de 80 verás **Needs review** (necesita repaso).

1. El nivel de comprensión indica que necesitas repasar.
2. Lee la **retroalimentación**: te dice qué faltó.

Vuelve a leer el texto desde [Mis lecturas](#10-mis-lecturas) con **Reread**
(releer) y fíjate en lo que te señaló la retroalimentación.

## 10. Mis lecturas

![Historial de lecturas](../assets/capturas/manual/19-mis-lecturas.png)

Es el historial de todas tus lecturas, con su idioma, nivel, calificación y
fecha.

1. **Todas / Pendientes / Completadas**: filtra por estado. Arriba a la derecha
   también puedes filtrar por idioma y dificultad.
2. **Buscar**: encuentra una lectura por título o tema.
3. **Evaluate** (evaluar): escribe el resumen de una lectura que leíste pero no
   evaluaste. **Read** (leer) la abre para seguir leyendo.
4. **Detail** (detalle): abre el resultado de una lectura ya evaluada.
5. **Reread** (releer): vuelve a abrir el texto.

El **bote de basura** elimina la lectura. La plataforma te pide confirmar antes
de borrarla.

La calificación aparece en **verde** si aprobaste y en **amarillo** si
necesitas repasar.

## 11. Perfil, preferencias, plan y seguridad

Entra desde tu nombre → **Perfil y Progreso**, o con el ícono de engranaje.

### Tu perfil y tu racha

![Perfil y racha](../assets/capturas/manual/20-perfil.png)

1. **Editar perfil**: cambia tu nombre.
2. **Racha de aprendizaje**: tus días seguidos y el calendario del mes. Los
   días en **negro** son días que leíste; el recuadro marcado es **hoy**. Usa
   las flechas para ver otros meses.

### Cambiar tu nombre

![Editar el nombre](../assets/capturas/manual/21-perfil-editar-nombre.png)

Escribe tu nombre completo y pulsa **Guardar cambios**, o **Cancelar** para
dejarlo como estaba.

### Idiomas y temas

![Idiomas y categorías del perfil](../assets/capturas/manual/22-perfil-idiomas-y-categorias.png)

En **Preferencias de Aprendizaje e Intereses**:

- **Idiomas de práctica activa**: los idiomas que tienes activos y cuántos
  cupos te da tu plan. En **Configurar idiomas objetivo** marcas o desmarcas
  idiomas y guardas el cambio.
- **Categorías de interés favoritas**: tus temas. La **✓** los activa o
  desactiva por un tiempo, la **×** los quita y **+ Agregar** suma uno nuevo.
  Siempre necesitas al menos 3.

> **Nota:** el cambio de idioma tiene reglas según tu plan. Cuando la etiqueta
> dice **Cambio libre** puedes cambiar sin restricciones. Si ya usaste tu
> cambio del periodo, la plataforma te indica cuándo podrás volver a cambiar o
> te deja **solicitar un desbloqueo**, que revisa la administración.

### Tu plan y consumo del día

![Suscripción y consumo](../assets/capturas/manual/23-perfil-suscripcion.png)

En **Suscripción Activa y Consumo del Plan** ves:

- Cuánto llevas hoy de **lecturas**, **consultas de IA**, **categorías** e
  **idiomas**, y cuánto te queda.
- Los planes disponibles. **Cambiar a …** inicia el cambio de plan, con pago o
  con solicitud según la configuración.
- **Cerrar todas las sesiones**: cierra tu cuenta en todos los dispositivos
  (ver también [Sesiones y dispositivos activos](#sesiones-y-dispositivos-activos)).

### Seguridad de la cuenta: autenticación en dos pasos (MFA)

En tu perfil, dentro del apartado **Autenticación en dos pasos (MFA / TOTP)**,
puedes proteger tu cuenta con códigos temporales de 6 dígitos compatibles con
**Google Authenticator**, **Authy** o **Bitwarden**:

1. Pulsa **Configurar MFA** para generar tu clave secreta y el código QR en
   pantalla.
2. Escanea el código QR con tu aplicación autenticadora o copia la **Clave
   manual (Base32)**.
3. Escribe el **Código de confirmación (6 dígitos)** generado por tu app y
   pulsa **Confirmar y activar**.
4. **Guarda tus 8 códigos de respaldo** (*solo se muestran una vez*): cópialos
   o descárgalos con **Descargar .txt** y confirma con **Ya los guardé**. Cada
   código sirve una sola vez si pierdes acceso a tu dispositivo.

Desde este mismo panel puedes usar **Regenerar códigos de respaldo** (invalida
los anteriores tras confirmar un código vigente) o **Desactivar MFA** (confirmando
tu contraseña actual, si tu cuenta usa contraseña, y un código válido).

> **En inicio de sesión:** mientras MFA esté en estado **ACTIVA**, tanto el
> acceso con correo/contraseña como el acceso con **Google** o **Microsoft**
> pedirán un código TOTP o de respaldo antes de abrir la sesión.

### Canales de recuperación de contraseña

Debajo de MFA encuentras la tarjeta **Canales de recuperación de contraseña** para
consultar el estado de tus 4 canales (**Correo**, **Pregunta secreta**, **SMS** y
**Llamada de voz**) y mantener activos tus métodos alternos:

- **Pregunta secreta:** selecciona una pregunta del catálogo oficial, escribe tu
  respuesta secreta y confirma con tu contraseña actual. Puedes actualizarla o
  eliminarla en cualquier momento.
- **Teléfono para SMS y llamada:** registra un número en formato internacional
  E.164 (por ejemplo `+525512345678`), elige recibir el código de verificación por
  **Mensaje SMS** o **Llamada telefónica** y confirma el código OTP de 6 dígitos.
- Las cuentas creadas únicamente con **Google** o **Microsoft** sin contraseña
  local muestran el aviso correspondiente y no requieren métodos locales de
  restablecimiento.

### Sesiones y dispositivos activos

Debajo de MFA encuentras la tarjeta **Sesiones y dispositivos activos** para
supervisar en qué navegadores o equipos tienes una sesión abierta:

- Muestra el nombre legible del dispositivo/navegador, la **IP**, la fecha
  **Iniciada**, el **Último uso** y la etiqueta **Sesión actual**.
- Pulsa **Actualizar lista** para consultar cambios recientes.
- Pulsa **Revocar acceso** en una tarjeta específica para expulsar ese
  dispositivo al instante.
- Pulsa **Cerrar todos los dispositivos** para revocar todas las sesiones e
  invalidar de inmediato cualquier token de acceso previo.

### Cuando llegas al límite diario

![Límite diario alcanzado](../assets/capturas/manual/24-limite-diario.png)

1. El contador **Hoy: 20/20 lecturas** se pone en amarillo cuando ya usaste
   todas las lecturas del día.

Si intentas generar otra, verás el aviso **No se pudo generar la lectura**. El
límite se renueva al día siguiente. Si necesitas más lecturas, **Ver plan y
consumo** te lleva a cambiar de plan.

## 12. Amigos y rachas compartidas

En **Amigos** agregas compañeros, lees sus textos en privado y mantienes una
racha diaria juntos. **Nadie ve tus calificaciones ni tus respuestas.**

### Tu lista de amigos

![Lista de amigos](../assets/capturas/manual/25-amigos.png)

1. **Explorar en privado**: abre el espacio de tu amigo (ver
   [Perfil de un amigo](#perfil-de-un-amigo)).
2. **Eliminar amigo**: lo quita de tu lista. Si tenían una racha compartida,
   también termina.
3. **Bloquear**: lo quita y evita que vuelva a enviarte solicitudes.

Cada tarjeta muestra desde cuándo son amigos y, si tienen una racha compartida,
cuántos días lleva y si ya hiciste la lectura de hoy.

### Agregar un amigo

![Agregar amigo](../assets/capturas/manual/26-agregar-amigo.png)

Hay dos formas:

1. **Por correo**: escribe el correo de tu amigo y pulsa **Enviar solicitud
   por correo**. Le llega una invitación para aceptarte.
2. **Con un enlace**: elige el **límite de usos** (un solo uso para una
   persona, o ilimitado para un grupo) y pulsa **Generar enlace de amistad**.
   Luego cópialo o compártelo por **WhatsApp**.

Los enlaces **caducan a los 7 días**. En **Mis enlaces activos e historial**
ves cuántas veces se usó cada uno y puedes **Revocar** uno para que ya no
funcione.

> **Nota:** por seguridad, el enlace completo solo se muestra al crearlo.
> Cópialo en ese momento.

### Solicitudes de amistad

![Solicitudes de amistad](../assets/capturas/manual/27-solicitudes-de-amistad.png)

En **Solicitudes recibidas** ves quién quiere agregarte y si te invitó por
correo o por enlace.

1. **Aceptar**: ahora son amigos.
2. **Rechazar**: descarta la solicitud.

En **Solicitudes enviadas** puedes **Cancelar** una invitación que todavía no
aceptan.

### Rachas compartidas

![Rachas compartidas](../assets/capturas/manual/28-rachas-compartidas.png)

Una **racha compartida** es un reto diario con un amigo: cada mañana ambos
reciben **la misma lectura**, elegida de un grupo de 4 temas (2 tuyos y 2 de tu
amigo). La racha avanza cuando los dos la completan ese día.

1. **Racha actual** y **mejor racha**: los días seguidos que llevan.
2. **Estado de hoy**: si tú y tu amigo ya hicieron la lectura del día.
3. **Cambiar mis 2 categorías**: cambia los temas que aportas.
4. **Terminar racha**: finaliza el reto y se pierde el conteo.

Para **proponer** una racha, entra al perfil de tu amigo → pestaña **Racha
diaria**. Las propuestas que te envían aparecen aquí para **Aceptar
propuesta** o **Rechazar**.

### Perfil de un amigo

![Perfil de un amigo](../assets/capturas/manual/29-perfil-de-amigo.png)

1. **Tu estudio siempre es privado**: solo ves el *texto* de sus lecturas,
   nunca sus calificaciones, respuestas ni progreso. Él tampoco ve los tuyos.
2. **Lecturas (privado)**: las lecturas de tu amigo.
3. **Categorías**: sus temas; puedes copiarlos a tu perfil.
4. **Racha diaria**: proponer o ver la racha compartida con él.
5. **Leer y contestar en privado**: crea tu propia copia de esa lectura para
   leerla y evaluarte tú. **Leer texto** solo la abre para leer.

## 13. Administración

Esta sección es solo para cuentas con rol de **administrador**. Se reconocen por
la etiqueta **Administrador** en la barra superior.

### Usuarios

![Panel de administración: usuarios](../assets/capturas/manual/30-admin-usuarios.png)

Arriba ves cuántos **clientes** hay registrados, cuántas **solicitudes**
esperan revisión y cuántos **planes** están activos.

1. **Solicitudes**: abre la lista de peticiones pendientes; el número indica
   cuántas hay.
2. **Buscar**: encuentra a un cliente por nombre o correo. Los filtros de al
   lado muestran solo clientes con cierto tipo de solicitud.
3. **Revisar**: va directo a la solicitud pendiente de ese cliente.
4. **Ver detalle**: abre la ficha del cliente.

**Actualizar** vuelve a cargar los datos.

### Revisar solicitudes

![Solicitudes de acceso](../assets/capturas/manual/31-admin-solicitudes.png)

Cada solicitud muestra quién la hizo, si su correo está verificado, su plan
actual, **qué pide** (un cambio de plan o el desbloqueo de un idioma) y el
mensaje que escribió.

1. **Aceptar solicitud**: aplica el cambio al momento.
2. **Rechazar**: abre el formulario para indicar el motivo.

Puedes filtrar por **estado** (pendientes, aceptadas o rechazadas) y por
**tipo**, o buscar por correo, nombre o mensaje.

### Rechazar una solicitud

![Rechazar una solicitud](../assets/capturas/manual/32-admin-rechazar-solicitud.png)

1. Escribe el **motivo del rechazo**. Se le envía al usuario por correo y lo ve
   también en su cuenta, así que escríbelo claro y amable.
2. Pulsa **Confirmar rechazo y enviar correo**, o **Cancelar** si te
   arrepientes.

### Ficha del cliente

![Ficha del cliente](../assets/capturas/manual/33-admin-detalle-usuario.png)

Muestra el estado de verificación, el plan, la fecha de alta y el **historial
completo de solicitudes** del cliente, que también puedes aceptar o rechazar
desde aquí.

## 14. Modo sin conexión e instalación como app (PWA)

DolyNation puede instalarse como aplicación web progresiva (**PWA**) en
escritorio y dispositivos móviles:

- **Instalar la app:** pulsa **Instalar app** en el menú lateral o usa la
  opción *Instalar* de tu navegador. En iPhone o iPad (Safari), usa **Compartir**
  → *Añadir a pantalla de inicio*.
- **Lectura y estudio sin internet:** las lecturas y el glosario previamente
  cargados siguen disponibles en tu dispositivo desde **Mis lecturas**,
  **Glosario** o la vista `/offline`.
- **Cola automática de sincronización:** si escribes y envías un resumen de
  comprensión o consultas pendientes sin conexión, la app muestra el aviso
  *Sin conexión · N pendiente(s) por sincronizar al reconectar* y procesa la
  cola automáticamente de forma idempotente (sin evaluarte dos veces) cuando
  recuperas internet.
- **Funciones que requieren conexión:** generar lecturas nuevas con IA,
  gestionar amigos en vivo y editar preferencias o suscripción muestran un
  aviso indicando que requieren conexión.

## 15. Ayuda y recorridos guiados

En tu primera entrada aparece el recorrido de bienvenida (**Ver el recorrido**
o **Ahora no**). En cualquier pantalla puedes volver a abrir el centro
**Ayuda y tutoriales** desde el menú lateral o el botón flotante de ayuda (`?`)
para iniciar o repetir recorridos paso a paso:

- Recorrido de bienvenida
- Cómo generar una lectura
- Uso de **Mis lecturas**
- Visor de lectura y evaluación
- Perfil, preferencias y seguridad
- Glosario personal

## 16. Acceso al ambiente de demostración (`staging`)

Para evaluación académica y pruebas controladas en vivo, la plataforma cuenta
con un ambiente público de demostración en **`staging` (`v2.3.0`)** (separado de
producción):

| Recurso | URL de acceso | Uso |
| --- | --- | --- |
| **Landing pública (`staging`)** | <https://staging.dolynation.app> | Presentación del producto (`v0.5.1`) y enlace directo a la app |
| **Aplicación web (`staging`)** | <https://stagingplay.dolynation.app> | Flujo completo **`v2.3.0`**: registro/login, MFA TOTP, multisesiones, recuperación por correo/pregunta/SMS/llamada (Twilio Verify v2), lecturas, PWA offline verificada, amigos, panel admin y Stripe en modo prueba |

Para evaluar la plataforma en `staging`, crea una cuenta con un correo
accesible para completar la verificación (o accede con Google/Microsoft OAuth) y
configura tus preferencias. Por seguridad no se publican credenciales ni claves
en este manual.

## 17. Problemas comunes

| Problema | Qué hacer |
| --- | --- |
| No me llegó el correo de verificación | Revisa spam y promociones. Pulsa **Reenviar correo de verificación**. Si escribiste mal el correo, usa **Usar otra cuenta**. |
| El enlace de recuperación ya no funciona | Vale 60 minutos y un solo uso. Pide uno nuevo en **¿Olvidaste tu contraseña?** o usa tu pregunta secreta, SMS o llamada si los configuraste en `/profile`. |
| No me deja crear la contraseña | Debe tener al menos 8 caracteres, un número y un símbolo (por ejemplo `!`, `#` o `$`). |
| Perdí el celular con mi app de MFA | Usa uno de los **8 códigos de respaldo** que descargaste al activar MFA para entrar y reconfigurar tu autenticador en `/profile`. |
| Veo un dispositivo desconocido en sesiones | En tu perfil, dentro de **Sesiones y dispositivos activos**, pulsa **Revocar acceso** o **Cerrar todos los dispositivos**. |
| No puedo generar lecturas | Revisa en tu perfil que tengas al menos un idioma activo y 3 temas (además de conexión a internet). |
| "No se pudo generar la lectura" | Si el aviso habla del límite diario, ya usaste tus lecturas del día: espera a mañana o cambia de plan. Si no, inténtalo de nuevo en unos minutos. |
| La lectura tarda mucho en generarse | La IA puede tardar en horas de mucho uso. Si aparece un error, vuelve a intentarlo y revisa **Mis lecturas** por si la lectura sí alcanzó a crearse. |
| Envié mi resumen sin internet | Queda en cola y se sincroniza automáticamente cuando vuelve la red; recibirás el aviso con tu calificación al completarse. |
| No puedo seleccionar una frase larga | Las palabras deben estar en el **mismo párrafo**. Para frases de dos párrafos, consulta cada parte por separado. |
| Ya no puedo pedir explicaciones | Llegaste al límite diario de explicaciones de IA de tu plan. Se renueva al día siguiente. |
| Mi resumen no se envía | Necesita al menos 15 palabras y como máximo 500. |
| Saqué menos de 80 | Lee la retroalimentación, relee el texto con **Reread** y practica con un nivel más fácil. |
| Perdí mi racha | La racha cuenta días seguidos: si un día no lees, vuelve a empezar desde 1. |
| No puedo cambiar de idioma | Depende de tu plan y de cuándo hiciste el último cambio. En tu perfil verás cuándo puedes cambiar o la opción de solicitar un desbloqueo. |
| Mi amigo no recibe la invitación | Pídele que revise spam, o comparte un **enlace de amistad** por WhatsApp. |
| Entré desde una computadora ajena | En tu perfil pulsa **Cerrar todos los dispositivos**. |

Si tu problema no aparece aquí, usa **Soporte técnico** al pie de cualquier
página.

## 18. Glosario de términos

| Término | Qué significa |
| --- | --- |
| **IA** | Inteligencia artificial: el sistema que escribe las lecturas, explica palabras y califica tus resúmenes. |
| **Idioma meta** | El idioma que estás aprendiendo y en el que se escriben tus lecturas. |
| **Idioma de la interfaz** | El idioma de los menús y botones de la plataforma (`es`, `en`, `fr`, `it`). |
| **Categoría o tema** | Un área de interés (por ejemplo, *Historia*) sobre la que la IA escribe tus lecturas. |
| **Nivel de complejidad** | Qué tan difícil es el texto: Fácil, Medio o Difícil. |
| **Diccionario contextual** | La explicación de una palabra según el texto en el que aparece, no una definición genérica. |
| **Glosario** | Tu lista personal de palabras y frases consultadas o guardadas. |
| **Resumen** | Lo que escribes al final con tus palabras para demostrar que entendiste el texto. |
| **Evaluación** | La calificación de 0 a 100 que la IA da a tu resumen. Se aprueba con 80. |
| **Racha** | Los días seguidos que has leído. Si un día no lees, vuelve a empezar. |
| **Racha compartida** | Un reto diario con un amigo: los dos reciben la misma lectura cada día. |
| **MFA / TOTP** | Autenticación en dos pasos con códigos temporales de 6 dígitos y códigos de respaldo de un solo uso. |
| **PWA** | Aplicación web progresiva instalable en tu equipo o celular con lectura en caché y sincronización offline. |
| **Plan** | Tu suscripción (Dolly, Dolly Plus o Dolly Pro), que define tus límites diarios. |
| **Límite diario** | La cantidad máxima de lecturas o explicaciones por día según tu plan. Se renueva cada día. |
| **Solicitud** | Una petición (cambio de plan o desbloqueo de idioma) que revisa la administración. |
| **Administrador** | La persona que gestiona usuarios y aprueba o rechaza solicitudes. |
