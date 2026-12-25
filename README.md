# Vitals

Installers for **Vitals**, an app that keeps an eye on your computer's or phone's health. On **macOS, Windows and
Linux** it shows which apps use the most CPU, memory, battery and network, finds what keeps the computer awake, frees
disk space safely, and checks the health of the battery, disk, memory and cooling. On **Android** it watches the
phone's battery, memory, storage, temperature and network, and cleans space through the system's Trash. By Shmilovitz.

This repository holds only the released installers. Download them from
[Releases](https://github.com/nachum-shmilovitz-66/vitals-releases/releases/latest): the latest release always has
every file below.

## Install

| System | File | How |
|---|---|---|
| macOS 12 or later (Apple silicon and Intel) | `Vitals-<version>.pkg` | Open it and follow the installer (signed and notarized by Apple). |
| Windows 10 or 11, x64 | `Vitals-<version>-Setup-x64.exe` | Run it and allow it to make changes (it installs into Program Files). |
| Windows 10 or 11, ARM64 | `Vitals-<version>-Setup-arm64.exe` | Run it and allow it to make changes (it installs into Program Files). |
| Ubuntu, Debian and other .deb systems, x64 | `Vitals-<version>-linux-amd64.deb` | `sudo apt install ./Vitals-<version>-linux-amd64.deb` |
| Ubuntu, Debian and other .deb systems, ARM64 | `Vitals-<version>-linux-arm64.deb` | `sudo apt install ./Vitals-<version>-linux-arm64.deb` |
| Other Linux, x64 (Fedora, Arch…) | `Vitals-<version>-x86_64.AppImage` | `chmod +x Vitals-<version>-x86_64.AppImage`, then run it. |
| Android 10 or later | `Vitals-Android-<version>.apk` | Open it on the phone and allow your browser or file manager to install apps when Android asks. |

**Windows:** the installer is not code-signed yet, so SmartScreen may say "Windows protected your PC". Choose
**More info**, then **Run anyway**. Check the download against `SHA256SUMS` first if you want to be sure it is this
one.

**Linux:** Vitals needs X11 or XWayland. GNOME shows the tray icon only with the AppIndicator extension, so the tray
is off by default there.

**Android:** Vitals is not in the Play Store yet. Google Play Protect may ask before installing an app from outside
it; the APK is signed with Vitals's own key, so later versions install over it. To name the apps behind battery use, data use
and storage, Vitals asks for Usage Access in Settings.

## Check a download

`SHA256SUMS` lists the checksum of every file in the release.

- macOS and Linux: `shasum -a 256 -c SHA256SUMS --ignore-missing` (or `sha256sum -c SHA256SUMS --ignore-missing`).
- Windows (PowerShell): `Get-FileHash .\Vitals-<version>-Setup-x64.exe` and compare it with the line in `SHA256SUMS`.

## Updates

The apps check this page for new versions: the desktop apps offer the installer for your system, and the Android app
(0.3.0 or later) checks once a day, and from 0.3.3 also every time it starts; from 0.3.1 it also downloads and installs the new version itself, after you tap. A new version is announced with a notification, once.

## Privacy

Vitals stores only its settings and, on the desktop, the descriptions of programs you looked up on the web. It never
sends what it measures anywhere. **Look It Up** and **Search the Web** in the desktop apps run only when you click them:
they send a program's name to Wikipedia or DuckDuckGo, and nothing else about you or your computer. The update check asks GitHub
for the latest release and sends nothing about you or your device; you can turn it off in Settings. Send Feedback runs only when you press Send: it sends what you
write and choose to attach, with the name and model of the device, its system and the Vitals version. Reports are kept in
the developer's private store on Cloudflare and deleted after 12 months.
