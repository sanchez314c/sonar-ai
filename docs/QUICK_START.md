# Quick Start

## Prerequisites

- Node.js 18+ and npm
- Python 3.8+
- A media player: Spotify, Tidal, or VLC

## Steps

1. **Clone the repo**
   ```bash
   git clone https://github.com/sanchez314c/sonar-ai.git
   cd sonar-ai
   ```

2. **Run the launch script** (handles all dependency installation)
   ```bash
   # Linux
   bash run-source-linux.sh

   # macOS
   bash run-source-mac.sh

   # Windows
   run-source-windows.bat
   ```

3. **Play a song** in Spotify, Tidal, or VLC

4. **SonarAI detects the song** and displays lyrics automatically

5. **Customize** via the settings panel (gear icon or `Ctrl+,`)
   - Switch media player (Spotify/Tidal/VLC)
   - Toggle synced lyrics preference
   - Adjust font size and auto-scroll behavior
   - Set polling interval (0.5s to 5s)

6. **Cycle lyrics sources** by clicking "Next" in the status bar if the first result isn't right

## What the Launch Script Does

1. Checks for Node.js and Python
2. Creates a Python virtual environment at `python/.venv/`
3. Installs Python dependencies from `python/requirements.txt`
4. Runs `npm install` for Node/Electron dependencies
5. Starts the dev server with `npm run dev`

## Manual Setup (If You Prefer)

```bash
# Install Node dependencies
npm install

# Create Python venv and install deps
cd python
python3 -m venv .venv
source .venv/bin/activate  # or .venv\Scripts\activate on Windows
pip install -r requirements.txt
cd ..

# Start dev server
npm run dev
```

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+,` / `Cmd+,` | Toggle settings |
| `Escape` | Close settings or About modal |
| Click any synced line | Seek to that timestamp |
