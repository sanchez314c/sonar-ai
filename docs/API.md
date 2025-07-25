# API Reference

## IPC Bridge (Renderer to Main)

The preload script exposes `window.sonarAPI` via Electron's `contextBridge`. All methods are type-safe and return Promises.

### Window Controls

| Method | Returns | Purpose |
|--------|---------|---------|
| `window.sonarAPI.window.minimize()` | `void` | Minimize the window |
| `window.sonarAPI.window.maximize()` | `void` | Toggle maximize/restore |
| `window.sonarAPI.window.close()` | `void` | Close the window |
| `window.sonarAPI.window.isMaximized()` | `Promise<boolean>` | Check if window is maximized |
| `window.sonarAPI.openExternal(url)` | `Promise<{success, error?}>` | Open URL in system browser (http/https/mailto only) |

### Python Backend API

| Method | Params | Returns | Purpose |
|--------|--------|---------|---------|
| `python.ping()` | none | `{status, version}` | Health check |
| `python.getConfig()` | none | `Config` | Current backend config (lyrics dir, source counts) |
| `python.getCurrentSong(service?)` | `serviceName?: string` | `SongInfo \| null` | Get currently playing song |
| `python.getLyrics(artist, title, sync?)` | `string, string, boolean?` | `LyricsResult` | Fetch lyrics (tries synced first if sync=true) |
| `python.nextLyrics(artist, title, sync?)` | `string, string, boolean?` | `LyricsResult` | Get lyrics from the next available source |
| `python.saveLyrics(artist, title, lyrics, timed?)` | `string, string, string, boolean?` | `SaveResult` | Save lyrics to local file |
| `python.setLyricsDirectory(path)` | `string` | `SaveResult` | Set custom lyrics directory (must exist) |
| `python.setService(serviceName)` | `string` | `ServiceResult` | Switch media player (spotify/tidal/vlc) |

## Python JSON-RPC Methods

Communication via stdin/stdout JSON-RPC 2.0. The Electron main process sends requests, Python responds one line per message.

### Method Allowlist

Only these methods are accepted (validated on both TypeScript and Python sides):

```
ping, get_config, get_current_song, get_lyrics,
next_lyrics, save_lyrics, set_lyrics_directory, set_service
```

### Request Format

```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "method": "get_lyrics",
  "params": {"artist": "Radiohead", "title": "Creep", "sync": true}
}
```

### Response Format

```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "lyrics": "[00:00.00] When you were here before...",
    "url": "https://www.megalobiz.com/...",
    "service_name": "Megalobiz",
    "timed": true,
    "album": "Pablo Honey",
    "year": 1993
  }
}
```

### Ready Signal

On startup, the Python process sends a null-id notification:

```json
{"jsonrpc": "2.0", "id": null, "result": {"status": "ready", "version": "1.0.0"}}
```

## TypeScript Interfaces

```typescript
interface SongInfo {
  artist: string
  title: string
  raw_title: string
  service: string
}

interface LyricsResult {
  lyrics: string
  url: string
  service_name: string
  timed: boolean
  album?: string | null
  year?: number | null
  error?: string
}

interface Config {
  lyrics_dir: string
  settings_dir: string
  default_lyrics_dir: string
  synced_sources: number
  unsynced_sources: number
}
```

## Lyrics Sources

### Synced (LRC format)

| Source | Method | Status |
|--------|--------|--------|
| Local files | `_local` | Always checked first |
| RentAnAdviser | `_rentanadviser` | Active |
| Megalobiz | `_megalobiz` | Active |
| Lyricsify | `_lyricsify` | Active |
| RC Lyrics Band | `_rclyricsband` | Active |
| QQ Music | `_qq` | Disabled |

### Unsynced (plain text)

| Source | Method | Status |
|--------|--------|--------|
| Musixmatch | `_musixmatch` | Active |
| Songmeanings | `_songmeanings` | Active |
| Songlyrics | `_songlyrics` | Active |
| Genius | `_genius` | Active |
| Versuri | `_versuri` | Active |
| AZLyrics | `_azapi` | Active |
