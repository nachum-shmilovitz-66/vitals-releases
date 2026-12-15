# Vitals

Installers for **Vitals**, a macOS app that keeps an eye on your Mac's health: it shows which apps use the most CPU,
memory and battery, finds what keeps the Mac awake, frees disk space safely, and checks the health of the battery,
disk, memory and cooling. By Shmilovitz.

This repository holds only the released installers. Download them from
[Releases](https://github.com/nachum-shmilovitz-66/vitals-releases/releases/latest).

## Install

| System | File | How |
|---|---|---|
| macOS 12 or later (Apple silicon and Intel) | `Vitals-<version>.pkg` | Open it and follow the installer (signed and notarized by Apple). |

Check a download against `SHA256SUMS`: `shasum -a 256 -c SHA256SUMS --ignore-missing`.

Vitals checks this page for new versions and offers the installer when one is out.

## Privacy

Vitals stores only its settings. It never sends what it measures anywhere. The update check asks GitHub for the
latest release and sends nothing about you or your Mac; Send Feedback sends only what you write and choose to attach.
