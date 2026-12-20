[English](How-it-works) | **Polski**

# Jak to działa

## Pomiar jasności otoczenia
- Przy interwale `> 1 s` kamera otwierana jest tylko na czas pomiaru (4 klatki rozgrzewki + 1 klatka pomiarowa); przy `0–1 s` uchwyt przechwytywania pozostaje cały czas otwarty dla najmniejszych opóźnień.
- Jeden wspólny serwis `AmbientLightService` zasila jednocześnie sterowanie jasnością ekranu i podgląd na żywo na krzywej.
- Na **Windowsie** luminancja Rec.601 liczona jest bezpośrednio ze średniej BGR (`Cv2.Mean`).
- Na **Linuxie** natywny backend V4L2 w czystym C# (`libc` `open`/`ioctl`/`mmap`/`poll` z `O_CLOEXEC`) odczytuje formaty `YUYV`/`MJPEG`/`NV12`/`GREY` bez zależności od OpenCV i narzędzi CLI.
- Podgląd na żywo pozostaje w natywnym trybie auto-ekspozycji (z pulą buforów `WriteableBitmap` i porzucaniem zaległych klatek). Pomiar tymczasowo blokuje domyślne/środkowe wartości ekspozycji i wzmocnienia (`gain`), a po zwolnieniu uchwytu przywraca poprzednie ustawienia.

## Backendy jasności
- **Windows**:
  - WMI (`WmiMonitorBrightness` / `WmiMonitorBrightnessMethods`) dla ekranu wbudowanego laptopa.
  - DDC/CI przez `dxva2.dll` dla monitorów zewnętrznych (wymaga włączonego DDC/CI w OSD monitora; zakresy `(min, max)` są buforowane per monitor).
- **Linux**:
  - `/sys/class/backlight/*` z fallbackiem na `systemd-logind` D-Bus (`busctl`/`gdbus`) dla ekranu wbudowanego laptopa. Sprawdza `enabled` nadrzędnego złącza DRM (fallback: `bl_power == 0`), dzięki czemu wyłączony panel jest zablokowany i pomijany bez utraty zapisanego stanu.
  - **KDE Plasma 6 `org.kde.ScreenBrightness` D-Bus** dla monitorów zewnętrznych ze stabilnymi ID opartymi o nazwę (`kde:<model>`), weryfikacją DRM/EDID odfiltrowującą nieaktualne wpisy odłączonych ekranów z PowerDevil i sprzętowym pomiarem VCP `0x10` po `/dev/i2c-*` dopasowanym przez DRM EDID w benchmarku.
  - `ddcutil` CLI (VCP `0x10`, z cache listy wyświetlaczy) jako fallback na innych środowiskach Linuxa.

## Uprawnienia I2C na Linuxie
Gdy wykryto monitor zewnętrzny i brakuje uprawnień RW do `/dev/i2c-*`, aplikacja pyta przy starcie (oraz przez przycisk `Napraw uprawnienia DDC/CI (I2C)` w ustawieniach) o uruchomienie `pkexec`, które:
1. Tworzy grupę `i2c` (`groupadd -f i2c`).
2. Dodaje bieżącego użytkownika (`usermod -aG i2c "$1"`).
3. Tworzy regułę udev `60-*-i2c.rules` (`GROUP="i2c", MODE="0660"`), jeśli nie istnieje.
4. Przeładowuje i wyzwala reguły (`udevadm control --reload-rules && udevadm trigger --subsystem-match=i2c-dev`).

Przy odmowie regulacja nadal działa w dotychczasowym trybie KDE.

## Edytor krzywej, wygładzanie i zapis
- **Edytor krzywej**: oś X = jasność z kamery (`0–255`), oś Y = jasność monitora (`0–100%`). LPM zaznacza/przesuwa/dodaje punkt, PPM lub `Delete`/`Backspace` usuwa (min. 2), strzałki przesuwają zaznaczony punkt (`±1`, z `Shift` `±5`). Stabilne sortowanie zachowuje zaznaczenie przy równym `Luma`.
- **Wygładzanie EMA + histereza**: zapobiega migotaniu przy drobnych wahaniach światła.
- **Benchmark szybkości (`⚡`)**: wyświetla ostrzeżenie o epilepsji przed startem, obsługuje anulowanie (`Esc` / zamknięcie okna), testuje kolejno wszystkie aktywne obsługiwane wyświetlacze i dobiera interwał pod najwolniejszy.
- **Zapis ustawień**: `%APPDATA%\AmbientBrightness\settings.json` (Windows) lub `~/.config/AmbientBrightness/settings.json` (Linux), zapisywany atomowo (`settings.json.tmp` → `settings.json`). Przeciąganie krzywej i suwaka interwału ma debounce `200 ms` z natychmiastowym zrzutem przy zamknięciu okna.
