<img src="screenshots/icon.png" alt="" width="96" align="left">

# FanPilot

[English](README.md) · **Español**

**Control de ventiladores para Macs con Apple Silicon, desde la barra de menús.**
Gratis, sin anuncios ni suscripciones.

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
  velocidad, y al máximo se vuelve ámbar.
- Español e inglés, modo claro y oscuro, abrir al iniciar sesión.
- Funciona con **VoiceOver** y con el teclado.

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
| MacBook Pro 16" (2021) · `MacBookPro18,2` | M1 Max | 26.7 | ✅ Probado: control completo |
| MacBook Pro 15" (2018) · `MacBookPro15,1` | Intel Core i7 (6 núcleos) | 15.6 | ✅ Probado (beta Intel): lecturas, histórico y los dos ventiladores |
| MacBook Air 15" (M4, 2025) · `Mac16,13` | M4 | 26.6 | ✅ Probado: solo lectura, sin ventiladores (temperaturas e histórico) |
| Otros Macs con Apple Silicon (M1–M5) | — | 13 o posterior | ⚠️ Sin probar |
| Macs sin ventilador (MacBook Air) | — | — | ℹ️ Solo lectura (no hay nada que controlar) |
| Macs con Intel | — | 13 o posterior | 🧪 Beta (desde 0.5.1): buscamos quien la pruebe |

En Macs sin probar puede funcionar, quedarse en solo lectura o devolver un error (en ese caso
vuelve a Auto). **¿La has probado en otro Mac?** Cuéntalo en [Issues](../../issues) con el
modelo, el chip y la versión de macOS, y lo añado a la tabla.

> [!NOTE]
> **La compatibilidad con Intel está en beta.** Desde la 0.5.1 la misma app funciona en Macs
> con Intel, pero aún la hemos probado en pocos. ¿Tienes un Mac con Intel? Instálala como
> siempre y cuéntanos cómo te va con **Reportar un problema** en el panel o en [Issues](../../issues).
> FanPilot sigue mejorando con cada versión.

## Instalar

Requisitos: **macOS 13 o posterior** en un Mac con **Apple Silicon**, o un Mac con Intel (beta).

**Con Homebrew (recomendado)**

```bash
brew install --cask NightSpec/tap/fanpilot
```

**Descarga directa:** baja `FanPilot-x.y.dmg` de la [última versión](../../releases/latest),
ábrelo y arrastra **FanPilot** a *Aplicaciones*.

### La primera vez

