# Zen Launcher

A fast, lightweight and secure launcher for **Minecraft: Java Edition** on Windows, built with Rust and Tauri.

> Zen is in active development. Downloads will be published on the [Releases](../../releases) page of this repository.

## Features

- **Official Microsoft sign-in.** Sign-in happens on Microsoft's own page (microsoft.com/link) using the device code flow, so Zen never sees your password.
- **Ownership is always verified.** You can't play without a Microsoft account that owns Minecraft: Java Edition. Offline play is only available for accounts that have already signed in online.
- **Installations.** You can keep separate installations for any Minecraft version with Fabric, Quilt, Forge or NeoForge.
- **Mods and modpacks.** Search, install and update mods, resource packs, shaders, data packs and modpacks from Modrinth.
- **Verified downloads.** Every game file and mod is checked against its published hash before it is written to disk.
- **Worlds and backups.** You can back up, restore and manage worlds, and browse screenshots.
- **Skins.** You can change your skin and preview it in 3D.
- **Servers.** You can save servers and see live ping and player counts.
- **Crash help.** Common crash causes (memory, Java version, missing or incompatible mods, graphics drivers) are explained in plain language.
- **Performance.** Zen picks RAM and JVM settings for you, and the launcher steps aside while you play.
- **16 languages.**

## Privacy and security

- Your refresh token is stored encrypted in Windows Credential Manager. Your Minecraft access token is kept in memory only and never reaches the UI.
- No analytics or tracking.
- Launcher updates are signed, and each update is verified before it is installed.

## Requirements

- Windows 10 or 11 (64-bit)
- A Microsoft account that owns Minecraft: Java Edition

## Disclaimer

Zen Launcher is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.
