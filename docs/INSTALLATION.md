# Installation

## Prerequisites

- **Node.js** 18+ (check with `node --version`)
- **Python** 3.8+ (check with `python3 --version`)
- **npm** (bundled with Node.js)
- One of: Spotify, Tidal, or VLC installed and running

### Linux-Specific

- D-Bus (for Spotify/VLC detection via MPRIS2). Installed by default on most distros.
- `xwininfo` (fallback detection). Install via `sudo apt install x11-utils` if missing.

### macOS-Specific

- AppleScript permissions. The app will prompt for accessibility access on first run.

### Windows-Specific

- `pywin32` and `psutil` Python packages (installed automatically by the launch script).

## Automated Install (Recommended)

The bundled launch scripts handle everything:

```bash
# Linux
bash run-source-linux.sh

# macOS
bash run-source-mac.sh

# Windows
run-source-windows.bat
```

Each script:
1. Verifies Node.js and Python versions
2. Creates `python/.venv/` virtual environment
3. Installs Python dependencies from `python/requirements.txt`
4. Runs `npm install`
5. Launches the app in dev mode

## Manual Install

```bash
# Clone
git clone https://github.com/sanchez314c/sonar-ai.git
cd sonar-ai

# Node dependencies
npm install

# Python virtual environment
cd python
python3 -m venv .venv
source .venv/bin/activate       # Linux/macOS
# .venv\Scripts\activate        # Windows
pip install -r requirements.txt
cd ..

# Start
npm run dev
```

## Installing Pre-Built Packages

After building with `npm run build:linux` (or `:mac` / `:win`), find packages in `release/`:

- **Linux**: `.AppImage` (portable) or `.deb` (install with `sudo dpkg -i`)
- **macOS**: `.dmg` (drag to Applications)
- **Windows**: `.exe` NSIS installer

## Troubleshooting Install Issues

- **Python not found**: Ensure `python3` (or `python` on Windows) is in your PATH
- **Node version too old**: Use `nvm install 18` to upgrade
- **pip install fails**: Try `pip install --upgrade pip` first
- **Electron sandbox error on Linux**: The app sets `--no-sandbox` automatically. If you still see `credentials.cc` errors, run: `sudo sysctl -w kernel.unprivileged_userns_clone=1`
