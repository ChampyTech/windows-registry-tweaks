# Windows 10/11 Registry Tweaks

> **BACKUP FIRST:** Always create a full registry backup or a system restore point before applying any registry changes. Incorrect edits can prevent Windows from booting or cause unexpected system behavior.

A curated collection of Windows 10 and Windows 11 registry tweaks organized by category. Each entry includes the exact registry path, value details, a quick command to enable the tweak, and a command to revert it.

## Categories

* [Explorer and UI](./docs/explorer-and-ui.md): file explorer behavior, extensions, and visual adjustments.
* [Context Menu](./docs/context-menu.md): right-click menu layout and legacy options.
* [Privacy and Telemetry](./docs/privacy-and-telemetry.md): diagnostic data, advertising IDs, and background tracking.

## Usage Notes

* Run PowerShell or command prompt **as administrator** when modifying `HKLM` keys.
* Sign out, restart `explorer.exe`, or reboot Windows if a visual or shell change does not appear immediately.
* Verify your current value before running a revert command if a key previously had a custom setting.

## Disclaimer

This project is not affiliated with, endorsed by, or sponsored by Microsoft Corporation. Windows is a registered trademark of Microsoft Corporation.

All tweaks are provided "as is" without warranty of any kind. You are solely responsible for any damage, data loss, or system instability resulting from applying these modifications.
