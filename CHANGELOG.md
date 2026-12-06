# Changelog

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
