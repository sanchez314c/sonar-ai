# Architecture

## System Overview

SonarAI is a three-layer desktop application: an Electron shell, a React renderer, and a Python backend process. They communicate through well-defined IPC boundaries.

```
┌─────────────────────────────────────────────┐
│            Electron Main Process            │
│                                             │
│  ┌────────────────────────────────────────┐ │
│  │  main.ts                               │ │
│  │  - BrowserWindow (frameless, 480x850)  │ │
│  │  - ipcMain handlers (window + python)  │ │
│  │  - nativeTheme dark mode               │ │
│  │  - shell.openExternal (protocol safe)  │ │
│  └──────────┬─────────────────────────────┘ │
│             │                               │
│  ┌──────────▼─────────────────────────────┐ │
│  │  python-bridge.ts                      │ │
│  │  - Spawns Python as child process      │ │
│  │  - JSON-RPC 2.0 over stdin/stdout      │ │
│  │  - Method allowlist validation         │ │
│  │  - 30s timeout per request             │ │
│  │  - Graceful shutdown (SIGTERM/SIGKILL) │ │
│  └──────────┬─────────────────────────────┘ │
│             │                               │
│  ┌──────────▼─────────────────────────────┐ │
│  │  Python Backend (child process)        │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │  ipc_server.py                   │  │ │
│  │  │  - Reads JSON from stdin         │  │ │
│  │  │  - Writes JSON to stdout         │  │ │
│  │  │  - 10MB max line size            │  │ │
│  │  │  - Method allowlist validation   │  │ │
│  │  └──────────────────────────────────┘  │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │  main.py (RPC handlers)          │  │ │
│  │  │  - get_current_song              │  │ │
│  │  │  - get_lyrics / next_lyrics      │  │ │
│  │  │  - save_lyrics                   │  │ │
│  │  │  - set_service / set_lyrics_dir  │  │ │
│  │  └──────────────────────────────────┘  │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │  backend.py                      │  │ │
│  │  │  - Song detection (D-Bus/AS/W32) │  │ │
│  │  │  - Lyrics loading + caching      │  │ │
│  │  │  - Service cycling logic         │  │ │
│  │  └──────────────────────────────────┘  │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │  services.py                     │  │ │
│  │  │  - 11 lyrics scraping functions  │  │ │
│  │  │  - diskcache (1-week TTL)        │  │ │
│  │  │  - Local file lookup             │  │ │
│  │  └──────────────────────────────────┘  │ │
│  └────────────────────────────────────────┘ │
│                                             │
│  ┌────────────────────────────────────────┐ │
│  │  preload.ts (contextBridge)            │ │
│  │  - Exposes window.sonarAPI             │ │
│  │  - Type-safe IPC channel mapping       │ │
│  └──────────┬─────────────────────────────┘ │
└─────────────┼───────────────────────────────┘
              │
┌─────────────▼───────────────────────────────┐
│           Renderer Process                  │
│                                             │
│  ┌────────────────────────────────────────┐ │
│  │  React 18 + TypeScript                 │ │
│  │                                        │ │
│  │  Components:                           │ │
│  │  - TitleBar (drag, controls, about)    │ │
│  │  - MainContent (song info + lyrics)    │ │
│  │  - LyricsDisplay (synced/unsynced)     │ │
│  │  - SyncedLine (animated line)          │ │
│  │  - PlayerBar (status + next source)    │ │
│  │  - SettingsModal (all preferences)     │ │
│  │                                        │ │
│  │  State (Zustand):                      │ │
│  │  - songSlice (current song)            │ │
│  │  - lyricsSlice (raw + parsed lyrics)   │ │
│  │  - settingsSlice (persist to storage)  │ │
│  │                                        │ │
│  │  Services:                             │ │
│  │  - lrcParser (LRC parse + binary srch) │ │
│  │  - ipc.ts (type-safe API wrapper)      │ │
│  │                                        │ │
│  │  Hooks:                                │ │
│  │  - useSyncedLyrics (rAF playback)      │ │
│  │  - useSongDetection (poll loop)        │ │
│  │  - useSettings (store access)          │ │
│  └────────────────────────────────────────┘ │
│                                             │
│  Styling: Tailwind CSS + CSS custom props   │
│  Animation: framer-motion                   │
│  Design: Neo-Noir Glass Monitor             │
└─────────────────────────────────────────────┘
```

## Data Flow

### Song Detection Loop

1. `App.tsx` runs a polling loop at the configured interval (default 1s)
2. Calls `window.sonarAPI.python.getCurrentSong()` via IPC
3. Electron main forwards to Python bridge as JSON-RPC
4. Python checks D-Bus (Linux), AppleScript (macOS), or Win32 (Windows)
5. Returns `{artist, title, raw_title, service}` or `null`
6. If song changed, triggers lyrics fetch

### Lyrics Fetch Pipeline

1. `fetchLyrics()` in `lyricsSlice` calls Python `get_lyrics`
2. Python checks disk cache first (1-week TTL)
3. If cache miss, tries synced sources in order (local, RentAnAdviser, Megalobiz, ...)
4. If no synced lyrics, falls back to unsynced sources (Musixmatch, Genius, ...)
5. Result cached and returned
6. Frontend parses LRC if timed, or splits on newlines if plain text

### Synced Lyrics Playback

1. `useSyncedLyrics` starts a `requestAnimationFrame` loop
2. Each frame: calculate elapsed time, binary search for current line
3. Update `currentLineIndex` in store
4. `LyricsDisplay` auto-scrolls to center current line
5. `SyncedLine` animates color/scale/opacity based on state (past/current/future)

## Security Boundaries

- **Renderer to Main**: `contextBridge` with `contextIsolation: true`. No direct `require()`.
- **Main to Python**: RPC method allowlist. No arbitrary code execution.
- **Python to filesystem**: `pathvalidate` + `realpath` for file path safety. 5MB max payload.
- **Python to network**: Request timeout (15s). Proxies supported. User-Agent spoofing for scraping.
- **External URLs**: Protocol allowlist (`http:`, `https:`, `mailto:`) before `shell.openExternal`.

## State Management

Three Zustand stores, each with a single responsibility:

| Store | Persistence | Key State |
|-------|------------|-----------|
| `songSlice` | None (ephemeral) | `currentSong`, `isLoading`, `error` |
| `lyricsSlice` | None (ephemeral) | `rawLyrics`, `syncedLines`, `currentLineIndex`, `isTimed` |
| `settingsSlice` | `localStorage` via Zustand persist | `fontSize`, `syncEnabled`, `pollingInterval`, `activeService` |
