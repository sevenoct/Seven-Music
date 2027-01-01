# Progress: BitChord PC x Mochy skin (handoff untuk Claude)

Terakhir diperbarui: 26 Des 2026 (sesi PO token cara Mochy)
Bahasa user: Indonesia, santai. Balas dalam bahasa Indonesia.
ATURAN KIRIM: tiap balasan yang mengubah kode, SELALU kirim ulang ketiga file bersama-sama: `seven.patch`, `RELEASE_NOTES.md`, dan file progress ini (+ `build.yml` bila berubah), supaya user tidak perlu scroll mencari.
ATURAN /n (dari user, berlaku seterusnya): bila pesan user diawali atau berisi `/n`, artinya JANGAN update atau ubah file progress ini sama sekali (dan jangan kirim ulang ketiga file hanya karena itu). File progress, `seven.patch`, dan `RELEASE_NOTES.md` HANYA diubah/dikirim ulang bila ada HASIL PATCH BARU (perubahan kode). Pertanyaan, penjelasan, bantuan di luar kode (misal isi deskripsi repo GitHub), dan balasan tanpa perubahan kode tidak menyentuh progress.

## >>> BACA INI DULU (status aktual, diverifikasi dari isi `seven.patch` 29 Nov 2026) <<<
File ini TIDAK berurutan waktu dan sebagian nomor sesi ganda (hasil beberapa chat Claude yang berbeda). Yang menentukan adalah ISI PATCH, bukan urutan di sini. Bagian yang sudah tidak berlaku diberi tanda **[USANG]**; nomor ganda diberi huruf (41B, 43B, 44B, 45B, 46B, 46C).
Pegangan:
1. **Video (tombol V) = ORIGINAL BitChord.** `motion.rs` dan pencarian video di `backend.rs` TIDAK diubah patch (sesi 44B mengembalikannya). Sejak 26 Des `innertube.rs` diubah, hanya untuk menambah audio HLS. Semua yang menyangkut streaming relay loopback, badge "Finding/Loading/Downloading video", badge "Not found", `youtube_video`, `search_videos` (sesi 43B, 55, 56) TIDAK ADA di patch. Jangan dianggap ada.
2. **[USANG sebagian: sesi 58bv MENGHAPUS setelan Settings > Window > Fix flicker; 1 px ekstra kini SELALU aktif, lihat 58bv.]** **Fix flicker saat launch (`preset_fix_flicker`, sesi 58b) DICABUT** (dikira penyebab "Not responding" saat launch, tapi penyebab SEBENARNYA ditemukan di Sesi 58j: deadlock `ctx.cumulative_pass_nr()` di dalam `ctx.data_mut` pada `hero.rs`, bagian morph 58b; pencabutan flicker preset mungkin tidak bersalah). Setelan Settings > Window > Fix flicker tetap ada (default OFF) dan disalin di frame pertama seperti sebelum 58b. Kedip saat launch BELUM diperbaiki. Jangan menambah lagi pengaturan ukuran jendela saat window dibuat tanpa uji di PC.
3. **Kode mati dibersihkan (sesi 58i):** `shell::sidebar` (+ `sidebar_material`, `sidebar_collapse`, `SIDEBAR_W`, `RAIL_W`), `shell::rim_shapes`, `fx::wave` (seekbar bergelombang), `fx::roomy`, `Cache::refresh` dihapus. Rujukan lama ke fungsi-fungsi itu di bawah sudah usang. Seekbar = rata (`fx::flat_fill`).
4. **Ada di patch (aktual):** rail kiri + glass OLED, carousel Home, morph ucapan -> "Home" (`fx::pinned_head`), Settings (Updates, Storage, Window, Playback termasuk "Match Windows volume" di `sysvol.rs`, default OFF), pin/geser baris rail, kartu shortcut `?` atau `/` (`help.rs`), updater di dalam app (dialog, Minimize -> kartu mini, riwayat versi), notice offline + Retry, Clock mode (versi sederhana), light mode, picker output, gesture touchpad.
5. **Sejak 26 Des bisa dikompil di sandbox** (`cargo check` Linux, Rust 1.100.1 dari conda-forge; apt: libasound2-dev libgtk-3-dev libwebkit2gtk-4.1-dev libxdo-dev libayatana-appindicator3-dev libdbus-1-dev). Kode khusus Windows tetap hanya teruji lewat GitHub Actions. Catatan lama: Yang terbukti hanya build GitHub Actions milik user; bagian sesi 55-58 belum ada konfirmasi build hijau.
6. Jendela "ping" saat Restart to update sudah hilang (sesi 58g): hanya `CREATE_NO_WINDOW`, bukan `DETACHED_PROCESS`.

## Tujuan
App PC (Windows) basis **BitChord-PC-Official** (Rust, egui 0.37 + rodio), seluruh "kulit" diganti **Mochy Music**
(warna/tema, ikon, logo, tombol, tab bar, animasi). Keduanya GPL-3.0: hasil harus GPL-3.0, open source, kredit BitChord + Mochy.

## Permintaan user (berlaku)
1. Abaikan patch lama, buat ulang semuanya.
2. Ganti semuanya langsung dengan kulit Mochy.
3. Sidebar BitChord diganti/digabung dengan tab bar Mochy, jadi SATU nav saja. Isi sidebar non-tab
   (Downloads, New, Transfer, playlist) dipindah ke Library/Settings, tidak ada fitur hilang.
4. Output: satu file patch (`bitchord-mochy.patch`) + `build.yml`.
5. Tiap balasan, perbarui file progress ini.
6. SEMUA teks di app (label, tombol, pesan, setting, komentar kode baru) wajib FULL ENGLISH. Chat dengan user tetap bahasa Indonesia.

## Alur build user (jangan diubah tanpa alasan)
- Repo user berisi patch + `.github/workflows/build.yml`. Workflow: checkout repo user (`mine/`) + BitChord resmi di commit
  `7ed3e48450d8c51b76c1b429855079e515a4e723` (`src/`), `git apply --whitespace=nowarn ../mine/<patch>`,
  `cargo build --release --locked` di windows-latest, upload `bitchord.exe` + `WebView2Loader.dll` (x64) sbg artifact `bitchord-windows`.
- `git config --global core.autocrlf false` wajib.

## Sesi 3 (permintaan + yang dikerjakan)
Permintaan: (1) lebih glass/liquid glass (blur di belakang, ala iOS 27 / sevenboy.my.id), (2) tab bar pindah ke KIRI, tetap melayang + rounded,
(3) playlist jadi tombol di rail itu seperti Spotify, (4) transfer playlist Spotify gagal "Spotify refused an access token".
- [x] `tabbar.rs` ditulis ulang: rail vertikal kiri (lebar 64, x=12, mulai y=54, berhenti di atas player). 4 tab + garis + Favourite Songs + cover tiap playlist
      (scroll, klik buka, klik kanan = Hide). Pill spring sekarang sumbu Y. Tinggi rail menyesuaikan jumlah playlist. `tabbar::PAGE_LEFT` = margin kiri halaman (CentralPanel).
- [x] `shell::chrome_glass` jadi liquid glass: frost blur cover tembus (alpha 150), tint tipis (96), sheen atas, rim terang + highlight tepi atas. Dipakai rail + player bar.
- [x] `transfer/spotify.rs`: `access_token` mencoba beberapa secret TOTP (5 terbaru, 3 mirror + fallback v61), pakai `server-time` Spotify, header web-player,
      error menyebut HTTP status + versi secret + selisih jam PC. Penyebab paling mungkin: host secret thetadev diblok/mati (ISP) lalu fallback v61 sudah kedaluwarsa.
- [x] Build 1 gagal: 1 error (`tabbar::H` di pages.rs:98) -> sudah diganti `96.0 + 24.0`. Sisanya hanya warning. Build ulang belum dikonfirmasi.
- [ ] Belum bisa diuji koneksi Spotify. Blur sungguhan atas isi halaman TIDAK mungkin di egui; rail berada di margin, jadi yang
      di-blur = latar/cover di belakangnya.
- [ ] Hilang: drag-reorder playlist di rail (urutan lama tetap dipakai).

## Sesi 4
- Build sesi 3 lolos (user: "perfect"). Permintaan: hapus bayangan panjang di belakang rail + player, hapus lonjong sheen tengah, warna bar tidak ikut musik: OLED hitam, tetap liquid glass.
- [x] `chrome_glass` = hitam 0,0,0 alpha 226 + rim putih 18% + rim dalam + highlight tepi atas. Tanpa frost cover, tanpa sheen.
- [x] `soft_shadow` dihapus dari rail dan player; strip gradient `vgradient(panel 0->0.66)` di bawah player dihapus.
- [ ] Latar halaman (`shell::background`) masih bisa ikut warna musik; belum diminta diubah.
- [ ] Ide pindahan Mochy (belum dikerjakan): wavy seekbar, like burst, press bounce, cover reflection, progressive blur, visualizer, recap.

## Sesi 5
- Permintaan: context menu (mis. "Add to favourites") disamakan dengan rail/player, seragam semua.
- [x] `theme::menu_fill` & `surface_fill` = hitam OLED (0,0,0, 226/236); `popup_shadow` = NONE; `window_stroke` dihapus.
- [x] `shell::frost_menus` tidak lagi memasang tekstur cover; menambah rim putih 18%, rim dalam, highlight tepi atas ke tiap frame menu (`list.add(clip, shape)`, API egui 0.37 belum dikompil).
- [ ] Jika build error: cek `PaintList::add` / `Shape::rect_stroke` di `frost_menus`.

## Sesi 6 (diminta user sebagai "last/final")
- Permintaan: maximize tanpa border (seperti Spotify), ganti nama jadi Seven, credits di Settings (Inggris, sevenboy.my.id + IG mhdhasan.r), logo diganti.
- [x] `titlebar.rs::frame`: `DWMWA_BORDER_COLOR`(34)=NONE (hapus outline 1px Win11); `WM_NCCALCSIZE` saat `IsZoomed` -> client = `rcWork` monitor (tanpa frame/gap). Belum dikompil.
- [x] Logo: `assets/icon/icon.png`, `icon.ico` (kotak hitam rounded + not putih "7"), `mark.png` (not putih transparan 256x171) dari gambar user.
- [x] Rename tampilan -> "Seven": judul jendela, tray, update card, notes, teks Settings, preset name, shortcut desc, Discord default name + tombol (-> sevenboy.my.id), ProductName/FileDescription exe.
      TIDAK diubah (sengaja): nama biner `bitchord.exe` (build.yml), app id eframe `"BitChord"` (lokasi simpanan setting), folder `Downloads/BitChord`, User-Agent hires/update.
- [x] `pages::settings_credits` (akhir Settings, hidden saat search): kartu hitam OLED, logo, "Seven", Muhamad Hasan Ramdani, 2 tombol link, kredit BitChord PC + Mochy Music, GPL-3.0.
- [ ] `shell::mark` jadi `pub`. Jika build error: cek `DWMWINDOWATTRIBUTE(34)`, import Gdi di titlebar, `open_url`.

## Sesi 7
- Foto user: app tidak memenuhi layar (browser terlihat di kiri/atas), logo/nama exe masih lama. Permintaan: repo baru + build.yml baru, fullscreen betul, outline rail+player lebih tipis & agak blur, logo di atas Home.
- [x] Output sekarang `seven.patch` + `.github/workflows/build.yml` baru (repo mana pun: checkout `${{ github.repository }}`; exe di-copy jadi `Seven.exe` + `WebView2Loader.dll`; artifact `Seven-windows`). Nama biner Cargo tetap `bitchord` (Cargo.lock `--locked`).
- [x] `titlebar.rs::frame`: tambah `WM_GETMINMAXINFO` (ptMaxPosition/ptMaxSize = rcWork) + guard di `WM_NCCALCSIZE` (override hanya jika ukuran proposed ~ work area). Belum dikompil; penyebab pasti "space kosong" belum terkonfirmasi (foto ambigu).
- [x] `shell::rim_shapes`: rim 3 stroke (4.0/2.5/1.0 px, alpha 4/7/17) + highlight 30; dipakai `chrome_glass` dan `frost_menus`.
- [x] `tabbar.rs`: sel logo `LOGO_H`=58 di atas Home (mark.png putih, klik = Home).

## Sesi 8
- Permintaan: (1) Home menampilkan carousel playlist/rekomendasi yang auto-geser seperti video Mochy, (2) latar warna cover jangan full: sisakan bar hitam kiri + atas.
- [x] `src/ui/hero.rs` (baru): kartu hero di atas Home. Slide: Continue (lagu terakhir/ yang diputar), From your playlists (maks 3), Recommended for you (dari shelf feed, maks 3), selang-seling, maks 7.
      Latar = cover 60px diregangkan (blur lewat filtering GPU) + gradient gelap + cover tajam kanan + kicker/judul/sub + tombol Play + dot. Geser tiap 5,5 dtk, dissolve 0,7 dtk, berhenti saat kursor di atas kartu, dot bisa diklik.
      Play = putar lagu/koleksi; klik kartu = buka koleksi (Continue -> buka Now Playing). Judul "Home" dihapus (`pages::home`).
- [x] (SALAH BACA, DIBATALKAN) inset hitam kiri/atas: user justru mau TANPA bar hitam.
- [ ] BELUM dikompil (sandbox tanpa internet). Jika error: cek `hero.rs` (`multiply_opacity` di child Ui, `paint_remote`, `anim_bool`), `shell::corner_mask`.
- [ ] Blur teks saat transisi seperti di video tidak ada (egui tak punya blur); diganti dissolve + teks naik.

## Sesi 9
- Permintaan: (1) latar cover playlist full tanpa bar hitam kiri/atas, (2) nama/ikon shortcut balik jadi "BitChord" tiap app dibuka, (3) logo baru putih transparan (file belum terlampir).
- [x] Akar bar hitam: `pages::collection` melukis `shell::cover_wash` mulai 48px kiri/18px atas dari konten, dan ScrollArea memotongnya di margin halaman (PAGE_LEFT=98). Sekarang rect wash = tepi kiri jendela (`content_rect().left()`), atas = min(cursor-18, tepi atas), kanan = `ui.clip_rect().right()`; `cover_wash` melukis dengan painter yang clip-nya `content_rect ∩ rect` (bukan clip halaman).
- [x] Akar "BitChord" balik: `appicon.rs::shortcuts` membuat `BitChord.lnk` di Start menu (karena exe bernama Seven.exe -> `points_elsewhere`) dan menimpa ikon semua .lnk tiap start. Sekarang: link jadi `Seven.lnk`, `BitChord.lnk` lama yang menunjuk exe ini dihapus, dan ikon shortcut pilihan user (bukan exe / bukan folder icons data) TIDAK ditimpa lagi.
- Catatan: app ini native Rust (egui), BUKAN web; `Seven.exe` stand-alone, hanya butuh `WebView2Loader.dll` di sebelahnya (dipakai login).
- [x] Logo baru (not putih transparan, dari file user): `mark.png` 256x256 (putih, alpha dibersihkan, tengah), `icon.png` 512, `icon.ico` 10 ukuran; semua putih transparan tanpa kotak. `shell::mark` H 171->256 (mark sekarang persegi), kotak logo rail 36x36.
- [ ] Belum dikompil.

## Sesi 11
- Foto user: build sesi 10 bagus. Revisi: (1) atas halaman playlist masih hitam, (2) latar carousel jangan crop-zoom/pecah, pakai cover blur memanjang, (3) tab bar + player blur ala Mochy tapi tetap gelap, (4) hapus outline tab bar + player.
- [x] (1) Akar: `Painter::with_clip_rect` MENGIRISKAN (intersect) dengan clip painter asal, jadi wash tetap terpotong margin halaman. `shell::cover_wash` sekarang pakai `ctx.layer_painter(ui.layer_id()).with_clip_rect(rect)` + `set_opacity(ui.opacity())`.
- [x] (2) `hero::soft_cover`: cover utuh 32px DIREGANGKAN ke seluruh kartu (uv penuh, bukan crop tengah), tint abu 185. Outline kartu dihapus.
- [x] (3)+(4) `shell::chrome_glass`: `frost()` (cover blur dipetakan ke posisi jendela) + hitam 78%, fallback hitam 226; tanpa rim. `frost_menus` dikosongkan (menu tanpa rim). Outline pill tab aktif di `tabbar.rs` dihapus. `rim_shapes` dibiarkan `#[allow(dead_code)]`.
- [ ] Belum dikompil. Cek jika error: `ui.opacity()`, `Painter::set_opacity`, `layer_painter` di `cover_wash`.

## Sesi 12
- Permintaan: specular/rim dihapus (flat), logo rail pindah ke kiri bawah, carousel bisa digeser samping (touchpad 2 jari / wheel mouse).
- [x] Rim/specular sudah hilang sejak sesi 11 (chrome_glass flat); tidak ada highlight lain di bar.
- [x] `tabbar::LOGO_H`=0; logo dilukis `tabbar::logo` (Area) di kiri bawah jendela (x tengah = EDGE+W/2, y = bawah-46, sejajar player), klik = Home.
- [x] `hero::show`: saat kursor di atas kartu, `Event::MouseWheel`: unit Point dgn |dx|>1,2|dy| (touchpad) diakumulasi, >40 = ganti slide (cooldown 0,45 dtk, kiri = berikutnya); unit Line/Page (wheel mouse) 1 notch = 1 slide (cooldown 0,3 dtk, bawah = berikutnya). Event itu menolkan `smooth_scroll_delta/raw_scroll_delta` agar halaman tak ikut gulung; touchpad vertikal tetap menggulung halaman.
- [ ] Belum dikompil. Cek: `egui::MouseWheelUnit`, `ctx.input_mut` field `smooth_scroll_delta`/`raw_scroll_delta`.

## Sesi 13 (14 ide dari daftar, semuanya dikerjakan; output `seven.patch`, build.yml tidak berubah)
Basis: patch sesi 12 (`seven.patch` lama) + fitur baru -> `git diff --binary` ke commit 7ed3e48. `git apply --check` ke base bersih lolos, hasil identik.
File baru: `src/ui/fx.rs` (efek), `src/ui/stats.rs` (statistik dengar). Disimpan di storage eframe: `seven_stats`, `display_name`, `visualizer`.
- [x] Home: sapaan "Selamat pagi/siang/sore/malam, <nama>" + tanggal & jam (`fx::local_clock`, `ytmapi::local_secs`). Nama = Settings > "Name on Home" (default "Hasan"; kosong -> nama depan akun).
- [x] Home: "Jump back in" (`hero::jump_back_in`): maks 2 baris kartu kecil dari `stats.recent`; sebelum ada riwayat lokal pakai shelf "Listen again". Kartu masuk berurutan (fade + naik 10px), tekan = bounce, klik = putar.
- [x] Hero larut ke latar: `layer()` tanpa slab hitam; gradient transparan -> warna latar di kaki kartu (`end`).
- [x] Warna halaman ikut hero: `hero::show` melukis wash (gradient warna cover -> `shell::page_ground`) lewat layer painter, warna diambil `fx::cover_tint` (rata-rata piksel vivid dari cover 32px via `ctx.try_load_bytes` + crate image) dan di-glide 1,1 dtk antar slide.
- [x] **[USANG, kode dihapus Sesi 58i; seekbar rata sejak Sesi 15]** Seekbar bergelombang: `fx::wave`, dipakai Now Playing + mini player. Bergerak saat main, datar saat jeda/held; ada knob.
- [x] Animasi like: `fx::burst` (cincin + 8 hati kecil), dipicu bintang di Now Playing dan mini player saat like (hanya jika login). `fx::paint_bursts` dipanggil sekali per frame di akhir `App::ui`.
- [x] Tombol membal: `fx::press` (skala 0,85 dengan anim) di transport player bar, Now Playing (0,85 dari 0,9), mini player, `icon_button`, `pill` (sepertiga efek).
- [x] Pantulan cover: `widgets::cover_reflection` (mesh cermin, alpha turun kuadrat), hanya cover persegi di Now Playing.
- [x] Visualizer: `fx::visualizer` di kiri-kanan kapsul player, tinggi = `audio.status.level()` (RMS asli, bukan spektrum) dihaluskan; toggle Settings > Player appearance > Visualizer.
- [x] Settings: kartu profil (`pages::settings_profile`: logo, nama, 4 statistik, field nama), kartu "Listening" (5 artis teratas dgn bar), tiap grup punya ikon di tile bulat (`section_icon`).
- [x] Statistik: `Stats` menghitung lagu setelah 20 dtk didengar, menit dengar, plays per artis, 16 lagu terakhir.
- [x] Animasi masuk halaman: `fx::begin_page/enter`; kartu feed fade berurutan 45 ms/kartu (maks 0,45 dtk) selama 1,2 dtk pertama halaman dibuka. Naik sedikit hanya untuk "Jump back in"; kartu feed fade saja (egui tak bisa menggeser kartu tanpa mengubah layout; halaman sendiri sudah naik 18px).
- [x] Hover kartu: zoom 6% -> 9%, tombol play pindah ke tengah cover persegi (poster tetap di pojok), membesar saat hover.
- [ ] BELUM dikompil (sandbox tanpa crate registry). Cek jika error: `fx.rs` (`ctx.try_load_bytes`, `get_temp_mut_or_default`, `PathShape::line`), `widgets::cover_reflection` (`Mesh::with_texture`, `epaint::Vertex`), `hero.rs` (`layer_painter`/`set_opacity`, `new_child`), `widgets::card_shape` (`ui.scope` + `multiply_opacity`).
- [ ] Catatan: wave & visualizer menambah frame (16/33 ms) saat lagu main; matikan "Visualizer" / "Smooth animations" jika PC lambat.
- [ ] Belum: tombol play hover di kartu poster tetap di pojok; Recap penuh; blur teks saat transisi.

## Sesi 14
- Permintaan: latar carousel 80% lebih blur (masih pecah), sapaan/tanggal/jam full English.
- [x] `hero::soft_cover`: sumber 32px -> 8px (`SOFT_PX`) + 8 salinan digeser 5% uv, alpha 1/2..1/9 (rata-rata = blur nyata, hilangkan blok/diamond). `fx::cover_tint` memakai URL 8px yang sama.
- [x] Sapaan: Good morning (5-11) / afternoon (12-16) / evening (17-21) / night; tanggal "Wednesday, November 25 · 2:30 PM" (`fx::DAYS/MONTHS` Inggris, jam 12 jam).
- Log build sesi 14 (GitHub Actions): SATU error saja, `hero.rs:252 i.raw_scroll_delta` tidak ada di egui 0.37 (sisa sesi 12). Baris dihapus; `smooth_scroll_delta` saja sudah cukup. Semua kode fitur sesi 13-14 lolos kompilasi (hanya warning).
- [ ] Belum dikompil ulang setelah fix. Cek `soft_cover` (`Rect::translate`, `Image::from_texture(..).uv().corner_radius().paint_at`).

## Sesi 15
- Permintaan: tab bar + mini player tidak ikut warna lagu, persis Mochy (bentuk, warna, transparan); tombol tetap; slider rata tanpa bulatan/gelombang; kontrol player besar memudar saat kursor diam.
- [x] `shell::chrome_glass`: warna tetap #131313 alpha 224 (Mochy 78% di atas blur; egui tak bisa blur isi halaman, jadi sedikit lebih pekat), hairline putih 5% 2px di dalam tepi, bayangan tipis 3 stroke luar. Tak lagi memakai blur cover (`frost` tak dipakai chrome).
- [x] Slider rata: `fx::flat_fill` (kiri bulat, ujung kanan lurus, tanpa knob) di seek Now Playing, seek mini player, volume NP dan volume mini. `fx::wave` dibiarkan `#[allow(dead_code)]`.
- [x] Auto-hide: `fx::calm(ctx)` (1 saat kursor/klik/tombol/scroll aktif; setelah 3 dtk diam turun ke 0 dalam 0,8 dtk, kembali 0,12 dtk). Dipakai di Now Playing: header (tutup/mini/volume/Sing/opsi), bintang+opsi lagu, badge FLAC, kapsul lirik/antrean. Tersisa: cover, judul/artis, seekbar+waktu, transport. Kursor disembunyikan saat 0.
- [ ] Belum dikompil setelah perubahan ini.

## Keputusan terbaru user
Output BALIK ke format patch + build.yml (TANPA zip). Patch lama user (`bitchord-all-changes.patch`) ternyata berisi fix yang user mau:
manifest DPI PerMonitorV2 (teks tajam), glyph di-resize Lanczos 1:1 piksel (`glyphs.rs`), toggle "Smooth animations" (`smooth_fps`),
`settle_after_window_change` (fix black screen saat Start menu/Alt-Tab), lens/capsule kaca di now-playing, `shell::chrome_glass`, ikon filled + icon.ico/png.
Itu sudah pernah dikompilasi user. `git apply --check` patch lama terhadap zip rust-2.0 = bersih, jadi zip == commit 7ed3e48 (kompatibel).

## Cara kerja sekarang
- Basis: zip BitChord (git commit base) + patch lama diterapkan + perubahan baru di atasnya -> `git diff --binary` = `bitchord-mochy.patch`.
- Terverifikasi: `git apply --check` ke base bersih, hasil identik dengan work tree.
- `build.yml` = punya user, hanya nama patch diganti `bitchord-mochy.patch`.

## Status
- [x] Semua fix lama dipertahankan (DPI, glyph tajam, smooth fps, settle black screen, lens/capsule, chrome_glass, ikon filled).
- [x] Tab bar lama (tested) dipakai; ditambah: ownership New/Downloaded/Transfer -> Library, tetap digambar di jendela sempit (min lebar 120).
- [x] Sidebar dilepas (`Panel::left("nav")` dihapus). `shell::sidebar` dibiarkan dead_code saat itu, LALU DIHAPUS di Sesi 58i.
- [x] Relokasi: `tabbar::library_chips` (Playlists, Favourite Songs, Songs, Albums, Artists, Downloaded, Uploads, New, Transfer) di atas halaman Library;
      kartu update + transfer (`tabbar::cards`) di atas tab bar; chevron back/forward pojok kiri atas (`shell::top_bar`); akun lewat Settings.
- [x] Tema Mochy: dark-only (`light_pages` false), BG hitam, teks putih/B0B0B0, aksen E0E0E0 (`theme::MOCHY`), font Inter default.
- [x] Player bar sekarang pakai `shell::chrome_glass` + shadow yang sama dengan tab bar (seragam, 78% gelap di atas blur cover; cover putih tak lagi bikin tombol hilang). Keduanya mengikuti lagu bersama.
- [x] Toggle "Collapse sidebar" dihapus; padding bawah halaman + tinggi tab bar.
- [ ] Bagian baru (chips, cards, top_bar, theme) BELUM dikompil (sandbox tanpa cargo). Bagian dari patch lama sudah terbukti compile.
- [ ] Hilang: reorder/hide playlist ala sidebar; mode terang tak berpengaruh.
- [ ] Belum: logo BBH Bartle.

## Nilai asli Mochy (dari source)
Tema (`ui/theme/Theme.kt`): dark-only (`ForceDarkTheme = true`), tanpa dynamic color.
- primary E0E0E0, onPrimary hitam, primaryContainer 333333, secondary B0B0B0, secondaryContainer 2C2C2C
- background = surface = hitam murni (000000), onBackground/onSurface putih, surfaceVariant 1A1A1A
- Font: Inter (thin..bold), weight global SemiBold, letterSpacing -0.05em (`Type.kt`). Font logo: BBH Bartle (`bbh_bartle`).
Tab bar (`AppNavigation.kt`, `NavPill.kt`, `FrostedGlass.kt`):
- Bar: tinggi 64dp, bentuk stadion (RoundedCornerShape 50%), margin horizontal 24dp + vertikal 8dp.
- Pill aktif: inset 8dp dari atas/bawah/ujung, gap antar pill 4dp, warna putih alpha 0.10 (`ChromeHighlightColor`); saat ditekan membesar 3dp dan alpha x1.7.
- Garis tepi: putih alpha 0.05, tebal 2px. Bayangan: radius 6.3dp, hitam alpha 0.12, spread 2dp.
- Ikon: 22dp (Home, Search), 24dp lainnya. Tidak aktif alpha 0.7, aktif = ikon filled, cross-fade 200ms. Tekan: skala 0.85 (`pressBounce`).
- Pill stretch: tepi depan spring (damping 0.82, stiffness 700), tepi belakang (0.82, 320). Angkat saat jari/mouse turun: spring (0.55, 420); turun: (0.7, 300). Fade pill 200ms. Settle setelah tap 450ms.
- Tab: Home, Search, Library, Settings (`Screens`). Double tap Search = langsung fokus ketik.

## Layout BitChord (zip, `src/ui/mod.rs` ~baris 2146-2230)
- `egui::Panel::left("nav")` lebar `shell::SIDEBAR_W`=280 (rail 76), isi `shell::sidebar(app, ui)` (`shell.rs` baris 165, ~300+ baris).
- Isi sidebar: logo+back/forward, Search, Home, New, grup Library (Artists, Albums, Songs=History, Downloaded), grup Playlists (All Playlists, Favourite Songs, daftar playlist drag-reorder + hide), kartu Transfer, baris akun.
- CentralPanel margin kiri 34; `player_bar` Area di bawah `section`, tinggi `bar_height()`. Titlebar kustom (`titlebar.rs`).
- `Page::{Home, New, Library(LibTab), Search(String), Downloads, Album, Playlist, Artist, AppleCollection, SeeAll, Settings, Transfer}`; `LibTab::{Playlists, Songs, Albums, Artists, History, Uploads}`.
- `theme.rs`: `glass(a)`, `panel(a)`, `shade(a)`, `text()`, `text_dim()`, `bg()`, `anim`, `anim_bool`, `semibold/regular`, `install_fonts`, `light()/set_mode` (BitChord punya light mode; Mochy dark-only), aksen default RED FA586A diganti abu Mochy.
- Ikon: `assets/icon/glyphs/*.png` (home, search, library, settings, explore, download, mic, album, music_note, star_filled, dll), `assets/icon/icon.ico`, `mark.png`.
- `assets/themes/presets.json` = sistem preset tema BitChord (SidebarStyle dll di `preset.rs`).

## Rencana desain
1. `src/ui/tabbar.rs`: bar stadion mengambang di bawah area konten (di atas player bar), pill dua-tepi spring (lead/trail), press scale 0.85, drag antar tab.
2. Hapus `Panel::left`; CentralPanel kiri margin normal; atur ulang `strip` player bar jadi lebar penuh.
3. Tab = Home, Search, Library, Settings. Library: sub-tab chip (Playlists, Songs, Albums, Artists, Downloads, Uploads) + New + daftar playlist + Favourite Songs. Settings: kartu Transfer + akun + Downloads. Back/forward pindah ke top bar.
4. Tema: force dark, bg 000000, panel 1A1A1A, aksen abu E0E0E0, font Inter (sudah ada di BUNDLED_FONTS).
5. Ikon/logo: pakai ikon Mochy hasil render dari XML vector (perlu konversi ke PNG) atau gambar ulang glyph filled.

## Catatan
- Tidak bisa `cargo build` di sini; kompilasi lewat GitHub Actions user. Rust tidak bisa dites, jadi patch ditulis hati-hati.
- Pertahankan LICENSE GPL-3.0, sebut BitChord dan Mochy.

## Sesi 16
- Home: ucapan + tanggal/jam pindah ke kanan (rata kanan). Di kiri ada logo; saat scroll logo naik dan berubah jadi tulisan "Home" yang tetap menempel di atas (`fx::pinned_head`, scrim gradasi di bawahnya).
- Playlist/Album: judul menempel di atas setelah scroll (`fx::note_title` dipanggil dari `collection()`).
- Search: kotak pencarian + chip Online/In Library dipindah ke `search_head()` di luar ScrollArea, jadi tetap di atas.
- Logo kiri-bawah tab rail diganti foto profil bulat (`fx::avatar`): foto pilihan > foto akun > logo. Klik → Settings.
- Settings → profil: tombol "Choose photo" (rfd, crop tengah 256px, disimpan `profile.png` di data_dir) dan "Use account photo".
- Belum dikompilasi; cek log build berikutnya.

### Perbaikan build Sesi 16
- `E0616`: `state.offset` private → pakai `state.clamped_offset().y` di `page()`.

## Sesi 17
- Ucapan + tanggal/jam kembali ke kiri (seperti sebelumnya). Saat scroll, tulisan "Home" muncul menempel di atas (tanpa logo).
- Logo kembali ke kiri-bawah tab rail, lebih kecil (30px, tadinya 38), klik → Home.
- Foto profil pindah ke kanan-atas setiap halaman (`fx::profile_button`, 36px), klik → Settings. Ganti foto tetap di Settings.

## Sesi 18
- Permintaan: saat maximize = fullscreen sungguhan tanpa tombol silang/minimize/maximize, tanpa panah kiri-kanan, UI mentok atas; Esc sebagai toggle; otomatis maximize saat dibuka. Jangan ubah yang lain.
- [x] `titlebar.rs`: `MAXIMIZED` (diisi tiap frame lewat `set_fullscreen`), `flush()`, `toggle_maximized()`. `shown()` false saat maximized -> tombol window, area drag, `right_gap` hilang sendiri. `top_margin` memakai `normal` saat flush.
- [x] `shell::top_bar`: chevron back/forward tidak digambar saat flush (Alt+Left/Right tetap). `mod.rs`: margin atas CentralPanel = 0 saat flush (tadinya ~37). `tabbar::show`: rail mulai dari EDGE (12) saat flush (tadinya 54).
- [x] Esc (`Cmd::Close`, `actions.rs`): urutan tetap fullscreen player -> video -> tutup Now Playing; kalau sudah tak ada yang ditutup dan tak ada kotak teks fokus -> toggle maximized/jendela biasa.
- [x] Startup: `fit_window_to_monitor` mengirim `Maximized(true)` sekali tiap buka app.
- [ ] Belum dikompil. Maximize = work area monitor (taskbar tetap tampak), sesuai sesi 7. Tombol "Close" hilang saat maximized: tutup lewat Alt+F4 / tray / Esc lalu silang.

### Perbaikan build Sesi 18
- Log build: SATU error, `E0599` di `actions.rs:419` (`ctx.wants_keyboard_input()` tidak ada di egui 0.37) -> diganti `ctx.egui_wants_keyboard_input()`. `seven.patch` dibuat ulang, `git apply --check` ke base bersih lolos. Belum dikompil ulang.

## Sesi 19
- Permintaan: (1) layar "kedip" saat tekan Win / Alt+Tab (ada video), (2) hapus scrollbar biar clean.
- [x] Scrollbar: semua `egui::ScrollArea::vertical()` (18 tempat, semua file `src/ui`) diberi `.scroll_bar_visibility(AlwaysHidden)`. Scroll roda mouse/touchpad tetap jalan. (`tabbar.rs` punya dobel panggilan, tidak masalah.)
- [ ] Kedip Win/Alt+Tab: BELUM ada perubahan kode. Video (25 fps): saat Start menu muncul dan saat ditutup, seluruh isi app hilang jadi biru gelap ~3 frame (0,12 dtk) lalu kembali; kecerahan frame turun 74 -> 46. Belum bisa dipastikan penyebabnya (app/GL vs panel laptop/kamera). Tes yang diminta ke user: tekan Win saat layar menampilkan app lain (browser/desktop), apakah kedip yang sama muncul. `settle_after_window_change` (sesi lama) sudah ada; tidak ada kode app yang meredupkan UI saat kehilangan fokus (dicek: `i.focused` hanya dipakai sync queue).
- [ ] Belum dikompil.

## Sesi 20 (optimasi, tanpa mengubah tampilan/tema)
- Permintaan: app lebih ringan/FPS lancar, jangan hilangkan/ubah fitur tema.
- Dicek: profil release sudah `opt-level 3`, `lto fat`, `codegen-units 1`; cache `cover_tint` sudah benar (hitung sekali per gambar); visualizer sudah dibatasi 33 ms dan hanya saat level > 0,01.
- [x] `hero.rs`: Home saat diam tidak lagi menggambar ulang 4x/detik (250 ms). Sekarang bangun tepat saat slide berikutnya / pergantian menit jam (maks 1 dtk); saat kursor di atas kartu tetap 250 ms (jam slide berhenti seperti sebelumnya). Tampilan identik.
- Tidak diubah (sengaja): `smooth_fps`, visualizer, soft_cover 9 tap (GPU murah; baking ke tekstur = risiko beda visual tanpa bisa dikompil/diukur).
- [ ] Belum diprofil di PC user; minta user sebutkan di mana terasa lag (scroll Home? Now Playing? saat lagu main?). Toggle Settings yang paling berat: Smooth animations, Visualizer, animated background/page blobs, blur.
- [ ] Belum dikompil.

## Sesi 21 (FINAL)
- Info user: tes browser tidak kedip -> kedip Win/Alt+Tab khusus app ini.
- [x] `titlebar.rs::frame::proc`: `WM_NCACTIVATE` diteruskan ke `DefSubclassProc` dengan lParam = -1 (Windows tidak menggambar ulang frame saat fokus berpindah; penyebab umum kilatan gelap di jendela frameless yang menggambar semuanya sendiri). Ini perbaikan standar tapi BELUM terbukti di PC user; jika masih kedip, langkah berikut: cek `DwmExtendFrameIntoClientArea` (cyBottomHeight 1) dan swap GL saat fokus.
- [x] Avatar profil (`fx::profile_button`) tidak digambar di halaman Search (`pages::page`), halaman lain tetap.
- [ ] Belum dikompil.

## Sesi 22
- Permintaan: kedip Win/Alt+Tab hanya terjadi saat maximized (setelah Esc tidak kedip) -> kembalikan fullscreen ke awal (dengan tombol window); latar Home jangan ikut warna carousel/cover, tetap hitam.
- [x] DIBATALKAN seluruh mode "flush" sesi 18: `titlebar::flush/toggle_maximized/MAXIMIZED` dihapus, `shown()` tidak lagi menyembunyikan tombol saat maximized, `top_margin` kembali, chevron `shell::top_bar` kembali, margin atas `CentralPanel` kembali (`+30`), rail `tabbar::TOP` kembali 54, Esc tidak lagi toggle maximize (hanya menutup Now Playing/video/fullscreen player), startup tidak lagi dipaksa maximized. Maximize kembali seperti sesi 7 (work area monitor, tombol silang/minimize/maximize ada).
- [x] Tetap dipertahankan: scrollbar hilang (sesi 19), Home hemat repaint (sesi 20), `WM_NCACTIVATE` lParam -1 (sesi 21), avatar tidak muncul di Search.
- [x] Home hitam: `shell::page_ground` = hitam (terang: bg tema) saat `Page::Home`; `shell::background` mengisi hitam di Home walau `page_blobs` aktif; wash warna cover di `hero::show` dihapus (`end` = ground). Halaman lain (playlist/album) tidak berubah.
- Dead code sekarang (hanya warning): `fx::cover_tint`, `fx::glide`.
- [ ] Penyebab kedip saat maximized belum diketahui pasti; kandidat: `WM_GETMINMAXINFO`/`WM_NCCALCSIZE` maximize ke `rcWork` (sesi 6-7). Jika user masih terganggu, uji dengan menonaktifkan override itu.
- [ ] Belum dikompil.

## Sesi 23
- User: tampilan "perfect", tapi app terasa berat. Tidak ada perubahan kode.
- Temuan (frame pacing di `mod.rs` ~2060): egui menggambar ulang seluruh UI tiap frame; diam = 0 frame, tapi saat lagu main app terus menggambar. Default: `smooth_fps` ON (Now Playing mengikuti refresh rate layar: 60/120/144 fps), `visualizer` ON (>= 30 fps di SEMUA halaman saat lagu main, ditambahkan sesi 13), bar equalizer baris yang sedang diputar 60 fps, `anim_bg`/`reactive_bg` ON. Tersembunyi (tray/minimize) sudah hemat (250 ms).
- Tanpa Settings diubah user, beban terbesar = Smooth animations + Visualizer. Mematikan keduanya tidak menghapus tema/tampilan lain.
- [ ] Belum diprofil di PC user; perlu info: yang berat CPU/RAM/lag scroll/lag Now Playing, dan angka Task Manager.

## Sesi 24
- User: abaikan permintaan "ringan lagi" (tampilan sudah perfect). Revisi:
- [x] Settings: bagian "Lyrics" muncul dua kali (`settings_lyrics` dipanggil di `settings_body` DAN di akhir `settings_player`). Panggilan kedua (di `settings_player`, `pages.rs`) dihapus; tinggal satu.
- [x] Settings > Import (`transfer::settings_section`): ditambah tombol "Transfer playlists from Spotify" di dasar kartu; klik -> `Action::Go(Page::Transfer)` (tab Library di sidebar, `tabbar.rs` memetakan Transfer ke Library). Tombol "Open" lama tetap ada.
- [x] Sapaan Home: `fx::DEFAULT_NAME` dari "Hasan" jadi "" (nama tersimpan user tetap dipakai). Belum login + tanpa nama -> judul hanya "Good night/morning/..." dan di baris tanggal muncul tautan "· Set your name in Settings" (klik -> Settings, kolom "Your name" ada di kartu profil). Login atau nama diisi -> "Good night, <nama>" seperti biasa. Semua teks English.
- [ ] Belum dikompil.

## Sesi 25
- Permintaan: (1) tombol Local di Library yang otomatis scan musik di device, (2) tombol window (minimize/restore/close) ikut memudar saat kursor diam di player besar, (3) opsi di Appearance: background Home mengikuti gradient cover (jika mati tetap hitam).
- [x] Local: chip "Local" di `tabbar::library_chips` (sekarang 10 chip) -> `Page::Local` (varian baru di `mod.rs`, dipetakan ke tab Library di `tabbar::lit_tab`, dirender `pages::local`). Buka pertama kali = otomatis scan di thread background (`downloads::scan_device`): Music + Downloads (folder pengguna) + folder unduhan app, rekursif maks 8 level, ekstensi mp3/flac/m4a/opus/ogg/wav/aac, abaikan file < 200 KB dan folder tersembunyi. Tag (judul/artis/album/durasi) dibaca: m4a via `mp4ameta`, lainnya via `symphonia` probe (`read_tags`); fallback nama file "Artis - Judul". Entry baru di index `downloads.json` ditandai `device: true` agar TIDAK muncul di halaman Downloaded (`list()` menyaringnya) dan tampil di Local (`local_songs()` = cache Arc, disusun per artis/judul). Tombol: Play, Shuffle, Scan device (scan ulang).
- [x] Bonus perbaikan: `downloads::sniff` salah mengenali MP3 ber-tag ID3v2 (pola `"ID3 "` dengan spasi) sehingga diputar sebagai Opus; sekarang `ID3` + byte versi.
- [x] Tombol window: `titlebar::window_buttons(ctx, fade)`; `mod.rs` memanggil dengan `fx::calm(&ctx)` saat `np_open` (3 detik diam -> memudar, gerak -> kembali; klik diabaikan saat fade <= 0.2).
- [x] Appearance: toggle "Home background follows the cover" (`app.home_tint`, tersimpan `home_tint`, default mati). Mati = Home hitam (seperti sekarang). Hidup = wash gradient warna cover carousel kembali (`hero::show`) + `shell::page_ground/background` mengikuti perilaku lama.
- [ ] Belum dikompil. Risiko kompilasi terbesar: API `symphonia` di `read_tags` (probed.metadata.get().current(), format.metadata().current(), codec_params.n_frames) dan pola slice di `sniff`. Kalau build gagal, kirim lognya.

## Sesi 26 (build gagal: repo upstream hilang)
- Screenshot Actions: `git.exe exit code 128` + `repository 'https://github.com/jackychan4891/BitChord-PC-Official/' not found` (3x). Penyebab: build.yml mengambil source dasar BitChord dari repo upstream itu (commit 7ed3e48) dan repo tersebut sekarang tidak ada / privat / dipindah. Bukan error kode. (Run sebelumnya, 25 Nov 09:04, masih bisa checkout.)
- [x] Solusi: source dasar disimpan di repo user sendiri (`sevenoct/Seven-Music`) sebagai satu file `base-src.zip` (7,3 MB; hanya `src/`, `assets/`, `Cargo.toml`, `Cargo.lock`, `build.rs`, `README.md`, `LICENSE`, `.gitattributes`, `.gitignore`; tanpa docs/site/server/macos/linux/installer/.github). Terverifikasi: unzip -> `git apply seven.patch` bersih, `src/ assets/ Cargo.* build.rs README.md` identik dengan work tree.
- [x] `build.yml` baru: checkout repo user ke `mine/` -> `Expand-Archive mine/base-src.zip` ke `src/` -> `git init` + `git apply --whitespace=nowarn ../mine/seven.patch` -> rust stable + rust-cache -> `cargo build --release --locked` -> `dist/Seven.exe` (dari `bitchord.exe`) + `WebView2Loader.dll` (dicari rekursif, prefer x64) -> artifact `Seven-windows`. `core.autocrlf false` tetap. YAML ditulis ulang dari log (build.yml lama tidak ada di sandbox).
- Yang harus user lakukan: upload `base-src.zip` ke root repo, ganti `.github/workflows/build.yml`, pastikan `seven.patch` versi terbaru ada di root, commit -> build jalan otomatis.
- [ ] Belum pernah dijalankan. Kompilasi kode terakhir (Sesi 24-25: Local scan/symphonia, tombol window fade, Home tint, dll.) juga belum diuji di CI.

## Sesi 27
- User konfirmasi repo `jackychan4891/BitChord-PC-Official` memang 404 (dihapus). Setup `base-src.zip` + `build.yml` baru = solusi; simpan cadangan zip.
- User tanya maksud ide "kartu naik saat hover" (daftar ide aesthetic). Dijelaskan: kartu shelf (sudah zoom cover 9% + shade + tombol play) dan kartu "Jump back in" (hanya glass terang + press scale) + tombol Play carousel. Belum ada perubahan kode; menunggu user memilih ide.

## Sesi 28 (ide aesthetic 1, 2, 3, 6, 7; ide 4 = glow cover Now Playing DITUNDA atas permintaan user)
- [x] (1) `hero.rs`: titik slide yang menyala jadi progress: dasar putih alpha 90-160, isi putih penuh dari kiri sepanjang `EVERY` (tertahan saat kursor di kartu). Konsekuensi: saat idle Home bangun tiap 120 ms (sebelumnya sampai 1 dtk) supaya isi bergerak halus; saat kursor di kartu tetap 250 ms.
- [x] (2) `pages::page`: gradient lembut ke warna ground di tepi bawah (36 px, selama masih ada konten di bawah) dan tepi atas (28 px, setelah di-scroll; hanya Library/Search/Settings/Downloads/Local/Transfer agar tidak membuat pita gelap di atas wash warna halaman album/playlist/artist/Home-tint).
- [x] (3) `hero.rs`: kartu "Jump back in" naik 2 px + garis tepi putih tipis saat hover (press-scale lama tetap); tombol Play carousel mengecil 4% saat ditekan. Kartu album/playlist shelf SENGAJA tidak diubah (sudah zoom/shade/play).
- [x] (6) `shell.rs` seek bar player: knob putih tumbuh di ujung garis saat kursor dekat/drag; gelembung waktu (m:ss, `fmt_time`) di atas knob selama drag. Mini player/Now Playing tidak diubah.
- [x] (7) `tabbar.rs`: sisi depan pil tab overshoot `min(0.12 * regangan, 0.10)` slot (maks ~5 px, tetap di dalam padding rail) lalu mengendap saat sisi belakang menyusul.
- [x] Verifikasi: `git apply --check` terhadap `base-src.zip` (bukan zip penuh) bersih; src/assets/Cargo/build.rs/README identik dengan work tree.
- [ ] Belum dikompil di CI.

## Sesi 29
- User minta ide lagi (kecil: animasi/detail aesthetic). Diberi daftar baru (A-H) + ide 4 (glow cover Now Playing) masih tertunda; belum ada perubahan kode. Menunggu user memilih.

## Sesi 30 (Now Playing minimalis + setting "Old maximize player")
- Permintaan (26 Nov 2026, dengan foto referensi): maximize player dibuat mirip foto, versi lama JANGAN dihapus -> setting baru di Appearance.
- [x] Setting `app.old_player` (`mod.rs`: field, load/save key `old_player`; `pages::settings_appearance`: toggle "Old maximize player", setelah "Home background follows the cover"). Default MATI = desain baru; hidup = desain lama persis (semua kode lama tetap, hanya digate `old`).
- [x] Desain baru (`nowplaying.rs`, `!old`): tanpa refleksi cover; judul + artis center di bawah cover (lebar dihitung dari galley, explicit badge ikut dihitung); waktu elapsed kiri & -remaining kanan di baris yang sama dengan seek bar (bar dipendekkan 46 px tiap sisi; `bx0`/`bw`); badge kualitas tetap di bawah bar; transport lebih rapat (`xs` = ±0.155 / ±0.30 × side, dulu ±0.206 / ±0.466); volume pindah ke bawah transport lewat fungsi baru `volume_bar` (garis tipis, speaker kiri = mute, speaker penuh kanan, wheel mengatur), TIDAK ikut memudar dan hanya tampil jika `show_volume`; `art_side`/`art` menyisakan 290 px (dulu 250) untuk baris volume.
- [x] Glass dihapus di mode baru: kapsul close/mini (ikon polos), kapsul + lensa Lyrics/Up next (ikon polos, aktif = warna aksen), disc tombol Sing (aktif = tanda berwarna aksen), pil volume atas kanan (tidak digambar). Kontrol tetap memudar saat kursor diam (kecuali volume).
- [x] `seven.patch` baru: `git apply --check` bersih terhadap `base-src.zip`. `build.yml` tidak berubah.
- [ ] Belum dikompil. Risiko: `volume_bar` (`ctx.clone()`, `track.expand2`), `let ... = if old {..} else {..}.map(..)` pada `xs`, parameter baru `old` di `art_side`/`sing_button`. Kalau build gagal, kirim lognya. Posisi vertikal (jarak badge/transport/volume) perlu dicek visual dan mungkin disetel.
- [x] (Sesi 30, tambahan) Tombol window (minimize/maximize/close) di luar Now Playing: langsung tersembunyi saat app dibuka, muncul (fade 0,18 dtk) hanya saat kursor dekat (area tombol + 48x32 px), hilang lagi saat menjauh. Fungsi baru `titlebar::proximity(ctx)`; `mod.rs` memakainya saat `!np_open`. Di Now Playing tetap memudar lewat `fx::calm` (kursor diam). Klik saat fade <= 0,2 tetap diabaikan. Patch diverifikasi `git apply --check`; belum dikompil.
- [x] Build CI (log 25 Nov 20:27): 2 error E0425 `bx0`/`bw` tidak ada di scope (`nowplaying.rs` ~1061) karena `hit` dipakai sebelum deklarasi `(bx0, bw)`. Diperbaiki: deklarasi dipindah tepat sebelum `let hit`. Hanya 2 error itu; sisanya warning (`Id::new` deprecated, sudah umum di kode). Belum dikompil ulang.
- [x] Revisi desain baru (Sesi 30): (1) garis volume tidak lagi selebar seek bar: baris volume 56% lebar cover, di tengah; (2) hanya satu ikon speaker (kiri garis, mute); ikon kanan dihapus; (3) tiga tombol di sebelah judul (Best Part, bintang, menu ⋯) dipindah ke bawah volume, tengah (offset -66/-22/+22 dari tengah cover; `ctl(old_dx, new_dx)` di `cover_column`), judul/artis kini memakai lebar penuh; posisi garis transport dihitung awal (`ty_new`, `btn_y`); ruang cadangan vertikal desain baru 330 px (`art_side` dan `cover_column`). Mode lama tidak berubah. Patch lolos `git apply --check`; belum dikompil.
- [x] Logo Seven di pojok kiri bawah (`tabbar::logo`): klik sekarang membuka Settings (`Action::Go(Page::Settings)`), dulu Home. Logo sidebar lama di `shell.rs` (tidak dipakai di layout tab bar) tidak diubah. Patch lolos `git apply --check`; belum dikompil.
- [x] Revisi 2 desain baru (Sesi 30): (1) garis volume kini TEPAT di tengah cover (lebar 50% sisi cover, `art.center().x ± w*0.25`), speaker menggantung di kirinya (rect volume = track + 38 px kiri + 4 px kanan); (2) tiga tombol di bawah volume dipusatkan: offset -44 / 0 / +44 (sebelumnya -66/-22/+22 sehingga bergeser kiri); (3) tombol Best Part sebelumnya digambar SEBELUM `set_opacity(base*calm)` sehingga tidak ikut memudar dan muncul via animasi 0,28 dtk; sekarang blok `calm` dipindah ke atas Best Part (ikut memudar/kembali bersama bintang dan menu) dan animasi munculnya 0,12 dtk. Berlaku juga untuk mode lama. Patch lolos `git apply --check`; belum dikompil.
- [x] Revisi 3 desain baru (Sesi 30): seek bar dan garis volume kini sama tebal (4,5 px, 6,5 px saat hover/drag) dan sama-sama rounded: bagian terisi digambar `rect_filled` radius = tebal/2 (bukan `fx::flat_fill` yang ujungnya lurus). Mode lama tetap memakai tebal proporsional + `flat_fill`. Patch lolos `git apply --check`; belum dikompil.
- [x] Revisi 4 desain baru (Sesi 30): ikon transport diperbesar (pause/play 0,075 -> 0,088 sisi cover; shuffle & repeat 0,038 -> 0,046; prev/next tetap 0,055). Jarak vertikal dari bawah judul ke bawah dilonggarkan: seek bar +8 px (info_y+54), transport +10 px di bawah bar (sy+40), volume +8 px (ty+0,5*play+30), tiga tombol +19 px di bawah volume (+86), ruang cadangan vertikal 360 px. Mode lama tidak berubah. Patch lolos `git apply --check`; belum dikompil.
- [x] Revisi 5 desain baru (Sesi 30): prev/next kini seukuran play/pause (0,088 sisi cover). Jarak horizontal sedikit dilebarkan agar tidak bertabrakan: prev/next ±0,17, shuffle/repeat ±0,34 (sebelumnya ±0,155 / ±0,30). Mode lama tidak berubah. Patch lolos `git apply --check`; belum dikompil.
- [x] Revisi 6 desain baru (Sesi 30): (1) jarak vertikal dilonggarkan lagi mulai dari judul: judul->artis 21 -> 26 px, artis->seek bar 46 -> 64, bar->transport +48, transport->volume +38, volume->tiga tombol +98 (clamp bawah `col.bottom() - 125`; ruang cadangan tetap 360 karena ruang di bawah tiga tombol masih luas); (2) volume + speaker digeser 8 px ke kanan (sekarang sengaja tidak lagi tepat di tengah); (3) shuffle/repeat 0,046 -> 0,062 sisi cover (masih lebih kecil dari play/prev/next 0,088) dan lebih redup saat mati (alpha putih dasar 0,55 -> 0,42; hover tetap putih penuh, aktif = warna aksen). Mode lama tidak berubah. Patch lolos `git apply --check`; belum dikompil.

## Sesi 31
- Permintaan: (1) opsi Appearance baru untuk background Now Playing yang tadinya flat -> gradient banyak warna seperti foto; (2) grup cover+judul+seek+transport+volume+3 tombol (jarak antar elemen sudah pas, JANGAN diubah) digeser sedikit ke bawah karena ruang bawah terlihat kosong saat kontrol memudar.
- [x] Setting `app.np_gradient` ("Gradient player background", Appearance, sebelum "Old maximize player"; key `np_gradient`; default mati). Hanya mengganti cabang background yang FLAT di `nowplaying::overlay` (preset Solid, fallback tanpa art, atau blur dimatikan); shader/cover-fullbleed/video tidak disentuh. Warna: `gradient_grid` mengambil 9 titik (grid 3x3, kotak 12x12 piksel) dari `app.background_art.rgba` (medan cover 64x64 yang sudah di-blur), saturasi x1,3, kecerahan x0,82; tanpa cover dipakai aksen yang digelapkan. `paint_grid` menggambar mesh 3x3 (8 segitiga); fullscreen tetap alpha 0,55 seperti fill flat. Scrim gelap bawaan tetap di atasnya. Ganti lagu = warna berubah langsung (belum ada crossfade).
- [x] Grup digeser turun hanya di desain baru (`!old_player`): posisi vertikal cover `slack*0,42` -> `slack*0,62 + 14 px` (`cover_column`); jarak internal tidak berubah. Ruang bawah tiga tombol tetap >= ~46 px sehingga tidak ada kemungkinan terpotong.
- [x] Patch lolos `git apply --check`; belum dikompil. Risiko: `egui::Mesh::colored_vertex/add_triangle` (sudah dipakai `shell::gradient`), `art::SIZE` (pub), indeks slice di `gradient_grid`.

## Sesi 32
- Penjelasan: "Power saver / Disable background blur" (`app.disable_blur`) mematikan shader blur GPU di halaman dan Now Playing -> warna ambient statis (hemat GPU/baterai). Opsi gradient Sesi 31 hanya berlaku di cabang background flat itu (belum menggantikan shader).
- Permintaan: titik tiga + menu lagu (Like, Add to playlist, Download, Play next, Add to queue, View queue, Start radio, Share) untuk (1) hasil lagu di dropdown search, (2) kartu "Jump back in"; klik kanan juga membuka menu yang sama.
- [x] `shell::suggestions`: baris yang `Target::Song(track)` mendapat `widgets::more_button` (selalu tampil, kanan baris) + `menu_popup(Popup::menu / context_menu)` memakai `widgets::song_menu`. Lebar teks dikurangi 40 px agar tidak tertimpa. Agar daftar tidak hilang saat kotak search kehilangan fokus: tekan titik tiga / klik kanan menyalakan `app.forget_held` (mekanisme tombol hapus riwayat) dan selama popup terbuka flag `suggest-menu-open` (ctx data) menahan daftar tetap tampil. Tekan baris kini hanya reaksi tombol kiri (`primary_down`) agar klik kanan tidak membuka lagu.
- [x] `hero::jump_back_in`: titik tiga di kanan kartu + klik kanan kartu, menu `song_menu`; teks dipersempit (tw -46) dan titik "sedang diputar" digeser ke kiri titik tiga.
- [ ] Belum dikompil. Risiko: `Popup::default_response_id`, `resp.secondary_clicked()`, `pointer.secondary_down()`, dan perilaku fokus search saat popup terbuka (perlu dites visual).

## Sesi 33
- Permintaan: (1) gesture dua jari touchpad (kanan = back, kiri = forward) dengan indikator minimalis hitam-glass (BUKAN biru seperti Chrome; dari video: bulatan muncul di tepi lalu berisi panah); (2) avatar saat belum login: ikon profil default minimalis, bukan logo; (3) logo kiri bawah -> About Seven (bukan Settings atas); (4) kredit About Seven diperpanjang (website sevenboy.my.id TIDAK bisa dibuka dari sandbox -> kredit disusun dari README, Cargo.toml dan kode).
- [x] `App::swipe_navigation` (mod.rs, dipanggil setelah `titlebar::resize_edges`): membaca sisa `smooth_scroll_delta.x` SETELAH halaman digambar (carousel yang scroll horizontal menyerap geserannya sendiri); hanya jika |dx| > 1,5*|dy|; akumulasi 150 pt (reset jika diam 0,3 dtk); jika arah searah (kanan = back, bisa dibalik) dan riwayat ada -> `nav_back`/`nav_forward`; setelah lompat harus hening 0,7 dtk (inertia touchpad diabaikan). Mati saat Now Playing terbuka atau room Jam terbuka. Indikator: bulatan hitam (alpha 215) + cincin putih tipis + chevron putih, menggelincir masuk dari tepi kiri (back) / kanan (forward) mengikuti progres, memudar 0,3 dtk setelah lompat; layer `Order::Tooltip`.
- [x] Setting: "Swipe to go back and forward" (`swipe_nav`, default HIDUP) dan "Reverse the swipe direction" (`swipe_invert`) di Settings › Window.
- [x] `fx::avatar`: tanpa foto/akun -> disc gelap + kepala (lingkaran) + bahu (setengah elips) putih alpha 170.
- [x] `tabbar::logo`: klik -> `app.about_jump = now + 0.8`, bersihkan pencarian settings, tutup room Jam, `Go(Settings)`; `settings_credits(app, ui)` memanggil `ui.scroll_to_cursor(TOP)` selama `about_jump` belum lewat (ditahan 0,8 dtk agar transisi halaman tidak membatalkannya).
- [x] About Seven diperpanjang: bio + 3 pill link (sevenboy.my.id, Instagram, GitHub sevenoct), lalu grup STANDING ON GOOD SHOULDERS (BitChord PC, Mochy Music, ytm-rs, Kawarp & Better Lyrics), BUILT WITH (Rust, egui/eframe, rodio & Symphonia, wgpu, tao & wry, Tokio & reqwest, souvlaki/tray-icon/discord-rich-presence), TYPE & ICONS (Inter, Lucide), MUSIC, LYRICS & SERVICES (YouTube Music, LRCLIB/Genius/Musixmatch, Apple Music, Spotify, Last.fm, SponsorBlock, Discord), THANK YOU, GPL-3.0 dan disclaimer merek dagang. Helper baru `credit()` (nama bisa diklik) dan `credit_heading()`. Teks bisa disesuaikan dengan isi website user.
- [ ] Belum dikompil. Risiko: `Ui::scroll_to_cursor`, `ctx.layer_painter`, `ctx.content_rect()` di mod.rs, arah tanda `smooth_scroll_delta.x` di Windows (jika terbalik, nyalakan "Reverse the swipe direction"), URL repo Better Lyrics hanya perkiraan.

## Sesi 34 (ide no. 1, 5, 6, 9)
- Penjelasan ke user: "Smooth animations" (`smooth_fps`) hanya mengatur frame pacing: Now Playing saat lagu jalan = tiap frame (refresh rate) vs ~30 fps; background halaman bergerak = ~60 vs ~15 fps. Idle tidak menggambar apa pun.
- [x] No.1 Swipe ganti lagu di Now Playing: `swipe_navigation` kini punya mode `skip` (saat `np_open`): kanan = `prev()`, kiri = `next()`; indikator bulatan sama. Setting "Swipe to change song in the player" (`swipe_skip`, default HIDUP, Settings › Window); "Reverse the swipe direction" ikut membalik keduanya.
- [x] No.5 Marquee: `widgets::text_marquee` (judul yang terpotong bergeser bolak-balik 40 px/dtk setelah 0,5 dtk saat hover; jeda 50 px di tiap ujung; tidak untuk teks RTL). Dipakai di judul baris lagu (`song_row`), judul kartu "Jump back in", dan judul Now Playing. Setting "Scroll long titles on hover" (`marquee`, default HIDUP, Appearance); widget membaca flag lewat ctx data `marquee-on` yang di-set tiap frame di `ui()`.
- [x] No.6 Sleep timer di menu titik tiga Now Playing (`options_menu`, baris "Sleep timer · N min left", sebelum Share): 15/30/45 menit, 1 jam, "End of this song", dan "Turn off" saat aktif. Logika `App::sleep_tick` (dipanggil di awal `run_logic`): hitung mundur atau ikuti sisa durasi lagu; 8 detik terakhir volume diturunkan linear dari volume awal; habis -> pause (`toggle`), volume dikembalikan, toast "Sleep timer: music stopped". "End of this song" berhenti juga jika lagu berganti (id berbeda). Field: `sleep_end`, `sleep_song`, `sleep_vol`, `sleep_pick`. Tidak disimpan antar sesi.
- [x] No.9 Pin ke rail kiri: `app.pins: Vec<Card>` (disimpan JSON, key `pins`). Menu kartu (`widgets::card_menu_contents`, klik kanan / titik tiga kartu album, playlist, artis) mendapat "Pin to sidebar" / "Unpin from sidebar" (status dari ctx data `pinned-keys`); `Action::TogglePin(Card)` di `actions.rs`; rail (`tabbar::bar`) menggambar pin setelah Favourite Songs (artis bulat, album/playlist rounded 11), klik membuka `Action::Open`, klik kanan = Unpin; playlist yang di-pin tidak muncul dobel di daftar playlist. Rail kini tampil juga saat belum login jika ada pin (baris Favourite Songs hanya saat login). `tabbar::pin_key` memetakan Album/Playlist/Artist.
- [x] Patch lolos `git apply --check`; belum dikompil. Risiko: `IdTypeMap::get_temp_mut_or_insert_with`/`remove`, `ui.rect_contains_pointer`, penutupan `if app.logged_in { ... }` di `tabbar::bar`, `Page::Album`/`Page::Artist` untuk penanda terpilih, `pub(super)` di `sleep_*`.

## Sesi 35 (gesture ganti lagu + slide, sensitivitas, Settings ke atas, marquee artis, pin lagu, tombol F)
- Catatan: "Now Playing" = "maximize player" (overlay `np_open`), sama. Sandbox TIDAK punya `base-src.zip`, jadi semua edit dibuat langsung di dalam hunk `seven.patch` (hanya menambah baris `+`; pre-image tiap hunk identik dengan patch sesi 34, sudah dicek). `git apply --check` ke base TIDAK bisa dijalankan di sini. Belum dikompil.
- [x] (DIHAPUS di Sesi 37, jangan dikembalikan kecuali diminta) Slide ganti lagu (`fx.rs`: `slide_begin/slide_due/slide_x/slide_hint` + `FaceShift`). Swipe kiri = next: wajah lagu lama keluar ke kiri (0,16 dtk), skip dilakukan, wajah baru masuk dari kanan (0,34 dtk); swipe kanan = prev kebalikannya. Tombol prev/next dan lagu ganti sendiri: skip langsung, hanya animasi MASUK (arah dari `slide_hint`, default dari kanan).
  - Now Playing: `nowplaying::cover_column` menggeser `art` (semua turunan ikut: judul, artis, seek, transport) sebesar `slide_x * col.width()`, di-clip ke kolom, clip dikembalikan di akhir fungsi.
  - Player bar: `shell::player_bar` mencatat `bar-rect`; sebelum blok "Sleeve" dipasang `FaceShift` (drop di akhir fungsi) yang menggeser shape yang digambar bar (sleeve+judul+artis) di area kiri kapsul memakai `PaintList::mutate_shape` + `Shape::transform`.
- [x] Swipe juga bekerja di player bar (pointer di atas kapsul): `App::swipe_navigation` (`skip = np_open || over_bar`), setting "Swipe to change song in the player" berlaku untuk keduanya.
- [x] Sensitivitas: back/forward 150 -> 520 pt, ganti lagu 380 -> 420 pt, rasio horizontal/vertikal 1,5 -> 2,0, diam setelah lompat 0,7 -> 0,8 dtk. Carousel: ambang touchpad 40 -> 160 pt, rasio 1,2 -> 2,0, jeda 0,45 -> 0,6 dtk; roda mouse jeda 0,3 -> 0,45 dtk.
- [x] Tab Settings di rail: tiap diketuk, halaman Settings kembali ke paling atas (`settings-to-top` di ctx data -> `pages::page` `vertical_scroll_offset(0.0)`).
- [x] Marquee artis: kartu "Jump back in" (baris artis) dan baris artis di Now Playing (saat hover dan teks terlalu panjang; selama bergulir tautan artis tidak bisa diklik).
- [x] Pin lagu ke rail: `App::pin_songs: Vec<Track>` (key `pin_songs`), `Action::TogglePinSong`, `widgets::pin_song_row` (Pin/Unpin to sidebar). Ada di: menu titik tiga Now Playing, menu "Jump back in", menu lagu di dropdown search. Rail menggambar sampul lagu (klik = putar, klik kanan = Unpin, garis putih bila sedang diputar).
- [x] Tombol F dari luar player: `App::open_player_key` (dipanggil setelah `swipe_navigation`): F polos tanpa modifier, tidak saat mengetik, ada lagu -> `np_open = true`. Di dalam player F tetap pakai handler lama.
- [ ] Belum bisa (kode base tak terlihat di patch): marquee artis di baris lagu (`track_row`) dan judul/artis player bar; "Pin to sidebar" di menu baris lagu (`widgets::song_menu` ada di base). Butuh `base-src.zip` atau tempel fungsinya.
- [ ] Risiko kompilasi: `egui::layers::ShapeIdx`, `PaintList::mutate_shape`, `Shape::transform`, `egui::emath::TSTransform`, `ctx.graphics_mut`, `Modifiers::any`, `ctx.egui_wants_keyboard_input`. Kalau build gagal kirim lognya.
- [ ] Jika F ternyata sudah dipakai handler base di luar player (mis. toggle fullscreen), cek bentrokan.

## Sesi 36 (latar carousel = gradient player, notice offline)
- Permintaan: (1) latar carousel Home jangan lagi cover blur; ganti PERSIS seperti "gradient player background" (Sesi 31), dan jadikan opsi di Appearance: default = gradient baru, nyala = latar lama (cover blur). (2) Kalau user masuk app / sedang di app lalu wifi/internet mati: muncul pemberitahuan offline + tombol saran ke Downloaded music dan Local music. (3) Semua teks full English.
- Catatan: sandbox tidak punya base source / internet; `git apply --check` ke base tidak bisa dijalankan. Edit dibuat langsung di `seven.patch`; header hunk dihitung ulang dengan skrip (uji: skrip pada patch Sesi 35 = tanpa perubahan; hasil akhir lolos cek konsistensi 38 file, 0 hunk salah). Belum dikompil.
- [x] Setting `app.hero_blur` ("Blurred carousel background", Appearance, tepat setelah "Gradient player background"; key `hero_blur`; default MATI). Mati = carousel pakai gradient, nyala = `soft_cover` lama.
- [x] `hero.rs`: `layer(..., blur: bool)`; cabang baru `gradient_cover`. `cover_grid(ctx, url)` mengambil 9 warna (grid 3x3, kotak ~1/4 gambar) dari cover 8 px (`SOFT_PX`, URL yang sama dengan `cover_tint`, jadi bytes sudah di-cache) dengan grading sama persis `nowplaying::gradient_grid` (saturasi x1,3, kecerahan x0,82). `grid_texture` membuat tekstur 56x20 yang tiap pikselnya dihitung dengan cara mesh `paint_grid` (2 segitiga per kotak, diagonal sama), dilukis dgn filter LINEAR lewat `Image::from_texture(..).corner_radius(RADIUS)`, jadi sudut kartu tetap membulat. Fade-in 0,4 dtk setelah warna siap; dasar abu gelap saat belum siap. Scrim `shade` + `fade` ke latar halaman di `layer` tidak diubah.
- [x] `src/ui/offline.rs` (file baru) + `mod offline;`: thread `net-watch` memeriksa koneksi (TCP 443 ke 1.1.1.1, 8.8.8.8, 9.9.9.9, lalu music.youtube.com; timeout 1,2 dtk) tiap 5 dtk saat online, tiap 1 dtk saat gagal; offline setelah 2 gagal beruntun, online lagi setelah 1 sukses; `request_repaint` saat status berubah. Thread dimulai pada frame pertama (`app.net: Option<offline::Net>`), jadi offline saat app dibuka juga terdeteksi. Notice: kapsul hitam-glass di atas tengah jendela, titik oranye + "You're offline", "No internet connection. You can still play your downloads and the music on this device.", tombol "Downloaded music" (`Page::Downloads`) dan "Local music" (`Page::Local`), tombol X. Klik tombol: menutup Now Playing bila terbuka (`Action::OpenNowPlaying(false)`), lalu `Action::Go(page)`, notice ditutup untuk gangguan ini. Notice disembunyikan di halaman Downloads/Local. Saat koneksi kembali: toast "Back online" dan notice reset (muncul lagi kalau offline lagi). Dipanggil `offline::show(self, &ctx, now)` tepat sebelum `shell::toast`.
- [ ] Belum dikompil. Risiko: `egui::ColorImage::filled` + `.pixels`, `Image::from_texture(&TextureHandle)`, `Painter::galley/layout`, `Ui::multiply_opacity` di dalam `Area`, `App::toast` terlihat dari `offline.rs`, `Action::OpenNowPlaying(false)` benar-benar menutup (belum terlihat di patch). Kalau build gagal kirim lognya.
- [ ] Belum ada: tombol "Retry" / refresh otomatis halaman Home saat kembali online; deteksi "internet ada tapi YouTube Music diblok ISP" (saat ini cukup salah satu alamat bisa dihubungi = online).

## Sesi 37 (hapus animasi pindah lagu, perbaikan swipe prev)
- Permintaan: (1) animasi pindah lagu (slide) dihapus, kembali seperti dulu tanpa transisi; (2) kenapa gesture di player hanya "next" yang selalu jalan, "prev" kadang jalan kadang tidak.
- [x] Slide dihapus total: seluruh seksi "song slide" di `fx.rs` (`Slide`, `slide_hint/begin/due/x`, `FaceShift`, `SLIDE_OUT/IN`), pergeseran sampul + clip di `nowplaying::cover_column`, `FaceShift` di `shell::player_bar`, dan pemanggilan `slide_hint` di tombol prev/next (Now Playing + player bar). Swipe di player/bar kini langsung memanggil `next()` / `prev()`. Bulatan indikator swipe (bead) TETAP ada (itu indikator gesture, bukan animasi lagu).
- Penyebab prev tidak konsisten (dugaan kuat, kode `App::prev` ada di base dan tidak terlihat di patch): `prev()` standar player = jika lagu sudah diputar > beberapa detik, "prev" hanya mengulang lagu dari awal, bukan ke lagu sebelumnya. Swipe kanan = prev jadi kadang cuma restart (terlihat seperti tidak bekerja); animasi slide lama memperburuk karena wajah lagu keluar lalu balik lagi setelah 0,8 dtk. "Next" tidak punya perilaku ini.
- [x] Perbaikan: di `swipe_navigation` (mode skip) swipe kanan mencatat id lagu lalu `prev()`; 0,3 dtk kemudian, jika lagu yang sama masih jalan dan posisinya < 1,5 dtk (artinya tadi cuma restart) -> `prev()` sekali lagi, sehingga swipe selalu ke lagu sebelumnya. Data sementara di ctx key `swipe-prev-retry` (waktu, id). Tombol prev biasa TIDAK diubah (tetap restart-dulu seperti player pada umumnya).
- [ ] Belum dikompil. Risiko: `IdTypeMap::remove::<(f64, String)>`, `audio.status.position_smooth()` (sudah dipakai `sleep_tick`). Jika swipe kanan masih kadang gagal setelah ini, kirim isi `fn prev` dari base (`src/ui/playback.rs`?) supaya bisa dicek persisnya (mis. batas detik, perilaku di awal antrean/shuffle).

## Sesi 38 (F menutup player)
- Permintaan: di player maximize, tekan F lagi = kembali ke halaman sebelumnya/home, sama seperti Esc.
- [x] `App::player_f_key` (mod.rs, dipanggil paling awal di `run_logic`, sesudah `sleep_tick`): saat `np_open` (bukan jam, bukan mengetik), F polos tanpa modifier dan bukan repeat -> `consume_key` (supaya handler F lama di player tidak ikut jalan) lalu `Action::OpenNowPlaying(false)`. F di luar player tetap membuka player (`open_player_key`, tidak diubah).
- Catatan: ini hanya menutup Now Playing. Urutan Esc (`Cmd::Close` di base: fullscreen player -> video -> tutup) TIDAK ditiru karena kodenya tak terlihat di patch; jika F sebelumnya dipakai base untuk toggle fullscreen player, fungsi itu hilang (tombolnya masih ada). Jika ingin F = persis Esc, kirim `Cmd::Close` + tempat dispatch-nya dari base (`actions.rs`).
- [ ] Belum dikompil. Risiko: `Action::OpenNowPlaying(false)` benar-benar menutup, `egui::Event::Key{..}` pola, `Modifiers::is_none`.

## Sesi 39 (sisa nama "BitChord" -> Seven)
- Permintaan (user bilang "last final"): ganti semua sisa tulisan BitChord jadi Seven: (1) card lyric share: logo sudah milik user tapi teks nama masih "BitChord"; (2) folder download default masih `Downloads/BitChord` -> "Seven Music"; (3) tray (saat jendela di-close ke tray) namanya masih "YT Music" -> Seven.
- [x] (3) `tray.rs`: tooltip Windows `with_tooltip("YT Music")` -> `with_tooltip("Seven")` (hunk tray.rs). Item menu tray (jika ada teks "YT Music"/"BitChord" di sana) belum terlihat di patch.
- [ ] (1) dan (2) BELUM: kode base-nya tidak terlihat di patch (teks nama di renderer card lyric = file base lain, mungkin `src/lyrics_card.rs`/`lyrics_share.rs`; folder default = `downloads::folder()` di base `src/downloads.rs`). Sandbox tidak punya `base-src.zip`. Butuh output `grep -rn -i "bitchord" src/` (tanpa baris github.com) dari base-src, lalu tiap kemunculan yang tampil ke user diganti. Catatan lama (Sesi 7): SENGAJA tidak diubah: nama biner `bitchord.exe` (build.yml), app id eframe `"BitChord"` (lokasi simpanan setting; mengubahnya = semua setting + login hilang), User-Agent. Folder download: mengganti default hanya berlaku untuk pengguna baru; unduhan lama di `Downloads/BitChord` tidak otomatis pindah (perlu cek apakah index `downloads.json` menyimpan path absolut).

## Sesi 40 (default untuk pengguna baru)
- Permintaan: default instalasi baru: swipe back/forward MATI; Blobs on pages MATI; Home background follows cover MATI; Scroll long titles HIDUP; Gradient player background HIDUP; Blurred carousel MATI; Old maximize player MATI; Colour icons to the song HIDUP; Power saver HIDUP; font Inter.
- Cara kerja: pengguna lama tidak terpengaruh (semua key ditulis saat keluar, jadi nilai tersimpan menang atas default).
- [x] `swipe_nav` -> `is_some_and` (mati); `np_gradient` -> `is_none_or` (hidup); `disable_blur` (Power saver) -> `is_none_or` (hidup). Sudah sesuai tanpa diubah: `page_blobs` mati, `home_tint` mati, `hero_blur` mati, `old_player` mati, `marquee` hidup.
- [x] `icon_tint` (init-nya ada di base, tak terlihat): field baru `App::fresh` (= `get("anim_bg").is_none()`, yaitu belum pernah ada yang tersimpan); di awal `run_logic` jika `fresh` -> `icon_tint = true`, lalu `fresh = false`.
- [ ] Font Inter default BELUM: kode pemilihan font (`theme::font_choice`, `install_fonts`, nilai di `font_picker`, tempat key `"font"` dibaca di startup) ada di base dan tidak terlihat. Catatan lama (Sesi 7 baris "font Inter default" + Inter ada di `BUNDLED_FONTS`) tidak terbukti ada di patch. Butuh: `grep -n -i "font" src/theme.rs` dan baris `"font"` di `src/ui/mod.rs` dari base-src.
- [ ] Belum dikompil. Risiko kecil: `icon_tint` bertipe bool.


## Sesi 41 (rename ke Seven)
- Permintaan: hilangkan semua teks BitChord dan YouTube Music yang kelihatan user; ganti jadi Seven.
- [x] Card share lirik: brand "Seven", nama file "Seven lyrics.png".
- [x] Folder download default: `Music\Seven Music` (folder lama `Music\BitChord` tidak dipindah otomatis).
- [x] Tray: menu "Show Seven"; kontrol media Windows (`media.rs`) display_name "Seven", dbus_name "seven".
- [x] Semua string UI/toast/dialog "YouTube Music" -> "Seven" (komentar kode tidak diubah); judul window, app_id, nama preset "Spicy for Seven".
- [x] Sengaja TIDAK diubah: kredit GPL (BitChord PC, ytm-rs, YouTube Music di Settings), User-Agent/URL update, relay jam `api.bitchord...`, skema `bitchord://`, folder data `ytm-rs` (login tersimpan), nama crate `bitchord`.
- [ ] Belum dibuild; patch diverifikasi `git apply` bersih ke base-src.zip.

## Sesi 42
- Permintaan: notifikasi offline mode dibesarkan, tombol terlalu mepet dengan teks.
- [x] `offline.rs`: kartu 440x120 -> 520x184, judul 20pt, teks 14.5pt, tombol 42px tinggi dgn jarak 22px ke bawah; sebelumnya teks 2 baris bertabrakan dgn tombol.
- [ ] Belum dibuild.

## Sesi 43
- Permintaan: titik kuning notif offline -> merah; saat internet kembali muncul notif baru hijau "You're back online".
- [x] `offline.rs`: titik merah (255,69,58); `back_online_card` = kartu hitam-glass 420x88, lingkaran hijau + centang, "You're back online" / "Your connection is working again.", tampil 4 detik lalu fade; toast "Back online" lama dihapus. Hilang jika offline lagi.
- [ ] Belum dibuild (API baru yg dipakai: `Area::interactable(false)`, `ctx.request_repaint_after`).

## Sesi 44 (light mode)
- Permintaan: mode light harus bekerja.
- [x] `mod.rs::light_pages` = preset default && `appearance.is_light` (Settings > Appearance > Mode: System/Light/Dark berfungsi lagi). Now playing tetap dark (sudah begitu).
- [x] Rail tab + player pill tetap kaca gelap dgn ikon putih (Mochy look): `set_mode(false)` dibungkus di sekeliling `tabbar::show` dan 2 pemanggilan `player_bar`, lalu dikembalikan.
- [x] `shell::page_ground` selalu `theme::bg()` saat light (sebelumnya bisa berakhir hitam dgn page_blobs).
- [x] Kartu Stats & About (pages.rs): fill putih + garis hitam tipis saat light; logo About pakai `theme::text()`; garis pemisah ikut.
- [x] Avatar kosong (fx.rs): cakram/siluet hitam transparan saat light.
- [ ] Belum dibuild/dilihat; kemungkinan masih ada elemen putih-di-atas-putih kecil di halaman tertentu -> kirim screenshot.

## Sesi 45 (merapikan sisa BitChord + offline pintar + rilis)
- [x] Updater dimatikan: `updatable()` selalu false (tidak ada cek ke rilis BitChord), kartu "What's new" dimatikan. Kode updater tetap ada.
- [x] `downloads::init`: folder default lama `Music\BitChord` dipindah (file tidak ditimpa) ke `Music\Seven Music`, path di `downloads.json` ikut diperbarui; berlaku juga jika setting menyimpan path lama.
- [x] Discord: `FALLBACK_ART` dihapus; tanpa artwork lagu tidak ada large image (Discord memakai ikon aplikasi dari Developer Portal).
- [x] Kalimat dirapikan ("The service ...", "Sign in first", "No copy of X was found", dll).
- [x] Offline pintar (`offline.rs::switch_to_downloads`): saat koneksi putus dan lagu streaming sedang diputar, antrean pindah ke lagu download (Action::Play). Notif: teks "Playing your downloaded songs instead..." dan tombol "Play downloads" (jika ada download).
- [x] `build.rs`: InternalName, OriginalFilename (Seven.exe), CompanyName, LegalCopyright. Versi masih 2.1.0 (ubah Cargo.toml + Cargo.lock sekaligus karena `--locked`).
- [x] `build.yml`: permissions contents:write; push tag `v*` -> zip + `Seven.exe` jadi GitHub Release.
- [ ] Belum dibuild.

## Sesi 46 (light lebih gelap, output picker, settings berurutan, gradien halus)
Basis: `seven.patch` terlampir (sesi 45) + perubahan ini -> `git diff --binary` ke base-src; `git apply --check` ke base bersih lolos. build.yml tidak berubah.
- [x] Light mode lebih gelap (`theme.rs`): BG_LIGHT 194,195,201; TEXT_DIM_LIGHT 58,54,66; TEXT_FAINT_LIGHT 82,78,92; `menu_fill`/`surface_fill` abu 212/208; `panel(a)` light = abu 214,215,221 (bukan putih); kartu Stats & About (pages.rs, 2 tempat) 214,215,221.
- [x] Seekbar player maximize (mode minimal) +20px: bar `x0+34`, lebar `w-72`; waktu digeser 4px keluar.
- [x] Output picker (`nowplaying.rs::output_pill`): kotak jernih ala badge kualitas (putih alpha 13, radius 7), ikon speaker (VOLUME_2) atau headphones (HEADPHONES, deteksi dari nama: headphone/headset/earbud/airpods/buds/bluetooth/hands-free), nama perangkat dipendekkan (`short_device`). Klik = daftar perangkat (Windows default + terpasang), pakai `AudioCmd::SetDevice`. TIDAK ikut memudar (idle fade). Posisi: di bawah volume; 3 tombol lagu turun 46px (`btn_y`), `ty_new` clamp 125->167, `art_side` reserve 360->402.
      Nama default Windows dicek tiap 2,5 dtk (`audio::default_output_name`), jadi ikon berubah saat headset dicolok.
- [x] Settings (`pages.rs::settings_body`): Account paling atas, lalu kartu profil, lalu alfabet: Appearance, Discord(+Discord card, Last.fm), Downloads, Equalizer, Hi-res audio, Import, Keyboard shortcuts, Listen together, Listening, Lyrics, Network, Playback, Player appearance, Signature, Window; About Seven tetap terakhir. Ikon About = "i" kecil dalam lingkaran (digambar, bukan font).
- [x] Avatar kanan atas (`fx::profile_button`): buka Settings dan scroll ke atas (Account).
- [x] Gradien latar player (`nowplaying.rs::smooth_grid`): 9 warna grid diredam eksponensial (tau 0,8 dtk, tuntas ~2 dtk) menuju warna cover baru, seperti crossfade di video referensi; snap jika player baru dibuka.
- [ ] Belum dibuild (sandbox tanpa cargo). Risiko: `Popup::menu(&resp).show` di `output_pill`, `desc.extended()` di `default_output_name`, `ctx.data get_temp` tuple.

## Sesi 47 (bug dari build sesi 46)
- Bug user: (1) Equalizer muncul 2x di Settings, (2) tidak ada suara (Windows default maupun Realtek), (3) logo kiri-bawah putih di light mode tak terlihat.
- [x] (1) `settings_playback` sudah memanggil `settings_equalizer`; panggilan ganda saya di `settings_body` dihapus.
- [x] (3) `tabbar::logo`: hitam di halaman light, putih di dark (mode halaman dikirim lewat ctx temp `pages-light` dari `mod.rs` sebelum `tabbar::show`).
- [~] (2) Penyebab BELUM terbukti. Satu-satunya kode sesi 46 yang menyentuh sistem suara: `output_pill` memanggil `audio::output_devices()` + `default_output_name()` di thread UI tiap 2,5 dtk. Sekarang dipindah ke thread latar tiap 3 dtk (`CACHE`/`BUSY`). Jika masih bisu: kirim `ytm-rs.log` (folder data `ytm-rs`; sesi lama = `ytm-rs.prev.log`) dan beri tahu apakah build sesi 45 bersuara.
- [ ] Belum dibuild.

## Sesi 48 (output picker = hanya shortcut)
- Permintaan: tombol output di player maximize hanya jalan pintas ke setting Output device, tanpa logika sendiri.
- [x] `pages.rs`: `output_device_label` + `output_device_popup` (dipakai Settings dan player; daftar, pilihan, `SetDevice` sama persis). `output_pill` di `nowplaying.rs` hanya menggambar kotak (ikon speaker/headphones dari nama label) lalu memanggil popup itu.
- [x] Dihapus: polling thread latar, `CACHE/BUSY`, `audio::default_output_name`, `short_device`. Tidak ada enumerasi perangkat kecuali saat tombol diklik (atau daftar masih kosong, sama seperti Settings).
- [ ] Belum dibuild. Bug "tidak ada suara" (Sesi 47) masih menunggu hasil tes build ini / `ytm-rs.log`.

## Sesi 49 (ikon jenis perangkat)
- Permintaan: output picker di player TIDAK pindah ke Settings, tetap bisa ganti langsung di situ; ikon sesuai perangkat (bluetooth, speaker, headset, dll).
- [x] Sudah begitu sejak sesi 48 (popup `output_device_popup` jalan di tempat, tanpa navigasi). Ditegaskan di komentar.
- [x] `nowplaying.rs`: `device_kind(name)` -> Speaker / Headset / Display(HDMI, DisplayPort, monitor, TV) + flag Bluetooth (bluetooth, hands-free, airpods, buds, WH-/WF-1000). Ikon: speaker (VOLUME_2) / headphones (font), layar (`display_mark`, digambar), lencana Bluetooth (`bluetooth_mark`, digambar) di sebelah ikon utama.
- Catatan: font ikon Lucide di app hanya subset 57 glyph (tanpa bluetooth/monitor), jadi dua ikon itu digambar manual. Deteksi hanya dari NAMA perangkat Windows; nama generik BT (mis. "Headphones (X)") tanpa kata kunci tampil tanpa lencana BT.
- [ ] Belum dibuild.

## Sesi 50 (picker minimalis, picker hidup, fade dark/light, countdown sleep)
- [x] `output_pill`: tombol hanya menulis jenis perangkat ("Speaker" / "Headset" / "Display"; "Default" saat Windows default). Popup daftar TIDAK berubah (nama lengkap, `output_device_popup`). Nama lengkap muncul di tooltip hover.
- [x] Picker hidup: saat pilihan berubah (dilihat selagi tombol tampil), ikon + kata naik dan memudar masuk 0,45 dtk (`ease_out`), toast "Output: <nama lengkap>". TIDAK ada deteksi colok-cabut otomatis (butuh polling perangkat; sengaja dihindari setelah masalah suara sesi 47).
- [x] Fade dark<->light: `fx::mode_fade(ctx, pages_light)` dipanggil di `mod.rs` sebelum `set_mode`; lembar warna mode lama (`theme::base(!light)`, alpha 0,92) di layer Foreground menipis 0,5 dtk. Hanya ikut mode halaman pilihan user (bukan saat player dibuka).
- [x] Countdown sleep timer (`sleep_pill`): kotak jernih sama dengan picker, di kanan picker, hanya muncul saat timer aktif. Cincin tipis yang mengosong searah jarum jam + sisa waktu m:ss (atau h:mm:ss); mode "after this song" = titik + "End of song". Klik = batal (toast "Sleep timer off"). Timer sendiri (menu ⋯, `sleep_set`) tidak diubah.
- [ ] Belum dibuild. Risiko: `Painter::galley_with_override_text_color`, `Popup` tetap, `PathShape::line` untuk cincin.

## Sesi 51 (build gagal sesi 50)
- Log build: 1 error saja, E0308 di `nowplaying.rs::sleep_pill` (cabang `None => ui.painter().circle_filled(..)` mengembalikan `ShapeIdx`, cabang lain `()`). Diberi blok + `;`. Sisanya hanya warning (`Id::new` deprecated: tetap dipakai, memang untuk key tetap).
- [ ] Belum dibuild ulang.

## Sesi 52
- Build sesi 51 lolos (user: "good"). Suara hilang ternyata cuma volume app belum dinaikkan; tidak ada perbaikan suara tersisa di patch (polling/`default_output_name` sudah dihapus sejak sesi 48; yang ada hanya refactor `output_device_label/popup` di pages.rs, perilaku Settings sama).
- [x] Seek = volume: keduanya pakai `snapped_bar` (tinggi dibulatkan ke baris piksel fisik, tengah dibulatkan) agar tebalnya persis sama; mode minimal saja.
- [x] Badge kualitas ("High"/Lossless) + teks "Mixing" turun 7px di mode minimal agar tidak dempet seekbar.
- [x] Tombol Best Part: penyebab hilang = `best_part_heard` terkunci permanen begitu playhead lewat bagian itu (atau setelah klik), jadi tak kembali walau seek mundur/replay; plus `ahead` hanya benar sebelum bagian itu. Sekarang tombol tampil sepanjang lagu selama best part diketahui (`ahead = show_best_part && offer.is_some()`), tetap ikut idle fade seperti bintang. Kalau tombol belum muncul sama sekali di suatu lagu = data best part belum datang / lagu tak punya kurva replay.
- [ ] Belum dibuild. Field `best_part_heard` kini hanya ditulis (mungkin warning dead_code).

## Sesi 41B (kedip saat tombol media/Win)
- Permintaan: layar app kedip saat tekan F7/F8 (volume), tombol Windows, Start; Spotify aman.
- Dugaan penyebab: saat maximize, `titlebar.rs` membuat jendela PERSIS = work area. Jika taskbar auto-hide, work area = seluruh monitor, jadi driver GPU/DWM menaikkan jendela GL ke "independent flip" (mirip fullscreen eksklusif) dan menurunkannya tiap ada overlay (volume flyout, Start, Alt+Tab) = layar blank beberapa frame. `fullscreen.rs` sudah tahu trik ini (1 px lebih tinggi dari monitor).
- [x] `titlebar.rs::frame`: fungsi `overscan(&MONITORINFO)` (1 jika work area menutup seluruh monitor, else 0); `WM_GETMINMAXINFO` ptMaxSize.y += overscan, `WM_NCCALCSIZE` (maximized) rgrc.bottom += overscan. Baris bawah 1 px keluar layar, tidak terlihat.
- [x] Patch lolos `git apply --check` ke base-src.zip. Belum dikompil. Jika masih kedip: tes dengan setting renderer wgpu, atau matikan `DwmExtendFrameIntoClientArea`.

## Sesi 41B (tambahan) Auto-open player saat idle
- Permintaan: kalau kursor diam di mana pun di luar player, otomatis buka maximize player. Setting: 30 detik, 1 menit (default), 5 menit, Never.
- [x] `mod.rs`: field `idle_open: u32` (detik, 0 = never), key simpan `idle_open`, konstanta `IDLE_OPEN_CHOICES`, fungsi `App::idle_open_player` dipanggil di awal `ui()`. Aktivitas = gerak/klik/scroll kursor atau tombol/teks. Tidak jalan jika: player sudah terbuka, tidak ada lagu / lagu tidak sedang main, mini player, tray, fullscreen, Jam, jendela tidak fokus/minimize, atau kotak teks sedang aktif. Hitungan mulai lagi setelah player ditutup.
- [x] `pages.rs`: baris "Open the player when idle" (dropdown) di Settings > Appearance, sebelum "Old maximize player".
- [ ] Belum dikompil (hanya `git apply --check` + cek sintaks rustfmt).

## Sesi 41B (tambahan 2) Jam di header maximize player
- Permintaan: hari, tanggal, jam di samping tombol mini player, tanpa border, font sama, ikut pudar saat kursor diam.
- [x] `nowplaying.rs` (header, setelah tombol Sing): teks "Friday, November 27 · 1:02 PM" (format sama dengan Home, `fx::local_clock`, `theme::semibold(14.0)`, warna `text_dim`) di kanan tombol mini player, digambar lewat `hui` sehingga memudar bersama kontrol lain (`fx::calm`). Disembunyikan jika jendela terlalu sempit.
- [ ] Belum dikompil.

## Sesi 41B (tambahan 3) Baterai di header maximize player
- [x] `fx::battery()` (Windows: `GetSystemPowerStatus` via kernel32, tanpa fitur crate baru; Linux: /sys/class/power_supply). `nowplaying::battery_text` (cache 10 dtk) menambah " · 87%" / " · 87% charging" di belakang jam. PC tanpa baterai: tidak tampil.
- [ ] Belum dikompil. Risiko kecil: `unsafe extern "system"` (edition 2024).

## Sesi 41B (tambahan 4) Clock mode
- Permintaan: tombol di kiri Sing; mode jam: latar hitam OLED, jam besar + tanggal + hari, lirik, judul/artis, prev/play/next, seekbar, volume; tombol screen lock (terkunci: hanya prev/play-pause/next yang bisa disentuh).
- [x] `nowplaying.rs`: tombol ikon jam "Clock mode" di header (kiri Sing, memakai `glyphs::CLOCK`); `clock_mode`/`clock_body` (Area Foreground, hitam); jam besar + AM/PM, hari-tanggal-baterai, lirik via `lyrics_panel` (center), judul/artis, seek, prev/play/next, volume; geser beberapa px tiap menit (anti burn-in). Seek/volume/lock/keluar memudar saat kursor diam (`fx::calm`).
- [x] Lock: ikon gembok kiri atas; terkunci = tombol jendela mati (`mod.rs`), semua shortcut mati kecuali play/pause, next, prev (`actions.rs`), tombol F mati, seek/volume/mute/lirik mati. Buka kunci = DOUBLE-TAP/double-click gembok (satu ketukan tidak berpengaruh; cocok untuk touchpad); petunjuk "Double-tap to unlock" muncul di samping gembok saat kursor di atasnya. Tombol X di sebelah gembok keluar dari clock mode (hanya saat tidak terkunci).
- `mod.rs`: field `clock_mode`, `clock_locked` (tidak disimpan). Keluar dari player = reset keduanya.
- [ ] Belum dikompil. Risiko: `lyrics_panel` di Area lain (id state karaoke), tata letak vertikal perlu dicek visual.

## Sesi 41B (tambahan 5) Font default Inter + bug seekbar
- Permintaan: clock mode pakai Inter yang sama; pastikan default font instalasi baru = Inter; bug seekbar (tap di titik acak, bar/lagu tidak sesuai tap).
- [x] Clock mode memakai `theme::bold/semibold` + `lyrics_panel`, yaitu font global dari Settings > Font, jadi sama dengan seluruh app.
- [x] Default font: sebelumnya instalasi baru = "Theme's font" (SF Pro Display dari preset), BUKAN Inter. `mod.rs`: `get("font")` kosong -> `"Inter"`. Pengguna lama (kunci `font` sudah tersimpan, termasuk "" = Theme's font) tidak berubah.
- [x] Seekbar: penyebab dugaan = engine audio (audio.rs ~1489) untuk lagu stream harus membangun decoder seekable di thread lain (menunggu download), selama itu posisi engine belum pindah sehingga bar melompat balik ke tempat lama dan lagu belum ke titik tap. Perbaikan: `App::seek_hold` + `seek_display()` (playback.rs); `Action::Seek` menyimpan target + `seek_revision`; semua bar (player bar `shell.rs`, maximize `nowplaying.rs`, clock mode, mini `mini.rs` x2) menggambar target (+ waktu berjalan) sampai engine menaikkan `seek_revision` atau 4 dtk lewat. Reset saat lagu ganti.
- [ ] Belum dikompil. Catatan: ini memperbaiki tampilan bar; jika lagu sendiri benar2 tidak pindah ke titik tap (bukan hanya bar), kirim log (`audio: seek ...`, "Seek failed").

## Sesi 53 (FPS, seekbar, jam/baterai hover, clock mode)
Basis: `seven.patch` terlampir (sesi 52) + perubahan ini -> `git diff --binary` ke `base-src.zip`. `git apply --check` ke base bersih lolos, hasil identik dengan work tree. `build.yml` tidak berubah. BELUM dikompil (sandbox tanpa cargo); cek kurung seimbang saja.
- Permintaan: (1) FPS turun setelah fix kedip, (2) seekbar kadang lompat ke ujung kanan / tidak sesuai tap, (3) jam-tanggal-baterai di header maximize player jadi putih saat kursor di atasnya (seperti tombol mini player), (4) tombol Clock mode putih seperti Sing, (5) setting baru format jam, default 24 jam, (6) lirik di Clock mode dikecilkan.
- [x] (1) Tidak bisa diprofil di sini; yang dikerjakan: baterai dibaca di thread latar (`fx::battery_cached`, tiap 10 dtk; `GetSystemPowerStatus` bisa menahan UI thread = patah-patah berkala); offset zona waktu di-cache 30 dtk (`ytmapi::local_secs`, dulu `GetTimeZoneInformation` tiap frame dari 3 jam); saat Clock mode aktif, Area Now Playing di bawahnya TIDAK digambar lagi (dulu seluruh player + shader latar + lirik digambar setiap frame di bawah layar hitam, dan lirik dipakai bersama `lyric_view` dengan overlay Clock mode).
- [~] Dugaan lain, BELUM diubah: fix kedip sesi 41 (`titlebar::overscan`, jendela 1 px lebih tinggi dari monitor) membuat DWM meng-compose jendela (bukan independent flip) = lebih berat di GPU terintegrasi. Itu harga fix kedip. Jika masih berat: minta user matikan Settings > Player appearance > Visualizer / "Smooth animations", atau beri tahu GPU/refresh rate layar.
- [x] (2) `App::seek_pointer` (playback.rs) dipakai SEMUA bar (player bar, Now Playing, mini, Clock mode): saat drag, target = posisi terakhir yang digambar bar (bukan posisi pointer di frame lepas); tap = posisi tap; target dijepit ke `total - 1 dtk` (tap di ujung tidak lagi mengakhiri lagu); tiap seek dicatat di log: `seek bar: X s of Y s`. Penyebab pasti lompat ke ujung BELUM terbukti (mungkin engine, bukan UI): jika masih terjadi, kirim `ytm-rs.log` (baris `seek bar:`, `audio: seek ...`, `Seek failed`) + format lagu.
- [x] (3) Header player: teks hari-tanggal-jam-baterai diberi area hover (`np-when`), warna dim -> `theme::text()` (putih) seperti tombol mini player, anim 0,12 dtk.
- [x] (4) Tombol Clock mode: warna = Sing (putih alpha 190 -> putih penuh saat hover).
- [x] (5) Setting `app.clock_24h` (key `clock_24h`, default HIDUP untuk semua termasuk pengguna lama) di Settings > Appearance, tepat di atas "Old maximize player": "24-hour clock". `fx::CLOCK_24H` (atomic, diisi tiap frame), `fx::clock_parts/clock_text`. Dipakai: header player, Clock mode (tanpa AM/PM saat 24 jam), sapaan Home.
- [x] (6) Clock mode: lirik `text_scale * 0.62` (min 0,4) hanya selama `lyrics_panel` di `clock_body`, lalu dikembalikan.
- [ ] Belum dikompil. Risiko: `widgets::galley` dgn `&'static str` di closure `ampm.map`, `Mutex::new` static di `fx::battery_cached` / `ytmapi::local_secs`, `if resp.dragged() && let Some(..)` di `seek_pointer`.

## Sesi 53 (tambahan) Clock mode DIHAPUS total
**[USANG]** Clock mode dikembalikan (versi sederhana) di Sesi 54 (lanjutan 2).
- Permintaan user: Clock mode dihapus total (jarang dipakai). Jangan dikembalikan kecuali diminta.
- [x] Dihapus: `clock_mode`/`clock_body`/`lock_mark` + tombol header (nowplaying.rs), field `clock_mode`/`clock_locked` (mod.rs), filter tombol saat terkunci (actions.rs), `glyphs::CLOCK`, tombol window yang mati saat terkunci, skip tombol F saat terkunci. Area Now Playing digambar normal lagi (hook `under_clock` dibuang).
- [x] Tetap: setting "24-hour clock" (header player + Home), hover putih jam/tanggal/baterai, baterai thread latar, cache zona waktu, `seek_pointer`.
- Aset `assets/icon/glyphs/clock.png` masih ada di repo (tak dipakai).
- [ ] Belum dikompil. Hanya cek kurung seimbang + `git apply` ke base bersih.

## Sesi 53 (tambahan 2) Batas FPS + log diagnostik
- [x] Setting `app.fps_cap` (key `fps_cap`, default 0 = refresh layar; pilihan 60 / 30; `FPS_CAP_CHOICES` di mod.rs) di Settings > Appearance, setelah "Smooth animations": "Frame rate limit". `App::limit_fps` dipanggil paling awal di `logic`: jika jarak antar awal frame < periode, `thread::sleep` sisa waktunya (selisih 1-2 ms untuk vsync). Berlaku global (semua animasi), tidak mengganggu app idle, tidak jalan saat window hidden. Pada layar yang bukan kelipatan batas, laju nyata sedikit di bawah batas (sengaja tak ada pilihan 45/90).
- [x] Settings > Window, bagian baru "Diagnostics": tombol "Open folder" -> `crate::open_log_folder()` (main.rs, membuka `data_dir()` berisi `ytm-rs.log` + `ytm-rs.prev.log`). Tidak menambah pencatatan; level log tetap `warn,bitchord=info`.
- [ ] Belum dikompil. Risiko: `Popup::menu` + `option_row` (pola sama dgn idle_open), `crate::open_log_folder` dari pages.rs.

## Sesi 54 Performance mode (saklar fix kedip)
Basis: `seven.patch` sesi 53 + perubahan ini -> `git diff --binary` ke `base-src.zip`. `git apply --check` ke base bersih lolos, hasil identik dengan work tree. `build.yml` tidak berubah. BELUM dikompil (sandbox tanpa crate/registry); cek kurung seimbang saja.
- Permintaan: opsi untuk mematikan jendela 1 px ekstra (fix kedip sesi 41). Default = fix tetap AKTIF (tanpa kedip); jika saklar dinyalakan = lebih ringan/tidak lag, kedip bisa kembali. Nama setting: "Performance mode".
- [x] `app.performance_mode` (key `performance_mode`, default MATI untuk semua pengguna) di Settings > Appearance, tepat sebelum "Visualizer": "Performance mode".
- [x] `titlebar.rs`: static `PERFORMANCE_MODE` + `set_performance_mode(on)` (dipanggil tiap frame dari `mod.rs::ui`, bekerja hanya saat nilai berubah). `frame::overscan()` mengembalikan 0 saat mode ini hidup, jadi `WM_GETMINMAXINFO` dan `WM_NCCALCSIZE` tidak lagi menambah 1 px. `frame::WINDOW` (hwnd disimpan di `init`) + `frame::relayout()`: saat saklar diubah dan jendela sedang maximized, `SetWindowPos` ke ukuran work area (+overscan) dengan `SWP_FRAMECHANGED`, jadi berlaku langsung tanpa restart/restore.
- Catatan: fullscreen video (`fullscreen.rs`, +1 px sendiri) TIDAK ikut saklar ini; hanya jendela maximized.
- [ ] Belum dikompil/diuji. Risiko: `SetWindowPos` dipanggil dari dalam callback UI (reentrancy winit; jika jendela bergetar saat toggle, ganti ke `ShowWindow` restore+maximize atau terapkan saat start berikutnya), `HWND(raw as *mut c_void)`.
- Temuan lama, BELUM diubah: di Settings > Appearance baris "Power saver / Disable background blur" muncul 2x (duplikat dengan teks beda) — pages.rs sekitar toggle `disable_blur`. Hapus salah satu jika mau.
- [x] Build CI sesi 54 pertama GAGAL (5 error, satu penyebab): field `last_frame: Option<Instant>` milik `limit_fps` (sesi 53) bentrok dengan `last_frame: f64` lama yang dipakai `shell.rs:70`. Diganti nama jadi `fps_frame_start` (mod.rs, 5 tempat). Error lain tidak ada; hanya warning `Id::new` deprecated. Belum build ulang.

## Sesi 54 (lanjutan) Fix flicker dibalik, seekbar, saklar log
(Lihat juga Sesi 58b/58h: perbaikan flicker saat launch dicabut.)
Basis: `seven.patch` sesi 53 + semua perubahan sesi 54 -> `git diff --binary` ke `base-src.zip`; `git apply --check` ke base bersih lolos. `build.yml` tidak berubah. BELUM dikompil lagi setelah perubahan ini (build CI sebelumnya gagal karena `last_frame`, sudah diperbaiki).
- Hasil tes user: saklar "Performance mode" ON -> FPS langsung lancar seperti dulu, kedip tetap ada. Jadi penyebab lag di maximize = jendela 1 px ekstra (overscan). KONFIRMASI.
- [x] Dibalik: setting `fix_flicker` (key `fix_flicker`, DEFAULT MATI = seperti dulu: tanpa 1 px, lancar, boleh kedip). Hidup = jendela 1 px lebih tinggi (tanpa kedip, FPS turun). `titlebar::set_fix_flicker`, `FIX_FLICKER`; `overscan()` = 0 kecuali Fix flicker hidup. Key lama `performance_mode` diabaikan. Nama "Performance mode" dihapus total.
- [x] Pindah ke Settings > Window: "Frame rate limit" (dropdown) dan "Fix flicker" (hanya Windows, `#[cfg(windows)]`), tepat setelah "Reverse the swipe direction", sebelum "Draw with ...". Dihapus dari Appearance.
- [x] Seekbar (bug nyata, dari video user): setelah tap bar benar di titik tap (log `seek bar: 131.0s`), ~0,25 dtk kemudian melompat +44 dtk (131->175, 115->160, 72->116). Penyebab: `audio.rs` thread audio menghitung posisi = `offset + player.get_pos()`. `offset` = posisi awal decoder yang ditukar (Start/Upgrade/seek via decoder baru, `offset = at`, bukan 0). Seek di tempat (`player.try_seek`) membuat jam player = `pos` dari awal lagu, tapi `offset` tidak di-nol-kan, jadi posisi = pos + offset (~44 dtk = posisi saat decoder seekable menggantikan decoder awal). Tap dekat ujung kanan -> melewati total -> lagu selesai/ganti (itu "lompat ke ujung"). Perbaikan: di jalur seek di tempat `offset = Duration::ZERO` (audio.rs ~1510). Jalur decoder baru (`build_seek`) tidak diubah. Dugaan kuat, belum diuji; jika masih salah, nyalakan Save a log dan kirim.
- [x] Log: setting `diag_log` (key `diag_log`, DEFAULT MATI) "Save a log" di Settings > Window > Diagnostics, di atas "Log files" (Open folder). `main.rs`: `LogFile` (file dibuat malas saat tulis pertama; rotasi log->prev hanya saat pertama kali dinyalakan di sesi itu), `set_logging(on)` dipanggil tiap frame dari `mod.rs::ui`; off = `log::set_max_level(Off)` (makro log tidak berbuat apa-apa, tidak ada file dibuat). Build debug dan `YTM_LOG` tetap selalu log. Baris awal sebelum setting terbaca (mis. `gl:`) tidak tercatat.
- Catatan: `ytm-rs.log` dari user (build lama, log selalu aktif) hanya berisi `seek bar:` 3 baris; tidak ada `audio:` karena level debug mati. Baris `audio: seek ... in place` itu `log::debug!`.
- Temuan lama BELUM diubah: baris "Power saver / Disable background blur" muncul 2x di Appearance.
- [ ] Belum dikompil. Risiko: `LogFile` sebagai `Target::Pipe` (perlu `Write + Send`), `set_logging` memanggil `log::info!` setelah menaikkan level.

## Sesi 54 (lanjutan 2) Clock mode kembali (versi sederhana), ikon baterai, duplikat Power saver
Basis: `seven.patch` sebelumnya + ini; `git apply --check` ke base bersih lolos. BELUM dikompil.
- Permintaan: hapus satu baris "Power saver" yang dobel; kembalikan Clock mode TAPI sederhana: kiri = jam besar, di bawahnya hari-tanggal, di bawahnya baterai + logo baterai, di bawahnya judul + artis; kanan = lirik seperti di maximize; latar hitam OLED; TANPA screen lock dan tanpa tombol lain. Tambah logo baterai di samping persen baterai di header maximize player.
- [x] `pages.rs`: baris "Power saver / Disable background blur" kedua (teks "Replaces intensive GPU...") dihapus.
- [x] `mod.rs`: field `clock_mode: bool` (tidak disimpan). `actions.rs`: Esc (Cmd::Close) = fullscreen player -> Clock mode -> video -> tutup Now Playing. `nowplaying::overlay` mereset `clock_mode` saat Now Playing tertutup.
- [x] `nowplaying.rs`: `clock_button` (tombol jam digambar, putih seperti Sing, di KIRI tombol Sing di header; klik = masuk Clock mode), `clock_body` (jam `fx::clock_parts` besar, AM/PM kecil jika 12 jam, hari-tanggal, `battery_mark` + persen (+ "charging"), judul 2 baris maks, artis; lirik via `lyrics_panel` di 54% kanan dengan `text_scale * 0.8` sementara; jendela < 760 px = tanpa lirik). Latar `Color32::BLACK`, tanpa scrim/video/cover. Satu-satunya kontrol: X kecil kiri atas (memudar dengan `fx::calm`) + Esc. Layar dirender ulang tiap 1 dtk (menit berganti).
- [x] `battery_mark` (digambar: badan, tip, isi sesuai persen; hijau saat charging, merah <= 15%) dipakai di Clock mode dan di header maximize player (teks hari-tanggal-jam ` ·` lalu ikon lalu `87%`). `battery_text` dihapus. Lebar ikon `BATTERY_W` = 24.
- Tidak ada lagi: screen lock, tombol lock, tombol F-mati, filter tombol.
- [ ] Belum dikompil/dilihat. Risiko: ukuran font jam (`left_w * 0.29`) perlu dilihat di layar, `widgets::galley_wrapped` untuk judul, `return` di dalam closure `Area::show`.
- [x] Clock mode anti burn-in OLED: blok kiri (jam, tanggal, baterai, judul, artis) bergeser tiap menit ke posisi baru (maks 12 pt tiap arah; `minute*7` dan `minute*11` mod 25), dianimasikan 20 dtk (`animate_value_with_time`) agar tidak terlihat bergerak. Lirik tidak digeser (selalu bergerak). Tanpa setting. Belum dikompil.
- [x] Shortcut C: `keys::Cmd::ClockMode` (id `clock_mode`, label "Clock mode (in now playing)", default C, `NotTyping`, bisa diubah di Settings > Keyboard shortcuts). `actions.rs`: saat Now Playing terbuka dan ada lagu, C membalik `clock_mode` (maximize <-> Clock mode); Esc tetap keluar Clock mode dulu. Anti burn-in tetap versi pertama (tanpa perubahan). Belum dikompil.

## Sesi 55 Shortcut default baru, Search global, Up next toggle, fix video V
**[USANG untuk bagian video V]** perbaikan `motion.rs` di bawah TIDAK ada di patch (Sesi 44B mengembalikan video ke original). Shortcut default/Search global/Up next toggle berlaku.
Basis: `seven.patch` sesi 54 + perubahan ini -> `git add -A && git diff --cached --binary HEAD` ke `base-src.zip` (PENTING: `git add -A` dulu, file baru fx.rs/hero.rs/offline.rs/stats.rs/tabbar.rs dan glyph png tidak ikut kalau cuma `git diff`). `git apply --check` ke base bersih lolos, hasil identik dengan work tree. `build.yml` tidak berubah. BELUM dikompil (sandbox tanpa cargo/internet).
- Permintaan: (1) Next/Prev song default panah kiri/kanan TANPA Ctrl, (2) Volume up/down default panah atas/bawah TANPA Ctrl, (3) Up next (Q) ditekan lagi = menutup, (4) Mini player default `P`, (5) Search Ctrl+F harus bekerja, (6) tombol V di maximize player: hanya muncul tulisan "Playing video", video tidak muncul (jaringan user aman).
- [x] `keys.rs` INFOS: Next=ArrowRight, Previous=ArrowLeft, VolumeUp=ArrowUp, VolumeDown=ArrowDown (command=false, guard tetap `NotEditing`, jadi tidak aktif saat mengetik di kotak teks). MiniPlayer=`P` (guard `NotTyping`, sebelumnya Ctrl+M/Anywhere). Search tetap Ctrl+F. Hanya binding yang diubah user di Settings yang tersimpan; yang belum diubah otomatis ikut default baru. Test `mute_and_the_mini_player_...` diganti `the_mini_player_and_mute_have_their_own_keys`.
- [x] `actions.rs` Cmd::Queue: toggle. Player terbuka: `np_tab` UpNext <-> Art (sama dgn tombol Up next); tertutup: `queue_open = !queue_open` (+ `lyrics_open=false` saat dibuka).
- [x] `actions.rs` Cmd::Search (akar masalah: kotak search hanya digambar di halaman Search, jadi `keys::hit` di `shell::search_field` tidak pernah jalan di halaman lain): sekarang `search_refocus = true`, keluar fullscreen/clock mode, tutup Now Playing + lyrics drawer, lalu `Action::Go(Page::Search(String::new()))` jika belum di Search. Tidak aktif di mini player (`strip`).
- [x] `mini.rs`: tooltip tombol "Full window (...)" kini membaca binding aktual (`app.keys.get(Cmd::MiniPlayer).caps()`), komentar Ctrl+M diganti.
- Video V (kode video = upstream, tidak diubah patch kita; tidak bisa diuji tanpa jaringan). Temuan + perbaikan di `motion.rs`:
  - [x] BUG NYATA: loop decoder `play_once` menunggu `pause` SEBELUM membaca sample pertama. Jika lagu sedang pause (atau `audio.status.playing` false sesaat, mis. saat buffering) waktu klip mulai, frame pertama tidak pernah di-decode, `Video::loading()` tetap true, badge "Playing video" berdenyut selamanya. Sekarang gerbang pause hanya berlaku setelah frame pertama (`motion.version > 0`).
  - [x] Dugaan kedua (download lambat): klip diunduh UTUH dulu sebelum frame pertama, dengan timeout total 180 dtk; di jaringan <~3 Mbps klip 720p gagal, lalu fallback HLS, lalu `Step::Again` x3 mengunduh ulang -> badge menggantung belasan menit. Timeout total dinaikkan 600 dtk (stall tetap dipotong `read_timeout` 30 dtk di `proxy::http`).
  - [x] Badge sekarang jujur: "Finding video" (stream belum ada) -> "Downloading video NN%" (`Motion::got/total`, `Motion::download_progress`, `Video::progress`, `nowplaying::video_badge`) -> "Playing video" (sudah decode, menunggu frame). Lebar galley badge 200 -> 260.
  - [ ] Belum terkonfirmasi penyebab sebenarnya. Jika masih gagal: nyalakan Settings > Window > Diagnostics > "Save a log", tekan V, kirim `ytm-rs.log`. Baris kunci: `visionOS: picture ... address:true/false playlist:...`, `video: the clip's address was refused`, `video: the clip stopped coming down`, `video: the picture didn't download`, `apple: motion decode failed`.
  - [ ] Catatan: pesan "No music video for this song" juga muncul kalau download/decode gagal 3x (bukan hanya kalau YouTube tak punya klip).
- [ ] Belum dikompil. Risiko kecil: `resp.content_length()` di async block `save`, `motion: &Motion` dipinjam di dalam `block_on`, akses field private `Video.stream` dari `nowplaying::video_badge` (child module, seharusnya boleh).

## Sesi 55 (koreksi) Video V ternyata muncul tapi LAMA
**[USANG]** tidak ada kodenya di patch.
- Hasil tes user: video muncul, hanya sangat lama (bukan tidak muncul). Penyebab = desain upstream: klip diunduh UTUH dulu (`motion::save`) baru decode, jadi lama ~ ukuran file / kecepatan unduh.
- Keputusan: perbaikan sesi 55 DIPERTAHANKAN (aman, tidak mengubah alur): gerbang pause baru berlaku setelah frame pertama, timeout total 180 -> 600 dtk, badge "Finding video" / "Downloading video NN%" / "Playing video" (berguna untuk melihat progres). Jika build error di bagian itu, cabut badge dulu (`nowplaying::video_badge`, `Video::progress`, `Motion::got/total`).
- [ ] Opsi percepatan (belum dikerjakan, menunggu pilihan user): (a) default 480p (cap lebar 1280 -> 854 di `nowplaying::picture`, HD setting tetap 1080p), (b) unduh paralel via HTTP Range, (c) mulai decode saat sebagian file sudah turun.

## Sesi 55 (pertanyaan) Bisa di-stream, tidak di-download dulu?
**[USANG]**
- User bertanya apakah video V bisa di-stream, bukan diunduh utuh dulu. Belum ada kode yang diubah.
- Analisis: decoder = Media Foundation `MFCreateSourceReaderFromURL` dari FILE lokal (komentar `motion::play_video`: HTTP source MF bawaan tidak pernah memberi frame untuk stream YouTube). File yang masih tumbuh = EOF dini. Streaming sungguhan butuh `IMFByteStream` kustom (COM, Rust `windows` crate) yang memblok baca sampai byte tersedia, atau memutar potongan HLS awal dulu. Besar, tak bisa dikompilasi/diuji di sandbox, risiko bug tinggi.
- Rekomendasi ke user: pilih (a) default 480p dulu (kecil + aman), streaming kustom hanya jika masih lambat. Menunggu jawaban user.

## Sesi 55 (Storage) Settings > Storage: Clear cache + Clear junk
Basis: patch sesi 55 sebelumnya + ini; `git add -A && git diff --cached --binary HEAD` ke `base-src.zip`; `git apply --check` lolos, hasil identik. BELUM dikompil.
- Permintaan: cache video yang sudah terunduh bisa dibersihkan; buat kolom Storage di Settings dengan "Clear cache" dan "sampah".
- [x] `src/cache.rs` (baru, `mod cache;` di main.rs): `Storage` (Arc<Mutex>, ukur + hapus di thread "storage", tidak menahan frame), `Sizes{cache,junk}`, `Pile::{Cache,Junk}`, `fmt` (B/KB/MB/GB), 2 unit test.
  - Cache = semua file di `data_dir/{video,motion,canvas,thumbs,media-cover}` KECUALI `index.json` (catatan app di canvas/) dan file `.part`.
  - Junk = file `.part` (unduhan setengah jadi) di folder-folder itu + `ytm-rs.prev.log`.
  - TIDAK pernah disentuh: setting (app.ron), sign-in/webview, downloads, icons, proxy, ejs, updates, transfers, translations, log yang sedang berjalan. File yang sedang dipakai (klip yang diputar) gagal dihapus -> dilewati.
- [x] `ui/mod.rs`: field `storage: crate::cache::Storage`. `ui/pages.rs`: `settings_storage` dipanggil setelah `settings_window` dan sebelum `settings_credits` (About tetap terakhir). Dua baris: "Clear cache" dan "Clear junk", masing-masing tombol pill ikon `TRASH_2`, deskripsi memuat ukuran ("Checking…" / "Working…" / "NN MB used."). Tombol nonaktif saat sedang bekerja. Ukur otomatis pertama kali halaman Settings dibuka (`Storage::ensure`), dan ulang setelah tiap hapus.
- [ ] Belum dikompil. Risiko: `ui.add_enabled_ui(..., |ui| pill(...)).inner.clicked()`, let-chain di `Storage::run`, field `storage` vs parameter `storage` di `App::new` (literal pakai `storage: Default::default()`, bukan shorthand).
- [ ] Belum: ukuran tidak diperbarui otomatis kalau cache bertambah selagi Settings terbuka (hanya saat buka pertama + setelah hapus).

## Sesi 55 (rekap video)
**[USANG]**
- User tanya apa solusi video V. Jawaban: yang sudah ada di patch hanya (1) gerbang pause baru setelah frame pertama, (2) timeout total 600 dtk, (3) badge progres unduhan, (4) Settings > Storage untuk bersihkan cache. TIDAK ada yang mempercepat unduhan. Percepatan (default 480p, cap lebar 1280 -> 854 di `nowplaying::picture`) belum dikerjakan, menunggu jawaban "ya" dari user.

## Sesi 55 (Storage: info penyimpanan)
Basis: patch sesi 55 + ini; `git add -A && git diff --cached --binary HEAD`; `git apply --check` lolos, identik. BELUM dikompil.
- Permintaan: tampilkan informasi penyimpanan yang dipakai Seven di seksi Storage.
- [x] Baris baru paling atas "Used by Seven": total di kanan (`Sizes::total`), rincian di deskripsi: Cache · Downloaded songs · Settings and other data · Junk.
- [x] `cache.rs`: `Sizes` + `downloads` (dari `downloads::disk_size()`, jumlah ukuran file lagu di index, `!device`) dan `other` (= `dir_size(data_dir)` - cache - junk; mencakup app.ron, sign-in, folder webview, index.json canvas). `downloads.rs`: fungsi baru `disk_size()`.
- Catatan: lagu download tinggal di folder musik user (bukan data_dir), jadi dihitung terpisah lewat index. Lagu yang filenya sudah dihapus manual tidak dihitung.
- [ ] Belum dikompil. Risiko: `ui.label(RichText::new(String).font(theme::semibold(15.0)))` di `setting_row`, `Entry.path` di `disk_size`.

## Sesi 56 (video V di-stream, badge "Not found")
**[USANG, TIDAK ADA DI PATCH]** relay streaming, `video_badge`, pencarian video baru semuanya dibatalkan/hilang (lihat Sesi 44B). Hanya riwayat; jangan dibangun di atasnya tanpa menulis ulang.
Basis: `seven.patch` sesi 55 + perubahan ini -> `git add -A && git diff --cached --binary HEAD` ke `base-src.zip`. `git apply --check` ke base bersih lolos, hasil identik dengan work tree. Hanya 4 file berubah: `motion.rs`, `backend.rs`, `ui/mod.rs`, `ui/nowplaying.rs`. `build.yml` tidak berubah. BELUM dikompil (sandbox tanpa cargo/internet).
- Permintaan: video (tombol V) di-stream, tidak diunduh utuh; sumber YouTube / YouTube Music dicari sesuai judul; kalau tidak ada, badge bilang "Not found".
- [x] `motion.rs` relay loopback: `relay()` membuka `TcpListener` 127.0.0.1:0 + thread `video-relay`; Media Foundation membaca `http://127.0.0.1:PORT/clip.mp4`, relay mengambil potongan 1 MiB (`PIECE`) dari YouTube dgn header `Range` lewat klien app (`proxy::http()` + `innertube::UA`). Tidak ada yang ditulis ke disk. Alasan lewat relay: HTTP source MF langsung ke URL YouTube tak pernah memberi frame (sesi lama).
  - `probe()`: satu request `Range: bytes=0-65535` -> total dari `Content-Range` + 64 KB awal. Server yang menjawab 200 (Range diabaikan) ditolak -> fallback.
  - Edit list di header di-nol-kan di memori (`edit_times`, sama seperti `zero_the_edit_list` untuk file); 64 KB awal dilayani dari memori.
  - `connection()`: HTTP/1.1 keep-alive, GET/HEAD, `Range` a-b / a- / -n (`byte_range`, ada unit test `relay_tests`), 206/200/416.
  - Watchdog `video-watch`: tanpa frame pertama dalam 25 dtk (`FIRST_FRAME`) -> relay ditutup, decoder gagal cepat.
  - `play_video`: urutan = file cache di disk (jika ada, mis. dari build lama) -> STREAM via relay -> FALLBACK unduh utuh (`save`, cara lama) kalau stream tidak memberi frame -> HLS (`save_hls`, tetap diunduh utuh; hanya untuk klip yang alamat mp4-nya terkunci cipher).
- [x] `backend.rs::video_for`: setelah video "paired" milik YouTube Music, pencarian ("judul artis", lalu "judul official music video") hanya menerima video yang judulnya MEMUAT judul lagu (`apple::norm`) dan artisnya cocok. Dulu `find_video` bisa jatuh ke video artis yang sama dengan judul lain. Semua pencarian gagal (error jaringan) = error yang dicoba ulang (ada retry 4 dtk); pencarian menjawab tapi tak ada yang cocok = "No music video ... was found".
- [x] Badge (`nowplaying::video_badge/audio_badge/audio_badge_width`): "Finding video" -> "Loading video" (stream ada, frame belum) -> (fallback unduh) "Downloading video NN%"; lagu tanpa video = "Not found" (statis, redup, ikon pip, tooltip "No music video matching this song's title was found."). Dipakai di player maximize dan mini player. Catatan "No music video for this song" di tengah layar dihapus (digantikan badge); `Video::missing` dibiarkan `#[allow(dead_code)]`.
- Catatan: klip yang pendek dari lagunya diputar ulang (loop) -> tiap putaran mengambil ulang potongan dari jaringan (dulu dari file). Kualitas/ukuran decode tidak berubah.
- [ ] Belum dikompil/diuji. Risiko kompilasi: let-chain + `.await` di `piece()`, `Weak<Motion>` di watchdog, `resp.headers()` lalu `resp.chunk()` di `probe()`. Risiko runtime: MF mungkin tidak mau membuka `http://127.0.0.1` (proxy sistem/WinINet) -> otomatis jatuh ke unduh; cek log `video: streaming ... through 127.0.0.1` vs `video: the stream gave no picture`. Nyalakan Settings > Window > Diagnostics > Save a log kalau stream tidak jalan.

## Sesi 43B (klip video dari YouTube, ikon Discord, ikon Account)
**[USANG sebagian]** Bagian video (youtube_video, search_videos, clip_score) dibatalkan di Sesi 44B. Ikon Discord (`fx::discord_mark`) dan ikon Account masih berlaku.
- Foto user: video klip Maell Lee "Keadaanku Di Bumi" ada di YouTube biasa tapi player bilang "Not found"; yang ketemu malah "Downloading video N%" bukan streaming. Permintaan: ambil video dari YouTube (bukan YouTube Music); ikon Discord di Settings dibuat mirip logo asli tapi bergaya sama dgn ikon lain; ikon grup Account di Settings = ikon avatar tanpa akun.
- Akar "Not found": `backend::video_for` hanya mencari di YouTube Music (filter Videos + `paired_video`), jadi klip yang tidak terdaftar sebagai music video di YTM dianggap tidak ada. Badge "Not found" = `app.video.none` (`nowplaying::video_badge`).
- [x] `innertube::search_videos` (baru): pencarian youtube.com biasa (klien WEB, `params` "EgIQAQ==" = filter Videos), hasil `Hit {id,title,channel,secs,artist_badge}` dari semua `videoRenderer`; tes `search_parse::reads_a_search_answer`.
- [x] `backend::youtube_video` + `clip_score` + `bare_title` (baru), dipanggil di awal `video_id` (cache `videos` tetap). Query: "<artis> <judul> official music video", lalu "<artis> <judul>" (berhenti kalau skor >= 70). Syarat: judul lagu (tanpa kurung) ada di judul video; artis ada di judul/nama channel/badge artis; bukan channel "- Topic"; tanpa kata cover/karaoke/live/remix/slowed/dll (kata utuh, kecuali judul lagu sendiri memuatnya); durasi video tidak > lagu+120 dtk atau < lagu-30 dtk. Skor: official/music video/MV naik, channel artis naik, lyric/audio turun (masih boleh kalau tak ada yang lebih baik). Jika youtube.com tidak punya yang cocok / error -> jatuh ke cara lama (`video_for`, YTM) sebagai cadangan terakhir. Lagu yang sudah berupa video (`track.music_video`) tetap memakai id-nya sendiri.
- [ ] "Downloading video N%": itu jalur cadangan `motion::save` (stream lewat relay loopback gagal / tak ada frame dalam 25 dtk, lalu klip diunduh utuh). Penyebab di PC user BELUM diketahui (tak bisa diuji di sini; relay, probe 206, patch edit-list dan decode MF sudah ada dan terbaca wajar). Perubahan sesi ini TIDAK menyentuh jalur itu. Jika masih "Downloading", minta log app dengan baris `video:` (mis. "the clip's server answered ...", "the stream gave no picture in 25 s", "the stream gave no picture, so the clip is downloaded instead").
- [x] `fx::discord_mark` (baru): logo Discord digambar sebagai outline tipis (stroke ~0,076 x lebar) + dua mata terisi + senyum, dari proporsi logo asli (kepala controller, dua telinga, dua ekor). Dipakai di `pages::section_label` untuk grup "Discord" dan "Discord card" (disc 28 px, mark lebar 16,5). Pratinjau geometri: `discord-icon-preview.png`.
- [x] Ikon Account/avatar (arah DIBALIK atas koreksi user): sumbernya ikon Settings, bukan avatar. Grup "Account" kembali memakai `icon::CIRCLE_USER` bawaan (tanpa kode khusus). `fx::avatar` tanpa foto/akun sekarang menggambar disc `glass(0.09)` + glyph `icon::CIRCLE_USER` (ukuran = lebar x 15/28, persis proporsi tile Settings) lewat `widgets::icon_at`. `person_mark` dihapus. Grup "You" tidak diubah.
- [x] `seven.patch` dibuat ulang; `git apply --check` + apply ke `base-src.zip` bersih, `src/` dan `assets/` identik dengan pohon kerja. `build.yml` tidak berubah.
- [ ] Belum dikompil (sandbox tanpa cargo). Risiko kecil: `Shape::closed_line/line` dgn `Stroke`, `str::find([char;2])`, closure `is_none_or(|(b, _)| ..)` di `youtube_video`. Kalau build gagal, kirim lognya.
- [ ] Risiko perilaku: klip dengan judul video yang tidak memuat judul lagu persis (transliterasi/singkatan) tetap "Not found"; "live"/"acoustic"/"remix" sengaja ditolak sebagai gambar lagu studio.

## Sesi 44B (semua pemutaran video dikembalikan ke original)
**[BERLAKU]** Ini keadaan video sekarang.
- Permintaan user: setelah membaca log (ytm-rs.log) user minta SEMUA yang berkaitan dengan pemutaran video dikembalikan persis seperti original (`base-src.zip`), buang semua modifikasi Claude khusus pemutaran video. Ikon Discord dan avatar/Account tetap.
- Temuan log sebelum dibatalkan (untuk referensi bila fitur streaming dicoba lagi): streaming relay sebenarnya jalan (frame pertama 6-16 dtk), tapi `Video::step` menganggap klip "ketinggalan" (>1,5 dtk dari lagu karena latensi buka) lalu restart tiap kali (`Step::Again`, relay baru tiap restart), 3x lalu `Step::End` -> `none` -> badge "Not found"; unduhan penuh yang selesai diputar dari `at` lama -> kedip-kedip. Penyebab: latensi buka klip > toleransi 1,5 dtk. Ide perbaikan yang sempat dibuat lalu dibatalkan: `Motion.target` (posisi lagu dalam klip, diisi UI tiap frame) dibaca `play_once` untuk catch-up dengan membuang frame, bukan restart.
- [x] `motion.rs` dan `innertube.rs`: dikembalikan utuh ke original (byte-identik; `cmp` sama). Hilang: relay streaming loopback (`relay/probe/piece/accept/connection`), `download_progress`, `cached_clip`, `set_target`, `innertube::search_videos`.
- [x] `backend.rs`: `video_for`/`video_id` kembali ke original (pencarian YouTube Music Videos + `find_video`); `clip_score`, `bare_title`, `youtube_video` dihapus. Satu hunk tak terkait video tetap (pesan galat "No copy of ... was found").
- [x] `ui/nowplaying.rs`: dihapus `video_badge` ("Finding/Downloading/Not found"), `app.video.failed`, `set_target`; badge kembali "Playing video" dan catatan "No music video for this song on YouTube Music" kembali. Tetap: `app.video_on && !app.clock_mode` (fitur mode jam, bukan pemutaran video).
- [x] `ui/mod.rs`: dihapus `Video.failed`, `Video::progress`; `park`/`missing` kembali ke original.
- [x] Tidak disentuh (bukan pemutaran video): audio/streaming lagu, hi-res, Transfer, lirik, `cache.rs` (hanya menghitung folder cache), teks pengaturan "HD music videos".
- [x] Ikon Discord (`fx::discord_mark`) dan avatar tanpa akun = ikon `CIRCLE_USER` Settings tetap seperti sesi 43.
- [x] `seven.patch` dibuat ulang; apply ke `base-src.zip` bersih, `src/` identik dengan pohon kerja. Belum dikompil (tidak ada cargo di sandbox).
- Konsekuensi: perilaku video kembali seperti original (klip diunduh utuh dulu baru tampil, pencarian hanya YouTube Music, bisa "No music video").

## Sesi 45B (update dari dalam app, Play/Pause carousel, header Settings menempel)
- Temuan: app SUDAH punya updater (`update.rs`: cek, unduh dgn persen, `swap_exe`, pill "Restart to update" di sidebar/tabbar, dialog `notes::dialog` "UPDATE READY", kartu "Updated to X" `whats_new`), tapi dimatikan: `updatable()` selalu false, `whats_new` dipaksa None, tak ada tombol di Settings, dan alamat rilis menunjuk repo upstream (`jackychan4891/BitChord-PC-Official`).
- [x] `update.rs`: 4 alamat GitHub -> placeholder `OWNER/REPO` (diganti saat build oleh workflow dgn `$GITHUB_REPOSITORY`). `in_place()` (Windows selalu true, lainnya hanya portable): update menukar exe di tempat. Asset Windows = `Seven-windows.zip` (zip rilis workflow), exe di dalam zip = `Seven.exe` (`unzip_exe`). `asset_name`, `run`, `run_installer`, `clean_portable` memakai `in_place()`. Tidak perlu `portable.txt` (supaya lokasi data tidak berubah).
- [x] `ui/mod.rs`: `updatable()` = `in_place() || installed()`; `whats_new` dipulihkan ke logika original (`last_version` lebih lama dari versi sekarang -> kartu muncul, catatan dari `Updater::notes` repo sendiri). Cek otomatis: 8 dtk setelah buka lalu tiap 6 jam (`integrations::tick_updates`); bila Ready -> dialog "UPDATE READY" + catatan rilis + "Restart to update"/"Later".
- [x] `pages.rs`: grup baru Settings "Updates" (`settings_updates`, sebelum About Seven): baris "Check for updates" (status Idle/Checking/UpToDate/Downloading %/Ready/Failed; tombol "Check now" atau "Restart to update") dan "What's new" (tombol "Read" membuka dialog catatan versi berjalan). Ikon bagian: `icon::DOWNLOAD`.
- [x] `hero.rs`: tombol carousel Home pada slide lagu yang sedang dimuat (`on_the_loaded_song`) menampilkan Pause saat main dan Play saat tidak, klik = `Action::TogglePlay` (bukan memutar ulang). Slide lain tetap "Play" -> `Action::Play`.
- [x] `pages.rs`: judul "Settings" + kotak "Search settings" dipindah ke `settings_head`, digambar DI ATAS ScrollArea (pola `search_head`), jadi tetap saat scroll; `settings_body` tak lagi menggambarnya; tombol profil memakai `panel_top` agar sebaris dgn judul. Head tidak tampil saat `jam_open`.
- [x] `.github/workflows/build.yml`: langkah baru setelah Apply patch: ganti `OWNER/REPO` dgn `$GITHUB_REPOSITORY` di `src/update.rs`, dan bila ref = tag `vX.Y.Z` set versi di `Cargo.toml` + entri `bitchord` di `Cargo.lock` (sed diuji lokal). Rilis memakai `RELEASE_NOTES.md` di repo (bila ada) sebagai catatan = isi "What's new" di app; kalau tak ada, `--generate-notes`.
- [x] `RELEASE_NOTES.md` (baru, di root repo) berisi catatan rilis ini; Claude mengganti isinya tiap rilis baru (format: `## Judul`, `- butir`).
- [x] `seven.patch` dibuat ulang; apply ke `base-src.zip` bersih, `src/` identik. Belum dikompil (tak ada cargo).
- Langkah user: unggah `seven.patch`, `build.yml` (ke `.github/workflows/`), `RELEASE_NOTES.md` -> commit -> buat rilis/tag baru (mis. `v2.2.0`; harus lebih tinggi dari versi sebelumnya) -> unduh `Seven-windows.zip` SEKALI secara manual (build lama belum punya updater) -> sejak itu cukup Settings > Updates > Check now. Repo harus publik (API rilis dibaca tanpa login).
- [ ] Belum diuji di PC: sandbox tanpa Windows/cargo. Risiko: `Ui::cursor()` di `pages.rs`, posisi tombol profil di Settings, lebar kolom `settings_head` vs isi di bawahnya (dihitung sama: lebar tersedia - 48, maks 920).
- [x] (lanjutan sesi 45) `build.yml`: setelah `gh release create`/`upload` ditambah `gh release edit --notes-file mine/RELEASE_NOTES.md` bila file ada, supaya rilis yang dibuat manual lewat situs (tag+release sekaligus) tetap memakai RELEASE_NOTES.md sebagai "What's new". Urutan benar: commit patch/notes/workflow dulu, baru buat tag; build yang dipicu tag itulah yang melampirkan `Seven-windows.zip` ke rilis.

## Sesi 46B (catatan "Check for updates" di bawah logo; tes update pertama)
**[USANG sebagian]** Teks di bawah logo ditulis ulang di Sesi 46C (nomor versi, bukan "Check for updates").
- Status: user sudah membuat rilis v2.2.0 lewat situs GitHub (repo `sevenoct/Seven-Music`), build tag hijau, `Seven-windows.zip` terpasang dan jalan di PC. Minta teks kecil "check for updates" di bawah logo pojok kiri bawah untuk mengetes update di dalam app.
- [x] `ui/tabbar.rs`: `update_note` (baru, dipanggil di `show` setelah `logo`): teks kecil 9,5 pt dua baris di bawah logo, lebar rail (64). Status: Idle "Check for / updates", Checking "Checking…", UpToDate "Up to date", Downloading "Downloading / N%", Ready "Restart to / update" (warna aksen), Failed "Check failed / Tap to retry". Tap: Ready -> `restart_to_update`; Idle/UpToDate/Failed -> `Updater::check()`; Checking/Downloading -> tak melakukan apa-apa. Logo dinaikkan (pusat bottom-60, tinggi 40) agar muat; area teks pusat bottom-26, tinggi 26 (klik logo tidak tumpang tindih).
- [x] `RELEASE_NOTES.md` diganti catatan untuk rilis ini. `seven.patch` dibuat ulang; apply bersih ke `base-src.zip`, `src/` identik. Belum dikompil.
- Cara tes: unggah `seven.patch` + `RELEASE_NOTES.md` -> commit -> tunggu build hijau -> rilis tag `v2.2.1` -> tunggu build tag hijau (asset `Seven-windows.zip` muncul) -> di app v2.2.0: Settings > Updates > Check now (atau tunggu cek otomatis) -> dialog "Update ready" + catatan -> Restart to update -> app terbuka sebagai 2.2.1 dengan catatan kecil di bawah logo dan kartu "Updated to 2.2.1".
- [ ] Belum diuji di PC: lebar teks dua baris di rail 64 px, posisi logo setelah dinaikkan.


## Sesi 46C (catatan versi di bawah logo + notif update; dulu bertanda "Sesi 43")
- Permintaan: tulisan kecil di bawah logo kiri-bawah = nomor versi saat didiamkan; kalau ditekan -> "Checking…" -> hasil (mis. "Up to date") sebentar -> kembali ke nomor versi. Tanya juga: sudah ada notif otomatis saat ada versi baru + What's new? Kalau belum, tambahkan.
- Temuan: fitur notif SUDAH ADA (`update.rs` + `integrations::tick_updates`): cek 8 dtk setelah buka lalu tiap 6 jam, unduh otomatis di background, begitu siap muncul dialog modal (`notes::dialog`) berisi catatan rilis (What's new, dari `RELEASE_NOTES.md` via build.yml), tombol "Restart to update" / "Later"; plus pil "Restart to update to X" di `tabbar::cards`; setelah update, kartu "Updated to X" (`notes::card`). Tidak ada fitur baru yang perlu ditambah.
- [x] `tabbar::update_note` ditulis ulang: idle = `v{current_version}` (satu baris, 10,5pt). Tap -> `u.check()` + catat waktu tap di ctx data (`update-note-tap`). Tampil "Checking…" (minimal 0,8 dtk walau cek kilat), lalu "Up to date" / "Check failed" selama 2,5 dtk (`update-note-done`), lalu kembali ke versi. Cek otomatis di background TIDAK mengubah teks (tetap versi). "Downloading N%" dan "Restart to update" (aksen, tap = restart) tetap tampil menggantikan versi. Tooltip hover "Check for updates".
- [x] `notes.rs` dialog: label "UPDATE READY" -> "NEW VERSION AVAILABLE"; kalimat bawah diperbaiki karena salah ("installs when you close the app" padahal tidak ada install saat tutup, hanya lewat Restart) -> "You're on X. The new version is downloaded. Restart to install it."
- [x] `RELEASE_NOTES.md` diganti sesuai perilaku baru (isi = What's new rilis berikutnya).
- [x] `seven.patch` baru: `git apply --check` bersih ke `base-src.zip`; diff vs patch lama hanya `tabbar.rs` + `notes.rs`.
- [ ] Belum dikompil (sandbox tanpa cargo). Risiko kecil: `ctx.data_mut(|d| d.insert_temp/remove_temp)`, `Response::on_hover_text` sesudah `on_hover_cursor`.
- Cara pakai versi: nomor versi = tag git rilis (build.yml menulis ke Cargo.toml saat tag `vX.Y.Z`). Build biasa tanpa tag menampilkan versi Cargo.toml (2.1.0). Untuk uji notif: buat rilis tag lebih tinggi (mis. v2.2.1) di GitHub; app versi lama akan mengunduhnya & memunculkan dialog.

- [x] (Sesi 43, revisi) User: tekan Check for updates di Settings langsung "Downloading", harusnya muncul notif versi baru + What's new dulu. Sebab: dialog baru muncul saat state Ready (setelah unduh). Sekarang `integrations::tick_updates` memunculkan dialog begitu state Downloading/Ready (sekali per sesi, `update_announced`); `notes::dialog` membaca state langsung: saat Downloading tampil "Downloading the new version… N%" + tombol Later; saat Ready muncul "Restart to update". Patch lolos `git apply --check`; belum dikompil.
- [x] (Sesi 43, revisi 2) Permintaan: auto CHECK tetap, auto DOWNLOAD jadi opsi di Settings > Updates, "Auto updates", default MATI. Implementasi: `update::State::Available{version}` (baru), `Updater.auto` (AtomicBool, `set_auto`, diset tiap tick dari `app.auto_updates`) + `Pending` (release yang ditemukan); `run()` -> kalau auto mati simpan Pending dan kembalikan Available; `fetch()` = bagian unduh lama; `Updater::download()` mulai unduh dari Available. `app.auto_updates` (key `auto_updates`, default mati). Dialog notif tampil begitu Available/Downloading/Ready: Available = tombol "Download" + "Later", Downloading = persen, Ready = "Restart to update". Tulisan di bawah logo: Available = "Update available" (aksen), tap membuka dialog. Settings: baris "Download" saat Available + toggle "Auto updates". Cek ulang 6 jam tidak jalan saat Available/Downloading/Ready. `git apply --check` bersih; belum dikompil. Risiko: `Updater::fetch` (async, `reqwest::Client` param), match State di `tabbar::update_note`.
- [x] (Sesi 43, revisi 3) Default "Auto updates" diubah jadi HIDUP (`get("auto_updates").is_none_or(|v| v == "1")`); pengguna yang sudah menyimpan nilai tetap memakai nilainya. Teks Settings dan RELEASE_NOTES disesuaikan. `git apply --check` bersih; belum dikompil.
- [x] (Sesi 43, revisi 4) Permintaan: dialog What's new muncul (a) tiap selesai check, manual maupun otomatis, dengan tombol "Update now" + "Later"; (b) sekali lagi saat pertama masuk setelah update (restart to update), tanpa tombol update (hanya Close).
  - (a) `integrations::tick_updates`: `update_announced` kini `Option<String>` (versi terakhir yang diumumkan; sekali per versi); dialog muncul saat state Available/Downloading/Ready. `notes::dialog`: tombol "Update now" + "Later" (Available/Ready/Downloading-tanpa-antrean). Update now: Available -> `download()` + `app.restart_when_ready = true`; Downloading -> flag saja; Ready -> restart langsung. Saat antre, teks "Downloading… N%. Seven restarts when it's done." dan hanya tombol Later (membatalkan antrean). `tick_updates` merestart otomatis begitu Ready dan flag aktif; flag dibatalkan jika Failed/UpToDate.
  - (b) `notes::card` (kartu pojok lama) diganti: bila `app.whats_new` ada dan catatan rilis sudah terambil, membuka `NotesDialog{ready:false}` (label WHAT'S NEW, tombol Close). Menunggu jika dialog lain sedang terbuka. Kartu "Updated to X" lama dihapus.
  - Tombol "Restart to update" di tulisan bawah logo dan Settings tetap.
  - `git apply --check` bersih; belum dikompil. Risiko: borrow di `notes::dialog` (`app.updater` + `app.restart_when_ready`), pola `State::Ready { .. } if self.restart_when_ready`.
- [x] (Sesi 43, revisi 5) Setelah update (launch pertama versi baru) kembali memakai kartu pojok LAMA "Updated to X" (ringkasan poin, "See all notes", "Got it"), bukan dialog modal; `notes::card` dikembalikan persis seperti aslinya. Dialog modal baru hanya untuk notif update (Update now / Later). RELEASE_NOTES disesuaikan. `git apply --check` bersih; belum dikompil.

## Sesi 57 (5 fitur: progres unduhan, riwayat versi, geser pin, bantuan shortcut, retry online)
Basis: `seven.patch` sesi 56 + perubahan ini -> `git add -A && git diff --cached --binary HEAD` ke `base-src.zip`. `git apply --check` ke base bersih lolos, hasil identik dengan work tree. `build.yml` tidak berubah. Cek sintaks `rustfmt --edition 2024` lolos di semua file yang diubah. BELUM dikompil (sandbox tanpa akses crate registry).
- Permintaan: (1) bar progres di dialog update + "Update available" berdenyut, (2) riwayat versi di Settings, (3) pin di sidebar bisa digeser untuk mengurutkan, (4) layar bantuan shortcut (`?`), (5) retry otomatis saat online + tombol Retry di notice offline.
- [x] (1) `update::State::Downloading` kini `{ version, percent, got, total }` (byte). `fetch()` melapor tiap persen ATAU tiap 128 KB. `notes::download_bar`: garis 4 px, isi aksen di-ease 0,3 dtk, di bawahnya "12 MB of 40 MB" + persen kanan (ukuran tak diketahui = segmen bergeser + hanya byte). Muncul di dialog "New version available" saat Downloading; teks sub dialog tak lagi memuat persen (sudah di bar). `tabbar::update_note`: state Available berdenyut (alpha aksen 0,62 - 1,0, periode 2,4 dtk, repaint tiap 40 ms hanya saat Available).
- [x] (2) `update::Updater::history()` (fetch `releases?per_page=20`, tanpa draft, maks 8, di thread; cache `History::{Loading,Ready,Failed}`), `reload_history()`, `Release{version,date,body}`, `pretty_date` ("Nov 24, 2026", ada tes). Isi catatan juga mengisi cache `notes`. `notes::history` = modal "VERSION HISTORY / Recent releases", tiap rilis: "Seven X" + tag "Installed"/"Newer" + tanggal kanan + catatan; Failed -> tombol "Try again". `App::history_open`; Settings > Updates baris baru "Version history" (tombol "Show") setelah "What's new".
- [x] (3) `tabbar.rs`: semua baris daftar rail bisa digeser: grup 0 = pin (playlist/album/artis, `app.pins`), grup 1 = lagu pin (`app.pin_songs`), grup 2 = playlist biasa (`app.playlist_order`). Urutan hanya berubah di dalam grupnya (tidak lintas grup). `Carry`, `carry_row` (baris yang dibawa mengikuti kursor, baris di antaranya bergeser ROW dgn anim 0,16 dtk, anim dikunci per identitas baris + posisi relatif ke atas grup supaya mulus setelah drop), `lift_shadow`, `move_item` (ada tes). Tepi rail menggulung otomatis saat membawa baris. Disimpan lewat `save()` yang sudah ada (pins, pin_songs, playlist_order). Klik tetap membuka; menarik melewati ambang drag egui yang mengangkat baris.
- [x] (4) `src/ui/help.rs` (baru, `mod help;`): modal kaca OLED (#131313 alpha 238, rim putih tipis, radius 24), judul "Keyboard shortcuts", dua kolom (Playback + Go to | Now playing + Help) atau satu kolom bila lebar < 560. Baris = label `Info` + keycap (`pages::keycap` jadi `pub(super)`) dari binding AKTIF (`app.keys`), jadi ikut perubahan user. Tes: tiap `Cmd` ada di tepat satu grup. Pemicu: `actions::shortcuts` mendeteksi `Event::Text("?")` (karakter, jadi jalan di layout apa pun), tidak saat mengetik / `egui_wants_keyboard_input` / mini player; tekan lagi = tutup; selama kartu terbuka tombol lain diabaikan (Esc hanya menutup kartu, bukan now playing). `App::help_open`.
- [x] (5) `offline.rs`: tombol "Retry" (tombol ketiga di notice; lebar tombol lain dihitung dari lebar kartu, font 13,5 bila kartu < 470). Watcher tidur per 100 ms dan dipotong flag `retry`; `Net.checks` (hitungan pengecekan selesai) + `looking` -> tombol menampilkan "Checking…" sampai pengecekan sesudah tekan selesai (maks 8 dtk). Saat offline -> online: `App::reconnected()` (di `mod.rs`): bila di Home atau `load_failed` -> `refresh()`; bila bukan di Home dan feed Home belum ada -> `Req::Home(None)` di belakang layar. Jaringan sering belum siap: `reload_again` mengecek lagi 4 dtk lalu tiap 5 dtk (maks 3x) selama Home belum termuat / halaman gagal; berhenti bila offline lagi.
- [x] `RELEASE_NOTES.md` diganti catatan 5 fitur ini (Inggris).
- [ ] Belum dikompil. Risiko kompilasi: `Ui::scroll_with_delta` di `tabbar::bar`, `Rect::from_x_y_ranges(..=, ..)` di `notes::download_bar`, `ui.columns(2, |cols| ..)` di `help.rs`, pola `Some(State::Downloading { got, total, .. }) = &live` dalam let-chain di `notes::dialog`.
- [ ] Risiko perilaku: drag di rail memakai ambang drag egui (klik cepat tetap buka); refresh Home saat online kembali mengganti feed/carousel yang sedang tampil; `?` di keyboard dengan `?` tanpa event Text (jarang) tidak terdeteksi.
- [ ] Belum diuji di PC (sandbox tanpa Windows/cargo). Cara tes: unggah `seven.patch` + `RELEASE_NOTES.md` -> commit -> build hijau -> rilis tag `v2.2.3` (versi untuk perubahan sesi 57; harus lebih tinggi dari rilis sebelumnya) -> di app lama Settings > Updates > Check now -> lihat bar di dialog.
- [x] (revisi) Kartu bantuan juga terbuka dengan tombol `/` TANPA Shift (`actions::shortcuts` menerima `Event::Text` "?" atau "/"); teks subjudul kartu dan RELEASE_NOTES disesuaikan. Tag rilis: `v2.2.3`. Belum dikompil.
- [x] (revisi 2) `tabbar::update_note`: tap pada nomor versi yang hasilnya "Up to date" membuka dialog What's new versi berjalan (`NotesDialog{version: current_version(), ready:false}`), sekali per tap (saat hasil pertama kali terbaca). Cek otomatis di background tidak membukanya. RELEASE_NOTES ditambah satu butir. Belum dikompil.
- [x] (revisi 3) Sama untuk Settings > Updates > "Check now": `pages::settings_updates` mencatat waktu tekan (ctx temp `settings-check-pressed`); bila state jadi UpToDate dalam 15 dtk, `notes_dialog` membuka What's new versi berjalan (sekali); state lain / kadaluarsa menghapus catatan. Cek otomatis tidak memicu. Belum dikompil.
- [x] (revisi 4, koreksi revisi 2-3) Yang muncul saat tap versi di bawah logo / "Check now" berhasil "Up to date" BUKAN dialog besar, melainkan kartu pojok kanan-bawah yang sama dengan setelah update ("Updated to X", tombol "See all notes" + "Got it", `notes::card`): kode kini mengisi `app.whats_new = Some(current_version())` (bukan `notes_dialog`). Kartu menunggu catatan terambil; "See all notes" membuka dialog besar. RELEASE_NOTES disesuaikan. Belum dikompil.
- [x] (revisi 5, rapikan) Logika "Up to date -> kartu What's new" kini SATU tempat saja (`tabbar::update_note`), tidak diduplikasi. `tabbar::check_pressed(ctx)` (baru, pub) mencatat tekan manual; dipakai tap di bawah logo DAN tombol "Check now" di Settings. Blok terpisah di `pages::settings_updates` dihapus. Konsekuensi: catatan di bawah logo ikut menampilkan "Checking…"/"Up to date" saat Check now ditekan; tidak jalan bila jendela terlalu pendek untuk rail. Belum dikompil.

## Sesi 58 (bug visual: garis bawah carousel + L/Q harus bisa menumpuk)
Basis: `seven.patch` sesi 57 + perubahan ini -> `git diff --binary <base> HEAD` ke `base-src.zip`. `git apply --check` ke base bersih lolos, hasil identik dgn work tree. `build.yml` tidak berubah. Belum dikompil (sandbox tanpa cargo/rustfmt). Video bug dari user TIDAK ikut terlampir; diagnosis dari deskripsi + baca kode.
- Permintaan: (1) carousel Home: saat slide (otomatis/manual) muncul garis kotak di tepi bawah kartu; harusnya hanya fade hitam mulus seperti saat diam. (2) L (lirik) lalu Q (Up next): ada glitch visual; user mau keduanya bisa terbuka bersamaan (menumpuk), tidak saling menutup, seperti BitChord asli.
- [x] (1) Akar: `hero::layer` menggambar gambar + shade + fade-ke-warna-halaman di satu child dgn `multiply_opacity(alpha)`. Saat dissolve alpha < 1, jadi fade di kaki kartu ikut transparan dan cover/shade di bawahnya bocor di tepi bawah (garis kotak). Fix: `layer` dipecah jadi `backdrop` (gambar/gradient + shade, per alpha), `foot_fade` (gradient transparan -> `end`, digambar SEKALI opak, tinggi sampai bottom+1px), `foreground` (cover + kata + stroke, per alpha). Urutan gambar di `hero::show`: backdrop slide lama (alpha 1, tidak ikut memudar), backdrop slide baru (alpha f), `foot_fade`, foreground lama (1-f), foreground baru (f). Efek samping bagus: gambar crossfade tanpa "dip" ke warna halaman.
- [x] (2) Akar: Kode Seven menambahkan saling-tutup: L menutup queue (`queue_open=false`), Q/tombol Up next menutup lirik (`lyrics_open=false`), `Action::ViewQueue` juga. Asli BitChord: L menutup queue, tapi Q tidak menutup lirik. Sekarang KEDUANYA independen: hapus semua penutupan silang di `actions.rs` (Cmd::Lyrics, Cmd::Queue, Action::ViewQueue) dan `shell.rs` (tombol Up next + Lyrics di player bar). Dua `Panel::right` ("queue" paling kanan, "lyrics" di kirinya) sudah mendukung tampil bersamaan. Tidak diubah: Search (Ctrl+F) masih menutup lirik; Q saat Now Playing terbuka tetap toggle tab.
- [ ] Belum dikompil/diuji di PC. Risiko: nama `foot_fade(ui: &Ui, ...)` dipanggil dari blok `ui.is_rect_visible(card)` (reborrow &mut -> &); jika glitch Q+L masih ada setelah ini, kirim video lagi (kemungkinan penyebab lain: lebar drawer 2x380 px pada jendela sempit, `lyrics_drawer` header memakai `right_gap`).
- Cara tes: unggah `seven.patch` + `RELEASE_NOTES.md` -> commit -> build hijau -> rilis tag baru (mis. `v2.2.4`, lebih tinggi dari rilis sebelumnya) -> Settings > Updates > Check now.
- [x] (sesi 58, setelah video user terlampir: VID_20261128_210323 = carousel, VID_20261128_210217 = L/Q) Diagnosis dikonfirmasi dari frame video. Carousel: saat dissolve seluruh kartu meredup (dip ke warna halaman) + tepi bawah kartu terlihat keras -> sudah tertutup oleh fix `backdrop`/`foot_fade`/`foreground`. L/Q: ada akar KEDUA yang tidak terlihat dari kode saja: `Panel::right("queue"/"lyrics")` memakai `exact_size(380*q)` saat animasi buka/tutup, isi drawer di-layout selebar panel saat itu (header lyrics memakai `.max(260.0)`), tanpa clip, jadi teks tumpah ke halaman/drawer lain (judul lagu dan "Up Next" muncul berulang/tumpang tindih). Fix: `mod.rs::drawer_body(ui, q, add)` (baru, konstanta `DRAWER_BODY_W` = 352): isi drawer selalu di-layout selebar penuh dari tepi kiri panel, di-clip ke rect panel (inner expand margin 14/16), alpha ikut `q`. Dipakai di kedua `Panel::right`. `git apply --check` bersih, identik. Belum dikompil.

## Sesi 58b (flicker saat launch + morph ucapan Home -> "Home")
**[Bagian flicker DICABUT di Sesi 58h: `preset_fix_flicker` bikin app Not responding. Bagian morph BERLAKU.]**
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi: `git diff --binary <base> HEAD`, `git apply --check` bersih, identik). Belum dikompil.
- Keluhan: tiap launch app lag sebentar lalu layar berkedip; user mengira Fix flicker sempat aktif lalu dimatikan (seharusnya default mati).
- Temuan: `FIX_FLICKER` (static AtomicBool di `titlebar.rs`) mulai `false` dan baru disalin dari setelan tersimpan di frame pertama (`mod.rs: titlebar::set_fix_flicker(self.fix_flicker)`), padahal window sudah dibuat maximize (WM_GETMINMAXINFO / WM_NCCALCSIZE memakai `overscan()` yang membaca static itu). Jika setelan tersimpan = ON, frame pertama memanggil `frame::relayout()` -> `SetWindowPos(SWP_FRAMECHANGED)` pada window yang sudah tampil = stall + kedip. Default kode = OFF (`get("fix_flicker") == "1"`), jadi bila user tidak pernah menyalakan, penyebab kedip launch ada di tempat lain (belum dibuktikan: kandidat lain `frame::init` yang juga memanggil SetWindowPos FRAMECHANGED, restore maximize oleh eframe).
- [x] Fix: `titlebar::preset_fix_flicker(on)` (store tanpa relayout), re-export di `ui/mod.rs`, dipanggil di `main.rs` tepat setelah `guard_settings`, membaca `app.ron` (`HashMap<String,String>` ron) kunci `fix_flicker`. Jadi static benar sejak pesan Windows pertama; tidak ada koreksi resize di frame pertama.
- [ ] Minta user cek Settings > Window > Fix flicker (harus OFF) dan, bila masih kedip saat launch, aktifkan Diagnostics log dan kirim log / video baru.
- [x] Morph: sebelumnya ucapan digambar di `hero.rs` (ikut scroll lalu hilang) dan "Home" muncul terpisah di `fx::pinned_head` (fade mulai scroll 40..110). Sekarang `hero.rs` TIDAK menggambar judul; ia menyimpan `(title, x, top, cumulative_pass_nr)` di `ctx.data` kunci `"home-greet"`. `fx::pinned_head` (Page::Home) menggambar: ucapan ikut naik sampai sejajar (top = max(top_hero, inner.top+13)), mengecil 34->30, alpha turun (smoothstep m 0..0.6), sementara "Home" (bold 30, di `inner.top+30`) naik dan menebal (smoothstep m 0.4..1). `m = ease_in_out(scroll_y/90)`; scrim (fade di bawah) mulai scroll 20..80. Entri `home-greet` dipakai hanya jika `pass_nr` sama dengan pass sekarang (saat skeleton loading tidak ada ucapan, sama seperti dulu). Baris tanggal/jam tetap digambar hero dan ikut scroll.
- Catatan tuning: angka 90 px (jarak morph), 34->30 (ukuran), 13 px (offset stuck) mudah diubah di `fx.rs`.

## Sesi 58c (kartu shortcut ? / "/" dirapikan + tombol tutup; update bisa di-minimize)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih, identik). Belum dikompil. Foto user: kartu "Keyboard shortcuts" dengan keycap kolom kiri menempel ke label kolom kanan ("Space" di samping "Lyrics"), keycap kolom kanan jauh di tepi.
- [x] `ui/help.rs`: `row` sekarang menaruh keycap tepat setelah kolom nama terpanjang (`KEY_GAP` 20 px) via `label_width()` per kolom + `caps_width()`; helper baru `pages::keycap_width`. Tombol tutup kecil (ikon X, hover lingkaran) di kanan atas kartu (`shortcut-help-close`); tutup juga lewat klik di mana saja (`pointer.any_click()`), Esc (`modal.should_close()`), dan ? atau / lagi (logika lama di `actions.rs::shortcuts`, tidak diubah). Teks bantuan ditambah "a click anywhere closes it too".
- [x] Update minimize: `App.update_mini: bool` (mod.rs). `notes::dialog`: saat `d.ready && downloading` ada pil "Minimize" (paling kiri di footer). Minimize -> `notes_dialog=None`, `restart_when_ready=false` (sengaja: tidak restart sendiri saat app dipakai), `update_mini=true`. `notes::mini()` (baru, dipanggil setelah `notes::dialog` di `mod.rs`): kartu kecil `Area` Foreground, pivot kanan-bawah di `(right-20, bottom-112)` (di atas player bar), lebar 268, judul "Updating to Seven X" + tanda expand (membuka dialog lagi) + `download_bar`; saat `State::Ready` judulnya "Seven X is ready" + tombol Restart/Later. Otomatis hilang bila state bukan Downloading/Ready (Failed, UpToDate). Download tidak pernah berhenti oleh minimize; ia jalan di `Updater` thread.
- [ ] Belum dites: letak kartu mini bila drawer Lyrics/Up next terbuka (ia menimpa bagian kanan, Foreground), dan apakah `Modal` help menelan klik pertama setelah dibuka.

## Sesi 58d (pertanyaan: update yang sudah di-download dipasang otomatis saat app ditutup setelah "Later"?)
Tidak ada perubahan kode. Temuan dari kode: instalasi hanya jalan bila `restart_for_update` true (set oleh `restart_to_update`, dari Update now / Restart / tombol update di tab bar). `mod.rs` on_exit: "A downloaded update installs only when the user restarted for it". Installer yang sudah di-download tetap ada di `Updater.dir`; saat launch, `check()` memanggil `fetch()` yang tidak download ulang bila file ada dan ukurannya cocok -> langsung `State::Ready`; `update_announced` tidak disimpan antar sesi, jadi dialog muncul lagi.
- Ide user: install otomatis saat keluar setelah Later. Penilaian: berisiko (Windows: installer detached dengan `ping -n 3` lalu /VERYSILENT; buka-ulang cepat bentrok, shutdown/log off bisa memotong installer, UAC di Program Files, interaksi dengan `restart_app && !update_ready`). Bila dibuat: opsi Settings default OFF, tanpa relaunch, lewati saat sesi berakhir, hanya portable (`swap_exe`) / per-user. Disarankan tunggu seluruh patch sesi 58 teruji dulu (belum pernah dikompil).

## Sesi 58e (pertanyaan: bisa rilis otomatis dalam SATU build, tanpa tag manual?)
Tidak ada perubahan kode/workflow; baru jawaban + usulan. `build.yml` sekarang: `on: push`; langkah "Zip for the release" dan "Publish the release" hanya jika `startsWith(github.ref,'refs/tags/v')`; versi di `Cargo.toml`/`Cargo.lock` diambil dari `GITHUB_REF_NAME`; `sed` mengganti `OWNER/REPO` di `src/update.rs` dengan `GITHUB_REPOSITORY`; updater app membaca rilis GitHub repo itu. Karena itu perlu tag manual -> build kedua.
- Usulan (belum ditulis): push ke branch utama yang mengubah `seven.patch` -> job menghitung versi berikutnya dari rilis terakhir (`gh release list`/`gh api`, patch +1), memakainya untuk Cargo.toml/Cargo.lock, lalu setelah build hijau `gh release create vX --target $GITHUB_SHA` dengan notes `RELEASE_NOTES.md` (tag ikut dibuat; tag yang dibuat via GITHUB_TOKEN tidak memicu run baru, jadi tidak ada build ganda). Pertahankan jalur tag manual `v*` sebagai cadangan (jangan sampai branch-push dan tag-push sama-sama merilis). Opsi pemicu: hanya bila `seven.patch` berubah, atau `workflow_dispatch`. Perlu `fetch-depth` cukup untuk cek file yang berubah (`github.event.before`..`sha`).
- Menunggu keputusan user soal aturan pemicu; belum teruji di GitHub Actions.

## Sesi 58f (Settings > Playback > "Match Windows volume")
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih, identik). Belum dikompil (sandbox tanpa cargo); kode API Windows di bawah ditulis dari ingatan API windows-rs 0.62, jadi kalau build merah, cek dulu bagian ini.
- Permintaan user: opsi baru di Settings, default OFF. ON: volume player dan master volume Windows sinkron dua arah (Windows diturunkan -> slider player turun; dinaikkan -> naik; slider player diubah -> Windows ikut). OFF: seperti sekarang (Windows 100% + player 0 = senyap).
- `Cargo.toml`: fitur windows ditambah `Win32_Media_Audio`, `Win32_Media_Audio_Endpoints` (tidak mengubah Cargo.lock).
- Modul baru `src/sysvol.rs` (+ `mod sysvol;` di main.rs): `get() -> Option<f32>` / `set(f32)` lewat `IMMDeviceEnumerator` -> `GetDefaultAudioEndpoint(eRender, eConsole)` -> `Activate::<IAudioEndpointVolume>` -> `Get/SetMasterVolumeLevelScalar`. Endpoint dicari ulang tiap panggilan (ikut ganti perangkat output); `CoInitializeEx` sekali (`Once`). Non-Windows: stub (`None` / no-op).
- `ui/mod.rs`: field `sync_win_volume` (disimpan kunci `sync_win_volume`, default false), `sysvol_seen: Option<(player, windows)>`, `sysvol_polled`. `integrations.rs::sync_windows_volume` dipanggil setelah `tick_updates`: poll tiap 0.25 s (hanya saat ON; `request_repaint_after`), ambang gerak 0.004. Pertama kali ON: player mengambil volume Windows (Windows = master). Lalu: Windows bergerak -> player ikut (menang bila keduanya bergerak); player bergerak -> `sysvol::set`, lalu baca balik nilai Windows (slider Windows bertingkat). `pages.rs`: baris "Match Windows volume" setelah "Logarithmic volume", hanya `cfg(windows)`.
- Perilaku yang perlu diketahui: tombol mute player = volume 0 -> Windows ikut 0; sleep timer fade ikut menurunkan volume Windows lalu mengembalikannya; saat ON aplikasi bangun 4x/detik.
- [ ] Belum dites: kompilasi sysvol.rs; urutan nama konstanta `eRender`/`eConsole`; perilaku saat ganti perangkat output.

## Sesi 58g (terminal "ping" saat Restart to update)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil. Permintaan yang sama dengan sesi 58b/58c (morph ucapan->Home, kartu shortcut, minimize update) ternyata SUDAH ada di patch; yang baru hanya pertanyaan "terminal ping".
- Penyebab: `run_detached` (update.rs) dan `relaunch` (ui/mod.rs) menjalankan `cmd /C "ping -n 3 127.0.0.1 >NUL & ..."` dengan `CREATE_NO_WINDOW | DETACHED_PROCESS`. Menurut dokumentasi Windows, CREATE_NO_WINDOW DIABAIKAN bila bersama DETACHED_PROCESS, jadi cmd tanpa konsol -> `ping` (aplikasi konsol) membuat jendela konsol sendiri = terminal berkedip. `ping` hanya jeda ~2 dtk agar proses lama sempat keluar.
- [x] Hanya `CREATE_NO_WINDOW` (anak proses tetap hidup setelah induk keluar di Windows). `relaunch` memakai `update::run_detached` (kini `pub(crate)`). Jeda ping dipertahankan, tapi tersembunyi.
- [x] `RELEASE_NOTES.md` ditambah satu butir. Belum diuji di PC.

## Sesi 58h (koreksi: perbaikan flicker saat launch DICABUT)
Progress yang user kirim sudah memuat sesi 58b-58f dari chat lain; perbaikan flicker (58b) membuat app "Not responding", jadi dibatalkan. Sisa 58b (morph ucapan -> Home), 58c (kartu shortcut, minimize update), 58f (Match Windows volume), dan perbaikan "ping" (58g) TETAP.
- [x] Dihapus: `titlebar::preset_fix_flicker` + re-export di `ui/mod.rs` + pemanggilan di `main.rs` (setelah `guard_settings`). `FIX_FLICKER` kembali disalin dari setelan di frame pertama seperti sebelum 58b (`set_fix_flicker`). Butir "Smoother start" dihapus dari RELEASE_NOTES.
- `seven.patch` diregenerasi, `git apply --check` bersih ke `base-src.zip`. Belum dikompil. Kedip saat launch BELUM diperbaiki (sengaja, user minta di luar tugas ini).

## Sesi 58i (bersih-bersih kode mati + rapikan file progress)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil.
- [x] Dihapus (tidak ada pemanggil, sebelumnya `#[allow(dead_code)]`): `shell::sidebar` (~350 baris), `shell::sidebar_material`, `shell::sidebar_collapse`, konstanta `SIDEBAR_W`/`RAIL_W`, `shell::rim_shapes`, `fx::wave`, `fx::roomy`, `Cache::refresh`. Hanya fungsi utuh yang dihapus; sintaks tiap file dicek dengan `rustfmt --emit stdout`.
- [x] `shell::frost_textures` DIPERTAHANKAN (dipakai `shell::frost` dari `mini.rs`); hanya `#[allow(dead_code)]` yang basi dibuang.
- [ ] Risiko build: helper kecil yang hanya dipakai `sidebar` bisa jadi unused (hanya warning, tidak ada `deny(warnings)`). Jika build merah, cek impor di `shell.rs` dan `fx.rs`.
- [x] File progress: blok "BACA INI DULU", penanda [USANG] pada sesi video 55/56 & Clock mode & seekbar bergelombang, nomor sesi ganda diberi huruf B/C.

## Sesi 58j (APP BEKU saat launch: deadlock egui, sudah diperbaiki)
Gejala (foto user): app dibuka manual (bukan hanya setelah Restart to update), Home hanya placeholder abu-abu, tidak bisa diklik sama sekali = thread UI beku.
- Penyebab: `hero.rs` (morph ucapan, sesi 58b) memanggil `ctx.cumulative_pass_nr()` DI DALAM closure `ctx.data_mut(|d| ...)`. `data_mut` memegang kunci tulis Context; `cumulative_pass_nr` meminta kunci baca yang sama dari thread yang sama -> deadlock (build release menggantung, debug panik). Terjadi begitu `hero::show` menggambar baris itu.
- [x] Fix: `let pass = ctx.cumulative_pass_nr();` dibaca SEBELUM `data_mut`.
- ATURAN KERAS: jangan pernah memanggil `ctx.*`, `ui.ctx()`, `ui.input`, `theme::anim*`, `ctx.input(...)` dll. di dalam closure `ctx.data(...)`, `ctx.data_mut(...)`, `ctx.memory(...)`, `ctx.input(...)`, `ctx.fonts_mut(...)`. Baca nilainya dulu ke variabel. Seluruh `src/` sudah dipindai (skrip) untuk pola ini; satu-satunya kasus nyata yang tersisa sebelum fix adalah hero.rs:462. Sisanya hanya `fonts_mut` -> `theme::*` yang ada juga di base (aman).
- Dugaan kuat: ini juga penyebab "not responding" yang dulu disalahkan pada `preset_fix_flicker`. Belum dikonfirmasi di PC.

## Sesi 58k (Transfer Spotify TANPA akun: playlist lokal di Seven)
Permintaan user: transfer tanpa login. Spotify publik sudah tanpa login (tempel tautan); yang butuh akun adalah TUJUAN (YouTube Music). Solusi: tujuan baru "Save in Seven" = playlist lokal. Belum dikompil; sintaks tiap file dicek `rustfmt --emit stdout`, `git apply --check` bersih.
- [x] `src/localpl.rs` BARU (`mod localpl;` di main.rs; `localpl::init(data_dir)` di ui/mod.rs setelah `downloads::init`). Penyimpanan global `STORE` (Mutex, lock racun diabaikan) -> `local_playlists.json` di data dir (tulis ke .tmp lalu rename). API: `all()`, `get(id)`, `create(name, tracks) -> id`, `rename`, `delete`, `remove_track`. Satu unit test (`make_rename_remove_delete`).
- [x] `transfer::Dest::Local(String)`. `run()`: gerbang "Sign in first" dilewati untuk Local. `search_song`: fallback pencarian bertanda-akun hanya jika ada akun (kalau tidak, error biasa -> lagu kembali Pending dan dicoba lagi, BUKAN "You were signed out"). `candidates` (review ragu-ragu) memakai pencarian tanpa akun bila belum login. Tahap Saving: `Dest::Local` -> `localpl::create(title, songs)`; `Summary.playlists` berisi id playlist lokal. Nama kosong -> "<nama> from Spotify".
- [x] `Page::LocalPlaylist(String)` (id): `pages.rs::local_playlist` (Play, Shuffle, Delete dua klik, daftar lagu pakai `list(...)` yang sama dengan halaman Local). `tabbar::lit_tab` -> tab 2. Tombol "Open playlist" di layar selesai membuka halaman itu.
- [x] `ui/transfer.rs`: gerbang `!app.logged_in` DIHAPUS; `Setup.local`; `destination()` ditulis ulang: pilihan "Save in Seven" (selalu), "Add to your Liked Music" (login + sumber Liked), "Make a new playlist" (login). Tanpa login, `local` dipaksa true. Saat selesai, `request_library/request_liked` hanya jika login.
- Belum ada: ganti nama playlist lokal di UI (`localpl::rename` sudah ada), hapus lagu satu per satu dari playlist lokal (`remove_track` sudah ada, belum dipasang di menu baris), muncul di rail/pin, ekspor ke file. Lagu diputar streaming dari YouTube Music lewat id-nya (butuh internet).
- Risiko build: `pages.rs::local_playlist` meniru panggilan `list(...)` dari `local()`; jika tanda tangan `Rows`/`ListCtx` berbeda, cek di sana. Jangan menamai variabel `list` (menimpa fungsi `list`).

## Sesi 58l (playlist lokal TIDAK bercampur dengan musik lokal perangkat; dipajang di Library > Playlists)
Permintaan user: playlist tanpa-login jangan digabung dengan lagu lokal device (Page::Local); tempatnya sama dengan playlist akun; jika nanti login, tetap lokal dan TIDAK disinkronkan ke YouTube Music (hanya transfer sesudah login yang ke akun).
- [x] Bagian "Playlists in Seven" dihapus dari halaman Local. `pages.rs::local_playlist_cards()` membuat `Card` (target `Target::Playlist("local-...")`) yang digabung di depan kartu playlist akun pada Library > Playlists (`library()`); saat BELUM login, tab Playlists tetap menampilkan kartu itu di atas ajakan sign in.
- [x] `localpl::is_local(id)` (awalan `local-`). `actions.rs`: `Action::Open(Target::Playlist(id))` lokal -> `Page::LocalPlaylist`; `Action::PlayCollection(Target::Playlist(id), shuffle)` lokal -> memutar lagunya langsung (`self.apply(Play/PlayShuffled)`), tanpa fetch YTM. Tombol kembali/hapus di halaman playlist lokal menuju Library > Playlists.
- Tidak ada kode sinkronisasi ke YouTube Music (sengaja). Login tidak menyentuh `local_playlists.json`.
- Catatan pengguna login: perilaku Transfer tidak berkurang. Beda tampilan: kartu "3 · WHERE SHOULD THEY GO?" kini selalu berisi pilihan (Save in Seven + Make a new playlist [+ Liked Music untuk sumber Liked]); default tetap ke akun (`Setup.local=false`).

## Sesi 58m (kartu sampul petak: tombol titik tiga susah ditekan, klik kanan tidak merespons)
Penyebab: tombol play (tengah) dan titik tiga (kanan bawah) adalah widget `Sense::click()` di atas kartu; widget itu MENELAN klik kanan, jadi `Popup::context_menu(&resp)` pada kartu tidak pernah jalan di atasnya. Target titik tiga cuma `disc+4` (~28-38 px), menu opsinya hanya dipanggil pada frame klik.
- [x] `widgets.rs::card_shape_in`: target titik tiga diperbesar (`(disc+12).max(36)`); `menu_popup(Popup::menu(&m))` dipanggil TIAP frame (seperti baris lagu) + `Popup::context_menu(&m)` agar klik kanan di titik tiga membuka menu yang sama; penjaga klik kartu pakai flag `more_hit` (bukan `more.is_none()`).
- [x] Tombol play kini `Sense::hover()` saja; klik dideteksi dari `resp.clicked()` kartu + `interact_pointer_pos()` di dalam `prect`, sehingga klik kanan jatuh ke menu konteks kartu.
- [x] `menu_up` (menjaga hover kartu saat menu terbuka) juga mengecek `Id::new("__egui::context_menu")`.
- Risiko build/uji: id menu konteks egui `"__egui::context_menu"` berasal dari ingatan, belum diverifikasi (tanpa sumber egui di sandbox). Jika salah, efeknya hanya menu klik-kanan dari titik tiga bisa menutup saat pointer meninggalkan kartu. Belum dikompilasi.

## Sesi 58n (klik kanan titik tiga dobel, playlist hasil transfer otomatis di sidebar, animasi Jump back in)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil (sandbox tanpa cargo/rustfmt).
- [x] Klik kanan pada titik tiga kartu (`widgets.rs::card_shape_in`) muncul dobel karena `Popup::menu(&m)` dan `Popup::context_menu(&m)` dipanggil bersamaan (plus `context_menu(&resp)` milik kartu). Kini SATU jalur: `m.secondary_clicked()` -> `Popup::open_id(ctx, Popup::default_response_id(&m))`, ditampilkan oleh `Popup::menu(&m)` saja. `context_menu(&resp)` kartu dilewati bila `more_right` atau `more_open`. Klik kiri di area titik tiga tetap membuka menu.
- [x] `widgets.rs::more_button` (baris lagu, kartu Jump back in, dll): klik kanan di tombol juga membuka menu yang sama lewat `Popup::open_id` (sebelumnya ditelan tombol).
- [x] KOREKSI: maksud user = playlist hasil import Spotify (tanpa login MAUPUN sesudah login) harus OTOMATIS TERPIN ke sidebar (bukan sebaliknya). `ui/transfer.rs::poll`, saat fase Done: playlist lokal (`localpl::is_local`) langsung di-pin lewat `pin_card` (Card dari `pages::local_playlist_cards()`, kini `pub(super)`); playlist akun masuk `Setup.pin_later` dan di-pin begitu `app.library` memuatnya (dicek tiap frame di `poll`, id dicocokkan tanpa awalan `VL`). Tidak lagi memakai `hidden_playlists`. Tidak ada duplikat: rail sudah menyaring playlist yang ter-pin dari daftar biasa. `pin_later` tidak disimpan; bila app ditutup sebelum library memuat, pin akun tidak terjadi.
- [x] Teks "Save in Seven" -> "Save in app" (pilihan tujuan transfer, label tujuan, "Saved in app" di layar selesai), "Playlist kept in the app, not on YouTube Music" di halaman playlist lokal, dan RELEASE_NOTES.
- [x] `hero.rs::jump_back_in`: tekan = menyusut 4% (bukan 15%), turun 0.16 dtk / naik 0.28 dtk; hover 0.24 dtk; posisi tiap kartu meluncur (`theme::anim` per id lagu, 0.34 dtk) saat urutan berubah.
- Risiko build: `egui::Popup::open_id` dari ingatan (is_id_open/default_response_id sudah dipakai di kode). Jika build merah, cek nama fungsi itu (alternatif `Popup::toggle_id`).
- [x] Playlist lokal ("Save in app") punya opsi "Import to YouTube Music" (label dipendekkan dari "Import this playlist to YouTube Music account" karena menu lebar 226 px): baris di menu titik tiga kartu (`widgets.rs::card_menu_contents`, hanya bila `localpl::is_local(id)`) dan pill di halaman `pages.rs::local_playlist`. `Action::ImportLocalPlaylist(id)` (mod.rs) -> `actions.rs`: belum login -> toast "Sign in to YouTube Music to import this playlist"; login -> `Req::CreatePlaylist { title, video_ids }` (id unik, maks 5.000; jalur yang sama dengan dialog New playlist, jadi `Resp::PlaylistCreated` memuat ulang library dan membuka playlist baru). Playlist lokal TIDAK dihapus; login tidak mengubahnya. Belum dikompil/diuji; lagu lokal memakai id video YouTube Music sehingga bisa langsung ditambahkan.

## Sesi 58o (onboarding pengguna baru, meniru alur Mochy)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil (sandbox tanpa cargo/rustfmt), jadi risiko build ada di modul baru.
- [x] `src/ui/onboarding.rs` BARU (`mod onboarding;`), `App::onboard: Option<onboarding::State>`. Overlay layar penuh (Area `Order::Foreground`, selalu mode gelap, menutup semua klik di belakang; tombol jendela tetap di atas). Urutan seperti rekaman Mochy: Welcome ("Welcome to Seven", klik di mana saja) -> Terms of Use (kotak "I've read all of this and agree" harus dicentang, baru Continue aktif) -> Import (pertanyaan "Bring your music with you": "Yes, import now" menampilkan `transfer::page` LANGSUNG di dalam overlay, bisa tanpa login/dengan login; tombol "Sign in to YouTube Music" bila belum login; "Continue" selalu ada; "Skip for now") -> Profile ("Make it yours": avatar lewat `fx::pick_photo`/`clear_photo`, nama lewat `app.display_name` dengan `pages::settings_field`; "Start listening" menutup alur).
- [x] Hanya untuk install pertama: `App::new` -> `onboard` aktif bila `onboarded != "1"` dan (`onboard_pending == "1"` atau belum ada kunci lama `window/pins/playlist_order/volume/display_name`). Pengguna lama yang update tidak melihatnya. `save()` menulis `onboarded` (1 bila alur selesai) dan `onboard_pending` (1 bila belum selesai, supaya lanjut di peluncuran berikutnya). Dev hook `YTM_ONBOARD=1` memaksa tampil.
- [x] `transfer::breadcrumb` tidak digambar saat onboarding (tidak ada Settings untuk kembali).
- Isi Terms (bahasa Inggris, di `onboarding.rs::TERMS`) adalah DRAFT buatan Claude: GPL-3.0, bukan afiliasi YouTube/Spotify/Google, data disimpan lokal, tanpa garansi, cek update ke GitHub. User perlu membacanya dan menyesuaikan.
- Urutan mengikuti rekaman Mochy (Terms sebelum Import), bukan urutan daftar di chat. Welcome memakai logo Seven (`shell::mark`, putih) di atas tulisan, bukan maskot Mochy; ukurannya menyesuaikan tinggi jendela (64-150 px).
- Risiko build: tidak ada yang dikompil. Cek dulu `onboarding.rs` (borrow `app` di dalam closure `Area::show`, `ui.add_enabled_ui`, `widgets::named` publik) bila merah.
- [x] Sesi 58o lanjutan: gambar maskot diganti logo Seven (`onboarding.rs::welcome` memanggil `shell::mark`, aset `assets/icon/mark.png` yang sama dengan logo di kiri bawah).
- [x] Sesi 58o revisi: onboarding BUKAN layar penuh lagi, melainkan kartu dialog di tengah (maks 860x640, menyusut mengikuti jendela) di atas scrim hitam (alpha 215) yang menelan semua klik; kartu hitam OLED murni (`Color32::BLACK`) dengan garis tepi tipis. Gradien/cahaya aksen bulat di kiri atas DIHAPUS. Tanpa tombol tutup dan tanpa minimize; Welcome maju dengan klik di mana saja pada kartu. Transfer yang disematkan memakai area di dalam kartu.


## Sesi 58p (halaman playlist lokal = halaman playlist akun, import ke YTM, About, onboarding, notif "Picked up")
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil (sandbox tanpa cargo); sintaks hanya dicek hitung kurung kasar.
- [x] `pages.rs::local_playlist` ditulis ulang meniru `collection`: cover wash (`PageArt` dengan key id playlist lokal, `shell::cover_wash`), `fx::note_title`, header cover + judul 42 + "Saved in app" + hitungan lagu/menit, tombol bulat Shuffle / pill Play / Search (`list_search`, `collection_filter`) / More (Download all songs, Start radio, Import to YouTube Music, Delete playlist dua klik), daftar `list(...)`. `tabbar::lit_tab` tidak lagi menyalakan tab Library untuk `Page::LocalPlaylist` (jadi chip Library tidak muncul, sama seperti playlist akun); `fx::pinned_head` juga memasang judul saat gulir; baris pin lokal di rail menyala saat halamannya terbuka; pita fade atas untuk LocalPlaylist dihapus (cover wash sendiri).
- [x] Akar "Couldn't load this page" sesudah import: `Resp::PlaylistCreated` langsung `go(Page::Playlist(id))`, padahal playlist baru dari YouTube Music kadang masih menjawab kosong beberapa detik -> `ytm::playlist_start` gagal "The service returned an empty playlist" (toast "Loading playlist failed: ..."). Fix: `backend.rs` `Req::CreatePlaylist` (bila lagu > 1) menunggu sampai `playlist_start(api, &id, true, Some(1))` berhasil (maks 12 x 1,2 dtk) sebelum membalas `PlaylistCreated`; `App::import_pending: Option<usize>` diset di `Action::ImportLocalPlaylist`, dan `responses.rs` menampilkan toast "Import successful" (bukan "N songs added to new playlist") lalu membuka playlist akun. Jalur dialog New playlist ikut menunggu juga, toastnya tetap yang lama.
- [x] About Seven (`pages.rs::settings_credits`): kalimat Inggris di atas kontak ("To report a bug, share a suggestion or just say hello, reach out through the contacts below."), baris 1 = pill `music@sevenboy.my.id` (`mailto:`), baris 2 = sevenboy.my.id, Instagram, GitHub.
- [x] Onboarding (`onboarding.rs`): kartu bukan OLED lagi: isi `Color32::from_gray(28)`, scrim `theme::shade(0.55)`, bayangan `Shadow{[0,24],70}.as_shape`, radius 16, TANPA outline (sama dengan `notes::surface()` kecuali stroke). `welcome()` disusun dari tinggi galley terukur (logo, "Welcome to", "Seven", jarak jelas) supaya tidak saling menimpa.
- [x] `playback.rs::adopt_server_queue`: toast "Picked up ... from your other device" dihapus. Fitur sinkron antrean lintas perangkat (`Req::ServerQueue`, antrean YouTube Music) tetap jalan, diam-diam: lagu terakhir dari HP/PC lain dimuat di player dalam keadaan jeda.
- Risiko build: `Shadow::as_shape` (sudah dipakai di nowplaying.rs), `Painter::galley`/`layout_no_wrap` (dipakai di dialogs.rs), `local_playlist` memakai `circle_action_sized`, `play_pill_h`, `list_search`, `collection_filter`, `Rows::new` seperti `collection`. Cek ini dulu bila build merah.

## Sesi 58q (jendela "Verifying lyrics access", hapus playlist lokal dari kartu, outline onboarding)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil.
- [x] `turnstile.rs`: jendela tantangan Cloudflare TIDAK PERNAH ditampilkan lagi (cabang `SHOW_AFTER` dihapus; `GIVE_UP_AFTER` 120 dtk -> 25 dtk). Bila Cloudflare minta interaksi, cek gagal diam-diam, `lyrics.rs::token` mencatat `challenge_failed` dan mencoba lagi setelah `CHALLENGE_RETRY`; sumber lirik lain (LRCLIB dll.) tetap jalan. Efek samping: Better Lyrics bisa tidak tersedia selama Cloudflare menuntut interaksi.
- [x] `Action::DeleteLocalPlaylist(id)` baru (mod.rs, actions.rs): hapus lewat `localpl::delete`, lepas dari `pins`, toast "Playlist deleted", dan bila halamannya terbuka kembali ke Library > Playlists. Dipakai menu titik tiga kartu (`widgets.rs::card_menu_contents`, hanya `localpl::is_local`) dan menu More di halaman playlist lokal. Konfirmasi "Click again to delete" DIHAPUS (kunci `localpl-delete` dibuang).
- [x] `onboarding.rs`: kartu kini punya outline tipis `Color32::from_gray(44)` 1 px (`rule_color` mode gelap, sama dengan `notes::surface()`), clip kartu `shrink(1.0)` lagi.

## Sesi 58r (folder data ytm-rs -> Seven Music)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil.
- [x] `main.rs::data_dir()` memakai `APP_FOLDER = "Seven Music"` (Windows: `%APPDATA%\Seven Music\data`; Linux jadi `seven-music`). `move_old_data_dir()` (sekali per proses, `Once`): bila folder data lama `ytm-rs` ada dan yang baru belum, `fs::rename` (cadangan: salin rekursif; salinan gagal = hapus salinan, mulai bersih), lalu folder induk lama dihapus bila kosong. Mode portable (`data` di sebelah exe) dan `YTM_DATA_DIR` tidak berubah.
- [x] `vault.rs::key`: folder default dikenali dengan nama baru DAN lama, jadi nama kredensial (login Google/Spotify di Credential Manager) tidak berubah dan tidak ada yang logout. `SERVICE = "ytm-rs"` sengaja DIPERTAHANKAN (hanya terlihat di Credential Manager; mengubahnya memutus login yang tersimpan tanpa migrasi).
- [x] Log: `seven.log` / `seven.prev.log` (main.rs, teks Settings > Diagnostics); `cache.rs` membersihkan `seven.prev.log` dan `ytm-rs.prev.log` lama.
- [x] `appicon.rs::update`: ikon shortcut yang file-nya sudah tidak ada (path lama di folder `ytm-rs\data\icons`) dianggap milik app dan diganti, bukan dianggap pilihan user.
- Tidak diubah (sengaja): nama Cargo `bitchord`, id eframe `BitChord`, skema deeplink `ytm-rs://`, nama kredensial `ytm-rs`, string tes/dev (`ytm-rs-*-test`, `dash.rs`, `spotify.rs` tes live masih menunjuk folder lama).

## Sesi 58s (gaya toast)
- [x] `shell::toast`: pil gelap `#131313` alpha 232 + hairline putih 16, radius 22, bayangan lebih lembut, teks putih tetap (tidak ikut mode terang), titik 8 px di depan teks: merah bila pesan memuat fail/error/couldn't/can't/cannot/refused/expired/not found, hijau bila success/added/created/deleted/saved/copied/pinned/removed/updated, selain itu abu. Posisi dan animasi tetap. Catatan: "ytm-rs" di notif yang ditanyakan user ternyata salah paham; maksud user = GAYA toast (foto "Loading playlist failed"). Tidak ada toast yang memuat teks "ytm-rs".
- [x] PERBAIKAN build (log Actions 29 Nov 2026, 23 error E0425 "cannot find function ... in module shell", "cannot find value msg/age"): edit toast sesi 58s memakai `str.index` yang menemukan blok `ui.set_opacity(t); Frame::new().fill(theme::menu_fill())` PERTAMA (di sekitar baris 312 shell.rs, bukan di `toast`) lalu memotong semua yang ada di antaranya sampai `toast` (toggle_mute, mark, frost, queue_list, cover_wash, chrome_glass, player_bar, queue_drawer, lyrics_drawer, frost_menus ikut terhapus). Diperbaiki: shell.rs dikembalikan dari commit sebelumnya dan edit toast diulang dengan pencarian dibatasi mulai dari `pub fn toast` (diverifikasi blok yang diganti hanya blok toast lama). PELAJARAN: setiap edit python `s.index(...)` harus dibatasi ke dalam fungsi target dan dicek `b - a` kecil.

## Sesi 58t (drag reorder pin di rail)
**[KOREKSI di Sesi 58u: diagnosis auto-scroll di bawah ini BUKAN akar masalah "pin ketiga tidak bisa digeser"; akarnya tiga grup terpisah. Lihat 58u.]**
- [x] Bug "hanya pin 1 dan 2 yang bisa di-drag": akar (dari video user: jendela kecil, rail hanya menampilkan ~4 baris) = auto-scroll tepi di `tabbar.rs::bar` memakai strip 30 px dari tepi area, jadi baris ke-3 ke bawah langsung masuk zona dan daftar menggulir liar begitu baris diangkat. Fix: `edge = (area.height()*0.08).clamp(6,16)`, dan auto-scroll hanya bila pointer sudah bergerak >8 px dari titik tekan ke arah tepi itu (`press_origin`). Ini diagnosis dari kode+video, belum diuji di PC.
- [x] Animasi aneh saat dilepas: pada frame lepas, baris yang dibawa (`resp.dragged()` sudah false) animasinya kembali ke slot LAMA lalu meluncur ke slot baru, dan `carry.take()` di tengah loop membuat baris sesudahnya kehilangan `shift` (meluncur balik 1 frame). Fix di `carry_row`: `ending` = ada carry di grup ini && `pointer.any_released()`; pada frame itu target baris yang dibawa = `c.to*ROW`, semua baris grup memakai durasi anim 0 (langsung), `lift` juga 0; `carry` tidak lagi di-`take()` di dalam loop (`*dropped = *carry`) dan baru dikosongkan di `bar` sesudah semua baris digambar.

## Sesi 58u (pin ketiga tetap tidak bisa digeser, logout Google, wash playlist smooth)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih, hasil identik dengan work tree). BELUM dikompil (sandbox tanpa cargo/rustfmt); hanya cek keseimbangan kurung. `build.yml` tidak berubah.
- Permintaan user: (1) pin ketiga masih tidak bisa digeser, (2) cek kenapa akun Google tiba-tiba logout saat laptop ditinggal ~10 menit di halaman playlist, (3) latar gradient playlist berubah halus saat berpindah playlist lewat sidebar, seperti latar player saat ganti lagu.
- [x] (1) AKAR sebenarnya: rail punya TIGA grup yang masing-masing hanya bisa diurutkan di dalam dirinya (0 = pin playlist/album/artis `app.pins`, 1 = lagu pin `app.pin_songs`, 2 = playlist biasa). Baris ketiga yang berasal dari grup lain (mis. lagu pin atau playlist biasa, grup berisi 1 baris) tidak punya tempat tujuan: `rel` di `carry_row` dijepit ke `[0, ROW*(len-1)]` = 0, jadi baris itu tidak bergerak sama sekali. Teori auto-scroll sesi 58t salah/tidak lengkap (perbaikannya tetap dipertahankan, tidak berbahaya).
  Perbaikan (`tabbar.rs`): SATU daftar. `Kind::{Pin, Song, List}` + `RailRow { key, kind }`, `arrange(pins, songs, lists, order)` menyusun baris menurut `app.rail_order` (kunci: `p:<id>` playlist, `a:` album, `r:` artis, `s:` lagu). Pin/lagu pin BARU (kunci belum ada di urutan) berdiri di atas, playlist baru di bawah; tanpa urutan tersimpan = tata letak lama (pin, lagu, playlist). `carry_row` selalu grup 0 dengan `len = items.len()`. Saat dilepas: kunci semua baris dalam urutan baru memimpin `rail_order`, kunci baris yang sedang tidak tampil (tersembunyi/unpin) ditaruh sesudahnya. Semantik tidak berubah: pin tetap pin (menu "Unpin from sidebar"), playlist tetap playlist (menu "Hide from sidebar"); hanya posisinya yang bisa bercampur. `app.pins` / `app.pin_songs` / `app.playlist_order` tidak lagi diurutkan oleh drag.
  `ui/mod.rs`: field `rail_order: Vec<String>` (disimpan sebagai `rail_order`, satu kunci per baris). 
- [x] (3) `shell::cover_wash(app, ui, rect, want)` ditulis ulang dengan state `Wash` (di `ctx.data`, id `page-wash-state`): `cur` (tekstur aktif), `prev`, `since`, `waiting`, `seen`. Saat `app.page_art` berganti kunci -> `prev = cur` (hanya jika wash terakhir digambar < 2 dtk lalu), crossfade 1,4 dtk `ease_in_out` (prev opak di bawah, cur dengan alpha naik). Selama art halaman baru BELUM tiba (`key != want`), wash lama tetap tampil; setelah 3 dtk menunggu memudar 0,8 dtk (mis. playlist tanpa cover). Wash lama TIDAK dipertahankan bila terakhir digambar > 1,5 dtk lalu (datang dari Home/Search): art baru memudar masuk dari gelap. `pages.rs::page_wash(app, ui, id)` (helper baru, rect sama seperti dulu) dipanggil di `collection` (juga di cabang placeholder saat halaman belum termuat) dan `local_playlist`, TANPA syarat `held` lagi; `held` hanya dipakai untuk meminta `Req::PageArt`.
- [x] (2) Logout Google: logika sesi (`backend.rs::keep_signed_in/check_session`, `ytmapi.rs::rotate/session_from_cookie`, `webmusic.rs::rotate`) adalah milik BitChord asli dan patch kita TIDAK mengubahnya (hanya teks pesan + nama kunci vault `vault.rs::key`, yang hanya berpengaruh saat launch). App hanya logout bila youtube.com dua kali berturut-turut (jeda 1 menit, masing-masing setelah rotasi cookie) menjawab tanpa `"USER_SESSION_ID":"`; toast-nya "Your YouTube sign-in expired. Sign in again to get your library back". Rotasi cookie jalan tiap 10 menit (`EVERY`), cocok dengan jendela ~10 menit user. Tanpa log user, penyebab pasti (Google mencabut sesi vs halaman consent/"unusual traffic" yang dikira logout) BELUM bisa dipastikan. Tidak ada perilaku yang diubah; hanya ditambah satu baris log di `session_from_cookie`: `youtube.com showed no session: N bytes, LOGGED_IN false: .., consent page: .., unusual traffic: ..` supaya kejadian berikutnya bisa dibedakan. Minta user: bila logout terulang, kirim baris `seven.log` / `seven.prev.log` (`%APPDATA%\Seven Music\data`) yang memuat "signed-in session looks signed out", "no longer valid", "refreshing session cookies failed", dan baris baru di atas.
- Catatan: pin yang sudah ada tidak berubah posisi sampai user menggeser satu baris (baru saat itu `rail_order` terisi).
- [ ] Belum dikompil. Risiko build: `tabbar.rs` (`arrange`, `Kind`, loop tunggal, closure `Popup::context_menu` memakai `match &row.kind`), `shell.rs::cover_wash` (let-chain `if let Some((key, rgba)) = app.page_art.as_ref() && *key != st.key`, closure `layer`, `Painter::set_opacity` dipanggil dua kali), `pages.rs::page_wash`.
- [ ] Belum diuji di PC: geser pin ke atas/bawah melewati jenis baris lain; pindah antar playlist dari sidebar (crossfade) dan dari Home ke playlist (fade-in dari gelap).

## Sesi 58v (kedip hitam saat pindah playlist, dari video user)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih, identik dengan work tree). BELUM dikompil. `build.yml` tidak berubah.
- User: pin + wash playlist sudah aman. Video (`VID_20261130_151621.mp4`, HP merekam layar) menunjukkan kedip gelap tiap pindah playlist; user sudah uji dengan Fix flicker ON dan tetap terjadi, jadi BUKAN soal Fix flicker.
- Analisis video: kecerahan rata-rata frame turun ~30 -> ~22 selama 3 frame tepat saat halaman berganti (dua kali: frame 43-45 dan 102-105), lalu pulih; seluruh latar ikut meredup, bukan hanya konten.
- [x] AKAR: `pages::page` memanggil `ui.set_opacity(0.15 + 0.85 * t)` (fade masuk halaman 0,32 dtk) pada setiap halaman baru, dan `shell::cover_wash` (sesi 58u) mengalikan `ui.opacity()` ke painter-nya, jadi wash turun ke ~15% opak = hampir hitam lalu naik lagi. Fix: `cover_wash` TIDAK lagi memakai `ui.opacity()`; hanya crossfade-nya sendiri (`cur_alpha`, `under` opak). Wash lama tidak ikut meredup saat halaman baru muncul.
- Catatan: wash versi lama (sebelum 58u) juga memakai `ui.opacity()`, jadi kedip ini mungkin sudah ada sebelumnya tapi tersamarkan karena wash baru muncul mendadak.
- [ ] Belum diuji di PC. Bila masih ada kedip: periksa `hero.rs` (wash Home), `shell::background`, dan `fx::enter` pada kartu.

## Sesi 58w (kedip saat pindah playlist, akar sebenarnya + Settings selebar halaman)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi dari work tree, `git apply --check` ke base bersih lolos). BELUM dikompil (sandbox tanpa cargo). `build.yml` tidak berubah. File di repo user bernama `Seven-Music-main` berisi `base-src.zip`, `seven.patch`, `RELEASE_NOTES.md`, `README.md`, `.github/workflows/build.yml`; sesi ini source dibangun ulang dengan unzip base lalu apply patch.
- User: "masih ada kedip ketika pindah pindah playlist" (video `VID_20261130_161030.mp4`, HP merekam layar) + Settings dibuat selebar layar (dari samping sidebar sampai samping avatar), tidak di tengah saja.
- Analisis video (3 perpindahan playlist, frame 25, 75, 125): kecerahan separuh atas turun ~40% selama ~3 frame lalu pulih. Frame-frame itu menunjukkan ISI halaman baru (judul, cover, baris lagu) tampil pucat seperti hantu sementara latar warna (wash) tetap terang. Jadi sesi 58v (wash tidak lagi ikut `ui.opacity()`) benar tapi bukan satu-satunya penyebab.
- [x] AKAR: `pages::page` memanggil `ui.set_opacity(0.15 + 0.85 * t)` tiap halaman baru; saat pindah playlist -> playlist, halaman lama yang 100% terang langsung diganti halaman baru yang 15% terang, lalu naik cepat (ease_out) = terlihat kedip.
- [x] FIX (`pages.rs::page`): `family` = halaman Album/Playlist/AppleCollection/LocalPlaylist/Artist. State di `ctx.data` id `page-soft-switch` = (stempel `page_changed`, soft, family frame sebelumnya). Saat stempel berganti: `soft = family && last_family`. Bila `soft`: `t = 1.0` (tanpa redup 15%, tanpa geser 18 px) dan `fx::begin_page` diberi umur 99 (tanpa fade kartu berurutan). Perpindahan dari/ke Home, Library, Search, Settings tetap memakai fade-in lama. Crossfade latar 1,4 dtk (`shell::cover_wash`) tidak diubah.
- [x] Settings: `const SETTINGS_RIGHT_GAP = 28.0` (= tepi kanan avatar; avatar `fx::profile_button` berpusat 46 px dari tepi kanan panel, lebar 36). `pages::page`: celah kanan isi scroll = 28 untuk Settings, 48 untuk halaman lain. `settings()` tidak lagi kolom tengah maks 920 px (`ui.horizontal` + `add_space` dibuang, diganti `ui.vertical` + `set_width(available)`); `settings_head()` juga selebar itu. Kiri = `tabbar::PAGE_LEFT` (samping sidebar), tidak berubah. Lebar kontrol di dalam grup (popup 160-340 px, kotak pencarian maks 420 px) sengaja tetap.
- [ ] Belum dikompil / diuji di PC. Cek jika error: `pages.rs` tuple `(f64, bool, bool)` di `get_temp`/`insert_temp`, `matches!(app.page, Page::Album(_) | ...)`. Bila masih ada kedip di jalur lain (Home -> playlist), periksa `fx::pinned_head` dan `hero.rs`.
- [ ] Bila di PC Settings terasa terlalu mepet kanan: ubah `SETTINGS_RIGHT_GAP` (mis. 48 = sama seperti halaman lain).
- [x] (tambahan 58w) Kartu "About Seven" (`pages.rs::settings_credits`): fill/stroke diganti `theme::glass(0.06)` / `glass(0.05)` seperti `settings_card` (dulu hitam OLED alpha 226). Kartu profil di atas Settings (`settings_profile`) masih hitam OLED; belum diminta diubah. Belum dikompil.

## Sesi 58x (kedip sepersekian detik yang tersisa saat pindah playlist, video VID_20261130_163024.mp4)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil. `build.yml` tidak berubah.
- Analisis video (145 frame, 30 fps): redup panjang 3 frame dari sesi 58w sudah hilang. Sisa: dua dip SATU frame (frame 52 dan 119), separuh atas turun ~30%. Di frame 52 cover mozaik header playlist tampil sebagai kotak abu polos (placeholder `glass(0.07)`/shimmer `paint_remote` saat tekstur `Pending`) lalu muncul 1 frame kemudian. Frame 119 hanya dip kecil satu frame, penyebab pasti belum terbukti (kemungkinan hal serupa).
- [x] FIX (`pages.rs::collection`): cover header memakai `widgets::paint_cover_xfade(ui, Id "collection-header-cover", ...)` (bukan `paint_cover`): cover playlist sebelumnya tetap tampil sampai gambar baru siap (`ready`), lalu dissolve `COVER_XFADE`, tanpa kotak abu/shimmer. Hingga 3 dtk menunggu, lewat itu placeholder biasa.
- [ ] Belum diuji di PC. Bila masih ada kedip: kandidat berikut = thumbnail kecil di baris lagu (`track_row`, `paint_remote` fade 0,22 dtk dari kosong) dan skeleton (`widgets::skeleton`) saat playlist belum ada di cache `app.lists`. Minta video baru dan analisis per frame lagi.

## Sesi 58y (kedip satu frame yang tersisa, video VID_20261130_165424.mp4)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil. `build.yml` tidak berubah.
- Analisis video (165 frame): dip satu frame di frame 17, 70, 143. Peta 4x4 frame 69->70: turun -29/-49 di sel kanan-atas (area glow di kanan judul), cover dan rail tidak berubah, frame berikutnya pulih penuh. Artinya yang gelap SATU frame hanya wash (`shell::cover_wash`), bukan isi halaman. Cover (sesi 58x) sudah tidak abu lagi (tertahan lalu dissolve).
- Penyebab pasti belum terbukti (tanpa log/PC). Tiga pengaman di `cover_wash`, tanpa bergantung pada penyebabnya:
  1. Rect wash di-debounce (`Wash.rect`, `rect_next`): rect baru baru dipakai bila muncul dua frame berturut-turut; satu frame layout aneh saat halaman baru terbuka (mis. `ui.clip_rect().right()` di ScrollArea id baru) tidak lagi menyempitkan/menghilangkan wash. Rect pertama diterima langsung.
  2. `recent` berbasis frame (`ctx.cumulative_frame_nr()`, `Wash.seen_frame`, ambang 3 frame) menggantikan `now - st.seen` (1,5/2 dtk): halaman playlist yang dibiarkan diam > 1,5 dtk lalu diganti playlist lain tidak lagi dianggap "datang dari halaman tanpa wash" (alpha 0 / tanpa `prev`).
  3. Crossfade: gambar lama opak, gambar baru naik dengan alpha, lalu dim + gradient ke `page_ground` dilukis SEKALI di atas campuran (dulu tiap layer di-dim sendiri sehingga tengah crossfade di-dim dua kali = dip gelap di tengah fade).
- [ ] Belum dikompil/diuji. Risiko build: `shell.rs::cover_wash` (`ctx.cumulative_frame_nr()`, `Vec2::max_elem`, `Rect` di `Option` pada `Wash` yang `Default`, closure `shade`). JANGAN panggil `cumulative_pass_nr`/`cumulative_frame_nr` di dalam `ctx.data_mut` (deadlock sesi 58j); di sini dipanggil sebelum.
- [ ] Bila masih ada kedip: minta video baru, ulangi analisis peta 4x4. Kandidat sisa: thumbnail baris lagu, skeleton saat playlist tidak ada di cache `app.lists`, atau frame hilang di GPU/present (cek log `seven.log`, setelan Fix flicker).

## Sesi 58z (kedip satu frame, video VID_20261130_175749.mp4)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil. `build.yml` tidak berubah.
- Analisis video (117 frame): dip satu frame di frame 43 dan 97. Peta 6x6: gelap hanya di separuh KANAN layar (sel kanan-tengah turun -26..-31), kiri tidak berubah, frame berikutnya pulih. Mirip video sebelumnya (frame 70: kanan -29/-49). Artinya lebar wash menyempit satu frame (tepi kanan rect), bukan alpha. Tidak diketahui apakah build yang direkam sudah memuat 58y (debounce rect).
- [x] `pages::page`: tepi kanan panel dicatat SEBELUM ScrollArea dibuat (`ui.max_rect().right()` -> `ctx.data` id `page-panel-right`); `page_wash` memakainya, bukan `ui.clip_rect().right()` di dalam ScrollArea (tiap halaman punya id ScrollArea sendiri; frame pertama area baru bisa melaporkan clip lebih sempit). Cadangan: `ui.clip_rect().right()` bila belum tercatat.
- [x] Tambahan: `calm` di `pages::page`: halaman apa pun yang menyusul halaman lain (kecuali Home) dibuka tanpa redup 15% dan tanpa geser 18 px (state `page-calm-switch`); fade kartu berurutan (`fx::begin_page`) tetap hanya mati untuk keluarga playlist/album/artis (`soft`). Home tetap punya entrance sendiri.
- [ ] Belum dikompil/diuji. Jika kedip masih ada: (a) pastikan build sudah memuat 58y+58z, (b) rekam layar PC (Win+Alt+R, 60 fps) supaya satu frame tidak terlewat kamera, (c) nyalakan Settings > Diagnostics > Save a log.

## Sesi 58aa (kedip satu frame saat pindah playlist: AKAR DITEMUKAN, video NewVideo12.avi + seven.log)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi dari work tree, `git apply --check` ke base bersih lolos; selisih dengan patch 58z hanya satu hunk di `shell.rs`). Belum dikompil (sandbox tanpa cargo). `build.yml` tidak berubah.
- User: "masih dengan masalah kedip ketika pindah pindah playlist". Kali ini rekaman LAYAR PC (`NewVideo12.avi`, 1366x768, 15 fps, 70 frame; frame 1-20 hanya desktop sebelum app dibuka) + `seven.log` / `seven_prev.log` (isi log hanya start-up, audio, Premium false, lirik; tidak ada petunjuk kedip).
- Analisis per frame: dua dip SATU frame, di frame 33 dan 51 (kecerahan rata-rata ~45 -> ~18-19 -> ~45). Di kontak sheet frame 33: judul, cover, baris lagu, rail dan player sudah milik playlist baru, tetapi SELURUH wash warna di belakang halaman hilang (hitam), lalu frame berikutnya wash kembali. Jadi yang berkedip hanya wash, tepat saat art playlist baru tiba.
- [x] AKAR (`shell.rs::cover_wash`): pada frame pertama crossfade (`now == st.since`, t = 0) `cur_alpha = ease_in_out(0) = 0` sedangkan `under` (wash lama, opak) ada; guard `if cur_alpha <= 0.0 { return; }` keluar SEBELUM menggambar `under`, jadi tidak ada yang dilukis satu frame. Ini bug dari 58u/58y yang tidak tertangkap video 30 fps sebelumnya karena frame dip tidak selalu jatuh di sana.
- [x] FIX: guard jadi `if cur_alpha <= 0.0 && under.is_none() { return; }`. Dengan `under` ada, alpha 0 melukis wash lama opak + `shade` (sama persis dengan frame sebelumnya), lalu cur naik. Kasus "datang dari halaman tanpa wash" (`recent` false, `prev` None) tetap memudar masuk dari gelap.
- Dicek: semua pemanggil `page_wash` (`collection` termasuk cabang placeholder, `local_playlist`) memanggil `cover_wash` tiap frame, jadi tidak ada frame tanpa panggilan.
- [ ] Belum dikompil/diuji di PC. Jika masih ada kedip: rekam lagi (Win+Alt+R, 60 fps) dan analisis peta per frame; kandidat sisa = thumbnail baris lagu / skeleton saat playlist belum ada di `app.lists`.

## Sesi 58ab (toast error dibuat ramah: tanpa URL/kode teknis; fix kedip 58aa SUDAH TERKONFIRMASI jalan oleh user: "finally work")
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` ke base bersih lolos; ada file BARU `src/friendly.rs`). Belum dikompil (sandbox tanpa cargo): kalau build GitHub Actions error, periksa dulu `friendly.rs` dan file yang disentuh di bawah. `build.yml` tidak berubah.
- Pertanyaan user: notif kecil di atas player namanya apa dan berapa banyak -> jawab: **toast** (`shell.rs::toast`, titik merah/hijau/abu). 89 pemanggil `.toast(`, 34 jenis request yang bisa toast saat gagal (57 total, 23 sudah diam), 7 error audio.
- Permintaan user: pesan error jangan tampil teknis (contoh asli: "Loading home failed: error sending request for url (https://music.youtube.com/youtubei/v1/browse?prettyPrint=false)"); ganti kata-kata rapi, minimalis, mudah dimengerti; yang tidak perlu dihapus.
- [x] BARU `src/friendly.rs` (+ `mod friendly;` di `main.rs`): `Cause {Offline,Busy,Server,Other}` + `cause(raw)` (cocokkan teks error huruf kecil), `offline()`, `NO_CONNECTION` ("No connection. Check your internet and try again."), `failure(fail, raw)` -> "{fail}. Try again." / "...Too many requests, wait a moment and try again." / "...The server isn't responding, try again soon.", `couldnt(what)` memetakan nama `Req::name()` ke "Couldn't load home" dst, `play_reason(raw)` -> alasan pendek lagu tak bisa diputar. Ada 3 unit test.
- [x] `backend.rs`: jalur utama `{what} failed: {e}` (baris ~1144) dan cabang panic (~800) kini `friendly::failure(couldnt(what), "{e:#}")`; error asli tetap di log (`log::warn!` yang sudah ada). Error pindah channel juga. `quiet()` ditambah `ForgetSearch` dan `Canvas` (kegagalan latar belakang tidak toast lagi).
- [x] `audio.rs` / `bitperfect.rs`: "Seek failed: {e}" -> "Couldn't jump to that point"; "No audio output device" -> "No sound output found. Check your speakers or headphones."; "Bit-perfect unavailable: {e}. Playing through Windows' mixer." (2 tempat) -> "Bit-perfect isn't available on this device. Using the normal output instead."; "Bit-perfect output device was lost" -> "Your sound device was disconnected"; "Bit-perfect output stopped: {e}" -> "...stopped. Check your sound device and try again." Detail teknis dipindah ke `log::warn!`.
- [x] `ui/account.rs`: "Spotify sign-in window failed: {e}" / "Sign-in window failed: {e}" -> "Couldn't open the Spotify sign-in. Try again." / "Couldn't open the sign-in window. Try again." (+log). `ui/integrations.rs`: Last.fm "sign-in failed: {e}" -> `failure("Couldn't sign in to Last.fm", e)` (+log).
- [x] `ui/responses.rs::on_play_error`: toast "Skipped/Can't play "{title}": {alasan}" pakai `play_reason` (alasan mentah ke log). `account_block` sekarang juga menghentikan (satu toast NO_CONNECTION, tanpa skip berantai) saat internet mati; test `account_errors_stop_instead_of_skipping` ditambah satu assert.
- [x] `ui/shell.rs` toast: daftar kata yang membuat titik MERAH ditambah "no connection", "no sound", "try again", "isn't available", "disconnected" (supaya pesan baru tetap merah).
- Sengaja TIDAK diubah: ~80 toast statis lain (sudah singkat dan ramah), pesan jam/party (`party_words`), halaman retry "Couldn't load this page / Try again". Toast "Couldn't load home" tetap muncul walau halaman juga punya tombol retry (duplikat ringan); kalau user mau dihapus, tekan di `responses.rs::on_error` bila `self.loading` benar sebelum direset.
- [ ] Belum dikompil/diuji di PC. Minta user cek: matikan Wi-Fi lalu buka Home / pindah playlist -> harus muncul "No connection. Check your internet and try again." tanpa URL; putar lagu saat offline -> satu toast saja, tidak skip berantai.


## Sesi 58ac (Clock mode didesain ulang: konsep A split calm/awake + B centered tanpa lirik)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` ke base bersih lolos; selisih dengan patch 58ab hanya `nowplaying.rs` + 1 field di `mod.rs` + 1 arm di `actions.rs`). Belum dikompil (sandbox tanpa cargo). `build.yml` tidak berubah. Gambar konsep dari user: `A1-split-calm.png`, `A2-split-awake.png`, `B-centered.png` (1920x1080).
- Permintaan user: (1) Clock mode seperti konsep A (calm = tanpa kontrol, awake = ada X, knob, prev/play/next), (2) font di luar Clock mode TIDAK diubah, (3) tekan L (atau tombol lirik) di Clock mode -> lirik mati -> versi centered konsep B tanpa lirik, (4) tombol lirik di samping tombol Next saat awake, (5) transisi lirik on/off harus smooth.
- [x] `nowplaying.rs::clock_body` ditulis ulang (fungsi lama diganti seluruhnya). Satu set posisi dua layout (centered `m`=0, split `m`=1) di-blend oleh `m = ease_in_out(animate_bool_with_time("clock-split", split, 0.7))`; `split = lebar>=760 && app.clock_lyrics && !app.no_lyrics()`. Jadi lagu tanpa lirik / jendela sempit otomatis centered.
- [x] Geometri: kanvas desain 1920x1080, `k = min(w/1920, h/1080).max(0.55)`; kolom kiri x = 128/1920*w, lebar 800/1920*w, lirik mulai +120/1920*w sampai tepi kanan - margin; y = tengah jendela + (y_desain-540)*k; elemen atas/bawah (X, pill sleep, baterai centered, UP NEXT) menempel tepi jendela. Child Ui Clock mode sekarang = seluruh `rect` (dulu `shrink2(32,20)`).
- [x] Jam: digit satu-satu di slot tetap (lebar "0" x 0.93, tabular), titik dua = dua lingkaran abu; ukuran = min(tinggi, muat lebar kolom). FONT: tidak ada bobot Thin/Light di aset (hanya Regular/SemiBold/ExtraBold Inter, DM Sans, dsb.), jadi jam memakai `theme::regular` (font global Settings > Font); konsep memakai Thin. Bila mau persis, tambahkan font Thin ke `assets/fonts` + daftarkan di `theme.rs` lalu pakai di `clock_body`.
- [x] Tanggal+baterai: huruf kapital ber-letter-spacing (`Spaced`/`spaced()`, per karakter, karena egui tak punya tracking). Baterai (`battery_mark` + persen) pindah halus dari kanan atas (centered) ke belakang tanggal (split); titik pemisah memudar masuk. PC tanpa baterai = tidak digambar.
- [x] Kolom kiri split saja (memudar dengan `m`): garis tipis, cover 112k (`paint_cover_xfade` + kerudung hitam alpha), judul/artis kiri; centered: judul/artis di tengah (ukuran 28/21 vs 34/26 di-blend). Seekbar 4 px: x/y di-blend, bisa diklik/geser lewat `app.seek_pointer` + `seek_display`, waktu kiri `1:24`, kanan `−2:08` (sisa), knob muncul saat awake.
- [x] Awake (`fx::calm`): X kiri atas, knob, prev / play-pause (lingkaran outline, morph) / next lewat `app.prev()/toggle()/next()`, tombol lirik (`glyphs::LYRICS`, menyala bila lirik aktif) di kanan Next. Tombol hanya bisa diklik saat `calm > 0.25`; kursor disembunyikan saat calm 0.
- [x] Pill sleep timer kanan atas ("Sleep in N min" / "Sleep after this song", dari `sleep_end` / `sleep_song`; menyingkir ke kiri baterai saat centered); "UP NEXT <judul>" kanan bawah dari `queue.upcoming()` (split saja).
- [x] Lirik: `lyrics_panel` di rect kanan (skala teks x0,8 seperti sebelumnya), memudar lewat kerudung hitam alpha (latar murni hitam, jadi fade tidak bergantung cara karaoke menggambar); tidak digambar sama sekali saat `m <= 0.01`.
- [x] State baru `App::clock_lyrics: bool` (default true, tidak disimpan) di `mod.rs`; `actions.rs`: arm `Cmd::Lyrics if clock_mode` membalik `clock_lyrics` (sebelum arm Lyrics lama). Anti burn-in tetap (semua kecuali lirik bergeser tiap menit).
- [ ] Belum dikompil/diuji di PC. Jika build error, periksa dulu `nowplaying.rs` bagian `clock_body`, `Spaced`, `clock_hit` (API egui 0.37: `Painter::rect_stroke(.., StrokeKind)`, `Color32::from_black_alpha`, `egui::Id::unique`, if-let chain `m > 0.01 && let Some(..)`).
- [ ] Minta user cek: tekan C (Clock mode) -> split; diam 3 dtk -> kontrol hilang; L -> geser halus ke centered; L lagi -> kembali; ukuran jam bisa lebih kecil dari konsep karena font Regular lebih lebar dari Thin.

## Sesi 58ad (Clock mode: terapkan mockup yang disetujui)
Mockup PNG (mockup-split-awake / mockup-centered-awake) disetujui user, lalu diterapkan. `seven.patch` diregenerasi (`git apply --check` ke base bersih lolos), belum dikompil (sandbox tanpa cargo).
- [x] Font jam baru: `assets/fonts/InterDisplay-Regular.otf` (SIL OFL, sama lisensi Inter) didaftarkan di `theme.rs` (`CLOCK_DISPLAY`, family `clock`, `theme::clock_font(size)`), dipakai hanya untuk digit jam di `clock_body`. Font lain tidak berubah.
- [x] Seekbar Clock mode: tebal (10k, +2k saat hover), ujung bulat, TANPA knob.
- [x] Tombol: prev/next digambar sendiri (garis + segitiga terisi), play/pause tanpa lingkaran outline (segitiga <-> dua batang, morph alpha); tombol lirik = tiga garis tipis (redup bila mati, terang bila hidup), di kanan Next. `glyphs::` hanya dipakai untuk tombol X.
- [ ] Belum diuji di PC; bila error, cek `skip` closure dan `egui::Shape::convex_polygon` di `clock_body`.

## Sesi 58ae (Clock mode: opsi anti burn-in, default OFF)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi dari base bersih + patch 58ad + perubahan ini; `git apply --check` ke base bersih lolos). Belum dikompil (sandbox tanpa crate). `build.yml` tidak berubah.
- Permintaan user: anti burn-in di Clock mode jadi opsi di Settings, default off; hanya bila on baru jam bergeser.
- [x] `mod.rs`: field `clock_burn_in: bool` (key `clock_burn_in`, default OFF, disimpan di `save`).
- [x] `pages.rs`: baris "Clock burn-in protection" (toggle) di Settings > Appearance, tepat di bawah "24-hour clock".
- [x] `nowplaying.rs::clock_body`: target geser `(tx, ty)` dihitung seperti sebelumnya hanya bila `app.clock_burn_in`; bila off target (0,0), jadi saat dimatikan semuanya meluncur balik ke tengah (animasi 20 dtk yang sama). Tampilan lain tidak berubah.
- Catatan lama "Anti burn-in tetap (tanpa setting)" di sesi 54/58ac sekarang **[USANG]**: sekarang ada setting, default off.
- [ ] Belum diuji di PC: nyalakan setting, buka Clock mode (C), tunggu pergantian menit -> blok kiri bergeser pelan; matikan -> kembali ke tengah.

## Sesi 58af (Clock mode: kotak hitam di belakang lirik saat transisi)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` ke base bersih lolos). Belum dikompil. `build.yml` tidak berubah.
- Permintaan user (video): saat pindah split (berlirik) <-> centered (tanpa lirik) ada kotak hitam di belakang lirik yang menutupi jam saat meluncur.
- Akar masalah: `clock_body` menggambar lirik + kerudung hitam (`rect_filled`, alpha `1-m`) PALING AKHIR, jadi kerudung itu menimpa digit jam/tanggal yang sedang melewati kolom lirik.
- [x] `nowplaying.rs::clock_body`: blok lirik + kerudung dipindah ke AWAL (sesudah `grey`/`faint`, sebelum burn-in/jam), tanpa perubahan logika. Kerudung kini hanya menutupi latar dan lirik; jam, tanggal, baterai, judul, seekbar digambar di atasnya.
- [ ] Belum diuji di PC: tekan L berulang di Clock mode -> jam meluncur melewati kolom lirik tanpa kotak gelap. Catatan: saat transisi digit jam bisa menimpa lirik yang memudar (wajar).

## Sesi 58ag (Dynamic island, Windows)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi; `git apply --check` ke base bersih lolos). BELUM DIKOMPIL (sandbox tanpa crate): kemungkinan ada error kompilasi kecil dari API crate `windows` 0.62 / egui 0.37; kirim log Actions bila gagal.
- Permintaan user (video referensi): pil di atas tengah layar saat Seven diminimalkan/di tray, hover -> kartu kontrol; gaya Seven. Default ON. Aktif HANYA saat jendela utama minimized atau di tray (`self.window.hidden()`); mini player (jendela utama yang dikecilkan) TIDAK mengaktifkannya. Lirik mati -> visualizer kecil + marquee judul dan artis.
- [x] `src/island.rs` (modul baru, Windows saja; non-Windows no-op): thread sendiri dengan jendela Win32 layered (`WS_EX_LAYERED|TOPMOST|TOOLWINDOW|NOACTIVATE`, tidak mencuri fokus, tidak di taskbar/Alt+Tab), digambar sendiri oleh rasterizer software (rrect/poly anti-alias, cover, teks dari atlas glyph egui memakai `FontDefinitions` aplikasi lewat `Fonts::new`, sama seperti kartu lirik di `lyrics_share.rs`), lalu `UpdateLayeredWindow`. Tidak memakai viewport egui karena jendela utama tersembunyi tidak menjalankan `ui`.
- [x] `src/ui/dynamic_island.rs`: `App::island_tick(ctx)` dipanggil di `run_logic` (setelah `request_lyric_extras`). Thread dibuat malas saat pertama dibutuhkan. Mendorong state (judul, artis, posisi, durasi, volume, aksen, lirik bertimbang sebagai `(ms, teks)` hanya saat berubah, cover diunduh sekali per lagu lewat `backend.http()`, dipotong persegi 192 px), dan menjalankan perintah pulau: Toggle/Next/Prev/Seek/Volume/Open (Open = `deeplink::request_show()`).
- [x] Pil 250x34 pt: dengan lirik tersinkron yang sedang dinyanyikan -> cover bulat + baris lirik; selain itu (lirik mati, tak ada, baris kosong/instrumental) -> 4 batang visualizer (animasi sinus, turun saat dijeda) + marquee "Judul - Artis". Kartu 400x128 pt (hover, atau 3-4 dtk saat muncul/lagu ganti): cover, judul/artis (marquee bila panjang), prev/play-pause/next, seek bar + waktu, slider volume. Klik di bagian lain = buka Seven.
- [x] Aturan tampil di thread: `show` dari aplikasi && bukan layar penuh/game (`SHQueryUserNotificationState`: BUSY/D3D_FULL_SCREEN/PRESENTATION) && ada lagu && (sedang main || dijeda <9 dtk || sedang di-hover). Monitor utama, atas tengah, DPI per monitor (`GetDpiForMonitor`). Muncul/menghilang dengan animasi skala+geser.
- [x] Setting `dynamic_island` (default ON, key `dynamic_island`) di Settings > Appearance (hanya Windows), di bawah "Clock burn-in protection". `lyric_choice` jadi `pub(super)`. `deeplink::request_show()` baru. `Cargo.toml`: fitur `windows` ditambah `Win32_System_LibraryLoader`, `Win32_UI_Input_KeyboardAndMouse` (tidak ada crate baru, `Cargo.lock` tetap).
- Batasan yang disengaja: hanya monitor utama; font/preset yang diganti saat berjalan baru terbawa setelah thread pulau dimulai ulang (restart app); visualizer simulasi (bukan FFT audio).
- [ ] Belum diuji di PC: minimize -> pil muncul; hover -> kartu; klik prev/play/next/seek/volume; klik badan -> Seven kembali; mini player -> pil TIDAK muncul; video/game layar penuh -> pil hilang; jeda 9 dtk -> pil memudar.

## Sesi 58ah (Dynamic island dirombak, dari video referensi 10 Des 2026)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). BELUM dikompil (sandbox tanpa cargo). `build.yml` tidak berubah.
- [x] Pil hitam OLED tanpa outline/bayangan; kartu = gradient 3x3 sama seperti maximize player, crossfade warna saat ganti lagu.
- [x] Klik kartu: kartu membesar ke posisi jendela (`titlebar::restore_rect`), jendela dibuka di bawahnya, kartu memudar (`island.rs::open_morph`).
- [x] Tombol lirik (key `island_lyrics`) + Up next (4 lagu, klik = `Cmd::Jump`).
- [x] Visualizer 4 band asli dari audio (`AudioStatus::bands`, filter di `Meter`). Ikon speaker bergelombang sesuai volume.
- [x] Lirik slide halus, judul/cover crossfade, kartu pakai spring, frame mengikuti `DwmFlush`.
- [ ] Jika build error cek `island.rs` (`text()`, `run`), `titlebar::frame::restore_rect`.

## Sesi 58ai (gradient dynamic island jadi opsi)
- [x] Settings > Appearance > "Dynamic island gradient" (key `island_gradient`, default OFF = kartu hitam OLED). `seven.patch` diregenerasi, `git apply --check` bersih. Belum dikompil.

## Sesi 58aj
- [x] Setting jadi "Gradient dynamic island" (default OFF); gradient berlaku juga untuk pil kecil.
- [x] "Dynamic island outline" (key `island_outline`, default OFF): rim specular ala iOS 27 (`Canvas::rim`). Gradient OFF (hitam) = outline SELALU aktif; setting hanya berlaku saat gradient ON.
- [x] Pulau tidak lagi hilang saat dijeda (`PAUSE_GRACE` dihapus). `seven.patch` diregenerasi, `git apply --check` bersih. Belum dikompil.

## Sesi 58ak
- [x] "Outline style" (key `island_specular`): Default (garis rata tipis seperti awal, putih 13%) atau Specular; default = Default. Berlaku juga saat gradient off. `seven.patch` diregenerasi, `git apply --check` bersih. Belum dikompil.

## Sesi 58al
- [x] "Outline style": Default / Specular 26 (kiri atas + kanan bawah) / Specular 27 (atas tengah + bawah tengah). `island_specular` kini angka 0/1/2 (nilai lama "1" = Specular 26). `seven.patch` diregenerasi, `git apply --check` bersih. Belum dikompil.

## Sesi 58am (Outline style jadi setelan umum + "No outline")
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi; `git apply --check` ke base bersih lolos, hasil identik dengan work tree). BELUM dikompil (sandbox tanpa cargo). `build.yml` tidak berubah.
- Permintaan user: satu setelan outline untuk SEMUA permukaan kaca, bukan hanya dynamic island. Pilihan: Default (tampilan lama, jangan diubah), Specular 26, Specular 27, No outline. Pengguna baru = Default. Toggle "Dynamic island outline" (`island_outline`) dihapus; gantinya opsi "No outline".
- [x] `app.outline_style: u8` (0 Default, 1 Specular 26, 2 Specular 27, 3 No outline), key `outline_style` (fallback baca `island_specular` lama; `island_outline` dihapus dari mod.rs). Di Settings > Appearance, baris "Outline" (dropdown) ada di LUAR blok `#[cfg(windows)]`, sebelum "Dynamic island". Teks "Gradient dynamic island" tidak lagi menyebut outline.
- [x] `shell.rs`: `static OUTLINE` + `set_outline()` (dipanggil tiap frame di `App::ui`, sebelum `swipe_navigation`) + `outline()`; `specular_rim(painter, rect, radius, style, alpha)` menggambar pita tipis (1,6 px) di dalam tepi berupa mesh, kekuatan alpha per titik memakai rumus yang sama dengan `island.rs::Canvas::rim` (26: 0,12+0,48*lit^4; 27: 0,10+0,55*facing^4*mid).
- [x] Sidebar (rail) + player bar (`shell::chrome_glass`): Default = hairline putih 13 alpha 2 px PERSIS lama; Specular = `specular_rim` menggantikan hairline; No outline = tanpa garis (isi + bayangan tetap). Toast (`shell::toast`): Default = stroke 1 px putih 16 persis lama; Specular = rim digambar di atas pil (radius 22, alpha ikut fade); No outline = tanpa stroke.
- [x] Context menu / popup: `widgets::PopupRim::show_rim` (trait, `Popup::show` + rim dari `menu.response.rect`, radius `visuals.menu_corner_radius.nw`). Dipakai oleh `widgets::menu_popup` (menu lagu/kartu) dan semua `egui::Popup::menu/context_menu(...).show(|ui|` lain (pages, nowplaying, tabbar, shell, mini) lewat `use super::widgets::PopupRim as _;`. Default / No outline = menu tetap polos seperti lama (tidak ada outline sebelumnya).
- [x] Dynamic island: `outline = outline_style != 3`, `specular = outline_style.min(2)` (`dynamic_island.rs`). Island hitam dulu "selalu ber-outline"; sekarang bisa dimatikan lewat No outline.
- [ ] Belum dikompil. Risiko: `egui::Popup::show` mengembalikan `Option<InnerResponse<R>>` dan `response.rect` = rect area termasuk frame; `Popup::ctx()`; `ctx.layer_painter(..).with_clip_rect`; `Ui::opacity()`; `egui::Mesh::add_triangle`. Kalau build gagal kirim lognya.
- [ ] Belum diuji visual: rim di menu kecil (dropdown settings), rim di toast saat fade, rim di rail vertikal (Specular 27 menonjol di atas/bawah saja).

## Sesi 58an (Dynamic island muncul juga saat Seven tidak di depan)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil. `build.yml` tidak berubah.
- Masalah: Alt-Tab ke app lain, Seven masih terlihat di belakang (tidak minimize/tray) -> island tidak muncul, karena syaratnya hanya `window.hidden()`.
- [x] `dynamic_island.rs::island_tick`: `away = window.hidden() || viewport.minimized || !ctx.input(|i| i.focused)`; `want = dynamic_island && away && !exiting && ada lagu`. Berlaku juga untuk mini player: di depan = tanpa island, di belakang/tidak fokus = island. Aturan lain di thread island (layar penuh/game, dll.) tidak berubah.
- [ ] Belum diuji: Alt-Tab dari Seven penuh dan dari mini player; klik island lalu Seven kembali fokus (island hilang); dialog file (rfd) yang mengambil fokus akan memunculkan island sebentar.

## Sesi 58ao (seksi Settings "Dynamic island" sendiri)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil. `build.yml` tidak berubah.
- [x] `pages.rs::settings_island` (Windows saja, dipanggil setelah `settings_downloads` di `settings_body`, urutan alfabet): header "Dynamic island" dengan toggle on/off di sisi kanan judul (default ON, `app.dynamic_island`), teks penjelasan, lalu kartu berisi "Gradient dynamic island" dan baris baru "Lyrics in the island" (`island_lyrics`, sebelumnya hanya bisa lewat tombol di kartu island). Isi kartu dinonaktifkan (abu) saat island OFF.
- [x] `section_label` dipecah: `section_label_at` mengembalikan rect header (None bila disembunyikan pencarian) agar grup bisa menaruh kontrol di samping nama; `section_label` memanggilnya. Ikon grup: `icon::MUSIC`.
- [x] Baris Dynamic island + Gradient dihapus dari Appearance. "Outline" tetap di Appearance (umum).
- [ ] Belum dikompil/diuji: posisi toggle di header (ctl rect 60 px dari kanan), `ui.add_enabled_ui` di dalam `settings_card`, pencarian Settings untuk grup baru.

## Sesi 58ap (island: FPS turun setelah beberapa menit)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil, belum diprofil.
- Diagnosis dari kode (BUKAN hasil profil): `island.rs::Text::galley` menandai atlas `dirty` untuk SETIAP baris baru, dan `sync()` menyalin seluruh atlas glyph egui ke `alpha` (konversi per piksel). Jam `m:ss` (`t_now`/`t_end`, dibuat tiap frame walau kartu tertutup) membuat baris baru tiap detik, tiap baris lirik/judul baru juga; atlas hanya membesar -> salinan makin mahal, hitch makin sering/lama. `map` dibersihkan tiap 300 entri sehingga ikut memicu ulang.
- [x] Fix: `Text.seen: HashSet<(char, px bits, weight)>`; `dirty` hanya jika ada glyph BARU. Angka jam dan kata berulang tidak lagi menyalin atlas.
- [ ] Jika masih turun: ukur (log waktu per frame di loop island), curigai `canvas` penuh digambar tiap frame (`WIN_W x WIN_H` software) dan `grid_of` tiap frame saat gradient ON; juga cek apakah jendela utama yang tidak fokus tetap menggambar ulang penuh.

## Sesi 58aq (island: klik speaker = mute / unmute)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil.
- [x] `island.rs`: `Cmd::Mute`, `Hit::Speaker` (zona lingkaran 16 px di `Zones.spk` = kartu x 18, sejajar garis volume), klik (tekan+lepas di speaker) mengirim `Cmd::Mute`; saat sedang bersuara, `vol_hold` = 0 selama 400 ms agar ikon langsung berubah ke speaker bersilang (gambar "vol <= 0.001" yang sudah ada).
- [x] `dynamic_island.rs`: `Cmd::Mute => shell::toggle_mute(self, ctx)` (mute menyimpan volume lama di ctx data `unmute_id`, klik lagi mengembalikannya; jika volume sudah 0 dari slider, kembali ke 0,6 seperti tombol mute di app).
- [ ] Belum diuji di PC.

## Sesi 58ar (perbaikan build, log Actions 10 Des 2026 07:48)
Hanya 2 error (sisanya warning `Id::new` deprecated). `seven.patch` diregenerasi, `git apply --check` bersih. Belum dikompil ulang.
- [x] E0308 `shell.rs::chrome_glass`: cabang `match outline()` mengembalikan `ShapeIdx` vs `()`; cabang 0 dibungkus `{ ...; }`.
- [x] E0599 `widgets.rs::PopupRim::show_rim`: `Context::style()` tidak ada di egui 0.37; radius rim menu kini dari `preset::active().app.panel_radius` (sama dengan `theme::visuals` untuk `menu_corner_radius`).
- Catatan: error dari sesi 58am-58aq lain (Popup::show -> `InnerResponse`, `Mesh::add_triangle`, `Ui::opacity`) lolos kompilasi.

## Sesi 58as (rim specular di luar island bergerigi)
`seven.patch` diregenerasi, `git apply --check` bersih. Belum dikompil.
- Penyebab (dari foto user): `shell::specular_rim` menggambar mesh biasa; egui tidak menghaluskan tepi mesh, jadi pita rim bergerigi, sedangkan rasterizer island sendiri anti-alias.
- [x] `specular_rim`: tiap titik ring kini 4 vertex melintang pita (transparan 1 px di luar tepi, solid di tepi, solid di `t` dalam, transparan 1 px lebih dalam); 1 px = `1/pixels_per_point`. 3 quad per segmen.
- [ ] Belum dilihat di PC. Jika masih kasar: naikkan `arc_n` (sudut) atau tebal `t` (1,6).


## Sesi 58at (island: FPS drop, menu klik kanan, titik tiga, Hide)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil, belum diprofil (video 10 Des 2026 direkam dengan kamera HP dari layar, jadi FPS tidak bisa diukur darinya).
- Diagnosis FPS drop "tiba-tiba" (dari kode, BUKAN profil), urut kecurigaan:
  1. `busy()` (`SHQueryUserNotificationState`) dipanggil di thread render tiap 600 ms; panggilan shell bisa menahan beberapa puluh ms -> hitch berkala. Kini thread `island-busy` sendiri mengisi `static BUSY`, loop render hanya membaca.
  2. Glyph baru (baris lirik berikutnya, terutama CJK) memicu `Text::sync()` menyalin SELURUH atlas egui. Perbaikan 58ap hanya menutup kasus karakter berulang. Kini `Text::warm()` merasterisasi semua glyph lirik/judul/up next/menu sekaligus saat lagu atau lirik berganti (maks 800 glyph baru per panggilan, satu salinan atlas), dan `sync()` memakai ulang buffer (`clear` + `extend`, tanpa alokasi baru).
  3. Tiap frame menghapus, menyalin, dan menyerahkan SELURUH kanvas (WIN_W x WIN_H) ke `UpdateLayeredWindow`. Kini `Canvas::clear_rect`, `Surface::present(.., area)` hanya untuk persegi yang digambar (pulau + menu; `drawn` menyimpan area frame sebelumnya agar sisa gambar terhapus); jendela layered mengecil ke area itu. Pil kecil = update kecil.
  4. `canvas.gradient` digambar tiap frame walau gradient mati (menimpa hitam dengan hitam). Kini dilewati bila `!st.gradient` dan grid sudah ~0.
  5. `SetWindowPos(TOPMOST)` tiap 2 dtk -> 4 dtk; `primary_screen()` tiap 700 ms -> 2 dtk.
  6. Thread island naik ke `THREAD_PRIORITY_ABOVE_NORMAL` (fitur `Win32_System_Threading` ditambah di `Cargo.toml`, tanpa crate baru).
- [x] Diagnostik: frame > 12 ms ditulis `log::warn!("island: slow frame ...")` (maks 1/dtk) dengan rincian: state+input, atlas glyph, present, ukuran kanvas. Bila FPS masih turun: nyalakan Settings > Diagnostics > Save a log, pakai island beberapa menit, kirim `seven.log`; baris itu menunjukkan bagian mana yang lambat.
- [x] Menu klik kanan island: `WM_RBUTTONUP` -> `RCLICK`; menu digambar sendiri oleh rasterizer island (panel gelap, rim ikut gaya outline) karena jendela utama tersembunyi tidak menjalankan `ui`. Isi sama dengan menu lagu di app, urutan sama: Like song/Remove like, Add to playlist, Download/Show in folder, Play next, Add to queue, View queue, Start radio, Share song, lalu Hide dynamic island. `Cmd::Menu(MenuCmd)` -> `dynamic_island.rs::island_menu` memanggil `Action` yang sama lewat `apply`. Add to playlist dan View queue butuh jendela Seven, jadi island ikut membuka Seven (morph yang sama seperti klik island). Share menyalin tautan langsung (`share_pending` biasanya dibaca frame `ui`, yang tidak jalan saat tersembunyi). `State.liked` dan `State.downloaded` (cek disk paling sering 1x/dtk) mengatur label menu.
- [x] Titik tiga (`Hit::More`, `Zones.more`) tepat di bawah tombol next, muncul bersama kartu saat kursor di island; klik membuka menu yang sama di bawahnya. Menu menutup bila klik di luarnya, atau kursor menjauh dari menu dan island > 1,2 dtk; island tetap terbuka selama menu terbuka.
- [x] Hide dynamic island: `App.island_hidden` (tidak disimpan). Island menampilkan notice 3,4 dtk ("Dynamic island hidden" / "It will return when you minimize Seven again"), lalu hilang. Kembali setelah Seven pernah di depan (`!away`) lalu pergi lagi (minimize, tray, atau Alt-Tab).
- [ ] Belum dikompil/diuji di PC. Titik rawan build: `SetThreadPriority`/`GetCurrentThread` (windows 0.62), pola `if let (Some(m), Some(r)) = (an.menu.as_mut(), mrect)` di loop island, `Row`/`Menu` di `island.rs`.
- [ ] Cek di PC: klik kanan pil dan kartu; titik tiga; tiap item menu; Hide lalu minimize lagi; lirik Jepang/Korea tidak lagi tersendat saat baris berganti; baca `seven.log` bila masih tersendat.

## Sesi 58au (Hide island di atas menu, pilih outline di onboarding)
Basis tetap `base-src.zip` + `seven.patch` (diregenerasi, `git apply --check` bersih). Belum dikompil (sandbox tanpa cargo). `build.yml` tidak berubah.
- [x] `island.rs::menu_rows`: "Hide dynamic island" + separator pindah ke paling atas (menu klik kanan dan titik tiga memakai daftar yang sama).
- [x] `onboarding.rs`: step baru `Step::Outline` ("Choose your outline style") di antara Import dan Profile; 4 kartu contoh (Default, Specular 26, Specular 27, No outline), 4 kolom (2 bila sempit), langsung mengisi `app.outline_style` (default tetap Default). Alur: Welcome -> Terms -> Import -> Outline -> Profile.
- [ ] Belum diuji di PC. Onboarding hanya muncul untuk install baru; untuk tes pakai env `YTM_ONBOARD=1`.

## Sesi 58av (rim Specular di luar island ditipiskan)
`seven.patch` diregenerasi, `git apply --check` bersih. Belum dikompil. `build.yml` tidak berubah.
- Penyebab: `shell::specular_rim` tebal 1,6 pt + feather 1 px di KEDUA sisi di luar pita, jadi tampak ~2x island (`Canvas::rim` = 1,3 pt, AA di dalam lebar itu).
- [x] t = 1,3 pt dan ramp 1 px dipusatkan di tiap tepi pita. Berlaku untuk Specular 26 dan 27 di rail, player, toast, menu, sampel onboarding. `island.rs` TIDAK diubah (user: sudah perfect, jangan diganggu). Gaya Default tidak berubah.
- [ ] Belum dilihat di PC.

## Sesi 58aw (jam Clock mode ikut Specular 26/27)
`seven.patch` diregenerasi, `git apply --check` bersih. Belum dikompil (sandbox tanpa cargo). `build.yml`, `Cargo.toml`/`Cargo.lock` tidak berubah (`skrifa` sudah dependensi).
- [x] File baru `src/ui/glass_digits.rs`: digit + titik dua dirasterisasi dari outline InterDisplay (badan putih 24%, rim 1,3 pt, rumus cahaya sama dengan `specular_rim`), disimpan sebagai tekstur per ukuran/gaya; saat transisi split/centered tekstur diskalakan. `theme::CLOCK_DISPLAY` jadi `pub`.
- [x] `nowplaying.rs::clock_body`: hanya outline 1/2 memakai digit kaca; Default (0) dan No outline (3) tetap digit putih solid seperti lama (permintaan user, jangan diubah).
- Kecerahan badan digit = konstanta `BODY` di `glass_digits.rs`.
- [ ] Belum dilihat di PC (hanya simulasi gambar di Python). Jika build error, cek `glass_digits.rs` (API skrifa 0.44, `egui::ColorImage`).

## Sesi 58ax (onboarding ringkas, menu island = menu app, huruf hilang)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil (sandbox tanpa cargo). `build.yml`, `Cargo.toml`/`Cargo.lock` tidak berubah.
- [x] `onboarding.rs`: kartu 460 px, tinggi mengikuti isi (animasi), titik langkah, tombol selebar kartu, logo `shell::mark`; hanya layar transfer Spotify yang 860x640. Welcome sekarang pakai tombol "Get started" (bukan klik di mana saja). Preview disetujui user: https://claude.ai/artifact/8GqQ1F1MEfzNGLewKywGXW
- [x] Menu island: kode menu sendiri DIHAPUS (`MenuCmd`, `menu_rows`, dst.). File baru `src/ui/island_menu.rs` menjalankan `widgets::song_menu` yang asli di egui context tersendiri (plus "Hide dynamic island" paling atas), dilukis ke gambar premultiplied dan ditampilkan island; pointer dikirim balik (`Cmd::MenuOpen/MenuPointer/MenuClose`). Kalau menu app berubah, island ikut otomatis (permintaan user: jangan buat menu terpisah). `WIN_H` island 340 -> 660 agar menu muat.
- [x] Huruf hilang di island (judul, lirik, menu): penyebab dari 58ap, atlas hanya disalin saat ada (karakter, ukuran) baru, padahal egui membuat glyph baru per posisi sub-piksel. Sekarang disalin kalau ada slot `uv_rect.min` baru (`Text::slots`).
- [ ] Belum diuji di PC. Kalau build merah, cek `island_menu.rs` (API egui 0.37: `TexturesDelta` HashMap+SmallVec, `RawInput`, `tessellate`).
- Tes: onboarding (`YTM_ONBOARD=1`), klik kanan/titik tiga island (hover, Like, Download, Add to playlist membuka Seven, Hide), lirik panjang beberapa menit.

## Sesi 58ay (weekly recap + outline kartu statistik Settings)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil. `build.yml`/`Cargo.toml`/`Cargo.lock` tidak berubah.
- [x] `stats.rs`: log harian (`days`: detik + lagu yang terhitung, disimpan 21 hari) + `recap_seen`. Data baru terkumpul mulai versi ini.
- [x] File baru `src/ui/recap.rs`: dialog recap (Senin-Minggu), tombol "Save image" (screenshot viewport, dipotong ke kartu, PNG via rfd), kartu Home muncul sejak minggu baru bila minggu lalu >= 5 plays sampai View/Dismiss.
- [x] `pages.rs`: tombol "Weekly recap" di kartu teratas Settings (minggu lalu bila cukup data, kalau tidak minggu berjalan); kartu + 4 kotak ikut Specular 26/27; Default tetap, No outline polos.
- Jam gaya iPhone: user bilang tidak usah.
- [ ] Belum diuji di PC (termasuk Save image).

## Sesi 58az (Output di menu island)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil.
- [x] Menu island: "Output" di bawah "Hide dynamic island"; diklik, isi menu berganti jadi daftar device yang SAMA dengan tombol output player (`pages::output_device_rows` + `set_output_device`, dipakai popup app juga). Pilih device -> menu tutup.
- [ ] Belum diuji di PC.

## Sesi 58ba (outline khusus dynamic island)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil.
- [x] Setting baru di seksi Dynamic island: "Dynamic island outline" (4 pilihan) + "Follow the general outline" (default OFF). Menu island ikut gaya island. Nilai awal island = outline general yang lama (tampilan tidak berubah saat update); onboarding mengisi keduanya.
- [x] Appearance > Outline: link "To change the dynamic island's outline, go here" -> scroll ke seksi island (`island_jump`).
- Teks onboarding jadi "You can change it later in Settings."

## Sesi 58bb (island dibuka dengan klik)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil.
- [x] Setting "Open on hover" (default ON = seperti sekarang). OFF: klik pill untuk membuka, klik kartu terbuka -> buka Seven; menutup saat kursor pergi (`State::hover`, `Anim::clicked`). Intip lagu baru & klik kanan tetap seperti biasa.
- [ ] Belum diuji di PC.

## Sesi 58bc (kapan island muncul)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil.
- [x] `App::island_listening`: island hanya muncul setelah lagu benar-benar main (tidak kedip saat startup / minimize sebelum play). Pause dari island -> tetap 30 dtk (batal bila Seven ke depan). Pause dari app/media key -> hilang sampai play lagi. Jeda loading antar lagu (playing_gen != wanted_gen) tidak dihitung pause; batas 15 dtk.
- [ ] Belum diuji di PC.

## Sesi 58bd (seekbar Clock mode ditipiskan)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil.
- [x] `nowplaying.rs::clock_body`: tebal bar saat idle 10 -> 5, saat hover/drag tetap 12.

## Sesi 58be (perbaikan build, log Actions 11 Des 2026 07:41)
Hanya 2 error (sisanya warning), keduanya di `recap.rs` (tombol "Save image", sesi 58ay). `seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil ulang. `build.yml`, `Cargo.toml`/`Cargo.lock`, `RELEASE_NOTES.md` tidak berubah.
- [x] E0433 `egui::UserData` dan E0599 `egui::Event::Screenshot` tidak ada di egui 0.37. Diganti `ctx.request_screenshot(move |image| write_png(..))`, API yang sama dengan `ui/dev.rs`. Field `Open::saving` dihapus.
- ATURAN: screenshot di egui 0.37 selalu lewat `ctx.request_screenshot(callback)`.
- Catatan: pemeriksaan borrow Rust baru jalan setelah error tipe bersih, jadi build berikutnya bisa memunculkan error lain. Kirim lognya bila gagal.
- [ ] Belum diuji di PC: Weekly recap > Save image.

## Sesi 58bf (setting bahasa: System / English / Indonesia)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil.
- [x] `src/i18n.rs` baru: `t(teks)` + tabel Indonesia; dipasang di helper (pill, chip, menu, baris/judul Settings, dropdown, toast, sapaan, tanggal). Key `language` (system/en/id), default system (pengguna lama tanpa key juga system). Baris "Language" di Appearance.
- Permintaan lama "SEMUA teks full English" kini: teks di kode tetap Inggris, terjemahan lewat tabel. Teks baru perlu ditambah ke tabel.
- [ ] Belum diterjemahkan: deskripsi Settings, onboarding, dialog update/recap/offline, kartu bantuan, teks dinamis (berisi angka/nama).

## Sesi 58bg (lanjutan terjemahan Indonesia)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil.
- [x] Diterjemahkan: deskripsi Settings, onboarding, notif offline/online, dialog update dan riwayat versi, kartu shortcut, weekly recap.
- [ ] Masih Inggris: teks Terms, toast, teks dinamis (berisi angka/nama), sebagian halaman lain (transfer, jam, playlist). Bila build merah, cek pembungkus `crate::i18n::t(..)` di file dialog.

## Sesi 58bh (bahasa di halaman Welcome onboarding)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil.
- [x] Opsi System dihapus (juga di Settings): hanya English dan Indonesia. Tanpa pilihan tersimpan, awalnya mengikuti bahasa tampilan Windows. (Menggantikan sesi 58bf soal System.)
- [x] Welcome: dua tombol bahasa berbendera (Indonesia, Union Jack) di atas "Get started", logo tetap logo Seven. Preview disetujui user: https://claude.ai/artifact/HEPL4xR4MN7qj4j2epgV7M
- Tes onboarding: `YTM_ONBOARD=1`.

## Sesi 58bi (kontrol liquid glass, sesuai video referensi user)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil. Preview: https://claude.ai/artifact/HEPL4xR4MN7qj4j2epgV7M (board Glass).
- [x] `widgets::glass_plate`, `pressed`, `switch_paint`. Toggle (Settings, antrean, now playing) jadi lensa saat ditahan; icon button/pill/chip bertepi kaca dan membesar saat ditekan; sorotan menu meluncur.
- [ ] Belum: panel menu/jendela tembus pandang (butuh backdrop blur), slider berknob kaca, tab meluncur, pembiasan asli (shader).

## Sesi 58bj (tombol player, slider, outline specular)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil.
- [x] `glass_plate` ikut setting Outline (Specular 26/27 = rim lama). `glass_key` untuk tombol transport bar + mini; `glass_knob` untuk slider.
- [ ] Belum: panel tembus pandang, sorotan dropdown meluncur, tab, tombol onboarding, bar Mochy datar (mini seek, volume now playing) sengaja tanpa knob.

## Sesi 58bk (gerakan liquid glass)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil (sama seperti 58be-58bj).
- [x] `widgets::{spring,pressed,pull,glint,bloom}`: pegas, toggle/sorotan menu melar, menu & dialog mekar (`ctx.set_transform_layer`, belum pernah dipakai di repo: cek bila build gagal), kilau ikut kursor, tombol tertarik. Tab bar sudah punya efek melar sendiri.
- [ ] Belum: dropdown selain context menu untuk sorotan meluncur, pembiasan/penyatuan bentuk (shader).

## Sesi 58bl (pill sidebar disamakan)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil.
- [x] `ui/tabbar.rs`: pill pakai `glass_plate` (ikut Outline), `spring`, lensa saat ditahan, `glint`.

## Sesi 58bm (jendela: onboarding + dialog)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil (sejak 58be).
- [x] Onboarding: pop (`pop_scale`), rim kartu, tombol `wide` dan pilihan bahasa kaca. Dialog (shortcut, share lirik, catatan rilis, riwayat versi, playlist, hapus) `window_rim`. Recap sudah punya rim.

## Sesi 58bn (tombol artist + play/pause carousel)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil.
- [x] `widgets::glass_disc`; dipakai `circle_action_sized` (Shuffle/Search/More di header koleksi), `disc_at` (info/star artist), "+" Latest Release. `play_disc` artist (putih) membal + rim Outline. Pill Play/Pause carousel (`hero.rs`) pakai `glass_plate` + `pull` + `glint`.

## Sesi 58bo (player penuh: Best Part, bintang, tiga titik, output, sleep, label kualitas)
`seven.patch` diregenerasi, `git apply --check` bersih. BELUM dikompil.
- [x] `widgets::{specular_on, glass_shape}`: hanya Specular 26/27 yang dapat liquid glass (rim, pegas, kilau); Default dan No outline tetap tampilan lama. Dipakai di nowplaying.rs untuk 6 kontrol itu.

## Sesi 58bp (default outline pengguna baru + pilihan outline island di onboarding)
`seven.patch` diregenerasi dari `base-src.zip` + patch sesi 58bo, `git apply --check` ke base bersih lolos, hasil identik dengan work tree. BELUM dikompil (sandbox tanpa cargo). `build.yml` tidak berubah.
- Permintaan user: pengguna baru default outline umum = Specular 26 dan outline island = Default; di onboarding, di bawah pilihan outline umum ada pilihan outline dynamic island (dengan preview), di bawahnya opsi "Follow the general outline"; semuanya tetap bisa diubah di Settings.
- [x] `mod.rs`: `outline_style` tanpa key tersimpan sekarang default 1 (Specular 26), tadinya 0. `island_outline` tanpa key tetap jatuh ke `outline_style` lama / `island_specular` lama, lalu 0 (Default). Jadi install baru = 26 + island Default; pengguna lama yang sudah menyimpan pilihan TIDAK berubah. `island_follow_outline` default tetap OFF.
- [x] `onboarding.rs::outline`: tiga bagian. (1) "General outline": 4 contoh (2x2, tinggi 92). (2) "Dynamic island outline" (hanya `cfg!(windows)`): 4 contoh berbentuk pil hitam island (2x2, tinggi 80; cover, garis teks, equalizer), mengisi `app.island_outline`. (3) baris "Follow the general outline" dengan switch (`pages::toggle_at`). Saat follow ON, contoh island diredupkan (opacity 0,4), tidak bisa diklik, dan menampilkan pilihan umum, sama seperti di Settings.
- [x] Memilih outline umum di onboarding TIDAK lagi ikut mengisi `island_outline` (dulu menyalin). `outline_tile` dapat parameter `island` dan `enabled`; helper baru `group_label`.
- [x] `i18n.rs`: tambah "General outline" -> "Garis tepi umum" (teks lain sudah ada di tabel).
- [x] `RELEASE_NOTES.md`: bagian "Outline for new installs".
- [ ] Belum dikompil. Risiko: `Ui::multiply_opacity` di dalam `ui.scope`, `pages::toggle_at` dari onboarding (memakai ctx data "accent", jatuh ke RED bila belum diset di frame onboarding: cek warna switch), tinggi kartu onboarding di langkah Outline sekarang lebih tinggi (~620 px; di jendela pendek ScrollArea yang menggulung).
- Tes: `YTM_ONBOARD=1`, lihat langkah Outline: contoh terpilih awal = Specular 26 (umum) dan Default (island); nyalakan Follow -> contoh island meredup dan ikut umum; lalu cek Settings > Appearance > Outline dan Settings > Dynamic island memuat nilai yang sama. Install baru sungguhan: hapus data setting eframe dulu.

## Sesi 58bq (kartu "Jump back in" jadi liquid glass)
`seven.patch` diregenerasi dari `base-src.zip` + patch sesi 58bp, `git apply --check` ke base bersih lolos, hasil identik dengan work tree. BELUM dikompil (sandbox tanpa cargo). `build.yml` tidak berubah. Preview yang disetujui user: https://claude.ai/artifact/CtMgZ3GW7ZoBuGiaNAdjgD
- [x] `hero.rs::jump_back_in`: bila `widgets::specular_on()` (Specular 26/27), `rect` kartu dipindah lewat `widgets::pull` (condong ke kursor saat ditekan), lalu `glass_plate` (rim sesuai Outline) + `glint` (cahaya di bawah kursor). Cover, teks, titik tiga dan titik "sedang diputar" mengikuti `rect` baru. Default dan No outline: fill + garis hover lama PERSIS.
- Gerakan lain tidak berubah: dip 4% saat ditekan, naik 2 px saat hover, animasi masuk, geser antar kartu, marquee, menu klik kanan.
- [x] `RELEASE_NOTES.md`: bagian "Liquid glass Jump back in".
- [ ] Belum dikompil. Risiko: `widgets::pull(&ctx, &resp, rect)` (`resp` masih dipakai sesudahnya), `glass_plate(cu.painter(), ..., 1.0)` di dalam child Ui yang `multiply_opacity(t_in)` (rim mungkin tidak ikut fade penuh saat animasi masuk 0,4 dtk; cek visual).

## Sesi 58br (klik kanan di player bar)
Permintaan: "player bar dibawah bisa klik kanan dan muncul menu seperti yang lain". `seven.patch` diregenerasi dari `base-src.zip` + patch sesi 58bq + perubahan ini; `git apply --check` ke base bersih lolos, hasil identik dengan work tree, daftar file sama. BELUM dikompil (sandbox tanpa crate/jaringan). `build.yml` tidak berubah.
- [x] `shell.rs::player_bar`: `pill` = `ui.interact(cap, "bar-pill", Sense::click())` didaftarkan PERTAMA (di bawah semua tombol), jadi bagian kosong kapsul ikut menangkap klik kanan. `heard`/`heard_liked` (lagu yang sedang didengar, sama seperti menu More) dipindah ke atas. Closure `bar_menu(&resp, &mut app.actions)` = `menu_popup(Popup::context_menu(resp), MENU_W, song_menu + pin_song_row)` (sama dengan kartu Home dan hasil pencarian). Dipasang di: pill, shuffle, prev, play, next, repeat, sampul, judul, nama artis, Up next, Lyrics.
- [x] Permintaan lanjutan: tombol More (titik tiga) juga memakai menu penuh yang sama (`menu_popup(Popup::menu(&r))` + `song_menu` + `pin_song_row`, lagu = `heard`); menu favourite-only lama dihapus. Id popup tetap `bar-r`/`more`, jadi logika sembunyi volume tidak berubah.
- Tidak dipasang (sengaja): volume, seekbar. Tanpa lagu: tidak ada menu.
- [x] `RELEASE_NOTES.md`: bagian "Right click on the player bar".
- [ ] Belum dikompil. Risiko: closure `bar_menu` meminjam `heard`/`heard_liked` sementara `show_rim` More memakai `heard.clone()` (keduanya pinjam baca, harusnya aman); klik kiri di bagian kosong kapsul sekarang ditelan `pill` (dulu tembus ke bawah). Cek visual: klik kanan di sela tombol, dan menu muncul ke atas karena bar di dasar jendela (`menu_popup` memilih arah otomatis).

## Sesi 58bs (latar liquid glass untuk jendela)
Permintaan: "latar liquid glassnya untuk jendela jendela". `seven.patch` diregenerasi dari `base-src.zip` + patch sampai 58br; `git apply --check` ke base bersih lolos, hasil identik work tree. BELUM dikompil. `build.yml` tidak berubah.
- [x] `widgets.rs`: `glass_fill(c)` (warna sama, alpha 200 bila `specular_on()`), `glass_sheen(p, rect, radius)` (8 kapsul putih 0,9% bertumpuk dari tepi atas, tinggi maks 110 px), dan `window_rim` kini juga memanggil `glass_sheen` + `glint` bila `specular_on()`. Dipakai oleh semua pemanggil `window_rim` (dialog playlist/hapus/about/collaborate, share lirik, catatan rilis, riwayat versi, shortcut).
- [x] `notes::surface()` dan frame `help.rs`: fill lewat `glass_fill`, stroke abu-abu dibuang bila Specular (rim yang menjadi tepi). Onboarding: fill `glass_fill`, `glass_sheen` + `glint` di kartu, stroke abu hanya untuk Default/No outline.
- Tidak diubah (sengaja): kartu Recap (menjadi gambar "Save image", tetap solid), scrim latar (`shade(0.55)`), Default dan No outline PERSIS seperti sebelumnya.
- Batas: egui tidak bisa mem-blur halaman di belakang, jadi "kaca" = fill tembus pandang + sheen + glint; blur sungguhan tidak mungkin.
- [ ] Belum dikompil. Cek visual: keterbacaan teks di atas fill alpha 200 (kalau terlalu tembus, naikkan di `glass_fill`), sheen dan glint digambar DI ATAS isi kartu lewat `window_rim` (sangat tipis), `Stroke::NONE` di `help.rs` (`Stroke` sudah diimpor).

## Sesi 58bt (cahaya pointer di jendela dibuat halus)
Permintaan: "cahaya bulat yang mengikuti cursor di jendela-jendela bisa dibikin smooth, atau dihilangkan?" Pilihan: DIPERTAHANKAN tapi dihaluskan. `seven.patch` diregenerasi dari `base-src.zip` + patch sampai 58bs; `git apply --check` ke base bersih lolos, daftar file sama (75). BELUM dikompil. `build.yml` tidak berubah.
- Penyebab tampilan aneh: `widgets::glint` dulu = 3 lingkaran `circle_filled` bertumpuk (alpha 0,025 tiap lapis), jadi pinggirnya keras dan berundak; radius 0,45 x sisi terpendek (di dialog sangat besar) dan hanya mengikuti sumbu X (Y tetap di tengah).
- [x] `widgets::glint` ditulis ulang: satu `egui::Mesh` radial (titik tengah + 14 cincin x 40 segmen), alpha puncak 0,07 turun dengan smoothstep ke 0 di tepi. Mengikuti pointer di X dan Y (dijepit agar lingkaran tetap di dalam bentuk), radius maks 150 px. Warna dari `theme::glass` (putih di dark, hitam di light), alpha pra-kali per cincin. Semua pemanggil (`window_rim`, `glass_key`, `glass_shape`, `glass_disc`, `icon_button`, rail, Jump back in, onboarding, pill carousel) otomatis ikut; tanda tangan fungsi tidak berubah.
- [x] `RELEASE_NOTES.md`: bagian "Smooth light on glass".
- Bila masih terlalu terang/terlihat: turunkan `theme::glass(0.07)` atau radius maks 150 di `glint`; untuk menghilangkan sama sekali di dialog, hapus satu baris `glint(&p, resp.rect);` di `window_rim`.
- [ ] Belum dikompil. Risiko: `Color32::from_rgba_premultiplied` + `Painter::add(Shape::mesh)` (API egui 0.37 sama dengan `shell::gradient`); mesh 561 vertex per glint (murah, hanya satu yang digambar per frame di bawah pointer).
- [x] Lanjutan 58bt ("yang di card musik dan tombol-tombol juga di-smooth"): kartu "Jump back in", pill carousel, dan semua tombol kaca sudah memakai `glint` yang sama, jadi otomatis halus. Tambahan: `glint` kini fade-in smoothstep 14 px (maks 30% sisi terpendek) dari tepi bentuk, supaya cahaya tidak muncul mendadak saat kursor masuk. Tanpa state, jadi aman terhadap rect yang bergeser (hover naik / pull).

## Sesi 58bu (Settings dipecah per grup)
Permintaan: buka Settings -> yang muncul tetap Account + kartu statistik, lalu kartu tiap grup (Appearance, Discord, Discord card, Last.fm, dst). Menekan satu kartu membuka halaman berisi opsi grup itu saja, dengan tombol back liquid glass di kiri atas yang bertuliskan nama grup dan kembali ke Settings. Kotak pencarian tetap di atas dan hasilnya lintas halaman. Preview HTML disetujui user dulu ("good kerjakan"). `seven.patch` diregenerasi dari `base-src.zip` + patch sampai 58bt + perubahan ini; `git apply --check` ke base bersih lolos. BELUM dikompil (sandbox tanpa cargo/crate/jaringan; hanya cek keseimbangan kurung dan cocokkan API dengan pemakaian yang sudah ada). `build.yml` tidak berubah.
- [x] `ui/mod.rs`: field baru `settings_group: Option<String>` (grup yang halamannya terbuka; None = home Settings). Field `island_jump` dan `about_jump` DIHAPUS (diganti membuka halaman grup).
- [x] `pages.rs`: `SettingsSearch` + `only: Option<String>` (hanya satu grup digambar) dan `collecting: bool`. `section_label_at` memakai `only` (`shown = only == title`); di halaman grup judul grup tidak digambar (pil sudah memberi nama), kecuali "Dynamic island" yang switch-nya berdiri di baris itu. Ikon grup dipindah ke `paint_group_mark` (dipakai judul dan kartu).
- [x] `settings_body` kini 3 cabang: ada kata di kotak -> seluruh grup tersaring (seperti sebelumnya, `settings_groups_all`); ada `only` -> `settings_group_page` (memanggil fungsi grup yang sesuai); selain itu home = `settings_account` + `settings_profile` (tidak diubah) + `settings_tiles`. `SETTINGS_GROUPS` = daftar (nama, deskripsi) berurutan seperti dulu; "Discord card" hanya bila Discord aktif, "Dynamic island" hanya Windows. "Listen together" membuka `jam_open` langsung.
- [x] `settings_head`: di halaman grup, `pill(nama grup, CHEVRON_LEFT)` menggantikan judul "Settings"; kotak pencarian tetap. Saat kotak berisi kata, tidak ada "di dalam grup" (hasil lintas halaman, pil tidak tampil); dikosongkan -> kembali ke halaman grup tadi.
- [x] Daftar baris untuk pencarian (`SettingsRows`) dulu terisi karena seluruh halaman digambar tiap frame. Sekarang hanya `settings_collect`: sekali per kunjungan Settings (kunci = `app.page_changed`), seluruh halaman digambar tak terlihat (`UiBuilder::invisible`, `id_salt("settings-collect")`, rect di luar layar) dengan `collecting = true`; `settings_row_shown` hanya mencatat saat `collecting` (kalau tidak, daftar tumbuh tiap frame).
- [x] Logo (`tabbar.rs`) -> `settings_group = Some("About Seven")`; tap tab Settings -> `settings_group = None`; link Outline di Appearance -> `Some("Dynamic island")`. Semua + flag `settings-to-top`.
- [x] Bug dari screenshot user: Listen together terbuka dari hasil pencarian ("liste") tampil kosong + "Nothing in Settings matches" karena kata pencarian masih aktif. `settings()` kini mengosongkan pencarian saat `jam_open`. Pil back di `jam.rs` berubah "Account" -> "Settings".
- [x] `i18n.rs`: terjemahan Indonesia untuk deskripsi kartu. `RELEASE_NOTES.md`: bagian "Settings in groups".
- [ ] Belum dikompil. Risiko terbesar: `egui::UiBuilder::new().invisible()` (API egui 0.37, belum dipakai di tempat lain), dan menggambar seluruh Settings tak terlihat sekali per kunjungan (kalau ada hitch di frame pertama, pindahkan ke tiap beberapa frame atau cukup saat kotak pencarian pertama kali diketik). Cek visual: tinggi kartu 72 px; judul/deskripsi kartu tidak terpotong; pil back tidak menumpuk dengan foto profil di sudut kanan; Discord > aktifkan lalu cek kartu "Discord card" muncul; ketik di kotak saat berada di halaman grup lalu kosongkan.
- [x] Lanjutan 58bu (permintaan user): kartu grup SATU KOLOM saja (bukan 3 per baris; logika `cols` dihapus, tiap kartu selebar kolom). `section_icon` + "Storage" => `FOLDER_OPEN`, "Diagnostics" => `HISTORY` (sebelumnya tidak punya ikon; font ikon hanya punya konstanta di `theme::icon`). Ikon ini juga muncul di judul grup saat pencarian. Belum dikompil.
- [x] Lanjutan 58bu (permintaan user): tombol avatar kanan atas (`fx::profile_button`) dari DALAM grup tetap ke Account. Klik kini juga `settings_group = None`, `settings_search.clear()`, `jam_open = false` (sebelumnya hanya `Go(Settings)` + `settings-to-top`, yang tidak keluar dari grup karena halamannya sama). Belum dikompil; `app.settings_group` dst. field privat `ui::App`, `fx` adalah modul anak `ui` sehingga bisa diakses.
- [x] Lanjutan 58bu #2 (permintaan user, MENGGANTI bagian "Account tetap di atas" di atas): Account sekarang GRUP, kartu stat (`settings_profile`) paling atas di home. `SETTINGS_GROUPS` + ("Account", "Name, photo and sign in") PERTAMA; `settings_group_page`: "Account" => `settings_account`; home = `settings_profile` + `settings_tiles` (tanpa `settings_account`). Mode pencarian/collect tetap memanggil `settings_account` dulu. "Name on Home" (`settings_field`) dan foto profil dipindah dari kartu stat ke kartu `settings_account` sebagai `setting_row`: "Name on Home", "Profile photo" (pill Choose photo), dan "Account photo" (pill Use account photo, hanya bila `fx::has_photo`), lalu baris sign in/out/Channel seperti semula. Avatar kanan atas (`fx::profile_button`) kini `settings_group = Some("Account")` (bukan home). i18n ditambah.
- [x] FIX restore down (laporan user: setelah restore dari maximize, window kadang ikut ukuran mini player; foto: Settings di window sekecil strip). Penyebab: `Mini::resize` ke full dengan `maximize = true` mengirim `InnerSize` lalu `Maximized(true)` dari window berukuran strip; Windows mengingat ukuran saat maximize (ukuran strip, atau yang belum sempat berubah) sebagai ukuran restore-down. Kode lama hanya membetulkan yang DISIMPAN ke disk (`full_window()` + `restored_max`), bukan yang terjadi langsung. `mini.rs::tick`: bila `restored_max` ada dan `maximized == Some(false)` (user menekan restore), panggil `restore_down(ctx, p)` = `OuterPosition` (hanya bila skala monitor sama dan `visible`) + `InnerSize(p.size_at(zoom))`, lalu `restored_max = None`. Risiko: window sempat tampil kecil sekejap sebelum ukuran dikirim (Windows restore dulu, baru perintah kita sampai); belum dikompil. Cek: mini player -> kembali ke full saat maximize -> tekan tombol restore tengah -> harus kembali ke ukuran/posisi sebelum maximize.

## Sesi 58bv (setelan Fix flicker dihapus; 1 px ekstra selalu aktif)
- Temuan user: kedip saat tekan Windows / Start menu / volume F7-F8 HANYA terjadi bila window MAXIMIZE; bila window dalam keadaan restore lalu diperbesar sendiri sampai selebar layar, tidak pernah kedip. User bertanya: bisakah maximize tidak kedip, atau maximize diganti jadi "restore yang selebar layar" supaya setelan Fix flicker bisa dihapus.
- Analisis: kedip = DWM/driver mempromosikan window yang PERSIS menutup monitor ke independent flip, lalu overlay (Start, flyout volume, Alt+Tab) menurunkannya lagi. Window restore yang diperbesar tangan hampir pasti TIDAK persis seukuran monitor (selisih beberapa px / bingkai), jadi tidak pernah dipromosikan. Itu efek yang sama dengan 1 px ekstra (sesi 41/54), bukan sesuatu yang diberikan status restore. Maka "maximize palsu" (restore selebar layar lewat `SetWindowPos`) tidak memberi apa-apa di atas 1 px ekstra, tetapi menyentuh `mini.rs` (`was_maximized`, `restored_max`, `Step::Settle(None)`), `mod.rs` (`fit_window_to_monitor`, `settle_after_window_change`), dan persist window eframe. Tidak dikerjakan. DUGAAN, belum dibuktikan di PC.
- [x] `titlebar.rs`: `overscan()` tidak lagi membaca setelan; selalu 1 bila `rcWork` == `rcMonitor` (taskbar disembunyikan / tidak ada), selain itu 0 (taskbar terlihat = window tidak menutup monitor = tidak ada flip, tidak ada biaya). Dihapus: `FIX_FLICKER`, `set_fix_flicker`, `frame::relayout`.
- [x] `mod.rs`: field `fix_flicker`, pembacaan (`get("fix_flicker")`), `titlebar::set_fix_flicker(...)` per frame, dan `storage.set_string("fix_flicker", ...)` dihapus. Key lama di `app.ron` diabaikan.
- [x] `pages.rs`: baris Settings > Window > Fix flicker dihapus (beserta `divider` pasangannya). `i18n.rs`: entri "Fix flicker" dihapus. RELEASE_NOTES: bagian "No flicker when maximized".
- RISIKO: sesi 54 membuktikan 1 px ekstra menurunkan FPS di PC user (komposisi DWM menggantikan flip). Setelan itu dulu default OFF karena itu. Kini semua pengguna dengan taskbar auto-hide membayar biayanya. Bila FPS turun lagi saat maximize: kembalikan setelan (default ON/OFF sesuai pilihan user) atau uji jalur lain (mis. jendela 1 px lebih lebar di sisi lain, atau mematikan `DwmExtendFrameIntoClientArea`).
- `seven.patch` diregenerasi (`git diff --binary --no-renames` dari base), `git apply --check` bersih ke `base-src.zip`, pohon hasil == pohon kerja. Belum dikompil.

## Sesi 58bw (latar gradient playlist jadi hitam saat scroll jauh, dari video user)
- Konfirmasi user atas 58bv: "FINALLY WORK, FPS ga turun" (kedip saat maximize hilang, FPS aman; 1 px ekstra selalu aktif TERBUKTI jalan di PC user, walau FPS sedikit turun menurut user).
- Laporan: di playlist, scroll agak jauh lalu latar TIBA-TIBA hitam; seharusnya tetap gradient. Video `VID_20261212_122711.mp4` dan `VID_20261212_122721.mp4` (HP merekam layar; playlist "chill" dan "kota dan malam"): gradient ungu terang di atas, lalu gelap setelah scroll.
- AKAR (dari kode, bukan dari video): `pages::page_wash` memberi `shell::cover_wash` rect yang dimulai dari `ui.cursor().min.y - 18` (ikut scroll, naik tiap scroll). `cover_wash` hanya mengikuti rect baru bila terlihat SAMA dua frame berturut-turut, jadi saat scroll rect lama bertahan (wash diam di layar), lalu begitu scroll berhenti sebentar rect baru diterima dan wash LONCAT naik keluar layar = hitam (`ground`) mendadak. Gradient itu juga memang habis (`vgradient` ke `ground`) dalam kira-kira satu tinggi layar dari puncak halaman.
- [x] `pages.rs::page_wash`: rect kini DIPASANG KE JENDELA: `top = screen.top()`, tinggi = `max(COVER + 250, screen.height()) + (ui.clip_rect().top() - screen.top()).max(0)` (puncak viewport scroll, tetap di layar, menggantikan posisi awal halaman). Tidak bergantung pada scroll, jadi tidak ada loncatan dan gradient tetap di belakang daftar. Berlaku untuk semua pemanggil `page_wash` (playlist, album, koleksi lain di `pages.rs:1648/1664/2878`).
- Efek samping yang diterima: gradient tidak ikut menggulung ke atas bersama header (tetap di tempat). Tampilan di scroll 0 hampir sama (selisih beberapa px karena margin awal halaman tidak diukur persis).
- [ ] Belum dikompil/diuji di PC. Cek: playlist panjang, scroll jauh lalu berhenti = latar tetap gradient; pindah playlist = cross-fade wash tetap jalan; ubah ukuran window = wash menyesuaikan (rect baru diterima setelah dua frame). Home (`hero.rs`) TIDAK disentuh.
- `seven.patch` diregenerasi (`git diff --binary --no-renames` dari base), `git apply --check` bersih, pohon hasil == pohon kerja.

## Sesi 58bx (hapus "Blobs on pages" + grup "Discord card" digabung ke "Discord")
- Permintaan user: (1) hapus fitur Blobs on pages, (2) pengaturan di grup Discord card dimasukkan ke grup Discord.
- [x] Blobs on pages DIHAPUS (setelan default-nya sudah OFF, jadi tampilan default tidak berubah). `mod.rs`: field `page_blobs`, pembacaan `get("page_blobs")`, `storage.set_string("page_blobs", ...)`, dan cabang repaint `playing && page_blobs && anim_bg && !disable_blur && pages_bg_moves(...)` dihapus (tanpanya jatuh ke cabang `playing || buffering` yang sama seperti saat OFF). `shell.rs`: `pages_bg_moves` dihapus; `page_ground` = hitam (terang: `theme::bg()`), `_app` tak terpakai; `background()` kini hanya menjaga jam `bg_time` (dipakai Now Playing) lalu mengisi `base_color` dan hitam/`theme::bg()`; seluruh pelukisan seni/gradient blob di dalamnya dihapus; `use crate::shader::Params` dihapus (tak terpakai lagi di file itu). `pages.rs`: baris Appearance > "Blobs on pages" + `divider` dihapus. `i18n.rs`: keterangan baris itu dihapus. TIDAK disentuh: `page_mode`, `look.app.page_bg`, `home_tint` (Home tint tetap ada), wash cover per halaman (`page_wash` / `cover_wash`), `fx`/Now Playing backdrop.
- Setelan lama `page_blobs` di `app.ron` diabaikan. Pengguna yang dulu menyalakannya kembali ke latar hitam polos.
- [x] Grup "Discord card" dihapus dari `SETTINGS_GROUPS`; tile "Discord" kini berbunyi "Show what you're playing and customize your card" (i18n: "Tampilkan lagu yang diputar dan atur kartumu"; entri "Show what you're playing" dan "Customize your card" dihapus dari `i18n.rs`). `settings_connections`: kartu kedua (Lead with the song, Show audio quality, Customize the card, Activity, Name) tidak lagi punya `section_label("Discord card")`, cukup `ui.add_space(12.0)` + `settings_card` di bawah kartu saklar Discord, tampil hanya bila `discord_enabled`. Baris-barisnya kini tercatat di seksi "Discord" untuk pencarian Settings. Dihapus pula: pengalihan `settings_group == "Discord card"` -> `None` di `settings()`, cabang `"Discord card"` di `settings_tiles`, `paint_group_mark`, `section_icon`, `settings_group_page` (kini `"Discord" | "Last.fm"`).
- [ ] Belum dikompil/diuji di PC. Cek: Settings > Discord (saklar mati = hanya saklar; nyala = kartu kedua di bawahnya), pencarian "Lead with the song" membuka grup Discord, tile Discord card sudah tidak ada, halaman playlist/album latar tetap hitam + gradient cover, Appearance tidak punya baris Blobs.
- `seven.patch` diregenerasi (`git diff --binary --no-renames` dari base), `git apply --check` bersih, pohon hasil == pohon kerja.

## Sesi 58by (cahaya pointer: masih kelihatan seperti lingkaran)
- Permintaan user (dengan screenshot kartu "Cancer" di Jump back in): cahaya yang mengikuti kursor dibuat lebih smooth lagi supaya tidak terlalu kelihatan lingkaran; juga di jendela, onboarding, dll. (ide-ide lain dari Claude: "nanti saja").
- Analisis dari kode: `widgets::glint` (58bt) sudah satu mesh radial, tapi (a) profil smoothstep `1 - (3t² - 2t³)` punya DATAR di tengah, terbaca sebagai piringan; (b) hanya 14 cincin, kemiringan berubah di tiap cincin (garis cincin / Mach band terlihat di latar gelap); (c) bentuknya lingkaran sempurna; (d) alpha puncak 0,07.
- [x] `glint` ditulis ulang (tanda tangan sama, semua pemanggil ikut: `window_rim`, `glass_key`, `glass_shape`, `glass_disc`, `icon_button`, rail, Jump back in, onboarding, pill carousel, tile Settings): profil lonceng `(1 - t²)³` (tanpa datar, landai di tepi), 30 cincin x 48 segmen (1441 vertex, alpha dibulatkan per cincin), alpha puncak 0,055, OVAL: `base = min(0.45 x sisi pendek, 130)`, `rx = max(base, min(0,35 w, 200))`, `ry = max(base, min(0,35 h, 120))` (kartu lebar = oval lebar; tombol kecil tetap sebesar dirinya). Posisi dijepit di dalam bentuk, fade-in 14 px dari tepi tetap.
- Bila masih terlihat: turunkan `0.055` (mis. 0,04) atau naikkan pangkat profil ke `q^4`; bila banding (garis kontur 8-bit) masih terlihat di latar hitam, itu batas 8 bit framebuffer (butuh dither di shader; egui mesh tidak punya). Bila ingin dimatikan di dialog: hapus `glint(&p, resp.rect);` di `window_rim`.
- [ ] Belum dikompil/diuji di PC. Biaya: sekitar 2900 segitiga per glint (hanya yang di bawah pointer, tapi dialog/kartu bersarang bisa 2-3), terjadi saat pointer bergerak.
- `seven.patch` diregenerasi, `git apply --check` bersih, pohon hasil == pohon kerja.

## Sesi 58bz (cahaya pointer DIHAPUS TOTAL; menggantikan 58by)
- Permintaan user (setelah melihat simulasi preview 58by): "hapus aja hapus total". Cahaya yang mengikuti kursor dihapus seluruhnya. Hasil 58by (glint oval/lonceng) TIDAK berlaku lagi. File `preview-glint.png` (simulasi) dibuang.
- [x] `widgets::glint` dihapus beserta SEMUA pemanggilnya: `widgets.rs` (`window_rim`, `glass_key`, `glass_shape`, `glass_button`-sejenis di baris 420/440/450, `glass_disc`, pill di baris 548), `hero.rs` (pill Play carousel, Jump back in), `tabbar.rs` (pill rail), `onboarding.rs` (kartu, tombol, pilihan bahasa), `pages.rs` (tile Settings). Variabel lokal bernama `glint` di knob slider (garis sorot 1,5 px, widgets.rs ~421) BUKAN cahaya pointer dan tetap.
- Tetap ada: `glass_plate`, `glass_sheen` (cahaya sepanjang tepi atas dialog), rim Specular, pegas tekan (`pressed`/`pull`), fade-in. Hanya cahaya bulat di bawah kursor yang hilang.
- Bagian lama di RELEASE_NOTES ("Smooth light on glass", dan butir "a light under the pointer" di beberapa bagian lain) adalah riwayat; bagian baru "No light under the pointer" menggantikan "Softer light" dari 58by.
- [ ] Belum dikompil/diuji. Risiko: hanya penghapusan pernyataan; variabel yang tadinya dipakai glint (`p`, `plate`) masih dipakai di baris lain, jadi tak ada peringatan baru yang diharapkan.
- `seven.patch` diregenerasi, `git apply --check` bersih, pohon hasil == pohon kerja.

## Sesi 58ca (default Visualizer = OFF untuk instalasi baru)
- Permintaan user ("satu lagi terakhir"): default orang yang mengunduh aplikasi, Visualizer di Player appearance OFF.
- [x] `mod.rs`: `visualizer: get("visualizer").is_none_or(|v| v == "1")` -> `is_some_and(|v| v == "1")`; komentar field ditambah "Off for a new install". Kunci `visualizer` selalu ditulis saat keluar (`storage.set_string`), jadi siapa pun yang pernah menjalankan app (nilai tersimpan "1" atau "0") tetap memakai pilihannya; hanya kunci yang BELUM ada (instalasi baru) yang kini OFF. Pengguna lama yang tidak pernah menyentuhnya dan sudah tersimpan "1" tetap ON (sengaja, tidak diubah paksa).
- Tidak ada perubahan di `shell.rs`/`fx.rs` (hanya membaca `app.visualizer`).
- [ ] Belum dikompil/diuji. Cek: hapus `app.ron` (atau pakai profil baru) lalu buka app -> Settings > Player appearance > Visualizer harus OFF dan tidak ada bar di samping player.
- `seven.patch` diregenerasi, `git apply --check` bersih, pohon hasil == pohon kerja.

## Sesi 58cb (backup & restore + onboarding pengguna lama/baru)
- Permintaan user: backup/restore pengaturan, playlist lokal, dll; di onboarding setelah Welcome+bahasa ada 2 pilihan (baru / pernah pakai); baru -> daftar shortcut -> lanjut; pernah -> pilih file backup atau Later; Settings punya grup sendiri.
- [x] `src/backup.rs` baru: satu JSON (settings, playlist lokal, foto profil). Tanpa login, unduhan, akun/jendela/perangkat (`LOCAL_KEYS`). Restore di-stage ke `restore_pending.json`, app restart, diterapkan di `main.rs` sebelum eframe membaca app.ron. Playlist digabung (`localpl::merge`), tidak dihapus.
- [x] `onboarding.rs`: step `Choose`, `Keys` (kartu 660 px, `help::list`), `Restore`; 7 titik. Restore berhasil = onboarding selesai (Terms dilewati); Later -> Terms.
- [x] `pages.rs`: grup Settings "Backup & restore". Teks baru + Indonesia di `i18n.rs`.
- [ ] Belum dikompil. Risiko: `eframe::App::save(app, &mut settings)`, `rfd::MessageDialog`, `help.rs` hasil refactor.

## Sesi 58cc (fade atas penuh sampai tepi atas + kiri jendela)
- Foto user: fade di bawah judul yang menempel terpotong (ada garis di atas dan di kiri).
- [x] `fx::scrim` diganti `fx::top_fade` (layer painter, tidak terpotong margin panel; kiri = tepi jendela, atas = penuh sampai tepi jendela). Dipakai Home, album/playlist/playlist lokal, dan fade 28 px Library/Downloads/Local/Transfer. Search + Settings hanya melebar ke kiri (ada head di atas scroll).
- [ ] Belum dikompil. Cek visual: chevron, tombol jendela, rail tetap di atas fade.

## Sesi 58cd (kartu shortcut ?/ tanpa scroll)
- [x] `help.rs`: kartu 720 px (900 px di jendela pendek), batas tinggi 520 dibuang; 2 kolom, atau 3 kolom bila tinggi < 396; baris bisa merapat 34 -> 27 px. Scroll hanya cadangan di jendela sangat kecil. Step Keys onboarding sama.
- [ ] Belum dikompil. Cek di skala Windows 125/150%.

## Sesi 58ce (easter egg "HASAN GANTENG")
- [x] 7x klik cepat logo kiri bawah -> kartu (`src/ui/hasan.rs`, modal). Klik biasa: About terbuka setelah 0,5 dtk. Release notes sengaja tidak menyebut kartunya (rahasia).
- Isi: Hasan Mode (overscan 1 px mati, berlaku setelah restart; dibaca di main.rs), FPS counter, confetti, hitung lama pacaran sejak 10-10-2022 (WIB), 3 kata untuk Maudia bergantian, info teknis, ulangi onboarding, buka folder data, restart.
- `hasan_mode` dan `fps_counter` tidak ikut backup (`LOCAL_KEYS`).
- [ ] Belum dikompil. Cek jika error: path `crate::ui::titlebar::HASAN_MODE` / `ui::HASAN_MODE`, `titlebar.rs` submodul `super::HASAN_MODE` + `Ordering`.

## Sesi 58cf (jeda logo dihapus)
- [x] User: satu klik logo langsung buka About Seven (tanpa jeda 0,5 dtk); 7x klik cepat tetap membuka kartu rahasia. Catatan jeda di RELEASE_NOTES dihapus.
- [ ] Belum dikompil.

## Sesi 58cg (perbaikan kartu rahasia, foto user dari build v2.3.2)
- User: build jalan; kartu dempet/terpotong. Minta: satu kata saja untuk Maudia, kartu lebih besar, confetti dihapus, tutup hanya lewat tombol, semua teks ikut bahasa app kecuali "HASAN GANTENG" + deskripsi Hasan Mode.
- [x] AKAR terpotong: `Area` baru egui membatasi ScrollArea ke 400 pt -> `min_scrolled_height` (juga di `help.rs`). Teks rata kanan-kiri karena `ui.columns` -> layout Min.
- [x] Kartu 820 pt, tombol Close/Tutup, klik luar + Esc diabaikan, `egg: bool`.
- [ ] Belum dikompil.

## Sesi 58ch (isi jendela = isi tombol / Jump back in)
- [x] User: isi jendela meniru tombol dan card Jump back in (itu yang dianggap pas); kilau atas dihapus total; yang lain tidak diubah. `glass_fill` -> `theme::glass(0.07)` (Specular 26/27), `glass_sheen` dihapus.
- [ ] Belum dikompil. Risiko: tanpa blur, teks halaman di belakang bisa terlihat lewat jendela; bila mengganggu, atur gelapnya backdrop, bukan isi jendela (tanya user dulu).

## Sesi 58ci (warna jendela: abu Jump back in 94%, backdrop seragam)
- [x] Menggantikan 58ch: `glass_fill` = abu 18 (terang: 237) alpha 240; `widgets::backdrop()` = shade 0.35 untuk semua modal termasuk kartu rahasia. Kilau atas tetap dihapus.
- [ ] Belum dikompil.

## Sesi 58cj (kartu rahasia dirapikan)
- User (foto): kartu malah tidak rapi; tutup = tombol bulat X di pojok kanan atas.
- [x] Susunan satu kolom simetris 620 pt: judul, kata, 6 kotak countdown, satu panel berisi 2 switch, 3 tombol sama lebar, info teknis satu baris. Tombol Close diganti X bulat.
- [ ] Belum dikompil.

## Sesi 58ck (jendela "berarsir")
- User: jendela seperti ada arsir, tidak bening seperti tombol / Jump back in.
- [x] DUGAAN: halaman di belakang + bayangan jendela tembus lewat isi 94% -> `glass_fill` kini pekat 100% (`from_gray(18)`, terang 237). Belum ada foto; bila masih ada, minta foto.
- [ ] Belum dikompil.

## Sesi 58cl (jendela tembus pandang lagi)
- User: mau tetap tembus seperti liquid glass, dengan warna/visual seperti card Jump back in (Specular 26/27). "Arsir" di foto ternyata dari layar PC-nya.
- [x] `glass_fill` = premultiplied abu 18, `GLASS_ALPHA` 215 (di atas hitam = warna card persis); bayangan `notes::surface` dimatikan saat glass. Tanpa blur (egui tidak punya).
- [ ] Belum dikompil. Kalau kurang/terlalu tembus: ubah `GLASS_ALPHA`.

## Sesi 58cm (animasi liquid kartu rahasia)
- [x] Kartu rahasia kini pop-open (`bloom`); 3 tombol + X membesar saat ditekan dan mengikuti pointer (`pressed`/`pull`, sekarang pub). Switch sudah liquid lewat `pages::toggle`.
- [ ] Belum dikompil.

## Sesi 58cn (garis tepi kartu "Updated to")
- [x] `notes::card`: tepi lewat `glass_plate` (fill transparan) sehingga mengikuti Default / Specular 26 / 27 / No outline.
- Blur: dijelaskan ke user (perlu shader sendiri); user bilang tidak usah dulu.
- [ ] Belum dikompil.

## Sesi 58co
- [x] About Seven: Instagram jadi `mhdhasanr` (label + tautan), sebelumnya `mhdhasan.r`.

## Sesi 58cp
- [x] `GLASS_ALPHA` 215 -> 246 (teks jendela tidak terbaca).
- [x] Semua fade atas dihapus (`fx::top_fade` dibuang); judul playlist/Home kini lewat `fx::pinned_text` dengan bayangan lembut.
- [x] Urutan Settings: Account, Appearance, Backup & restore.
- [ ] Belum dikompil. Cek visual: baris kini terpotong tegas di tepi atas area scroll.

## Sesi 58cq
- User: bayangan di huruf judul jelek; kembali ke fade, lebih tipis dan smooth.
- [x] `pinned_text` dibuang; `top_fade` kembali dengan `FADE` 0.82, turun kurva S (10 potong), kedalaman 76.
- Ide ditunda (user "nanti saja"): fade berwarna latar cover, bukan hitam.
- [ ] Belum dikompil.

## Sesi 58cr
- User: fade atas playlist dihapus; Home kembali ke fade tebal lama (mentok atas-kiri); judul playlist yang menempel di dalam pill seperti grup Settings.
- [x] `fx.rs`: `home_fade` (0.96, 84 px), `title_pill` (chevron, klik = `nav_back`, alas pekat di bawah kaca, dipotong di 40 huruf); `pinned_head` kini `&mut App`. Fade 28 px Library dll. tidak diubah.
- [ ] Belum dikompil. Android sedang ditunda user (rencana: merge `seven.patch` terbaru dengan `android.patch`).

## Sesi 58cs
- [x] User lebih suka fade tipis (58cq) di Home dan playlist: 58cr dibatalkan (tanpa pill, tanpa fade tebal). Jangan pasang lagi kecuali diminta.

## Sesi 58ct (tombol window jadi pil kaca, selalu tampil di luar player)
- Permintaan (14 Des 2026, gambar referensi pil gelap berisi minimize / restore / close): pakai gaya itu di semua tempat SELAIN player maximize, dan jangan memudar lagi saat kursor jauh.
- [x] `titlebar.rs`: di luar player = pil 100x34 (jarak 12 px dari kanan, tengah di garis HEIGHT/2), isi abu 18 alpha 242, bayangan lembut, tepi ikut Settings > Appearance > Outline (Default = hairline, mirip referensi), tetap gelap di light mode. Hover = bulatan (merah untuk Close). `proximity()` dihapus; selalu tampil.
- [x] Player maximize (termasuk Clock mode) TIDAK berubah: tombol datar 46 px, memudar saat kursor diam. Flag `titlebar::set_player` (diset di `mod.rs`); `buttons_rect` = 112 px di luar player, 138 px di player.
- [x] `RELEASE_NOTES.md`: bagian "New window buttons". `build.yml` tidak berubah.
- [ ] Belum dikompil/diuji di PC.

- [x] Lanjutan 58ct (user: "ukurannya sesuai seperti di foto, tidak besar"): pil 98x34 piksel layar (`pill_scale` = 1/pixels_per_point, dibatasi 0,8..1,0: pas di skala 100% dan 125%), jarak tombol, ikon, dan bulatan hover ikut mengecil. Belum dikompil.

## Sesi 58cu (slide "Random plays" / gacha di carousel Home)
- Referensi: video 14 Des 2026 (reel sampul vertikal di kanan, segitiga penunjuk warna aksen, "Gacha here! / Random plays / roll!!", berputar lalu melambat, diputar, "Now playing / Judul - Artis", cincin melebar).
- [x] Modul baru `src/ui/gacha.rs`; `hero.rs`: `Go::Random`, slide kedua (MAX_SLIDES 8), ground ikut warna sampul tengah, carousel diam saat berputar + 9 dtk setelahnya. Putaran 3,8 dtk, 16 langkah, jeda 0,8 dtk, cincin 1,2 dtk. Ketuk sampul tengah = putar/jeda.
- [x] Sumber lagu: terakhir diputar, Liked Music (kalau halamannya sudah dibuka), lagu feed Home, playlist lokal; minimal 4 lagu, kalau kurang slide tidak muncul. Keluar Home saat berputar = batal diputar.
- [x] i18n: "Gacha here!", "Random plays". `build.yml` tidak berubah.
- [x] `cargo check` LOLOS di Linux (rustc 1.97 dari apt `rustc-1.97 cargo-1.97` + libgtk-3-dev libasound2-dev libdbus-1-dev libxdo-dev libayatana-appindicator3-dev libwebkit2gtk-4.1-dev; panggil `cargo check` berulang, timeout ~295 dtk). Ini juga mencakup perubahan 58ct. Belum di-build Windows / dicoba jalan.

## Sesi 58cv (pill judul playlist tembus pandang + kartu Listen together di grup Account)
- Permintaan user (14 Des 2026, screenshot Android: "Wanna listen together with someone? / Play the same music at the same moment. / [Listen Together]"): (1) pill judul yang menempel di playlist/album jangan pekat, tembus seperti player bar bawah; (2) tambahkan tombol + kata-kata dari app Android itu di grup Account.
- [x] `shell.rs`: `chrome_glass` dipecah; badannya jadi `bar_glass(ui, rect, radius)` (tanpa `app`), `chrome_glass` memanggilnya (tampilan rail/player tidak berubah).
- [x] `widgets.rs`: `pill_mark` dapat parameter `bar: bool`; `pill_bar(ui, label, glyph)` baru = pill 38 px berisi `bar_glass` (#131313 alpha 224 + rim sesuai Outline) + teks abu 240; hover menambah putih tipis. Pemanggil lain (`pill_h`, `pill_h_apple`) pakai `bar = false`, tidak berubah.
- [x] `fx.rs::title_pill`: alas abu pekat di bawah pill DIHAPUS; pakai `widgets::pill_bar`. Klik = `nav_back` seperti semula. Teks selalu terang karena slab selalu gelap (juga di light mode, seperti rail/player).
- [x] `pages.rs::settings_account`: di bawah kartu akun, blok tengah: judul tebal 20 "Wanna listen together with someone?", teks redup "Play the same music at the same moment.", pill primer 44 px "Listen Together" (ikon USERS) -> `app.jam_open = true` + `settings-to-top` (sama dengan tile Listen together). `i18n.rs`: 3 teks baru + Indonesia.
- [ ] Belum dikompil (sandbox tanpa crate/jaringan; cek manual tipe saja). Cek visual: pill judul playlist setelah scroll (baris tembus samar, teks terbaca di sampul terang), light mode, grup Account (blok di tengah, tombol buka halaman Listen together, tombol back "Settings" kembali ke Settings). Bila baris di belakang pill mengganggu bacaan: naikkan alpha 224 di `bar_glass` (mempengaruhi rail/player juga) atau beri alpha sendiri di `pill_mark`.
- `seven.patch` diregenerasi dari `base-src.zip` (`git diff --binary --no-renames`), `git apply --check` bersih. `build.yml` tidak berubah.

## Sesi 58cw (ikon "roll!!" jadi dadu yang berputar)
- Permintaan user (screenshot tombol roll!!): ganti bintang jadi dadu, dan dadunya berputar saat rolling.
- [x] `gacha.rs`: `spark` dihapus; `die(p, c, half, color, angle)` baru, digambar dengan bentuk vektor (kotak membulat 1,7 px + 5 titik, diputar `angle`), karena font Lucide subset tidak punya glyph dadu.
- [x] `hero.rs`: tombol roll memakai `gacha::die(..., 7.5, white, turn)`; `turn = now * 9` rad/dtk saat `busy`, diam miring -0,2 rad saat tidak. Teks dan redup 0,6 saat busy tidak berubah.
- [ ] Belum dikompil. Cek visual: ukuran dadu sepadan dengan ikon lama, putaran halus (repaint sudah berjalan karena reel berputar), dadu kembali miring setelah selesai.
- `seven.patch` diregenerasi, `git apply --check` bersih.

## Sesi 58cx (pill judul playlist/album dihapus)
- Permintaan user: pill judul yang muncul saat playlist di-scroll dihapus biar clean. MENGGANTI 58cr/58cv. Jangan dipasang lagi kecuali diminta.
- [x] `fx.rs`: `title_pill`, `note_title`, dan cabang Album/Playlist/LocalPlaylist di `pinned_head` dihapus (hanya Home yang menempel; `pinned_head` kembali `&App`). `pages.rs`: 2 pemanggil `note_title` dihapus.
- [x] `widgets.rs`: `pill_bar` + parameter `bar` dihapus. `shell.rs`: `bar_glass` digabung lagi ke `chrome_glass` (tampilan tetap).
- Tidak ditambah fade di playlist/album. Kembali = chevron pojok kiri atas / Alt+Left / swipe.
- [ ] Belum dikompil (sandbox sesi ini tanpa cargo).

## Sesi 58cy (hapus ikon mic di search + teks hint random play)
- Permintaan user: (1) di bawah kolom search tambah tulisan "masih bingung mau dengar lagu apa? cobain random play, di situ juga bisa random play seperti di carousel" (English + Indonesia, bahasa santai/slang); (2) logo mic di pojok kanan kolom search dihapus karena tidak berguna.
- [x] `shell.rs::search_field`: blok ikon mic + tooltip "Voice search isn't available" dihapus; `inner` kolom teks kini selalu berhenti 40 px dari kanan (dulu 52 px saat kosong). Tombol X (clear) tidak berubah. `glyphs.rs`: konstanta `MIC` dihapus (tidak ada pemakai lain; file `mic.png` tetap ada di assets, tidak dipakai).
- [x] `pages.rs::search_head`: di bawah `search_field` ada label 13 px warna `text_faint`, indent 18 px, lebar maks = lebar kolom - 36 (ikut wrap), lalu jarak 8 px ke chips Online / In Library. Teks Inggris: "Still stuck on what to listen to? Try random play! You can roll it right there too, just like in the carousel." Indonesia di `i18n.rs`: "Masih bingung mau dengerin lagu apa? Coba random play deh! Di situ juga bisa random play kayak di carousel."
- Teksnya hanya teks biasa (tidak bisa diklik). Halaman Search tidak punya tombol random play; yang ada hanya "roll!!" di slide carousel Home. Jika user mau, "random play" bisa dijadikan link ke Home.
- [x] `RELEASE_NOTES.md`: bagian "Search hint, no mic". `build.yml` tidak berubah.
- `seven.patch` diregenerasi dari `base-src.zip` (`git diff --binary --no-renames`), `git apply --check` bersih, hasil identik dengan work tree.
- [ ] Belum dikompil (sandbox sesi ini tanpa cargo/jaringan). Cek visual: jarak teks ke kolom search dan chips, wrap di jendela sempit, light mode.

## Sesi 58cz (suara rolling di random plays)
- Permintaan user: tambah suara saat rolling, seperti di video rekaman layar yang dikirim (`Screen_Recording_20261214_154416.mp4`).
- Hasil analisis audio video (mono 48 kHz): tik pendek ~18 ms tiap sampul lewat (500 Hz + 2494 Hz, meluruh eksponensial, tau ~5.5 ms), jaraknya makin renggang sampai berhenti; ~1.5 dtk setelah tik terakhir ada lonceng dua nada (E6 1318.5 Hz lalu B6 1975.5 Hz, jarak 80 ms, tau 0.19 dan 0.25 dtk, dengan overtone ke-2 dan ke-3), ~0.6 dtk. Sintesisnya dicocokkan ke rekaman (rms tik 0.137 vs 0.15, kurva peluruhan lonceng nyaris sama).
- [x] `src/sfx.rs` (baru, `mod sfx;` di `main.rs`): `Sfx::{Tick, Chime}` dibuat dari sinus saat pertama dipakai (`LazyLock`), tanpa file suara. Ada 2 unit test (tidak clip, lonceng meredup ke nol).
- [x] `audio.rs`: `AudioCmd::Sfx(Sfx)`. Thread audio menambahkan sampelnya ke `output.mixer` dengan gain = slider volume x `SFX_GAIN` (0.5); dilewati saat volume 0, saat tidak ada device, dan saat bit-perfect aktif (tidak ada yang menarik mixer).
- [x] `gacha.rs`: `Reel.ticks` + `tick_sounds()` mengirim tik tiap 1/3 sampul yang lewat (`TICKS = 3.0`, 48 tik per putaran), maks 2 per frame supaya frame yang tersendat tidak jadi rentetan. Karena gerak reel ease-out kubik, tik otomatis makin jarang seperti di video.
- [x] `hero.rs`: panggil `tick_sounds` tiap frame, dan kirim `Sfx::Chime` saat `take_due` (sampul berhenti, lagu mulai).
- [x] `RELEASE_NOTES.md`: bagian "Rolling sounds". `build.yml` tidak berubah. `seven.patch` diregenerasi dari `base-src.zip`, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil dan belum didengar (sandbox tanpa cargo dan jaringan). Cek: jalankan `cargo test sfx`, lalu dengar rolling di Home (tik rapat di awal, renggang di akhir, lonceng pas berhenti), pastikan volume slider berpengaruh, dan bunyi tetap normal saat musik lagi main. Kalau terlalu keras/pelan, ubah `SFX_GAIN` di `audio.rs`.
- Catatan: tik dan lonceng berjalan lewat EQ dan limiter yang sama dengan musik (mixer yang sama).

## Sesi 58da (teks hint di Search jadi bisa diklik)
- Permintaan user: teks hint di bawah kolom search dibuat bisa diklik, menuju random play.
- [x] `pages.rs::search_head`: label hint kini `Sense::click()` dengan kursor tangan; klik menaruh flag temp `home-hero-random` di data egui lalu `app.go(Page::Home)`. Seluruh kalimat yang bisa diklik (bukan hanya kata "random play"), karena kalimat Indonesia di `i18n.rs` urutan katanya beda dan tidak bisa dipotong per kata.
- [x] `hero.rs::show`: flag dibaca dan dihapus tiap frame (sebelum cek `n == 0`, supaya tidak menempel). Jika slide `Go::Random` ada, carousel langsung dibuka di slide itu (`idx = prev = slide itu`, `since = now`, tanpa dissolve). Jika slide Random belum ada (lagu kurang dari `FEWEST`), carousel tetap di slide awal.
- [x] `RELEASE_NOTES.md`: bagian "Search hint, no mic" diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi dari `base-src.zip`, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: klik hint dari Search lalu Home terbuka di slide Random plays, kursor berubah jadi tangan saat di atas teks, klik tidak bocor ke chips di bawahnya, dan carousel tidak langsung pindah slide sendiri setelah dibuka.

## Sesi 58db (hint di Search me-roll di tempat, bukan link ke Home)
- Permintaan user: hint di bawah kolom search jangan jadi tombol ke carousel; rolling-nya harus bisa dilakukan langsung di situ.
- [x] Dibatalkan dari sesi 58da: flag `home-hero-random` dan lompatan ke slide Random di `hero.rs::show`, serta `app.go(Page::Home)` dari hint.
- [x] `pages.rs::search_head`: hint memuat `gacha::load` (reel yang sama dengan Home) dan klik pada hint memanggil `gacha::roll` + `preload`. Saat berputar hint menampilkan "rolling!!  Judul - Artis" dari sampul yang sedang lewat (`pos().round()`), lalu "Now playing: Judul - Artis" selama 6 dtk (`LINGER`), lalu kembali ke kalimat hint. Hint hanya bisa diklik jika reel ada (lagu yang kebaca minimal `FEWEST`); jika tidak, tetap teks biasa. Repaint tiap 33 ms selama hint menampilkan draw.
- [x] `gacha.rs`: `Reel::line(now)` (teks satu baris) dan `step(app, reel, now)` (tik, lalu lonceng + `Action::Play` saat reel berhenti). `hero.rs` kini memanggil `gacha::step` juga, jadi Home dan Search berbagi satu jalur.
- [x] Teks hint diganti jadi "Still stuck on what to listen to? Try random play! Tap here to roll it, just like in the carousel." (Indonesia di `i18n.rs`: "Masih bingung mau dengerin lagu apa? Coba random play deh! Tap di sini buat roll, kayak di carousel.").
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi dari `base-src.zip`, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: klik hint, teks berganti judul-judul yang lewat sambil berbunyi tik, lonceng saat berhenti, lagu mulai main; klik lagi saat berputar tidak melakukan apa-apa; pindah ke Home saat reel hasil roll dari Search masih ditahan tidak membuat carousel aneh; pindah halaman di tengah putaran tidak memulai lagu belakangan (ditangani `load`).

## Sesi 58dc (tombol dadu + reel mengambang di Search)
- Permintaan user: di bawah kolom pencarian harus ada tombol dadu, dadu ikut berputar saat rolling seperti di carousel, dan animasi album rolling mengambang tanpa background.
- [x] `gacha.rs::search_roll(app, ui)` (baru, dipanggil dari `pages.rs::search_head`; menggantikan hint yang bisa diklik dari sesi 58db): teks hint (tidak bisa diklik), lalu pil tombol 140x38 (`glass_plate`, dadu `gacha::die` yang berputar `now * 9` saat busy, tulisan "roll!!" / "rolling!!", dimmed saat berputar, sedikit lebih terang saat di-hover), di kanannya satu baris lagu yang lewat ("Judul - Artis", setelah mendarat "Now playing: ..."), lalu reel.
- [x] Reel memakai `gacha::paint` yang sama dengan carousel (sampul turun melewati penunjuk, bayangan, cincin saat mendarat), digambar tanpa kartu/latar di atas halaman, lebar kartu 380 dan tinggi `FULL = 230`. Area dibuka/dilipat dengan `animate_bool_with_time` 0.3 dtk selama draw terlihat (`Reel::line` ada), dan di-clip ke bagian yang terbuka agar tidak menimpa chips di bawahnya.
- [x] Jika lagu yang bisa diroll kurang dari `FEWEST`, seluruh blok (hint, tombol, reel) disembunyikan.
- [x] Teks hint: "Still stuck on what to listen to? Try random play! You can roll it here too, just like in the carousel." (Indonesia di `i18n.rs`: "Masih bingung mau dengerin lagu apa? Coba random play deh! Di sini juga bisa di-roll, kayak di carousel."). `step()` (tik, lonceng, putar lagu) tetap dipakai bersama dengan Home.
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi dari `base-src.zip`, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek visual: posisi pil dan teks hint sejajar dengan chips, lebar teks lagu di samping tombol (terpotong "..." bila panjang), tinggi area reel 230 terasa pas atau terlalu besar, animasi buka/lipat tidak menggeser chips dengan loncat, dan reel tidak menimpa "Recently Searched".

## Sesi 58dd (reel di Search hanya muncul saat rolling)
- Permintaan user: animasi album rolling di Search muncul hanya ketika rolling.
- [x] `gacha.rs::search_roll`: area reel dibuka dengan `animate_bool_with_time(..., reel.busy(), 0.3)` (dulu `reel.line(now).is_some()`, yang menahannya terbuka 6 dtk setelah lagu mulai). Reel kini terbuka hanya selama berputar (termasuk jeda `SETTLE` di sampul hasil), lalu melipat 0.3 dtk begitu lagu dimulai. Teks "Now playing: ..." di samping tombol tetap tampil `LINGER` (6 dtk).
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: cincin hasil tidak sempat terlihat karena reel melipat saat lagu mulai (wajar), dan lipatannya tidak loncat.

## Sesi 58de (reel di Search kembali ke perilaku 58dc)
- Permintaan user: pilih versi lama, reel tetap terbuka setelah mendarat.
- [x] `gacha.rs::search_roll`: `animate_bool_with_time(..., reel.line(now).is_some(), 0.3)` lagi (bukan `reel.busy()` dari 58dd). Reel terbuka selama berputar dan `LINGER` (6 dtk) setelah lagu mulai, sehingga sampul hasil dan cincin sempat terlihat, lalu melipat 0.3 dtk. Komentar dan doc dikembalikan; `RELEASE_NOTES.md` tanpa frasa "only while it rolls".
- [x] `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: tinggi area 230 yang nahan ~6 dtk setelah mendarat terasa wajar dan tidak mengganggu hasil pencarian di bawahnya. Jika terlalu lama, `LINGER` (6.0) bisa dikecilkan, atau reel dilepas lebih cepat dari teks.

## Sesi 58df (hapus fade atas dan bawah saat scroll)
- Permintaan user: hapus fade saat scroll di atas di semua tempat (termasuk Settings dan Search) dan fade di bawah di semua tempat.
- [x] `pages.rs::page`: blok "Rows scrolling out of sight soften into the page's own ground" dihapus seluruhnya: gradien 36 px di dasar area scroll (semua halaman) dan `top_fade` di Library, Search, Settings, Downloads, Local, Transfer.
- [x] `fx.rs`: `top_fade` dan konstanta `FADE` dihapus (tidak ada pemakai lain). `home_fade` (fade tebal di bawah judul Home yang menempel) dan pemanggilnya di `pinned_head` dihapus, termasuk variabel `ground` dan `k`; parameter `app` di `pinned_head` jadi `_app` supaya pemanggilnya tidak berubah. Import `shell` di `fx.rs` dibuang karena tidak terpakai lagi.
- Tidak disentuh (bukan fade scroll halaman): gradien kartu carousel (`foot_fade` di `hero.rs`), fade sampul reel di `gacha.rs`, fade tepi lirik di `karaoke.rs` dan `nowplaying.rs`, wash warna latar halaman di `shell.rs`, kaca (frosted) pill player dan tab bar.
- Akibat yang perlu dicek: tulisan "Home" yang menempel di atas kini menimpa baris yang lewat di bawahnya tanpa latar, dan tombol profil di pojok kanan atas juga menimpa isi halaman.
- [x] `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: tidak ada warning variabel/import tak terpakai, tampilan Home saat scroll (judul menempel di atas baris) masih terbaca, dan tidak ada garis tajam di tepi atas/bawah area scroll.

## Sesi 58dg (glow di judul Home yang menempel)
- Permintaan user: judul Home yang tetap di atas saat di-scroll diberi shadow glow.
- [x] `fx.rs`: `glow_text()` baru. egui tidak punya bayangan teks, jadi dibuat dari 3 cincin salinan teks (radius 5, 3, 1.6 px; 8 salinan per cincin; alfa 0.05, 0.07, 0.09, bergeser 1 px ke bawah) yang digambar di belakang teks asli. Tema gelap: glow hitam (`theme::shade`); tema terang: glow putih (kata-katanya gelap). Kekuatan glow dikali alfa teks.
- [x] `pinned_head`: kata "Home" memakai glow penuh (1.0). Sapaan yang naik dan mengecil menuju posisi itu memakai glow sebesar `m` (progres scroll 0..1), jadi di posisi awal (di atas hero carousel) glow = 0 dan tampilan carousel tidak berubah.
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree. Ada `#[allow(clippy::too_many_arguments)]` di `glow_text` (8 argumen).
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: glow terbaca tapi tidak terlihat seperti kotak gelap di belakang tulisan, di tema gelap dan terang; kinerja scroll Home tetap mulus (26 gambar teks per frame untuk judul yang menempel). Jika terlalu tebal/tipis, ubah daftar `(radius, alfa)` di `glow_text`.

## Sesi 58dh (bar/kotak hitam di atas dihapus, sisa Back dan Forward)
- Permintaan user: hilangkan bar atau kotak hitam di atas di semua tempat, sisakan tombol back dan forward.
- Tafsiran: kotak hitam di atas = pil near-black berisi tombol minimize/maximize/close di pojok kanan atas (`titlebar::window_buttons`, `paint_pill`), yang ada di semua halaman. Di player (maximized) tombolnya datar tanpa kotak, tapi memakai jalur yang sama. Back dan Forward (`shell::top_bar`) tidak disentuh.
- [x] `titlebar.rs`: konstanta `WINDOW_BUTTONS = false`. `buttons_rect` mengembalikan `None` saat mati, jadi `window_buttons` langsung keluar (tidak menggambar apa pun) dan tata letak lain (`right_gap`, `shell.rs` memakai `buttons_rect`) tidak lagi menyisakan ruang kosong di kanan atas. Kode gambar pil dan tombol dibiarkan; balik ke `true` untuk memunculkannya lagi.
- Tetap jalan: strip atas untuk memindah jendela dan klik dua kali untuk maximize/restore (`drag_area`), resize dari tepi (`resize_edges`). Close dan minimize lewat Alt+F4 atau taskbar. Jendela mini player (`mini.rs`) tidak disentuh: ia punya tombolnya sendiri dan tidak punya cara lain untuk ditutup.
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: tidak ada warning kode tak terpakai di `titlebar.rs`, tidak ada ruang kosong aneh di kanan atas di halaman-halaman dan di player, dan klik dua kali di strip atas masih maximize. Jika yang dimaksud user ternyata bukan pil ini (misalnya bar lain), kembalikan `WINDOW_BUTTONS` ke `true` dan tanyakan bar mana lewat screenshot.

## Sesi 58di (pil tombol jendela dikembalikan)
- User: yang dimaksud bukan pil tombol jendela (minimize/maximize/close), tetapi "strip hitam" di atas; pil dibiarkan.
- [x] `titlebar.rs` dikembalikan persis seperti di `seven.patch` sebelum sesi 58dh (tanpa konstanta `WINDOW_BUTTONS`). Bagian "Clean top of the window" dihapus dari `RELEASE_NOTES.md`. Sesi 58dh di atas tidak berlaku lagi. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum jelas strip hitam yang mana. Sudah dihapus di 58df: fade atas/bawah (`top_fade`, `home_fade`, gradien dasar area scroll). Kandidat lain yang belum disentuh: wash latar halaman di `shell.rs::background` (dim hitam 0.42 + gradien ke warna dasar), `pages.rs::page_wash` (komentarnya menyebut "black bars" bila wash tidak sampai ke tepi atas), dan margin atas CentralPanel (`top_margin(14, 42.0) + 30`). Perlu screenshot dari user yang menunjuk strip itu, halaman dan temanya.

## Sesi 58dj (strip kosong di atas halaman dihapus)
- User menjelaskan: "strip hitam" = margin kosong di atas isi halaman, tempat tombol Back dan Forward berdiri. Itu margin atas `CentralPanel` (`top_margin(14, 42.0) + 30` = 37 px dengan title bar sendiri, ditambah `add_space(2.0)`) yang memotong isi halaman yang di-scroll ke atas, dengan garis potong di bawah tombol.
- [x] `mod.rs`: margin atas panel jadi 0 dan `ui.add_space(2.0)` dihapus. Fungsi baru `page_top()` = ukuran margin lama (dipakai halaman).
- [x] `pages.rs::page`: `lead = page_top() + 2.0`. Di halaman yang punya head tetap di atas scroll (Search, Settings, bukan mode Jam) `lead` ditaruh di atas head itu (`head_above`); di halaman lain `lead` jadi baris pertama isi scroll (`ui.add_space(lead)` di awal `area.show`), sehingga posisi isi saat diam sama persis seperti sebelumnya tetapi area scroll kini sampai ke tepi atas jendela. `settings_head_shown` dipindah ke atas.
- [x] `anchor` baru: `out.inner_rect` digeser turun sebesar `lead` (bila tidak `head_above`) dan dipakai `pinned_head` (judul Home yang menempel dan sapaan) serta `profile_button`, supaya posisi layar keduanya tidak berubah. Tidak ada perubahan di `fx.rs` atau `hero.rs`.
- Efek: baris yang di-scroll ke atas kini lewat di bawah tombol Back/Forward, judul "Home" yang menempel, dan tombol profil, tanpa latar. Judul punya glow (58dg); tombol Back/Forward dan profil belum.
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: posisi awal tiap halaman tidak bergeser (Home, Library, Settings, Search, album/playlist), `page_wash` masih menutupi tepi atas, dan tidak ada baris yang berhenti di garis di bawah tombol Back/Forward saat scroll.

## Sesi 58dk (kepala Settings melayang, tanpa pita)
- Permintaan user (dengan screenshot Zenith, blurnya diabaikan): di Settings, kolom search tetap di atas saat scroll tetapi tanpa pita/kotak di belakangnya, dan judul "Settings" diberi glow seperti "Home".
- [x] `pages.rs::page`: `settings_head` tidak lagi di alur layout di atas scroll. `head_above` sekarang hanya untuk Search. Untuk Settings, area scroll mulai dari tepi atas panel; baris pertama isinya `lead` + `head_h` (tinggi kepala, diukur frame sebelumnya dan disimpan di data egui dengan kunci `("settings-head-h", mode-grup)`; cadangan 114 px untuk frame pertama), sehingga posisi saat diam sama seperti sebelumnya.
- [x] Kepala digambar setelah area scroll di layer yang sama (`ui.new_child` dengan `max_rect` dari `panel_top` ke dasar), jadi berada di atas baris yang lewat dan roda mouse tetap menggulung halaman di atasnya (bukan `egui::Area`, yang akan memblokir scroll di wilayahnya). `panel_top` = atas panel + `lead`; potret profil tetap di garis judul.
- [x] `settings_head`: judul memakai `fx::glow_text` (kini `pub(super)`), ukuran dan posisi sama dengan `page_title` (bold 34, tinggi 42, jarak 18). `settings_search_bar`: kotak diisi `theme::panel(0.96)` dulu lalu kaca 0.09, agar baris di belakangnya tidak tembus.
- Belum ditangani: pil nama grup (di dalam sebuah grup Settings, menggantikan judul) masih kaca tembus pandang, jadi baris yang lewat di belakangnya bisa terlihat. Halaman Search belum diubah (kolom search dan chips masih di alur layout).
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: posisi awal Settings tidak bergeser, tinggi cadangan 114 px cocok (tidak ada loncatan di frame pertama saat masuk Settings atau masuk/keluar grup), kolom search tetap bisa diketik dan diklik, scroll roda mouse jalan di atas kepala, glow judul terbaca, dan tidak ada baris yang tampak di belakang kolom search.

## Sesi 58dl (Settings dikembalikan, back dari grup Settings diperbaiki)
- Permintaan user: (1) Settings dikembalikan seperti yang lama; (2) bila masuk salah satu grup Settings lalu kembali dengan gestur touchpad, harusnya kembali ke Settings, bukan langsung ke Home.
- [x] Sesi 58dk dibatalkan seluruhnya: kepala Settings (judul + kotak search) kembali ke alur layout di atas area scroll (`head_above` = Settings atau Search, `lead` di atas kepala), `settings_head` memakai `page_title`, kotak search tanpa isi solid, `glow_text` di `fx.rs` kembali privat. Hasil `pages.rs` untuk bagian ini identik dengan sesi 58dj. Bagian "Settings: floating title and search box" dihapus dari `RELEASE_NOTES.md`; catatan 58dk di atas tidak berlaku lagi.
- Penyebab bug: masuk sebuah grup hanya mengubah `app.settings_group` (atau `jam_open`), bukan halaman, jadi riwayat navigasi tidak punya langkah itu; `nav_back` langsung mengambil halaman sebelum Settings (Home). Semua jalur back (swipe dua jari di `mod.rs`, tombol mouse dan tombol keyboard di `actions.rs`, tombol Back di `shell.rs`) memanggil `nav_back`.
- [x] `mod.rs::nav_back`: bila di Settings dan `jam_open`, tutup ruang itu (`jam_open = false`); bila di Settings dan sedang di dalam grup (`settings_group` terisi dan kotak search Settings kosong), `settings_group = None`; baru setelah itu mengambil halaman dari riwayat. Back dari Settings root berjalan seperti biasa.
- [x] `pages.rs::page`: `to_top` juga bernilai benar ketika `(settings_group, jam_open)` berubah dari frame sebelumnya (kunci data egui `settings-inside`), supaya Settings mulai dari atas setelah keluar dari grup lewat back dari luar halaman. Bendera `settings-to-top` yang lama tetap bekerja.
- Efek samping yang disengaja: jalan pintas yang membuka grup langsung (tombol profil ke "Account", "About Seven" dari tab bar, "Dynamic island") kini juga butuh satu back ekstra untuk keluar dari grup itu sebelum kembali ke halaman asal.
- [x] `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: swipe/tombol back dari dalam grup Settings kembali ke daftar Settings dan swipe kedua ke halaman sebelumnya; forward masih bekerja; dari ruang Listen together back kembali ke Settings; dan Settings kembali tampil persis seperti sebelum sesi 58dk.

## Sesi 58dm (judul Home yang menempel sejajar dengan Back/Forward)
- Permintaan user: tulisan "Home" yang menempel saat scroll dipindahkan ke atas lagi, di samping tombol Back/Forward, sejajar.
- [x] `pages.rs::page`: `pinned_head` kembali menerima `out.inner_rect` (bukan `anchor` yang digeser `lead`); `profile_button` tetap memakai `anchor`. `fx.rs::pinned_head`: pusat vertikal kata "Home" `inner.top() + 26.0` (dulu `+ 30.0` pada rect yang sudah digeser `lead`, sekitar 69 px dari atas), sama dengan pusat tombol Back/Forward (`shell::top_bar`: Area di y = 12, tinggi 28, jadi pusat 26). Garis tempat sapaan berhenti diubah `+ 13.0` menjadi `+ 9.0` (geser sama, 4 px) supaya sapaan yang mengecil tetap berhenti sejajar dengan namanya. Posisi x tidak berubah (kolom halaman, di kanan tombol).
- Tombol profil di Home tetap di garisnya yang lama (sekitar 69 px dari atas), jadi kini tidak sejajar dengan judul. Bisa dipindah ke garis yang sama bila user mau.
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: "Home" sejajar dengan chevron dan tidak menimpa tombol Forward (lebar kolom halaman = `PAGE_LEFT`), transisi sapaan menjadi "Home" mulus, dan di tema terang/gelap glow tetap terbaca di sana.

## Sesi 58dn (tombol profil diturunkan sedikit)
- Permintaan user: tombol profil, saat halaman tidak di-scroll, terlalu mepet dengan tombol jendela di pojok kanan atas; turunkan sedikit.
- [x] `fx.rs::profile_button`: pusat avatar `inner.top() + 38.0` (dulu `+ 30.0`), turun 8 px. Pil tombol jendela berakhir sekitar 45 px dari atas; jarak avatar dari pil naik dari sekitar 6 px (saat hover, 3 px) menjadi sekitar 14 px. Berlaku di semua halaman yang memakai tombol ini; di Settings garis tengah avatar juga lebih dekat ke garis tengah judul (39 px dari atas kepala).
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: jarak ke pil sudah lega tanpa terasa turun terlalu jauh, dan di Settings avatar sejajar dengan judul. Jika kurang atau kelebihan, ubah angka 38.0.

## Sesi 58do (judul Home yang menempel dikembalikan, fade atas Home dipasang lagi)
- Permintaan user: tulisan "Home" yang menempel dikembalikan seperti yang lama, dan di Home bagian atasnya diberi fade.
- [x] Sesi 58dm dibatalkan: `pages.rs` kembali memanggil `pinned_head(..., anchor, ...)` (rect yang digeser `lead`), dan `fx.rs::pinned_head` memakai lagi `inner.top() + 30.0` untuk kata "Home" dan `inner.top() + 13.0` untuk garis berhenti sapaan, sehingga posisinya sama seperti di `seven.patch` awal (sekitar 69 px dari atas dengan title bar sendiri).
- [x] Fade atas Home dipasang lagi: `home_fade` (disalin persis dari `seven.patch` awal: solid dari pojok kiri atas layar sampai `inner.top()`, lalu gradien 84 px ke bawah, kekuatan `k * 0.96` dengan `k` naik 0 sampai 1 antara scroll 20 dan 80 px) beserta `use super::shell`, `ground = shell::page_ground(app)` dan parameter `app` di `pinned_head`. `inner` yang diberikan adalah `anchor`, jadi garis fade jatuh di tempat yang sama seperti dulu meski margin panel sudah 0.
- Glow judul dari 58dg tetap ada (tidak terlihat jelas di atas fade). Fade lain (bawah semua halaman, atas Library/Search/Settings/Downloads/Local/Transfer) tetap dihapus seperti di 58df; tombol profil tetap di +38 px (58dn).
- [x] `RELEASE_NOTES.md` bagian "No more edge fades" ditulis ulang. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: fade Home sama seperti dulu (tebal di atas, hilang ke bawah) dan tidak ada garis tajam di pinggirnya, "Home" kembali ke posisi lama, dan glow tidak terlihat aneh di atas fade.

## Sesi 58dp (fade Home lebih halus, opsi "Edge fades")
- Permintaan user: (1) fade atas Home terlalu "patah" dari tebal ke tipis, bikin smooth; (2) opsi baru, default mati: bila hidup, fade/bayangan lama muncul lagi (di bawah kolom search, di bawah judul Settings, dan fade bawah seperti dulu); (3) fade atas Home yang baru tetap ada, opsi mati atau hidup.
- [x] `fx.rs::home_fade`: dulu satu gradien linear 84 px (siku di kedua ujung). Kini solid dari pojok kiri atas sampai `inner.top()`, lalu 32 pita sepanjang 120 px dengan kurva smootherstep (`1 - (6t^5 - 15t^4 + 10t^3)`), datar di kedua ujung, sehingga tidak ada garis di awal maupun akhir. Kekuatan tetap `k * 0.96`.
- [x] Opsi "Edge fades": field `App::edge_fades` (`mod.rs`: field, `get("edge_fades").is_some_and(|v| v == "1")` jadi default mati, `storage.set_string("edge_fades", ...)`), baris di Settings > Appearance (`pages.rs::settings_appearance`, di atas "Scroll long titles on hover"), dan dua entri `i18n.rs` (judul dan deskripsi, Indonesia).
- [x] Saat hidup, blok fade lama dipulihkan persis dari `seven.patch` awal di `pages.rs::page`, sebelum `pinned_head`: pita gradien 36 px di dasar area scroll (semua halaman, termasuk Home) dan `top_fade` untuk Library, Search, Settings, Downloads, Local, Transfer (di bawah kepala di Search dan Settings: `up = false`). `top_fade` dan `FADE` (0.82) dipulihkan di `fx.rs`. Referensi atasnya memakai `anchor` (rect yang digeser `lead` untuk halaman tanpa kepala tetap), karena margin atas panel kini 0; hasilnya jatuh di tempat yang sama seperti dulu.
- [x] `home_fade` tidak bergantung pada opsi: dipanggil dari `pinned_head` seperti di 58do.
- [x] `RELEASE_NOTES.md` bagian "No more edge fades" diganti jadi "Edge fades are an option". `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: opsi muncul di Settings > Appearance dan tersimpan; mati = tidak ada fade lain selain fade atas Home; hidup = fade bawah dan fade bawah-kolom-search/judul-Settings kembali seperti sebelum sesi 58df; fade atas Home kini halus (tidak ada "patah"); pencarian di Settings menemukan "Edge fades". Jika masih terasa kurang halus, naikkan `DEPTH` (120) di `home_fade`.

## Sesi 58dq (slider ketebalan fade atas Home)
- Permintaan user: fade atas (Home) terlalu tebal; buat slider di Appearance untuk mengatur ketebalannya.
- Tafsiran: "ketebalan" = tinggi fade dari tepi atas jendela, dalam px (bukan kepekatan). Kepekatan tetap `k * 0.96` yang naik saat scroll.
- [x] `fx.rs::home_fade(ui, inner, ground, strength, height)`: digeser dari "solid sampai `inner.top()` lalu 120 px" menjadi satu rentang `height` dari atas layar: 30% pertama solid, sisanya memudar dengan smootherstep (40 pita, datar di kedua ujung). `height < 1` (slider 0) berarti tidak digambar. Dipanggil dari `pinned_head` dengan `app.top_fade_px`.
- [x] `mod.rs`: field `top_fade_px: u32` (default 130 px, dulu efektifnya sekitar 159 px; disimpan di kunci `top_fade_px`, di-clamp 0..=`TOP_FADE_MAX` = 260).
- [x] `pages.rs::settings_appearance`: baris "Top fade thickness" dengan slider 0-260 px di bawah "Edge fades". `seconds_slider` dijadikan `unit_slider(..., unit)` (label nilai/min/max memakai satuan, lebar label dilebarkan); crossfade memanggilnya dengan "s". `i18n.rs`: judul ("Ketebalan fade atas") dan deskripsi.
- Slider tidak bergantung pada "Edge fades": fade atas Home tetap ada (kecuali slider 0).
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: slider tampil rapi (label "130 px", "260 px", "0 px") dan baris crossfade tetap rapi; menggeser slider langsung mengubah fade di Home; 130 px terasa lebih tipis dari sebelumnya dan "Home" yang menempel tetap kebaca; nilai tersimpan setelah restart. Jika yang dimaksud "tebal" ternyata kepekatan, bisa ditambah slider kedua.

## Sesi 58dr (area di sekitar player bar tidak bisa diklik)
- Laporan user (video rekaman layar `20261217-0934-13_5746799.mp4`, jendela 1252x354 di Home): kartu carousel di sekitar pill player (kiri, kanan, atas, bawahnya) tidak bisa diklik, dan kursor tetap panah, bukan tangan.
- Penyebab: `shell::player_bar` mendaftarkan `ui.interact(full, "player-strip", Sense::hover())` pada seluruh strip pemutar (`bar_height()` = 78 px, selebar bagian utama jendela) di layer `Order::Middle`, di atas halaman. Itu dulu disengaja ("Clicks in the fade stay with the player") untuk fade bawah, tetapi kini fade itu opsional dan strip selebar jendela itu menelan hover dan klik di luar pill.
- [x] `shell.rs::player_bar`: interaksi strip dihapus. Hanya pill (`bar-pill`, `Sense::click()`, dan tombol-tombol di dalamnya) yang menerima pointer; sisa strip milik halaman. Parameter `frosted` tidak terpakai lagi dan diganti nama `_frosted` agar pemanggilnya tidak berubah.
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil dan belum dicoba (sandbox tanpa cargo, tanpa egui untuk dicek). Cek: kartu di sekitar pill kembali bisa diklik dan kursor jadi tangan; menyeret/menggulung di strip itu menggulung halaman; pill tetap menerima klik, klik kanan, dan swipe-nya; dengan "Edge fades" hidup klik di area fade bawah menembus ke baris di bawahnya. Jika masih ada area yang tidak bisa diklik, penyebab lain: `Area` "player-bar" itu sendiri (bisa dicoba `.interactable(false)` pada Area bila tombol di dalamnya tetap bekerja).

## Sesi 58ds (slider fade atas = tebal-tipis, bukan tinggi)
- Koreksi user: slider "Top fade thickness" harus mengatur tebal-tipis (kepekatan) fade, bukan panjang-pendeknya. Mengganti tafsiran di sesi 58dq.
- [x] `fx.rs::home_fade(ui, inner, ground, strength)`: tinggi kini tetap, `HEIGHT = 160` px dari atas layar (30% pertama solid, sisanya smootherstep, 40 pita); parameter `height` dihapus. `strength` = `k * 0.96 * top_fade_pct / 100`, jadi slider mengalikan kepekatan; 100% = kepekatan lama, 0 = tidak digambar.
- [x] `mod.rs`: `top_fade_px` diganti `top_fade_pct: u32` (kunci simpan `top_fade_pct`, default 60, di-clamp 0..=100); konstanta `TOP_FADE_MAX` dihapus. `pages.rs`: slider 0-100 dengan satuan "%", deskripsi baru. `i18n.rs`: terjemahan deskripsi diganti (judul "Ketebalan fade atas" tetap).
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: slider menampilkan "0 %", "100 %", nilai di tengah; menggesernya langsung mengubah kepekatan fade di Home; default 60% terasa lebih tipis dari sebelumnya dan "Home" yang menempel tetap terbaca. Kunci lama `top_fade_px` (dari 58dq, belum pernah dirilis) tidak dipakai lagi.

## Sesi 58dt (slider gaya liquid glass)
- Permintaan user (gambar referensi: trek tebal berujung bulat, tombol kapsul kaca lebar yang tembus pandang): kerjakan gaya liquid glass untuk slider.
- [x] `widgets.rs`: `capsule_gradient` (kapsul dari mesh kipas dengan gradien vertikal) dan `liquid_knob(p, c, size, press, fade)`: bayangan 3 lapis di bawah, badan kaca putih kebiruan (opasitas 0.40 di atas ke 0.10 di bawah, makin bening saat ditekan), goresan miring di tengah (poligon cembung), garis tepi (putih 150/255 tema gelap, abu 60/255 tema terang), dan cahaya tipis di bagian dalam tepi atas. Saat ditekan membesar 14%. Tidak ada refraksi sungguhan (egui tidak bisa memburamkan atau membengkokkan isi di belakang bentuk), jadi "kaca"-nya lapisan putih tembus pandang.
- [x] `pages.rs::unit_slider` (dipakai crossfade dan Top fade thickness): trek 8 px (dulu 4) berujung bulat, ruang di kedua ujung selebar setengah knob (inset 40 total), isian aksen diperpanjang 15% lebar knob ke bawah kaca supaya warnanya tembus di knob, plus garis kilap tipis di atas isian. Knob 36x22 (+5% saat hover).
- Tidak diubah (tetap `glass_knob` bulat): slider vertikal Equalizer (`pages.rs`), slider progres dan volume di pemutar (`shell.rs`). Bisa menyusul bila user mau.
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: bentuk kapsul rapi (ujung bulat, tidak bergerigi), tembus pandangnya cukup supaya isian kelihatan di dalam knob, tema gelap dan terang (rim dan bayangan terbaca), posisi 0% dan 100% knob tidak keluar dari baris, label nilai di kiri tidak bertabrakan dengan knob. Jika kurang "kaca", naikkan opasitas goresan atau rim di `liquid_knob`.

## Sesi 58du (fade atas Home menipis bertahap, label persen dihapus)
- Keluhan user: fade atas masih tidak halus; harusnya dari paling atas tebal lalu menipis terus-menerus. Dan hapus keterangan persen di baris slider itu.
- Penyebab: kurva 58ds punya dataran solid di 30% pertama (48 px sama pekat) lalu smootherstep datar di kedua ujung, sehingga tampak seperti pita solid yang tiba-tiba memudar.
- [x] `fx.rs::home_fade`: tanpa dataran. Kepekatan di tinggi `t` (0 di tepi atas layar, 1 di kaki) = `strength * (1 - t)^2`, jadi paling pekat tepat di tepi atas dan terus menipis; kakinya mendatar sendiri (turunan 0 di t = 1). `HEIGHT` 180 px (dulu 160), 64 pita (dulu 40). Parameter `strength` tetap `k * 0.96 * top_fade_pct / 100`.
- [x] `pages.rs::unit_slider`: satuan kosong ("") berarti tanpa angka di samping slider (nilai, maksimum, minimum tidak digambar dan tidak ada jarak untuk mereka). Slider "Top fade thickness" memakai satuan kosong; slider crossfade tetap menampilkan "s". Nama untuk aksesibilitas tetap dikirim.
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: tidak ada pita solid di tepi atas dan tidak ada garis di mana pun; tulisan "Home" yang menempel (sekitar 69 px dari atas, kepekatan fade di situ sekitar 38% dari kekuatan) masih terbaca berkat glow; jika baris di belakangnya terlalu terlihat, naikkan `HEIGHT` atau ganti pangkat 2 menjadi lebih kecil (1.6).

## Sesi 58dv (pill slider = pill toggle, tanpa efek kaca tambahan)
- Keluhan user: pill kaca slider harus sama dengan pill toggle saat ditekan, tanpa efek kaca aneh; dan saat tidak ditekan berbentuk putih seperti toggle.
- [x] `widgets.rs`: fungsi baru `pill_knob(p, knob, press, fade)` berisi persis gambar pill toggle (bayangan lembut yang hilang saat ditekan, badan putih yang jadi kaca bening 84% saat ditekan, garis tepi putih 1.5 px dan garis kilap di atas). `switch_paint` memanggilnya sehingga tampilan toggle tidak berubah. `liquid_knob` dan `capsule_gradient` (dari sesi 58dt: gradien, goresan miring, bibir cahaya, bayangan 3 lapis) dihapus.
- [x] `pages.rs::unit_slider`: pill berukuran seperti pill toggle setinggi 26: diam 27.3x22, ditekan 40.3x33.8 (interpolasi dengan `widgets::pressed`); tanpa pembesaran saat hover; garis kilap di atas isian dihapus (isian polos). Trek tetap 8 px berujung bulat dan isian masih memanjang 15% lebar pill ke bawahnya agar tembus saat pill bening. Variabel hover yang tak terpakai dihapus.
- Tidak diubah: slider vertikal Equalizer dan slider progres/volume pemutar (tetap `glass_knob` bulat).
- [x] `RELEASE_NOTES.md` bagian slider ditulis ulang. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: pill slider putih dan sama dengan pill toggle saat diam, saat digenggam menjadi kaca persis seperti toggle ditekan, dan tidak keluar dari baris di ujung 0 dan 100 (ruang 20 px di tiap ujung trek).


## Sesi 58dw (ikon Settings di sidebar disamakan)
- Keluhan user: ikon Settings di sidebar paling besar sendiri; samakan dengan yang lain.
- Penyebab: semua ikon digambar dari kanvas PNG 256x256 dengan ukuran tab sendiri (`tabbar.rs::TABS`), tetapi gambar roda gigi mengisi 84% x 92% kanvasnya (bbox 21,10 sampai 235,246), sedangkan Home, Search, dan Library hanya 62-64% (sekitar 160 dari 256). Pada `size: 24.0` roda gigi tampil setinggi sekitar 22 px, sementara Home 13.8 px, Search 13.9 px, dan Library 15 px.
- [x] `tabbar.rs`: `size` Settings 24.0 diganti 16.5, sehingga tampil sekitar 15.2 x 13.8 px, sebanding dengan Library dan Home. Ukuran Home (22), Search (22), Library (24) tidak diubah.
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: keempat ikon tampak sama besar, gelap-terang, dan saat aktif (versi terisi). Jika roda gigi masih kebesaran atau terlalu kecil, ubah angka 16.5 (tiap 1.0 = 6% ukuran).

## Sesi 58dx (default slider Top fade thickness jadi 100%)
- Permintaan user: untuk pengguna baru slider harus penuh; ganti default ke 100.
- [x] `mod.rs`: `top_fade_pct` default 100 (dulu 60) bila kunci `top_fade_pct` belum tersimpan; yang sudah menyimpan nilai sendiri tidak berubah. Kepekatan fade atas Home untuk pengguna baru kini `k * 0.96` penuh.
- [x] `RELEASE_NOTES.md` tidak perlu diubah (tidak menyebut nilai default). `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek pada instalasi baru (tanpa data tersimpan): slider "Top fade thickness" terbuka di posisi penuh.

## Sesi 58dy (fade atas Home lebih tebal di 100%)
- Keluhan user: di 100% fade atas Home masih kurang tebal.
- [x] `fx.rs::home_fade`: kekuatan puncak di tepi atas kini 1.0 (pekat penuh) pada slider 100% (dulu `k * 0.96`; pemanggil di `pinned_head` kini `k * top_fade_pct / 100`). Kurva `(1 - t)^1.5` (dulu `(1 - t)^2`) sehingga menipisnya lebih pelan dan tetap datar di kaki (turunan 0 di t = 1). `HEIGHT` 200 px (dulu 180). Perbandingan kepekatan pada slider 100%: di tepi atas 0.96 jadi 1.0; di 25% tinggi 0.54 jadi 0.65; di 50% 0.24 jadi 0.35; di 75% 0.06 jadi 0.125; di sekitar 69 px (tempat tulisan "Home" menempel) sekitar 0.37 jadi sekitar 0.53.
- [x] `RELEASE_NOTES.md` tidak perlu diubah (tidak menyebut angka). `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: 100% kini terasa cukup tebal, tidak ada garis di kaki fade (pangkat 1.5 sedikit kurang datar daripada 2), dan "Home" yang menempel terbaca. Jika masih kurang tebal, turunkan pangkat (1.2) atau naikkan `HEIGHT`.

## Sesi 58dz (tombol Downgrade version di hidden card)
- Permintaan user: tambahkan tombol downgrade versi di hidden card (`hasan.rs`, dibuka dengan tujuh ketukan di logo kiri bawah).
- [x] `update.rs::Updater::install_version(version)`: mengambil rilis `BY_TAG + version`, mencari aset `asset_name(version)` (di Windows `Seven-windows.zip`), lalu memakai `fetch` yang sama dengan update biasa. State berjalan `Checking`, `Downloading`, `Ready`, atau `Failed("Seven X has no ... to install")`. Tidak melakukan apa pun saat `Checking` atau `Downloading` sedang berjalan.
- [x] `hasan.rs`: tombol lebar "Downgrade version" / "Turunkan versi" (kata-katanya lewat `pick`, tidak masuk tabel terjemahan, seperti isi kartu lainnya) di bawah baris tiga tombol. Menekannya membuka daftar rilis yang lebih lama dari versi sekarang (dari `updater.history()`, 8 rilis terakhir, `newer()` dipakai untuk menyaring), tiap baris "vX.Y.Z tanggal" dengan tombol "Downgrade". Penekanan pertama mempersenjatai ("Tap again" / "Tekan lagi", 4 detik), penekanan kedua memulai. Baris status di atas daftar menampilkan Looking / Downloading n% / Restarting / pesan gagal; riwayat gagal punya tombol "Try again" (`reload_history`). Di salinan yang tidak bisa memperbarui diri (`updatable()` salah) hanya ada catatan bahwa fitur ini tidak tersedia.
- Memulai downgrade mengisi `app.update_announced = Some(versi)` (supaya kotak "Update available/ready" tidak muncul untuk versi lama itu) dan `app.restart_when_ready = true` (begitu `Ready`, jalur update yang ada memanggil `restart_to_update`, lalu `on_exit` menjalankan `install(true)`). Pengaturan tidak dihapus; `guard_settings` tetap membuat cadangan seperti pada update.
- `card_button` dipisahkan dari `buttons` supaya tombol lebar dan tombol tiga-baris memakai gambar dan animasi yang sama (tampilan tiga tombol lama tidak berubah).
- Catatan perilaku: versi yang lebih baru tetap akan ditawarkan oleh pemeriksaan update otomatis (kotak update dengan "Later"). Dengan pembaruan otomatis hidup, versi baru diunduh di latar tetapi tidak dipasang tanpa persetujuan.
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil dan belum dicoba (sandbox tanpa cargo dan jaringan GitHub). Cek: kartu tampil rapi dan bisa di-scroll saat daftar terbuka; daftar hanya berisi versi lebih lama; dua tekan memulai unduhan dan aplikasi restart ke versi itu; rilis lama tanpa `Seven-windows.zip` menampilkan pesan gagal yang jelas; kotak update tidak muncul selama downgrade; tiga tombol lama (Replay setup, Open data folder, Restart Seven) tidak berubah.

## Sesi 58ea (Downgrade version jadi Choose version)
- Permintaan user: bukan downgrade saja; pilih versi, supaya bisa pindah-pindah versi dari hidden card.
- [x] `hasan.rs`: fungsi `downgrade` diganti `versions`. Tombol lebar "Choose version" / "Pilih versi" (terbuka: "Hide versions" / "Sembunyikan versi") membuka daftar semua rilis di riwayat (8 terakhir, `updater.history()`), tanpa saringan lagi. Tiap baris: "vX.Y.Z" tebal, di sebelahnya "current / newer / older" ("sekarang / lebih baru / lebih lama") dan tanggal, dan tombol "Switch" / "Pindah" (dua tekan, tekanan pertama jadi "Tap again" / "Tekan lagi" 4 detik). Baris versi yang sedang dipakai bertombol "In use" / "Dipakai" dan nonaktif; semua tombol nonaktif saat `Checking`, `Downloading`, atau `Ready`.
- Alur pasang tidak berubah dari 58dz: `update_announced = Some(versi)`, `restart_when_ready = true`, `updater.install_version(versi)`; kini boleh versi yang lebih baru juga. Komentar `install_version` di `update.rs` disesuaikan ("older or newer"). Jangkauan: hanya 8 rilis terakhir (`HISTORY_LEN`), rilis lebih tua tidak terdaftar.
- [x] `RELEASE_NOTES.md` bagian hidden card ditulis ulang. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil dan belum dicoba (sandbox tanpa cargo dan jaringan GitHub). Cek: label "current/newer/older" tidak bertabrakan dengan tombol di kanan pada kartu selebar 620; versi yang dipakai tidak bisa dipilih; pindah ke versi lebih baru dan lebih lama sama-sama menyelesaikan unduh dan restart. Jika rilis yang diinginkan lebih tua dari 8 terakhir, naikkan `HISTORY_LEN` di `update.rs` (juga memanjangkan riwayat versi di Settings).

## Sesi 58eb (tombol R: roll acak)
- Permintaan user: keybind baru R. Ditekan di carousel Home atau di Search = roll di situ; di tempat lain muncul kartu berisi roll seperti roll musik.
- [x] `keys.rs`: `Cmd::Roll` (id `roll`, label "Random play", default R tanpa modifier, `Guard::NotTyping` supaya mengetik "r" di kotak tidak memicunya). Muncul otomatis di Settings > Keyboard shortcuts (bisa diganti) dan di kartu bantuan `?` (`help.rs`: grup "Playback"; tes "setiap perintah ada di tepat satu grup" tetap lulus). i18n: "Random play", "Press R to roll again, Esc to close.", "Not enough songs to roll yet. Play or like some music first." (Indonesia ada).
- [x] `actions.rs::shortcuts`: arm `keys::Cmd::Roll if !strip => gacha::roll_key`. Saat kartu roll terbuka (`gacha::card_open`) pintasan lain menunggu (seperti kartu bantuan), jadi Esc hanya menutup kartu.
- [x] `gacha.rs`: `take_flag` (bendera satu frame di data egui), `roll_pill` dan `roll_line` (tombol dadu dan baris lagu, dipakai bersama oleh Search dan kartu), `roll_key`: di Home dengan carousel terlihat (`page-scroll-y` <= 220 dan now playing tertutup) memasang bendera `roll-ask-home`; di Search memasang `roll-ask-search`; selain itu membuka kartu (`roll-card` = waktu buka, `roll-card-new`). `roll_card`: `egui::Modal` kaca OLED seperti kartu bantuan, 440 px, berisi judul, reel `paint` 380x230 tanpa latar, tombol roll dan baris lagu; roll otomatis saat dibuka, R atau tombol me-roll lagi, `step` menjalankan tik, lonceng, dan memutar lagu; menutup bila Esc, klik di luar, atau draw selesai dan hilang (`LINGER` 6 dtk). Bila lagu kurang dari `FEWEST` kartu hanya menampilkan pesan.
- [x] `hero.rs::show`: bendera `roll-ask-home` dipakai setelah `let mut jump`: pindah ke slide Random (lewat mekanisme `jump` yang ada, jadi dengan dissolve biasa) dan memanggil `roll`/`preload`. `search_roll` memakai `roll-ask-search`. `pages.rs::page` menyimpan `page-scroll-y` tiap frame. `mod.rs` memanggil `gacha::roll_card` setelah `hasan::show`.
- [x] `RELEASE_NOTES.md` diperbarui. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil dan belum dicoba (sandbox tanpa cargo). Cek: R di Home bagian atas pindah ke slide Random dan roll; R di Home yang di-scroll turun, di Library, Settings, dan di dalam Now playing membuka kartu; R di Search me-roll di tempat; R saat mengetik di kolom search tidak melakukan apa-apa; kartu menutup dengan Esc dan klik luar; Esc tidak menutup Now playing di belakangnya; ikon kartu tidak bocor antar frame; baris "Random play" muncul di daftar pintasan.

## Sesi 58ec (hidden card tidak disebut di RELEASE_NOTES)
- Aturan dari user: perubahan di hidden card (`hasan.rs`, dibuka dengan tujuh ketukan di logo) tidak boleh ditulis di `RELEASE_NOTES.md`; cukup dicatat di file progress ini.
- [x] Bagian "Choose your version from the hidden card" dihapus dari `RELEASE_NOTES.md` (fitur "Choose version" dari sesi 58dz dan 58ea tetap ada di kode). Tidak ada perubahan kode; `seven.patch` sama seperti sesi 58eb.
- Untuk sesi berikutnya: jangan menambah catatan rilis untuk apa pun yang hanya ada di hidden card.

## Sesi 58ed (default instalasi baru)
- Permintaan user: untuk orang yang baru mengunduh, Outline umum = No outline, dynamic island = Default, dan Edge fades hidup.
- [x] `mod.rs`: `outline_style` default 3 ("No outline"; dulu 1 = Specular 26) bila tidak ada nilai tersimpan; urutan `get("outline_style").or_else(get("island_specular"))` tetap, jadi yang pernah memilih tidak berubah. `edge_fades` default hidup (`get("edge_fades").is_none_or(|v| v == "1")`; dulu mati). Komentar field disesuaikan.
- Sudah begitu dari awal, tidak diubah: outline dynamic island sendiri `island_outline` default 0 ("Default") dan `island_follow_outline` default mati (tidak mengikuti outline umum), jadi pada instalasi baru island memakai "Default" walau outline umum "No outline".
- Catatan: pengguna lama yang sudah menyimpan `edge_fades = 0` atau `outline_style` tetap pada pilihan mereka.
- [x] `RELEASE_NOTES.md`: kalimat "off by default" untuk Edge fades diganti "on by default" dan bagian "New install defaults" ditambah. `build.yml` tidak berubah. `seven.patch` diregenerasi, `git apply --check` bersih, identik dengan work tree.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek pada instalasi baru (tanpa data tersimpan): Settings > Appearance > Outline = No outline, Dynamic island outline = Default dengan "Follow the general outline" mati, dan Edge fades menyala.

## Sesi 58ee (perbaikan error build tombol R)
- Log GitHub Actions (19 Des 2026): satu-satunya error `E0308 match arms have incompatible types` di `gacha.rs::roll_key` (arm `Some(name)` mengembalikan `RawKey` dari `insert_temp`, arm `None` mengembalikan `()`). Sisanya hanya warning (136, termasuk `Id::new` deprecated dan variabel tak terpakai; tidak menghentikan build).
- [x] `gacha.rs::roll_key`: arm `Some(name)` dibungkus `{ d.insert_temp(...); }` supaya bertipe `()`. Jumlah baris hunk tidak berubah. `RELEASE_NOTES.md` dan `build.yml` tidak berubah.
- [ ] Belum dikompil ulang (sandbox tanpa cargo). Cek build lolos, lalu cek perilaku tombol R seperti di sesi 58eb.

## Sesi 58ef (default Outline umum balik ke Specular 26)
- Permintaan user (19 Des 2026): user berubah pikiran; instalasi baru lagi-lagi Outline umum = Specular 26 (menggantikan "No outline" dari sesi 58ed). Dynamic island tetap "Default" dan Edge fades tetap hidup.
- [x] `mod.rs`: `outline_style` fallback `map_or(1, ...)` (dulu 3). Urutan `get("outline_style").or_else(get("island_specular"))` tidak berubah, jadi yang sudah punya nilai tersimpan tidak berubah. Jumlah baris patch sama.
- [x] `RELEASE_NOTES.md`, bagian "New install defaults": "No outline" diganti "Specular 26". `build.yml` tidak berubah.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek pada instalasi baru: Settings > Appearance > Outline = Specular 26.

## Sesi 58eg (Up next di Clock mode)
- Permintaan user (19 Des 2026): Clock mode bisa menampilkan Up next seperti maximize player, lewat tombol Q atau tombol baru di sisi kiri tombol Prev yang ikut memudar; sistem munculnya disamakan dengan maximize player, tanpa kode ganda.
- Catatan: kode panel Up next maximize player ada di kode dasar BitChord (tidak terlihat di patch), jadi Clock mode memanggil `shell::queue_list(app, ui, "clock", false)` (daftar yang sama) dengan label "UP NEXT" sendiri, bukan menyalin isinya. Status dipakai bersama lewat `app.np_tab == NpTab::UpNext` (Q di `actions.rs` sudah men-toggle itu saat player terbuka, tidak diubah), jadi tab yang sama terbuka juga di maximize player.
- [x] `nowplaying.rs::clock_body`: `queue_on = wide && np_tab == UpNext`; `split = wide && (queue_on || lirik aktif)`; `qa` (anim 0.4 dtk) menukar kolom kanan: lirik memudar `ml = m*(1-qa)`, daftar queue memudar `qv = qa*m` di rect yang sama (`words`). Baris "UP NEXT <judul>" kanan bawah memudar dengan `m*(1-qa)` saat daftar terbuka. Tombol list (tiga baris + titik) di `tcx - step - 78k`, simetris dengan tombol lirik, hanya `wide`, warna/kilau/`calm` sama dengan tombol lirik; klik = toggle `np_tab` UpNext <-> Art.
- [x] Tombol lirik dan `actions.rs` Cmd::Lyrics di Clock mode: bila Up next sedang tampil, L / tombol lirik menutupnya (`np_tab = Art`) dan menyalakan `clock_lyrics`, bukan menyembunyikan lirik.
- [x] Header hunk diperbarui (dihitung ulang otomatis, diuji identik pada patch sebelumnya); `git apply --stat` bersih. `build.yml` tidak berubah. `RELEASE_NOTES.md`: bagian "Up next in Clock mode".
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: Q di Clock mode membuka daftar di kolom kanan (layout jadi split bila tadinya centered), Q lagi menutup; tombol list di kiri Prev ikut memudar dan menyala saat terbuka; klik baris melompat ke lagu; di jendela sempit (< 760 px) tombol dan daftar tidak muncul; kembali ke maximize player membuka tab Up next yang sama.

## Sesi 58eh (roll acak di dynamic island)
- Permintaan user (19 Des 2026): di dynamic island bisa tekan R / roll musik; selama roll semua tampilan island kosong dan hanya tampilan roll seperti biasa.
- Keputusan: island tidak pernah fokus (WS_EX_NOACTIVATE), jadi R dibaca dengan `GetAsyncKeyState(0x52)` di thread island (deteksi tepi), hanya saat kartu terbuka, kursor di atas island, tanpa Ctrl/Alt/Win, bukan saat menu/roll. Plus tombol dadu di kartu (zona `roll` di `CARD.0 - 96`, bar volume dipendekkan ke `CARD.0 - 126`). R di island tetap R (tidak mengikuti pintasan yang diubah di Settings).
- [x] `island.rs`: `Cmd::Roll`; `Sleeve` (judul, artis, `cover` diisi belakangan lewat `set_cover`) dan `Roll { sleeves, from, to, started, spin, played }` di `State.roll`. Island menggerakkan reel sendiri dari waktu (`roll_pos`, easing sama dengan `Reel::pos`), jadi mulus walau jendela utama tersembunyi. `Anim`: `roll_t`, `roll_last` (dipertahankan selama memudar), `roll_warmed`, `r_was`.
- [x] Tampilan roll: `roll_t` menutup isi kartu (`card_a`, sampul pill/kartu, daftar, lirik jadi 0), tinggi kartu ke `ROLL_H` (132), kontrol tidak bisa diklik saat roll (`Hit::None`), kartu dipaksa terbuka. Reel: sampul 64 pt bergeser (jarak 80 pt, mengecil/memudar menjauhi tengah), judul dan artis sleeve terdekat di bawah (marquee-fade bila terlalu panjang), cincin `arc` membuka dari sleeve tengah selama 1,2 dtk setelah lagu mulai.
- [x] `dynamic_island.rs`: `island_roll_start` (muat `gacha::load`, `gacha::roll`, ambil sampul tiap lagu unik lewat `gacha::art_url`, simpan sleeves di data egui) dan `island_roll_tick` (`gacha::step` = tik, lonceng, `Action::Play`; `request_repaint_after(30 ms)`; roll berakhir 1,6 dtk setelah lagu mulai, `ISLAND_ROLL_AFTER`). Reel yang sama dengan carousel Home (`home-gacha`), jadi hasil terlihat juga di sana.
- [x] `gacha.rs`: `SPIN` dibuat `pub`, ditambah `Reel::sleeves()` dan `Reel::timing(now)`. Tidak ada logika roll yang diduplikasi.
- Catatan: bila island hilang di tengah roll (Seven dibawa ke depan), roll berhenti tanpa lagu baru (aturan lama `load`). Kurang dari 4 lagu dikenal = tidak ada roll.
- [ ] Belum dikompil (sandbox tanpa cargo); header hunk dihitung ulang, kurung seimbang. Cek: dadu dan R memulai roll; kartu hanya berisi reel, sampul muncul saat terunduh; tik dan lonceng terdengar; lagu terpilih main, cincin muncul, lalu island kembali dengan lagu baru; R saat mengetik di aplikasi lain dengan kursor jauh dari island tidak berefek.

## Sesi 58ei (Clock mode ditutup tidak boleh menampakkan maximize player)
- Permintaan user (19 Des 2026, dua video): menutup Clock mode yang dibuka dari Home (C) menampakkan maximize player (cover, lirik, Up next) sepersekian detik saat player meluncur turun; padahal player tidak dibuka sebelumnya. Harusnya layar tetap hitam jam sampai hilang.
- Akar (dua jalur): (1) `nowplaying::overlay` mereset `clock_mode` begitu `np_open` false, padahal animasi tutup (`np-open`, 0,42 dtk) masih menggambar; (2) `App::leave_clock` (tombol X dan Esc) mengosongkan `clock_mode` di frame yang sama dengan `np_open = false`. Tombol C di `actions.rs` lewat `leave_clock` juga. Pintasan Search (`Cmd::Search`) punya baris `self.clock_mode = false` sendiri dengan akibat sama.
- [x] `nowplaying.rs::overlay`: reset `clock_mode` dipindah ke dalam `if t <= 0.001 { ...; return; }`, yaitu setelah player selesai menutup. `mod.rs::leave_clock`: bila `clock_outside` (dibuka dari halaman lain) hanya `np_open = false` dan `clock_mode` dibiarkan; selain itu (dibuka dari dalam player) `clock_mode = false` seperti dulu. `actions.rs` Cmd::Search: baris `self.clock_mode = false` dihapus.
- Catatan: bila player dibuka lagi (F) tepat di tengah animasi turun, ia terbuka dalam Clock mode karena belum sempat direset; dianggap wajar.
- [x] `RELEASE_NOTES.md`: bagian "Clock mode closes cleanly". `build.yml` tidak berubah. Header hunk `nowplaying.rs`, `actions.rs`, `mod.rs` dihitung ulang.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: C dari Home lalu C, X, dan Esc: layar tetap hitam sampai hilang; C dari Search juga; Clock mode yang dibuka dari dalam player tetap kembali ke player biasa.

## Sesi 58ej (Gacha music di menu titik tiga dynamic island)
- Permintaan user (19 Des 2026): tombol dadu di island dihapus dan diganti opsi "Gacha music" di menu titik tiga di bawah Output; lalu user berubah pikiran: tombol dadu DIKEMBALIKAN seperti awal, opsi menu tetap; lalu ikon opsi menu jangan bintang, ganti dadu.
- [x] Keadaan akhir: `island.rs` identik dengan sesi 58eh (zona `roll`, `Hit::Roll`, dadu, bar volume sampai `CARD.0 - 126`), hanya komentar `Cmd::Roll` disebut juga menu. `island_menu.rs`: `Shown.gacha`; baris setelah "Output" memakai `widgets::menu_row(ui, "Gacha music", |ui, at, color| gacha::die(ui.painter(), at, 7.5, color, 0.0))`, jadi dadu yang sama dengan tombol roll. `widgets.rs::menu_row` diubah dari `fn` ke `pub(super) fn` (isi tidak berubah). `dynamic_island.rs::island_menu_pass`: `shown.gacha` menutup menu (`MenuDone::Close`) dan memanggil `island_roll_start(ctx)` langsung (fungsi yang sama dengan `Cmd::Roll`, tanpa kode undian baru). i18n: "Gacha music" -> "Gacha musik".
- [x] `RELEASE_NOTES.md`: bagian "Gacha music in the island menu". `build.yml` tidak berubah. Hitungan hunk file baru (`island_menu.rs`, `dynamic_island.rs`, `island.rs`, `i18n.rs`) dihitung ulang.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: menu titik tiga island menampilkan "Gacha music" dengan dadu di kanan, sejajar ikon Output; memilihnya menutup menu dan memulai reel seperti dadu/R; ukuran dadu 7,5 terasa pas (ubah di `island_menu.rs` bila tidak).

## Sesi 58ek (titik tiga di Clock mode)
- Permintaan user (19 Des 2026): di Clock mode tambah titik tiga minimalis di kanan tombol lirik; menunya sama dengan titik tiga maximize player tanpa kode ulang; titik tiga ikut memudar saat `calm` seperti yang lain.
- [x] `nowplaying.rs::clock_body`: memanggil `options_menu(app, &mut dui, dots, &track)` (fungsi yang sama dengan maximize player) di `tcx + step + 134k` (`wide`) atau `+ 78k` (sempit), ukuran `34 * max(k, 0.8)`. Child ui dengan `set_opacity(calm)`; digambar bila `live || egui::Popup::is_any_open(&ctx)` (terbuka = opasitas 1, supaya tidak hilang di bawah menu; di bawah `calm` 0,25 tombol tidak digambar/diklik seperti tombol lain).
- [x] `options_menu`: bila `app.clock_mode` tanpa cakram kaca (`glass_shape` dilewati), titik lebih redup (`0.5 + 0.5h` vs `0.75 + 0.25h`), dan tinggi maksimum menu dihitung dari ruang DI ATAS tombol (`resp.rect.top() - 20`), karena tombol ada di bawah layar. Tanpa duplikasi isi menu.
- [x] `RELEASE_NOTES.md`: bagian "Song menu in Clock mode". `build.yml` tidak berubah.
- [ ] Belum dikompil (sandbox tanpa cargo). Risiko: `egui::Popup::is_any_open` mungkin belum ada di egui 0.37 (bila error, ganti dengan penanda sendiri). Cek: menu terbuka ke atas dan tidak terpotong; titik memudar bersama tombol lain; menu tetap saat pointer diam di atasnya; tombol tidak bisa diklik saat sudah memudar.

## Sesi 58el (F setelah Clock mode ditutup malah membuka Clock mode)
- Laporan user (19 Des 2026): Clock mode sudah aman, tapi sekarang F membuka Clock mode, bukan maximize player.
- Akar: perbaikan sesi 58ei membiarkan `clock_mode` tetap true selama animasi tutup player (0,42 dtk) dan baru mereset di `overlay` saat `t <= 0.001`. Bila player dibuka lagi (F) sebelum itu, `np_open` true, `t` naik dari nilai kecil dan tidak pernah mencapai nol, jadi `clock_mode` tinggal true dan player terbuka sebagai Clock mode. Jalur pintasan Search (np_open false tanpa `leave_clock`) punya cacat yang sama.
- [x] Flag baru `App.clock_fade` (tidak disimpan) = "slide-out Clock mode masih digambar sebagai jam hitam". `nowplaying::overlay`, paling atas: bila `np_open` -> `clock_fade = false`; bila tidak `np_open` tapi `clock_mode` masih true (ditutup lewat jalur mana pun) -> `clock_mode = false; clock_fade = true`; `let clock = clock_mode || clock_fade` dipakai untuk video, latar, dan `clock_body`; saat `t <= 0.001` -> `clock_fade = false`. `mod.rs::leave_clock`: `clock_mode = false` seperti semula; bila `clock_outside` juga `clock_fade = true` dan `np_open = false`. Titik tiga di Clock mode hanya digambar bila `app.clock_mode` (bukan saat slide-out). Jadi F di tengah animasi membuka player biasa; C dari Home tetap membuka Clock mode karena `clock_mode` baru disetel bersamaan `np_open`.
- [x] `RELEASE_NOTES.md` dan `build.yml` tidak berubah. Header hunk `nowplaying.rs` dan `mod.rs` dihitung ulang.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: dari Home, C lalu X (atau Esc atau C) lalu langsung F: player biasa terbuka; dari Home C, buka Clock mode, tekan kunci Search: tidak ada kilatan player dan F sesudahnya membuka player; Clock mode dari dalam player (tombol jam) tetap kembali ke player.

## Sesi 58em (crossfade antara maximize player dan Clock mode)
- Permintaan user (19 Des 2026): pindah antara maximize player dan Clock mode (C) tadinya potong langsung; buat crossfade.
- [x] `nowplaying::overlay`: nilai `mix` (0 = player, 1 = jam) disimpan di data egui (`np-clock-mix`), `cm = theme::ease_in_out(mix)`, `showing_clock = cm >= 0.999`. Selama player meluncur masuk/keluar (`t < 0.999`) atau `!np_open`, `mix` langsung mengikuti mode (tanpa fade, supaya C dari Home dan slide-out tetap hitam seperti sebelumnya); hanya di player yang sudah terbuka penuh `mix` bergerak 0,35 dtk (`stable_dt / 0.35`, `request_repaint` selama bergerak). `showing_clock` menggantikan `clock` untuk video dan cabang jam penuh (gambar jam hitam + `clock_body`, `return`). Saat `0.001 < cm < 0.999`: player digambar penuh seperti biasa, lalu Area kedua `now-playing-clock` (Order::Middle, dibuat sesudahnya jadi di atas) melukis tirai hitam beralpha `cm` dan `clock_body` di child ui ber-`set_opacity(cm)`. Tidak memakai opasitas pada player supaya halaman di belakangnya tidak tembus saat pertengahan fade.
- [x] `RELEASE_NOTES.md`: bagian "Clock mode fades in". `build.yml` tidak berubah. Header hunk `nowplaying.rs` dihitung ulang.
- [ ] Belum dikompil (sandbox tanpa cargo). Risiko: Area kedua melukis di luar alokasi (sama pola dengan cabang jam yang lama, seharusnya aman); `clock_body` dipanggil dari Area kedua saat fade (tombol jam bisa diklik selama fade). Cek: C dalam player memudar halus dua arah; C dari Home tetap hitam seluruh luncuran; tidak ada kilatan Home saat fade; titik tiga ikut memudar; F di tengah fade membuka player.

## Sesi 58en (kedip saat keluar dari Clock mode, lirik lambat muncul)
- Laporan user (19 Des 2026, video): dari maximize player, C ke Clock mode mulus tapi lirik agak lama muncul; saat C lagi atau keluar dari Clock mode ada kedip. Catatan user: Claude sebelumnya juga pernah kena kedip saat membuat crossfade gradient antar playlist.
- Akar kedip (dugaan terkuat, belum dikonfirmasi di build): Area kedua `now-playing-clock` (sesi 58em) baru tampil satu frame terlambat pada Area egui yang baru muncul; saat keluar dari Clock mode `showing_clock` langsung false, player penuh tergambar, sedangkan tirai + jam belum ada di frame itu, jadi satu frame player terang tampak. Akar lirik lambat: `clock_body` menganimasikan `clock-split` (0,7 dtk), `clock-words` (0,35), `clock-queue` (0,5) dari 0 tiap masuk, sehingga lirik baru muncul setelah `open` (m > 0,4).
- [x] `nowplaying.rs::overlay`: Area kedua DIHAPUS; tirai hitam (alpha `cm`) + `clock_body` di child ui ber-`set_opacity(cm)` kini dilukis di akhir closure Area utama (`if cm > 0.001`), jadi satu layer dan tanpa frame jeda. `clock_body`: penanda `clock-seen` di data egui; frame pertama masuk Clock mode (`fresh`) memakai durasi 0 untuk tiga animasi tadi (tata letak dan lirik langsung di tempatnya); `overlay` menghapus penanda saat `mix <= 0.001` (Clock mode tidak tergambar). Pindah split/centred di dalam Clock mode (L, Q) tetap meluncur.
- [x] `RELEASE_NOTES.md`: dua butir ditambah di "Clock mode fades in". `build.yml` tidak berubah. Header hunk `nowplaying.rs` dihitung ulang (hunk terakhir fungsi `overlay` kini diawali baris tambahan tanpa konteks awal; `git apply --check` lolos struktur).
- [ ] Belum dikompil (sandbox tanpa cargo). Risiko: `clock_body(app, ...)` dipanggil di akhir closure setelah `look`/`b` dipakai; bila ada error borrow (E0502) di `overlay`, salin `look` atau pindahkan pemanggilan. Cek: C dari player: jam memudar masuk, lirik langsung ada; C/X/Esc keluar: tidak ada kedip terang; C dari Home tetap hitam seluruh luncuran; L/Q di Clock mode tetap meluncur.

## Sesi 58eo (aturan C dan F: siapa yang dibuka duluan)
- Permintaan user (19 Des 2026): pisahkan Clock mode dari maximize player; bila salah satu sudah terbuka, tombol yang lain crossfade ke sana (dan sebaliknya); bila tidak ada yang terbuka (mis. dari Home), C atau F membuka yang ditekan dan menutup dengan tombol yang sama.
- Keputusan: TIDAK dipecah jadi dua overlay. Keduanya tetap satu overlay (`nowplaying::overlay`, satu `np_open`) dengan dua tampilan yang saling crossfade lewat `mix`/`cm` (58em/58en); memecahnya hanya menggandakan latar, video, dan luncuran tanpa mengubah perilaku, dan Area terpisah itulah sumber kedip 58en. Yang kurang hanya F di Clock mode, dan itu diubah.
- Koreksi catatan: sebelum sesi ini F di Clock mode BUKAN tidak berefek; `player_f_key` (58 sesi 38) menutup seluruh overlay (Action::OpenNowPlaying(false)) karena `np_open` true.
- [x] `mod.rs::player_f_key`: bila `clock_mode`, F hanya `clock_mode = false` (crossfade ke player); selain itu tetap `OpenNowPlaying(false)`. `actions.rs` Cmd::ClockMode di player terbuka: hanya `clock_mode = true` (tidak lagi mereset `clock_outside`). `nowplaying::clock_button` (tombol jam di header player) juga tidak mereset `clock_outside`. `nowplaying::overlay`: `clock_outside = false` setiap `np_open` false (peran "dibuka duluan" berakhir bersama overlay).
- Hasil aturan: dibuka dari halaman lain dengan C -> dasar = jam (`clock_outside` true); F -> crossfade ke player, C lagi -> crossfade ke jam, C di jam menutup overlay (luncur hitam), F di player menutup player. Dibuka dengan F -> dasar = player; C -> crossfade ke jam, C/X/Esc di jam kembali ke player, F di player menutup. Esc: jam -> player (dasar player) atau menutup (dasar jam); player -> menutup.
- [x] `RELEASE_NOTES.md`: satu butir di "Clock mode fades in". `build.yml` tidak berubah. Header hunk `actions.rs`, `mod.rs`, `nowplaying.rs` dihitung ulang.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek urutan: Home C, F, F; Home C, F, C, C; Home F, C, F; Home F, C, C, F; Esc di tiap keadaan; tidak ada kedip.

## Sesi 58ep (tampilan kedua selalu kembali ke yang dibuka duluan)
- Koreksi user (19 Des 2026) atas aturan 58eo: bila Clock mode dibuka duluan lalu F (crossfade ke player), maka F atau C berikutnya kembali ke Clock mode (F = keluar dari player, kebetulan ada jam di bawahnya; C = tombol jam). Sebaliknya (player dulu, lalu C): C atau F kembali ke player. Yang dibuka duluan menutup dengan tombolnya sendiri.
- [x] `mod.rs::player_f_key`: di Clock mode F -> `clock_mode = false`; di player dengan `clock_outside` (jam dibuka duluan) F -> `clock_mode = true`; selain itu F menutup (`OpenNowPlaying(false)`). `actions.rs` Cmd::Close: cabang baru (sesudah video) `np_open && clock_outside && !clock_mode` -> `clock_mode = true` (Esc di player yang dibuka dari jam kembali ke jam, seperti F). C tidak berubah dari 58eo (di player -> jam; di jam -> `leave_clock`: dasar jam menutup, dasar player kembali ke player).
- Hasil: dasar jam: C (buka) -> F (player) -> F / C / Esc (jam) -> C (tutup). Dasar player: F (buka) -> C (jam) -> C / F / Esc (player) -> F (tutup).
- [x] `RELEASE_NOTES.md`: butir "With the full player open..." diperbarui. `build.yml` tidak berubah. Header hunk `actions.rs` dan `mod.rs` dihitung ulang.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek urutan di atas, dan Esc dengan video menyala (video ditutup dulu).

## Sesi 58eq (tombol jendela di player dan Clock mode seperti di Home, tanpa kapsul)
- Permintaan user (19 Des 2026): tombol silang, maximize/restore, dan minimize di kanan atas pada Clock mode dan maximize player diubah posisi dan bentuknya seperti di Home, tetapi tanpa kapsul dan tanpa outline.
- [x] `titlebar.rs`: `buttons_rect` selalu selebar kapsul (`PILL.x * pill_scale + PILL_GAP`, sebelumnya `3 * BUTTON_W` di player). `window_buttons`: posisi tiap tombol selalu dari `pill` (pusat tiap `PILL_BUTTON_W * k`), tanda digambar `paint_pill_button` (lingkaran hover abu / merah untuk Close, tanda 9 px) juga di player; `paint_pill` (kapsul, bayangan, outline) tetap hanya di luar player; `fade` (calm) tetap berlaku di player; cincin fokus radius 14 di semua. `paint_button` (gaya datar lama) kini tak terpakai (peringatan dead_code saja). Komentar `set_player` dan `window_buttons` disesuaikan.
- [x] `RELEASE_NOTES.md`: bagian baru "Window buttons in the player"; butir lama "The maximized player keeps its own buttons as before" diganti. `build.yml` tidak berubah. Header hunk `titlebar.rs` dihitung ulang.
- [ ] Belum dikompil (sandbox tanpa cargo). Cek: di Home tombol tetap berkapsul; di maximize player dan Clock mode tombol di tempat yang sama dengan Home tanpa kapsul/outline, memudar saat pointer diam dan muncul lagi saat digerakkan; tombol tidak tertutup elemen header player di kanan atas (tombol Sing/jam/titik tiga di header player mungkin perlu bergeser ke kiri sekarang bahwa tombol jendela lebih sempit dan lebih ke tengah vertikal); klik di area tombol saat memudar tidak berefek.

## Sesi 58er (kartu Listen Together muncul saat mencari di Settings)
- Permintaan user (22 Des 2026): saat mencari di Settings (mis. huruf X), kartu "Wanna listen together..." dan tombol Listen Together muncul terus; harusnya hanya di grup Account.
- [x] `settings.rs::settings_account`: blok pintu Listen Together diberi penjaga satu baris `if search_of(ui).only.as_deref() != Some("Account") { return; }`, sehingga hanya digambar di halaman grup Account (bukan hasil pencarian, bukan pengumpulan baris). Header hunk berkas itu dihitung ulang (+1 baris).
- [x] `RELEASE_NOTES.md`: bagian baru "Settings search". `build.yml` tidak berubah.
- [ ] Belum dikompil. Cek: cari apa saja di Settings, kartu tidak muncul; buka grup Account, kartu tetap ada dan tombolnya membuka Listen Together.

## Sesi 58es (kotak pencarian di halaman Downloads)
- Permintaan user (22 Des 2026): komentar pengguna menyarankan search bar untuk Downloads dan fast scroll. Sekarang baru search bar; fast scroll belum (belum jelas maksudnya scrollbar atau indeks huruf).
- [x] `pages.rs::downloads`: sebelum `list(...)` terakhir disisipkan blok yang menggeser `songs` dengan hasil saringan. Memakai `app.coll_search` dengan kunci `"downloads"`, `list_search(...)` dan `collection_filter(...)` yang sama dengan halaman playlist. Kotak selalu tampil bila ada unduhan. Teks "No downloaded songs match" bila tidak ada yang cocok. Tubuh fungsi `downloads` tidak ada di patch (berkas dasar), jadi hanya ekor yang diubah (+24 baris, header hunk dihitung ulang).
- [x] `RELEASE_NOTES.md`: bagian baru "Search in Downloads". `build.yml` tidak berubah.
- [ ] Belum dikompil. Risiko: `songs` di awal `downloads` mungkin bukan `Vec<Track>` (cek `.to_vec()`), tanda tangan `list_search`/`collection_filter` harus cocok dengan pemakaian di `local_playlist`. Cek: kotak muncul di Downloads, mengetik menyaring, kosong menampilkan semua, tombol X di kotak tidak membuat error, halaman Downloads kosong tidak menampilkan kotak.

## Sesi 58et (fast scroll di Downloads dan Local)
- Permintaan user (22 Des 2026): fast scroll untuk Downloads "persis seperti referensi" (video: pita tipis di tepi kanan halaman, bisa diseret). Video buram dan difilmkan dari layar, jadi bentuknya ditiru dari yang terlihat: pil tipis (4 px, melebar 8 px saat disentuh), muncul saat halaman bergerak atau pointer dekat, memudar setelah 1,2 detik, bisa diseret atau track diklik.
- [x] `pages.rs`: fungsi baru `fast_scroll(ui, id, off, content_h, view) -> Option<f32>` (setelah `local_playlist`); dipanggil di `page()` sebelum `selection_bar`, hanya untuk `Page::Downloads | Page::Local`. Offset diset lewat `out.state.clone()`, `st.offset.y = y`, `st.store(ctx, out.id)`. Header hunk `pages.rs` dihitung ulang.
- [x] `RELEASE_NOTES.md`: bagian baru "Fast scroll in Downloads". `build.yml` tidak berubah.
- [ ] Belum dikompil. Risiko: `egui::scroll_area::State` harus `Clone` dengan field `offset` publik dan `store(ctx, id)` publik; `clamped_offset()` dipakai seperti di kode lama. Cek: thumb muncul di Downloads panjang, diseret menggulir cepat, tidak muncul bila daftar pendek, tidak tertutup edge fade.

## Sesi 58eu (fast scroll di semua halaman)
- Permintaan user (22 Des 2026): "jangan cuma di download"; fast scroll berlaku di semua halaman yang bisa digulir.
- [x] `pages.rs::page`: syarat `matches!(page, Downloads | Local)` dihapus; `fast_scroll` dipanggil untuk setiap halaman (muncul hanya bila isi lebih panjang dari tampilan + 240 px). Header hunk dihitung ulang. `RELEASE_NOTES.md`: bagian jadi "Fast scroll".
- [ ] Belum dikompil. Cek di Home, Search, Settings, Library, album/playlist: thumb muncul saat menggulir, bisa diseret, tidak menutupi tombol/kartu di tepi kanan.

## Sesi 58ev (fast scroll disamakan dengan referensi rekaman)
- Rekaman user (22 Des 2026) adalah referensi dari aplikasi lain: pil abu-abu polos ±7 px, tanpa jalur, ujung bulat; abu terang (≈63%) saat menggulir/disentuh, redup (≈40%) saat diam, dan tetap terlihat (tidak hilang).
- [x] `pages.rs::fast_scroll`: lebar tetap 7 px, jalur tipis dihapus, tidak lagi hilang saat diam; alpha 0,38 (diam) naik ke 0,63 (`lit`: menggulir 1,2 dtk atau pointer di atasnya). `RELEASE_NOTES.md` disesuaikan. Header hunk dihitung ulang.
- [ ] Belum dikompil. Cek: pil tampak seperti referensi (abu, 7 px), selalu terlihat di halaman panjang, terang saat menggulir/disentuh.

## Sesi 58ew (opsi Fast scroll di Settings, default aktif)
- Permintaan user (22 Des 2026): opsi di Settings untuk fast scroll, default on.
- [x] `mod.rs`: field `fast_scroll: bool`, dibaca `get("fast_scroll").is_none_or(|v| v == "1")` (default on), disimpan di `save` dengan kunci `fast_scroll` (ikut backup otomatis). `pages.rs`: baris di Appearance setelah "Edge fades" (toggle "Fast scroll"); `page()` memanggil `fast_scroll` hanya bila `app.fast_scroll`. `i18n.rs`: ("Fast scroll","Gulir cepat"). Header hunk `mod.rs`, `pages.rs`, `i18n.rs` dihitung ulang. `build.yml` tidak berubah.
- [ ] Belum dikompil. Cek: Settings > Appearance punya baris Fast scroll (aktif); dimatikan, pil hilang di semua halaman; setelah restart pilihan tetap.

## Sesi 58ex (perbaikan error build: `offset` privat)
- Log build GitHub Actions (22 Des 2026): satu-satunya error `E0616: field offset of struct egui::scroll_area::State is private` di `pages.rs` (`st.offset.y = y`). Semua kode lain (pencarian Downloads, opsi Fast scroll, dsb.) lolos kompilasi.
- [x] `pages.rs`: `fast_scroll` tidak lagi menulis state ScrollArea. Offset tujuan disimpan di `ctx.data` (kunci `("fast-scroll-to", &page)`), lalu `page()` memakainya lewat `area.vertical_scroll_offset(y)` pada frame berikutnya (sebelum hook dev YTM_SCROLL). Header hunk dihitung ulang. `RELEASE_NOTES.md` tidak berubah (perbaikan internal).
- [ ] Belum dikompil ulang. Cek: build lolos; menyeret pil menggulir halaman; roda mouse tetap normal saat tidak menyeret.

## Sesi 58ey (fast scroll: patah-patah, ukuran berubah, tidak mentok)
- Rekaman user (22 Des 2026): pil patah-patah, kadang besar kadang kecil, tidak mentok atas/bawah.
- [x] `pages.rs::fast_scroll` ditulis ulang: panjang pil tetap (84 px) supaya tidak berubah ukuran; tinggi halaman diperhalus (`ch`, eksponensial) agar baris yang dimuat belakangan tidak membuat pil melompat; posisi pil diperhalus (`disp`, cepat) dan langsung mengikuti pointer saat diseret; ujung atas/bawah dipaksa (offset ≤1 → 0, mendekati maks → 1; saat diseret ke ujung memakai offset sangat besar yang di-clamp egui); jalur diperlebar (atas `view.top()+8`, bawah `view.bottom()-100`, di atas strip player). `RELEASE_NOTES.md` tidak berubah. Header hunk `pages.rs` dihitung ulang.
- [ ] Belum dikompil. Cek: pil tidak berubah ukuran, bergerak halus saat roda dan saat diseret, menyentuh ujung atas dan bawah jalur, tidak tertutup strip player.

## Sesi 58ez (fast scroll menipis saat calm)
- Rekaman user (22 Des 2026): saat tidak disentuh kursor pil bukan hanya berubah warna tapi juga menipis, halus. Diukur dari video: aktif lebar 8, terang ≈0,6; diam lebar 5, ≈0,3; tepi kanan tetap (menipis dari sisi kiri).
- [x] `pages.rs::fast_scroll`: lebar `4.5 + 2.5 * lit` (tepi kanan tetap), alpha `0.32 + 0.31 * lit`, `lit` diperhalus dengan `ease_in_out` dan durasi 0,3 dtk. Header hunk dihitung ulang. `RELEASE_NOTES.md` disesuaikan.
- [ ] Belum dikompil. Cek: pil tipis dan redup saat diam, melebar dan terang saat kursor mendekati strip kanan atau halaman bergerak, transisinya halus.

## Sesi 58fa (fast scroll di Home: tersendat dan tidak mentok bawah)
- Laporan user (22 Des 2026): pertama kali menggulir ke bawah di Home agak tersendat; ujung atas sudah mentok, bawah belum.
- Penyebab dugaan: Home memuat rak baru saat mendekati ujung (infinite scroll), jadi tinggi isi terus bertambah dan ujung bawah "bergeser"; pil hanya mentok bila semua rak sudah termuat. Tinggi yang diperhalus terlalu cepat (8/dtk) dan posisi pil terlalu cepat (30/dtk) sehingga loncatan terlihat patah.
- [x] `pages.rs::fast_scroll`: pelonggaran tinggi halaman 8 → 4 per dtk, posisi pil 30 → 16 per dtk; komentar diperbarui. Tidak ada perubahan jumlah baris. `RELEASE_NOTES.md` tidak berubah.
- [ ] Belum dikompil. Cek: di Home menggulir ke bawah terasa halus; saat rak baru dimuat pil naik pelan, bukan melompat; di halaman yang selesai dimuat pil mentok bawah.

## Sesi 58fb (fast scroll: jalur sampai ke dasar jendela)
- Laporan user (22 Des 2026): pil tidak mentok ke bawah di semua halaman (bukan hanya Home). Diukur dari rekaman: pil memang sampai ujung jalur, tetapi jalur berhenti 124 px (kini 100 px) di atas dasar jendela, sehingga terlihat tidak mentok.
- [x] `pages.rs`: `fast_scroll(..., gap)`; jalur berakhir `view.bottom() - gap`. Pemanggil: `gap = app.bar_height() + 8.0` bila ada lagu (strip player tampil), selain itu 12.0. Header hunk dihitung ulang. `RELEASE_NOTES.md` tidak berubah.
- [ ] Belum dikompil. Risiko: `app.bar_height()` harus bisa dipanggil dari `pages.rs` dan bertipe `f32` (di `mod.rs` dipakai sebagai `screen.bottom() - self.bar_height()`). Cek: tanpa lagu pil sampai ±12 px dari dasar; dengan lagu pil berhenti tepat di atas strip player.

## Sesi 58fc (fitur Android dibawa ke Windows: Downloaded/Local sebagai playlist)
- Permintaan user (23 Des 2026): semua fitur yang dibuat untuk Android diterapkan ke Windows, kecuali perbaikan opsi select mode portrait; opsi select Windows tidak diubah; tanpa konfirmasi.
- [x] `pages.rs`: `downloads()`/`local()` kini memakai `device_page` (tampilan seperti `local_playlist`: sampul, tombol bulat, search, wash, menu More: Select / Sync folder / Open folder / Scan device); kotak pencarian Downloads lama dan header lama dihapus; `own_collection_cards()` (Favourite Songs, Downloaded, Local) di depan All Playlists; `special_cover`, `own_covers` (mosaik 2×2 saat ≥4 sampul berbeda), `tint_art`; `selection_bar` membaca lagu dari `downloads::list()`/`local_songs()` untuk halaman perangkat (bar dan opsi tetap seperti semula); daftar "extras" di bawah lagu playlist akun; top fade tidak lagi untuk Downloads/Local. `widgets.rs`: `paint_cover_grid`, menu kartu koleksi sendiri (Play/Shuffle/Open), "Remove from playlist" untuk extras. `actions.rs`: PlayCollection/Open untuk kunci Downloaded/Local; Add to playlist dan New playlist tanpa gerbang login. `dialogs.rs`: picker memuat playlist Seven + extras untuk lagu perangkat. `localpl.rs`: `add_tracks`, store extras (`playlist_extras.json`). `downloads.rs`: nama file `Artist - Title [id]` + `split_id`/`is_video_id`, file di folder unduhan = Downloaded (`device` dari `own_folder`, `sync_local_files` memindahkan), sort stabil, `local_songs()` memanggil `sync_local_files()` pertama kali. `tabbar.rs`: tab Library tidak menyala untuk Downloads/Local.
- Sengaja tidak dibawa: grup menu select, posisi bar portrait, Recently Searched 2 kolom, kartu profil, fast scroll default off, kode izin Android, Cargo/keystore, "Delete from device" (Windows belum punya `remove()`), pengingat scroll Settings (Windows sudah punya). `i18n.rs` tidak diubah. `RELEASE_NOTES.md` diperbarui (bagian "Search in Downloads" diganti).
- [ ] Belum dikompil (cek log CI). Cek: Downloaded/Local tampil seperti playlist; tiga kotak di All Playlists; Add to playlist lagu lokal ke playlist Seven dan akun; unduhan baru bernama `... [id]`; select di halaman Downloaded/Local memakai bar yang sama.

## Sesi 58fd (Delete from device di Windows)
- Permintaan user (23 Des 2026): tambahkan "Delete from device" ke Windows.
- [x] `downloads.rs`: `remove(video_id)` (hapus file, simpan indeks, `rebuild_local()` bila lagu perangkat). `mod.rs`: `Action::DeleteDownload(Track)`. `actions.rs`: handler (toast sukses/gagal, bersihkan seleksi). `widgets.rs::song_actions`: item "Delete from device" setelah "Show in folder". `i18n.rs`: ("Delete from device","Hapus dari perangkat"). `RELEASE_NOTES.md` diperbarui.
- [ ] Belum dikompil. Cek: menu titik tiga lagu yang sudah diunduh/lokal punya item hapus; file hilang dari folder, lagu hilang dari Downloaded/Local.

## Sesi 58fe (sinkron fitur Android terbaru ke Windows)
- Permintaan user (24 Des 2026): fitur/perbaikan Android sejak porting siang ikut ke Windows; opsi select Windows tidak diubah kecuali tombol Delete from device (hanya untuk lagu yang filenya ada di perangkat).
- [x] `downloads.rs`: cache `list_shared()` (daftar Downloaded tidak membaca folder tiap frame), `Entry.collection` (lagu bawaan album/playlist tidak masuk Downloaded; `unhide` saat diunduh satuan), antrean `job_*` (3 lagu sekaligus, progres, gagal, retry, `job_cancel`), `remove_list_files`. `localpl.rs`: `source/thumbs/album`, `ensure_source`, `of_source`, `take_deleted`, `kept_songs`. `backend.rs`: `Resp::Downloaded{id}` + `DownloadFailed`. `actions.rs`: `DownloadCollection`, `DownloadRetry`, `DeleteDownloads`, `purge_deleted_lists` (hapus playlist ikut hapus file bawaannya), `pump_downloads`. `pages.rs`: `downloads_home` (chip Downloaded = halaman kotak), `download_status` (bar progres), tab Albums memuat album yang diunduh, perbaikan search Downloaded/Local/playlist lokal (toggle sebelum kotak digambar), tombol "Delete from device" di bar select. `tabbar.rs`/`offline.rs`: chip Downloaded -> `Page::DownloadsHome`.
- Tidak dibawa: kode izin Android (`can_delete_files`, `ask_storage`), cache embedded art, menu grup select.
- [ ] Belum dikompil (cek log CI). Cek: Download album membuat kotak + progres; lagu bawaan tidak muncul di Downloaded; chip Downloaded; tombol Delete saat select lagu downloaded/local; hapus playlist hasil unduhan menghapus filenya.
- Perbaikan dari log CI (24 Des): `CAN_OPEN_FOLDER` (konstanta Android) dihapus dari menu More Downloaded; `PlayShuffled(tracks.to_vec())` di `device_page` (tracks kini `Arc<Vec<Track>>`). Log hanya menunjukkan 2 error itu; error borrow-check (kalau ada) baru muncul di build berikutnya.

## Sesi 58ff (lagu tanpa suara + spinner muter)
- Laporan user (26 Des 2026) + `seven.log`: stream visionOS menjawab 403 untuk range di atas ±768 KiB (blok 786432 dst.); refresh URL berulang tidak membantu, lagu mulai lalu senyap dan spinner terus; seek jauh memunculkan "Couldn't jump to that point".
- [x] `backend.rs`: `plays_past_first_blocks(&ResolvedStream)` mengambil 2 byte di offset 786432 (`&range=`); bila 403, hasil visionOS dianggap gagal dan `resolve()` lanjut ke rantai yang sudah ada (web player, lalu yt-dlp bila ada akun). Selain 403 (jaringan lambat) dianggap lolos.
- Batas: dugaan sebab ada di sisi YouTube; tanpa jaringan ke YouTube perbaikan ini tidak bisa diuji. Bila web player anonim juga terpotong dan akun tidak ada, lagu tetap gagal (kini dengan pesan error, bukan spinner).
- [ ] Belum dikompil (cek log CI). Cek di log: baris "the stream refuses ranges past the first blocks (403)" lalu "visionOS unavailable"; lagu tetap bersuara lewat web player/yt-dlp.

## Sesi 58fg (clock mode dan player maximize sinkron)
- Permintaan user (26 Des 2026): Up next / Lyrics di clock mode dan player maximize saling mengikuti, buka dan tutup.
- [x] `nowplaying.rs`: `clock_lyrics` kini dihitung tiap frame dari `np_tab == Lyrics` (blok "Up next menggantikan kata" dihapus); tombol Lyrics clock mengganti `np_tab` Lyrics/Art. `actions.rs`: tombol L di clock mode melakukan hal yang sama. Up next sudah memakai `np_tab` bersama.
- [ ] Belum dikompil. Cek: buka Up next/Lyrics di player lalu tekan C (clock ikut terbuka), dan sebaliknya; menutup di satu sisi menutup di sisi lain.

## Sesi 58fh (tombol Search = S)
- Permintaan user (26 Des 2026): default Search jadi S; mengetik S di kotak cari Settings malah membuka pencarian lagu.
- [x] `keys.rs`: default Search `S`, guard `NotTyping`; di `pressed()` Search yang terikat tombol polos (tanpa Ctrl/Alt) selalu diperlakukan `NotTyping` (penyebab bug: guard `Anywhere` tetap aktif saat mengetik). Tes default diperbarui. Pengguna lama yang tidak mengubah tombol ini ikut pindah dari Ctrl F ke S (yang sudah mengubah sendiri tetap).
- [ ] Belum dikompil. Cek: S di luar kotak membuka Search; S di kotak cari Settings hanya mengetik; Settings > Keyboard menampilkan S.

## Sesi 58ff-b (tambahan: visitor ID baru sebelum meninggalkan visionOS)
- Laporan user: hotspot HP dan WARP mati tetap sama; Android lancar -> dugaan visitor ID tersimpan di Windows ditandai YouTube.
- [x] `backend.rs::resolve`: bila probe 403, `visitor_data(true)` lalu coba visionOS sekali lagi; baru bila masih 403 pindah ke web player/yt-dlp.
- [ ] Belum dikompil. Log yang dicari: "trying again with a new visitor ID".

## Sesi 58ff-c (TLS rustls untuk klien YouTube)
- Log baru user: data aplikasi diganti nama (baru, sebelum dan sesudah login) tetap 403; Android lancar; hotspot dan WARP mati sama. Beda yang ditemukan: Android memakai `rustls-tls-webpki-roots`, PC `default-tls` (schannel di Windows). Preseden di repo: Genius menolak tanda tangan handshake schannel (lyrics.rs memakai `use_rustls_tls()`).
- [x] `proxy.rs::build_for`: `.use_rustls_tls()` pada klien bersama YouTube/stream (fitur `rustls-tls-native-roots` sudah aktif di Cargo.toml, jadi sertifikat sistem tetap dipakai).
- [ ] Belum dikompil dan ini masih DUGAAN. Cek: lagu bermasalah kini tanpa 403; proxy/VPN perusahaan masih jalan (akar sertifikat sistem).

- Perbaikan dari log CI (26 Des): E0382 di `backend.rs::resolve` (`opus` dipakai dua kali, tipe `stream::Format` tidak `Copy`) -> panggilan pertama memakai `opus.clone()`. Log hanya menunjukkan 1 error ini.

## Sesi 58ff-d (diagnostik 403, sementara)
- Hasil tes user: rustls dan IPv6 dimatikan tetap 403; Android, browser laptop, hotspot HP lancar/aman (kecuali aplikasi Windows).
- [x] `stream.rs::diagnose_403`: sekali per proses, pada 403 pertama untuk blok > 0 (Ranging::Query), mengirim 2 byte yang sama dengan 8 cara (rustls, HTTP/1.1, IPv4, IPv6, header Range, tanpa UA, UA browser, blok pertama sebagai kontrol) dan mencatat "403 probe [...]: HTTP nnn" di log. Hanya diagnostik; hapus setelah penyebab ketemu.
- [ ] Belum dikompil. Risiko: `local_address`, `http1_only` ada di reqwest 0.12; bila CI mengeluh, hapus baris probe yang bersangkutan.

## Sesi 26 Des: fallback HLS (penyebab lagu berhenti)
- Log user: 403 pada semua range >= 1048576 (visionOS tanpa PO token). Probe lama di 786432 lolos, jadi tidak terdeteksi.
- [x] Backport ytm-rs PR #90: src/hls.rs (baru), stream::Media, Source::VisionOsHls; probe dipindah ke 1048576.
- [x] cargo check --all-targets lolos di Linux (Rust 1.100.1). Build Windows dan pemutaran: berhasil menurut user (26 Des).
- Belum: download dan video musik masih pakai stream file. Android (android.patch) belum diubah.
- diagnose_403 masih ada, boleh dihapus setelah terbukti beres.
- HLS sudah dites user: berhasil (26 Des). Dipilih tetap HLS; PO token (cara Mochy) tidak dikerjakan dulu.
- [x] Onboarding: langkah Step::Theme (Dark/Light/System), default Appearance jadi Dark. cargo check lolos, tampilan belum dites.
- Permintaan "Visualizer default off untuk pengguna baru": sudah off dari sebelumnya (`visualizer` hanya aktif bila tersimpan "1"), tidak ada perubahan kode.

## Sesi 26 Des (lanjutan): PO token cara Mochy
- [x] src/potoken.rs: BotGuard di WebView tersembunyi (child `--potoken`, halaman youtube.com/robots.txt, att/get + GenerateIT). webmusic::audio_stream_po (WEB_REMIX anonim, pot=). backend: Source::WebPo, uncut_stream(): PO dulu, lalu HLS; po_off bila gagal (sampai app ditutup).
- [x] cargo check + cargo test (336 lolos) di Linux; script JS diuji dengan jawaban tiruan.
- [ ] BELUM diuji ke YouTube asli / Windows. Baris log: `web player with PO token: <id>` (berhasil) atau `PO token route failed (...)` / `PO token stream is cut off too` (jatuh ke HLS).
- Kalau gagal terus, hapus jalur WebPo saja; HLS tetap berdiri sendiri.

## Sesi 26 Des (lanjutan 2): buang percobaan lama 403
- [x] Dihapus: `use_rustls_tls()` di proxy.rs build_for (yang di lyrics.rs tetap), `diagnose_403` di stream.rs, retry visitor ID baru di backend.rs resolve. Bullet rustls di RELEASE_NOTES dihapus.
- HLS dites user saat rustls masih terpasang; setelah dihapus BELUM dites di Windows.

## Sesi 26 Des (lanjutan 3): dua perbaikan kecil jalur token
- [x] po_off diganti po_failed + PO_REST 5 menit (dicoba lagi setelah jeda).
- [x] potoken.rs: cache token 1 jam (maks 200), dikosongkan saat jalur PO gagal.
- [x] cargo test 337 lolos di Linux. Jalur PO ke YouTube asli belum terkonfirmasi: minta seven.log.
- Sengaja belum: token akun login, pemutar cadangan lain, SABR (tunggu bukti dari log).

## Sesi 26 Des (lanjutan 4): font bawaan SF Pro Display
- [x] ui/mod.rs: bawaan "SF Pro Display"; pengguna tersimpan "Inter" dipindah sekali (key `font_sfpro`). Pilihan font lain tidak diubah. File font sudah ada di assets (tidak menambah baru).
- cargo test 337 lolos di Linux; tampilan belum dites di Windows.

## Sesi 26 Des (lanjutan 5): opsi Theme's font dihapus
- [x] pages.rs font_picker: baris "Theme's font" dihapus; pilihan tersimpan kosong -> SF Pro Display (ui/mod.rs). Akibatnya font bawaan tiap preset tidak dipakai lagi (font yang sama masih bisa dipilih manual). Inter tetap ada.
- cargo test 337 lolos di Linux; tampilan belum dites.

## Sesi 27 Des: FPS menu titik tiga dynamic island
- Penyebab (dibaca di kode eframe 0.37): jendela tersembunyi dibatasi 100 ms per frame; menu island digambar dari jendela utama.
- [x] Hover menu digambar di thread island (`State.menu_hover`, `island_menu::Host` di Arc<Mutex>); klik tetap lewat player (jeda sampai ~0,1 dtk). Raster: segitiga polos membaca tekstur sekali.
- [x] cargo check lolos untuk x86_64-pc-windows-gnu. BELUM dites jalan di Windows; test unit tidak dijalankan ulang.

## Sesi 27 Des: tab pencarian
- [x] ui/pages.rs: enum SearchTab (All/Songs/Videos/Albums/Artists/Playlists) + chip "In Library"; tab All: 1 top result, "From your library" (playlist + lagu disukai yang cocok), 4 lagu + See all, baris artis/album/playlist/video. Chip "Online" diganti "All". Tab kembali ke All saat query baru.
- [x] cargo check x86_64-pc-windows-gnu lolos. Tampilan BELUM dites.
- Urutan tab All (permintaan user): [kartu artis jika query = artis] -> From your library -> Songs -> Albums -> Artists -> Playlists -> Music Videos. Kartu "top result" untuk lagu dihapus. `searched_artist`: nama sama persis, atau sebagian nama (>=3 huruf) dan >=2 dari 5 lagu teratas miliknya. Test `search_tests` ditulis, belum dijalankan.
- Koreksi user: cari judul lagu (atau mendekati) -> lagu itu di kartu paling atas seperti referensi (`searched_song`: 5 lagu teratas, judul sama > diawali > mengandung / judul+artis). Artis diutamakan. Lagu di kartu tidak diulang di daftar Songs. cargo check Windows lolos, belum dites.
- Kartu teratas dibuat ulang seperti referensi user (`top_card` + `best_match`): label Artist/Song/Album, artis · album · durasi, tombol play putih. Cocok = sama > diawali > mengandung > salah ketik 1-2 huruf. `searched_artist`/`searched_song`/`top_tile` diganti. cargo check Windows lolos; fungsi pencocokan diuji terpisah; tampilan belum dites.

## Sesi 27 Des: playlist di pencarian
- [x] Sebelumnya hanya "featured playlists". Ditambah Filter::CommunityPlaylists (params EgeKAQQoAEAB..., belum dites ke YouTube), digabung tanpa duplikat; kartu atas berlabel Playlist. cargo check Windows lolos.

## Sesi 27 Des: tab In Library diperluas
- [x] search_library(): lagu disukai + download (tanpa duplikat, maks 100 saat ada query), playlist lokal + akun, album tersimpan + download, artis dari lagu disukai. Query kosong: daftar download seperti dulu. cargo check Windows lolos, belum dites.
- [x] 27 Des: judul "Search" di atas kotak pencarian (search_head pakai page_title, sama seperti Settings). cargo check Windows lolos.

## Sesi 27 Des: halaman awal Search
- [x] Sebelum mencari: kiri 2 riwayat kata pencarian (`query_history`, ikon jam dalam lingkaran, tombol x), kanan random play (search_roll); ditumpuk bila sempit. Tab hasil hanya muncul setelah mencari; random play tidak tampil di halaman hasil (tombol R di sana membuka kartu roll).
- [x] Grid "Recently Searched" (yang DIBUKA dari hasil) tetap ada di bawah riwayat ketikan; beda dengan `query_history` (yang DIKETIK). Jangan dihapus (koreksi user).

## Sesi 27 Des: player/clock menutupi taskbar
- [x] ui/actions.rs cover_taskbar(): jendela maximize + taskbar tidak auto-hide + player/clock terbuka -> crate::fullscreen::set(true) tanpa mengubah tata letak; lepas saat player ditutup, mini player, atau app ditutup; tombol maximize mengembalikan (Declined sampai player ditutup). Hanya dengan title bar sendiri.
- cargo check Windows lolos; BELUM dites di Windows.
- [x] 27 Des: halaman hasil Search: judul + kotak ikut scroll, hanya chip tab yang tertahan (digambar ulang di atas hasil, `search-chips-stuck`). Halaman awal tetap diam. cargo check Windows lolos, tampilan BELUM dites.
- [x] 27 Des: top_card pencarian pakai specular_rim bila outline umum Specular 26/27; Default/No outline tidak berubah. cargo check Windows lolos.
- [x] 27 Des (koreksi user): halaman awal Search: roll + teks kembali di KIRI, riwayat ketikan di KANAN (lebar 300). cargo check Windows lolos.

## Sesi 28 Des: auto-hide taskbar (menggantikan cover_taskbar)
- [x] cover_taskbar/Cover/taskbar_showing DIHAPUS atas permintaan user.
- [x] src/taskbar.rs: SHAppBarMessage auto-hide selama jendela utama terbuka; dikembalikan saat ditutup/minimize/tray/mini player; penanda `taskbar-before` untuk pemulihan setelah crash. Setting Window > Auto-hide the taskbar (default on). Taskbar yang sudah auto-hide tidak disentuh.
- cargo check Windows lolos; BELUM dites di Windows.
- [x] 28 Des: perbaikan riwayat ketikan Search yang tidak pernah tercatat (search_synced sudah diisi page_loaded); sekarang dicatat di page_loaded dan saat saran dipilih. cargo check lolos, belum dites.

## Sesi 28 Des: auto-hide taskbar DIHAPUS total (permintaan user)
- [x] src/taskbar.rs dan setting-nya dihapus; cover_taskbar (player/clock menutupi taskbar saat maximize) dikembalikan. Jangan tambahkan auto-hide lagi.
- cargo check Windows lolos; belum dites di Windows.
- [x] 28 Des: setting island "Show over full-screen apps" (island_fullscreen, default off): State.over_fullscreen mengabaikan BUSY; topmost diulang tiap 1 dtk saat full screen. cargo check Windows lolos, BELUM dites dengan game.
- [x] 28 Des: "Open player when idle" tambah 15 detik, jadi default untuk install baru DAN sekali untuk yang update (key idle_open_15, menimpa pilihan lama termasuk Never). cargo check Windows lolos.
- [x] 28 Des: tab sidebar tidak bisa dibuka dengan sentuhan: bar() membuka lewat latest_pos (None setelah jari diangkat), sekarang pakai `tapped` (interact_pointer_pos), sama seperti perbaikan Android. cargo check Windows lolos, belum dites di layar sentuh.
- [x] 28 Des: halaman awal Search: 2 riwayat tepat di samping ujung teks roll (lebar kolom roll = lebar teks), bukan di tepi kanan. cargo check Windows lolos, belum dilihat.
- [x] 28 Des: Power saver (disable_blur) default OFF untuk install baru, dan dipaksa off sekali saat update (key blur_default_off). cargo check Windows lolos.
- [x] 28 Des: tiga perbaikan Android dibawa ke PC: kembali dari grup Settings tanpa kilasan (settings-back), progres download di halaman Downloaded, installer update dihapus setelah berhasil (update-handed). cargo check Windows lolos, BELUM dites.

## Sesi 29 Des: riwayat pencarian pindah ke daftar saran (seperti YouTube)
- [x] PC saja: shell.rs suggestion_rows() = query_history yang diawali ketikan + saran YouTube; kotak kosong = riwayat saja (riwayat akun dipakai bila lokal kosong). Hapus baris lokal langsung. Simpan 5. Kolom riwayat di halaman awal Search dihapus; roll kembali sendiri. Android dibiarkan seperti semula.
- cargo check Windows lolos, BELUM dites.
- [x] 29 Des: garis putih seperti rambut di tombol specular (laptop TUF): specular_rim PC belum membuang titik ganda (perbaikan Android sesi A30); dedup ditambahkan. cargo check Windows lolos, belum dilihat di TUF.
- [x] 29 Des: riwayat pencarian lokal jadi setting (Window > Search history, search_history, default off termasuk yang update). Off = tidak ditampilkan dan tidak dicatat; riwayat akun YouTube di kotak kosong tetap seperti bawaan. cargo check Windows lolos.
- [x] 29 Des (lanjutan): garis masih ada di tombol album/playlist. Penyebab: PC belum punya disc_of/round_fill (klaim "sudah ada separuh" sebelumnya keliru). Sekarang glass_plate, glass_shape, pill_mark sama seperti Android. cargo check Windows lolos, belum dilihat di TUF.
- [x] 29 Des: setting Power saver diganti nama jadi "Animated player background" (sakelar dibalik: on = animasi hidup, default on; data tetap `disable_blur`). cargo check Windows lolos.

## Sesi 29 Des: installer seven-music-setup.exe
- [x] build.yml: Inno Setup (per-user, Start menu otomatis, opsi "Add to desktop"), artifact setup.exe tanpa zip; rilis = setup.exe + Seven-windows.zip (zip HANYA agar pengguna lama bisa update). Seven.exe lepas tidak dirilis lagi.
- [x] update.rs: copy ter-install (unins000.exe) update lewat setup.exe; copy dari zip tetap tukar exe.
- cargo check Windows lolos; workflow, installer, dan update BELUM dijalankan.
- [x] 29 Des (koreksi user): update TETAP cara lama selamanya (tukar exe dari Seven-windows.zip, juga untuk copy ter-install). Perubahan update.rs untuk setup dibatalkan. Zip WAJIB selalu ikut di rilis; setup.exe hanya untuk unduhan baru.
- [x] 30 Des: menu dengan Specular 26/27 berkedip kotak garis kosong saat dibuka; disalin perbaikan Android A62 (show_rim: rim dan bloom mulai frame kedua). cargo check Windows lolos, belum dilihat.

## Sesi 31 Des: versi Linux, satu repo dan satu rilis dengan Windows
- [x] build.yml: job `build-linux` (ubuntu-22.04) membuat seven-music-linux-amd64.deb; artifact tiap push, ikut rilis saat tag v*. seven.patch tidak berubah (lolos cargo check Linux).
- [ ] BELUM dijalankan: Actions Linux, pemasangan, pemutaran (tes di WSL lalu Ubuntu asli).
- [x] Update dalam aplikasi Linux (copy dari .deb, penanda install.txt): unduh .deb dari rilis, keluar, pkexec apt-get install, buka lagi; bila gagal membuka halaman rilis. seven.patch dan build.yml diperbarui. cargo check Linux lolos; script .deb diuji dengan program tiruan. BELUM dites nyata; Windows tidak dicek ulang (perubahan khusus Linux).

## Sesi 31 Des: bahasa Spanyol
- [x] src/i18n_es.rs (es-ES, 371 entri, istilah umum aplikasi musik), CHOICES jadi 3, deteksi bahasa sistem Spanyol, tile + bendera di onboarding. Syarat & Ketentuan onboarding dan teks tanpa entri tetap Inggris.
- cargo check Linux lolos; tampilan BELUM dilihat (teks Spanyol lebih panjang, cek yang terpotong).
