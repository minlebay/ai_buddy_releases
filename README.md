# AI Buddy releases

Public release feed for AI Buddy. Source code stays in the private `minlebay/ai_buddy` repository; this repository
holds only this README and the system requirements. Packages and checksums are attached to its
[Releases](https://github.com/minlebay/ai_buddy_releases/releases).

## Install

Download the package for your system from the latest Release:

- Windows 10/11: `AI-Buddy-Setup-<version>.exe`
- Debian/Ubuntu/Kubuntu: `ai-buddy_<version>_amd64.deb`
- Fedora/RHEL/openSUSE: `ai-buddy_<version>_amd64.rpm`
- Arch Linux: `ai-buddy_<version>_x86_64.pkg.tar.zst`

### Windows

Run the installer, then start **AI Buddy** from the Start menu. It installs for the current user, without administrator
rights and without a separate Python. The installer is not code-signed yet, so SmartScreen may show a warning:
**More info → Run anyway**.

### Linux

```bash
sudo apt install ./ai-buddy_<version>_amd64.deb
# or
sudo dnf install ./ai-buddy_<version>_amd64.rpm
# or
sudo pacman -U ./ai-buddy_<version>_x86_64.pkg.tar.zst
```

The RPM declares `python3 >= 3.14`; install the runtime dependencies for your distro (PySide6, PyGObject, GStreamer,
PipeWire, KDE screen/layer-shell packages) as usual. The `.deb` declares its exact apt dependencies. The Arch package
declares its dependencies with Arch package names.

### Updates

The installed app checks this repository shortly after the tray starts and from its menu (**Check for updates…**), and
installs newer versions: silently on Windows, with one polkit password prompt on Linux. No GitHub account or token is
needed.

## System requirements

**Windows:** Windows 10 version 2004 or newer, or Windows 11, 64-bit.

**Linux:** x86_64, **KDE Plasma 6.6 or newer on a Wayland session** (KWin). The tested platform is **Kubuntu 26.04.1 LTS
with Plasma 6.6.7**; the full list is in [SYSTEM_REQUIREMENTS.md](SYSTEM_REQUIREMENTS.md). X11 and non-KWin Wayland
compositors are not supported. The `.rpm` and Arch packages are built from the same tree but not tested on
Fedora/openSUSE/Arch.

## Publishing

Each version is a Release `v<version>` with the Windows installer, `.deb`, `.rpm`, `.pkg.tar.zst`,
`SHA256SUMS` and `SYSTEM_REQUIREMENTS.md` attached as assets. Packages are not committed to git; see `docs/updates.md` in the source
repository for the process.
