<p align="center"><img src="images/icon.png" width="160" alt="Treble icon"></p>

<h1 align="center">Treble</h1>

<p align="center">A music player for <b>Mac and Windows</b> that plays <b>one folder at a time</b>.<br>
Pick a folder, and Treble plays the songs in it, top to bottom, while you work in other apps.</p>

<p align="center"><a href="https://github.com/aditcher/Treble/releases/latest"><b>⬇ Download Treble for Mac</b></a><br>one download for Apple Silicon (M1–M4) <b>and</b> Intel Macs<br><a href="https://github.com/aditcher/Treble/releases/download/v1.1.0/Treble-1.1.0-Microsoft-Windows-11.zip"><b>⬇ Download Treble for Windows 11</b></a> <sub>(new)</sub><br><a href="INSTALL.md"><b>📖 Step-by-step install directions</b></a></p>

![Treble playing a folder](images/screenshot.png)

## What it does
- **Plays the folder you pick.** No library, no import, no sync. On the Mac, two buttons beside the song list choose what you see: **This folder** (the default: only the songs right in the folder) or **All folders** (also every song in the folders inside it).
- **Plays nearly every audio format.** MP3, AAC, ALAC, FLAC, WAV and AIFF play directly. OGG, Opus, WMA, APE, DSD, AC3 and
  more play too if [ffmpeg](https://formulae.brew.sh/formula/ffmpeg) is installed (`brew install ffmpeg`).
- **Leaves your music alone.** Treble only reads your files; it never changes, moves or deletes them.
- **Stays out of Apple Music.** It never touches Apple Music's library, never takes over the media keys, and never starts
  playing on its own.
- **Looks good.** Album cover, colors taken from the cover, and four visuals: Bars, Wave, Sparkles and Rays (⌘1–⌘4).
  Show mode (⌘L) fills the window with the visuals.
- **Bass and Treble.** Click **Tone** for two sliders, middle = flat. Boost the deep notes or the high notes, or turn
  them down; **Flat** puts both back. Treble remembers your setting.

  <img src="images/tone.png" width="300" alt="Tone pop-up with Bass and Treble sliders">

- **See-through.** Fade the window so your desktop shows through, while text and buttons stay solid (⌘] / ⌘[ / ⌘0).
- **Keeps playing when you close the window.** Click the Dock icon to bring it back. Space plays and pauses;
  ⌘→ / ⌘← skip.

## Install on Windows 11 (short version)
1. Download **[`Treble-1.1.0-Microsoft-Windows-11.zip`](https://github.com/aditcher/Treble/releases/download/v1.1.0/Treble-1.1.0-Microsoft-Windows-11.zip)**, right-click it → **Extract all**.
2. Open the folder and double-click **Treble.exe**. If Windows says "Windows protected your PC", click **More info** → **Run anyway** (it appears because Treble isn't signed with a paid certificate; it doesn't mean anything is wrong).
3. Click **Browse…** to pick a folder of songs (or **Songs…** to pick a few). Closing the window keeps the music playing; use the Treble icon near the clock to bring it back or quit.

The Windows version is new (first release); keys use Ctrl instead of ⌘. Details: [INSTALL.md](INSTALL.md#part-b--microsoft-windows).

## Install on a Mac (short version)
1. From the [latest release](https://github.com/aditcher/Treble/releases/latest), download
   **`Treble-<version>-Mac-AppleSilicon-and-Intel.dmg`**. It's the same file for Apple Silicon and Intel Macs.
2. Open it and drag **Treble** onto **Applications**.
3. First launch only: double-click Treble → **Done**, then **System Settings → Privacy & Security → Open Anyway**
   (macOS 14: right-click → **Open**).

**Every step explained, with what you'll see on screen: [INSTALL.md](INSTALL.md).**

**Is it safe?** Yes. The first-launch warning appears for every app that isn't in Apple's paid notarization program; it
doesn't mean anything harmful was found. Treble **never changes your music** and **never connects to the internet**:
no accounts, no ads, no tracking. [More about safety](INSTALL.md#is-treble-safe).
Needs macOS 14 Sonoma or later.

## Copyright
Copyright © 2026 Aaron Ditcher. All rights reserved. You're welcome to download and use the app. The source code is not
public, and the app, its icon and artwork may not be copied, changed or redistributed without permission. See
[LICENSE](LICENSE).
