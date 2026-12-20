[English](Known-limitations) | **Polski**

# Znane ograniczenia

- Część sterowników nie udostępnia bieżącej ekspozycji / wzmocnienia w trybie auto — w takim przypadku używana jest surowa luminancja klatki.
- Włączenie „Współdzielenia kamery wielu aplikacjom” w Windows 11 pozwala używać kamery równolegle z Teams, ale może ograniczyć wybór rozdzielczości (np. tylko `1280×720`).
- Natywne przechwytywanie V4L2, sterowanie podświetleniem przez `systemd-logind` oraz sterowanie monitorem zewnętrznym przez KDE Plasma 6 `org.kde.ScreenBrightness` + `libddcutil5` (`/dev/i2c-*`) zostały przetestowane na Kubuntu 26.10 (KDE Plasma / Wayland, DELL S3422DWG); samodzielny fallback przez CLI `ddcutil` nie był jeszcze testowany na fizycznym sprzęcie.
- Po nadaniu uprawnień do grupy `i2c` na Linuxie wymagane jest wylogowanie/ponowne zalogowanie (lub restart), aby sesja i KDE PowerDevil zaczęły używać sprzętowego DDC/CI.
- Telewizory podłączone przez HDMI (np. Philips FTV) zazwyczaj nie udostępniają protokołu DDC/CI (adres I2C `0x37`), więc nie można sterować ich podświetleniem sprzętowo.
- Wykrywanie nieobsługiwanych monitorów zewnętrznych (bez DDC/CI, przełącznik z ikoną oka) oraz filtrowanie nieaktualnych wpisów po EDID działają obecnie wyłącznie na Linuxie.
