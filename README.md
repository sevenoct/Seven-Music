# Seven Music

**Seven Music** is a free, ad-free music player for Windows 10 / 11 with a black liquid-glass look.
It is a native desktop app: no ads, no account needed to start, just extract and listen.

🌐 **Official website:** [music.sevenboy.my.id](https://music.sevenboy.my.id/)
⬇️ **Download:** [Latest release](../../releases/latest) or [Seven-Music-Windows.zip](https://sevenboy.my.id/downloads/Seven-Music-Windows.zip)
📜 **License:** GPL-3.0

> *Bahasa Indonesia:* Seven Music adalah pemutar musik gratis tanpa iklan untuk Windows 10 / 11. Unduh, ekstrak, lalu jalankan `Seven.exe`.

---

## Download and install

1. Download the ZIP from the [latest release](../../releases/latest) or the [official website](https://music.sevenboy.my.id/).
2. Extract it anywhere.
3. Keep `Seven.exe` next to `WebView2Loader.dll` (sign-in uses the WebView2 loader in the same folder).
4. Run `Seven.exe` and start listening.

**Requirements:** Windows 10 or 11, 64-bit.

Already installed? Seven Music can update itself: open **Settings → Updates → Check now**.

## Features

**Player and design**
- Ad-free and free, no installer needed
- Black liquid-glass look with a left rail, Home carousel and minimal Now Playing player
- Light and dark mode with a smooth fade between them
- Optional multi-colour gradient player background and scrolling marquee for long titles
- Clock mode with big clock, date, battery and lyrics, plus OLED burn-in shifting
- Sleep timer with a countdown ring

**Music and library**
- **Local** tab that scans music on your device and reads ID3 tags
- **Offline mode:** detects a lost connection, switches to downloaded songs, and has a Retry button
- Pin albums, playlists, artists and songs to the sidebar, and drag them to reorder
- **Import from Spotify:** paste a playlist link and save it as a local playlist in the app, no sign-in needed (you can also import it into your YouTube Music account)
- Output picker to switch between speaker, headset and display in place
- Optional **Match Windows volume** sync in Settings → Playback

**Controls**
- Touchpad gestures: two-finger swipe to go back, forward and change songs
- Keyboard shortcuts (arrow keys for next, previous and volume, `P` for the mini player, `Ctrl+F` for global search); press `?` or `/` to see them all
- Right-click or three-dot menus on songs and cards

**Updates and storage**
- In-app updater with "What's new" notes and a version history
- Settings → Storage shows how much space Seven uses and can clear cache and junk files
- Settings → Diagnostics can save a log file for bug reports
- First-run welcome and import guide for new users

See the version-by-version changelog on the [website](https://music.sevenboy.my.id/).

## Built with

Rust · egui / eframe · rodio and Symphonia · wgpu · tao and wry · GitHub Actions builds

## Credits

Seven Music is built by [Muhamad Hasan Ramdani](https://sevenboy.my.id/) on top of **BitChord PC**, with the look and motion inspired by **Mochy Music**. Both are GPL-3.0, so Seven Music is open source under GPL-3.0 as well.

## Contact

Found a bug or have a suggestion? Open an [issue](../../issues) or write to [music@sevenboy.my.id](mailto:music@sevenboy.my.id).

- Website: <https://music.sevenboy.my.id/>
- Main hub: <https://sevenboy.my.id/>
- Author on GitHub: [@sevenoct](https://github.com/sevenoct)

## License

Released under the [GPL-3.0](LICENSE) license.
