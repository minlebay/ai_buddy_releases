# AI Buddy system requirements

This covers the Linux early-access packages (`ai-buddy_<version>_amd64.deb`, `.rpm` and `.pkg.tar.zst`) and the
Windows installer (`AI-Buddy-Setup-<version>.exe`). It is copied into the public release feed next to them.

## Windows

- Windows 10 version 2004 or newer, or Windows 11, 64-bit (x86_64). Hiding the overlay from screen sharing needs 2004+.
- No administrator rights and no separate Python: the installer brings everything and installs for the current user.
- The installer is not code-signed yet, so SmartScreen may show a warning.

## Linux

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

## Linux test bench

The Linux packages were built and tested on:

- **Kubuntu 26.04.1 LTS** (Ubuntu 26.04.1 base), **KDE Plasma 6.6.7**, KWin 6.6.7, Wayland session
- PipeWire 1.6.2, WirePlumber 0.5.13, GStreamer 1.28.2
- Python 3.14.4, PySide6 / Qt 6.10.2 from the distribution packages
- xdg-desktop-portal-kde 6.6.7, layer-shell-qt 6.6.4

This is the only tested Linux OS/desktop combination. The `.deb` is the tested package. The `.rpm` and `.pkg.tar.zst` are
built from the same source tree for Fedora/RHEL/openSUSE and Arch users, but they have not been installed or tested on
those distributions. The list covers the Linux desktop components, not hardware.

## Not supported yet

- X11 sessions of any desktop
- GNOME, Sway, Hyprland and other non-KWin Wayland compositors (not tested; the overlay and capture rely on
  KWin/layer-shell features)
- macOS (planned as a separate port)
- Architectures other than amd64/x86_64 (only those packages are published)
