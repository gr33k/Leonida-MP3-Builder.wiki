# Leonida Media Builder v0.3.0 • Radio & TV

**Pick a station. Tune a live channel. Start a movie from the couch.** The Windows companion for AlexZero’s Leonida Mod Menu now handles both radio and TV in GTA VI on PS5. Sync once, close the builder and choose what to play in game.

| Radio Stations | TV Stations |
| --- | --- |
| [![Station queues and artwork editor](https://cdn.jsdelivr.net/gh/gr33k/Leonida-Media-Builder@9018e00/assets/app-radio.png)](https://cdn.jsdelivr.net/gh/gr33k/Leonida-Media-Builder@9018e00/assets/app-radio.png) | [![Local videos and Jellyfin channels in the Windows app](https://cdn.jsdelivr.net/gh/gr33k/Leonida-Media-Builder@9018e00/assets/app-tv.png)](https://cdn.jsdelivr.net/gh/gr33k/Leonida-Media-Builder@9018e00/assets/app-tv.png) |

## 📥 Pick your downloads

| File | Where it goes |
| --- | --- |
| **[Leonida Media Builder • Windows x64](https://github.com/gr33k/Leonida-Media-Builder/releases/download/v0.3.0/Leonida.Media.Builder.exe)** | Run the EXE on your PC. Python, VLC and FFmpeg are included. |
| **[Leonida Menu v0.7.1](https://github.com/gr33k/Leonida-Media-Builder/releases/download/v0.3.0/LeonidaMenu_v0.7.1.zip)** | Original menu archive for PS5. Read its `README.txt`. Skip if already installed. |
| **[Leonida Live for Jellyfin • v1.0.0](https://github.com/gr33k/Leonida-Media-Builder/releases/download/v0.3.0/Leonida.Live.v1.0.0.zip)** | Optional server plugin for live tuner channels. Includes the DLL and `INSTALL.md`. Tested on Jellyfin 12.2.0. |
| [SHA256SUMS.txt](https://github.com/gr33k/Leonida-Media-Builder/releases/download/v0.3.0/SHA256SUMS.txt) | Verify all three downloads. |

## 📺 On the in-game TV

| Jellyfin Live TV • National Geographic | Jellyfin movie • American Psycho |
| --- | --- |
| ![Channel 621 playing on PS5](https://cdn.jsdelivr.net/gh/gr33k/Leonida-Media-Builder@9018e00/assets/ps5-jellyfin-live.jpg) | ![American Psycho playing on PS5](https://cdn.jsdelivr.net/gh/gr33k/Leonida-Media-Builder@9018e00/assets/ps5-jellyfin-movie.jpg) |
| **Local upload • Cow Tipping** | **Compatibility copy • Wall of Youth** |
| ![Local video playing from PS5 storage](https://cdn.jsdelivr.net/gh/gr33k/Leonida-Media-Builder@9018e00/assets/ps5-local-video.jpg) | ![Re-encoded episode playing on PS5](https://cdn.jsdelivr.net/gh/gr33k/Leonida-Media-Builder@9018e00/assets/ps5-wall-of-youth.jpg) |

- **Jellyfin Live TV:** Leonida Live opens a tuner on demand and requests release when you switch away. Eight HDHomeRun PRIME channels were tested. Keep Jellyfin and the tuner online.
- **Jellyfin Movies & TV Shows:** Browse films and individual episodes in separate tabs. Play directly from your server without the live plugin.
- **Local video uploads:** Add a file or an entire season. The builder converts it for PS5 and uploads it over FTP. Play from **All videos** with the builder and Jellyfin offline.
- **Compatibility conversion:** Right-click a local video to make a separate H.264 Baseline copy. Non-square pixels, high frame rates and unsupported pixel formats trigger this profile automatically.

## 🎧 Radio and desktop playback

- Manage Leonida Play and eight personal stations. Add whole folders, match metadata and artwork, and preserve FLAC in personal stations.
- The 256-song import cap is gone. Leonida documents 2,000 songs per personal station.
- Preview PC and PS5 files, Jellyfin and supported streams. Scrub through on-demand titles or jump ten seconds in either direction.
- **Sync radio**, **Sync TV** or **Sync all**. Compare with the console before transferring. Interrupted radio downloads preserve the previous local file.

## 🔧 Live TV in three steps

1. Confirm your tuner already plays in Jellyfin. Extract the plugin ZIP and copy `Leonida Live_1.0.0.0` into the active Jellyfin data directory’s `plugins` folder.
2. Restart Jellyfin when idle. Check **Dashboard → Plugins → My Plugins** for Leonida Live. Create a dedicated API key.
3. In **TV Stations → Jellyfin**, enter your server and key. Select **Live TV channels → Fetch → Add selected**, configure PS5 FTP and run **Sync TV**. Open **All channels** in game.

**Upgrading:** Keep your existing media. The v0.7.1 playlist is written to `/data/leonida/mods/tv/m3u/tv.m3u`. The old root playlist is preserved. FTP is unencrypted and playable playlists contain a plaintext Jellyfin key. Use a trusted network and keep playlists private.

[Plugin installation: Windows, Linux, Docker & NAS](https://github.com/gr33k/Leonida-Media-Builder/wiki/Leonida-Live) · [User manual](https://github.com/gr33k/Leonida-Media-Builder/wiki/User-Manual) · [PS5 screenshots](https://github.com/gr33k/Leonida-Media-Builder/wiki/PS5-Playback) · [Full changelog](https://github.com/gr33k/Leonida-Media-Builder/compare/v0.2.0...v0.3.0)

Independent companion utility. Credit to AlexZero for Leonida Mod Menu. Bring your own media.
