![Zen Launcher](img/zen-launcher-cover.jpg)

**English** · [Türkçe](README.tr.md)

Zen Launcher keeps your Minecraft: Java Edition versions, mods, worlds, servers and skins in one app for Windows and Linux. It is built with Rust and Tauri.

[Website](https://zenlauncher.net) · [Privacy](https://zenlauncher.net/gizlilik) · [Report a problem](../../issues/new/choose)

## Download

| System | File |
| --- | --- |
| Windows 10 and 11 | `Zen_…_x64-setup.exe` |
| Linux, most distributions | `Zen_…_amd64.AppImage` |
| Ubuntu, Debian, Mint | `Zen_…_amd64.deb` |

**[Get the latest version](../../releases/latest)**. Zen tells you when a new version is out and updates itself after you confirm.

### Windows shows a blue SmartScreen warning

The installer does not have a paid code-signing certificate yet, so Windows does not recognise its publisher. If you downloaded it from this page and want to continue, choose **More info**, then **Run anyway**.

<img src="img/smartscreen.webp" width="400" alt="Windows SmartScreen warning in Turkish, with the Run anyway button outlined">

The screenshot is from a Turkish version of Windows; the outlined button is **Run anyway**. If you would rather not do this, install Zen from the [Microsoft Store](https://apps.microsoft.com/detail/9N3JKF240DD6). The warning does not appear there.

### Starting the AppImage on Linux

Right-click the file, open **Properties**, allow it to run as a program, then double-click it. Linux support is new, so please [report](../../issues/new/choose) anything that does not work.

## Features

### Every instance stays separate

Each instance has its own version, mods and worlds, so breaking one leaves the others untouched. Vanilla, Fabric, Quilt, Forge and NeoForge are supported. You can import instances from Prism Launcher, PolyMC, CurseForge and the official launcher, or open an `.mrpack` file.

![Instances page with five example instances](img/installations.webp)

### Mods and modpacks from Modrinth and CurseForge

Search both catalogues inside the launcher. Zen picks the file that matches your instance and installs mods, modpacks, resource packs, shaders and data packs.

![Modpack search results](img/modpacks.webp)

### Crashes explained in plain language

Zen recognises common causes such as low memory, the wrong Java version, a missing or incompatible mod, or a graphics driver fault, and tells you what to try next.

![Game log with a crash explanation at the top](img/crash-help.webp)

### Servers and skins

See player counts and ping before you join, then connect straight from the launcher. Keep your skins in a library and preview them in 3D before you wear them.

| Servers | Skins |
| --- | --- |
| ![Servers page](img/servers.webp) | ![Skin library with a 3D preview](img/skins.webp) |

### Also included

- World backups and restore, plus a screenshot gallery
- Memory and Java settings chosen for your computer, which you can change
- Interface in 16 languages

## Security and privacy

- **Sign-in:** you sign in on Microsoft's own page. Zen never sees your password.
- **Session:** your session key is stored only on your computer, in Windows Credential Manager or in GNOME Keyring or KWallet on Linux.
- **Downloads:** game files and mods from Modrinth and CurseForge are checked against their published hashes.
- **Tracking:** there are no ads and nothing that identifies you. Once a day Zen reports that it was opened, with only its version and your operating system; we keep daily totals by country and do not store IP addresses. The Microsoft Store version does not send this. A problem report is sent only when you press Send.

Read the full [privacy policy](https://zenlauncher.net/gizlilik).

## Requirements

- 64-bit Windows 10 or 11, or 64-bit Linux (Ubuntu 22.04 or newer, or similar)
- On Linux, GNOME Keyring or KWallet to stay signed in
- A Microsoft account that owns Minecraft: Java Edition

A macOS version is planned.

## Feedback

Report bugs and suggest features in [Issues](../../issues). For security problems or anything private, write to [glassbitgamesstudio@gmail.com](mailto:glassbitgamesstudio@gmail.com).

This repository is for releases and feedback. It does not contain the source code.

---

Zen Launcher is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft. Instances and servers in the screenshots are examples. Modpacks belong to their creators.
