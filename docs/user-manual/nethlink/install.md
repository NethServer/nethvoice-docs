---
title: Installation
sidebar_position: 1
---

# Installation

![NethLink](/img/nethlink/NethLink_scaricamento.png)

NethLink is available as a standalone desktop application. To install it:

1. Access NethVoice CTI
2. Navigate to the **Settings → Devices** section
3. Download the application in the version appropriate for your operating system
4. Install the application following the specific instructions for your operating system

NethLink is available for download from the official website: [nethserver.github.io/nethlink](https://nethserver.github.io/nethlink/)

## System Requirements {#system-requirements}

- **Windows**: Windows 10 or later
- **macOS**: macOS 13 (Ventura) or later
- **Linux**: a distribution still supported by its maker, for example a current Ubuntu LTS (AppImage). Linux is not officially supported.

:::note
macOS 13 is required from NethLink 1.8.0. On a Mac with an older macOS:

- NethLink 1.7 keeps working and does not offer the newer versions: update macOS to get them.
- An older NethLink, or a new download from NethVoice CTI, gives NethLink 1.8.0, which does not start. Install NethLink 1.7.0 instead: download the `.dmg` for your Mac (`arm64` for Apple silicon, `x64` for Intel) from the [NethLink 1.7.0 release page](https://github.com/NethServer/nethlink/releases/tag/v1.7.0).
:::

## Installation Steps by Operating System {#installation-steps-by-operating-system}

### Windows {#windows}

1. Download the `.exe` installer
2. Double-click the installer
3. Follow the installation wizard
4. Launch NethLink from the Start menu

### macOS {#macos}

1. Download the `.dmg` file
2. Open the `.dmg` file
3. Drag NethLink to the Applications folder
4. Launch from Applications folder

### Linux {#linux}

1. Download the `.AppImage` file
2. Make it executable: `chmod +x nethlink-*.AppImage`
3. Run the application or integrate it into your application menu

In a Wayland session NethLink runs through XWayland.

