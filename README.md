# ShowFlow

![Platforms](https://img.shields.io/badge/platform-Windows-informational)

**Run an event's slides, videos, and images on a projector from one simple control screen—with wireless guest speaker and phone control. No PowerPoint needed, and nothing for speakers to install.**

Built for churches, weddings, school programs, and conferences: anywhere one operator runs the screen, including on standard or older laptops without lag.

## Why ShowFlow?

- **Ultra-lightweight:** A 4 MB installer that uses only ~100 MB of RAM, running smoothly on older 4 GB laptops alongside streaming or recording apps.
- **No PowerPoint needed:** Opens `.pptx` and `.ppsx` files natively—complete with animations, automatic morph transitions, and live text editing.
- **Wireless guest speaker portal:** Speakers open the link in their laptop's browser (or scan the QR code with a phone), enter a pairing code, upload their slides, and control Next/Previous with notes, laser, pen, and highlighter tools. You can take control back at any time.
- **Phone admin remote:** Scan a separate QR code on your phone to control playback, playlists, volume, and media folder search remotely.
- **Smart projector output:** Send output to a second display with live preview, idle/black screens, a persistent background program deck, and operator tools (laser, pen, highlighter, zoom, spotlight).
- **Built-in event audio:** Play background music (MP3, WAV, M4A, OGG, FLAC) that automatically lowers during videos, trigger sound effects (with favorites and overlap mode), and switch audio/Bluetooth outputs easily.
- **Distraction-free live mode:** Automatically silences Windows notifications and pop-ups while ShowFlow is open, restoring your settings on exit.
- **100% local and offline:** Runs completely on your PC and local Wi-Fi—no accounts or cloud required.

## Download

Get the Windows 10/11 (`.exe`) installer from the [**Releases**](../../releases) page.

**Note:** The installer is not code-signed, so Windows SmartScreen may appear. Click **More info → Run anyway** to install.

## Quick start

1. **Load media:** Go to **Media Library → Choose folder** to add your presentations, videos, and images.
2. **Go live:** Add files to a playlist, select your projector in the **Output** card, and click **Go Live**.
3. **Connect wireless:** Open **Wireless → Guest Speaker → Start wireless server** (or **Admin Remote**) and share the local link/QR code and pairing code.

## Build from source

Requirements: [Rust](https://rustup.rs) (stable), Node.js 18+, Visual Studio Build Tools with "Desktop development with C++", and the WebView2 runtime (see [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/)).

```bash
npm install
npm run dev                                      # Run in development
npm run build                                    # Build installer in target/release/bundle/
cargo test -p showflow-core -p showflow-sharing  # Run unit tests
