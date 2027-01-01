## SORRY, ANOTHER UPDATE

Sorry that Seven updates so often. The app still has plenty of rough edges, so we're still fixing bugs and making it better. Thank you for your patience, and please keep telling us what's wrong or what you'd like to see.

## Spanish

- Seven now speaks Spanish: choose Español in Settings, or on the first launch. Ya puedes usar Seven en español.

## Menus open cleanly with Specular outlines

- With Specular 26 or 27, an empty outlined box no longer flashes as a menu opens.

## Seven Music has a setup file

- Download seven-music-setup.exe, run it, and Seven is in your Start menu, with a desktop shortcut if you like. Updates arrive inside the app as before.

## Animated player background

- The Power saver switch is now Settings > Appearance > Animated player background. It is on by default, and this update turns it on once. Turn it off if it feels heavy on your device.

## Search history is your choice

- A new switch in Settings > Window keeps your last five searches and shows them when you click the search box. It is off by default. The result tabs on a search appear once there is something to filter.

## No more hair-thin lines on glass buttons

- With Specular 26 or 27, some PCs showed a thin white line across round buttons. Neither the rim nor the button's fill doubles its points any more.

## Downloads show their progress

- Songs being downloaded appear on the Downloaded page with a bar and a percentage.
- Going back from a Settings group no longer flashes the top of the list.
- The downloaded update file is removed once the update is in.

## Sidebar tabs work by touch

- On a touchscreen, tapping Home, Search, Library or Settings in the sidebar now opens it.

## Player opens after 15 seconds of rest

- Settings has a new 15 seconds choice for opening the player when idle, and it is the default. This update sets it once, also if you had picked another time or Never; change it back and your choice stays.

## Dynamic island over games

- New switch in Settings > Dynamic island: Show over full-screen apps. Off by default.

## Full screen player with the taskbar showing

- In a maximized window, the player and Clock mode cover the taskbar too, also when it isn't auto-hidden. Closing the player brings the maximized window back.

## The top search card follows your outline

- With Specular 26 or 27 the big result card wears the same rim; Default and No outline look as before.

## Only the tabs stay while you scroll results

- On a results page the Search title and box scroll away; the result tabs stay at the top.

## Search has its title again

- "Search" now stands above the search box, as "Settings" does.

## In Library searches your whole library

- The In Library tab now finds liked and downloaded songs, your playlists, saved albums and the artists you like, not only downloads.

## Playlists in search

- Search now also finds playlists made by listeners, not only YouTube Music's own, and the top card can be a playlist.

## Search tabs

- Search has All, Songs, Videos, Albums, Artists, Playlists and In Library tabs.
- All shows your own matching playlists and liked songs, then songs with See all, albums, artists, playlists and videos. Whatever the query names (an artist, a song or an album, small typos included) gets a big card at the top with its kind and a play button.

## Smoother menu on the dynamic island

- The three-dot menu on the dynamic island was repainted by Seven's hidden window, which runs at 10 fps at most. Hovering it is now painted by the island itself, and its flat areas are drawn faster.

## SF Pro Display is the default font

- New installs start in SF Pro Display. If you were on Inter, the update moves you to SF Pro Display once; you can pick Inter again in Settings > Appearance and it stays.
- The "Theme's font" choice is gone from Settings > Appearance > Font; anyone who had it now gets SF Pro Display.
- Other font choices are not touched.

## Opus again where songs were being cut off (experimental)

- Where YouTube stops a song after its first 1 MiB, Seven now first tries the web player with a PO token, made in a hidden WebView. That gives Opus, and lets downloads complete.
- If that doesn't work, it falls back to the AAC 128 HLS stream as before.
- After a failure the PO token route rests for 5 minutes and is then tried again, and tokens are reused for up to an hour.

## Pick your theme on first launch

- The welcome flow now asks Dark, Light or System, the same setting as Settings > Appearance > Mode. Dark is the default.

## Songs no longer stop around 45 seconds

