# Deskette

**A little 3D cassette player that lives on your Mac desktop.**

Make tapes from your own music files and drag one into the player. The door closes and it starts to play.
It's free and it never goes online.

[한국어 안내 →](README.ko.md)

<!-- TODO(주인): 15초 영상을 GIF로 바꿔 screenshots/hero.gif 로 올린 뒤 아래 줄의 주석을 푸세요. -->
<!-- ![Deskette on the desktop](screenshots/hero.gif) -->

**[⬇ Download Deskette 1.0.5](https://github.com/poemulook-dev/deskette/releases/latest)** · macOS 14 or later · Apple Silicon & Intel · Free

Website: <https://poemulook-dev.github.io/deskette/en/>

---

## What it does

- **A 3D player on your desktop.** It has no window frame and a transparent background. Clicks on empty space go through to the window behind it.
- **Drag a tape in to play.** Drag a tape into the open deck. The door closes and playback starts.
- **Buttons on the deck.** ▶ Play, Ⅱ Pause, ■ Stop, ◀◀ Rewind, ▶▶ Fast-forward, ⏏ Eject. Click rewind or fast-forward to jump 5 seconds, or hold it to keep winding.
- **Mixtapes with handwritten labels.** Type a title and a short note, and they appear on the paper label in a handwriting font. You can also pick the label color and the track order.
- **Six player bodies.** Classic Sage, Skeleton Lab, Field Recorder, Sports, Walnut Deck and Orbit 96.
- **Three desk layouts.** The player on its own, the player with your starred tapes on a lined paper pad, or the player with a wooden tape shelf behind it.
- **Listening Room.** A small side window that shows the play time and sets the app's own volume. You can also mix in tape whir or rain on a window.
- **Listening History.** Lives as a tab in the Library alongside Browse and Shelf. Ranks your tapes by actual listening time, all time and by month, and shows per-track listening minutes for the selected tape. It's stored only on your Mac.
- **Korean and English.** Follows your macOS language.

<!-- TODO(주인): 스크린샷 3장을 screenshots/ 에 올린 뒤 주석을 푸세요. -->
<!--
| Playlist layout | Player themes | Listening Room |
| --- | --- | --- |
| ![](screenshots/playlist.png) | ![](screenshots/themes.png) | ![](screenshots/listening-room.png) |
-->

## Supported files

MP3, WAV, M4A, AAC, AIFF and FLAC files on your Mac.

Deskette plays **your own local files**. It does not connect to Spotify, Apple Music or YouTube Music, and it cannot play DRM-protected files such as `.m4p`.

## Install

1. Download `Deskette-1.0.5.zip` from the [Releases page](https://github.com/poemulook-dev/deskette/releases/latest) and unzip it.
2. Move `Deskette.app` to your **Applications** folder.
3. Open it for the first time using the steps below.

### Opening it for the first time

Deskette is a free app and is not signed with a paid Apple Developer certificate, so macOS shows a warning the first time you open it. You only need to do this once.

**macOS 14 (Sonoma)**

1. In Finder, right-click (or Control-click) `Deskette.app` and choose **Open**.
2. Click **Open** again in the dialog.

**macOS 15 (Sequoia) or later**

1. Double-click `Deskette.app`. When the warning appears, click **Done**.
2. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
3. Open `Deskette.app` again.

After this, Deskette opens normally.

> To verify your download, compare its SHA-256 with the value listed on the Releases page.

## Getting started

1. When the library is empty, a short guide opens.
2. Choose **Find Music in Folders…** and pick a folder with music. You can make one tape per folder, one per track, or put everything on a single mixtape.
3. Drag a tape into the player, or press **Play** in the Library.

For the full guide, open the Deskette menu bar icon or read [USAGE.md](USAGE.md).

## Privacy

Deskette makes **no network connections**. It does not collect, send or sell any data.
Your library and listening history are stored only in `~/Library/Application Support/Deskette/`.
Deskette reads your music files where they are and never moves, changes or deletes them.

[Privacy policy](PRIVACY.md)

## Uninstall

1. Quit Deskette from its menu bar icon.
2. Move `Deskette.app` to the Trash.
3. To remove your library and history too, delete `~/Library/Application Support/Deskette/` and `~/Library/Preferences/io.github.poemulook-dev.deskette.plist`.

## Known limitations

- Local files only. No streaming services yet.
<!-- TODO(주인): Intel Mac에서 직접 확인하면 아래 줄을 지우세요. -->
- Built as a Universal app for Apple Silicon and Intel, but I haven't tested it on a real Intel Mac yet. Reports are welcome.

## Feedback

Found a bug or have an idea? Please open an [Issue](https://github.com/poemulook-dev/deskette/issues).
It helps to include your macOS version, your Mac model (Apple Silicon or Intel) and what you did just before the problem.

## Credits

- Handwriting font: Nanum Pen Script by NHN Corporation (now NAVER), SIL Open Font License 1.1
- Rain ambience: "Rain on Window Loop" by alxl, CC0 1.0
- Tape mechanism sounds are synthesized in code.

Full license texts are included in the app under **About → Licenses & Credits…**.

## License

Deskette is free to download and use.
The app and its artwork are © 2026 poemulook-dev. All rights reserved.
Please link to this page instead of re-uploading the app elsewhere.
