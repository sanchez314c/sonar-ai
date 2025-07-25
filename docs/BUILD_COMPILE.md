# Build and Compile

## Build System

SonarAI uses a two-stage build process:

1. **Vite** compiles the React/TypeScript frontend and Electron main/preload scripts
2. **electron-builder** packages everything into distributable formats

### Build Pipeline

```
Source Files
    │
    ├── src/**/*.tsx, *.ts     ──► Vite ──► dist/          (renderer bundle)
    ├── electron/main.ts       ──► Vite ──► dist-electron/  (main process)
    ├── electron/preload.ts    ──► Vite ──► dist-electron/  (preload script)
    │
    └── electron-builder.yml   ──► electron-builder ──► release/
        (includes python/ as extraResources)
```

## Commands

```bash
# Full production build (all platforms, current OS)
npm run build

# Platform-specific builds
npm run build:linux    # AppImage + .deb (x64)
npm run build:mac      # .dmg (x64 + arm64)
npm run build:win      # NSIS installer (x64)

# Or use the Linux build script with extra checks
bash build-linux.sh
```

## Configuration

Build config lives in `electron-builder.yml`:

- **appId**: `com.sonarai.app`
- **productName**: `SonarAI`
- **Output directory**: `release/`
- **Python bundling**: `extraResources` copies the entire `python/` directory (excluding `__pycache__` and `.pyc`)
- **ASAR**: Enabled, but Python files are unpacked (`asarUnpack: python/**/*`)

## Vite Config

`vite.config.ts`:
- Dev server on port `58005`
- Path alias: `@` maps to `src/`
- `vite-plugin-electron` handles main + preload entry points
- `vite-plugin-electron-renderer` enables Electron APIs in renderer

## Output Structure

After `npm run build:linux`:

```
release/
├── SonarAI-1.0.0.AppImage       # Portable Linux binary
├── sonar-ai_1.0.0_amd64.deb     # Debian package
├── linux-unpacked/               # Unpacked build for testing
└── builder-debug.yml             # Build debug info
```

## Python in Packaged App

In development, the Python bridge finds scripts at `python/main.py` relative to the app path. In production, they're at `resources/python/main.py` via `extraResources`.

The `SONAR_PYTHON_PATH` environment variable overrides Python binary resolution if set.
