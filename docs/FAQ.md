# FAQ

**Q: Which media players are supported?**
A: Spotify, Tidal, and VLC. Detection uses D-Bus (Linux), AppleScript (macOS), or window title parsing (Windows).

**Q: Where are lyrics cached?**
A: Locally at `~/.SonarAI/lyrics/` (files) and via Python diskcache (1-week TTL).

**Q: Can I use my own .lrc files?**
A: Yes. Place them in `~/.SonarAI/lyrics/` with the format `Artist - Title.lrc`.

**Q: Why is the window so narrow?**
A: SonarAI is designed as a floating panel (480x850) that sits beside your main workspace. The narrow form factor is intentional.

**Q: The lyrics are out of sync. What do I do?**
A: Synced lyrics depend on accurate timestamps in the LRC file and accurate playback position from the media player. Try "Next Source" to find a better synced version.
