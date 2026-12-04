# Deskette Usage Guide

**Deskette 1.0.5** is a 3D vintage cassette player that sits on your macOS desktop. Turn your local audio files into cassettes and mixtapes, drop a tape into the open deck, and press play.

- **Free release**: All features are unlocked.
- **Requirements**: macOS 14 or later, Universal (Apple Silicon & Intel).
- **Languages**: Korean and English (automatically follows your macOS language; English when the system language is not Korean).
- **Offline by design**: Deskette makes no network connections. If a voluntary support link is configured in the release, clicking it in the menu bar or About window simply opens the page in your default browser (when unconfigured, the menu item is hidden).

---

## Opening Deskette for the First Time

Because this free release is distributed without Apple Developer signing and notarization, macOS may show a one-time security warning on first launch. Follow the steps for your macOS version below.

**First (all macOS versions)**

1. Move `Deskette.app` to the **"Applications"** folder.

**macOS 14**

1. Right-click (or Control-click) `Deskette.app` in Finder and choose **"Open"**.
2. When the confirmation dialog appears, click **"Open"** again.
3. If this does not open the app, follow the macOS 15 or later steps below.

**macOS 15 or later**

1. Double-click `Deskette.app`. When the security warning appears, click **"Done"**.
2. Open **"System Settings → Privacy & Security"**, scroll down, and click **"Open Anyway"**.
3. Open `Deskette.app` again to launch it.

**After first launch**: Once opened this way, the warning will not appear again.

If Deskette is already running, opening the app again brings the existing instance forward instead of launching a duplicate. If a display layout change leaves the player off-screen, re-opening the app or choosing Deskette menu bar icon → **View → Reset Position On Screen** brings it back on screen.

---

## Adding Your Music

When you launch Deskette with an empty library, the first-run guide (**Make Your First Cassette**) opens automatically.

1. **Find Music in Folders…**: Choose folders containing audio files. Deskette scans subfolders in the background with progress and a **Cancel Scan** option.
2. Group results as **By Folder**, **One Mixtape**, or **By Track**, and uncheck any items you want to skip.
3. Click **Create Tapes** to add them to your library. If any files are missing or unreadable, Deskette skips only those items and imports the rest.

You can also choose **Pick Music & Play** to select or drop files directly. A single track creates a tape from its filename and starts playing; multiple tracks open the mixtape label editor.

Click **Later** to skip the guide and reopen it anytime from the menu bar Deskette icon → **Settings → Getting Started…**. Users with an existing library skip automatic onboarding.

- Deskette reads your local audio files in place and **never moves, modifies, or deletes the original files.**
- Files stored in iCloud Drive that are not yet downloaded locally are detected before opening without forcing a download, and Deskette asks you to download them in Finder first.
- DRM-protected files (such as `.m4p`) cannot be played and show a dedicated protected-audio notice.

---

## Switching Desktop Layouts

Use the compact **Player · Playlist · Shelf** switch below the player to jump directly to any layout:

- **Player**: Shows only the 3D player (an inserted tape stays visible).
- **Playlist (default)**: Places your favorite tapes on a lined paper pad beside the player.
- **Shelf**: Places an oak-grain wooden tape shelf with clear cassette cases spaced comfortably behind the player in the same angled 3D scene. Drag tapes straight into the player or click a tape on the shelf to open the independent Library window.

The player keeps the same perceived size across all three desktop layouts. Switching layouts keeps your music and player position intact, and your choice is remembered across launches. You can also switch layouts from the menu bar **View** submenu, press **⌘1 / ⌘2 / ⌘3** while Deskette is active, or click a layout button (**Player**, **Playlist**, or **Shelf**) and press **← / →** to cycle through the three layouts.

To adjust the overall widget size, choose **View → Player Size** from the menu bar or right-click menu and pick **80%**, **90%**, **100% (Default)**, **110%**, or **120%**.

### Keeping Only the Player Visible

Select **Player**, then click **×** on the right side of the layout bar to hide the bar completely. It will not pop back up on hover.

To reveal the bar again, click the **View** button on the player body, choose **View → Show Layout Bar** from the context menu, or press the global recall shortcut **⌘⌥0** (works even from other apps). You can customize or disable this shortcut in menu bar **Settings → Recall Shortcut…**.

---

## Player Themes

Right-click the player or open menu bar Deskette → **Player Themes…** to compare and pick from six bundled 3D player bodies. Single-click a card or use arrow keys to select a theme, then double-click or press **Return / Enter** to apply and close (press **Esc** to close without changing). If the tape mechanism is moving, Deskette queues the change and applies it once the current action finishes.

| Theme | Style |
| --- | --- |
| Classic Sage | Vintage portable deck |
| Skeleton Lab | Clear acrylic frame with exposed mechanism and playback-linked gears |
| Field Recorder | Brushed metal guard rails, large knob, analog meter look |
| Sports | Molded yellow body with black rubber bumpers |
| Walnut Deck | Walnut wood side panels, horizontal bay, front-opening door |
| Orbit 96 | Streamlined silver body with blue pod |