- Where YouTube refuses the rest of a song after its first 1 MiB (HTTP 403), Seven now plays it from the HLS segments of the same player. Seeking past that point works too.
- On those networks songs play as AAC 128 instead of Opus.

## Search key

- Search is on S by default (it was Ctrl F). It waits while a text box is taking letters, so typing an S in the Settings search or any other box no longer jumps to song search. A Search key you set yourself to a plain letter behaves the same; Ctrl F, if you pick it, still works from inside a box.

## Clock mode and the full player agree

- Up next and Lyrics are one setting for Clock mode and the maximized player: open Up next or the lyrics in one and the other has them open too, and closing them closes both.

## Songs that start and go silent

- When YouTube cuts a song's stream off after its first seconds (the song starts, goes silent and the spinner turns), Seven now notices before playing and tries the next way of playing the song instead of getting stuck.

## Download a whole album or playlist

- Download album / Download playlist in the menu of an album or playlist saves every song and keeps the release as a list of its own: a tile with its cover in All Playlists, in the Downloaded page, and (for albums) in Albums too. Download again to add songs it got since; songs already saved are skipped.
- The songs of a release stay in that list and out of the Downloaded list, which keeps the songs saved one by one. Download a song of it by itself and it joins Downloaded.
- Progress shows under the title: "Downloading 7 of 20" with a bar, then a green "Downloaded 20 songs", or what failed ("18 of 20 downloaded - 2 failed") with the titles, the reason on hover, Retry and a close button. The tile in All Playlists says the same. Three songs download at a time.
- Deleting such a list also deletes the songs it brought, unless another list or Downloaded still has them. Downloads still running for it stop.
- The Downloaded chip opens a page of tiles: Downloaded (the songs saved one by one) and the albums and playlists saved whole.

## Delete from device

- Delete from device is in the menu of a downloaded or local song, and in the bar when songs are picked: it deletes the files of the picked songs that are on this device and leaves the rest alone.

## Downloaded and Local are playlists now

- Downloaded and Local open as playlist pages: the same cover, round Shuffle, Play, Search and More buttons, and the same cover wash behind. Search in the list works as in any playlist. The old Downloads search box and header are gone.
- Favourite Songs, Downloaded and Local lead All Playlists as tiles. Each has a Play button and a menu (Play, Shuffle, Open). With four different covers among their songs they wear a 2 by 2 sleeve like a playlist; until then Downloaded is a blue square and Local a green one.
- More has Select (pick songs on the page, with the same bar as everywhere), Sync folder and Open folder for Downloaded, and Scan device for Local.

## Songs of this device in any playlist

- Add to playlist works for downloaded and local songs. Playlists kept in Seven take them as they are. Account playlists keep them in this app only, below the playlist's own songs, with Remove from playlist in their menu. Add to playlist and New playlist also work without signing in (the playlist is kept in Seven).
- Songs in the downloads folder always count as Downloaded, even after a reinstall or when copied there by hand; Local no longer lists them.
- Downloaded files carry the song's id in their name ("Artist - Title [id]"), so after a reinstall they still know which songs they are and can go into account playlists. Older files without it stay plain files.

## Fast scroll

- New option in Settings, Appearance: Fast scroll, on by default. Turn it off to hide the thumb.
- Every page that scrolls has a slim scroll thumb on the right edge. At rest it thins and dims; while the page moves or the pointer is on it, it fills out and brightens, smoothly. It can be dragged (or the strip clicked) to run through a long page at once.

## Settings search

- Fixed: the "Wanna listen together with someone?" card and its Listen Together button no longer show up while you search in Settings. They appear only on the Account page.

## Window buttons in the player

- In the full player and in Clock mode, minimize, restore and close now sit where they do on the other pages, with the same marks and the same round wash under the pointer, but with no pill and no outline behind them. They still fade away with the other controls when the pointer rests.

## Clock mode fades in

