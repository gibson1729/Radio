# NET-COMMS — Tactical Two-Way Radio (WebRTC / P2P)

A self-contained, single-file browser walkie-talkie and command dispatch console built with HTML, CSS, Vanilla JavaScript, and PeerJS (WebRTC). It enables real-time push-to-talk (PTT) voice audio, text packets, call tones, and automatic 30-slot peer-to-peer networking across mobile phones, Android WebView wrappers, and full-screen desktop browsers.

---

## Table of Contents

- [Features](#features)
- [Hosting & Android WebView Wrapper Notes](#hosting--android-webview-wrapper-notes)
- [Controls & Shortcuts](#controls--shortcuts)
  - [Primary Transmit & Network Controls](#primary-transmit--network-controls)
  - [Callsign, Slot & Channel Controls](#callsign-slot--channel-controls)
  - [Radio Keypad & Audio Toggles](#radio-keypad--audio-toggles)
  - [Desktop Dispatch Controls & Macros](#desktop-dispatch-controls--macros)
  - [Comms Log & Text Packets](#comms-log--text-packets)
- [Network & Audio Architecture](#network--audio-architecture)
- [Troubleshooting](#troubleshooting)
- [Roadmap / Future Ideas](#roadmap--future-ideas)
- [License](#license)

---

## Features

- **Serverless P2P Voice & Data:** Streams WebRTC audio and sends structured JSON data packets peer-to-peer using PeerJS without a custom backend server.
- **Simultaneous / Full-Duplex Audio:** Each connected unit uses its own WebRTC media stream and `<audio>` element, allowing multiple operators to speak and be heard without a single-speaker floor lock.
- **30-Slot Auto-Mesh (`S1`–`S30`):** Automatically probes your preferred slot on the active channel and shifts to the next open slot if occupied.
- **10 Preset Channels + Custom Tuning:** Includes `ALPHA` (`462.562`) through `JULIET` (`467.612`) plus custom channel labels and decimal frequencies.
- **Responsive Phone & Full-Screen Desktop Views:**
  - **Phone Handheld View:** Compact portrait walkie-talkie interface with a bottom PTT bar.
  - **Desktop Command Console:** Full-screen 3-column layout scaled for `1920x1080` and wider monitors, including a 16-segment VU meter, RX volume slider, 1-tap dispatch macros, a 30-slot mesh grid (`S1`–`S30`), and an active units roster.
  - **Manual View Selector:** Toggle between `VIEW:AUTO`, `VIEW:PHONE`, and `VIEW:WEB` anytime.
- **Synthesized Radio Tones & Persistent State:** Web Audio API roger beeps, two-tone call alerts, LCD backlight toggle, RX mute, and per-device `localStorage` persistence.

---

## Hosting & Android WebView Wrapper Notes

- **HTTPS or `localhost` Required:** Browsers and WebViews block `navigator.mediaDevices.getUserMedia()` (microphone access) on insecure `http://` origins or `file://` URLs. Host `index.html` over **HTTPS** (such as GitHub Pages) or run a local HTTP server (`localhost`).
- **GitHub Pages Deployment:** Place `index.html` at the root of your publishing branch (e.g., `main` -> `/(root)`), wait for the `pages build and deployment` workflow to finish, and open your `https://<username>.github.io/<repo>/` URL.
- **Avoiding Stale Cache in WebView Wrappers:** If you wrap the site URL in an Android WebView container and push updates to `index.html`, disable aggressive WebView caching in your wrapper settings, clear the app's cache in Android settings when testing updates, or append a version query string (such as `?v=2`, `?v=3`) when updating your target URL.

---

## Controls & Shortcuts

### Primary Transmit & Network Controls

| Control / Input | Where It Appears | Behavior |
| :--- | :--- | :--- |
| **HOLD TO TALK (PTT)** | Main dock (bottom on phone, center deck on desktop) | Press and hold (mouse, touch, or pointer) to enable your microphone track (`micTrack.enabled = true`), light the `TX` LED, and broadcast `TX_START` to connected peers. Releasing sends `TX_END` and plays the roger beep if enabled. |
| **`Spacebar` (Hold)** | Desktop / Web keyboard | Holds PTT transmission when focus is not inside an `INPUT`, `TEXTAREA`, or `SELECT` field. |
| **`VIEW:AUTO`** | Top status bar | Cycles layout mode across `VIEW:AUTO` (landscape desktop vs. portrait handheld), `VIEW:PHONE` (compact vertical), and `VIEW:WEB` (full-screen 3-column console). Saved to `localStorage`. |
| **`SYNC`** | Top status bar | Triggers `forceResync()` to re-initialize/re-sync your slot on the current channel and scan for peers. |

### Callsign, Slot & Channel Controls

| Control / Input | Where It Appears | Behavior |
| :--- | :--- | :--- |
| **Callsign Input (`Code`)** | Radio chassis tuning row | Enter up to 14 characters (for example, `ALPHA 1`, `TOWER 1`, `UNIT 2`) to identify your station on the LCD, active roster, and comms log. |
| **Slot Selector (`SLOT 1`–`SLOT 30`)** | Radio chassis tuning row | Selects your preferred slot (`1`–`30`). If that slot is taken, the app automatically shifts to the next free slot. |
| **`LOCK`** | Radio chassis tuning row | Saves your updated Callsign and preferred Slot to `localStorage`, refreshes the LCD, and rejoins the channel network. |
| **Channel Preset Dropdown** | Radio chassis tuning row | Switches between preset channels `CH 01 - ALPHA (462.562)` through `CH 10 - JULIET (467.612)` and rejoins on that channel's slot namespace. |
| **Custom Channel Name & Frequency + `JOIN`** | Radio chassis tuning row | Tunes to a custom channel label (up to 10 chars) and frequency (formatted to 3 decimal places, e.g., `465.500`), saving both to `localStorage`. |

### Radio Keypad & Audio Toggles

| Key / Button | Function |
| :--- | :--- |
| **`CH ▼` / `CH ▲`** | Steps backward or forward through the preset channel list and tunes immediately. |
| **`CALL TONE`** | Plays a repeating two-tone alert sound locally and broadcasts a `CALL_TONE` packet to all linked radios. |
| **`LIGHT`** | Toggles the LCD backlight tint (`backlight-on`) on the frequency display. |
| **`ROGER:ON/OFF`** | Enables or disables the two-tone roger beep played when a transmission ends. |
| **`MUTE:ON/OFF`** | Mutes or unmutes incoming remote `<audio>` streams and synthesized tones (`MUTED` / `STANDBY` on LCD). |

### Desktop Dispatch Controls & Macros

| Control | Function |
| :--- | :--- |
| **Audio Bus & RX Gain (`VU Meter` + `RX VOL`)** | Displays live/active audio bus segments (`IDLE`, `TX LIVE`, `RX AUDIO`) and adjusts incoming remote audio volume (`0%`–`100%`). |
| **Channel Slot Matrix (`S1`–`S30`)** | Visual 30-slot grid highlighting your own slot (`self`), linked peers (`linked`), and active speakers (`speaking`). |
| **Quick Dispatch Packets (`1-TAP`)** | Sends preset text packets (`ROGER / COPY`, `10-4 STAND BY`, `RADIO CHECK`, `ALL CLEAR`) over the data channel to all connected peers. |

### Comms Log & Text Packets

| Control | Function |
| :--- | :--- |
| **Comms Log** | Displays timestamped `[HH:MM]` system events (`sys`), transmitted messages (`tx`), and incoming transmissions/packets (`rx`), auto-scrolling to the latest entry. |
| **`CLEAR`** | Clears all entries from the Comms Log box. |
| **Text Packet Input + `SEND` (or `Enter`)** | Broadcasts a `TEXT_PACKET` message to all connected peers on the active channel and logs it locally. |

---

## Network & Audio Architecture

- **Deterministic Slot Peer IDs:** Each slot on a channel maps to a PeerJS ID formatted as `twr-s30-<CHANNEL>-SLOT<1..30>` (using public Google STUN servers for NAT traversal).
- **One-by-One Connection Queue & Scan Loop:** After claiming an open slot, the client queues connection attempts to other slots (`1..30`) with short intervals and periodically re-checks open slots so newly joined units link up.
- **Generation Guard & Cleanup:** Each network join increments `joinGeneration` and tears down stale `Peer`, `DataConnection`, and `MediaConnection` instances on channel/slot changes or page unload (`pagehide` / `beforeunload`) to prevent race conditions.
- **Directional Media Call Initiation:** To avoid duplicate media calls between two connected peers, the lower-numbered slot initiates `peer.call(peerId, localMicStream)` while the higher-numbered slot answers incoming calls.

---

## Troubleshooting

- **Microphone Permission Denied or Unavailable:** Confirm the page is loaded over `https://` or `localhost`, grant microphone permission in your browser/WebView settings, and hold **PTT** again.
- **No Incoming Voice Heard on Mobile:** Mobile browsers often require a user gesture before playing remote `<audio>` streams. Tap **PTT** (or another control) once to unlock audio playback and check that `MUTE` is `OFF` and `RX VOL` is above `0%`.
- **Two Phones Showing the Same Callsign:** Each phone stores its own callsign in `localStorage`. Set a distinct `Code` (e.g., `ALPHA 1`, `ALPHA 2`) on each device and tap **LOCK**.
- **Slot Already in Use:** If your chosen slot is taken, the radio automatically shifts to the next open slot (`1`–`30`) and updates the `SLOT` indicator on the LCD.

---

## Roadmap / Future Ideas

- Optional per-slot automatic default callsigns (`UNIT-1`..`UNIT-30`) when no custom callsign has been set yet.
- Optional TURN server configuration for strict cellular/carrier NAT environments where STUN alone cannot establish direct WebRTC media.
- Channel scan mode to cycle across preset channels looking for active traffic.

---

## License

MIT