Switching themes preserves the inserted tape, playback position, and volume. All theme assets are bundled inside the app, so no internet connection is required. The Field Recorder's meter is decorative rather than a recording or signal meter.

---

## Library & Favorites

Open the independent Library window from the menu bar (**Open Library**), by clicking a tape on the 3D Shelf, or from the **Open Library** button in the mixtape editor. Close it with **×**, **⌘W**, or (while on **Browse** or **Shelf**) **Esc**.

- **Browse / Shelf / Listening History**: The top row holds three sibling tabs in order: **Browse**, **Shelf**, and **Listening History**. In **Browse** and **Shelf**, **Search tapes…** sits on the first row, **All** and **★ Favorites** sit at the left of the second row, and **Tape Options** and **+ New Mixtape** sit at the right of the second row, with **×** at the top right. Selecting **Listening History** swaps the content in place inside the same frosted glass window while keeping the top tabs and close button.
- **Front-Facing Shelf View**: Inside the Library window's **Shelf** tab, the oak rack with clear cassette cases faces straight forward for easier scanning, while the desktop **Shelf** layout behind the player keeps its angled desktop view.
- **Drag to Play**: Drag a tape straight from the Library into the open player bay, or click **Play**. If a tape is already loaded, press `⏏` first or click **Play** in the Library to swap it in.
- **Favorites (★)**: Starred tapes appear on the desktop Playlist pad (up to **6** per page, with page arrows for more). Unstarring a tape keeps it in your full library and never touches original files.
- **3D Wooden Shelf**: Displays up to 20 slots per page, mixing your playable tapes with decorative empty cases (empty cases are not playable and are not counted in your library total).
- **Tape Options**: Use **Tape Options** on the second row of the Library header to **Save Image…** (exports a 1200×900 PNG card with the handwritten label, color, and note; no audio or file path embedded), **Relink File…**, or **Remove from Library**.
- **Removal Protection & Undo**: Removing a multi-track mixtape asks for confirmation first. Right after removing a tape, click **Undo** on the notice (or choose **Undo Remove** from the menu even after the notice closes) to restore the tape with its title, note, track order, favorite status, and original list position. Original audio files are never deleted.

---

## Creating & Editing Mixtapes

Choose **New Mixtape…** from the menu bar, click **+ New Mixtape** in the Library, or click **Edit Label** on an existing tape in the Library.

- Write a title and a short note on the paper label, pick from five label colors (applied to both the label stripe and cassette shell), and toggle **Add to Favorites**.
- Add songs with **Add Files…**, drag-and-drop, or **Add from Library…**. Track inspection and saving run in the background with progress and a **Cancel Task** button.
- Reorder tracks by dragging rows or using the `↑` / `↓` buttons, and remove selected tracks with Delete or **Remove**. Repeating the same track is supported.
- Clicking Finder or another app keeps the editor and your draft open.
- **Draft Protection**: If you have unsaved edits on a mixtape that contains at least one track and try to close the window, click **Cancel**, or quit Deskette, Deskette asks **“Discard Draft?”** (**Keep Editing** / **Discard Draft**) so you do not lose work by accident.

---

## Player Controls & Shortcuts

### Physical Controls & Window Behavior

- Deck buttons: `▶` Play, `Ⅱ` Pause/Resume, `■` Stop (return to start), `◀◀` Rewind, `▶▶` Fast-Forward, `⏏` Eject / Open Door.
- Tap `◀◀` / `▶▶` to jump **5 seconds**, or hold for continuous seeking. Losing window focus safely cancels hold-seeking or an interrupted drag.
- Pressing `⏏` or `■` while a tape is still preparing cancels the load cleanly.
- Drag the player body or pad to reposition it. The player and Playlist pad sit on a transparent background whose empty areas pass clicks through to apps underneath.
- **Always on Top** is **off by default** for new users. Turn it on in right-click or menu bar **View → Always on Top** if you want the player and companion panels to float above other windows (including full-screen spaces). From the same **View** menu, you can also adjust **Player Size** (80% to 120% in 10% steps) and toggle **Lock Position** or **Reset Position On Screen**.

### Keyboard Shortcuts

- **Player Focus vs. Layout Bar Focus**: Click the 3D player to give it keyboard focus, then press **Space** to play/pause and **← / →** to seek ±5 seconds. Click a layout button (**Player**, **Playlist**, or **Shelf**) to focus the layout bar instead, then press **← / →** to cycle between the three desktop layouts. These shortcuts never interfere with typing in text fields, IME composition, Library navigation, or Open/Save sheets.
- **Global Recall**: **⌘⌥0** (default; customizable or disableable in Settings) reveals the hidden layout bar.
- **When Deskette Is Active**: **⌘1 / ⌘2 / ⌘3** switch desktop layout, **⌘0** shows the layout bar, **⌘O** imports audio, **⌘W** closes the active window, **⌘Q** quits Deskette.
- **Standard Text Editing**: **⌘C / ⌘V / ⌘X / ⌘A / ⌘Z / ⇧⌘Z** work in title, note, and search fields.
- **macOS Media Keys**: Once playback starts, macOS media keys and Now Playing controls stay in sync.

