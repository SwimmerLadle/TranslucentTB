<a id="top"></a>

<div align="center">

# TranslucentTB

**A transparent Windows taskbar that stays out of your way.**

Blur, acrylic or fully clear — on the desktop, in the Start menu, when a window is maximised.
One tiny background process, no ads, no telemetry.

[![Version](https://img.shields.io/badge/version-2026.1-2ea043?style=for-the-badge&labelColor=0d1117)](#download)
[![License](https://img.shields.io/badge/license-GPL--3.0-2ea043?style=for-the-badge&labelColor=0d1117)](#license)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-1f6feb?style=for-the-badge&labelColor=0d1117)](#download)

[![Download](https://img.shields.io/badge/⬇_Download_for_Windows-2ea043?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)

[English](#top) · [Deutsch](#deutsch) · [Français](#francais)

</div>

---

## What it does

TranslucentTB makes the taskbar translucent, transparent or coloured, and changes the look
automatically depending on what is on screen. Set one style for the desktop, another when a window is
maximised, another when the Start menu opens.

It is a single process that hooks the taskbar and repaints it — no theme patcher, no Explorer
replacement, nothing that breaks on the next Windows update more than usual.

## Appearance modes

| Mode | Look |
| --- | --- |
| **Blur** | Frosted glass, the classic Windows look |
| **Acrylic** | Stronger blur with a subtle noise texture |
| **Clear** | Fully transparent, icons only |
| **Opaque** | Solid colour from your accent palette |
| **Normal** | Stock taskbar, useful as a fallback state |

## Dynamic modes

Change the appearance automatically when a condition is true:

- **Maximised window** — switch to clear when a window fills the screen
- **Start menu opened** — acrylic while Start is visible
- **Search opened** — same, for Windows Search
- **Task view opened**
- **Fullscreen app** — hide the tint entirely while gaming
- **Battery saver** — optional, disable blur to save power

Combine states freely: *desktop = blur*, *maximised = clear*, *Start = acrylic*.

## Download

| Format | File | Best for |
| --- | --- | --- |
| **Installer** | `TranslucentTB-2026.1-setup.exe` | Per-user install, Start menu entry, optional autostart |
| **Portable** | `TranslucentTB-2026.1-portable.zip` | No installation, run from a USB stick |

Get the latest build: **[Releases →](../../releases/latest)**

## Install

**Installer**

1. Download `TranslucentTB-2026.1-setup.exe` and run it.
2. Finish the setup — no admin prompt, it installs per user.
3. Right-click the tray icon to choose a mode.

**Portable**

1. Download `TranslucentTB-2026.1-portable.zip`.
2. Unpack anywhere and run `TranslucentTB.exe`.

> Windows may warn about an unknown publisher — **More info → Run anyway**.

## Configuration

Settings live in `%LOCALAPPDATA%\TranslucentTB\settings.json` and can be edited by hand or deployed by
a script:

```json
{
  "desktop_appearance": { "accent": "blur", "color": "#00000000" },
  "maximised_window_appearance": { "accent": "clear" },
  "start_opened_appearance": { "accent": "acrylic" },
  "fullscreen_appearance": { "accent": "opaque", "color": "#CC000000" }
}
```

Command-line switches: `--startup`, `--no-tray`, `--config <path>`.

## FAQ

<details>
<summary><b>Does it work on Windows 11?</b></summary>
Yes. Windows 11 changed the taskbar renderer; TranslucentTB detects the build and uses the matching
implementation. Builds 22000 through 26200 are tested.
</details>

<details>
<summary><b>Why is there no blur, only a flat colour?</b></summary>
Windows disables transparency effects when “Transparency effects” is off in <i>Settings →
Personalisation → Colours</i>, or when battery saver is active. Enable the setting or switch to the
<i>Clear</i> mode.
</details>

<details>
<summary><b>Does it use much RAM or battery?</b></summary>
About 4 MB RAM and no measurable CPU at idle. Dynamic modes add a few timer callbacks per second. On
laptops, enable the battery-saver rule to drop blur when unplugged.
</details>

<details>
<summary><b>Will a Windows update break it?</b></summary>
The app re-hooks the taskbar when Explorer restarts, so it usually survives. After a major update,
restart TranslucentTB from the tray menu if the taskbar looks stock.
</details>

<details>
<summary><b>How do I uninstall?</b></summary>
Portable: exit from the tray menu and delete the folder. Installer: <i>Settings → Apps</i>. If the
taskbar keeps a custom colour, sign out and back in once.
</details>

## Feedback

Ideas and bug reports are welcome in [Issues](../../issues); screenshots of the resulting taskbar help a
lot.

## License

GPL-3.0. Based on the original [TranslucentTB](https://github.com/TranslucentTB/TranslucentTB) project.

---

<a id="deutsch"></a>
## 🇩🇪 Deutsch

**TranslucentTB — eine transparente Windows-Taskleiste, die nicht stört.**

Weichzeichnen, Acryl oder ganz klar — auf dem Desktop, im Startmenü und bei maximierten Fenstern. Ein
kleiner Hintergrundprozess, keine Werbung, keine Telemetrie.

**Modi**

- **Blur** — Milchglas-Optik
- **Acrylic** — stärkerer Weichzeichner mit Textur
- **Clear** — vollständig transparent
- **Opaque** — einfarbig in deiner Akzentfarbe
- **Dynamisch** — automatisch je nach maximiertem Fenster, Startmenü, Suche oder Vollbild

**Installation**

1. Installer oder portables ZIP von den **[Releases](../../releases/latest)** laden.
2. Installieren bzw. entpacken und starten — keine Admin-Rechte nötig.
3. Rechtsklick auf das Tray-Symbol, Modus wählen.

> Bei SmartScreen: **Weitere Informationen → Trotzdem ausführen**.

[⬆️ English](#top) · [Français](#francais)

---

<a id="francais"></a>
## 🇫🇷 Français

**TranslucentTB — une barre des tâches Windows transparente, discrète et légère.**

Flou, acrylique ou totalement transparente — sur le bureau, dans le menu Démarrer et lorsqu'une fenêtre
est agrandie. Un petit processus d'arrière-plan, sans publicité ni télémétrie.

**Modes**

- **Blur** — effet verre dépoli
- **Acrylic** — flou plus marqué avec texture
- **Clear** — entièrement transparente
- **Opaque** — couleur unie de votre palette d'accentuation
- **Dynamique** — change selon la fenêtre agrandie, le menu Démarrer, la recherche ou le plein écran

**Installation**

1. Téléchargez l'installateur ou le ZIP portable depuis les **[Releases](../../releases/latest)**.
2. Installez, ou décompressez et lancez — aucun droit administrateur requis.
3. Clic droit sur l'icône de la zone de notification pour choisir un mode.

> SmartScreen : **Informations complémentaires → Exécuter quand même**.

[⬆️ English](#top) · [Deutsch](#deutsch)
 
 
 
 
 
 
 
 
 
 
 
 
 