- Switching between the full player and Clock mode (C, the clock button, the cross or Esc) now cross-fades in about a third of a second instead of cutting. Opening Clock mode from another page still slides the screen up and down as before.
- The lyrics are in place as soon as Clock mode opens, instead of arriving a moment after the clock.
- Fixed: leaving Clock mode back to the full player flashed for an instant.
- With the full player open, C fades to Clock mode, and in Clock mode F or C fades back to the player. If you opened Clock mode first, F fades to the player, and F, Esc or C there fade back to the clock. Whichever you opened first closes with its own key: C closes Clock mode, F closes the player.

## Gacha music in the island menu

- The dynamic island's three-dot menu has a new row under "Output": **Gacha music**, marked with a die. It draws a random song, the same draw as the dice button and R. The dice button on the card stays as it was. In Indonesian it reads "Gacha musik".

## Song menu in Clock mode

- Clock mode has three dots now, just right of the lyrics button. They open the same menu as the three dots in the full player: like, add to playlist, sleep timer, share and the rest.
- The dots are bare (no disc) and fade away with the other controls when the pointer rests. They stay while their menu is open.

## Clock mode closes cleanly

- Fixed: closing Clock mode (the cross, Esc or C) after opening it from another page, like Home, flashed the full player sliding away for a moment. The screen now stays on the black clock until it has gone.

## Random plays on the dynamic island

- The open dynamic island has a dice button now, and R does the same while the pointer is on it. The card clears and shows only the reel: the sleeves glide past and slow to a stop on one, a ring opens out of it, and its song starts. Then the island goes back to the usual view, showing the new song.

## Up next in Clock mode

- Clock mode can show Up next now, the same list the player has. Press Q, or use the new list button to the left of Previous. The list takes the place of the lyrics, and the lyrics button, or L, brings them back. The button fades away with the other controls when the pointer rests, and the "Up next" line at the bottom right gives way to the list while it is open.

## New install defaults

- A new install starts with Outline set to "Specular 26", the dynamic island keeping its own "Default" outline, and Edge fades on. Settings you already chose are not touched.

## R rolls a random song

- New shortcut: R (it can be changed in Settings, Keyboard shortcuts, under "Random play"). On Home with the carousel in view it jumps to the random plays slide and rolls; on Search it rolls there. On any other page, or with Home scrolled down, a card opens with the same draw: the sleeves float past, it ticks and chimes, and the song it lands on plays. Press R again or the button to roll again, and Esc or a click outside closes the card, which also leaves by itself a few seconds after the song starts.

## Sidebar icons

- The Settings icon in the sidebar was bigger than the others. It is the same size as the rest now.

## Sliders like the switches

- The sliders in Settings (crossfade length, top fade thickness) now ride on the same pill as the switches: solid white with a soft shadow at rest, and while you hold it, it swells and clears to glass with a white rim, exactly like a switch being pressed. The track is thicker, with round ends.
- The equalizer's vertical sliders and the player's progress and volume sliders keep their round knobs for now.

## Clicks reach what is around the player bar

- The area around the player bar (the strip across the bottom of the window, beside, above and below the pill) no longer swallows the pointer. Cards and rows there show the hand cursor again and can be clicked right up to the pill itself.

## Back inside Settings

- Going back (touchpad swipe, mouse back button, the Back button or its keys) from inside a Settings group, or from a Listen together room, now returns to Settings instead of jumping on to the page before it. Going back once more leaves Settings.
- Settings starts again from its top when you leave a group that way.

## Pages run up to the top edge

- The empty strip above every page is gone. When you scroll, rows now carry on up to the top edge of the window instead of being cut off along a line under the Back and Forward buttons.
- Nothing moves at rest: each page still starts where it did. The Back and Forward buttons, the name that stays on Home and the profile button keep their places.

## Edge fades are an option

- New option in Settings, Appearance: "Edge fades", on by default. Off, pages carry on to the edges when they scroll. On, the soft fades are there: at the bottom of every page, at the top of Library, Downloads, Local and Transfer, and under the search box and under Settings' title.
- Home's fade at the top, under the name that stays there once you scroll, is always there, on or off. It is thickest at the very top edge and thins out gradually all the way down, with no solid band and no visible line where it starts or ends. A slider in Settings, Appearance, "Top fade thickness" sets how thick it lays, from thin (the rows show through) to thick; zero removes it.
- The name that stays on Home has a soft glow too.
- The profile button sits a little lower, so it no longer crowds the window buttons at the top right.

