# Changelog

## 1.1.4 (2026-12-06) — Mac only
- **A tidier top of the window.** The folder row moved up next to the Treble logo and name: "Music Folder", the folder path and **Browse…** now sit on one line right beside the window buttons. That gives about 60 pixels back to the cover, the visuals and the song list.

## Windows 1.1.1 (2026-12-06) — Windows only
- **This folder / All folders** buttons beside "Songs", like the Mac. Your choice is remembered, and the music and animations keep going when you switch.
- **Rays** has its own half-sun of rays under the title that surge on loud hits, and the cover disc sends out shockwave rings.
- **Sparkles** is a music display of glowing rainbow star dots with fireworks on the beats.
- The Treble logo and name sit in the upper left. The Wave is unchanged.
- Download: `Treble-1.1.1-Microsoft-Windows-11.zip` on the 1.1.3 release.

## 1.1.3 (2026-12-06) — Mac only
- **Wave is back to its original calm look.** The livelier Wave from 1.1.2 was too wild, so the Wave button shows the original layered waves again.
- Rays and Sparkles stay as in 1.1.2.
- Windows has its own version, 1.1.1 (see above).

## 1.1.2 (2026-12-06) — Mac only
- **Rays looks different from Bars now.** Rays draws its own half-sun of rays under the title. It has feelings: quiet music gives a short calm fan, loud music long thick rays, and every loud hit makes the rays surge, sends a shockwave ring out from the sun and flings sparks. The spinning disc above does the same.
- **Sparkles is now a music display.** Columns of glowing, rainbow-colored star dots rise and fall with the song, the highest peaks wear a 4-point star, embers float up from the tops, and fireworks burst over them on the beats. Quiet music leaves a calm twinkling sky.
- Wave was made livelier in this version; 1.1.3 put it back to the original look.
- The app's logo and name ("Treble") sit in the upper left, next to the window buttons.
- Windows stays at 1.1.0 (no change).

## 1.1.1 (2026-12-06) — Mac only
- **This folder / All folders.** Two buttons beside "Songs" choose what the list shows: only the songs right in the folder you picked (the default), or every song in that folder and all the folders inside it. Your choice is remembered. The little bars and the animations keep going when you switch.
- Windows stays at 1.1.0 (no change).

## 1.1.0 (2026-12-05)
- **New (2026-12-06): Treble for Windows 11** (`Treble-1.1.0-Microsoft-Windows-11.zip`), same look and features; first release, keys use Ctrl instead of ⌘, closing the window hides it near the clock.
- **Bass and Treble.** A new **Tone** button in the bottom bar opens two sliders, -12 to +12 dB, with the middle as flat
  (Bass shapes the deep notes below about 160 Hz, Treble the high notes above about 5 kHz). **Flat** resets both;
  double-click a slider to reset just that one. The Tone button lights up when the tone isn't flat, and your setting is
  remembered. Keys: ⌥⌘↑/↓ bass, ⌃⌘↑/↓ treble, ⌥⌘0 flat (Playback menu).
- Boosting turns the overall level down a little first, so loud songs don't distort.
- Playback now runs through Apple's audio engine; it picks up again by itself when you switch speakers or plug in
  headphones.

## 1.0.0 (2026-12-05)
First public release.

- Plays the folder you pick, and only that folder (folders inside it are left out); or a few picked songs.
- Plays nearly every audio format: Apple's own formats directly, the rest (OGG, Opus, WMA, APE, DSD, AC3…) through
  ffmpeg if it is installed. Tested with 24 formats.
- Read-only: never changes, moves or deletes music files. Stays out of Apple Music's own folder.
- Album cover, colors taken from the cover, four visuals (Bars, Wave, Sparkles, Rays) and a Show mode.
- See-through slider: fade the window so the desktop shows through, while text and buttons stay solid.
- Drag any empty spot to move the window.
- Universal app (Intel + Apple Silicon), macOS 14 or later. Ad-hoc signed, not notarized.