---

## Listening Room, Volume & Soundscapes

Open the Listening Room from the layout bar, by double-clicking the player or inserted tape, or via right-click / menu bar **Listening Room…**. Closing the window keeps music playing. Clicking **History** inside the Listening Room jumps to the **Listening History** tab in the Library window while playback controls remain in the Listening Room.

- **App Volume (default)**: By default, the 3D volume knob (drag or scroll) and the Listening Room slider control **Deskette's own playback volume** only; they do not alter your Mac's system output volume or unmute your Mac.
- **Control Mac System Volume (optional)**: If you prefer controlling your Mac's system output volume, enable **Settings → Control Mac System Volume** in the menu bar. If you switch to a fixed-volume output device (such as HDMI or certain USB devices), Deskette automatically falls back to **App Volume** so the slider and knob stay usable, and re-checks whenever the output device changes.
- **Sound → Analog Sound**: Mechanical button/insert/eject effects plus a synthesized tape-running bed (this does not apply EQ or distortion to your music files). Toggle, adjust volume, or try a short **Preview**.
- **Sound → Rain**: Window rain ambience mixed behind your music (off by default). Starts, pauses, and stops along with playback, with its own volume slider and **Preview**.
- **Idle Audio Engine Shutdown**: Shortly after music, effects, previews, and rain all stop or pause, Deskette automatically stops its audio engine to save power and restarts seamlessly when you play again.
- **Resume & Output Changes**: Deskette remembers your last tape, track, and position. Launching the app stays silent until you press `▶`. If the audio output device changes, playback pauses safely without losing your place.

---

## Storage, Backups & Listening History

### Supported Formats & Local Files

- **Supported local formats**: MP3, WAV, M4A, AAC, AIFF (`.aiff`/`.aif`), FLAC.
- **Data folder**: `~/Library/Application Support/Deskette/`
  - `library.json`: Tape catalog and mixtape tracks (written only when the library itself changes; seeking and playback checkpoints do not rewrite it).
  - `preferences.json`: Window settings, playback resume state, and preferences.
  - `listening-history.json`: Local listening statistics (never sent over the network).
- **Backups & Data Protection**: Whenever the tape catalog changes, Deskette rotates up to **10 dated backups** (playback position saves do not overwrite backups). If a library file is unreadable or was written by a newer version of Deskette, Deskette enters read-only protection instead of overwriting it, notifies you once if saving fails, and offers **Settings → Restore Library from Backup…** when a valid backup is available.
- **Relinking Moved Files**: If an original audio file was moved, use **Tape Options → Relink File…** in the Library or **Relink File…** in the Listening Room to point to its new location while preserving title, note, favorites, and track order.

### Listening History

Select the **Listening History** tab at the top of the Library window to view listening charts in place inside the same frosted glass window. **History** in the Listening Room and **Listening History…** in the menu bar are shortcuts to this same tab (reusing the open Library window if it is already open).

- **Returning & Closing**: Press **Esc** to return to your previous **Browse** or **Shelf** view, or click **Browse** or **Shelf** directly. Your search query, favorites filter, and selected tape are preserved. Press **×** or **⌘W** to close the Library window. When history is empty, **View Tapes** returns to your tapes.
- **All Time & Monthly**: Choose **All Time** or **Monthly** (with month arrows) to rank tapes by cumulative listening minutes. Select a tape on the left to see its 3D cassette image, total listening time and share, a **Play** button, and its ranked per-track listening minutes below.
- **Earlier Tape-Only History**: Tape listening time recorded before per-track tracking stays intact in the tape total without dividing it into guessed track times. Tapes with only earlier tape-level history show their current tracklist with no per-track time assigned until you listen after updating; tapes with both per-track and unattributed tape time show the remainder separately.
- **Accurate Counting & Playback**: Counts **actual audible playback time only** (excludes pause, stop, mute, seeking, and system sleep). Click **Play**, double-click an available tape in the rankings, or use **↑ / ↓** and **Return** to play it. Removed tapes stay in history with playback disabled.

---

## Licenses & Support

- **Handwriting font**: Nanum Pen Script · SIL Open Font License 1.1
- **Rain ambience**: *Rain on Window Loop* by alxl · CC0 1.0
- **Tape mechanical sounds**: Synthesized in code

Full license texts are bundled in the app and readable anytime under menu bar **About → Licenses & Credits…**.

Deskette is free with all features included. When a voluntary support link is configured in a release, a quiet **Support Deskette…** item appears in the menu bar and About window and opens the support page in your default browser.
