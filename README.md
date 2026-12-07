<p align="center">
  <img src="airgap-logo.png" alt="AirGap connectivity control" width="800">
</p>

# AirGap

*Vanish from the grid. Return on your terms.*

Take control of your iPhone's connectivity without hunting through Settings. Go dark with one tap, selectively cut individual channels, and get back online when the coast is clear.

## Install the shortcut

### [Download AirGap for iOS](https://www.icloud.com/shortcuts/a82db030759b48e1ad43f3a5f24e2578)

**Version 1.0 | Build 107**

Open the link on your iPhone and add AirGap to Apple Shortcuts. No companion app required.

## Command terminal

- **Go Dark:** Apply a predefined connectivity-off profile.
- **Back Online:** Restore the predefined normal connectivity profile.
- **Field Control:** Disconnect or reconnect selected channels.
- **Mission Briefing:** Built-in terminal-style PDF guide.
- **Automatic Updates:** Optional checks after restoring connectivity, or check manually in Settings.
- **SurfKraken GitHub:** Browse all available shortcuts from Settings.

## Connectivity profiles

| Channel | Go Dark | Back Online |
|---|---:|---:|
| Airplane Mode | On | Off |
| Wi-Fi | Off | On |
| Bluetooth | Off | On |
| Cellular data | Off | On |

Field Control lets you choose any combination of individual settings. Switching Airplane Mode may also affect other radios under iOS.

## Operational security

AirGap does not capture your current settings, collect network names, carrier details, or save device profiles. It uses native Shortcuts actions and locally generated menus. The optional update preference is stored within Shortcuts. Update checks retrieve the public release manifest, and updates are never installed without your choice.

**Important:** AirGap applies predefined settings, not a snapshot. It is not verified RF isolation and may interrupt calls, connected accessories, and communications. VPN configuration, hotspot configuration, satellite services, and location settings are not changed directly.

## Release history

### Version 1.0 | Build 107

Updated native terminal shortcut icon with black background and corrected the Mission Briefing build number.

### Version 1.0 | Build 106

Updated signed iCloud release.

### Version 1.0 | Build 105

Initial public release: full blackout and restoration, selective channel control, green terminal icons, a black-and-green Mission Briefing, and optional automatic updates.

To check for updates manually, run AirGap and open **Settings → Automatic Updates → Check Now**. Enable automatic updates if you want checks after Back Online.

---

Created by [SurfKraken](https://github.com/surfkraken?tab=repositories).
