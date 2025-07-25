# Development

## Project Structure
```
sonar-ai/
├── electron/           # Main process
│   ├── main.ts         # Window creation, IPC handlers
│   ├── preload.ts      # Context bridge
│   └── python-bridge.ts# Python subprocess management
├── src/                # React frontend
│   ├── components/     # UI components
│   ├── hooks/          # useSyncedLyrics, useSongDetection, useSettings
│   ├── services/       # ipc.ts, lrcParser.ts
│   ├── store/          # Zustand slices
│   └── styles/         # Theme tokens
├── python/             # Backend
│   ├── main.py         # RPC server startup
│   ├── backend.py      # Detection and lyrics
│   ├── services.py     # Scraping functions
│   └── ipc_server.py   # JSON-RPC server
├── resources/          # App icons
└── release/            # Built packages
```

## Commands
```bash
npm run dev          # Development (Vite + Electron)
npm run build        # Production build
npm run lint         # ESLint
npm run typecheck    # TypeScript check
```
