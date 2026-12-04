# Discord Voice Manager

A clean, responsive Python (`tkinter`) GUI client that connects to Discord Gateway over WebSocket to join voice channels with a live session timer, optional HTTP/SOCKS proxy support, and persistent configuration.

## Features
- **Voice Channel Connection:** Join a target voice channel using Token, Guild ID, and Channel ID.
- **Live Voice Timer:** Tracks elapsed time (`HH:MM:SS`) while connected to the voice channel.
- **Proxy Support:** Supports optional `http` and `socks5` proxies (with authentication).
- **Presence & Voice States:** Switch status (`dnd`, `online`, `idle`, `invisible`) and toggle `Self Mute` and `Self Deafen`.
- **Config Persistence:** Save and auto-load settings via `voice_config.json`.
- **Live Logs & Responsive UI:** Real-time connection/heartbeat logs and adaptable layout for desktop and mobile screens (such as Pydroid 3).

## Installation

```bash
pip install websocket-client
# Optional, only if using SOCKS proxies:
pip install PySocks