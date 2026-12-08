# AI Buddy system requirements

This applies to the Linux early-access packages (`ai-buddy_<version>_amd64.deb`, `.rpm` and `.pkg.tar.zst`) and is
copied into the public release feed next to the packages.

## Required

| | Requirement |
|---|---|
| OS | Linux, x86_64 (amd64) |
| Session | **Wayland** session under **KDE Plasma 6.6 or newer** (KWin). An X11 session is not supported. |
| Desktop | `layer-shell-qt` with the QML module `org.kde.layershell`; KWin scripting; KGlobalAccel; the KDE ScreenCast portal (`xdg-desktop-portal-kde`) over PipeWire; KWallet / Secret Service for API keys; a Plasma system tray |
| Audio/video | PipeWire with WirePlumber, and GStreamer 1.x with the PipeWire plugin (`gstreamer1.0-pipewire`) |
| Runtime | Python 3.14, PySide6 (Qt 6.10) and PyGObject from the distribution packages. PySide6 must come from the distribution: a pip wheel ships its own Qt and the system layer-shell QML plugin then fails to load. |
| Command-line tools | `kscreen-doctor` (package `libkscreen-bin`) and `pulseaudio-utils` (the audio meter and the doctor use them) |
| Screenshots (optional) | Spectacle (KDE) or Flameshot for the region screenshot hotkey |
| Architecture | amd64 / x86_64 only |

A Wayland session is mandatory: the overlay uses layer-shell and KWin's `excludeFromCapture`, and screen capture goes
through the KDE ScreenCast portal. X11 sessions and non-KWin Wayland compositors are not supported.

## Test bench

The packages were built and tested on:

- **Kubuntu 26.04.1 LTS** (Ubuntu 26.04.1 base), **KDE Plasma 6.6.7**, KWin 6.6.7, Wayland session
- PipeWire 1.6.2, WirePlumber 0.5.13, GStreamer 1.28.2
- Python 3.14.4, PySide6 / Qt 6.10.2 from the distribution packages
- xdg-desktop-portal-kde 6.6.7, layer-shell-qt 6.6.4

This is the only tested OS/desktop combination. The `.deb` is the tested package. The `.rpm` and `.pkg.tar.zst` are
built from the same source tree for Fedora/RHEL/openSUSE and Arch users, but they have not been installed or tested on
those distributions. The list covers the Linux desktop components, not hardware.

## Not supported yet

- X11 sessions of any desktop
- GNOME, Sway, Hyprland and other non-KWin Wayland compositors (not tested; the overlay and capture rely on
  KWin/layer-shell features)
- Windows and macOS (planned as separate ports)
- Architectures other than amd64/x86_64 (only those packages are published)
