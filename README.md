# Seven Music

**Seven Music** is a free, ad-free music player for Windows 10 / 11 and Android with a black liquid-glass look.
On Windows it is a native desktop app: no ads, no account needed to start, just install and listen. The Android app lives in its own repository: [sevenoct/SevenMusicAPK](https://github.com/sevenoct/SevenMusicAPK).

🌐 **Official website:** [music.sevenboy.my.id](https://music.sevenboy.my.id/)
⬇️ **Download:** [Setup installer (recommended)](https://github.com/sevenoct/Seven-Music/releases/latest/download/seven-music-setup.exe) · [Portable ZIP](https://github.com/sevenoct/Seven-Music/releases/latest/download/Seven-windows.zip) · [Android APK](https://github.com/sevenoct/SevenMusicAPK/releases/latest/download/SevenMusic.apk) · [All releases](../../releases/latest)
📜 **License:** GPL-3.0

> *Bahasa Indonesia:* Seven Music adalah pemutar musik gratis tanpa iklan untuk Windows 10 / 11 dan Android. Unduh installer, jalankan, lalu mulai mendengarkan. Atau pakai ZIP portabel: ekstrak, lalu jalankan `Seven.exe`. Versi Android ada di [repo SevenMusicAPK](https://github.com/sevenoct/SevenMusicAPK).

---

## Download and install

### Windows

Pick one of two ways to get Seven Music for Windows from the [latest release](../../releases/latest) or the [official website](https://music.sevenboy.my.id/):

**Setup installer (recommended)**

1. Download [`seven-music-setup.exe`](https://github.com/sevenoct/Seven-Music/releases/latest/download/seven-music-setup.exe).
2. Run it and follow the setup. If Windows SmartScreen warns about a new app, choose **More info → Run anyway**.
3. Open Seven Music and start listening.

**Portable ZIP (no install)**

1. Download [`Seven-windows.zip`](https://github.com/sevenoct/Seven-Music/releases/latest/download/Seven-windows.zip).
2. Extract it anywhere.
3. Keep `Seven.exe` next to `WebView2Loader.dll` (sign-in uses the WebView2 loader in the same folder).
4. Run `Seven.exe` and start listening.

**Requirements (Windows):** Windows 10 or 11, 64-bit.

### Android

The Android app is a ready-to-install APK of about 50 MB. Its code and releases live in the **[SevenMusicAPK](https://github.com/sevenoct/SevenMusicAPK)** repository.

1. Download [`SevenMusic.apk`](https://github.com/sevenoct/SevenMusicAPK/releases/latest/download/SevenMusic.apk) from the [latest Android release](https://github.com/sevenoct/SevenMusicAPK/releases/latest).
2. When Android asks, allow installing apps from your browser or file manager (just this once).
3. Open the APK, tap **Install**, then open Seven Music and start listening.

There is nothing to extract and no account is needed to start. Android versions are numbered separately from Windows, so check the [Android releases](https://github.com/sevenoct/SevenMusicAPK/releases) for the newest one.

Already installed on Windows? Seven Music can update itself: open **Settings → Updates → Check now**.

## Features

The first groups below describe the Windows app. The Android app is listed at the end.

**Player and design**
- Ad-free and free, with a setup installer or a portable ZIP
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

**Android app**
- Same black liquid-glass look, with an auto-sliding Home carousel, Jump back in, song mixes and a floating mini player above the bottom bar
- **Random plays:** tap roll!! and the covers spin past like a slot machine, then the song it lands on starts playing
- Library with playlists, favourites, albums, downloads and transfer in a pill menu
- Playlist pages with a cover mosaic, a soft colour wash, and shuffle, play and search under the title
- Home screen widgets (wide 4x1 and compact 2x2) with the cover, play/pause, next and favourite
- Get it from [SevenMusicAPK](https://github.com/sevenoct/SevenMusicAPK)

See the version-by-version changelog on the [website](https://music.sevenboy.my.id/).

## Built with

Windows app: Rust · egui / eframe · rodio and Symphonia · wgpu · tao and wry · GitHub Actions builds

## Credits

Seven Music is built by [Muhamad Hasan Ramdani](https://sevenboy.my.id/) on top of **BitChord PC**, with the look and motion inspired by **Mochy Music**. Both are GPL-3.0, so Seven Music is open source under GPL-3.0 as well.

## Contact

Found a bug or have a suggestion? Open an [issue](../../issues) or write to [music@sevenboy.my.id](mailto:music@sevenboy.my.id).

- Website: <https://music.sevenboy.my.id/>
- Android app: <https://github.com/sevenoct/SevenMusicAPK>
- Main hub: <https://sevenboy.my.id/>
- Author on GitHub: [@sevenoct](https://github.com/sevenoct)

## License

Released under the [GPL-3.0](LICENSE) license.
