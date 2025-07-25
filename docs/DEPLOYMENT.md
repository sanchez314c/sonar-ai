# Deployment

## Distribution Formats

| Platform | Format | Architecture |
|----------|--------|-------------|
| Linux | AppImage, .deb | x64 |
| macOS | .dmg | x64, arm64 (universal) |
| Windows | NSIS installer (.exe) | x64 |

## Release Process

1. **Update version** in `package.json`
2. **Update CHANGELOG.md** with release notes
3. **Run the build** for target platform:
   ```bash
   npm run build:linux
   npm run build:mac
   npm run build:win
   ```
4. **Test the packaged app** from `release/` directory
5. **Create a GitHub Release** and attach the built artifacts
6. **Tag the release** in git: `git tag v1.0.0 && git push --tags`

## Build Prerequisites

- All platform builds require the development dependencies installed (`npm install`)
- macOS builds require macOS (cross-compilation not supported by electron-builder for .dmg)
- Windows builds can be done on Windows or via Wine on Linux
- Linux builds work on any Linux distro

## Python Bundling Notes

The Python virtual environment (`python/.venv/`) is included in the packaged app via `extraResources`. This means:

- The packaged app ships with all Python dependencies pre-installed
- Users don't need Python installed to run the packaged version
- The venv is platform-specific (Linux venv won't work on macOS, etc.)

## Post-Deployment Verification

After installing the packaged app:

1. Launch the app
2. Verify the Python backend starts (check console for "Python backend ready")
3. Play a song in Spotify/Tidal/VLC
4. Confirm song detection and lyrics display work
5. Test the "Next Source" cycling
6. Verify settings persistence across restarts
