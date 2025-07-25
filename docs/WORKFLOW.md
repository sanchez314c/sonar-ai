# Development Workflow

## Branching Strategy

- `main` is the primary branch. All work happens here.
- Feature branches optional for larger changes.

## Development Cycle

1. **Start the dev server**
   ```bash
   npm run dev
   ```
   This starts Vite's dev server on port 58005 and launches Electron with hot reload.

2. **Make changes**
   - **Renderer changes** (src/): Hot module replacement, no restart needed
   - **Main process changes** (electron/): Auto-restart via vite-plugin-electron
   - **Python changes** (python/): Requires app restart (kill and re-run `npm run dev`)

3. **Test with a media player**
   - Start Spotify, Tidal, or VLC and play a song
   - Verify song detection in the UI
   - Test synced lyrics scrolling and source cycling

4. **Lint and type-check**
   ```bash
   npm run lint        # ESLint
   npm run typecheck   # TypeScript compiler check
   ```

5. **Build and verify**
   ```bash
   npm run build:linux  # or :mac / :win
   ```

## File Organization

| Directory | What Goes Here |
|-----------|---------------|
| `electron/` | Electron main process and preload bridge |
| `src/components/` | React components, organized by feature |
| `src/hooks/` | Custom React hooks |
| `src/services/` | Non-UI logic (IPC wrapper, LRC parser) |
| `src/store/` | Zustand state slices |
| `src/styles/` | Design tokens and theme |
| `python/` | Python backend (detection, scraping, IPC server) |
| `resources/` | App icons (icns, ico, png at multiple sizes) |
| `docs/` | Project documentation |

## Adding a New Lyrics Source

1. Add a new function in `python/services.py` decorated with `@lyrics_service`
2. Set `synced=True` if it returns LRC format, otherwise leave as unsynced
3. The decorator auto-registers it in the appropriate service list
4. Test with `npm run dev` and use "Next Source" to cycle to it

## Adding a New Media Player

1. Create a new class in `python/backend.py` extending `StreamingService`
2. Implement all platform-specific detection methods
3. Add it to the `SERVICES` dict in `python/main.py`
4. Add the UI option in `src/components/Settings/SettingsModal.tsx`
5. Add the type to `StreamingService` in `src/store/settingsSlice.ts`
