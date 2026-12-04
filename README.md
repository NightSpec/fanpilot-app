<img src="screenshots/icon.png" alt="" width="96" align="left">

# FanPilot

**English** · [Español](README.es.md)

**Fan control for Apple Silicon Macs, from the menu bar.**
Free, no ads, no subscriptions.

![FanPilot in dark and light mode](screenshots/panel-en.png)

> [!WARNING]
> **Use at your own risk.** FanPilot changes your Mac's fan speed. It has several safeguards
> (below), but it has only been tested on the Macs in [Tested on](#tested-on). It is provided
> **as is, without warranty of any kind**: the author is not liable for any damage, data loss or
> hardware issues resulting from its use. If in doubt, leave it on **Auto**.

## What it does

- **Auto** (macOS decides), **Fixed**, **Curve** (speed follows temperature) and **Max** modes.
- CPU and GPU temperatures, each fan's speed, and up to 30 days of **history**.
- A **menu bar icon** that is also a meter: each blade is 25 % of the speed range, and it turns
  amber at maximum.
- English and Spanish, light and dark mode, open at login.
- Works with **VoiceOver** and the keyboard.

<img src="screenshots/menubar-meter.png" alt="Menu bar icon at each speed level" height="260">

## Safety

FanPilot is built so that, if anything goes wrong, **macOS takes back control**:

- It never goes below the **minimum speed** Apple sets for each fan.
- It returns to **Auto** when the app quits, when the Mac sleeps, on any error, and if the app
  stops responding.
- If any sensor reaches **95 °C**, it returns to Auto and locks manual mode for 2 minutes.
- On Macs it doesn't recognize, or without a temperature reading, it **only shows data**
  (read-only mode).
- The part that drives the fans is a small system service that **only accepts commands from
  FanPilot** and checks every value itself.

## Tested on

| Mac | Chip | macOS | Status |
|---|---|---|---|
| Mac Studio (2023) · `Mac14,13` | M2 Max | 27.2 | ✅ Tested: full control |
| MacBook Pro 16" (2021) · `MacBookPro18,2` | M1 Max | 26.7 | ✅ Tested: full control |
| MacBook Pro 15" (2018) · `MacBookPro15,1` | Intel Core i7 (6 cores) | 15.6 | ✅ Tested (Intel beta): readings, history and both fans |
| MacBook Air 15" (M4, 2025) · `Mac16,13` | M4 | 26.6 | ✅ Tested: read-only, no fans (temperatures and history) |
| Other Apple Silicon Macs (M1–M5) | — | 13 or later | ⚠️ Untested |
| Fanless Macs (MacBook Air) | — | — | ℹ️ Read-only (nothing to control) |
| Intel Macs | — | 13 or later | 🧪 Beta (since 0.5.1): looking for testers |

On untested Macs it may work, stay read-only, or report an error (and then return to Auto).
**Tried it on another Mac?** Please tell us in [Issues](../../issues) with the model, chip and
macOS version, and I'll add it to the table.

> [!NOTE]
> **Intel support is in beta.** Since 0.5.1 the same app runs on Intel Macs, but we haven't
> tested it on many yet. Have an Intel Mac? Install it as usual and tell us how it works with
> **Report a problem** in the panel or in [Issues](../../issues).
> FanPilot keeps improving with every version.

## Install

Requirements: **macOS 13 or later** on an **Apple Silicon** Mac, or an Intel Mac (beta).

**With Homebrew (recommended)**

```bash
brew install --cask NightSpec/tap/fanpilot
```

**Direct download:** get `FanPilot-x.y.dmg` from the [latest release](../../releases/latest),
open it and drag **FanPilot** to *Applications*.

### First launch

1. **Open it.** macOS will say it can't verify the developer (see
   [why](#why-macos-warns-on-first-launch)). Go to **System Settings → Privacy & Security** and
   click **Open Anyway**, near the bottom (Homebrew prints this too). Shortcut to that screen:
   `open "x-apple.systempreferences:com.apple.settings.PrivacySecurity.extension"`

   ![Privacy & Security: Open Anyway](screenshots/open-anyway-en.png)
2. **Press "Turn on"** in the panel and allow FanPilot under *Login Items → Allow in the
   Background* (Touch ID or password, **only once**). FanPilot opens that screen for you and
   shows a small step-by-step guide beside it, which closes by itself once it's allowed.

Until you turn it on, macOS keeps controlling the fans and FanPilot only shows data.

> [!NOTE]
> **This warning will go away.** In the future FanPilot will move to an official Apple Developer
> license, signed and notarized by Apple. Right now the project doesn't have enough support to
> cover it ([more](#why-macos-warns-on-first-launch)).

![Turn on fan control](screenshots/activate-en.png)

## Update

**From version 0.6.0 FanPilot updates itself.** When a new version is out it downloads it, checks
that it is signed by us (anything else is refused), replaces the app and reopens it in a few
seconds; fans go back to Auto. Turn off **Install them automatically** at the bottom of the panel
to do it with the **Install and restart** button instead. Versions up to 0.5.2 need one update
by hand, in one of these ways.

With Homebrew:

```bash
brew trust nightspec/tap
brew upgrade --cask fanpilot
```

`brew trust` is needed once per Mac: Homebrew 7 doesn't update apps from taps you haven't
trusted (installing with the full name only trusts it for that one command). Or download the new
`.dmg` and drag FanPilot to *Applications* again.

If Homebrew keeps installing an old version (`brew info --cask nightspec/tap/fanpilot` shows an
older one than the latest release), its copy of the tap is out of date: run `brew trust
nightspec/tap && brew update`. Have only one of `fanpilot` and `fanpilot@beta` installed: both
install the same app.

The app **tells you** when a new version is out (it checks when it opens and every 15 minutes; a
small arrow on the menu bar icon and a notice at the top of the panel). The notice installs it,
or if that can't be done shows the Homebrew command (with a Copy button) and the download, and
you can also hide it or skip that version. After an update, a check mark on the menu bar icon and
an "Updated to" line at the top of the panel tell you it happened. Usually there's nothing else to do; if a version changes the system service, the
app asks you to **allow FanPilot again** in *Login Items* (turn it off and on), and that
version's release notes say so. This happens because the app isn't signed by Apple yet.

## Uninstall

1. In FanPilot, switch off **Fan control** at the bottom of the panel (macOS takes back control of
   the fans).
2. `brew uninstall --cask fanpilot`, or drag FanPilot to the Trash.

## Why macOS warns on first launch

FanPilot is a free personal project. For now it is signed with its own certificate and is **not
notarized by Apple**, because that needs a paid Apple Developer account. That's why macOS asks
you to click "Open Anyway" the first time.

**The plan:** in the future we'll switch to an **official Apple Developer license** to sign and
notarize the app, so it opens without warnings. Right now FanPilot doesn't have enough support to
pay for it; as support grows, that's the first thing it will go to, along with new improvements.
If you'd like to help make that happen, see [Support](#support).

## Privacy

FanPilot **collects no usage data**. It connects to the internet for these things only:

- **Checking this repository for a new version** (when the app opens and every 15 minutes) and,
  when there is one, downloading it from this repository's release. It sends nothing about you
  or your Mac. You can turn it off at the bottom of the panel (**Check for updates automatically**), and
  check by hand anytime with **Check now** next to the version.
- **Reading the list of withdrawn versions** (`blocked-versions.json` in this repository) when the
  app opens and when you open the panel, even with update checks off (from version 0.6.4). If
  your version has a serious bug and was withdrawn, FanPilot stops, hands the fans back to macOS
  and only offers the update. It sends nothing about you or your Mac.
- **Error reports, only if you agree** (from version 0.5.0). FanPilot asks once; off by
  default, and you can change it anytime with **Send error reports** at the bottom of the panel.

### Error reports and Sentry

We use [Sentry](https://sentry.io), a service for finding bugs, to learn when FanPilot fails on
someone's Mac and fix it. Reports are stored on Sentry's servers in the EU and only we can see
them. They hold **bug data only**, nothing about you:

| Sent | Never sent |
|---|---|
| What failed: a crash (its report, with your user folder removed), a fan control error, a lost temperature reading, the overheat guard, a helper that stops answering. And **once per Mac**, that FanPilot works there (the helper answers, and on Macs with fans, that they follow manual mode) | Your name, email or user name |
| FanPilot and macOS versions, and how FanPilot was installed (Homebrew or disk image) | Your IP address or location (Sentry is set not to store them) |
| Mac model and chip (e.g. `Mac14,13`, M2 Max) and the app language | Serial number or any ID for your Mac or for you |
| | Your files, other apps or anything you do on your Mac |

No usage statistics and no tracking: apart from that one "works on this Mac" note (from version 0.6.7), if nothing fails, nothing is sent. At most 20 reports a
day, and the same problem once a day.

### Report a problem

Something not working? Press **Report a problem** at the bottom of the panel and tell us what
happened. It reaches us through Sentry with the same Mac details as an error report, plus your
email only if you write it (so we can reply). No GitHub account needed, and it doesn't depend on
the error reports switch: it's sent only when you press **Send**. If you prefer a public report,
**Open on GitHub** fills in a new [issue](https://github.com/NightSpec/fanpilot-app/issues) for you.

The part that drives the fans never connects to the internet.

## Support

If you find it useful, you can [buy me a coffee on Ko-fi](https://ko-fi.com/francocores) ♥
Every contribution brings the signed and notarized version closer.

## More from NightSpec

FanPilot is made by **NightSpec**. Website: [nightspec.dev](https://nightspec.dev) · more apps:
[github.com/NightSpec](https://github.com/NightSpec). Both are also at the bottom of the panel.

## Terms of use

- FanPilot is **free** but **not open source**: the code is not public. This repository only
  holds the downloads.
- You may use it on as many Macs as you like. Selling it or distributing modified versions is
  not allowed.
- It is provided **as is, without warranty**, and you use it at your own risk (see the warning
  above).
- FanPilot is not affiliated with or endorsed by Apple. Mac, macOS and Apple Silicon are
  trademarks of Apple Inc.