1. **Ábrela.** macOS dirá que no puede verificar al desarrollador (ver
   [por qué](#por-qué-macos-avisa-al-abrirla)). Ve a **Ajustes del Sistema → Privacidad y
   seguridad** y pulsa **Abrir igualmente**, hacia el final (Homebrew también lo indica). Atajo a
   esa pantalla: `open "x-apple.systempreferences:com.apple.settings.PrivacySecurity.extension"`

   ![Privacidad y seguridad: Abrir igualmente](screenshots/open-anyway-es.png)
2. **Pulsa «Activar»** en el panel y aprueba FanPilot en *Ítems de inicio → Permitir en segundo
   plano* (Touch ID o contraseña, **una sola vez**). FanPilot te abre esa pantalla y muestra a su
   lado una pequeña guía paso a paso, que se cierra sola cuando ya está aprobado.

Mientras no lo actives, macOS sigue controlando los ventiladores y FanPilot solo muestra datos.

> [!NOTE]
> **Este aviso desaparecerá.** En el futuro FanPilot pasará a una licencia oficial de Apple
> Developer, firmada y notarizada por Apple. Ahora mismo el proyecto no tiene el apoyo suficiente
> para costearla ([más](#por-qué-macos-avisa-al-abrirla)).

![Activar el control de ventiladores](screenshots/activate-es.png)

## Actualizar

**Desde la versión 0.6.0 FanPilot se actualiza sola.** Cuando sale una versión nueva la descarga,
comprueba que está firmada por nosotros (si no, la rechaza), sustituye la app y la vuelve a abrir
en unos segundos; los ventiladores vuelven a Auto. Si desactivas **Instalarlas automáticamente**
abajo del panel, lo haces tú con el botón **Instalar y reiniciar**. Las versiones hasta la 0.5.2
necesitan una actualización a mano, de una de estas formas.

Con Homebrew:

```bash
brew trust nightspec/tap
brew upgrade --cask fanpilot
```

`brew trust` hace falta una vez en cada Mac: Homebrew 7 no actualiza apps de taps en los que no
confías (instalar con el nombre completo solo confía para ese comando). O descarga el nuevo
`.dmg` y vuelve a arrastrar FanPilot a *Aplicaciones*.

Si Homebrew sigue instalando una versión vieja (`brew info --cask nightspec/tap/fanpilot` muestra
una anterior a la última publicada), su copia del tap está desactualizada: ejecuta `brew trust
nightspec/tap && brew update`. Ten instalado solo uno de `fanpilot` y `fanpilot@beta`: los dos
instalan la misma app.

La app **avisa** cuando hay una versión nueva (lo mira al abrirse y cada 15 minutos; una flechita
en el icono de la barra de menús y un aviso arriba del panel). El aviso la instala o, si no se
puede, muestra el comando de Homebrew (con botón Copiar) y la descarga, y también puedes ocultarlo
u omitir esa versión. Después de actualizarse, una marca ✓ en el icono de la barra de menús y una
línea «Actualizado a» arriba del panel te lo indican. Normalmente no hay que hacer nada más; si una versión cambia el servicio del
sistema, la app te pedirá **volver a permitir FanPilot** en *Ítems de inicio* (desactivarlo y
activarlo) y las notas de esa versión lo dirán. Pasa porque la app aún no está firmada por Apple.

## Desinstalar

1. En FanPilot, desactiva **Control de ventiladores** abajo del panel (macOS recupera el control de
   los ventiladores).
2. `brew uninstall --cask fanpilot`, o arrastra FanPilot a la Papelera.

## Por qué macOS avisa al abrirla

FanPilot es un proyecto personal y gratuito. Por ahora está firmado con un certificado propio y
**no está notarizado por Apple**, porque eso requiere la cuenta de pago de Apple Developer.
Por eso macOS pide «Abrir igualmente» la primera vez.

**El plan:** en el futuro cambiaremos a una **licencia oficial de Apple Developer** para firmar y
notarizar la app, de modo que se abra sin avisos. Ahora mismo FanPilot no tiene el apoyo
suficiente para pagarla; a medida que crezca, será lo primero a lo que se destine, junto con
nuevas mejoras. Si quieres ayudar a que eso pase, mira [Apoyar](#apoyar).

## Privacidad

FanPilot **no recoge datos de uso**. Solo se conecta a internet para esto:

- **Comprobar en este repositorio si hay una versión nueva** (al abrir la app y cada 15 minutos) y,
  si la hay, descargarla de la versión publicada aquí. No envía nada sobre ti ni sobre tu Mac. Puedes desactivarlo abajo del panel (**Buscar
  actualizaciones automáticamente**) y buscar a mano cuando quieras con **Buscar ahora**, junto a la versión.
- **Leer la lista de versiones retiradas** (`blocked-versions.json` en este repositorio) al abrir
  la app y al abrir el panel, aunque desactives la búsqueda de actualizaciones (desde la versión
  0.6.4). Si tu versión tiene un fallo grave y se ha retirado, FanPilot se detiene, devuelve los
  ventiladores a macOS y solo ofrece actualizar. No envía nada sobre ti ni sobre tu Mac.
- **Informes de errores, solo si aceptas** (desde la versión 0.5.0). FanPilot te lo pregunta
  una vez; viene desactivado y puedes cambiarlo cuando quieras con **Enviar informes de
  errores** abajo del panel.

### Informes de errores y Sentry

Usamos [Sentry](https://sentry.io), un servicio para encontrar errores, para saber cuándo
FanPilot falla en el Mac de alguien y arreglarlo. Los informes se guardan en servidores de
Sentry en la UE y solo los vemos nosotros. Contienen **solo datos del error**, nada sobre ti:

| Se envía | Nunca se envía |
|---|---|
| Qué falló: un cierre inesperado (su informe, sin tu carpeta de usuario), un error al controlar los ventiladores, una lectura de temperatura perdida, la protección por temperatura, un helper que deja de responder. Y **una sola vez por Mac**, que FanPilot funciona en él (el helper responde y, en Macs con ventiladores, que siguen el modo manual) | Tu nombre, tu correo ni tu nombre de usuario |
| Las versiones de FanPilot y de macOS, y cómo se instaló FanPilot (Homebrew o imagen de disco) | Tu dirección IP ni tu ubicación (Sentry está configurado para no guardarlas) |
| El modelo de Mac y su chip (p. ej. `Mac14,13`, M2 Max) y el idioma de la app | El número de serie ni ningún identificador de tu Mac o tuyo |
| | Tus archivos, otras apps ni nada de lo que haces en el Mac |

Sin estadísticas de uso ni seguimiento: aparte de ese único aviso de «funciona en este Mac» (desde la versión 0.6.7), si nada falla, no se envía nada. Como mucho 20
informes al día, y el mismo problema una vez al día.

### Reportar un problema

¿Algo no funciona? Pulsa **Reportar un problema** abajo del panel y cuéntanos qué ha pasado. Nos
llega a través de Sentry con los mismos datos del Mac que un informe de errores, y tu correo solo
si lo escribes (para poder responderte). No necesitas cuenta de GitHub ni tener activados los
informes de errores: solo se envía cuando pulsas **Enviar**. Si prefieres un aviso público,
**Abrir en GitHub** te deja rellenada una nueva [incidencia](https://github.com/NightSpec/fanpilot-app/issues).

La parte que controla los ventiladores nunca se conecta a internet.

## Apoyar

Si te resulta útil, puedes [invitarme a un café en Ko-fi](https://ko-fi.com/francocores) ♥
Cada aporte acerca la versión firmada y notarizada.

## Más de NightSpec

FanPilot es de **NightSpec**. Web: [nightspec.dev](https://nightspec.dev) · más apps:
[github.com/NightSpec](https://github.com/NightSpec). Los dos enlaces están también abajo del
panel.

## Condiciones de uso

- FanPilot es **gratuito** pero **no es software libre**: el código no es público. Este
  repositorio solo contiene las descargas.
- Puedes usarlo en tantos Macs como quieras. No está permitido venderlo ni distribuir versiones
  modificadas.
- Se ofrece **tal cual, sin garantía**, y lo usas bajo tu propia responsabilidad (ver el aviso de
  arriba).
- FanPilot no está afiliado ni respaldado por Apple. Mac, macOS y Apple Silicon son marcas de
  Apple Inc.
