# Leonida Media Builder v0.3.0: user manual

Use **Radio Stations** for Leonida Play and personal stations. Use **TV Stations** for local videos, direct streams and Jellyfin. The Windows app builds and syncs your library; the PS5 reads the finished files. Check the [release page](https://github.com/gr33k/Leonida-Media-Builder/releases) for your version. Earlier releases have different controls.

## Play media in the app

Select a song, video or stream and click **▶ Play**, double-click the row or press **Enter**. The Windows executable includes the playback engine and FFmpeg. PS5-only files stream from the console over FTP. A Jellyfin live preview opens a temporary tuner and releases it when you stop.

Use **Space** to pause or resume, the arrow keys to skip ten seconds on seekable media, **F11** for full-screen video and **Esc** to leave full screen or close the player. **Previous** and **Next** follow the visible radio list in its current order. Use **F2** to rename a TV entry.

For Jellyfin movies and episodes, click or drag the timeline to jump anywhere. Click **−10s** or **+10s** or press **←** / **→** to skip ten seconds. The desktop player requests the original file, which can use more bandwidth. If direct playback fails to open, it tries the console stream, which may not support seeking. Live tuner channels do not support seeking.

## Build a library

![Radio Stations with a selected song, artwork and station queues](https://cdn.jsdelivr.net/gh/gr33k/Leonida-Media-Builder@9018e00/assets/app-radio.png)

Choose **Add audio**, select your files, then click **Match all**. Select a local row to inspect its artwork or edit **Search title** and **Search artist**. Typing changes the search fields, not the row immediately. **Find metadata + cover** applies a successful match; building also saves manual edits. The queue filter changes what you see, not which songs get built.

Click **Build locally**. The default output is `Documents/LeonidaPlayer`; change it in **Settings**. Each track needs a distinct folder name after punctuation is removed. The builder has no track-count cap. Leonida Play accepts MP3s up to **64 MiB** each. Covers are optional; oversized images are fitted within **2048 × 2048**.

```text
LeonidaPlayer/
└── Ride Wit Me/
    ├── song.mp3
    ├── info.json
    └── cover.jpg       # or a PNG
```

## Pick a recording or replace a cover

- **Automatic matching:** Leave **Review every match** off. The app processes the batch, then asks about uncertain results. Select a row to see its cover and choose **Use selected recording**, or **Skip**.
- **Prefer an original release:** Leave the album name in the original filename when available. Check the album, cover and explicit/non-explicit label in the picker if Deezer lists multiple editions.
- **Use custom artwork:** Select the track and click **Choose image…**. Under **Settings**, turn off **Auto-match during build** if you want a fully manual workflow.
- **Revisit a built track:** Open **Local builds**, select tracks, then **Add to queue → Match all → Rescan all**. Leave **Keep existing cover images** checked to protect custom art. Uncheck it to replace a wrong cover, then build again.

## TV channels

![TV Stations showing local uploads, Jellyfin channels and PS5 sync status](https://cdn.jsdelivr.net/gh/gr33k/Leonida-Media-Builder@9018e00/assets/app-tv.png)

Leonida Menu v0.7.1 lists M3U channels from `/data/leonida/mods/tv/m3u`. **Sync TV** writes `tv.m3u` there. The legacy `/data/leonida/tv.m3u` is preserved. Choose a channel in the TV Menu, then at a TV hold **L2** and go right past Weazel News.

Open **TV Stations**. Use **All**, **Videos** or **Streams** to filter the list. Add sources on the left and use **Play**, **Rename** or **Remove** on the selected row. **Sync TV** and **Sync all** are always at the top.

- **Stream…** adds a channel by URL. The app checks it right away and reports **OK**, **Login**, **Encrypted**, **Unsupported** or **Error**. HLS and MPEG-TS with H.264 video play; DASH (`.mpd`), encrypted streams and servers that need a login do not.
- **＋ Video** accepts MP4, MKV, AVI, MOV, WMV, WebM, MPEG, TS and more. The converter keeps compatible H.264 video up to 1080p and converts audio to stereo AAC in MPEG-TS. It automatically uses compatibility settings for non-square pixels, frame rates above 30 fps or pixel formats outside 8-bit 4:2:0.
- **Re-encode for compatibility…** is available by right-clicking a local video or opening **Library**. It creates a separate `- Compatible.ts` file with H.264 Baseline, square pixels, frequent keyframes and up to 720p30, plus 48 kHz stereo AAC when audio is present. Allow free space for a second copy. Run **Sync TV**, reopen **All videos** on PS5, and test the new filename from the beginning and after resuming. Your original stays in place. For a PS5-only video, download it first.
- **＋ Folder…** adds every supported video inside a folder and its subfolders, in episode order. Use it on a season folder such as `Z:\TV_Shows\Better Call Saul\Season 1`: JPG, NFO and other sidecar files are ignored, release tags like `Bluray-1080p` are dropped from channel names, a `Season 1` folder is named after its show, and episodes already in the playlist are skipped. The confirmation says how many files need re-encoding, since those take minutes each.
- Right-click a row or use **Alt+Up** or **Alt+Down** to move it within the visible list.
- **Playlist** opens or exports M3U files. **Check all sources** tests each entry. **Import playlist from PS5** replaces the local draft after confirmation, falling back to the legacy location if needed.
- **Library → Compare with PS5** updates the PS5 column without transferring media. **Manage PS5 files** lists movies on the console and lets you delete selected files or remove `tv.m3u`.
- **Sync TV** transfers missing movies in both directions and asks before writing changed stream channels. If no streams qualify, the existing playlist stays intact.
- **Remove** keeps a video out of TV Stations and both sync directions across restarts. It keeps the files on disk. Select the filename under **Library → Restore videos** to include it again. To remove a movie from the in-game menu too, use **Library → Manage PS5 files → Delete selected**. This permanently deletes the console copy and prevents automatic re-upload.

Local videos are kept in `Documents/LeonidaTV`. Use **Library → Change movie folder** to choose a drive with enough free space before adding a whole season. The console plays movies from `/data/leonida/mods/tv/movies`. The playlist holds HTTP(S) stream URLs only. Conversion creates unique, ASCII-safe filenames and drops subtitles, chapters and extra data streams.

Video conversion uses the **ffmpeg bundled with the app**, so nothing else needs installing. The TV view shows `Video converter: bundled ffmpeg`; if that copy is ever missing, **Install ffmpeg** (winget) or **Locate…** can point it at your own `ffmpeg.exe` instead.

## Radio stations

The mod menu adds up to eight personal radio stations to the game’s radio wheel, played from folders in `/data/leonida/music/<station>`. The app’s **Radio stations** view handles all of them in one window:

- Select a station card to see its tracks. **PS5 only** tracks appear from the console listing. Use **Compare with PS5** to download tracks before editing them.
- **＋ Add audio** accepts MP3, FLAC, WAV and OGG. **Match all** and **Find metadata + cover** fill in titles, artists and cover art; **Review every match** sits next to Match all.
- **Station options → Add audio folder** imports a folder and its subfolders. The [v0.7 changelog](https://github.com/gr33k/Leonida-Media-Builder/releases/download/v0.2.0/LeonidaMenu_v0.7.zip) documents **2,000 songs per personal station**. The builder keeps larger queues and flags them above the list. Split larger libraries across stations for in-game playback. The changelog does not specify a count for Leonida Play.
- Building into a station keeps the quality: FLAC, WAV and OGG become FLAC, and MP3 stays MP3. Titles, artists and the cover art are written into each file. Leonida Play takes MP3 folders only.
- **Station options** includes **Refresh PS5 listings**, **Sync to PS5**, **Pull from PS5**, **Compare with PS5…**, **Reload from folder** and **Open folder**. Compare lists files by size so you can download or delete individual files.
- **＋** creates a station (up to eight), and **Rename**, **Delete** and **Artwork…** manage it. Duplicate songs (same artist and title in another format) are set aside in `LeonidaStations/.Duplicates` instead of being uploaded twice.

See [PS5 playback examples](PS5-Playback) for the **All channels** and **All videos** menus and how to check a stalled resume.

## Jellyfin

In **TV Stations → Jellyfin**, enter the server and a dedicated API key. **Remember in Windows Credential Manager** is optional. Click **Apply settings** to update existing entries, or **Fetch** to pick channels, movies and episodes. Clear the checkbox and apply to remove the saved key. Local drafts use placeholders for Jellyfin keys. Older drafts can contain keys until you resave them.

**Fetch** separates new results into **Live TV**, **Movies** and **TV Shows**. Each tab keeps its search while you browse. **Select shown** and **Clear shown** affect only the visible results. **Add selected** includes your selections across all tabs. Items already in TV Stations are hidden.

On-demand Jellyfin movies and episodes stream directly from the server after sync. For live tuner channels, install **Leonida Live** on Jellyfin 12.2 once. Jellyfin and the tuner must stay online; the Windows builder can close.

See the **[Leonida Live setup guide](Leonida-Live)** for Docker and NAS paths, permissions, server configuration, verification and troubleshooting.

1. Extract `Leonida.Live.v1.0.0.zip` from the v0.3.0 release. Alternatively, use **TV Stations → Library → Jellyfin live TV…** to save `Jellyfin.Plugin.LeonidaLive.dll` from the Windows app.
2. Copy the extracted `Leonida Live_1.0.0.0` folder into Jellyfin's active plugins directory. If using the DLL alone, create that folder and put the DLL inside. Restart Jellyfin when no one is watching or recording. Check that **Leonida Live** is active under Plugins. The plugin uses Jellyfin's own HTTP listener on loopback.
3. Run **Sync TV** once. The builder detects the plugin and includes a reusable URL for each live channel. **Playlist → Check all sources** tests these URLs when the plugin is detected. If unavailable, the app can still preview a channel locally.
4. Pick a channel from the PS5 TV menu. The plugin opens a tuner on demand and requests a release on disconnect. Changing channels does not require another sync. Sync again if you change the lineup, server address, user or key.

To remove the plugin, stop viewing live TV, remove its folder and restart Jellyfin. Previously published live links will stop working. Keep the server and PS5 on a trusted network and use a dedicated revocable key.

The PS5 playlist and playable M3U exports contain the API key in plain text. FTP is unencrypted. Only use trusted networks and keep exported files private. An unchanged playlist needs no confirmation. Choosing **No** keeps the existing playlist and continues movie sync.

For PS5 streams the app requests H.264 in MPEG-TS, up to 1280×720 at 30 fps, with a 3 Mbps video target and 128 kbps stereo AAC at 48 kHz. **Playlist → Check all sources** probes a short sample from Jellyfin. Select a checked row to see the actual codecs, dimensions and frame rate. **Maybe** means the sample could not confirm the full profile. Network conditions, tuner capacity and server transcoding speed can still affect playback. These settings do not modify existing movie files or third-party stream URLs.

## Connect the PS5

**List PS5 media at startup** checks folders without transferring media. **Sync radio** syncs built radio files across all stations. **Sync TV** syncs movies and eligible channels. **Sync all** runs both operations and reports each result, including skipped streams. In **TV Stations**, the PS5 column compares movies by file size. Different sizes are flagged for review and both copies are kept.

Start the FTP service on the PS5. In **Settings**, enter the console’s IP and FTP port (default `2121`), choose anonymous login or enter the service’s credentials, and set the remote music folder (default `/data/leonida/player`). **Test connection** checks the login and opens the folder without transferring files. Choose **Save settings** when it succeeds.

## Choose an upload mode

**Build + upload** builds the queue, then syncs the built song folders in the configured output directory. That directory can include earlier builds, not just the visible queue. Use a dedicated output directory if you want a smaller library.

| Goal | Control | Result |
| --- | --- | --- |
| Send new songs or replace changed art | Upload chevron → **Upload new and changed files** | Sends changed or missing files; skips unchanged files. |
| Preserve files already on the console | **Settings → Upload missing files only**, then **Build + upload** | Fills gaps without replacing existing files. |
| Refresh the entire built library | Upload chevron → **Re-upload all built songs…** | After confirmation, resends the MP3, metadata and available cover for every built song. Works with an empty queue if the output folder already contains builds. |

**Local builds** and **PS5 library** manage different copies. Removing a row from the build queue does not delete either copy. Use the matching library window to select and confirm folder deletions.

## Troubleshooting

**The console still shows the old cover.** Check the artwork in **Local builds** first. If it is wrong there, rescan with **Keep existing cover images** unchecked or choose a local image. If it is right there, upload using **Upload new and changed files**; missing-files-only mode preserves the old image.

**No confident match.** Enter the main artist and the song title without uploader tags. For example, try `Ride Wit Me` and `Nelly`. You can also choose artwork manually and build without online matching.

**FTP test fails.** Verify the console IP and port against the running FTP service. Check the login and confirm the destination is an existing absolute path accessible to that account.

**A TV channel is marked Login, Encrypted or Unsupported.** The TV menu cannot play streams that need a login, are encrypted (DRM or HLS AES keys), use DASH, or carry non-H.264 video. Try the provider’s plain HLS or MPEG-TS URL. A **Maybe** result only means the server did not identify its content clearly; test it on the console.

## Package the Windows app

From the source checkout on Windows with the .NET 10 SDK installed for compiling the server plugin:

```bash
python -m pip install -r requirements.txt pyinstaller
python tools/fetch_ffmpeg.py
python tools/fetch_vlc.py
python tools/build_windows.py
```

`tools/fetch_ffmpeg.py` downloads the static FFmpeg build for TV conversion. `tools/fetch_vlc.py` verifies and extracts the Windows x64 VLC 3.0.24 runtime. Their license files are bundled from `assets/ffmpeg/LICENSE.txt` and `assets/vlc/COPYING.txt`. The standalone executable is written to `dist/Leonida Media Builder.exe`.

The same build produces `Leonida.Live.v1.0.0.zip` with `INSTALL.md` and `SHA256SUMS.txt` alongside the archive. Use `--plugin-only` to build just the ZIP with Python and the .NET 10 SDK. For GitHub, run `python tools/build_windows.py --release --distpath dist-v0.3.0`. This stages the EXE and ZIP with their release filenames, checksums and draft release notes. To include the original menu archive in the manifest, add `--menu-archive "path/to/LeonidaMenu_v0.7.1.zip"`. It does not publish them.
