# Product Requirements Document: SonarAI

## Overview

SonarAI is a cross-platform desktop lyrics viewer that detects the currently playing song from Spotify, Tidal, or VLC and fetches synced or plain-text lyrics from multiple web sources. Built with Electron 28, React 18, TypeScript, and a Python 3.8+ backend.

## Target Users

Music listeners who want real-time lyrics displayed alongside their media player. Primary personas:

- **Casual listener**: Plays music via Spotify on Linux/macOS/Windows, wants to see lyrics without switching apps
- **Musician/singer**: Needs accurate synced lyrics for practice, values the "Next Source" cycling to find the best match
- **Language learner**: Uses lyrics to follow along with foreign-language music

## Problem Statement

Most lyrics solutions are either web-based (requiring browser context-switching), locked behind specific platforms (Spotify's built-in lyrics are limited), or desktop apps that only support one OS. SonarAI fills the gap: a lightweight, always-on-top floating panel that works across platforms and media players with multiple fallback lyrics sources.

## Architecture

### System Diagram

```
Spotify/Tidal/VLC
       |
   [D-Bus / AppleScript / Win32 API]
       |
   Python Backend (child process)
   - Song detection via platform APIs
   - Lyrics fetching (7 synced + 6 unsynced sources)
   - Disk cache (1-week TTL via diskcache)
   - Local .lrc/.txt file lookup
       |
   [JSON-RPC 2.0 over stdin/stdout]
       |
   Electron Main Process
   - Window management (frameless, transparent, 480x850)
   - IPC bridge (ipcMain handlers)
   - Python subprocess lifecycle
       |
   [contextBridge / ipcRenderer]
       |
   React Renderer
   - Zustand state (3 slices: song, lyrics, settings)
   - LRC parser with binary search
   - Synced auto-scroll with requestAnimationFrame
   - Framer Motion animations
   - Neo-Noir Glass Monitor UI
```

### Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Desktop shell | Electron | 28.x |
| Frontend framework | React | 18.x |
| Language | TypeScript | 5.3+ |
| Build tool | Vite | 5.x |
| State management | Zustand | 4.5+ |
| Animation | Framer Motion | 11.x |
| Styling | Tailwind CSS | 3.4+ |
| Backend runtime | Python | 3.8+ |
| Media detection (Linux) | D-Bus (MPRIS2) | - |
| Media detection (macOS) | AppleScript | - |
| Media detection (Windows) | Win32 API (psutil) | - |
| Lyrics caching | diskcache | - |
| HTML parsing | BeautifulSoup4 | - |
| Packaging | electron-builder | 24.x |

### Key Files

| File | Purpose |
|------|---------|
| `electron/main.ts` | Electron main process, window creation, IPC handlers |
| `electron/preload.ts` | Context bridge (renderer to main IPC) |
| `electron/python-bridge.ts` | Python subprocess management, JSON-RPC client |
| `src/App.tsx` | Root component, song polling, keyboard shortcuts |
| `src/components/Layout/TitleBar.tsx` | Custom title bar with About modal |
| `src/components/Layout/MainContent.tsx` | Song info header + lyrics area |
| `src/components/Layout/PlayerBar.tsx` | Status bar with Next Source button |
| `src/components/Lyrics/LyricsDisplay.tsx` | Synced/unsynced lyrics renderer |
| `src/components/Lyrics/SyncedLine.tsx` | Individual synced line with animations |
| `src/components/Settings/SettingsModal.tsx` | Settings panel (service, display, lyrics) |
| `src/hooks/useSyncedLyrics.ts` | Playback tracking via requestAnimationFrame |
| `src/hooks/useSongDetection.ts` | Song change polling hook |
| `src/services/lrcParser.ts` | LRC format parser with binary search |
| `src/store/songSlice.ts` | Current song state |
| `src/store/lyricsSlice.ts` | Lyrics data + parsed LRC lines |
| `src/store/settingsSlice.ts` | Persisted settings (localStorage) |
| `src/styles/theme.ts` | Neo-Noir Glass Monitor design tokens |
| `python/main.py` | RPC method registration and server startup |
| `python/backend.py` | Song detection, lyrics loading, caching |
| `python/services.py` | Lyrics scraping service functions |
| `python/ipc_server.py` | stdin/stdout JSON-RPC 2.0 server |

## Core Features

### F1: Real-Time Song Detection

- Polls the active media player at a configurable interval (500ms to 5s, default 1s)
- Linux: D-Bus MPRIS2 interface (`org.mpris.MediaPlayer2`)
- macOS: AppleScript queries to Spotify/VLC
- Windows: Win32 window title enumeration via psutil
- Fallback: `xwininfo` window title parsing on Linux
- Extracts artist and title, strips parenthetical/bracket annotations

### F2: Multi-Source Lyrics Fetching

**Synced sources** (LRC format with timestamps):
1. Local file lookup (`~/.SonarAI/lyrics/`)
2. RentAnAdviser
3. Megalobiz
4. Lyricsify
5. RC Lyrics Band

**Unsynced sources** (plain text):
1. Musixmatch
2. Songmeanings
3. Songlyrics
4. Genius
5. Versuri
6. AZLyrics (via azapi)

Sources are tried in order. "Next Source" button cycles to the next available source.

### F3: Synced Lyrics Playback

- LRC parser handles `[mm:ss.xx]`, `[mm:ss.xxx]`, `[mm:ss]` formats
- Binary search for current line by elapsed time
- `requestAnimationFrame` loop for smooth tracking
- Current line: teal highlight, 1.05x scale, glow effect
- Past lines: muted, 0.6 opacity
- Future lines: secondary color, 0.9 opacity
- Click any line to seek to that timestamp

### F4: Auto-Scroll with User Override

- Smooth scroll to center the current line in viewport
- 5-second pause when user manually scrolls (wheel/touch detection)
- Auto-scroll resumes after the pause or on line click
- Configurable on/off in settings

### F5: Disk Cache

- `diskcache` SQLite-backed cache in `~/.SonarAI/cache/`
- 1-week TTL per song
- Automatic cache recreation on corruption (PermissionError, ValueError, DatabaseError)
- Cache bypass on "Next Source" requests

### F6: Local Lyrics Storage

- Save lyrics to `~/.SonarAI/lyrics/` as `.lrc` (synced) or `.txt` (unsynced)
- Filename: `{artist} - {title}.{ext}` with `pathvalidate` sanitization
- Path traversal protection via `os.path.realpath` validation
- Local files checked first before network sources

### F7: Settings Persistence

- Zustand `persist` middleware to `sonar-ai-settings` in localStorage
- Font size (12-32px), sync preference, auto-scroll, line highlight
- Polling interval, active service (Spotify/Tidal/VLC)
- Custom lyrics directory, source info visibility
- Reset to defaults button

### F8: Window Management

- Frameless transparent window (480x850, min 360x500)
- Custom title bar with drag handle
- Minimize/maximize/close buttons (circular, macOS-inspired)
- About modal with app info, GitHub link, email
- Linux-specific: `--no-sandbox`, transparent visuals delay, GPU compositing disabled

## Non-Goals

- Not a music player or playback controller
- No lyrics editing or annotation
- No karaoke scoring or timing correction
- No streaming service API integration (detection is passive, read-only)
- No account system or cloud sync
- No mobile platform support

## Security Considerations

- Python bridge: RPC method allowlist prevents arbitrary method injection
- IPC server: Registered method validation, max line size (10MB), params type checking
- File operations: `pathvalidate` + `realpath` traversal protection, 5MB max lyrics size
- External URLs: Protocol allowlist (`http:`, `https:`, `mailto:`) before `shell.openExternal`
- Electron: `contextIsolation: true`, `nodeIntegration: false`, `webSecurity: true`
- Sentry error tracking in Python backend (via `sentry-sdk`)

## Success Criteria

- Detects playing song within the configured polling interval
- Finds lyrics for 80%+ of popular English-language songs
- Synced lyrics stay within 500ms of actual playback position
- App starts and displays first lyrics in under 5 seconds
- Works on Linux, macOS, and Windows without platform-specific user configuration

## Build and Distribution

- `npm run dev`: Vite dev server + Electron hot reload
- `npm run build:linux`: AppImage + .deb packages
- `npm run build:mac`: .dmg (x64 + arm64)
- `npm run build:win`: NSIS installer (x64)
- Python backend bundled as `extraResources` in electron-builder
- `run-source-linux.sh` / `run-source-mac.sh` / `run-source-windows.bat` for development
