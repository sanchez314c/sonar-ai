# Learnings

## JSON-RPC over stdio
Using stdin/stdout JSON-RPC 2.0 for Python-Electron IPC is simple and reliable. No sockets or HTTP needed. The python-bridge.ts manages the subprocess lifecycle.

## D-Bus for Linux Media Detection
Spotify and other MPRIS-compliant players expose metadata via D-Bus at `org.mpris.MediaPlayer2`. This is the most reliable detection method on Linux.

## LRC Sync Timing
Synced LRC files have timestamps like `[00:15.50]`. Using requestAnimationFrame for the highlight loop gives smooth scrolling but requires careful time comparison logic.

## diskcache for Python
Python's `diskcache` library provides simple key-value caching with TTL expiration. Avoids repeated network requests for the same song.

## Frameless Electron Windows
Frameless transparent windows on Linux can be tricky. Setting `frame: false` and `transparent: true` requires compositor support. Custom title bar and window controls are needed.
