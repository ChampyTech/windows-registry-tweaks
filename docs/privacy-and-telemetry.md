# Privacy and Telemetry Tweaks

[Back to README](../README.md)

> Paste these commands into Command Prompt. Sign out or restart your PC once you are done so the changes take effect.

## Disable Advertising ID for Current User

Turns off the per-user advertising ID used by apps to serve more relevant ads based on app usage.

**Enable:**
```cmd
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo" /v Enabled /t REG_DWORD /d 0 /f
```

**Disable:**
```cmd
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo" /v Enabled /t REG_DWORD /d 1 /f
```

## Disable Tailored Experiences with Diagnostic Data

Prevents Windows from using diagnostic data to offer tailored tips, ads, and recommendations.

**Enable:**
```cmd
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Privacy" /v TailoredExperiencesWithDiagnosticDataEnabled /t REG_DWORD /d 0 /f
```

**Disable:**
```cmd
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Privacy" /v TailoredExperiencesWithDiagnosticDataEnabled /t REG_DWORD /d 1 /f
```

## Disable Activity History Feed

Stops Windows from collecting user activity history and sending it across devices. Run Command Prompt as administrator for this tweak.

**Enable:**
```cmd
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\System" /v EnableActivityFeed /t REG_DWORD /d 0 /f
```

**Disable:**
```cmd
reg delete "HKLM\SOFTWARE\Policies\Microsoft\Windows\System" /v EnableActivityFeed /f
```
