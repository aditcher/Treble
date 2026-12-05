<p align="center"><img src="images/icon.png" width="160" alt="Treble icon"></p>

<h1 align="center">Treble</h1>

<p align="center">A Mac music player that plays <b>one folder at a time</b>.<br>
Pick a folder, and Treble plays the songs in it, top to bottom, while you work in other apps.</p>

<p align="center"><a href="https://github.com/aditcher/Treble/releases/latest"><b>⬇ Download Treble for Mac</b></a><br>one download for Apple Silicon (M1–M4) <b>and</b> Intel Macs<br><sub>Microsoft Windows 11 version: coming</sub></p>

![Treble playing a folder](images/screenshot.png)

## What it does
- **Plays the folder you pick, and only that folder.** No library, no import, no sync. Folders inside it are left out.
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

## Install on a Mac
1. From the [latest release](https://github.com/aditcher/Treble/releases/latest), download **`Treble-<version>-Mac-AppleSilicon-and-Intel.dmg`** (the same file for Apple Silicon and Intel Macs).
2. Open it and drag **Treble** to **Applications**.
3. Double-click Treble. The first time, macOS says it can't check the app for malicious software (Treble isn't
   notarized by Apple), and offers only **Done** or **Move to Trash**. Click **Done**.
4. Open **System Settings → Privacy & Security**, scroll down to the line about Treble, click **Open Anyway**, confirm
   with your password or Touch ID, then click **Open**. You only do this once.
   (On macOS 14 Sonoma you can instead right-click Treble, choose **Open**, then **Open** again.)

Needs macOS 14 Sonoma or later. Runs on Macs with Apple Silicon (M1, M2, M3, M4…) and on Intel Macs. Not sure which you have? Apple menu → About This Mac.

## Copyright
Copyright © 2026 Aaron Ditcher. All rights reserved. You're welcome to download and use the app. The source code is not
public, and the app, its icon and artwork may not be copied, changed or redistributed without permission. See
[LICENSE](LICENSE).
