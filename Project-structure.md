**English** | [Polski](Project-structure-PL)

# Project structure

- `App.axaml` / `App.axaml.cs` / `Program.cs` — Avalonia app entry point (`FluentTheme`, theme, language, single-instance mutex).
- `Configuration/` — settings (`AppSettings`), monitor profiles (`MonitorProfile`), curve points (`CurvePoint`), Windows/Linux autostart (`Autostart`).
- `Platform/` — short CLI runner with timeout (`ProcessRunner`).
- `Resources/` — `.resx` resources (`Strings.resx`, `Strings.en.resx`) and typed wrapper (`Strings.cs`).
- `Camera/`:
  - shared: `AmbientLightService`, `CameraPlatform`, `CameraLightSensor`, `CameraPreviewService`, `CameraModels`.
  - `Windows/` — `DirectShowInterop` (camera enumeration and `IAMStreamConfig`).
  - `Linux/` — `LinuxV4l2Capture` (native `libc` V4L2 capture, format/resolution/FPS enumeration, read-only exposure/gain), `LinuxV4l2Interop` (`/sys/class/video4linux` with `index == 0` filter, `v4l2-ctl` fallback).
- `Brightness/`:
  - shared: `BrightnessMapper`, `IBrightnessBackend`, `MonitorOption`, `BrightnessController`.
  - `Windows/` — `WmiBrightnessBackend`, `DdcBrightnessBackend`, `MonitorNative`.
  - `Linux/` — `LinuxBacklightBackend`, `KdeScreenBrightnessBackend`, `LinuxDdcBackend`, `LinuxI2cDdcReader`, `LinuxI2cPermissions`.
- `UI/` — tray (`TrayApp`), icon (`TrayIconFactory`), shared layout helpers (`UiHelpers`), curve editor (`CurveEditorControl`), windows (`SettingsWindow`, `CameraSettingsWindow`, `AboutWindow`, `DialogWindow`).
- `tests/AmbientBrightness.Tests/` — unit tests for curve mapping, profile migration, tooltip formatting, and Linux backends/parsers.
- `.github/workflows/release.yml` — tag-triggered (`v*`) CI build, tests, single-file packaging (including `LICENSE`), and GitHub Release publishing.
