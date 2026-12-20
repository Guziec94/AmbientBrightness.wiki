**English** | [Polski](How-it-works-PL)

# How it works

## Ambient light measurement
- With interval `> 1 s`, the camera is opened only during measurement (4 warm-up frames + 1 measurement frame); at `0–1 s`, the capture handle stays open continuously for lowest latency.
- A single shared `AmbientLightService` feeds both monitor brightness control and the live reading on the curve.
- On **Windows**, Rec.601 luminance is computed directly from the mean BGR value (`Cv2.Mean`).
- On **Linux**, a native pure-C# V4L2 backend (`libc` `open`/`ioctl`/`mmap`/`poll`, with `O_CLOEXEC`) reads `YUYV`/`MJPEG`/`NV12`/`GREY` directly with zero OpenCV/CLI runtime dependencies.
- Live preview stays in native auto-exposure mode (with pooled `WriteableBitmap` buffers and stale-frame dropping). Measurements temporarily lock default/midpoint exposure and gain and restore previous values when the capture handle is released.

## Brightness backends
- **Windows**:
  - WMI (`WmiMonitorBrightness` / `WmiMonitorBrightnessMethods`) for built-in laptop displays.
  - DDC/CI via `dxva2.dll` for external monitors (requires DDC/CI enabled in monitor OSD; `(min, max)` ranges are cached per monitor).
- **Linux**:
  - `/sys/class/backlight/*` with `systemd-logind` D-Bus (`busctl`/`gdbus`) fallback for built-in laptop displays. Checks DRM connector `enabled` (falling back to `bl_power == 0`) so disabled panels are locked and skipped while preserving their saved state.
  - **KDE Plasma 6 `org.kde.ScreenBrightness` D-Bus** for external monitors with stable label-based IDs (`kde:<model>`), DRM/EDID cross-check to filter out stale disconnected entries from PowerDevil, and hardware `/dev/i2c-*` VCP `0x10` benchmark polling matched via DRM EDID when permissions allow.
  - `ddcutil` CLI (VCP `0x10`, cached display list) as fallback on non-KDE Linux desktops.

## Linux I2C permissions
If an external monitor is connected and `/dev/i2c-*` lacks RW permissions, the app prompts at startup (and via the `Fix DDC/CI permissions (I2C)` button in Settings) to run `pkexec` to:
1. Create the `i2c` group (`groupadd -f i2c`).
2. Add the current user (`usermod -aG i2c "$1"`).
3. Ensure a `60-*-i2c.rules` udev rule exists (`GROUP="i2c", MODE="0660"`).
4. Reload and trigger udev (`udevadm control --reload-rules && udevadm trigger --subsystem-match=i2c-dev`).

If declined, brightness control continues using the existing KDE fallback.

## Curve editor, smoothing & saving
- **Curve editor**: X axis = camera brightness (`0–255`), Y axis = monitor brightness (`0–100%`). LMB selects/drags/adds a point, RMB or `Delete`/`Backspace` removes it (min. 2), arrow keys nudge the selected point (`±1`, `Shift` `±5`). Stable sorting preserves selection when `Luma` values match.
- **EMA smoothing + hysteresis**: prevents flickering on brief light fluctuations.
- **Speed benchmark (`⚡`)**: warns about photosensitive epilepsy before starting, supports cancellation (`Esc` / closing the window), benchmarks all active supported displays sequentially, and recommends an interval based on the slowest display.
- **Settings storage**: `%APPDATA%\AmbientBrightness\settings.json` (Windows) or `~/.config/AmbientBrightness/settings.json` (Linux), written atomically (`settings.json.tmp` → `settings.json`). Continuous curve/slider drags are debounced by `200 ms` and flushed on window close.