## Rolling sounds

- The random plays reel now ticks as the sleeves go by: quick at first, then slower and slower until it stops on a song.
- A small two-note chime sounds when the song is drawn.
- Both follow the volume slider and are left out while a lossless stream is going straight to the DAC (bit-perfect).

## Search hint, no mic

- The microphone icon in the search box is gone, since voice search never worked.
- A short hint now sits under the search box: "Still stuck on what to listen to? Try random play! You can roll it here too, just like in the carousel." It is in English and Indonesian.
- Under the hint there is a roll button with a die that tumbles while it rolls. The album sleeves float down past a pointer with no card behind them, it ticks and chimes like the carousel, and the drawn song plays. The song going by shows next to the button.

## Cleaner playlists and albums

- Removed the title pill that stayed at the top while scrolling a playlist or album.

## Dice on "roll!!"

- The star on the "roll!!" button is now a die. It stands slightly tilted, and tumbles while the reel is spinning.

## Listen together from Account

- Settings > Account now ends with "Wanna listen together with someone?", "Play the same music at the same moment." and a Listen Together button that opens the party page.

## Random plays

- A new slide on Home's carousel: press **roll!!** and a reel of covers spins, slows down and stops on a song, which then starts playing with a ring around its cover.
- The background takes the colours of the cover in the middle as the reel turns. Tap that cover to play or pause it.

## New window buttons

- Minimize, restore and close now sit together in a small glass pill at the top right, and stay on screen instead of fading until the pointer comes near.
- The maximized player and Clock mode have the same buttons in the same place, without the pill or its outline; they fade away with the other controls when the pointer rests.

## Smoother tab pill

- Fixed: the pill on the side rail could jump back toward the old tab before moving to the new one.

## Titles at the top

- Albums and playlists: the fade while scrolling is gone, and the name stays at the top in a glass pill, like a Settings group. Tap it to go back.
- Home: the thicker fade is back, reaching the top and left edges of the window.

## Titles at the top, clearer windows

- The fade at the top while scrolling is thinner and smoother.
- Glass windows are much less see-through, so their text is easy to read.
- Settings: Appearance is now second and Backup & restore third.

## About Seven

- Fixed the Instagram link to @mhdhasanr.

## "Updated to" card outline

- Fixed: the "Updated to" card in the corner now follows Settings > Appearance > Outline, like the buttons in it.

## Windows in the same glass as the buttons

- With Specular 26 or 27, dialogs and cards take the grey of the "Jump back in" cards, see-through like glass, without the light along their top edge.
- The page behind every window is now dimmed by the same, lighter amount.

## Shortcuts card

- Fixed: the keyboard shortcuts card could be cut off partway down instead of using the height of the window.

## Bigger shortcuts card

- The keyboard shortcuts card (? or /) is bigger and shows everything without scrolling. In a short window it spreads into three columns. The list in setup does the same.

## Backup and restore

- New in Settings > Backup & restore: save your settings, app playlists and profile photo to one file, and restore it later. Sign-ins and downloaded songs are not included.
- Setup now asks "I'm new to Seven" or "I've used Seven before". New listeners see the keyboard shortcuts; returning ones can restore a backup, or choose Later.

## Visualizer off on a new install

- A fresh install now starts with the Visualizer (the thin bars beside the player) off. Turn it on in Settings > Player appearance. Anyone who has already run Seven keeps what they chose.

## No light under the pointer

- Removed: the soft light that followed the pointer on liquid glass (dialogs, the setup card, buttons, cards, the rail, Settings tiles). The glass keeps its lit edge, the light along its top, and its springy press.

## Discord in one group

- The Discord card's settings (Lead with the song, Show audio quality, Customize the card, and the Activity and Name that open with it) now sit in the Discord group, under its switch. The separate Discord card group is gone. They still show only while Discord is on.

