<img src="ShowFlow.png" alt="ShowFlow" width="100%">

# ShowFlow

![Platforms](https://img.shields.io/badge/platform-Windows-informational)

**Run an event's slides, videos, and images on a projector from one simple control screen—with wireless guest speaker and phone control. No PowerPoint needed, and nothing for speakers to install.**

## Download

Get the Windows 10/11 (`.exe`) installer from the [**Releases**](../../releases) page.

**Note:** The installer is not code-signed, so Windows SmartScreen may appear. Click **More info → Run anyway** to install.

Built for churches, weddings, school programs, and conferences: anywhere one operator runs the screen, including on standard or older laptops without lag.

## Why ShowFlow?

- **Ultra-lightweight:** A less than 5 MB installer that uses only 100-200 MB of RAM, running smoothly on older 4 GB laptops.
- **No PowerPoint needed:** Opens `.pptx` and `.ppsx` files natively—complete with animations, automatic morph transitions, and live text editing.
- **Wireless guest speaker portal:** Speakers open the link in their laptop's browser (or scan the QR code with a phone), enter a pairing code, upload their slides, and control Next/Previous with notes, laser, pen, and highlighter tools. You can take control back at any time.
- **Phone admin remote:** Scan a separate QR code on your phone to control playback, playlists, volume, and media folder search remotely.
- **Smart projector output:** Send output to a second display with live preview, idle/black screens, a persistent background program deck, and operator tools (laser, pen, highlighter, zoom, spotlight).
- **Built-in event audio:** Play background music (MP3, WAV, M4A, OGG, FLAC) that automatically lowers during videos, trigger sound effects (with favorites and overlap mode), and switch audio/Bluetooth outputs easily.
- **Distraction-free live mode:** Automatically silences Windows notifications and pop-ups while ShowFlow is open, restoring your settings on exit.
- **100% local and offline:** Runs completely on your PC and local Wi-Fi—no accounts or cloud required.

## Quick start

1. **Load media:** Go to **Media Library → Choose folder** to add your presentations, videos, and images.
2. **Go live:** Add files to a playlist, select your projector in the **Output** card, and click **Go Live**.
3. **Connect wireless:** Open **Wireless → Guest Speaker → Start wireless server** (or **Admin Remote**) and share the local link/QR code and pairing code.

## Version/Update
v1.0.3 - ShowFlow v1.0.3:
- [New] - Sound Effects on the Admin Remote. A new Effects tab lets you play your sound effects from your phone, with categories, favorites, search, volume, and Stop all. The sounds play on the laptop, where you still choose the effects folder.
- [Improved] - Background music controls. They now have their own "Background music" label under Sound and more on the Admin Remote, so they're easy to tell apart from the main volume.

v1.0.2 - ShowFlow v1.0.2:
- [New] - Record Timings. Play a presentation live and ShowFlow remembers how long each slide stayed on screen. Save the timings into the file, and it moves to the next slide by itself from then on.
- [Removed] - Windows Hotspot buttons. Windows can't start a hotspot without a network connection to share, so the Start and Stop buttons failed at venues with no internet. The Wireless page now has a Network setup note: connect the laptop and the phone to the same network using a phone hotspot, a local Wi-Fi router, or a pocket WiFi. No internet is needed.
- [Improved] - Phone connection. If the laptop has more than one network, ShowFlow now asks which one the phone is on instead of guessing, so the QR code always points to the right address. A short hint under the QR also reminds you to turn off mobile data if the page doesn't load.
 
## Project status

ShowFlow is an **early release**. The code has been reviewed and unit-tested in parts, but has had limited testing on real projectors and with decks authored in Microsoft PowerPoint. Please test before relying on it at an important event, and [open an issue](../../issues/new/choose) for anything that goes wrong.

## Security

The speaker page is plain HTTP on your local network, protected by a pairing code. Use a trusted network or the Windows hotspot.

## Copyright

© 2026 DarkSh3-p.
