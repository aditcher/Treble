# How to install Treble — step by step

<p align="center"><img src="images/icon.png" width="96" alt="Treble icon"></p>

| Your computer | What to do |
|---|---|
| **Mac with Apple Silicon** (M1, M2, M3, M4…) | Follow **Part A** below |
| **Mac with an Intel chip** | Follow **Part A** below: it's the same file and the same steps |
| **Microsoft Windows 11 / 10** | Not available yet. A Windows version is in the works; this page will get a Part B when it's ready |

**Not sure which Mac you have?** Click the Apple menu (the Apple logo, top-left corner of the screen) → **About This Mac**.
If it says **Chip: Apple M…**, you have Apple Silicon. If it says **Processor: … Intel …**, you have an Intel Mac.
Either way, the steps are the same.

**You need macOS 14 Sonoma or later.** The same About This Mac window shows your macOS version.

---

## Part A — Mac (Apple Silicon and Intel)

### 1. Download
1. Go to the **[latest release](https://github.com/aditcher/Treble/releases/latest)**.
2. Under **Assets**, click **`Treble-<version>-Mac-AppleSilicon-and-Intel.dmg`**
   (for example `Treble-1.1.0-Mac-AppleSilicon-and-Intel.dmg`).
   Don't click "Source code (zip)" or "Source code (tar.gz)": GitHub adds those to every release, and here they only
   hold this web page, not the app.
3. The file goes to your **Downloads** folder (about 2 MB).

### 2. Copy Treble into Applications
1. Open your **Downloads** folder and **double-click** the `.dmg` file. A small window opens showing **Treble** and an
   **Applications** folder.
2. **Drag the Treble icon onto the Applications folder** in that window.
   - If you're updating and macOS asks about replacing the older Treble, **quit Treble first**, then choose **Replace**.
3. Close the small window, then **eject** the Treble disk: in a Finder window's sidebar, click the ⏏ next to **Treble**
   (or drag the Treble disk icon from the desktop to the Trash).
4. You can delete the `.dmg` from Downloads now if you like.

### 3. Open Treble the first time (one-time security step)
**Don't worry about the warning you're about to see.** macOS shows it for every app from an independent developer who
isn't in Apple's paid "notarization" program. It does **not** mean anything harmful was found. You confirm once, and it
never asks again. (Why it's safe: see **[Is Treble safe?](#is-treble-safe)** below.)

**macOS 15 Sequoia and later:**
1. Open your **Applications** folder and **double-click Treble**.
2. macOS says **"Treble" Not Opened** (Apple could not verify it). Click **Done**. Don't choose Move to Trash.
3. Open **System Settings** → **Privacy & Security** (in the left column).
4. Scroll down to the **Security** section. You'll see **"Treble" was blocked to protect your Mac.**
   Click **Open Anyway**. (This button only shows for about an hour after step 2; if it's gone, do step 1 again.)
5. Confirm with **Touch ID** or your **Mac password**, then click **Open** (or **Open Anyway**) once more.

**macOS 14 Sonoma:**
1. Open your **Applications** folder.
2. **Right-click** (or Control-click) **Treble** → choose **Open**.
3. In the message, click **Open**.

From then on, Treble opens normally, like any other app.

### 4. Keep it handy (optional)
- **Dock:** while Treble is open, right-click its icon in the Dock → **Options** → **Keep in Dock**.
- **Spotlight:** press **⌘ Space**, type **Treble**, press **Return**.

### 5. Play your music
1. Click **📂 Browse…** and choose a **folder that has songs in it** (for example an album folder).
   Treble plays the songs in that folder, top to bottom. Folders inside it are left out.
2. Or **drag a folder or a few songs** onto the Treble window.
3. **Space** plays and pauses; **⌘→ / ⌘←** go to the next / previous song.
4. **Tone** (bottom bar) opens **Bass** and **Treble**; **Flat** resets them.
5. **Bars / Wave / Sparkles / Rays** change the visuals; **Show** fills the window with them.
6. **See-through** fades the window so your desktop shows through.
7. Closing the window doesn't stop the music. Click Treble's Dock icon to bring the window back; quit with **⌘Q**.

### 6. Extra formats (optional)
MP3, AAC/M4A, Apple Lossless, FLAC, WAV and AIFF play right away. To also play **OGG, Opus, WMA, APE, DSD, AC3** and
more, install the free tool **ffmpeg** once:
1. If you don't have Homebrew yet, follow the one-line install at **[brew.sh](https://brew.sh)**.
2. Open **Terminal** and run: `brew install ffmpeg`
3. Quit and reopen Treble.

### 7. Update to a new version
Quit Treble (**⌘Q**), then repeat **steps 1 and 2** above and choose **Replace**. Your music folder and settings are kept.
macOS may ask you to confirm the new version once (step 3).

### 8. Remove Treble
Quit Treble and drag **Treble** from Applications to the Trash. Your music files are never touched; Treble only reads them.

---

## Is Treble safe?
**Yes.** Treble only plays the music you pick:
- It **never changes, moves or deletes your music**. It only reads your songs.
- It has **no internet connection at all**: no accounts, no ads, no tracking, nothing sent anywhere.
- The only files it makes are temporary copies for some formats, in its own temp folder, deleted automatically.
- It's easy to remove: drag it from Applications to the Trash.

**Check your download is genuine (optional):** only download Treble from
[this project's releases page](https://github.com/aditcher/Treble/releases). In **Terminal**, type `shasum -a 256 `
(with a space), drag the downloaded `.dmg` onto the window, press Return, and compare the result with the
**sha256** number GitHub shows next to the file under **Assets** (also printed in each release's notes).

---

## Part B — Microsoft Windows
Coming. A Windows 11 version is being built; its download and steps will appear here and on the
[releases page](https://github.com/aditcher/Treble/releases).

---

Copyright © 2026 Aaron Ditcher. All rights reserved. See [LICENSE](LICENSE).
