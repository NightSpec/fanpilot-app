<img src="screenshots/icon.png" alt="" width="96" align="left">

# FanPilot

**Control de ventiladores para Macs con Apple Silicon, desde la barra de menús.**
Gratis, sin anuncios ni suscripciones. · *[English below](#english)*

![FanPilot en modo oscuro y claro](screenshots/panel-es.png)

> [!WARNING]
> **Úsala bajo tu propia responsabilidad.** FanPilot cambia la velocidad de los ventiladores de tu
> Mac. Tiene varias protecciones (abajo), pero solo se ha probado en los Macs de la tabla
> [Dónde se ha probado](#dónde-se-ha-probado). Se ofrece **tal cual, sin garantía de ningún tipo**:
> el autor no se hace responsable de daños, pérdidas de datos ni problemas de hardware derivados
> de su uso. Si no estás seguro, déjala en **Auto**.

## Qué hace

- Modos **Auto** (macOS decide), **Fijo**, **Curva** (velocidad según la temperatura) y **Máximo**.
- Temperaturas de CPU y GPU, velocidad de cada ventilador e **historial** de hasta 30 días.
- **Icono en la barra de menús** que es a la vez un medidor: cada aspa es un 25 % de la
  velocidad, y al máximo se vuelve naranja.
- Español e inglés, modo claro y oscuro, abrir al iniciar sesión.

<img src="screenshots/menubar-meter.png" alt="Icono de la barra de menús según la velocidad" height="260">

## Seguridad

FanPilot está pensado para que, si algo va mal, **macOS recupere el control**:

- Nunca baja de la **velocidad mínima** que Apple define para cada ventilador.
- Vuelve a **Auto** al cerrar la app, al dormir el Mac, ante cualquier error y si la app deja de
  responder.
- Si cualquier sensor llega a **95 °C**, vuelve a Auto y bloquea el modo manual 2 minutos.
- En Macs que no reconoce, o sin lectura de temperatura, **solo muestra datos** (modo solo lectura).
- La parte que toca los ventiladores es un pequeño servicio del sistema que **solo acepta órdenes
  de FanPilot** y comprueba cada valor por sí mismo.

## Dónde se ha probado

| Mac | Chip | macOS | Estado |
|---|---|---|---|
| Mac Studio (2023) · `Mac14,13` | M2 Max | 27.2 | ✅ Probado: control completo |
| Otros Macs con Apple Silicon (M1–M5) | — | 13 o posterior | ⚠️ Sin probar |
| Macs sin ventilador (MacBook Air) | — | — | ℹ️ Solo lectura (no hay nada que controlar) |
| Macs con Intel | — | — | ❌ No compatibles |

En Macs sin probar puede funcionar, quedarse en solo lectura o devolver un error (en ese caso
vuelve a Auto). **¿La has probado en otro Mac?** Cuéntalo en [Issues](../../issues) con el
modelo, el chip y la versión de macOS, y lo añado a la tabla.

## Instalar

Requisitos: **macOS 13 o posterior** en un Mac con **Apple Silicon**.

**Con Homebrew (recomendado)**

```bash
brew install --cask NightSpec/tap/fanpilot
```

**Descarga directa:** baja `FanPilot-x.y.dmg` de la [última versión](../../releases/latest),
ábrelo y arrastra **FanPilot** a *Aplicaciones*.

### La primera vez

1. **Ábrela.** macOS dirá que no puede verificar al desarrollador (ver
   [por qué](#por-qué-macos-avisa-al-abrirla)). Ve a **Ajustes del Sistema → Privacidad y
   seguridad** y pulsa **Abrir igualmente**.
2. **Pulsa «Activar»** en el panel y aprueba FanPilot en *Ítems de inicio → Permitir en segundo
   plano* (Touch ID o contraseña, **una sola vez**).

Mientras no lo actives, macOS sigue controlando los ventiladores y FanPilot solo muestra datos.

![Activar el control de ventiladores](screenshots/activate.png)

## Actualizar

`brew upgrade --cask fanpilot`, o descarga la nueva versión. La app **avisa** cuando hay una
versión nueva. Normalmente no hay que hacer nada más; si una versión cambia el servicio del
sistema, la app te pedirá **volver a permitir FanPilot** en *Ítems de inicio* (desactivarlo y
activarlo) y las notas de esa versión lo dirán. Pasa porque la app aún no está firmada por Apple.

## Desinstalar

1. En FanPilot: **⋯ → Desactivar el helper** (macOS recupera el control de los ventiladores).
2. `brew uninstall --cask fanpilot`, o arrastra FanPilot a la Papelera.

## Por qué macOS avisa al abrirla

FanPilot es un proyecto personal y gratuito. Por ahora está firmado con un certificado propio y
**no está notarizado por Apple**, porque eso requiere la cuenta de pago de Apple Developer.
Por eso macOS pide «Abrir igualmente» la primera vez.

**El plan:** a medida que el proyecto reciba apoyo, pasaré a una **cuenta oficial de Apple
Developer** para firmar y notarizar la app (sin avisos al abrirla) y seguir mejorándola.
Si quieres ayudar a que eso pase, mira [Apoyar](#apoyar).

## Privacidad

FanPilot **no recoge datos**. Su única conexión a internet es comprobar en este repositorio si
hay una versión nueva (como mucho una vez al día); no envía nada sobre ti ni sobre tu Mac.

## Apoyar

Si te resulta útil, puedes [invitarme a un café en Ko-fi](https://ko-fi.com/francocores) ♥
Cada aporte acerca la versión firmada y notarizada.

## Condiciones de uso

- FanPilot es **gratuito** pero **no es software libre**: el código no es público. Este
  repositorio solo contiene las descargas.
- Puedes usarlo en tantos Macs como quieras. No está permitido venderlo ni distribuir versiones
  modificadas.
- Se ofrece **tal cual, sin garantía**, y lo usas bajo tu propia responsabilidad (ver el aviso de
  arriba).
- FanPilot no está afiliado ni respaldado por Apple. Mac, macOS y Apple Silicon son marcas de
  Apple Inc.

---

## English

**Fan control for Apple Silicon Macs, from the menu bar.** Free, no ads, no subscriptions.

![FanPilot in dark and light mode](screenshots/panel-en.png)

> [!WARNING]
> **Use at your own risk.** FanPilot changes your Mac's fan speed. It has several safeguards, but
> it has only been tested on the Macs listed below. It is provided **as is, without warranty of
> any kind**; the author is not liable for any damage, data loss or hardware issues resulting
> from its use. If in doubt, leave it on **Auto**.

**Features:** Auto, Fixed, Curve (speed follows temperature) and Max modes; CPU/GPU temperatures,
per-fan speed and up to 30 days of history; a menu bar icon that doubles as a speed meter;
English and Spanish, light and dark mode.

**Safety:** never below Apple's minimum speed; back to Auto when the app quits, on sleep, on any
error or if the app stops responding; at 95 °C it returns to Auto and locks manual mode for
2 minutes; read-only on Macs it doesn't recognize or without temperature readings.

**Tested on:** Mac Studio (2023, `Mac14,13`, M2 Max), macOS 27.2: full control. Other Apple
Silicon Macs: untested (may work, stay read-only, or fall back to Auto). Fanless Macs: read-only.
Intel Macs: not supported. Tried it on another Mac? Please report it in [Issues](../../issues)
with the model, chip and macOS version.

**Install** (macOS 13+, Apple Silicon): `brew install --cask NightSpec/tap/fanpilot`, or download
the `.dmg` from the [latest release](../../releases/latest), open it and drag FanPilot to Applications.
First launch: macOS can't verify the developer, so go to **System Settings → Privacy & Security**
and click **Open Anyway**. Then press **Turn on** in the panel and allow FanPilot under
*Login Items → Allow in the Background* (Touch ID or password, once).

**Update:** `brew upgrade --cask fanpilot`; the app tells you when a new version is out. If a
version changes the system service, the app asks you to allow FanPilot again in *Login Items*
(turn it off and on) and the release notes say so; this is because the app isn't signed by Apple yet.
**Uninstall:** in FanPilot, **… → Turn off the helper**, then `brew uninstall --cask fanpilot`
(or drag the app to the Trash).

**Why the warning on first launch?** FanPilot is a free personal project. It is signed with its
own certificate and **not notarized by Apple** yet, which needs a paid Apple Developer account.
As the project gets support, I'll move to an **official Apple Developer account** to sign and
notarize it. [Buy me a coffee on Ko-fi](https://ko-fi.com/francocores) to help make that happen ♥

**Privacy:** no data collection. The only network request is a daily check of this repository for
a new version.

**Terms:** free to use on as many Macs as you like, but not open source; selling it or
distributing modified versions is not allowed. Provided as is, without warranty. Not affiliated
with or endorsed by Apple. Mac, macOS and Apple Silicon are trademarks of Apple Inc.
