[English](Build-and-tests) | **Polski**

# Budowanie i testy

## Wymagania
- .NET 8 SDK
- Opcjonalnie na Linuxie: `v4l-utils` (`v4l2-ctl` jako fallback do listy rozdzielczości/FPS), `ddcutil` (fallback CLI poza KDE).

## Uruchomienie ze źródeł
```bash
dotnet run -c Release
```

## Publikacja do jednego pliku (self-contained)
Oficjalne wydania budowane są jako self-contained, dzięki czemu użytkownik nie musi instalować .NET 8:

Windows:
```bash
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true
```

Linux:
```bash
dotnet publish -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true
```

*(Użyj `--self-contained false`, jeśli chcesz mniejszą binarkę wymagającą .NET 8 Desktop Runtime.)*

## Testy jednostkowe
```bash
dotnet run -c Release --project tests/AmbientBrightness.Tests/AmbientBrightness.Tests.csproj
```

Lekki zestaw testów (bez dodatkowych zależności NuGet) obejmujący:
- `BrightnessMapper` (domyślna krzywa, sortowanie, clampowanie, interpolacja liniowa, równe `Luma`)
- `AppSettings.GetMonitorProfile` (zapisane profile i migracja legacy)
- `CameraPlatform.NormalizeLuma`
- `LinuxV4l2Interop` (parsery rozdzielczości/FPS i zakresu ekspozycji)
- `LinuxBacklightBackend.IsOutputEnabled`
- `LinuxDdcBackend` (`ParseDisplays`, `ParseVcpBrightness`)
- `KdeScreenBrightnessBackend` (`ParseDisplayNames`, `ParseDisplayProperties`, `BuildStableKey`, `IsStillConnected`)
- `LinuxI2cDdcReader` (`ParseVcpBrightnessResponse`, `ParseEdidModelName`, `DoesEdidMatchMonitor`)
- `LinuxI2cPermissions` (`IsExternalConnectorName`, `IsValidUserName`)
- `TrayApp.ShortenMonitorName`
