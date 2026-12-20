[English](Project-structure) | **Polski**

# Struktura projektu

- `App.axaml` / `App.axaml.cs` / `Program.cs` — start aplikacji Avalonia (`FluentTheme`, motyw, język, mutex pojedynczej instancji).
- `Configuration/` — ustawienia (`AppSettings`), profile monitorów (`MonitorProfile`), punkty krzywej (`CurvePoint`), autostart Windows/Linux (`Autostart`).
- `Platform/` — uruchamianie krótkich narzędzi CLI z timeoutem (`ProcessRunner`).
- `Resources/` — zasoby `.resx` (`Strings.resx`, `Strings.en.resx`) i typowany wrapper (`Strings.cs`).
- `Camera/`:
  - wspólne: `AmbientLightService`, `CameraPlatform`, `CameraLightSensor`, `CameraPreviewService`, `CameraModels`.
  - `Windows/` — `DirectShowInterop` (enumeracja kamer i `IAMStreamConfig`).
  - `Linux/` — `LinuxV4l2Capture` (natywne przechwytywanie V4L2 przez `libc`, enumeracja formatów/rozdzielczości/FPS, odczyt ekspozycji i `gain`), `LinuxV4l2Interop` (`/sys/class/video4linux` z filtrem `index == 0`, fallback `v4l2-ctl`).
- `Brightness/`:
  - wspólne: `BrightnessMapper`, `IBrightnessBackend`, `MonitorOption`, `BrightnessController`.
  - `Windows/` — `WmiBrightnessBackend`, `DdcBrightnessBackend`, `MonitorNative`.
  - `Linux/` — `LinuxBacklightBackend`, `KdeScreenBrightnessBackend`, `LinuxDdcBackend`, `LinuxI2cDdcReader`, `LinuxI2cPermissions`.
- `UI/` — tray (`TrayApp`), ikona (`TrayIconFactory`), wspólne helpery layoutu (`UiHelpers`), edytor krzywej (`CurveEditorControl`), okna (`SettingsWindow`, `CameraSettingsWindow`, `AboutWindow`, `DialogWindow`).
- `tests/AmbientBrightness.Tests/` — testy jednostkowe mapowania krzywej, migracji profili, tooltipa oraz backendów/parserów Linux.
- `.github/workflows/release.yml` — workflow GitHub Actions dla tagów `v*` (testy, publikacja single-file z plikiem `LICENSE`, tworzenie GitHub Release).
