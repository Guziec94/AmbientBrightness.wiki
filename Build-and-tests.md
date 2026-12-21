**English** | [Polski](Build-and-tests-PL)

# Build & tests

## Prerequisites
- .NET 8 SDK
- Optional on Linux: `v4l-utils` (`v4l2-ctl` fallback for listing resolutions/FPS), `ddcutil` (CLI fallback on non-KDE desktops).

## Run from source
```bash
dotnet run -c Release
```

## Single-file publish (self-contained)
Official releases are built self-contained so end users do not need .NET 8 installed:

Windows:
```bash
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true
```

Linux:
```bash
dotnet publish -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true
```

*(Pass `--self-contained false` instead if you want a smaller binary requiring .NET 8 Desktop Runtime.)*

## Unit tests
```bash
dotnet run -c Release --project tests/AmbientBrightness.Tests/AmbientBrightness.Tests.csproj
```

Lightweight test suite (zero extra NuGet dependencies) covering:
- `BrightnessMapper` (curve fallback, sorting, clamping, linear interpolation, duplicate `Luma`)
- `AppSettings.GetMonitorProfile` (saved profiles and legacy migration)
- `CameraPlatform.NormalizeLuma`
- `LinuxV4l2Interop` (resolution/FPS and exposure-range parsers)
- `LinuxBacklightBackend.IsOutputEnabled`
- `LinuxDdcBackend` (`ParseDisplays`, `ParseVcpBrightness`)
- `KdeScreenBrightnessBackend` (`ParseDisplayNames`, `ParseDisplayProperties`, `BuildStableKey`, `IsStillConnected`)
- `LinuxI2cDdcReader` (`ParseVcpBrightnessResponse`, `ParseEdidModelName`, `DoesEdidMatchMonitor`)
- `LinuxI2cPermissions` (`IsExternalConnectorName`, `IsValidUserName`)
- `TrayApp.ShortenMonitorName`
