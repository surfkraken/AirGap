<p align="center">
  <img src="../airgap-logo.png" alt="AirGap Console connectivity control" width="800">
</p>

# AirGap Console

*Same mission. Full command.*

AirGap Console puts native iOS connectivity controls inside an interactive terminal, with animated status elements and an offline command center. It is a separate shortcut from [the original AirGap](../README.md), not a replacement.

## Install

**Version 1.0 | Build 100**

The signed iCloud download is pending. This page will be updated when the signed shortcut is available.

## Features

- **Go Dark:** Apply the predefined connectivity-off preset in one command.
- **Back Online:** Apply the predefined normal connectivity preset.
- **Field Control:** Select individual channels with color-coded mechanical switches.
- **Command status:** Red for disconnect requests, cyan for reconnect requests, gray for unknown settings.
- **Animated radar:** Decorative, color-coded terminal animation that works offline.
- **Blackout timer:** Track time elapsed since a full blackout request.
- **Command log:** View the last 12 issued requests in the current session.
- **Mission Briefing:** Built-in guide to the commands, interface and limitations.
- **Automatic updates:** Console checks its own release manifest on launch when connected and offers newer versions automatically, with no manual update menu.

## Connectivity presets

| Channel | Go Dark | Back Online |
|---|---|---|
| Airplane Mode | On | Off |
| Wi-Fi | Off | On |
| Bluetooth | Off | On |
| Cellular data | Off | On |

Console uses Apple Shortcuts for actual radio commands and a locally generated Safari interface for the terminal. Airplane Mode can also affect other radios. The display, clock and log represent issued requests, not verified device state. The radar is decorative.

## Privacy and updates

The terminal and commands work without internet access. No device settings, network names, command history or saved profiles are uploaded. The automatic update check retrieves only the public [release manifest](latest.json); GitHub receives ordinary network request metadata. Failed or offline checks are silent. The user decides whether to install a newer signed shortcut.

Console applies fixed presets, not saved snapshots. It is not verified RF isolation. Go Dark can interrupt calls, accessories and communications. VPN profiles, hotspot configuration, satellite services and location settings are not changed directly.

## Release history

### Version 1.0 | Build 100

Initial Console edition: interactive terminal, radar, color-coded channel selection, blackout timer, session log, adaptive reconnect highlighting and automatic update prompts.

---

Created by [SurfKraken](https://github.com/surfkraken?tab=repositories).
