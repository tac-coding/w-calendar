# W Calendar

Windows 11 taskbar calendar flyout built with WPF on .NET 10, published by TC Tools.

## Features

- Free: 1 Google or HTTPS iCal account, month grid, daily agenda, 1-click meeting join, taskbar clock click replacement, custom global hotkey, and Dark mode.
- Pro (7-day free trial, $2.49 Store unlock): Unlimited Google and Outlook / Microsoft 365 accounts, inline event creation/editing and recurring rules, desktop meeting reminder toasts, and Light / System theme with Windows accent color.

## Folder layout

- `WCalendar.exe` : Single-file Release executable
- `WCalendar_1.0.0.0_x64.msix` : Microsoft Store MSIX package
- `src/` : Source (`Models/`, `Services/`, `Views/`, `Assets/`), `WCalendar.csproj`, `app.manifest`, `Package.appxmanifest`
- `PRIVACY.md` : Local-only privacy policy
- `publish-store.ps1` : Publishes `WCalendar.exe` and packs `WCalendar_1.0.0.0_x64.msix` via `makeappx.exe`

## Build & verify

```powershell
powershell -ExecutionPolicy Bypass -File .\publish-store.ps1
.\WCalendar.exe --self-test | Out-String
```

## CLI flags

- `--background` : Start in the system tray without opening the flyout
- `--self-test` : Run automated security, license, sync, and geometry checks
- `--diagnostics` : Print detected taskbar/clock geometry and local status
