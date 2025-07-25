# Troubleshooting

## No song detected
- Ensure Spotify/Tidal/VLC is playing
- On Linux, check D-Bus: `dbus-send --print-reply --dest=org.mpris.MediaPlayer2.spotify /org/mpris/MediaPlayer2 org.mpris.MediaPlayer2.Player.Metadata`
- On macOS, check AppleScript permissions

## Python backend not starting
- Check Python 3.8+ is installed
- Verify virtual environment: `python/.venv/`
- Check logs in the Electron console (DevTools)

## No lyrics found
- Try "Next Source" to cycle through providers
- Some songs may not have lyrics available online
- Check network connectivity

## Window not showing
- Electron may fail silently. Check terminal output for errors.
- On Linux, set `--no-sandbox` if you see credentials.cc errors
