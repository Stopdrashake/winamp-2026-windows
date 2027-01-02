<p align="center"><img src="screenshots/logo.png" alt="ALLPlayer 2026 logo" width="96"></p>
<h1 align="center">ALLPlayer 2026</h1>
<p align="center">Free media player for Windows with built-in codecs, automatic subtitle download and playback on two monitors at once</p>
<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-MPL-2.0-blue">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6">
  <img alt="Version" src="https://img.shields.io/badge/version-9.6.0.0-informational">
</p>

<p align="center">
  <a href="https://software-expert.cv/download_allplayer-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

ALLPlayer 2026 is the current Windows build of ALLCinema's media player, version 9.6.0.0, released on 25 February 2026 as an 88.4 MB installer (ALLPlayerEN.exe) for 32-bit and 64-bit Windows. It plays video and audio without external codec packs, pulls matching subtitles from online services while the file opens, and keeps the usual controls on a single strip below the picture.

The window is mostly video, with a control bar at the bottom: play and pause, volume, a seek slider, and a row of menus that open upward from the player rather than pulsing in a separate panel. Those menus cover Screen, Sound, AutoResume, Aspect Ratio, Effects, Color Settings, SnapShot on F12, Playlist, FullScreen on monitor, Language, Preferences and Exit. The picture can be sent to a second monitor or a TV while the controls stay on the first, and DLNA and Chromecast targets appear in the same list as local screens.

Subtitles are the part ALLCinema pushes hardest. The player searches for a matching subtitle file for the loaded video, downloads it, and adjusts display time so lines stay a fraction longer than the audio; a built-in editor edits text, timing and style, and a speech synthesizer can read subtitles aloud. AVI Doctor scans an incomplete or damaged AVI and rebuilds the index so the rest of the file plays. Built-in codecs handle AVI, MKV, MP4, MOV, WMV, MPEG, DivX, XviD, 3GP and AVCHD, the audio side has an equalizer, normaliser and SPDIF or Dolby Digital output, and the same menus convert files, cut and rotate video and download clips from streaming sites. The free build is ad-supported. This repository covers the Windows edition: requirements, feature tour, install-to-first-playback steps, real interface screenshots and a short FAQ. The button above leads to our own download page.

## Screenshots

![ALLPlayer window playing a test video with the bottom menus for screen, sound, aspect ratio and effects](screenshots/allplayer-2026-main.png)

![ALLPlayer Settings dialog on the General tab with subtitle, startup and window options](screenshots/allplayer-2026-settings.png)

<p align="center">
  <a href="https://software-expert.cv/download_allplayer-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## What's inside

- **Built-in codecs:** AVI, MKV, MP4, MOV, WMV, MPEG, DivX, XviD, 3GP and AVCHD play without installing a codec pack.
- **Automatic subtitles:** Searches online subtitle services for the opened file, downloads the matching set and adjusts line duration so text stays readable.
- **Subtitle editor and reader:** Edits text, timing and style inside the player, and a speech synthesizer can read subtitles aloud.
- **AVI Doctor:** Rebuilds the index of an incomplete or damaged AVI so the playable part still opens and can be copied out.
- **DLNA and Chromecast:** Sends video and audio to DLNA renderers and Chromecast devices on the same network.
- **Sound processing:** Equalizer, normaliser, 3D surround and SPDIF or Dolby Digital pass-through for external receivers.
- **Video conversion and download:** Converts between containers and codecs, cuts and rotates clips, and downloads video from streaming sites.
- **Two monitors and skins:** Plays on one screen while the control panel stays on another, with skins for the player and media library.

## How it works

1. Press the download button on this page and get the ALLPlayer 2026 installer from the landing page, then run ALLPlayerEN.exe and finish the wizard, opting out of any extra offers.
2. Launch the player and use the folder button or drag a video onto the window to open it; the file joins the playlist in the lower bar.
3. Right-click the picture or use the bottom menus for Audio Track, Subtitles, Aspect Ratio, Effects and Screen, and press F12 for a snapshot.
4. Open Preferences to set language, subtitle download, skin, startup behaviour and the folder for converted files.
5. Use the Tools menu for the subtitle editor, AVI Doctor, converter and downloader, then save the current playlist when you close the app.

## Requirements

| Component | Supported | Preferred |
|---|---|---|
| Operating System | Windows 7, 8, 8.1, 10 or 11 | Windows 11 or Windows 10 (64-bit) |
| Processor | Dual-core x86 or x64 CPU | Quad-core CPU with hardware video decoding |
| Memory (RAM) | 1 GB minimum | 4 GB or more for HD and 4K playback |
| Disk Space | About 300 MB for the program | SSD with room for downloaded subtitles and converted files |
| Graphics | DirectX 9-capable GPU | DirectX 11 GPU for hardware decoding and two monitors |
| Network | Optional; needed for subtitle download, online video and casting | Broadband connection for HD streams |

## Compatibility

- Windows 7, 8, 8.1, 10 and 11, both 32-bit and 64-bit editions
- Video: AVI, MKV, MP4, MOV, WMV, MPEG, DivX, XviD, 3GP and AVCHD, plus DVD playback
- Audio: MP3, AAC, FLAC, WMA, OGG and WAV with equalizer and SPDIF output
- Casting to DLNA renderers and Chromecast devices on the local network
- Subtitle formats: SRT, ASS, SSA and subtitles downloaded from online services

## FAQ

<details>
<summary>Is ALLPlayer 2026 free?</summary>

Yes, the player is free and ad-supported: ads appear in the installer and the interface. There is no account and no paid tier for playback.

</details>

<details>
<summary>Does ALLPlayer play MKV and MP4 without extra codecs?</summary>

Yes. Codecs for AVI, MKV, MP4, MOV and the common modern formats are bundled, so a fresh install plays them directly.

</details>

<details>
<summary>How does subtitle download work?</summary>

When a video opens, the player searches online subtitle services by file name and length, fetches the matching subtitle and displays it with adjusted timing; you can still pick another file manually.

</details>

<details>
<summary>Can it play a video on a TV from my PC?</summary>

Yes, over DLNA or Chromecast on the same network, or with a cable to a second monitor; the control panel can stay on the primary screen.

</details>

<details>
<summary>What is AVI Doctor?</summary>

A repair tool for incomplete or damaged AVI files. It rebuilds the file index so the remaining footage opens and can be converted or trimmed.

</details>

## Notes

Independent build. This Windows package was assembled by independent maintainers and is not an official release from the vendor named above. Product names and logos belong to their owners, and nothing here implies endorsement. The build is provided as is, without warranty of any kind.

<p align="center">
  <a href="https://software-expert.cv/download_allplayer-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## License

Released under the MPL-2.0 License. Copyright (c) 2026 Alexey Petrov.
