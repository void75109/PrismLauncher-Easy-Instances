![Prism Launcher - Easier Modpack Management](assets/banner.png)

# Prism Launcher

**Prism Launcher is an open-source Minecraft launcher for players who want easier modpack management and separate configurations for different Minecraft installations.**

Based on the MultiMC project, Prism Launcher provides an organized way to create, configure, launch and maintain multiple Minecraft instances. Each instance can have its own collection of mods, resource packs, shader packs, game settings and Java configuration. This makes switching between modded and vanilla setups straightforward without repeatedly rebuilding a single installation.

The launcher integrates with Modrinth and CurseForge for individual mod installation and updates, while also supporting modpack downloads from several popular distribution platforms. Its Qt-based desktop interface combines instance management, account configuration, mod-loader installation and game launching in one application.

**Project attribution:** This is an independent presentation of Prism Launcher, developed by the PrismLauncher team. The original project is an application, not a documentation project. This page does not represent an official Prism Launcher publication or a separately implemented build. Official installers and releases are distributed through the project's website and GitHub repository.

## Installation

**Download the Windows application**

1. Open the repository's [Releases](../../releases) page.
2. Download the latest release archive **`Prism Launcher - Easier Modpack Management 4.0.2.zip`**.
3. Extract the archive into a folder of your choice.
4. Keep **`Prism Launcher - Easier Modpack Management 4.0.2.exe`** and `libvlc.dll` together in that folder.
5. Double-click **`Prism Launcher - Easier Modpack Management 4.0.2.exe`** to launch the application.

## What's new

The following improvements are documented in the upstream Prism Launcher releases.

- **Prism Launcher 12.0.0:** Introduced instance template folder support and the ability to lock individual mod updates. These additions provide more control over reusable instance configurations and mod maintenance.
- **Prism Launcher 12.0.0:** Added a configurable pre-load command and improvements to world management, including moving import, copy and delete operations into background tasks.
- **Prism Launcher 11.1.1:** Fixed a path traversal vulnerability involving CurseForge modpack overrides, improving the handling of imported modpack content.
- **Prism Launcher 11.1.0:** Added warnings about embedded mods when manually importing Modrinth and CurseForge modpacks, helping users identify potentially untrusted content.

## Features

- **Independent Minecraft Instances:** Create multiple installations with separate configurations, mods, resource packs, shader packs and game settings. Keep different modded environments isolated.
- **Modrinth Integration:** Browse, install and update individual mods through the Modrinth integration. Mod selection can account for the Minecraft version and mod loader.
- **CurseForge Integration:** Install individual mods and supported modpacks from CurseForge, with integrated download and management workflows.
- **Modpack Management:** Import and maintain modpacks from supported sources, including Modrinth, CurseForge, Technic and Feed The Beast.
- **Mod Loader Installation:** Install supported loaders such as Forge, Fabric and Quilt without manually assembling the required launcher configuration.
- **Java Configuration:** Configure Java runtime selection, memory allocation and JVM arguments. Automatic Java detection and managed runtime downloads are also supported.
- **Account Management:** Manage multiple Minecraft accounts within the launcher and switch between account configurations.
- **Customization:** Configure launcher themes, interface preferences, instance organization and other application settings.

## Overview

![Features](assets/features.png)

Prism Launcher organizes Minecraft installations into independent instances. Rather than relying on one shared game directory and configuration, each instance maintains its own game environment.

The instance management system provides access to game versions, mod loaders, mods, resource packs, shader packs and configuration files. Users can create new instances, duplicate existing setups and maintain different combinations of Minecraft versions and modifications.

Integrated Modrinth and CurseForge support simplifies mod discovery and installation. The launcher can use platform metadata to identify compatible downloads and manage updates. Modpack support extends this workflow to complete collections of game modifications and configurations.

The desktop application is built using the Qt framework and the C++ programming language. Its cross-platform design supports Windows, macOS and Linux.

## Compatibility

Prism Launcher supports:

- **Windows:** Official desktop releases are available.
- **macOS:** Official application distributions are available.
- **Linux:** Multiple distribution formats and community packaging options are available.
- **Minecraft:** Supports multiple game versions and supported mod-loader configurations.
- **Mod loaders:** Forge, Fabric, Quilt and other documented supported loaders.

Java runtime requirements depend on the Minecraft version being launched. The launcher provides Java configuration and runtime management functionality to help select an appropriate environment.

## Usage

1. Obtain Prism Launcher from the official [download website](https://prismlauncher.org/download/).
2. Start the application and configure or add your Minecraft account.
3. Create a new instance and select the Minecraft version you want to use.
4. Choose an appropriate mod loader when creating a modded instance.
5. Install individual mods or import a modpack using the supported Modrinth, CurseForge and other integrations.
6. Configure the instance's Java runtime and memory settings as needed, then launch Minecraft.

For detailed instructions about individual settings and supported workflows, consult the [official Prism Launcher Wiki](https://prismlauncher.org/wiki/).

## Security

Prism Launcher downloads game components, modpacks and modifications from external distribution services, so users should consider the source and trustworthiness of imported content. The project has documented security fixes for imported modpack handling, including the path traversal fix in version 11.1.1. Keep the launcher updated and review unfamiliar modifications before using them.

## License

Prism Launcher is distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

The original project is maintained by the PrismLauncher development team and is publicly available on GitHub.

- Prism Launcher source repository
- [Official website](https://prismlauncher.org/)
- [Official downloads](https://prismlauncher.org/download/)
- License information

The GPL-3.0 license governs applicable source-code redistribution, modification and distribution obligations. Anyone redistributing covered software must comply with the license, including applicable copyright notices and source-code requirements.

The Prism Launcher logo and related assets have separate licensing terms, including CC BY-SA 4.0. Consult the project's licensing information before reusing its branding or artwork.