## Blobs on pages removed

- Removed: Settings > Appearance > Blobs on pages. Browse pages sit on plain black, with the gradient of each playlist's or album's own cover on top.

## Playlist and album background stays put

- Fixed: on a playlist or album, scrolling down a long way could turn the coloured background black all at once when the scrolling paused. The gradient now stays in place behind the list while you scroll.

## No flicker when maximized

- The screen no longer flashes when the window is maximized and you press the Windows key, open the Start menu, use Alt+Tab or change the volume with the keyboard (F7/F8). It is always on now, so there is nothing to switch.
- Removed: Settings > Window > Fix flicker.

## Settings in groups

- Settings now opens on your card (songs played, minutes, liked songs, top artist), with one glass tile for each group underneath, one to a line, Account first: Appearance, Discord, Discord card, Last.fm and all the others.
- Tap a tile to open that group on its own page. A liquid glass pill at the top left carries the group's name; tap it to go back to Settings.
- The search box stays at the top of every page and still looks through all the groups at once. Clear it and you are back where you were.
- The logo's tap opens About Seven, and the link under Appearance > Outline opens Dynamic island, each on its own page.
- Account is a group now: Name on Home, Profile photo, and signing in or out all live in it. The profile picture at the top right always opens it, even from inside another group.
- Fixed: restoring the window down from maximized could leave it the size of the mini player when it had come back from the mini player maximized. It now returns to the size and place it had before.
- Storage and Diagnostics now have their own marks beside their names.
- Listen together opens straight from its tile, and its back pill now says Settings.
- Fixed: Listen together could open empty when it was opened from a search.

## Smooth light on glass

- The light under the pointer on liquid glass (dialogs, buttons, cards, the rail) is now one soft glow that fades out smoothly, instead of stacked circles with a visible edge. On dialogs and big cards it follows the pointer up and down too, and is kept small so it does not wash over the window. It also fades in as the pointer enters a button or card instead of popping on.

## Liquid glass windows

- With Specular 26 or Specular 27, dialogs and the setup card are liquid glass: a see-through dark fill with the dimmed page showing behind it, a soft light along the top edge, a light under the pointer and the lit edge (no grey line). This covers Add to playlist, New and Edit playlist, Delete, About, Collaborate, Share lyrics, release notes, version history, keyboard shortcuts and the setup card. Default and No outline look as before.

## Right click on the player bar

- Right-click the song on the bottom player bar (its cover, title, artist, transport buttons, Up next, Lyrics, or any bare part of the bar) to open the same song menu as everywhere else: like, add to playlist, download, play next, add to queue, view queue, start radio, share and pin.
- The three dots (More) on the bar open the same full menu instead of only "Add to favourites".
- It acts on the song you are hearing. With nothing playing, the bar has no menu.

## Liquid glass "Jump back in"

- With Specular 26 or Specular 27, the "Jump back in" cards on Home are liquid glass too: the chosen lit edge, a light under the pointer, and a small springy dip that leans toward a held pointer. Default and No outline look as before.

## Outline for new installs

- A fresh install now starts on Specular 26 for the general outline, and the dynamic island starts on Default. Anyone who already chose an outline keeps it.
- The setup's outline step now has three parts: the general outline, the dynamic island outline (each with a preview), and a "Follow the general outline" switch under them. While it is on, the island samples are greyed and show the general choice.
- Choosing the general outline in setup no longer changes the island's. Everything stays changeable in Settings (Appearance > Outline and Settings > Dynamic island).

## Liquid glass controls

- Switches: the knob swells into a clear lens while held.
- Buttons and chips have a glass edge and swell when pressed.
- Menus: one highlight glides between rows.
- Player buttons get a glass disc, and slider knobs become a lens while held.
- Liquid motion: springy press, switches and menu highlight that stretch, menus and dialogs that pop open, a light under the pointer, held buttons that lean after it.
- The sidebar pill has the same glass: outline, springy swell, a lens while held and a light under the pointer.
- Onboarding pops open and its buttons are glass; dialogs wear the Specular outline.
- The artist page buttons and the carousel Play/Pause are liquid glass too.
- Full player: Best Part, star, three dots, output, sleep timer and the audio quality label are liquid glass with Specular 26 and 27; Default and No outline look as before.
- Glass edges follow Settings > Appearance > Outline.

