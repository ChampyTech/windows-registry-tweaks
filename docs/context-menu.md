# Context Menu Tweaks

[Back to README](../README.md)

> Paste these commands into Command Prompt. Sign out or restart your PC once you are done so the changes take effect.

## Restore Classic Context Menu in Windows 11

Restores the full classic right-click context menu in Windows 11 instead of the compact menu with "Show more options".

**Enable:**
```cmd
reg add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve && taskkill /f /im explorer.exe && start explorer.exe
```

**Disable:**
```cmd
reg delete "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}" /f && taskkill /f /im explorer.exe && start explorer.exe
```

## Add "Command Prompt Here" to Folder Background Context Menu

Adds a "Command Prompt Here" entry when right-clicking inside an open folder or on the desktop. Run Command Prompt as administrator for this tweak.

**Enable:**
```cmd
reg add "HKCR\Directory\Background\shell\CmdHere" /ve /t REG_SZ /d "Command Prompt Here" /f && reg add "HKCR\Directory\Background\shell\CmdHere\command" /ve /t REG_SZ /d "cmd.exe /s /k pushd \"%V\"" /f
```

**Disable:**
```cmd
reg delete "HKCR\Directory\Background\shell\CmdHere" /f
```
