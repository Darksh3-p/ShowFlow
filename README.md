# ShowFlow

![Platforms](https://img.shields.io/badge/platform-Windows-informational)

**Run an event's slides, videos and images on a projector from one simple control screen, and let a guest speaker upload and control their own slides wirelessly from their own laptop's browser, with no cable to the projector PC (a phone can also be used). No PowerPoint needed, nothing to install for the speaker.**

Built for churches, conferences, school events and community gatherings: anywhere one operator runs the screen and different people bring their own presentation.

## Features

- **Built-in presentation viewer** for `.pptx` and `.ppsx`, with animations, transitions and an automatic "morph" between slides. Microsoft PowerPoint is not used or required.
- **Playlists** of presentations, videos and images; drag to reorder; instant file search across your media folders.
- **Projector output** on a second display, with a live preview, idle screen, black screen and a program deck that stays underneath playlist items.
- **Admin remote on your own phone:** open **Wireless → Admin Remote**, scan its QR code, and control Previous / Next, Play / Pause, Idle, Stop, volume, the media buttons (restart, repeat, full screen, seek, the videos and music in a slide), the Program slides (tap a slide, like clicking it on the PC), the playlist (add, remove, play) and search your media folders from your phone. It has no presenter tools. It has its own pairing code, separate from the speaker's.
- **Speaker page over Wi-Fi:** the speaker opens the link in their laptop's browser (a phone can also be used: scan the QR code), enters a pairing code, uploads their slides, and controls Next/Previous with a preview, notes, laser, pen and highlighter. You can take control back at any time.
- **Background music** from your own audio files (MP3, WAV, M4A, OGG, FLAC): the small **Music** button in the top bar, also on the admin phone. It keeps playing whatever is on the projector and lowers itself while a video or slide audio is heard.
- **Audio output**: the small speaker icon in the top bar chooses the device all ShowFlow sound plays on (slides, videos, music, effects), with a Test sound button and a shortcut to the Windows Bluetooth settings (to pair a Bluetooth speaker). A small dot on the icon shows when the output was never set or the chosen device (for example a Bluetooth speaker) is not connected.
- **Sound effects** (host only): the small **Effects** button shows the audio files of your folder, with its sub-folders as categories. Pin favorites with the star, reopen recent ones, or search all sounds. By default a new effect stops the one that is playing; turn on **Overlap** in the panel to layer them (press a playing effect again to stop it). The square button next to it stops all effects.
- **Event setup** page: choose the music and the effects folder, set their volumes and how the music fades.
- **Silence Windows notifications** (audio output panel): no device or alert sounds and no pop-ups while ShowFlow is open; your settings come back when you close it.
- **Presenter tools** for the operator: laser, pen, highlighter, eraser, zoom area, spotlight.
- **Edit slide text** in the app without PowerPoint.
- **Local only:** everything runs on your PC and local network. No account, no cloud.

## Download

Get the installer from the [**Releases**](../../releases) page (Windows 10/11, `.exe`).

The installer is not code-signed, so SmartScreen may say "Windows protected your PC". Choose **More info → Run anyway**.

## Quick start

1. **Media Library → Choose folder** with your presentations, videos and images.
2. Add files to a playlist, pick the projector in the **Output** card on the dashboard, then press **Go Live**.
3. For a guest speaker: **Wireless → Guest Speaker → Start wireless server**, let them open the link on their laptop (a phone can also be used: scan the QR code) and type the pairing code.

## Build from source

Requirements: [Rust](https://rustup.rs) (stable), Node.js 18+, Visual Studio Build Tools with "Desktop development with C++", and the WebView2 runtime (see [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/)).

```
npm install
npm run dev        # run in development
npm run build      # installer(s) in target/release/bundle/
cargo test -p showflow-core -p showflow-sharing   # unit tests
```

## Project status

ShowFlow is an **early release**. The code has been reviewed and unit-tested in parts, but has had limited testing on real projectors and with decks authored in Microsoft PowerPoint. Please test before relying on it at an important event, and [open an issue](../../issues/new/choose) for anything that goes wrong.

## Security

The speaker page is plain HTTP on your local network, protected by a pairing code. Use a trusted network or the Windows hotspot.

## Copyright

© 2026 D4rkSh3ep. Made by [Darksh3-p](https://github.com/Darksh3-p) on GitHub.