## Language

- New in Settings > Appearance: Language (English or Indonesia), also on the first setup screen. It starts from your computer's language.
- Indonesian covers navigation, menus, buttons and setting names; pop-up notices and the Terms are still English.

## Thinner Clock mode seek bar

- The seek bar in Clock mode is thin until the pointer is on it.

## When the dynamic island appears

- It no longer flashes at startup, and only appears after a song has actually played.
- Paused from the island, it stays for 30 seconds. Paused from the app (or media keys), it hides until the music plays again.

## Open the island by click

- New "Open on hover" setting under Dynamic island (on by default). Off: the island opens when clicked, and a click on the open card brings Seven up.

## Dynamic island outline

- The island now has its own Outline setting (Default, Specular 26, Specular 27, No outline), plus "Follow the general outline" (off by default). Appearance > Outline has a shortcut to it.

## Output in the island menu

- "Output" under "Hide dynamic island" lists the same devices as the output button in the full player.

## Weekly recap

- A "Weekly recap" button on the card at the top of Settings, and a card on Home once a new week begins: time listened, plays, artists, top songs, top artist and a bar for each day, with Save image.
- The recap counts listening from this version on.

## Settings card outline

- The card at the top of Settings and its four boxes now follow Specular 26 and Specular 27.

## Compact onboarding

- Setup is now a small centered card that fits each step, with the Seven logo, step dots and full-width buttons. It grows only while importing from Spotify.

## Dynamic island

- The island's right-click and three-dot menu is now the same song menu as in the app, with "Hide dynamic island" at the top.
- Fixed letters going missing in the island's titles, lyrics and menu.

## Glass clock

- With Specular 26 or Specular 27, the digits in Clock mode are see-through glass with the same lit edge. Default and No outline keep the solid white digits.

## Thinner specular outlines

- Specular 26 and Specular 27 on the rail, player, notifications and menus are now as thin as on the dynamic island.

## Outline style at first launch

- New installs now see a "Choose your outline style" step during setup, with a sample of each style. The choice applies at once and can be changed later in Settings > Appearance.

## Dynamic island menu

- "Hide dynamic island" is now at the top of the right-click and three-dot menu.

## One outline setting for every glass surface

- Settings > Appearance > Outline now covers the tab rail, the player bar, notifications, menus and the dynamic island.
- Choose Default (every surface keeps its own thin line, as before), Specular 26, Specular 27 or No outline.
- New installs start on Default.
- The separate "Dynamic island outline" switch is gone; use No outline to turn the edge off.

## Dynamic island

- The island now also appears when you Alt-Tab to another app, not only when Seven is minimized or in the tray. This includes the mini player.

## Settings

- Dynamic island has its own group in Settings, with the on/off switch beside its name and its options below. Outline stays in Appearance.
- New: choose whether the island shows lyrics.

## Performance

- The dynamic island no longer slows down after a few minutes of playing.

## Dynamic island

- Click the speaker in the open island to mute; click again to return to the volume you had.

## Look

- The Specular outlines on the rail, player, notifications and menus are now smooth, like the island's.

## Dynamic island

- Right-click the island (or use the new three dots under the next button) to open the same menu as a song in the app: like, add to playlist, download, play next, add to queue, view queue, start radio and share.
- New: "Hide dynamic island" in that menu. The island leaves with a short notice and comes back the next time you minimize Seven again.
- Smoother animation: the island no longer waits on Windows' full-screen check or on the glyph atlas when a new lyric line arrives, and it redraws only the small area it covers.
- Frames that take too long are now written to the log (Settings > Diagnostics > Save a log) so a stutter can be traced.

