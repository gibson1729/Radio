# NET-COMMS — Tactical Two-Way Radio (WebRTC / P2P)

A single-file, zero-backend browser walkie-talkie and dispatch console built with HTML, CSS, Vanilla JavaScript, and PeerJS (WebRTC). It supports real-time push-to-talk (PTT) voice audio, text packets, call alerts, and automatic 30-slot mesh networking across mobile phones and full-screen desktop consoles.

## Features

- **Serverless P2P Voice & Data:** Uses WebRTC via PeerJS for low-latency audio streaming and JSON data packets without a custom backend server.
- **30-Slot Auto-Mesh (`S1`–`S30`):** Automatically claims an open slot on the active channel and shifts to the next available slot if the preferred slot is busy.
- **10 Preset Channels + Custom Frequencies:** Includes `ALPHA` (`462.562`) through `JULIET` (`467.612`) plus custom channel names and frequencies.
- **Adaptive Phone & Desktop Layouts:**
  - **Phone Handheld Mode:** Compact portrait layout with a bottom PTT bar.
  - **Desktop Command Console:** Full-screen 3-column layout (`1920x1080` and ultrawide ready) featuring a live 16-segment VU meter, RX volume slider, 1-tap quick dispatch macros, a 30-slot visual matrix, and a scrollable comms log.
  - **Manual View Override:** Cycle between `VIEW:AUTO`, `VIEW:PHONE`, and `VIEW:WEB` from the top status bar.
- **Radio Audio & Tactical Utilities:** Synthesized Web Audio API roger beeps, two-tone call alerts, LCD backlight toggle, RX mute, and persistent callsign/slot/channel settings via `localStorage`.

## Quick Start & Hosting Requirements

Because browsers restrict `navigator.mediaDevices.getUserMedia()` (microphone access) to secure contexts, **do not open `index.html` directly via `file://` if you want voice transmission to work**.

1. **Local Testing:** Serve the folder over `localhost`:
   ```bash
   npx serve .
   # or
   python3 -m http.server 8080
