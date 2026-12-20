**English** | [Polski](Known-limitations-PL)

# Known limitations

- Some camera drivers do not report exposure/gain values in auto mode — in that case, raw frame luminance is used as fallback.
- Enabling multi-app camera sharing in Windows 11 allows using the camera alongside Teams, but may limit available resolutions (e.g. only `1280×720`).
- Linux native V4L2 capture, `systemd-logind` backlight control, and external monitor control via KDE Plasma 6 `org.kde.ScreenBrightness` + `libddcutil5` (`/dev/i2c-*`) have been tested on Kubuntu 26.10 (KDE Plasma / Wayland, DELL S3422DWG); standalone `ddcutil` CLI fallback has not yet been tested on physical hardware.
- After granting `i2c` group permissions on Linux, a logout/login (or reboot) is required so the user session and KDE PowerDevil pick up hardware DDC/CI.
- Consumer TVs connected over HDMI (e.g. Philips FTV) typically do not expose DDC/CI (I2C address `0x37`), so their backlight cannot be controlled via hardware DDC/CI.
- Detection of unsupported external displays (without DDC/CI, toggled with the eye button) and stale-display EDID filtering are currently implemented for Linux only.
