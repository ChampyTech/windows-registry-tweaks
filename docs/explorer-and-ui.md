# Explorer and UI Tweaks

[Back to README](../README.md)

> Paste these commands into Command Prompt. Sign out or restart your PC once you are done so the changes take effect.

## Show File Extensions in File Explorer

Displays filename extensions (such as `.txt`, `.exe`, `.jpg`) for known file types in File Explorer.

**Enable:**
```cmd
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" /v HideFileExt /t REG_DWORD /d 0 /f
```

**Disable:**
```cmd
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" /v HideFileExt /t REG_DWORD /d 1 /f
```

## Show Hidden Files and Folders

Makes hidden files and folders visible inside File Explorer.

**Enable:**
```cmd
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" /v Hidden /t REG_DWORD /d 1 /f
```

**Disable:**
```cmd
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" /v Hidden /t REG_DWORD /d 2 /f
```

## Disable Snap Assist Flyout on Layout Hover

Prevents Windows 11 from showing the Snap Layouts flyout when hovering over the window maximize button.

**Enable:**
```cmd
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" /v EnableSnapAssistFlyout /t REG_DWORD /d 0 /f
```

**Disable:**
```cmd
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" /v EnableSnapAssistFlyout /t REG_DWORD /d 1 /f
```

## Mouse Hover Time (250 ms)

Reduces the time Windows waits before triggering hover effects and tooltips when you rest the cursor over an item.

**Enable:**
```cmd
reg add "HKCU\Control Panel\Mouse" /v MouseHoverTime /t REG_SZ /d 250 /f
```

**Disable:**
```cmd
reg add "HKCU\Control Panel\Mouse" /v MouseHoverTime /t REG_SZ /d 400 /f
```
