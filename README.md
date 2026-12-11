# Azangara Linux Port

Native Linux port of **Azangara**, running without Wine or Proton (SDL2 / OpenGL ES 3 / OpenAL).

---

## Screenshots

| | | |
| :---: | :---: | :---: |
| ![Launcher](res/launcher.png) | ![Menu](res/menu.png) | ![Game](res/game.png) |

---

## Installation

Download the latest package for your distribution from the **[Releases](../../releases)** page.

### Fedora (`.rpm`)

1. Install the package via `dnf` (dependencies are resolved automatically):
   ```bash
   sudo dnf install ./azangara-linux-*.rpm
   ```
2. Launch the game from your application menu (**Games → Azangara**) or via terminal:
   ```bash
   azangara-linux
   ```

### Ubuntu / Debian / Linux Mint (`.deb`)

1. Enable 32-bit (`i386`) package support (if not already enabled) and install the package:
   ```bash
   sudo dpkg --add-architecture i386
   sudo apt update
   sudo apt install ./azangara-linux_*_i386.deb
   ```
2. Launch the game from your application menu (**Games → Azangara**) or via terminal:
   ```bash
   azangara-linux
   ```

---

## Saves & Configuration

Save files and settings (`Azangara.cfg`) are stored in:

```text
~/.local/share/azangara-linux
```

## Uninstall

**Fedora:**
```bash
sudo dnf remove azangara-linux
```

**Ubuntu / Debian / Linux Mint:**
```bash
sudo apt remove azangara-linux
```