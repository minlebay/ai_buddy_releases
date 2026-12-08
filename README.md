# AI Buddy releases

Public release feed for AI Buddy. Source code stays in the private `minlebay/ai_buddy` repository; this repository
holds only this README and the system requirements. Packages and checksums are attached to its
[Releases](https://github.com/minlebay/ai_buddy_releases/releases).

## Install

Download the package for your system from the latest Release:

- Debian/Ubuntu/Kubuntu: `ai-buddy_<version>_amd64.deb`
- Fedora/RHEL/openSUSE: `ai-buddy_<version>_amd64.rpm`
- Arch Linux: `ai-buddy_<version>_x86_64.pkg.tar.zst`

```bash
sudo apt install ./ai-buddy_<version>_amd64.deb
# or
sudo dnf install ./ai-buddy_<version>_amd64.rpm
# or
sudo pacman -U ./ai-buddy_<version>_x86_64.pkg.tar.zst
```

The installed app checks this repository shortly after the tray starts and from its menu (**Check for updates…**),
and installs newer packages with one polkit password prompt. No GitHub account or token is needed.

The RPM declares `python3 >= 3.14`; install the runtime dependencies for your distro (PySide6, PyGObject, GStreamer,
PipeWire, KDE screen/layer-shell packages) as usual. The `.deb` declares its exact apt dependencies. The Arch package
declares its dependencies with Arch package names.

## System requirements

Linux x86_64, **KDE Plasma 6.6 or newer on a Wayland session** (KWin). The tested platform is **Kubuntu 26.04.1 LTS
with Plasma 6.6.7**; the full list is in [SYSTEM_REQUIREMENTS.md](SYSTEM_REQUIREMENTS.md). X11 and non-KWin Wayland
compositors are not supported. The `.rpm` and Arch packages are built from the same tree but not tested on
Fedora/openSUSE/Arch.

## Publishing

Each version is a Release `v<version>` with the `.deb`, `.rpm`, `.pkg.tar.zst`, `SHA256SUMS` and
`SYSTEM_REQUIREMENTS.md` attached as assets. Packages are not committed to git; see `docs/updates.md` in the source
repository for the process.
